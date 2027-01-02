## 0.2.182 — 2027-01-02

## Breaking

*   The installer must be updated to carry this release's component entry for `selfservice-status`, which defines an additional field.

## Changes

*   **tenant-onboarding** and **user-layouts** now support `trigger: person`, allowing them to start from authn's Person object instead of the session Secret. The default behavior remains unchanged (`secret`).
*   When using `trigger: person`, namespaces associated with deleted accounts are annotated with `krateo.io/tenant-retired`.
*   Platforms can now be updated even if the owner's account has been deleted. No membership is written for the deleted owner, and `status.ownerMembership` reflects this state.
*   **trial-reaper** logic updated: a list of groups cut by authn is no longer considered proof for namespace removal. The namespace persists, and the pass reports the status.
*   Added documentation: `docs/sign-in-trigger.md`.


## 0.2.181 — 2027-01-02

### Breaking

*   **Installation Order:** Apply `child-platform-profile-crd` before the profile during installation or upgrades.

### Changes

*   **Console Sign-In Levels:** Approved blueprint versions can now enforce specific sign-in levels for their consoles. The gate-writer records the level, and customer platforms enforce it during rendering. This feature is disabled by default.
*   **Tenant Onboarding:** Child control planes are now counted from Vcluster compositions. `ChildPlatformProfile` introduces the `childAccess.readers` list. The `childAccess.collectorServiceAccount` field is deprecated but remains functional if the readers list is empty.
*   **Trial Reaper:** Tenant teardown logic now requires verification that the user is a person and holds no administrator role.
*   **Secret Stores:** Stores authenticating via ServiceAccount now automatically include a Role and RoleBinding granting External Secrets access to a token for that account.
*   **New Chart:** Added `gate-writer-crd` to support reporting kinds for approvers.

### Fixes

*   Corrected a reference to `docs/configuration.md` in the changelog.


## 0.2.180 — 2027-01-02

### New Tenant Blueprint

A new `tenant` chart creates a team's namespace with a quota and grants listed users the right to create specific blueprints there. Network rules between tenants of a platform are now finalized by a dedicated step.

### Documentation and Testing

*   Added `docs/tenant-blueprint.md`, `docs/tenant-network-isolation.md`, and updated onboarding guides.
*   Added validation tests for tenant isolation, separation policies, and refused kinds.
*   Added scripts for kind-based tenant blueprint testing and separation checks.

### System Updates

*   Updated `selfservice-status` components to support tenant separation expressions.
*   Updated `tenant-onboarding` values and policies.

### Activation

Existing platforms remain unaffected until the new blueprint is registered and platform keys are set.


## 0.2.179 — 2027-01-01

### Breaking
*   Review the documentation for steps required before upgrading. The new Git login status field requires the corresponding component entry in the platform installer.

### Changes
*   Customer status shows the platform Git login handover state (`status.gitLogin`) using four fixed text values.
*   Form input is hidden for two fields.
*   OpenStack 0.3.89 status fields are supported. The default version remains unchanged.
*   The service desk organization request list is implemented but cannot be enabled in this release because no inner installer accepts its settings yet.


## 0.2.178 — 2027-01-01

## Platform and Installer Validation
- Orders now accept an installer version per customer platform. A check compares listed versions against those in use.
- Platform settings text fields are validated and quoted. Git connection host names are enforced as plain host names.
- Profiles with an empty spec are accepted.
- Failed reads of running images are reported explicitly. `status.runningImages` retains its last value when pods cannot be read and is listed in `status.unrefreshedFields`.

## Blueprint Status Reports
- Blueprints can render a ConfigMap labelled `krateo.io/composition-report`. Instances now expose `status.reports` and `status.reportsOmitted` as bounded plain text.

## Gate Writer and Policies
- The gate writer may only write admission policies named in its own rights.
- Rules for critical actions are removed once no served version declares them.

## CRDs and Charts
- CRDs regenerated with core-provider 2.13.206. Twenty-seven charts gain the optional status field `refusedValues`.
- Chart icon URLs now point to specific commits instead of branches. This change applies to charts upon their next release.


## 0.2.177 — 2026-12-31

### Breaking

*   **Upgrade Order:** Upgrade `child-platform-profile-crd` first, then `child-platform-profile`, followed by other charts, and `selfservice-krateo` last.
*   **Configuration Required:** Set the platform key `git-provider-token-tenants` before upgrading. If absent or empty, no customers receive the platform Git login.

### New Features

*   **Git Connections:** Introduced the `git-connection` chart. It connects a customer's Git organization after proof of ownership using a short-lived token readable only by that customer's namespace. Setting `disconnect` removes the connection.
*   **Tenant Admission:** `tenant-admission` can prevent manual deletion of connections via `gitConnections.enabled` (off by default).
*   **Platform Profile:** `childAccess.readResources` now names additional kinds that the read-only identity in a customer's platform may read. Empty by default.
*   **Break-Glass Grants:** When break-glass audit records are enabled, grants are deleted once ended and their records are accepted. No change occurs without an audit endpoint.

### Tests

*   Added tests for connection disconnect on kind clusters, render checks for new keys, and grant policy validation with and without records.


## 0.2.176 — 2026-12-29

### Breaking
- Orders containing text fields or labels with control characters or unusual line breaks are now refused.
- Platform builds fail if YAML values cannot be written and read back successfully.
- Virtual cluster settings missing main parts will no longer render.
- Pod-security labels for `incident-provider` are left to the customer platform (via child installer 0.3.1087).

### Changes
- Added validation scripts and schema checks for text fields and child installer configurations.


## 0.2.175 — 2026-12-29

## Changes

- **selfservice-status**: Platforms configured without tenancy no longer incorrectly report an unresolved read error.
- **gate-writer**: Added the chart to the release list.
- **Validation**: Lint checks now fail if a chart is not named in the release list.
- Consolidated existing changelog fragments under version 0.2.175.


## 0.2.173 — 2026-12-25

## Changes

- Incidents no longer close prematurely on child platforms that do not have assistants configured.
- OpenStack status fields on child platforms now correctly reflect the OpenStack version.

## Dependencies

- OpenStack updated to 0.3.82 in the child's catalogue.
- Cost check updated to run against core-provider 2.13.192.


## 0.2.172 — 2026-12-24

### Breaking
*   `trial-reaper`: `blockOverLimit` and `tearDownExpired` configuration values must be booleans; string values are refused.
*   `break-glass`: Authentication Role in the credentials namespace no longer includes `delete` permission (get/create only).
*   `child-agent-gateway`: Database tool access restricted to administrator groups.

