# Project Documentation Templates

Blank templates theo flow 7 giai đoạn (BA → Product → Architecture → Service → Task). Copy toàn bộ cây này khi khởi tạo project mới.

## Cách dùng

```bash
# 1. Clone template vào project mới
cp -r templates/platform    /path/to/new-project/platform
cp -r templates/service     /path/to/new-project/services/<service-name>

# 2. Thay placeholder
#   - {{project-name}}, {{service-name}}, {{feature-name}}
#   - {{YYYY-MM-DD}} → ngày thực tế
#   - {{owner}}, {{author}}
#   - {{NNN}} → số ID thực tế (001, 002, ...)

# 3. Rename file cho đúng ID
mv features/FEAT-NNN-feature-slug.md features/FEAT-001-my-feature.md
mv adr/ADR-NNN-decision-slug.md      adr/ADR-001-use-kafka.md
mv tasks/TASK-NNN-task-slug.md       tasks/TASK-001-bootstrap.md
```

## Cây template

```
templates/
├── CONVENTIONS.md                 # ★ Single source of truth cho chuẩn: frontmatter, enum, ID format
├── platform/                      # Copy 1 lần cho cả project
│   └── docs/
│       ├── 01-business/
│       │   ├── brd.md
│       │   ├── glossary.md
│       │   └── stakeholders.md
│       ├── 02-product/
│       │   ├── nfr.md
│       │   ├── roadmap.md
│       │   └── features/
│       │       └── FEAT-NNN-feature-slug.md
│       ├── 03-architecture/
│       │   ├── system-overview.md
│       │   ├── service-catalog.md
│       │   ├── stack-decisions.md
│       │   └── cross-cutting.md
│       ├── 04-integration/
│       │   ├── integration-map.md
│       │   └── event-catalog.md
│       └── adr/
│           └── ADR-NNN-decision-slug.md
└── service/                       # Copy 1 lần / service
    └── docs/
        ├── service.md             # ★ File Project-Monitor parse chính
        ├── api.md
        ├── database.md
        ├── runbook.md
        ├── tasks/
        │   └── TASK-NNN-task-slug.md
        └── adr/
            └── ADR-NNN-decision-slug.md
```

## Nguyên tắc viết

Xem [CONVENTIONS.md](CONVENTIONS.md). Tóm tắt:

- **Frontmatter YAML bắt buộc.** Không có frontmatter = parser reject.
- **Heading convention cố định.** Đừng đổi cấu trúc H1/H2/H3/H4 tùy ý — Project-Monitor dựa vào đó.
- **Status enum cố định.** Dùng đúng giá trị đã định nghĩa, không tự chế.
- **1 doc = 1 owner** trong frontmatter.
- **Relative link** khi reference doc khác.
- **ADR immutable.** Không edit ADR đã `accepted`; nếu sai, tạo ADR mới supersede.
- **Living docs.** `service.md`, `api.md`, `database.md`, `runbook.md`, `system-overview.md` phải update mỗi khi code đổi.

## Full example đã điền

Xem [`../simulation/`](../simulation/) cho ví dụ đầy đủ của 1 hệ thống 3-service (stock data reporting).
