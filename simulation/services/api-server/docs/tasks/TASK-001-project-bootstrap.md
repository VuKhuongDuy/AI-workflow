---
id: TASK-001
title: Bootstrap api-server service skeleton
type: task
status: done
service: api-server
feature: FEAT-003
assignee: "@nam"
estimate: 1d
created: 2026-04-23
updated: 2026-04-25
---

# TASK-001: Bootstrap api-server service skeleton

## Description

Khởi tạo repo `api-server` với layout chuẩn, chạy được `pnpm dev`, trả 200 ở `/healthz`, và có scaffold cho REST route + auth middleware để TASK-002 build tiếp.

## Acceptance criteria

- [x] `package.json` với các script chuẩn: `dev`, `build`, `start`, `test`, `lint`, `typecheck`.
- [x] TypeScript strict mode, ESLint + Prettier chuẩn team.
- [x] Fastify server boot trên `PORT=3000`, register plugin structure (routes / middleware / errorHandler).
- [x] Endpoint `/healthz`, `/readyz`, `/metrics` (empty Prometheus registry ok).
- [x] Scaffold route group `/v1/*` (stub 501 cho 4 endpoints của FEAT-003 — TASK-002 sẽ implement).
- [x] Auth middleware scaffold: đọc `Authorization: Bearer`, gọi stub `verifyKey()` (TASK-002 wire vào DB).
- [x] Error handler trả format `{ error: { code, message } }`, map code `UNAUTHORIZED`, `BAD_REQUEST`, `INTERNAL_ERROR`.
- [x] Dockerfile + docker-compose local (kèm Postgres + Redis + MailHog cho SMTP dev).
- [x] CI workflow (`.github/workflows/ci.yml`): lint + typecheck + test.
- [x] `docs/service.md`, `docs/api.md`, `docs/database.md`, `docs/runbook.md` tồn tại (dù chưa hoàn thiện nội dung).

## Dependencies

- None (task đầu tiên cho service này).
- Schema `analytics.daily_summary` phải tồn tại ở môi trường dev → có sẵn từ aggregator bootstrap.

## Out of scope

- Implement 4 REST endpoints (TASK-002).
- Event consumer + renderer + dispatcher (TASK-002).
- API key management CLI (TASK-002).

## Notes

- Đã commit branch `chore/bootstrap`, merge 2026-04-25.
- MailHog dùng trong dev để test SMTP mà không gửi mail thật.
