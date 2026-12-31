## 0.3.24 — 2026-12-31

### Breaking

- Chart validation now enforces patterns on all text fields before rendering; values not matching their field's pattern stop rendering until corrected.
- Register `baremetal-host 0.8.4` before `kubernetes-cluster 0.17.16` due to default `lifecycleApiVersion` movement.
- The undeclared `join.cpEndpointPolls` value is no longer read.

### Fixes

- Restored acceptance of values previously valid in `baremetal-host 0.8.3` and `kubernetes-cluster 0.17.15`: `resourceClass`, `ownerProjectId`, `oobIp`, empty `podCIDR` and `serviceCIDR`, `~` and `^` ranges in `cni.version` (now quoted), relative `conformance.outputDir` (now quoted), and `drainTimeout 0`.
- Text fields are quoted where charts write them.
- `baremetal-host`: `configurationRef` declares name and namespace, `image` declares its fields, and `ports[].pxe_enabled` must be a boolean.

### Dependencies

- `oasgen-provider` and `rest-dynamic-controller` updated to 1.24.0.


## 0.3.23 — 2026-12-26

### Breaking

*   `configurationRef.namespace` values that differ from the resource's own namespace are now rejected during render and validation. Previously, mismatched namespaces were silently ignored.
*   The default for `configurationRef.namespace` is now empty.

### Fixes

*   BaremetalHost children are now assigned the namespace actually used for configuration.
*   Drain-gate renders the drain identity in the namespace where it installs.
*   Added `scripts/check-configuration-ref.py` to enforce configuration reference validation.


## 0.3.22 — 2026-12-25

### Breaking

- `network.dnsServers` now defaults to `[]`. Blades use DHCP-provided resolvers. Set `["8.8.8.8"]` to retain previous behavior.
- `cni.manifestUrl` now defaults to Flannel v0.29.0 instead of `latest`.
- Network link IDs are now `port0`, `port1`, etc., replacing `eno1`/`eno2`.
- These changes apply only to blades deployed after upgrading.

### Features

- `controlPlane.advertiseSubnet` selects the address a single control plane advertises.
- Package and image sources are overridable via new values: `sources.kubernetesApt`, `containerdApt`, `containerdAptSuite`, `helm`, `ciliumCharts`, `hydrophone`, `registryMirrors`, and `kubeVip.image`.
- Registry mirrors are written as containerd `hosts.toml` files.

### Fixes

- Screen scripts updated to improve mutation testing coverage and assert failure reasons correctly.
- Added `scripts/check-node-network.py` and `scripts/check-sources-overridable.py`.


## 0.3.21 — 2026-12-24

### Breaking

- Clusters built before `kubernetes-cluster` chart version 0.17.13 require a one-time RBAC update. The drain identity must be granted `delete` permissions on nodes. Refer to `docs/KUBERNETES-CLUSTER.md` for the role fix.

### Fixes

- Removed workers now have their Kubernetes Node objects deleted automatically after undeployment. Previously, surviving Node objects caused re-added workers to re-register as Ready but SchedulingDisabled. A new Job (`delete-node-<cluster>-<node>`) handles cleanup once the BaremetalNode reports `available`.


## 0.3.20 — 2026-12-24

### Breaking
- **baremetal-host 0.8.3**: The default `lifecycleApiVersion` has moved to `v0-8-3`. Users must register `baremetal-host 0.8.3` before previous versions.

### Changes
- Updated `baremetal-host` to 0.8.3 and `kubernetes-cluster` to 0.17.12; error messages reworded in both charts.
- CI GitHub Actions are now SHA-pinned with version comments.
- `measure-serving-window.py` default watch time now derives from the core-provider version (300s + grace window) rather than a fixed 300s.

### Fixes
- Validation screens (`check-undeploy-blocked-marker`, `check-screens-are-wired`, `check-properties-fixture`) now include self-tests and correct exit codes to prevent false positives.
- Unsorted filesystem listings in validation scripts are now explicitly classified or sorted to ensure deterministic output.
- Validation screen guards now fail with named arms instead of generic tracebacks when conditions are not met.


## 0.3.19 — 2026-12-23

### Breaking

*   Existing clusters require a one-time manual patch to the drain ClusterRole to allow draining workers running DaemonSet pods. See the troubleshooting documentation for instructions.

### Fixes

