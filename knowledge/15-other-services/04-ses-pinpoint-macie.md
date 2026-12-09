# Amazon SES, Amazon Pinpoint & Amazon Macie

[⬅ Về mục lục section](README.md)

> ⛔ **Ngoài phạm vi SAP-C03:** **SES** và **Pinpoint** đã bị bỏ khỏi danh sách in-scope. **Macie vẫn cần học.** Giữ lại để tham khảo, ưu tiên thấp; có thể gặp làm phương án nhiễu. Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon SES (Simple Email Service)** | Dịch vụ managed **gửi/nhận email** an toàn, toàn cầu, quy mô lớn. |
| **DKIM / SPF** | Chuẩn xác thực email: **DKIM** ký số email; **SPF** khai báo server được phép gửi thay domain — giúp email không bị coi là spam. |
| **Configuration set** | Cấu hình SES để **theo dõi sự kiện gửi email** (send, delivery, open, click, bounce, complaint) và quản lý **IP pool**. |
| **Bounce / Complaint** | Bounce: email **không gửi được**; complaint: người nhận **đánh dấu spam**. |
| **Amazon Pinpoint** | Dịch vụ **truyền thông marketing 2 chiều**: email, SMS, push, voice, in-app; phân khúc, template, chiến dịch. |
| **Amazon Macie** | Dịch vụ **bảo mật & quyền riêng tư dữ liệu** dùng ML và pattern matching để **phát hiện dữ liệu nhạy cảm (PII)** trong **S3**. |

## Nội dung chính

### Amazon SES ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- Gửi email **an toàn, toàn cầu, quy mô lớn**; hỗ trợ **inbound/outbound**
- **Reputation dashboard**, performance insights, phản hồi anti-spam
- Thống kê: delivery, bounce, feedback loop, open
- Hỗ trợ **DKIM** và **SPF**
- IP linh hoạt: **shared, dedicated, customer-owned IP**
- Gửi qua Console, **API hoặc SMTP**
- Use case: email **transactional, marketing, bulk**

### SES Configuration Sets ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- **Event destinations**:
  - **Kinesis Data Firehose**: metric (sends, deliveries, opens, clicks, bounces, complaints) cho từng email → S3 → Athena / Flink
  - **SNS**: phản hồi **ngay** về bounce và complaint
- **IP pool management**: dùng IP pool riêng cho từng loại email (vd transactional tách marketing)

### Amazon Pinpoint ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- Marketing **2 chiều** (outbound/inbound): **email, SMS, push, voice, in-app**
- **Phân khúc & cá nhân hóa** nội dung
- **Nhận phản hồi** (reply)
- Scale tới **hàng tỷ message/ngày**
- Use case: chiến dịch marketing, bulk, SMS transactional
- Stream event (TEXT_SUCCESS, TEXT_DELIVERED…) → SNS, Firehose, CloudWatch Logs
- **So với SNS/SES**: SNS/SES bạn tự quản lý audience, nội dung, lịch gửi từng message; **Pinpoint** có **template, lịch gửi, phân khúc, chiến dịch** hoàn chỉnh
- ⚠️ 🆕 AWS đã thông báo **ngừng hỗ trợ Pinpoint** (chuyển tính năng sang **AWS End User Messaging** / Amazon Connect) — kiểm tra lại

### Amazon Macie

> 📖 **Định nghĩa:** Xem bảng trên.

- Fully managed, **ML + pattern matching**
- **Phát hiện và cảnh báo dữ liệu nhạy cảm** (PII) trong **S3 bucket**
- Kết quả → **EventBridge** → tích hợp (SNS, Lambda, Security Hub)
- Đánh giá bảo mật bucket (public, không mã hóa…)

## 🎯 Mẹo thi

- "Gửi email xác nhận đơn hàng hàng loạt" → **SES**
- "Theo dõi bounce/complaint ngay lập tức" → **SES configuration set → SNS**
- "Phân tích open/click của email bằng Athena" → **configuration set → Firehose → S3 → Athena**
- "Email marketing không ảnh hưởng uy tín email transactional" → **SES IP pools riêng**
- "Chiến dịch SMS/email phân khúc khách hàng, nhận phản hồi" → **Pinpoint** (hoặc dịch vụ thay thế mới)
- "Tìm PII trong S3" → **Macie**
