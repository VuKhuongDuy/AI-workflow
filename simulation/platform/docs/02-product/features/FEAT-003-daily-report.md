---
id: FEAT-003
title: Daily Report Generation & Delivery
type: feature-spec
status: approved
priority: p0
owner: product
services: [api-server]
created: 2026-04-23
updated: 2026-04-23
related: [FEAT-002-daily-aggregation.md]
---

# Feature: Daily Report Generation & Delivery

## Intent

Phát hành báo cáo hàng ngày tới đội đầu tư qua email + Slack, và cung cấp API cho phép truy vấn dữ liệu lịch sử.

## User stories

- **US-021:** Là analyst, 15:30 ICT mỗi ngày tôi muốn nhận email với báo cáo tóm tắt thị trường.
- **US-022:** Là investment team, chúng tôi muốn báo cáo cũng đẩy vào Slack channel `#market-daily`.
- **US-023:** Là portfolio manager, tôi muốn query OHLCV lịch sử của 1 ticker trong 1 khoảng thời gian qua API.
- **US-024:** Là tech lead, tôi muốn có 1 báo cáo "dry-run" để preview trước khi gửi thật.

## Acceptance criteria

1. Trigger khi nhận event `market.aggregation.completed`.
2. Render báo cáo theo template HTML + plain text.
3. Gửi email tới list `investment-team@` trước **15:30 ICT**.
4. Đẩy message rút gọn + link báo cáo đầy đủ vào Slack channel `#market-daily`.
5. API endpoints:
   - `GET /reports/daily?date=YYYY-MM-DD` — lấy báo cáo đã phát hành.
   - `GET /tickers/:ticker/ohlcv?from=&to=` — OHLCV lịch sử.
   - `GET /market/summary?date=YYYY-MM-DD` — daily summary raw data.
6. API yêu cầu `Authorization: Bearer <api-key>` (phase 1).
7. `GET /reports/daily?preview=true&date=YYYY-MM-DD` → render nhưng không gửi.

## Edge cases

- Nếu aggregation chưa xong đến 15:30, skip gửi, alert Slack `#ops`.
- Nếu email bounce, log + retry qua queue.
- API request ticker không tồn tại → 404 với body rõ ràng.

## Out of scope

- Customized alert theo user — phase 3.
- Dashboard UI — phase 2.

## Impacted services

- **`api-server`** — implement tất cả.