## 0.9.0 — 2027-01-02

### New Features

**zendesk-organisations** support rules now accept `definitionNamespace` within `organisations[].supportRules[]`.

- Service `ownerGroups` are granted `get` permissions on the named `CompositionDefinition` object.
- Disabled by default.
- If the namespace does not exist, the permission is omitted without failing the update.


## 0.8.0 — 2027-01-02

### Features

Support requests can now carry a category and a subcategory. Service owners can configure which categories are available and map each to a specific support queue.

These settings are off by default; existing installations behave unchanged unless configured.

A new chart, `zendesk-organisations-crd`, is introduced. If you enable category and queue settings, install this chart before installing `zendesk-organisations`.


## 0.7.0 — 2027-01-01

## Breaking

*   Default Zendesk field IDs have been removed. You must now explicitly set `restDefinitions.request.referenceFieldId` and `requestKind.fieldId`. The chart will fail to render if these are unset, specifying the missing configuration. `ticketFormId` is now optional.

## New Features

*   Closed request copies can be automatically deleted after a configured duration. Set `retention.afterClosed` (in whole hours) per organisation. This is disabled by default and requires Kyverno 1.19+ with the cleanup controller. This retention policy does not affect data stored in Zendesk.

## Improvements

*   Configuration error messages now identify the missing setting without echoing its value.


## 0.6.0 — 2027-01-01

### Breaking

- `retention.afterClosed` now accepts only "0". Any other value is refused.
- Retention of closed requests requires Kyverno 1.16.0 or later.
- The `verbose` value was removed from RestDefinition annotations.

### Features

- The provider can keep a list of help desk requests at the service desk, including those sent by mail. This is off by default.
- Retention policies are available for copies of closed requests.
- Chart icon URLs now point to specific commits to prevent breaks during version releases.

### Maintenance

- CI workflows updated to use shared reference checks (3.13.0).
- Bumped `krateo-platformops/.github` workflows to 3.10.8.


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


