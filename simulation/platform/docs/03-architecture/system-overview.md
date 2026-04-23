---
id: ARCH-001
title: System Overview
type: architecture
status: approved
owner: tech-lead
created: 2026-04-23
updated: 2026-04-23
related: [service-catalog.md, stack-decisions.md, ../04-integration/integration-map.md]
---

# System Overview

## Context (C4 Level 1)

```
       ┌─────────────────────┐          ┌─────────────────────┐
       │  External sources   │          │ Investment team     │
       │  (VNDirect, HOSE,   │          │ (analysts, PMs)     │
       │   HNX websites)     │          └─────────┬───────────┘
       └──────────┬──────────┘                    │
                  │ HTTPS                         │ Email + Slack + API
                  ▼                               ▼
       ┌────────────────────────────────────────────────────┐
       │           Stock Data Reporting System              │
       │                                                    │
       │   [crawler] → [aggregator] → [api-server]          │
       └────────────────────────────────────────────────────┘
```

## Containers (C4 Level 2)

```
                 ┌─────────────────────────────────────────┐
                 │                                         │
   External ────▶│  crawler    ──event──▶ aggregator       │
   sources       │     │                     │             │
                 │     ▼                     ▼             │
                 │   Postgres (raw)       Postgres (agg)   │
                 │                           │             │
                 │                           ▼             │
                 │                      api-server ──▶ Email
                 │                          │        └─▶ Slack
                 │                          └─▶ REST API
                 │                                         │
                 │            Redis Streams (event bus)    │
                 └─────────────────────────────────────────┘
```

## Domain boundaries

- **Ingestion domain** → service `crawler`. Owns raw OHLCV data.
- **Analytics domain** → service `aggregator`. Owns derived/aggregated data.
- **Delivery domain** → service `api-server`. Owns report rendering, API, notification.

Mỗi domain có DB schema riêng (cùng 1 Postgres instance nhưng khác schema) — không cross-read.

## Key decisions (reference)

- [ADR-001](../adr/ADR-001-nodejs-typescript-stack.md) — Node.js + TypeScript.
- [ADR-002](../adr/ADR-002-postgres-timescaledb.md) — Postgres + TimescaleDB extension.
- [ADR-003](../adr/ADR-003-event-driven-with-redis-streams.md) — Redis Streams làm event bus nội bộ.

## Non-functional summary

Xem [NFR](../02-product/nfr.md). Tóm tắt:

- SLO report đúng giờ ≥ 99% trading day.
- Budget infra ≤ $200/tháng → chạy 1 VPS.
- Data residency: giữ trong VN.

## Deployment topology (phase 1)

- 1 VPS, Docker Compose.
- 3 container cho 3 service + 1 Postgres + 1 Redis.
- Nginx reverse proxy cho API.
- Backup Postgres hàng ngày lên object storage.