### Changes
*   `trial-reaper`: Credit notices at 80% and 100% USD usage operate independently of blocking.
*   `blueprint-rollout`: Install decisions require second factor; approval level keys exposed in read-only settings.
*   `clean-up-check`: New check reports policies missing their schedule.
*   `backup-copier`/`restore-check`: Retry store refusals for 15 seconds; added network rules for Keycloak copy.
*   `user-layouts`: Layout access creation and removal separated by policy.
*   `llm key`: Permissions added for outside models/speech; namespace UID included in metadata.
*   `child platform`: Platform key names StorageClass for new volumes; network rules for assistants.
*   `tenant-onboarding`: Owner's name on namespace managed strictly by onboarding policy.
*   `CI`: Workflow concurrency cancels older PR runs on new push.
*   `docs`: Corrections on kind/install steps, etcd backup, and plain wording for restore/break-glass.
*   Pinned `core-provider` to 2.13.187.


## 0.2.171 — 2026-12-23

### Breaking
*   **trial-reaper:** Requires `trial.defaultPlan` and `trial.durationHours` values (no defaults). The `tenant-onboarding` ConfigMap must exist. Session Secrets are stripped instead of deleted at trial end.
*   **blueprint-rollout:** Approving or rejecting blueprint versions now requires second factor authentication. Delegated credentials cannot make decisions. Writes changing more than 200 blueprints are refused.
*   **restore-check:** Requires age limit configuration for audit and billing backups.
*   **child-sso-federation:** Pinned to 0.4.1. Existing children with OpenStack sign-in restart once due to release order change.

### Fixes
*   **GitHub Token:** Tenant copies of GitHub installation tokens are re-read every 5 minutes to prevent 401 errors caused by expiration mismatches.
*   **HyperDX:** Usage statistics are no longer sent to the vendor in customer platforms.
*   **Tag Properties:** Wiring no longer depends on the published key list, preventing tenant control plane restarts when publishing keys.

### Changes
*   **Restore Integrity:** Weekly restore checks now verify audit seal chains, row hashes, and run `CHECK TABLE` on restored PostgreSQL tables.
*   **Tenant Edge:** Strict-Transport-Security policy is rendered based on the `edge-hsts-max-age` platform key. HSTS policy renders only on clusters serving `AgentgatewayPolicy`.
*   **Access Control:** Generated rights follow access state; users with a trial-ledger entry or `identity.krateo.io/access=none` label receive no new rights from onboarding or layout policies.
*   **OpenStack:** Component registered with status fields of its release.
*   **Break-glass:** Controller resource requests set to 128Mi/50m, limited to 256Mi.

### Dependencies
*   Pin `core-provider` to 2.13.186.


## 0.2.170 — 2026-12-22

### Breaking

- **trial-reaper**: Fresh platforms require `trial.defaultPlan` and `trial.durationHours` in the `krateo-system/tenant-onboarding` ConfigMap. Without these, new tenants become trials without an end time.
- **child control plane**: Memory request increased from 256Mi to 3Gi; CPU request increased from 2 to 750m. Cluster capacity planning may need adjustment.
- **audit trail**: Setting the audit switch to `false` now explicitly disables telemetry. Previously, omitting the key kept the existing value.

### Changes and Fixes

- **Tenant Status**: Child installer failure reasons now appear in the tenant status. `childPlatform` readiness no longer reports ready if expected pods are missing.
- **Trial Reaper**:
  - Administrators with groups containing leading slashes (e.g., `/admins`) are no longer incorrectly deleted or forced to re-login.
  - Deletes only specific Session Secrets in the gateway namespace via admission policy.
  - Reads only Secret metadata (uid, annotations) during teardown, not content.
  - Teardown continues even if admission policy refuses a delete.
- **Telemetry**: Child platform components (snowplow, authn, sse-proxy, REST controllers) send traces to the child's collector Service instead of the node address.
- **Blueprints**: Record guard now validates critical actions (rules 30–39). Gate labels refuse DEL, U+2028, and U+2029 characters.
- **Tenancy**: UI text updated to say "organization" where customers are organizations. `krateo.io/display-name` annotation validation enforced on tenant Namespaces.
- **Git Provider**: Parent-only tokens no longer have default permissions; null values handled correctly.

### Dependencies

- Pin core-provider 2.13.184.


## 0.2.169 — 2026-12-22

### Breaking

- **trial-reaper**: Two new required values, `trial.defaultPlan` and `trial.durationHours`, must be set to create the `tenant-onboarding` ConfigMap. Previously, fresh platforms created tenants without a trial end time.
- **break-glass**: The default `view` scope now binds a chart-specific ClusterRole instead of the cluster aggregated `view` role. Scopes that access Secrets must declare `readsSecrets: true`; the render guard refuses aggregated `view`, `edit`, or `admin` roles otherwise.

### Changes

- **blueprint-sandbox**: Approvers can optionally test blueprints with typed values when `valuesGuard.enabled` is set. Values are stored in a ConfigMap per blueprint, guarded by policy, and stamped into test runs.
- **child-platform-profile**: Snowplow and authn services now send telemetry to the child's own collector Service instead of the node address. The CRD declares `otlpEndpoint`.
- **announcements**: The tenant namespace is required without a preset when scope is One tenant. Start and end times are no longer preset. All visible text uses translation keys.
- **ci**: Security workflow updated to 3.12.1.


## 0.2.168 — 2026-12-22

### Breaking

- Child control planes now run on the open-source `vcluster-oss` image (pinned to `0.37.9` by digest). The chart rejects configuration values supported only by the pro image.

### Changes

- CRD generation pins `core-provider` to `2.13.183`, matching the version pinned by the platform installer.
- `crdcheck` image is pinned by its new index digest.
- Test pods now run `busybox httpd` with readiness probes instead of `netcat`, ensuring only ready endpoints are counted.
- Readiness checks no longer read the repository name from the container status.
- Added tests for pro-only keys and telemetry states.


## 0.2.167 — 2026-12-22

### Breaking

*   OpenStack SSO settings are now immutable after tenant creation. `childKrateo.openstackSso.enabled` cannot be toggled on existing instances, and the OpenStack project cannot change while sign-in is enabled.
*   Tenant admission policies now refuse Services with `externalIPs` or `LoadBalancer` type (when an ingress domain is configured).
*   Edge Services now require a namespace; components without one stop the render.

### Changes

