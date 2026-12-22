## 0.5.1 — 2026-12-22

## 0.5.1

### Chart

The chart now declares a minimum `oasgen-provider` version of **1.17.0** via a Helm annotation. Previously, no machine-readable constraint existed — only prose in the docs — and `usage.md` still said TODO. This makes the requirement visible to anything that installs or validates the chart.

No rendered Kubernetes objects change; this is annotations and documentation only.

### End-to-end test fixes

Two test isolation bugs were resolved:

- The `history` case was occasionally failing its `only_show_request` assertion because the `conversation` case before it never deleted its object. That object's controller re-read the Zendesk comments on every resync (120 s), polluting the history case's observed call list depending on resync timing. The conversation case now deletes its object before the history case runs.
- The e2e suite now reads the required `oasgen-provider` version from the chart annotation instead of hard-coding it in the script, so the two stay in sync automatically.

### Dependency updates

Third-party images pinned to latest stable digests.


