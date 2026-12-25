## 0.1.17 — 2026-12-25

### Fixes

- Editing `server_id` or `volumeId` on a volume attachment now fails admission. Previously, these edits caused the controller to create a second attachment instead of updating the existing one.
- The chart now declares `202 Accepted` as a success code for the server create verb, matching Nova's actual response.

### Infrastructure

- Smoke tests now run against oasgen 1.18.0 to match the live platform.
- CI dependencies updated: `release-oci` to 3.10.6, `pinned-uses` to 1.15.2, `repository-standard` to 1.15.2.
- Documentation install commands and error messages updated.


## 0.1.16 — 2026-12-22

### CI and Validation

The local `hack/preflight-refs.py` script has been replaced by the shared `preflight-refs` reusable workflow (3.13.0). The shared workflow correctly processes image references written as split keys, bare Docker Hub names, or digests, which the local script missed or interpreted differently.

Release note generation now uses OVHcloud AI Endpoints via shared CI 3.11.0.

### Documentation

*   Validation documentation references the `preflight-refs` workflow instead of the retired script.
*   Test cluster descriptions no longer expose internal names.
*   Installation commands updated to reference chart 0.1.15.

### Cleanup

*   Removed `hack/gke-run.sh` as GCP is no longer used for CI runners.
*   Deleted stray debug files (`gate.out`, `val.out`, `helm.err`, `typo.yaml`, `ns-rendered.yaml`).


## 0.1.15 — 2026-12-08

## 0.1.15

### Fixes

- **Microversion screen regex** (`a96a710`): the screen accepted only double-quoted annotation values; every asset uses single quotes, so the screen was effectively blind. Now accepts single, double, or bare values with matched closing quotes.

- **Dry-run gate comparison** (`c3247fa`): the screen passed any step containing the string prefix `if [ "${DRY_RUN}"`, so a comparison against `"never"` or `"TRUE"` satisfied it. The gate now requires a comparison against exactly `"true"`.

- **Chart icon pinned to immutable ref** (`ef9b7b6`, `747bd24`): `Chart.yaml` was pointing the icon at a `/main/` raw URL — a mutable ref. An org rule requires immutable refs for chart icons, and the self-hosted existence check was testing `os.path.exists` at HEAD rather than at the published ref, so a later rename or deletion would silently break every already-published Marketplace card. The icon is now pinned to commit sha `747bd24bc459e2afd36cc57245df2734a14530b7` and the validator refuses any ref that is not 40 hex characters.

- **preflight-refs false "all references resolve" report** (`ab4763c`): when every OCI reference was excluded (runtime variables, placeholders), the tool printed `all references resolve` having checked zero. It now reports exclusion counts by reason and says "nothing statically resolvable; 0 checked" when appropriate.

- **Validate unstampable-install screen scope** (`f3a4684`): the screen read only `.md` files. Two live instances were invisible: `docs/article.html` and a cleanup instruction in `hack/probe-observe-rejection.sh`. Screen now also reads `docs/*.html`, `hack/*`, and `.github/workflows/*`.

- **`.claude/` missing from committed `.gitignore`** (`75d4ad4`): `.claude/` and `.claude/settings.local.json.bak.*` were only in `.git/info/exclude` (local, uncommitted), so a `git add -A` on any other machine would publish local permission config to a public repo. Now in `.gitignore`.

- **`Chart.orig` removed from tracking** (`05cdbcb`): a byte-identical copy of `chart/Chart.yaml` was accidentally committed. `.gitignore` now covers `*.orig` and `*.bak`.

- **Release-oci pin moved to 3.10.2** (`b91ce29`): fixes the `canon()` URL normalization bug in the shared publish workflow that left 0.1.14 half-published (chart in GHCR, index still advertising 0.1.13).

### New

- **Guard: status path resolution** (`4e113dc`): every `additionalStatusFields` entry (and `identifiers` for kinds with no GET verb) must resolve in the kind's GET 200 response schema. Verdicts: OK, ABSENT, NONOBJECT, UNRESOLVABLE; ABSENT and NONOBJECT fail.

- **Guard: arm precondition checking** (`68283ab`): `hack/check-arm-preconditions.py` detects when a workflow arm's declared state (LIVE or DISABLED) disagrees with its measured precondition. The `create-unresolved-answerable-arm` was silently disabled for a week when #392 declared the 202 response code it depended on; it is now explicitly marked DISABLED with a tracking issue.

- **CI: credential canary** (`572489c`): a `workflow_dispatch` job reports present/absent for the four OpenStack secrets from inside a run, because the secret-listing probe cannot distinguish "not set" from "set but invisible".

### Docs

- README now states the measured oasgen ceiling (`1.5.2`) alongside the floor (`>= 0.54.1`).
- Smoke test 0.98.0 citation repointed at the live Installer CR (the `component-pins.yaml` pin it previously cited has since moved to `1.11.0`).
- Aggregate and server PUT orphan tradeoff recorded in code comments.
- CI asset-generator step name corrected: the gate covers all seven assets, not flavor alone.


