# CloudFormation, SAM, CDK & Service Catalog

[⬅ Về mục lục section](README.md)

> ⛔ **Ngoài phạm vi SAP-C03:** **Service Catalog** đã bị bỏ khỏi danh sách in-scope. CloudFormation, SAM, CDK vẫn rất quan trọng (D5). Giữ lại để tham khảo, ưu tiên thấp; có thể gặp làm phương án nhiễu. Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Infrastructure as Code (IaC)** | Định nghĩa hạ tầng bằng **file code** có version, triển khai lặp lại được. |
| **AWS CloudFormation** | Dịch vụ IaC của AWS: khai báo tài nguyên trong **template (JSON/YAML)**, tạo thành **stack**. |
| **Stack** | Tập tài nguyên được tạo/quản lý chung từ một template. |
| **DeletionPolicy** | Thuộc tính quyết định tài nguyên bị **giữ lại (Retain), chụp snapshot (Snapshot) hay xóa (Delete)** khi stack bị xóa. |
| **Custom Resource** | Tài nguyên tùy biến do **Lambda** xử lý (create/update/delete) cho thứ CloudFormation chưa hỗ trợ. |
| **StackSets** | Tạo/cập nhật/xóa stack trên **nhiều account và region** bằng một thao tác. |
| **Drift detection** | Phát hiện tài nguyên **bị sửa thủ công** khác với template. |
| **AWS SAM** | *Serverless Application Model* – framework YAML để định nghĩa và triển khai ứng dụng serverless (biến thành CloudFormation). |
| **AWS CDK** | *Cloud Development Kit* – định nghĩa hạ tầng bằng **ngôn ngữ lập trình** (TypeScript, Python, Java, .NET), **biên dịch thành CloudFormation**. |
| **AWS Service Catalog** | Cổng **tự phục vụ** cho user khởi tạo các **sản phẩm (CloudFormation template) đã được admin phê duyệt**. |

## Nội dung chính

### CloudFormation

> 📖 **Định nghĩa:** Xem bảng trên.

- **IaC** trong AWS, **di chuyển được** stack qua nhiều account và region
- Là **nền tảng** của **Elastic Beanstalk**, **Service Catalog**, **SAM**
- Dịch vụ bắt buộc phải biết

### Giữ dữ liệu khi xóa stack – DeletionPolicy

> 📖 **Định nghĩa:** Xem *DeletionPolicy* ở bảng trên.

| Giá trị | Ý nghĩa | Áp dụng |
|---|---|---|
| **Retain** | Giữ lại tài nguyên | **Mọi resource**, kể cả nested stack |
| **Snapshot** | Chụp snapshot rồi xóa | **EBS Volume, ElastiCache Cluster/ReplicationGroup, RDS DBInstance/DBCluster, Redshift Cluster** (và Neptune, DocumentDB) |
| **Delete** (mặc định) | Xóa | Mặc định — ⚠️ riêng **AWS::RDS::DBCluster mặc định là Snapshot** |

- ⚠️ Xóa S3 bucket: phải **làm rỗng bucket trước** (dùng custom resource)

### Custom Resources (Lambda)

> 📖 **Định nghĩa:** Xem bảng trên.

Use case:
- Tài nguyên AWS **chưa được hỗ trợ** (dịch vụ mới)
- Tài nguyên **on-prem**
- **Làm rỗng S3 bucket** trước khi xóa
- **Lấy AMI ID**
- Bất kỳ logic nào bạn muốn

### StackSets

> 📖 **Định nghĩa:** **Stack instance** là một stack cụ thể (account + region) thuộc một StackSet.

- Tạo/cập nhật/xóa stack trên **nhiều account & region** bằng **một thao tác**
- **Administrator account** tạo StackSets; **target account** chứa stack instance
- Cập nhật StackSet → **mọi stack instance** được cập nhật
- **Automatic Deployment**: tự deploy vào account **mới trong Organization/OU**

### Drift

> 📖 **Định nghĩa:** Xem *Drift detection* ở bảng trên.

- CloudFormation **không ngăn** sửa thủ công
- **Drift detection** trên toàn stack hoặc từng resource (vd SG bị mở 0.0.0.0/0 thủ công)

### Tích hợp Secrets Manager

> 📖 **Định nghĩa:** **Dynamic reference** là cú pháp `{{resolve:secretsmanager:...}}` lấy giá trị secret lúc deploy.

- `AWS::SecretsManager::Secret` **sinh secret** → tham chiếu trong RDS DB instance → `SecretTargetAttachment` **liên kết secret với DB** (để rotation)

### Resource Import

> 📖 **Định nghĩa:** **Resource import** là đưa tài nguyên **đã tồn tại** vào quản lý của stack mà không xóa/tạo lại.

- Import vào stack mới hoặc có sẵn
- Cần: template mô tả **toàn bộ stack** (cũ + mới), **identifier** cho mỗi resource (vd BucketName)
- Mỗi resource import **phải có DeletionPolicy** (giá trị bất kỳ)
- **Không** import cùng resource vào **nhiều stack**

### AWS SAM

> 📖 **Định nghĩa:** Xem bảng trên.

- Toàn bộ cấu hình là **YAML**: `AWS::Serverless::Function`, `SimpleTable`, `Api`, `StateMachine`
- Chạy **Lambda, API Gateway, DynamoDB local**
- Dùng **CodeDeploy** để traffic shifting Lambda
- Dựa trên CloudFormation
- **CI/CD mẫu**: CodePipeline → CodeCommit/GitHub → **CodeBuild** (build, test, package) → **CloudFormation + SAM** → **CodeDeploy** (traffic shifting alias)

### AWS CDK

> 📖 **Định nghĩa:** Xem bảng trên.

- JavaScript/TypeScript, Python, Java, .NET → **biên dịch thành CloudFormation template**
- Deploy **hạ tầng và code ứng dụng cùng lúc**
- Rất hợp cho **Lambda** và **container ECS/EKS**

### Service Catalog ⛔

> 📖 **Định nghĩa:** **Product** là một CloudFormation template; **Portfolio** là tập product; **Constraint/Control** là quyền IAM truy cập portfolio.

- User mới có quá nhiều lựa chọn, dễ tạo stack **không tuân thủ** → admin đưa ra **sản phẩm được duyệt**
- **Admin**: Product (CloudFormation) → Portfolio → Control (IAM permission)
- **User**: xem product list → **launch** → **provisioned product** đã cấu hình & gắn tag đúng
- Quản lý tập trung, hỗ trợ **governance, compliance, consistency**
- User **không cần hiểu sâu AWS**; tích hợp **ServiceNow**
- Control Tower **Account Factory** dùng Service Catalog

## 🎯 Mẹo thi

- "Xóa stack nhưng giữ dữ liệu RDS" → **DeletionPolicy: Snapshot** (hoặc Retain)
- "Xóa stack có bucket S3 chứa dữ liệu" → **custom resource Lambda làm rỗng bucket**
- "Tài nguyên chưa hỗ trợ trong CloudFormation" → **custom resource**
- "Triển khai baseline cho mọi account mới trong org" → **StackSets + automatic deployment**
- "Phát hiện ai sửa SG ngoài CloudFormation" → **drift detection** (hoặc Config)
- "Đưa bucket có sẵn vào stack" → **resource import**
- "Viết hạ tầng bằng Python/TypeScript" → **CDK**
- "Serverless YAML, test Lambda local" → **SAM**
- "User tự tạo môi trường đã chuẩn hóa, không cần quyền rộng" → **Service Catalog**
