---
id: API-{{service-slug}}
title: {{Service Title}} — Interface Contract
type: api
status: active
owner: {{team}}
service: {{service-slug}}
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
---

# {{Service Title}} — Interface Contract

<!-- Ngắn 1 câu: service này expose gì (REST API, CLI, events, internal-only). -->

## HTTP endpoints

| Method | Path | Purpose | Auth |
|---|---|---|---|
| GET | `/healthz` | Liveness | none |
| GET | `/readyz` | Readiness | none |
| GET | `/metrics` | Prometheus | none (internal net) |
| {{method}} | `/v1/{{path}}` | {{purpose}} | {{auth}} |

### `{{method}} /v1/{{path}}`

**Request**
```json
{{example-request-or-query-string}}
```

**Response 200**
```json
{{example-response}}
```

**Errors**
| Code | HTTP | Meaning |
|---|---|---|
| `{{ERROR_CODE}}` | 4xx/5xx | {{when}} |

## CLI

| Command | Purpose |
|---|---|
| `{{bin-name}} {{subcommand}}` | {{purpose}} |

## Events consumed

| Event | Stream | Action |
|---|---|---|
| `{{event-name}}` | `{{stream}}` | {{what-service-does}} |

## Events published

| Event | Stream | When |
|---|---|---|
| `{{event-name}}` | `{{stream}}` | {{trigger}} |

## Metrics exposed

| Metric | Type | Labels |
|---|---|---|
| `{{metric_name}}` | counter \| histogram \| gauge | {{labels}} |
