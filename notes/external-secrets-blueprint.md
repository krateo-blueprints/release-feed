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


