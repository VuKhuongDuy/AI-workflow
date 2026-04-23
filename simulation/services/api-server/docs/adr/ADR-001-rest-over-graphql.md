---
id: ADR-001
title: Use REST (Fastify + JSON) instead of GraphQL for api-server
type: adr
status: accepted
date: 2026-04-28
deciders: [tech-lead, "@nam"]
service: api-server
tags: [api, interface]
---

# ADR-001 (api-server): REST over GraphQL

## Context

`api-server` cần expose dữ liệu cho analyst + PM scripts (FEAT-003). Yêu cầu phase 1:

- Chỉ 4 endpoint: `/reports/daily`, `/tickers/:ticker/ohlcv`, `/market/summary`, và preview variant.
- Consumer nhỏ: nội bộ đầu tư team + 1-2 PM script.
- Internal only, không expose ra public phase 1.
- Team đã quen Fastify (crawler, aggregator đều dùng).

## Decision

Dùng **REST + JSON** trên **Fastify** cho tất cả endpoint `/v1/*`. Không dùng GraphQL, không dùng tRPC.

- Versioning qua prefix path `/v1`.
- Schema request/response validate bằng JSON Schema (fastify built-in).
- Auth qua header `Authorization: Bearer <api-key>`.

## Alternatives considered

### GraphQL (Apollo Server)

- Pros: client tự chọn field, giảm over-fetching; introspection tốt.
- Cons:
  - Over-engineering cho 4 endpoint với shape cố định.
  - Thêm 1 dependency nặng (Apollo) + learning curve cho team.
  - Caching phức tạp hơn REST (không map thẳng vào HTTP cache).
  - Rate-limit per-query khó hơn per-route.

### tRPC

- Pros: type-safe end-to-end nếu consumer cũng là TypeScript.
- Cons:
  - Consumer phase 1 là Python script của PM + người gọi qua curl — tRPC mất giá trị.
  - Khóa vào Node ecosystem cho consumer.

### REST + OpenAPI (Express)

- Pros: phổ biến.
- Cons: Fastify nhanh hơn Express 2-3×, built-in JSON Schema validator, team đã dùng ở 2 service khác → consistency.

## Consequences

### Positive

- Đơn giản, predictable; analyst / PM dễ gọi qua curl / Python requests.
- Cache được ở reverse proxy layer (Cloudflare / nginx) theo URL + query.
- Consistent stack với `crawler` + `aggregator`.
- OpenAPI spec generate từ JSON Schema → doc tự động.

### Negative

- Nếu shape response nở rộng ra nhiều biến thể → có thể over-fetching. Phase 1 không có dấu hiệu đó.
- Không query lồng nhau 1 request như GraphQL; nếu tương lai cần, phải gọi nhiều endpoint.

## Mitigation

- Review lại quyết định khi số endpoint > 15 hoặc có consumer ngoài team với yêu cầu flexible query.
- Giữ response shape ổn định, thay đổi breaking → bump `/v2`.
