## 0.1.7 — 2026-12-26

## 0.1.7

### Breaking

- Deleting an application now preserves the associated repository. Manual cleanup is required for repositories that are no longer needed.

### Documentation

- Updated usage and overview guides to reflect repository lifecycle changes.


## 0.1.6 — 2026-12-26

### Provider Configuration
The platform now determines which provider configuration the repository uses.

### Security and Validation
*   Refusal messages no longer echo entered values. Errors now name the field and reason only.
*   Added a lint workflow step to verify refusal text behavior.

### Marketplace and CI
*   Added `krateo.io/display-name` to `Chart.yaml` for Marketplace titles.
*   CI preflight checks now use the shared workflow (3.13.0).
*   Fixed `runs-on` configuration and Marketplace vocabulary checks in linting.

### Documentation
*   Clarified what remains when configuration cannot see the repository.
*   Documented objects retained after removal.
*   Added details on repository tags and missing permissions.
*   Described refused tag value states (not applied, composition not Ready, 422 error).


## 0.1.4 — 2026-12-22

## Features

- Composition tags are now set as GitHub custom properties on the repository. Values are sourced from the `cmp-tag-properties` ConfigMap.
- Tag property keys that normalise to the same prefix now generate distinct object names to prevent collisions.

## Changes

- Tag properties ConfigMap reads are restricted to the `krateo-system` namespace or the composition's own release namespace.
- Updated `nginx-unprivileged` digest to the 1.30.9 build.
- Updated `krateo-platformops` CI workflow dependencies to version 3.10.8.


## 0.1.1 — 2026-12-14

### Bug fixes

- **Fix: chart failed to render with its own values** — tag 0.1.0 failed the `release-oci` verify-images gate because `repository.org` and `repository.name` are required fields but had no defaults. A `chart/ci/default-values.yaml` with example values is now included so the gate can render the chart successfully. The schema is unchanged.

### CI

- `chart/ci/` is excluded from the packaged chart via `.helmignore`.
- The `chart-images` shared workflow now also runs on pull requests (via `lint.yaml`), so this class of failure is caught before merge rather than at release time.


## 0.1.0 — 2026-12-14

## 0.1.0 — first release

### What's included

This release ships the `app-with-repo` Krateo blueprint (`Kind: AppWithRepo`).

**Composition resources created per claim:**

- `Deployment` — resource requests and limits derived from a `size` field
- `Service` — wired to the Deployment
- `github.krateo.io/Repository` — a GitHub repository provisioned in the composition's namespace

**Key schema points:**

- `repository.org` and `repository.name` are required fields
- `repository.visibility` defaults to `private`
- `configurationRef` accepts an explicit namespace; defaults to `krateo-system`
- Schema is closed (no extra properties allowed)
- Container image is pinned by digest

**Quality gates included:**

- `krateo.io/creates` annotation verified against the rendered composition
- Unit tests, CI pipeline, and documentation


