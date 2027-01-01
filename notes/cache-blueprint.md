## 0.1.0 — 2027-01-01

## 0.1.0

*   Introduced the initial cache blueprint (alpha).
*   Deploys one Valkey pod (Redis protocol) and a ClusterIP Service for applications within one namespace.
*   Offers three size configurations.
*   Supports optional password authentication using an existing Secret.
*   Data is ephemeral: deleting the order deletes the cache, and a restart empties it.
*   No prerequisites need to be installed before deployment.


