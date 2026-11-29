# Amazon DocumentDB & Amazon Timestream

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon DocumentDB** | Database **document (JSON)** managed, **tương thích MongoDB** — "Aurora cho MongoDB". |
| **MongoDB** | Database NoSQL mã nguồn mở lưu, truy vấn và đánh index dữ liệu **JSON (document)**. |
| **Amazon Timestream** | Database **time series** serverless, fully managed, scale tự động. |
| **Time series data** | Chuỗi điểm dữ liệu gắn **mốc thời gian** (metric IoT, giám sát hệ thống, giá cổ phiếu). |
| **Memory store / Magnetic store** | Hai tầng lưu trữ của Timestream: dữ liệu **gần đây trong bộ nhớ**, dữ liệu **lịch sử ở tầng tối ưu chi phí**. |

## Nội dung chính

### DocumentDB

> 📖 **Định nghĩa:** Xem bảng trên.

- Aurora là "bản AWS" của PostgreSQL/MySQL → **DocumentDB là bản AWS của MongoDB**
- MongoDB dùng để lưu, truy vấn, đánh index **JSON**
- **Khái niệm triển khai giống Aurora**
- Fully managed, **HA với replication trên 3 AZ**
- Storage **tự tăng theo bước 10 GB**
- Tự scale tới **hàng triệu request/giây**
- 🆕 **DocumentDB Elastic Clusters** (sharding) và **Global Clusters**

### DocumentDB – Pricing

> 📖 **Định nghĩa:** **Database I/O** là số thao tác đọc/ghi xuống storage, tính phí theo triệu I/O.

1. **On-demand instances** (primary + replica) – trả **theo giây**, tối thiểu **10 phút**
2. **Database I/O** – theo **triệu I/O** đọc/ghi
3. **Database storage** – theo **GB/tháng**
4. **Backup storage** – theo **GB/tháng** (lưu trên S3)

### Amazon Timestream

> 📖 **Định nghĩa:** Xem bảng trên.

- **Time series DB** fully managed, nhanh, **serverless**
- **Tự scale** capacity
- Lưu & phân tích **hàng nghìn tỷ event/ngày**
- **Nhanh hơn hàng nghìn lần** và **chi phí 1/10** so với DB quan hệ cho time series
- **Scheduled queries**, multi-measure records, **tương thích SQL**
- **Tiering**: dữ liệu gần đây **trong memory**, lịch sử ở **storage tối ưu chi phí**
- **Hàm phân tích time series tích hợp** (tìm mẫu gần real-time)
- Mã hóa in transit & at rest
- Use case: **IoT**, ứng dụng vận hành, **real-time analytics**
- 🆕 **Timestream for InfluxDB** (InfluxDB managed)

### Timestream – Kiến trúc

> 📖 **Định nghĩa:** **Prometheus** là hệ thống giám sát mã nguồn mở thu thập metric time series.

- **Nguồn ghi**: AWS IoT, Lambda, **Kinesis Data Streams** (qua Managed Flink), **Amazon MSK**, **Prometheus**
- **Đọc/phân tích**: **QuickSight**, **SageMaker**, Grafana, **bất kỳ kết nối JDBC**

## 🎯 Mẹo thi

- "Ứng dụng MongoDB, migrate lên managed" → **DocumentDB**
- "Lưu JSON document, query linh hoạt" → **DocumentDB** (key-value đơn giản → DynamoDB)
- "Dữ liệu cảm biến IoT theo thời gian, phân tích xu hướng" → **Timestream**
- "Time series, giữ dữ liệu mới trong memory, cũ rẻ" → **Timestream tiering**
