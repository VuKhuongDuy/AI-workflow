---
id: RUN-crawler
title: Crawler — Runbook
type: runbook
status: active
owner: data-platform-team
service: crawler
created: 2026-04-23
updated: 2026-04-23
---

# Crawler — Runbook

Hướng dẫn vận hành khi có sự cố hoặc thao tác định kỳ.

## Healthy state

- Metric `crawl_runs_total{status="success"}` tăng 1 mỗi trading day.
- Metric `crawl_duration_seconds` dưới 600s.
- Event `stock.ingestion.completed` có mặt trong stream `events:stock.ingestion` sau 15:10 ICT.

## Common alerts

### A1: Crawl failed 3 lần liên tiếp

**Symptom:** alert Slack `#ops`: `crawl_failed_consecutive_3`.
**Likely cause:** VNDirect API down, network issue, schema upstream thay đổi.
**Action:**
1. Check `crawl_source_errors_total` Grafana panel để biết nguồn nào fail.
2. Nếu chỉ VNDirect fail → đợi HOSE fallback trigger (hiện tại đang dev, xem TASK-003).
3. Manual re-ingest: `docker exec crawler crawler re-ingest --date $(date -u +%F)`.
4. Nếu upstream schema đổi → mở issue `source-adapter-update`, revert adapter, rollback deploy.

### A2: Crawl chạy quá 10 phút

**Symptom:** alert `crawl_duration_seconds > 600`.
**Likely cause:** VNDirect chậm, rate limit, ticker count tăng mạnh.
**Action:**
1. Check Grafana panel `crawl_duration_seconds` histogram.
2. Nếu p99 > 600s nhưng success → tăng timeout, không block.
3. Nếu vượt 20 phút → kill job: `docker exec crawler crawler kill --date YYYY-MM-DD`, schedule lại.

### A3: Duplicate OHLCV rows

**Symptom:** query phát hiện > 1 row cho `(ticker, date)`.
**Likely cause:** bug — upsert not idempotent.
**Action:**
1. Rất hiếm nhờ PK `(ticker, date)`. Nếu có → check migration/constraint.
2. `DELETE FROM raw_data.ohlcv WHERE ticker = ? AND date = ? AND source != 'vndirect'` (giữ primary).
3. Điều tra root cause, viết test regression.

## Periodic ops

### Ticker catalog sync (weekly)

```bash
docker exec crawler crawler catalog sync
```

### Backfill lịch sử

```bash
for d in 2026-04-15 2026-04-16 2026-04-17; do
  docker exec crawler crawler re-ingest --date $d
done
```

### Rotate API key VNDirect

1. Nhận key mới từ vendor.
2. Update `.env` và mount.
3. Restart: `docker compose restart crawler`.

## Escalation

- P1 (miss report 2 ngày liên tiếp): page tech lead @tuan.
- P2 (lỗi sporadic): ticket JIRA queue `DATA-PLATFORM`.