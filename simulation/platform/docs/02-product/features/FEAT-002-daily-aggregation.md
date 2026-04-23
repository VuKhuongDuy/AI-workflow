---
id: FEAT-002
title: Daily Market Aggregation
type: feature-spec
status: approved
priority: p0
owner: product
services: [aggregator]
created: 2026-04-23
updated: 2026-04-23
related: [FEAT-001-stock-data-ingestion.md, FEAT-003-daily-report.md]
---

# Feature: Daily Market Aggregation

## Intent

Từ dữ liệu OHLCV thô, tính toán các chỉ số tổng hợp thị trường cho 1 ngày giao dịch: giá mở/đóng chỉ số, top tăng/giảm, thanh khoản, biên độ.

## User stories

- **US-011:** Là analyst, tôi muốn biết top 10 cổ phiếu tăng/giảm mạnh nhất mỗi ngày.
- **US-012:** Là portfolio manager, tôi muốn biết GTGD toàn thị trường và theo từng sàn.
- **US-013:** Là aggregator, tôi muốn tự tính lại nếu dữ liệu gốc thay đổi (re-crawl).

## Acceptance criteria

1. Trigger khi nhận event `stock.ingestion.completed` hoặc thủ công: `aggregator run --date YYYY-MM-DD`.
2. Output 1 bản ghi `daily_summary` cho mỗi ngày, gồm:
   - Tổng volume, tổng GTGD, tổng số ticker giao dịch.
   - VN-Index, HNX-Index, UPCOM-Index giá mở/đóng/cao/thấp.
   - Top 10 tăng, top 10 giảm (theo %).
   - Top 10 thanh khoản (theo GTGD).
3. Idempotent: chạy lại cùng `date` không tạo bản ghi trùng, chỉ update.
4. Hoàn thành trong ≤ 5 phút sau khi trigger.
5. Emit event `market.aggregation.completed` khi xong.

## Edge cases

- Ticker có giá = 0 (không khớp lệnh): loại khỏi top tăng/giảm nhưng vẫn tính trong tổng volume.
- Ngày chỉ một sàn giao dịch (sự kiện bất thường): vẫn tạo record, đánh dấu `partial: true`.

## Out of scope

- Moving averages, technical indicators — phase 2.
- Báo cáo theo sector — phase 3.

## Impacted services

- **`aggregator`** — implement.
- **`api-server`** — consume bảng `daily_summary` để serve report.