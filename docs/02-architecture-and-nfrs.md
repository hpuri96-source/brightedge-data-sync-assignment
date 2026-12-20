# Architecture, NFRs, and Repo Maintenance

How `data-sync` is wired into GKE and our legacy GCP VMs, the non-functional targets I sized for, and how to keep this repo clean as it grows.

## 1. Architecture

`data-sync` is a stateless Python FastAPI app listening on port `8080`, with `/health` returning `{"status": "ok"}`, `/metrics` for Prometheus, and Redis for caching.

### 1.1 GKE production layout

```mermaid
flowchart LR
    Caller["Internal Callers / Ingress"] --> Svc["Service: data-sync\n(ClusterIP :8080)"]
    Svc --> Deploy

    subgraph GKE["GKE Regional Cluster (us-central1)"]
        Deploy["Deployment: data-sync\n(HPA 3-20, PDB minAvailable: 1)"]
        PodA["Zone a"]
        PodB["Zone b"]
        PodC["Zone c"]
        CM["ConfigMap\n(data-sync-config)"]
        Sec["Secret\n(data-sync-secret / ESO)"]
        SM["ServiceMonitor\n(/metrics, 30s)"]
        Prom["Prometheus\n(kube-prometheus-stack)"]
        Graf["Grafana"]
        Loki["Loki"]
    end

    Redis["Redis\n(redis-master.data-sync.svc.cluster.local:6379)"]
    GSM["GCP Secret Manager"]

    Deploy --- PodA
    Deploy --- PodB
    Deploy --- PodC
    CM -. env .-> Deploy
    Sec -. env .-> Deploy
    GSM -. ESO .-> Sec
    Deploy --> Redis
    Prom --> SM --> Svc
    Prom --> Graf
    Deploy -. stdout JSON .-> Loki --> Graf
```

### 1.2 GCP VM layout (Ansible)

```mermaid
flowchart LR
    Ctrl["Ansible Control Node\n(playbook-data-sync.yml)"]
    subgraph VM["be-data-sync-01/02 (Rocky/CentOS 8, be_role=service)"]
        Unit["systemd: data-sync.service\n(user: data-sync)"]
        Venv["/srv/data-sync/venv\n(Python 3.9 + uvicorn)"]
        Secrets["/etc/data-sync/secrets.env\n(0640, root:data-sync)"]
        Journal["journald"]
    end
    RedisVM["Redis\n(be-redis-01.us-central1-a.internal:6379)"]
    Loki["Loki / Promtail"]

    Ctrl -->|tags: install, deploy| Unit
    Unit --> Venv --> RedisVM
    Secrets -. REDIS_PASSWORD .-> Unit
    Unit --> Journal --> Loki
```

## 2. Environment Matrix

| Setting | Dev (`values.yaml`) | Staging (`values.staging.yaml`) | Prod (`values.production.yaml` + overlay) | VM (`group_vars/service.yml`) |
|---|---|---|---|---|
| Namespace / group | `data-sync-dev` | `data-sync-staging` | `data-sync` | `[service]` (`be_role=service`) |
| Scaling | 1 replica | 2 replicas | HPA 3–20 (70% CPU) | Static VMs |
| `APP_ENV` | `development` | `staging` | `production` | `production` |
| `LOG_LEVEL` | `DEBUG` | `INFO` | `INFO` | `INFO` |
| `REDIS_HOST` | `localhost` | `redis-master.data-sync-staging.svc.cluster.local` | `redis-master.data-sync.svc.cluster.local` | `be-redis-01.us-central1-a.internal` |
| `REDIS_PORT` | `6379` | `6379` | `6379` | `6379` |
| `WORKERS` | `1` | `2` | `4` | `4` |
| `MAX_CONNECTIONS` | `25` | `50` | `100` | `100` |
| CPU req / limit | `100m` / `250m` | `150m` / `350m` | `250m` / `500m` | VM-sized |
| Mem req / limit | `128Mi` / `256Mi` | `192Mi` / `384Mi` | `256Mi` / `512Mi` | VM-sized |
| Pull / deploy | `IfNotPresent` | `Always` | `IfNotPresent` (pinned tag) | Git tag `v1.0.0` |
| Zone spread | None | None | Zone hard, node soft | Manual zone placement |
| `ServiceMonitor` | On (`30s`) | On (`30s`) | On (`30s`) | Optional exporter |

## 3. Non-Functional Requirements

### Availability and releases
- Target SLO: `99.9%` monthly (~44 min error budget).
- Rolling updates run with `maxSurge: 1` and `maxUnavailable: 0`, plus a `5s` `preStop` sleep so kube-proxy stops sending traffic before `SIGTERM`.
- Prod stays at `>= 3` replicas spread across GCP zones (`maxSkew: 1`, `DoNotSchedule`), so a single zone failure leaves two-thirds of baseline capacity up.
- PDB keeps `minAvailable: 1` during voluntary node drains.

### Scaling and Redis connection math
- HPA targets 70% CPU across 3–20 replicas. Scale-up allows `+100%` or `+4 pods/min` (`60s` window); scale-down caps at `-25%/min` (`300s` window).
- Watch Redis `maxclients`: 20 max replicas × `MAX_CONNECTIONS=100` = **2,000 concurrent connections**. Make sure Redis is configured with headroom (at least `3,000+` `maxclients`) or add PgBouncer/proxy pooling equivalents if this scales further.
- CPU/memory requests are half the limits (`250m/500m`, `256Mi/512Mi`) to avoid noisy-neighbor OOMs and keep HPA percentages predictable.

