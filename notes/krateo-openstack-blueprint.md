## 0.3.90 — 2027-01-02

### Features
- Added image builds for masakari, ceilometer, barbican, and gnocchi supporting OpenStack 2026.2.
- Implemented a limit on access duration after a sign-in session is ended.

### Fixes
- The Neutron network agent now restarts automatically if it hangs following an Open vSwitch restart.
- Configured time limits for the Horizon memcached client to prevent connection issues.
- The blueprint descriptor is now published using only the current installation's addresses.

### Infrastructure
- The memcached service now uses the official 1.6.47 Alpine image.


## 0.3.89 — 2026-12-31

### Breaking

- Users upgrading from 0.3.78 or earlier must approve the compute tier and configure the console address.
- Configuration validation now rejects fields reserved for the platform.

### Changes

- Container images updated to 2026-12-28 upstream builds.
- OpenStack integration declaration aligned with code behavior.


## 0.3.88 — 2026-12-29

## Security
Scripts handling credentials no longer enable command tracing, preventing secrets from appearing in logs.

## Improvements
*   Horizon sign-in failures now log the specific reason for failure.
*   OpenStack node label refusal messages list resolution steps before detailing the refusal reason.
*   Gnocchi images rebuilt from Kolla's 2026-12-29 builds.
*   Internal images rebuilt on the 2026-12-28 builder.


## 0.3.87 — 2026-12-26

### Platform Capabilities
The `capabilities` chart now supports settings that allow the platform to enforce limits. New schemas and templates define order limits and validation rules for deployment configurations.

### Documentation
*   Updated `README.md` with installation instructions.
*   Clarified traffic flow for public endpoints inside the cluster.
*   Rendered `docs/log.md` with recent changelog entries regarding compute tier approval and platform settings.

### Tooling
*   Added `validate-order-limits.py` and `gen-capabilities-chart.py` scripts to `hack/` for validation and generation tasks.


## 0.3.86 — 2026-12-26

## MariaDB Durability

Previously, answered commits could be lost if a node crashed. The MariaDB configuration now ensures these commits survive node failures.

New validation gates and scripts verify MariaDB durability during deployment.

## Documentation

The README was updated to reflect installation details for version 0.3.85. Automated log documentation was rendered.


## 0.3.85 — 2026-12-26

### Bug Fixes

*   Fixed installation failures occurring when configuring `publicEndpoints`. Redirect routes and port numbers are now processed correctly.
*   Added validation to ensure port numbers are specified as whole numbers.

### Documentation

*   Updated `README.md` with installation verification details and KOG set information for version 0.3.84.
*   Added log entries covering HTTPS redirects, node addresses in pod ranges, and public endpoint testing.

### Dependencies

*   Updated core provider version.


## 0.3.84 — 2026-12-26

# 0.3.84

### Breaking
*   The Horizon dashboard Service type defaults to `ClusterIP` instead of `NodePort 31000`. Users relying on the default NodePort for external access must update their configuration.

### Fixes
*   The Mariadb controller now retries when the Kubernetes API is briefly unavailable.

### Documentation
*   Updated README with installation details for 0.3.83 and upgrade measurements from 0.3.82.
*   Rendered `docs/log.md`.


## 0.3.83 — 2026-12-25

### Fixes
*   **PowerDNS:** DNS answers are now served from the database instead of individual replica caches, preventing inconsistent responses.
*   **Mistral:** The API now serves with uWSGI to prevent pods from hanging during startup.
*   **Charts:** Nodes with unready pods can now be drained. Test pods correctly inherit tolerations.
*   **Images:** `image_repo_sync` now correctly names Docker's maintained client image.
*   **Helm-toolkit:** Error messages have been reworded.

### Features and Documentation
*   **Status:** Status output now shows the sign-in level required by the console.
*   **Console:** Added documentation for a link that opens the console in a single project with single sign-on.
*   **Quickstart:** The compute quickstart guide is now applicable to any cluster.
*   **CI:** Added validation checks for status schema, URL requirements, and API availability.


## 0.3.82 — 2026-12-24

### Changes

*   **Ceilometer:** Fixes VM measurement capabilities. The Ceilometer image is now built with the Python libvirt module and correctly referenced for execution.
*   **OpenStack Composition:** Status updates now include the name of the associated help desk queue.
*   **CI:** Superseded pull request runs are automatically cancelled to reduce queue congestion.
*   **Documentation:** Change log documentation (`docs/log.md`) is now rendered from source files in `docs/log.d`.


## 0.3.81 — 2026-12-23

### Fixes

*   **Ceilometer:** VM usage records were missing because Gnocchi rejected every VM sample with a 400 error. VM attributes and sample metadata now align with ceilometer 2026.1 requirements.
*   **Barbican:** Secret creation failed with a 500 error ("SimpleCrypto KEK is undefined") in 2026.1. The installation now generates a key-encryption key (KEK) per install if one is not provided in values.
*   **OpenStack:** The error message for a missing control-plane label now identifies the specific setting `scheduling.controlPlaneNodeLabel`.

### Improvements

*   **PowerDNS:** Tests wait for MariaDB over TCP and report collected problems when the schema is missing.
*   **Documentation:** `docs/log.md` is now rendered from `docs/log.d`.


## 0.3.80 — 2026-12-23

### Breaking

*   Roles granting `approve` on `openstacks` no longer approve the compute tier. Previous versions used a verb unknown to the contract. Grant `update` on `computetiers` in `approvals.openstack.krateo.io` instead.

### Changes

