---
id: INTEG-001
title: Integration Map
type: integration
status: draft
owner: tech-lead
created: {{YYYY-MM-DD}}
updated: {{YYYY-MM-DD}}
related: [event-catalog.md, ../03-architecture/system-overview.md]
---

# Integration Map

**Producer owns the contract.** Service phát event / expose API là người định nghĩa schema.

## Service-to-service relationships

| From | To | Mechanism | Contract | Failure mode |
|---|---|---|---|---|
| {{svc-a}} | {{svc-b}} | {{http\|event\|sql}} | [link](event-catalog.md#event-name) | {{what-happens-on-fail}} |

## External integrations

| Service | External | Protocol | Ownership |
|---|---|---|---|
| {{svc}} | {{external-system}} | {{protocol}} | {{who-owns}} |

## Timeout, retry, idempotency

| Path | Timeout | Retry | Idempotency key |
|---|---|---|---|
| {{path}} | {{duration}} | {{policy}} | {{key}} |

## Shared DB write rule

- {{schema}} **owned by** {{service}}. Các service khác **chỉ đọc**, không viết.

Nguyên tắc: **một bảng có đúng 1 writer**.

## Adding a new integration

1. Xác định producer. Producer viết spec event / API vào doc của mình.
2. Cập nhật bảng trên.
3. Nếu là event mới: thêm vào [event-catalog](event-catalog.md).
4. Test: producer publish → consumer nhận được đúng schema.
