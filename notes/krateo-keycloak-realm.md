## 0.37.0 — 2027-01-01

## Breaking
*   Requires `authn` and `authn-crds` version 0.93.0 or later.

## Features
*   Added `oidcConfig.tlsCA` to specify a Secret containing the Certificate Authority trusted for Keycloak connections.
*   Enables `authn` to connect to Keycloak via HTTPS using internal cluster addresses.
*   Render validation prevents configuring `tlsCA` with an HTTP discovery URL.

## Documentation
*   Added `examples/in-cluster-keycloak/` demonstrating internal HTTPS connectivity.
*   Updated `docs/usage.md` with configuration details for `tlsCA`.


## 0.36.0 — 2027-01-01

### Breaking

- Offline gates comparing renders with `origin/main` now fail when `origin/main` is missing, instead of skipping.

### Features

- Added `peopleClient` configuration, disabled by default. When enabled, renders a confidential service account client with a generated Secret.
- Client roles are limited to `view-users`, `view-identity-providers`, and `view-clients` within `realm-management`; additional roles are refused.
- Enabling this feature requires Keycloak 26.8.0 or later.
- Disabling the client or downgrading the chart leaves the client in Keycloak unless `peopleClient.deletionPolicy` was `delete` while enabled.

### Documentation

- Updated `docs/configuration.md` and `docs/log.md`.


## 0.35.0 — 2027-01-01

## Breaking

*   **Provider Prerequisite:** Update `keycloak-config-kog` to 0.30.0 or later before upgrading this chart (0.31.0 for `stepUpLadder.realmFlow`, 0.36.0 for `agentRegistration.enabled`).
*   **Username Editing:** `realm.editUsernameAllowed` defaults to `false`. Users cannot change usernames unless explicitly set to `true`.
*   **Client Grants:** OAuth 2.0 device grant and CIBA are disabled by default on created clients.
*   **Downgrade Step:** To revert to a previous version, set `realm.privacyNotice.enabled: false` and apply before uninstalling or downgrading the chart.

## Changes

*   **Email Actions:** The client now sets a base URL using its first absolute redirect URI.
*   **Step-Up Ladder:** When enabled, users are prompted for passwords before setting up the code app.
*   **Icon Stability:** The chart icon URL now references a specific commit hash instead of a branch.

## New Configuration Options

*   `users[].lifecycle`: Manage user state (`Active` or `Deactivated`).
*   `agentRegistration.trustedClientHosts`: Define extra hosts for registering clients.
*   `groupsClosedToIdentityProviders`: Restrict external identity provider mappers from adding users to specific groups.
*   `realm.privacyNotice`: Configure privacy notice links on sign-in pages (requires login theme 0.4.0+).


## 0.34.2 — 2026-12-29

## Improved Text Field Validation and Quoting

Helm templates now quote all text fields or write lists as JSON. The values schema validates names, Secret keys, client IDs, and URLs.

Text values containing characters that YAML cannot carry previously caused rendering failures. These now stop the render process early and identify the specific key causing the error.

The rendered Kubernetes objects are unchanged.


## 0.34.1 — 2026-12-26

## 0.34.1

Error messages produced by validation scripts and documented in usage guides have been reworded for consistency. Refused values are now uniformly named by their key and entry number.

The rendered Helm chart output remains unchanged.

### Changes

- Added `hack/check-refusals.py` to validate error message consistency.
- Updated validation scripts to expect the new error message format.
- Updated documentation to match the reworded error messages.
- Modified Helm templates to align with messaging standards.


## 0.34.0 — 2026-12-26

### Breaking

- Requires `keycloak-config-kog` 0.31.0 or later.

### Changes

- Second factor authentication flow updated. Users providing the code or key in the same sign-in are now asked only once.
- Level 2 authentication includes a sub-flow that passes when the code or key step of the same sign-in succeeds.
- Sign-ins that did not provide the code are prompted at level 2 as before.


## 0.33.2 — 2026-12-25

### Breaking

*   If `stepUpLadder.realmFlow` is enabled, this chart requires `keycloak-config-kog` 0.31.0 or later. The chart will not render if an older provider is installed. Update the provider before upgrading this chart.

### Changes

*   The level 2 sign-in setup flow now consists of one required sub-flow with two alternatives: key entry and code app setup.
*   Users with a key are prompted to provide it; users without a key are offered the code app setup.
*   The earlier code form step remains in the flow as disabled.
*   Behavior is unchanged when `stepUpLadder.realmFlow` is off.


## 0.33.1 — 2026-12-24

### Configuration

