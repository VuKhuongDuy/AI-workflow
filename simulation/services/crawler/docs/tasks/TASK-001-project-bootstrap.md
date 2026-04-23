---
id: TASK-001
title: Bootstrap crawler service skeleton
type: task
status: done
service: crawler
feature: FEAT-001
assignee: "@huy"
estimate: 1d
created: 2026-04-23
updated: 2026-04-25
---

# TASK-001: Bootstrap crawler service skeleton

## Description

Khởi tạo repo `crawler` với layout chuẩn, chạy được lệnh `pnpm dev` và trả về 200 ở `/healthz`.

## Acceptance criteria

- [x] `package.json` với các script chuẩn: `dev`, `build`, `start`, `test`, `lint`, `typecheck`.
- [x] TypeScript strict mode, ESLint + Prettier chuẩn team.
- [x] Fastify server boot trên `PORT=3000`.
- [x] Endpoint `/healthz`, `/readyz`, `/metrics` (empty Prometheus registry ok).
- [x] Dockerfile + docker-compose local (kèm Postgres + Redis).
- [x] CI workflow (`.github/workflows/ci.yml`): lint + typecheck + test.
- [x] `docs/service.md`, `docs/api.md`, `docs/database.md`, `docs/runbook.md` tồn tại (dù chưa hoàn thiện nội dung).

## Dependencies

- None (task đầu tiên).

## Out of scope

- Implement crawl logic (TASK-002).
- Ticker catalog (TASK-002).

## Notes

- Đã commit branch `chore/bootstrap`, merge 2026-04-25.