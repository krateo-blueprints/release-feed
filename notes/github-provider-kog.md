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


