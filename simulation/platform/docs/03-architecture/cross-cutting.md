---
id: CROSS-001
title: Cross-Cutting Concerns
type: architecture
status: approved
owner: tech-lead
created: 2026-04-23
updated: 2026-04-23
---

# Cross-Cutting Concerns

Quy ước áp dụng cho **mọi service**. Không cần lặp lại trong từng service doc.

## Logging

- **Format:** JSON, 1 dòng / record.
- **Fields bắt buộc:** `timestamp`, `level`, `service`, `trace_id`, `msg`.
- **Levels:** `debug | info | warn | error | fatal`.
- **Library:** Pino (Node).
- **Secrets redaction:** redact `password`, `api_key`, `token`, `authorization`.

## Tracing

- **Standard:** OpenTelemetry.
- **Trace ID** propagate qua HTTP header `x-trace-id`, event field `trace_id`.
- **Sample rate:** 10% phase 1, 100% cho error path.

## Metrics

- Mỗi service expose `/metrics` theo Prometheus format.
- **Standard metrics:** `http_requests_total`, `http_request_duration_seconds`, `job_runs_total`, `job_duration_seconds`.
- **Custom metric per service:** định nghĩa trong `service.md`.

## Health check

- Mỗi service expose:
  - `GET /healthz` — liveness (process sống).
  - `GET /readyz` — readiness (connected được DB + Redis).

## Error handling

- **User-facing errors** (API): body `{ error: { code, message, details? } }`.
- **Error codes:** SNAKE_CASE, stable, trong glossary của service.
- **Never** expose stack trace ra API response.

## Event contract

- Event name: `<domain>.<entity>.<action>`, ví dụ `stock.ingestion.completed`.
- Payload: JSON, có `schema_version` (semver) và `trace_id`.
- Publish & consume qua Redis Streams, consumer group per service.
- Schema canonical trong [event-catalog](../04-integration/event-catalog.md).

## Auth (internal)

- Service-to-service: không cần auth (cùng private network).
- Event bus: không auth (Redis trong internal network).
- External API (`api-server`): API key qua `Authorization: Bearer <key>`.

## Secrets

- Đọc từ env var, load qua `dotenv` ở dev, mount secret file ở prod.
- Không log, không commit, không đẩy ra metrics.

## Time

- Mọi timestamp trong DB, event, API dùng **UTC**.
- Chỉ convert sang `Asia/Ho_Chi_Minh` ở layer render (email, UI).
- Trading calendar của HOSE dùng timezone `Asia/Ho_Chi_Minh`.

## Versioning

- Service version: semver trong `package.json` + field `version` của `service.md`.
- API version: prefix path `/v1/*`.
- Event schema version: field `schema_version` trong payload.