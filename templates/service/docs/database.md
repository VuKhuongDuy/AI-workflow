---
id: DB-{{service-slug}}
title: {{Service Title}} — Database Schema
type: database
status: active
owner: {{team}}
service: {{service-slug}}
schema: {{pg-schema-name}}
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
---

# {{Service Title}} — Database Schema `{{pg-schema-name}}`

**Owner:** `{{service-slug}}`. **Writers:** only `{{service-slug}}`. **Readers:** {{other-services}}.

<!-- Nếu service không có DB riêng → state explicit ở đầu file và bỏ section bảng. -->

## Tables

### `{{schema}}.{{table-name}}`

{{short-purpose}}

| Column | Type | Nullable | Notes |
|---|---|---|---|
| {{col}} | {{type}} | yes/no | {{note}} |

PK: `({{cols}})`.
Indexes: `{{index-name}} ({{cols}})`.

## Migrations

- `001_{{name}}.sql` — {{what}}.

Tooling: {{migration-tool}}. {{forward-only-or-rollback-policy}}.

## Retention

- `{{table}}`: giữ {{duration}}. {{policy}}.
