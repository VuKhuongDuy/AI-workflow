# Simulation — Stock Data Reporting System

Mô phỏng đầy đủ một flow chuẩn từ **ý tưởng CEO → code task**, dùng ví dụ:

> "Tôi muốn 1 hệ thống backend tự động crawl dữ liệu chứng khoán Việt Nam,
> tổng hợp và gửi báo cáo hàng ngày cho đội đầu tư."

## Cấu trúc

```
simulation/
├── platform/           # Repo system-wide: docs chung cho cả hệ thống
│   └── docs/
│       ├── 01-business/      # BRD, glossary, stakeholders
│       ├── 02-product/       # Feature specs, NFR, roadmap
│       ├── 03-architecture/  # System overview, service catalog, stack
│       ├── 04-integration/   # Integration map, event catalog
│       └── adr/              # Top-level ADRs (system-wide)
└── services/
    ├── crawler/        # Repo microservice (mỗi service 1 repo riêng)
    ├── aggregator/
    └── api-server/
```

Mỗi service có layout giống nhau:

```
services/<name>/docs/
├── service.md     # ★ File Project-Monitor parse chính
├── api.md         # API contract
├── database.md    # DB schema
├── runbook.md     # Vận hành
├── tasks/         # Task-level docs
└── adr/           # Service-level ADRs
```

## Đọc theo thứ tự của flow

1. [BRD](platform/docs/01-business/brd.md) — xuất phát từ ý tưởng CEO
2. [Glossary](platform/docs/01-business/glossary.md) và [Stakeholders](platform/docs/01-business/stakeholders.md)
3. [Feature specs](platform/docs/02-product/features/) + [NFR](platform/docs/02-product/nfr.md) + [Roadmap](platform/docs/02-product/roadmap.md)
4. [System Overview](platform/docs/03-architecture/system-overview.md) → [Service Catalog](platform/docs/03-architecture/service-catalog.md) → [Stack Decisions](platform/docs/03-architecture/stack-decisions.md)
5. [Integration Map](platform/docs/04-integration/integration-map.md) + [Event Catalog](platform/docs/04-integration/event-catalog.md)
6. Top-level ADRs: [ADR-001](platform/docs/adr/ADR-001-nodejs-typescript-stack.md), [ADR-002](platform/docs/adr/ADR-002-postgres-timescaledb.md), [ADR-003](platform/docs/adr/ADR-003-event-driven-with-redis-streams.md)
7. Service-level docs: [crawler](services/crawler/docs/service.md), [aggregator](services/aggregator/docs/service.md), [api-server](services/api-server/docs/service.md)

## Quy ước dùng chung cho mọi file

- **Frontmatter YAML** bắt buộc với các field chuẩn: `id`, `title`, `type`, `status`, `owner`, `created`, `updated`.
- **Heading convention** cố định theo loại doc (xem từng template).
- **Status enum** dùng chung: `draft | review | approved | active | deprecated` cho docs; riêng ADR dùng `proposed | accepted | deprecated | superseded`.
- **ID format**: `FEAT-NNN`, `ADR-NNN`, `TASK-NNN`, `SVC-<name>`, `EVT-<name>`.
- **Link nội bộ**: dùng relative path để không vỡ khi clone.