# AWS Batch ⛔

[⬅ Về mục lục section](README.md)

> ⛔ **Ngoài phạm vi SAP-C03:** **AWS Batch** đã bị bỏ khỏi danh sách in-scope. Giữ lại để tham khảo, ưu tiên thấp; có thể gặp làm phương án nhiễu. Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Batch** | Dịch vụ managed chạy **batch job dưới dạng Docker image**, tự lập lịch và cấp phát tài nguyên (EC2, Spot, Fargate) phù hợp. |
| **Batch job** | Công việc xử lý có điểm đầu và điểm kết thúc (không phải dịch vụ chạy liên tục). |
| **Job definition** | Mẫu mô tả job: image, vCPU, RAM, IAM role, retry… |
| **Job queue** | Hàng đợi chứa job đã submit, được ánh xạ tới một hoặc nhiều compute environment. |
| **Compute environment** | Tập tài nguyên tính toán chạy job: **managed** (Batch quản lý) hoặc **unmanaged** (bạn quản lý). |
| **Multi-node parallel job** | Một job chạy trên **nhiều EC2 cùng lúc** (1 main node + nhiều child node) cho HPC. |

## Nội dung chính

### Tổng quan ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- Chạy batch job dạng **Docker image**
- Hai lựa chọn:
  1. **Managed Compute Environment**: cấp phát động instance (**EC2 & Spot**) trong VPC, hoặc **Fargate** (serverless hoàn toàn)
  2. **Unmanaged Compute Environment** (ECS & EKS): bạn tự quản lý
- Batch chọn **số lượng và loại instance tối ưu** theo khối lượng và yêu cầu
- Chỉ trả tiền **tài nguyên thực sự dùng**
- Ví dụ: xử lý ảnh hàng loạt, **hàng nghìn job song song**
- **Lập lịch** bằng **EventBridge**; **điều phối** bằng **Step Functions**

### Solution Architecture ⛔

> 📖 **Định nghĩa:** **Event-driven batch** là batch job được kích hoạt bởi sự kiện (vd file mới trong S3).

- User upload vào **S3** → **S3 Event Notification** → **Lambda** gọi API Batch (hoặc **EventBridge** trigger trực tiếp)
- Batch chạy trên **ECS** (EC2 / Spot Fleet / Fargate), **kéo image từ ECR**
- Job lấy file từ S3 → xử lý → ghi file kết quả vào **S3**, metadata vào **DynamoDB**

### Batch vs Lambda ⛔

> 📖 **Định nghĩa:** **Runtime** là môi trường thực thi ngôn ngữ.

| **Lambda** | **Batch** |
|---|---|
| **Giới hạn thời gian** (15 phút) | **Không giới hạn** thời gian |
| Runtime giới hạn (built-in hoặc image cho Lambda) | **Bất kỳ runtime** nào đóng gói được thành Docker image |
| Disk tạm giới hạn | Dùng **EBS / instance store** |
| Serverless | Dựa trên **EC2** (AWS quản lý được) hoặc **Fargate** |

### Compute Environments ⛔

> 📖 **Định nghĩa:** **Managed CE** là môi trường Batch tự quản lý capacity; **Unmanaged CE** là bạn tự quản lý tài nguyên.

- **Managed**:
  - Batch quản lý capacity và loại instance
  - Chọn **EC2 On-Demand hoặc Spot**, **Fargate hoặc Fargate Spot**
  - Đặt **giá tối đa cho Spot**
  - Chạy trong **VPC của bạn** — nếu ở **private subnet**, phải truy cập được **ECS service** qua **NAT** hoặc **VPC Endpoints cho ECS**
  - Đặt **min & max vCPU**; Batch tự tăng/giảm theo số job trong **job queue**
- **Unmanaged** (EC2, ECS, EKS): bạn kiểm soát cấp phát và scale

### Multi Node Mode ⛔

> 📖 **Định nghĩa:** Xem *Multi-node parallel job* ở bảng trên.

- Quy mô lớn, tốt cho **HPC**
- Dùng **nhiều EC2/ECS instance cùng lúc** — tốt cho workload **tightly coupled**
- Đại diện **một job**, chỉ định số node cần tạo: **1 main node + nhiều child node**
- ⚠️ **Không hoạt động với Spot Instances**
- Hiệu quả hơn khi EC2 ở **cluster placement group** (cùng rack, cùng AZ)

## 🎯 Mẹo thi

- "Chạy job > 15 phút, runtime tùy ý" → **Batch** (không phải Lambda)
- "Hàng nghìn job, rẻ" → **Batch + Spot**
- "Batch trong private subnet không chạy job" → thiếu **NAT / VPC endpoint cho ECS**
- "HPC tightly coupled trong Batch" → **multi-node parallel** + **cluster placement group** (không Spot)
- "Chạy batch theo lịch" → **EventBridge Scheduler → Batch**
- "Chuỗi nhiều batch job phụ thuộc nhau" → **Step Functions** (hoặc job dependencies)
