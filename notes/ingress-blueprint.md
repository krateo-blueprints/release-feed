## 0.20.0 — 2026-12-21

## 0.20.0

### Breaking

**external-dns: `policy` now defaults to `upsert-only`**
Previously `values.yaml` set `policy: sync` (which also deletes DNS records), contradicting the schema's documented default of `upsert-only`. The default is now `upsert-only`. Set `policy: sync` explicitly to keep the old behaviour. The platform installer passes its own policy value and is unaffected.

**external-dns: `provider.name` is required, no default**
A claim that omits `provider.name` is now refused at admission instead of silently using the upstream chart's default provider. `domainFilters` also has no schema default; a claim that omits it is likewise refused at admission.

**cert-manager-issuers: `acmeDns01.cloudflare` removed; use `acmeDns01.solver`**
The DNS-01 issuer now accepts cert-manager's own solver object under `acmeDns01.solver`, passed through unchanged. This allows any DNS provider cert-manager supports. Claims that still set `acmeDns01.cloudflare` are refused with the new expected shape in the error message.

### Changes

**external-dns: any upstream provider is now supported**
`provider.name` accepts any provider the upstream chart supports, including the webhook provider. Extra arguments can be passed through as well.

**external-dns / internal-ca-bundle: required keys absent from `values.yaml`**
Required values (`txtOwnerId`, `env`, `domainFilters` for external-dns; `target.namespaces` for internal-ca-bundle) are no longer present as empty placeholders in `values.yaml`. This means a claim that omits them is rejected by the generated definition at admission time, not only at render time.

**agentgateway: `gateway.infrastructure.annotations` and `.labels`**
New fields on the agentgateway chart render as `spec.infrastructure` on the Gateway API object, allowing any load-balancer controller to be configured via annotations and labels. The default render is unchanged. At agentgateway v1.8.1 these values reach object metadata and the pod template only, not Deployment or Service selectors, so changing them on an existing Gateway is safe.

### CI

- `helm-unittest` now runs for every chart that has a `tests/` directory, with pinned Helm, plugin, and action versions.
- CI fails when a schema default differs from the corresponding `values.yaml` value.
- CI verifies that required keys carry no placeholder in `values.yaml`.
- CI checks that `provider.name` refusals work under both Helm v3.20.2 and v4.3.3.


## 0.14.0 — 2026-10-20

## 0.14.0

### agentgateway

- **Per-tenant LLM spend in ClickHouse** — the `llm.metering.tenantLabel` policy now stamps the tenant identifier onto access-log lines (`frontend.accessLog.attributes`) in addition to the Prometheus metrics label. Because the platform ships telemetry to ClickHouse via OTel log collection rather than scraping `/metrics`, the metrics label was never reaching the store; the access-log attribute is. SQL queries over `otel_logs` can now aggregate LLM cost and call counts per tenant. No configuration change is required if `llm.metering.tenantLabel` is already set; the attribute is emitted automatically from this release onward. (`agentgateway/templates/llm.yaml`, `agentgateway/values.yaml`)


## 0.13.0 — 2026-10-20

## 0.13.0

### Credits: replaced external balance service with per-tenant policy token buckets

`credits.enabled` now renders an `AgentgatewayPolicy/llm-credits` on the LLM route using agentgateway's own LOCAL token bucket, keyed by `apiKey.tenant`. The external-balance-service design (Envoy RLS `backendRef`) has been removed entirely — it was never built.

**What changed in `values.yaml` / `values.schema.json`:**

- `domain`, `costExpression`, `perRequestCap`, and `service` keys are gone. Remove them from any overrides.
- `plans` is now required when `credits.enabled: true`; the chart refuses to render without it. A `defaultPlan` must also be set and must exist in `plans`.
- Plans are sized at deploy time: a one-off credit sets `burst = credit, tokensPerHour = 1`; a recurring credit sets `tokensPerHour = credit / hours-per-period`.

**Behaviour:**
- An exhausted tenant receives 429; other tenants are unaffected.
- A key with no or unknown plan falls back to `credits.defaultPlan`.
- Overshoot is at most one request.

**Required action on upgrade:** Remove any `domain`, `costExpression`, `perRequestCap`, or `service` fields from your values overrides and add a `plans` map before enabling credits.


## 0.12.0 — 2026-10-20

## 0.12.0

### Bug fixes

- **agentgateway: bumped upstream 1.4.1 → 1.6.0 to fix broken tool calls on Vertex Gemini 3.6+.**
  On 1.4.1, every tool round-trip routed to Vertex Gemini ≥ 3.6 failed with
  `400 "Requests ending with a model turn are not supported"`. The upstream
  conversion appended a filler text part to each `functionResponse` turn, which
  Gemini 3.6+ rejects (agentgateway/agentgateway#2811, fixed in upstream 1.5.0).
  Any workflow that called a tool against Gemini was broken; child Autopilot
  agents could only answer without tools. 1.6.0 also ships a built-in model cost
  catalog (`llm.cost` in CEL).

  Upgrade touches `agentgateway/Chart.yaml` only: controller image version and
  one feature env var change; 4 RBAC objects are added (split controller roles);
  4 CRDs are updated. Nothing is removed; Gateway, HTTPRoutes, broker policies,
  and the tenant metrics label are unchanged. None of the 1.5/1.6 upstream
  breaking changes (native vertexai provider, custom base URLs, standalone chart,
  Istio TLV) apply to this blueprint.


## 0.11.0 — 2026-10-20

## 0.11.0

### Per-tenant label on LLM metering metrics

`agentgateway` now supports a `llm.metering.tenantLabel` option (enabled by default when `llm` is on) that renders an `AgentgatewayPolicy` on the Gateway adding a `tenant` Prometheus label to `agentgateway_gen_ai_client_token_usage` metrics. Previously, all tenants' LLM token usage collapsed into a single series; now each series is tagged with the tenant identity derived from the authenticated API key's metadata (`apiKey.tenant`). Non-LLM requests carry `tenant="unknown"`. Cardinality scales with the number of tenants.

Set `llm.metering.tenantLabel.enabled: false` to disable if the added cardinality is unwanted.

### CI: release-notes generation fixed for cross-org reusable workflows

A CI fix ensures release notes are actually generated and published for this repo. `secrets: inherit` does not propagate secrets across GitHub organisation boundaries into a reusable workflow; the symptom was silent — the gate condition evaluated false, all steps were skipped, and the job still reported success. Secrets are now passed explicitly by name.

A release-notes workflow shim (`release-notes.yaml`) has been added to trigger the org-wide reusable on new release tags.


