# Correlation Engine

The correlation engine is KubeX's **novel core** — the component that links CI events (GitHub Actions) and CD events (ArgoCD) into unified per-deployment records.

**Source**: `services/ingest/app/correlation/engine.py`

## The Problem

GitHub Actions produces a build event with `commit_sha = abc1234`. But when CI commits an image-tag bump to the manifests repo, ArgoCD's sync revision SHA is the **bump commit**, not the original. So:

```
Original commit: abc1234  →  CI builds image ghcr.io/org/app:abc1234
Tag-bump commit: def5678  →  ArgoCD syncs revision def5678

ArgoCD revision ≠ original commit SHA
```

This SHA mismatch was the **#1 identified architectural blocker**.

## Correlation Strategy

```
                    ┌──────────────────────────┐
                    │   Incoming Webhook Event  │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │  resolve_org_id()         │
                    │  (repo → org or default)  │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │  resolve_service()        │
                    │  (repo/argocd_app → svc)  │
                    │  auto-registers if unknown│
                    └────────────┬─────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                   │
     ┌────────▼───────┐  ┌──────▼───────┐  ┌───────▼──────┐
     │ Try commit_sha │  │ Try image_tag│  │ Create orphan│
     │ (primary)      │  │ (fallback)   │  │ (last resort)│
     └────────┬───────┘  └──────┬───────┘  └───────┬──────┘
              │                  │                   │
              └──────────────────┼───────────────────┘
                                 │
                    ┌────────────▼─────────────┐
                    │  CorrelationResult        │
                    │  {deployment, service_id, │
                    │   method, is_new}         │
                    └──────────────────────────┘
```

### Step 1: Primary — `commit_sha` Match
```
SELECT * FROM deployments WHERE commit_sha = :sha AND service_id = :svc
```
Direct match on the original commit SHA. Works when both CI and CD events reference the same commit.

### Step 2: Fallback — `image_tag` Match
```
SELECT * FROM deployments WHERE image_tag = :tag AND service_id = :svc
```
The image tag is derived from `head_sha[:7]` on the CI side, and extracted from ArgoCD's `summary.images` field on the CD side. The `deployments.image_tag` column exists **solely** for this fallback.

**Image tag extraction** handles three ArgoCD formats:
- Comma-separated string: `"ghcr.io/org/app-frontend:abc1234,...-orders:abc1234"`
- Go-slice string: `"[ghcr.io/org/app-frontend:abc1234 ...-orders:abc1234]"`
- JSON array (from `{{toJson .app.status.summary.images}}`)

Uses **majority vote** across all image tags — during a rolling update, `summary.images` briefly lists both old and new tags.

### Step 3: Orphan Creation
An ArgoCD event arriving **before** its CI event creates a deployment with `status='syncing'`. The GitHub event later merges into it via correlation.

## Idempotency

GitHub redelivers webhooks; ArgoCD duplicates notifications. All writes use:

```sql
INSERT INTO deployments (...) 
ON CONFLICT (...) DO UPDATE SET ...
```

Protected by partial unique indexes:
- `deployments(workflow_run_id) WHERE workflow_run_id IS NOT NULL`
- `deployments(argocd_revision, service_id) WHERE argocd_revision IS NOT NULL`

## Terminal State Guard

Once a deployment reaches `deployed` or `sync_failed`, no further event can regress it:

```python
TERMINAL_STATUSES = ("deployed", "sync_failed")

# SQL CASE in ON CONFLICT ensures even concurrent upserts respect this:
"status": case(
    (Deployment.status.in_(TERMINAL_STATUSES), Deployment.status),
    else_=new_status,
)
```

## Auto-Registration

Unknown services arriving via webhook automatically get a `services` row:
- GitHub events → resolved via `repo` (e.g., `PulithThewmika/deploylens-sample-app`)
- ArgoCD events → resolved via `argocd_app` (e.g., `sample-app-frontend`)
- Always within the caller's org (V018 made uniqueness per-org)

**Cross-org ambiguity** → `resolve_org_id()` **raises** rather than guessing:

```python
if len(org_ids) > 1:
    raise RuntimeError(
        f"repo '{repo}' is registered under multiple orgs — ambiguous, refusing to guess"
    )
```

## Deployment Lifecycle States

```
                    ┌─────────┐
                    │ pending │
                    └────┬────┘
                         │ workflow_run "in_progress"
                    ┌────▼────┐
                    │building │──────────┐
                    └────┬────┘          │ workflow_run "failure"
                         │               │
                    ┌────▼────┐     ┌────▼────────┐
                    │  built  │     │ build_failed │
                    └────┬────┘     └──────────────┘
                         │ ArgoCD sync started
                    ┌────▼────┐
                    │ syncing │──────────┐
                    └────┬────┘          │ ArgoCD sync failed
                         │               │
                    ┌────▼────┐     ┌────▼───────┐
                    │deployed │     │ sync_failed│
                    └────┬────┘     └────────────┘
                         │ agent health scoring
                    ┌────▼────┐
                    │assessed │
                    └─────────┘
```

## Logging

Every correlation decision is logged at INFO level — traceable in production:
- SHA match, image_tag fallback, orphan creation, auto-registration
- Cross-org ambiguity refusal
- Terminal state guard activation
