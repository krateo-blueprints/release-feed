## 0.3.0 — 2027-01-02

### Features
*   **Auth-bridge caller token:** The auth-bridge now supports requiring the caller's token. New configuration options, templates (`auth-bridge-caller-token.yaml`), and scripts (`make-caller-token.py`, `validate-caller-token.py`) are included to support this workflow.

### Maintenance
*   **Chart icon stability:** The chart icon URL now references a specific commit hash instead of a branch name. This prevents icons from changing or breaking for already-published chart versions.

### Documentation
*   Updates to `configuration.md`, `quickstart.md`, and `usage.md` reflect the new authentication capabilities.


## 0.2.0 — 2026-12-26

### Breaking

*   The `spec.tags` field on the Image CRD now enforces `uniqueItems`. Custom Resources containing duplicate tags will be rejected.

### Features

*   Image tags are now preserved and updated correctly in Glance. The operator uses JSON-Patch to update tags, resolving drift where tags were previously lost or ignored during updates.
*   A pre-release channel now publishes charts to GHCR for testing commits before tagging.

### Maintenance

*   Updated GitHub Actions: `actions/checkout` (v4 to v7), `actions/setup-python` (v5 to v7), `azure/setup-helm` (v4 to v5).
*   Updated shared workflows for linting, release notes, and security scanning.
*   Added Dependabot configuration for GitHub Actions.
*   Renamed secret `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN`.
*   Updated `CODEOWNERS` to reference the maintainers team.


