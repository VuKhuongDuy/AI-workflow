---
id: STK-001
title: Stakeholder Map
type: stakeholder-map
status: active
owner: ba-team
created: 2026-04-23
updated: 2026-04-23
---

# Stakeholder Map

## Deciders (RACI: Accountable)

| Role | Person | Scope of authority |
|---|---|---|
| CEO | @alex | Go/no-go, budget, scope gates |
| Head of Investment | @minh | Ưu tiên nghiệp vụ, định nghĩa "đủ dùng" cho báo cáo |
| Tech Lead | @tuan | Stack, architecture, ADR |

## Doers (RACI: Responsible)

| Role | Person | What they do |
|---|---|---|
| BA | @lan | BRD, feature spec, glossary |
| Backend Eng | @huy, @nam | Implement 3 service |
| QA | @quynh | Acceptance, integration test |
| SRE (part-time) | @hoang | Deploy, monitoring |

## Users

| User | What they get |
|---|---|
| Investment analyst (5 người) | Nhận báo cáo hàng ngày qua email + Slack |
| Portfolio manager (2 người) | Dùng API query dữ liệu lịch sử cho back-test |

## Influencers / Informed

- Compliance officer — review hàng quý xem có scrape sai nguồn gì không.
- Finance — approve budget infra.