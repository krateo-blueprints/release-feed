## 0.1.1 — 2026-12-23

## Changes

- The Marketplace title is now configured using the `krateo.io/display-name` annotation in `Chart.yaml`.
- Error messages have been reworded for clarity.
- The cluster validation check no longer performs a Namespace lookup.

## CI and Maintenance

- The preflight reference check now uses the shared workflow (v3.13.0). It correctly handles images specified as split keys, bare Docker Hub names, or digests.
- Fixed `runs-on` configuration and Marketplace vocabulary checks in the lint workflow.
- Release note generation uses the shared CI workflow (v3.11.0).


