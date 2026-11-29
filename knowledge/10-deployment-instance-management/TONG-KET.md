# ⭐ Tổng kết · Deployment & Instance Management

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ | Là gì (1 dòng) | Điểm phải nhớ | Chọn khi |
|---|---|---|---|
| **Elastic Beanstalk** | PaaS cho developer | Single / LB+ASG / ASG only · Worker = SQS · cron.yaml | Deploy nhanh, replatform |
| **CodeDeploy** | Deploy tự động | EC2, ASG, ECS, Lambda · appspec.yml · Canary/Linear/AllAtOnce | Deploy có kiểm soát |
| **CloudFormation** | IaC | DeletionPolicy · Custom resource · StackSets · Drift · Import | Mọi hạ tầng IaC |
| **SAM** | IaC serverless YAML | Chạy local, CodeDeploy traffic shifting | Lambda, API GW |
| **CDK** | IaC bằng ngôn ngữ lập trình | Biên dịch ra CloudFormation | Dev viết hạ tầng |
| **Service Catalog** | Cổng self-service | Product → Portfolio → Control | Governance cho user |
| **SSM Run Command** | Chạy lệnh hàng loạt | Rate/error control, không SSH | Thao tác fleet |
| **SSM Patch Manager** | Vá tự động | Baseline → Group (tag) → Window → `AWS-RunPatchBaseline` | Compliance vá lỗi |
| **SSM Session Manager** | Shell an toàn | Log S3/CloudWatch, CloudTrail `StartSession` | Thay bastion |
| **OpsCenter** | Quản lý OpsItem | Runbook | Xử lý sự cố |
| **Cloud Map** | Service discovery | SDK/API/DNS, health check | Microservices động |

## 2. So sánh quan trọng

### Chiến lược deploy

| Chiến lược | Downtime | Rollback | Chi phí |
|---|---|---|---|
| All at once / in-place | Có thể | Chậm | Thấp |
| Rolling | Không/ít | Trung bình | Thấp |
| Blue/Green | Không | **Nhanh** (chuyển traffic lại) | Cao (gấp đôi tạm thời) |
| Canary / Linear | Không | Nhanh, tự động theo alarm | Trung bình |

### CloudFormation vs SAM vs CDK

| CloudFormation | SAM | CDK |
|---|---|---|
| JSON/YAML mọi tài nguyên | YAML rút gọn cho serverless | Ngôn ngữ lập trình |
| Nền tảng | Biến thành CFN | Biên dịch thành CFN |

### DeletionPolicy

| Retain | Snapshot | Delete |
|---|---|---|
| Mọi resource | EBS, ElastiCache, RDS, Redshift | Mặc định (RDS DBCluster mặc định Snapshot) |

### Các công cụ SSM

| Công cụ | Dùng để |
|---|---|
| Run Command | Chạy lệnh một lần |
| State Manager | Giữ trạng thái cấu hình |
| Automation | Runbook nhiều bước |
| Patch Manager | Vá lỗi |
| Session Manager | Shell |
| Parameter Store | Cấu hình/secret |
| Inventory | Liệt kê phần mềm |
| OpsCenter | Sự cố |

## 3. Tip nhớ nhanh

- 🧠 **"Beanstalk = Bạn chỉ lo code"**; **"Worker = SQS"**.
- 🧠 **"Blue/Green Beanstalk = Swap URL"**.
- 🧠 **"CodeDeploy đi 4 nơi: EC2, ASG, ECS, Lambda"**.
- 🧠 **"ASG blue/green phải có ELB"**.
- 🧠 **"Retain = Giữ hết, Snapshot = Chụp trước khi xóa"** (chỉ dịch vụ có snapshot).
- 🧠 **"Custom resource = Lambda làm thay CFN"** (vd dọn bucket).
- 🧠 **"StackSets = Nhiều account, nhiều region, một phát"**.
- 🧠 **"Drift = Trôi khỏi template"**.
- 🧠 **"CDK = Code, SAM = Serverless, CFN = nền"**.
- 🧠 **"Service Catalog = Thực đơn đã duyệt"**.
- 🧠 **"SSM không thấy máy → Agent, IAM role, mạng"**.
- 🧠 **"Patch: Baseline – Group – Window – RunPatchBaseline"**.
- 🧠 **"Session Manager = Không SSH, không bastion, có log"**.
