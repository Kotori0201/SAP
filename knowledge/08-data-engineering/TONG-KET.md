# ⭐ Tổng kết · Data Engineering

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ | Là gì (1 dòng) | Con số phải nhớ | Chọn khi |
|---|---|---|---|
| **Kinesis Data Streams** | Stream real-time có lưu trữ | Shard **1 MB/s in, 2 MB/s out, 1.000 rec/s** · retention **≤ 365 ngày** · ~**200 ms** (EFO ~70 ms) · on-demand **4 MB/s** | Real-time, replay, nhiều consumer |
| **Data Firehose** | Nạp stream managed | Near real-time · buffer size/time · Parquet/ORC chỉ S3 · Redshift chỉ GZIP | Đưa dữ liệu vào S3/Redshift/OpenSearch/Splunk |
| **Managed Flink** | Xử lý stream bằng Flink | Nguồn KDS/MSK, **không Firehose** | Phân tích stream real-time |
| **MSK** | Kafka managed | Message **1 MB mặc định, cấu hình được** · chỉ thêm partition · 3 AZ | Kafka, message lớn |
| **AWS Batch** | Batch job Docker | Không giới hạn thời gian · multi-node **không Spot** | Job dài, HPC, hàng nghìn job |
| **EMR** | Cluster Hadoop/Spark | Master/Core/Task · Task = Spot · HDFS tạm, S3 bền | Big Data framework |
| **Glue** | ETL serverless + catalog | Crawler → Data Catalog | Biến đổi dữ liệu, schema dùng chung |
| **Lake Formation** 🆕 | Quản trị data lake | Quyền **column/row/cell**, tag-based | Phân quyền chi tiết data lake |
| **Redshift** | Data warehouse OLAP | Columnar, MPP · snapshot **8h / 5 GB** · 100+ node | SQL phân tích phức tạp |
| **Redshift Spectrum** | Query S3 từ Redshift | Cần cluster | Kết hợp warehouse + data lake |
| **DocumentDB** | MongoDB managed | 3 AZ · storage +10 GB | Ứng dụng MongoDB |
| **Timestream** | Time series DB | 1/10 chi phí · memory + magnetic tier | IoT, metric theo thời gian |
| **Athena** | SQL serverless trên S3 | **$5/TB quét** · file **> 128 MB** | Ad-hoc query, phân tích log |
| **QuickSight** | BI serverless | SPICE · CLS (Enterprise) · user riêng | Dashboard |

## 2. So sánh quan trọng

### Kinesis Data Streams vs Firehose

| KDS | Firehose |
|---|---|
| Viết code producer/consumer | Fully managed |
| Real-time ~200 ms | Near real-time (buffer) |
| Lưu 1–365 ngày, replay | Không lưu |
| Provisioned / on-demand | Tự scale |

### Kinesis vs MSK

| Kinesis | MSK |
|---|---|
| Shard | Partition |
| Split & merge | Chỉ thêm partition |
| API AWS, serverless | API Kafka chuẩn |
| Retention ≤ 365 ngày | Bao lâu cũng được |

### Batch vs Lambda vs EMR vs Glue (Batch ⛔)

| | Lambda | Batch | EMR | Glue |
|---|---|---|---|---|
| Thời gian | 15 phút | Không giới hạn | Không giới hạn | Không giới hạn |
| Runtime | Giới hạn | Mọi Docker image | Hadoop/Spark/… | Spark/Python |
| Quản lý | Serverless | Managed/unmanaged CE | Cluster (hoặc Serverless) | Serverless |
| Dùng khi | Event ngắn | Job container | Big Data framework | ETL |

### EMR vs Athena vs Redshift

| EMR | Athena | Redshift |
|---|---|---|
| Hive, Spark, framework | SQL đơn giản trên S3 | SQL nâng cao, warehouse |
| Cluster | Serverless | Provisioned/Serverless |
| Spot/OD/RI | $5/TB | Theo node |

### Chọn database "đặc thù"

| Dữ liệu | Chọn |
|---|---|
| JSON/MongoDB | **DocumentDB** |
| Time series | **Timestream** |
| Analytics OLAP | **Redshift** |
| Key-value | DynamoDB |
| Search | OpenSearch |

### So sánh lưu trữ messaging/stream

| | KDS | SQS | SQS FIFO | SNS | DynamoDB | S3 |
|---|---|---|---|---|---|---|
| Retention | 1–365 ngày | 1–14 ngày | 1–14 ngày | Không | Vô hạn/TTL | Vô hạn/lifecycle |
| Thứ tự | Theo shard | Không | Theo group | Không | Không | Không |

## 3. Tip nhớ nhanh

- 🧠 **"Shard 1 – 2 – 1000"**: 1 MB/s vào, 2 MB/s ra, 1.000 record/s.
- 🧠 **"Streams = Store (lưu, replay); Firehose = Fire & forget (đẩy đi, không lưu)"**.
- 🧠 **"Firehose không có người đọc"**: Spark, KCL, Flink đều không đọc từ Firehose.
- 🧠 **"Parquet chỉ S3, Redshift chỉ GZIP"** (Firehose).
- 🧠 **"Flink = Phân tích, Firehose = Phân phối"**.
- 🧠 **"Kafka chỉ tăng, Kinesis tách gộp"** (partition vs shard).
- 🧠 **"Batch = Bất tận thời gian, Lambda = Lẹ 15 phút"**.
- 🧠 **"Multi-node Batch = Cluster placement, không Spot"**.
- 🧠 **"EMR: Master – Core – Task, Task đi Spot"**; **"HDFS = Hết khi tắt, EMRFS = S3 bền"**.
- 🧠 **"Crawler → Catalog → Athena/Spectrum/EMR"**.
- 🧠 **"Lake Formation = phân quyền tới tận ô (cell)"**.
- 🧠 **"Redshift = OLAP, RDS = OLTP"**; **"Spectrum cần cluster, Athena thì không"**.
- 🧠 **"Snapshot Redshift 8 giờ – 5 GB"**; **"KMS cross-region = copy grant"**.
- 🧠 **"WLM = xếp hàng, Concurrency Scaling = thêm làn"**.
- 🧠 **"Athena 5 đô/TB → Parquet + Partition + Nén + File to (> 128 MB)"**.
- 🧠 **"Mongo → DocumentDB, Thời gian → Timestream"**.
- 🧠 **"QuickSight user ≠ IAM user"**.
