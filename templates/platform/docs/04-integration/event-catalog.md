---
id: EVT-CAT-001
title: Event Catalog
type: event-catalog
status: draft
owner: tech-lead
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
related: [integration-map.md]
---

# Event Catalog

Schema canonical cho mọi event nội bộ. **Producer là authority.**

## Event naming

Format: `<domain>.<entity>.<action>`. Past tense.

## Events

### {{event-name}}

- **Producer:** `{{service-name}}`
- **Consumers:** `{{service-1}}`, `{{service-2}}`
- **Stream / topic:** `{{stream-name}}`
- **Schema version:** {{semver}}

```json
{
  "id": "uuid-v4",
  "event": "{{event-name}}",
  "schema_version": "1.0.0",
  "occurred_at": "ISO8601",
  "trace_id": "<trace-id>",
  "payload": {
    "{{field}}": "{{value}}"
  }
}
```

## Schema evolution rules

- **Additive only** trong minor bump (thêm field optional → 1.1.0).
- **Breaking change** → major bump + giữ song song ≥ N tuần.
- Consumer phải verify `schema_version` compatible trước khi process.
