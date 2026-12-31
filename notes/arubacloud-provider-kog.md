## 0.10.0 — 2026-12-31

### Fixes
*   **HPC Resources:** Fixed an issue where HPC resources never reached the `Ready` state. The provider now locates newly created resources by name, as Aruba's create operation returns only a `monitorUri` instead of an ID.
*   **Name Validation:** Resource names may now end with a dash.

### Configuration
*   **Required Values:** Required values are no longer listed in `values.yaml`. Krateo continues to enforce these requirements.


## 0.9.2 — 2026-12-29

### Fixes

*   An empty namespace now resolves to the installation namespace, restoring behavior from version 0.9.0.
*   Text fields are checked and quoted.
*   Tags are written unchanged or refused.


## 0.9.1 — 2026-12-29

### Breaking
- Empty namespaces are now refused. The `namespace` field must be a valid Kubernetes namespace name.

### Changes
- Text values in templates are now quoted.
- Validation script checks namespace rules and text quoting.


## 0.9.0 — 2026-12-26

### Breaking

- The chart now requires the `name` value with no default. Environments previously relying on the shared default must set `name: demo` (or appropriate name) explicitly. Do not change the name afterwards.
- RestDefinitions now install into the `krateo-system` namespace instead of the current kubectl context namespace. Existing installations in other namespaces require updates (see `docs/usage.md`).

### Fixes

- CloudServer endpoint tokens now refresh automatically every 20 minutes via External Secrets. Previously, tokens expired after one hour, causing deletion failures (401) and continued billing.

### Dependencies

- Updated `oasgen-provider` and `rest-dynamic-controller` to 1.24.0.


## 0.8.0 — 2026-12-24

### Breaking
- Minimum `oasgen-provider` version raised to 1.16.0 (previously 0.52.0).
- Scripts no longer support `CLUSTER_PROVIDER=gke`. Use `kind` or `existing`.
- `AlertRule` configurations cannot set `serviceTypology` or `serviceName` in `findby` parameters.

### Changes
- Enabled offsetLimit paging for 35 resource kinds. Prevents duplicate resource creation when existing lists exceed 50 items.
- Replaced deprecated `requestFieldMapping` with `fieldMapping` in 36 definitions.
- Updated troubleshooting guidance for interrupted creates (`CreateOutcomeUnknown`) and stuck deletes.
- Scripts support `CLUSTER_PROVIDER=existing` to run against any cluster via kubeconfig without cloud CLIs.
- CI pin checks now read workflow refs dynamically to avoid failures on Dependabot updates.

### Dependencies
- Bumped `krateo-platformops/.github` security workflow to 3.10.8.


