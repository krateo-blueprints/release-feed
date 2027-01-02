## 0.7.0 — 2027-01-02

### Features

*   The auth-bridge can now be configured to require the caller's token.
*   New entries in `values.yaml` and `values.schema.json` support this configuration.
*   Added `chart/templates/auth-bridge-caller-token.yaml` to deploy related resources.
*   Added `chart/scripts/make-caller-token.py` for token handling.
*   Updated sample manifests and examples to reflect the new configuration options.


## 0.6.6 — 2027-01-02

- Updated documentation and example configurations to reference version 0.6.6.


## 0.6.5 — 2027-01-02

### Fixes
*   Updates to `Subnet`, `Port`, and `FloatingIP` resources are now correctly propagated to OpenStack. Previously, modifications to these resources were not applied.

### Features
*   Configuration now accepts an optional request identifier.


## 0.6.4 — 2027-01-01

### Fixes
- Prevents the `NeutronTag` document from being deleted when downgrading the operator to a previous version.


## 0.6.3 — 2026-12-26

Example compositions and documentation now reference version `0.6.3`.

Tag `0.6.2` was created but not published because the example composition referenced `0.6.1`, causing the release preflight check to fail.

*   Updated `examples/neutron-operator/composition.yaml` to reference chart version `0.6.3`.
*   Updated documentation (`docs/api.md`, `docs/usage.md`, `examples/neutron-operator/README.md`) to reflect the correct version.


## 0.6.2 — 2026-12-26

### Breaking

*   Requires `oasgen-provider` 1.6.0 or later.

### Bug Fixes

*   Custom Resources no longer remain permanently unresolved when Neutron refuses a create request due to capacity constraints (e.g., `OverQuota`, `IpAddressGenerationFailure`). These 409 errors are now retried automatically. Previously, the operator treated them as final failures.

### Documentation

*   Clarified upgrade procedures: downgrading below a version that introduced a kind requires deleting objects of that kind first.
*   Documented manual resolution steps for create operations with unknown outcomes where no `findby` is declared.


## 0.6.1 — 2026-12-25

### Bug Fixes

*   Fixed an upgrade failure occurring when adding `NeutronTag` to existing installations. Previously, if `tag` had no group defined, it defaulted to `network.openstack.krateo.io`. Since `ResourceGroup` is immutable, this caused upgrades to fail on every retry. `tag.resourceGroup` now defaults to empty, inheriting the network's group unless explicitly specified.

### Documentation

*   Updated example Composition and documentation to reference chart version 0.6.1.
*   Added link to upstream Neutron bug regarding 500 errors on deleted resources.


## 0.6.0 — 2026-12-24

### Breaking
*   Tag values now reject `.`, `..`, `,`, `+`, `@`, and unescaped characters. Existing resources using these characters may fail validation on update.
*   Admission refuses non-ID `resource_id` values and unsafe path segments.
*   Chart configuration key `requestFieldMapping` is replaced by `fieldMapping`.

### New Features
*   Added `NeutronTag` kind. Manages exactly one tag on a Neutron resource using single-tag endpoints, leaving other tags untouched.

### Bug Fixes
*   Fixed deletion hangs when underlying Neutron resources are already gone. Neutron returns 500 instead of 404 for tags on deleted resources; the operator now observes via filtered list to avoid errors and complete finalization.
*   Fixed CI crashes when observing body-less responses (204) from Neutron single-tag GET endpoints.

### Changes
*   Updated examples and documentation to version 0.6.0.
*   Test harnesses now wait for Configuration CRDs before applying to prevent race conditions.
*   Test stand-ins now simulate Neutron 500 errors on deleted resources to verify operator behavior.


## 0.5.0 — 2026-12-23

# 0.5.0

## Breaking

- The chart schema now validates `authBridge` strictly and refuses unknown keys. Existing values containing unsupported fields under this section will fail Helm validation.

## Changes

- CI preflight checks migrated to the shared reusable workflow (v3.13.0), removing the local `hack/preflight-refs.py` script.
- Image reference validation now correctly handles split keys, bare Docker Hub names, and digests.
- Example Composition and documentation updated to version 0.5.0.


## 0.4.1 — 2026-12-21

## 0.4.1

### Documentation fix

The 0.4.0 chart was never published because the release check rejected it: the example `Composition` still referenced `composition.krateo.io/v0-3-0` instead of the current API version. 0.4.1 carries the identical code change as 0.4.0 with the example and documentation corrected.

**Files updated:** `docs/api.md`, `docs/log.md`, `docs/usage.md`, `examples/neutron-operator/README.md`, `examples/neutron-operator/composition.yaml`.

