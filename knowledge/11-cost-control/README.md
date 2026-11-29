# 11 · Cost Control

> Nguồn: Slide Stephane Maarek SAP v38 (trang 583–610) + section *Cost Control* trên Udemy, có bổ sung cập nhật AWS (🆕). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Cost-optimized architecture design

## 📖 Định nghĩa tổng quan

- **Cost visibility:** biết tiền đang tiêu vào đâu (tags, Cost Explorer, CUR).
- **Cost governance:** kiểm soát chi tiêu bằng ngân sách và hành động (Budgets, Budget Actions, SCP).
- **Pricing model:** cách mua tài nguyên (On-Demand, Spot, RI, Savings Plans).
- **Right-sizing:** chọn đúng kích thước theo mức dùng thực tế (Compute Optimizer).
- **Storage tiering:** chuyển dữ liệu sang lớp rẻ hơn (S3 lifecycle, Intelligent-Tiering).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | Cost Allocation Tags, Tag Editor, Trusted Advisor, Support Plans, Service Quotas | [01-tags-trusted-advisor-service-quotas.md](01-tags-trusted-advisor-service-quotas.md) |
| 2 | EC2 pricing, Savings Plans, Reserved Instances | [02-ec2-pricing-savings-plans-ri.md](02-ec2-pricing-savings-plans-ri.md) |
| 3 | Tối ưu chi phí S3 | [03-s3-cost-optimization.md](03-s3-cost-optimization.md) |
| 4 | Budgets, Cost Explorer, Compute Optimizer | [04-budgets-cost-explorer-compute-optimizer.md](04-budgets-cost-explorer-compute-optimizer.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Báo cáo chi phí theo dự án | **Cost Allocation Tags** |
| Tìm tài nguyên thiếu tag | **Tag Editor** |
| Chuẩn hóa tag toàn org | **Tag Policies** |
| Cảnh báo gần chạm service limit | **Service Quotas alarm** / Trusted Advisor |
| Tự động kiểm tra best practice qua API | **Trusted Advisor + Support API (Business+)** |
| Workload ổn định cùng family/region | **EC2 Instance Savings Plan** (72%) |
| Linh hoạt EC2/Fargate/Lambda, đổi region | **Compute Savings Plan** (66%) |
| Không chia sẻ RI cho account | **Tắt RI/SP sharing** ở management account |
| Gia hạn RI liền mạch | **Queued RI purchase** |
| Đối tác trả tiền tải dataset | **S3 Requester Pays** |
| Mẫu truy cập không biết trước | **S3 Intelligent-Tiering** |
| Lấy Glacier gấp | **Expedited** |
| Cảnh báo vượt ngân sách | **AWS Budgets** |
| Chặn tiêu thêm khi vượt ngân sách | **Budget Action (SCP / IAM / stop EC2-RDS)** |
| Chuyển account vượt ngân sách sang OU hạn chế | Budgets → SNS → **Lambda move account** |
| Phân tích & dự báo chi phí | **Cost Explorer** |
| Chi phí bất thường | **Cost Anomaly Detection** 🆕 |
| Right-size EC2/Lambda/EBS | **Compute Optimizer** |

## Bẫy hay gặp trong đề

- ❌ "Cost allocation tag áp cho tài nguyên cũ" → AWS-generated tag **không áp ngược**.
- ❌ "Tag hiện ngay trong báo cáo" → chờ **tới 24 giờ**.
- ❌ "Trusted Advisor thấy object public trong bucket" → chỉ bucket.
- ❌ "Trusted Advisor tăng limit" → chỉ **theo dõi**; tăng qua **Service Quotas / Support**.
- ❌ "Requester Pays → requester trả cả phí lưu trữ" → **chủ bucket** trả lưu trữ.
- ❌ "Compute Optimizer thấy RAM sẵn" → cần **CloudWatch Agent**.
- ❌ "Compute SP giảm nhiều hơn EC2 Instance SP" → **ngược lại** (66% < 72%).
