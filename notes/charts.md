## 1.15.0 — 2026-12-02

### Breaking

**R5 is now enforced as a failure.** Previously the eight R5 conditions emitted warnings; from 1.15.0 they cause `repository-standard` to fail. Any repository that was relying on the advisory behaviour will now see CI failures until it brings its workflows into compliance. R9 and R8's reference checks remain advisory.

### Changes

- **R5 scope tightened** — R5 now applies only to repositories that actually ship a chart. Repositories whose only `Chart.yaml` lives under `test`, `e2e`, `examples`, `samples`, or `fixtures` are treated as chart-less and R5 is skipped, though a warning is emitted if a `release-tag.yaml` is found alongside that layout.

- **R5 regex fix** — `index_channel` and `chart_version` values must now appear on the same line as their key. A trailing `\s*` previously matched a newline, so a `workflow_dispatch` input named `chart_version` (never passed to `release-oci`) was incorrectly counted as satisfying the R5 requirement. The fix ensures the check is not falsely passed by unrelated inputs.

- **REPOSITORY.md** updated to reflect that R5 conditions are checked per workflow file (not per job), and that no workflow may reference `publish-chart`, `release-preflight`, or `chart-push` alongside `release-oci`.


