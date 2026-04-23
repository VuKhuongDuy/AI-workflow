---
id: STACK-001
title: Technology Stack Decisions
type: stack
status: approved
owner: tech-lead
created: 2026-04-23
updated: 2026-04-23
related: [../adr/ADR-001-nodejs-typescript-stack.md, ../adr/ADR-002-postgres-timescaledb.md, ../adr/ADR-003-event-driven-with-redis-streams.md]
---

# Technology Stack

Tóm tắt stack chuẩn cho toàn hệ thống. Mỗi dòng có link tới ADR định nghĩa quyết định.

## Language & runtime

| Layer | Choice | Reason | ADR |
|---|---|---|---|
| Backend language | Node.js 22 LTS + TypeScript | Team đã thạo, ecosystem scraping mạnh, thời gian ra MVP ngắn | [ADR-001](../adr/ADR-001-nodejs-typescript-stack.md) |
| Framework (API) | Fastify | Nhẹ, p95 tốt, validation qua JSON schema | ADR-001 |
| Framework (worker) | BullMQ + cron | Job scheduling ổn định trên Redis | ADR-001 |

## Data

| Layer | Choice | Reason | ADR |
|---|---|---|---|
| Primary DB | Postgres 16 | Relational, đủ mạnh, team biết | [ADR-002](../adr/ADR-002-postgres-timescaledb.md) |
| Time-series | TimescaleDB extension | OHLCV là time-series, compression + query tốt | ADR-002 |
| Cache / queue | Redis 7 | Đơn giản, 1 instance cho cả cache và event bus | [ADR-003](../adr/ADR-003-event-driven-with-redis-streams.md) |

## Messaging

| Layer | Choice | Reason | ADR |
|---|---|---|---|
| Event bus | Redis Streams | Đủ cho phase 1, tránh phức tạp Kafka/NATS | [ADR-003](../adr/ADR-003-event-driven-with-redis-streams.md) |

## Infra

| Layer | Choice | Reason |
|---|---|---|
| Container | Docker | Chuẩn |
| Orchestration | Docker Compose phase 1 | Quy mô nhỏ, 1 VPS |
| Reverse proxy | Nginx | Quen thuộc |
| Secrets | `.env` + mount, vault ở phase 2 | Đủ cho phase 1 |
| CI | GitHub Actions | Free tier đủ |
| Monitoring | Prometheus + Grafana, self-hosted | Budget |
| Logging | Loki | Pair với Grafana |

## Dev tooling standard

- **Package manager:** pnpm
- **Lint:** ESLint + Prettier (configs chuẩn trong repo `config-eslint`)
- **Test:** Vitest
- **Migration:** node-pg-migrate
- **Commit:** Conventional Commits
- **PR hook:** không merge nếu docs/service.md `updated` field cũ hơn code change ngày > 7.

## Explicit non-choices

- **Không dùng Kafka** phase 1 — quá nặng cho quy mô này.
- **Không dùng Kubernetes** phase 1 — 1 VPS đủ.
- **Không dùng NestJS** — overkill cho 3 service nhỏ.
- **Không dùng ORM đầy đủ (Prisma, TypeORM)** — dùng Kysely/query builder. Lý do ở ADR-001.