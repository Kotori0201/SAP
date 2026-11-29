# Amazon EMR

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon EMR (Elastic MapReduce)** | Dịch vụ tạo **cluster Big Data** (Hadoop, Spark, HBase, Presto/Trino, Flink, Hive…) để xử lý và phân tích dữ liệu khổng lồ. |
| **Hadoop / MapReduce** | Framework xử lý phân tán dữ liệu lớn trên nhiều máy theo mô hình map → reduce. |
| **HDFS** | *Hadoop Distributed File System* – file system phân tán trên ổ đĩa của các node (dữ liệu **tạm**). |
| **EMRFS** | Lớp của EMR để đọc/ghi **S3 như file system** của Hadoop (lưu trữ **lâu dài**). |
| **Master / Core / Task node** | Master điều phối cluster; Core chạy task **và lưu dữ liệu HDFS**; Task chỉ chạy task (thường là **Spot**). |
| **Transient cluster** | Cluster tạm thời, tạo ra để chạy job rồi **tự tắt**; khác **long-running cluster**. |
| **Instance fleet / Instance group** | Cách cấu hình instance: group = một loại instance mỗi node type; fleet = **trộn nhiều loại + mua sắm**. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** Xem bảng trên.

- Tạo **Hadoop cluster** để phân tích và xử lý lượng dữ liệu lớn
- Cluster gồm **hàng trăm EC2**
- Hỗ trợ **Apache Spark, HBase, Presto, Flink**…
- EMR lo provisioning và cấu hình EC2
- **Auto-scaling** (CloudWatch / managed scaling)
- Use case: xử lý dữ liệu, **ML**, **web indexing**, big data
- 🆕 **EMR Serverless** (chạy Spark/Hive không quản lý cluster) và **EMR on EKS**

### Integrations

> 📖 **Định nghĩa:** Xem *HDFS* và *EMRFS* ở bảng trên.

- Đọc dữ liệu từ **DynamoDB**
- **S3 qua EMRFS** (tích hợp native) = **lưu trữ lâu dài**, mã hóa server-side
- **EBS volume (HDFS)** = **lưu trữ tạm**
- Cluster nằm trong **VPC – một AZ** (giảm độ trễ và phí giữa các node)

### Node types & purchasing

> 📖 **Định nghĩa:** Xem *Master / Core / Task node* ở bảng trên.

| Node | Vai trò | Purchasing gợi ý |
|---|---|---|
| **Master** | Quản lý cluster, điều phối, theo dõi sức khỏe — **chạy lâu** | On-Demand / Reserved |
| **Core** | Chạy task **và lưu dữ liệu** — **chạy lâu** | On-Demand / Reserved |
| **Task** (tùy chọn) | **Chỉ chạy task** | **Spot** |

- **On-Demand**: tin cậy, dự đoán được, không bị terminate
- **Reserved** (≥ 1 năm): tiết kiệm (EMR **tự dùng** nếu có)
- **Spot**: rẻ, có thể bị terminate, kém tin cậy
- **Long-running cluster** hoặc **transient** (tạm thời)

### Instance Configuration

> 📖 **Định nghĩa:** Xem *Instance fleet / Instance group* ở bảng trên.

| **Uniform instance groups** | **Instance fleet** |
|---|---|
| Chọn **một loại instance** và **một purchasing option** cho mỗi node type | Chọn **target capacity**, **trộn loại instance và purchasing option** (On-Demand + Spot) |

### Running Jobs on AWS – 6 chiến lược

> 📖 **Định nghĩa:** **CRON job** là tác vụ chạy định kỳ theo lịch.

| # | Chiến lược | Khi nào |
|---|---|---|
| 1 | **EC2 chạy lâu** (CRON) | Đơn giản nhưng lãng phí |
| 2 | **EventBridge (cron) + Lambda** | Job ngắn < 15 phút |
| 3 | **Reactive workflow**: EventBridge, S3 Events, API Gateway, SQS, SNS → Lambda | Phản ứng sự kiện |
| 4 | **EventBridge → AWS Batch** | Job dài, container |
| 5 | **EventBridge → Fargate** | Container serverless |
| 6 | **EventBridge → EMR** (step hoặc cluster) | Big Data |

## 🎯 Mẹo thi

- "Hadoop/Spark/Hive, migrate cluster Big Data" → **EMR**
- "Dữ liệu cần tồn tại sau khi cluster tắt" → lưu trên **S3 (EMRFS)**, không phải HDFS
- "Giảm chi phí EMR" → **Task node trên Spot**, Master/Core On-Demand/Reserved; **transient cluster**
- "Trộn nhiều loại instance và Spot" → **instance fleet**
- "Spark không muốn quản lý cluster" → **EMR Serverless** 🆕 (hoặc Glue)
