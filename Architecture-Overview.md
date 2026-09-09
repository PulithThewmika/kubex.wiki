# Architecture Overview

![KubeX architecture](https://github.com/user-attachments/assets/8121a0e9-8b8a-406a-a67a-a3117cd6415c)

## High-Level System Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        EXTERNAL EVENT SOURCES                          │
│                                                                         │
│   GitHub Actions ──webhook──┐      ArgoCD Notifications ──webhook──┐   │
│   (CI: build events)        │      (CD: sync events)               │   │
│                              │                                      │   │
│   GitHub App ──webhook──────┤      Alertmanager ──webhook─────────┤   │
│   (installation events)     │      (alert events)                  │   │
└──────────────────────────────┼──────────────────────────────────────┼───┘
                               ▼                                      ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     DOCKER-COMPOSE (Central Platform)                   │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                    Ingest Service (FastAPI :8000)                  │  │
│  │                                                                    │  │
│  │  ┌──────────┐ ┌──────────┐ ┌───────────┐ ┌──────────────────┐    │  │
│  │  │ Webhook  │ │ REST API │ │ Auth/OAuth│ │ Correlation      │    │  │
│  │  │ Handlers │ │ Endpoints│ │ + JWT     │ │ Engine           │    │  │
│  │  └────┬─────┘ └────┬─────┘ └───────────┘ └────────┬─────────┘    │  │
│  │       │             │                              │              │  │
│  │       ▼             ▼                              ▼              │  │
│  │  ┌──────────────────────────────────────────────────────────┐     │  │
│  │  │                    Supabase Postgres                      │     │  │
│  │  │              (managed, session pooler)                    │─────┼──┤
│  │  └──────────────────────────────────────────────────────────┘     │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌────────────────────┐  ┌───────────────────┐  ┌──────────────────┐   │
│  │  Detection Agent   │  │  MCP Server       │  │  Grafana (:3000) │   │
│  │  (APScheduler 60s) │  │  (TypeScript)     │  │  provisioned     │   │
│  │  health scoring    │  │  stdio + HTTP     │  │  dashboards      │   │
│  │  alerting          │  │  NL investigation │  │  operator +      │   │
│  │  reconciliation    │  │                   │  │  customer sets   │   │
│  └────────────────────┘  └───────────────────┘  └──────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                      KIND CLUSTER (kubex namespace)                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │                  Sample App (3 services)                     │       │
│  │   frontend ──→ orders ──→ payments                           │       │
│  │   (each: Prometheus metrics + chaos flags)                   │       │
│  └─────────────────────────────────────────────────────────────┘       │
│                                                                         │
│  ┌──────────────┐ ┌────────────┐ ┌──────────────┐ ┌──────────────┐    │
│  │ Prometheus   │ │ Loki       │ │ Fluent-Bit   │ │ ArgoCD       │    │
│  │ (kube-prom-  │ │ (single-   │ │ (DaemonSet)  │ │ + Notifs     │    │
│  │  stack)      │ │  binary)   │ │              │ │  controller  │    │
│  │  :9090       │ │  :3100     │ │              │ │  :8443       │    │
│  └──────────────┘ └────────────┘ └──────────────┘ └──────────────┘    │
│                                                                         │
│  ┌──────────────┐                                                      │
│  │ Alertmanager │                                                      │
│  │  :9093       │                                                      │
│  └──────────────┘                                                      │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                     REACT SHELL (Vite :5173)                            │
│                                                                         │
│   Dashboard │ Services │ Deployments │ Alerts │ Chat │ Settings        │
│   Grafana-embedded panels │ GitHub OAuth login                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## Two Runtime Zones + Managed Database

### 1. Kind Cluster (`kubex` namespace)
The Kubernetes environment running the sample application and monitoring stack:
- **Sample App**: `frontend → orders → payments` (each with chaos flags: `ERROR_RATE`, `LATENCY_MS`)
- **Prometheus**: kube-prometheus-stack Helm chart (Grafana component disabled — separate container)
- **Loki + Fluent-Bit**: Log aggregation (single-binary Loki, DaemonSet Fluent-Bit)
- **ArgoCD**: GitOps CD with notifications controller delivering webhooks to ingest
- **Alertmanager**: Alert routing to Slack and ingest webhook endpoint

### 2. Docker-Compose (Central Platform)
Runs outside the cluster for fast iteration:
- **Ingest Service**: FastAPI app — webhooks, REST API, auth, chat proxy, Grafana panel proxy
- **Detection Agent**: APScheduler 60s loop — health scoring, alerting, blast radius discovery
- **MCP Server**: TypeScript, stdio + Streamable HTTP — natural-language tools for investigation
- **Grafana**: Provisioned dashboards, reads Supabase Postgres + proxied Prometheus

### 3. Supabase (Managed Postgres)
- Always-on, backed-up PostgreSQL instance
- Session pooler connection (IPv4, port 5432, TLS required)
- `grafana_ro` read-only role for dashboard SQL panels
- The compose `postgres` service is an opt-in `--profile local-db` escape hatch only

## Tech Stack

| Layer | Choice |
|---|---|
| Backend services | Python, FastAPI, SQLAlchemy 2.x, Pydantic v2, asyncpg |
| Database | PostgreSQL 16 (Supabase-hosted), versioned SQL migrations |
| Metrics | Prometheus (kube-prometheus-stack Helm chart) |
| Logs | Loki (single-binary) + Fluent-Bit DaemonSet |
| CD | ArgoCD + Notifications controller |
| Scheduling | APScheduler (dev) / K8s CronJob (prod) |
| Auth | GitHub OAuth → session JWT (PyJWT, httpOnly cookie) |
| Frontend | React (Vite), dev at `localhost:5173` |
| Dashboards | Grafana, provisioned via YAML |
| AI interface | MCP server with deployment/metrics/logs tools |

## Data Flow Summary

```
GitHub push → CI (GitHub Actions) → workflow_run webhook → Ingest
    → Correlation Engine → Deployment record (status: building → built)

ArgoCD sync → notification webhook → Ingest
    → Correlation Engine → same Deployment record (status: syncing → deployed)

Detection Agent (60s loop) → finds deployed + observation window elapsed
    → PromQL queries → Health Score computation → verdict + alert
    → Alertmanager → Slack notification

User → React Shell → REST API / Grafana panels / Chat → MCP Server → Postgres
```
