# 10 · Deployment & Instance Management

> Nguồn: Slide Stephane Maarek SAP v38 (trang 549–582) + section *Deployment & Instance Management* trên Udemy, có bổ sung cập nhật AWS (🆕). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Operational excellence & automation (DevSecOps, multi-account deployment pipelines)

## 📖 Định nghĩa tổng quan

- **Deployment strategy:** cách đưa phiên bản mới vào môi trường (in-place, rolling, blue/green, canary, linear).
- **Infrastructure as Code:** hạ tầng định nghĩa bằng code, có version.
- **CI/CD:** *Continuous Integration / Continuous Delivery* – tự động build, test, deploy.
- **Configuration management:** quản lý cấu hình, vá lỗi, lệnh trên fleet server (Systems Manager).
- **Service discovery:** ứng dụng tự tìm vị trí service khác lúc chạy (Cloud Map).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | Elastic Beanstalk | [01-elastic-beanstalk.md](01-elastic-beanstalk.md) |
| 2 | CodeDeploy | [02-codedeploy.md](02-codedeploy.md) |
| 3 | CloudFormation, SAM, CDK, Service Catalog ⛔ | [03-cloudformation-sam-cdk-service-catalog.md](03-cloudformation-sam-cdk-service-catalog.md) |
| 4 | Systems Manager & Cloud Map | [04-systems-manager-va-cloud-map.md](04-systems-manager-va-cloud-map.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

> ⛔ = ngoài phạm vi SAP-C03 (giữ lại để tham khảo, ưu tiên thấp). Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Developer chỉ deploy code | **Elastic Beanstalk** |
| Tác vụ nền lâu trong Beanstalk | **Worker tier (SQS)** + `cron.yaml` |
| Blue/green Beanstalk | Environment mới + **Swap URLs** |
| Deploy lên EC2/on-prem không Beanstalk | **CodeDeploy** |
| Blue/green ASG | CodeDeploy (ASG mới, cần ELB) |
| Lambda canary + rollback alarm | **CodeDeploy + alias** |
| ECS blue/green | **CodeDeploy task set** |
| Giữ dữ liệu khi xóa stack | **DeletionPolicy Retain/Snapshot** |
| Xóa bucket có dữ liệu bằng stack | **Custom resource** |
| Baseline cho mọi account mới | **StackSets automatic deployment** |
| Phát hiện sửa thủ công | **Drift detection** |
| Đưa tài nguyên có sẵn vào stack | **Resource import** |
| IaC bằng ngôn ngữ lập trình | **CDK** |
| Serverless YAML | **SAM** |
| Self-service sản phẩm đã duyệt | **Service Catalog** |
| Chạy lệnh nhiều instance | **SSM Run Command** |
| Vá theo lịch | **Patch Manager** |
| Shell không SSH | **Session Manager** |
| Gom log trước terminate | Lifecycle hook + EventBridge + **SSM Automation** |
| Xử lý sự cố tập trung | **OpsCenter** |
| Service discovery động | **Cloud Map** |

## Bẫy hay gặp trong đề

- ❌ "Blue/green là tính năng sẵn của Beanstalk" → tự tạo environment + **Swap URLs**.
- ❌ "CodeDeploy blue/green ASG không cần ELB" → **bắt buộc ELB**.
- ❌ "DeletionPolicy Snapshot cho S3/EC2" → chỉ EBS, ElastiCache, RDS, Redshift…
- ❌ "RDS DBCluster mặc định Delete" → mặc định **Snapshot**.
- ❌ "Import một resource vào nhiều stack" → **không được**.
- ❌ "CloudFormation ngăn sửa thủ công" → chỉ **phát hiện drift**.
- ❌ "Session Manager cần mở port 22" → **không cần**.
