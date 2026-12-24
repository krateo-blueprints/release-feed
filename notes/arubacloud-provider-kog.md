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


