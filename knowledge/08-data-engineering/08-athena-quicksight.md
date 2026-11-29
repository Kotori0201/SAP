# Amazon Athena & Amazon QuickSight

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon Athena** | Dịch vụ **truy vấn serverless** dùng **SQL chuẩn** (dựa trên Presto/Trino) trên dữ liệu **nằm trong S3**; trả theo **TB dữ liệu quét**. |
| **Partition (Athena)** | Chia dữ liệu S3 theo thư mục dạng `cột=giá trị` (vd `year=1991/month=1/`) để Athena **chỉ quét phần cần thiết**. |
| **Federated Query** | Athena truy vấn SQL **trên nhiều nguồn** ngoài S3 (DynamoDB, RDS, Redshift, on-prem…) qua **Data Source Connector chạy trên Lambda**. |
| **Amazon QuickSight** | Dịch vụ **BI serverless** có ML để tạo **dashboard tương tác**, trả theo session, nhúng được. |
| **SPICE** | Engine **tính toán in-memory** của QuickSight dùng khi dữ liệu được **import** vào QuickSight. |
| **Column-Level Security (CLS)** | Giới hạn user chỉ thấy **một số cột** dữ liệu (QuickSight Enterprise). |

## Nội dung chính

### Athena

> 📖 **Định nghĩa:** Xem bảng trên.

- Truy vấn **serverless** trên **S3**, **SQL chuẩn** (Presto)
- Định dạng: **CSV, JSON, ORC, Avro, Parquet**
- Giá: **$5 / TB quét**
- Thường dùng với **QuickSight** cho báo cáo/dashboard
- Use case: BI / analytics / báo cáo; phân tích **VPC Flow Logs, ELB logs, CloudTrail**…
- 🎯 **Exam tip:** "phân tích dữ liệu trong S3 bằng SQL serverless" → **Athena**

### Athena – Cải thiện hiệu năng (và chi phí)

> 📖 **Định nghĩa:** **Columnar format** (Parquet, ORC) chỉ đọc các cột cần thiết → **quét ít dữ liệu hơn**.

- Dùng **dữ liệu dạng cột** để **giảm chi phí** (quét ít hơn) — **Parquet hoặc ORC**
- Dùng **Glue** để chuyển sang Parquet/ORC
- **Nén** dữ liệu (bzip2, gzip, lz4, snappy, zlib, zstd…)
- **Partition** dataset trên S3: `s3://bucket/table/year=1991/month=1/day=1/`
- Dùng **file lớn (> 128 MB)** để giảm overhead
- 🆕 Hỗ trợ bảng **Apache Iceberg** (update/delete, time travel)

### Athena – Federated Query

> 📖 **Định nghĩa:** Xem bảng trên.

- Chạy SQL trên dữ liệu **quan hệ, phi quan hệ, object, custom** (AWS hoặc on-prem)
- Dùng **Data Source Connector chạy trên Lambda** (CloudWatch Logs, DynamoDB, RDS, ElastiCache, DocumentDB, HBase trên EMR, Redshift, DB on-prem…)
- **Lưu kết quả về S3**

### QuickSight

> 📖 **Định nghĩa:** Xem bảng trên.

- **BI serverless**, có ML, dashboard tương tác
- Nhanh, tự scale, **nhúng được (embeddable)**, **trả theo session**
- Use case: phân tích kinh doanh, trực quan hóa, phân tích ad-hoc, insight
- Tích hợp: **RDS, Aurora, Athena, Redshift, S3**…
- **SPICE** khi import dữ liệu vào QuickSight
- **Enterprise edition**: **Column-Level Security (CLS)** (và row-level security)
- 🆕 QuickSight có **Amazon Q in QuickSight** (hỏi đáp và tạo dashboard bằng ngôn ngữ tự nhiên)

### QuickSight Integrations

> 📖 **Định nghĩa:** **Data source** là nơi QuickSight lấy dữ liệu.

- **Dịch vụ AWS**: RDS, Aurora, Redshift, Athena, S3, OpenSearch, Timestream
- **On-prem**: database qua **JDBC**
- **SaaS**: Salesforce, Jira…
- **Import file**: CSV, XLSX, JSON, TSV, **ELF & CLF** (log format)

### Dashboard & Analysis

> 📖 **Định nghĩa:** **Analysis** là không gian làm việc để tạo biểu đồ; **Dashboard** là **bản chụp chỉ đọc** của analysis để chia sẻ.

- Định nghĩa **Users** (Standard) và **Groups** (Enterprise)
- ⚠️ Users & groups **chỉ tồn tại trong QuickSight, không phải IAM**
- **Dashboard**: snapshot **read-only** của analysis, **giữ cấu hình** (filter, parameter, control, sort)
- Chia sẻ analysis hoặc dashboard cho user/group
- Muốn chia sẻ dashboard → phải **publish** trước
- Người xem dashboard **cũng thấy dữ liệu bên dưới**

## 🎯 Mẹo thi

- "Truy vấn SQL ad-hoc trên log trong S3, không quản lý server" → **Athena**
- "Giảm chi phí Athena" → **Parquet/ORC + partition + nén + file lớn**
- "SQL join dữ liệu S3 với DynamoDB và DB on-prem" → **Athena Federated Query**
- "Dashboard BI cho lãnh đạo, trả theo session" → **QuickSight**
- "Ẩn cột nhạy cảm khỏi một số người xem" → **QuickSight Enterprise CLS**
- "User QuickSight là IAM user" → ❌ (user riêng của QuickSight)
