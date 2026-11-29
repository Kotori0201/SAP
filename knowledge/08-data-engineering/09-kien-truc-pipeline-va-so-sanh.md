# Kiến trúc Data Pipeline & So sánh công nghệ

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Data pipeline** | Chuỗi bước đưa dữ liệu từ nguồn qua **ingest → lưu trữ → xử lý → phân tích → trực quan hóa**. |
| **Ingestion** | Bước **thu nhận dữ liệu** vào hệ thống (Kinesis, Firehose, MSK, DMS…). |
| **Real-time layer** | Nhánh xử lý dữ liệu **ngay khi đến** (Kinesis + Flink/Lambda). |
| **Batch layer / Analytics layer** | Nhánh xử lý dữ liệu **theo lô** trên lượng lớn (EMR, Glue, Redshift, Athena). |
| **Immutable / Mutable** | Immutable: dữ liệu ghi xong **không sửa được** (Kinesis, SQS, SNS). Mutable: **sửa được** (DynamoDB, S3). |

## Nội dung chính

### Full Data Engineering Pipeline

> 📖 **Định nghĩa:** Xem *Real-time layer* và *Analytics layer* ở bảng trên.

```mermaid
flowchart LR
  P[Producers] --> KDS[Kinesis Data Streams]
  P --> FH[Data Firehose]
  KDS --> FL[Managed Flink<br/>real-time layer]
  KDS --> EC2[EC2 / Lambda consumer]
  KDS --> FH
  FH --> S3[(S3)]
  FH --> RS[(Redshift)]
  FH --> OS[(OpenSearch)]
  S3 --> EMR[EMR<br/>Hadoop / Spark / Hive]
  S3 --> ATH[Athena<br/>serverless]
  S3 --> SPEC[Redshift Spectrum]
  RS --> QS[QuickSight]
  ATH --> QS
```

- **Analytics layer**: EMR (Hadoop/Spark/Hive), **Data warehousing** (Redshift / Spectrum), **Athena** (serverless), **Visualization** (QuickSight)

### Big Data Ingestion Pipeline (serverless)

> 📖 **Định nghĩa:** **Reporting bucket** là bucket S3 chứa kết quả truy vấn đã xử lý cho báo cáo.

1. **IoT devices** → **Kinesis Data Streams** (real-time)
2. → **Firehose** (tùy chọn **Lambda** biến đổi) → **S3 ingestion bucket** (mỗi ~1 phút)
3. S3 event → **SQS** (tùy chọn) → **Lambda** trigger **Athena** query
4. Kết quả vào **S3 reporting bucket** → **QuickSight** / **Redshift** (không serverless)

### Streaming Architectures – so sánh chi phí

> 📖 **Định nghĩa:** **WCU** là *Write Capacity Unit* của DynamoDB (1 KB/s ghi).

Bài toán: **3.000 message × 1 KB mỗi giây**

| Kiến trúc | Năng lực | Chi phí (tham khảo) | Ghi chú |
|---|---|---|---|
| **Kinesis Data Streams → Lambda** | **3 shard** = 3 MB/s vào | 3 × $0.015/h ≈ **$32,4/tháng** | Muốn ra S3 phải dùng **Firehose** |
| **DynamoDB + Streams → Lambda** | **3.000 WCU** = 3 MB/s | ≈ **$1.450,9/tháng** | Có lưu trữ trong DynamoDB |

→ Streaming thuần: **Kinesis rẻ hơn rất nhiều**.

### Comparison Charts

> 📖 **Định nghĩa:** **Retention** là thời gian dữ liệu được giữ.

| | Kinesis Data Streams | SQS | SQS FIFO | SNS | DynamoDB | S3 |
|---|---|---|---|---|---|---|
| Dữ liệu | Immutable | Immutable | Immutable | Immutable | **Mutable** | **Mutable** |
| Retention | **1–365 ngày** (export S3 qua Firehose) | **1–14 ngày** | 1–14 ngày | **Không lưu** | Vô hạn / **TTL** | Vô hạn / **lifecycle** |
| Thứ tự | **Theo shard** | Không | **Theo group-id** | Không | Không | Không |
| Scale | Provision shard / On-demand | Soft limit | **300 msg/s** (3.000 batch) | Soft limit | **WCU & RCU** | Vô hạn (3.500 PUT, 5.500 GET/prefix) |
| Reader | EC2, Lambda, Firehose, Flink, **KCL (checkpoint)** | EC2, Lambda | EC2, Lambda | HTTP, Lambda, Email, SQS… | **DynamoDB Streams** | SDK, **S3 Events** |
| Độ trễ | KDS **200 ms**, Firehose **~1 phút** | 10–100 ms | 10–100 ms | 10–100 ms | 10–100 ms | 10–100 ms |

### So sánh công nghệ warehousing

> 📖 **Định nghĩa:** **Ad-hoc query** là truy vấn tùy ý, không định trước.

| | **EMR** | **Athena** | **Redshift** |
|---|---|---|---|
| Khi nào | Cần **công cụ Big Data** (Hive, Spark) | **Truy vấn & tổng hợp đơn giản**, dữ liệu **phải nằm trong S3** | **SQL nâng cao**, phải **provision server** |
| Mô hình | Cluster chạy lâu nhiều job (auto-scaling) hoặc **mỗi job một cluster** | **Serverless** | Provisioned (hoặc Serverless) |
| Chi phí | Spot, On-Demand, Reserved | Theo TB quét | Theo node/giờ |
| Dữ liệu | DynamoDB và/hoặc S3; scratch trên **EBS (HDFS)**, lâu dài trên **S3 (EMRFS)** | S3; truy vấn sẵn cho nhiều dịch vụ (cost & billing…) | Load vào cluster; **Spectrum** cho S3 |
| Audit | – | Audit truy vấn qua **CloudTrail** | – |

## 🎯 Mẹo thi

- "IoT → báo cáo, serverless hoàn toàn" → **KDS → Firehose → S3 → Athena → QuickSight**
- "3.000 msg/s streaming, rẻ nhất" → **Kinesis** (không phải DynamoDB Streams)
- "Thứ tự theo nhóm + queue" → **SQS FIFO**; "thứ tự + replay + nhiều consumer" → **Kinesis**
- "Truy vấn Hive/Spark" → **EMR**; "SQL đơn giản trên S3" → **Athena**; "warehouse SQL phức tạp, dùng liên tục" → **Redshift**
