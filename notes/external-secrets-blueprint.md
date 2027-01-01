## 3.0.1 — 2027-01-01

### Fixes

*   Text fields are now validated before installation. Values unsupported by the vendor's chart are refused early, preventing installation failures caused by invalid input.

### Maintenance

*   The chart icon URL now points to a specific commit hash rather than a branch. This ensures the icon remains immutable for published versions. The image content is identical.


## 3.0.0 — 2026-12-26

## Breaking

- Deletion commands now require the full resource name `externalsecrets.external-secrets.io`. Using the short name in Krateo clusters targets the installation instead of the operator.

## Changes

- Upgraded External Secrets Operator helm chart to version 3.0.0.
- Updated README, docs, and examples to use correct full resource names.


## 2.15.0 — 2026-12-26

### Breaking
*   The blueprint now refuses installation of a second operator instance. Previously, deleting a duplicate could remove definitions belonging to the first instance. Consult the README for clean deletion steps.

### Changes
*   Updates external-secrets upstream dependency to 2.15.0.
*   README documents operator lifecycle constraints (one per cluster) and deletion behavior.
*   CODEOWNERS updated to designate the maintainers team.
*   Initial public release of the external-secrets-blueprint source tree.

### Infrastructure
*   CI workflows migrated to shared reusable workflows for preflight checks and OCI release publishing.
*   Fixed missing repository checkout in release preflight job.
*   Preflight checks now support split keys, bare Docker Hub names, and digests.