*   Edge Services, telemetry collectors, and log shippers now select `vcluster.loft.sh/namespace` to prevent pods from other namespaces in the child cluster from being served as endpoints.
*   The `SelfserviceKrateo` component entry is consolidated into a single tested file attached as a release asset.
*   Restore checks now include a daily light check for ClickHouse backup sets and a "cluster gone" restoration proof where a deleted cluster is restored from MinIO.
*   Component entry status fields are now asserted in the CRD and ready phase during `kind-live` tests.
*   Shared helpers for restore checks and kind tests have been moved to `hack/lib.sh`.


## 0.2.166 — 2026-12-22

### Breaking

- vcluster syncer usage telemetry is now disabled for all children. Existing children will restart their control plane once to apply `vcluster.telemetry.enabled: false`.
- The Keystone image for tenants now defaults to the pinned federation chart (0.3.0) rather than the profile image. Federation tenants may restart to adopt the new image. Existing tenants are unchanged.

### Features

- OpenStack sign-in via the platform Keycloak is now available for listed tenants. Configure `openstack-sso-tenants` to restrict access.
- The assistant agents are now limited to listed tenants via `agents-tenants`. An empty list disables the assistant for all tenants; an absent key changes nothing.
- A weekly restore test for audit and billing ClickHouse backups is available via `restore-check`. It validates backup integrity in a throwaway pod and is off by default.
- NetworkPolicy rules now support `egress.publicInternet` for public stores without published address ranges, excluding private and link-local IPs.

### Fixes

- LLM key upgrade tests now retry connection errors instead of reporting them as key mismatches.
- CI now validates CompositionDefinition charts using the official core-provider `crdcheck`.

### Dependencies

- Pinned `child-sso-federation` to 0.3.0.
- Tests run core-provider version 2.13.182.


## 0.2.165 — 2026-12-22

### Network policy: host API server egress by port alone

The blueprint-sandbox, backup-copy, and tenant-isolation network policies now
match host API server egress by port only, in cases where no stable IP address
can name the endpoint. Previously these policies required an explicit address,
which caused them to fail in environments where the API server address is not
statically known. A dedicated policy rule is used for the tenant-isolation case;
visitor traffic is still restricted to the edge gateway.

New tests cover both standalone and platform-class configurations
(`api_server_egress_test.yaml`, `api_server_egress_platform_test.yaml`).

### LLM client key: one Secret, one key for the life of the composition

The host Secret `<cluster>-llm-client` is now rendered with the key it already
holds, and survives toggling the agents off. Previously, switching agents off
deleted or emptied the Secret, forcing a new key to be generated on the next
enable. The gateway hash Secrets still follow agent lifecycle as before. Key
rotation is unchanged.

Snapshots and kind scripts are updated to match.

### Fix: announcements scoped to one blueprint's page

Announcements are now filtered to the blueprint they belong to when displayed on
a blueprint page. Added the `announcements-blueprint` RESTAction and an optional
`spec.blueprintNamespace` field (applied by both the RESTAction and the
`announcements-service`). `blueprintNamespace` without `blueprint` is refused.

### Test tooling: unit tests refuse empty or missing snapshots

The snapshot test runner now fails explicitly when a snapshot file is empty or
absent, rather than silently passing. A standalone `check-snapshots.py` script
and `test-check-snapshots.sh` are added to `hack/` for use in CI.

### Kind rehearsal: child vcluster roll (Manual handover and Automatic control)

A new `hack/kind-vcluster-handover-rehearsal.sh` script exercises the
vcluster 0.36.0 → 0.37.9 child upgrade path on a local kind cluster, covering
both the Manual-policy sequence (definition pause, selfservice-krateo and
profile, unpause) and an Automatic-control negative control. Documentation for
the child substrate upgrade path is extended in `docs/child-substrate-upgrade.md`.


## 0.2.164 — 2026-12-21

## 0.2.164

### Breaking

- **`os-interface` and `underlay-mtu` are now required keys** in the `selfservice-platform` ConfigMap when SSO federation is on. There are no defaults. Before upgrading, add `os-interface: internal` and `underlay-mtu: "1460"` to keep the previous behaviour. A missing or invalid key fails the render with a message naming the ConfigMap, the key, and an example.
- **`sets.keycloak.objectStore.endpointURL` is now required** when restore-check is enabled. An empty value no longer implies AWS S3.
- **`childKrateo.serviceDesk.platform.baseUrl` is now required** when a tenant enables the service desk. There is no default Zendesk URL.
- **child-sso-federation 0.2.0 is now the minimum required version.** The profile pins it and the render refuses a federation chart below that version.

### Bug fixes

- **break-glass**: the RBAC binding is now created before the phase is written as `Active`. Previously a consumer could read the `Active` phase and find the binding absent.
- **SSO group sign-in**: when the parent-SSO client's mapper emitted group paths (`groups-full-path: true`), every consumer compared against the bare name and refused child sign-in. All consumers now use a single derived value so the path form is accepted.

### New: backup-copy locked-versions layout

The `locked-versions` layout copies every version of an Object Lock bucket to a write-once destination:

- Each version lands under `objects/<key>/<version id>`, SHA-256 verified on read-back.
- One write-once manifest is written per run; manifests are checkpointed in parts so a stopped run loses nothing it already copied.
- A Kubernetes `coordination.k8s.io` Lease serialises concurrent runs of the same job — a second concurrent run exits with status `concurrent` and writes nothing.
- A `restore` subcommand rebuilds a fresh Object Lock bucket from the manifests, re-applying each version's lock mode, retain-until date, and legal hold. Resumable via `RESTORE_RESUME=true`; partial restores supported with `RESTORE_UNCOVERED=skip`.
- GCS is supported as a destination using `destination.conditionalWrite: gcsGeneration`.

### ExternalSecret `remote.property`

`backup-copy`, `restore-check`, and `git-provider-token` ExternalSecrets now accept an optional `remote.property` field. When set, the template picks that one field from a store entry that holds a JSON object. Unset or empty renders no property (no change to existing behaviour).

### Component pins

- child-sso-federation → 0.2.0
- child installer → 0.3.937
- Collector: explicit empty `tolerations` list
- Tenant portal `KeycloakClient`: registers `post.logout.redirect.uris`


## 0.2.142 — 2026-12-15

## 0.2.142

### Alerts

The `llm-budget-<tenant>` and `llm-unpriced-<tenant>` alert resources now carry an explicit `spec.severity` field. Daily budget alerts are set to **Medium**; unpriced-call alerts are set to **Low**. The values are templated into the existing `llm-budget-alert.yaml` — no CRD or schema change is required, and no existing alert is removed or renamed.

A new helm-unittest suite (`chart/tests/llm_budget_alert_severity_test.yaml`) pins both documents and their severities to prevent regression.


