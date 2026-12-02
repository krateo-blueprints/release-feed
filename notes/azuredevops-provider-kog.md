## 0.24.0 — 2026-12-02

## 0.24.0

### oasgen-provider pinned to 1.8.1

The required `oasgen-provider` dependency is updated from 1.6.0 to **1.8.1**. Update your cluster's `oasgen-provider` installation to 1.8.1 before or alongside this chart version.

The pin affects the lint workflow's render-check and preflight-refs steps, plus the retracted-pin guard. All documentation references (README, chart description, `docs/`, `llms.txt`, and both example READMEs) now reflect 1.8.1.

### CI

- Shared reusable workflows updated from 1.x to **3.5.1** across `lint.yaml`, `security.yml`, `release-notes.yaml`, and `release-oci.yaml`. 3.5.0 was skipped because its `release-oci` pinned a dead charts index-gate; 3.5.1 corrects that.
- CI secret renamed from `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN` for consistency across Krateo orgs. The old secret remains in place, so this is a safe rename with no deployment impact.


