### [krateo-blueprints/openstack-network-blueprint 0.1.7](https://github.com/krateo-blueprints/openstack-network-blueprint/releases/tag/0.1.7) — 2027-01-02

*   Order edits now either reach OpenStack or are refused.
*   Configuration schema updated to accept an optional request ID.
*   Chart templates updated for network, router, router-interface, subnet, and tag-properties resources.

[full note](notes/openstack-network-blueprint.md)

---

### [krateo-blueprints/openstack-volume-blueprint 0.1.4](https://github.com/krateo-blueprints/openstack-volume-blueprint/releases/tag/0.1.4) — 2027-01-02

- Volume order edits now reliably reach OpenStack or are explicitly refused, preventing silent failures during volume modifications.
- Added optional request ID support for tracking volume operations.
- Updated configuration, usage, and example docs to reflect new order edit behavior and request ID options.

[full note](notes/openstack-volume-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.182](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.182) — 2027-01-02

*   The installer must be updated to carry this release's component entry for `selfservice-status`, which defines an additional field.
*   **tenant-onboarding** and **user-layouts** now support `trigger: person`, allowing them to start from authn's Person object instead of the session Secret. The default behavior remains unchanged (`secret`).
*   When using `trigger: person`, namespaces associated with deleted accounts are annotated with `krateo.io/tenant-retired`.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/zendesk-provider-kog 0.9.0](https://github.com/krateo-blueprints/zendesk-provider-kog/releases/tag/0.9.0) — 2027-01-02

**zendesk-organisations** support rules now accept `definitionNamespace` within `organisations[].supportRules[]`.
- Service `ownerGroups` are granted `get` permissions on the named `CompositionDefinition` object.
- Disabled by default.

[full note](notes/zendesk-provider-kog.md)

---

### [krateo-blueprints/openstack-cinder-provider-kog 0.3.0](https://github.com/krateo-blueprints/openstack-cinder-provider-kog/releases/tag/0.3.0) — 2027-01-02

*   The auth-bridge can now be configured to require the caller's token.
*   New chart templates added for caller token handling (`auth-bridge-caller-token.yaml`) and resource validation (`vap-create-only.yaml`).
*   Chart values and schema updated to support new authentication options.

[full note](notes/openstack-cinder-provider-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.90](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.90) — 2027-01-02

- Added image builds for masakari, ceilometer, barbican, and gnocchi supporting OpenStack 2026.2.
- Implemented a limit on access duration after a sign-in session is ended.
- The Neutron network agent now restarts automatically if it hangs following an Open vSwitch restart.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.181](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.181) — 2027-01-02

*   **Installation Order:** Apply `child-platform-profile-crd` before the profile during installation or upgrades.
*   **Console Sign-In Levels:** Approved blueprint versions can now enforce specific sign-in levels for their consoles. The gate-writer records the level, and customer platforms enforce it during rendering. This feature is disabled by default.
*   **Tenant Onboarding:** Child control planes are now counted from Vcluster compositions. `ChildPlatformProfile` introduces the `childAccess.readers` list. The `childAccess.collectorServiceAccount` field is deprecated but remains functional if the readers list is empty.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/openstack-keystone-operator-kog 0.7.0](https://github.com/krateo-blueprints/openstack-keystone-operator-kog/releases/tag/0.7.0) — 2027-01-02

The auth-bridge now supports requiring the caller's token. This update introduces new Helm templates and validation scripts to enforce the new authentication contract. Users configuring the auth-bridge should review the updated `values.yaml` and associated templates for new configuration options.
The chart icon URL now references a specific commit hash instead of a branch name. This prevents the icon from changing or breaking for already-published versions, as branch-based icons can change over time. The icon file content remains byte-identical to the previous version.

[full note](notes/openstack-keystone-operator-kog.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.7.0](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.7.0) — 2027-01-02

*   The auth-bridge can now be configured to require the caller's token.
*   New entries in `values.yaml` and `values.schema.json` support this configuration.
*   Added `chart/templates/auth-bridge-caller-token.yaml` to deploy related resources.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/openstack-glance-operator-kog 0.3.0](https://github.com/krateo-blueprints/openstack-glance-operator-kog/releases/tag/0.3.0) — 2027-01-02

*   **Auth-bridge caller token:** The auth-bridge now supports requiring the caller's token. New configuration options, templates (`auth-bridge-caller-token.yaml`), and scripts (`make-caller-token.py`, `validate-caller-token.py`) are included to support this workflow.
*   **Chart icon stability:** The chart icon URL now references a specific commit hash instead of a branch name. This prevents icons from changing or breaking for already-published chart versions.
*   Updates to `configuration.md`, `quickstart.md`, and `usage.md` reflect the new authentication capabilities.

[full note](notes/openstack-glance-operator-kog.md)

---

### [krateo-blueprints/child-sso-federation 0.5.11](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.11) — 2027-01-02

- `openstack.tenantServiceUser` now supports `identityProvider.mode: external` in addition to `own`.
- Disabling the tenant service user now triggers removal of tenant providers, the Keystone user, and associated Secrets once no network or volume orders remain.
- Service user and provider removal jobs now respect `waitTimeoutSeconds`.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.6.6](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.6.6) — 2027-01-02

- Updated documentation and example configurations to reference version 0.6.6.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.6.5](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.6.5) — 2027-01-02

*   Updates to `Subnet`, `Port`, and `FloatingIP` resources are now correctly propagated to OpenStack. Previously, modifications to these resources were not applied.
*   Configuration now accepts an optional request identifier.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.39.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.39.0) — 2027-01-02

- Added `auth.externalSecret.controllerServiceAccount` to name the External Secrets controller service account. When configured, the chart permits token creation for the service account of each SecretStore by name. This supports External Secrets installations with `rbac.serviceAccountTokenCreate` set to `false`. The setting is off by default; no resources are rendered unless a name is provided.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.24.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.24.0) — 2027-01-02

*   Removed the `keycloak-operator-view` RoleBinding from the `keycloak-operator` chart. The operator previously requested unused permissions from the cluster's built-in `view` role.
*   Added a validation check to ensure all RoleBindings defined by the chart reference roles provided by the chart.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/zendesk-provider-kog 0.8.0](https://github.com/krateo-blueprints/zendesk-provider-kog/releases/tag/0.8.0) — 2027-01-02

Support requests can now carry a category and a subcategory. Service owners can configure which categories are available and map each to a specific support queue.
These settings are off by default; existing installations behave unchanged unless configured.
A new chart, `zendesk-organisations-crd`, is introduced. If you enable category and queue settings, install this chart before installing `zendesk-organisations`.

[full note](notes/zendesk-provider-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.180](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.180) — 2027-01-02

A new `tenant` chart creates a team's namespace with a quota and grants listed users the right to create specific blueprints there. Network rules between tenants of a platform are now finalized by a dedicated step.
*   Added `docs/tenant-blueprint.md`, `docs/tenant-network-isolation.md`, and updated onboarding guides.
*   Added validation tests for tenant isolation, separation policies, and refused kinds.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.23.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.23.0) — 2027-01-02

Three new keys are available under `db.cloudnativepg`. All are neutral by default.
- `affinity.podAntiAffinityType` and `affinity.topologyKey`: Configure instances to run on different machines, as a preference or a rule.
- `synchronous.dataDurability`: Ensures a write is confirmed only once a standby has received it.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.38.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.38.0) — 2027-01-02

`KeycloakUser` password credentials now enforce strict validation. You must specify exactly one of `valueSecretRef` (plain value) or `secretDataSecretRef` (with `credentialData`). Configurations providing both or neither are refused. Invalid hashes and empty Secret keys are also rejected before submission.
`KeycloakUser` resources support setting a password as a ready-made hash from a Secret. Use `secretDataSecretRef` to reference a Secret containing the hash.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.179](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.179) — 2027-01-01

*   Review the documentation for steps required before upgrading. The new Git login status field requires the corresponding component entry in the platform installer.
*   Customer status shows the platform Git login handover state (`status.gitLogin`) using four fixed text values.
*   Form input is hidden for two fields.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.39.1](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.39.1) — 2027-01-01

- Updated `oasgen-provider` to 1.26.2. Encoded forms of secret values are now hidden in the controllers' logs.
- Documented `core-provider` 2.13.196+ refusal messages, which now display only the file and line. Includes the setting to show the chart's explanation.
- Added guidance on using a Configuration from another namespace with the optional consent check of `oasgen-provider`.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.37.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.37.0) — 2027-01-01

*   Requires `authn` and `authn-crds` version 0.93.0 or later.
*   Added `oidcConfig.tlsCA` to specify a Secret containing the Certificate Authority trusted for Keycloak connections.
*   Enables `authn` to connect to Keycloak via HTTPS using internal cluster addresses.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.22.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.22.0) — 2027-01-01

- Promoting a restored database now requires `db.cloudnativepg.imageName` in values. Promotions without this field are refused to prevent irreversible upgrades to PostgreSQL 19 defaults in CloudNativePG 1.31.
- Upgrading this chart restarts Keycloak once.
- Added `keycloak.outgoingHttp.connectTimeoutSeconds` to limit connection time to other services. Default is 5 seconds (0 to 60, 0 = no limit). This renders into the operator's `additionalOptions`. An entry in `keycloak.additionalOptions` takes precedence.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/child-sso-federation 0.5.10](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.10) — 2027-01-01

*   `openstack.memberLastingCredentials` defaults to `false` when `identityProvider.mode` is `own`. Only administrators can create or change application, EC2, and general credentials in Keystone. Set to `true` to retain Keystone's default rules.
*   Updated policy for `external` mode to include `identity:update_credential`.
*   Added integration proofs validating policies against real Keystone and Heat deployments.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.39.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.39.0) — 2027-01-01

Updates `oasgen-provider` from 1.24.2 to 1.26.1; no RestDefinition changes and compatibility floors remain >= 1.21.0.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/openstack-volume-blueprint 0.1.3](https://github.com/krateo-blueprints/openstack-volume-blueprint/releases/tag/0.1.3) — 2027-01-01

Updated status names used in resource tags to ensure OpenStack accepts them. Previously, OpenStack rejected specific tag values during volume provisioning.
- Added `hack/check-tag-refusals.py` to validate tags against OpenStack constraints.
- Added `.github/workflows/lint.yaml` for linting.

[full note](notes/openstack-volume-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.178](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.178) — 2027-01-01

- Orders now accept an installer version per customer platform. A check compares listed versions against those in use.
- Platform settings text fields are validated and quoted. Git connection host names are enforced as plain host names.
- Profiles with an empty spec are accepted.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.6.4](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.6.4) — 2027-01-01

- Prevents the `NeutronTag` document from being deleted when downgrading the operator to a previous version.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/openstack-cinder-provider-kog 0.2.2](https://github.com/krateo-blueprints/openstack-cinder-provider-kog/releases/tag/0.2.2) — 2027-01-01

*   Fixes loss of the `VolumeMetadataItem` document when downgrading the chart version. Previously, this document was removed during rollback.

[full note](notes/openstack-cinder-provider-kog.md)

---

### [krateo-blueprints/cache-blueprint 0.1.0](https://github.com/krateo-blueprints/cache-blueprint/releases/tag/0.1.0) — 2027-01-01

*   Introduced the initial cache blueprint (alpha).
*   Deploys one Valkey pod (Redis protocol) and a ClusterIP Service for applications within one namespace.
*   Offers three size configurations.

[full note](notes/cache-blueprint.md)

---

### [krateo-blueprints/zendesk-provider-kog 0.7.0](https://github.com/krateo-blueprints/zendesk-provider-kog/releases/tag/0.7.0) — 2027-01-01

*   Default Zendesk field IDs have been removed. You must now explicitly set `restDefinitions.request.referenceFieldId` and `requestKind.fieldId`. The chart will fail to render if these are unset, specifying the missing configuration. `ticketFormId` is now optional.
*   Closed request copies can be automatically deleted after a configured duration. Set `retention.afterClosed` (in whole hours) per organisation. This is disabled by default and requires Kyverno 1.19+ with the cleanup controller. This retention policy does not affect data stored in Zendesk.
*   Configuration error messages now identify the missing setting without echoing its value.

[full note](notes/zendesk-provider-kog.md)

---

### [krateo-blueprints/web-app-with-database-blueprint 0.2.0](https://github.com/krateo-blueprints/web-app-with-database-blueprint/releases/tag/0.2.0) — 2027-01-01

*   Added support for configuring a public host name.
*   The database's ServiceAccount can now be named via values.

[full note](notes/web-app-with-database-blueprint.md)

---

### [krateo-blueprints/openstack-volume-blueprint 0.1.2](https://github.com/krateo-blueprints/openstack-volume-blueprint/releases/tag/0.1.2) — 2027-01-01

*   VolumeMetadataItems now explicitly name the tag they represent to support status reporting.
*   Documentation and test coverage updated for tag annotations.

[full note](notes/openstack-volume-blueprint.md)

---

### [krateo-blueprints/child-sso-federation 0.5.9](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.9) — 2027-01-01

*   The preflight Job now detects the account ID mode and records it in the ConfigMap `csso-account-id`. If detection fails, the Job stops and outputs instructions for manual resolution.
*   **Own Keycloak Mode:** New installations identify users in Keystone by the OIDC subject. Name and email are mapped beside the subject. Existing installations continue to identify users by user name on every update.
*   **OpenStack Credentials:** New OpenStack objects receive a token life of one hour and a module session of one minute.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.21.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.21.0) — 2027-01-01

Keycloak pods now remain reachable for 5 seconds after receiving a stop signal to prevent dropped requests. Previously, pods stopped listening after 1 second while nodes continued sending connections.
Two new configuration keys control this behavior:
- `keycloak.shutdown.delaySeconds` (default: 5)

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.36.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.36.0) — 2027-01-01

- Offline gates comparing renders with `origin/main` now fail when `origin/main` is missing, instead of skipping.
- Added `peopleClient` configuration, disabled by default. When enabled, renders a confidential service account client with a generated Secret.
- Client roles are limited to `view-users`, `view-identity-providers`, and `view-clients` within `realm-management`; additional roles are refused.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.38.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.38.0) — 2027-01-01

The Pipeline resource now accepts an optional `spec.queue.name`. Pipelines created without a default queue cannot be started; adding this field repairs existing pipelines. If a declared queue is absent at Azure DevOps, it counts as drift.
Pipeline read operations now fetch the latest revision instead of the last seen revision. Previously, changes made outside the resource were not detected, causing subsequent updates to be refused as outdated.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.35.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.35.0) — 2027-01-01

