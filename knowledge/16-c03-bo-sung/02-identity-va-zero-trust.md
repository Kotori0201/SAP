# 🆕 Identity cho ứng dụng & zero trust (task 2.1)

[⬅ Về mục lục section](README.md)

> Bổ sung các dịch vụ mới trong danh sách in-scope SAP-C03: **IAM Roles Anywhere, EKS Pod Identity, Verified Permissions, Verified Access**, và Cognito ở mức kiến trúc.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **IAM Roles Anywhere** | Cho workload **ngoài AWS** (on-prem, cloud khác) lấy **credential tạm thời** của IAM role bằng **chứng chỉ X.509**. |
| **Trust anchor** | CA (AWS Private CA hoặc CA bên ngoài) mà Roles Anywhere tin tưởng để xác minh chứng chỉ. |
| **Profile (Roles Anywhere)** | Khai báo **role nào** được assume và session policy giới hạn quyền. |
| **EKS Pod Identity** | Gán **IAM role cho pod** EKS qua **Pod Identity Agent**, không cần OIDC provider riêng mỗi cluster. |
| **IRSA** | *IAM Roles for Service Accounts* – cách cũ gán role cho pod qua **OIDC provider** của cluster. |
| **Amazon Cognito user pool** | Thư mục người dùng + **đăng nhập**, phát hành **JWT** (ID/access token), hỗ trợ OAuth 2.0/OIDC, social, SAML. |
| **Amazon Cognito identity pool** | Đổi danh tính (user pool, Google, SAML…) thành **credential AWS tạm thời** để gọi trực tiếp dịch vụ AWS. |
| **Amazon Verified Permissions** | Dịch vụ **phân quyền chi tiết trong ứng dụng** bằng ngôn ngữ policy **Cedar**. |
| **Cedar** | Ngôn ngữ policy mã nguồn mở của AWS: `permit/forbid (principal, action, resource) when {...}`. |
| **AWS Verified Access** | Cho người dùng truy cập **ứng dụng nội bộ không cần VPN**, mỗi request được kiểm tra **danh tính + trạng thái thiết bị** (zero trust). |

## Nội dung chính

### IAM Roles Anywhere

> 📖 **Định nghĩa:** Xem bảng trên. Thay cho việc phát **access key dài hạn** cho server on-prem.

- Luồng: workload có **chứng chỉ X.509** → gọi `CreateSession` (credential helper) → nhận **credential tạm thời** của role.
- Cấu hình: **trust anchor** (Private CA / CA ngoài) + **profile** (role, session policy) + **trust policy** của role cho `rolesanywhere.amazonaws.com`.
- Hạn chế theo thuộc tính chứng chỉ (CN, OU) bằng condition trong trust policy.
- Thu hồi: **CRL** import vào Roles Anywhere.

| Workload ở đâu | Cách lấy quyền AWS |
|---|---|
| EC2 | **Instance profile** |
| On-prem server do SSM quản lý | **SSM hybrid activation** (role cho agent) |
| On-prem/cloud khác, có PKI | **IAM Roles Anywhere** |
| GitHub Actions / CI ngoài | **OIDC federation** (`AssumeRoleWithWebIdentity`) |
| Pod EKS | **EKS Pod Identity** (hoặc IRSA) |

### EKS Pod Identity vs IRSA

> 📖 **Định nghĩa:** Hai cách gán IAM role cho pod.

| | **EKS Pod Identity** | **IRSA** |
|---|---|---|
| Cơ chế | Pod Identity Agent (add-on) + **association** (namespace/service account → role) | OIDC provider của cluster + annotation service account |
| Trust policy role | Principal `pods.eks.amazonaws.com` – **dùng lại cho nhiều cluster** | Gắn với OIDC URL **từng cluster** |
| Session tags | Có (cluster, namespace…) → **ABAC** | Không |
| Khi chọn | Mặc định mới, nhiều cluster | Cluster cũ, Fargate/môi trường chưa hỗ trợ Pod Identity |

### Cognito ở mức kiến trúc

> 📖 **Định nghĩa:** Xác thực người dùng cuối của ứng dụng (khác IAM Identity Center là cho nhân viên vào AWS/ứng dụng doanh nghiệp).

- **User pool** → JWT → **API Gateway Cognito authorizer** / **ALB authenticate-cognito**.
- **Identity pool** → credential AWS → app mobile gọi **S3/DynamoDB trực tiếp**, giới hạn theo `${cognito-identity.amazonaws.com:sub}`.
- **OAuth 2.0 client credentials** (machine-to-machine) với resource server + custom scope.
- Multi-tenant: custom attribute `tenant_id` trong token (xem [01](01-multi-tenant-va-cloud-native-moi.md)).

| Nhu cầu | Chọn |
|---|---|
| Nhân viên SSO vào nhiều account AWS | **IAM Identity Center** |
| Khách hàng đăng ký/đăng nhập app | **Cognito user pool** |
| App cần credential AWS cho từng người dùng | **Cognito identity pool** |
| Quy tắc phân quyền phức tạp trong app (ai sửa được tài liệu nào) | **Verified Permissions** |

### Amazon Verified Permissions

> 📖 **Định nghĩa:** Xem bảng trên. Tách logic phân quyền ra khỏi code ứng dụng.

- **Policy store** chứa policy Cedar + **schema** (entity, action).
- App gọi `IsAuthorized` (hoặc `IsAuthorizedWithToken` với token Cognito/OIDC) → **ALLOW/DENY**.
- Hỗ trợ **RBAC + ABAC**, policy template, kiểm thử và audit tập trung (CloudTrail).
- Có thể làm **Lambda authorizer** cho API Gateway.
- Khác IAM: IAM phân quyền **tài nguyên AWS**; Verified Permissions phân quyền **tài nguyên của ứng dụng bạn**.

### AWS Verified Access

> 📖 **Định nghĩa:** Xem bảng trên. Thay VPN cho truy cập ứng dụng web nội bộ.

- **Trust provider**: danh tính (**IAM Identity Center**, OIDC) + **thiết bị** (CrowdStrike, Jamf, JumpCloud…).
- **Access policy** (Cedar) đánh giá **từng request**, không chỉ lúc kết nối.
- Endpoint: ALB, ENI, network interface; hỗ trợ cả ứng dụng **TCP** (không chỉ HTTP).
- Log tập trung, tích hợp **WAF**.
- So sánh: **Client VPN** = vào cả mạng; **Verified Access** = vào **từng ứng dụng**, kiểm tra liên tục.

## 🎯 Mẹo thi

- "Server on-prem cần gọi S3, cấm access key dài hạn, công ty có PKI" → **IAM Roles Anywhere**.
- "Pod EKS cần quyền DynamoDB, nhiều cluster, ít cấu hình" → **EKS Pod Identity**.
- "Nhân viên truy cập app nội bộ không qua VPN, kiểm tra thiết bị" → **Verified Access**.
- "Phân quyền chi tiết trong app SaaS, tách khỏi code" → **Verified Permissions (Cedar)**.
