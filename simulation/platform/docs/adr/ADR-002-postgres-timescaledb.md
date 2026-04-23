---
id: ADR-002
title: Use Postgres 16 + TimescaleDB for all persistent storage
type: adr
status: accepted
date: 2026-04-24
deciders: [tech-lead]
tags: [stack, database, storage]
---

# ADR-002: Postgres 16 + TimescaleDB for all persistent storage

## Context

Dữ liệu chính của hệ thống là OHLCV time-series — 1,600 ticker × 250 trading day × N năm. Phase 1: ~1.2M rows, thiết kế chịu x10. Cần:

- Query theo `(ticker, date)` hiệu quả cho API lịch sử.
- Aggregate theo ngày / tuần / tháng nhanh.
- Insert batch hiệu suất ổn.
- Không blow up cost.

## Decision

Dùng **Postgres 16** với extension **TimescaleDB 2.x** làm DB duy nhất cho cả 3 service. Chia **schema** theo domain, không chia instance:

- `raw_data` — owned by `crawler`. Hypertable `raw_data.ohlcv` partitioned theo `date`.
- `analytics` — owned by `aggregator`. Regular table + materialized view.
- `api-server` chỉ đọc, không có schema riêng.

Dùng **continuous aggregate** của TimescaleDB cho rollup theo tuần/tháng khi cần (phase 2).

## Alternatives considered

### ClickHouse

- Pros: analytics cực nhanh, compression tuyệt.
- Cons: thêm 1 DB technology khác → team phải học, ops phức tạp; update/delete khó; join hạn chế.

### InfluxDB / QuestDB

- Pros: native time-series.
- Cons: SQL dialect khác, ecosystem Node kém hơn, không mạnh ở truy vấn relational phụ trợ (watchlist, user, report metadata).

### Vanilla Postgres không TimescaleDB

- Pros: đơn giản nhất.
- Cons: partition manual phiền, compression native kém, aggregate rollup phải tự code.

### MongoDB

- Pros: linh hoạt schema.
- Cons: không phù hợp time-series relational; team không thạo ops Mongo.

## Consequences

### Positive

- 1 DB duy nhất → ops đơn giản.
- Dùng SQL chuẩn → team thạo sẵn.
- TimescaleDB open-source (Apache 2) cho feature cần thiết phase 1.

### Negative

- TimescaleDB một số feature advanced (compression, tiered storage) chỉ có bản có phí → phase 1 không dùng.
- Migration sang DB khác nếu sau này cần sẽ cost lớn.

## Ownership rule

Mỗi schema có đúng 1 writer service. Service khác chỉ đọc qua view hoặc qua API của owner.