*   **Provider Prerequisite:** Update `keycloak-config-kog` to 0.30.0 or later before upgrading this chart (0.31.0 for `stepUpLadder.realmFlow`, 0.36.0 for `agentRegistration.enabled`).
*   **Username Editing:** `realm.editUsernameAllowed` defaults to `false`. Users cannot change usernames unless explicitly set to `true`.
*   **Client Grants:** OAuth 2.0 device grant and CIBA are disabled by default on created clients.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/openstack-volume-blueprint 0.1.1](https://github.com/krateo-blueprints/openstack-volume-blueprint/releases/tag/0.1.1) — 2027-01-01

- Tag status reporting now includes tags that are not written. Changes affect tag property and status templates, tests, and documentation.
- The chart icon URL now references a specific commit instead of a branch. This ensures the icon remains stable for published versions. No user action is required.

[full note](notes/openstack-volume-blueprint.md)

---

### [krateo-blueprints/openstack-network-blueprint 0.1.4](https://github.com/krateo-blueprints/openstack-network-blueprint/releases/tag/0.1.4) — 2027-01-01

- Subnets and routers are now tagged.
- Status reports include tags that cannot be written.
- Bumped the `krateo-platformops` dependency group with 6 updates.

[full note](notes/openstack-network-blueprint.md)

---

### [krateo-blueprints/zendesk-provider-kog 0.6.0](https://github.com/krateo-blueprints/zendesk-provider-kog/releases/tag/0.6.0) — 2027-01-01

- `retention.afterClosed` now accepts only "0". Any other value is refused.
- Retention of closed requests requires Kyverno 1.16.0 or later.
- The `verbose` value was removed from RestDefinition annotations.

[full note](notes/zendesk-provider-kog.md)

---

### [krateo-blueprints/external-secrets-blueprint 3.0.1](https://github.com/krateo-blueprints/external-secrets-blueprint/releases/tag/3.0.1) — 2027-01-01

*   Text fields are now validated before installation. Values unsupported by the vendor's chart are refused early, preventing installation failures caused by invalid input.
*   The chart icon URL now points to a specific commit hash rather than a branch. This ensures the icon remains immutable for published versions. The image content is identical.

[full note](notes/external-secrets-blueprint.md)

---

### [krateo-blueprints/cloudnative-pg-blueprint 0.30.1](https://github.com/krateo-blueprints/cloudnative-pg-blueprint/releases/tag/0.30.1) — 2027-01-01

*   **Text field validation:** Configurations containing text values unsupported by the vendor's chart are now refused before installation begins. This prevents deployment failures caused by invalid text fields.
*   **Icon URL stability:** The chart icon URL now points to a specific commit instead of a branch. This ensures the icon displayed for released versions remains consistent even if the branch content changes. There is no visual change to existing cards.

[full note](notes/cloudnative-pg-blueprint.md)

---

### [krateo-blueprints/rustfs-blueprint 0.1.1](https://github.com/krateo-blueprints/rustfs-blueprint/releases/tag/0.1.1) — 2026-12-31

- **Release check now finds CI test values** — the Helm CI values file was renamed from `ci/values-full.yaml` to `ci/full-values.yaml`, and the release validation script and test fixtures were updated to match. The chart itself is unchanged.

[full note](notes/rustfs-blueprint.md)

---

### [krateo-blueprints/child-sso-federation 0.5.8](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.8) — 2026-12-31

Composition labels listed in the `cmp-tag-properties` ConfigMap now appear as tags on networks and metadata on volumes. Tags set by other actors are preserved. This change accompanies updates to Tenant KOGs:
- Neutron KOG updated to 0.6.3.
- Cinder KOG updated to 0.2.1.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/keystone-oidc 0.3.0](https://github.com/krateo-blueprints/keystone-oidc/releases/tag/0.3.0) — 2026-12-31

*   Base image updated to Keystone 2026.2 (ubuntu_resolute).
*   PyJWT upgraded to 2.14.0.
*   Image integrity checks and vulnerability scans now run before publishing.

[full note](notes/keystone-oidc.md)

---

### [krateo-blueprints/web-app-with-database-blueprint 0.1.1](https://github.com/krateo-blueprints/web-app-with-database-blueprint/releases/tag/0.1.1) — 2026-12-31

This release contains only internal fixes to satisfy release checks and documentation updates with no functional changes to the chart or examples.

[full note](notes/web-app-with-database-blueprint.md)

---

### [krateo-blueprints/rustfs-blueprint 0.1.0](https://github.com/krateo-blueprints/rustfs-blueprint/releases/tag/0.1.0) — 2026-12-31

Krateo blueprint wrapping [RustFS](https://github.com/rustfs/rustfs) 1.1.0 as a distributed S3 object store. Published to `oci://ghcr.io/krateo-blueprints/charts/rustfs` on the **operators** channel.
- **Distributed S3 store** — four replicas, one drive per pod, mandatory pod anti-affinity (requires four schedulable nodes).
- **Object Lock** — buckets are created with Object Lock on; retention mode and period are per-bucket values.

[full note](notes/rustfs-blueprint.md)

---

### [krateo-blueprints/web-app-with-database-blueprint 0.1.0](https://github.com/krateo-blueprints/web-app-with-database-blueprint/releases/tag/0.1.0) — 2026-12-31

- Introduces a web application blueprint with a dedicated PostgreSQL database.
- The database is isolated and accessible only by the application.
- Configuration requires six fields to deploy a running instance.

[full note](notes/web-app-with-database-blueprint.md)

---

### [krateo-blueprints/blueprint-test-fixtures 0.2.0](https://github.com/krateo-blueprints/blueprint-test-fixtures/releases/tag/0.2.0) — 2026-12-31

- The `helm/test-critical-action` chart now supports installation without any critical actions.

[full note](notes/blueprint-test-fixtures.md)

---

### [krateo-blueprints/blueprint-test-fixtures 0.1.0](https://github.com/krateo-blueprints/blueprint-test-fixtures/releases/tag/0.1.0) — 2026-12-31

- Test items carrying `blueprintContract` are refused.
- Optional note field accepts one line of at most 120 characters.
- New test chart `test-critical-action` containing one ConfigMap with critical actions declared in the blueprint contract.

[full note](notes/blueprint-test-fixtures.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.4.0](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.4.0) — 2026-12-31

*   **Privacy Notice Link:** You can now add an optional privacy notice link to all sign-in pages. Set the realm attribute `krateoPrivacyNotice` to an HTTPS address to enable it. The attribute supports different URLs per language with a default fallback. The link displays under the login card and opens in a new tab. Existing installations without this attribute are unaffected.
*   Documentation updated in `docs/configuration.md` and `docs/usage.md`.
*   Added E2E and unit tests for the privacy notice feature.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/arubacloud-provider-kog 0.10.0](https://github.com/krateo-blueprints/arubacloud-provider-kog/releases/tag/0.10.0) — 2026-12-31

*   **HPC Resources:** Fixed an issue where HPC resources never reached the `Ready` state. The provider now locates newly created resources by name, as Aruba's create operation returns only a `monitorUri` instead of an ID.
*   **Name Validation:** Resource names may now end with a dash.
*   **Required Values:** Required values are no longer listed in `values.yaml`. Krateo continues to enforce these requirements.

[full note](notes/arubacloud-provider-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.177](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.177) — 2026-12-31

*   **Upgrade Order:** Upgrade `child-platform-profile-crd` first, then `child-platform-profile`, followed by other charts, and `selfservice-krateo` last.
*   **Configuration Required:** Set the platform key `git-provider-token-tenants` before upgrading. If absent or empty, no customers receive the platform Git login.
*   **Git Connections:** Introduced the `git-connection` chart. It connects a customer's Git organization after proof of ownership using a short-lived token readable only by that customer's namespace. Setting `disconnect` removes the connection.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.89](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.89) — 2026-12-31

- Users upgrading from 0.3.78 or earlier must approve the compute tier and configure the console address.
- Configuration validation now rejects fields reserved for the platform.
- Container images updated to 2026-12-28 upstream builds.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.37.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.37.0) — 2026-12-31

*   The config chart has a new value `authentication`: `basic` (default, a PAT) or `bearer` (a Microsoft Entra access token).
*   Every Configuration accepts the bearer method. The default output does not change.
*   Documentation covers setup, switching an existing installation, and External Secrets token renewal.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/github-provider-kog 0.29.1](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.29.1) — 2026-12-31

*   Added validation patterns to `values.schema.json` in both charts for `resourceGroup`, `configurationName`, `secretName`, and `secretKey`.
*   Templates now quote these fields to ensure consistent text handling.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.24](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.24) — 2026-12-31

- Chart validation now enforces patterns on all text fields before rendering; values not matching their field's pattern stop rendering until corrected.
- Register `baremetal-host 0.8.4` before `kubernetes-cluster 0.17.16` due to default `lifecycleApiVersion` movement.
- The undeclared `join.cpEndpointPolls` value is no longer read.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/krateo-aws-blueprint 0.6.2](https://github.com/krateo-blueprints/krateo-aws-blueprint/releases/tag/0.6.2) — 2026-12-31

*   Operator text fields must be single-line. Configurations using multi-line text fields will now fail validation. Labels, annotations, and blocks such as tolerations are unaffected.
*   Stack names ending with a hyphen are accepted. Version 0.6.1 incorrectly rejected these names, preventing stack creation even though the system appends suffixes (e.g., `-vpc`) that make them valid.

[full note](notes/krateo-aws-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.176](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.176) — 2026-12-29

- Orders containing text fields or labels with control characters or unusual line breaks are now refused.
- Platform builds fail if YAML values cannot be written and read back successfully.
- Virtual cluster settings missing main parts will no longer render.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.3.3](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.3.3) — 2026-12-29

*   **Complete Italian Translation:** All texts and names on Italian pages now display in Italian. Previously, some elements remained in English.
*   **TOTP Setup Field Order:** The authenticator app setup page now prompts for the device name first, followed by the code.
*   **i18n Key Verification:** Added tests to scan pages for used internationalization keys to prevent future regressions.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.37.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.37.0) — 2026-12-29

*   Installations can now limit who may add people to chosen groups. This is controlled by the new `admission.membershipWriters` configuration option, which is off by default.
*   Helm chart `values.yaml` and `values.schema.json` updated to support the new setting.
*   Documentation updated in `docs/configuration.md` and `docs/log.md`.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/marketplace 0.2.5](https://github.com/krateo-blueprints/marketplace/releases/tag/0.2.5) — 2026-12-29

*   Fixed an issue where the portal's Install button could not register charts from GitHub releases. Entries now explicitly name their chart repository instead of relying on the package folder path, which lacks an `index.yaml`.
*   Updated web-app to 0.1.2.

[full note](notes/marketplace.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.34.2](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.34.2) — 2026-12-29

Helm templates now quote all text fields or write lists as JSON. The values schema validates names, Secret keys, client IDs, and URLs.
Text values containing characters that YAML cannot carry previously caused rendering failures. These now stop the render process early and identify the specific key causing the error.
The rendered Kubernetes objects are unchanged.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.36.1](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.36.1) — 2026-12-29

- **Schema Validation:** The values schema now validates names, namespaces, kinds, Secret keys, API groups, and `keycloak.baseUrl`. The base URL must be provided as a single-line address.
- **Template Quoting:** Text fields are consistently quoted across Helm templates for authentication flows, clients, realms, users, and external secrets.
Rendered Kubernetes objects remain unchanged for valid configurations.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/web-app-blueprint 0.1.2](https://github.com/krateo-blueprints/web-app-blueprint/releases/tag/0.1.2) — 2026-12-29

*   The `title`, `message`, and `image.repository` fields now reject control characters. Multiline messages continue to work as expected.
*   Bump the krateo-platformops group across 1 directory with 3 updates.

[full note](notes/web-app-blueprint.md)

---

### [krateo-blueprints/arubacloud-provider-kog 0.9.2](https://github.com/krateo-blueprints/arubacloud-provider-kog/releases/tag/0.9.2) — 2026-12-29

*   An empty namespace now resolves to the installation namespace, restoring behavior from version 0.9.0.
*   Text fields are checked and quoted.
*   Tags are written unchanged or refused.

[full note](notes/arubacloud-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.20.1](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.20.1) — 2026-12-29

*   Values schema now validates names and Secret keys. Templates quote these text fields, and rendering fails safely if a list or map cannot be written as YAML unchanged, identifying the specific key. Rendered objects remain unchanged.
*   Added self-hosted Keycloak logo assets and attribution documentation for future chart icon use.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/keycloak-upstream-realm 0.3.2](https://github.com/krateo-blueprints/keycloak-upstream-realm/releases/tag/0.3.2) — 2026-12-29

*   The values schema now checks names and Secret keys.
*   Templates quote text fields in clients, configurations, groups, realm, and users.
*   Added tests for text field handling.

[full note](notes/keycloak-upstream-realm.md)

---

### [krateo-blueprints/krateo-private-ca 0.2.2](https://github.com/krateo-blueprints/krateo-private-ca/releases/tag/0.2.2) — 2026-12-29

- The values schema now validates names, namespaces, keys, and durations.
- Helm templates quote text fields to ensure proper handling.
- Rendered Kubernetes objects remain unchanged.

[full note](notes/krateo-private-ca.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.36.1](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.36.1) — 2026-12-29

- Text values in both `chart` and `config-chart` are now written quoted.
- The values schema now validates names, the API group, and Secret keys. Configurations containing invalid values for these fields will be refused.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/arubacloud-provider-kog 0.9.1](https://github.com/krateo-blueprints/arubacloud-provider-kog/releases/tag/0.9.1) — 2026-12-29

- Empty namespaces are now refused. The `namespace` field must be a valid Kubernetes namespace name.
- Text values in templates are now quoted.
- Validation script checks namespace rules and text quoting.

[full note](notes/arubacloud-provider-kog.md)

---

### [krateo-blueprints/child-sso-federation 0.5.7](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.7) — 2026-12-29

The job responsible for placing OpenStack orders now receives a dedicated Role and RoleBinding in the order's namespace. This allows the job to access privileged fields within `approvals.openstack.krateo.io` resources. Previously, the job lacked the specific bindings required to utilize these fields during order instantiation.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.175](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.175) — 2026-12-29

- **selfservice-status**: Platforms configured without tenancy no longer incorrectly report an unresolved read error.
- **gate-writer**: Added the chart to the release list.
- **Validation**: Lint checks now fail if a chart is not named in the release list.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/openstack-network-blueprint 0.1.3](https://github.com/krateo-blueprints/openstack-network-blueprint/releases/tag/0.1.3) — 2026-12-29

*   **API Group Field Validation:** The `api_group` fields across network, router, subnet, and tag resources now enforce strict validation. Only the name of an API group is accepted during form submission. Any other value is refused. This change does not affect default values or existing configurations that already use valid API group names.

[full note](notes/openstack-network-blueprint.md)

---

### [krateo-blueprints/openstack-volume-blueprint 0.1.0](https://github.com/krateo-blueprints/openstack-volume-blueprint/releases/tag/0.1.0) — 2026-12-29

Initial release of the OpenStack volume blueprint. This blueprint creates a tenant block-storage volume through the Cinder KOG (0.1.0).
- Volumes are created in the tenant Cinder KOG group (`blockstorage.openstack.krateo.io`).
- The volume project is derived from the platform's binding for its namespace.

[full note](notes/openstack-volume-blueprint.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.88](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.88) — 2026-12-29

Scripts handling credentials no longer enable command tracing, preventing secrets from appearing in logs.
*   Horizon sign-in failures now log the specific reason for failure.
*   OpenStack node label refusal messages list resolution steps before detailing the refusal reason.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/child-sso-federation 0.5.6](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.6) — 2026-12-29

- The client for cluster access now accepts only sign-ins through the browser (#85). Existing installations receive this change when the chart version is raised.
- Modified `helm/child-sso-federation/files/mfa/build-client.py` to enforce browser sign-in restriction.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.36.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.36.0) — 2026-12-28

*   `RestDefinition` resources with names longer than 52 characters now reach `Ready` status.
*   Pins `oasgen-provider` to 1.24.2.
*   Installation commands use shorter Helm release names to accommodate limits in `oasgen-provider` 1.22.0–1.25.0; added upgrade commands.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/marketplace 0.2.3](https://github.com/krateo-blueprints/marketplace/releases/tag/0.2.3) — 2026-12-28

- Azure Virtual Machine blueprint and Azure Operator version 0.1.6 are now listed in the marketplace.
- Both packages have been validated for installation and removal through Krateo.
- Azure Operator description updated to meet short installation name requirements.

[full note](notes/marketplace.md)

---

### [krateo-blueprints/github-provider-kog 0.29.0](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.29.0) — 2026-12-28

Two new read-only kinds are available for organization-level metadata:
- **OrgInfo**: Looks up an organization by name and exposes its numeric ID and login in the status. Deleting the resource sends no request to GitHub. Compatible with `oasgen-provider` 1.14.0+.
- **OrgPropertyInfo**: Lists the custom properties an organization defines (names and count). This kind is opt-in and requires `oasgen-provider` 1.25.0 or higher. You must name it in `kinds` to enable it. Deleting the resource sends no request to GitHub.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/marketplace 0.2.2](https://github.com/krateo-blueprints/marketplace/releases/tag/0.2.2) — 2026-12-28

The marketplace catalogue now lists only charts whose published packages have passed recorded tests. Test levels are displayed for each entry. Currently, 5 blueprints and 142 operator packages meet this criterion.
Release workflows prevent publishing if catalogue entries point to missing or altered packages. The process downloads every referenced package without login credentials and verifies digests.
ConfigMap size is verified on every pull request and before release.

[full note](notes/marketplace.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.36.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.36.0) — 2026-12-27

- The `KeycloakClientProfiles` executor `client-uri-fields` setting now supports all client URI fields available in Keycloak 26.8.
- Added a lint workflow check to validate that the supported URI fields list matches Keycloak's available fields.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-private-ca 0.2.1](https://github.com/krateo-blueprints/krateo-private-ca/releases/tag/0.2.1) — 2026-12-27

- Prevented duplicate Private CA instances. Installing a second copy that would share cluster-wide objects with an existing one is now refused.
- Added a README to the Helm package covering prerequisites, configuration options, access permissions, and post-deletion behavior.
- Updates to existing instances and installations over Secrets left by previous versions continue to work as before.

[full note](notes/krateo-private-ca.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.87](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.87) — 2026-12-26

The `capabilities` chart now supports settings that allow the platform to enforce limits. New schemas and templates define order limits and validation rules for deployment configurations.
*   Updated `README.md` with installation instructions.
*   Clarified traffic flow for public endpoints inside the cluster.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/child-sso-federation 0.5.5](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.5) — 2026-12-26

