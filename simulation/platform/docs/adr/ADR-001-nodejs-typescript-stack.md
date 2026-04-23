---
id: ADR-001
title: Use Node.js 22 + TypeScript for backend stack
type: adr
status: accepted
date: 2026-04-24
deciders: [tech-lead, cto]
tags: [stack, backend, language]
---

# ADR-001: Node.js 22 + TypeScript for backend stack

## Context

Chúng ta cần chọn ngôn ngữ và framework backend cho 3 service: `crawler`, `aggregator`, `api-server`. Ràng buộc:

- Team hiện tại: 2 backend engineer, cả hai thạo Node.js và Python ngang nhau, Go ở mức biết.
- Deadline MVP: 6 tuần.
- Workload chính: I/O-bound (crawl, DB read/write, event publish), không CPU-intensive.
- Scraping: cần thư viện parser HTML, browser automation tốt (Playwright).
- Budget: 1 VPS 4 vCPU 8GB RAM phase 1.

## Decision

Dùng **Node.js 22 LTS + TypeScript 5.x** cho cả 3 service, với:

- **Fastify** cho HTTP API (`api-server`).
- **BullMQ** cho scheduled job (`crawler`), **ioredis** cho Redis Streams consumer.
- **Kysely** (query builder) thay vì ORM đầy đủ.
- **pnpm** làm package manager, **Vitest** làm test runner.

## Alternatives considered

### Python + FastAPI + Celery

- Pros: ecosystem phân tích dữ liệu mạnh (pandas), dev nhanh.
- Cons: overhead lớn khi chạy nhiều worker trên 1 VPS; team tạm thạo hơn Node; type system không bằng TS.

### Go + chi + NATS

- Pros: binary nhẹ, chạy nhanh, footprint thấp.
- Cons: team chỉ ở mức biết, timeline 6 tuần rủi ro; scraping library kém hơn JS.

### Java/Kotlin + Spring Boot

- Pros: enterprise-grade.
- Cons: footprint quá lớn cho 1 VPS; team không thạo; boilerplate dày.

## Consequences

### Positive

- Delivery nhanh do team đã thạo.
- Dùng Playwright/Cheerio cho scraping dễ.
- 1 ngôn ngữ cho cả 3 service → share util dễ.

### Negative

- Phân tích dữ liệu phức tạp (phase 2+) có thể cần Python. Chấp nhận đa ngôn ngữ khi đó.
- GC pauses không phù hợp nếu sau này cần low-latency intraday (phase 3).

## Why Kysely thay vì Prisma/TypeORM

- Prisma khóa schema vào DSL riêng, migration đôi khi ngáng.
- TypeORM lịch sử bug metadata + decorator quirks.
- Kysely = type-safe query builder, mỏng, không che SQL, dễ tối ưu khi dữ liệu lớn.