*   **Drain credential publishing:** Adds bounded retries and extended waits for the token controller. Previously, drain operations failed silently if credentials were not published in time.
*   **Drain permissions:** Grants the drain ServiceAccount permission to GET DaemonSets. Previously, draining workers hosting DaemonSet pods failed with forbidden errors.
*   **Bootstrap failure reporting:** `cp-init.sh` now reports the specific stage and exit code on failure. Previously, failures after initialization left stale markers and hung without logs.
*   **Node locking:** Controller now retries node transitions when Ironic returns a `NodeLocked` 409 error. Previously, these operations parked unresolved indefinitely.
*   **Worker undeploy:** Draining workers retain their `BaremetalHost` resource until the drain Job succeeds. Previously, hosts could be deleted mid-drain during upgrades.
*   **Scripts:** Fixes Python `SyntaxWarning` in screen flags checks caused by unescaped regex in docstrings.

### Dependencies

*   Pin `oasgen-provider` and `rest-dynamic-controller` to 1.20.0. Bump GitHub Actions workflows to 3.10.6.


## 0.3.18 — 2026-12-21

## 0.3.18

### kagent example: provider-neutral model config

The `ironic-kog-expert` Agent example previously referenced a `vertex-gemini` ModelConfig that required a GCP project to follow the quickstart. That ModelConfig file also contained a real GCP project ID.

The Agent now references `default-model-config`, which the kagent chart creates for whichever provider is chosen at install time. The Vertex AI ModelConfig file is removed. The README and quickstart docs are updated to show how to point the agent at an LLM gateway or any OpenAI-compatible endpoint instead.

No chart or operator changes in this release.


## 0.3.17 — 2026-12-21

## 0.3.17

### Bug fixes

**Worker drain was broken in kubernetes-cluster 0.17.6.** The drain Job referenced
`bitnami/kubectl:1.31`, a tag that no longer exists on Docker Hub. The Job could never
start, and `workers.removed[]` waits for it, so removing a worker could never complete.
The image is now `registry.k8s.io/kubectl` at the cluster's own `k8sVersion`, which
upstream publishes for every release. A new `workers.drainImage` value overrides it if
needed.

**`make check` was falsely red on working copies with agent worktrees.** The
retired-key-instructions screen walked into `.claude/worktrees/agent-*/` — six extra
copies of this repo — and reported 204 spurious failures. The walk now prunes any
directory that contains its own `.git` (worktrees, vendored clones, submodules) and
names every pruned path in its output.

**Chartrepo readiness probe was stale.** `local/chartrepo.yaml` named
`baremetal-host-0.6.4.tgz` while the live chart had moved to 0.8.2. Because the
ConfigMap merges rather than prunes, the probe stayed green while pointing at an artefact
nothing uses. The probe path is now updated to `baremetal-host-0.8.2`.

### New CI checks

- `check-reusable-pin-agreement.py` — requires that every sha-pinned call to a shared
  reusable workflow uses a single commit across all callers. Catches split-sha and
  version-skew problems that previously had no enforcement.
- `check-absolute-home-paths.py` — rejects macOS home paths and Linux checkout paths
  baked into tracked files. Six files previously carried one workstation's absolute
  path; all are now derived at runtime.
- `check-lab-cd-versions.py` now also verifies that the chartrepo readiness probe names
  a `.tgz` whose version matches the current `Chart.yaml`.

### Other changes

- Probe scripts (`lab-probe-receiver-questions.sh`, `probe-adoption-pending.sh`) now
  accept a single `CLUSTER_NAME` override; derived values (container name, kubeconfig,
  context) follow from it. Previously the scripts were hard-coded to one cluster.
- Docs and example manifests renamed the worked example from `ettore` to `sample` across
  14 files (38 occurrences). No functional change.
- `hack/preflight-refs.py` now scans this repo's own charts (previously skipped all
  `charts/` directories) and handles bare Docker Hub image names.
- `krateo-platformops/.github` reusable workflows bumped 3.8.1 → 3.10.2.
- `krateo-blueprints/charts` pinned-uses workflow bumped 1.15.0 → 1.15.2.


## 0.3.16 — 2026-12-08

## 0.3.16

### baremetal-host 0.8.2 / kubernetes-cluster 0.17.5

**baremetal-host** is bumped to **0.8.2** and **kubernetes-cluster** to **0.17.5**.
Any manifest or compositiondefinition that pins `lifecycleApiVersion: v0-8-1` should be
updated to `v0-8-2`.

### Bug fixes

