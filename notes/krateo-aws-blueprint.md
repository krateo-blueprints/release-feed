## 0.5.1 — 2026-12-23

## Fixes

*   Updated the shared publisher dependency from 1.4.3 to 1.15.2. This resolves an issue in version 0.5.0 where blueprints were refused during publication because the owner was recorded as a web address rather than a repository short name. Blueprints such as `aws-virtual-machine` are now published correctly.
*   Added pre-release validation to CI workflows. All charts are now packaged and checked against publisher rules before tagging to prevent partial release failures.


## 0.5.0 — 2026-12-23

## Breaking

*   The Elasticsearch Service operator and blueprint are no longer published. AWS stopped development at version 0.0.2. Published versions up to 0.4.0 remain available. Use the OpenSearch Service operator instead.

## Fixes

*   Operators now list only the definitions required for installation. Previously, 63 of 67 operators incorrectly showed `adoptedresources` as missing in the Marketplace.

## Infrastructure

*   Preflight checks updated to 3.16.0 to retry on HTTP 429 errors instead of reporting charts as missing.
*   Replaced local preflight script with the shared reference check workflow.


## 0.4.0 — 2026-12-22

### Breaking

- ACK operator blueprints now require separate `-crds` charts installed before the operator. Operators refuse to run if definitions are missing or outdated.
- `deletionPolicy` is now explicit in operator values. The upstream default (`delete`) destroys AWS resources when Kubernetes resources are removed.

### Features

- Ships 67 ACK service controllers as generated operator blueprints (`operator/krateo-aws-ack-<service>`). Controllers are no longer BYO (bring-your-own) from public.ecr.aws.
- Adds `AWS virtual machine` outcome blueprint. Creates a Linux machine with public address, encrypted disk, and SSH access restricted to a named range.

### Fixes

- `AwsKmsAlias` and `AwsLambdaAlias` blueprints now point to the correct Composition plurals. Previously these forms 404ed in the portal.
- Virtual machine blueprint refuses edits that cannot be carried out (region, OS, size, disk, SSH key) or would drop the firewall.
- Virtual machine blueprint refuses installation if the ACK EC2 controller version is too old to support security group refs.
- Release pipeline now fetches upstream operator charts before publishing to prevent partial releases due to registry rate limits.

### Infrastructure

- CI reusable workflows and chart dependencies pinned to specific commits for integrity.
- Release preflight checks enforce semantic versioning before push.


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


