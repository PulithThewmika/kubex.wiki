# Developer Setup

## Prerequisites

- Docker Desktop (with Compose v2.20+)
- Kind (Kubernetes in Docker)
- kubectl
- Helm
- Node.js 18+ (for MCP server)
- Python 3.11+ (for ingest/agent)
- ngrok (for webhook tunneling in dev)
- gh CLI (for project board management)

## Quick Start

```bash
# 1. Clone and configure
git clone https://github.com/PulithThewmika/kubex.git
cd kubex
cp .env.example .env
# Fill in real values in .env (see Environment Variables below)

# 2. Create Kind cluster
make cluster-up

# 3. Install Helm charts (Prometheus, Loki, ArgoCD, etc.)
# (see deploy/helm-values/ for chart configs)

# 4. Start platform services
make up                    # Supabase-backed (default)
# or: make up-local-db     # opt-in local Postgres

# 5. Run migrations
make migrate               # against Supabase
# or: make migrate-local    # against local-db

# 6. Port-forward cluster services
make forwards              # Prometheus :9090, Loki :3100, Alertmanager :9093

# 7. Start React shell (separate terminal)
cd web && npm run dev      # → http://localhost:5173

# 8. Tunnel for webhooks (separate terminal)
make tunnel                # ngrok → :8000
make webhook-update        # patch GitHub webhook with ngrok URL
```

## Makefile Targets

| Target | Description |
|---|---|
| `make cluster-up` | Create Kind cluster with port mappings |
| `make cluster-down` | Delete Kind cluster |
| `make cluster-status` | Show cluster info + node list |
| `make up` | Start docker-compose (Supabase-backed) |
| `make down` | Stop docker-compose |
| `make up-local-db` | Start with opt-in local Postgres profile |
| `make migrate` | Run SQL migrations against `DATABASE_URL` |
| `make migrate-local` | Run migrations against local-db container |
| `make forwards` | Port-forward Prometheus, Loki, Alertmanager |
| `make forwards-stop` | Stop port-forwards |
| `make argocd-forward` | ArgoCD UI at localhost:8443 |
| `make logs` | Tail docker-compose logs |
| `make db-shell` | psql into Supabase |
| `make db-shell-local` | psql into local-db container |
| `make tunnel` | ngrok tunnel on :8000 |
| `make webhook-update` | Patch GitHub webhook with current ngrok URL |
| `make e2e` | Full push-to-alert smoke test |

## Local Port Map

```
┌───────────────────────────────────────────┐
│              Local Ports                   │
│                                            │
│  :3000  ── Grafana                        │
│  :5173  ── React Shell (Vite dev)         │
│  :8000  ── Ingest Service (FastAPI)       │
│  :9090  ── Prometheus (port-forwarded)    │
│  :3100  ── Loki (port-forwarded)          │
│  :9093  ── Alertmanager (port-forwarded)  │
│  :8443  ── ArgoCD UI (port-forwarded)     │
│  :3001  ── MCP Server (internal)          │
│  :5432  ── PostgreSQL (local-db profile)  │
│ :30080  ── Sample app (Kind nodePort)     │
└───────────────────────────────────────────┘
```

## Environment Variables

The authoritative list lives in `.env.example`. Key groups:

### Supabase Database
```
SUPABASE_PROJECT_REF=       # Settings -> General -> Reference ID
SUPABASE_DB_REGION=         # Settings -> General
SUPABASE_DB_PASSWORD=       # DB password from project creation
DATABASE_URL=               # Session pooler string (postgresql+asyncpg://...)
```

### Webhook Secrets
```
GITHUB_WEBHOOK_SECRET=      # Legacy per-repo webhook HMAC
GITHUB_APP_WEBHOOK_SECRET=  # GitHub App webhook HMAC
ARGOCD_WEBHOOK_TOKEN=       # ArgoCD shared bearer
ALERTMANAGER_WEBHOOK_TOKEN= # Alertmanager shared bearer
```

### Monitoring
```
PROM_URL=                   # Prometheus API (localhost:9090 in dev)
LOKI_URL=                   # Loki API (localhost:3100 in dev)
ALERTMANAGER_URL=           # Alertmanager API (localhost:9093 in dev)
```

### Auth
```
GITHUB_CLIENT_ID=           # GitHub OAuth App
GITHUB_CLIENT_SECRET=
JWT_SECRET=                 # Signs session JWT + OAuth state
SHELL_URL=                  # React shell origin for redirects
```

### Scoring Windows
```
BASELINE_WINDOW=30m
OBSERVATION_WINDOW=15m
```

## Testing

```bash
# Unit tests
cd services/ingest && pytest
cd services/agent && pytest
cd services/mcp-server && npm test

# E2E smoke test (requires deploylens-sample-app sibling checkout)
make e2e
```

**Critical**: Never point `*_TEST_DATABASE_URL` at Supabase — test fixtures run `TRUNCATE ... CASCADE`.

## Gotchas

- **Docker Compose v2.20+** required for `depends_on: required: false` syntax
- **Prometheus metrics need `service` label** — configured explicitly in `prometheus-fastapi-instrumentator`
- **`rate()` returns nothing** without steady traffic — run load generator before testing health scoring
- **Grafana provisioned resources** only load on container start — restart after editing YAML
- **Kind port mappings** declared at cluster creation — can't add later without recreate
- **Supabase session pooler only** — direct (IPv6 only) and transaction (breaks prepared statements) don't work
