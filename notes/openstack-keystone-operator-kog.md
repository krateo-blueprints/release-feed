## 0.7.0 — 2027-01-02

## Auth-bridge Token Requirement

The auth-bridge now supports requiring the caller's token. This update introduces new Helm templates and validation scripts to enforce the new authentication contract. Users configuring the auth-bridge should review the updated `values.yaml` and associated templates for new configuration options.

## Chart Icon Stability

The chart icon URL now references a specific commit hash instead of a branch name. This prevents the icon from changing or breaking for already-published versions, as branch-based icons can change over time. The icon file content remains byte-identical to the previous version.


## 0.6.0 — 2026-12-26

### Features

*   `IdentityProject` resources now support native Keystone project tags via `spec.project.tags`.
*   Tag validation is enforced at admission time (max 80 items, specific length and character patterns) to prevent reconcile loop failures.
*   Drift detection for tags uses set equality, ignoring order.

### Fixes

*   `helm uninstall --wait` no longer times out when `IdentityDomain` resources remain. The `RestDefinition` finalizer now waits for these resources to be deleted.

### Documentation

*   API documentation updated to reflect project tag support.
*   Usage logs updated with live OpenStack run records.


## 0.5.1 — 2026-12-23

## Schema Validation

- `values.schema.json` now declares all 11 kinds supported by the Composition CRD. Previously, four kinds were missing, including three for single sign-on. Server-side apply operations referencing these keys were refused.

## CI

- The preflight reference check now uses the shared reusable workflow (v3.13.0) instead of `hack/preflight-refs.py`. This correctly reads images written as split keys, bare Docker Hub names, or digests.
- The release notes workflow now uses OVHcloud AI Endpoints (shared CI 3.11.0).


## 0.5.0 — 2026-12-21

## 0.5.0

### Breaking

- **`authBridge.osInterface` is now required.** The previous default was `internal`, which silently failed on clusters where OpenStack internal endpoints are not reachable — the proxy found no endpoint, and the error only surfaced at request time. The chart now refuses to render if `authBridge.osInterface` is unset (unless the proxy is disabled).

  **Migration:** any Helm install that did not previously set this value must add `--set authBridge.osInterface=internal` (or the equivalent in `values.yaml`) to preserve the former behaviour.

### New features

- **`authBridge.osInterface` is now validated against an enum.** Only `public`, `internal`, or `admin` are accepted. Previously, any value would render and fail later when the proxy found no matching endpoint; the JSON schema now rejects invalid values at render time.

- **Application credentials can now source their secret from a Kubernetes Secret.** Keystone returns the generated application-credential secret only in the create response and never again on `get`. Without a caller-supplied secret a credential was live but permanently unusable — no component held the value. The new `spec.application_credential.secret_ref` field resolves the secret from a Kubernetes Secret in the resource's own namespace via oasgen-provider's `secretRef` resolver. The pointer is stripped from the request body before it reaches Keystone. The existing plaintext `spec.application_credential.secret` field is unaffected.

### Tooling

- `hack/check-resolver-shape.py` added: screens every `RestDefinition` resolver in the chart for three structural constraints required by the `secretRef` resolver pattern, with self-tests and mutation-tested predicates.


