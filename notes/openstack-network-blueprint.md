## 0.1.7 — 2027-01-02

## 0.1.7

### Features

*   Order edits now either reach OpenStack or are refused.
*   Configuration schema updated to accept an optional request ID.
*   Chart templates updated for network, router, router-interface, subnet, and tag-properties resources.
*   Example compositions updated.


## 0.1.4 — 2027-01-01

### Features
- Subnets and routers are now tagged.
- Status reports include tags that cannot be written.

### Maintenance
- Bumped the `krateo-platformops` dependency group with 6 updates.
- Chart icon URL now references a specific commit to prevent broken links in published versions.


## 0.1.3 — 2026-12-29

### Fixes

*   **API Group Field Validation:** The `api_group` fields across network, router, subnet, and tag resources now enforce strict validation. Only the name of an API group is accepted during form submission. Any other value is refused. This change does not affect default values or existing configurations that already use valid API group names.


## 0.1.2 — 2026-12-26

### Changes
*   The platform can now configure where external networks are declared and which API group contains the objects.
*   Network project assignment now derives from the platform's binding for the namespace.
*   Composition tags are applied to the network as `NeutronTag` objects.

### Fixes
*   Neutron tag length limit increased to 255 characters to match Neutron's actual constraint (previously 60).

### Documentation
*   Added a complete example for the tenants' Neutron operator. The example specifies operator version 0.6.0 to prevent the tenants' operator from generating platform definitions.

### Dependencies
*   Bump the krateo-platformops group with 4 updates.


## 0.1.1 — 2026-12-23

## Changes

- The Marketplace title is now configured using the `krateo.io/display-name` annotation in `Chart.yaml`.
- Error messages have been reworded for clarity.
- The cluster validation check no longer performs a Namespace lookup.

## CI and Maintenance

- The preflight reference check now uses the shared workflow (v3.13.0). It correctly handles images specified as split keys, bare Docker Hub names, or digests.
- Fixed `runs-on` configuration and Marketplace vocabulary checks in the lint workflow.
- Release note generation uses the shared CI workflow (v3.11.0).


