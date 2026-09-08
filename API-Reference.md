# API Reference

All HTTP endpoints are served by the **Ingest Service** (FastAPI, port 8000).

## Endpoint Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Ingest Service Routes                             │
│                                                                     │
│  PUBLIC (browser / external)                                        │
│  ├── /auth/github              GET   OAuth login redirect           │
│  ├── /auth/github/callback     GET   OAuth callback                 │
│  ├── /auth/me                  GET   Current user + memberships     │
│  ├── /auth/switch-org          POST  Switch active org              │
│  │                                                                   │
│  ├── /webhooks/github          POST  Legacy GitHub webhook          │
│  ├── /webhooks/github-app      POST  GitHub App webhook             │
│  ├── /webhooks/argocd          POST  ArgoCD notification            │
│  │                                                                   │
│  ├── /api/deployments          GET   List deployments (org-scoped)  │
│  ├── /api/deployments/:id      GET   Get deployment detail          │
│  ├── /api/services             GET   List services                  │
│  ├── /api/services/:id         GET   Get service detail             │
│  ├── /api/alerts               GET   List alerts                    │
│  ├── /api/alerts/inbound       POST  Alertmanager webhook receiver  │
│  ├── /api/dora                 GET   DORA metrics summary           │
│  │                                                                   │
│  ├── /api/clusters             GET   List clusters                  │
│  ├── /api/clusters             POST  Register new cluster           │
│  ├── /api/clusters/:id         GET   Get cluster detail             │
│  ├── /api/clusters/:id         DELETE Remove cluster                │
│  ├── /api/clusters/:id/token   POST  Rotate cluster token           │
│  ├── /api/clusters/:id/heartbeat POST Agent heartbeat               │
│  ├── /api/clusters/:id/queries GET   Poll pending PromQL            │
│  ├── /api/clusters/:id/results POST  Submit query results           │
│  │                                                                   │
│  ├── /api/settings             GET   Org settings                   │
│  ├── /api/settings/api-keys    POST  Create API key                 │
│  ├── /api/settings/api-keys/:id DELETE Revoke API key               │
│  │                                                                   │
│  ├── /api/chat                 POST  Chat proxy (→ Gemini + MCP)    │
│  ├── /api/prom                 GET   PromQL relay to cluster Prom   │
│  ├── /api/grafana/panels       GET   Embeddable panel config        │
│  ├── /api/grafana/proxy/*      GET   Grafana reverse proxy          │
│  │                                                                   │
│  ├── /api/install/manifest     GET   Cluster agent install manifest │
│  │                                                                   │
│  ├── /mcp                      GET/POST External MCP connector      │
│  │                                                                   │
│  ├── /integrations/slack/*     GET/POST Slack OAuth + management    │
│  │                                                                   │
│  INTERNAL (service-to-service, MCP_INTERNAL_TOKEN)                   │
│  ├── /internal/notify          POST  Agent → Slack notification     │
│  └── /internal/relay/*         POST  Internal relay endpoints       │
└─────────────────────────────────────────────────────────────────────┘
```

## Authentication by Route

| Route Pattern | Auth Method |
|---|---|
| `/auth/*` | None (initiates OAuth) / Session JWT (for `/me`, `/switch-org`) |
| `/webhooks/github` | HMAC `X-Hub-Signature-256` (`GITHUB_WEBHOOK_SECRET`) |
| `/webhooks/github-app` | HMAC `X-Hub-Signature-256` (`GITHUB_APP_WEBHOOK_SECRET`) |
| `/webhooks/argocd` | Bearer `ARGOCD_WEBHOOK_TOKEN` |
| `/api/alerts/inbound` | Bearer `ALERTMANAGER_WEBHOOK_TOKEN` |
| `/api/*` | Session JWT cookie **or** org API key (Bearer) |
| `/api/clusters/:id/heartbeat`, `/queries`, `/results` | Per-cluster bearer token |
| `/mcp` | Org API key (swapped for internal token) |
| `/internal/*` | Bearer `MCP_INTERNAL_TOKEN` |
| `/integrations/slack/*` | Session JWT cookie |

## Webhook Handlers

### GitHub Legacy (`webhooks_github.py`)
- Events: `workflow_run`, `deployment_status`
- Auth: HMAC-SHA256 against `GITHUB_WEBHOOK_SECRET`
- Idempotent via `ON CONFLICT (workflow_run_id)`

### GitHub App (`webhooks_github_app.py`)
- Events: `installation`, `installation_repositories`, `workflow_run`, `deployment_status`
- Auth: HMAC-SHA256 against `GITHUB_APP_WEBHOOK_SECRET`
- Routes to org via `installations.github_installation_id`

### ArgoCD (`webhooks_argocd.py`)
- Events: sync status changes
- Auth: Bearer `ARGOCD_WEBHOOK_TOKEN`
- Idempotent via `ON CONFLICT (argocd_revision, service_id)`
- Image tag extraction from `summary.images` for correlation fallback

## REST API Endpoints

All `/api/*` endpoints (except webhooks/alerts/clusters) require session JWT or API key auth and are org-scoped.

### Deployments
```
GET /api/deployments?service_id=N&limit=50&offset=0
GET /api/deployments/:id
```

### Services
```
GET /api/services
GET /api/services/:id
```

### Alerts
```
GET /api/alerts?active=true&service_id=N
```

### DORA
```
GET /api/dora?period=30d
```
Calls the SQL functions with the session's org_id.

### Settings
```
GET  /api/settings
POST /api/settings/api-keys    {name: "..."}  → returns raw key once
DELETE /api/settings/api-keys/:id
```

## Grafana Integration

### Panel Proxy (`grafana.py`)
```
GET /api/grafana/panels         → list of embeddable dashboard UIDs
GET /api/grafana/proxy/d/:uid/* → reverse proxy to Grafana
```

Only `customer/` dashboard UIDs are embeddable (hardcoded allowlist in `EMBEDDABLE_DASHBOARD_UIDS`). The proxy injects `$org` as the user's org_id — the browser cannot override it.

### PromQL Relay (`prom.py`)
```
GET /api/prom?query=...&time=...
```

Routes to the org's newest-heartbeated connected cluster. Returns Prometheus error envelopes on timeout/disconnect (never empty data).
