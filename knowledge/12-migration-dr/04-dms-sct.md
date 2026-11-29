# AWS DMS & AWS Schema Conversion Tool (SCT)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS DMS (Database Migration Service)** | Dịch vụ **migrate database** nhanh, an toàn; **DB nguồn vẫn hoạt động** trong quá trình migrate; hỗ trợ replicate liên tục. |
| **Homogeneous migration** | Migrate giữa **cùng engine** (Oracle → Oracle). |
| **Heterogeneous migration** | Migrate giữa **khác engine** (SQL Server → Aurora). |
| **CDC (Change Data Capture)** | Ghi nhận và **replicate liên tục các thay đổi** sau lần full load. |
| **Replication instance** | **EC2 instance** do DMS quản lý để chạy replication task. |
| **AWS SCT** | *Schema Conversion Tool* – **chuyển đổi schema** (bảng, view, stored procedure) từ engine này sang engine khác. |
| **DMS Schema Conversion** 🆕 | Tính năng chuyển đổi schema **managed trong DMS** (thay cho SCT cài máy). |

## Nội dung chính

### DMS

> 📖 **Định nghĩa:** Xem bảng trên.

- Migrate nhanh, an toàn, **chịu lỗi, tự phục hồi**
- **DB nguồn vẫn sẵn sàng** trong lúc migrate
- **Homogeneous** và **heterogeneous**
- **CDC** replicate liên tục
- Phải tạo **EC2 replication instance** (🆕 hoặc **DMS Serverless**)

### Sources & Targets

> 📖 **Định nghĩa:** **Endpoint (DMS)** là cấu hình kết nối tới DB nguồn hoặc đích.

| **Nguồn** | **Đích** |
|---|---|
| DB on-prem & EC2: Oracle, SQL Server, MySQL, MariaDB, PostgreSQL, **MongoDB, SAP, DB2** | DB on-prem & EC2: Oracle, SQL Server, MySQL, MariaDB, PostgreSQL, SAP |
| **Azure SQL Database** | **RDS** (kể cả Aurora) |
| **RDS** (mọi engine, kể cả Aurora) | **Redshift** |
| **S3** | **DynamoDB** |
| **DocumentDB** | **S3** |
| | **OpenSearch** |
| | **Kinesis Data Streams** |
| | **DocumentDB** |

### SCT

> 📖 **Định nghĩa:** Xem bảng trên.

- Chuyển **schema** từ engine này sang engine khác
- OLTP: (SQL Server, Oracle) → MySQL, PostgreSQL, Aurora
- OLAP: (Teradata, Oracle) → **Redshift**
- ⚠️ **Không cần SCT** khi **cùng engine** (on-prem PostgreSQL → RDS PostgreSQL: engine vẫn là PostgreSQL)

### Good to know

> 📖 **Định nghĩa:** **Full load** là sao chép toàn bộ dữ liệu hiện có một lần.

- Chạy qua **VPC Peering, VPN (site-to-site, software), Direct Connect**
- Chế độ: **Full Load**, **Full Load + CDC**, **CDC only**
- **Oracle**: nguồn hỗ trợ **TDE** (dùng "BinaryReader"); đích hỗ trợ **BLOB** trong bảng có primary key, và TDE
- **OpenSearch**: **không** làm nguồn được; **làm đích** được (từ DB quan hệ) → **DMS không replicate dữ liệu OpenSearch**

### Snowball + DMS

> 📖 **Định nghĩa:** **SCT data extraction agent** trích dữ liệu từ DB nguồn ra file cục bộ.

Cho migration **nhiều TB** bị giới hạn băng thông:
1. **SCT** trích dữ liệu **cục bộ** và chép lên **Snowball Edge**
2. **Gửi thiết bị** về AWS
3. AWS nạp dữ liệu vào **S3 bucket**
4. **DMS** lấy file từ S3, migrate vào DB đích; nếu có **CDC**, thay đổi được ghi vào S3 rồi áp vào đích

## 🎯 Mẹo thi

- "Migrate Oracle sang Aurora PostgreSQL" → **SCT (schema) + DMS (data)**
- "PostgreSQL on-prem sang RDS PostgreSQL" → **chỉ DMS**, không cần SCT (hoặc native tools)
- "Giữ DB nguồn chạy, replicate tới khi cutover" → **Full load + CDC**
- "Teradata sang Redshift" → **SCT + DMS**
- "DB 50 TB, băng thông thấp" → **SCT + Snowball Edge + DMS (CDC)**
- "Replicate từ OpenSearch" → ❌ DMS không làm nguồn OpenSearch
- "Đưa thay đổi DB vào Kinesis để xử lý stream" → **DMS target Kinesis Data Streams**