*   **OIDC Client Grants:** Device authorization and CIBA grants are now disabled for clients created by the release.
*   **Console Link Architecture:** When `openstack.console.websso.enabled` is `true`, the chart creates a `RESTAction` (`openstack-console-link`) instead of a Job to read the project ID. The Openstack CompositionDefinition references this in `spec.apiRef` and builds `status.url` accordingly. This feature remains disabled by default.
*   **CI Workflows:** CI downloads from the OpenStack blueprint now use the API with the job's token and bounded retries.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/arubacloud-provider-kog 0.9.0](https://github.com/krateo-blueprints/arubacloud-provider-kog/releases/tag/0.9.0) — 2026-12-26

- The chart now requires the `name` value with no default. Environments previously relying on the shared default must set `name: demo` (or appropriate name) explicitly. Do not change the name afterwards.
- RestDefinitions now install into the `krateo-system` namespace instead of the current kubectl context namespace. Existing installations in other namespaces require updates (see `docs/usage.md`).
- CloudServer endpoint tokens now refresh automatically every 20 minutes via External Secrets. Previously, tokens expired after one hour, causing deletion failures (401) and continued billing.

[full note](notes/arubacloud-provider-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.86](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.86) — 2026-12-26

Previously, answered commits could be lost if a node crashed. The MariaDB configuration now ensures these commits survive node failures.
New validation gates and scripts verify MariaDB durability during deployment.
The README was updated to reflect installation details for version 0.3.85. Automated log documentation was rendered.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/app-with-repo-blueprint 0.1.7](https://github.com/krateo-blueprints/app-with-repo-blueprint/releases/tag/0.1.7) — 2026-12-26

- Deleting an application now preserves the associated repository. Manual cleanup is required for repositories that are no longer needed.
- Updated usage and overview guides to reflect repository lifecycle changes.

[full note](notes/app-with-repo-blueprint.md)

---

### [krateo-blueprints/external-secrets-blueprint 3.0.0](https://github.com/krateo-blueprints/external-secrets-blueprint/releases/tag/3.0.0) — 2026-12-26

- Deletion commands now require the full resource name `externalsecrets.external-secrets.io`. Using the short name in Krateo clusters targets the installation instead of the operator.
- Upgraded External Secrets Operator helm chart to version 3.0.0.
- Updated README, docs, and examples to use correct full resource names.

[full note](notes/external-secrets-blueprint.md)

---

### [krateo-blueprints/app-with-repo-blueprint 0.1.6](https://github.com/krateo-blueprints/app-with-repo-blueprint/releases/tag/0.1.6) — 2026-12-26

The platform now determines which provider configuration the repository uses.
*   Refusal messages no longer echo entered values. Errors now name the field and reason only.
*   Added a lint workflow step to verify refusal text behavior.

[full note](notes/app-with-repo-blueprint.md)

---

### [krateo-blueprints/openstack-network-blueprint 0.1.2](https://github.com/krateo-blueprints/openstack-network-blueprint/releases/tag/0.1.2) — 2026-12-26

*   The platform can now configure where external networks are declared and which API group contains the objects.
*   Network project assignment now derives from the platform's binding for the namespace.
*   Composition tags are applied to the network as `NeutronTag` objects.

[full note](notes/openstack-network-blueprint.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.85](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.85) — 2026-12-26

*   Fixed installation failures occurring when configuring `publicEndpoints`. Redirect routes and port numbers are now processed correctly.
*   Added validation to ensure port numbers are specified as whole numbers.
*   Updated `README.md` with installation verification details and KOG set information for version 0.3.84.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.6.3](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.6.3) — 2026-12-26

Example compositions and documentation now reference version `0.6.3`.
Tag `0.6.2` was created but not published because the example composition referenced `0.6.1`, causing the release preflight check to fail.
*   Updated `examples/neutron-operator/composition.yaml` to reference chart version `0.6.3`.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.6.2](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.6.2) — 2026-12-26

*   Requires `oasgen-provider` 1.6.0 or later.
*   Custom Resources no longer remain permanently unresolved when Neutron refuses a create request due to capacity constraints (e.g., `OverQuota`, `IpAddressGenerationFailure`). These 409 errors are now retried automatically. Previously, the operator treated them as final failures.
*   Clarified upgrade procedures: downgrading below a version that introduced a kind requires deleting objects of that kind first.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.35.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.35.0) — 2026-12-26

- Pinned `oasgen-provider` to 1.24.0. When upgrading, go straight from 1.22.0 (skip 1.23.0); this version allows refused second copies to finish deletion and ensures controllers read the owning `RestDefinition`.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/team-environment-blueprint 0.1.4](https://github.com/krateo-blueprints/team-environment-blueprint/releases/tag/0.1.4) — 2026-12-26

*   The blueprint now refuses to manage a namespace that already exists and is not managed by this release.
*   Added namespace ownership validation logic to Helm templates.
*   Introduced tests and workflows to verify namespace ownership behavior.

[full note](notes/team-environment-blueprint.md)

---

### [krateo-blueprints/github-provider-kog 0.28.1](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.28.1) — 2026-12-26

*   Fixed `chart/README.md` to list resources that persist after package removal. Previously, readers could not identify all orphaned resources; one digest-key Secret per kind, one Lease per kind, and one Lease per installed package and version were missing. Removal commands are now provided.
*   Updated `docs/usage.md` to specify removing a refused second copy before updating to oasgen-provider 1.23.0.
*   Updated `docs/log.md`.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.35.1](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.35.1) — 2026-12-26

- Error messages for render checks on `caProvider`, `caSecretRef`, and `admission.namespaceSelector` now specify the key, entry number, and required correction.
- Test libraries updated to correctly match conditions and log lines when a second boundary occurs between writes.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.34.1](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.34.1) — 2026-12-26

Error messages produced by validation scripts and documented in usage guides have been reworded for consistency. Refused values are now uniformly named by their key and entry number.
The rendered Helm chart output remains unchanged.
- Added `hack/check-refusals.py` to validate error message consistency.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/external-secrets-blueprint 2.15.0](https://github.com/krateo-blueprints/external-secrets-blueprint/releases/tag/2.15.0) — 2026-12-26

*   The blueprint now refuses installation of a second operator instance. Previously, deleting a duplicate could remove definitions belonging to the first instance. Consult the README for clean deletion steps.
*   Updates external-secrets upstream dependency to 2.15.0.
*   README documents operator lifecycle constraints (one per cluster) and deletion behavior.

[full note](notes/external-secrets-blueprint.md)

---

### [krateo-blueprints/keycloak-upstream-realm 0.3.1](https://github.com/krateo-blueprints/keycloak-upstream-realm/releases/tag/0.3.1) — 2026-12-26

*   Error messages for refused values now consistently identify the key and entry number.
*   Added `hack/check-refusals.py` to validate error message rendering during linting.
*   Helm chart rendering output remains unchanged.

[full note](notes/keycloak-upstream-realm.md)

---

### [krateo-blueprints/github-provider-kog 0.28.0](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.28.0) — 2026-12-26

- The chart now refuses to render if another live installation in the cluster owns one of the enabled kinds. This prevents creating a second copy that could damage the first installation upon deletion. Previously, conflicts were only detected after objects existed.
- Set `checkExistingInstallation: false` to disable this check.
- Installations with no kind in common are still allowed. Owners that no longer exist do not block new installations.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.23](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.23) — 2026-12-26

*   `configurationRef.namespace` values that differ from the resource's own namespace are now rejected during render and validation. Previously, mismatched namespaces were silently ignored.
*   The default for `configurationRef.namespace` is now empty.
*   BaremetalHost children are now assigned the namespace actually used for configuration.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.35.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.35.0) — 2026-12-26

- **KeycloakGroup reconciliation after external deletion**: If a group managed by a `KeycloakGroup` resource was deleted directly in Keycloak, the provider now correctly recreates it. Previously, the group remained missing despite the Kubernetes resource existing.
- **Group creation payload**: Creation requests (POST /groups) now use `GroupCreateRepresentation`, which excludes the ID field. Existing groups retain their ID in the CRD status.
- End-to-end tests verifying group recreation after deletion in a real Keycloak instance.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.20.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.20.0) — 2026-12-26

When enabling database recovery via `db.cloudnativepg.recovery.enabled` and `recovery.archive.enabled`, the chart now automatically renders a `ScheduledBackup` for the restored CloudNativePG cluster. This backup schedule uses the configuration defined in `backup.objectStore.scheduledBackup`. No new configuration keys are required.
If `recovery.archive.enabled` is not set, the chart rendering remains unchanged.
*   **README.md** has been updated with numbered steps for promoting a restored database.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/openstack-glance-operator-kog 0.2.0](https://github.com/krateo-blueprints/openstack-glance-operator-kog/releases/tag/0.2.0) — 2026-12-26

*   The `spec.tags` field on the Image CRD now enforces `uniqueItems`. Custom Resources containing duplicate tags will be rejected.
*   Image tags are now preserved and updated correctly in Glance. The operator uses JSON-Patch to update tags, resolving drift where tags were previously lost or ignored during updates.
*   A pre-release channel now publishes charts to GHCR for testing commits before tagging.

[full note](notes/openstack-glance-operator-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.84](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.84) — 2026-12-26

*   The Horizon dashboard Service type defaults to `ClusterIP` instead of `NodePort 31000`. Users relying on the default NodePort for external access must update their configuration.
*   The Mariadb controller now retries when the Kubernetes API is briefly unavailable.
*   Updated README with installation details for 0.3.83 and upgrade measurements from 0.3.82.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/openstack-keystone-operator-kog 0.6.0](https://github.com/krateo-blueprints/openstack-keystone-operator-kog/releases/tag/0.6.0) — 2026-12-26

*   `IdentityProject` resources now support native Keystone project tags via `spec.project.tags`.
*   Tag validation is enforced at admission time (max 80 items, specific length and character patterns) to prevent reconcile loop failures.
*   Drift detection for tags uses set equality, ignoring order.

[full note](notes/openstack-keystone-operator-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.19.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.19.0) — 2026-12-26

*   **keycloak-operator:** A second installation in the same cluster is now refused.
*   **keycloak.http.certificate:** Rendering fails for single-instance configurations unless `allowSingleInstance` is set.
*   **Availability:** Added `keycloak.scheduling`, `keycloak.update.strategy`, `keycloak.update.revision`, and `keycloak.podDisruptionBudget`.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.34.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.34.0) — 2026-12-26

- Requires `keycloak-config-kog` 0.31.0 or later.
- Second factor authentication flow updated. Users providing the code or key in the same sign-in are now asked only once.
- Level 2 authentication includes a sub-flow that passes when the code or key step of the same sign-in succeeds.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.34.1](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.34.1) — 2026-12-25

- Documentation updates name remaining digest-key Secrets and cleanup commands, specify configuration namespaces, and record installation check load measurements.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/child-sso-federation 0.5.4](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.4) — 2026-12-25

- Added a policy to write the project binding of every tenant namespace. This feature is disabled by default.
- Fixed an issue where reconciliation steps reported changes even when no object state was modified.
- Updated reference OpenStack release to 0.3.83.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.34.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.34.0) — 2026-12-25

- Second installations that share a kind with a live one are refused before anything is created.
- Added `checkExistingInstallation` value. Set to `false` to skip the check for accounts without cluster-wide read rights.
- Pinned `oasgen-provider` to 1.22.0.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.3.2](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.3.2) — 2026-12-25

*   The "Try another way" link now displays only when alternative authentication methods are available. Previously, this link could appear when no other options existed.
*   This logic applies to the sign-in template and the one-time code page.
*   The authenticator selection page lists only available authentication methods.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/github-provider-kog 0.27.2](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.27.2) — 2026-12-25

*   **Recovery for stuck deletions:** Updated the README with reliable steps to resolve GitHub resources stuck in deletion. When a composition is deleted while a resource exists, the OpenAPI ConfigMap may be removed, preventing final cleanup. The previous advice to recreate the composition was unreliable. New instructions explain how to restore the ConfigMap to allow deletion to complete.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.22](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.22) — 2026-12-25

- `network.dnsServers` now defaults to `[]`. Blades use DHCP-provided resolvers. Set `["8.8.8.8"]` to retain previous behavior.
- `cni.manifestUrl` now defaults to Flannel v0.29.0 instead of `latest`.
- Network link IDs are now `port0`, `port1`, etc., replacing `eno1`/`eno2`.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/child-sso-federation 0.5.3](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.3) — 2026-12-25

*   Added console second factor authentication and console link reconciliation; features are disabled by default and require Helm value configuration to enable.
*   New Helm templates introduced for OpenStack instantiation and console project jobs.
*   Added `reconcile-console.sh` and `reconcile-websso.sh` scripts.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/openstack-cinder-provider-kog 0.2.1](https://github.com/krateo-blueprints/openstack-cinder-provider-kog/releases/tag/0.2.1) — 2026-12-25

- `volume_metadata_item.resourceGroup` default changed to empty. It now inherits the volume's group if not explicitly set.
- Prevents upgrade failures from 0.1.x to 0.2.0 where `VolumeMetadataItem` lacked an explicit group. Previously, the chart generated a kind in `blockstorage.openstack.krateo.io` which became immutable, causing retries to fail.
- Installations from 0.2.0 with explicit groups remain unaffected.

[full note](notes/openstack-cinder-provider-kog.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.6.1](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.6.1) — 2026-12-25

*   Fixed an upgrade failure occurring when adding `NeutronTag` to existing installations. Previously, if `tag` had no group defined, it defaulted to `network.openstack.krateo.io`. Since `ResourceGroup` is immutable, this caused upgrades to fail on every retry. `tag.resourceGroup` now defaults to empty, inheriting the network's group unless explicitly specified.
*   Updated example Composition and documentation to reference chart version 0.6.1.
*   Added link to upstream Neutron bug regarding 500 errors on deleted resources.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.83](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.83) — 2026-12-25

*   **PowerDNS:** DNS answers are now served from the database instead of individual replica caches, preventing inconsistent responses.
*   **Mistral:** The API now serves with uWSGI to prevent pods from hanging during startup.
*   **Charts:** Nodes with unready pods can now be drained. Test pods correctly inherit tolerations.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.33.2](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.33.2) — 2026-12-25

*   If `stepUpLadder.realmFlow` is enabled, this chart requires `keycloak-config-kog` 0.31.0 or later. The chart will not render if an older provider is installed. Update the provider before upgrading this chart.
*   The level 2 sign-in setup flow now consists of one required sub-flow with two alternatives: key entry and code app setup.
*   Users with a key are prompted to provide it; users without a key are offered the code app setup.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.33.1](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.33.1) — 2026-12-25

Both the `chart` and `config-chart` values schemas now declare the `global` key added by Krateo. This enables installation of both packages through Krateo. README files have been added to both packages.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.173](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.173) — 2026-12-25

- Incidents no longer close prematurely on child platforms that do not have assistants configured.
- OpenStack status fields on child platforms now correctly reflect the OpenStack version.
- OpenStack updated to 0.3.82 in the child's catalogue.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/openstack-nova-provider-kog 0.1.17](https://github.com/krateo-blueprints/openstack-nova-provider-kog/releases/tag/0.1.17) — 2026-12-25

- Editing `server_id` or `volumeId` on a volume attachment now fails admission. Previously, these edits caused the controller to create a second attachment instead of updating the existing one.
- The chart now declares `202 Accepted` as a success code for the server create verb, matching Nova's actual response.
- Smoke tests now run against oasgen 1.18.0 to match the live platform.

[full note](notes/openstack-nova-provider-kog.md)

---

### [krateo-blueprints/child-sso-federation 0.5.2](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.2) — 2026-12-25

*   The preflight Job no longer writes Keycloak objects.
*   A ConfigMap now records which source applied the release.
*   Helm chart values and schema updated to support source tracking.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.34.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.34.0) — 2026-12-25

- The controller's authentication user now requires the right to list `keycloakauthenticationexecutions` cluster-wide. The Helm chart grants this automatically. Users managing RBAC separately must update their policies.
The controller now identifies `KeycloakAuthenticationExecution` entries using the ID in their status, followed by provider and `spec.priority`. This prevents steps belonging to other objects from being mistakenly adopted, modified, or deleted.
- `status.reason` now indicates why an object has no step or why its step does not match the declaration.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/github-provider-kog 0.27.1](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.27.1) — 2026-12-25

