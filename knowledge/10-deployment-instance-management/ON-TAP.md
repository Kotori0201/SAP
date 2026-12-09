# 📝 Ôn tập · Deployment & Instance Management (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Team developer nhỏ muốn đưa ứng dụng Java/Tomcat lên AWS nhanh, có Load Balancer và Auto Scaling, không muốn quản lý hạ tầng chi tiết. Chọn?

- A. Tự dựng EC2 + ASG + ALB
- B. Elastic Beanstalk (LB + ASG)
- C. Lambda
- D. EKS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** Ứng dụng Beanstalk mất nhiều phút để tạo báo cáo PDF, khiến web chậm. Kiến trúc tốt hơn?

- A. Tăng instance size
- B. Tách sang Worker environment, web tier đẩy job vào SQS
- C. Single instance
- D. Thêm RDS replica

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 3.** Cần deploy phiên bản mới trên Beanstalk không downtime, kiểm thử độc lập và rollback tức thì. Chọn?

- A. All at once
- B. Tạo environment mới (green), deploy v2, kiểm thử rồi Swap URLs
- C. Rolling
- D. Sửa code trực tiếp trên EC2

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 4.** Công ty có 300 server on-prem và EC2, cần deploy ứng dụng tự động theo từng nửa fleet và chạy script kiểm tra sau mỗi giai đoạn. Chọn?

- A. Elastic Beanstalk
- B. CodeDeploy (in-place, appspec.yml với hooks)
- C. CloudFormation
- D. OpsWorks

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** Blue/green cho ứng dụng trên ASG bằng CodeDeploy. Điều kiện bắt buộc?

- A. Có ELB
- B. Dùng Spot
- C. Một AZ
- D. Có RDS

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 6.** Lambda mới cần nhận 10% traffic trong 5 phút, tự rollback nếu lỗi tăng. Chọn?

- A. Thay version trực tiếp
- B. CodeDeploy `Canary10Percent5Minutes` qua alias + CloudWatch Alarm
- C. Route 53 weighted
- D. API Gateway stage mới

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Muốn chạy bộ test tích hợp trước khi bất kỳ traffic nào được chuyển sang Lambda version mới. Chọn?

- A. Post-traffic hook
- B. Pre-traffic hook
- C. EventBridge rule
- D. X-Ray

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** Khi xóa stack CloudFormation, RDS phải được chụp snapshot, còn S3 bucket phải giữ lại. Cấu hình?

- A. RDS: DeletionPolicy Snapshot; S3: DeletionPolicy Retain
- B. Cả hai Snapshot
- C. Cả hai Delete
- D. Termination protection

<details><summary>Đáp án</summary>

**A.** S3 không hỗ trợ Snapshot.
</details>

---

**Câu 9.** Xóa stack thất bại vì S3 bucket còn object. Muốn tự động hóa việc xóa. Chọn?

- A. DeletionPolicy Retain
- B. Custom resource (Lambda) làm rỗng bucket khi stack bị xóa
- C. Bật versioning
- D. Lifecycle rule

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** Mọi account mới gia nhập OU "Workloads" phải tự động có IAM role và Config rule chuẩn. Chọn?

- A. Chạy CloudFormation thủ công
- B. CloudFormation StackSets với service-managed permissions và automatic deployment
- C. Service Catalog
- D. SSM Run Command

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Ai đó sửa Security Group được tạo bởi CloudFormation bằng console. Cách phát hiện bằng CloudFormation?

- A. Change set
- B. Drift detection
- C. StackSets
- D. Stack policy

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** S3 bucket và DynamoDB table tạo thủ công từ trước, nay muốn quản lý bằng CloudFormation mà không xóa/tạo lại. Chọn?

- A. Resource import (mỗi resource có DeletionPolicy và identifier)
- B. Drift detection
- C. Xóa và tạo lại
- D. StackSets

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 13.** Developer muốn định nghĩa hạ tầng ECS bằng TypeScript, cùng repo với code ứng dụng. Chọn?

- A. SAM
- B. AWS CDK
- C. Terraform bắt buộc
- D. Service Catalog

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** ⛔ Nhân viên phòng nghiên cứu cần tự tạo môi trường EC2 + RDS đã được IT phê duyệt, gắn tag đúng, không cấp quyền IAM rộng. Chọn?

- A. Cấp PowerUserAccess
- B. AWS Service Catalog portfolio với launch constraint
- C. CloudFormation console
- D. Elastic Beanstalk

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** Cần chạy một script trên 800 instance Windows và Linux, dừng nếu > 5% lỗi, không mở SSH/RDP. Chọn?

- A. SSH loop
- B. SSM Run Command với rate control và error threshold
- C. User data
- D. CodeDeploy

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** EC2 mới trong private subnet không có NAT không xuất hiện trong Systems Manager. Nguyên nhân có thể? (chọn 2)

- A. Thiếu IAM instance profile cho SSM
- B. Thiếu VPC interface endpoints cho ssm, ssmmessages, ec2messages
- C. Thiếu Elastic IP
- D. Thiếu CloudWatch Agent

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 17.** Vá OS hằng tháng: dev vá thứ 3, prod vá Chủ nhật 2 giờ sáng, theo dõi tuân thủ. Chọn?

- A. Patch Manager: patch group theo tag, hai maintenance window, task `AWS-RunPatchBaseline`
- B. Cron trên từng máy
- C. AMI mới mỗi tháng
- D. Inspector

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 18.** Bảo mật yêu cầu bỏ bastion host, không mở port 22, ghi lại mọi lệnh admin chạy trên server. Chọn?

- A. EC2 Instance Connect
- B. SSM Session Manager với log gửi S3/CloudWatch Logs
- C. VPN
- D. Bastion trong private subnet

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Trước khi ASG terminate instance, phải copy log ứng dụng lên S3. Chọn?

- A. User data
- B. Lifecycle hook (Terminating:Wait) + EventBridge + SSM Automation/Run Command
- C. CloudWatch Agent
- D. DeletionPolicy

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Frontend phải sửa code mỗi khi backend đổi endpoint giữa các version. Muốn frontend tra cứu vị trí backend động, có health check. Chọn?

- A. Hard-code DNS
- B. AWS Cloud Map
- C. Parameter Store
- D. Route 53 public zone

<details><summary>Đáp án</summary>

**B.**
</details>
