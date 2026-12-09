# AWS X-Ray & AWS Health Dashboard

[⬅ Về mục lục section](README.md)

> ⛔ **Ngoài phạm vi SAP-C03:** **AWS Health Dashboard** đã bị bỏ khỏi danh sách in-scope. **X-Ray vẫn cần học** (task 5.3). Giữ lại để tham khảo, ưu tiên thấp; có thể gặp làm phương án nhiễu. Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS X-Ray** | Dịch vụ **distributed tracing**: theo dõi một request đi qua nhiều microservice, trực quan hóa bằng **service map**, tìm nút thắt và lỗi. |
| **Trace / Segment** | Trace là toàn bộ hành trình của một request; segment là phần xử lý tại một service. |
| **X-Ray daemon / agent** | Tiến trình nhận dữ liệu trace từ SDK và gửi lên X-Ray. |
| **AWS Distro for OpenTelemetry (ADOT)** | Bản phân phối OpenTelemetry của AWS để thu thập trace/metric chuẩn mở, gửi tới X-Ray/CloudWatch. |
| **AWS Health Dashboard** (trước là Personal Health Dashboard) | Bảng hiển thị **sự cố và bảo trì AWS ảnh hưởng tới tài nguyên của bạn**. |
| **AWS Health API** | API truy cập sự kiện Health bằng code (cần gói Business Support trở lên với một số tính năng). |

## Nội dung chính

### X-Ray

> 📖 **Định nghĩa:** Xem bảng trên.

- **Trace request** xuyên qua microservices (hệ phân tán)
- Tích hợp:
  - **EC2** – cài X-Ray agent
  - **ECS** – agent hoặc container sidecar
  - **Lambda** – bật trong cấu hình
  - **Beanstalk** – agent **cài sẵn**
  - **API Gateway** – giúp debug lỗi (vd **504**)
- Agent/dịch vụ cần **quyền IAM** ghi vào X-Ray
- 🆕 Hướng mới: instrument bằng **OpenTelemetry (ADOT)**; CloudWatch **Application Signals** dùng trace để tính SLO

### AWS Health Dashboard ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- **Dịch vụ global**
- Cho thấy **sự cố AWS ảnh hưởng trực tiếp tới bạn** và tài nguyên bị ảnh hưởng
- Liệt kê vấn đề và **hành động khắc phục**
- Hiển thị **sự kiện bảo trì** của AWS
- Truy cập bằng **AWS Health API**
- **Gom nhiều account** trong Organization (organizational view)

### Health Event Notifications ⛔

> 📖 **Định nghĩa:** **Service Health Dashboard** là trang trạng thái **công khai** của mọi dịch vụ AWS (khác với sự kiện riêng của account bạn).

- **EventBridge** phản ứng thay đổi của AWS Health event trong account
- Ví dụ: nhận email khi EC2 **được lên lịch bảo trì/retire**
- Target: Lambda, SNS, SQS, Kinesis
- ⚠️ **Không** dùng để lấy **sự kiện công khai** từ Service Health Dashboard
- Use case: gửi thông báo, ghi nhận sự kiện, **tự động khắc phục** (vd Lambda stop/start instance bị lên lịch retire)

## 🎯 Mẹo thi

- "Tìm service nào làm chậm request trong microservices" → **X-Ray**
- "Debug lỗi 504 của API Gateway → Lambda" → **X-Ray**
- "Elastic Beanstalk tracing" → X-Ray agent **có sẵn**
- "Biết sự cố AWS nào ảnh hưởng tài nguyên của mình" → **AWS Health Dashboard**
- "Tự động xử lý khi EC2 bị lên lịch bảo trì" → **Health event → EventBridge → Lambda**
- "Xem sự kiện Health của toàn org" → **organizational view**
