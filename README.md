# data-sync deployment repo

Deployment assets for the `data-sync` FastAPI microservice — Helm chart and Kustomize overlay for GKE, plus an Ansible role (`be-data-sync`) for CentOS/Rocky 8 VMs.

I kept things practical and self-contained so you can lint, template, and review everything without standing up a cluster or external Redis first.

## Layout

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── 01-options-and-tradeoffs.md   # Why I picked each approach and what I'd change later
│   └── 02-architecture-and-nfrs.md   # Architecture, NFRs, CI checks, and day-2 maintenance
├── helm/charts/data-sync/            # Base Helm chart + dev, staging, prod values
├── standard/data-sync/production/    # Kustomize overlay on top of rendered Helm output
└── ansible/                          # Inventory, group_vars, playbook, be-data-sync role
```

## Docs

- [docs/01-options-and-tradeoffs.md](./docs/01-options-and-tradeoffs.md) — options considered, trade-offs, and when to revisit them.
- [docs/02-architecture-and-nfrs.md](./docs/02-architecture-and-nfrs.md) — architecture diagrams, env matrix, NFRs, and how to maintain this repo.

## Prerequisites

- Helm 3.12+
- kubectl 1.27+ (ships Kustomize v5)
- Ansible 2.14+ and `ansible-lint` 6+
- Optional: `yq` (for updating `SECRET_CHECKSUM` in CI), `kubeconform`, `kind`/`minikube`

## Part 1: Helm & Kustomize

### Lint and template locally

```bash
helm lint helm/charts/data-sync
helm lint helm/charts/data-sync -f helm/charts/data-sync/values.staging.yaml
helm lint helm/charts/data-sync -f helm/charts/data-sync/values.production.yaml

helm template data-sync helm/charts/data-sync --namespace data-sync-dev
helm template data-sync helm/charts/data-sync --namespace data-sync-staging -f helm/charts/data-sync/values.staging.yaml
helm template data-sync helm/charts/data-sync --namespace data-sync -f helm/charts/data-sync/values.production.yaml
```

### Install / upgrade — staging

```bash
helm upgrade --install data-sync helm/charts/data-sync \
  --namespace data-sync-staging \
  --create-namespace \
  -f helm/charts/data-sync/values.staging.yaml \
  --set-string secret.redisPassword="<STAGING_REDIS_PASSWORD>" \
  --wait --timeout 5m
```

### Install / upgrade — production (Helm only)

Production values disable chart-managed credentials and reference `data-sync-redis`, which should be synced by External Secrets Operator from GCP Secret Manager before deployment:

```bash
helm upgrade --install data-sync helm/charts/data-sync \
  --namespace data-sync \
  --create-namespace \
  -f helm/charts/data-sync/values.production.yaml \
  --wait --timeout 5m
```

### Render and apply — production (Helm + Kustomize overlay)

`standard/data-sync/production/` takes the rendered Helm output and patches `Deployment/data-sync` with:
- multi-zone `topologySpreadConstraints` (`topology.kubernetes.io/zone`, `DoNotSchedule`, `maxSkew: 1`) plus soft hostname spreading (`ScheduleAnyway`)
- `SECRET_CHECKSUM` on the pod template so secret rotations force a rolling restart

```bash
# Re-render base whenever the chart or values.production.yaml changes
helm template data-sync helm/charts/data-sync \
  --namespace data-sync \
  -f helm/charts/data-sync/values.production.yaml \
  > standard/data-sync/production/base-rendered.yaml

# Update SECRET_CHECKSUM in CI before applying
SECRET_HASH="$(printf '%s' "$REDIS_PASSWORD" | sha256sum | awk '{print $1}')"
yq -i ".spec.template.metadata.annotations.SECRET_CHECKSUM = \"${SECRET_HASH}\"" \
  standard/data-sync/production/patch-deployment.yaml

# Preview and apply
kubectl kustomize standard/data-sync/production
kubectl apply -k standard/data-sync/production
```

### Check status and roll back

```bash
kubectl -n data-sync get deploy,pods,svc,hpa,pdb,servicemonitor
kubectl -n data-sync rollout status deploy/data-sync

helm history data-sync --namespace data-sync
helm rollback data-sync <REVISION> --namespace data-sync
```

`ServiceMonitor` assumes the `monitoring.coreos.com/v1` CRD is already installed (part of `kube-prometheus-stack`). The `release: kube-prometheus-stack` label lets Prometheus Operator pick it up automatically on a `30s` scrape interval.

## Part 2: Ansible (`be-data-sync`)

### Lint and syntax check

Run these commands from the repository root. The explicit config path also works from WSL, where /mnt/c may be treated as a world-writable directory and Ansible otherwise ignores the repository config.

```bash
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible-lint ansible/
ansible-playbook --syntax-check \
  -i ansible/inventory/hosts.ini \
  ansible/playbooks/playbook-data-sync.yml
```

### Run the playbook

```bash
# Dry-run
ansible-playbook -i ansible/inventory/hosts.ini \
  ansible/playbooks/playbook-data-sync.yml --check --diff

# Packages, user, and dirs only
ansible-playbook -i ansible/inventory/hosts.ini \
  ansible/playbooks/playbook-data-sync.yml --tags install

# Repo, venv, systemd unit, and service start
ansible-playbook -i ansible/inventory/hosts.ini \
  ansible/playbooks/playbook-data-sync.yml --tags deploy

# Single host
ansible-playbook -i ansible/inventory/hosts.ini \
  ansible/playbooks/playbook-data-sync.yml --limit be-data-sync-01.us-central1-a.internal
```

Both the playbook and `roles/be-data-sync/tasks/main.yml` check `be_role | default('') == 'service'`, so non-service hosts (like `be-redis-01`) are skipped even if the role is reused elsewhere. Tags stay on individual tasks rather than on the `- role:` entry so `--tags install` won't accidentally trigger `deploy` tasks.

## Shortcuts and honest caveats

- **Placeholder image and repo:** `ghcr.io/brightedge/data-sync:v1.0.0` and `https://github.com/brightedge/data-sync.git` are placeholders. Swap them for your Artifact Registry path and real repo URL.
- **External Redis:** I didn't bundle a Redis sub-chart inside `data-sync` — Redis is assumed to run separately (Memorystore or a standalone `bitnami/redis` release).
- **Placeholder secrets:** Dev and staging values use obvious `change-me-*` placeholders so `helm template` works without `--set`. Production uses `secret.create: false` and expects the ESO-managed `data-sync-redis` Secret to exist before deployment.
- **Static `SECRET_CHECKSUM`:** `patch-deployment.yaml` holds a placeholder string; CI should inject the real SHA-256 on deploy.
- **Dev PDB with 1 replica:** `values.yaml` keeps `pdb.enabled: true` (`minAvailable: 1`) so the template renders by default. That would block voluntary node drains at 1 replica, which is fine locally; staging (2) and prod (HPA min 3) stay drain-safe.
- **Ansible VM Redis host:** `group_vars/service.yml` points to `be-redis-01.us-central1-a.internal` instead of `*.svc.cluster.local` because VMs can't resolve Kubernetes internal DNS without extra peering.
- **Ansible role lookup:** Root `ansible.cfg` adds `ansible/roles` to the role search path, so the playbook can use the required `be-data-sync` role name without a relative-path lint violation.
- **Local validation status:** Helm lint and rendering for default, staging, and production, the production render drift check, `kubectl kustomize`, the Ansible syntax check, and `ansible-lint` all pass. Ansible checks were run from Ubuntu 24.04 in WSL using Ansible 2.16.3 and ansible-lint 6.17.2; Helm and kubectl checks were run from Windows.