Added `deletionPolicy` support for `groupsClient` and `identityLifecycle`. Accepts `""` (default), `orphan`, or `delete`. When set to `delete`, disabling the client in chart values removes the corresponding client from Keycloak. Unset values retain previous behavior.

### Testing and Workflows

*   Extended end-to-end tests to verify account handling when the same user signs in via both OIDC and SAML providers.
*   Added validation for outgoing mail configurations using SMTP authentication over STARTTLS and implicit TLS.
*   Fixed Helm version specification in CI workflows.


## 0.33.0 — 2026-12-24

### New Features

*   **Client Step-Up Authentication:** Confidential clients can now enforce a minimum sign-in level using `clients[].stepUp`. Setting `acr` to a value enables this restriction, adds a `KeycloakClientFlowBinding`, and disables device and CIBA sign-ins for the client. Set `acr: ""` to remove the minimum.
*   **Provider Sign-Out:** Portal sign-out can now terminate the session at the identity provider. Enable this via `oidcConfig.providerSignOut.sessions` or `publicClients[].oidcConfig`. This feature requires `authn-crds` version 0.94.0 or later.

Both options are disabled by default. When unset, the generated configuration remains compatible with version 0.32.0.


## 0.32.0 — 2026-12-24

### Breaking

- `identityProviders[]` entries must now specify first sign-in behavior via `existingAccounts: refuse` or `firstBrokerLoginFlowAlias`. Rendering fails if neither is provided.
- Using `secondFactor.enabled` together with `secondFactor.upstreams` is refused at render in this version.

### Features

- **Events Reader Client:** A new client (`eventsReaderClient`) is available for identity-lifecycle to read identity provider events. It is off by default and includes its own deletion policy. Ten new types are added to the default `realm.events.types` list.
- **Internationalization:** Support for multiple languages on sign-in pages and emails is available via `realm.internationalization` and `graphics.displayNameKey`. Both are unset by default. This feature requires `keycloak-config-kog` 0.32.0 or later.

### Tests and Workflow

- Added `e2e-languages` test suite.
- The `existing-accounts` test now reads every saved event.
- The release workflow rejects charts containing placeholder provider versions.
- `e2e-second-factor` workflows updated to verify sign-in steps during provider upgrades and downgrades.


## 0.31.0 — 2026-12-23

### Configuration

*   Added three opt-in settings for outside identity providers, all off by default:
    *   `identityProviders[].existingAccounts`: Refuses linking to existing accounts on first sign-in.
    *   `accountLinking.selfService`: Disables self-service account linking (Keycloak 26.8+).
    *   Username prefix for outside provider accounts.

### Maintenance

*   Added scripts to compare declared sign-in step settings with those held by Keycloak during upgrades.
*   Added end-to-end workflows for existing account handling and second-factor authentication.
*   Updated documentation for configuration, logging, and second-factor authentication.
*   E2E workflows now use `keycloak-config-kog` 0.31.0.


## 0.30.0 — 2026-12-23

## New Features

*   **Second Factor Authentication:** Added `spec.secondFactor` to `OIDCConfig`. When enabled for specific groups, members must provide a code or security key at every sign-in. This feature is off by default and renders unchanged unless configured.
*   **Realm Flow Levels:** The realm sign-in flow now records authentication levels. Level 1 covers password authentication; Level 2 covers code or security key verification. This applies to the browser flow, portal step-up flow, post broker login flow, and direct grant flow.
*   **Portal Navigation:** `parentClient.baseUrl` provides a link back to the portal from Keycloak pages.

## Documentation and Tooling

*   Added documentation regarding security key usage and procedures for lost keys.
*   Added `hack/admin-roles.sql` to count users holding administration rights in a realm (read-only).
*   Expanded end-to-end tests to cover security key registration, usage, loss, and administrator removal scenarios.

## Notes

*   A changed mail Secret is now detected since `oasgen-provider 0.65.0`.
*   End-to-end validation runs against `keycloak-config-kog 0.30.0` and `authn 0.88.0`.


## 0.29.0 — 2026-12-23

## Fixed

- Users signing in through an identity provider are now correctly assigned authentication levels. Previously, no level was recorded, causing requests for level 2 access to incorrectly display a password form to users who do not have a password in the realm.
- Identity providers now trigger a flow after sign-in that records level 1. Level 2 authentication requires a code, key, or app setup.


## 0.28.0 — 2026-12-23

### New Brute Force Configuration Preset

A new `realm.bruteForce.preset` field simplifies configuring brute-force protection. Setting `preset: standard` enables protection with the following defaults:

