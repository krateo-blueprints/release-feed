## 0.24.0 — 2027-01-02

## 0.24.0

### Changes

*   Removed the `keycloak-operator-view` RoleBinding from the `keycloak-operator` chart. The operator previously requested unused permissions from the cluster's built-in `view` role.
*   Added a validation check to ensure all RoleBindings defined by the chart reference roles provided by the chart.


## 0.23.0 — 2027-01-02

### Database Configuration

Three new keys are available under `db.cloudnativepg`. All are neutral by default.

- `affinity.podAntiAffinityType` and `affinity.topologyKey`: Configure instances to run on different machines, as a preference or a rule.
- `synchronous.dataDurability`: Ensures a write is confirmed only once a standby has received it.
- `primaryUpdateMethod`: Selects restart or switchover when the primary is replaced.

Guidance on figures and selection is in `docs/configuration.md`.

### Documentation

- `docs/api.md` and `README.md` explicitly state constraints regarding what the restore identity must not do.

### Internal Improvements

- Added end-to-end tests and scripts for database instance validation under `hack/e2e/`.
- Updated Helm templates and values schema to support new database configuration options.


## 0.22.0 — 2027-01-01

### Breaking

- Promoting a restored database now requires `db.cloudnativepg.imageName` in values. Promotions without this field are refused to prevent irreversible upgrades to PostgreSQL 19 defaults in CloudNativePG 1.31.
- Upgrading this chart restarts Keycloak once.

### Changes

- Added `keycloak.outgoingHttp.connectTimeoutSeconds` to limit connection time to other services. Default is 5 seconds (0 to 60, 0 = no limit). This renders into the operator's `additionalOptions`. An entry in `keycloak.additionalOptions` takes precedence.
- Added `db.cloudnativepg.serviceAccount` and `db.cloudnativepg.recovery.serviceAccount` to manage database ServiceAccounts. Options are `operator` (default), `existing`, or `create`.
- CloudNativePG 1.31 sets `automountServiceAccountToken: false` on managed accounts. Pods created by operator 1.30 using such accounts will fail to start without a token. Use `existing` (set before update) or `create` to maintain compatibility or enable downgrade paths to operator 1.30. Using `create` to take over an existing account requires `--take-ownership` with plain Helm.


## 0.21.0 — 2027-01-01

### Shutdown handling during rolling updates

Keycloak pods now remain reachable for 5 seconds after receiving a stop signal to prevent dropped requests. Previously, pods stopped listening after 1 second while nodes continued sending connections.

