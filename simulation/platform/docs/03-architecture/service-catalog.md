---
id: CAT-001
title: Service Catalog
type: service-catalog
status: approved
owner: tech-lead
created: 2026-04-23
updated: 2026-04-23
related: [system-overview.md]
---

# Service Catalog

Danh sách canonical các service của hệ thống. **Mọi service mới phải được thêm vào đây trước khi code.**

## Services

| ID | Name | Purpose | Owner | Repo | Docs |
|---|---|---|---|---|---|
| SVC-crawler | crawler | Crawl OHLCV từ nguồn external, lưu raw data | data-platform-team | gitlab.com/acme/crawler | [service.md](../../../services/crawler/docs/service.md) |
| SVC-aggregator | aggregator | Tính toán tổng hợp thị trường theo ngày | data-platform-team | gitlab.com/acme/aggregator | [service.md](../../../services/aggregator/docs/service.md) |
| SVC-api-server | api-server | API query + phát hành daily report | data-platform-team | gitlab.com/acme/api-server | [service.md](../../../services/api-server/docs/service.md) |

## Criticality matrix

| Service | Criticality | Why |
|---|---|---|
| crawler | high | Không có crawler, không có dữ liệu. |
| aggregator | high | Không có aggregation, không có báo cáo. |
| api-server | high | User-facing: email, Slack, API. |

## Ownership

Phase 1: tất cả do `data-platform-team` sở hữu. Khi team tách: aggregator và api-server có thể chuyển sang `analytics-team`.

## Dependencies (đọc chi tiết ở [integration-map](../04-integration/integration-map.md))

```
crawler → aggregator → api-server
(via Redis Streams event bus)
```

## Add-a-service checklist

Khi thêm service mới vào catalog này, bắt buộc:

1. Tạo entry trong bảng Services ở trên.
2. Tạo repo service với layout chuẩn (`docs/service.md`, `docs/api.md`, `docs/database.md`, `docs/runbook.md`).
3. Cập nhật [integration-map](../04-integration/integration-map.md) nếu service kết nối với service khác.
4. Nếu emit event mới: cập nhật [event-catalog](../04-integration/event-catalog.md).
5. Nếu quyết định stack khác chuẩn: viết ADR.
