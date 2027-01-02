## 0.39.0 — 2027-01-02

### Changes

- Added `auth.externalSecret.controllerServiceAccount` to name the External Secrets controller service account. When configured, the chart permits token creation for the service account of each SecretStore by name. This supports External Secrets installations with `rbac.serviceAccountTokenCreate` set to `false`. The setting is off by default; no resources are rendered unless a name is provided.


## 0.38.0 — 2027-01-02

### Breaking Changes

`KeycloakUser` password credentials now enforce strict validation. You must specify exactly one of `valueSecretRef` (plain value) or `secretDataSecretRef` (with `credentialData`). Configurations providing both or neither are refused. Invalid hashes and empty Secret keys are also rejected before submission.

### Features

`KeycloakUser` resources support setting a password as a ready-made hash from a Secret. Use `secretDataSecretRef` to reference a Secret containing the hash.


## 0.37.0 — 2026-12-29

## 0.37.0

*   Installations can now limit who may add people to chosen groups. This is controlled by the new `admission.membershipWriters` configuration option, which is off by default.
*   Helm chart `values.yaml` and `values.schema.json` updated to support the new setting.
*   Documentation updated in `docs/configuration.md` and `docs/log.md`.


## 0.36.1 — 2026-12-29

### Changes

- **Schema Validation:** The values schema now validates names, namespaces, kinds, Secret keys, API groups, and `keycloak.baseUrl`. The base URL must be provided as a single-line address.
- **Template Quoting:** Text fields are consistently quoted across Helm templates for authentication flows, clients, realms, users, and external secrets.

Rendered Kubernetes objects remain unchanged for valid configurations.


## 0.36.0 — 2026-12-27

## Features

- The `KeycloakClientProfiles` executor `client-uri-fields` setting now supports all client URI fields available in Keycloak 26.8.

## Maintenance

- Added a lint workflow check to validate that the supported URI fields list matches Keycloak's available fields.


## 0.35.1 — 2026-12-26

## Changes

- Error messages for render checks on `caProvider`, `caSecretRef`, and `admission.namespaceSelector` now specify the key, entry number, and required correction.
- Test libraries updated to correctly match conditions and log lines when a second boundary occurs between writes.


## 0.35.0 — 2026-12-26

## Fixed

- **KeycloakGroup reconciliation after external deletion**: If a group managed by a `KeycloakGroup` resource was deleted directly in Keycloak, the provider now correctly recreates it. Previously, the group remained missing despite the Kubernetes resource existing.
- **Group creation payload**: Creation requests (POST /groups) now use `GroupCreateRepresentation`, which excludes the ID field. Existing groups retain their ID in the CRD status.

## Added

- End-to-end tests verifying group recreation after deletion in a real Keycloak instance.
- Validation script `hack/check-group-create-body.py` to ensure creation and representation schemas remain consistent.
- Documentation updates in `docs/log.md`.


## 0.34.0 — 2026-12-25

### Breaking

- The controller's authentication user now requires the right to list `keycloakauthenticationexecutions` cluster-wide. The Helm chart grants this automatically. Users managing RBAC separately must update their policies.

### Authentication Execution Identification

The controller now identifies `KeycloakAuthenticationExecution` entries using the ID in their status, followed by provider and `spec.priority`. This prevents steps belonging to other objects from being mistakenly adopted, modified, or deleted.

- `status.reason` now indicates why an object has no step or why its step does not match the declaration.
- Configuration is written before a step is enabled.
- Priority changes are applied in-place on Keycloak 25.0.0 or later.

### Tests

Added end-to-end tests for execution key logic and configuration analysis. Helm versions are now pinned in every workflow.


## 0.33.0 — 2026-12-24

## TLS for Internal Connections

This release adds optional support for Keycloak servers reached over HTTPS using a private certificate authority. Both new configuration options are off by default; existing deployments without these settings render identically to 0.32.1.

### Configuration

- `auth.externalSecret.caProvider`: Specifies the authority for the token call (type, name, key).
- `keycloak.caSecretRef`: References a Secret holding only the public certificate for delegated kinds through the endpoint Secret.

Generated controllers take the authority from `oasgen-provider` values. Input validation refuses names without keys, non-HTTPS authority URLs, and ineffective settings.

### Documentation and Status

- Documentation updated for the `kc-admin-api` client scope on Keycloak 26.8.2+.
- Clarified effects of writing to a Secret on `KeycloakUser` passwords and when to set `applyOn: create`.
- `RestDefinition` status fields revert to their 0.32.1 state.

