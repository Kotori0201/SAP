# AWS Glue, Data Catalog & 🆕 Lakehouse (Lake Formation, Iceberg)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **ETL** | *Extract, Transform, Load* – trích xuất dữ liệu từ nguồn, biến đổi, rồi nạp vào đích (data warehouse, data lake). |
| **AWS Glue** | Dịch vụ **ETL serverless** managed (Spark/Python) để chuẩn bị và biến đổi dữ liệu cho phân tích. |
| **Glue Data Catalog** | **Kho metadata** trung tâm (database, table, schema) của các dataset; dùng chung cho Athena, Redshift Spectrum, EMR. |
| **Glue Crawler** | Thành phần **quét nguồn dữ liệu** (S3, RDS, DynamoDB, JDBC), suy ra schema và **ghi metadata** vào Data Catalog. |
| **Data lake** | Kho lưu **mọi loại dữ liệu thô** (thường trên S3) ở mọi quy mô để phân tích sau. |
| **Lakehouse** | Kiến trúc kết hợp **data lake** (rẻ, linh hoạt) với tính năng **data warehouse** (transaction, schema, hiệu năng). |
| **Apache Iceberg** | **Định dạng bảng mở (open table format)** trên S3 hỗ trợ ACID, time travel, schema evolution, partition ẩn. |
| **AWS Lake Formation** | Dịch vụ dựng data lake và **quản trị quyền truy cập tập trung, chi tiết** (database, table, **column, row, cell**) trên Data Catalog. |

## Nội dung chính

### AWS Glue

> 📖 **Định nghĩa:** Xem bảng trên.

- **ETL managed**, **serverless hoàn toàn**
- Chuẩn bị & biến đổi dữ liệu cho analytics
- Ví dụ: Extract từ **S3 / RDS** → Transform → Load vào **Redshift**
- Chuyển đổi CSV/JSON sang **Parquet/ORC** (giúp Athena rẻ & nhanh)
- Thành phần khác: **Glue Studio** (visual), **Glue DataBrew** (làm sạch dữ liệu không code), **Glue Streaming ETL**, **Glue Data Quality**

### Glue Data Catalog

> 📖 **Định nghĩa:** Xem bảng trên.

- **Glue Crawler** khám phá dữ liệu từ **S3, RDS, DynamoDB, JDBC** → **ghi metadata** (database, table) vào Data Catalog
- Data Catalog được dùng bởi: **Glue Jobs (ETL)**, **Athena**, **Redshift Spectrum**, **EMR**
- Một nơi duy nhất định nghĩa schema → nhiều engine dùng chung

### 🆕 Lakehouse trên AWS (chủ đề mới SAP-C03)

> 📖 **Định nghĩa:** **Open table format** là chuẩn mô tả bảng trên file (Parquet) để nhiều engine đọc/ghi nhất quán (Iceberg, Delta, Hudi).

- **Apache Iceberg trên S3**: ACID transaction, **time travel**, schema evolution, row-level update/delete → Athena, EMR, Glue, Redshift đều đọc/ghi được
- **Amazon S3 Tables**: bucket loại mới lưu bảng **Iceberg** managed (tự compaction, quản lý snapshot)
- **Lake Formation**:
  - Quyền **chi tiết**: database / table / **column** / **row** / **cell**
  - **Tag-based access control (LF-TBAC)** – phân quyền theo tag thay vì từng bảng
  - **Chia sẻ dữ liệu cross-account** (qua RAM) không copy dữ liệu
  - Thực thi quyền cho Athena, Redshift Spectrum, EMR, Glue
- **SageMaker Lakehouse / Unified Studio**: hợp nhất S3 data lake và Redshift dưới một catalog (Iceberg REST API)
- ⚠️ Các dịch vụ này ra mắt 2024–2025 — đối chiếu tài liệu mới nhất

## 🎯 Mẹo thi

- "ETL serverless, chuyển sang Parquet" → **Glue**
- "Tự động phát hiện schema dữ liệu trong S3" → **Glue Crawler**
- "Athena/Redshift Spectrum/EMR dùng chung schema" → **Glue Data Catalog**
- "Phân quyền cấp **cột/hàng** trên data lake cho nhiều team" → **Lake Formation**
- "Chia sẻ bảng data lake cho account khác không copy" → **Lake Formation cross-account sharing**
- "Cần update/delete từng dòng, time travel trên S3" → **Apache Iceberg** (S3 Tables) 🆕
- "Làm sạch dữ liệu không viết code" → **Glue DataBrew**