*   Conforms to blueprint contract v2.
*   `blueprintContract` now includes capabilities and `ticketing.routing.queue`.
*   Descriptor SSO addresses now reference the installation's Horizon and Keystone instead of `skyline.openstack.example.com`.
*   Horizon raw settings validate as valid Python literals (`true`, `false`, `null`).
*   `WEBSSO_USE_HTTP_REFERER` is disabled by default.
*   `docs/log.md` is now rendered from `docs/log.d`.


## 0.3.79 — 2026-12-22

## Breaking

*   Automation that sets the `openstack.krateo.io/compute-approved` annotation now requires the `approve-compute-tier` capability (#554). This capability is granted to org-admin. Previously, modifying the OpenStack object was sufficient to set this annotation. Now, the `approve` verb is required.

## Changes

*   Documentation logs are now rendered from `docs/log.d` (#553).


## 0.3.78 — 2026-12-22

## Breaking

*   **Swift and Ironic Charts:** Cluster-specific defaults for StorageClass names and DNS addresses have been removed. Installations running Swift or Ironic must set these values explicitly before upgrading. MariaDB and Cinder backup claims now use the cluster's default StorageClass unless named.
*   **Kagent OpenStack Agent:** The agent now uses the `default-model-config` created by the kagent chart based on the provider chosen at install time. The specific `modelconfig-vertex-gemini.yaml` file has been removed. If you previously applied this object manually, set `spec.declarative.modelConfig` to `vertex-gemini` to continue using it.

## Fixes

*   **Gnocchi API:** Prevented OOM kills when the container runtime sets no limit on open files (`LimitNOFILE=infinity`). The API now limits open files to 65536.
*   **Agent Hostnames:** Fixed agents crash-looping in virtual clusters (vcluster) where `hostname --fqdn` returned empty. The host now defaults to the Kubernetes node name if the FQDN is unavailable.
*   **RPC Probes:** Health and readiness probes now target the host the agent actually registered under, preventing mismatches when the node name fallback is used.

## Changes

*   **Neutron and Keystone KOG:** `authBridge.osInterface` is now explicitly set to `internal` in documentation and values, aligning with upcoming chart requirements.
*   **Documentation:** Log rendering now sources from `docs/log.d`.


## 0.3.75 — 2026-12-08

## 0.3.75

### Security

- **Zaqar (GHSA-323x-mwjm-3gg8):** Zaqar requests were sent unauthenticated; they are now signed. All deployments should upgrade.

### Bug fixes

- **Services called public endpoints when `publicEndpoints` was off.** trove returned 500 to every instance-list call on 0.3.74; masakari, magnum, designate, octavia, and mistral had the same default. All six now use internal endpoints for inter-service calls, and octavia/trove wait for the services they call before starting.

- **masakari and cloudkitty upstream images lack the `cryptography` package.** With `ENCRYPT` token-cache enabled, every authenticated request failed. Both services now run images built here that include the package.

- **gnocchi's resources-cleaner CronJob had never succeeded.** Its rendered script had no `#!` line; the kernel refused it on every run. Fixed.

- **cloudkitty-processor was OOM-killed on 16-CPU nodes** because worker counts were derived from the node's CPU count instead of a fixed value. watcher-api and skyline would have failed on 32-CPU nodes. Worker counts are now fixed values.

- **Heat's CloudFormation signature check was always 403.** Keystone's `/v3/ec2tokens` requires an authenticated caller; heat now uses its own service credentials for that call.

- **mariadb and rabbitmq restarted on any Secret change**, not only when credential data changed. They now restart only when the credential hash changes.

- **credential-roots gate** compared items incorrectly and failed when no tag was present; CI now fetches tags before running it. The gate also logs which tag it compared, so CI runs show it ran.

- **Gates pinned-download step** failed entire unrelated pull-request jobs on a single 503 from raw.githubusercontent.com. Downloads are now retried on 429, 5xx, and network errors.

- **powerdns smoke test** did not restart an exited server during recovery, unlike the kubelet. Fixed.

### High-availability and resource sizing

Every serving Deployment now runs ≥ 2 replicas and rolls with `maxUnavailable 0`. Eight upstream PodDisruptionBudgets that selected no pods (designate, cloudkitty, masakari) are fixed. Every container, including init containers and hook-cleanup Jobs, now requests CPU and memory and has a memory limit; CPU limits are absent by default to avoid throttling. glance and tacker remain at one pod (ReadWriteOnce mounts); openstack-exporter and openstack-mysqld-exporter are documented single-replica exceptions. Full request totals: 9.8 CPU / 14.6 GiB for the control plane, plus 1.3 CPU / 1.9 GiB per node.

### Images

- barbican and gnocchi rebuilt without `linux-libc-dev`, removing 75 CVE allowlist entries.
- redis 7.2.17 mirrored at the digest the tag now serves.

### Gates added

`validate-api-availability`, `validate-pod-resources`, `validate-catalog-endpoints`, `validate-credential-hash`, `validate-credential-roots`, `validate-heat-ec2`, `validate-hooks-rerunnable`, `validate-internal-clients`, `validate-worker-counts`, `validate-zaqar-auth`, and an updated `smoke-api` gate.

### Maintenance

- CODEOWNERS replaced three individual logins with the `maintainers` team.
- dependabot now moves all workflow pins to one source together to prevent mismatched pin versions from blocking the pre-release gate.
- `krateo-platformops/.github` actions bumped to 2.2.0; `krateo-blueprints/charts` workflows to 1.4.4; `actions/create-github-app-token` to 3.4.0.


