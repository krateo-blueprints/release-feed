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


