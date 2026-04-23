---
id: FEAT-001
title: Stock Data Ingestion
type: feature-spec
status: approved
priority: p0
owner: product
services: [crawler]
created: 2026-04-23
updated: 2026-04-23
related: [../../01-business/brd.md, ../nfr.md]
---

# Feature: Stock Data Ingestion

## Intent

Tự động thu thập dữ liệu OHLCV của tất cả cổ phiếu trên HOSE, HNX, UPCOM sau mỗi phiên giao dịch, lưu vào kho dữ liệu chuẩn hóa.

## User stories

- **US-001:** Là một data consumer (aggregator service), tôi muốn có sẵn OHLCV của tất cả ticker ngay sau 15:15 ICT để có thể tổng hợp báo cáo.
- **US-002:** Là tech lead, tôi muốn mỗi lần crawl thất bại được log rõ ràng (ticker nào, exchange nào, lý do) để triage.
- **US-003:** Là analyst, tôi muốn có thể re-crawl một ngày lịch sử nếu phát hiện dữ liệu sai.

## Acceptance criteria

1. Crawl tự động chạy vào **15:00 ICT** mỗi trading day.
2. Tất cả ticker active trên HOSE + HNX + UPCOM được crawl (~1,600 ticker).
3. Dữ liệu landed vào DB trước **15:15 ICT** trong ≥ 99% trading day.
4. Khi crawl fail, retry tối đa 3 lần với exponential backoff; nếu vẫn fail, emit event `stock.ingestion.failed` và log chi tiết.
5. Duplicate crawl (cùng ticker + ngày) phải idempotent — không tạo bản ghi trùng.
6. CLI có thể trigger re-crawl một ngày lịch sử: `crawler re-ingest --date YYYY-MM-DD`.
7. Emit event `stock.ingestion.completed` khi hoàn tất, payload gồm `date`, `ticker_count`, `duration_ms`.

## Edge cases

- Ngày lễ / T7 / CN: không chạy. Dựa vào calendar của HOSE.
- Ticker mới listed trong ngày: phải tự detect và crawl.
- Ticker bị delisted: ngừng crawl, đánh dấu `delisted` trong catalog.
- Nguồn VNDirect down: fallback sang crawl trực tiếp từ website sàn.

## Out of scope

- Intraday tick data.
- Dữ liệu corporate action (cổ tức, split) — phase 2.

## Impacted services

- **`crawler`** — implement feature.
- **`aggregator`** — consumer của event `stock.ingestion.completed`.