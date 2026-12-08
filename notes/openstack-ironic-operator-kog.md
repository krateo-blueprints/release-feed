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


