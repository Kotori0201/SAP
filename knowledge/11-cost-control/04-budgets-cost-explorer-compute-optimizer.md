# AWS Budgets, Cost Explorer & Compute Optimizer

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Budgets** | Dịch vụ tạo **ngân sách** và gửi cảnh báo (hoặc thực hiện hành động) khi chi phí/mức dùng **vượt hoặc dự báo vượt** ngưỡng. |
| **Budget Action** | Hành động tự động khi budget vượt ngưỡng: **áp IAM policy, áp SCP, stop EC2/RDS**. |
| **AWS Cost Explorer** | Công cụ **trực quan hóa, phân tích** chi phí và mức dùng theo thời gian, **dự báo tới 12 tháng**, gợi ý Savings Plan. |
| **AWS Compute Optimizer** | Dịch vụ dùng **ML** phân tích metric sử dụng để **gợi ý right-sizing** cho EC2, ASG, EBS, Lambda (và hơn nữa). |
| **Right-sizing** | Chọn đúng kích thước tài nguyên theo mức dùng thực tế (không thừa, không thiếu). |
| **Cost and Usage Report (CUR)** | Báo cáo chi phí chi tiết nhất, xuất ra S3, phân tích bằng Athena/QuickSight. |

## Nội dung chính

### AWS Budgets

> 📖 **Định nghĩa:** Xem bảng trên.

- Tạo budget, gửi cảnh báo khi vượt
- **4 loại**: **Usage, Cost, Reservation, Savings Plans**
- Với **RI**: theo dõi utilization; hỗ trợ **EC2, ElastiCache, RDS, Redshift**
- Tới **5 SNS notification/budget**
- Lọc theo: Service, Linked Account, Tag, Purchase Option, Instance Type, Region, AZ, API Operation… (giống Cost Explorer)
- **2 budget miễn phí**, sau đó **$0.02/ngày/budget**

### Budget Actions

> 📖 **Định nghĩa:** Xem bảng trên.

- 3 loại hành động:
  1. **Áp IAM policy** cho user/group/role
  2. **Áp SCP** cho OU
  3. **Stop EC2 hoặc RDS**
- Chạy **tự động** hoặc cần **quy trình phê duyệt**
- Giảm chi tiêu ngoài ý muốn
- Ví dụ: vượt ngưỡng → áp **SCP hạn chế** lên **Dev OU**

### Centralized vs Decentralized Budget Management

> 📖 **Định nghĩa:** **Centralized** – management account đặt budget cho từng member; **Decentralized** – mỗi member account tự có budget (triển khai bằng StackSets).

| **Centralized** | **Decentralized** |
|---|---|
| Management account đặt budget cho member (lọc theo account) | **CloudFormation StackSet** triển khai cấu hình budget vào từng member account |
| Vượt ngưỡng → **SNS** → **Lambda** → **chuyển account sang OU hạn chế** (có SCP) + gửi email | Member nhận **Warning** và **Critical** notification qua SNS/email |

### Cost Explorer

> 📖 **Định nghĩa:** Xem bảng trên.

- Trực quan hóa, hiểu, quản lý chi phí theo thời gian
- **Custom report** phân tích cost & usage
- Mức tổng quan (tổng mọi account) hoặc **tháng, giờ, mức resource**
- Chọn **Savings Plan tối ưu**
- **Dự báo** tới **12 tháng**
- 🆕 **Cost Anomaly Detection** (ML phát hiện chi tiêu bất thường), **Cost Optimization Hub**

### Compute Optimizer

> 📖 **Định nghĩa:** Xem bảng trên.

- Giảm chi phí, tăng hiệu năng bằng **gợi ý tài nguyên tối ưu**
- **Right-size** (over/under provisioned)
- **ML** phân tích cấu hình và metric CloudWatch
- Tài nguyên: **EC2, EC2 ASG, EBS, Lambda** (🆕 thêm ECS on Fargate, RDS, license…)
- Giảm chi phí **tới 25%**
- Export khuyến nghị sang **S3**
- ⚠️ Cần **CloudWatch Agent** để phân tích **RAM**; **không cần** cho CPU, Network, Disk ops

## 🎯 Mẹo thi

- "Cảnh báo khi chi phí tháng dự kiến vượt $10.000" → **AWS Budgets (Cost, forecasted)**
- "Theo dõi mức sử dụng RI" → **Reservation budget**
- "Tự động chặn tạo tài nguyên khi vượt ngân sách" → **Budget Action áp SCP/IAM policy**
- "Tự động stop EC2 dev khi vượt ngân sách" → **Budget Action stop EC2**
- "Phân tích chi phí theo tháng/tag, dự báo 12 tháng" → **Cost Explorer**
- "Phát hiện chi phí tăng bất thường" → **Cost Anomaly Detection** 🆕
- "Gợi ý đổi instance type cho đúng tải" → **Compute Optimizer** (+ Agent cho RAM)
- "Phân tích chi phí chi tiết bằng SQL" → **CUR + Athena**
