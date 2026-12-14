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