### Tests

- Added end-to-end test for internal TLS options.


## 0.32.1 — 2026-12-24

### Added
- Declared the `reason` status field on `KeycloakAuthenticationExecution`.

This change is preparatory for a future version. Nothing in this release writes to the field, and there is no change in runtime behavior.


## 0.32.0 — 2026-12-24

## New Features

*   `KeycloakUserGroupMembership` resources can now bind to an account using `spec.accountId` instead of `spec.username`. Exactly one of these fields must be set. Binding by ID persists through account renames; `status.username` reflects the current account name. Existing resources using `username` continue to behave as before.
*   `KeycloakRealm` resources support `spec.supportedLocales` to manage sign-in page languages. The list is compared as a set. If omitted, the realm retains its existing configuration.
*   `KeycloakAuthenticationExecution` status fields declared to match version 0.31.0.

## Tests and Documentation

*   Step-up e2e tests updated to handle stale lists after deletion events.
*   Documentation updated in `docs/api.md`, `docs/usage.md`, and `README.md`.
*   Helm charts and workflows updated to support new membership and realm features.


## 0.28.1 — 2026-12-24

## Changes

- `KeycloakAuthenticationExecution` assets and templates now declare status fields for version 0.31.0.
- E2E tests updated to verify rivals are removed from the API server before deletion, addressing stale cluster-wide lists in snowplow.
- Documentation updated to reflect required binding steps after restart when handling deleted rivals.


## 0.31.0 — 2026-12-23

### Breaking

*   `KeycloakAuthenticationExecution` now enforces declared `spec.config` strictly. Hand-added config keys are removed and hand-changed values are reverted during update. Compare existing Custom Resources before upgrading.

### Changes

*   `KeycloakAuthenticationExecution` now applies changed config values; previously only missing config was detected.
*   Secrets are excluded from `status.configValues`; names appear in `status.configNotCompared`.
*   `spec.waitFor` for sub-flows waits until completion based on status steps.
*   Documentation updated regarding Secret change detection since `oasgen-provider` 0.65.0.


## 0.30.0 — 2026-12-22

### Features

- Added support for the `editUsernameAllowed` realm setting. This optional configuration controls whether users are permitted to change their own usernames. When managed by the blueprint, manual changes made in the console are reverted to match the declared state.

### Documentation and Tests

- Updated API and log documentation, Helm realm assets, and test scripts to support the new property.


## 0.29.0 — 2026-12-22

### Changes

*   `KeycloakUserGroupMembership` resources now support an optional `expectedUserId` field. This ensures membership is tied to a specific account; if the user name matches a different account ID, the operation fails with a status reason instead of adding the membership.
*   Preflight checks now use the shared reference check workflow (3.13.0) instead of the local `hack/preflight-refs.py` script. This improves detection of images specified as split keys, bare Docker Hub names, or digests.
*   Bump `ci: release-oci` to 3.12.1.


## 0.28.0 — 2026-12-22

### New Resources and Fields

- **KeycloakRealmFlowBinding**: A new kind binds authentication flows (browser, directGrant, resetCredentials) to a realm by alias. It handles drift and rebinds the built-in flow upon deletion.
- **KeycloakRealm.accountTheme**: The `spec.accountTheme` field is now available, mirroring `loginTheme` and `emailTheme`. Omitting it leaves Keycloak's value unchanged.
- **KeycloakIdentityProvider**: Added `postBrokerLoginFlowAlias` support.

### Documentation and Clarifications

- **Groups Claim**: Samples and quickstarts now explain the `full.path` setting and the platform's `groupsFullPath` mapping.
- **Session Limits**: Documentation clarified regarding Keycloak idle session limits. The previously documented 120 s window does not exist in Keycloak 26.6.3 or 26.8.3; sessions end at the 60 s limit.
- **Flow Bindings**: Added documentation on known limits of flow bindings in this version, including behavior during realm deletion.

### CI and Tests

- Moved security, lint-docs, and release-notes workflows to shared CI 3.12.1.
- Expanded test coverage for sign-in scenarios around flow switches, waitFor gates, and subgroup convergence (Ready state reliability on oasgen 1.16.0+).


## 0.21.1 — 2026-12-14

## 0.21.1

### KeycloakUserRealmRoleMapping: self-read grant removed

The `<ns>-<release>-userrealmrolemapping-get-self` ClusterRole and ClusterRoleBinding are no longer created by the chart. The observe RESTAction already receives the full spec in its request extras, so it now reads the declared roles directly from `.spec.roles` there instead of fetching the CR back through the Kubernetes API.

