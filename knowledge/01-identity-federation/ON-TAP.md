# 📝 Ôn tập · Identity & Federation (20 câu)

[⬅ Về mục lục section](README.md)

> Câu hỏi dạng tình huống theo phong cách SAP. Tự trả lời trước, sau đó bấm **Đáp án** để xem giải thích.

---

**Câu 1.** Một user ở Account A cần đọc bảng DynamoDB trong Account A và ghi kết quả vào S3 bucket ở Account B **trong cùng một lần chạy**. Cách nào phù hợp nhất?

- A. User assume role trong Account B có quyền ghi S3
- B. Thêm bucket policy ở Account B cho phép user Account A ghi vào bucket
- C. Tạo IAM user mới ở Account B
- D. Dùng SCP cho phép truy cập cross-account

<details><summary>Đáp án</summary>

**B.** Khi assume role, user **mất quyền gốc** ở Account A (không đọc DynamoDB được nữa). Resource-based policy cho phép user giữ quyền gốc và truy cập resource ở account khác. SCP không cấp quyền.
</details>

---

**Câu 2.** Công ty SaaS cần truy cập account của khách hàng để quét cấu hình. Khách hàng lo ngại một khách hàng khác của SaaS có thể lợi dụng SaaS truy cập account mình. Giải pháp?

- A. Dùng IAM user với access key dài hạn
- B. Cross-account role có điều kiện `sts:ExternalId` do SaaS cung cấp, duy nhất cho mỗi khách hàng
- C. Bật MFA cho root
- D. Dùng `aws:SourceIp`

<details><summary>Đáp án</summary>

**B.** Đây là bài toán **confused deputy**. External ID do bên thứ 3 tạo, duy nhất cho từng khách hàng, đưa vào trust policy.
</details>

---

**Câu 3.** Lead developer cần tạo IAM role cho Lambda nhưng không được phép tạo role có quyền vượt quá một tập quyền đã định. Cách nào?

- A. Gán `AdministratorAccess` cho lead dev
- B. SCP chặn `iam:CreateRole`
- C. Cấp `iam:CreateRole` với điều kiện `iam:PermissionsBoundary` bắt buộc gắn một managed policy làm permission boundary
- D. Dùng IAM group cho role

<details><summary>Đáp án</summary>

**C.** Permission boundary + điều kiện `iam:PermissionsBoundary` ngăn leo thang quyền khi ủy quyền tạo role/user.
</details>

---

**Câu 4.** SCP gắn ở Root có `FullAWSAccess` và một statement Deny `ec2:*` ở region ngoài `ap-southeast-1`. Admin ở management account tạo EC2 ở `us-west-2`. Kết quả?

- A. Bị từ chối
- B. Thành công vì SCP không áp dụng cho management account
- C. Thành công vì có FullAWSAccess
- D. Thất bại vì thiếu permission boundary

<details><summary>Đáp án</summary>

**B.** SCP **không áp dụng cho management account**.
</details>

---

**Câu 5.** Công ty có 80 account trong Organizations, dùng Okta làm IdP và muốn user/group tự đồng bộ, đăng nhập một lần vào mọi account. Ít vận hành nhất?

- A. Tạo SAML provider trong IAM ở từng account
- B. IAM Identity Center với Okta làm external IdP (SAML 2.0) + SCIM, gán permission set
- C. Custom identity broker
- D. Cognito User Pool

<details><summary>Đáp án</summary>

**B.** Identity Center quản lý tập trung nhiều account; SCIM đồng bộ user/group tự động.
</details>

---

**Câu 6.** IdP nội bộ của công ty **không hỗ trợ SAML 2.0**. Nhân viên cần truy cập AWS Console. Giải pháp?

- A. Web Identity Federation
- B. Custom identity broker dùng `GetFederationToken`/`AssumeRole` và trả về sign-in URL
- C. AD Connector
- D. Cognito Identity Pool

<details><summary>Đáp án</summary>

**B.** IdP không tương thích SAML → tự viết identity broker.
</details>

---

**Câu 7.** Ứng dụng mobile cho phép đăng nhập bằng Google/Facebook và cả người dùng khách (guest). Mỗi user chỉ được truy cập thư mục S3 riêng của mình. Giải pháp?

- A. IAM user cho mỗi người dùng
- B. Cognito Identity Pool + policy dùng `${cognito-identity.amazonaws.com:sub}`
- C. `AssumeRoleWithWebIdentity` trực tiếp từ app
- D. S3 pre-signed URL do admin tạo

<details><summary>Đáp án</summary>

**B.** Cognito Identity Pool hỗ trợ guest và các IdP công khai; biến `sub` giới hạn theo từng user. Gọi trực tiếp `AssumeRoleWithWebIdentity` không được khuyến nghị.
</details>

---

**Câu 8.** Công ty muốn user giữ hoàn toàn trên AD on-prem, không đồng bộ lên AWS, nhưng đăng nhập được WorkSpaces và Console. Có Direct Connect. Chọn?

- A. AWS Managed Microsoft AD
- B. Simple AD
- C. AD Connector
- D. Cognito

<details><summary>Đáp án</summary>

**C.** AD Connector là proxy chuyển xác thực về AD on-prem, không lưu user trên AWS. Cần VPN/DX.
</details>

---

**Câu 9.** Cần chạy RDS for SQL Server với Windows Authentication, user nằm ở AD on-prem. Giải pháp?

- A. AD Connector
- B. AWS Managed Microsoft AD + forest trust với AD on-prem
- C. Simple AD
- D. IAM DB authentication

<details><summary>Đáp án</summary>

