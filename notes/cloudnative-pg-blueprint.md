## 0.30.1 — 2027-01-01

### Changes

*   **Text field validation:** Configurations containing text values unsupported by the vendor's chart are now refused before installation begins. This prevents deployment failures caused by invalid text fields.
*   **Icon URL stability:** The chart icon URL now points to a specific commit instead of a branch. This ensures the icon displayed for released versions remains consistent even if the branch content changes. There is no visual change to existing cards.


## 0.30.0 — 2026-12-25

## 0.30.0

*   Initial public release of the blueprint.
*   Wraps upstream cloudnative-pg chart 0.30.0 (operator 1.31.0).
*   Includes security fix GHSA-725c-v6f3-3fwv.
*   Adds README documentation.
*   Enforces single operator per cluster; installation fails if another operator is detected.
*   CI workflows updated for preflight checks, OCI release publishing, and repository checkout fixes.
*   CODEOWNERS updated to the maintainers team.


