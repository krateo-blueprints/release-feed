## 0.1.1 — 2026-12-31

## 0.1.1

### Fixes

- **Release check now finds CI test values** — the Helm CI values file was renamed from `ci/values-full.yaml` to `ci/full-values.yaml`, and the release validation script and test fixtures were updated to match. The chart itself is unchanged.


## 0.1.0 — 2026-12-31

## 0.1.0 — first release

Krateo blueprint wrapping [RustFS](https://github.com/rustfs/rustfs) 1.1.0 as a distributed S3 object store. Published to `oci://ghcr.io/krateo-blueprints/charts/rustfs` on the **operators** channel.

### What is included

- **Distributed S3 store** — four replicas, one drive per pod, mandatory pod anti-affinity (requires four schedulable nodes).
- **Object Lock** — buckets are created with Object Lock on; retention mode and period are per-bucket values.
- **SSE-KMS via OpenBao** — store pods authenticate with their ServiceAccount (Kubernetes auth); no token is distributed. The Transit key and mount path are values; the render refuses an http address or a static token.
- **In-cluster root credential** — a Job generates the Secret on first install; the credential is never a Helm value and is not in any render.
- **Retain StorageClass** — created by this chart (`reclaimPolicy: Retain`, `WaitForFirstConsumer`). Helm never owns the distributed PVCs; uninstalling leaves the disks, PVs and objects intact. The e2e confirms PVC uids, objects and locks survive an uninstall/reinstall cycle.
- **Declarative buckets and identities** — names are values; each identity gets one IAM policy and one Secret in the consumer's namespace.
- **NetworkPolicy** — S3 ingress from listed peers only; egress to store peers, DNS and OpenBao as explicit address blocks.

### Known issue — restart required after first install

After a first installation (or after all servers were stopped), wait until all four servers have been available for 45 seconds, then restart them one at a time:

```
kubectl -n <namespace> rollout restart statefulset/rustfs
```

Without this, several servers can refuse encrypted requests simultaneously for a few seconds once an hour. RustFS has fixed the root cause upstream but has not released it yet. Details and workaround: `docs/evaluation-results.md`.

### Not yet tested

Update in place, backup restore, and operation with blocked network connections.

### Fixes in this tag

- Bootstrap Job name now includes a hash of the config and pod spec, so a changed configuration produces a new Job rather than a Kubernetes-rejected attempt to mutate an existing one. Two stores can be installed in the same namespace without conflict.

### Docs

`docs/backup.md` documents that **this blueprint makes no backups**. Object Lock and four servers do not protect against losing the cluster, its disks, or the OpenBao key. Two tested methods for copying a bucket are provided (`aws s3 sync` and `examples/backup/copy.sh`), with a comparison of what each one preserves and loses.