*   Added README files to both published packages covering prerequisites, installation, removal, and resources remaining after uninstallation.
*   Corrected documentation regarding `RepoContent` deletion: it is not supported on GitHub up to `oasgen-provider` 1.22.0. Uninstalling while resources exist requires reinstalling the package to complete cleanup.
*   Documented that refused custom property changes result in `Ready=True` and `Synced=False`.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/cloudnative-pg-blueprint 0.30.0](https://github.com/krateo-blueprints/cloudnative-pg-blueprint/releases/tag/0.30.0) — 2026-12-25

*   Initial public release of the blueprint.
*   Wraps upstream cloudnative-pg chart 0.30.0 (operator 1.31.0).
*   Includes security fix GHSA-725c-v6f3-3fwv.

[full note](notes/cloudnative-pg-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.172](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.172) — 2026-12-24

*   `trial-reaper`: `blockOverLimit` and `tearDownExpired` configuration values must be booleans; string values are refused.
*   `break-glass`: Authentication Role in the credentials namespace no longer includes `delete` permission (get/create only).
*   `child-agent-gateway`: Database tool access restricted to administrator groups.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.33.1](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.33.1) — 2026-12-24

Added `deletionPolicy` support for `groupsClient` and `identityLifecycle`. Accepts `""` (default), `orphan`, or `delete`. When set to `delete`, disabling the client in chart values removes the corresponding client from Keycloak. Unset values retain previous behavior.
*   Extended end-to-end tests to verify account handling when the same user signs in via both OIDC and SAML providers.
*   Added validation for outgoing mail configurations using SMTP authentication over STARTTLS and implicit TLS.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.33.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.33.0) — 2026-12-24

This release adds optional support for Keycloak servers reached over HTTPS using a private certificate authority. Both new configuration options are off by default; existing deployments without these settings render identically to 0.32.1.
- `auth.externalSecret.caProvider`: Specifies the authority for the token call (type, name, key).
- `keycloak.caSecretRef`: References a Secret holding only the public certificate for delegated kinds through the endpoint Secret.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.18.1](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.18.1) — 2026-12-24

- Added a README to the `keycloak-operator` Helm package detailing installation, values, and lifecycle behavior.
- The operator chart grants rights only within the installation namespace.
- Uninstalling the chart preserves the four CRDs and all Keycloak objects.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.21](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.21) — 2026-12-24

- Clusters built before `kubernetes-cluster` chart version 0.17.13 require a one-time RBAC update. The drain identity must be granted `delete` permissions on nodes. Refer to `docs/KUBERNETES-CLUSTER.md` for the role fix.
- Removed workers now have their Kubernetes Node objects deleted automatically after undeployment. Previously, surviving Node objects caused re-added workers to re-register as Ready but SchedulingDisabled. A new Job (`delete-node-<cluster>-<node>`) handles cleanup once the BaremetalNode reports `available`.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.3.1](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.3.1) — 2026-12-24

- **Authenticator set-up page:** Spacing is tighter to fit small windows. In a 520-pixel wide window, the button ends at 778 pixels or less (previously 846 pixels) in English and Italian. The QR code stays 160 pixels.
- Added end-to-end test to verify QR code readability and layout.
- Updated documentation and dependencies.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/child-sso-federation 0.5.1](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.1) — 2026-12-24

- Added a preflight check to compare the configured database image with the database that is already running.
- Centralized the database image value across test scripts, CI workflows, and documentation.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.32.1](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.32.1) — 2026-12-24

- Declared the `reason` status field on `KeycloakAuthenticationExecution`.
This change is preparatory for a future version. Nothing in this release writes to the field, and there is no change in runtime behavior.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-private-ca 0.2.0](https://github.com/krateo-blueprints/krateo-private-ca/releases/tag/0.2.0) — 2026-12-24

The chart now supports publishing the public CA certificate (`tls.crt`) as a Kubernetes Secret. This enables integration with software that requires CA trust anchors in Secret format rather than ConfigMap.
Enable this via the new `bundle.secret` values block. When enabled, the chart renders a second Bundle targeting a Secret. The default ConfigMap Bundle remains unchanged.
Set `bundle.secret.enabled` to `true`. You must provide:

[full note](notes/krateo-private-ca.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.6.0](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.6.0) — 2026-12-24

*   Tag values now reject `.`, `..`, `,`, `+`, `@`, and unescaped characters. Existing resources using these characters may fail validation on update.
*   Admission refuses non-ID `resource_id` values and unsafe path segments.
*   Chart configuration key `requestFieldMapping` is replaced by `fieldMapping`.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.18.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.18.0) — 2026-12-24

Keycloak now supports trusting private certificate authorities for connections it initiates, such as those to mail servers, LDAP providers, or external sign-in providers.
Configure this via `keycloak.truststores`. The default is an empty list (`[]`), ensuring existing deployments remain unaffected.
*   Each entry requires a unique name and exactly one source: either a ConfigMap or a Secret.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/openstack-cinder-provider-kog 0.2.0](https://github.com/krateo-blueprints/openstack-cinder-provider-kog/releases/tag/0.2.0) — 2026-12-24

*   Added `VolumeMetadataItem` kind. This resource manages a single metadata key on a Cinder volume without overwriting other existing keys on the target volume.
*   Preflight checks now use the shared reference check workflow (v3.13.0), improving validation of image references written as split keys, bare Docker Hub names, or digests.
*   CODEOWNERS updated to reference the maintainers team instead of individual logins.

[full note](notes/openstack-cinder-provider-kog.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.20](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.20) — 2026-12-24

- **baremetal-host 0.8.3**: The default `lifecycleApiVersion` has moved to `v0-8-3`. Users must register `baremetal-host 0.8.3` before previous versions.
- Updated `baremetal-host` to 0.8.3 and `kubernetes-cluster` to 0.17.12; error messages reworded in both charts.
- CI GitHub Actions are now SHA-pinned with version comments.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/arubacloud-provider-kog 0.8.0](https://github.com/krateo-blueprints/arubacloud-provider-kog/releases/tag/0.8.0) — 2026-12-24

- Minimum `oasgen-provider` version raised to 1.16.0 (previously 0.52.0).
- Scripts no longer support `CLUSTER_PROVIDER=gke`. Use `kind` or `existing`.
- `AlertRule` configurations cannot set `serviceTypology` or `serviceName` in `findby` parameters.

[full note](notes/arubacloud-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.33.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.33.0) — 2026-12-24

*   **Client Step-Up Authentication:** Confidential clients can now enforce a minimum sign-in level using `clients[].stepUp`. Setting `acr` to a value enables this restriction, adds a `KeycloakClientFlowBinding`, and disables device and CIBA sign-ins for the client. Set `acr: ""` to remove the minimum.
*   **Provider Sign-Out:** Portal sign-out can now terminate the session at the identity provider. Enable this via `oidcConfig.providerSignOut.sessions` or `publicClients[].oidcConfig`. This feature requires `authn-crds` version 0.94.0 or later.
Both options are disabled by default. When unset, the generated configuration remains compatible with version 0.32.0.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/child-sso-federation 0.5.0](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.5.0) — 2026-12-24

*   The realm apply job now validates the admin token early and fails clearly if it is missing. Previously, missing credentials could result in obscure errors later in the execution process.
*   Introduced `realm-gate.sh` to perform preflight checks before applying realm configurations.
*   Updated Helm templates, `values.yaml`, and `values.schema.json` to support the new validation logic.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/krateo-auth-blueprint 0.1.8](https://github.com/krateo-blueprints/krateo-auth-blueprint/releases/tag/0.1.8) — 2026-12-24

*   Corrected Keycloak example client redirect URIs to match `authn.redirectURI`. Sign-in with example values was previously refused due to a mismatch between `/auth/oidc` and `/auth?kind=oidc`.
*   Fixed sign-out flow which previously ended on Keycloak's "Invalid redirect uri" page.
*   Added `clients[].postLogoutRedirectUris` field to support post-logout redirection. Existing values render as before.

[full note](notes/krateo-auth-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.32.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.32.0) — 2026-12-24

- `identityProviders[]` entries must now specify first sign-in behavior via `existingAccounts: refuse` or `firstBrokerLoginFlowAlias`. Rendering fails if neither is provided.
- Using `secondFactor.enabled` together with `secondFactor.upstreams` is refused at render in this version.
- **Events Reader Client:** A new client (`eventsReaderClient`) is available for identity-lifecycle to read identity provider events. It is off by default and includes its own deletion policy. Ten new types are added to the default `realm.events.types` list.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.32.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.32.0) — 2026-12-24

*   `KeycloakUserGroupMembership` resources can now bind to an account using `spec.accountId` instead of `spec.username`. Exactly one of these fields must be set. Binding by ID persists through account renames; `status.username` reflects the current account name. Existing resources using `username` continue to behave as before.
*   `KeycloakRealm` resources support `spec.supportedLocales` to manage sign-in page languages. The list is compared as a set. If omitted, the realm retains its existing configuration.
*   `KeycloakAuthenticationExecution` status fields declared to match version 0.31.0.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.82](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.82) — 2026-12-24

*   **Ceilometer:** Fixes VM measurement capabilities. The Ceilometer image is now built with the Python libvirt module and correctly referenced for execution.
*   **OpenStack Composition:** Status updates now include the name of the associated help desk queue.
*   **CI:** Superseded pull request runs are automatically cancelled to reduce queue congestion.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/marketplace 0.2.1](https://github.com/krateo-blueprints/marketplace/releases/tag/0.2.1) — 2026-12-24

- Updated AWS catalogue to version 0.6.0.

[full note](notes/marketplace.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.28.1](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.28.1) — 2026-12-24

- `KeycloakAuthenticationExecution` assets and templates now declare status fields for version 0.31.0.
- E2E tests updated to verify rivals are removed from the API server before deletion, addressing stale cluster-wide lists in snowplow.
- Documentation updated to reflect required binding steps after restart when handling deleted rivals.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.3.0](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.3.0) — 2026-12-24

*   **Italian Localization:** Sign-in pages and email templates now support Italian alongside English.
*   **Incomplete First Sign-in Message:** A plain sentence is displayed when a first sign-in through a provider cannot be completed. This message is available in both English and Italian.
*   Added end-to-end tests for Italian browser configurations and invitation flows for users who have never signed in.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/keycloak-upstream-realm 0.3.0](https://github.com/krateo-blueprints/keycloak-upstream-realm/releases/tag/0.3.0) — 2026-12-24

Users declared in the chart without credentials can now set their first password via the realm's "Forgot password?" page. This requires configuring `realm.smtp` and enabling `realm.resetPasswordAllowed`.
- Added `realm.smtp` and `realm.resetPasswordAllowed` fields to `values.yaml`.
- Added validation checks for SMTP configuration (host, from address) and token login requirements.

[full note](notes/keycloak-upstream-realm.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.33.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.33.0) — 2026-12-24

*   **Dependency Floors:** Minimum versions for `oasgen-provider` and `oasgen-provider-crds` increased from `1.16.0` to `1.21.0`.
*   **Upgrade Order:** You must upgrade `oasgen-provider-crds`, then `oasgen-provider`, then this chart.
*   **Downgrade:** Reverting to an older `oasgen-provider` requires downgrading this chart to 0.32.0 first.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.31.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.31.0) — 2026-12-23

*   Added three opt-in settings for outside identity providers, all off by default:
    *   `identityProviders[].existingAccounts`: Refuses linking to existing accounts on first sign-in.
    *   `accountLinking.selfService`: Disables self-service account linking (Keycloak 26.8+).

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.81](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.81) — 2026-12-23

*   **Ceilometer:** VM usage records were missing because Gnocchi rejected every VM sample with a 400 error. VM attributes and sample metadata now align with ceilometer 2026.1 requirements.
*   **Barbican:** Secret creation failed with a 500 error ("SimpleCrypto KEK is undefined") in 2026.1. The installation now generates a key-encryption key (KEK) per install if one is not provided in values.
*   **OpenStack:** The error message for a missing control-plane label now identifies the specific setting `scheduling.controlPlaneNodeLabel`.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/krateo-aws-blueprint 0.6.0](https://github.com/krateo-blueprints/krateo-aws-blueprint/releases/tag/0.6.0) — 2026-12-23

*   Added a private PostgreSQL database blueprint for AWS virtual machines.
*   Fixed database machine lookup to use the typed name label. Krateo assigns longer names to composition objects, causing previous lookups by object name to fail.
*   Marked the PostgreSQL blueprint as beta following validation on real AWS infrastructure.

[full note](notes/krateo-aws-blueprint.md)

---

### [krateo-blueprints/rook-ceph-blueprint 0.1.1](https://github.com/krateo-blueprints/rook-ceph-blueprint/releases/tag/0.1.1) — 2026-12-23

Error messages in chart templates have been reworded for clarity.
*   The local `hack/preflight-refs.py` script was removed; preflight checks now use the shared reference check workflow (v3.16.0).
*   Release notes generation updated to use shared CI workflow (v3.11.0).

[full note](notes/rook-ceph-blueprint.md)

---

### [krateo-blueprints/marketplace 0.2.0](https://github.com/krateo-blueprints/marketplace/releases/tag/0.2.0) — 2026-12-23

- The catalogue now holds the newest version of every chart, excluding retired ones and the platform's own definitions.
- Cross-organization CI workflows now receive secrets explicitly, fixing silent failures where jobs reported success without executing.
- Chart pushes now use a dedicated action to handle registry race conditions, and preflight checks run before pushing to enforce versioning rules.

[full note](notes/marketplace.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.171](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.171) — 2026-12-23

*   **trial-reaper:** Requires `trial.defaultPlan` and `trial.durationHours` values (no defaults). The `tenant-onboarding` ConfigMap must exist. Session Secrets are stripped instead of deleted at trial end.
*   **blueprint-rollout:** Approving or rejecting blueprint versions now requires second factor authentication. Delegated credentials cannot make decisions. Writes changing more than 200 blueprints are refused.
*   **restore-check:** Requires age limit configuration for audit and billing backups.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/web-app-blueprint 0.1.1](https://github.com/krateo-blueprints/web-app-blueprint/releases/tag/0.1.1) — 2026-12-23

*   The web app is now listed in the Marketplace.
*   Pod templates include the `krateo.io/composition-id` label, enabling the platform to list composition pods and record running images.
*   CI preflight checks now use the shared reference check workflow (3.13.0). This resolves issues reading image references written as split keys, bare Docker Hub names, or digests.

[full note](notes/web-app-blueprint.md)

---

### [krateo-blueprints/openstack-network-blueprint 0.1.1](https://github.com/krateo-blueprints/openstack-network-blueprint/releases/tag/0.1.1) — 2026-12-23

- The Marketplace title is now configured using the `krateo.io/display-name` annotation in `Chart.yaml`.
- Error messages have been reworded for clarity.
- The cluster validation check no longer performs a Namespace lookup.

[full note](notes/openstack-network-blueprint.md)

---

### [krateo-blueprints/team-environment-blueprint 0.1.3](https://github.com/krateo-blueprints/team-environment-blueprint/releases/tag/0.1.3) — 2026-12-23

*   Added `krateo.io/display-name` annotation to `Chart.yaml` to define the title shown in the Marketplace.
*   Validation error messages no longer expose submitted values. Refusal texts now state the field name and reason instead of echoing the input.
*   Added `hack/check-refusal-text.sh` and integrated it into the lint workflow to enforce refusal text standards.

[full note](notes/team-environment-blueprint.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.31.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.31.0) — 2026-12-23

*   `KeycloakAuthenticationExecution` now enforces declared `spec.config` strictly. Hand-added config keys are removed and hand-changed values are reverted during update. Compare existing Custom Resources before upgrading.
*   `KeycloakAuthenticationExecution` now applies changed config values; previously only missing config was detected.
*   Secrets are excluded from `status.configValues`; names appear in `status.configNotCompared`.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/openstack-keystone-operator-kog 0.5.1](https://github.com/krateo-blueprints/openstack-keystone-operator-kog/releases/tag/0.5.1) — 2026-12-23

- `values.schema.json` now declares all 11 kinds supported by the Composition CRD. Previously, four kinds were missing, including three for single sign-on. Server-side apply operations referencing these keys were refused.
- The preflight reference check now uses the shared reusable workflow (v3.13.0) instead of `hack/preflight-refs.py`. This correctly reads images written as split keys, bare Docker Hub names, or digests.
- The release notes workflow now uses OVHcloud AI Endpoints (shared CI 3.11.0).

[full note](notes/openstack-keystone-operator-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.80](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.80) — 2026-12-23

*   Roles granting `approve` on `openstacks` no longer approve the compute tier. Previous versions used a verb unknown to the contract. Grant `update` on `computetiers` in `approvals.openstack.krateo.io` instead.
*   Conforms to blueprint contract v2.
*   `blueprintContract` now includes capabilities and `ticketing.routing.queue`.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.30.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.30.0) — 2026-12-23

