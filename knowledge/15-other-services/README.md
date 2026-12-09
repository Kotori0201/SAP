# 15 · Other Services & Chiến lược làm bài

> Nguồn: Slide Stephane Maarek SAP v38 (trang 742–826) + section *Other Services* và *Exam Preparation* trên Udemy, có bổ sung cập nhật AWS (🆕). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Operational excellence (CI/CD, DevSecOps, multi-account pipelines) · Cloud-native architecture

## 📖 Định nghĩa tổng quan

- **CI/CD:** tự động build, test, triển khai phần mềm thường xuyên.
- **End-user computing:** cung cấp desktop/ứng dụng cho người dùng cuối (WorkSpaces, AppStream).
- **IoT & media streaming:** thu nhận dữ liệu thiết bị và video (IoT Core, Kinesis Video Streams).
- **Customer engagement:** gửi email/SMS/push cho khách hàng (SES, Pinpoint).
- **Data privacy:** phát hiện dữ liệu nhạy cảm (Macie).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | CI/CD (CodePipeline, CodeBuild…) & EC2 Image Builder (+ 🆕 DevSecOps) | [01-cicd-va-ec2-image-builder.md](01-cicd-va-ec2-image-builder.md) |
| 2 | ⛔ WorkSpaces, AppStream 2.0, Device Farm | [02-workspaces-appstream-device-farm.md](02-workspaces-appstream-device-farm.md) |
| 3 | ⛔ Kinesis Video Streams & IoT Core | [03-kinesis-video-va-iot-core.md](03-kinesis-video-va-iot-core.md) |
| 4 | SES ⛔, Pinpoint ⛔, Macie | [04-ses-pinpoint-macie.md](04-ses-pinpoint-macie.md) |
| 5 | **Chiến lược làm bài SAP-C03** | [05-chien-luoc-lam-bai-sap.md](05-chien-luoc-lam-bai-sap.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

> ⛔ = ngoài phạm vi SAP-C03 (giữ lại để tham khảo, ưu tiên thấp). Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Người duyệt trước khi lên prod | **CodePipeline manual approval** |
| Build image Docker | **CodeBuild → ECR** |
| Phát hiện key lộ khi push code | **Repo trigger → Lambda → IAM + SNS** |
| Golden AMI tự động, đa region/account | **EC2 Image Builder** |
| Deploy cross-account | **Cross-account role + KMS key policy** |
| Thay VDI on-prem | **WorkSpaces** |
| Giới hạn IP truy cập WorkSpaces | **IP Access Control Group** |
| WorkSpaces DR region | **Cross-Region Redirection** |
| Stream ứng dụng GPU qua trình duyệt | **AppStream 2.0** |
| Test trên thiết bị thật | **Device Farm** |
| Video từ camera + nhận diện mặt | **Kinesis Video Streams + Rekognition** |
| Thiết bị IoT qua MQTT | **IoT Core** + Rules |
| Email transactional/bulk | **SES** |
| Bounce/complaint ngay | **SES config set → SNS** |
| Chiến dịch phân khúc | **Pinpoint** (đang chuyển đổi) |
| PII trong S3 | **Macie** |

## Bẫy hay gặp trong đề

- ❌ "KVS tự ghi video ra S3" → **phải tự xây**.
- ❌ "AppStream = desktop đầy đủ" → AppStream stream **ứng dụng**; desktop là **WorkSpaces**.
- ❌ "IP Access Control Group dùng IP private của user" → dùng **IP public** (của NAT/VPN).
- ❌ "SNS/SES có phân khúc & chiến dịch" → đó là **Pinpoint**.
- ❌ "Macie quét RDS/EBS" → Macie tập trung **S3**.
- ⚠️ CodeCommit, Alexa for Business, Pinpoint: AWS đã **ngừng nhận khách hàng mới / ngừng hỗ trợ** — đề mới ít hỏi, nhưng khái niệm vẫn có thể xuất hiện.