*   10 failure attempts
*   300 second increment
*   900 second maximum wait
*   No permanent lockout

Explicit configuration keys override the preset values. Setting `enabled: false` disables protection regardless of the preset. Unset values remain unset to maintain backward compatibility.

### Documentation and Tooling

*   `docs/configuration.md` and `docs/log.md` updated to reflect measured behavior, pause details, and sub-flow traps.
*   `hack/check-realm-security.py` now gates rows based on the new preset logic.
*   `hack/e2e/fresh-full-path.sh` includes an end-to-end row for the full path.
*   Helm `values.yaml`, `values.schema.json`, and templates updated to support the new preset field.


## 0.27.0 — 2026-12-22

## New Configuration Options

*   `realm.editUsernameAllowed`: Declares whether users may change their own username. Unset by default. Requires `keycloak-config-kog` 0.30.0 or later; rendering fails if the installed CRD lacks this field.
*   `realm.accountTheme`: Sets the theme for Keycloak's account console. Off by default. Requires `keycloak-config-kog` 0.28.0 or later.

## Documentation and Behavior

*   **User Lifecycle:** An account disabled by identity-lifecycle is enabled again when its `UserLifecycle` is set to state `Active`.
*   **Email Verification:** Documentation updated regarding when to set `emailVerified` and the consequences of leaving it unset.

## Tests and CI

*   End-to-end tests now cover password reset flows, code app setup, and administrator lifecycle chains on hardened realms.
*   CI preflight checks now use the shared reference check workflow (3.13.0).


## 0.26.0 — 2026-12-22

### New Features

*   **Generated Passwords for Service Accounts:** Added `users[].generatedPassword` configuration. When enabled, passwords for programmatic accounts are generated within the cluster via the External Secrets Operator and set by `keycloak-config-kog`. Plaintext passwords are not exposed, and credentials can be renewed at intervals. This option is disabled by default.
*   **Documentation and Testing:** Added configuration and logging documentation for generated passwords. Included end-to-end tests and validation scripts for the new workflow.


## 0.25.0 — 2026-12-22

### Features

*   Introduced `stepUpLadder.realmFlow` to record levels in the realm sign-in flow. This feature is off by default.
*   When enabled, Keycloak requires the existing factor before adding or removing one, regardless of the client used.
*   Enabling this flow requires a `keycloak-config-kog` that serves `spec.waitFor` on both flow bindings.
*   Added documentation (`docs/realm-flow.md`) and end-to-end tests for realm flow validation.


## 0.24.0 — 2026-12-22

### Features

- **Password Reset Flow:** Added configuration for the "Forgot password?" flow. Two settings are available, both disabled by default: `disableOtpReset` (mailed link sets a new password only) and `forceLogin` (users must sign in after following the link).
- **Event Logging:** `realm.events.types` now records `REMOVE_CREDENTIAL` and `REMOVE_CREDENTIAL_ERROR`.
- **Testing:** Added end-to-end tests and validation scripts for reset password workflows.

### Infrastructure

- **CI:** Release notes workflow updated to use OVHcloud AI Endpoints (shared CI 3.11.0).

### Documentation

- Configuration, log, and usage docs updated to reflect reset credential options.


## 0.23.0 — 2026-12-22

## 0.23.0

### New features

**`groupsClient` — Keycloak client for identity-lifecycle's groups service**

A new optional Keycloak client for identity-lifecycle's groups service (`groupsClient`). It is off by default; enabling it follows the same pattern as `identityLifecycle`'s client: one chart helper, a generated Secret, and exactly the roles `manage-users` and `view-identity-providers`, with `kc-admin-api` as default scope. When left disabled the chart renders identically to 0.22.0.

**Documentation correction: missing-group mapper behaviour**

A mapper whose target group does not exist does not break sign-ins. Keycloak skips the mapper with a warning and the user is authenticated without the group claim. The docs previously implied sign-ins would fail; they now reflect actual behaviour.

### Tests

The `e2e-fresh-full-path` workflow now runs every sign-in and the first administrator's password reset in headless Chromium via Playwright, through a TLS proxy in front of Keycloak for the public host and a local callback listener for the portal. Additional assertions: the realm stores the configured login theme, its pages load only that theme, and the upstream realm without a custom theme loads Keycloak's default (control check). `hack/e2e/first-admin-reset.py` was removed and replaced by the consolidated `hack/e2e/browser-signin.py`.


## 0.22.0 — 2026-12-21

## 0.22.0

### Breaking

