## 0.1.4 — 2026-12-26

## Breaking Changes
*   The blueprint now refuses to manage a namespace that already exists and is not managed by this release.

## Changes
*   Added namespace ownership validation logic to Helm templates.
*   Introduced tests and workflows to verify namespace ownership behavior.
*   Updated documentation to reflect namespace management constraints.


## 0.1.3 — 2026-12-23

### Changes

*   Added `krateo.io/display-name` annotation to `Chart.yaml` to define the title shown in the Marketplace.
*   Validation error messages no longer expose submitted values. Refusal texts now state the field name and reason instead of echoing the input.
*   Added `hack/check-refusal-text.sh` and integrated it into the lint workflow to enforce refusal text standards.


## 0.1.2 — 2026-12-22

### Marketplace Listing
Fixed chart annotations that prevented the Marketplace from listing this blueprint. The previous `kind` and `category` values were not in the closed vocabulary.

*   Changed `kind` to `outcome`.
*   Changed `category` to `environment`.
*   Added `runs-on` annotation set to `any-cluster`.

### CI Validation
Added `hack/check_marketplace.py` and updated the lint workflow to validate annotations against the vocabulary file during CI.

### Documentation
Updated README to note that NetworkPolicy resources require a plugin that enforces them.


## 0.1.1 — 2026-12-22

## 0.1.1

### Fixes

*   Corrected the resource creation declaration format in `Chart.yaml`. The portal previously displayed 'unknown' for created kinds because it only parses `<count> <group>/<Kind>`.

### Changes

*   `Chart.yaml` now explicitly declares the six resource kinds created during installation.
*   Added `sandbox-values.yaml` to support sandbox installations with a neutral namespace.
*   Introduced `hack/check_creates.py` to enforce creation count grammar and sort order during linting.
*   Added tests to verify namespace lifecycle and composition during installation.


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


