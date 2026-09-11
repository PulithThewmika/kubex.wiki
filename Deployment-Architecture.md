# Deployment Architecture

![KubeX architecture](https://github.com/user-attachments/assets/8121a0e9-8b8a-406a-a67a-a3117cd6415c)

## Infrastructure Topology

<p align="center">
  <img alt="Infrastructure Topology" src="https://github.com/user-attachments/assets/76871f52-73ac-4d76-826e-515c497b9233" />
</p>

## Docker Compose Services

| Service | Image/Build | Port | Purpose |
|---|---|---|---|
| `ingest` | `services/ingest/Dockerfile` | 8000 | Webhooks, REST API, auth, chat, panel proxy |
| `agent` | `services/agent/Dockerfile` | — | Health scoring, alerting, blast radius |
| `mcp-server` | `services/mcp-server/Dockerfile` | 3001 | MCP tools for NL investigation |
| `grafana` | `grafana/grafana` | 3000 | Dashboards, provisioned via YAML |
| `grafana-renderer` | `grafana/grafana-image-renderer` | — | Server-side panel rendering |
| `postgres` | `postgres:16` (profile: local-db) | 5432 | Local-only escape hatch |

## Kind Cluster Configuration

```yaml
# deploy/kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080    # Sample app NodePort
        hostPort: 8080
```

**Port mappings must be declared at cluster creation** — can't add later without `kind delete` + `kind create`.

## Helm Charts Deployed

| Chart | Namespace | Notes |
|---|---|---|
| kube-prometheus-stack | kubex | Grafana disabled (external container), custom values |
| loki | kubex | Single-binary mode, auth disabled |
| fluent-bit | kubex | DaemonSet, Loki output |
| argo-cd | argocd | + notifications controller |

## Grafana Provisioning

```
deploy/grafana/
├── datasources/
│   └── datasources.yml          # PostgreSQL (Supabase), Prometheus
├── dashboards/
│   ├── provider.yml             # Dashboard auto-provisioning config
│   ├── operator/                # Platform-wide (NULL org, operator-only)
│   │   ├── dora-overview.json
│   │   └── ...
│   └── customer/                # Org-scoped ($org variable)
│       ├── deployment-overview.json
│       ├── dora-metrics.json
│       └── ...
└── ...
```

**Operator dashboards** query DORA views (NULL-org wrappers). **Customer dashboards** call `dora_*('$org'::uuid)` and filter everything by `org_id = '$org'`. The `$org` variable is a hidden constant set server-side by ingest's panel proxy.

## Sample App

Lives in a **separate repo**: [PulithThewmika/deploylens-sample-app](https://github.com/PulithThewmika/deploylens-sample-app)

Three services: `frontend → orders → payments`
- Each has its own Dockerfile, CI pipeline, K8s manifests
- Chaos flags: `ERROR_RATE` (0–1 float), `LATENCY_MS` (int) — for deterministic "bad deploys"
- Images pushed to `ghcr.io`, tagged with short SHA

## Database Connection

```
Supabase Session Pooler (default):
  aws-0-<region>.pooler.supabase.com:5432
  SSL required, asyncpg

Local DB Profile (opt-in):
  localhost:5432 (no SSL)
  docker compose --profile local-db up
```

**Never use**: direct connection (IPv6-only without paid add-on) or transaction pooler (breaks asyncpg prepared statements, no LISTEN/NOTIFY).
