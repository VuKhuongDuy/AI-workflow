---
id: GLOSSARY-001
title: Domain Glossary
type: glossary
status: active
owner: ba-team
created: 2026-04-23
updated: 2026-04-23
---

# Domain Glossary

Thuật ngữ chuẩn dùng xuyên suốt hệ thống. Mọi doc, code, API, event phải dùng đúng term ở đây.

## Trading terms

| Term | Definition |
|---|---|
| **Ticker** | Mã cổ phiếu, 3 ký tự (VN), ví dụ `VNM`, `FPT`, `HPG`. |
| **Exchange** | Sàn giao dịch: `HOSE` (TP.HCM), `HNX` (Hà Nội), `UPCOM`. |
| **Session** | Phiên giao dịch: `ATO` (mở cửa), `continuous` (liên tục), `ATC` (đóng cửa). |
| **OHLCV** | Open / High / Low / Close / Volume — 5 chỉ số giá cơ bản cho 1 khoảng thời gian. |
| **Trading day** | Ngày có phiên giao dịch (không gồm T7, CN, ngày lễ). |
| **GTGD** | Giá trị giao dịch = giá × khối lượng, đơn vị VND. |
| **Reference price** | Giá tham chiếu, dùng tính biên độ dao động ±7% (HOSE). |

## System terms

| Term | Definition |
|---|---|
| **Ingestion** | Quá trình crawl và nạp dữ liệu vào hệ thống (service `crawler`). |
| **Aggregation** | Quá trình tính toán tổng hợp từ dữ liệu thô (service `aggregator`). |
| **Daily report** | Báo cáo gửi sau 15:30 ICT mỗi trading day. |
| **Snapshot** | Bộ dữ liệu tại 1 thời điểm cụ thể, immutable. |

## Status enums (cross-system)

- **Service status:** `active | maintenance | deprecated | experimental`
- **Service health:** `healthy | degraded | at-risk | broken`
- **Feature status:** `planned | in-progress | done | blocked | deprecated`
- **Doc status:** `draft | review | approved | active | deprecated`
- **ADR status:** `proposed | accepted | deprecated | superseded`
- **Task status:** `todo | in-progress | done | blocked`