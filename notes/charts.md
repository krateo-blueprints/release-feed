## 1.15.2 — 2026-12-07

### CI

- **release-notes workflow**: bumped from 2.2.0 to 3.8.1. Failures in the announce step were previously swallowed silently; they now surface. The caller was also aligned to pass the new `announce` input and updated fallback wording introduced in 3.8.1.
- **index-gate action**: pinned to latest commit (`6c341b8`).
- **security workflow**: bumped `krateo-platformops/.github` security.yml from 2.2.0 to 3.8.0 (semver-major dependency update).

All changes are limited to `.github/workflows/`; no chart content was modified.


## 1.15.0 — 2026-12-02

### Breaking

**R5 is now enforced as a failure.** Previously the eight R5 conditions emitted warnings; from 1.15.0 they cause `repository-standard` to fail. Any repository that was relying on the advisory behaviour will now see CI failures until it brings its workflows into compliance. R9 and R8's reference checks remain advisory.

### Changes

- **R5 scope tightened** — R5 now applies only to repositories that actually ship a chart. Repositories whose only `Chart.yaml` lives under `test`, `e2e`, `examples`, `samples`, or `fixtures` are treated as chart-less and R5 is skipped, though a warning is emitted if a `release-tag.yaml` is found alongside that layout.

- **R5 regex fix** — `index_channel` and `chart_version` values must now appear on the same line as their key. A trailing `\s*` previously matched a newline, so a `workflow_dispatch` input named `chart_version` (never passed to `release-oci`) was incorrectly counted as satisfying the R5 requirement. The fix ensures the check is not falsely passed by unrelated inputs.

- **REPOSITORY.md** updated to reflect that R5 conditions are checked per workflow file (not per job), and that no workflow may reference `publish-chart`, `release-preflight`, or `chart-push` alongside `release-oci`.


