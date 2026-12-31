## 0.29.1 — 2026-12-31

### Fixes
*   Added validation patterns to `values.schema.json` in both charts for `resourceGroup`, `configurationName`, `secretName`, and `secretKey`.
*   Templates now quote these fields to ensure consistent text handling.


## 0.29.0 — 2026-12-28

### New Kinds

Two new read-only kinds are available for organization-level metadata:

- **OrgInfo**: Looks up an organization by name and exposes its numeric ID and login in the status. Deleting the resource sends no request to GitHub. Compatible with `oasgen-provider` 1.14.0+.
- **OrgPropertyInfo**: Lists the custom properties an organization defines (names and count). This kind is opt-in and requires `oasgen-provider` 1.25.0 or higher. You must name it in `kinds` to enable it. Deleting the resource sends no request to GitHub.

### Documentation Updates

Usage guides now clarify controller behavior in specific scenarios:

- **Existing Repositories**: Explains how a Repository CR takes over an existing repository, the effects of deleting the CR, and conflicts arising from multiple CRs targeting the same repository.
- **Token Visibility**: Describes controller behavior when GitHub returns 404 for a repository that still exists (e.g., token permissions changed), including annotation usage to prevent duplicate creation.
- **Controller Repair**: Documents steps to repair a controller copy if it becomes unavailable after an `oasgen-provider` update (delete Deployment to recreate).
- **Upgrade Guide**: Version numbers in logs and guides are now explicit (0.27.0, 0.28.0, 0.29.0) rather than relative placeholders.

### Requirements

- `OrgPropertyInfo` requires `oasgen-provider` 1.25.0.
- `OrgInfo` is compatible with `oasgen-provider` 1.14.0 and above.


## 0.28.1 — 2026-12-26

### Documentation

*   Fixed `chart/README.md` to list resources that persist after package removal. Previously, readers could not identify all orphaned resources; one digest-key Secret per kind, one Lease per kind, and one Lease per installed package and version were missing. Removal commands are now provided.
*   Updated `docs/usage.md` to specify removing a refused second copy before updating to oasgen-provider 1.23.0.
*   Updated `docs/log.md`.


## 0.28.0 — 2026-12-26

### Breaking

- The chart now refuses to render if another live installation in the cluster owns one of the enabled kinds. This prevents creating a second copy that could damage the first installation upon deletion. Previously, conflicts were only detected after objects existed.
- Set `checkExistingInstallation: false` to disable this check.
- Installations with no kind in common are still allowed. Owners that no longer exist do not block new installations.
- See the usage guide for instructions on removing an existing refused copy.


## 0.27.2 — 2026-12-25

### Documentation

*   **Recovery for stuck deletions:** Updated the README with reliable steps to resolve GitHub resources stuck in deletion. When a composition is deleted while a resource exists, the OpenAPI ConfigMap may be removed, preventing final cleanup. The previous advice to recreate the composition was unreliable. New instructions explain how to restore the ConfigMap to allow deletion to complete.


## 0.27.1 — 2026-12-25

### Documentation

*   Added README files to both published packages covering prerequisites, installation, removal, and resources remaining after uninstallation.
*   Corrected documentation regarding `RepoContent` deletion: it is not supported on GitHub up to `oasgen-provider` 1.22.0. Uninstalling while resources exist requires reinstalling the package to complete cleanup.
*   Documented that refused custom property changes result in `Ready=True` and `Synced=False`.
*   Updated the usage guide to remove promises regarding per-verb match keys for `oasgen-provider` 1.12.0.
*   Replaced internal cluster and tenant names with role descriptions in documentation and comments.

### CI

*   Bumped the `krateo-platformops-dotgithub` group workflows to 3.10.8.


## 0.27.0 — 2026-12-22

### Breaking

*   **Existing custom properties may be rejected:** The API server now enforces GitHub's storage limits on `RepoCustomPropertyValue` names and values at admission time. Resources that exceed these limits were previously admitted but failed to sync (`Ready=False`). You must fix or delete any existing resources violating these limits before upgrading.

### Features

*   **Custom property limits:** `RepoCustomPropertyValue` now includes pattern and maxLength constraints for `property_name`, `value`, and list items. Empty values are still admitted.
*   **Tag verification tool:** Added `hack/tag-check.py` to verify repository custom properties against an expected JSON file. This tool runs read-only checks in CI and supports documentation on tags as custom properties.

### CI and Documentation

*   Preflight checks now use the shared reusable workflow (3.11.0), covering charts and images written as split keys or bare Docker Hub names.
*   Documentation describes clusters by shape (compositions and custom resources) instead of internal names.
*   Release notes generation switched to OVHcloud AI Endpoints via shared CI.


## 0.24.0 — 2026-12-08

## 0.24.0

### Breaking

**oasgen-provider ≥ 1.14.0 is now required.** The chart floor has been raised. Deployments running an older oasgen-provider must upgrade it before or alongside this release.

### Pagination end-of-list signal changed

