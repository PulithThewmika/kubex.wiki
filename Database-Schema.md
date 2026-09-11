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

## Migration History

| Version | Description |
|---|---|
| V001 | Base schema: services, pipeline_events, deployments, health_assessments, alerts, safety_scores, service_dependencies, grafana_ro role |
| V002 | Upsert constraints (partial unique indexes for webhook idempotency) |
| V003 | DORA views (initial) |
| V005 | `prom_components` TEXT[] on services (per-component Prometheus labels) |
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
| V031 | `cluster_queries.kind` + `params` JSONB (instant vs range query support) |
| V032 | `clusters.prometheus_namespace` + `clusters.prometheus_service` |
| V033 | `cluster_queries.kind` column (promql vs logql) |

## Key Constraints

- **org_id NOT NULL** on services, deployments, alerts, pipeline_events (V014/V016)
- **No ON DELETE CASCADE** on org_id FKs for data tables — deleting an org requires explicit application decision
- **Partial unique indexes** for webhook idempotency (V002)
- **Per-org service uniqueness** (V018): `UNIQUE(org_id, name)`, `UNIQUE(org_id, repo)`, `UNIQUE(org_id, argocd_app)`
- **Cluster name uniqueness** per org: `UNIQUE(org_id, name)` on clusters
- **One active Slack workspace** per org (V030)
