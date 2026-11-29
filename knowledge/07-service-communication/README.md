# 07 · Service Communication

> Nguồn: Slide Stephane Maarek SAP v38 (trang 445–477) + section *Service Communication* trên Udemy, có bổ sung cập nhật AWS (🆕). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Cloud-native architecture (Step Functions workflows, serverless pipelines) · Resilience · Migration

## 📖 Định nghĩa tổng quan

- **Synchronous communication:** service gọi trực tiếp service khác và chờ phản hồi (API call) — dễ bị lỗi dây chuyền khi một bên chậm/lỗi.
- **Asynchronous communication:** giao tiếp qua trung gian (queue, topic, event bus) — producer không chờ consumer.
- **Queue (hàng đợi):** mô hình **pull**, một message được **một consumer** xử lý (SQS).
- **Pub/Sub:** mô hình **push**, một message tới **nhiều subscriber** (SNS).
- **Orchestration:** một bộ điều phối trung tâm quản lý thứ tự các bước (Step Functions).
- **Message broker:** phần mềm trung gian theo giao thức chuẩn mở (Amazon MQ).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | Step Functions (+ 🆕 Distributed Map, HTTP Task) | [01-step-functions.md](01-step-functions.md) |
| 2 | SQS | [02-sqs.md](02-sqs.md) |
| 3 | Amazon MQ | [03-amazon-mq.md](03-amazon-mq.md) |
| 4 | SNS | [04-sns.md](04-sns.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Điều phối nhiều bước có retry, nhánh, song song | **Step Functions** |
| Workflow nhiều ngày, phê duyệt của con người | **Standard** + `.waitForTaskToken` |
| Workflow ngắn, tần suất cực cao, rẻ | **Express** |
| Cần exactly-once | **Standard workflow** |
| API trả kết quả sau khi workflow ngắn chạy xong | **Synchronous Express** |
| Worker on-prem nhận việc từ workflow | **Activity task** |
| Chạy ECS/Batch và chờ hoàn tất | **Optimized integration `.sync`** |
| Xử lý song song hàng triệu object S3 | **Distributed Map** 🆕 |
| Gọi API bên thứ 3 trong workflow | **HTTP Task** 🆕 |
| Cảnh báo workflow lỗi | **EventBridge → SNS** |
| Tách rời service, hấp thụ đỉnh | **SQS** |
| Giữ thứ tự, không trùng | **SQS FIFO** |
| Message > 1 MB | **S3 + pointer** (Extended Client) |
| Message lỗi lặp lại | **DLQ** → sửa → **redrive to source** |
| Message bị xử lý 2 lần | **Idempotent consumer**, chỉnh visibility timeout |
| DLQ khi Lambda đọc SQS | Đặt **trên SQS queue** |
| Visibility timeout cho Lambda consumer | **6x timeout Lambda** |
| Write buffer trước DynamoDB/RDS | **SQS** |
| App dùng AMQP/MQTT/STOMP/JMS, migrate | **Amazon MQ** |
| Migrate IBM MQ / TIBCO / RabbitMQ / ActiveMQ | **Amazon MQ** |
| Một message tới nhiều consumer | **SNS + SQS fan-out** |
| Cùng S3 event tới nhiều queue | **S3 → SNS → SQS** / EventBridge |
| Fan-out + thứ tự + dedup | **SNS FIFO + SQS FIFO** |
| Subscriber chỉ nhận loại message riêng | **SNS filter policy** |
| Lưu message SNS vào S3 | **SNS → Firehose → S3** |
| Message SNS tới HTTP bị mất | **DLQ trên subscription** |

## Bẫy hay gặp trong đề

- ❌ "Express workflow chạy 1 giờ" → tối đa **5 phút**.
- ❌ "Express exactly-once" → **at-least-once**; Standard mới exactly-once.
- ❌ "SQS FIFO throughput không giới hạn" → **300/s (3.000 với batching)** mặc định.
- ❌ "DLQ FIFO cho Standard queue" → phải **cùng loại**.
- ❌ "Đặt DLQ trên Lambda cho SQS trigger" → DLQ Lambda chỉ cho **async**, đặt **trên SQS**.
- ❌ "SQS message 5 MB" → tối đa **1 MB**, dùng S3 pointer.
- ❌ "Amazon MQ scale như SQS" → **không**, chạy trên broker instance.
- ❌ "Nhiều S3 event rule cùng prefix + event type" → chỉ **một** → fan-out qua SNS.
- ❌ "DLQ SNS gắn vào topic" → gắn vào **subscription**.
- ❌ "Custom delivery policy cho SQS/Lambda" → chỉ **HTTP/S**.
