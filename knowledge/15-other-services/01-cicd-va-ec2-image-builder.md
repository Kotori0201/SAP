# CI/CD trên AWS & EC2 Image Builder

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Continuous Integration (CI)** | Developer **push code thường xuyên**; build server **tự build & test** ngay, báo kết quả sớm. |
| **Continuous Delivery (CD)** | Đảm bảo phần mềm **phát hành được bất cứ lúc nào**, triển khai **tự động, thường xuyên** (từ "3 tháng một lần" sang "5 lần một ngày"). |
| **AWS CodePipeline** | Dịch vụ **điều phối pipeline CI/CD** (source → build → test → deploy). |
| **AWS CodeBuild** | Dịch vụ **build & test** managed, trả theo phút. |
| **AWS CodeCommit** | Kho Git managed của AWS (⚠️ **không nhận khách hàng mới từ 7/2024**). |
| **CodeStar Connections (CodeConnections)** | Kết nối CodePipeline với **GitHub/GitLab/Bitbucket** qua GitHub App (thay webhook/polling). |
| **Manual approval action** | Bước trong CodePipeline **dừng chờ người phê duyệt**. |
| **EC2 Image Builder** | Dịch vụ **tự động tạo, bảo trì, kiểm thử và phân phối AMI/container image**; miễn phí (chỉ trả tài nguyên). |

## Nội dung chính

### Technology stack CI/CD

> 📖 **Định nghĩa:** **Provision** là tạo hạ tầng để chạy ứng dụng.

| Code | Build & Test | Deploy | Provision |
|---|---|---|---|
| CodeCommit / **GitHub** / bên thứ 3 | **CodeBuild** / Jenkins / CI bên thứ 3 | **CodeDeploy** / Beanstalk | Beanstalk / EC2 fleet (**CloudFormation**) |

- **Điều phối**: **CodePipeline**

### Kiến trúc CI/CD

> 📖 **Định nghĩa:** **Branch-based pipeline** là mỗi nhánh (dev, prod) có pipeline riêng triển khai tới môi trường tương ứng.

- **DEV pipeline**: nhánh dev → CodeBuild → CodeDeploy → **Beanstalk DEV**
- **PROD pipeline**: pull request & merge vào nhánh prod → CodeBuild → CodeDeploy → **Beanstalk PROD**

### Good to know

> 📖 **Định nghĩa:** Xem *Manual approval action* ở bảng trên.

- **Manual approval stage** trong CodePipeline
- Unit test: Source → **CodeBuild (run tests)**
- Build & lưu **Docker image**: **CodeBuild → ECR**
- **Triển khai CloudFormation tự động** bằng CodePipeline
- **Repo trigger → Lambda** quét **access key bị lộ** trong code push → **vô hiệu hóa key qua IAM** + thông báo **SNS**
- GitHub: v1 dùng polling/webhook → v2 dùng **CodeStar Source Connection (GitHub App)**

### 🆕 DevSecOps & pipeline đa account (chủ đề SAP-C03)

> 📖 **Định nghĩa:** **DevSecOps** là tích hợp bảo mật vào mọi bước của pipeline (shift-left).

- **Quét lỗ hổng trong pipeline**: **Inspector** (ECR image, code security), CodeGuru Security/Reviewer, SAST/DAST bên thứ 3 trong **CodeBuild**
- **Pipeline đa account**: pipeline ở **Tooling account** → **cross-account role** deploy vào Dev/Test/Prod; artifact S3 mã hóa **KMS customer managed key** có key policy cho account đích; **CloudFormation StackSets** cho baseline
- **Policy-as-code**: CloudFormation Guard, **CloudFormation Hooks**, Control Tower proactive controls
- **Secrets** trong pipeline: Secrets Manager / Parameter Store, không hard-code

### EC2 Image Builder

> 📖 **Định nghĩa:** Xem bảng trên. **Golden AMI** là AMI chuẩn đã cài sẵn phần mềm, bản vá và cấu hình bảo mật.

- Tự động **tạo, bảo trì, xác thực, kiểm thử** AMI (và container image)
- **Lịch chạy** (hằng tuần, khi package cập nhật…)
- **Miễn phí** (trả tài nguyên bên dưới)
- **Phân phối AMI tới nhiều region và nhiều account**
- Luồng: Builder EC2 (áp **build components**) → **AMI mới** → Test EC2 (**test suite**: AMI chạy được, an toàn?) → **distribute**
- **Kiến trúc CI/CD**: CodePipeline – Stage 1 build code (CodeBuild) → Stage 2 build AMI (CloudFormation → **Image Builder**) → Stage 3 rollout (CloudFormation **rolling update** ASG)

## 🎯 Mẹo thi

- "Pipeline cần người duyệt trước khi lên prod" → **CodePipeline manual approval**
- "Build Docker image và đẩy lên registry" → **CodeBuild → ECR**
- "Phát hiện access key lộ khi push code" → **repo trigger → Lambda → IAM disable + SNS**
- "Tạo golden AMI vá lỗi hằng tuần, phân phối 5 region, 20 account" → **EC2 Image Builder**
- "Deploy từ Tooling account sang Prod account" → **cross-account role + KMS key policy** cho artifact
- "Quét lỗ hổng image trong pipeline" → **Inspector / ECR enhanced scanning**
