# 08 · Data Engineering

> Nguồn: Slide Stephane Maarek SAP v38 (trang 478–527) + section *Data Engineering* trên Udemy, có bổ sung cập nhật AWS (🆕). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Cloud-native architecture (serverless data pipelines, lakehouse Lake Formation + Iceberg) · Cost-optimized architecture

## 📖 Định nghĩa tổng quan

- **Streaming:** xử lý dữ liệu liên tục khi nó phát sinh (Kinesis, MSK, Flink).
- **Batch processing:** xử lý dữ liệu theo lô lớn, có điểm bắt đầu và kết thúc (Batch, EMR, Glue).
- **ETL:** trích xuất – biến đổi – nạp dữ liệu.
- **Data lake:** kho dữ liệu thô quy mô lớn trên S3.
- **Data warehouse:** kho dữ liệu có cấu trúc tối ưu cho truy vấn phân tích (Redshift).
- **Lakehouse:** data lake + tính năng warehouse (Iceberg, Lake Formation).
- **BI (Business Intelligence):** trực quan hóa và phân tích dữ liệu cho ra quyết định (QuickSight).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | Kinesis Data Streams, Data Firehose, Managed Flink | [01-kinesis-firehose-flink.md](01-kinesis-firehose-flink.md) |
| 2 | Amazon MSK | [02-msk.md](02-msk.md) |
| 3 | ⛔ AWS Batch | [03-aws-batch.md](03-aws-batch.md) |
| 4 | Amazon EMR | [04-emr.md](04-emr.md) |
| 5 | Glue, Data Catalog & 🆕 Lakehouse (Lake Formation, Iceberg) | [05-glue-va-lakehouse.md](05-glue-va-lakehouse.md) |
| 6 | Amazon Redshift | [06-redshift.md](06-redshift.md) |
| 7 | DocumentDB & Timestream | [07-documentdb-timestream.md](07-documentdb-timestream.md) |
| 8 | Athena & QuickSight | [08-athena-quicksight.md](08-athena-quicksight.md) |
| 9 | Kiến trúc pipeline & so sánh | [09-kien-truc-pipeline-va-so-sanh.md](09-kien-truc-pipeline-va-so-sanh.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

> ⛔ = ngoài phạm vi SAP-C03 (giữ lại để tham khảo, ưu tiên thấp). Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Stream real-time, nhiều consumer, replay | **Kinesis Data Streams** |
| Nạp stream vào S3/Redshift/OpenSearch không code | **Data Firehose** |
| JSON → Parquet trước khi vào S3 | **Firehose format conversion** |
| Phân tích stream real-time (window, aggregate) | **Managed Service for Apache Flink** |
| Giữ thứ tự theo thực thể | **Partition key** |
| Nhiều consumer độ trễ thấp | **Enhanced fan-out** |
| Migrate Kafka, message > 1 MB | **Amazon MSK** |
| Kafka không quản lý capacity | **MSK Serverless** |
| Job dài, runtime tùy ý, container | **AWS Batch** |
| Batch rẻ | **Batch + Spot** |
| Batch trong private subnet lỗi | **NAT / VPC endpoint cho ECS** |
| HPC tightly coupled trong Batch | **Multi-node parallel** + cluster placement group |
| Hadoop/Spark/Hive | **EMR** |
| Dữ liệu EMR còn sau khi tắt cluster | **S3 (EMRFS)** |
| Giảm chi phí EMR | **Task node Spot**, transient cluster |
| ETL serverless | **Glue** |
| Tự phát hiện schema S3 | **Glue Crawler** |
| Schema dùng chung cho Athena/EMR/Spectrum | **Glue Data Catalog** |
| Quyền cấp cột/hàng trên data lake | **Lake Formation** |
| Update/delete/time travel trên S3 | **Apache Iceberg / S3 Tables** 🆕 |
| Data warehouse, SQL phức tạp | **Redshift** |
| Query S3 từ Redshift không load | **Redshift Spectrum** |
| DR Redshift cluster mã hóa KMS | Cross-region snapshot copy + **snapshot copy grant** |
| Query ngắn bị kẹt sau query dài | **WLM** |
| Nhiều user đồng thời | **Concurrency Scaling** |
| COPY phải đi qua VPC | **Enhanced VPC Routing** |
| App MongoDB | **DocumentDB** |
| Dữ liệu IoT theo thời gian | **Timestream** |
| SQL ad-hoc trên S3 serverless | **Athena** |
| Giảm chi phí Athena | **Parquet/ORC + partition + nén + file > 128 MB** |
| SQL qua nhiều nguồn | **Athena Federated Query** |
| Dashboard BI | **QuickSight** |
| Ẩn cột trong dashboard | **QuickSight Enterprise CLS** |
| IoT → báo cáo serverless | **KDS → Firehose → S3 → Athena → QuickSight** |

## Bẫy hay gặp trong đề

- ❌ "Firehose lưu dữ liệu để replay" → **không lưu**; replay là **Kinesis Data Streams**.
- ❌ "Firehose real-time" → **near real-time** (buffer).
- ❌ "Spark/KCL/Flink đọc từ Firehose" → **không**.
- ❌ "Xóa record trong Kinesis" → **không xóa được** tới khi hết hạn.
- ❌ "Giảm partition Kafka" → **chỉ thêm**.
- ❌ "Batch multi-node với Spot" → **không hỗ trợ**.
- ❌ "Lưu dữ liệu lâu dài trên HDFS của EMR" → dùng **S3 (EMRFS)**.
- ❌ "Redshift cho OLTP" → Redshift là **OLAP**.
- ❌ "Redshift Spectrum không cần cluster" → **cần cluster** (Athena mới không cần).
- ❌ "Firehose nén ZIP rồi load Redshift" → chỉ **GZIP**.
- ❌ "User QuickSight là IAM user" → user **riêng của QuickSight**.
- ❌ "Athena cho truy vấn liên tục nặng trên PB dữ liệu" → cân nhắc **Redshift**.