**If you are upgrading from 0.21.0**, the existing get-self ClusterRole and ClusterRoleBinding will be left behind in your cluster. The rehearsal upgrade test confirms they can be deleted safely after the upgrade — the mapping continues to work without them.

### Test improvements

- The e2e suite drops the RBAC control that verified the self-read grant and retains the stability, positive, and spec-edit scenarios.
- A new rehearsal upgrade arm (`ci/realmroles-upgrade.sh`) asserts the grant exists on 0.21.0 and is absent after upgrading to 0.21.1, and that a mapping referencing a missing role still reports the expected reason and recovers.
- Both test harnesses now classify `Ready` samples that carry a non-empty `status.reason`: a `Ready=True` with reason `Available` within 15 s of an "update of external resource" log line is recorded as a known-fail window (oasgen#1282); anything else is a hard failure.

### Docs

The Helm chart description no longer lists individual resource kinds (which had gone stale). It now describes coverage generically and points readers at `values.yaml` `restDefinitions` for the authoritative list.


## 0.18.0 — 2026-12-08

## 0.18.0

### Breaking

**oasgen-provider >= 1.11.0 is now required.** The chart raises its minimum from the previous floor. Clusters running oasgen-provider below 1.11.0 must upgrade it before or alongside this chart; on older versions the admission rules added in this release are silently dropped and the immutability guarantees do not take effect.

**Five resource fields are now immutable after creation.** Kubernetes admission validation (`x-kubernetes-validations`) is applied to the following identifier fields:

| Resource | Field |
|---|---|
| KeycloakRealm | `realm` |
| KeycloakIdentityProvider | `alias` |
| KeycloakRequiredAction | `alias` |
| KeycloakProtocolMapper | `name` |
| KeycloakClientScopeProtocolMapper | `name` |

Attempts to change these fields on existing resources will be rejected at admission. This matches Keycloak's own behaviour: editing a path-addressed identifier creates an orphaned duplicate; editing a protocol mapper name is silently ignored by Keycloak and causes the reconciler to loop.

### Changes

- **Chart**: oasgen-provider dependency is now capped below 2.0.0 in addition to the new 1.11.0 floor. The tested version is recorded as 1.11.0.

- **Hack script**: `hack/check-version-move.sh` is a new read-only diagnostic for verifying a keycloak-config-kog version upgrade on a live cluster. It checks the Helm release version, controller deployments and images, RestDefinition and findby-kind custom resource readiness (two separated reads), and findby events since an edit, with positive controls. It never reads a Secret. Run with `--snapshot` before the upgrade and `--verify` after; exit codes 0/1/2/3 distinguish pass, failure, error, and NOT-EXERCISED so a code path that was not reached cannot silently read as a pass.


## 0.17.2 — 2026-12-07

## 0.17.2

### Bug fixes

**keycloak-config-kog:** `KeycloakUser` resources could report `Ready` while `firstName`, `lastName`, or `email` had never been written to Keycloak. Keycloak omits these fields from `GET /users/{id}` when they are unset, so `rest-dynamic-controller` saw no key to reconcile and silently skipped them. Adding `requirePresentFields` entries for the three paths causes their absence to be treated as drift, so the controller now keeps reconciling until all three values are confirmed present. Measured against Keycloak 26.6.3.


## 0.17.1 — 2026-12-07

## 0.17.1

### Bug fixes

**Four `findBy` query parameters were not mapped in the generated API, causing unfiltered lookups.** `KeycloakClientEnablement` (`clientId`), `KeycloakClientRegistrationPolicy` (`name`), `KeycloakDefaultClientRegistrationPolicy` (`name`), and `KeycloakUser` (`username`) all had their query fields missing from the ResourceDefinition templates. This affected any controller that relied on those verbs to locate an existing resource before reconciling it. The Helm templates for all four resource types now include the explicit `inQuery` mappings that oasgen 1.9.0 requires.

A new lint script (`hack/check-findby-query-mapped.py`) is added to the CI workflow so this class of regression cannot recur silently.

### CI

- Release-notes workflow: `workflow_dispatch` now accepts an `announce` input, so a failed first generation can be re-run and announced without a tag re-push.
- CI workflow pins bumped: `krateo-blueprints/charts` 1.13.2 → 1.15.0, `krateo-platformops/.github` lint-docs 1.0.0 → 3.6.0, security 2.2.0 → 3.6.0.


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