No code changes from 0.4.0.


## 0.4.0 — 2026-12-21

## 0.4.0

### Breaking

**`authBridge.osInterface` is now required** — the previous default of `internal` only worked where OpenStack internal endpoints are reachable; on any other network, installs appeared to succeed but every API request failed silently. The chart now fails to render when this key is unset, naming it and its allowed values (`internal`, `public`, `admin`). Existing installs that set `internal` explicitly continue to render identically.

Required action: add `authBridge.osInterface` to your values before upgrading.

### Changes

- Removed `trivy.yaml` from the chart; Trivy was rejecting the chart's `CHART_VERSION` placeholder before reaching the values scan, so the file had no effect. The underlying gap is tracked in the shared security workflow.
- Added `chart/ci/render-values.yaml` so the shared release gate can render the chart for linting and misconfiguration scanning.
- Lint now verifies the `osInterface` requirement: unset and unknown values fail; each allowed value renders correctly.
- Updated docs (`configuration.md`, `quickstart.md`, `usage.md`) and example composition to reflect the required field.


## 0.3.0 — 2026-12-21

## 0.3.0

### Breaking

- **auth-bridge readiness probe moved from `/` to `/_bridge/ready`.**  The old `/` endpoint now proxies upstream; `/_bridge/ready` answers independently of whether Keystone accepts the credentials. Update any out-of-band health checks that targeted `/`.
- **oasgen-provider >= 0.62.0 required** when deploying the new tag kinds. The README minimum is updated. Existing kinds are unaffected.
- **ValidatingAdmissionPolicy requires Kubernetes >= 1.30** (see tag-uniqueness section). Set `tagUniquenessPolicy.enabled=false` on older clusters.

### New kinds: NeutronNetworkTags, NeutronSubnetTags, NeutronRouterTags

Three new kinds manage the complete tag set of a Neutron network, subnet, or router via `PUT /v2.0/<resource>/{id}/tags`, restoring it on drift. Tags are compared as a set (order-independent), so Neutron's unordered response does not trigger spurious reconciliation. `notFoundBody` is set on the GET verb because `GET .../tags` returns `200` with an empty set rather than `404`.

Neutron's tagging extension does not allow tags on the resource's own POST or PUT; the sub-resource endpoint is the only supported path, which is why separate kinds are needed.

### One-owner enforcement per tag set

Two `NeutronNetworkTags` CRs for the same network silently overwrite each other's tags on every resync, and deleting either clears all tags. The chart now ships a `ValidatingAdmissionPolicy` and `Deny` binding per tag kind that:

- Requires `metadata.name == spec.<resource>_id` on CREATE and UPDATE, so a second CR for the same resource is an `AlreadyExists`.
- Makes the resource ID immutable, preventing a CR from being re-pointed to a different resource.

`tagUniquenessPolicy.namespace` further restricts tag CRs to a single namespace, closing the cross-namespace gap.

### auth-bridge: openrc Secret support

New value `authBridge.openrcSecret` names a Secret of `OS_*` environment variables (e.g. an OpenStack-Helm `keystone-keystone-admin`). When set, the auth-bridge mounts that Secret and authenticates through openstacksdk's `envvars` cloud — no `clouds.yaml` required. The existing `cloudsSecret` path is unchanged and remains the default when `openrcSecret` is unset.

The proxy script is now aligned with openstack-keystone-operator-kog's and gains:

- Credential re-read while running — a rotated password takes effect without a pod restart.
- New `credentialRetrySeconds` (default `300`): after Keystone rejects credentials, further calls are suppressed until credentials change or the interval elapses, preventing account lockout from a stale password.
- `/_bridge/ready` and `/_bridge/auth` endpoints (readiness no longer depends on Keystone accepting credentials).

### CI

- Pre-release channel (`prerelease.yaml`, workflow_dispatch): publishes a chart to `oci://ghcr.io/krateo-blueprints/charts` at `X.Y.Z-main.g<sha7>` before any tag, with the stamped CompositionDefinition and examples as a run artifact.
- `hack/test-auth-bridge.py` runs as a lint gate with openstacksdk pinned to the version the auth-bridge image ships.
- `hack/validate-tag-kinds.py` enforces policy/binding presence, group, plural and version rules in CI.

### Dependency updates

`azure/setup-helm` 4→5, `actions/setup-python` 5→7, `actions/checkout` 4→7, `krateo-platformops/.github` lint-docs 1.0.0→2.2.0. CI secret `CHARTS_PUBLISH_TOKEN` renamed to `PACKAGES_TOKEN` (the old secret still exists; no action needed before merging).


