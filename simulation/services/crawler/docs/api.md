---
id: API-crawler
title: Crawler — Interface Contract
type: api
status: active
owner: data-platform-team
service: crawler
created: 2026-04-23
updated: 2026-04-23
---

# Crawler — Interface Contract

Service này **không expose HTTP API cho user**. Chỉ expose:

1. Health/metric endpoints (internal).
2. CLI cho ops.
3. Events publish (xem [event-catalog](../../../platform/docs/04-integration/event-catalog.md)).

## HTTP endpoints (internal)

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/healthz` | Liveness | none |
| GET | `/readyz` | Readiness (DB + Redis reachable) | none |
| GET | `/metrics` | Prometheus | none (internal net) |

### `GET /healthz`

```json
200 OK
{ "status": "ok", "uptime_s": 3612 }
```

### `GET /readyz`

```json
200 OK → { "status": "ready", "checks": { "postgres": "ok", "redis": "ok" } }
503     → { "status": "not_ready", "checks": { ... } }
```

## CLI

| Command | Purpose |
|---|---|
| `crawler run --date YYYY-MM-DD` | Trigger 1 lần crawl cho ngày chỉ định |
| `crawler re-ingest --date YYYY-MM-DD` | Xóa + crawl lại 1 ngày |
| `crawler catalog sync` | Sync danh sách ticker mới/delisted |
| `crawler health` | In ra health status |

## Events published

Xem schema trong [event-catalog](../../../platform/docs/04-integration/event-catalog.md):

- `stock.ingestion.completed`
- `stock.ingestion.failed`

## Metrics exposed

| Metric | Type | Labels |
|---|---|---|
| `crawl_runs_total` | counter | `status=success\|failure` |
| `crawl_duration_seconds` | histogram | `source=vndirect\|hose\|hnx` |
| `crawl_tickers_total` | counter | `exchange` |
| `crawl_source_errors_total` | counter | `source`, `reason` |