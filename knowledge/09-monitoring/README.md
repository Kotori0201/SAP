# 09 · Monitoring

> Nguồn: Slide Stephane Maarek SAP v38 (trang 528–548) + section *Monitoring* trên Udemy, có bổ sung cập nhật AWS (🆕). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Operational excellence & automation (observability, AI/ML monitoring)

## 📖 Định nghĩa tổng quan

- **Monitoring:** theo dõi trạng thái hệ thống bằng metric và cảnh báo.
- **Observability:** hiểu bên trong hệ thống qua **3 trụ cột: metric, log, trace**.
- **Alerting:** gửi thông báo/hành động khi metric vượt ngưỡng.
- **Event-driven automation:** dùng sự kiện để tự động phản ứng (EventBridge → Lambda/SSM).
- **Distributed tracing:** theo dõi một request qua nhiều service (X-Ray).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | CloudWatch Metrics, Alarms, Dashboards, Synthetics | [01-cloudwatch-metrics-alarms-synthetics.md](01-cloudwatch-metrics-alarms-synthetics.md) |
| 2 | CloudWatch Logs & Agent | [02-cloudwatch-logs.md](02-cloudwatch-logs.md) |
| 3 | Amazon EventBridge | [03-eventbridge.md](03-eventbridge.md) |
| 4 | X-Ray & AWS Health (Health Dashboard ⛔) | [04-xray-va-health.md](04-xray-va-health.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

> ⛔ = ngoài phạm vi SAP-C03 (giữ lại để tham khảo, ưu tiên thấp). Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| RAM/disk EC2 | **CloudWatch Agent** |
| Metric mỗi giây | **High-resolution custom metric** |
| Khôi phục EC2 khi hỏng phần cứng | Alarm → **Recover** |
| Phát hiện lỗi web trước khách hàng | **Synthetics Canary** |
| Giao diện trang bị thay đổi | **Visual Monitoring blueprint** |
| Giảm cảnh báo nhiễu | **Composite alarm** |
| Xem metric nhiều account | **Cross-account observability** |
| Đếm ERROR trong log rồi báo | **Metric filter → Alarm** |
| Query log ad-hoc | **Logs Insights** |
| Log → S3 gần real-time | **Subscription → Firehose** |
| Export log cũ | **CreateExportTask** (≤ 12h) |
| Gom log nhiều account/region | Subscription → **KDS trung tâm** → Firehose → S3 |
| Cài agent cho nhiều instance | **SSM Run Command / State Manager + Parameter Store** |
| Cron serverless | **EventBridge Scheduler** |
| Báo khi root đăng nhập | **EventBridge rule → SNS** |
| Gom sự kiện toàn org | **Central event bus + resource policy** |
| Phát lại sự kiện | **Archive & Replay** |
| Tìm service chậm trong microservices | **X-Ray** |
| Sự cố AWS ảnh hưởng tài nguyên của mình | **AWS Health Dashboard** |
| Tự xử lý EC2 bị lên lịch bảo trì | **Health → EventBridge → Lambda** |

## Bẫy hay gặp trong đề

- ❌ "EC2 có metric RAM sẵn" → cần **agent**.
- ❌ "Export log sang S3 là real-time" → tới **12 giờ**; real-time dùng **subscription**.
- ❌ "Health EventBridge lấy sự kiện công khai" → chỉ sự kiện **của account bạn**.
- ❌ "CloudTrail để trace request giữa service" → dùng **X-Ray**.
- ❌ "Detailed monitoring = 1 giây" → **1 phút**; 1 giây là **high-resolution custom metric**.
