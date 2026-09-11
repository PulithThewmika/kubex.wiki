# Flow Diagrams

## End-to-End: Code Push to Alert

<p align="center">
  <img alt="End-to-End: Code Push to Alert" src="https://github.com/user-attachments/assets/7af187f1-260b-4c05-92ed-ad8dd588790f" />
</p>

## Webhook Processing Flow

<p align="center">
  <img alt="Webhook Processing Flow" src="https://github.com/user-attachments/assets/7886c4ec-50db-4ead-8aa5-751cc1893c90" />
</p>

## Health Scoring Flow

<p align="center">
  <img alt="Health Scoring Flow" src="https://github.com/user-attachments/assets/cd25fb96-68c5-4d01-acb1-f331835f511b" />
</p>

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
