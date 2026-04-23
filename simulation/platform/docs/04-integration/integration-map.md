---
id: INTEG-001
title: Integration Map
type: integration
status: approved
owner: tech-lead
created: 2026-04-23
updated: 2026-04-23
related: [event-catalog.md, ../03-architecture/system-overview.md]
---

# Integration Map

Contract giữa các service. **Producer owns the contract** — service phát event / expose API là người định nghĩa schema.

## Service-to-service relationships

| From | To | Mechanism | Contract | Failure mode |
|---|---|---|---|---|
| crawler | aggregator | Event `stock.ingestion.completed` via Redis Streams | [event-catalog](event-catalog.md#stockingestioncompleted) | Aggregator skip day, retry thủ công |
| crawler | aggregator | Event `stock.ingestion.failed` | [event-catalog](event-catalog.md#stockingestionfailed) | Aggregator không trigger cho ngày đó |
| aggregator | api-server | Event `market.aggregation.completed` | [event-catalog](event-catalog.md#marketaggregationcompleted) | Report chậm, alert `#ops` |
| api-server | Postgres (agg schema) | Direct read-only SQL | Schema owned by aggregator, consumers follow | Fail closed, return 503 |

## External integrations

| Service | External | Protocol | Ownership |
|---|---|---|---|
| crawler | VNDirect API | HTTPS JSON | External. Schema thay đổi → crawler cập nhật. |
| crawler | HOSE/HNX website | HTTPS scraping | External. Fragile — wrapped qua adapter. |
| api-server | SMTP (investment mail list) | SMTP | External. |
| api-server | Slack incoming webhook | HTTPS | External. |

## Timeout, retry, idempotency

| Path | Timeout | Retry | Idempotency key |
|---|---|---|---|
| crawler → VNDirect | 10s per request | 3× với backoff 1s, 4s, 16s | N/A (idempotent GET) |
| Event publish (Redis) | 1s | 3× | Event `id` field |
| Event consume | Processing ≤ 5 min | Reprocess on ack fail | `(date, ticker)` for ingestion; `date` for aggregation |
| api-server → SMTP | 30s | 3× qua queue | `(date, recipient)` dedup |

## No shared DB writes

- `crawler` **owns** schema `raw_data`. Các service khác **chỉ đọc**, không viết.
- `aggregator` **owns** schema `analytics`. Các service khác **chỉ đọc**, không viết.
- `api-server` **không có DB riêng** phase 1, chỉ đọc từ cả 2 schema trên.

Nguyên tắc: **một bảng có đúng 1 writer**.

## Adding a new integration

Khi thêm integration mới:

1. Xác định producer. Producer viết spec event / API vào doc của mình.
2. Cập nhật bảng trên.
3. Nếu là event mới: thêm vào [event-catalog](event-catalog.md).
4. Test: producer publish → consumer nhận được đúng schema.