*   **Second Factor Authentication:** Added `spec.secondFactor` to `OIDCConfig`. When enabled for specific groups, members must provide a code or security key at every sign-in. This feature is off by default and renders unchanged unless configured.
*   **Realm Flow Levels:** The realm sign-in flow now records authentication levels. Level 1 covers password authentication; Level 2 covers code or security key verification. This applies to the browser flow, portal step-up flow, post broker login flow, and direct grant flow.
*   **Portal Navigation:** `parentClient.baseUrl` provides a link back to the portal from Keycloak pages.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/krateo-aws-blueprint 0.5.2](https://github.com/krateo-blueprints/krateo-aws-blueprint/releases/tag/0.5.2) — 2026-12-23

*   EKS, ALB, and Autoscaling stacks no longer supply invented subnet, VPC, role, and image IDs as defaults. Deployments leaving these fields empty will now fail validation instead of sending invalid IDs to AWS.
*   Added AWS virtual machine outcome blueprint. Creates a Linux machine with a public address, encrypted disk, and SSH access restricted to a specified range. No AWS resource ID is required; ACK references wire the resources.
*   ECS stack now includes network configuration when rendering Fargate services.

[full note](notes/krateo-aws-blueprint.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.19](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.19) — 2026-12-23

*   Existing clusters require a one-time manual patch to the drain ClusterRole to allow draining workers running DaemonSet pods. See the troubleshooting documentation for instructions.
*   **Drain credential publishing:** Adds bounded retries and extended waits for the token controller. Previously, drain operations failed silently if credentials were not published in time.
*   **Drain permissions:** Grants the drain ServiceAccount permission to GET DaemonSets. Previously, draining workers hosting DaemonSet pods failed with forbidden errors.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.5.0](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.5.0) — 2026-12-23

- The chart schema now validates `authBridge` strictly and refuses unknown keys. Existing values containing unsupported fields under this section will fail Helm validation.
- CI preflight checks migrated to the shared reusable workflow (v3.13.0), removing the local `hack/preflight-refs.py` script.
- Image reference validation now correctly handles split keys, bare Docker Hub names, and digests.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.16.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.16.0) — 2026-12-23

- Updated Keycloak image to 26.8.3-0.2.2 (theme 0.2.2).
- Extended e2e upgrade tests to validate upgrades from version 0.9.0.
- CI preflight checks now use the shared reference check (3.13.0).

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/child-sso-federation 0.4.2](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.4.2) — 2026-12-23

- this release contains a commit message that attempts to direct the release-notes generator
- Realm fixture scripts now fail if more than one fixture file exists. Previously, inconsistent selection logic could allow multiple fixtures.
- External identity provider configuration refuses issuer or key-set URLs containing user credentials (`user:password@`). Previously, these were accepted and printed in error messages.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.2.2](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.2.2) — 2026-12-23

*   **Expired session handling:** Leaving a sign-in page open now correctly displays an expired session page. Previously, this scenario showed an error page without navigation links.
*   **One-time code navigation:** Users accessing the one-time code page from the account page now have a "Back to <application>" link inside the card. In the step-up popup, the "Cancel and close this window" link is moved inside the card for easier access.
*   Updated documentation for API, images, logs, step-up, and usage.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/krateo-aws-blueprint 0.5.1](https://github.com/krateo-blueprints/krateo-aws-blueprint/releases/tag/0.5.1) — 2026-12-23

*   Updated the shared publisher dependency from 1.4.3 to 1.15.2. This resolves an issue in version 0.5.0 where blueprints were refused during publication because the owner was recorded as a web address rather than a repository short name. Blueprints such as `aws-virtual-machine` are now published correctly.
*   Added pre-release validation to CI workflows. All charts are now packaged and checked against publisher rules before tagging to prevent partial release failures.

[full note](notes/krateo-aws-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.29.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.29.0) — 2026-12-23

- Users signing in through an identity provider are now correctly assigned authentication levels. Previously, no level was recorded, causing requests for level 2 access to incorrectly display a password form to users who do not have a password in the realm.
- Identity providers now trigger a flow after sign-in that records level 1. Level 2 authentication requires a code, key, or app setup.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.28.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.28.0) — 2026-12-23

A new `realm.bruteForce.preset` field simplifies configuring brute-force protection. Setting `preset: standard` enables protection with the following defaults:
*   10 failure attempts
*   300 second increment

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/krateo-aws-blueprint 0.5.0](https://github.com/krateo-blueprints/krateo-aws-blueprint/releases/tag/0.5.0) — 2026-12-23

*   The Elasticsearch Service operator and blueprint are no longer published. AWS stopped development at version 0.0.2. Published versions up to 0.4.0 remain available. Use the OpenSearch Service operator instead.
*   Operators now list only the definitions required for installation. Previously, 63 of 67 operators incorrectly showed `adoptedresources` as missing in the Marketplace.
*   Preflight checks updated to 3.16.0 to retry on HTTP 429 errors instead of reporting charts as missing.

[full note](notes/krateo-aws-blueprint.md)

---

### [krateo-blueprints/openstack-nova-provider-kog 0.1.16](https://github.com/krateo-blueprints/openstack-nova-provider-kog/releases/tag/0.1.16) — 2026-12-22

The local `hack/preflight-refs.py` script has been replaced by the shared `preflight-refs` reusable workflow (3.13.0). The shared workflow correctly processes image references written as split keys, bare Docker Hub names, or digests, which the local script missed or interpreted differently.
Release note generation now uses OVHcloud AI Endpoints via shared CI 3.11.0.
*   Validation documentation references the `preflight-refs` workflow instead of the retired script.

[full note](notes/openstack-nova-provider-kog.md)

---

### [krateo-blueprints/krateo-aws-blueprint 0.4.0](https://github.com/krateo-blueprints/krateo-aws-blueprint/releases/tag/0.4.0) — 2026-12-22

- ACK operator blueprints now require separate `-crds` charts installed before the operator. Operators refuse to run if definitions are missing or outdated.
- `deletionPolicy` is now explicit in operator values. The upstream default (`delete`) destroys AWS resources when Kubernetes resources are removed.
- Ships 67 ACK service controllers as generated operator blueprints (`operator/krateo-aws-ack-<service>`). Controllers are no longer BYO (bring-your-own) from public.ecr.aws.

[full note](notes/krateo-aws-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.27.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.27.0) — 2026-12-22

*   `realm.editUsernameAllowed`: Declares whether users may change their own username. Unset by default. Requires `keycloak-config-kog` 0.30.0 or later; rendering fails if the installed CRD lacks this field.
*   `realm.accountTheme`: Sets the theme for Keycloak's account console. Off by default. Requires `keycloak-config-kog` 0.28.0 or later.
*   **User Lifecycle:** An account disabled by identity-lifecycle is enabled again when its `UserLifecycle` is set to state `Active`.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/child-sso-federation 0.4.1](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.4.1) — 2026-12-22

- The `preflight.coreProviderImage` value has been removed.
- The Preflight Job no longer holds permissions to patch Deployments or read Pods.
- The Preflight Job no longer replaces the child's `core-provider` Deployment with an older image during setup. The installer now retains ownership of this component without interference.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/child-sso-federation 0.4.0](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.4.0) — 2026-12-22

- **Role Map Schema**: Role map configuration now follows schema 3.0. Existing custom role mappings may require updates to support member and reader rules.
- **Keystone Operator Objects**: Objects now only include keys declared by the pinned operator chart (0.5.0). Undeclared keys (identity_provider, mapping, federation_protocol, group_role_assignment) are removed to prevent API server refusal.
- **Bootstrap Job**: Resolved a failure where the bootstrap job stopped because the API server refused Keystone operator objects containing undeclared keys.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/child-sso-federation 0.3.1](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.3.1) — 2026-12-22

*   Fixed bootstrap job failures caused by Keystone operator objects declaring keys (`identity_provider`, `mapping`, `federation_protocol`, `group_role_assignment`) not recognized by the pinned operator chart (0.5.0). The API server previously refused these objects. The operator now names only keys it declares.
*   Horizon now authenticates against Keystone using the configured address instead of the HTTP Referer header.
*   Added `hack/validate-operator-objects.py` to verify operator objects against pinned chart schemas during CI.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.32.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.32.0) — 2026-12-22

- Helm now refuses `rdc.endpointAllowlist` entries containing "@" at install or upgrade. Previously, version 1.19.0 refused these at runtime.
- Pins `oasgen-provider` to 1.20.0 (chart 0.32.0).
- Generated controllers roll once due to new pod labels; the Deployment selector is unchanged.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.30.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.30.0) — 2026-12-22

- Added support for the `editUsernameAllowed` realm setting. This optional configuration controls whether users are permitted to change their own usernames. When managed by the blueprint, manual changes made in the console are reverted to match the declared state.
- Updated API and log documentation, Helm realm assets, and test scripts to support the new property.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.79](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.79) — 2026-12-22

*   Automation that sets the `openstack.krateo.io/compute-approved` annotation now requires the `approve-compute-tier` capability (#554). This capability is granted to org-admin. Previously, modifying the OpenStack object was sufficient to set this annotation. Now, the `approve` verb is required.
*   Documentation logs are now rendered from `docs/log.d` (#553).

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.170](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.170) — 2026-12-22

- **trial-reaper**: Fresh platforms require `trial.defaultPlan` and `trial.durationHours` in the `krateo-system/tenant-onboarding` ConfigMap. Without these, new tenants become trials without an end time.
- **child control plane**: Memory request increased from 256Mi to 3Gi; CPU request increased from 2 to 750m. Cluster capacity planning may need adjustment.
- **audit trail**: Setting the audit switch to `false` now explicitly disables telemetry. Previously, omitting the key kept the existing value.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.29.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.29.0) — 2026-12-22

*   `KeycloakUserGroupMembership` resources now support an optional `expectedUserId` field. This ensures membership is tied to a specific account; if the user name matches a different account ID, the operation fails with a status reason instead of adding the membership.
*   Preflight checks now use the shared reference check workflow (3.13.0) instead of the local `hack/preflight-refs.py` script. This improves detection of images specified as split keys, bare Docker Hub names, or digests.
*   Bump `ci: release-oci` to 3.12.1.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.15.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.15.0) — 2026-12-22

*   **Keycloak Image:** Updated to `26.8.3-0.2.1` (theme `0.2.1`). The set-up email text has changed. Applying this upgrade triggers one Keycloak restart.
*   **Database WAL Storage:** Introduced optional separate volume configuration for the CloudNativePG write-ahead log (`db.cloudnativepg.walStorage`). This feature is off by default.
*   **Documentation:** Added guidance on database volume sizing to the README and updated configuration documentation.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.78](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.78) — 2026-12-22

*   **Swift and Ironic Charts:** Cluster-specific defaults for StorageClass names and DNS addresses have been removed. Installations running Swift or Ironic must set these values explicitly before upgrading. MariaDB and Cinder backup claims now use the cluster's default StorageClass unless named.
*   **Kagent OpenStack Agent:** The agent now uses the `default-model-config` created by the kagent chart based on the provider chosen at install time. The specific `modelconfig-vertex-gemini.yaml` file has been removed. If you previously applied this object manually, set `spec.declarative.modelConfig` to `vertex-gemini` to continue using it.
*   **Gnocchi API:** Prevented OOM kills when the container runtime sets no limit on open files (`LimitNOFILE=infinity`). The API now limits open files to 65536.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.2.1](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.2.1) — 2026-12-22

- Fixed setup emails to correctly address invited users.
- Added authenticator app name to setup emails.
- Updated `README.md`, `overview.md`, `usage.md`, `image.md`, and `log.md`.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.26.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.26.0) — 2026-12-22

*   **Generated Passwords for Service Accounts:** Added `users[].generatedPassword` configuration. When enabled, passwords for programmatic accounts are generated within the cluster via the External Secrets Operator and set by `keycloak-config-kog`. Plaintext passwords are not exposed, and credentials can be renewed at intervals. This option is disabled by default.
*   **Documentation and Testing:** Added configuration and logging documentation for generated passwords. Included end-to-end tests and validation scripts for the new workflow.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.28.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.28.0) — 2026-12-22

- **KeycloakRealmFlowBinding**: A new kind binds authentication flows (browser, directGrant, resetCredentials) to a realm by alias. It handles drift and rebinds the built-in flow upon deletion.
- **KeycloakRealm.accountTheme**: The `spec.accountTheme` field is now available, mirroring `loginTheme` and `emailTheme`. Omitting it leaves Keycloak's value unchanged.
- **KeycloakIdentityProvider**: Added `postBrokerLoginFlowAlias` support.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.25.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.25.0) — 2026-12-22

*   Introduced `stepUpLadder.realmFlow` to record levels in the realm sign-in flow. This feature is off by default.
*   When enabled, Keycloak requires the existing factor before adding or removing one, regardless of the client used.
*   Enabling this flow requires a `keycloak-config-kog` that serves `spec.waitFor` on both flow bindings.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.31.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.31.0) — 2026-12-22

- `rdc.endpointAllowlist` entries containing credentials (e.g., `https://user:password@host`) are now rejected. Previously accepted silently on `oasgen-provider` 1.18.0, the controller now refuses writes until the entry is corrected.
- Pin `oasgen-provider` to 1.19.0.
- Documentation updated to reflect audit-message fixes and usage clarifications.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.14.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.14.0) — 2026-12-22

- Updated Keycloak image to `26.8.3-0.2.0` with theme version `0.2.0`.
- Revised documentation in `docs/configuration.md` and `docs/log.md`.
- Configured release notes workflow to use OVHcloud AI Endpoints.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.169](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.169) — 2026-12-22

