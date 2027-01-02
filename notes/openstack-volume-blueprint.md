## 0.1.4 — 2027-01-02

## Features

- Volume order edits now reliably reach OpenStack or are explicitly refused, preventing silent failures during volume modifications.
- Added optional request ID support for tracking volume operations.

## Documentation

- Updated configuration, usage, and example docs to reflect new order edit behavior and request ID options.

## Tests

- Added test coverage for order edit propagation and request ID handling.


## 0.1.3 — 2027-01-01

## OpenStack Tag Compatibility

Updated status names used in resource tags to ensure OpenStack accepts them. Previously, OpenStack rejected specific tag values during volume provisioning.

## Tooling and Documentation

- Added `hack/check-tag-refusals.py` to validate tags against OpenStack constraints.
- Added `.github/workflows/lint.yaml` for linting.
- Updated `README.md`, `docs/log.md`, and `docs/overview.md`.
- Added `chart/templates/_helpers.tpl` and modified tag templates.


## 0.1.2 — 2027-01-01

## 0.1.2

*   VolumeMetadataItems now explicitly name the tag they represent to support status reporting.
*   Documentation and test coverage updated for tag annotations.


## 0.1.1 — 2027-01-01

## Changes

- Tag status reporting now includes tags that are not written. Changes affect tag property and status templates, tests, and documentation.
- The chart icon URL now references a specific commit instead of a branch. This ensures the icon remains stable for published versions. No user action is required.


## 0.1.0 — 2026-12-29

## 0.1.0

Initial release of the OpenStack volume blueprint. This blueprint creates a tenant block-storage volume through the Cinder KOG (0.1.0).

### Features

- Volumes are created in the tenant Cinder KOG group (`blockstorage.openstack.krateo.io`).
- The volume project is derived from the platform's binding for its namespace.
- Composition tags are applied to the volume as `VolumeMetadataItem` objects.
- Added `krateo.io/display-name` to Chart.yaml for Marketplace visibility.
- Includes README documentation.

### Fixes

- Corrected text handling for tag values exceeding length limits.
- Fixed README inclusion in the package.
- Resolved API group format check errors.
- Fixed CI `runs-on` configuration and Marketplace vocabulary lint checks.

### CI and Dependencies

- Updated preflight checks to use the shared reference check workflow (3.13.0).
- Bumped the krateo-platformops group with 4 updates.


