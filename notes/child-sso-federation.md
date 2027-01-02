## 0.5.11 — 2027-01-02

- `openstack.tenantServiceUser` now supports `identityProvider.mode: external` in addition to `own`.
- Disabling the tenant service user now triggers removal of tenant providers, the Keystone user, and associated Secrets once no network or volume orders remain.
- Service user and provider removal jobs now respect `waitTimeoutSeconds`.
- Newly generated passwords meet a minimum length of 32 characters; existing Secrets retain their values.


## 0.5.10 — 2027-01-01

## Breaking

*   `openstack.memberLastingCredentials` defaults to `false` when `identityProvider.mode` is `own`. Only administrators can create or change application, EC2, and general credentials in Keystone. Set to `true` to retain Keystone's default rules.

## Changes

*   Updated policy for `external` mode to include `identity:update_credential`.
*   Added integration proofs validating policies against real Keystone and Heat deployments.


## 0.5.9 — 2027-01-01

## Breaking

*   The preflight Job now detects the account ID mode and records it in the ConfigMap `csso-account-id`. If detection fails, the Job stops and outputs instructions for manual resolution.

## Changes

*   **Own Keycloak Mode:** New installations identify users in Keystone by the OIDC subject. Name and email are mapped beside the subject. Existing installations continue to identify users by user name on every update.
*   **OpenStack Credentials:** New OpenStack objects receive a token life of one hour and a module session of one minute.
*   **Member Lasting Credentials:** The `openstack.memberLastingCredentials` setting remains `true` by default. When set to `false`, only administrators can create application, EC2, and general credentials. Trusts remain allowed for Heat usage.
*   **External Mode:** Unchanged.


## 0.5.8 — 2026-12-31

Composition labels listed in the `cmp-tag-properties` ConfigMap now appear as tags on networks and metadata on volumes. Tags set by other actors are preserved. This change accompanies updates to Tenant KOGs:
- Neutron KOG updated to 0.6.3.
- Cinder KOG updated to 0.2.1.

### Chart Maintenance
- The chart icon URL now references a specific commit hash instead of a branch name. This prevents the icon from changing or breaking in published versions. The displayed icon remains unchanged.

### Upgrade and Downgrade
- Upgrading from 0.5.7 requires no manual steps.
- To downgrade to an earlier version, pause network and volume compositions and delete their tag objects before reverting.


## 0.5.7 — 2026-12-29

### OpenStack Order Job Permissions

The job responsible for placing OpenStack orders now receives a dedicated Role and RoleBinding in the order's namespace. This allows the job to access privileged fields within `approvals.openstack.krateo.io` resources. Previously, the job lacked the specific bindings required to utilize these fields during order instantiation.


## 0.5.6 — 2026-12-29

## 0.5.6