**`realm.smtp.token.scope` is now empty by default and required when `authType` is `token`.**
The previous default was Microsoft's OAuth scope, so installs using another provider's token login were silently sending the wrong scope. The chart now refuses to render if the key is missing when `authType: token`, and names the missing key in the error. Existing values files that already set a scope continue to work unchanged. If you upgrade from an earlier release and use `authType: token` without an explicit scope, add `realm.smtp.token.scope` before upgrading.

The `microsoft-365` example has been updated to set the scope explicitly.

### New features

**`realm.smtp.credentialsSecret.externalSecret` — produce the SMTP credentials Secret from an external store.**
Previously the SMTP credentials Secret had to be created by hand before the first install. The new option (disabled by default) renders an ExternalSecret of the same name with `creationPolicy: Owner`, holding only the fields the active `authType` needs. Missing required settings are caught at render time. A Secret that already exists under that name is adopted in place. The Secret is retained on uninstall because `identity-lifecycle` reads it.

### Tests

- E2E suite updated to keycloak and keycloak-operator charts 0.12.0.
- Fresh-install full-path test proves a first administrator who has no password can sign in via "Forgot password?": a sign-in fails, one mail is sent, the emailed link sets a password without an Admin API call, and the resulting token carries exactly `["/admins"]`.
- Sign-in failures now name the page where Keycloak stopped; missing-token errors are reported cleanly.
- Compiled Python bytecode files are excluded from the repository.

### Fixes

- Corrected a stale comment that said nothing in the chart creates subgroups; `groups[].children` does (since 0.20.0).


## 0.7.5 — 2026-12-08

## 0.7.5

### realm.attributes: extra realm attributes on KeycloakRealm

`spec.attributes` now accepts a free-form `realm.attributes` string-to-string map that is merged into the realm's attribute set alongside the existing `adminEventsExpiration`-derived `events.expiration` key.

Previously, setting `adminEventsExpiration` caused the render to emit `realm.events.expiration` instead of the correct `events.expiration`, failing the attribute. That naming bug is fixed.

An empty `realm.attributes` map renders nothing, so existing installs produce byte-identical output.

Example use — step-up authentication LoA mapping:

```yaml
realm.attributes:
  acr.loa.map: '{"silver":1,"gold":2}'
```

`hack/check-realm-attributes.py` is added and wired into the lint workflow to validate attribute keys.

**Files changed:** `helm/krateo-keycloak-realm/templates/realm.yaml`, `_helpers.tpl`, `values.yaml`, `values.schema.json`, `docs/configuration.md`, `.github/workflows/lint.yaml`, `hack/check-realm-attributes.py`.

### CI

The release-notes workflow gains an `announce` dispatch input so that releases whose notes previously fell back can be re-run by hand with announcement enabled.


## 0.7.4 — 2026-12-07

## 0.7.4

### New feature

**`identityLifecycle.agentClientRequests.enabled`** — a new opt-in flag (default `false`) that renders a `KeycloakClientEnablementConfiguration` for the identity-lifecycle agent client. When set to `true` it behaves exactly like the other `KeycloakClientEnablementConfiguration` resources produced by this chart. Two preconditions are enforced: `identityLifecycle` must be enabled, and the `KeycloakClientEnablementConfiguration` kind must be served in the cluster; the render fails fast if either condition is not met.

Relevant files: `helm/krateo-keycloak-realm/values.yaml`, `values.schema.json`, `templates/configurations.yaml`, `hack/check-client-enablement.py`.

### Internal / CI

- CODEOWNERS now references the maintainers team rather than three individual logins.
- CI workflows (`release-notes`, `release-oci`) pinned to action version 3.8.0.


## 0.7.3 — 2026-12-01

## 0.7.3

### CI

- **Migrated to the shared `release-oci` workflow (R5).** `release-tag.yaml` (359 lines) and `hack/check-chart-push.py` (82 lines) are removed. The new `release.yaml` runs a lint preflight, the shared `release-oci 3.5.1` (channel `blueprints`), a packages-are-our-chart check, and a release-assets job. `compositiondefinition.yaml` moves into `helm/krateo-keycloak-realm/` so `release-oci` can find, stamp, and ship it. `ci/render-values.yaml` is added to give `release-oci`'s image gate the redirect URI and Keycloak URL the chart defaults require. `.helmignore` is updated to keep `ci/` out of the published package.

- **Renamed CI secret from `CHARTS_PUBLISH_TOKEN` to `PACKAGES_TOKEN`** for consistency across the three Krateo orgs. The old secret remains available, so this change is safe to merge at any time and requires no manual action.


