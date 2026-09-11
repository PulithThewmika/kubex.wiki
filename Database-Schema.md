# Database Schema

PostgreSQL 16, hosted on Supabase. Versioned SQL migrations (`V001`–`V033`).

## Entity Relationship Diagram

<p align="center">
  <img width="1268" height="899" alt="Database diagram 1" src="https://github.com/user-attachments/assets/7cd54022-dba2-4921-ac19-94cb5390ac45" />
</p>
<p align="center">
  <img width="1268" height="916" alt="Database diagram 2" src="https://github.com/user-attachments/assets/20113f03-089c-402c-896c-d0bd8802aacf" />
</p>
<p align="center">
  <img width="1267" height="512" alt="Database diagram 3" src="https://github.com/user-attachments/assets/e6dfaf64-522e-4ae8-94ab-cdc1e9bba580" />
</p>

### Text Version

```
┌──────────────────────┐          ┌───────────────────────┐
│    organizations     │          │        users           │
├──────────────────────┤          ├───────────────────────┤
│ id          UUID PK  │◄────┐   │ id         UUID PK    │
│ github_org_id BIGINT │     │   │ github_id  BIGINT UQ  │
│ name        TEXT     │     │   │ login      TEXT        │
│ slug        TEXT UQ  │     │   │ email      TEXT        │
│ onboarding_completed │     │   │ avatar_url TEXT        │
│ created_at  TSTZ     │     │   │ created_at TSTZ       │
└──────────┬───────────┘     │   └──────────┬────────────┘
           │                 │              │
           │    ┌────────────┼──────────────┘
           │    │            │
           ▼    ▼            │
┌──────────────────────┐     │
│   org_memberships    │     │
├──────────────────────┤     │
│ user_id  UUID FK,PK  │     │
│ org_id   UUID FK,PK  │     │
│ role     TEXT         │     │
│ joined_at TSTZ       │     │
└──────────────────────┘     │
                             │
┌──────────────────────┐     │    ┌───────────────────────┐
│      api_keys        │     │    │    installations      │
├──────────────────────┤     │    ├───────────────────────┤
│ id         UUID PK   │     │    │ id          UUID PK   │
│ org_id     UUID FK ──┼─────┤    │ org_id      UUID FK ──┼──►
│ name       TEXT      │     │    │ github_installation_id│
│ token_hash TEXT      │     │    │ account_login TEXT    │
│ last_used  TSTZ      │     │    │ repos       TEXT[]    │
│ created_at TSTZ      │     │    │ status      TEXT      │
└──────────────────────┘     │    │ created_at  TSTZ      │
                             │    └───────────────────────┘
                             │
┌──────────────────────┐     │    ┌───────────────────────┐
│      clusters        │     │    │   slack_workspaces    │
├──────────────────────┤     │    ├───────────────────────┤
│ id         UUID PK   │     │    │ id          UUID PK   │
│ org_id     UUID FK ──┼─────┤    │ org_id      UUID FK ──┼──►
│ name       TEXT      │     │    │ slack_team_id TEXT    │
│ token_hash TEXT      │     │    │ slack_team_name TEXT  │
│ token_hash_old TEXT  │     │    │ bot_token_encrypted   │
│ token_old_expires_at │     │    │   BYTEA              │
│ agent_version TEXT   │     │    │ bot_user_id TEXT      │
│ argocd_version TEXT  │     │    │ connected_by UUID FK  │
│ argocd_status TEXT   │     │    │ installed_at TSTZ     │
│ prometheus_status    │     │    │ uninstalled_at TSTZ   │
│ prometheus_base_url  │     │    └───────────────────────┘
│ last_heartbeat TSTZ  │     │              │
│ status TEXT          │     │              ▼
│ created_at TSTZ      │     │    ┌───────────────────────┐
│ UQ(org_id, name)     │     │    │notification_channels  │
└──────────┬───────────┘     │    ├───────────────────────┤
           │                 │    │ id          UUID PK   │
           │                 │    │ org_id      UUID FK ──┼──►
           │                 │    │ workspace_id UUID FK  │
           │                 │    │ slack_channel_id TEXT  │
           │                 │    │ slack_channel_name     │
           │                 │    │ service_id  INT FK    │
           │                 │    │ event_types JSONB     │
           │                 │    │ enabled     BOOLEAN   │
           │                 │    └───────────────────────┘
           │                 │
           ▼                 │
┌──────────────────────┐     │
│      services        │     │
├──────────────────────┤     │
│ id         SERIAL PK │     │
│ org_id     UUID FK ──┼─────┤
│ cluster_id UUID FK ──┼─────┘ (→ clusters)
│ name       TEXT      │
│ repo       TEXT      │
│ argocd_app TEXT      │
│ namespace  TEXT      │
│ prom_components JSONB│
│ health_check_url TEXT│
│ health_check_interval│
│ created_at TSTZ      │
│ UQ(org_id, name)     │
└──────────┬───────────┘
           │
           │ service_id FK
    ┌──────┼──────────────────────────────┐
    │      │                              │
    ▼      ▼                              ▼
┌──────────────────────┐     ┌───────────────────────────┐
│    deployments       │     │         alerts            │
├──────────────────────┤     ├───────────────────────────┤
│ id         SERIAL PK │     │ id           SERIAL PK    │
│ service_id INT FK    │     │ deployment_id INT FK      │
│ org_id     UUID FK   │     │ service_id   INT FK      │
│ commit_sha TEXT      │     │ org_id       UUID FK     │
│ branch     TEXT      │     │ severity     TEXT        │
│ author     TEXT      │     │ title        TEXT        │
│ commit_at  TSTZ      │     │ description  TEXT        │
│ status     TEXT      │     │ fired_at     TSTZ        │
│ build_status TEXT    │     │ resolved_at  TSTZ        │
│ build_duration_s REAL│     │ alertmanager_id TEXT     │
│ sync_status TEXT     │     └───────────────────────────┘
│ workflow_run_id BIGINT│
│ argocd_revision TEXT │
│ image_tag   TEXT     │          ┌───────────────────────┐
│ started_at  TSTZ     │          │  health_assessments   │
│ finished_at TSTZ     │          ├───────────────────────┤
│ created_at  TSTZ     │◄─────────│ deployment_id INT FK  │
└──────────────────────┘          │ score       INT (0-100│
                                  │              nullable)│
┌──────────────────────┐          │ verdict     TEXT      │
│   pipeline_events    │          │ error_rate_base REAL  │
├──────────────────────┤          │ error_rate_post REAL  │
│ id         SERIAL PK │          │ latency_p99_base REAL │
│ org_id     UUID FK   │          │ latency_p99_post REAL │
│ source     TEXT      │          │ restarts_base   REAL  │
│ event_type TEXT      │          │ restarts_post   REAL  │
│ payload    JSONB     │          │ details         JSONB │
│ received_at TSTZ     │          │ assessed_at     TSTZ  │
└──────────────────────┘          └───────────────────────┘

┌──────────────────────┐          ┌───────────────────────┐
│    safety_scores     │          │ service_dependencies  │
├──────────────────────┤          ├───────────────────────┤
│ deployment_id INT FK │          │ source_id   INT FK    │
│ score       INT      │          │ target_id   INT FK    │
│ risk_factors JSONB   │          │ dep_type    TEXT      │
│ computed_at TSTZ     │          │ UQ(src, tgt, type)    │
└──────────────────────┘          └───────────────────────┘

┌──────────────────────┐
│   cluster_queries    │
├──────────────────────┤
│ id         UUID PK   │
│ cluster_id UUID FK   │
│ promql     TEXT      │
│ kind       TEXT      │
│ status     TEXT      │
│ result     JSONB     │
│ range_start TSTZ     │
│ range_end   TSTZ     │
│ range_step  TEXT     │
│ requested_at TSTZ    │
│ completed_at TSTZ    │
└──────────────────────┘
```

