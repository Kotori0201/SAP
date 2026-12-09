# ⭐ Tổng kết · Other Services & Chiến lược làm bài

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ | Là gì (1 dòng) | Điểm phải nhớ | Chọn khi |
|---|---|---|---|
| **CodePipeline** | Điều phối CI/CD | Manual approval · GitHub qua CodeConnections | Pipeline |
| **CodeBuild** | Build & test | Không giới hạn thời gian như Lambda · → ECR | Build/test |
| **EC2 Image Builder** | Tạo AMI tự động | Lịch · test · phân phối đa region/account | Golden AMI |
| **WorkSpaces** | Desktop ảo | AD · IP Access Control Group · Cross-Region Redirection | Thay VDI |
| **AppStream 2.0** | Stream ứng dụng | Trình duyệt · instance theo app (GPU) | Phần mềm qua web |
| **Device Farm** | Test thiết bị thật | Video & log | QA mobile/web |
| **Kinesis Video Streams** | Ingest video | Không xuất S3 trực tiếp · Rekognition | Camera |
| **IoT Core** | Kết nối thiết bị | MQTT pub/sub · Rules actions | IoT |
| **SES** | Email | DKIM/SPF · config set → SNS/Firehose · IP pool | Email |
| **Pinpoint** | Marketing đa kênh | Segment, template, campaign | Chiến dịch |
| **Macie** | PII trong S3 | ML · EventBridge | Data privacy |

## 2. So sánh quan trọng

### WorkSpaces vs AppStream 2.0 ⛔

| WorkSpaces | AppStream 2.0 |
|---|---|
| Cả desktop (VDI) | Một ứng dụng qua trình duyệt |
| Always on / AutoStop | Instance type theo ứng dụng |

### SNS vs SES vs Pinpoint (SES, Pinpoint ⛔)

| SNS | SES | Pinpoint |
|---|---|---|
| Pub/sub đa giao thức | Email quy mô lớn | Marketing đa kênh có phân khúc, chiến dịch |
| Tự quản lý từng message | Tự quản lý từng email | Template, lịch, segment |

### Kinesis Data Streams vs Kinesis Video Streams (KVS ⛔)

| Data Streams | Video Streams |
|---|---|
| Record dữ liệu nhỏ | Luồng video |
| Nhiều consumer, replay | Consumer EC2 + Parser, Rekognition |

### Macie vs GuardDuty vs Inspector

| Macie | GuardDuty | Inspector |
|---|---|---|
| Dữ liệu nhạy cảm trong S3 | Mối đe dọa / hành vi độc hại | Lỗ hổng phần mềm |

## 3. Tip nhớ nhanh

- 🧠 **"Pipeline cần người = Manual approval"**.
- 🧠 **"Image Builder = Bếp nấu AMI định kỳ"**.
- 🧠 **"WorkSpaces = Whole desktop, AppStream = App qua trình duyệt"**.
- 🧠 **"IP Access Group = IP public"**.
- 🧠 **"KVS không tự đổ ra S3"**.
- 🧠 **"IoT = MQTT + Rules"**.
- 🧠 **"SES = Send Email Service; bounce nhanh → SNS"**.
- 🧠 **"Pinpoint = Phân khúc + Chiến dịch"**.
- 🧠 **"Macie = Mật (PII) trong S3"**.
- 🧠 **Làm bài: "Đọc câu hỏi cuối – Gạch ràng buộc – Loại 2 – So chi tiết – Flag"**.
- 🧠 **"2,4 phút/câu – 60 phút ≈ 25 câu"**.
- 🧠 **"Least overhead = managed; Cost = đúng cỡ + trả theo dùng"**.
