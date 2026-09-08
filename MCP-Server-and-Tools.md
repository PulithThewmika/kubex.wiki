# MCP Server & Tools

The MCP server exposes KubeX's data through the Model Context Protocol for natural-language incident investigation.

**Source**: `services/mcp-server/src/`
**Runtime**: TypeScript, stdio + Streamable HTTP transport

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     MCP Clients                                   │
│                                                                   │
│  Claude Desktop ──┐                                               │
│  claude.ai ───────┼──── External MCP Connector ──▶ Ingest /mcp   │
│  ChatGPT ─────────┘    (API key auth)              (passthrough)  │
│                                    │                              │
│                     swaps API key for                             │
│                     MCP_INTERNAL_TOKEN + X-Org-Id                │
│                                    │                              │
│  Ingest Chat ──────────────────────┼──────────────────────────┐  │
│  (internal, already has token)     │                          │  │
│                                    ▼                          │  │
│                         ┌──────────────────┐                  │  │
│                         │   MCP Server     │                  │  │
│                         │   :3001/mcp      │                  │  │
│                         │                  │                  │  │
│                         │  Auth: Bearer    │                  │  │
│                         │  MCP_INTERNAL_   │                  │  │
│                         │  TOKEN           │                  │  │
│                         │  + X-Org-Id      │                  │  │
│                         └────────┬─────────┘                  │  │
│                                  │                            │  │
│         ┌────────────────────────┼────────────────┐           │  │
│         ▼                        ▼                ▼           │  │
│  ┌──────────────┐     ┌──────────────┐  ┌──────────────┐     │  │
│  │  Postgres    │     │  Prometheus  │  │    Loki      │     │  │
│  │  (Supabase)  │     │  (via relay) │  │  (direct or  │     │  │
│  └──────────────┘     └──────────────┘  │   via relay) │     │  │
│                                          └──────────────┘     │  │
└──────────────────────────────────────────────────────────────────┘
```

## Available Tools

| Tool | Description | Source |
|---|---|---|
| `list_deployments` | List recent deployments for a service or all services | `tools/list_deployments.ts` |
| `get_deployment` | Get detailed info about a specific deployment | `tools/get_deployment.ts` |
| `get_deploy_health` | Get health assessment for a deployment | `tools/get_deploy_health.ts` |
| `get_safety_score` | Get pre-deploy safety score | `tools/get_safety_score.ts` |
| `get_active_alerts` | List currently active (unresolved) alerts | `tools/get_active_alerts.ts` |
| `get_dora_metrics` | Compute DORA metrics for a time period | `tools/get_dora_metrics.ts` |
| `get_blast_radius` | Get service dependency graph (blast radius) | `tools/get_blast_radius.ts` |
| `compare_deploys` | Compare health metrics between two deployments | `tools/compare_deploys.ts` |
| `query_metrics` | Run arbitrary PromQL against the cluster's Prometheus | `tools/query_metrics.ts` |
| `query_logs` | Query Loki for application logs | `tools/query_logs.ts` |
| `generate_incident_report` | Generate a structured incident report | `tools/generate_incident_report.ts` |

## Org Scoping

Every tool query is scoped to the caller's org via `X-Org-Id`:

```typescript
// tools/org-filter.ts — applied to every SQL query
const orgFilter = `AND org_id = $orgId`;
```

The `X-Org-Id` header is trusted because the `MCP_INTERNAL_TOKEN` bearer auth gates access — only ingest (which has already authenticated the user or API key) can set it.

## External MCP Connector

The `/mcp` route on ingest acts as a transparent Streamable HTTP passthrough:

```
External Client ──API key──▶ Ingest /mcp
                              │
                              ├── verify_api_key() → org_id
                              ├── swap API key for MCP_INTERNAL_TOKEN
                              ├── inject X-Org-Id header
                              │
                              └──▶ MCP Server :3001/mcp
```

This lets Claude Desktop, claude.ai custom connectors, or ChatGPT connectors reach the MCP server directly — like a remote GitHub MCP server. No Caddy change needed; it's just another route on ingest.

## Clients

The MCP server has three backend clients:

### Postgres Client (`clients/postgres.ts`)
- Connects to Supabase via session pooler
- Used by: all deployment/alert/DORA queries

### Prometheus Client (`clients/prometheus.ts`)
- For direct Prometheus queries (local clusters)

### Ingest Relay Client (`clients/ingest-relay.ts`)
- Routes PromQL through ingest's `/api/prom` relay
- For remote clusters where Prometheus isn't directly reachable
- Relay picks the org's newest-heartbeated connected cluster

### Loki Client (`clients/loki.ts`)
- For log queries via LogQL
