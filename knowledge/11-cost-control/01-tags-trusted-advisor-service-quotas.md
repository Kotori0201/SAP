# Cost Allocation Tags, Tag Editor, Trusted Advisor, Support Plans & Service Quotas

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Tag** | Cặp key-value gắn lên tài nguyên để tổ chức, phân quyền, theo dõi. |
| **Cost Allocation Tag** | Tag được **kích hoạt** trong Billing để xuất hiện thành **cột trong báo cáo chi phí**. |
| **AWS-generated tag** | Tag AWS tự gắn, tiền tố **`aws:`** (vd `aws:createdBy`). |
| **User-defined tag** | Tag do người dùng tạo, hiển thị với tiền tố **`user:`** trong báo cáo. |
| **Tag Editor** | Công cụ **quản lý tag hàng loạt** trên nhiều tài nguyên, mọi region. |
| **AWS Trusted Advisor** | Dịch vụ **đánh giá account** và đưa khuyến nghị theo các nhóm: chi phí, hiệu năng, bảo mật, khả năng chịu lỗi, service limits, operational excellence. |
| **Service Quotas** | Dịch vụ xem/quản lý **giới hạn dịch vụ**, yêu cầu tăng và **đặt alarm** khi gần chạm ngưỡng. |
| **AWS Support Plan** | Gói hỗ trợ kỹ thuật: **Basic, Developer, Business, Enterprise (On-Ramp)**. |

## Nội dung chính

### Cost Allocation Tags

> 📖 **Định nghĩa:** Xem bảng trên.

- Theo dõi tài nguyên liên quan; **báo cáo chi phí chi tiết**
- Giống tag nhưng **hiện thành cột** trong report
- **AWS generated**: tự gắn, tiền tố `aws:`; ⚠️ **không áp cho tài nguyên tạo trước khi kích hoạt**
- **User tags**: tiền tố `user:`
- Chỉ hiện trong **Billing Console**
- Mất **tới 24 giờ** để xuất hiện trong report
- Chuẩn hóa tag cho toàn org → **Tag Policies** (xem section 01)

### Tag Editor

> 📖 **Định nghĩa:** Xem bảng trên.

- Quản lý tag của **nhiều tài nguyên cùng lúc** (thêm/sửa/xóa)
- Tìm tài nguyên **có tag / không có tag** ở **mọi region**

### Trusted Advisor

> 📖 **Định nghĩa:** Xem bảng trên.

- Không cần cài đặt, đánh giá account mức cao
- 6 nhóm: **Cost Optimization, Performance, Security, Fault Tolerance, Service Limits, Operational Excellence**
- **Core checks** – mọi khách hàng
- Email báo cáo hằng tuần
- **Full Trusted Advisor** – gói **Business & Enterprise**: đặt **CloudWatch alarm** khi chạm limit; **truy cập lập trình qua AWS Support API**
- Kiểm tra được **bucket S3 public**, nhưng **không** kiểm tra **object public bên trong bucket** → dùng EventBridge/S3 Events/**Config rules**
- **Service limits**: chỉ **theo dõi**, không thay đổi được → tăng limit qua **Support Center** hoặc **Service Quotas**
- Kiến trúc mẫu: Lambda refresh check định kỳ → EventBridge rule → SNS/Slack; gom kết quả nhiều account về **EventBridge bus** trung tâm

### Support Plans

> 📖 **Định nghĩa:** **Response time** là thời gian AWS phản hồi case theo mức nghiêm trọng.

| | Basic | Developer | Business | Enterprise |
|---|---|---|---|---|
| Dùng khi | Mọi khách hàng | Thử nghiệm | **Production** | **Mission critical** |
| Trusted Advisor | Core checks | Core checks | **Full + Support API** | **Full + Support API** |
| Kênh hỗ trợ | Tài liệu, forum | Email giờ hành chính | **24x7 phone, email, chat** | 24x7 phone, email, chat |
| Liên hệ | – | 1 primary contact | Không giới hạn (IAM) | Không giới hạn |
| Production down | – | – | **< 1 giờ** | **< 1 giờ** |
| Business-critical down | – | – | – | **< 15 phút** (+ TAM) |

### Service Quotas

> 📖 **Định nghĩa:** Xem bảng trên.

- Thông báo khi **gần chạm ngưỡng** quota
- Tạo **CloudWatch Alarm** trên console Service Quotas
- Ví dụ: **Lambda concurrent executions**
- Biết khi nào cần **xin tăng quota** hoặc tắt bớt tài nguyên
- 🆕 **Quota request template** trong Organizations: tự xin tăng quota cho account mới

## 🎯 Mẹo thi

- "Báo cáo chi phí theo dự án/phòng ban" → **Cost Allocation Tags** (kích hoạt, chờ 24h)
- "Tìm tài nguyên chưa gắn tag ở mọi region" → **Tag Editor**
- "Tự động kiểm tra service limit, đặt alarm" → **Trusted Advisor (Business+)** hoặc **Service Quotas alarm**
- "Phát hiện object S3 public trong bucket" → **không phải Trusted Advisor** → Config / Macie / Access Analyzer
- "Cần 24x7 support và Trusted Advisor đầy đủ" → **Business** trở lên
- "Business-critical down phản hồi 15 phút" → **Enterprise**