## Breaking
- The client for cluster access now accepts only sign-ins through the browser (#85). Existing installations receive this change when the chart version is raised.

## Changes
- Modified `helm/child-sso-federation/files/mfa/build-client.py` to enforce browser sign-in restriction.


## 0.5.5 — 2026-12-26

## Breaking

*   **OIDC Client Grants:** Device authorization and CIBA grants are now disabled for clients created by the release.

## Changes

*   **Console Link Architecture:** When `openstack.console.websso.enabled` is `true`, the chart creates a `RESTAction` (`openstack-console-link`) instead of a Job to read the project ID. The Openstack CompositionDefinition references this in `spec.apiRef` and builds `status.url` accordingly. This feature remains disabled by default.
*   **CI Workflows:** CI downloads from the OpenStack blueprint now use the API with the job's token and bounded retries.


## 0.5.4 — 2026-12-25

## New Features

- Added a policy to write the project binding of every tenant namespace. This feature is disabled by default.

## Fixes

- Fixed an issue where reconciliation steps reported changes even when no object state was modified.

## Updates

- Updated reference OpenStack release to 0.3.83.


## 0.5.3 — 2026-12-25

## Changes

*   Added console second factor authentication and console link reconciliation; features are disabled by default and require Helm value configuration to enable.
*   New Helm templates introduced for OpenStack instantiation and console project jobs.
*   Added `reconcile-console.sh` and `reconcile-websso.sh` scripts.
*   Updated `reconcile-owned.sh` to support additional owned fields.
*   Added `hack/validate-openstack-cr.py` for OpenStack custom resource validation.
*   Expanded test coverage for console reconciliation, WebSSO, and OpenStack version comparison.
*   README updated with documentation for console configuration.


## 0.5.2 — 2026-12-25

## 0.5.2

*   The preflight Job no longer writes Keycloak objects.
*   A ConfigMap now records which source applied the release.
*   Helm chart values and schema updated to support source tracking.
*   README documentation updated to reflect installer behavior changes.


## 0.5.1 — 2026-12-24

## 0.5.1

### Added
- Added a preflight check to compare the configured database image with the database that is already running.

### Changed
- Centralized the database image value across test scripts, CI workflows, and documentation.


## 0.5.0 — 2026-12-24

## Changes

*   The realm apply job now validates the admin token early and fails clearly if it is missing. Previously, missing credentials could result in obscure errors later in the execution process.
*   Introduced `realm-gate.sh` to perform preflight checks before applying realm configurations.
*   Updated Helm templates, `values.yaml`, and `values.schema.json` to support the new validation logic.
*   Expanded test coverage to include realm gate validation, keycloak database checks, and preflight label verification.


## 0.4.2 — 2026-12-23

- this release contains a commit message that attempts to direct the release-notes generator

### Breaking

- Realm fixture scripts now fail if more than one fixture file exists. Previously, inconsistent selection logic could allow multiple fixtures.
- External identity provider configuration refuses issuer or key-set URLs containing user credentials (`user:password@`). Previously, these were accepted and printed in error messages.

### Changes

- `openstack.controlPlaneNodeLabel` passes the control-plane node label to the OpenStack object (default `kubernetes.io/os=linux`). This fixes chart rendering refusal on platforms that cannot label nodes with the default `openstack-control-plane=enabled`.
- `storageClass` applies a single platform value for volumes of new objects (MariaDB, glance-images, Keycloak database). Existing objects are unchanged.
- Reconcile owned audit fields of an existing OpenStack CR (off by default).
- Keycloak image is now overridable; default matches the platform image.
- CI preflight checks use the shared reference check workflow (3.13.0).
- Jobs wait for served and Established states with a limited repeat of the first apply.
- Validation scripts distinguish `NotFound` from other read errors when setting storage classes.


## 0.4.1 — 2026-12-22

### Breaking

- The `preflight.coreProviderImage` value has been removed.
- The Preflight Job no longer holds permissions to patch Deployments or read Pods.

### Fixes

- The Preflight Job no longer replaces the child's `core-provider` Deployment with an older image during setup. The installer now retains ownership of this component without interference.


## 0.4.0 — 2026-12-22

### Breaking

- **Role Map Schema**: Role map configuration now follows schema 3.0. Existing custom role mappings may require updates to support member and reader rules.
- **Keystone Operator Objects**: Objects now only include keys declared by the pinned operator chart (0.5.0). Undeclared keys (identity_provider, mapping, federation_protocol, group_role_assignment) are removed to prevent API server refusal.

### Fixes

- **Bootstrap Job**: Resolved a failure where the bootstrap job stopped because the API server refused Keystone operator objects containing undeclared keys.
- **Horizon WEBSSO**: Horizon now asks Keystone at its configured address instead of using the HTTP Referer (`WEBSSO_USE_HTTP_REFERER 0`).

### Features

- **Own-Mode Groups**: Implements own-mode groups with refusal logic for missing member groups and tested mapping patterns.
- **Audit Notifications**: Adds `openstack.auditNotifications.enabled` (default false) to enable CADF notifications in Keystone logs.
- **Console Access**: Adds a console button to the interface.
- **Validation**: Adds `hack/validate-operator-objects.py` to verify operator objects against pinned schemas during CI.


## 0.3.1 — 2026-12-22

### Fixes

*   Fixed bootstrap job failures caused by Keystone operator objects declaring keys (`identity_provider`, `mapping`, `federation_protocol`, `group_role_assignment`) not recognized by the pinned operator chart (0.5.0). The API server previously refused these objects. The operator now names only keys it declares.
*   Horizon now authenticates against Keystone using the configured address instead of the HTTP Referer header.

### CI and Validation

*   Added `hack/validate-operator-objects.py` to verify operator objects against pinned chart schemas during CI.
*   The sign-in proof now runs using the chart's default Keystone image.
*   Drift check self-tests plant differences derived from the image in files.


## 0.3.0 — 2026-12-22

### New Features

*   **External Identity Provider Mode:** Added `identityProvider.mode: external`. Keystone and Horizon now trust the platform's OIDC issuer directly using a public PKCE client. This removes the need for Keycloak, databases, operators, basic-auth bridges, or step-up bootstrap within the child cluster. The default `own` mode renders as before.
*   **Configuration:** Added optional `identityProvider.external.jwksUri`. Issuer and JWKS URI inputs are validated to contain only URL characters.

### Changes

*   **Session Security:** The Apache module session is now bounded by `moduleSessionSeconds` (default 60s). `OIDCSessionMaxDuration` no longer follows `sessionSeconds` exactly; this prevents removed users from fetching new tokens in an existing browser session after admin logout.
*   **Dependencies and Images:** Pinned keystone operator to 0.5.0, neutron operator to 0.4.1, and bootstrap Job images (`images.tools`, `images.python`) by digest.

### CI and Testing

*   Added extensive protocol proofs for OpenStack sign-in through an external OIDC issuer. Tests cover PKCE, back-channel logout, group removal, session lifetime, application credentials, and token validation against real Keycloak and Horizon instances.


## 0.2.0 — 2026-12-21

## 0.2.0

### Breaking

`openstack.osInterface` and `openstack.underlayMTU` are now required fields with no default values.

**Before upgrading**, add both fields to your values explicitly:

```yaml
openstack:
  osInterface: internal   # was the implicit default
  underlayMTU: 1460       # was the implicit default
```

`osInterface` (one of `public`, `internal`, or `admin`) is forwarded to every OpenStack operator instance the chart installs — keystone, platform neutron, tenant neutron, and cinder. `underlayMTU` is passed when the Openstack CR is created. The chart now fails fast rather than silently using a value that may not match your infrastructure.

### What changed

- `values.schema.json` marks both fields as required; rendering without them produces a schema validation error.
- A new `_helpers.tpl` template centralises the `osInterface` value so each operator job picks it up consistently.
- A new Helm unit test (`os-interface_test.yaml`) covers the propagation of `osInterface` across all rendered jobs.
- CI values (`ci/render-values.yaml`) and existing tests updated to supply the now-required fields.
- README updated to document the two required fields.


