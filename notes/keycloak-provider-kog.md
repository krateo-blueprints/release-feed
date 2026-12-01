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


