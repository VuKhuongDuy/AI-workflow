---
id: SVC-crawler
name: crawler
title: Crawler Service
type: microservice
status: active
health: healthy
owner: data-platform-team
repo: https://gitlab.com/acme/crawler
stack: [nodejs, typescript, fastify, bullmq, postgres, redis, playwright]
version: 0.1.0
criticality: high
created: 2026-04-23
updated: 2026-04-23
related:
  - ../../../platform/docs/02-product/features/FEAT-001-stock-data-ingestion.md
  - ../../../platform/docs/04-integration/integration-map.md
---

# Crawler Service

## Overview

Service thu thập dữ liệu OHLCV của cổ phiếu Việt Nam từ các nguồn public (VNDirect API là primary, scraping website sàn là fallback). Chạy scheduled job vào 15:00 ICT mỗi trading day, ghi dữ liệu thô vào schema `raw_data`, emit event khi xong.

- **Purpose:** duy nhất đây là service được phép ghi dữ liệu OHLCV gốc vào DB.
- **Business domain:** Ingestion.
- **Upstream:** VNDirect API, HOSE/HNX website.
- **Downstream:** `aggregator` (qua event).

## Modules

### Scheduler
<!-- module:scheduler -->
- **Status:** stable
- **Responsibility:** cron trigger 15:00 ICT trading day; trigger thủ công qua CLI.

#### Feature: Trading calendar
- **Status:** done
- **Description:** đọc calendar HOSE (static file + API check) để biết ngày nào có phiên.
- **Input:** `date`
- **Output:** `boolean isTradingDay`

#### Feature: Daily cron job
- **Status:** done
- **Description:** BullMQ repeat job, cron `0 8 * * 1-5 UTC` (= 15:00 ICT T2–T6).

#### Feature: Manual re-ingest CLI
- **Status:** done
- **Description:** `crawler re-ingest --date YYYY-MM-DD` tái ingestion 1 ngày lịch sử.

### Source adapters
<!-- module:sources -->
- **Status:** stable
- **Responsibility:** abstract nguồn dữ liệu thành interface thống nhất `StockSource`.

#### Feature: VNDirect adapter (primary)
- **Status:** done
- **Input:** `{ date, exchange }`
- **Output:** `OHLCVRecord[]`

#### Feature: HOSE website scraper (fallback)
- **Status:** in-progress
- **Owner:** @huy
- **ETA:** 2026-05-02
- **Notes:** dùng Playwright headless; chạy khi VNDirect fail 3 lần.

#### Feature: HNX website scraper (fallback)
- **Status:** planned

### Writer
<!-- module:writer -->
- **Status:** stable
- **Responsibility:** upsert OHLCV vào `raw_data.ohlcv` (TimescaleDB hypertable), đảm bảo idempotent theo `(ticker, date)`.

#### Feature: Batch upsert
- **Status:** done
- **Description:** `INSERT ... ON CONFLICT (ticker, date) DO UPDATE`. Batch 500 rows.

#### Feature: Ticker catalog sync
- **Status:** done
- **Description:** detect ticker mới listed / delisted và update bảng `raw_data.tickers`.

### Event publisher
<!-- module:events -->
- **Status:** stable
- **Responsibility:** publish event `stock.ingestion.completed` / `stock.ingestion.failed` lên Redis Streams.

#### Feature: Publish success event
- **Status:** done

#### Feature: Publish failure event
- **Status:** done

## Integrations

### Depends on (upstream)
- **VNDirect public API** — HTTPS, timeout 10s, retry 3× exponential backoff.
- **HOSE/HNX websites** — HTTPS scraping qua Playwright, fallback.
- **Postgres `raw_data` schema** — owned by this service.
- **Redis Streams** — publish events.

### Provides (downstream)
- **Event `stock.ingestion.completed`** — consumer: `aggregator`. Schema: [event-catalog](../../../platform/docs/04-integration/event-catalog.md#stockingestioncompleted).
- **Event `stock.ingestion.failed`** — consumer: `aggregator`, ops alerting.
- **Postgres `raw_data.ohlcv` table** — read-only by `aggregator`.
- **CLI `crawler re-ingest`** — dùng bởi ops.

## Current Status

- **Overall:** healthy
- **Known issues:**
  - HOSE fallback scraper chưa đưa lên prod; phụ thuộc hoàn toàn VNDirect (single source of failure). Tracking: [TASK-003](tasks/TASK-003-hose-fallback-scraper.md).
  - Chưa có alert khi crawl chạy quá 10 phút.
- **Planned work (sprint này):**
  - Hoàn thành HOSE fallback.
  - Thêm metric `crawl_duration_seconds` và alert threshold.
- **Risks:**
  - VNDirect API rate limit. Đang giới hạn 10 req/s, chưa bị throttle nhưng cần theo dõi.

## Related docs

- [API](api.md) — CLI + health endpoints.
- [Database](database.md) — schema `raw_data`.
- [Runbook](runbook.md) — vận hành.
- ADRs: [ADR-001](adr/ADR-001-playwright-for-fallback-scraping.md).