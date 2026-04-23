---
id: DB-api-server
title: API Server — Database Schema
type: database
status: active
owner: data-platform-team
service: api-server
schema: api
created: 2026-04-23
updated: 2026-04-23
---

# API Server — Database Schema `api`

**Phase 1: api-server KHÔNG có DB business của riêng mình.** Service chỉ đọc từ schema của `aggregator` và `crawler`, và sở hữu 1 schema phụ `api` cho API key management + audit log gửi báo cáo.

## Read-only views used

### `analytics.daily_summary` (owned by `aggregator`)

Dùng cho `GET /v1/reports/daily`, `GET /v1/market/summary`, và khi render báo cáo từ event handler. Schema đầy đủ xem [aggregator/docs/database.md](../../aggregator/docs/database.md#analyticsdaily_summary).

### `raw_data.ohlcv` (owned by `crawler`)

Dùng cho `GET /v1/tickers/:ticker/ohlcv`. Schema đầy đủ xem [crawler/docs/database.md](../../crawler/docs/database.md#raw_dataohlcv).

### `raw_data.tickers` (owned by `crawler`)

Dùng để validate `ticker` tồn tại trước khi query OHLCV. Trả `404 TICKER_NOT_FOUND` nếu không có.

## Tables owned by `api-server` (schema `api`)

### `api.api_keys`

API key cấp cho client (analyst, PM scripts).

| Column | Type | Nullable | Notes |
|---|---|---|---|
| id | `bigserial` | no | PK |
| client_name | `varchar(100)` | no | unique, ví dụ `analyst-team`, `pm-dashboard` |
| key_hash | `varchar(128)` | no | SHA-256 của key, raw key KHÔNG lưu |
| created_at | `timestamptz` | no | default now() |
| last_used_at | `timestamptz` | yes | update bởi auth middleware |
| revoked_at | `timestamptz` | yes | nullable; !null ⇒ invalid |

Indexes: `uq_api_keys_client (client_name)`, `idx_api_keys_hash (key_hash)`.

### `api.report_send_log`

Dedup + audit cho mỗi lần gửi báo cáo.

| Column | Type | Nullable | Notes |
|---|---|---|---|
| id | `bigserial` | no | PK |
| date | `date` | no | trading date của báo cáo |
| channel | `varchar(20)` | no | `email\|slack` |
| recipient | `text` | no | địa chỉ / channel |
| status | `varchar(20)` | no | `success\|failed\|bounced\|skipped` |
| event_id | `uuid` | yes | event `market.aggregation.completed` đã trigger |
| error | `text` | yes | nếu fail |
| sent_at | `timestamptz` | no | default now() |
| trace_id | `varchar(64)` | yes | |

Unique constraint: `uq_report_send (date, channel, recipient)` → idempotency key chính, đảm bảo không gửi lặp.

## Migrations

- `001_init_schema.sql` — tạo schema `api` + bảng `api_keys`.
- `002_report_send_log.sql` — tạo bảng `report_send_log`.

Tooling: `node-pg-migrate`. Forward-only.

## Retention

- `api.report_send_log`: giữ 1 năm, sau đó archive sang cold storage.
- `api.api_keys`: không auto-delete; revoke qua CLI.

## Permissions

- User `api_server_rw`: full quyền trên schema `api`, chỉ `SELECT` trên `analytics.*` và `raw_data.*`.
- Không có service nào khác ghi vào schema `api`.