**B.** RDS SQL Server cần Managed Microsoft AD; trust giúp user on-prem xác thực. AD Connector không hỗ trợ RDS SQL Server.
</details>

---

**Câu 10.** Account vừa được **mời** vào Organization. Management account không quản trị được account đó. Nguyên nhân?

- A. Thiếu SCP
- B. Chưa bật All Features
- C. OrganizationAccountAccessRole không được tự tạo với account được mời, phải tạo thủ công
- D. Account cần Control Tower

<details><summary>Đáp án</summary>

**C.** Role này chỉ tự tạo khi account được **tạo mới** qua Organizations.
</details>

---

**Câu 11.** Bắt buộc mọi EC2 tạo mới phải có tag `CostCenter`. Cách nào?

- A. Tag Policy
- B. SCP Deny `ec2:RunInstances` khi `Null: aws:RequestTag/CostCenter = true`
- C. AWS Config rule
- D. Permission boundary

<details><summary>Đáp án</summary>

**B.** Tag Policy chỉ chuẩn hóa định dạng tag, không bắt buộc phải có tag. Config chỉ phát hiện sau khi tạo.
</details>

---

**Câu 12.** Cần đảm bảo chỉ principal thuộc Organization mới đọc được S3 bucket và KMS key, kể cả khi account mới gia nhập. Cách gọn nhất?

- A. Liệt kê từng account ID trong policy
- B. Điều kiện `aws:PrincipalOrgID` trong resource policy (hoặc RCP)
- C. SCP ở Root
- D. VPC endpoint

<details><summary>Đáp án</summary>

**B.** `aws:PrincipalOrgID` tự áp cho account mới. RCP là cách mới để ép trên toàn org.
</details>

---

**Câu 13.** Muốn sinh IAM policy least privilege cho một role dựa trên hoạt động thực tế trong 60 ngày qua. Dùng gì?

- A. Access Advisor
- B. IAM Access Analyzer policy generation (từ CloudTrail)
- C. AWS Config
- D. Trusted Advisor

<details><summary>Đáp án</summary>

**B.** Access Analyzer sinh policy từ CloudTrail, tối đa 90 ngày.
</details>

---

**Câu 14.** Credential tạm của một role bị lộ. Cần vô hiệu hóa ngay mọi session đang hoạt động của role mà không xóa role. Cách nào?

- A. Xóa role
- B. Revoke active sessions (gắn policy Deny theo `aws:TokenIssueTime`)
- C. Đổi trust policy
- D. Bật MFA

<details><summary>Đáp án</summary>

**B.** `AWSRevokeOlderSessions` chặn mọi credential phát hành trước thời điểm thu hồi.
</details>

---

**Câu 15.** Nhiều account trong Organization cần đặt EC2 vào chung một VPC và giao tiếp bằng private IP, giảm số VPC phải quản lý. Giải pháp?

- A. VPC Peering
- B. Transit Gateway
- C. VPC sharing qua AWS RAM
- D. PrivateLink

<details><summary>Đáp án</summary>

**C.** VPC sharing chia sẻ subnet cho participant account trong cùng org.
</details>

---

**Câu 16.** 30 VPC ở 30 account cần forward truy vấn DNS `corp.local` về DNS on-prem. Tối ưu nhất?

- A. Outbound endpoint ở mỗi VPC
- B. Một Outbound endpoint + forwarding rule ở account trung tâm, share rule qua RAM để các account associate
- C. Private hosted zone mỗi VPC
- D. DNS server trên EC2 mỗi VPC

<details><summary>Đáp án</summary>

**B.** Share Resolver rule qua RAM giúp quản lý tập trung.
</details>

---

**Câu 17.** Cần dựng landing zone multi-account chuẩn, có Log Archive và Audit account, guardrail phòng ngừa và phát hiện, tạo account mới theo baseline. Ít công sức nhất?

- A. Tự dựng Organizations + Config + CloudTrail
- B. AWS Control Tower với Account Factory
- C. CloudFormation StackSets
- D. Service Catalog

<details><summary>Đáp án</summary>

**B.** Control Tower dựng landing zone, guardrail và Account Factory.
</details>

---

**Câu 18.** Trong Control Tower, muốn **chặn trước** việc tạo S3 bucket không mã hóa bằng CloudFormation. Loại control nào?

- A. Detective
- B. Preventive
- C. Proactive
- D. Elective

<details><summary>Đáp án</summary>

**C.** Proactive control dùng CloudFormation Hooks để kiểm tra trước khi resource được tạo.
</details>

---

**Câu 19.** Policy có `"Condition": {"ForAllValues:StringEquals": {"aws:TagKeys": ["Env","Owner"]}}`. Request tạo resource **không có tag nào**. Kết quả điều kiện?

- A. False
- B. True
- C. Lỗi cú pháp
- D. Tùy service

<details><summary>Đáp án</summary>

**B.** `ForAllValues` trả về true với tập rỗng → muốn bắt buộc có tag phải thêm `Null`.
</details>

---

**Câu 20.** Một AWS service (CloudTrail) ghi log vào S3 bucket của bạn. Cần chống confused deputy để service đó chỉ ghi khi hành động cho trail của account bạn. Cách nào?

- A. External ID
- B. `aws:SourceArn` / `aws:SourceAccount` trong bucket policy
- C. `aws:PrincipalOrgID`
- D. MFA

<details><summary>Đáp án</summary>

**B.** Với AWS service làm deputy, dùng `aws:SourceArn`/`aws:SourceAccount`. External ID dành cho bên thứ 3.
</details>
