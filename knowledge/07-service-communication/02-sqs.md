# Amazon SQS (Simple Queue Service)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon SQS** | Dịch vụ **hàng đợi message** serverless, fully managed, dùng để **tách rời (decouple)** các thành phần ứng dụng. |
| **Decoupling** | Tách producer và consumer để chúng **không phụ thuộc trực tiếp** về tốc độ, sẵn sàng hay số lượng. |
| **Standard queue** | Hàng đợi throughput gần như không giới hạn, **at-least-once**, **thứ tự best-effort**. |
| **FIFO queue** | Hàng đợi **First-In-First-Out**: giữ **đúng thứ tự** và **exactly-once processing** (khử trùng lặp). |
| **Visibility timeout** | Thời gian message **bị ẩn** khỏi consumer khác sau khi một consumer nhận; hết hạn mà chưa xóa → message **xuất hiện lại**. |
| **DLQ (Dead-Letter Queue)** | Hàng đợi nhận message xử lý **thất bại quá số lần** cho phép (`maxReceiveCount`). |
| **Long polling** | Consumer chờ tới 20 giây cho message đến thay vì trả rỗng ngay → giảm số API call và chi phí. |
| **Idempotency** | Xử lý cùng một message nhiều lần **không tạo hiệu ứng trùng** (vd upsert thay vì insert). |
| **Event source mapping** | Thành phần của Lambda **tự poll** SQS/Kinesis/DynamoDB Streams và gọi function với batch message. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** **Write buffer** là hàng đợi đặt trước DB để hấp thụ đỉnh ghi.

- **Serverless, managed**, tích hợp **IAM**
- Chịu **quy mô cực lớn**, **không cần provision**
- Dùng để **decouple** service
- Message tối đa **1.024 KB (1 MB)** → message lớn hơn dùng **pointer tới S3** (Extended Client Library)
- Consumer: **EC2** (có thể trong ASG – scale theo độ dài queue), **Lambda**
- Làm **write buffer cho DynamoDB** (hoặc RDS)
- Retention mặc định **4 ngày**, tối đa **14 ngày**
- **SQS FIFO**: nhận đúng thứ tự gửi; **300 msg/s không batching, 3.000 msg/s có batching** (🆕 **high-throughput mode** cho FIFO cao hơn nhiều)

### Dead Letter Queue (DLQ)

> 📖 **Định nghĩa:** Xem bảng trên. **`MaximumReceives` (maxReceiveCount)** là số lần message được nhận tối đa trước khi chuyển sang DLQ.

- Consumer **không xử lý xong trong visibility timeout** → message **quay lại queue**
- Đặt ngưỡng số lần quay lại; vượt **MaximumReceives** → vào **DLQ**
- Hữu ích để **debug**
- DLQ của **FIFO queue phải là FIFO**; DLQ của **Standard phải là Standard**
- Xử lý message trong DLQ **trước khi hết hạn** → đặt retention DLQ **14 ngày**

### Redrive to Source

> 📖 **Định nghĩa:** **Redrive** là đưa message từ DLQ **trở lại** queue nguồn (hoặc queue khác) để xử lý lại.

- Kiểm tra & debug message trong DLQ thủ công
- Sửa code xong → **redrive** message từ DLQ về **queue nguồn** (hoặc queue khác) **theo batch**, **không cần viết code**

### Idempotency

> 📖 **Định nghĩa:** Xem bảng trên.

- Message **có thể bị xử lý 2 lần** (lỗi, timeout…) — Standard queue là at-least-once
- Giải pháp: **idempotency ở consumer** — làm cùng việc 2 lần không nhân đôi hiệu ứng
- Ví dụ: consumer EC2 poll batch (**long polling**) → **Insert** vào DynamoDB (không idempotent) **vs** **Upsert/PutItem theo key** (idempotent) → xóa message

### Lambda Event Source Mapping

> 📖 **Định nghĩa:** Xem bảng trên.

- Event source mapping **poll SQS** (long polling)
- **Batch size 1–10** message (Standard có thể tới 10.000 với batch window)
- Khuyến nghị: **visibility timeout của queue = 6 lần timeout Lambda**
- DLQ:
  - Cấu hình **trên SQS queue**, **không phải trên Lambda** (DLQ của Lambda chỉ cho **async invocation**)
  - Hoặc dùng **Lambda destination** cho lỗi
- 🆕 Báo cáo **partial batch failure** (`ReportBatchItemFailures`) để chỉ retry message lỗi

### Request / Response queue

> 📖 **Định nghĩa:** **Request/response pattern** là client gửi yêu cầu vào request queue, worker xử lý và trả kết quả vào response queue (dùng correlation ID).

- **Request queue** → work processor → **Response queue** → client
- Lợi ích: **decoupling, chịu lỗi, cân bằng tải**
- 🆕 **SQS Temporary Queue Client** tạo response queue ảo cho từng client

### Standard vs FIFO

> 📖 **Định nghĩa:** **Message Group ID** nhóm message cần giữ thứ tự với nhau; **Deduplication ID** loại bỏ message trùng trong 5 phút.

| | **Standard** | **FIFO** |
|---|---|---|
| Throughput | **Gần như không giới hạn** | 300/s (3.000 với batching; cao hơn với high-throughput) |
| Thứ tự | Best-effort | **Đảm bảo** (theo Message Group ID) |
| Giao | **At-least-once** (có thể trùng) | **Exactly-once processing** (dedup 5 phút) |
| Tên queue | Bất kỳ | Phải kết thúc `.fifo` |

## 🎯 Mẹo thi

- "Tách rời producer/consumer, hấp thụ đỉnh" → **SQS**
- "Phải giữ thứ tự, không trùng" → **SQS FIFO** (nhớ giới hạn throughput)
- "Message > 1 MB" → lưu **S3**, gửi **pointer** (Extended Client)
- "Message lỗi liên tục chặn queue" → **DLQ** (`maxReceiveCount`) → sửa → **redrive**
- "Message bị xử lý 2 lần" → **visibility timeout** quá ngắn / thiết kế **idempotent**
- "Lambda + SQS, DLQ đặt ở đâu?" → **trên SQS queue**
- "Lambda timeout 60s, visibility timeout?" → **360s (6x)**
- "Scale EC2 consumer theo tải queue" → ASG + metric **ApproximateNumberOfMessages** / backlog per instance
- "Giảm chi phí poll rỗng" → **long polling**