### Security
- Pods match Kubernetes Pod Security Standards `restricted`: non-root UID/GID `1000`, `RuntimeDefault` seccomp, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` (with a `64Mi` `/tmp` emptyDir), dropped `ALL` capabilities, and `automountServiceAccountToken: false`.
- No real secrets in Git. Production values set `secret.create: false` and reference `data-sync-redis` (ESO + GCP Secret Manager); that Secret must exist before deployment.
- VMs run as `/sbin/nologin` user `data-sync` with `NoNewPrivileges`, `PrivateTmp`, `ProtectSystem=strict`, `ProtectHome=true`, and `ReadWritePaths=/srv/data-sync`.
- Follow-up I'd add in a real cluster: a `NetworkPolicy` allowing ingress on `8080` only from authorized callers + Prometheus, and egress only to Redis `6379` (plus DNS).

### Probes and failure behavior
- `startupProbe` gives slow cold starts up to 65s (`initialDelaySeconds: 5` + `12 * 5s`) before liveness kicks in.
- `livenessProbe` hits `/health` every 10s; `readinessProbe` hits `/health` every 5s.
- Keep `/health` shallow (process responsiveness only). Don't fail liveness on a transient Redis blip or you'll turn a cache hiccup into a full pod restart loop.
- `terminationGracePeriodSeconds: 30` gives in-flight requests time to finish. `revisionHistoryLimit: 5` keeps quick `rollout undo` options around.

### Observability (Prometheus + Grafana + Loki)
- Scraped every `30s` (`scrapeTimeout: 10s`) via `ServiceMonitor` labeled `release: kube-prometheus-stack`.
- Alerts worth wiring first:
  - 5xx rate `> 1%` for 5m (page) / `> 0.5%` for 15m (warn)
  - p95 latency `> 500ms` for 5m
  - HPA stuck at 20 replicas for 10m, or CPU throttling `> 25%`
  - Available replicas `< 3` in prod, or `> 3` container restarts in 15m
  - Redis error spikes or connections nearing `MAX_CONNECTIONS`
- Logs go to stdout/stderr (collected by Loki) on GKE and journald (`SyslogIdentifier=data-sync`) on VMs.
- Grafana starter panels: request rate, error rate, p50/p95/p99 latency, pod count vs HPA target, CPU/mem vs requests, Redis errors/latency, and Loki error stream filtered on `app_kubernetes_io_name="data-sync"`.

### Cost and DR
- Right-sized requests and the 300s HPA scale-down return idle compute outside crawl peaks while keeping 3 pods up for HA.
- Stateless app tier: RTO `< 5 min` (re-apply from Git with `helm upgrade` or `kubectl apply -k`), RPO `0`.
- Redis is treated as rebuildable cache; backups/failover live with Memorystore or the standalone Redis release.

## 4. Maintaining the Repo

### Promotion flow
1. Open a PR from a feature branch against `main`.
2. Pass lint, render, drift, and secret-scan checks (below).
3. Merge to `main` → auto-deploy to staging and smoke-test `/health`, `/metrics`, and Redis.
4. Promote to prod by bumping `image.tag`, regenerating `base-rendered.yaml`, updating `SECRET_CHECKSUM`, and applying `standard/data-sync/production/`.

### CI checks I'd add
- `helm lint` against default, staging, and production values
- `helm template` + `kubeconform` schema validation
- `kubectl kustomize standard/data-sync/production`
- Drift check so `base-rendered.yaml` never falls behind the chart:
  ```bash
  helm template data-sync helm/charts/data-sync \
    --namespace data-sync \
    -f helm/charts/data-sync/values.production.yaml > /tmp/base-rendered.yaml
  diff -u standard/data-sync/production/base-rendered.yaml /tmp/base-rendered.yaml
  ```
- `ansible-lint ansible/` and `ansible-playbook --syntax-check`
- `gitleaks` / `trivy config` for accidental secrets and misconfigs

### Versioning
- Bump `Chart.yaml` `version` using SemVer (patch for docs/fixes, minor for backwards-compatible options, major for breaking values changes).
- Pin `image.tag` and Ansible `data_sync_repo_version` to matching release tags (never `latest` in staging/prod).

### Rotating `REDIS_PASSWORD`
1. Add the new password version in GCP Secret Manager (use dual Redis ACLs if zero-drop matters).
2. GKE: wait for ESO to sync (or update `data-sync-redis`), let CI update `SECRET_CHECKSUM` in `patch-deployment.yaml`, and run `kubectl apply -k standard/data-sync/production`.
3. VMs: update `/etc/data-sync/secrets.env` (`0640 root:data-sync`) and restart one host at a time (`serial: 1`).
4. Confirm `/health` returns `200`, Prometheus scrape target is `UP`, and Redis error metrics stay flat.

### Adding an environment or service
- New env (e.g. `eu-prod`): add `values.eu-prod.yaml` and a sibling folder under `standard/data-sync/eu-prod/`.
- New service: copy `helm/charts/data-sync/`, update `Chart.yaml`, values, and env keys, then add `standard/<service>/production/` and (if VM-hosted) `ansible/roles/be-<service>/`.
