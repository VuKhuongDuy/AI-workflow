---
id: TASK-002
title: Implement VN-Index / HNX-Index / UPCOM-Index OHLC calculation
type: task
status: in-progress
service: aggregator
feature: FEAT-002
assignee: "@nam"
estimate: 5d
created: 2026-04-26
updated: 2026-04-29
depends_on: [TASK-001]
---

# TASK-002: Index OHLC calculation

## Description

Tính VN-Index, HNX-Index, UPCOM-Index dạng OHLC theo ngày từ dữ liệu ticker weighted, ghi vào cột `vn_index_ohlc` / `hnx_index_ohlc` / `upcom_index_ohlc` của `analytics.daily_summary`. Hiện tại 3 cột này NULL do chưa có module tính.

Index dùng công thức free-float market cap weighted (theo HOSE/HNX definition), với basket ticker + weight lưu trong bảng mới `analytics.index_weights`.

## Acceptance criteria

- [x] Tạo migration `003_index_weights.sql` với bảng `analytics.index_weights (index_code, ticker, weight, effective_date)`.
- [x] Seed weight cho VN-Index (430 ticker HOSE) từ file CSV vendor tháng 04/2026.
- [x] Interface `IndexCalculator`:
  ```ts
  interface IndexCalculator {
    code: 'VN' | 'HNX' | 'UPCOM';
    calculate(date: Date): Promise<{ open: number; high: number; low: number; close: number }>;
  }
  ```
- [x] Implement `VNIndexCalculator` dựa trên weighted close của basket.
- [ ] Implement `HNXIndexCalculator` và `UPCOMIndexCalculator` (đang code).
- [ ] Hook calculator vào aggregation engine — chạy sau top movers, trước writer.
- [ ] Writer ghi 3 cột OHLC vào `daily_summary` (hiện NULL).
- [ ] Fallback: nếu weight table trống cho exchange → set OHLC = NULL, log warn, không fail toàn bộ aggregation.
- [ ] Metric `index_calc_duration_seconds{index_code}` expose.
- [ ] Unit test với fixture 3 ngày, compare kết quả với bảng giá công bố (tolerance ±0.01%).
- [ ] Update `docs/database.md` bỏ note "nullable cho đến TASK-002".
- [ ] Job backfill `aggregator run --date <d> --force` cho 30 ngày trước để fill historical index.

## Dependencies

- TASK-001 (done).
- Vendor weight CSV nhận từ business team — đã có cho VN30/VN-Index, đang chờ HNX30.

## Blocked by / Related

- Chờ file weight HNX30 từ @linh (business) — ETA 2026-05-02.
- Liên quan [ADR-001](../adr/ADR-001-batch-over-streaming.md): calculator chạy trong batch, không stream incremental.

## Out of scope

- Realtime index tick (ngoài scope service này).
- VN30 / HNX30 sub-index (có thể làm ở TASK sau).
- UI hiển thị — thuộc `api-server`.

## Notes

- Công thức: `Index = Σ(price_i × shares_i × free_float_i) / divisor`. Divisor lấy từ bảng `index_weights` cột `divisor` (constant per index).
- Đã verify công thức với 2 ngày mẫu (2026-04-21, 2026-04-22) — lệch ≤ 0.003% so với bảng công bố HOSE.
- ETA giữ 2026-05-05 kể cả nếu HNX weight file trễ — sẽ ship VN-Index trước, HNX/UPCOM bổ sung sau.
