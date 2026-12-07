## 0.17.0 — 2026-12-07

## 0.17.0

### New resource: KeycloakClientEnablement

A new `KeycloakClientEnablement` CR lets a decider flip the `enabled` flag on an existing Keycloak client without needing `view-clients` or `manage-clients` permission (which would expose every confidential client's secret). The intended use case is approving anonymously self-registered MCP clients that the realm chart's `agentRegistration` policies create in a disabled state.

The resource supports `findby` (by `clientId`), get, and update on `/admin/realms/{realm}/clients`. It does **not** create or delete clients. The update body is intentionally minimal — `clientId` and `enabled` only — so every other client field round-trips unchanged. Status mirrors `name`, `redirectUris`, `defaultClientScopes`, and `optionalClientScopes`; no secret is exposed.

Note: `status.name` is absent for clients that have no `name` set in Keycloak (the `client_name` attribute from an OpenClaw registration maps to `name`).

A sample manifest is at `samples/30-client-enablement.yaml`.

### CI

- Pinned `release-oci` and `release-notes` workflows to 3.8.0 (adds announce-feed/Slack failure reporting, stops marking the run red on fallback).

### Maintenance

- CODEOWNERS now names the maintainers team rather than three individual logins.


## 0.16.1 — 2026-12-01

### 0.16.1

#### Fixes and documentation

- **`KeycloakClientRegistrationPolicy` with all-`[]` fields now documented as requiring oasgen-provider ≥ 0.93.0.** On 0.92.0, a single-key policy set to `[]` entered `DriftNotConverging` after repeated reconcile attempts; on 0.93.0 it reaches `Ready=True` with zero updates. The chart floor remains ≥ 0.91.1; upgrade oasgen-provider if you observe this drift pattern. (#79)

#### CI and repository maintenance

- Switched the release pipeline from the repo-local `release-tag.yaml` to the shared `release-oci` 3.5.1 workflow (blueprints channel). `compositiondefinition.yaml` now lives beside `Chart.yaml` as required by that workflow; `hack/check-chart-push.py` is removed. (#87)
- Added `retracted-versions.yaml` listing chart versions the installer's retraction gate must not pin. (#85)
- Renamed the `CHARTS_PUBLISH_TOKEN` secret reference to `PACKAGES_TOKEN` to match the renamed org secret. (#86)
- Bumped shared CI workflows (`chart-push`, `release-notes`, `security`, `publish-chart`, `pinned-uses`) to current versions. (#80–84)
- Added `LICENSE` and aligned repository identity metadata to the krateo-blueprints repository standard (R1, R6). (#77, #78)


