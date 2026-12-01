## 0.7.3 — 2026-12-01

## 0.7.3

### CI

- **Migrated to the shared `release-oci` workflow (R5).** `release-tag.yaml` (359 lines) and `hack/check-chart-push.py` (82 lines) are removed. The new `release.yaml` runs a lint preflight, the shared `release-oci 3.5.1` (channel `blueprints`), a packages-are-our-chart check, and a release-assets job. `compositiondefinition.yaml` moves into `helm/krateo-keycloak-realm/` so `release-oci` can find, stamp, and ship it. `ci/render-values.yaml` is added to give `release-oci`'s image gate the redirect URI and Keycloak URL the chart defaults require. `.helmignore` is updated to keep `ci/` out of the published package.

- **Renamed CI secret from `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN`** for consistency across the three Krateo orgs. The old secret remains available, so this change is safe to merge at any time and requires no manual action.


