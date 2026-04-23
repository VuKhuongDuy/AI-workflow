---
id: DB-crawler
title: Crawler — Database Schema
type: database
status: active
owner: data-platform-team
service: crawler
schema: raw_data
created: 2026-04-23
updated: 2026-04-23
---

# Crawler — Database Schema `raw_data`

**Owner:** `crawler`. **Writers:** only `crawler`. **Readers:** `aggregator`, `api-server` (read-only).

## Tables

### `raw_data.tickers`

Danh mục ticker hiện có.

| Column | Type | Nullable | Notes |
|---|---|---|---|
| ticker | `varchar(10)` | no | PK |
| exchange | `varchar(10)` | no | HOSE\|HNX\|UPCOM |
| name_vi | `text` | yes | |
| listed_at | `date` | yes | |
| delisted_at | `date` | yes | nullable |
| created_at | `timestamptz` | no | default now() |
| updated_at | `timestamptz` | no | default now() |

Indexes: `idx_tickers_exchange (exchange)`.

### `raw_data.ohlcv` (TimescaleDB hypertable)

OHLCV daily per ticker.

| Column | Type | Nullable | Notes |
|---|---|---|---|
| ticker | `varchar(10)` | no | FK → `raw_data.tickers(ticker)` |
| date | `date` | no | trading date |
| open | `numeric(14,4)` | no | |
| high | `numeric(14,4)` | no | |
| low | `numeric(14,4)` | no | |
| close | `numeric(14,4)` | no | |
| volume | `bigint` | no | |
| value | `numeric(20,2)` | no | GTGD, VND |
| source | `varchar(20)` | no | `vndirect\|hose\|hnx` |
| ingested_at | `timestamptz` | no | |

PK: `(ticker, date)`.
Hypertable partition: `chunk_time_interval => INTERVAL '1 month'` on `date`.
Indexes: `idx_ohlcv_date (date DESC)`.

### `raw_data.ingestion_runs`

Log mỗi lần chạy (success/failure).

| Column | Type | Nullable | Notes |
|---|---|---|---|
| id | `bigserial` | no | PK |
| date | `date` | no | |
| started_at | `timestamptz` | no | |
| finished_at | `timestamptz` | yes | |
| status | `varchar(20)` | no | `running\|success\|failed\|partial` |
| ticker_count | `int` | yes | |
| error | `text` | yes | |
| trace_id | `varchar(64)` | yes | |

## Migrations

- `001_init_schema.sql` — tạo schema + bảng tickers.
- `002_ohlcv_hypertable.sql` — tạo ohlcv + enable hypertable.
- `003_ingestion_runs.sql` — tạo bảng log runs.

Tooling: `node-pg-migrate`. Forward-only; rollback bằng script explicit nếu cần.

## Retention

- `ohlcv`: giữ 3 năm. Chunk > 3 năm sẽ drop qua TimescaleDB retention policy.
- `ingestion_runs`: giữ 90 ngày.