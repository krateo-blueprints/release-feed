## 0.1.0 — 2026-12-22

## 0.1.0

Initial release of the Team Environment Blueprint.

### Features
- Creates a single namespace with ResourceQuota, LimitRange, and default-deny NetworkPolicy.
- Defines namespaced admin, editor, and viewer Roles for specified groups.
- Restricts service composition kinds to lowercase letters and digits only in Role rules; wildcards, slashes, or subresources are refused.
- Enforces CRD generation checks; build fails on lossy warnings unless allow-listed.
- Adds `org.opencontainers.image.source` annotation to the chart; lint asserts this and `krateo.io/source-repo` match the repository.
- Includes install tests probing real API servers for Role permissions and fixture rendering.

### Documentation
- Clarifies ResourceQuota applies only to the created namespace, not alongside a team's existing quota.

### Maintenance
- Updates CI to generate release notes via OVHcloud AI Endpoints.
- Adds helm unittest plugin to lint workflow.
- Bumps `krateo-platformops` workflows, `helm/kind-action`, `actions/setup-go`, and third-party images to latest stable versions pinned by digest.


