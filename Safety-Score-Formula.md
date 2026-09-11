# Safety Score Formula

The **pre-deploy safety score** is a rule-based risk prediction computed when a GitHub Actions `workflow_run` "requested" event arrives. It answers: _"How risky is this deployment?"_

**Source**: `services/ingest/app/safety_score.py`
**Specification**: Document 05

> **Don't confuse with the health score.** Safety score is **pre**-deploy (risk prediction); health score is **post**-deploy (impact measurement).

## Weighted Risk Factors (max 100)

| Factor | Points | Condition |
|---|---|---|
| High Change Failure Rate | **+25** | Service's 30-day CFR > 15% |
| Large Changeset | **+20** | `files_changed > 30` (from GitHub commit API) |
| Friday/Weekend Deploy | **+15** | Server local time: Friday, Saturday, or Sunday |
| Off-Hours Deploy | **+10** | Outside 08:00–18:00 server local time |
| Cluster Under Load | **+15** | Cluster CPU > 75% **or** memory > 80% |
| Last Deploy Unhealthy | **+15** | Last deployment of this service was `degraded` or `failed` |

**Maximum possible score**: 100 (all factors present)

## Flow Diagram

<p align="center">
  <img alt="Flow Diagram" src="https://github.com/user-attachments/assets/f4aefc1a-0a07-4ece-a97e-a3db3a7498d1" />
</p>

## Data Sources

| Factor | Source | Fallback |
|---|---|---|
| CFR 30d | `dora_change_failure_rate(:org_id)` SQL function | 0 pts if no data |
| files_changed | GitHub API (`GITHUB_API_TOKEN` PAT) or GitHub App installation token | 0 pts if no token configured |
| Day/time | Server local time | Always available |
| Cluster CPU/mem | PromQL via `fetch_cluster_utilization()` | 0 pts if Prometheus unreachable |
| Last verdict | `health_assessments` SQL query | 0 pts if no previous deployment |

## Storage

```sql
safety_scores (
    deployment_id   → deployments(id),
    score           INTEGER (0-100),
    risk_factors    JSONB,
    computed_at     TIMESTAMPTZ
)
```

The `risk_factors` JSONB records which factors matched and their individual point values, enabling the UI to display a breakdown.