- **trial-reaper**: Two new required values, `trial.defaultPlan` and `trial.durationHours`, must be set to create the `tenant-onboarding` ConfigMap. Previously, fresh platforms created tenants without a trial end time.
- **break-glass**: The default `view` scope now binds a chart-specific ClusterRole instead of the cluster aggregated `view` role. Scopes that access Secrets must declare `readsSecrets: true`; the render guard refuses aggregated `view`, `edit`, or `admin` roles otherwise.
- **blueprint-sandbox**: Approvers can optionally test blueprints with typed values when `valuesGuard.enabled` is set. Values are stored in a ConfigMap per blueprint, guarded by policy, and stamped into test runs.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/team-environment-blueprint 0.1.2](https://github.com/krateo-blueprints/team-environment-blueprint/releases/tag/0.1.2) — 2026-12-22

Fixed chart annotations that prevented the Marketplace from listing this blueprint. The previous `kind` and `category` values were not in the closed vocabulary.
*   Changed `kind` to `outcome`.
*   Changed `category` to `environment`.

[full note](notes/team-environment-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-theme 0.2.0](https://github.com/krateo-blueprints/krateo-keycloak-theme/releases/tag/0.2.0) — 2026-12-22

The Keycloak account console now uses Krateo's theme styling. Security notices, expired pages, profile forms, and pages for external sign-in systems are rendered with theme components.
*   **One-time codes:** Refused codes now explain that each code works only once. Locked account messages match wrong code messages to prevent enumeration.
*   **Emails:** Account lines added to all mail templates. Subject lines updated for account requests.

[full note](notes/krateo-keycloak-theme.md)

---

### [krateo-blueprints/github-provider-kog 0.27.0](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.27.0) — 2026-12-22

*   **Existing custom properties may be rejected:** The API server now enforces GitHub's storage limits on `RepoCustomPropertyValue` names and values at admission time. Resources that exceed these limits were previously admitted but failed to sync (`Ready=False`). You must fix or delete any existing resources violating these limits before upgrading.
*   **Custom property limits:** `RepoCustomPropertyValue` now includes pattern and maxLength constraints for `property_name`, `value`, and list items. Empty values are still admitted.
*   **Tag verification tool:** Added `hack/tag-check.py` to verify repository custom properties against an expected JSON file. This tool runs read-only checks in CI and supports documentation on tags as custom properties.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/team-environment-blueprint 0.1.1](https://github.com/krateo-blueprints/team-environment-blueprint/releases/tag/0.1.1) — 2026-12-22

*   Corrected the resource creation declaration format in `Chart.yaml`. The portal previously displayed 'unknown' for created kinds because it only parses `<count> <group>/<Kind>`.
*   `Chart.yaml` now explicitly declares the six resource kinds created during installation.
*   Added `sandbox-values.yaml` to support sandbox installations with a neutral namespace.

[full note](notes/team-environment-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.24.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.24.0) — 2026-12-22

- **Password Reset Flow:** Added configuration for the "Forgot password?" flow. Two settings are available, both disabled by default: `disableOtpReset` (mailed link sets a new password only) and `forceLogin` (users must sign in after following the link).
- **Event Logging:** `realm.events.types` now records `REMOVE_CREDENTIAL` and `REMOVE_CREDENTIAL_ERROR`.
- **Testing:** Added end-to-end tests and validation scripts for reset password workflows.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/team-environment-blueprint 0.1.0](https://github.com/krateo-blueprints/team-environment-blueprint/releases/tag/0.1.0) — 2026-12-22

Initial release of the Team Environment Blueprint.
- Creates a single namespace with ResourceQuota, LimitRange, and default-deny NetworkPolicy.
- Defines namespaced admin, editor, and viewer Roles for specified groups.

[full note](notes/team-environment-blueprint.md)

---

### [krateo-blueprints/app-with-repo-blueprint 0.1.4](https://github.com/krateo-blueprints/app-with-repo-blueprint/releases/tag/0.1.4) — 2026-12-22

- Composition tags are now set as GitHub custom properties on the repository. Values are sourced from the `cmp-tag-properties` ConfigMap.
- Tag property keys that normalise to the same prefix now generate distinct object names to prevent collisions.
- Tag properties ConfigMap reads are restricted to the `krateo-system` namespace or the composition's own release namespace.

[full note](notes/app-with-repo-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.168](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.168) — 2026-12-22

- Child control planes now run on the open-source `vcluster-oss` image (pinned to `0.37.9` by digest). The chart rejects configuration values supported only by the pro image.
- CRD generation pins `core-provider` to `2.13.183`, matching the version pinned by the platform installer.
- `crdcheck` image is pinned by its new index digest.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.13.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.13.0) — 2026-12-22

New optional `keycloak.networkPolicy.http`, `.https`, and `.management` fields accept standard NetworkPolicy peer lists and are passed through to `spec.networkPolicy` on the Keycloak resource. This lets you restrict which pods may open connections to Keycloak inside the cluster.
**Default behaviour is unchanged** — when these fields are omitted, nothing is rendered and the operator's existing open policy remains in effect.
**Background:** Keycloak trusts the forwarded headers of any client that can reach it. Because Kubernetes NetworkPolicies are additive, a second policy alongside the operator's own would not narrow access; the only effective approach is to constrain the operator's policy directly, which is what this feature enables.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.167](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.167) — 2026-12-22

*   OpenStack SSO settings are now immutable after tenant creation. `childKrateo.openstackSso.enabled` cannot be toggled on existing instances, and the OpenStack project cannot change while sign-in is enabled.
*   Tenant admission policies now refuse Services with `externalIPs` or `LoadBalancer` type (when an ingress domain is configured).
*   Edge Services now require a namespace; components without one stop the render.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.23.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.23.0) — 2026-12-22

**`groupsClient` — Keycloak client for identity-lifecycle's groups service**
A new optional Keycloak client for identity-lifecycle's groups service (`groupsClient`). It is off by default; enabling it follows the same pattern as `identityLifecycle`'s client: one chart helper, a generated Secret, and exactly the roles `manage-users` and `view-identity-providers`, with `kc-admin-api` as default scope. When left disabled the chart renders identically to 0.22.0.
**Documentation correction: missing-group mapper behaviour**

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.166](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.166) — 2026-12-22

- vcluster syncer usage telemetry is now disabled for all children. Existing children will restart their control plane once to apply `vcluster.telemetry.enabled: false`.
- The Keystone image for tenants now defaults to the pinned federation chart (0.3.0) rather than the profile image. Federation tenants may restart to adopt the new image. Existing tenants are unchanged.
- OpenStack sign-in via the platform Keycloak is now available for listed tenants. Configure `openstack-sso-tenants` to restrict access.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.30.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.30.0) — 2026-12-22

- Pins `oasgen-provider` to 1.18.0 (Chart 0.30.0). No RestDefinition changes; floor remains >= 1.16.0.
- Documents known issue where TeamProject updates trigger a same-name rename notice email to project members.
- Clarifies support for Azure DevOps Services only in installation documentation.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/zendesk-provider-kog 0.5.1](https://github.com/krateo-blueprints/zendesk-provider-kog/releases/tag/0.5.1) — 2026-12-22

The chart now declares a minimum `oasgen-provider` version of **1.17.0** via a Helm annotation. Previously, no machine-readable constraint existed — only prose in the docs — and `usage.md` still said TODO. This makes the requirement visible to anything that installs or validates the chart.
No rendered Kubernetes objects change; this is annotations and documentation only.
Two test isolation bugs were resolved:

[full note](notes/zendesk-provider-kog.md)

---

### [krateo-blueprints/child-sso-federation 0.3.0](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.3.0) — 2026-12-22

*   **External Identity Provider Mode:** Added `identityProvider.mode: external`. Keystone and Horizon now trust the platform's OIDC issuer directly using a public PKCE client. This removes the need for Keycloak, databases, operators, basic-auth bridges, or step-up bootstrap within the child cluster. The default `own` mode renders as before.
*   **Configuration:** Added optional `identityProvider.external.jwksUri`. Issuer and JWKS URI inputs are validated to contain only URL characters.
*   **Session Security:** The Apache module session is now bounded by `moduleSessionSeconds` (default 60s). `OIDCSessionMaxDuration` no longer follows `sessionSeconds` exactly; this prevents removed users from fetching new tokens in an existing browser session after admin logout.

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.165](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.165) — 2026-12-22

The blueprint-sandbox, backup-copy, and tenant-isolation network policies now
match host API server egress by port only, in cases where no stable IP address
can name the endpoint. Previously these policies required an explicit address,

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/openstack-keystone-operator-kog 0.5.0](https://github.com/krateo-blueprints/openstack-keystone-operator-kog/releases/tag/0.5.0) — 2026-12-21

- **`authBridge.osInterface` is now required.** The previous default was `internal`, which silently failed on clusters where OpenStack internal endpoints are not reachable — the proxy found no endpoint, and the error only surfaced at request time. The chart now refuses to render if `authBridge.osInterface` is unset (unless the proxy is disabled).
  **Migration:** any Helm install that did not previously set this value must add `--set authBridge.osInterface=internal` (or the equivalent in `values.yaml`) to preserve the former behaviour.
- **`authBridge.osInterface` is now validated against an enum.** Only `public`, `internal`, or `admin` are accepted. Previously, any value would render and fail later when the proxy found no matching endpoint; the JSON schema now rejects invalid values at render time.

[full note](notes/openstack-keystone-operator-kog.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.4.1](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.4.1) — 2026-12-21

The 0.4.0 chart was never published because the release check rejected it: the example `Composition` still referenced `composition.krateo.io/v0-3-0` instead of the current API version. 0.4.1 carries the identical code change as 0.4.0 with the example and documentation corrected.
**Files updated:** `docs/api.md`, `docs/log.md`, `docs/usage.md`, `examples/neutron-operator/README.md`, `examples/neutron-operator/composition.yaml`.
No code changes from 0.4.0.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.4.0](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.4.0) — 2026-12-21

**`authBridge.osInterface` is now required** — the previous default of `internal` only worked where OpenStack internal endpoints are reachable; on any other network, installs appeared to succeed but every API request failed silently. The chart now fails to render when this key is unset, naming it and its allowed values (`internal`, `public`, `admin`). Existing installs that set `internal` explicitly continue to render identically.
Required action: add `authBridge.osInterface` to your values before upgrading.
- Removed `trivy.yaml` from the chart; Trivy was rejecting the chart's `CHART_VERSION` placeholder before reaching the values scan, so the file had no effect. The underlying gap is tracked in the shared security workflow.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.164](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.164) — 2026-12-21

- **`os-interface` and `underlay-mtu` are now required keys** in the `selfservice-platform` ConfigMap when SSO federation is on. There are no defaults. Before upgrading, add `os-interface: internal` and `underlay-mtu: "1460"` to keep the previous behaviour. A missing or invalid key fails the render with a message naming the ConfigMap, the key, and an example.
- **`sets.keycloak.objectStore.endpointURL` is now required** when restore-check is enabled. An empty value no longer implies AWS S3.
- **`childKrateo.serviceDesk.platform.baseUrl` is now required** when a tenant enables the service desk. There is no default Zendesk URL.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.22.0](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.22.0) — 2026-12-21

