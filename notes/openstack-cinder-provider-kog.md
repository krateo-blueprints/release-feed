## 0.2.0 — 2026-12-24

### Features
*   Added `VolumeMetadataItem` kind. This resource manages a single metadata key on a Cinder volume without overwriting other existing keys on the target volume.

### CI and Maintenance
*   Preflight checks now use the shared reference check workflow (v3.13.0), improving validation of image references written as split keys, bare Docker Hub names, or digests.
*   CODEOWNERS updated to reference the maintainers team instead of individual logins.
*   Renamed organization secret `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN` for consistency across Krateo organizations; the old secret remains valid during transition.
*   Removed local `hack/preflight-refs.py` in favor of the shared workflow.


