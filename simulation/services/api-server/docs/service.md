---
id: SVC-api-server
name: api-server
title: API Server
type: microservice
status: active
health: healthy
owner: data-platform-team
repo: https://gitlab.com/acme/api-server
stack: [nodejs, typescript, fastify, postgres, redis]
version: 0.1.0
criticality: high
created: 2026-04-23
updated: 2026-04-23
related:
  - ../../../platform/docs/02-product/features/FEAT-003-daily-report.md
  - ../../../platform/docs/04-integration/event-catalog.md
  - ../../../platform/docs/04-integration/integration-map.md
---

# API Server

## Overview

Service delivery layer của hệ thống: consume event `market.aggregation.completed`, render báo cáo hàng ngày, phát qua email (SMTP) + Slack, đồng thời expose REST API cho analyst / PM truy vấn dữ liệu lịch sử.

- **Purpose:** đây là service duy nhất trực tiếp tương tác với user (analyst, PM) và external channel (SMTP, Slack).
- **Business domain:** Delivery & Reporting.
- **Upstream:** event `market.aggregation.completed`, schema `analytics` (read), schema `raw_data` (read).
- **Downstream:** SMTP, Slack webhook, API consumers (analyst / PM scripts).

## Modules

### HTTP API
<!-- module:http-api -->
- **Status:** stable
- **Responsibility:** Fastify HTTP server, expose REST v1 endpoints cho analyst / PM; auth qua API key; error handler chuẩn.

#### Feature: `GET /v1/reports/daily`
- **Status:** done
- **Description:** trả về báo cáo đã phát hành theo `date`.
- **Input:** `?date=YYYY-MM-DD`
- **Output:** JSON `{ date, summary, top_gainers, top_losers, ... }`

#### Feature: `GET /v1/reports/daily?preview=true`
- **Status:** done
- **Description:** render báo cáo theo `date` nhưng **không gửi** email/Slack — dùng để tech lead review trước khi phát hành thật.

#### Feature: `GET /v1/tickers/:ticker/ohlcv`
- **Status:** done
- **Description:** truy vấn OHLCV lịch sử của 1 ticker trong khoảng `from..to`. Đọc từ `raw_data.ohlcv`.

#### Feature: `GET /v1/market/summary`
- **Status:** done
- **Description:** raw daily summary (1 row `analytics.daily_summary`) cho ngày chỉ định.

#### Feature: Auth middleware
- **Status:** done
- **Description:** verify header `Authorization: Bearer <api-key>`, hash + lookup `api.api_keys`, cập nhật `last_used_at`.

#### Feature: Error handler
- **Status:** done
- **Description:** chuẩn hóa error response `{ error: { code, message, details? } }`, không leak stack trace.

### Event consumer
<!-- module:event-consumer -->
- **Status:** stable
- **Responsibility:** consume event `market.aggregation.completed` từ Redis Streams, dedupe theo event `id`, trigger render pipeline.

#### Feature: Dedup
- **Status:** done
- **Description:** idempotency guard qua bảng `api.report_send_log` — nếu `date` đã được render & gửi thành công thì skip (trừ khi `preview=true`).

#### Feature: Handler triggers report rendering
- **Status:** done
- **Description:** khi nhận event → gọi renderer → dispatcher → ghi audit row vào `report_send_log`.

### Report renderer
<!-- module:renderer -->
- **Status:** stable
- **Responsibility:** render dữ liệu `daily_summary` ra HTML + plain text, hỗ trợ preview mode.

#### Feature: HTML template
- **Status:** done
- **Description:** template Handlebars, responsive cho Gmail / Outlook; convert timestamp sang `Asia/Ho_Chi_Minh` ở layer này.

#### Feature: Plain text
- **Status:** done
- **Description:** fallback plain text cho client không render HTML.

#### Feature: Preview mode
- **Status:** done
- **Description:** khi `preview=true` thì renderer chạy nhưng dispatcher không gửi ra external.

### Notification dispatchers
<!-- module:dispatchers -->
- **Status:** in-progress
- **Responsibility:** gửi báo cáo qua SMTP (email) và Slack webhook; retry, dedup, log bounce.

#### Feature: SMTP send with retry
- **Status:** done
- **Description:** gửi tới list `investment-team@`, timeout 30s, retry 3× qua queue, idempotency key `(date, recipient)`.

#### Feature: Slack webhook
- **Status:** done
- **Description:** push message rút gọn + link báo cáo đầy đủ vào channel `#market-daily`.

#### Feature: Bounce handling
- **Status:** in-progress
- **Owner:** @huy
- **ETA:** 2026-05-10
- **Notes:** cần parse SMTP bounce (hard/soft), disable địa chỉ hard bounce, retry có backoff cho soft bounce.

## Integrations

### Depends on (upstream)
- **Event `market.aggregation.completed`** — producer: `aggregator`. Schema: [event-catalog](../../../platform/docs/04-integration/event-catalog.md#marketaggregationcompleted).
- **Postgres `analytics.daily_summary`** — read-only, owned by `aggregator`.
- **Postgres `raw_data.ohlcv`** — read-only, owned by `crawler`.
- **SMTP server** — external, gửi email.
- **Slack incoming webhook** — external.

### Provides (downstream)
- **REST API `/v1/*`** — consumer: analyst, PM scripts. Auth API key.
- **Email báo cáo hàng ngày** — tới list `investment-team@`, trước 15:30 ICT.
- **Slack message** — channel `#market-daily`.

## Current Status

- **Overall:** healthy
- **Known issues:**
  - Bounce handling SMTP chưa hoàn thiện; hiện tại hard bounce vẫn retry → noise log. Tracking: [TASK-002](tasks/TASK-002-reports-and-endpoints.md).
  - API rate-limiting hiện là global per-IP; chưa per-API-key. Ticket backlog.
- **Planned work (sprint này):**
  - Hoàn thành bounce handling.
  - Thêm per-key rate limit qua Redis.
- **Risks:**
  - Nếu `aggregator` chậm vượt 15:25 ICT → báo cáo trễ SLA 15:30.

## Related docs

- [API](api.md) — REST + CLI + events + metrics.
- [Database](database.md) — schema `api` (owned) + bảng read-only tham chiếu.
- [Runbook](runbook.md) — vận hành.
- ADRs: [ADR-001](adr/ADR-001-rest-over-graphql.md).
