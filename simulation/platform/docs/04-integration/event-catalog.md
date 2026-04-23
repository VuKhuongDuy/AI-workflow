---
id: EVT-CAT-001
title: Event Catalog
type: event-catalog
status: approved
owner: tech-lead
created: 2026-04-23
updated: 2026-04-23
related: [integration-map.md]
---

# Event Catalog

Schema canonical cho mọi event nội bộ. **Producer là authority.** Mọi thay đổi schema đi qua PR ở repo của producer + cập nhật file này.

## Event naming

Format: `<domain>.<entity>.<action>`. Past tense cho event đã xảy ra.

## Events

### stock.ingestion.completed

- **Producer:** `crawler`
- **Consumers:** `aggregator`
- **Stream:** `events:stock.ingestion`
- **Schema version:** 1.0.0

```json
{
  "id": "uuid-v4",
  "event": "stock.ingestion.completed",
  "schema_version": "1.0.0",
  "occurred_at": "2026-04-23T08:15:00Z",
  "trace_id": "abc-123",
  "payload": {
    "date": "2026-04-23",
    "ticker_count": 1583,
    "duration_ms": 412000,
    "exchange_counts": { "HOSE": 430, "HNX": 380, "UPCOM": 773 }
  }
}
```

### stock.ingestion.failed

- **Producer:** `crawler`
- **Consumers:** `aggregator` (để skip), ops alerting
- **Stream:** `events:stock.ingestion`
- **Schema version:** 1.0.0

```json
{
  "id": "uuid-v4",
  "event": "stock.ingestion.failed",
  "schema_version": "1.0.0",
  "occurred_at": "2026-04-23T08:05:00Z",
  "trace_id": "abc-123",
  "payload": {
    "date": "2026-04-23",
    "reason": "vndirect_timeout_all_retries",
    "failed_tickers": ["VNM", "FPT"],
    "partial": true
  }
}
```

### market.aggregation.completed

- **Producer:** `aggregator`
- **Consumers:** `api-server`
- **Stream:** `events:market.aggregation`
- **Schema version:** 1.0.0

```json
{
  "id": "uuid-v4",
  "event": "market.aggregation.completed",
  "schema_version": "1.0.0",
  "occurred_at": "2026-04-23T08:25:00Z",
  "trace_id": "abc-123",
  "payload": {
    "date": "2026-04-23",
    "daily_summary_id": 1234
  }
}
```

## Schema evolution rules

- **Additive only** trong minor version bump (thêm field optional → 1.1.0).
- **Breaking change** → major bump (1.x → 2.0) + giữ song song ≥ 4 tuần.
- Consumer phải verify `schema_version` compatible trước khi process.