# Options Considered and Trade-offs

Here's why I set up `data-sync` the way I did, what else I looked at, and when I'd change my mind.

## 1. Helm + Kustomize hybrid

| Option | Upside | Downside |
|---|---|---|
| Helm only | One tool, versioning, built-in `helm rollback` | Workload-specific patches clutter `values.*.yaml` |
| Kustomize only | Clean YAML diffs, no template syntax, native to `kubectl` | Lots of copy-paste across services, no chart packaging |
| Helm + Kustomize (picked) | Keeps the shared chart clean and isolates prod cluster overlays (`topologySpreadConstraints`, `SECRET_CHECKSUM`) | Committed `base-rendered.yaml` can drift if CI doesn't check it |

I kept the Helm chart focused on reusable app plumbing and pushed prod-only cluster policy into `standard/data-sync/production/`. To stop `base-rendered.yaml` from going stale, add a CI diff check against `helm template`.

When I'd change it: if we adopt Argo CD or Flux with native Helm+Kustomize rendering, we can stop committing `base-rendered.yaml` entirely.

## 2. Secret handling (`REDIS_PASSWORD`)

| Option | Upside | Downside |
|---|---|---|
| Plaintext in values files | Zero setup | Leaked creds in Git and Helm release Secrets — no |
| Chart Secret + `existingSecret` toggle (picked here) | Works standalone for `helm template` and lets prod opt out cleanly | Takes discipline to enforce `secret.create: false` in prod |
| External Secrets Operator + GCP Secret Manager | Central rotation, IAM audit trail, no secrets in Git | Requires ESO and Workload Identity per cluster |
| Sealed Secrets / SOPS | Safe to commit encrypted values | Extra key-management workflow for every engineer |

For this assignment, I left `secret.create: true` with obvious placeholder strings so reviewers can run `helm template` immediately. In real GKE prod, I'd swap that static Secret for `secret.create: false` + `existingSecret` synced by External Secrets Operator from GCP Secret Manager.

When I'd change it: if compliance requires zero Kubernetes Secret objects in `etcd`, switch to the Secret Manager CSI Driver.

## 3. Rolling pods on secret changes

- Helm `checksum/config` and `checksum/secret` annotations handle rollouts automatically when Helm renders the object. No extra operator needed.
- Kustomize `SECRET_CHECKSUM` covers the case where the Secret is updated outside Helm (CI computes the hash and patches the Deployment).
- Stakater Reloader is the cleaner long-term option if ESO rotates secrets on a schedule without running CI.

I wired both checksum annotations so Helm-only and Kustomize workflows each trigger rollouts.

## 4. Redis lifecycle

I did **not** bundle a Bitnami Redis sub-chart inside `data-sync`. Coupling a stateful cache to a stateless FastAPI chart makes routine app upgrades risky (and an accidental `helm uninstall` could wipe Redis). Treating Redis as an external dependency via `REDIS_HOST` keeps responsibilities clean — Memorystore for prod, or a standalone Redis release in-cluster.

Exception: for throwaway PR preview namespaces, an optional `redis.enabled: false` sub-chart can be worth it.

## 5. Autoscaling (HPA)

| Option | Upside | Downside |
|---|---|---|
| CPU-only `autoscaling/v2` (picked) | Works out of the box with `metrics-server`, easy to reason about | Misses pure I/O wait (e.g., slow Redis) |
| CPU + memory | Catches memory pressure | Python/uvicorn memory rarely drops cleanly, so pods flap |
| KEDA / custom RPS metric | Scales on actual request load or queue depth | Extra adapter/operator to maintain |

Prod scales 3–20 replicas targeting 70% CPU, with a 60s scale-up stabilization window (up to +100% or +4 pods/min) and a 300s scale-down window (max -25%/min) so bursty SEO jobs don't cause thrashing. The template already has an optional `targetMemoryUtilizationPercentage` slot if we want it later.

When I'd change it: if load tests show CPU stays low while latency climbs on Redis/upstream I/O, switch to RPS or concurrency scaling via Prometheus Adapter or KEDA.

## 6. Availability: PDB and topology spread

- `minAvailable: 1` matches the assignment requirement and guarantees at least one pod survives voluntary disruptions. Caveat: once prod regularly runs 6+ pods, I'd switch to `minAvailable: "75%"` or `maxUnavailable: 1` so node upgrades don't evict almost the whole Deployment at once.
- Zone spreading uses `DoNotSchedule` (`maxSkew: 1`) so losing a GCP zone never wipes out capacity. Hostname spreading uses `ScheduleAnyway` as a soft tie-breaker so pods don't pile onto one node without stalling scheduling during tight capacity.

## 7. Metrics scraping

I used a Prometheus Operator `ServiceMonitor` (`release: kube-prometheus-stack`, `/metrics`, `30s` interval, `10s` timeout) rather than `prometheus.io/scrape` pod annotations because BrightEdge already runs `kube-prometheus-stack` and CRDs give cleaner validation and relabeling control. If we move to Google Managed Service for Prometheus later, swap it for `PodMonitoring`.

## 8. Small choices that prevent real headaches

- **`containerPort` decoupled from `service.port`:** Lets us expose the Service on port 80 later without breaking uvicorn on 8080.
- **`imagePullPolicy`:** `IfNotPresent` with a pinned tag (`v1.0.0`) in prod keeps HPA scale-ups fast and avoids failing on transient registry blips. Staging uses `Always` so mutable test tags refresh cleanly.
- **Explicit `env` vs `envFrom`:** Verbose, yes, but every required env var is visible right in the Deployment and a missing ConfigMap/Secret key fails loudly instead of silently.
- **Kustomize `labels` (`includeSelectors: false`, `includeTemplates: true`):** Avoids the deprecated `commonLabels` footgun that mutates immutable Deployment selectors, while still stamping `environment` and `team` onto pods for Loki and cost attribution.
- **Secret fail-fast guard:** `secret.yaml` throws a clear `fail` error if someone sets `secret.create: false` without providing `existingSecret`.

## 9. Ansible VM role (`be-data-sync`)

- **`yum` Python 3.9 + `venv` instead of Docker:** Matches BrightEdge's existing CentOS/Rocky 8 VM fleet (`be-{service}`) without introducing a container runtime onto legacy VMs.
- **Pinned tag `v1.0.0` instead of `main`:** Reproducible deploys and avoids `ansible-lint` `latest[git]`.
- **Dedicated non-login user + systemd hardening:** Runs as `data-sync` with `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=strict`, and `ProtectHome=true`.
- **`EnvironmentFile=-/etc/data-sync/secrets.env`:** Keeps `REDIS_PASSWORD` out of the world-readable unit file while keeping the unit easy to inspect. The leading `-` lets smoke tests boot cleanly when the secrets file isn't provisioned yet.
- **Double `be_role == 'service'` guard:** Checked in both the playbook and `tasks/main.yml` so the role stays safe even if imported elsewhere.
- **Tags only on tasks (not on `- role:`):** Putting `tags:` directly on a role entry forces every tag onto every task inside it, which would break selective `--tags install` vs `--tags deploy`.
- **Internal DNS for VM Redis:** Pointed `group_vars/service.yml` at `be-redis-01.us-central1-a.internal` instead of `*.svc.cluster.local`, since VMs can't resolve cluster-internal DNS by default.

When I'd change it: if VMs stick around long term, build immutable RPMs or Packer images so deploys don't rely on GitHub reachability or compiling wheels on prod hosts.
