---
id: BRD-001
title: Stock Data Reporting System — Business Requirements
type: brd
status: approved
owner: ba-team
created: 2026-04-23
updated: 2026-04-23
related: [glossary.md, stakeholders.md]
---

# Business Requirements Document — Stock Data Reporting System

## 1. Problem statement

Đội đầu tư hiện đang **thu thập dữ liệu thị trường chứng khoán Việt Nam thủ công** từ nhiều nguồn (website sàn, app broker, báo cáo PDF), mỗi sáng mất 1–2 giờ tổng hợp trước khi có thể ra quyết định. Quá trình này:

- Không nhất quán giữa các analyst.
- Dễ sai số khi copy/paste.
- Không có lịch sử dữ liệu gốc để back-test.
- Phụ thuộc vào việc ai đó phải làm thủ công mỗi ngày.

## 2. Business goal

Xây một **hệ thống backend tự động** crawl dữ liệu thị trường, tổng hợp, và phát hành **báo cáo hàng ngày** ngay sau giờ đóng cửa thị trường (15:00 ICT), để đội đầu tư có thông tin chuẩn hóa, kịp thời, có lịch sử để back-test.

## 3. Success metrics

| Metric | Baseline | Target |
|---|---|---|
| Thời gian tạo báo cáo sáng | 60–120 phút thủ công | < 5 phút tự động |
| Số lỗi dữ liệu / tháng | ~5–10 | < 1 |
| Độ sẵn sàng báo cáo lúc 15:30 ICT | 0% | ≥ 99% ngày giao dịch |
| Lịch sử dữ liệu lưu trữ | 0 ngày | ≥ 3 năm rolling |

## 4. Scope

### In-scope

- Crawl dữ liệu giá (OHLCV) của cổ phiếu trên HOSE, HNX, UPCOM.
- Tổng hợp dữ liệu theo ngày: giá mở, đóng, cao, thấp, khối lượng, GTGD, top biến động.
- Phát hành báo cáo hàng ngày qua email + webhook Slack cho đội đầu tư.
- API nội bộ để truy vấn dữ liệu lịch sử.

### Out-of-scope (phase 1)

- Dữ liệu intraday thời gian thực.
- Derivative, trái phiếu, phái sinh.
- Dashboard UI (phase 2).
- Khuyến nghị giao dịch, model dự báo.

## 5. Constraints

- **Legal/compliance:** chỉ crawl nguồn public, không scrape dữ liệu có paywall hoặc vi phạm ToS.
- **Budget:** infra < $200/tháng phase 1.
- **Timeline:** MVP phát hành báo cáo đầu tiên trong 6 tuần.
- **Team:** 2 backend engineer, 1 tech lead, part-time QA.

## 6. Assumptions

- Nguồn dữ liệu primary là VNDirect public API và crawl fallback từ sàn.
- Đội đầu tư có email nội bộ + 1 Slack channel nhận báo cáo.
- Hạ tầng dùng trên 1 VPS duy nhất phase 1, nâng cấp sau.

## 7. CEO's original input (raw)

> "Tôi muốn có 1 hệ thống backend tự động crawl dữ liệu thị trường chứng khoán Việt Nam mỗi ngày, tổng hợp và gửi báo cáo hàng ngày cho team đầu tư."
> — CEO, meeting ngày 2026-04-20