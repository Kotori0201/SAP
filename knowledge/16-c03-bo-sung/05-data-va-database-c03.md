# 🆕 MemoryDB, Clean Rooms & Data Transfer Terminal (task 1.5, 4.1)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon MemoryDB** | Database **in-memory bền vững**, tương thích **Valkey/Redis OSS**, dữ liệu ghi vào **transaction log Multi-AZ** nên dùng được làm **database chính**. |
| **AWS Clean Rooms** | Cho nhiều công ty **phân tích chung dữ liệu** mà **không chia sẻ/không lộ dữ liệu thô** của nhau. |
| **Collaboration** | Không gian hợp tác trong Clean Rooms, gồm các thành viên và **quyền** (ai được query, ai nhận kết quả, ai trả phí). |
| **Analysis rule** | Quy tắc gắn vào bảng, giới hạn kiểu truy vấn được phép: **aggregation**, **list**, **custom**. |
| **Differential privacy** | Thêm nhiễu có kiểm soát vào kết quả để **không suy ngược** ra một cá nhân. |
| **AWS Data Transfer Terminal** | **Địa điểm vật lý** của AWS: mang thiết bị lưu trữ tới, cắm vào mạng AWS tốc độ cao để **upload dữ liệu nhanh**. |

## Nội dung chính

### MemoryDB vs ElastiCache vs DynamoDB

> 📖 **Định nghĩa:** So sánh ba lựa chọn cho dữ liệu cần tốc độ cao.

| | **ElastiCache (Valkey/Redis)** | **MemoryDB** | **DynamoDB (+DAX)** |
|---|---|---|---|
| Vai trò | **Cache** trước DB | **Database chính** in-memory | Database key-value chính |
| Độ bền | Có thể mất dữ liệu khi failover | **Bền**: ghi vào transaction log Multi-AZ trước khi xác nhận | Bền |
| Đọc / ghi | Micro giây / micro giây | **Micro giây / vài ms** | ms (DAX: micro giây đọc) |
| API | Redis/Valkey | **Redis/Valkey** (cấu trúc dữ liệu phong phú) | DynamoDB API |
| Khi chọn | Giảm tải DB, session | Cần **Redis API + bền vững**, bỏ "cache + DB" thành một | Scale gần vô hạn, serverless |

- MemoryDB hỗ trợ **vector search** → dùng được cho RAG/semantic cache cần độ trễ rất thấp.
- MemoryDB có **Multi-Region** (active-active) cho ứng dụng toàn cầu.

### AWS Clean Rooms

> 📖 **Định nghĩa:** Xem bảng trên.

- Dữ liệu **ở nguyên** trong S3/Glue Data Catalog (hoặc Snowflake, Athena…) của từng bên, không copy cho bên kia.
- **Analysis rule**:
  - **Aggregation**: chỉ trả kết quả gộp (COUNT, SUM…), có **ngưỡng tối thiểu** số dòng.
  - **List**: trả danh sách phần giao (vd khách hàng chung) với cột cho phép.
  - **Custom**: chỉ chạy **truy vấn/template đã duyệt**, có thể kèm **differential privacy**.
- **Cryptographic Computing for Clean Rooms**: mã hóa dữ liệu trước khi đưa vào.
- **Clean Rooms ML**: mô hình lookalike/ custom model trên dữ liệu chung mà không lộ dữ liệu.
- Ví dụ: hãng bán lẻ + nhà quảng cáo đo hiệu quả chiến dịch trên tập khách hàng chung.

| Nhu cầu chia sẻ dữ liệu | Chọn |
|---|---|
| Chia sẻ bảng giữa account **cùng công ty**, quyền tới cột/dòng | **Lake Formation** (cross-account, LF-Tags) |
| Chia sẻ Redshift không copy | **Redshift data sharing** |
| Hai công ty **phân tích chung**, không ai thấy dữ liệu thô của ai | **Clean Rooms** |

### AWS Data Transfer Terminal

> 📖 **Định nghĩa:** Xem bảng trên.

- Đặt lịch trong console, mang ổ cứng/NAS tới cơ sở, cắm vào đường **100G** tới mạng AWS, upload vào **bất kỳ endpoint AWS** (S3, EFS…).
- Hợp với dữ liệu sinh ra **ngoài hiện trường** trên thiết bị di động (quay phim, cảm biến xe tự lái, khảo sát) cần lên cloud **trong vài giờ**.
- Hiện chỉ dành cho khách hàng **Enterprise Support** (theo tài liệu AWS khi viết).

| | **Data Transfer Terminal** | **Snowball Edge** | **Direct Connect** | **DataSync qua mạng** |
|---|---|---|---|---|
| Cách | Mang thiết bị **của bạn** tới địa điểm AWS | AWS gửi thiết bị tới bạn | Đường truyền riêng thường trực | Mạng sẵn có |
| Thời gian | **Vài giờ** (cộng thời gian di chuyển) | Nhiều ngày (vận chuyển) | Thiết lập tuần–tháng | Theo băng thông |
| Khi chọn | Dữ liệu trên ổ di động, gần một terminal, cần nhanh | Nơi xa, mạng yếu, cần edge compute | Truyền liên tục lâu dài | Đủ băng thông |

## 🎯 Mẹo thi

- "Cần Redis API, dữ liệu không được mất, bỏ lớp cache + DB riêng" → **MemoryDB**.
- "Hai công ty tìm khách hàng chung mà không chia sẻ danh sách" → **Clean Rooms** (analysis rule).
- "Đội quay phim mang 200 TB trên ổ cứng, cần lên S3 trong ngày" → **Data Transfer Terminal**.
