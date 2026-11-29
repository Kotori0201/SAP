# Amazon Redshift

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon Redshift** | **Data warehouse** managed, dựa trên PostgreSQL nhưng dành cho **OLAP**, scale tới petabyte. |
| **OLTP vs OLAP** | **OLTP** (*Online Transaction Processing*): nhiều giao dịch nhỏ đọc/ghi (RDS). **OLAP** (*Online Analytical Processing*): truy vấn phân tích lớn trên nhiều dữ liệu (Redshift). |
| **Columnar storage** | Lưu dữ liệu **theo cột** thay vì theo hàng → nén tốt, quét nhanh cho truy vấn phân tích. |
| **MPP (Massively Parallel Processing)** | Thực thi truy vấn **song song trên nhiều node**. |
| **Leader node / Compute node** | Leader lập kế hoạch truy vấn và tổng hợp kết quả; compute node thực thi truy vấn. |
| **Redshift Spectrum** | Truy vấn **dữ liệu nằm trong S3** từ Redshift **mà không cần load**. |
| **WLM (Workload Management)** | Quản lý **hàng đợi và ưu tiên** truy vấn trong Redshift. |
| **Concurrency Scaling** | Redshift **tự thêm cluster tạm** để xử lý khi số truy vấn đồng thời tăng. |
| **Enhanced VPC Routing** | Ép traffic **COPY/UNLOAD** đi qua **VPC** (để dùng VPC endpoint, Flow Logs…). |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** Xem *OLTP vs OLAP*, *Columnar*, *MPP* ở bảng trên.

- Dựa trên PostgreSQL nhưng **không dùng cho OLTP** → là **OLAP** (analytics & data warehousing)
- Hiệu năng **10x** data warehouse khác, scale tới **PB**
- **Lưu trữ theo cột**, **MPP**
- Hai chế độ: **Provisioned cluster** hoặc **Serverless**
- Giao diện **SQL**; tích hợp BI: **QuickSight**, Tableau

### Chi tiết

> 📖 **Định nghĩa:** Xem *Leader/Compute node* ở bảng trên.

- Nạp dữ liệu từ **S3, Firehose, DynamoDB, DMS**… (🆕 **zero-ETL** từ Aurora/RDS/DynamoDB)
- Tới **100+ node**, tới **16 TB/node** (tùy node type; RA3 tách compute–storage)
- **Multi-AZ chỉ cho một số cluster** (RA3)
- **Leader node**: lập kế hoạch truy vấn, tổng hợp kết quả; **Compute node**: thực thi truy vấn, gửi kết quả cho leader
- Backup & Restore; bảo mật **VPC / IAM / KMS**; Monitoring
- **Enhanced VPC Routing**: COPY / UNLOAD đi qua VPC
- Redshift là **provisioned** → đáng giá khi **dùng liên tục**; truy vấn **thỉnh thoảng** → dùng **Athena** (hoặc Redshift Serverless)

### Snapshots & DR

> 📖 **Định nghĩa:** **Incremental snapshot** chỉ lưu phần thay đổi so với snapshot trước.

- Snapshot = backup **point-in-time** của cluster, lưu trong **S3** (nội bộ)
- **Incremental**
- Restore snapshot thành **cluster mới**
- **Automated**: mỗi **8 giờ**, mỗi **5 GB**, hoặc theo lịch; đặt retention
- **Manual**: giữ đến khi bạn xóa
- Cấu hình **tự động copy snapshot** (automated hoặc manual) sang **region khác**

### Cross-Region Snapshot Copy với cluster mã hóa KMS

> 📖 **Định nghĩa:** **Snapshot copy grant** là cấp phép cho Redshift dùng **KMS key ở region đích** để mã hóa bản snapshot được copy sang.

- Cluster ở us-east-1 mã hóa bằng **KMS Key A** → copy sang eu-west-2
- Tạo **snapshot copy grant** ở **region đích** với **KMS Key B**
- Redshift dùng grant để mã hóa snapshot ở region đích

### Redshift Spectrum

> 📖 **Định nghĩa:** Xem bảng trên.

- Truy vấn dữ liệu **đã ở trong S3** **không cần load**
- **Phải có Redshift cluster** sẵn để khởi chạy truy vấn
- Truy vấn được đẩy tới **hàng nghìn node Redshift Spectrum** đọc S3
- Ví dụ: `SELECT COUNT(*) FROM S3.EXT_TABLE GROUP BY ...`

### Workload Management (WLM)

> 📖 **Định nghĩa:** Xem bảng trên.

- Quản lý **ưu tiên** truy vấn linh hoạt
- Ví dụ: tránh truy vấn **ngắn, nhanh** bị kẹt sau truy vấn **dài**
- Định nghĩa **nhiều query queue** (Superuser queue, user-defined queues: short-running, long-running)
- Định tuyến truy vấn vào queue phù hợp lúc chạy
- **Automatic WLM** (Redshift quản lý) vs **Manual WLM** (bạn quản lý)

### Concurrency Scaling

> 📖 **Định nghĩa:** Xem bảng trên.

- Hiệu năng ổn định với **số user/truy vấn đồng thời gần như không giới hạn**
- Redshift **tự thêm Concurrency-Scaling Cluster** khi request tăng
- Chọn truy vấn nào được gửi sang concurrency-scaling cluster bằng **WLM**
- Tính phí **theo giây**

## 🎯 Mẹo thi

- "Data warehouse, BI, truy vấn SQL phức tạp trên PB dữ liệu" → **Redshift**
- "Truy vấn S3 từ Redshift không load" → **Redshift Spectrum**
- "Truy vấn thỉnh thoảng trên S3, serverless" → **Athena**
- "DR Redshift sang region khác" → **cross-region snapshot copy** (+ **snapshot copy grant** nếu KMS)
- "Truy vấn ngắn bị kẹt sau truy vấn dài" → **WLM**
- "Nhiều user đồng thời vào giờ cao điểm" → **Concurrency Scaling**
- "COPY từ S3 phải đi qua VPC endpoint" → **Enhanced VPC Routing**
- "Nạp dữ liệu Aurora vào Redshift không ETL" → **zero-ETL integration** 🆕
