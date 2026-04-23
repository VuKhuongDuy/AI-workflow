---
id: RUN-api-server
title: API Server — Runbook
type: runbook
status: active
owner: data-platform-team
service: api-server
created: 2026-04-23
updated: 2026-04-23
---

# API Server — Runbook

Hướng dẫn vận hành khi có sự cố hoặc thao tác định kỳ.

## Healthy state

- Metric `report_send_total{channel="email",status="success"}` tăng 1 mỗi trading day trước 15:30 ICT.
- Metric `report_send_total{channel="slack",status="success"}` tăng 1 mỗi trading day trước 15:30 ICT.
- Metric `event_consumer_lag_seconds{stream="events:market.aggregation"}` dưới 60s.
- `http_request_duration_seconds` p99 dưới 500ms.

## Common alerts

### A1: Báo cáo chưa gửi trước 15:30 ICT

**Symptom:** alert Slack `#ops`: `daily_report_missed_slo`.
**Likely cause:** aggregation chưa xong, event chưa đến, dispatcher lỗi.
**Action:**
1. Check event stream: `redis-cli XRANGE events:market.aggregation - + COUNT 5` — có event hôm nay chưa?
2. Nếu chưa có → lỗi phía `aggregator`, xem runbook aggregator.
3. Nếu đã có → check `api.report_send_log` cho `date = today`. Nếu có row `status=failed` → xem `error`.
4. Manual re-send: `docker exec api-server api-server send-report --date $(TZ=Asia/Ho_Chi_Minh date +%F)`.
5. Nếu cần preview trước: thêm `--dry-run`.

### A2: SMTP failures liên tục

**Symptom:** alert `report_send_total{channel="email",status="failure"} > 3` trong 10 phút.
**Likely cause:** SMTP credential hết hạn, list `investment-team@` sai, SMTP provider down.
**Action:**
1. Check log với `trace_id` của lần fail gần nhất.
2. Verify SMTP creds còn hợp lệ: `docker exec api-server api-server send-report --date $(date +%F) --dry-run` (render phải OK).
3. Thử gửi thủ công qua `swaks` từ container để isolate network.
4. Nếu provider down → fallback: gửi Slack thông báo analyst, retry sau khi SMTP up.
5. Nếu hard bounce cho 1 recipient → tạm disable trong danh sách (manual phase 1, bounce handling chưa xong — xem TASK-002).

### A3: Event consumer lag cao

**Symptom:** alert `event_consumer_lag_seconds > 120`.
**Likely cause:** renderer hoặc dispatcher chậm, DB slow, consumer crash loop.
**Action:**
1. Check pod status: `kubectl get pods -l app=api-server`.
2. Check log error recent. Restart nếu crash loop: `kubectl rollout restart deploy/api-server`.
3. Nếu lag > 5 phút và đang giờ cao điểm → scale replica tạm.
4. Sau khi xử lý, verify consumer group catch up: `redis-cli XINFO GROUPS events:market.aggregation`.

## Periodic ops

### Rotate API key (per client)

```bash
# Revoke key cũ
docker exec api-server api-server revoke-key --client analyst-team

# Cấp key mới (in ra stdout 1 lần, copy gửi client)
docker exec api-server api-server issue-key --client analyst-team
```

Lưu ý: key raw KHÔNG lưu trong DB, chỉ hash. In 1 lần → mất là phải issue lại.

### Manually resend báo cáo

```bash
# Dry-run trước để verify render output
docker exec api-server api-server send-report --date 2026-04-23 --dry-run

# Gửi thật
docker exec api-server api-server send-report --date 2026-04-23
```

Do có unique constraint `uq_report_send (date, channel, recipient)`, nếu đã gửi thành công trước đó thì row bị skip. Muốn gửi lại thật phải xóa row tương ứng trong `api.report_send_log` trước (cân nhắc).

### Rotate SMTP credential

1. Nhận credential mới từ ops.
2. Update secret mount, không đổi code.
3. Restart: `kubectl rollout restart deploy/api-server`.
4. Gửi báo cáo dry-run verify.

## Escalation

- P1 (miss báo cáo 2 ngày liên tiếp): page tech lead @tuan.
- P2 (SMTP fail từng lúc, API latency spike): ticket JIRA queue `DATA-PLATFORM`.
- P3 (API key management issue): assign @nam.
