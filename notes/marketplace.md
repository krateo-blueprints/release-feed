## 0.2.1 — 2026-12-24

- Updated AWS catalogue to version 0.6.0.


## 0.2.0 — 2026-12-23

## Changes

- The catalogue now holds the newest version of every chart, excluding retired ones and the platform's own definitions.
- Cross-organization CI workflows now receive secrets explicitly, fixing silent failures where jobs reported success without executing.
- Chart pushes now use a dedicated action to handle registry race conditions, and preflight checks run before pushing to enforce versioning rules.
- Updated dependency pins for `krateo-platformops/.github` and `pinned-uses`.


