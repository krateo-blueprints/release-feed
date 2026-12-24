## 0.1.8 — 2026-12-24

### Fixes

*   Corrected Keycloak example client redirect URIs to match `authn.redirectURI`. Sign-in with example values was previously refused due to a mismatch between `/auth/oidc` and `/auth?kind=oidc`.
*   Fixed sign-out flow which previously ended on Keycloak's "Invalid redirect uri" page.
*   Added `clients[].postLogoutRedirectUris` field to support post-logout redirection. Existing values render as before.

### CI

*   Updated release notes workflow to use OVHcloud AI Endpoints (shared CI 3.11.0).