## Migration History

| Version | Description |
|---|---|
| V001 | Base schema: services, pipeline_events, deployments, health_assessments, alerts, safety_scores, service_dependencies, grafana_ro role |
| V002 | Upsert constraints (partial unique indexes for webhook idempotency) |
| V003 | DORA views (initial) |
| V005 | `prom_components` JSONB on services (per-component Prometheus labels) |
| V006 | Seed sample app service row |
| V007 | DORA views include `assessed` status |
| V008 | DORA views row-level detail |
| V009 | `assessed` added to deployments status CHECK |
| V010 | `service_dependencies` + `prom_components` columns |
| V011 | Sample app repo migration (URL update) |
| V012 | Auth tables: organizations, users, org_memberships, api_keys |
| V013 | Rename kubex grants (EPIC-025) |
| V014 | Multi-tenancy: `org_id` on services, deployments, alerts, pipeline_events |
| V015 | Fix DORA CFR view regression |
| V016 | Drop `org_id` DEFAULT stopgap (every insert must resolve explicitly) |
| V017 | DORA SQL functions (org-parameterized, replace views as authoritative) |
| V018 | Scope service uniqueness per-org |
| V019 | GitHub App installations table |
| V020 | GitHub App pipeline_events support |
| V021 | Deployment (commit_sha, service_id) unique constraint |
| V022 | Clusters table (remote agent connectivity) |
| V023 | `services.cluster_id` FK to clusters |
| V024 | `cluster_queries` table (PromQL relay) |
| V025 | `services.health_check_url` + `health_check_interval_s` |
| V026 | `health_assessments`: score nullable, verdict allows `unknown` |
| V027 | Health check interval CHECK constraint |
| V028 | `organizations.onboarding_completed` flag |
| V029 | Slack notifications: `slack_workspaces` + `notification_channels` |
| V030 | One active Slack workspace per org constraint |
| V031 | `cluster_queries` range fields (range_start, range_end, range_step) |
| V032 | `clusters.prometheus_base_url` |
| V033 | `cluster_queries.kind` column (promql vs logql) |

## Key Constraints

- **org_id NOT NULL** on services, deployments, alerts, pipeline_events (V014/V016)
- **No ON DELETE CASCADE** on org_id FKs for data tables — deleting an org requires explicit application decision
- **Partial unique indexes** for webhook idempotency (V002)
- **Per-org service uniqueness** (V018): `UNIQUE(org_id, name)`, `UNIQUE(org_id, repo)`, `UNIQUE(org_id, argocd_app)`
- **Cluster name uniqueness** per org: `UNIQUE(org_id, name)` on clusters
- **One active Slack workspace** per org (V030)
