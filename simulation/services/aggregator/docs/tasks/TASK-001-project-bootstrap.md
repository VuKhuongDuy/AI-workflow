---
id: TASK-001
title: Bootstrap aggregator service skeleton
type: task
status: done
service: aggregator
feature: FEAT-002
assignee: "@nam"
estimate: 1d
created: 2026-04-23
updated: 2026-04-25
---

# TASK-001: Bootstrap aggregator service skeleton

## Description

Khởi tạo repo `aggregator` với layout chuẩn, boot được service, kết nối Postgres + Redis và có Redis Streams consumer skeleton (chưa handle logic nghiệp vụ).

## Acceptance criteria

- [x] `package.json` với các script chuẩn: `dev`, `build`, `start`, `test`, `lint`, `typecheck`.
- [x] TypeScript strict mode, ESLint + Prettier chuẩn team.
- [x] Fastify server boot trên `PORT=3001`.
- [x] Endpoint `/healthz`, `/readyz` (check Postgres + Redis), `/metrics` (empty Prometheus registry ok).
- [x] Redis Streams consumer skeleton: `XREADGROUP` loop với group `group:aggregator`, stream `events:stock.ingestion`, log message rồi `XACK` (no-op handler).
- [x] Postgres migration runner wire-up (`node-pg-migrate`), chạy migration `001_init_schema.sql`.
- [x] Dockerfile + docker-compose local (share Postgres + Redis với crawler).
- [x] CI workflow (`.github/workflows/ci.yml`): lint + typecheck + test.
- [x] `docs/service.md`, `docs/api.md`, `docs/database.md`, `docs/runbook.md` tồn tại (dù chưa hoàn thiện nội dung).

## Dependencies

- None (task đầu tiên của service).
- Yêu cầu platform Redis + Postgres đã lên theo `docker-compose` chung.

## Out of scope

- Aggregation engine (TASK sau).
- Index OHLC calculation (TASK-002).
- Event publisher `market.aggregation.completed` (TASK sau).

## Notes

- Đã commit branch `chore/bootstrap`, merge 2026-04-25.
- Consumer skeleton hiện chỉ ACK để verify plumbing Redis Streams OK, không xử lý payload.
