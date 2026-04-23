---
id: SVC-{{service-slug}}
name: {{service-slug}}
title: {{Service Title}}
type: microservice
status: active
health: healthy
owner: {{team}}
repo: {{repo-url}}
stack: [{{tech-1}}, {{tech-2}}]
version: 0.1.0
criticality: medium
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
related:
  - ../../../platform/docs/02-product/features/FEAT-NNN-slug.md
  - ../../../platform/docs/04-integration/integration-map.md
---

# {{Service Title}}

## Overview

<!-- 2-4 câu: service này làm gì, thuộc domain nào, upstream/downstream là ai. -->

- **Purpose:** {{one-line}}
- **Business domain:** {{domain}}
- **Upstream:** {{who-calls-or-feeds-this-service}}
- **Downstream:** {{who-depends-on-this-service}}

## Modules

<!--
  Mỗi module là H3. Bắt buộc có HTML marker <!-- module:<slug> --> ngay dưới H3.
  Mỗi feature là H4, bắt đầu bằng "Feature: ".
  Status của feature phải dùng enum: done | in-progress | planned | blocked | deprecated.
-->

### {{Module A Name}}
<!-- module:{{module-a-slug}} -->
- **Status:** stable
- **Responsibility:** {{what-this-module-owns}}

#### Feature: {{Feature Name}}
- **Status:** planned
- **Description:** {{...}}
- **Input:** {{...}}
- **Output:** {{...}}

### {{Module B Name}}
<!-- module:{{module-b-slug}} -->
- **Status:** stable
- **Responsibility:** {{...}}

#### Feature: {{Feature Name}}
- **Status:** planned

## Integrations

### Depends on (upstream)
- **{{external-or-internal-dep}}** — {{protocol}}, {{purpose}}.

### Provides (downstream)
- **{{what-we-expose}}** — consumer: {{who}}.
- **Event `{{event-name}}`** — schema: [event-catalog](../../../platform/docs/04-integration/event-catalog.md#{{event-name}}).

## Current Status

- **Overall:** healthy
- **Known issues:**
  - {{issue}} ({{tracking-link}}).
- **Planned work (sprint này):**
  - {{item}}
- **Risks:**
  - {{risk}}

## Related docs

- [API](api.md)
- [Database](database.md)
- [Runbook](runbook.md)
- ADRs: [ADR-NNN](adr/ADR-NNN-slug.md).