Two new configuration keys control this behavior:
- `keycloak.shutdown.delaySeconds` (default: 5)
- `keycloak.shutdown.timeoutSeconds` (default: unset, uses Keycloak's 10 seconds)

The sum of these values must be less than 30 seconds, otherwise rendering fails. Entries in `keycloak.additionalOptions` for `shutdown-delay` or `shutdown-timeout` take precedence. Upgrading to this version restarts Keycloak once.

### Updates

- Keycloak image updated to `26.8.3-0.4.0` (theme 0.4.0); privacy notice link support added, disabled by default.
- Chart icon now served from this repository's commit hash.


## 0.20.1 — 2026-12-29

### Changes

*   Values schema now validates names and Secret keys. Templates quote these text fields, and rendering fails safely if a list or map cannot be written as YAML unchanged, identifying the specific key. Rendered objects remain unchanged.
*   Added self-hosted Keycloak logo assets and attribution documentation for future chart icon use.


## 0.20.0 — 2026-12-26

## Scheduled Backups for Restored Databases

When enabling database recovery via `db.cloudnativepg.recovery.enabled` and `recovery.archive.enabled`, the chart now automatically renders a `ScheduledBackup` for the restored CloudNativePG cluster. This backup schedule uses the configuration defined in `backup.objectStore.scheduledBackup`. No new configuration keys are required.

If `recovery.archive.enabled` is not set, the chart rendering remains unchanged.

## Documentation and Testing

*   **README.md** has been updated with numbered steps for promoting a restored database.
*   Configuration and logging documentation updated.
*   Added end-to-end tests for backup scenarios and object store verification scripts.


## 0.19.0 — 2026-12-26

## Breaking

*   **keycloak-operator:** A second installation in the same cluster is now refused.
*   **keycloak.http.certificate:** Rendering fails for single-instance configurations unless `allowSingleInstance` is set.

## New Configuration Options

*   **Availability:** Added `keycloak.scheduling`, `keycloak.update.strategy`, `keycloak.update.revision`, and `keycloak.podDisruptionBudget`.
*   **Resources:** Configurable limits via `keycloak.resources` and `db.cloudnativepg.resources`.
*   **Internal TLS:** Options added for TLS on internal connections.
*   **Secrets:** `keycloak.additionalOptions[].secret` allows option values to be sourced from a Secret.

## Other Changes

*   Updated Keycloak image includes sign-in pages 0.3.1.
*   Added validation scripts for availability, resources, and network policies.


## 0.18.1 — 2026-12-24

## 0.18.1

### Documentation
- Added a README to the `keycloak-operator` Helm package detailing installation, values, and lifecycle behavior.
- The operator chart grants rights only within the installation namespace.
- Uninstalling the chart preserves the four CRDs and all Keycloak objects.


## 0.18.0 — 2026-12-24

## Private Certificate Authorities for Outgoing Connections

Keycloak now supports trusting private certificate authorities for connections it initiates, such as those to mail servers, LDAP providers, or external sign-in providers.

Configure this via `keycloak.truststores`. The default is an empty list (`[]`), ensuring existing deployments remain unaffected.

*   Each entry requires a unique name and exactly one source: either a ConfigMap or a Secret.
*   Validation rejects conflicting sources, repeated names, or volume names incompatible with the pod.
*   Entries are rendered into `spec.truststores` of the Keycloak Custom Resource.

### Documentation and Verification

*   `README.md` details behavior when a truststore source is missing or changed, and what persists after Composition deletion.
*   `docs/configuration.md` updated with usage examples.
*   A new check script, `hack/check-truststores.py`, validates truststore configurations.


## 0.16.0 — 2026-12-23

## Changes

- Updated Keycloak image to 26.8.3-0.2.2 (theme 0.2.2).
- Extended e2e upgrade tests to validate upgrades from version 0.9.0.
- CI preflight checks now use the shared reference check (3.13.0).
- Updated configuration and log documentation.


## 0.15.0 — 2026-12-22

### Changes

*   **Keycloak Image:** Updated to `26.8.3-0.2.1` (theme `0.2.1`). The set-up email text has changed. Applying this upgrade triggers one Keycloak restart.
*   **Database WAL Storage:** Introduced optional separate volume configuration for the CloudNativePG write-ahead log (`db.cloudnativepg.walStorage`). This feature is off by default.
*   **Documentation:** Added guidance on database volume sizing to the README and updated configuration documentation.


## 0.14.0 — 2026-12-22

## Changes

- Updated Keycloak image to `26.8.3-0.2.0` with theme version `0.2.0`.
- Revised documentation in `docs/configuration.md` and `docs/log.md`.
- Configured release notes workflow to use OVHcloud AI Endpoints.
- Updated helper scripts `hack/check-image.py` and `hack/e2e/image.sh`.


## 0.13.0 — 2026-12-22

## 0.13.0

### Keycloak network policy (`keycloak.networkPolicy`)

New optional `keycloak.networkPolicy.http`, `.https`, and `.management` fields accept standard NetworkPolicy peer lists and are passed through to `spec.networkPolicy` on the Keycloak resource. This lets you restrict which pods may open connections to Keycloak inside the cluster.

**Default behaviour is unchanged** — when these fields are omitted, nothing is rendered and the operator's existing open policy remains in effect.

**Background:** Keycloak trusts the forwarded headers of any client that can reach it. Because Kubernetes NetworkPolicies are additive, a second policy alongside the operator's own would not narrow access; the only effective approach is to constrain the operator's policy directly, which is what this feature enables.

Validation rejects an empty peer combined with an `ipBlock` and a pod selector in the same rule. The feature was tested on kind with live traffic: listed callers connect successfully, unlisted pods in the same namespace and in others are blocked, the database remains reachable, and behaviour is correct after restart, with two Keycloak instances, and after the peer list is cleared.

**Files changed:** Helm values schema, `_helpers.tpl`, `keycloak.yaml` template, `values.yaml`, documentation (`docs/configuration.md`, `docs/api.md`), and new end-to-end workflow and helper scripts.


## 0.12.0 — 2026-12-21

## 0.12.0

### Breaking

**`google.gkeEnvironment: true` is now refused** on `backup.objectStore` and `recovery.source.store`. The chart no longer uses a cloud metadata server or node identity for object-store access. If your values file explicitly set `gkeEnvironment: true`, replace it with explicit credentials — either an S3-compatible key pair or `google.applicationCredentials` via a Secret reference. Setting `gkeEnvironment: false` (the previous default) continues to work without change, so upgrades that simply carry forward old defaults are unaffected.

### Changes

- **Backups: ambient credentials removed.** The object-store configuration now requires explicit credentials in both the backup and recovery-source paths. The validation error message names the two accepted alternatives (`s3` credentials or `google.applicationCredentials`).
- **QUICKSTART: `groups` claim clarification.** Added a note explaining what `full.path` controls on the inline groups mapper, that a Krateo platform install sets `groupsFullPath` for every client via the realm chart, and that all consumers of the groups claim must use the same form. No example values were changed.


## 0.4.3 — 2026-12-07

## 0.4.3

### CI / release pipeline

- **Replaced `release-tag.yaml` with the shared `release-oci` workflow** (repository standard R5). The new `release.yaml` calls `release-oci` 3.6.0 with `index_channel: auto`, publishes both the `keycloak` and `keycloak-operator` charts, and runs the lint preflight and exact-packages check as caller jobs.
- The `CompositionDefinition` manifest was moved from the repo root into `helm/keycloak/` — `release-oci` looks for it in the chart directory or its parent, not the root. The release asset retains the name `compositiondefinition.yaml`.
- Deleted `hack/check-chart-push.py` and its associated lint step; that check is now covered by the shared workflow.

### Maintenance

- Renamed the CI secret reference from `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN` to match the renamed org secret. The old secret still exists, so there is no outage window.
- Added `retracted-versions.yaml` listing chart versions that must not be pinned. The installer's retraction gate will honour this list once the repo is declared in its `retraction-sources.yaml`.
- Added `CODEOWNERS` naming all organisation members; updated to name the maintainers team as code owner (see #37, applied after this tag's window but noted for context).


