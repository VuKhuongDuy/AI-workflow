---
id: NFR-001
title: Non-Functional Requirements
type: nfr
status: approved
owner: tech-lead
created: 2026-04-23
updated: 2026-04-23
related: [../01-business/brd.md]
---

# Non-Functional Requirements

## Performance

| Requirement | Target | Measurement |
|---|---|---|
| Crawl latency (1 full session) | ≤ 10 phút | từ 15:00 ICT đến khi data landed |
| Aggregation latency | ≤ 5 phút | sau khi crawl xong |
| Daily report ready | ≤ 15:30 ICT | 99% trading days |
| API p95 latency (historical query) | ≤ 300 ms | Prometheus |

## Scalability

- **Data volume:** ~1,600 ticker × 250 trading days × 3 years = ~1.2M rows OHLCV phase 1. Thiết kế chịu ×10.
- **Concurrent API users:** phase 1 ≤ 10, thiết kế ≤ 100.
- **Crawl throughput:** có thể crawl 2,000 ticker trong 10 phút.

## Availability

- **SLO:** 99% trading days báo cáo ra đúng giờ. Ngoài giờ giao dịch, downtime không tính.
- **RPO:** 1 ngày (chấp nhận mất 1 ngày dữ liệu nếu backup lỗi, vì có thể re-crawl).
- **RTO:** 4 giờ.

## Security

- **Auth cho API nội bộ:** API key per client (phase 1), OAuth/JWT (phase 2).
- **Secrets:** trong env vars + vault, không commit.
- **Data:** không chứa PII. Dữ liệu thị trường đều public.
- **Network:** service-to-service chỉ trong private network.

## Observability

- **Logging:** JSON log, log level chuẩn, trace ID propagate.
- **Metrics:** Prometheus, mỗi service expose `/metrics`.
- **Alerting:** báo Slack khi:
  - Crawl fail ≥ 3 lần liên tiếp.
  - Report không ra sau 16:00 ICT.
  - API p95 > 1s trong 5 phút.

## Compliance

- Chỉ dùng nguồn public hoặc có license.
- Log request crawl để audit source usage.
- Lưu trữ dữ liệu trong VN (theo yêu cầu data residency của khách hàng).

## Maintainability

- Mọi service có test coverage ≥ 70%.
- PR không merge nếu thiếu doc update (enforce qua CI hook).
- Service có thể deploy độc lập (no shared DB migration khóa chéo).

## Cost

- Infra budget phase 1: **≤ $200/tháng**.
- 1 VPS duy nhất (4 vCPU, 8GB RAM, 200GB SSD).