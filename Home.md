# KubeX Wiki

**KubeX** is a deployment-aware observability platform that correlates CI/CD events from GitHub Actions and ArgoCD with Kubernetes runtime health, autonomously scores every release, computes DORA metrics, and exposes everything through an MCP server for natural-language incident investigation.

![KubeX architecture](https://github.com/user-attachments/assets/8121a0e9-8b8a-406a-a67a-a3117cd6415c)

---

## Quick Navigation

| Section | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | System design, runtime zones, component interactions |
| [Correlation Engine](Correlation-Engine) | The novel core: how CI and CD events become one deployment record |
| [Health Score Formula](Health-Score-Formula) | Post-deploy scoring (doc 05 exact formula) |
| [Safety Score Formula](Safety-Score-Formula) | Pre-deploy risk prediction (rule-based) |
| [DORA Metrics](DORA-Metrics) | Deployment Frequency, Lead Time, CFR, MTTR |
| [Database Schema](Database-Schema) | All tables, relationships, and migration history |
| [Multi-Tenancy Model](Multi-Tenancy-Model) | org_id scoping, GitHub App onboarding, cluster agents |
| [Authentication & Security](Authentication-and-Security) | OAuth, JWT sessions, API keys, webhook HMAC |
| [Detection Agent](Detection-Agent) | The autonomous batch loop: scoring, alerting, reconciliation |
| [MCP Server & Tools](MCP-Server-and-Tools) | Natural-language incident investigation interface |
| [API Reference](API-Reference) | REST endpoints, webhook handlers, internal routes |
| [Developer Setup](Developer-Setup) | Local dev environment, Makefile targets, port map |
| [Deployment Architecture](Deployment-Architecture) | Kind cluster, docker-compose, Supabase, Grafana |
| [Flow Diagrams](Flow-Diagrams) | End-to-end event flows: webhook to alert to dashboard |
| [Grafana Dashboards](Grafana-Dashboards) | Operator vs customer dashboard sets, panel proxy |

---

## Key Design Principles

1. **PostgreSQL is the integration contract** — every producer writes to it, every consumer reads from it
2. **Correlation over collection** — the novel value is linking CI + CD + runtime into unified deployment records
3. **Exact formula adherence** — health/safety scores implement doc 05 specifications precisely (academic defense requirement)
4. **Multi-tenant by default** — every data row carries `org_id`, every read filters on it
5. **Fail closed on ambiguity** — cross-org resolution raises rather than guessing

## Repository

- **Main repo**: [PulithThewmika/kubex](https://github.com/PulithThewmika/kubex)
- **Sample app**: [PulithThewmika/deploylens-sample-app](https://github.com/PulithThewmika/deploylens-sample-app)