`Collaborator`, `PullRequest`, and `UserRepository` findbys previously relied on a short-page (fewer results than the page size) to signal the end of a paginated walk. oasgen-provider is removing that rule ([oasgen-provider#1242](https://github.com/krateo-platformops/oasgen-provider/issues/1242)).

The resource definitions for those three kinds now declare the HTTP `Link` response header with `rel="next"` as the end-of-list signal (`absentMeans: lastPage`). No changes are needed to existing CR manifests; the behaviour change is in how the controller decides when to stop fetching pages.

### CI: oasgen-validate harnesses in GitHub Actions

A new `.github/workflows/oasgen-validate.yaml` workflow runs four oasgen-provider validation harnesses (`f901`, `unans1019`, `rcverbs`, `ifv`) plus the new `pagelink` harness against a fake GitHub server inside a kind cluster. Pull requests that touch the harnesses under `hack/oasgen-validate/` run them automatically at oasgen-provider 1.11.0; `workflow_dispatch` accepts an `oasgen_version` input.

### Fixes

- `oasgen-validate` harness: `schemaWarnings` items are strings; the harness now correctly parses the leading `[Code]` token and fails on a parse error instead of silently discarding it.
- `oasgen-validate` harness: end-of-list signal is now tested where it is actually evaluated (a page with no match), not on the present-target single-page short-circuit.

### Dependency updates

- `krateo-blueprints/charts` workflows bumped from 1.14.1 → 1.15.0.
- `krateo-platformops/.github` workflows bumped from 2.3.2 → 3.8.0.


## 0.23.0 — 2026-12-08

## 0.23.0

### New kind: RepoCustomPropertyValue

Adds kind **RepoCustomPropertyValue** (kind count 32 → 33). It manages the value of a single organisation custom property on a single repository — one CR per property per repository.

- Create and update send a PATCH to `/repos/{owner}/{repo}/properties/values`; a `requestTransform` wraps the flat spec into the array GitHub expects.
- Delete unsets the value by sending `null`.
- Observe uses a `findby` over the unpaged GET array, matched by `property_name` (case-insensitive), with a `responseTransform` for array items.
- GitHub's string-or-array value is split into `value` (string) and `values` (array, `uniqueItems`); a CEL rule enforces that exactly one is populated.
- `absenceIsAuthoritative` is declared; in the released oasgen-provider it affects create recovery only (delete verification behaviour is tracked upstream).

New chart assets, ResourceDefinition, ConfigMap, sample CR, and CEL examples are included.

### Documentation

- **Repository `custom_properties`**: documented as create-only, with behaviour measured against oasgen-provider 1.11.0 and a held-reasons table entry added.
- **PullRequest `sort=long-running`**: documented as filtering (not sorting) based on vendor text; measured against current oasgen-provider.
- **Create status-write loss** (oasgen-provider 1.10.0 warning `ObserveAddressedByCreatePopulatedStatus`): a per-kind table in the usage guide now explains what happens for each of the 15 affected kinds when the status write after create is lost.
- **Release announcements**: clarified as feed-only; both placeholder spellings documented. A missing fallback that caused the release-notes run to exit red from 0.21.0 is fixed.
- Minor updates across `docs/api.md`, `docs/configuration.md`, `docs/examples.md`, `docs/index.md`, `docs/overview.md`, `docs/upgrading.md`, `docs/llms.txt`, and `docs/log.md`.


## 0.22.1 — 2026-12-07

## 0.22.1

### PullRequest: explicit sort/direction mapping (oasgen-provider 1.9.0)

The `PullRequest` ResourceDescriptor now carries an explicit `findby` mapping for the `sort` and `direction` list parameters. This is required for compatibility with oasgen-provider 1.9.0, which changed how those fields are resolved during list-based adoption. No change to spec fields; no migration step needed.

### CI: runtime floor guard for oasgen-provider (BranchProtection)

A new step in the `oas-adherence` job runs the declared oasgen-provider floor version against a local fake-GitHub server (`hack/fake-github.py`) and verifies that an all-empty `BranchProtection` is created and reaches `Ready`. oasgen-provider 1.8.5 is used as a negative control. This catches regressions in the floor declaration before they reach users.

### Documentation

- **Terminal Ready reasons** (`SpecChangeNoUpdateVerb`, `CreateRefusedPersistently`, and others introduced in oasgen-provider ≥ 1.8.7): a canonical section in `docs/usage.md` now documents each reason, what triggers it for each kind in this chart, and how to clear it. Key correction: **revert is the only safe clearing action** for spec-change reasons — delete-and-recreate would duplicate an Issue, re-adopt a PullRequest, or delete a DeployKey/RepoDeployment on GitHub.
- Corrected a prior claim that `kubectl wait` fails immediately on terminal Ready reasons. Measured on `kind`: a CR held in `SpecChangeNoUpdateVerb` runs `kubectl wait` to its full timeout on both 1.8.6 and 1.8.7. The section is now titled "Held Ready reasons". Helm `--wait` is not measured.
- Identified the two consumers of the terminal Ready classification: plumbing's Helm 4 wait reader and core-provider's composition child-health rollup. The earlier note ("no identified consumer") was wrong.
- `CreateRefusedPersistently` behaviour measured on oasgen-provider 1.8.7 and recorded.


## 0.4.0 — 2026-10-19

## 0.4.0

### Requires oasgen-provider >= 0.25.0

This release depends on the normalize-findby-before-match fix shipped in oasgen-provider 0.25.0 (#145 upstream). Clusters running an older version will not recover PullRequest CRs correctly.

### PullRequest: lost CRs now recover by head/base instead of re-creating (#14)

A `PullRequest` CR that has no `status.number` (e.g. after a controller restart before the status was written, or after a manual status wipe) previously had no way to find the underlying PR and would attempt to open a duplicate. It now issues a `GET /pulls?state=all&per_page=100` filtered by head and base to locate the existing PR before taking any mutating action.

What changed in the chart:

- Identity is now `[head, base]` (AND logic). The `findby` verb is wired to the list endpoint with a `state=all` parameter so merged and closed PRs are also recoverable.
- `head` and `base` are declared as `string` in the asset and carry an object→string `responseTransform` on every verb (create, get, update, findby), keeping status consistent regardless of which path populated it.

No CRD schema change is required — `identifiers` are not part of the spec schema and the new status fields are additive.


