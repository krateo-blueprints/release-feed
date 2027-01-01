## 0.39.1 — 2027-01-01

### Changes

- Updated `oasgen-provider` to 1.26.2. Encoded forms of secret values are now hidden in the controllers' logs.
- Documented `core-provider` 2.13.196+ refusal messages, which now display only the file and line. Includes the setting to show the chart's explanation.
- Added guidance on using a Configuration from another namespace with the optional consent check of `oasgen-provider`.


## 0.39.0 — 2027-01-01

Updates `oasgen-provider` from 1.24.2 to 1.26.1; no RestDefinition changes and compatibility floors remain >= 1.21.0.


## 0.38.0 — 2027-01-01

## 0.38.0

The Pipeline resource now accepts an optional `spec.queue.name`. Pipelines created without a default queue cannot be started; adding this field repairs existing pipelines. If a declared queue is absent at Azure DevOps, it counts as drift.

Pipeline read operations now fetch the latest revision instead of the last seen revision. Previously, changes made outside the resource were not detected, causing subsequent updates to be refused as outdated.


## 0.37.0 — 2026-12-31

### Configuration

*   The config chart has a new value `authentication`: `basic` (default, a PAT) or `bearer` (a Microsoft Entra access token).
*   Every Configuration accepts the bearer method. The default output does not change.
*   Documentation covers setup, switching an existing installation, and External Secrets token renewal.


## 0.36.1 — 2026-12-29

### Fixes

- Text values in both `chart` and `config-chart` are now written quoted.
- The values schema now validates names, the API group, and Secret keys. Configurations containing invalid values for these fields will be refused.


## 0.36.0 — 2026-12-28

### Fixes
*   `RestDefinition` resources with names longer than 52 characters now reach `Ready` status.

### Dependencies
*   Pins `oasgen-provider` to 1.24.2.

### Documentation
*   Installation commands use shorter Helm release names to accommodate limits in `oasgen-provider` 1.22.0–1.25.0; added upgrade commands.


## 0.35.0 — 2026-12-26

### Breaking

- Pinned `oasgen-provider` to 1.24.0. When upgrading, go straight from 1.22.0 (skip 1.23.0); this version allows refused second copies to finish deletion and ensures controllers read the owning `RestDefinition`.


## 0.34.1 — 2026-12-25

## 0.34.1

- Documentation updates name remaining digest-key Secrets and cleanup commands, specify configuration namespaces, and record installation check load measurements.


## 0.34.0 — 2026-12-25

## Breaking

- Second installations that share a kind with a live one are refused before anything is created.

## Changes

- Added `checkExistingInstallation` value. Set to `false` to skip the check for accounts without cluster-wide read rights.
- Pinned `oasgen-provider` to 1.22.0.


## 0.33.1 — 2026-12-25

Both the `chart` and `config-chart` values schemas now declare the `global` key added by Krateo. This enables installation of both packages through Krateo. README files have been added to both packages.


## 0.33.0 — 2026-12-24

### Breaking

*   **Dependency Floors:** Minimum versions for `oasgen-provider` and `oasgen-provider-crds` increased from `1.16.0` to `1.21.0`.
*   **Upgrade Order:** You must upgrade `oasgen-provider-crds`, then `oasgen-provider`, then this chart.
*   **Downgrade:** Reverting to an older `oasgen-provider` requires downgrading this chart to 0.32.0 first.

### Fixes and Changes

*   **TeamProject Updates:** Unchanged `name` fields are now omitted from PATCH requests. Azure DevOps no longer interprets unchanged names as rename operations.
*   **Identity Preservation:** Prevents a failed TeamProject rename from creating a second project. Previously, a pending update could overwrite the identity in status, leading to duplication (oasgen-provider#506).


## 0.32.0 — 2026-12-22

## Breaking

- Helm now refuses `rdc.endpointAllowlist` entries containing "@" at install or upgrade. Previously, version 1.19.0 refused these at runtime.

## Changes

- Pins `oasgen-provider` to 1.20.0 (chart 0.32.0).
- Generated controllers roll once due to new pod labels; the Deployment selector is unchanged.
- RestDefinition CRD gains an optional field.


## 0.31.0 — 2026-12-22

## Breaking

- `rdc.endpointAllowlist` entries containing credentials (e.g., `https://user:password@host`) are now rejected. Previously accepted silently on `oasgen-provider` 1.18.0, the controller now refuses writes until the entry is corrected.

## Changes

- Pin `oasgen-provider` to 1.19.0.
- Documentation updated to reflect audit-message fixes and usage clarifications.


## 0.30.0 — 2026-12-22

- Pins `oasgen-provider` to 1.18.0 (Chart 0.30.0). No RestDefinition changes; floor remains >= 1.16.0.
- Documents known issue where TeamProject updates trigger a same-name rename notice email to project members.
- Clarifies support for Azure DevOps Services only in installation documentation.
- Updates `index.md`, `llms.txt`, and `usage.md` to reflect current provider pin and controller redaction behavior.
- CI pipeline updated to generate release notes using OVHcloud AI Endpoints.


## 0.25.0 — 2026-12-07

## 0.25.0

### oasgen-provider 1.8.2

Pins oasgen-provider to 1.8.2 (chart 0.25.0). The lint workflow image (`OASGEN_IMAGE`) is updated from 1.8.1 to 1.8.2. Documentation, examples, and `Chart.yaml` are updated to reference 1.8.2 throughout; `docs/log.md` gains the 1.8.2 changelog section and `docs/overview.md` / `docs/usage.md` carry the corresponding notes.

### Maintenance

- Added `.github/CODEOWNERS` naming the maintainers team (replacing individual logins) so review requests route to the team automatically.
- CI: bumped `krateo-blueprints/charts` shared workflow from 1.4.4 to 1.14.1 (dependabot).


## 0.24.0 — 2026-12-02

## 0.24.0

### oasgen-provider pinned to 1.8.1

The required `oasgen-provider` dependency is updated from 1.6.0 to **1.8.1**. Update your cluster's `oasgen-provider` installation to 1.8.1 before or alongside this chart version.

The pin affects the lint workflow's render-check and preflight-refs steps, plus the retracted-pin guard. All documentation references (README, chart description, `docs/`, `llms.txt`, and both example READMEs) now reflect 1.8.1.

### CI

- Shared reusable workflows updated from 1.x to **3.5.1** across `lint.yaml`, `security.yml`, `release-notes.yaml`, and `release-oci.yaml`. 3.5.0 was skipped because its `release-oci` pinned a dead charts index-gate; 3.5.1 corrects that.
- CI secret renamed from `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN` for consistency across Krateo orgs. The old secret remains in place, so this is a safe rename with no deployment impact.


