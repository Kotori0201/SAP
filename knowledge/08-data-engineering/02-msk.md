# Amazon MSK (Managed Streaming for Apache Kafka)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Apache Kafka** | Nền tảng **streaming phân tán mã nguồn mở**: producer ghi vào **topic**, consumer **poll** từ topic; dữ liệu được replicate giữa các **broker**. |
| **Amazon MSK** | Dịch vụ **Kafka fully managed** trên AWS: tạo/cập nhật/xóa cluster, AWS quản lý broker và Zookeeper/KRaft. |
| **Broker** | Server Kafka lưu và phục vụ dữ liệu của các partition. |
| **Topic / Partition** | Topic là kênh dữ liệu; mỗi topic chia thành nhiều **partition** (tương đương shard của Kinesis). |
| **MSK Serverless** | Chế độ chạy Kafka trên MSK **không quản lý capacity**; MSK tự cấp và scale compute, storage. |
| **MSK Connect** | Chạy **Kafka Connect** connector managed để đưa dữ liệu vào/ra Kafka. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** **Zookeeper / KRaft** là thành phần điều phối metadata của cluster Kafka (KRaft là cơ chế mới thay Zookeeper).

- **Thay thế** cho Amazon Kinesis
- Kafka **fully managed**; MSK tạo & quản lý **broker** và **Zookeeper** (hoặc KRaft)
- Triển khai trong **VPC**, **multi-AZ** (tới 3 AZ cho HA)
- **Tự phục hồi** từ các lỗi Kafka phổ biến
- Dữ liệu lưu trên **EBS** **bao lâu tùy ý** (và tiered storage)
- **MSK Serverless**: không quản lý capacity, tự scale compute & storage

### Kafka ở mức tổng quát

> 📖 **Định nghĩa:** **Replication factor** là số bản sao của mỗi partition trên các broker khác nhau.

- **Producer** (code của bạn; nguồn: IoT, RDS, Kinesis…) → **ghi vào topic**
- Dữ liệu **replicate** giữa Broker 1, 2, 3
- **Consumer** (code của bạn) → **poll** từ topic → đích: EMR, S3, SageMaker, Kinesis, RDS…

### Kinesis Data Streams vs MSK

> 📖 **Định nghĩa:** **Shard splitting/merging** là tách/gộp shard để tăng/giảm năng lực Kinesis.

| **Kinesis Data Streams** | **Amazon MSK** |
|---|---|
| Message giới hạn **1 MB** (🆕 nay tới 10 MiB) | **1 MB mặc định**, **cấu hình cao hơn** (vd 10 MB) |
| **Stream với Shard** | **Topic với Partition** |
| **Split & merge shard** | **Chỉ thêm partition** cho topic |
| TLS in-flight | **PLAINTEXT hoặc TLS** in-flight |
| KMS at-rest | KMS at-rest |
| API riêng AWS, serverless | **API Kafka chuẩn**, giữ dữ liệu không giới hạn |

### MSK Consumers

> 📖 **Định nghĩa:** **Glue Streaming ETL** là job ETL chạy liên tục trên Spark Structured Streaming.

- **Managed Service for Apache Flink**
- **AWS Glue Streaming ETL** (Spark Streaming)
- **Lambda** (event source mapping)
- Ứng dụng trên **EC2, ECS, EKS**

## 🎯 Mẹo thi

- "Đang dùng Kafka on-prem, migrate lên AWS" → **MSK**
- "Message > 1 MB, giữ dữ liệu không giới hạn" → **MSK**
- "Kafka nhưng không muốn quản lý capacity" → **MSK Serverless**
- "Đưa dữ liệu Kafka vào S3 không viết code" → **MSK Connect** (S3 sink) hoặc Firehose (nguồn MSK)
- "Muốn giảm số partition" → Kafka **chỉ thêm được**; Kinesis thì merge shard được
