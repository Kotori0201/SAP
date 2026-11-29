# ⭐ Tổng kết · Service Communication

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ | Là gì (1 dòng) | Con số phải nhớ | Chọn khi |
|---|---|---|---|
| **Step Functions Standard** | Workflow orchestration dài hạn | **1 năm** · exactly-once · tính theo **state transition** | Quy trình dài, phê duyệt |
| **Step Functions Express** | Workflow ngắn tần suất cao | **5 phút** · **100.000/s** · at-least-once | IoT, stream, microservice |
| **Distributed Map** 🆕 | Map song song quy mô lớn | **10.000** child workflow song song | Xử lý hàng triệu object S3 |
| **SQS Standard** | Queue serverless | Message **1 MB** · retention **4 → 14 ngày** · throughput gần vô hạn | Decouple, buffer |
| **SQS FIFO** | Queue có thứ tự | **300/s · 3.000/s** batching · dedup **5 phút** · tên `.fifo` | Thứ tự, không trùng |
| **SQS DLQ** | Queue cho message lỗi | Retention **14 ngày** · cùng loại queue | Debug, redrive |
| **Amazon MQ** | Broker ActiveMQ/RabbitMQ managed | Multi-AZ active/standby | Migrate app giao thức mở |
| **SNS** | Pub/sub push | **12,5 triệu** sub/topic · **100.000** topic | Một → nhiều |
| **SNS FIFO** | Topic có thứ tự | Throughput như SQS FIFO | Fan-out có thứ tự |
| **SNS retries** | Chính sách giao lại | AWS endpoint **100.015 lần / 23 ngày** · khách hàng **50 lần / 6 giờ** | Hiểu độ bền giao tin |

## 2. So sánh quan trọng

### SQS vs SNS vs Amazon MQ (vs Kinesis – xem Data Engineering)

| | SQS | SNS | Amazon MQ |
|---|---|---|---|
| Mô hình | Queue (**pull**) | Pub/Sub (**push**) | Queue + topic |
| Consumer / message | **Một** | **Tất cả** subscriber | Tùy |
| Lưu bền | Tới 14 ngày | **Không lưu** (giao xong là hết) | Trên broker |
| Giao thức | AWS API | AWS API | **AMQP, MQTT, STOMP, OpenWire, WSS** |
| Scale | Gần vô hạn | Gần vô hạn | Theo instance |

### Standard vs Express (Step Functions)

| | Standard | Express |
|---|---|---|
| Thời gian | 1 năm | 5 phút |
| Ngữ nghĩa | Exactly-once | At-least-once |
| Giá | Theo state transition | Theo execution + thời gian + bộ nhớ |
| Lịch sử | Console + API | CloudWatch Logs |

### SQS Standard vs FIFO

| Standard | FIFO |
|---|---|
| Throughput gần vô hạn | 300 / 3.000 msg/s |
| At-least-once | Exactly-once processing |
| Thứ tự best-effort | Đúng thứ tự (Message Group ID) |

### DLQ: SQS vs SNS vs Lambda

| | SQS DLQ | SNS DLQ | Lambda DLQ |
|---|---|---|---|
| Gắn vào | Queue nguồn | **Subscription** | Function (chỉ **async**) |
| Kích hoạt | Vượt `maxReceiveCount` | Hết delivery policy | Hết 3 lần retry async |

### Orchestration vs Choreography

| Orchestration (Step Functions) | Choreography (SNS / EventBridge) |
|---|---|
| Bộ điều phối trung tâm, thấy toàn bộ luồng | Mỗi service tự phản ứng event |
| Dễ debug, retry tập trung | Lỏng lẻo hơn, dễ mở rộng |

## 3. Tip nhớ nhanh

- 🧠 **"Standard = Sống lâu 1 năm, chạy đúng 1 lần; Express = Ê nhanh 5 phút, có thể lặp"**.
- 🧠 **"Chờ người duyệt = Task Token"** (`.waitForTaskToken`).
- 🧠 **"Chờ ECS/Batch xong = .sync"**.
- 🧠 **"Queue = Kéo (pull), Topic = Đẩy (push)"**.
- 🧠 **"SQS 1 – 4 – 14"**: message 1 MB, retention mặc định 4 ngày, tối đa 14 ngày.
- 🧠 **"FIFO 300 – 3.000"**: không batch – có batch.
- 🧠 **"Visibility timeout = 6 x Lambda timeout"**.
- 🧠 **"DLQ cùng họ"**: FIFO → FIFO, Standard → Standard.
- 🧠 **"Lambda + SQS → DLQ ở SQS"**.
- 🧠 **"Xử lý 2 lần → Idempotent (Upsert)"**.
- 🧠 **"Giao thức lạ (AMQP/MQTT/STOMP) = MQ"**.
- 🧠 **"Fan-out = SNS + SQS"**; nhớ **SQS access policy cho SNS**.
- 🧠 **"Một S3 rule/prefix → muốn nhiều đích thì SNS"**.
- 🧠 **"SNS DLQ gắn Subscription"**; **"Custom retry chỉ HTTP/S"**.
- 🧠 **"AWS endpoint thử 23 ngày, endpoint khách hàng thử 6 giờ"**.
