## 0.2.2 — 2026-12-29

## 0.2.2

- The values schema now validates names, namespaces, keys, and durations.
- Helm templates quote text fields to ensure proper handling.
- Rendered Kubernetes objects remain unchanged.
- New tests and scripts verify text field checking and quoting.


## 0.2.1 — 2026-12-27

### Features

- Prevented duplicate Private CA instances. Installing a second copy that would share cluster-wide objects with an existing one is now refused.
- Added a README to the Helm package covering prerequisites, configuration options, access permissions, and post-deletion behavior.
- Updates to existing instances and installations over Secrets left by previous versions continue to work as before.

### Maintenance

- Added Helm tests and updated lint workflows.


## 0.2.0 — 2026-12-24

## 0.2.0

## Optional CA Certificate Secret

The chart now supports publishing the public CA certificate (`tls.crt`) as a Kubernetes Secret. This enables integration with software that requires CA trust anchors in Secret format rather than ConfigMap.

Enable this via the new `bundle.secret` values block. When enabled, the chart renders a second Bundle targeting a Secret. The default ConfigMap Bundle remains unchanged.

### Configuration

Set `bundle.secret.enabled` to `true`. You must provide:
*   `name`: Unique Secret name.
*   `key`: The key within the Secret.
*   `namespaces`: List of target namespaces.

### Validation Rules

Rendering fails if:
*   `name` is missing.
*   `name` matches `ca.name`, `bundle.name`, or the bootstrap Issuer name.
*   `namespaces` is empty.
*   `namespaces` includes the release namespace.

### Scripts

Added `hack/check-bundle-secret.py` for linting and `hack/live-proof-bundle-secret.sh` for live validation.


