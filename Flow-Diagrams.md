# Flow Diagrams

## End-to-End: Code Push to Alert

<p align="center">
  <img alt="End-to-End: Code Push to Alert" src="https://github.com/user-attachments/assets/7af187f1-260b-4c05-92ed-ad8dd588790f" />
</p>

## Webhook Processing Flow

```
  Incoming HTTP request
         │
         ▼
  ┌──────────────────┐
  │ Authentication    │
  │ HMAC / Bearer     │
  │ verification      │
  └────────┬─────────┘
           │ 401 on failure
           ▼
  ┌──────────────────┐
  │ Store raw event   │
  │ in pipeline_events│
  │ (with org_id)     │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ resolve_org_id()  │
  │ repo → existing   │
  │ service's org, or │
  │ default org       │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ resolve_service() │
  │ repo/argocd_app → │
  │ existing service   │
  │ or auto-register  │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ Correlation       │
  │ commit_sha match  │
  │ → image_tag match │
  │ → orphan create   │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ Upsert deployment │
  │ ON CONFLICT       │
  │ DO UPDATE         │
  │ (idempotent)      │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ Safety score      │
  │ (if workflow_run  │
  │  "requested")     │
  └──────────────────┘
```

## Health Scoring Flow

```
  Agent main loop (60s)
         │
         ▼
  ┌──────────────────────────────────────────┐
  │ SELECT deployments                        │
  │ WHERE status = 'deployed'                 │
  │   AND finished_at + obs_window <= now()   │
  │   AND NOT EXISTS (health_assessments)     │
  └────────┬─────────────────────────────────┘
           │
           ▼ for each deployment
  ┌──────────────────┐       ┌──────────────────┐
  │ Has Prometheus?  │──no──▶│ Has health check?│
  └────────┬─────────┘       └────────┬─────────┘
           │ yes                      │ yes    │ no
           ▼                          ▼        ▼
  ┌──────────────────┐  ┌──────────────┐  ┌─────────────┐
  │ PromQL queries:  │  │ HTTP pings   │  │ score=NULL  │
  │ error_rate       │  │ response_time│  │ verdict=    │
  │ latency_p99      │  │ error_rate   │  │  unknown    │
  │ restarts         │  │              │  └──────┬──────┘
  │ request_volume   │  │ Weights:     │         │
  │                  │  │ resp_time=60 │         │
  │ Weights:         │  │ err_rate=40  │         │
  │ err_rate=45      │  └──────┬───────┘         │
  │ lat_p99=30       │         │                  │
  │ restarts=25      │         │                  │
  └────────┬─────────┘         │                  │
           │                   │                  │
           └───────┬───────────┘                  │
                   ▼                              │
  ┌──────────────────────────────┐                │
  │ score = 100 - Σ(w × penalty) │                │
  │ verdict = healthy/degraded/   │                │
  │           failed              │                │
  └────────┬─────────────────────┘                │
           │                                      │
           ├──────────────────────────────────────┘
           ▼
  ┌──────────────────┐
  │ INSERT INTO       │
  │ health_assessments│
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ UPDATE deployment │
  │ status = assessed │
  └────────┬─────────┘
           │
           ▼ if degraded or failed
  ┌──────────────────┐     ┌──────────────────┐
  │ Fire alert to    │────▶│ Notify via Slack  │
  │ Alertmanager     │     │ (agent → ingest   │
  └──────────────────┘     │  → Slack API)     │
                           └──────────────────┘
```

## PromQL Relay Flow (Remote Clusters)

```
  Grafana / MCP Server / Health Scorer
         │
         │  PromQL query
         ▼
  ┌──────────────────┐
  │ Ingest /api/prom │
  │ resolve org's    │
  │ cluster          │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │ INSERT INTO       │
  │ cluster_queries   │
  │ status='pending'  │
  └────────┬─────────┘
           │
           │ blocked wait (up to PROM_RELAY_TIMEOUT_SECONDS)
           │
  ┌────────┴──────────────────────────────┐
  │                                        │
  │  Remote Cluster Agent                  │
  │  (polling every QUERY_POLL_INTERVAL_S) │
  │                                        │
  │  GET /api/clusters/:id/queries         │
  │  → receives pending query              │
  │                                        │
  │  executes PromQL against local Prom    │
  │                                        │
  │  POST /api/clusters/:id/results        │
  │  → writes result JSONB                 │
  │  → status='completed'                  │
  └────────┬──────────────────────────────┘
           │
           ▼
  ┌──────────────────┐
  │ Ingest unblocks  │
  │ returns Prometheus│
  │ response envelope │
  └──────────────────┘
```

## GitHub OAuth + Session Flow

```
  Browser              Ingest              GitHub API
    │                    │                     │
    │ GET /auth/github   │                     │
    │───────────────────▶│                     │
    │                    │ state JWT =         │
    │                    │ sign({nonce, redir}) │
    │                    │ set oauth_nonce      │
    │                    │ cookie = nonce       │
    │ 302 to GitHub      │                     │
    │◀───────────────────│                     │
    │                    │                     │
    │ User approves      │                     │
    │────────────────────┼────────────────────▶│
    │                    │                     │
    │ 302 to callback    │                     │
    │ ?code&state        │                     │
    │───────────────────▶│                     │
    │                    │ verify state JWT     │
    │                    │ verify cookie nonce  │
    │                    │ = state nonce        │
    │                    │                     │
    │                    │ POST /access_token   │
    │                    │────────────────────▶│
    │                    │◀────────────────────│
    │                    │                     │
    │                    │ GET /user            │
    │                    │────────────────────▶│
    │                    │◀────────────────────│
    │                    │                     │
    │                    │ GET /user/orgs       │
    │                    │────────────────────▶│
    │                    │◀────────────────────│
    │                    │                     │
    │                    │ upsert user/org/     │
    │                    │ membership           │
    │                    │                     │
    │ set session cookie │                     │
    │ (httpOnly JWT)     │                     │
    │ 302 to SHELL_URL   │                     │
    │◀───────────────────│                     │
```