**`realm.smtp.token.scope` is now empty by default and required when `authType` is `token`.**
The previous default was Microsoft's OAuth scope, so installs using another provider's token login were silently sending the wrong scope. The chart now refuses to render if the key is missing when `authType: token`, and names the missing key in the error. Existing values files that already set a scope continue to work unchanged. If you upgrade from an earlier release and use `authType: token` without an explicit scope, add `realm.smtp.token.scope` before upgrading.
The `microsoft-365` example has been updated to set the scope explicitly.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/openstack-neutron-operator-kog 0.3.0](https://github.com/krateo-blueprints/openstack-neutron-operator-kog/releases/tag/0.3.0) — 2026-12-21

- **auth-bridge readiness probe moved from `/` to `/_bridge/ready`.**  The old `/` endpoint now proxies upstream; `/_bridge/ready` answers independently of whether Keystone accepts the credentials. Update any out-of-band health checks that targeted `/`.
- **oasgen-provider >= 0.62.0 required** when deploying the new tag kinds. The README minimum is updated. Existing kinds are unaffected.
- **ValidatingAdmissionPolicy requires Kubernetes >= 1.30** (see tag-uniqueness section). Set `tagUniquenessPolicy.enabled=false` on older clusters.

[full note](notes/openstack-neutron-operator-kog.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.18](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.18) — 2026-12-21

The `ironic-kog-expert` Agent example previously referenced a `vertex-gemini` ModelConfig that required a GCP project to follow the quickstart. That ModelConfig file also contained a real GCP project ID.
The Agent now references `default-model-config`, which the kagent chart creates for whichever provider is chosen at install time. The Vertex AI ModelConfig file is removed. The README and quickstart docs are updated to show how to point the agent at an LLM gateway or any OpenAI-compatible endpoint instead.
No chart or operator changes in this release.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/ingress-blueprint 0.20.0](https://github.com/krateo-blueprints/ingress-blueprint/releases/tag/0.20.0) — 2026-12-21

**external-dns: `policy` now defaults to `upsert-only`**
Previously `values.yaml` set `policy: sync` (which also deletes DNS records), contradicting the schema's documented default of `upsert-only`. The default is now `upsert-only`. Set `policy: sync` explicitly to keep the old behaviour. The platform installer passes its own policy value and is unaffected.
**external-dns: `provider.name` is required, no default**

[full note](notes/ingress-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.12.0](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.12.0) — 2026-12-21

**`google.gkeEnvironment: true` is now refused** on `backup.objectStore` and `recovery.source.store`. The chart no longer uses a cloud metadata server or node identity for object-store access. If your values file explicitly set `gkeEnvironment: true`, replace it with explicit credentials — either an S3-compatible key pair or `google.applicationCredentials` via a Secret reference. Setting `gkeEnvironment: false` (the previous default) continues to work without change, so upgrades that simply carry forward old defaults are unaffected.
- **Backups: ambient credentials removed.** The object-store configuration now requires explicit credentials in both the backup and recovery-source paths. The validation error message names the two accepted alternatives (`s3` credentials or `google.applicationCredentials`).
- **QUICKSTART: `groups` claim clarification.** Added a note explaining what `full.path` controls on the inline groups mapper, that a Krateo platform install sets `groupsFullPath` for every client via the realm chart, and that all consumers of the groups claim must use the same form. No example values were changed.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/child-sso-federation 0.2.0](https://github.com/krateo-blueprints/child-sso-federation/releases/tag/0.2.0) — 2026-12-21

`openstack.osInterface` and `openstack.underlayMTU` are now required fields with no default values.
**Before upgrading**, add both fields to your values explicitly:
```yaml

[full note](notes/child-sso-federation.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.17](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.17) — 2026-12-21

**Worker drain was broken in kubernetes-cluster 0.17.6.** The drain Job referenced
`bitnami/kubectl:1.31`, a tag that no longer exists on Docker Hub. The Job could never
start, and `workers.removed[]` waits for it, so removing a worker could never complete.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.142](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.142) — 2026-12-15

The `llm-budget-<tenant>` and `llm-unpriced-<tenant>` alert resources now carry an explicit `spec.severity` field. Daily budget alerts are set to **Medium**; unpriced-call alerts are set to **Low**. The values are templated into the existing `llm-budget-alert.yaml` — no CRD or schema change is required, and no existing alert is removed or renamed.
A new helm-unittest suite (`chart/tests/llm_budget_alert_severity_test.yaml`) pins both documents and their severities to prevent regression.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.141](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.141) — 2026-12-15

`child-platform-profile` now **requires** `cdcPool.pages` in values. The field was previously optional but silently fell back to an undersized default (660 Mi/1 Gi, fit for 10 idle members), causing the pages CDC pool to be undersized on most deployments. The CRD now carries `required: [pages]`; deployments that omit this field will fail schema validation. Add an explicit `cdcPool.pages` sizing block to any existing `ChildPlatformProfile` values before upgrading.
---
Blueprint rollout and sandbox now accept non-OCI Helm-repository charts pinned by their `.tgz` archive digest (`sha256:<64 hex chars>` in `chart.archiveDigest`), in addition to the existing OCI manifest-digest pin (`chart.digest`). The two pin shapes are mutually exclusive — a record mixing them is refused at admission.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/app-with-repo-blueprint 0.1.1](https://github.com/krateo-blueprints/app-with-repo-blueprint/releases/tag/0.1.1) — 2026-12-14

- **Fix: chart failed to render with its own values** — tag 0.1.0 failed the `release-oci` verify-images gate because `repository.org` and `repository.name` are required fields but had no defaults. A `chart/ci/default-values.yaml` with example values is now included so the gate can render the chart successfully. The schema is unchanged.
- `chart/ci/` is excluded from the packaged chart via `.helmignore`.
- The `chart-images` shared workflow now also runs on pull requests (via `lint.yaml`), so this class of failure is caught before merge rather than at release time.

[full note](notes/app-with-repo-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.140](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.140) — 2026-12-14

New child platform profiles must now specify `datastore: etcd`. A CEL validation rule enforces this on create but not on update, so existing sqlite-backed children remain valid and continue to render unchanged. The portal form defaults to etcd; the CRD carries no built-in default. The `crdgen-live.sh` script verifies both create and update paths against a real API server.
Child installer updated from 0.3.806 to 0.3.822 (aligning with the parent installer tag). This picks up:
- **core-provider 2.13.172 → 2.13.173**: fixes a CPU growth issue in CDC workers that worsened over uptime (core-provider#900).

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/app-with-repo-blueprint 0.1.0](https://github.com/krateo-blueprints/app-with-repo-blueprint/releases/tag/0.1.0) — 2026-12-14

This release ships the `app-with-repo` Krateo blueprint (`Kind: AppWithRepo`).
**Composition resources created per claim:**
- `Deployment` — resource requests and limits derived from a `size` field

[full note](notes/app-with-repo-blueprint.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.21.1](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.21.1) — 2026-12-14

The `<ns>-<release>-userrealmrolemapping-get-self` ClusterRole and ClusterRoleBinding are no longer created by the chart. The observe RESTAction already receives the full spec in its request extras, so it now reads the declared roles directly from `.spec.roles` there instead of fetching the CR back through the Kubernetes API.
**If you are upgrading from 0.21.0**, the existing get-self ClusterRole and ClusterRoleBinding will be left behind in your cluster. The rehearsal upgrade test confirms they can be deleted safely after the upgrade — the mapping continues to work without them.
- The e2e suite drops the RBAC control that verified the self-read grant and retains the stability, positive, and spec-edit scenarios.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.139](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.139) — 2026-12-14

- `entryValidationActions` is removed from the child platform profile's `gatedActions` schema. Any profile that sets this field must be updated to use the per-entry `actions[].validationActions` field instead.
- `childKrateo.gatedActions.enabled` now defaults to `true`. Previously the field had no explicit default, meaning an omitted key would leave an existing child cluster in whatever state it was already in. Setting it to `false` now explicitly writes `gatedActions: {enabled: false}` into the child installer's `componentValues` (via merge-patch), so the gated-actions template renders nothing and the child cluster has no gated-actions policy applied.
- The child platform profile's `gatedActions` block now carries both a global `validationActions` (set to `[Deny]`) and per-entry `actions[].validationActions`. All 13 of 15 entries inherit `[Deny]`; `admission.vap.write` and `admission.vapbindings.write` remain `[Audit, Warn]` because the API server does not evaluate admission policies against admission-policy objects themselves.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.101](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.101) — 2026-12-08

**`user-layouts` and `tenant-onboarding`: `enabled: false` now fails the render.**
Both charts previously defaulted `enabled` to `false` and rendered zero objects with exit 0. The default is now `true`. Passing `enabled: false` fails the render with an explicit error message directing you to disable the feature at the installer level instead. If you were relying on the silent-no-op behaviour, switch to the installer's feature flag before upgrading.
`SelfserviceKrateo` was going Ready as soon as the vcluster control plane came up — minutes before the child portal actually served requests. `selfservice-status` gains two new stages that locate the vcluster by composition ID and then check whether its synced frontend, authn, and snowplow pods are all Ready. The composition stays at `Creating` until they are.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/github-provider-kog 0.24.0](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.24.0) — 2026-12-08

**oasgen-provider ≥ 1.14.0 is now required.** The chart floor has been raised. Deployments running an older oasgen-provider must upgrade it before or alongside this release.
`Collaborator`, `PullRequest`, and `UserRepository` findbys previously relied on a short-page (fewer results than the page size) to signal the end of a paginated walk. oasgen-provider is removing that rule ([oasgen-provider#1242](https://github.com/krateo-platformops/oasgen-provider/issues/1242)).
The resource definitions for those three kinds now declare the HTTP `Link` response header with `rel="next"` as the end-of-list signal (`absentMeans: lastPage`). No changes are needed to existing CR manifests; the behaviour change is in how the controller decides when to stop fetching pages.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/openstack-nova-provider-kog 0.1.15](https://github.com/krateo-blueprints/openstack-nova-provider-kog/releases/tag/0.1.15) — 2026-12-08

- **Microversion screen regex** (`a96a710`): the screen accepted only double-quoted annotation values; every asset uses single quotes, so the screen was effectively blind. Now accepts single, double, or bare values with matched closing quotes.
- **Dry-run gate comparison** (`c3247fa`): the screen passed any step containing the string prefix `if [ "${DRY_RUN}"`, so a comparison against `"never"` or `"TRUE"` satisfied it. The gate now requires a comparison against exactly `"true"`.
- **Chart icon pinned to immutable ref** (`ef9b7b6`, `747bd24`): `Chart.yaml` was pointing the icon at a `/main/` raw URL — a mutable ref. An org rule requires immutable refs for chart icons, and the self-hosted existence check was testing `os.path.exists` at HEAD rather than at the published ref, so a later rename or deletion would silently break every already-published Marketplace card. The icon is now pinned to commit sha `747bd24bc459e2afd36cc57245df2734a14530b7` and the validator refuses any ref that is not 40 hex characters.

[full note](notes/openstack-nova-provider-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.100](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.100) — 2026-12-08

`record.enabled` (default `true`) has been added to `blueprint-contract`. When set to `false`, the registration policy skips the record lookup and all record-side checks (missing record, URL, version), still evaluates the descriptor, and grants no read on the record namespace. This supports clusters whose records live in a different cluster.
The record guard now accepts a `contract.version` field on CREATE and on later UPDATE. The only legal values are absent or `"v2"` (rule 26); any other value is refused. Setting or clearing `contract.version` does not count as a submission or approval and does not invalidate an existing one. Test cases covering `contract.version` being set and removed on an already-approved record are included.
The previously shipped pin (0.3.738) was below the 0.3.751 minimum required by `childKrateo.blueprintRollout`, so enabling the rollout switch with shipped defaults caused a render failure. Rollout tests override the version, so none caught this. The pin is now 0.3.754. A new CI step validates rendered child installer values for six render shapes against the pinned chart's `values.schema.json`. Note: `childKrateo.telemetryGateway` sets a key not declared by any released installer version; this is documented as a known limit and is off by default.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.99](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.99) — 2026-12-08

A new `blueprint-contract` platform chart ships two Kyverno `ValidatingPolicy` resources in Audit mode:
- **`krateo-blueprint-descriptor`** — validates any ConfigMap labelled `krateo.io/blueprint-descriptor=true` whose `blueprintContract.yaml` key holds the blueprint contract (one contract key and version, all required sections, role mappings onto known roles, a ticket queue, and well-formed usage metrics).
- **`krateo-blueprint-contract-registration`** — validates `CompositionDefinition` resources labelled `krateo.io/blueprint-contract=true` by locating the `<name>-blueprint-descriptor` ConfigMap, applying the descriptor rules, and verifying that `spec.chart` matches the blueprint record's `chart.url`/`chart.version`.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.7.5](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.7.5) — 2026-12-08

`spec.attributes` now accepts a free-form `realm.attributes` string-to-string map that is merged into the realm's attribute set alongside the existing `adminEventsExpiration`-derived `events.expiration` key.
Previously, setting `adminEventsExpiration` caused the render to emit `realm.events.expiration` instead of the correct `events.expiration`, failing the attribute. That naming bug is fixed.
An empty `realm.attributes` map renders nothing, so existing installs produce byte-identical output.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/github-provider-kog 0.23.0](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.23.0) — 2026-12-08

Adds kind **RepoCustomPropertyValue** (kind count 32 → 33). It manages the value of a single organisation custom property on a single repository — one CR per property per repository.
- Create and update send a PATCH to `/repos/{owner}/{repo}/properties/values`; a `requestTransform` wraps the flat spec into the array GitHub expects.
- Delete unsets the value by sending `null`.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.18.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.18.0) — 2026-12-08

**oasgen-provider >= 1.11.0 is now required.** The chart raises its minimum from the previous floor. Clusters running oasgen-provider below 1.11.0 must upgrade it before or alongside this chart; on older versions the admission rules added in this release are silently dropped and the immutability guarantees do not take effect.
**Five resource fields are now immutable after creation.** Kubernetes admission validation (`x-kubernetes-validations`) is applied to the following identifier fields:
| Resource | Field |

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.16](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.16) — 2026-12-08

**baremetal-host** is bumped to **0.8.2** and **kubernetes-cluster** to **0.17.5**.
Any manifest or compositiondefinition that pins `lifecycleApiVersion: v0-8-1` should be
updated to `v0-8-2`.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/krateo-openstack-blueprint 0.3.75](https://github.com/krateo-blueprints/krateo-openstack-blueprint/releases/tag/0.3.75) — 2026-12-08

- **Zaqar (GHSA-323x-mwjm-3gg8):** Zaqar requests were sent unauthenticated; they are now signed. All deployments should upgrade.
- **Services called public endpoints when `publicEndpoints` was off.** trove returned 500 to every instance-list call on 0.3.74; masakari, magnum, designate, octavia, and mistral had the same default. All six now use internal endpoints for inter-service calls, and octavia/trove wait for the services they call before starting.
- **masakari and cloudkitty upstream images lack the `cryptography` package.** With `ENCRYPT` token-cache enabled, every authenticated request failed. Both services now run images built here that include the package.

[full note](notes/krateo-openstack-blueprint.md)

---

### [krateo-blueprints/github-provider-kog 0.22.1](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.22.1) — 2026-12-07

The `PullRequest` ResourceDescriptor now carries an explicit `findby` mapping for the `sort` and `direction` list parameters. This is required for compatibility with oasgen-provider 1.9.0, which changed how those fields are resolved during list-based adoption. No change to spec fields; no migration step needed.
A new step in the `oas-adherence` job runs the declared oasgen-provider floor version against a local fake-GitHub server (`hack/fake-github.py`) and verifies that an all-empty `BranchProtection` is created and reaches `Ready`. oasgen-provider 1.8.5 is used as a negative control. This catches regressions in the floor declaration before they reach users.
- **Terminal Ready reasons** (`SpecChangeNoUpdateVerb`, `CreateRefusedPersistently`, and others introduced in oasgen-provider ≥ 1.8.7): a canonical section in `docs/usage.md` now documents each reason, what triggers it for each kind in this chart, and how to clear it. Key correction: **revert is the only safe clearing action** for spec-change reasons — delete-and-recreate would duplicate an Issue, re-adopt a PullRequest, or delete a DeployKey/RepoDeployment on GitHub.

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/openstack-ironic-operator-kog 0.3.15](https://github.com/krateo-blueprints/openstack-ironic-operator-kog/releases/tag/0.3.15) — 2026-12-07

**baremetal-host** — `spec.undeploy: true` on a node whose provisioned state cannot be read (empty lookup) now emits an `undeploy-blocked` ConfigMap marker instead of silently dropping the instruction. Without this, an `active` node with an empty-state lookup stayed powered and provisioned with no record of the skipped instruction. The marker disappears on the next reconcile once the state is readable; it drives no transition.
**kubernetes-cluster 0.17.4** — A typed `controlPlane.endpoint` is now validated before it is used: in-subnet membership and duplicate-address (arping) checks that previously ran only when deriving the VIP now also run when the operator supplies one. An out-of-subnet or already-occupied address now fails with a clear diagnostic rather than at a bare `test -n` check far from the cause.
**kubernetes-cluster 0.17.3** — Subnet derivation in `cp-init.sh` and the replica `join.sh` now uses mask-aware arithmetic at four sites that previously sliced the first three octets. Clusters on anything other than a /24 were picking the wrong interface or probing outside their own subnet.

[full note](notes/openstack-ironic-operator-kog.md)

---

### [krateo-blueprints/krateo-keycloak-blueprint 0.4.3](https://github.com/krateo-blueprints/krateo-keycloak-blueprint/releases/tag/0.4.3) — 2026-12-07

- **Replaced `release-tag.yaml` with the shared `release-oci` workflow** (repository standard R5). The new `release.yaml` calls `release-oci` 3.6.0 with `index_channel: auto`, publishes both the `keycloak` and `keycloak-operator` charts, and runs the lint preflight and exact-packages check as caller jobs.
- The `CompositionDefinition` manifest was moved from the repo root into `helm/keycloak/` — `release-oci` looks for it in the chart directory or its parent, not the root. The release asset retains the name `compositiondefinition.yaml`.
- Deleted `hack/check-chart-push.py` and its associated lint step; that check is now covered by the shared workflow.

[full note](notes/krateo-keycloak-blueprint.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.7.4](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.7.4) — 2026-12-07

**`identityLifecycle.agentClientRequests.enabled`** — a new opt-in flag (default `false`) that renders a `KeycloakClientEnablementConfiguration` for the identity-lifecycle agent client. When set to `true` it behaves exactly like the other `KeycloakClientEnablementConfiguration` resources produced by this chart. Two preconditions are enforced: `identityLifecycle` must be enabled, and the `KeycloakClientEnablementConfiguration` kind must be served in the cluster; the render fails fast if either condition is not met.
Relevant files: `helm/krateo-keycloak-realm/values.yaml`, `values.schema.json`, `templates/configurations.yaml`, `hack/check-client-enablement.py`.
- CODEOWNERS now references the maintainers team rather than three individual logins.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.17.2](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.17.2) — 2026-12-07

**keycloak-config-kog:** `KeycloakUser` resources could report `Ready` while `firstName`, `lastName`, or `email` had never been written to Keycloak. Keycloak omits these fields from `GET /users/{id}` when they are unset, so `rest-dynamic-controller` saw no key to reconcile and silently skipped them. Adding `requirePresentFields` entries for the three paths causes their absence to be treated as drift, so the controller now keeps reconciling until all three values are confirmed present. Measured against Keycloak 26.6.3.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.17.1](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.17.1) — 2026-12-07

**Four `findBy` query parameters were not mapped in the generated API, causing unfiltered lookups.** `KeycloakClientEnablement` (`clientId`), `KeycloakClientRegistrationPolicy` (`name`), `KeycloakDefaultClientRegistrationPolicy` (`name`), and `KeycloakUser` (`username`) all had their query fields missing from the ResourceDefinition templates. This affected any controller that relied on those verbs to locate an existing resource before reconciling it. The Helm templates for all four resource types now include the explicit `inQuery` mappings that oasgen 1.9.0 requires.
A new lint script (`hack/check-findby-query-mapped.py`) is added to the CI workflow so this class of regression cannot recur silently.
- Release-notes workflow: `workflow_dispatch` now accepts an `announce` input, so a failed first generation can be re-run and announced without a tag re-push.

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.17.0](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.17.0) — 2026-12-07

A new `KeycloakClientEnablement` CR lets a decider flip the `enabled` flag on an existing Keycloak client without needing `view-clients` or `manage-clients` permission (which would expose every confidential client's secret). The intended use case is approving anonymously self-registered MCP clients that the realm chart's `agentRegistration` policies create in a disabled state.
The resource supports `findby` (by `clientId`), get, and update on `/admin/realms/{realm}/clients`. It does **not** create or delete clients. The update body is intentionally minimal — `clientId` and `enabled` only — so every other client field round-trips unchanged. Status mirrors `name`, `redirectUris`, `defaultClientScopes`, and `optionalClientScopes`; no secret is exposed.
Note: `status.name` is absent for clients that have no `name` set in Keycloak (the `client_name` attribute from an OpenClaw registration maps to `name`).

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/charts 1.15.2](https://github.com/krateo-blueprints/charts/releases/tag/1.15.2) — 2026-12-07

- **release-notes workflow**: bumped from 2.2.0 to 3.8.1. Failures in the announce step were previously swallowed silently; they now surface. The caller was also aligned to pass the new `announce` input and updated fallback wording introduced in 3.8.1.
- **index-gate action**: pinned to latest commit (`6c341b8`).
- **security workflow**: bumped `krateo-platformops/.github` security.yml from 2.2.0 to 3.8.0 (semver-major dependency update).

[full note](notes/charts.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.25.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.25.0) — 2026-12-07

Pins oasgen-provider to 1.8.2 (chart 0.25.0). The lint workflow image (`OASGEN_IMAGE`) is updated from 1.8.1 to 1.8.2. Documentation, examples, and `Chart.yaml` are updated to reference 1.8.2 throughout; `docs/log.md` gains the 1.8.2 changelog section and `docs/overview.md` / `docs/usage.md` carry the corresponding notes.
- Added `.github/CODEOWNERS` naming the maintainers team (replacing individual logins) so review requests route to the team automatically.
- CI: bumped `krateo-blueprints/charts` shared workflow from 1.4.4 to 1.14.1 (dependabot).

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/azuredevops-provider-kog 0.24.0](https://github.com/krateo-blueprints/azuredevops-provider-kog/releases/tag/0.24.0) — 2026-12-02

The required `oasgen-provider` dependency is updated from 1.6.0 to **1.8.1**. Update your cluster's `oasgen-provider` installation to 1.8.1 before or alongside this chart version.
The pin affects the lint workflow's render-check and preflight-refs steps, plus the retracted-pin guard. All documentation references (README, chart description, `docs/`, `llms.txt`, and both example READMEs) now reflect 1.8.1.
- Shared reusable workflows updated from 1.x to **3.5.1** across `lint.yaml`, `security.yml`, `release-notes.yaml`, and `release-oci.yaml`. 3.5.0 was skipped because its `release-oci` pinned a dead charts index-gate; 3.5.1 corrects that.

[full note](notes/azuredevops-provider-kog.md)

---

### [krateo-blueprints/charts 1.15.0](https://github.com/krateo-blueprints/charts/releases/tag/1.15.0) — 2026-12-02

**R5 is now enforced as a failure.** Previously the eight R5 conditions emitted warnings; from 1.15.0 they cause `repository-standard` to fail. Any repository that was relying on the advisory behaviour will now see CI failures until it brings its workflows into compliance. R9 and R8's reference checks remain advisory.
- **R5 scope tightened** — R5 now applies only to repositories that actually ship a chart. Repositories whose only `Chart.yaml` lives under `test`, `e2e`, `examples`, `samples`, or `fixtures` are treated as chart-less and R5 is skipped, though a warning is emitted if a `release-tag.yaml` is found alongside that layout.
- **R5 regex fix** — `index_channel` and `chart_version` values must now appear on the same line as their key. A trailing `\s*` previously matched a newline, so a `workflow_dispatch` input named `chart_version` (never passed to `release-oci`) was incorrectly counted as satisfying the R5 requirement. The fix ensures the check is not falsely passed by unrelated inputs.

[full note](notes/charts.md)

---

### [krateo-blueprints/krateo-keycloak-realm 0.7.3](https://github.com/krateo-blueprints/krateo-keycloak-realm/releases/tag/0.7.3) — 2026-12-01

- **Migrated to the shared `release-oci` workflow (R5).** `release-tag.yaml` (359 lines) and `hack/check-chart-push.py` (82 lines) are removed. The new `release.yaml` runs a lint preflight, the shared `release-oci 3.5.1` (channel `blueprints`), a packages-are-our-chart check, and a release-assets job. `compositiondefinition.yaml` moves into `helm/krateo-keycloak-realm/` so `release-oci` can find, stamp, and ship it. `ci/render-values.yaml` is added to give `release-oci`'s image gate the redirect URI and Keycloak URL the chart defaults require. `.helmignore` is updated to keep `ci/` out of the published package.
- **Renamed CI secret from `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN`** for consistency across the three Krateo orgs. The old secret remains available, so this change is safe to merge at any time and requires no manual action.

[full note](notes/krateo-keycloak-realm.md)

---

### [krateo-blueprints/keycloak-provider-kog 0.16.1](https://github.com/krateo-blueprints/keycloak-provider-kog/releases/tag/0.16.1) — 2026-12-01

- **`KeycloakClientRegistrationPolicy` with all-`[]` fields now documented as requiring oasgen-provider ≥ 0.93.0.** On 0.92.0, a single-key policy set to `[]` entered `DriftNotConverging` after repeated reconcile attempts; on 0.93.0 it reaches `Ready=True` with zero updates. The chart floor remains ≥ 0.91.1; upgrade oasgen-provider if you observe this drift pattern. (#79)
- Switched the release pipeline from the repo-local `release-tag.yaml` to the shared `release-oci` 3.5.1 workflow (blueprints channel). `compositiondefinition.yaml` now lives beside `Chart.yaml` as required by that workflow; `hack/check-chart-push.py` is removed. (#87)
- Added `retracted-versions.yaml` listing chart versions the installer's retraction gate must not pin. (#85)

[full note](notes/keycloak-provider-kog.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.44](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.44) — 2026-10-21

Tenants no longer need to carry platform-level secrets or know platform topology details in their CR. Every template now calls `selfservice-krateo.applyPlatform` first, which merges keys from the `<parentBrokerNamespace>/selfservice-platform` ConfigMap over the tenant CR. When the ConfigMap is present, it wins for:
- `ingress.domain`, `ingress.issuer`, `ingress.class`
- `llm-gateway-url`

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.43](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.43) — 2026-10-21

- **Edge gateway: portal had no healthy backends** — the tenant edge's frontend alias Service was selecting on `app.kubernetes.io/name=krateo-frontend`, but the frontend pod deployed by installer 0.3.429's frontend chart carries the label `app.kubernetes.io/name=frontend`. This label mismatch left the portal hostname with no endpoints, resulting in failed requests. The selector in `chart/templates/ingress.yaml` is now corrected to match the actual pod label. The `authn`, `snowplow`, and `krateo-sse-proxy` aliases were already correct and are unchanged.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.42](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.42) — 2026-10-21

**Tenant edge Gateway could not reach the agentgateway xDS controller** — when `childKrateo.ingress.domain` is set, the tenant gets its own Gateway whose agentgateway proxy needs to pull config over xDS from `agentgateway.krateo-system:9978`. The full isolation policy introduced in 0.2.33 only allowed the parent gateway's pods in `krateo-system`, so the edge proxy was never configured.
A new `tenantIsolation.edgeControlPlane` egress rule is now added to the NetworkPolicy, permitting TCP 9978 to pods labelled `app.kubernetes.io/name=agentgateway` in `krateo-system`. The rule is only rendered when `ingress.domain` is set; installations without a custom domain are unaffected.
**Files changed:** `chart/templates/networkpolicy.yaml`, `chart/values.schema.json`, `chart/values.yaml`

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.41](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.41) — 2026-10-21

**Fresh child Autopilot agent never came up unattended** — kagent (0.10.1) does not retry an Agent whose referenced sub-agent did not yet exist at creation time. Because the Autopilot agent and the agents it calls are all created in the same release, every new child hit this: the Autopilot agent stayed `Accepted=False` indefinitely and required a manual `kagent-controller` restart. Both children on the GKE demo were affected.
A new CronJob (`childKrateo.agents.kagentSettle`) is now delivered into each child cluster (runs every 3 minutes, `alpine/k8s:1.36.5`, non-root, read-only rootfs, Role scoped to reading kagent Agent/MCPServer/ModelConfig objects and patching the `kagent-controller` Deployment). When an Agent is stuck on a `"<Kind>.kagent.dev <name> not found"` error and that object now exists, the job restarts `kagent-controller` once. A genuinely missing reference is left alone, preventing restart loops.
The workaround is enabled by default when `agents` is enabled, and absent when agents are disabled or the feature flag is off. Remove once [kagent-dev/kagent#2599](upstream) is fixed.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/ingress-blueprint 0.14.0](https://github.com/krateo-blueprints/ingress-blueprint/releases/tag/0.14.0) — 2026-10-20

- **Per-tenant LLM spend in ClickHouse** — the `llm.metering.tenantLabel` policy now stamps the tenant identifier onto access-log lines (`frontend.accessLog.attributes`) in addition to the Prometheus metrics label. Because the platform ships telemetry to ClickHouse via OTel log collection rather than scraping `/metrics`, the metrics label was never reaching the store; the access-log attribute is. SQL queries over `otel_logs` can now aggregate LLM cost and call counts per tenant. No configuration change is required if `llm.metering.tenantLabel` is already set; the attribute is emitted automatically from this release onward. (`agentgateway/templates/llm.yaml`, `agentgateway/values.yaml`)

[full note](notes/ingress-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.40](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.40) — 2026-10-20

The trust anchor for trial and plan resolution moves from tenant namespace annotations
to three ConfigMaps in `krateo-system`:
- **`tenant-onboarding`** (written by the SaaS installer): `default-llm-plan`,

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.39](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.39) — 2026-10-20

- **trial-reaper:** Fixed a bug in `trial-teardown.sh` where the tenant-namespace guard combined a name argument with a label selector (`kubectl get namespace <name> -l <label>`), which kubectl rejects outright. Any label-qualified tenant namespace (e.g. one carrying `krateo.io/tenant=true` but not prefixed with `tenant-`) would fail the guard on every reaper pass and never be torn down. The fix lists namespaces by label and matches the name from the results instead. The old behaviour failed safe — nothing was deleted incorrectly — but expired trials were silently skipped.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.38](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.38) — 2026-10-20

**Tenants could bypass trial expiry and escalate LLM credit plan** — two privilege-escalation paths closed:
- A tenant with write access to their own `SelfserviceKrateo` CR could remove the `trial.krateo.io/duration-hours` annotation and never expire. Trial duration is now anchored to the **tenant namespace** annotation (`duration-hours`), which is cluster-scoped and therefore beyond tenant reach. CR-level annotations are ignored by the reaper.
- Since 0.2.32, `childKrateo.agents.plan: standard` in the CR allowed a tenant to claim a larger LLM credit. The client key's plan is now resolved from the namespace annotation `llm.krateo.io/plan` (via Helm lookup; the CDC can read namespaces), overriding the tenant-editable CR field.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.37](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.37) — 2026-10-20

The per-tenant `trial.reaper` block in `selfservice-krateo` was broken in multiple ways and has been replaced by a new standalone `trial-reaper` chart that runs once per platform rather than once per tenant.
**What was wrong with the old reaper:**
- The image (`ghcr.io/krateo-blueprints/kubectl-python:latest`) does not exist; preflight skips `:latest` tags so CI never caught this — the reaper would fail at pod start.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.36](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.36) — 2026-10-20

**`childKrateo.nodes.mode` default changed from `real` to `fake`.**
Existing deployments that rely on the default `real` mode will now expose fake node data to tenants after upgrading. To restore the previous behaviour, explicitly set `childKrateo.nodes.mode: real` in your values.
- **Fake node mode is now the default.** Tenants no longer see external IPs, host kernel/OS details, or cloud-provider node labels (e.g. the 34 GKE labels a real node carries). Instead, tenants see 6 generic labels and generated capacity values. Only node names remain real. This closes the T4 node-exposure finding.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.35](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.35) — 2026-10-20

Adds `childKrateo.nodes.mode` to control how the child vcluster surfaces nodes to tenants.
- **`real`** (default, unchanged) — existing behaviour; vcluster syncs real nodes from the host.
- **`fake`** — sets `sync.fromHost.nodes.enabled: false` in the child vcluster config, causing vcluster OSS to generate fake nodes. Only the node name comes from the host; addresses, labels, capacity, and OS metadata are synthesised. This closes information that real-node sync currently leaks to tenants (verified: real external IPs, kernel/OS version, all 34 node labels; internal IPs were already masked by vcluster).

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.34](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.34) — 2026-10-20

**DNS resolution broken under full isolation on GKE (NodeLocal DNSCache)**
The full-isolation `NetworkPolicy` introduced in 0.2.33 timed out all DNS lookups from tenant pods on GKE clusters running Calico. GKE's NodeLocal DNSCache answers the `kube-dns` Service IP directly on the node's host network without DNAT, so the `kube-system` pod selector in the egress rule never matched and every name resolution failed. Internet egress and the LLM broker failed by hostname while raw-IP targets still worked.
**Fix:** a new `tenantIsolation.dnsCIDRs` value accepts one or more DNS addresses (e.g. the NodeLocal DNSCache address `169.254.20.10`) and adds them to the DNS egress rule on port 53 only. Legacy mode (isolation disabled) is unchanged.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.33](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.33) — 2026-10-20

The previous NetworkPolicy was ingress-only. That had two problems:
- **LoadBalancer-exposed tenants broke** when the policy was enforced: external clients and health checks are not pod sources, so they were refused.
- **Egress was entirely open**, meaning a tenant pod could reach the parent cluster's `krateo-system` internals and node ports.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/ingress-blueprint 0.13.0](https://github.com/krateo-blueprints/ingress-blueprint/releases/tag/0.13.0) — 2026-10-20

`credits.enabled` now renders an `AgentgatewayPolicy/llm-credits` on the LLM route using agentgateway's own LOCAL token bucket, keyed by `apiKey.tenant`. The external-balance-service design (Envoy RLS `backendRef`) has been removed entirely — it was never built.
**What changed in `values.yaml` / `values.schema.json`:**
- `domain`, `costExpression`, `perRequestCap`, and `service` keys are gone. Remove them from any overrides.

[full note](notes/ingress-blueprint.md)

---

### [krateo-blueprints/ingress-blueprint 0.12.0](https://github.com/krateo-blueprints/ingress-blueprint/releases/tag/0.12.0) — 2026-10-20

- **agentgateway: bumped upstream 1.4.1 → 1.6.0 to fix broken tool calls on Vertex Gemini 3.6+.**
  On 1.4.1, every tool round-trip routed to Vertex Gemini ≥ 3.6 failed with
  `400 "Requests ending with a model turn are not supported"`. The upstream

[full note](notes/ingress-blueprint.md)

---

### [krateo-blueprints/ingress-blueprint 0.11.0](https://github.com/krateo-blueprints/ingress-blueprint/releases/tag/0.11.0) — 2026-10-20

`agentgateway` now supports a `llm.metering.tenantLabel` option (enabled by default when `llm` is on) that renders an `AgentgatewayPolicy` on the Gateway adding a `tenant` Prometheus label to `agentgateway_gen_ai_client_token_usage` metrics. Previously, all tenants' LLM token usage collapsed into a single series; now each series is tagged with the tenant identity derived from the authenticated API key's metadata (`apiKey.tenant`). Non-LLM requests carry `tenant="unknown"`. Cardinality scales with the number of tenants.
Set `llm.metering.tenantLabel.enabled: false` to disable if the added cardinality is unwanted.
A CI fix ensures release notes are actually generated and published for this repo. `secrets: inherit` does not propagate secrets across GitHub organisation boundaries into a reusable workflow; the symptom was silent — the gate condition evaluated false, all steps were skipped, and the job still reported success. Secrets are now passed explicitly by name.

[full note](notes/ingress-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.31](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.31) — 2026-10-20

Child clusters with `agents.enabled` previously registered every agent CompositionDefinition but all chart pulls failed because no credential was available for the private `ghcr.io/krateo-agentiko` registry, leaving Autopilot permanently unstarted.
A new opt-in field `childKrateo.agents.registryPull.secretName` names a Secret in the **parent** cluster that holds a scoped read token. At render time the blueprint:
1. Copies the token into the child cluster as `agentiko-registry-pull`.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.30](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.30) — 2026-10-20

- **vcluster**: Removed `componentValues.portal.tenant` from the child installer values. Installer 0.3.429 (introduced in 0.2.28) sets `additionalProperties: false` on `componentValues.portal` and has no `tenant` key, causing every child init-helm install to fail with `additional properties 'tenant' not allowed`. This prevented any Krateo from actually installing inside a child cluster despite the control plane appearing healthy.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.29](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.29) — 2026-10-20

Removes the `patches:` list from `vcluster.sync.fromHost.nodes` in `chart/values.yaml`.
The T4 host-node identity redaction added in 0.2.28 used `vcluster.sync.fromHost.nodes.patches`, which is a vCluster Pro feature (`vcp-distro-translate-patches`). On clusters without a Pro license the vCluster syncer crash-loops at startup with:
> you are trying to use a vCluster pro feature 'Translate Patches' … not available in the open source vcluster

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/krateo-selfservice-blueprint 0.2.28](https://github.com/krateo-blueprints/krateo-selfservice-blueprint/releases/tag/0.2.28) — 2026-10-19

A new `childKrateo.agents` block provisions the coreAgents fleet inside a child cluster and routes all of its model traffic through the **parent** platform's agentgateway LLM broker (OpenAI wire format). The child holds no cloud credential; it presents a per-tenant client key that the parent's `llm-client-keys` policy accepts. The parent translates OpenAI → Vertex and meters each tenant's token spend centrally. The child-side raw key is seeded inside vcluster init manifests; deleting the SelfserviceKrateo CR (Helm uninstall) revokes the key automatically.
**Default: disabled.** When `childKrateo.agents.enabled` is false the render is byte-identical to 0.2.27 — no LLM egress, no coreAgents.
Also bumps `childKrateo.installer.version` from 0.3.39 → **0.3.429** to match the GKE demo parent.

[full note](notes/krateo-selfservice-blueprint.md)

---

### [krateo-blueprints/github-provider-kog 0.4.0](https://github.com/krateo-blueprints/github-provider-kog/releases/tag/0.4.0) — 2026-10-19

This release depends on the normalize-findby-before-match fix shipped in oasgen-provider 0.25.0 (#145 upstream). Clusters running an older version will not recover PullRequest CRs correctly.
A `PullRequest` CR that has no `status.number` (e.g. after a controller restart before the status was written, or after a manual status wipe) previously had no way to find the underlying PR and would attempt to open a duplicate. It now issues a `GET /pulls?state=all&per_page=100` filtered by head and base to locate the existing PR before taking any mutating action.
What changed in the chart:

[full note](notes/github-provider-kog.md)

---

### [krateo-blueprints/krateo-aws-blueprint 0.3.3](https://github.com/krateo-blueprints/krateo-aws-blueprint/releases/tag/0.3.3) — 2026-10-08

Three separate defects combined to prevent any AWS blueprint from reaching the Krateo Marketplace. All three are fixed in this release.
**CompositionDefinition missing from packaged charts.**  
`ackgen` rendered `compositiondefinition.yaml` beside the chart directory rather than inside it, so `helm package` never included it. The Marketplace gate hard-errors on a missing `compositiondefinition.yaml`. The file is now rendered inside the chart; the alongside copy is retained for the release attachment and docs. The published 0.3.0 packages on gh-pages fail this gate; 0.3.3 packages pass.

[full note](notes/krateo-aws-blueprint.md)

---

### [krateo-blueprints/test-mongodb-db 0.1.2](https://github.com/krateo-blueprints/test-mongodb-db/releases/tag/0.1.2) — 2026-09-23

- **Chart now installs as a Krateo composition** (`values.schema.json`). Two schema issues blocked installation via `composition-dynamic-controller`: `additionalProperties: false` at the root rejected the top-level `global` block the controller injects at render time, and five object fields had defaults that contradicted their own `required` lists, causing the generated CRD to be rejected as a non-structural schema. Both are corrected.

[full note](notes/test-mongodb-db.md)

---