## 0.2.141 — 2026-12-15

## 0.2.141

### Breaking

`child-platform-profile` now **requires** `cdcPool.pages` in values. The field was previously optional but silently fell back to an undersized default (660 Mi/1 Gi, fit for 10 idle members), causing the pages CDC pool to be undersized on most deployments. The CRD now carries `required: [pages]`; deployments that omit this field will fail schema validation. Add an explicit `cdcPool.pages` sizing block to any existing `ChildPlatformProfile` values before upgrading.

---

### Helm-repository chart pinning (blueprint onboarding)

Blueprint rollout and sandbox now accept non-OCI Helm-repository charts pinned by their `.tgz` archive digest (`sha256:<64 hex chars>` in `chart.archiveDigest`), in addition to the existing OCI manifest-digest pin (`chart.digest`). The two pin shapes are mutually exclusive — a record mixing them is refused at admission.

- **Guard rules 27–29** (rollout admission) validate the URL scheme (`https://` only, never `http://`), enforce one pin shape, and check strict SHA-256 format on CREATE and on any pin change.
- **Sandbox request policy** stamps the pin digest of either shape and refuses mixed records.
- **Runner `RepoFetcher`** reads `index.yaml`, confirms the entry digest matches the pin, downloads the `.tgz`, and verifies its SHA-256 before unpacking — the archive is never used if the digest does not match.

### Tenant credit state pushed to child clusters

Each tenant's LLM credit state is now available inside its vcluster as a ConfigMap.

- A new Kyverno `GeneratingPolicy` (`trial-reaper-credit-sync`) maintains a `tenant-credit` ConfigMap in each tenant's host namespace, containing only that tenant's entry from `llm-credit-state`.
- A static `sync.fromHost.configMaps` mapping in the vcluster config (`/tenant-credit → krateo-system/tenant-credit`) syncs that ConfigMap into the child cluster without coupling the vcluster configuration to live credit data.


## 0.2.140 — 2026-12-14

## 0.2.140

### New tenant children require etcd datastore

New child platform profiles must now specify `datastore: etcd`. A CEL validation rule enforces this on create but not on update, so existing sqlite-backed children remain valid and continue to render unchanged. The portal form defaults to etcd; the CRD carries no built-in default. The `crdgen-live.sh` script verifies both create and update paths against a real API server.

### Child installer bumped to 0.3.822

Child installer updated from 0.3.806 to 0.3.822 (aligning with the parent installer tag). This picks up:

