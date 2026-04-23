---
id: ROADMAP-001
title: Product Roadmap
type: roadmap
status: approved
owner: product
created: 2026-04-23
updated: 2026-04-23
---

# Product Roadmap

## Phase 1 — MVP (6 tuần, deadline 2026-06-04)

**Goal:** báo cáo hàng ngày tự động, thay thế quy trình thủ công.

| Week | Milestone | Features |
|---|---|---|
| 1 | Spec + Architecture lock | BRD, NFR, ADR-001..003 approved |
| 2–3 | Crawler MVP | [FEAT-001](features/FEAT-001-stock-data-ingestion.md) done |
| 3–4 | Aggregator MVP | [FEAT-002](features/FEAT-002-daily-aggregation.md) done |
| 4–5 | API + Report | [FEAT-003](features/FEAT-003-daily-report.md) done |
| 6 | Integration test + rollout | Báo cáo đầu tiên ra cho đội đầu tư |

## Phase 2 — Enhance (6–12 tuần sau MVP)

- Dashboard UI cho đội đầu tư (không chỉ email).
- Historical back-test API nâng cao.
- Intraday data (5-min candles).

## Phase 3 — Expand

- Derivative + trái phiếu.
- Báo cáo theo ngành (sector report).
- Alert tùy chỉnh theo tiêu chí user.