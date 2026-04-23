---
id: TASK-002
title: Implement REST endpoints + event consumer + report dispatcher
type: task
status: in-progress
service: api-server
feature: FEAT-003
assignee: "@nam"
estimate: 4d
created: 2026-04-26
updated: 2026-04-29
depends_on: [TASK-001]
---

# TASK-002: REST endpoints + event consumer + report dispatcher

## Description

Implement full pipeline của FEAT-003: consume `market.aggregation.completed`, render báo cáo HTML + plain text, gửi qua SMTP + Slack, và expose 4 REST endpoints cho analyst / PM query dữ liệu.

## Acceptance criteria

### REST endpoints
- [x] `GET /v1/reports/daily?date=YYYY-MM-DD` đọc `analytics.daily_summary`, trả JSON đúng shape.
- [x] `GET /v1/reports/daily?preview=true&date=...` render không gửi, trả cùng shape.
- [x] `GET /v1/tickers/:ticker/ohlcv?from=&to=` với validate range ≤ 365 ngày.
- [x] `GET /v1/market/summary?date=...` trả raw row.
- [x] Auth middleware verify `Authorization: Bearer` qua `api.api_keys` (hash SHA-256), cập nhật `last_used_at`.
- [x] Error handler trả `{ error: { code, message, details? } }` với các code của [api.md](../api.md#error-codes).

### Event consumer
- [x] Consumer group `api-server` trên stream `events:market.aggregation`.
- [x] Dedup qua `api.report_send_log` unique `(date, channel, recipient)`.
- [x] Handler: nhận event → load `daily_summary` → render → dispatch → ghi audit.

### Renderer
- [x] HTML template Handlebars, responsive cho Gmail / Outlook.
- [x] Plain text fallback.
- [x] Preview mode: render nhưng không gọi dispatcher.
- [x] Convert timestamp sang `Asia/Ho_Chi_Minh` tại layer render.

### Dispatcher
- [x] SMTP send tới list `investment-team@`, timeout 30s, retry 3× qua BullMQ queue.
- [x] Slack webhook POST tới channel `#market-daily` với text rút gọn + link.
- [ ] Bounce handling: parse SMTP bounce (hard/soft), disable địa chỉ hard bounce, retry có backoff cho soft bounce. **(còn pending — owner @huy, ETA 2026-05-10)**
- [ ] Metric `report_send_duration_seconds` histogram phân biệt `channel`.

### CLI
- [x] `api-server send-report --date YYYY-MM-DD [--dry-run]`.
- [x] `api-server issue-key --client <name>` (in key raw 1 lần, lưu hash).
- [ ] `api-server revoke-key --client <name>` (set `revoked_at`). **(pending)**

### Testing
- [x] Unit test renderer với fixture `daily_summary`.
- [x] Integration test endpoints với DB test.
- [ ] E2E test: publish event → verify email MailHog + Slack webhook mock. **(pending)**
- [ ] Coverage ≥ 70%. **(hiện 64%)**

## Dependencies

- TASK-001 (done).
- `analytics.daily_summary` schema ổn định (owned by aggregator).

## Blocked by / Related

- Bounce handling phụ thuộc vào SMTP provider API (đang chọn giữa Mailgun vs SES).

## Out of scope

- Per-API-key rate limiting (backlog, task riêng).
- Dashboard UI (phase 2, không thuộc phạm vi service này).
- Customized alert theo user (phase 3).

## Notes

- Fixture JSON daily_summary đặt ở `test/fixtures/daily_summary/*.json`.
- Slack webhook URL load từ env `SLACK_WEBHOOK_URL`, redact khi log.
- Đang track bounce handling trong sub-ticket DATA-217.
