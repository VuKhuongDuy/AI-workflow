---
id: SVC-aggregator
name: aggregator
title: Aggregator Service
type: microservice
status: active
health: healthy
owner: data-platform-team
repo: https://gitlab.com/acme/aggregator
stack: [nodejs, typescript, bullmq, postgres, redis]
version: 0.1.0
criticality: high
created: 2026-04-23
updated: 2026-04-23
related:
  - ../../../platform/docs/02-product/features/FEAT-002-daily-aggregation.md
  - ../../../platform/docs/04-integration/integration-map.md
---

# Aggregator Service

## Overview

Service tính toán tổng hợp thị trường theo ngày. Consume event `stock.ingestion.completed` từ crawler, đọc OHLCV raw, tính các chỉ số tổng hợp (top tăng/giảm, GTGD tổng, index OHLC), ghi vào schema `analytics`, emit event `market.aggregation.completed`.

- **Purpose:** transform raw OHLCV → daily market summary.
- **Business domain:** Analytics.
- **Upstream:** `crawler` (events + raw_data read).
- **Downstream:** `api-server` (events + analytics read).

## Modules

### Event consumer
<!-- module:consumer -->
- **Status:** stable
- **Responsibility:** consume `events:stock.ingestion` stream, group `group:aggregator`.

#### Feature: Handle ingestion.completed
- **Status:** done
- **Description:** on event → enqueue aggregation job cho `date`.

#### Feature: Handle ingestion.failed
- **Status:** done
- **Description:** skip aggregation, log, alert ops.

#### Feature: Dedup processed events
- **Status:** done
- **Description:** lookup `event.id` trong `processed_events`, skip nếu đã xử lý.

### Aggregation engine
<!-- module:engine -->
- **Status:** stable
- **Responsibility:** tính toán các chỉ số từ raw OHLCV.

#### Feature: Market totals
- **Status:** done
- **Description:** tổng volume, tổng GTGD, số ticker active, theo từng exchange.

#### Feature: Top movers
- **Status:** done
- **Description:** top 10 tăng / giảm theo % dựa trên close vs close T-1.

#### Feature: Top liquidity
- **Status:** done
- **Description:** top 10 ticker theo GTGD trong ngày.

#### Feature: Index OHLC
- **Status:** in-progress
- **Owner:** @nam
- **ETA:** 2026-05-05
- **Description:** tính VN-Index / HNX-Index / UPCOM-Index OHLC từ dữ liệu weighted.

### Writer
<!-- module:writer -->
- **Status:** stable
- **Responsibility:** upsert kết quả vào `analytics.daily_summary` (idempotent theo `date`).

### Event publisher
<!-- module:events -->
- **Status:** stable
- **Responsibility:** publish `market.aggregation.completed` khi done.

## Integrations

### Depends on (upstream)
- **Postgres `raw_data.ohlcv` table** — read-only.
- **Event `stock.ingestion.completed`** — consumer.
- **Event `stock.ingestion.failed`** — consumer (skip path).

### Provides (downstream)
- **Postgres `analytics.daily_summary` table** — read-only by `api-server`.
- **Event `market.aggregation.completed`** — consumer: `api-server`.

## Current Status

- **Overall:** healthy
- **Known issues:**
  - Index OHLC calculation đang dev ([TASK-002](tasks/TASK-002-index-calculation.md)). Hiện tại `daily_summary` có field NULL cho index.
  - Performance khi `ticker_count` > 2000 chưa verify.
- **Planned work (sprint này):**
  - Hoàn thành index calculation.
  - Benchmark với 10 năm data giả lập.

## Related docs

- [API](api.md)
- [Database](database.md)
- [Runbook](runbook.md)
- ADRs: [ADR-001](adr/ADR-001-batch-over-streaming.md).