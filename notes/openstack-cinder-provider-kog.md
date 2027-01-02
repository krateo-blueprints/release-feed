## 0.3.0 — 2027-01-02

### Features

*   The auth-bridge can now be configured to require the caller's token.
*   New chart templates added for caller token handling (`auth-bridge-caller-token.yaml`) and resource validation (`vap-create-only.yaml`).
*   Chart values and schema updated to support new authentication options.
*   The `openstack-auth-proxy.py` script has been updated to support token logic.


## 0.2.2 — 2027-01-01

### Bug Fixes

*   Fixes loss of the `VolumeMetadataItem` document when downgrading the chart version. Previously, this document was removed during rollback.


## 0.2.1 — 2026-12-25

### Breaking

- `volume_metadata_item.resourceGroup` default changed to empty. It now inherits the volume's group if not explicitly set.

### Fixes

- Prevents upgrade failures from 0.1.x to 0.2.0 where `VolumeMetadataItem` lacked an explicit group. Previously, the chart generated a kind in `blockstorage.openstack.krateo.io` which became immutable, causing retries to fail.
- Installations from 0.2.0 with explicit groups remain unaffected.

### Documentation

- Updated examples and installation lines for 0.2.1.
- Fixed Composition version naming in examples to satisfy release checks.

### Tests

- Synced `hack/tag-standin/standin.py` with the neutron provider.


## 0.2.0 — 2026-12-24

### Features
*   Added `VolumeMetadataItem` kind. This resource manages a single metadata key on a Cinder volume without overwriting other existing keys on the target volume.

### CI and Maintenance
*   Preflight checks now use the shared reference check workflow (v3.13.0), improving validation of image references written as split keys, bare Docker Hub names, or digests.
*   CODEOWNERS updated to reference the maintainers team instead of individual logins.
*   Renamed organization secret `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN` for consistency across Krateo organizations; the old secret remains valid during transition.
*   Removed local `hack/preflight-refs.py` in favor of the shared workflow.


