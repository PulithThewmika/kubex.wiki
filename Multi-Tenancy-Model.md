# Multi-Tenancy Model

KubeX is a multi-tenant SaaS platform (EPIC-019/020/021). Every data row carries `org_id`; every read filters on it.

## Tenant Isolation Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        Tenant Boundary                               │
│                                                                      │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────────┐     │
│  │   GitHub     │    │   GitHub     │    │   Slack             │     │
│  │   OAuth      │    │   App        │    │   OAuth             │     │
│  │   Login      │    │   Install    │    │   Connect           │     │
│  └──────┬──────┘    └──────┬───────┘    └──────────┬──────────┘     │
│         │                  │                        │               │
│         ▼                  ▼                        ▼               │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    Organization (org_id)                     │    │
│  │                                                              │    │
│  │  users ←── org_memberships ──→ org                          │    │
│  │                                  │                           │    │
│  │           ┌──────────────────────┼──────────────────┐       │    │
│  │           │                      │                  │       │    │
│  │           ▼                      ▼                  ▼       │    │
│  │    ┌──────────┐          ┌──────────┐       ┌──────────┐   │    │
│  │    │ services │          │ clusters │       │ api_keys │   │    │
│  │    │(org_id)  │          │(org_id)  │       │(org_id)  │   │    │
│  │    └────┬─────┘          └──────────┘       └──────────┘   │    │
│  │         │                                                   │    │
│  │    ┌────┼────────────────┐                                  │    │
│  │    │    │                │                                  │    │
│  │    ▼    ▼                ▼                                  │    │
│  │ deployments  alerts  pipeline_events                        │    │
│  │ (org_id)     (org_id) (org_id)                             │    │
│  └─────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────┘
```

## org_id Rules (Decision 9)

1. **Every data row carries `org_id`** — services, deployments, alerts, pipeline_events
2. **Every read filters on it** — REST API, MCP server, DORA functions, Grafana panels
3. **No column DEFAULT** (V016) — every insert path must resolve `org_id` explicitly
4. **No ON DELETE CASCADE** on org_id FKs — deleting an org is an explicit decision, not a silent history wipe
5. **A new query without an org filter is a cross-tenant data leak**, not a style nit

## Tenant Onboarding Flow

```
   User visits KubeX
        │
        ▼
   GitHub OAuth Login ──→ User row created
        │
        ▼
   Organization created (or joined)
        │
        ▼
   Onboarding Wizard
        │
   ┌────┼──────────────────────────────┐
   │    │                              │
   ▼    ▼                              ▼
Install   Connect Slack           Register Cluster
GitHub    Workspace                   │
App       │                           ▼
   │      ▼                    Download agent
   │   Select channels         install manifest
   │   for notifications           │
   ▼                               ▼
Repos auto-                    Agent heartbeats,
discovered,                    PromQL relay
webhooks                       established
provisioned
```

## GitHub App Onboarding (EPIC-021)

The GitHub App is the tenant onboarding path for CI integration:

1. **Installation** binds a GitHub org to a KubeX org (`installations` table)
2. `github_installation_id` is the join key
3. Repos field is `TEXT[]` (flat list, not a child table)
4. Status: `active`, `suspended`, `removed`

Events handled by `webhooks_github_app.py`:
- `installation` — create/update installation record
- `installation_repositories` — update repos list
- `workflow_run` — CI build events (routed by installation → org_id)
- `deployment_status` — for non-ArgoCD deploys

## Cluster Agent Connectivity (EPIC-022)

Remote clusters authenticate with their own bearer token:

```
┌──────────────────┐         ┌──────────────────────┐
│  Remote Cluster  │         │  Ingest Service      │
│                  │         │                      │
│  KubeX Agent ────┼──HTTP──▶│  /api/clusters/:id/  │
│  (polls queries, │         │    heartbeat         │
│   sends results) │         │    queries (GET)     │
│                  │         │    results (POST)    │
└──────────────────┘         └──────────────────────┘
```

- Token stored as bcrypt hash in `clusters.token_hash`
- **Token rotation grace period**: old token valid for 10 minutes after rotation (`token_hash_old`, `token_old_expires_at`)
- **PromQL relay**: platform queues PromQL in `cluster_queries`; agent polls, executes against local Prometheus, POSTs results back
- **Heartbeat**: agent sends periodic heartbeats; disconnect sweep marks stale clusters as `disconnected`

## Access Control Layers

| Layer | Mechanism | Scopes to Org |
|---|---|---|
| REST API | `get_current_user` → `UserContext(user_id, org_id)` | `WHERE org_id = :org_id` |
| MCP Server | `X-Org-Id` header (trusted via `MCP_INTERNAL_TOKEN`) | Same filter |
| Grafana (customer) | `$org` hidden constant var, set server-side by panel proxy | `WHERE org_id = '$org'` |
| DORA functions | `p_org_id` parameter | `WHERE org_id = p_org_id` |
| Cluster Agent | bearer token → cluster lookup → `cluster.org_id` | Implicit via cluster |

## Slack Integration (EPIC-023)

Each org connects its **own** Slack workspace via OAuth:

```
Organization ──1:1──▶ slack_workspaces (one active workspace per org, V030)
                          │
                          ├──1:N──▶ notification_channels
                          │            (channel + service scope + event types)
                          │
                    bot_token_encrypted (BYTEA, Fernet)
```

The detection agent has no Slack integration itself — it POSTs `{org_id, event_type, text, service_id}` to ingest's `/internal/notify` endpoint, and ingest resolves the org's connected workspace + matching channels.
