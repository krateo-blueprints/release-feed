## 0.1.2 — 2026-12-29

### Fixes

*   The `title`, `message`, and `image.repository` fields now reject control characters. Multiline messages continue to work as expected.

### Dependencies

*   Bump the krateo-platformops group across 1 directory with 3 updates.


## 0.1.1 — 2026-12-23

### Features

*   The web app is now listed in the Marketplace.
*   Pod templates include the `krateo.io/composition-id` label, enabling the platform to list composition pods and record running images.

### Improvements

*   CI preflight checks now use the shared reference check workflow (3.13.0). This resolves issues reading image references written as split keys, bare Docker Hub names, or digests.
*   Release notes generation now uses OVHcloud AI Endpoints via shared CI (3.11.0).

### Dependencies

*   Bumped the `krateo-platformops` group with 4 updates to version 3.10.2.


