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


