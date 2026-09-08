# DORA Metrics

KubeX computes all four DORA (DevOps Research and Assessment) metrics from deployment records.

## The Four Metrics

| Metric | What it Measures | KubeX Implementation |
|---|---|---|
| **Deployment Frequency** | How often code deploys to production | Count of deployments per time bucket |
| **Lead Time for Changes** | Time from commit to production deploy | `deployments.finished_at - deployments.commit_at` |
| **Change Failure Rate** | Percentage of deploys that degrade service | Deployments where health verdict = `degraded` or `failed` |
| **Mean Time to Recovery** | How quickly failures are resolved | `alerts.resolved_at - alerts.fired_at` |

## Architecture: SQL Functions, Not Python

**Critical design decision**: DORA logic lives entirely in SQL functions (V017), not Python.

```
┌─────────────────────────────────────────────────────────────────┐
│                    SQL Functions (V017)                          │
│                                                                  │
│  dora_deploy_frequency(p_org_id UUID)                           │
│  dora_lead_time(p_org_id UUID)                                  │
│  dora_change_failure_rate(p_org_id UUID)                        │
│  dora_mttr(p_org_id UUID)                                       │
│                                                                  │
│  p_org_id = real UUID → scoped to that org                      │
│  p_org_id = NULL      → platform-wide (operator view)           │
└─────────────────────┬───────────────────────────────────────────┘
                      │
        ┌─────────────┼─────────────┬─────────────────┐
        ▼             ▼             ▼                  ▼
  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐
  │ REST API │  │ MCP      │  │ Agent    │  │ Grafana          │
  │          │  │ Server   │  │          │  │ customer/:        │
  │ function │  │ function │  │ function │  │  dora_*('$org')  │
  │ call     │  │ call     │  │ call     │  │ operator/:        │
  │ w/ org_id│  │ w/ org_id│  │ w/ org_id│  │  dora_* views    │
  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘
```

### Why SQL, Not Python?
- **Single source of truth** — no duplicated logic across services
- **Grafana compatibility** — dashboard SQL panels call functions directly
- **Org parameterization** — one function handles both per-org and platform-wide
- **Performance** — runs at the database, no round-trip overhead

## SQL Function Signatures

```sql
-- Returns one row per deployment with timestamp and service name
SELECT * FROM dora_deploy_frequency(p_org_id := '<uuid>');

-- Returns deployments with commit_at and finished_at for lead time calculation
SELECT * FROM dora_lead_time(p_org_id := '<uuid>');

-- Returns deployments with is_failure boolean based on health verdict
SELECT * FROM dora_change_failure_rate(p_org_id := '<uuid>');

-- Returns alert pairs (fired_at, resolved_at) for MTTR computation
SELECT * FROM dora_mttr(p_org_id := '<uuid>');
```

## Dashboard Sets

### Operator Dashboards (`deploy/grafana/dashboards/operator/`)
- Platform-wide view (no org filter)
- Queries the NULL-org **views** (thin wrappers around the functions)
- Used by platform operators only

### Customer Dashboards (`deploy/grafana/dashboards/customer/`)
- Org-scoped by construction
- Every panel filters `org_id = '$org'`
- DORA panels call `dora_*('$org'::uuid)`
- `$org` is a hidden constant variable set server-side by the ingest panel proxy
- The browser **cannot** override it

## Change Failure Rate Detail

A deployment counts as a "failure" for CFR when its health assessment verdict is `degraded` or `failed`. The assessment must exist (status = `assessed`) — deployments that never completed scoring are excluded.

```sql
-- Simplified CFR query
SELECT 
    COUNT(*) FILTER (WHERE is_failure)::numeric / NULLIF(COUNT(*), 0)
FROM dora_change_failure_rate(:org_id)
WHERE started_at >= now() - interval '30 days'
```
