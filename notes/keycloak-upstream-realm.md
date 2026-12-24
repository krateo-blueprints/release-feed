## 0.3.0 — 2026-12-24

## Features

Users declared in the chart without credentials can now set their first password via the realm's "Forgot password?" page. This requires configuring `realm.smtp` and enabling `realm.resetPasswordAllowed`.

- Added `realm.smtp` and `realm.resetPasswordAllowed` fields to `values.yaml`.
- Added validation checks for SMTP configuration (host, from address) and token login requirements.
- Updated `values.schema.json` with closed schema objects and string length limits.
- Updated README with usage examples and documentation for the first password flow.

## Tests and CI

- Extended e2e tests to cover mail flows, brokered sign-ins combined with step-up authentication, and plus-addressed emails.
- CI preflight checks now use the shared reference check workflow (3.13.0).
- CI release notes workflow updated to use shared CI 3.11.0.


