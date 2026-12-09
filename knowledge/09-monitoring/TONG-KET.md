# ⭐ Tổng kết · Monitoring

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ | Là gì (1 dòng) | Con số phải nhớ | Chọn khi |
|---|---|---|---|
| **CloudWatch Metrics** | Metric theo thời gian | EC2 **5 phút** / detailed **1 phút** · custom **1 phút** / high-res **1 giây** | Giám sát số liệu |
| **CloudWatch Alarms** | Cảnh báo theo metric | Hành động: EC2 action, ASG, SNS | Tự động phản ứng |
| **Synthetics** | Canary mô phỏng user | Node.js/Python, headless Chrome | Phát hiện lỗi sớm |
| **CloudWatch Logs** | Lưu & truy vấn log | Export S3 **≤ 12 giờ** · retention tới 10 năm | Log tập trung |
| **Logs Insights** | Query log | – | Phân tích log ad-hoc |
| **Subscription filter** | Stream log | Lambda/KDS real-time · Firehose near real-time | Đẩy log đi |
| **EventBridge** | Event bus | Default / Partner / Custom · archive & replay | Tự động hóa theo sự kiện |
| **X-Ray** | Distributed tracing | Beanstalk có sẵn agent | Debug microservices |
| **Health Dashboard** | Sự cố AWS của bạn | Global, Health API | Bảo trì, outage |

## 2. So sánh quan trọng

### CloudWatch vs CloudTrail vs Config vs X-Ray

| Dịch vụ | Trả lời câu hỏi |
|---|---|
| **CloudWatch** | Hệ thống **đang chạy thế nào**? (metric, log, alarm) |
| **CloudTrail** | **Ai** đã gọi **API nào**? |
| **Config** | **Cấu hình** tài nguyên thay đổi ra sao, có **tuân thủ** không? |
| **X-Ray** | Request **chậm/lỗi ở service nào**? |

### Đưa log đi đâu, nhanh cỡ nào

| Cách | Tốc độ |
|---|---|
| Export S3 (`CreateExportTask`) | Tới 12 giờ |
| Subscription → Firehose | Near real time |
| Subscription → Lambda / KDS | Real time |

### Run Command vs State Manager

| Run Command | State Manager |
|---|---|
| Chạy một lần | Duy trì trạng thái mong muốn liên tục |

### Health Dashboard vs Service Health Dashboard ⛔

| AWS Health Dashboard | Service Health Dashboard |
|---|---|
| Sự kiện **của account bạn** | Trạng thái **công khai** mọi dịch vụ |
| EventBridge được | Không qua EventBridge |

## 3. Tip nhớ nhanh

- 🧠 **"5 – 1 – 1"**: EC2 mặc định 5 phút, detailed 1 phút, high-res 1 giây.
- 🧠 **"RAM cần Agent"**.
- 🧠 **"Export = Chậm (12h), Subscription = Suối chảy"**.
- 🧠 **"Watch = Xem số, Trail = Dấu vết API, Config = Cấu hình, X-Ray = Chụp xuyên request"**.
- 🧠 **"Canary = Chim báo mỏ"** – phát hiện lỗi trước khách hàng.
- 🧠 **"EventBridge = cầu nối mọi sự kiện"**, gom toàn org bằng **resource policy**.
- 🧠 **"Health = Sức khỏe của MÌNH"**, không phải trang công khai.
- 🧠 **"Beanstalk có X-Ray sẵn"**.
