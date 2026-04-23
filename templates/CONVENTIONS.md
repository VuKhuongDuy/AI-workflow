# Documentation Conventions

**Single source of truth** cho format chuẩn. Project-Monitor parser dựa vào đây. Bất kỳ thay đổi nào ở conventions → cập nhật parser + file này + tất cả template.

## 1. Frontmatter YAML

### 1.1. Fields bắt buộc cho MỌI doc

| Field | Type | Note |
|---|---|---|
| `id` | string | Theo ID format bên dưới |
| `title` | string | Tên người đọc |
| `type` | enum | xem 1.2 |
| `status` | enum | `draft \| review \| approved \| active \| deprecated` |
| `owner` | string | Team hoặc `@handle` |
| `created` | YYYY-MM-DD | |
| `updated` | YYYY-MM-DD | update mỗi lần sửa nội dung |

### 1.2. Enum cho `type`

| Type | Dùng cho |
|---|---|
| `brd` | Business Requirements Document |
| `glossary` | Domain glossary |
| `stakeholder-map` | Stakeholder map |
| `nfr` | Non-Functional Requirements |
| `roadmap` | Product roadmap |
| `feature-spec` | Feature specification |
| `architecture` | System overview, cross-cutting |
| `service-catalog` | Service catalog |
| `stack` | Stack decision summary |
| `integration` | Integration map |
| `event-catalog` | Event catalog |
| `adr` | Architecture Decision Record |
| `microservice` | Service detail (`service.md`) |
| `api` | Interface contract |
| `database` | DB schema doc |
| `runbook` | Operational runbook |
| `task` | Task detail |

### 1.3. Field bổ sung theo type

**service.md (microservice):**
```yaml
name: <slug>           # Khớp folder name
health: healthy | degraded | at-risk | broken
repo: <url>
stack: [list]
version: <semver>
criticality: low | medium | high | critical
related: [list of relative paths]
```

**feature-spec:**
```yaml
priority: p0 | p1 | p2
services: [list of service names impacted]
```

**adr:**
```yaml
date: YYYY-MM-DD
deciders: [list]
tags: [list]
service: <name>        # chỉ với service-level ADR
supersedes: ADR-XXX    # optional
superseded_by: ADR-XXX # optional
# override status enum:
status: proposed | accepted | deprecated | superseded
```

**task:**
```yaml
service: <name>
feature: FEAT-XXX
assignee: "@handle"
estimate: <duration>
depends_on: [list of TASK IDs]
# override status enum:
status: todo | in-progress | done | blocked
```

**api, database, runbook:**
```yaml
service: <name>
```

**database:**
```yaml
schema: <pg-schema-name>
```

## 2. ID format

| Kind | Format | Example |
|---|---|---|
| Service | `SVC-<slug>` | `SVC-crawler` |
| Feature | `FEAT-NNN` | `FEAT-001` |
| Task | `TASK-NNN` | `TASK-012` |
| ADR (system) | `ADR-NNN` | `ADR-003` |
| ADR (service) | `ADR-NNN` trong service folder | (namespace theo folder) |
| Event | `<domain>.<entity>.<action>` | `stock.ingestion.completed` |
| Business doc | `BRD-NNN`, `NFR-NNN`, `ROADMAP-NNN`, `STK-NNN`, `GLOSSARY-NNN` | |

Đánh số tăng dần, không reuse. ID gone = gone.

## 3. Heading convention (ENFORCED bởi parser)

### 3.1. `service.md`

```
# <Service Title>                    (H1 = 1 lần)
## Overview                          (H2, bắt buộc)
## Modules                           (H2, bắt buộc)
### <Module Name>                    (H3 = 1 module)
<!-- module:<slug> -->               (HTML comment marker, bắt buộc)
- **Status:** <enum>
- **Responsibility:** ...
#### Feature: <Feature Name>         (H4 = 1 feature, bắt đầu "Feature: ")
- **Status:** done | in-progress | planned | blocked | deprecated
## Integrations                      (H2, bắt buộc)
### Depends on (upstream)
### Provides (downstream)
## Current Status                    (H2, bắt buộc)
## Related docs                      (H2, optional)
```

### 3.2. Feature spec

```
# Feature: <Name>
## Intent
## User stories
## Acceptance criteria
## Edge cases
## Out of scope
## Impacted services
```

### 3.3. ADR

```
# ADR-NNN: <Title>
## Context
## Decision
## Alternatives considered
## Consequences
### Positive
### Negative
```

### 3.4. Task

```
# TASK-NNN: <Title>
## Description
## Acceptance criteria
## Dependencies
## Out of scope
## Notes
```

### 3.5. BRD

```
# Business Requirements Document — <Name>
## 1. Problem statement
## 2. Business goal
## 3. Success metrics
## 4. Scope
### In-scope
### Out-of-scope
## 5. Constraints
## 6. Assumptions
## 7. Source input
```

## 4. Status enums (cross-system)

| Enum | Values |
|---|---|
| Doc status | `draft \| review \| approved \| active \| deprecated` |
| Service status | `active \| maintenance \| deprecated \| experimental` |
| Service health | `healthy \| degraded \| at-risk \| broken` |
| Feature status | `planned \| in-progress \| done \| blocked \| deprecated` |
| ADR status | `proposed \| accepted \| deprecated \| superseded` |
| Task status | `todo \| in-progress \| done \| blocked` |
| Criticality | `low \| medium \| high \| critical` |
| Priority | `p0 \| p1 \| p2` |

## 5. File naming

- Kebab-case: `stock-data-ingestion.md`.
- ID prefix với doc có ID đánh số: `FEAT-001-stock-data-ingestion.md`.
- File name không đổi sau khi merge (ID là immutable pointer).

## 6. Ownership rule

- Mỗi file có đúng 1 owner.
- Service docs → `services/<name>/docs/` canonical.
- System docs → `platform/docs/` canonical.
- Integration doc → canonical ở **producer**.
- Event schema → canonical ở **producer**, list trong `event-catalog.md`.

## 7. Docs-as-code

- Mọi thay đổi doc qua PR.
- PR code không đi kèm doc update (khi module/feature thay đổi) → không merge.
- Update field `updated` mỗi lần sửa nội dung.

## 8. ADR immutability

- ADR đã `accepted` **không được edit** (ngoài sửa typo).
- Thay đổi quyết định: tạo ADR mới với `supersedes: ADR-XXX` trong frontmatter; ADR cũ đổi sang `status: superseded` + thêm `superseded_by: ADR-YYY`.
