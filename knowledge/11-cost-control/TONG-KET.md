# ⭐ Tổng kết · Cost Control

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ / Khái niệm | Là gì (1 dòng) | Con số phải nhớ | Chọn khi |
|---|---|---|---|
| **Cost Allocation Tags** | Tag hiện trong báo cáo chi phí | `aws:` / `user:` · chờ **24 giờ** | Phân bổ chi phí |
| **Tag Editor** | Sửa tag hàng loạt | Mọi region | Gắn tag thiếu |
| **Trusted Advisor** | Đánh giá best practice | 6 nhóm · full = **Business+** | Kiểm tra account |
| **Service Quotas** | Quản lý giới hạn | Alarm khi gần ngưỡng | Tránh chạm limit |
| **EC2 Instance SP** | Cam kết family + region | **72%** | Workload ổn định |
| **Compute SP** | Cam kết linh hoạt | **66%** · EC2, Fargate, Lambda | Linh hoạt |
| **SageMaker SP** | Cam kết SageMaker | **64%** | ML |
| **S3 Requester Pays** | Requester trả phí tải | Chủ bucket trả lưu trữ | Chia sẻ dataset |
| **AWS Budgets** | Ngân sách + cảnh báo | 4 loại · 5 SNS/budget · 2 free, **$0.02/ngày** | Kiểm soát chi |
| **Budget Actions** | Hành động khi vượt | IAM policy · SCP · stop EC2/RDS | Chặn chi thêm |
| **Cost Explorer** | Phân tích chi phí | Dự báo **12 tháng** | Hiểu chi phí |
| **Compute Optimizer** | Right-sizing ML | Giảm **tới 25%** · RAM cần Agent | Tối ưu kích thước |

## 2. So sánh quan trọng

### EC2 Instance SP vs Compute SP vs RI

| | EC2 Instance SP | Compute SP | Standard RI | Convertible RI |
|---|---|---|---|---|
| Giảm tối đa | 72% | 66% | 72% | 66% |
| Đổi family | ❌ | ✅ | ❌ | ✅ |
| Đổi region | ❌ | ✅ | ❌ | ❌ |
| Fargate/Lambda | ❌ | ✅ | ❌ | ❌ |

### Budgets vs Cost Explorer vs Compute Optimizer vs Trusted Advisor

| Dịch vụ | Câu hỏi |
|---|---|
| **Budgets** | Có **vượt ngân sách** không? → cảnh báo/hành động |
| **Cost Explorer** | Đã/sẽ **tiêu vào đâu**? |
| **Compute Optimizer** | Tài nguyên có **đúng kích thước** không? |
| **Trusted Advisor** | Account có theo **best practice** không? |

### Glacier retrieval

| | Expedited | Standard | Bulk |
|---|---|---|---|
| Flexible | 1–5 phút | 3–5 giờ | 5–12 giờ (free) |
| Deep Archive | – | 12 giờ | 48 giờ |

### Support Plans

| Basic | Developer | Business | Enterprise |
|---|---|---|---|
| Core TA | Core TA, email giờ HC | Full TA + API, 24x7, prod down < 1h | + critical down < 15 phút, TAM |

## 3. Tip nhớ nhanh

- 🧠 **"72 – 66 – 64"**: EC2 Instance SP – Compute SP – SageMaker SP.
- 🧠 **"Instance SP = Ít linh hoạt, giảm nhiều; Compute SP = Co giãn, giảm ít hơn"**.
- 🧠 **"Tag báo cáo = 24 giờ"**, **"aws: không áp ngược"**.
- 🧠 **"Trusted Advisor = Thấy bucket, không thấy object"**.
- 🧠 **"TA theo dõi limit, Service Quotas xin tăng"**.
- 🧠 **"Requester Pays = Người tải trả tiền tải, chủ trả tiền kho"**.
- 🧠 **"Budget Action = 3 chiêu: IAM, SCP, Stop"**.
- 🧠 **"Budgets = Cảnh báo, Explorer = Phân tích, Optimizer = Đổi size"**.
- 🧠 **"Optimizer muốn thấy RAM → Agent"**.
- 🧠 **"Expedited = Express (phút), Bulk = Bèo (rẻ, chậm)"**.
- 🧠 **"Enterprise = 15 phút"**, **"Business = 1 giờ"**.
