---
id: API-api-server
title: API Server — Interface Contract
type: api
status: active
owner: data-platform-team
service: api-server
created: 2026-04-23
updated: 2026-04-23
---

# API Server — Interface Contract

Service này expose **REST API cho user** (analyst, PM), ngoài ra còn có health/metric internal, CLI ops và consume event.

## Auth

Mọi endpoint `/v1/*` yêu cầu header:

```
Authorization: Bearer <api-key>
```

Key được cấp qua CLI `api-server issue-key`. Key invalid/revoked → `401 UNAUTHORIZED`.

## HTTP endpoints (public, `/v1`)

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/v1/reports/daily` | Lấy báo cáo đã phát hành | Bearer |
| GET | `/v1/reports/daily?preview=true` | Render báo cáo không gửi | Bearer |
| GET | `/v1/tickers/:ticker/ohlcv` | OHLCV lịch sử | Bearer |
| GET | `/v1/market/summary` | Raw daily summary | Bearer |

### `GET /v1/reports/daily?date=YYYY-MM-DD`

Trả báo cáo đã render (không gửi lại).

```json
200 OK
{
  "date": "2026-04-23",
  "summary": {
    "total_volume": 123456789,
    "total_value_vnd": "9876543210.00",
    "active_ticker_count": 1583
  },
  "vn_index_ohlc": { "open": 1252.3, "high": 1260.1, "low": 1250.0, "close": 1258.7 },
  "top_gainers": [ { "ticker": "VNM", "change_pct": 6.98, "close": 65000 } ],
  "top_losers":  [ { "ticker": "FPT", "change_pct": -5.12, "close": 98000 } ],
  "top_liquidity": [ { "ticker": "HPG", "value_vnd": "1234500000.00" } ],
  "generated_at": "2026-04-23T08:25:10Z"
}
```

- `404 REPORT_NOT_FOUND` nếu ngày chưa có aggregation.
- `?preview=true` → render on-the-fly, **không gửi** email/Slack. Idempotent.

### `GET /v1/tickers/:ticker/ohlcv?from=YYYY-MM-DD&to=YYYY-MM-DD`

Query OHLCV lịch sử. `to - from` tối đa 365 ngày.

```json
200 OK
{
  "ticker": "VNM",
  "from": "2026-01-01",
  "to": "2026-04-23",
  "records": [
    { "date": "2026-01-02", "open": 62000, "high": 63500, "low": 61800, "close": 63200, "volume": 1200000, "value": 75840000000 }
  ]
}
```

- `404 TICKER_NOT_FOUND` nếu ticker không tồn tại trong `raw_data.tickers`.
- `400 RANGE_TOO_LARGE` nếu khoảng > 365 ngày.

### `GET /v1/market/summary?date=YYYY-MM-DD`

Raw row của `analytics.daily_summary`.

```json
200 OK
{
  "date": "2026-04-23",
  "total_volume": 123456789,
  "total_value_vnd": "9876543210.00",
  "active_ticker_count": 1583,
  "exchange_breakdown": { "HOSE": { ... }, "HNX": { ... }, "UPCOM": { ... } },
  "partial": false,
  "aggregated_at": "2026-04-23T08:25:00Z"
}
```

- `404 SUMMARY_NOT_FOUND` nếu ngày chưa aggregate.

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
200 OK → { "status": "ready", "checks": { "postgres": "ok", "redis": "ok", "smtp": "ok" } }
503     → { "status": "not_ready", "checks": { ... } }
```

## CLI

| Command | Purpose |
|---|---|
| `api-server run` | Start server + event consumer (default entrypoint) |
| `api-server send-report --date YYYY-MM-DD` | Manual render + gửi báo cáo 1 ngày |
| `api-server send-report --date YYYY-MM-DD --dry-run` | Render + log output, không gửi external |
| `api-server issue-key --client <name>` | Phát hành API key mới (in key 1 lần, lưu hash) |
| `api-server revoke-key --client <name>` | Revoke key, set `revoked_at` |

## Events consumed

Xem schema trong [event-catalog](../../../platform/docs/04-integration/event-catalog.md):

- `market.aggregation.completed` — trigger render + dispatch pipeline. Consumer group `api-server`.

## Metrics exposed

| Metric | Type | Labels |
|---|---|---|
| `http_requests_total` | counter | `method`, `route`, `status` |
| `http_request_duration_seconds` | histogram | `method`, `route` |
| `report_send_total` | counter | `channel=email\|slack`, `status=success\|failure` |
| `report_send_duration_seconds` | histogram | `channel` |
| `event_consumer_lag_seconds` | gauge | `stream` |

## Error codes

| Code | HTTP | Meaning |
|---|---|---|
| `UNAUTHORIZED` | 401 | Thiếu / invalid API key |
| `FORBIDDEN` | 403 | Key hợp lệ nhưng không có quyền |
| `REPORT_NOT_FOUND` | 404 | Không có báo cáo cho `date` |
| `TICKER_NOT_FOUND` | 404 | Ticker không tồn tại |
| `SUMMARY_NOT_FOUND` | 404 | Không có daily summary cho `date` |
| `RANGE_TOO_LARGE` | 400 | Khoảng `from..to` quá lớn (> 365 ngày) |
| `BAD_REQUEST` | 400 | Param thiếu / sai format |
| `RATE_LIMITED` | 429 | Vượt rate limit |
| `UPSTREAM_UNAVAILABLE` | 503 | DB / Redis không reachable |
| `INTERNAL_ERROR` | 500 | Lỗi không lường trước (không leak detail) |

Response format chuẩn:

```json
{ "error": { "code": "TICKER_NOT_FOUND", "message": "Ticker 'XYZ' does not exist", "details": { "ticker": "XYZ" } } }
```
