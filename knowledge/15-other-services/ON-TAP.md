# 📝 Ôn tập · Other Services (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Pipeline triển khai lên production phải có trưởng nhóm phê duyệt sau khi test staging xong. Chọn?

- A. Lambda gửi email
- B. CodePipeline manual approval action
- C. CodeBuild
- D. SNS topic

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** Pipeline cần build Docker image và lưu vào registry private của AWS. Chọn?

- A. CodeDeploy → S3
- B. CodeBuild → Amazon ECR
- C. Beanstalk
- D. Lambda

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 3.** Cần tự động phát hiện và vô hiệu hóa AWS access key bị commit nhầm vào repo. Kiến trúc?

- A. Config rule
- B. Repository trigger → Lambda quét credential → gọi IAM vô hiệu hóa key → SNS báo admin
- C. Inspector
- D. Trusted Advisor

<details><summary>Đáp án</summary>

**B.** (GuardDuty/Access Analyzer cũng hỗ trợ phát hiện, nhưng kiến trúc slide là trigger → Lambda.)
</details>

---

**Câu 4.** Cần tạo AMI đã vá lỗi và hardening mỗi tuần, kiểm thử tự động, phân phối tới 4 region và 30 account. Ít vận hành nhất?

- A. Packer trên EC2 tự quản lý
- B. EC2 Image Builder pipeline với distribution settings đa region/account
- C. Tạo AMI thủ công
- D. SSM Run Command

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** Pipeline ở Tooling account cần deploy CloudFormation vào Prod account. Artifact trong S3 mã hóa KMS. Cần làm gì? (chọn 2)

- A. IAM role ở Prod account cho phép Tooling account assume để deploy
- B. Key policy của customer managed KMS key cho phép Prod account giải mã artifact
- C. Dùng AWS managed key `aws/s3`
- D. Tạo IAM user ở Prod

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 6.** ⛔ Công ty muốn bỏ hạ tầng VDI on-prem, cấp desktop Windows cho 3.000 nhân viên, tích hợp AD. Chọn?

- A. AppStream 2.0
- B. Amazon WorkSpaces
- C. EC2 Windows từng người
- D. Device Farm

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** ⛔ Chỉ cho phép truy cập WorkSpaces từ văn phòng; nhân viên đi qua NAT của công ty. Cấu hình?

- A. Security Group với IP private nhân viên
- B. IP Access Control Group cho phép IP public của NAT văn phòng
- C. NACL
- D. WAF

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** ⛔ WorkSpaces phải tiếp tục phục vụ khi region chính lỗi, người dùng dùng cùng một địa chỉ kết nối. Chọn?

- A. Snapshot WorkSpaces
- B. Cross-Region Redirection với connection alias và Route 53 failover
- C. Global Accelerator
- D. CloudFront

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** ⛔ Sinh viên cần dùng phần mềm thiết kế 3D cần GPU từ Chromebook qua trình duyệt, không cấp cả desktop. Chọn?

- A. WorkSpaces
- B. AppStream 2.0 với instance GPU
- C. EC2 G5 public
- D. Lambda

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** ⛔ Đội QA cần chạy test tự động trên 200 mẫu điện thoại Android và iOS thật, có video lỗi. Chọn?

- A. Device Farm
- B. EC2 emulator
- C. CloudWatch Synthetics
- D. AppStream

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 11.** ⛔ Thành phố có 5.000 camera giao thông, cần thu nhận video và nhận diện biển số/khuôn mặt theo thời gian thực. Chọn?

- A. Kinesis Data Streams
- B. Kinesis Video Streams + Rekognition Video
- C. S3 upload mỗi phút
- D. IoT Core

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** ⛔ Kiến trúc đề xuất ghi luồng KVS thẳng vào S3 bằng cấu hình sẵn. Nhận xét?

- A. Đúng
- B. Sai – KVS không output trực tiếp ra S3, phải tự xây consumer
- C. Chỉ đúng với Firehose
- D. Chỉ đúng ở us-east-1

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** ⛔ Hàng triệu cảm biến gửi telemetry qua MQTT; dữ liệu nhiệt độ cao phải kích hoạt Lambda, toàn bộ dữ liệu lưu S3. Chọn?

- A. API Gateway
- B. IoT Core với IoT Rules: rule kích hoạt Lambda và rule gửi Firehose → S3
- C. SQS
- D. Kinesis Video Streams

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** ⛔ Ứng dụng gửi email xác nhận đơn hàng với khối lượng lớn, cần xác thực domain để tránh spam. Chọn?

- A. SNS email
- B. Amazon SES với DKIM và SPF
- C. Pinpoint push
- D. WorkMail

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** ⛔ Cần biết **ngay lập tức** khi email bị bounce hoặc người nhận báo spam để ngừng gửi tới địa chỉ đó. Chọn?

- A. SES configuration set với event destination SNS
- B. CloudTrail
- C. Athena
- D. CloudWatch Logs Insights

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 16.** ⛔ Phòng marketing muốn phân tích tỷ lệ mở và click email theo chiến dịch bằng SQL. Chọn?

- A. SES configuration set → Kinesis Data Firehose → S3 → Athena
- B. SNS → Lambda
- C. CloudTrail Lake
- D. QuickSight trực tiếp SES

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 17.** ⛔ Email marketing gây giảm uy tín gửi, ảnh hưởng email đặt lại mật khẩu. Cách tách biệt?

- A. Dùng domain khác
- B. SES dedicated IP pools riêng cho transactional và marketing (qua configuration sets)
- C. Chuyển sang SNS
- D. Gửi ít hơn

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** ⛔ Marketing cần gửi chiến dịch SMS và email theo phân khúc khách hàng, dùng template, lên lịch và nhận phản hồi. Theo slide, dịch vụ nào?

- A. SNS
- B. SES
- C. Amazon Pinpoint
- D. Connect

<details><summary>Đáp án</summary>

**C.** (Lưu ý AWS đang chuyển tính năng Pinpoint sang dịch vụ khác.)
</details>

---

**Câu 19.** Bộ phận tuân thủ cần tự động phát hiện bucket S3 chứa số CMND, thẻ tín dụng và gửi cảnh báo. Chọn?

- A. GuardDuty
- B. Macie + EventBridge
- C. Inspector
- D. Config

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Đề hỏi: "giải pháp **least operational overhead**" với hai đáp án đúng kỹ thuật: (A) tự viết Lambda chạy hằng ngày kiểm tra và sửa cấu hình, (B) bật tính năng managed có sẵn của dịch vụ làm cùng việc. Nên chọn?

- A. A
- B. B
- C. Cả hai
- D. Không cái nào

<details><summary>Đáp án</summary>

**B.** "Least operational overhead" ưu tiên tính năng managed/native.
</details>
