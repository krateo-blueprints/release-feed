## 0.7.4 — 2026-12-07

## 0.7.4

### New feature

**`identityLifecycle.agentClientRequests.enabled`** — a new opt-in flag (default `false`) that renders a `KeycloakClientEnablementConfiguration` for the identity-lifecycle agent client. When set to `true` it behaves exactly like the other `KeycloakClientEnablementConfiguration` resources produced by this chart. Two preconditions are enforced: `identityLifecycle` must be enabled, and the `KeycloakClientEnablementConfiguration` kind must be served in the cluster; the render fails fast if either condition is not met.

Relevant files: `helm/krateo-keycloak-realm/values.yaml`, `values.schema.json`, `templates/configurations.yaml`, `hack/check-client-enablement.py`.

### Internal / CI

- CODEOWNERS now references the maintainers team rather than three individual logins.
- CI workflows (`release-notes`, `release-oci`) pinned to action version 3.8.0.


## 0.7.3 — 2026-12-01

## 0.7.3

### CI

- **Migrated to the shared `release-oci` workflow (R5).** `release-tag.yaml` (359 lines) and `hack/check-chart-push.py` (82 lines) are removed. The new `release.yaml` runs a lint preflight, the shared `release-oci 3.5.1` (channel `blueprints`), a packages-are-our-chart check, and a release-assets job. `compositiondefinition.yaml` moves into `helm/krateo-keycloak-realm/` so `release-oci` can find, stamp, and ship it. `ci/render-values.yaml` is added to give `release-oci`'s image gate the redirect URI and Keycloak URL the chart defaults require. `.helmignore` is updated to keep `ci/` out of the published package.

- **Renamed CI secret from `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN`** for consistency across the three Krateo orgs. The old secret remains available, so this change is safe to merge at any time and requires no manual action.


