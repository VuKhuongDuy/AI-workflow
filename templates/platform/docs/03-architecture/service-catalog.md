---
id: CAT-001
title: Service Catalog
type: service-catalog
status: draft
owner: tech-lead
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
related: [system-overview.md]
---

# Service Catalog

Danh sách canonical các service. **Mọi service mới phải được thêm vào đây trước khi code.**

## Services

| ID | Name | Purpose | Owner | Repo | Docs |
|---|---|---|---|---|---|
| SVC-{{name}} | {{name}} | {{one-line}} | {{team}} | {{url}} | [service.md](../../../services/{{name}}/docs/service.md) |

## Criticality matrix

| Service | Criticality | Why |
|---|---|---|
| {{name}} | low \| medium \| high \| critical | {{reason}} |

## Ownership

{{ownership-rules}}

## Dependencies

Xem chi tiết ở [integration-map](../04-integration/integration-map.md).

```
<!-- Vẽ ASCII mối quan hệ service → service -->
```

## Add-a-service checklist

1. Tạo entry trong bảng Services ở trên.
2. Tạo repo service với layout chuẩn (`docs/service.md`, `docs/api.md`, `docs/database.md`, `docs/runbook.md`).
3. Cập nhật [integration-map](../04-integration/integration-map.md).
4. Nếu emit event mới: cập nhật [event-catalog](../04-integration/event-catalog.md).
5. Nếu quyết định stack khác chuẩn: viết ADR.