**Clean sequencing and completion gate** (`baremetal-host`): When `cleanSteps` was set,
the chart emitted `clean` and `provide` (or `inspect`) simultaneously. Ironic accepted
whichever arrived first and rejected the other with HTTP 400. The order is now
`inspect → clean → provide`. `provide` is held back until positive evidence that the
clean completed: the clean NodeProvision CR exists, `status.clean_step` is an empty map,
and `status.provision_updated_at` is strictly after the CR's `creationTimestamp`.
`clean_step` and `provision_updated_at` are added to the node OAS and to
`additionalStatusFields`.

**Clean CR pruned during `clean wait` / `clean hold`** (`baremetal-host`): The guard that
kept the clean CR rendered covered only `manageable` and `cleaning`. During `clean wait`
the CR was pruned and re-created at `manageable` with a fresh `creationTimestamp`,
resetting the baseline the completion gate compares against, causing the node to clean
forever or stall indefinitely. The guard now keeps an existing clean CR rendered through
`cleaning`, `clean wait`, and `clean hold`; it still never creates one outside
`manageable`. (`clean hold` is an unbounded state — a node sits there until an operator
sends `unhold` — so the hazard there is not a brief race.)

**`clean-after+inspect` test expectation was wrong** (tests): The expectation was copied
from the `clean+inspect` profile (CR absent) rather than the correct `clean-after+inspect`
precondition (CR present). The chart was correct; the three missing cells are added and
the comment corrected.

**Chart-selection probe namespace collision** (tests): The probe hardcoded the namespace
`csel-probe`. A run killed or timed out before cleanup left the namespace behind, causing
every subsequent run to VOID. The namespace is now `csel-probe-<pid>-<epoch>`.

### CI

Reusable workflow pins updated from `krateo-platformops/.github` **3.5.1 → 3.8.1**
(all four callers: `release-chart`, `release-notes`, `lint`, `security`).


## 0.3.15 — 2026-12-07

## 0.3.15

### Chart changes

**baremetal-host** — `spec.undeploy: true` on a node whose provisioned state cannot be read (empty lookup) now emits an `undeploy-blocked` ConfigMap marker instead of silently dropping the instruction. Without this, an `active` node with an empty-state lookup stayed powered and provisioned with no record of the skipped instruction. The marker disappears on the next reconcile once the state is readable; it drives no transition.

**kubernetes-cluster 0.17.4** — A typed `controlPlane.endpoint` is now validated before it is used: in-subnet membership and duplicate-address (arping) checks that previously ran only when deriving the VIP now also run when the operator supplies one. An out-of-subnet or already-occupied address now fails with a clear diagnostic rather than at a bare `test -n` check far from the cause.

**kubernetes-cluster 0.17.3** — Subnet derivation in `cp-init.sh` and the replica `join.sh` now uses mask-aware arithmetic at four sites that previously sliced the first three octets. Clusters on anything other than a /24 were picking the wrong interface or probing outside their own subnet.

### Dependency

oasgen/rdc pinned from 1.8.3 to 1.8.5. 1.8.4 fixed a Helm wait that passed against a resource that was never created; 1.8.5 fixed a condition written upstream of a status update being silently discarded by that write (affects `SpecChangeNoUpdateVerb`). 1.8.6 and 1.8.7 ship undocumented fallback release bodies and were not pinned.

### Documentation

- `controlPlane.endpoint` is not required for HA; the chart falls back to `publishedCpEndpoint`. `values.schema.json`, `values.yaml`, and two docs previously said "required" — corrected.
- `managementCluster.apiUrl` live instructions removed; the key was deleted in chart 0.13.25.
- The kubernetes-cluster ingress matrix is split into separate management-cluster and workload endpoint tables. Three stale version pins in that README corrected.
- Both chart READMEs incorrectly stated that registering a new version stops the previous one being served. The old version is removed only once nothing references it; the break happens at pruning after migration, not at registration.

### Tests and tooling

A 154-cell chart transition-selection test covers all 14 provision states × 11 value profiles against a live cluster. It exposed a concurrent `clean`+`provide` emission at `manageable` (the second request reaches Ironic in an invalid state); this is filed as #259 and not fixed here — three cells are recorded as `KNOWN-DEFECT` and will flip to failures once the chart fix lands.

A new ratchet in CI now fails when a published release carries a fallback body instead of notes (10 of 16 prior releases shipped that way undetected). A nightly mutation sweep ratchet flags uncovered rules per screen without blocking PRs.


