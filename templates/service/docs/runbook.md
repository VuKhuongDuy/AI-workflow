---
id: RUN-{{service-slug}}
title: {{Service Title}} — Runbook
type: runbook
status: active
owner: {{team}}
service: {{service-slug}}
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
---

# {{Service Title}} — Runbook

Hướng dẫn vận hành khi có sự cố hoặc thao tác định kỳ.

## Healthy state

<!-- Quan sát được gì khi service khỏe — để alert logic và người trực đều có reference chung. -->

- {{metric-or-signal}} {{expected-range}}.

## Common alerts

### A1: {{Alert Name}}

**Symptom:** {{what-user-sees}}.
**Likely cause:** {{...}}.
**Action:**
1. {{step}}
2. {{step}}

### A2: {{Alert Name}}

**Symptom:** {{...}}
**Likely cause:** {{...}}
**Action:**
1. {{step}}

## Periodic ops

### {{Operation name}} ({{frequency}})

```bash
{{command}}
```

## Escalation

- P1 ({{scenario}}): page {{role-or-person}}.
- P2 ({{scenario}}): ticket {{queue}}.
