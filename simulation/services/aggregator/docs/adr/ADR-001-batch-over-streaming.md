---
id: ADR-001
title: Compute daily aggregation as a single batch job, not streaming
type: adr
status: accepted
date: 2026-04-28
deciders: [tech-lead, "@nam"]
service: aggregator
tags: [architecture, batch, streaming]
---

# ADR-001 (aggregator): Batch aggregation per day, not streaming

## Context

Aggregator nhận event `stock.ingestion.completed` từ crawler (xem [event-catalog](../../../../platform/docs/04-integration/event-catalog.md)) sau khi crawl xong 1 ngày. Có 2 cách tiếp cận để tính `daily_summary`:

1. **Batch per day:** đợi event `ingestion.completed`, chạy 1 job đọc toàn bộ `raw_data.ohlcv` cho `date`, tính tất cả chỉ số, ghi 1 row, emit event.
2. **Streaming / incremental:** mỗi khi crawler ghi 1 batch ticker, aggregator nhận event batch-level, cập nhật incremental state cho `daily_summary`.

Business requirement hiện tại:
- Báo cáo chỉ publish sau 15:10 ICT (end-of-day). Không có SLA realtime dưới phút.
- Số ticker ~1500, chạy full batch hết ~30-60s trên Postgres — trong budget.
- Operation team ưu tiên "1 job — 1 row — idempotent", dễ backfill, dễ debug.

Platform đã chọn Redis Streams cho event bus (xem [system ADR-003](../../../../platform/docs/adr/ADR-003-event-driven-with-redis-streams.md)), nên cả 2 cách đều implement được.

## Decision

Chọn **Batch per day**. Aggregator chỉ consume duy nhất event `stock.ingestion.completed` (và `.failed` để skip), mỗi lần → chạy 1 aggregation job end-to-end cho `date` trong payload, ghi upsert vào `analytics.daily_summary`, emit `market.aggregation.completed`.

- Trigger: event-driven (Redis Streams), nhưng xử lý bên trong là batch.
- Idempotency: dedup qua `processed_events.event_id`, upsert theo PK `date`.
- Backfill: chạy CLI `aggregator run --date <d> --force`, không phụ thuộc event.

## Alternatives considered

### Streaming / incremental aggregation

- **Pros:** kết quả sẵn sàng sớm hơn (có thể sau mỗi batch crawler push), phù hợp nếu sau này cần realtime.
- **Cons:**
  - State incremental phức tạp: top-10 gainers/losers cần re-sort mỗi lần, không cộng dồn được — gần như phải re-compute toàn bộ.
  - Index OHLC weighted không cộng dồn được nếu weight thay đổi giữa ngày.
  - Idempotency khó hơn: event order matter, retry có thể sai state.
  - Debug khó: 1 row `daily_summary` là kết quả của N event, không reproduce được 1-step.

### Cron batch (không event-driven)

- **Pros:** đơn giản nhất, không cần consumer.
- **Cons:**
  - Không biết chính xác khi nào crawler xong → phải buffer delay (ví dụ 15:30) → slow.
  - Nếu crawler fail và retry muộn → aggregator miss, cần logic retry phức tạp.
  - Mất traceability event → hard for debugging & audit.

### Hybrid (batch + periodic re-compute)

- **Pros:** có thể vá nếu batch sai.
- **Cons:** overkill cho scale hiện tại, tăng cost, data churn.

## Consequences

### Positive

- Code đơn giản: 1 event → 1 job → 1 row. Dễ test, dễ reason.
- Idempotent tự nhiên: upsert theo `date`, retry an toàn.
- Backfill dễ: chỉ cần loop date range, gọi cùng code path.
- Dễ thêm chỉ số mới (ví dụ index OHLC ở [TASK-002](../tasks/TASK-002-index-calculation.md)) mà không đụng event flow.

### Negative

- Latency cao hơn streaming (~30-60s batch vs vài giây incremental). Chấp nhận được vì SLA là end-of-day.
- Nếu sau này cần realtime dashboard → phải refactor lớn hoặc build service riêng.
- Resource spike lúc batch chạy (CPU + Postgres read). Cần monitor.

## Mitigation

- Monitor `aggregation_duration_seconds`, alert nếu > 120s (xem [runbook A2](../runbook.md#a2-aggregation-fail)).
- Nếu business đòi realtime tương lai → tách service `realtime-aggregator` song song, không phá service này.
- Giới hạn concurrency aggregation job = 1 (BullMQ) để tránh race khi 2 event cùng đến.
