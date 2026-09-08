# Detection Agent

The detection agent is an autonomous batch processor that scores deployments, fires alerts, discovers blast radius, and runs health checks. It has **no HTTP API** — it's a pure loop.

**Source**: `services/agent/agent/`

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Detection Agent                               │
│                                                                  │
│  APScheduler (AsyncIOScheduler)                                  │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Main Loop (every 60s)                                   │    │
│  │                                                          │    │
│  │  1. Find unassessed deployments                          │    │
│  │     (status=deployed, observation window elapsed,        │    │
│  │      no health_assessments row)                          │    │
│  │                                                          │    │
│  │  2. For each deployment:                                 │    │
│  │     a. Query Prometheus (or health check)                │    │
│  │     b. Compute health score                              │    │
│  │     c. Insert health_assessments row                     │    │
│  │     d. Update deployment status → assessed               │    │
│  │     e. If degraded/failed → fire alert                   │    │
│  │     f. Notify via Slack (agent → ingest → Slack)         │    │
│  │                                                          │    │
│  │  3. Reconcile active alerts                              │    │
│  │     (resolve alerts whose service recovered)             │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐  │
│  │ Blast Radius    │  │ Health Checks   │  │ Cluster Relay  │  │
│  │ Discovery       │  │ (HTTP pings)    │  │ (PromQL poll)  │  │
│  │ (K8s API,       │  │ (configurable   │  │ (remote        │  │
│  │  every 5min)    │  │  interval)      │  │  clusters)     │  │
│  └─────────────────┘  └─────────────────┘  └────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
         │                    │                      │
         ▼                    ▼                      ▼
    ┌──────────┐      ┌──────────┐          ┌──────────────┐
    │ K8s API  │      │ Service  │          │ Ingest       │
    │ (RBAC)   │      │ endpoints│          │ /internal/   │
    └──────────┘      └──────────┘          │  notify      │
                                            └──────────────┘
```

## Components

### Health Scoring (`health_score.py`)
- See [Health Score Formula](Health-Score-Formula) for the exact computation
- Queries Prometheus via PromQL for error rate, latency P99, restarts
- Falls back to HTTP health checks for services without Prometheus (adaptive scoring)
- Stores results in `health_assessments` table

### Alerting (`alerting.py`)
- Fires alerts to Alertmanager when health verdict is `degraded` or `failed`
- Severity: `degraded` → `warning`, `failed` → `critical`
- Alert payload includes service name, deployment commit, score, verdict

### Alert Reconciliation (`reconciliation.py`)
- Finds active (unresolved) alerts in the database
- Checks if the service's latest deployment is now healthy
- Sets `alerts.resolved_at` for recovered services

### Blast Radius Discovery (`blast_radius.py`)
- Queries Kubernetes API for service dependencies
- Discovers which services call which (via Service/Endpoint objects)
- Runs every `BLAST_RADIUS_INTERVAL_SECONDS` (default 300s)
- Stores in `service_dependencies` table
- Requires: `K8S_API_SERVER`, `K8S_TOKEN`, `K8S_CA_CERT_B64`

### Health Checks (`health_check.py`)
- HTTP ping to `services.health_check_url` at configurable intervals
- For services without Prometheus metrics
- Results feed into adaptive health scoring (E23-T2)
- Unreachable threshold: 3 consecutive failures → treated as down

### Cluster Relay (`cluster_relay.py`)
- Polls `cluster_queries` table for pending PromQL requests
- Executes against the cluster's local Prometheus
- Posts results back to ingest
- Enables health scoring for remote clusters (EPIC-022)

### Notifications (`notify.py`)
- POSTs to ingest's `/internal/notify` endpoint
- Payload: `{org_id, event_type, text, service_id}`
- Bearer `MCP_INTERNAL_TOKEN`
- Best-effort — failure never blocks alert firing in Postgres

## Configuration

| Env Var | Default | Purpose |
|---|---|---|
| `AGENT_INTERVAL_SECONDS` | 60 | Main loop interval |
| `OBSERVATION_WINDOW` | 15m | Post-deploy observation period |
| `BASELINE_WINDOW` | 30m | Pre-deploy baseline period |
| `PROM_URL` | — | Prometheus API endpoint |
| `ALERTMANAGER_URL` | — | Alertmanager API endpoint |
| `BLAST_RADIUS_INTERVAL_SECONDS` | 300 | Blast radius discovery interval |
| `K8S_API_SERVER` | — | Kubernetes API for blast radius |
| `K8S_TOKEN` | — | Read-only service account token |
| `K8S_CA_CERT_B64` | — | Base64-encoded CA certificate |

## Platform-Wide, Not Per-Org

The agent's main loop is **deliberately platform-wide** — it finds all unassessed deployments across all orgs in one query. Health scoring is a pure function of one deployment's own metrics, so org boundaries don't change how a row gets scored. Splitting into per-org queries would add N round-trips for zero isolation benefit.
