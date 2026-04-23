---
id: RUN-aggregator
title: Aggregator — Runbook
type: runbook
status: active
owner: data-platform-team
service: aggregator
created: 2026-04-23
updated: 2026-04-23
---

# Aggregator — Runbook

Hướng dẫn vận hành service aggregator khi có sự cố hoặc thao tác định kỳ.

## Healthy state

- Metric `aggregation_runs_total{status="success"}` tăng 1 mỗi trading day.
- Metric `aggregation_duration_seconds` dưới 120s.
- Consumer lag `events:stock.ingestion` group `group:aggregator` dưới 5 messages.
- Event `market.aggregation.completed` có mặt trong stream `events:market.aggregation` trong vòng 5 phút sau khi nhận `stock.ingestion.completed`.

## Common alerts

### A1: Event consumer lag cao

**Symptom:** alert Slack `#ops`: `aggregator_consumer_lag > 20`.
**Likely cause:** consumer crash, DB chậm, event burst do backfill.
**Action:**
1. Check `XINFO GROUPS events:stock.ingestion` xem `pending` và `last-delivered-id`.
2. Nếu consumer chết → `docker compose restart aggregator`, verify log `consumer joined group:aggregator`.
3. Nếu DB chậm → check `pg_stat_activity`, kill query treo quá 5 phút.
4. Reclaim stuck messages: `XAUTOCLAIM events:stock.ingestion group:aggregator aggregator-1 60000 0`.

### A2: Aggregation fail

**Symptom:** alert `aggregation_runs_total{status="failed"}` tăng.
**Likely cause:** raw OHLCV thiếu row, bug tính toán, exchange_breakdown NULL field.
**Action:**
1. Check log lỗi với `trace_id` từ event gốc.
2. Verify raw data: `SELECT count(*) FROM raw_data.ohlcv WHERE date = ?` — expect ≥ 1500 rows trading day.
3. Nếu raw data thiếu → escalate về crawler (xem [crawler runbook](../../crawler/docs/runbook.md)).
4. Nếu bug engine → rollback tag trước, mở issue `aggregator-calc-bug`.
5. Manual retry sau fix: `docker exec aggregator aggregator run --date YYYY-MM-DD`.

### A3: Data mismatch với nguồn công khai

**Symptom:** support ticket: `top_gainers` lệch với CafeF / VNDirect web.
**Likely cause:** sai công thức %, dùng close T-1 sai (ngày nghỉ lễ), filter ticker.
**Action:**
1. Reproduce: query `raw_data.ohlcv` cho ticker đó, so với nguồn ngoài.
2. Check trading calendar — ngày T-1 có đúng là trading day không?
3. Nếu công thức sai → hotfix + re-run aggregation cho các ngày affected.
4. Re-publish event `market.aggregation.completed` để api-server invalidate cache.

### A4: Index OHLC NULL kéo dài

**Symptom:** `vn_index_ohlc IS NULL` sau khi TASK-002 done.
**Likely cause:** weight table chưa sync, ticker không match VN30 basket.
**Action:**
1. Check `analytics.index_weights` (sẽ được tạo trong TASK-002).
2. Nếu trống → chạy job `aggregator weights sync`.
3. Nếu TASK-002 chưa done (hiện tại in-progress) → NULL là expected behavior, không alert.

## Periodic ops

### Backfill aggregation

```bash
for d in 2026-04-15 2026-04-16 2026-04-17; do
  docker exec aggregator aggregator run --date $d --force
done
```

`--force` để overwrite row `daily_summary` đã có.

### Cleanup `processed_events` (monthly)

```bash
docker exec aggregator aggregator cleanup processed-events --older-than 30d
```

Cron `0 2 1 * *` đã lên lịch — chỉ chạy manual khi cron fail.

### Re-publish event

```bash
docker exec aggregator aggregator events republish --date 2026-04-23
```

Dùng khi api-server miss event (ví dụ sau outage Redis).

## Escalation

- P1 (miss daily summary 2 ngày liên tiếp): page tech lead @tuan.
- P2 (data mismatch, index NULL bất thường): ticket JIRA queue `DATA-PLATFORM`, assign @nam.
