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


