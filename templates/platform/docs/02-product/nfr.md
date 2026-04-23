---
id: NFR-001
title: Non-Functional Requirements
type: nfr
status: draft
owner: tech-lead
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
related: [../01-business/brd.md]
---

# Non-Functional Requirements

## Performance

| Requirement | Target | Measurement |
|---|---|---|
| {{name}} | {{target}} | {{how-to-measure}} |

## Scalability

- **Data volume:** {{expected}} phase 1, thiết kế chịu ×N.
- **Concurrent users:** phase 1 ≤ N, thiết kế ≤ M.
- **Throughput:** {{rps-or-batch-size}}.

## Availability

- **SLO:** {{uptime-target}}.
- **RPO:** {{data-loss-tolerance}}.
- **RTO:** {{recovery-time}}.

## Security

- **Auth:** {{scheme}}.
- **Secrets:** {{where-stored}}.
- **Data:** PII? Encryption at rest / in transit?
- **Network:** {{private-vs-public}}.

## Observability

- **Logging:** {{format-level}}.
- **Metrics:** {{standard}}.
- **Alerting:** thresholds & channel.

## Compliance

- {{legal-or-regulatory-requirement}}

## Maintainability

- Test coverage ≥ {{pct}}%.
- PR không merge nếu thiếu doc update.
- Service có thể deploy độc lập.

## Cost

- Infra budget phase 1: **≤ {{amount}} / {{period}}**.
