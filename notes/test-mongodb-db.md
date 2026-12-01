## 0.1.2 — 2026-09-23

## 0.1.2

### Fix

- **Chart now installs as a Krateo composition** (`values.schema.json`). Two schema issues blocked installation via `composition-dynamic-controller`: `additionalProperties: false` at the root rejected the top-level `global` block the controller injects at render time, and five object fields had defaults that contradicted their own `required` lists, causing the generated CRD to be rejected as a non-structural schema. Both are corrected.