- **core-provider 2.13.172 → 2.13.173**: fixes a CPU growth issue in CDC workers that worsened over uptime (core-provider#900).
- **AccessRequestsPage removed from children**: the page is gated on `identityLifecycle`, which children do not run. It is now explicitly excluded from child renders.

### CDC pool sizing now keyed by pool name

`cdcPool` in child templates is now a map keyed by pool name rather than a single entry. This allows CDC pool sizes to be configured independently per named pool.


## 0.2.139 — 2026-12-14

## 0.2.139

### Breaking

- `entryValidationActions` is removed from the child platform profile's `gatedActions` schema. Any profile that sets this field must be updated to use the per-entry `actions[].validationActions` field instead.

### Gated actions: enforcement and default changes

- `childKrateo.gatedActions.enabled` now defaults to `true`. Previously the field had no explicit default, meaning an omitted key would leave an existing child cluster in whatever state it was already in. Setting it to `false` now explicitly writes `gatedActions: {enabled: false}` into the child installer's `componentValues` (via merge-patch), so the gated-actions template renders nothing and the child cluster has no gated-actions policy applied.

- The child platform profile's `gatedActions` block now carries both a global `validationActions` (set to `[Deny]`) and per-entry `actions[].validationActions`. All 13 of 15 entries inherit `[Deny]`; `admission.vap.write` and `admission.vapbindings.write` remain `[Audit, Warn]` because the API server does not evaluate admission policies against admission-policy objects themselves.


## 0.2.101 — 2026-12-08

## 0.2.101

### Breaking

**`user-layouts` and `tenant-onboarding`: `enabled: false` now fails the render.**
Both charts previously defaulted `enabled` to `false` and rendered zero objects with exit 0. The default is now `true`. Passing `enabled: false` fails the render with an explicit error message directing you to disable the feature at the installer level instead. If you were relying on the silent-no-op behaviour, switch to the installer's feature flag before upgrading.

### Child portal readiness (`selfservice-status`)

`SelfserviceKrateo` was going Ready as soon as the vcluster control plane came up — minutes before the child portal actually served requests. `selfservice-status` gains two new stages that locate the vcluster by composition ID and then check whether its synced frontend, authn, and snowplow pods are all Ready. The composition stays at `Creating` until they are.

This is opt-in: nothing changes until you add the `statusDataTemplate` entry documented in `docs/child-readiness.md`. RBAC grants are scoped to the composition's namespace (Role + RoleBinding, not cluster-wide).

### Blueprint sandbox: verdict Job fails fast on a missing Secret

Previously an adapter-metered verdict Job would stall in `ContainerCreating` / `FailedMount` when its endpoint Secret was absent. The Secret is now mounted as an optional volume; the verdict binary checks for the credential files first and exits 1 immediately if they are missing, logging `credential missing: <secret>/<namespace>`. The Job reaches `Failed` in seconds and write-back records `verdict-unavailable`.

Host-metered verdict Jobs no longer mount the Secret at all.

The verdict Job's hard deadline is now derived from the observation window, runner budgets, and verdict calls rather than the runner deadline plus a grace period.

### Blueprint contract: tested-contract key semantics tightened

- **Unstamped runs remove the key.** Write-back now issues a JSON-patch `remove` for `<bp>.tested-contract` when the run namespace is not contract-stamped (idempotent; only issued when the key is present). Key semantics are now: absent = last run was unstamped; empty string = last stamped run failed; `v2` = last stamped run passed.
- **Registration policy checks the record only.** The registration policy no longer reads `tested-contract` or the rollout ConfigMap. The contract proof is enforced at approval time only, so a `contract.version` opt-in added after approval does not require re-approval to remain editable.
- **Migration runbook step 3 classifies non-human tenants.** `verify-identity-keys` previously failed on service-account and system-identity Secrets. It now classifies them as `UNPROVABLE` or `SKIP` and does not count them as failures; only in-group tenants with missing or mismatched keys still fail.
- **`install:contract:unknown` wording.** The message no longer references logs that approvers cannot read.

### Live kind-l3 test suite

The CI matrix now includes a full live run (`kind-l3`) against the real runner image (built from `blueprint-sandbox-runner/Dockerfile`, loaded into kind, never pushed). It covers host-metered pass, adapter-metered pass, never-Ready failure, preflight refusal, missing-Secret verdict failure, and the blueprint contract cases (refused descriptor, conforming, missing). Each case is torn down and asserted clean.


## 0.2.100 — 2026-12-08

## 0.2.100

### blueprint-contract: `record.enabled` toggle

`record.enabled` (default `true`) has been added to `blueprint-contract`. When set to `false`, the registration policy skips the record lookup and all record-side checks (missing record, URL, version), still evaluates the descriptor, and grants no read on the record namespace. This supports clusters whose records live in a different cluster.

### blueprint-rollout: `contract.version` opt-in on records

The record guard now accepts a `contract.version` field on CREATE and on later UPDATE. The only legal values are absent or `"v2"` (rule 26); any other value is refused. Setting or clearing `contract.version` does not count as a submission or approval and does not invalidate an existing one. Test cases covering `contract.version` being set and removed on an already-approved record are included.

### Child installer pin bumped to 0.3.754; values validated against schema

The previously shipped pin (0.3.738) was below the 0.3.751 minimum required by `childKrateo.blueprintRollout`, so enabling the rollout switch with shipped defaults caused a render failure. Rollout tests override the version, so none caught this. The pin is now 0.3.754. A new CI step validates rendered child installer values for six render shapes against the pinned chart's `values.schema.json`. Note: `childKrateo.telemetryGateway` sets a key not declared by any released installer version; this is documented as a known limit and is off by default.


## 0.2.99 — 2026-12-08

## 0.2.99

### New chart: blueprint-contract

A new `blueprint-contract` platform chart ships two Kyverno `ValidatingPolicy` resources in Audit mode:

- **`krateo-blueprint-descriptor`** — validates any ConfigMap labelled `krateo.io/blueprint-descriptor=true` whose `blueprintContract.yaml` key holds the blueprint contract (one contract key and version, all required sections, role mappings onto known roles, a ticket queue, and well-formed usage metrics).
- **`krateo-blueprint-contract-registration`** — validates `CompositionDefinition` resources labelled `krateo.io/blueprint-contract=true` by locating the `<name>-blueprint-descriptor` ConfigMap, applying the descriptor rules, and verifying that `spec.chart` matches the blueprint record's `chart.url`/`chart.version`.

Both policies use `objectSelector` and `namespaceSelector` on their webhooks so Kyverno is not called for unrelated ConfigMaps or CompositionDefinitions. The chart includes aggregated read-only `ClusterRole`s for Kyverno's admission and reports controllers (opt out with `rbac.aggregateToKyverno: false`) and ships with 49 Kyverno CLI cases and helm unittest coverage. The `descriptorNamespaces` value scopes RBAC and webhook matching to specific namespaces.

### Webhook blast-radius fix: blueprint-sandbox and blueprint-rollout

Both guards are `failurePolicy: Fail`. Their generated webhooks previously matched far more than intended — every Namespace write in the cluster (sandbox guard) and any ConfigMap named `blueprint-rollout` in any namespace (rollout guard). When Kyverno was unavailable, this refused unrelated operations including tenant onboarding and the trial reaper.

Webhooks are now scoped:
- `blueprint-sandbox`: a `matchCondition` that mirrors the protected-namespace predicate exactly, covering look-alikes by label/annotation and stamp removals.
- `blueprint-rollout`: a `namespaceSelector` on `config.namespace` and a `matchCondition` on the ConfigMap name.

`blueprint-rollout` also creates the guarded ConfigMap on install (`createConfig: true` by default, retained on uninstall). A live CI job (`blueprint-rollout/hack/kind-scope.sh`) now asserts that out-of-scope writes succeed during a simulated Kyverno outage.

### Security fix: blueprint-sandbox-runner

`LoadCreds` now opens the Secret mount with `os.OpenRoot` and reads each key through the root handle, preventing key reads from escaping the mounted directory. `helm.sh/helm/v3` is bumped to v3.22.2, which replaces the unmaintained `golang.org/x/crypto/openpgp` with `ProtonMail/go-crypto`.

### Tenant-onboarding

Kind-based end-to-end test added for the runbook that covers hand-over from `tenant-namespace-on-login`. No chart changes.

### Docs

Clarified that `chart.usage` comes from `blueprintContract.usage.metrics[]` in the chart's default values (not a `Chart.yaml` annotation), and that `chart.metering` records written before the field exists bill as `host` until the blueprint is resubmitted.


## 0.2.44 — 2026-10-21

## 0.2.44

### Platform settings ConfigMap + generated LLM client key (#83)

Tenants no longer need to carry platform-level secrets or know platform topology details in their CR. Every template now calls `selfservice-krateo.applyPlatform` first, which merges keys from the `<parentBrokerNamespace>/selfservice-platform` ConfigMap over the tenant CR. When the ConfigMap is present, it wins for:

- `ingress.domain`, `ingress.issuer`, `ingress.class`
- `llm-gateway-url`
- `agents-enabled`, `sso-federation`
- `registry-pull-secret`
- `tenant-isolation` (JSON-merged over `tenantIsolation`)

**If you maintain a `selfservice-platform` ConfigMap**, its values now override whatever the tenant CR contains. Tenants can still edit their CR, but platform keys take precedence.

**LLM client key generation**: `childKrateo.agents.clientKey` may now be left empty. A 48-character key is auto-generated and stored in a Secret named `<instanceName>-llm-client` in the host namespace. The key is reused on subsequent reconciliations via lookup. An explicit key in the CR still bypasses generation.

**SSO edge routes** (keycloak, keystone, horizon, sso-bridge) are now rendered only when `ssoFederation` is enabled. Previously they were always emitted, producing routes that pointed nowhere.

### Files changed

`chart/templates/_helpers.tpl`, `chart/templates/ingress.yaml`, `chart/templates/networkpolicy.yaml`, `chart/templates/vcluster.yaml`, `chart/values.schema.json`, `chart/values.yaml`, `docs/configuration.md`


## 0.2.43 — 2026-10-21

## 0.2.43

### Bug fixes

- **Edge gateway: portal had no healthy backends** — the tenant edge's frontend alias Service was selecting on `app.kubernetes.io/name=krateo-frontend`, but the frontend pod deployed by installer 0.3.429's frontend chart carries the label `app.kubernetes.io/name=frontend`. This label mismatch left the portal hostname with no endpoints, resulting in failed requests. The selector in `chart/templates/ingress.yaml` is now corrected to match the actual pod label. The `authn`, `snowplow`, and `krateo-sse-proxy` aliases were already correct and are unchanged.


## 0.2.42 — 2026-10-21

## 0.2.42

### Fixes

**Tenant edge Gateway could not reach the agentgateway xDS controller** — when `childKrateo.ingress.domain` is set, the tenant gets its own Gateway whose agentgateway proxy needs to pull config over xDS from `agentgateway.krateo-system:9978`. The full isolation policy introduced in 0.2.33 only allowed the parent gateway's pods in `krateo-system`, so the edge proxy was never configured.

A new `tenantIsolation.edgeControlPlane` egress rule is now added to the NetworkPolicy, permitting TCP 9978 to pods labelled `app.kubernetes.io/name=agentgateway` in `krateo-system`. The rule is only rendered when `ingress.domain` is set; installations without a custom domain are unaffected.

**Files changed:** `chart/templates/networkpolicy.yaml`, `chart/values.schema.json`, `chart/values.yaml`


## 0.2.41 — 2026-10-21

## 0.2.41

### Bug fixes

**Fresh child Autopilot agent never came up unattended** — kagent (0.10.1) does not retry an Agent whose referenced sub-agent did not yet exist at creation time. Because the Autopilot agent and the agents it calls are all created in the same release, every new child hit this: the Autopilot agent stayed `Accepted=False` indefinitely and required a manual `kagent-controller` restart. Both children on the GKE demo were affected.

A new CronJob (`childKrateo.agents.kagentSettle`) is now delivered into each child cluster (runs every 3 minutes, `alpine/k8s:1.36.5`, non-root, read-only rootfs, Role scoped to reading kagent Agent/MCPServer/ModelConfig objects and patching the `kagent-controller` Deployment). When an Agent is stuck on a `"<Kind>.kagent.dev <name> not found"` error and that object now exists, the job restarts `kagent-controller` once. A genuinely missing reference is left alone, preventing restart loops.

The workaround is enabled by default when `agents` is enabled, and absent when agents are disabled or the feature flag is off. Remove once [kagent-dev/kagent#2599](upstream) is fixed.

**Files changed:** `chart/templates/_kagent-settle.tpl` (new), `chart/templates/vcluster.yaml`, `chart/values.schema.json`, `chart/values.yaml`.


## 0.2.40 — 2026-10-20

## 0.2.40

### Trial and plan source moved to `krateo-system` ConfigMaps

The trust anchor for trial and plan resolution moves from tenant namespace annotations
to three ConfigMaps in `krateo-system`:

- **`tenant-onboarding`** (written by the SaaS installer): `default-llm-plan`,
  `trial-duration-hours`.
- **`tenant-plans`**: per-tenant overrides keyed by namespace — `trial` or `standard`.
- **`trial-ledger`**: tenants whose trial has expired, written by the reaper.

**Why the change:** namespace annotations cannot be used as a trust anchor when Kyverno's
`tenant-namespace-on-login` policy is in play — it holds `synchronize: true` and rewrites
namespace metadata on every sync, stripping any annotation added by another policy.
Tenants cannot read or write these ConfigMaps, and Kyverno owns none of them.

### Plan precedence (new rules)

**trial-reaper:** namespace annotation → `tenant-plans` → `tenant-onboarding` default → `trial`

**selfservice-krateo:** namespace annotation → `tenant-plans` → `tenant-onboarding` default;
when `tenant-onboarding` exists the tenant-editable CR value is ignored entirely (an empty
default is treated as `trial`).

### Re-login loophole closed

Before deleting `<ns>-clientconfig`, the reaper records the tenant in `trial-ledger`. Any
namespace already in the ledger is torn down on the next pass regardless of its deadline,
preventing authn from restoring access by recreating the ClientConfig on re-login.

### trial-reaper Role change

The reaper's Role gains `configmaps` `get`/`create`/`patch` in the gateway namespace to
read and update the new ConfigMaps.

### Files changed

`chart/templates/vcluster.yaml`, `chart/values.schema.json`, `chart/values.yaml`,
`docs/trial-lifecycle.md`, `trial-reaper/files/trial-reaper.sh`,
`trial-reaper/files/trial-teardown.sh`, `trial-reaper/templates/reaper.yaml`


## 0.2.39 — 2026-10-20

## 0.2.39

### Bug Fixes

- **trial-reaper:** Fixed a bug in `trial-teardown.sh` where the tenant-namespace guard combined a name argument with a label selector (`kubectl get namespace <name> -l <label>`), which kubectl rejects outright. Any label-qualified tenant namespace (e.g. one carrying `krateo.io/tenant=true` but not prefixed with `tenant-`) would fail the guard on every reaper pass and never be torn down. The fix lists namespaces by label and matches the name from the results instead. The old behaviour failed safe — nothing was deleted incorrectly — but expired trials were silently skipped.


## 0.2.38 — 2026-10-20

## 0.2.38

### Security fixes

**Tenants could bypass trial expiry and escalate LLM credit plan** — two privilege-escalation paths closed:

- A tenant with write access to their own `SelfserviceKrateo` CR could remove the `trial.krateo.io/duration-hours` annotation and never expire. Trial duration is now anchored to the **tenant namespace** annotation (`duration-hours`), which is cluster-scoped and therefore beyond tenant reach. CR-level annotations are ignored by the reaper.
- Since 0.2.32, `childKrateo.agents.plan: standard` in the CR allowed a tenant to claim a larger LLM credit. The client key's plan is now resolved from the namespace annotation `llm.krateo.io/plan` (via Helm lookup; the CDC can read namespaces), overriding the tenant-editable CR field.

### trial-reaper changes

- Teardown sequence tightened: revoke every child's key → delete every `SelfserviceKrateo` → drain by label → revoke again → delete `<ns>-clientconfig` (prevents Kyverno regenerating the namespace and ends portal login) → delete PVCs → delete namespace.
- Reaper now qualifies a namespace as a trial by `krateo.io/tenant=true` label **or** the `tenant-` prefix; platform namespaces are refused. Real tenant namespaces (named after the user, not `tenant-*`) are handled correctly.
- Dry-run mode remains the default.

### Documentation

- `docs/trial-lifecycle.md` updated to reflect the hardened teardown sequence and the namespace-anchored expiry model.

### Files changed

`chart/templates/vcluster.yaml`, `chart/values.yaml`, `chart/values.schema.json`, `trial-reaper/files/trial-reaper.sh`, `trial-reaper/files/trial-teardown.sh`, `trial-reaper/templates/reaper.yaml`, `trial-reaper/values.yaml`, `trial-reaper/values.schema.json`, `docs/trial-lifecycle.md`


## 0.2.37 — 2026-10-20

## 0.2.37

### Trial reaper rewritten as a platform singleton chart

The per-tenant `trial.reaper` block in `selfservice-krateo` was broken in multiple ways and has been replaced by a new standalone `trial-reaper` chart that runs once per platform rather than once per tenant.

**What was wrong with the old reaper:**

- The image (`ghcr.io/krateo-blueprints/kubectl-python:latest`) does not exist; preflight skips `:latest` tags so CI never caught this — the reaper would fail at pod start.
- Both scripts open with `${KUBECONFIG:?}` but the template set `KUBECONFIG=""`, so every run exited immediately without doing anything.
- `dryRun: true` rendered the string `"true"`, but the scripts only honoured `"1"`, meaning a reaper configured as dry-run would have actually torn down live trials.
- Teardown deleted the Vcluster CR, which the `SelfserviceKrateo` composition immediately recreates, rather than deleting the `SelfserviceKrateo` itself.
- The client-key Secret was never passed, so the credential-revocation step was always skipped.
- Every tenant ran its own reaper with cluster-wide delete rights and a colliding `ClusterRole` name.

**What the new chart does:**

- Runs as a single platform-level chart (`trial-reaper/`), not per-tenant.
- Uses a pinned image (`docker.io/alpine/k8s:1.36.5`); schema rejects `:latest`; preflight resolves the digest.
- Uses in-cluster `kubectl` when `KUBECONFIG` is unset.
- Dry run is **on by default** (`1`/`true`/`yes` all accepted).
- Refuses to act on trials outside `tenant-*` namespaces.
- Correct teardown order: derive `clusterName`, revoke `<cluster>-llm-client-key`, delete the `SelfserviceKrateo` CR, wait for CR gone and 0 pods by label, re-revoke the key, reap PVCs, delete the namespace, verify.
- RBAC scoped: cluster-wide only for `selfservicekrateoes`, `pods`, `pvcs`, and `namespaces`; Secrets access via a `Role` in the gateway namespace only.

**Removed:** `chart/files/trial-reaper.sh`, `chart/files/trial-teardown.sh`, `hack/trial-reaper.sh`, `hack/trial-teardown.sh`, and the `trial.reaper` values block from `chart/values.yaml`.

`docs/trial-lifecycle.md` has been rewritten to reflect the new lifecycle.


## 0.2.36 — 2026-10-20

## 0.2.36

### Breaking

**`childKrateo.nodes.mode` default changed from `real` to `fake`.**

Existing deployments that rely on the default `real` mode will now expose fake node data to tenants after upgrading. To restore the previous behaviour, explicitly set `childKrateo.nodes.mode: real` in your values.

### Changes

- **Fake node mode is now the default.** Tenants no longer see external IPs, host kernel/OS details, or cloud-provider node labels (e.g. the 34 GKE labels a real node carries). Instead, tenants see 6 generic labels and generated capacity values. Only node names remain real. This closes the T4 node-exposure finding.

  The `real` mode remains available by setting `childKrateo.nodes.mode: real` per CR. When the default takes effect, `nodes.enabled` renders as `false` in the child chart.

  Validated on the demo cluster: full nested Krateo install (30 compositions) and LLM Autopilot queries that list nodes completed successfully under fake mode.

**Files changed:** `chart/values.yaml`, `chart/values.schema.json`


## 0.2.35 — 2026-10-20

## 0.2.35

### Per-tenant fake-node mode

Adds `childKrateo.nodes.mode` to control how the child vcluster surfaces nodes to tenants.

- **`real`** (default, unchanged) — existing behaviour; vcluster syncs real nodes from the host.
- **`fake`** — sets `sync.fromHost.nodes.enabled: false` in the child vcluster config, causing vcluster OSS to generate fake nodes. Only the node name comes from the host; addresses, labels, capacity, and OS metadata are synthesised. This closes information that real-node sync currently leaks to tenants (verified: real external IPs, kernel/OS version, all 34 node labels; internal IPs were already masked by vcluster).

The default remains `real` until a test child confirms nested Krateo + Autopilot function correctly on fake nodes. An invalid value for `mode` is rejected at render time. Real-mode output is byte-identical to 0.2.34; fake mode changes only the nodes block.

**Files changed:** `chart/templates/vcluster.yaml`, `chart/values.schema.json`, `chart/values.yaml` (+34 lines, no deletions).


## 0.2.34 — 2026-10-20

## 0.2.34

### Bug fix

**DNS resolution broken under full isolation on GKE (NodeLocal DNSCache)**

The full-isolation `NetworkPolicy` introduced in 0.2.33 timed out all DNS lookups from tenant pods on GKE clusters running Calico. GKE's NodeLocal DNSCache answers the `kube-dns` Service IP directly on the node's host network without DNAT, so the `kube-system` pod selector in the egress rule never matched and every name resolution failed. Internet egress and the LLM broker failed by hostname while raw-IP targets still worked.

**Fix:** a new `tenantIsolation.dnsCIDRs` value accepts one or more DNS addresses (e.g. the NodeLocal DNSCache address `169.254.20.10`) and adds them to the DNS egress rule on port 53 only. Legacy mode (isolation disabled) is unchanged.

**Files changed:** `chart/templates/networkpolicy.yaml`, `chart/values.yaml`, `chart/values.schema.json`

### Action required

If you run GKE with NodeLocal DNSCache and have `tenantIsolation` enabled, set `tenantIsolation.dnsCIDRs` to the node-local DNS address (typically `169.254.20.10`) after upgrading, or tenant pods will continue to lose DNS.


## 0.2.33 — 2026-10-20

## 0.2.33

### Tenant network isolation — full ingress + egress (T4)

The previous NetworkPolicy was ingress-only. That had two problems:

- **LoadBalancer-exposed tenants broke** when the policy was enforced: external clients and health checks are not pod sources, so they were refused.
- **Egress was entirely open**, meaning a tenant pod could reach the parent cluster's `krateo-system` internals and node ports.

This release rewrites the policy to full isolation when `tenantIsolation.podCIDRs` is set:

**Ingress** — allows traffic from the tenant's own namespace, any explicitly listed `allowedNamespaces`, and all non-pod sources (i.e. `0.0.0.0/0` minus pod and service CIDRs). External LoadBalancer traffic and health checks continue to work; other tenants' pods are refused.

**Egress** — allows the tenant's own namespace, `kube-system` DNS, the parent gateway pods (LLM broker and parent hostnames), the API server on port 443 (needed by the vcluster syncer), and the broader internet (`0.0.0.0/0` minus pod, service, and node CIDRs).

**Backward compatibility:** leaving `podCIDRs` empty preserves the old ingress-only behaviour; the rendered manifest is byte-identical to the previous policy.

**New values** (all under `tenantIsolation`): `podCIDRs`, `serviceCIDRs`, `nodeCIDRs`, `apiServerCIDRs`, `parentGateway`.

**Requirement:** the cluster must enforce NetworkPolicy (e.g. Calico, Cilium, GKE Dataplane V2).

Files changed: `chart/templates/networkpolicy.yaml`, `chart/values.schema.json`, `chart/values.yaml`.


## 0.2.31 — 2026-10-20

## 0.2.31

### Agent fleet registry credential for child Autopilot

Child clusters with `agents.enabled` previously registered every agent CompositionDefinition but all chart pulls failed because no credential was available for the private `ghcr.io/krateo-agentiko` registry, leaving Autopilot permanently unstarted.

A new opt-in field `childKrateo.agents.registryPull.secretName` names a Secret in the **parent** cluster that holds a scoped read token. At render time the blueprint:

1. Copies the token into the child cluster as `agentiko-registry-pull`.
2. Passes the child installer a `registryAuth.registries[]` entry scoped to the agentiko registry only — the token is never presented to other chart sources.

Behaviour when `secretName` is empty is unchanged. A named but absent or keyless Secret fails the render with a clear error.

**Security note:** the tenant admin is cluster-admin in the child and can read the token. Use a dedicated, revocable `read:packages`-only token — never a broad credential.

Files changed: `chart/templates/vcluster.yaml`, `chart/values.schema.json`, `chart/values.yaml`.


## 0.2.30 — 2026-10-20

## 0.2.30

### Bug Fixes

- **vcluster**: Removed `componentValues.portal.tenant` from the child installer values. Installer 0.3.429 (introduced in 0.2.28) sets `additionalProperties: false` on `componentValues.portal` and has no `tenant` key, causing every child init-helm install to fail with `additional properties 'tenant' not allowed`. This prevented any Krateo from actually installing inside a child cluster despite the control plane appearing healthy.


## 0.2.29 — 2026-10-20

## 0.2.29

### Bug Fix: vCluster crash-loop on unlicensed clusters

Removes the `patches:` list from `vcluster.sync.fromHost.nodes` in `chart/values.yaml`.

The T4 host-node identity redaction added in 0.2.28 used `vcluster.sync.fromHost.nodes.patches`, which is a vCluster Pro feature (`vcp-distro-translate-patches`). On clusters without a Pro license the vCluster syncer crash-loops at startup with:

> you are trying to use a vCluster pro feature 'Translate Patches' … not available in the open source vcluster

This prevented the control plane from reaching Ready, blocking all child provisioning. The bug was first exposed by the initial live instantiation on a non-Pro cluster (tenant-acme, 0.2.28); the configuration had never actually run before that point.

The `clearImageStatus` setting and node-sync wiring from 0.2.28 are preserved. All other changes from 0.2.28 (agents/modelRoute) are intact.

**Note:** if you need host-node identity redaction, it requires a vCluster Pro license Secret (`<namespace>/vcluster-platform-api-key`). Without it, restoring the `patches:` block will cause the crash-loop to recur.


## 0.2.28 — 2026-10-19

## 0.2.28

### Child coreAgents fleet with parent-brokered LLM routing (opt-in)

A new `childKrateo.agents` block provisions the coreAgents fleet inside a child cluster and routes all of its model traffic through the **parent** platform's agentgateway LLM broker (OpenAI wire format). The child holds no cloud credential; it presents a per-tenant client key that the parent's `llm-client-keys` policy accepts. The parent translates OpenAI → Vertex and meters each tenant's token spend centrally. The child-side raw key is seeded inside vcluster init manifests; deleting the SelfserviceKrateo CR (Helm uninstall) revokes the key automatically.

**Default: disabled.** When `childKrateo.agents.enabled` is false the render is byte-identical to 0.2.27 — no LLM egress, no coreAgents.

Also bumps `childKrateo.installer.version` from 0.3.39 → **0.3.429** to match the GKE demo parent.

### Trial lifecycle: automated expiry reaper (validated live)

A new reaper Deployment runs a continuous reconcile loop. `expiresAt` is derived from `creationTimestamp` + the `duration-hours` annotation (immutable by construction, no stamp-once race). Expired trials receive the credential-first ordered teardown. Scripts are mounted from a ConfigMap; no bespoke image required.

### Credential-first trial teardown (validated live)

An ordered teardown sequence: revoke the T2 gateway credit first (a copied token otherwise outlives the child), then delete the Vcluster CR, retained PVCs, DNS (guarded), and host namespace. Verification uses the `vcluster.loft.sh/managed-by` label — not the tenant name — because vcluster hash-truncates synced pod names past 63 chars, making name-based checks silently incomplete (proved live: name-grep found 40 pods; label found 103).

### T4 hardening: host-node identity redaction + tenant-isolation NetworkPolicy

**Host-node redaction** (render-verified, not yet live-validated): `sync.fromHost.nodes.patches` drops `status.addresses[ExternalIP]`, strips GKE/topology/instance-type labels, and blanks `kernelVersion`/`osImage`. Scheduling capacity is untouched.

**Tenant isolation**: a new `templates/networkpolicy.yaml` renders a default-deny-ingress NetworkPolicy per child host namespace, allowing only intra-namespace traffic plus `tenantIsolation.allowedNamespaces` (default: `krateo-system`). Egress is left open.

Image-enumeration leak from the prior hostile-tenant review is closed (`clearImageStatus: true`).

### Fixes

- **Teardown docs**: with ingress-blueprint 0.10.0 `external-dns policy=sync` deletes records automatically when the Vcluster CR is removed. STEP 4 previously claimed external-dns was upsert-only and never deleted — that was false and would mislead operators into thinking every teardown leaks DNS.
- **CI secrets across org boundary**: `secrets: inherit` does not propagate across GitHub organisation boundaries. The release-notes workflow now passes secrets explicitly; previously `HAVE_CRED` was silently false and every step was skipped while the job still reported success.

### Docs

- `docs/hostile-tenant-review.md`: full findings from the live T4 review (credential and workload boundaries hold; residual items addressed above).
- `docs/hostname-flattening-p04a.md`: design for flattening child hostnames from `svc.<tenant>.<domain>` to `svc-<tenant>.<domain>` to allow one shared wildcard certificate. **Not yet implemented.**
- `docs/trial-lifecycle.md`: end-to-end trial lifecycle reference.


