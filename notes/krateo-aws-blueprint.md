## 0.3.3 — 2026-10-08

## 0.3.3

### Marketplace publishing now works end-to-end

Three separate defects combined to prevent any AWS blueprint from reaching the Krateo Marketplace. All three are fixed in this release.

**CompositionDefinition missing from packaged charts.**  
`ackgen` rendered `compositiondefinition.yaml` beside the chart directory rather than inside it, so `helm package` never included it. The Marketplace gate hard-errors on a missing `compositiondefinition.yaml`. The file is now rendered inside the chart; the alongside copy is retained for the release attachment and docs. The published 0.3.0 packages on gh-pages fail this gate; 0.3.3 packages pass.

**CompositionDefinitions pinned wrong versions.**  
All 251 `compositiondefinition.yaml` files referenced hardcoded versions (243 at `0.1.1`, 8 at `0.3.0`) while the charts published at `0.3.2`, leaving dangling registrations. They live outside the per-chart directory so the Chart.yaml stamping step never touched them. They now use `CHART_VERSION` and `release-tag.yaml` stamps them at publish time.

**CI never called the chart publisher.**  
`release-tag.yaml` pushed charts to GHCR and stopped — the step that uploads packages and merges the index entry was never wired up. The workflow now produces a `charts-dist` artifact and calls `publish-chart`, using the `RELEASE_FEED_TOKEN` secret that must be passed explicitly (see below).

**Icon URL updated.**  
All 250 charts carried a logo URL pointing to the pre-migration `krateoplatformops` org. The URL is updated to the canonical `krateo-platformops` org path, matching what the Controller Builder now writes into new charts.

### CI

- Fixed cross-org secret passing in the release-notes reusable workflow. `secrets: inherit` silently carries nothing across org boundaries; secrets are now named explicitly. Without this fix, release notes were never generated and the feed publish step was silently skipped.
- Added release-notes generation trigger (org-wide reusable shim).
- Added a weekly preflight check (`hack/preflight-refs.py`) that validates version references across all 250 charts. It runs on a schedule and manual dispatch only — not per-PR — given the volume.

### Required action

Ensure the `RELEASE_FEED_TOKEN` secret is set in this repository. Without it, the publish step skips silently and charts do not appear in the Marketplace index.


