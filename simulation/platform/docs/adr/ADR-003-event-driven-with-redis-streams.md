---
id: ADR-003
title: Use Redis Streams as internal event bus (phase 1)
type: adr
status: accepted
date: 2026-04-24
deciders: [tech-lead]
tags: [stack, messaging, events]
---

# ADR-003: Redis Streams as internal event bus (phase 1)

## Context

Ba service cần giao tiếp bất đồng bộ:

- `crawler` báo cho `aggregator` khi ingestion xong.
- `aggregator` báo cho `api-server` khi aggregation xong.

Tần suất event thấp (vài event / ngày), payload nhỏ (< 1KB), không đòi hỏi exactly-once tuyệt đối. Cần:

- Durable (không mất event khi service restart).
- Consumer group (mỗi event 1 service consume).
- Dễ ops trên 1 VPS.
- Không thêm thành phần mới nếu tránh được.

## Decision

Dùng **Redis 7 Streams** với consumer group cho event bus nội bộ. Redis cũng đã dùng cho BullMQ job queue và cache → tận dụng.

- Mỗi domain event → 1 stream: `events:stock.ingestion`, `events:market.aggregation`.
- Consumer group theo service: `group:aggregator`, `group:api-server`.
- `MAXLEN` 10,000 / stream, auto-trim.
- Idempotency enforced bằng `event.id` ở consumer (lưu processed IDs trong Postgres table `events.processed_events`).

## Alternatives considered

### Kafka

- Pros: tiêu chuẩn công nghiệp, bền vững, scale tốt.
- Cons: quá nặng cho 1 VPS; ops phức tạp (ZK/KRaft, tuning); team chưa thạo; overkill ở quy mô này.

### NATS JetStream

- Pros: nhẹ hơn Kafka, durable.
- Cons: thêm 1 tech mới; chưa cần tính năng advanced của NATS.

### RabbitMQ

- Pros: mature, routing linh hoạt.
- Cons: lại thêm 1 service ops; Streams plugin chưa quen.

### Direct HTTP webhook giữa các service

- Pros: không cần broker.
- Cons: coupling mạnh; retry phức tạp; không durable nếu consumer down.

### Postgres LISTEN/NOTIFY

- Pros: không thêm tech.
- Cons: không durable, consumer offline = miss event.

## Consequences

### Positive

- Không thêm tech mới (Redis đã dùng sẵn).
- Đủ durable, đủ nhanh cho phase 1.
- Consumer group API giống Kafka → migrate sau dễ.

### Negative

- Không có partition / scale ngang như Kafka — nếu workload tăng mạnh sẽ cần migrate.
- Tooling monitoring ít hơn Kafka.

## Exit criteria (khi nào migrate)

Migrate sang Kafka khi:

- Throughput > 10K event/s sustained, hoặc
- Có event cần replay dài hạn (> 30 ngày) ở phase analytics, hoặc
- Có nhu cầu multi-region event bus.