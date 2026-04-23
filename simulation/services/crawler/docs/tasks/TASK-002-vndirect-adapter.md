---
id: TASK-002
title: Implement VNDirect primary adapter + daily cron
type: task
status: in-progress
service: crawler
feature: FEAT-001
assignee: "@huy"
estimate: 3d
created: 2026-04-26
updated: 2026-04-28
depends_on: [TASK-001]
---

# TASK-002: VNDirect primary adapter + daily cron

## Description

Implement adapter lấy OHLCV từ VNDirect public API cho cả HOSE/HNX/UPCOM, và wire vào BullMQ cron job 15:00 ICT.

## Acceptance criteria

- [x] Interface `StockSource` định nghĩa:
  ```ts
  interface StockSource {
    name: string;
    fetchOHLCV(date: Date, exchange: Exchange): Promise<OHLCVRecord[]>;
  }
  ```
- [x] Class `VNDirectSource implements StockSource` với retry 3× exponential.
- [x] Writer `upsertOHLCV(records)` vào `raw_data.ohlcv`, idempotent.
- [ ] BullMQ cron job: repeat `0 8 * * 1-5 UTC` = 15:00 ICT weekday.
- [ ] Skip nếu `isTradingDay === false`.
- [ ] Publish event `stock.ingestion.completed` khi xong.
- [ ] Publish event `stock.ingestion.failed` khi retry hết fail.
- [ ] Metric `crawl_runs_total`, `crawl_duration_seconds`, `crawl_tickers_total` cập nhật đúng.
- [ ] Unit test coverage ≥ 70%, integration test với VNDirect fixture.

## Dependencies

- TASK-001 (done).

## Blocked by / Related

- Nếu VNDirect thay đổi response schema → rẽ sang TASK-003.

## Out of scope

- HOSE/HNX fallback scraper (TASK-003).
- Historical backfill CLI (TASK-004).

## Notes

- Fixture test đặt ở `test/fixtures/vndirect/*.json`.
- Lưu ý timezone: VNDirect trả về `trading_date` dạng `YYYY-MM-DD` giờ ICT — parse cẩn thận.