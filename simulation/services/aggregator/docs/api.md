---
id: API-aggregator
title: Aggregator — Interface Contract
type: api
status: active
owner: data-platform-team
service: aggregator
created: 2026-04-23
updated: 2026-04-23
---

# Aggregator — Interface Contract

Service này **không expose HTTP API cho user**. Chỉ CLI + events.

## HTTP endpoints (internal)

| Method | Path | Purpose |
|---|---|---|
| GET | `/healthz` | Liveness |
| GET | `/readyz` | Readiness |
| GET | `/metrics` | Prometheus |

## CLI

| Command | Purpose |
|---|---|
| `aggregator run --date YYYY-MM-DD` | Chạy aggregation cho 1 ngày |
| `aggregator backfill --from YYYY-MM-DD --to YYYY-MM-DD` | Re-aggregate khoảng thời gian |
| `aggregator health` | In health |

## Events consumed

| Event | Stream | Action |
|---|---|---|
| `stock.ingestion.completed` | `events:stock.ingestion` | Enqueue aggregation cho `payload.date` |
| `stock.ingestion.failed` | `events:stock.ingestion` | Skip aggregation, log |

## Events published

| Event | Stream | When |
|---|---|---|
| `market.aggregation.completed` | `events:market.aggregation` | Aggregation job success |

## Metrics exposed

| Metric | Type | Labels |
|---|---|---|
| `aggregation_runs_total` | counter | `status` |
| `aggregation_duration_seconds` | histogram | |
| `aggregation_tickers_processed` | counter | |
| `event_consumer_lag_seconds` | gauge | `stream` |
