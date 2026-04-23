---
id: CROSS-001
title: Cross-Cutting Concerns
type: architecture
status: draft
owner: tech-lead
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
---

# Cross-Cutting Concerns

Quy ước áp dụng cho **mọi service**. Không cần lặp lại trong từng service doc.

## Logging

- **Format:** {{json-or-text}}.
- **Fields bắt buộc:** `timestamp`, `level`, `service`, `trace_id`, `msg`.
- **Levels:** `debug | info | warn | error | fatal`.
- **Library:** {{lib}}.
- **Secrets redaction:** {{fields}}.

## Tracing

- **Standard:** {{e.g. OpenTelemetry}}.
- **Trace ID** propagate qua HTTP header `{{header-name}}`, event field `trace_id`.
- **Sample rate:** {{pct}}.

## Metrics

- Mỗi service expose `/metrics` theo Prometheus format.
- **Standard metrics:** {{list}}.

## Health check

- `GET /healthz` — liveness.
- `GET /readyz` — readiness.

## Error handling

- **API error format:** `{ error: { code, message, details? } }`.
- **Error codes:** SNAKE_CASE, stable, trong glossary của service.
- **Never** expose stack trace ra API.

## Event contract

- Event name: `<domain>.<entity>.<action>`.
- Payload: JSON có `schema_version` (semver) và `trace_id`.
- Schema canonical trong [event-catalog](../04-integration/event-catalog.md).

## Auth

- Service-to-service: {{scheme}}.
- Event bus: {{scheme}}.
- External API: {{scheme}}.

## Secrets

- Đọc từ {{env-var-or-vault}}.
- Không log, không commit, không đẩy ra metrics.

## Time

- Mọi timestamp trong DB, event, API dùng **UTC**.
- Chỉ convert sang local timezone ở layer render.

## Versioning

- Service version: semver.
- API version: prefix path `/v1/*`.
- Event schema version: field `schema_version`.
