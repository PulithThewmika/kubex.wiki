# Health Score Formula

The **post-deploy health score** answers: _"Did this deployment make things worse?"_

**Source**: `services/agent/agent/health_score.py`
**Specification**: Document 05 (implemented exactly — academic defense requirement)

## Formula

### Windows

| Window | Default | Purpose |
|---|---|---|
| `BASELINE_WINDOW` | 30 minutes | Pre-deploy metric baseline |
| `OBSERVATION_WINDOW` | 15 minutes | Post-deploy metric observation |

Both are env-configurable.

### Penalties (each clamped 0–1)

| Metric | Formula | What it measures |
|---|---|---|
| **Error Rate** | `clamp((post - base) / 0.05, 0, 1)` | Increase in 5xx error rate |
| **Latency P99** | `clamp((post/base - 1.2) / 1.8, 0, 1)` | P99 latency degradation beyond 20% |
| **Restarts** | `clamp((post - base) / 3.0, 0, 1)` | Container restart increase |

### Weights

| Metric | Weight |
|---|---|
| Error Rate | **45** |
| Latency P99 | **30** |
| Restarts | **25** |

### Final Score

```
score = clamp(100 - Σ(weight × penalty), 0, 100)
```

Rounded to integer.

### Verdict

| Score Range | Verdict |
|---|---|
| ≥ 80 | `healthy` |
| 50 – 79 | `degraded` |
| < 50 | `failed` |

## Scoring Diagram

```
                        BASELINE_WINDOW (30m)    OBSERVATION_WINDOW (15m)
                    ◄──────────────────────────►◄────────────────────────►
    ────────────────┼───────────────────────────┼────────────────────────┼──► time
                    │                           │                        │
               baseline_start            deploy_time              observation_end
                    │                           │                        │
                    │   PromQL: error_rate,      │   PromQL: same        │
                    │   latency_p99, restarts    │   queries, post       │
                    │   → base values            │   window              │
                    │                           │   → post values        │
                    │                           │                        │
                    └───── Penalty Computation ──┘                        │
                              │                                           │
                              ▼                                           │
                    ┌──────────────────┐                                  │
                    │ error_penalty =   │                                  │
                    │ clamp((post_err - │                                  │
                    │  base_err)/0.05)  │                                  │
                    ├──────────────────┤                                  │
                    │ lat_penalty =     │                                  │
                    │ clamp((post_lat/  │                                  │
                    │  base_lat-1.2)    │                                  │
                    │  / 1.8)           │                                  │
                    ├──────────────────┤                                  │
                    │ restart_penalty = │                                  │
                    │ clamp((post_rst - │                                  │
                    │  base_rst)/3.0)   │                                  │
                    └────────┬─────────┘                                  │
                             │                                            │
                    ┌────────▼─────────┐                                  │
                    │ score = 100 -    │                                  │
                    │  45×err_pen -    │                                  │
                    │  30×lat_pen -    │                                  │
                    │  25×rst_pen      │                                  │
                    └────────┬─────────┘                                  │
                             │                                            │
                    ┌────────▼──────────────┐                             │
                    │ verdict:              │                              │
                    │  ≥80 → healthy        │                              │
                    │  50-79 → degraded     │                              │
                    │  <50 → failed         │                              │
                    └───────────────────────┘                              │
```

## Guard Rails

### Low Traffic Guard
If request volume < **0.1 rps** in **both** windows:
- Skip error_rate and latency_p99 penalties
- Note in `details` JSONB: `"low_traffic": true`
- Only restarts penalty applies

### Adaptive Scoring (E23-T2)
For services without Prometheus but with an HTTP health check endpoint:
- Uses health check results instead of PromQL
- Adaptive weights: `response_time=60`, `error_rate=40`
- Same penalty curves, different data source

### Unknown Verdict
When a service has **neither** Prometheus nor a health check:
- `score = NULL`, `verdict = 'unknown'`
- Row still created (V026 made score nullable)

### Low Confidence Guard
If fewer than `MIN_DATA_COVERAGE` (50%) of expected data points landed in a window, the assessment is flagged as low-confidence in `details`.

### Unreachable Threshold
If a health check endpoint fails **3 consecutive pings**, it's treated as fully down — not scored by raw failure fraction.

## PromQL Queries Used

```promql
# Error rate
sum(rate(http_requests_total{service="<name>",status=~"5.."}[<window>]))
/
sum(rate(http_requests_total{service="<name>"}[<window>]))

# Latency P99
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{service="<name>"}[<window>])) by (le))

# Restarts
sum(increase(kube_pod_container_status_restarts_total{namespace="<ns>", pod=~"<name>.*"}[<window>]))

# Request volume (guard rail)
sum(rate(http_requests_total{service="<name>"}[<window>]))
```

## Storage

Results are stored in `health_assessments`:
```sql
health_assessments (
    deployment_id   → deployments(id),
    score           INTEGER (0-100, nullable for unknown),
    verdict         'healthy' | 'degraded' | 'failed' | 'unknown',
    error_rate_base, error_rate_post,
    latency_p99_base_ms, latency_p99_post_ms,
    restarts_base, restarts_post,
    details         JSONB (guard rail flags, raw metrics)
)
```
