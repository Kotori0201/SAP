# Amazon SNS (Simple Notification Service)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon SNS** | Dịch vụ **pub/sub** managed: producer gửi message vào **topic**, SNS **đẩy (push)** bản sao tới mọi **subscriber**. |
| **Pub/Sub** | Mô hình *publish/subscribe*: bên gửi không biết bên nhận, mọi subscriber của topic đều nhận message. |
| **Topic** | Kênh logic để publish message. |
| **Subscription** | Đăng ký một endpoint (SQS, Lambda, Firehose, HTTP/S, email, SMS, mobile push) nhận message từ topic. |
| **Fan-out** | Mẫu **SNS → nhiều SQS**: publish một lần, nhiều queue nhận để xử lý độc lập. |
| **Filter policy** | Chính sách JSON trên subscription để **chỉ nhận message khớp điều kiện** (theo attribute hoặc body). |
| **Delivery policy** | Quy tắc **retry** khi giao message tới subscriber thất bại. |
| **SNS FIFO topic** | Topic giữ **thứ tự** và **khử trùng lặp**, giống SQS FIFO. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** **Event producer** là thành phần phát sự kiện; **event receiver** là thành phần nhận.

- Gửi **một message tới nhiều bên nhận** (thay vì tích hợp trực tiếp từng service)
- Producer chỉ gửi tới **một topic**; **bao nhiêu subscriber cũng được**
- Mỗi subscriber nhận **mọi message** (trừ khi có **filter**)
- Tối đa **12.500.000 subscription/topic**, **100.000 topic** (soft limit)
- Subscriber: **SQS, Lambda, Kinesis Data Firehose, HTTP(S), SMS & mobile push, Email**

### Tích hợp với dịch vụ AWS

> 📖 **Định nghĩa:** **Notification** là thông báo do dịch vụ AWS tự gửi khi có sự kiện.

Nhiều dịch vụ gửi thẳng tới SNS: **CloudWatch Alarms, AWS Budgets, Lambda, ASG notifications, S3 events, DynamoDB, CloudFormation (state changes), DMS, RDS Events**…

### Cách publish

> 📖 **Định nghĩa:** **Platform endpoint** là định danh một thiết bị di động trên dịch vụ push (APNS, FCM…).

- **Topic Publish** (SDK): tạo topic → tạo subscription → publish vào topic
- **Direct Publish** (mobile SDK): tạo platform application → tạo platform endpoint → publish tới endpoint (Google FCM/GCM, Apple APNS, Amazon ADM…)

### Bảo mật

> 📖 **Định nghĩa:** **SNS access policy** là resource-based policy của topic (giống S3 bucket policy).

- **Mã hóa**: in-flight (**HTTPS API**), at-rest (**KMS**), client-side (tùy chọn)
- **Access control**: **IAM policy** cho SNS API
- **SNS Access Policy**: cho **cross-account** publish/subscribe; cho **dịch vụ khác (S3…)** ghi vào topic

### Fan-out: SNS + SQS

> 📖 **Định nghĩa:** Xem *Fan-out* ở bảng trên.

- Push **một lần** vào SNS → **mọi SQS queue** subscriber đều nhận
- **Tách rời hoàn toàn**, **không mất dữ liệu**
- SQS cho phép: **lưu bền**, **xử lý trễ**, **retry**
- Thêm SQS subscriber **về sau** được
- ⚠️ **SQS queue access policy** phải cho phép SNS ghi
- Hỗ trợ **cross-region**: SQS queue ở region khác

### Ứng dụng: S3 event tới nhiều queue

> 📖 **Định nghĩa:** **S3 event rule** là cấu hình event notification theo loại sự kiện + prefix/suffix.

- Với **cùng** loại event (vd object create) + **cùng prefix** (vd `images/`) chỉ có **một** S3 event rule
- Muốn gửi cùng event tới **nhiều SQS** → **S3 → SNS → fan-out** (hoặc dùng **EventBridge**)

### Ứng dụng: SNS → S3 qua Firehose

> 📖 **Định nghĩa:** **Kinesis Data Firehose** là dịch vụ nạp dữ liệu streaming managed vào S3, Redshift, OpenSearch…

- SNS → **Kinesis Data Firehose** → **S3** (hoặc đích khác của Firehose) → lưu trữ/phân tích message

### SNS FIFO Topic

> 📖 **Định nghĩa:** Xem *SNS FIFO topic* ở bảng trên.

- **Thứ tự** theo **Message Group ID**
- **Dedup** bằng Deduplication ID hoặc **content-based deduplication**
- Subscriber: **SQS Standard và FIFO** (🆕 và nhiều đích khác)
- Throughput giới hạn (như SQS FIFO)
- **Fan-out + thứ tự + dedup** → **SNS FIFO + SQS FIFO**

### Message Filtering

> 📖 **Định nghĩa:** Xem *Filter policy* ở bảng trên.

- **JSON policy** lọc message gửi tới subscription
- Subscription **không có filter → nhận mọi message**
- Ví dụ: topic đơn hàng → queue "Placed" (`State: Placed`), queue "Cancelled", email "Cancelled", queue "Declined", queue "All"

### Message Delivery Retries

> 📖 **Định nghĩa:** **Exponential backoff** là tăng dần khoảng chờ giữa các lần retry.

| Loại endpoint | Ví dụ | Tổng số lần thử |
|---|---|---|
| **AWS managed** | **Firehose, Lambda, SQS** | **100.015 lần, trong ~23 ngày** (3 lần ngay, 2 lần cách 1s, 10 lần backoff 1–20s, 100.000 lần cách 20s) |
| **Customer managed** | **HTTP/S, SMTP, SMS, mobile push** | **50 lần, trong ~6 giờ** |

- **Custom delivery policy**: **chỉ HTTP/S** tùy chỉnh được

### Dead Letter Queues

> 📖 **Định nghĩa:** **Redrive policy (SNS)** gắn DLQ vào subscription.

- Hết delivery policy → message **bị bỏ** trừ khi có **DLQ**
- DLQ là **SQS** hoặc **SQS FIFO** (cho SNS FIFO)
- DLQ gắn vào **subscription** (không phải topic)

## 🎯 Mẹo thi

- "Một sự kiện → nhiều hệ thống xử lý độc lập, không mất dữ liệu" → **SNS + SQS fan-out**
- "Cùng S3 event + prefix tới nhiều queue" → **S3 → SNS → SQS** (hoặc EventBridge)
- "Fan-out + thứ tự + không trùng" → **SNS FIFO + SQS FIFO**
- "Mỗi subscriber chỉ nhận một loại message" → **filter policy**
- "Lưu toàn bộ message SNS vào S3" → **SNS → Firehose → S3**
- "Message tới HTTP endpoint thất bại bị mất" → **DLQ trên subscription**
- "Tùy chỉnh retry" → chỉ **HTTP/S**
- "Fan-out không nhận được message" → kiểm tra **SQS access policy** cho SNS
