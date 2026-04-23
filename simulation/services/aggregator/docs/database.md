---
id: DB-aggregator
title: Aggregator — Database Schema
type: database
status: active
owner: data-platform-team
service: aggregator
schema: analytics
created: 2026-04-23
updated: 2026-04-23
---

# Aggregator — Database Schema `analytics`

**Owner:** `aggregator`. **Writers:** only `aggregator`. **Readers:** `api-server`.

## Tables

### `analytics.daily_summary`

1 row per trading date.

| Column | Type | Nullable | Notes |
|---|---|---|---|
| date | `date` | no | PK |
| total_volume | `bigint` | no | |
| total_value_vnd | `numeric(20,2)` | no | GTGD toàn thị trường |
| active_ticker_count | `int` | no | |
| exchange_breakdown | `jsonb` | no | `{ HOSE: {...}, HNX: {...}, UPCOM: {...} }` |
| top_gainers | `jsonb` | no | array 10 records |
| top_losers | `jsonb` | no | array 10 records |
| top_liquidity | `jsonb` | no | array 10 records |
| vn_index_ohlc | `jsonb` | yes | `{ open, high, low, close }` nullable cho đến TASK-002 |
| hnx_index_ohlc | `jsonb` | yes | |
| upcom_index_ohlc | `jsonb` | yes | |
| partial | `boolean` | no | default false |
| aggregated_at | `timestamptz` | no | |
| schema_version | `varchar(10)` | no | default `'1.0.0'` |

Indexes: `idx_daily_summary_date_desc (date DESC)`.

### `analytics.processed_events`

Idempotency guard cho event consumer.

| Column | Type | Nullable | Notes |
|---|---|---|---|
| event_id | `uuid` | no | PK |
| event_name | `varchar(100)` | no | |
| processed_at | `timestamptz` | no | default now() |

Retention: 30 ngày (cron cleanup).

## Migrations

- `001_init_schema.sql` — tạo schema + `daily_summary`.
- `002_processed_events.sql` — tạo bảng idempotency.

## JSON schemas

### `exchange_breakdown`

```json
{
  "HOSE": { "volume": 123, "value_vnd": 456, "ticker_count": 430 },
  "HNX":  { "volume": ..., "value_vnd": ..., "ticker_count": ... },
  "UPCOM":{ "volume": ..., "value_vnd": ..., "ticker_count": ... }
}
```

### `top_gainers` / `top_losers`

```json
[
  { "ticker": "VNM", "close": 65000, "change_pct": 6.98, "volume": 1234500 },
  ...
]
```
