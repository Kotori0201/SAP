# CloudWatch Logs & CloudWatch Agent

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **CloudWatch Logs** | Dịch vụ **thu thập, lưu trữ và truy vấn log** từ dịch vụ AWS, ứng dụng, server. |
| **Log group** | Nhóm log, thường đại diện **một ứng dụng**; nơi đặt retention, mã hóa. |
| **Log stream** | Chuỗi log từ **một nguồn** trong ứng dụng (instance, container, file log). |
| **Metric filter** | Biểu thức lọc log → biến số lần khớp thành **CloudWatch metric** để đặt alarm. |
| **CloudWatch Logs Insights** | Công cụ **truy vấn log** bằng ngôn ngữ query, thêm kết quả vào dashboard. |
| **Subscription filter** | Bộ lọc **stream log real-time/near real-time** tới Lambda, Kinesis Data Streams, Firehose, OpenSearch. |
| **CloudWatch Unified Agent** | Agent cài trên EC2/on-prem gửi **log và metric hệ thống** (RAM, disk, process) lên CloudWatch. |

## Nội dung chính

### Nguồn log

> 📖 **Định nghĩa:** **Log source** là nơi phát sinh log.

- **SDK**, CloudWatch Logs Agent, **CloudWatch Unified Agent**
- **Elastic Beanstalk** (log ứng dụng), **ECS** (container), **Lambda** (log function)
- **VPC Flow Logs**, **API Gateway**, **CloudTrail** (theo filter), **Route 53** (DNS query log)

### Log groups, streams, retention

> 📖 **Định nghĩa:** Xem *Log group* và *Log stream* ở bảng trên.

- **Retention policy**: never expire, 1 ngày… 10 năm
- Mã hóa tùy chọn bằng **KMS**
- Đích gửi log: **S3 (export)**, **Kinesis Data Streams**, **Firehose**, **Lambda**, **OpenSearch**
- 🆕 Log class **Infrequent Access** (rẻ hơn, ít tính năng), **Live Tail**, **data protection** (che dữ liệu nhạy cảm)

### Metric Filter & Insights

> 📖 **Định nghĩa:** Xem bảng trên.

- **Filter expression**: tìm một IP cụ thể, **đếm "ERROR"**…
- **Metric filter → Alarm**
- **Logs Insights**: query log, thêm vào **Dashboard**

### Export sang S3

> 📖 **Định nghĩa:** **`CreateExportTask`** là API xuất log theo khoảng thời gian sang S3.

- Bucket S3 phải mã hóa **SSE-S3 (AES-256)** hoặc **SSE-KMS**
- Log có thể mất **tới 12 giờ** mới export được
- API: **`CreateExportTask`**
- ⚠️ **Không phải real-time / near real-time** → dùng **Subscriptions**

### Subscriptions

> 📖 **Định nghĩa:** Xem *Subscription filter* ở bảng trên.

| Đích | Tốc độ |
|---|---|
| **Lambda (AWS managed) → OpenSearch** | **Real time** |
| **Firehose → S3 / OpenSearch** | **Near real time** |
| **Kinesis Data Streams → Firehose, Flink, EC2, Lambda** | Real time |
| **Lambda (custom)** | Real time |

### Aggregation multi-account & multi-region

> 📖 **Định nghĩa:** **Log destination** là đích nhận log cross-account (gắn với Kinesis/Firehose) có resource policy.

- Subscription filter ở **nhiều account/region** → **Kinesis Data Streams** ở account trung tâm → **Firehose** → **S3**
- Cách mới: **CloudWatch cross-account observability** (monitoring account xem log của source account) 🆕

### CloudWatch Agent + SSM

> 📖 **Định nghĩa:** **SSM Run Command** chạy lệnh/tài liệu một lần trên nhiều instance; **SSM State Manager** đảm bảo instance **luôn ở trạng thái mong muốn**.

- Cài agent bằng **SSM Run Command** (document `AWS-ConfigureAWSPackage`, name `AmazonCloudWatchAgent`)
- Hoặc **SSM State Manager** để duy trì cài đặt (instance mới cũng được cài)
- **Lưu cấu hình agent trong SSM Parameter Store** → agent tải config về

## 🎯 Mẹo thi

- "Đếm lỗi trong log và báo động" → **metric filter → alarm**
- "Query log ad-hoc" → **Logs Insights**
- "Đưa log vào S3 gần real-time" → **subscription → Firehose** (không phải export)
- "Export log cũ sang S3 một lần" → **CreateExportTask** (tới 12 giờ)
- "Gom log nhiều account về một nơi" → subscription → **Kinesis Data Streams** account trung tâm → Firehose → S3
- "Cài và cấu hình CloudWatch Agent cho 1.000 instance" → **SSM Run Command / State Manager + Parameter Store**
