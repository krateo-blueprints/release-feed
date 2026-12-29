## 0.2.5 — 2026-12-29

## 0.2.5

## Fixes

*   Fixed an issue where the portal's Install button could not register charts from GitHub releases. Entries now explicitly name their chart repository instead of relying on the package folder path, which lacks an `index.yaml`.

## Dependencies

*   Updated web-app to 0.1.2.


## 0.2.3 — 2026-12-28

- Azure Virtual Machine blueprint and Azure Operator version 0.1.6 are now listed in the marketplace.
- Both packages have been validated for installation and removal through Krateo.
- Azure Operator description updated to meet short installation name requirements.


## 0.2.2 — 2026-12-28

### Catalogue Filtering and Release Integrity

The marketplace catalogue now lists only charts whose published packages have passed recorded tests. Test levels are displayed for each entry. Currently, 5 blueprints and 142 operator packages meet this criterion.

Release workflows prevent publishing if catalogue entries point to missing or altered packages. The process downloads every referenced package without login credentials and verifies digests.

ConfigMap size is verified on every pull request and before release.


## 0.2.1 — 2026-12-24

- Updated AWS catalogue to version 0.6.0.


## 0.2.0 — 2026-12-23

## Changes

- The catalogue now holds the newest version of every chart, excluding retired ones and the platform's own definitions.
- Cross-organization CI workflows now receive secrets explicitly, fixing silent failures where jobs reported success without executing.
- Chart pushes now use a dedicated action to handle registry race conditions, and preflight checks run before pushing to enforce versioning rules.
- Updated dependency pins for `krateo-platformops/.github` and `pinned-uses`.


