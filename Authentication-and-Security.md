# Authentication & Security

## Authentication Layers

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Authentication Matrix                            │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────────┐   │
│  │  Human Users     │  │  Webhooks       │  │  Service-to-Service  │   │
│  │                  │  │                  │  │                      │   │
│  │  GitHub OAuth    │  │  GitHub: HMAC    │  │  Ingest→MCP:         │   │
│  │  → session JWT   │  │   (X-Hub-Sig)   │  │   MCP_INTERNAL_TOKEN │   │
│  │  (httpOnly       │  │                  │  │   + X-Org-Id         │   │
│  │   cookie)        │  │  ArgoCD: bearer  │  │                      │   │
│  │                  │  │   ARGOCD_WEBHOOK │  │  Agent→Ingest:       │   │
│  │  Org API Keys    │  │   _TOKEN         │  │   MCP_INTERNAL_TOKEN │   │
│  │  (bcrypt-hashed) │  │                  │  │   (notify endpoint)  │   │
│  │                  │  │  Alertmanager:   │  │                      │   │
│  │  External MCP    │  │   ALERTMANAGER_  │  │  Cluster Agent:      │   │
│  │  (API key →      │  │   WEBHOOK_TOKEN  │  │   per-cluster bcrypt │   │
│  │   internal token) │  │                  │  │   bearer token       │   │
│  └─────────────────┘  └─────────────────┘  └──────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

## GitHub OAuth Flow

**Source**: `services/ingest/app/routers/auth.py`

```
  Browser                    Ingest                     GitHub
    │                          │                           │
    │  GET /auth/github        │                           │
    │─────────────────────────▶│                           │
    │                          │  Generate state JWT       │
    │                          │  (nonce + redirect)       │
    │                          │  Set oauth_nonce cookie   │
    │  302 → GitHub authorize  │  (SameSite=Lax)          │
    │◀─────────────────────────│                           │
    │                          │                           │
    │  User authorizes         │                           │
    │──────────────────────────┼──────────────────────────▶│
    │                          │                           │
    │  302 → /auth/callback    │                           │
    │  ?code=...&state=...     │                           │
    │─────────────────────────▶│                           │
    │                          │  Verify state JWT         │
    │                          │  Compare nonce with       │
    │                          │   oauth_nonce cookie      │
    │                          │   (stops login CSRF)      │
    │                          │                           │
    │                          │  Exchange code for token  │
    │                          │──────────────────────────▶│
    │                          │◀──────────────────────────│
    │                          │                           │
    │                          │  Fetch profile + orgs     │
    │                          │──────────────────────────▶│
    │                          │◀──────────────────────────│
    │                          │                           │
    │                          │  Upsert user/org/         │
    │                          │   membership in DB        │
    │                          │                           │
    │  Set session JWT cookie  │                           │
    │  (httpOnly, SameSite=Lax)│                           │
    │◀─────────────────────────│                           │
    │                          │                           │
    │  302 → SHELL_URL         │                           │
    │◀─────────────────────────│                           │
```

### Login CSRF Protection

The OAuth `state` is a short-lived signed JWT containing a nonce. The **same nonce** is also set in a `SameSite=Lax` cookie. On callback:
1. Verify state JWT signature and expiry
2. Compare state JWT's nonce with the cookie's nonce
3. Both must match — this binds the flow to the browser that started it

Without the cookie binding, an attacker could complete their own login, capture the state+code pair, and trick a victim into visiting the callback — logging the victim into the attacker's account.

## Session JWT

- Signed with `JWT_SECRET` (PyJWT)
- Stored in httpOnly `session` cookie
- Contains: `user_id`, `org_id`, `exp`
- Validated by `auth_middleware.get_current_user` → `UserContext(user_id, org_id)`

## Org API Keys

- Created at `/settings` (shown in full exactly once)
- Stored as **bcrypt hashes** only (`api_keys.token_hash`)
- Verification walks all hashes (bcrypt isn't indexable)
- Used by: external MCP connector, REST API programmatic access

## Webhook Authentication

| Source | Method | Header | Env Var |
|---|---|---|---|
| GitHub (legacy) | HMAC-SHA256 | `X-Hub-Signature-256` | `GITHUB_WEBHOOK_SECRET` |
| GitHub App | HMAC-SHA256 | `X-Hub-Signature-256` | `GITHUB_APP_WEBHOOK_SECRET` |
| ArgoCD | Bearer token | `Authorization: Bearer ...` | `ARGOCD_WEBHOOK_TOKEN` |
| Alertmanager | Bearer token | `Authorization: Bearer ...` | `ALERTMANAGER_WEBHOOK_TOKEN` |

All return **401** on mismatch.

## Internal Service Communication

```
  Agent ──MCP_INTERNAL_TOKEN──▶ Ingest /internal/notify
                                (Slack delivery)

  Ingest ──MCP_INTERNAL_TOKEN──▶ MCP Server
           + X-Org-Id header     (NL investigation)

  External ──org API key──▶ Ingest /mcp (connector)
  MCP client               ──swaps for──▶ MCP_INTERNAL_TOKEN + X-Org-Id
                                           ──forwards to──▶ MCP Server
```

The `MCP_INTERNAL_TOKEN` is what makes `X-Org-Id` trustworthy — without it, any container on the compose network could forge an org id.

## Cluster Agent Authentication

- Each cluster gets its own bearer token (bcrypt-hashed in `clusters.token_hash`)
- **Token rotation grace period**: 10 minutes where both old and new tokens verify
- `token_hash_old` + `token_old_expires_at` back this grace period

## Secrets Management

| Secret | Location | Notes |
|---|---|---|
| All credentials | `.env` (gitignored) | `.env.example` is the committed template |
| GitHub App private key | `secrets/*.pem` (gitignored) | Path in `GITHUB_APP_PRIVATE_KEY_PATH` |
| Slack bot tokens | `slack_workspaces.bot_token_encrypted` | Fernet-encrypted at rest |

## CORS

Ingest allows only the React shell origin (`SHELL_URL`, typically `http://localhost:5173`).

## Grafana

- Anonymous access disabled
- PostgreSQL datasource uses `grafana_ro` (SELECT-only role)
- `GF_SECURITY_ALLOW_EMBEDDING=true` for iframe panels in React shell
