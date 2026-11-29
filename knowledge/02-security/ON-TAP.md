# 📝 Ôn tập · Security (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Cần nhận thông báo **ngay lập tức** khi ai đó xóa một bảng DynamoDB. Nhanh nhất?

- A. CloudTrail → S3 → Athena
- B. CloudTrail → CloudWatch Logs metric filter
- C. EventBridge rule cho API `DeleteTable` → SNS
- D. AWS Config rule

<details><summary>Đáp án</summary>

**C.** EventBridge là cách nhanh nhất để phản ứng với API call. S3 ghi theo chu kỳ ~5 phút.
</details>

---

**Câu 2.** Cần log CloudTrail cho mọi account trong org, gửi về bucket trung tâm, member account **không tắt được**. Chọn?

- A. Trail ở từng account
- B. Organization trail từ management account
- C. Config aggregator
- D. SCP cấm tắt CloudTrail

<details><summary>Đáp án</summary>

**B.** Organization trail áp cho mọi account; member không sửa/xóa được. (SCP cũng có thể bổ sung.)
</details>

---

**Câu 3.** Ứng dụng cần mã hóa file 500 MB bằng KMS. Cách đúng?

- A. Gọi `Encrypt` trực tiếp
- B. Envelope encryption với `GenerateDataKey`
- C. Chia file thành nhiều phần 4 KB
- D. Dùng SSE-C

<details><summary>Đáp án</summary>

**B.** `Encrypt` chỉ tối đa 4 KB; dữ liệu lớn dùng data key.
</details>

---

**Câu 4.** Đối tác **không có tài khoản AWS** cần mã hóa dữ liệu trước khi gửi cho bạn; chỉ bạn giải mã được. Chọn?

- A. KMS symmetric key
- B. KMS asymmetric key, chia sẻ public key cho đối tác
- C. SSE-S3
- D. Secrets Manager

<details><summary>Đáp án</summary>

**B.** Public key tải về được để mã hóa bên ngoài AWS; private key không rời KMS.
</details>

---

**Câu 5.** Yêu cầu tuân thủ: khóa phải nằm trong HSM **single-tenant** do công ty kiểm soát, nhưng vẫn muốn S3/EBS tích hợp KMS bình thường. Chọn?

- A. BYOK
- B. KMS Custom Key Store dựa trên CloudHSM
- C. AWS managed key
- D. Multi-Region key

<details><summary>Đáp án</summary>

**B.** Custom Key Store giữ key material trong CloudHSM cluster của bạn mà vẫn dùng API KMS.
</details>

---

**Câu 6.** Bạn import key material (BYOK) vào KMS. Đội bảo mật yêu cầu xoay khóa hằng năm. Điều gì đúng?

- A. Bật automatic rotation
- B. Không có automatic rotation, phải xoay thủ công (tạo key mới, đổi alias)
- C. KMS tự xoay mỗi 90 ngày
- D. Không xoay được

<details><summary>Đáp án</summary>

**B.** Key EXTERNAL không hỗ trợ automatic rotation.
</details>

---

**Câu 7.** Dùng DynamoDB Global Tables ở 2 region, ứng dụng mã hóa phía client và cần giải mã ở cả hai region **không gọi cross-region**. Chọn?

- A. Hai KMS key độc lập
- B. KMS Multi-Region key
- C. CloudHSM
- D. SSE-S3

<details><summary>Đáp án</summary>

**B.** Multi-Region key có cùng key material ở nhiều region.
</details>

---

**Câu 8.** Chia sẻ snapshot RDS mã hóa sang account khác thất bại. Snapshot đang mã hóa bằng `aws/rds`. Cách khắc phục?

- A. Copy snapshot, re-encrypt bằng customer managed key, sửa key policy cho account đích, rồi share
- B. Bật public snapshot
- C. Dùng SCP
- D. Không thể chia sẻ

<details><summary>Đáp án</summary>

**A.** AWS managed key không chia sẻ cross-account được.
</details>

---

**Câu 9.** Tự động xoay mật khẩu Aurora mỗi 30 ngày, ứng dụng ECS lấy mật khẩu mới, ít vận hành nhất?

- A. Parameter Store SecureString + EventBridge + Lambda
- B. Secrets Manager rotation + ECS task definition tham chiếu secret
- C. Lưu trong biến môi trường
- D. KMS

<details><summary>Đáp án</summary>

**B.** Secrets Manager có sẵn Lambda rotation cho Aurora/RDS.
</details>

---

**Câu 10.** Chia sẻ secret trong Secrets Manager cho Lambda ở account khác. Cần làm gì? (chọn 2)

- A. Resource policy của secret cho phép account đích `GetSecretValue`
- B. Key policy của customer managed KMS key cho phép account đích `kms:Decrypt`
- C. Dùng `aws/secretsmanager` key
- D. Tạo IAM user ở account nguồn

<details><summary>Đáp án</summary>

**A và B.** Secret mã hóa bằng AWS managed key không share cross-account được.
</details>

---

**Câu 11.** Ứng dụng có ALB ở 3 region, cần HTTPS bằng chứng chỉ ACM. Làm sao?

- A. Cấp cert ở us-east-1 rồi copy sang region khác
- B. Cấp cert ACM ở từng region
- C. Dùng một cert cho cả 3 ALB
- D. Cài cert lên EC2

<details><summary>Đáp án</summary>

**B.** ACM theo region, không copy cert giữa region (riêng CloudFront dùng us-east-1).
</details>

---

**Câu 12.** Yêu cầu private key TLS **không bao giờ rời thiết bị phần cứng** và cần tăng tốc TLS cho web server trên EC2. Chọn?

- A. ACM trên ALB
- B. CloudHSM SSL offloading
- C. KMS
- D. NLB TLS listener

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** Upload vào bucket dùng SSE-KMS báo AccessDenied dù user có `s3:PutObject`. Thiếu quyền gì?

- A. `s3:GetObject`
- B. `kms:GenerateDataKey` (và `kms:Decrypt` cho multipart)
- C. `iam:PassRole`
- D. `s3:PutBucketPolicy`

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Quy định tài chính: object không ai được xóa/ghi đè trong 7 năm, kể cả root. Chọn?

- A. Versioning + MFA Delete
- B. S3 Object Lock – Governance mode
- C. S3 Object Lock – Compliance mode
- D. Bucket policy Deny DeleteObject

<details><summary>Đáp án</summary>

**C.** Compliance mode không ai rút ngắn hay xóa được.
</details>

---

**Câu 15.** Website sau CloudFront + ALB bị một dải IP tấn công. NACL trên subnet ALB không hiệu quả. Vì sao và giải pháp?

- A. NACL sai rule; sửa rule
- B. ALB chỉ thấy IP của CloudFront; dùng WAF IP set trên CloudFront
- C. Dùng Security Group Deny
- D. Bật Shield Standard

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Công ty có 120 account, muốn áp cùng bộ WAF rule cho mọi ALB/CloudFront, kể cả account và resource mới. Chọn?

- A. WAF ở từng account
- B. AWS Firewall Manager (cần Organizations + Config)
- C. Shield Advanced
- D. Security Hub

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** Ứng dụng thường xuyên bị DDoS lớn, cần đội chuyên gia AWS 24/7 và được bảo vệ khỏi hóa đơn tăng đột biến do DDoS. Chọn?

- A. Shield Standard
- B. Shield Advanced
- C. WAF rate-based rule
- D. GuardDuty

<details><summary>Đáp án</summary>

**B.** SRT 24/7 và cost protection chỉ có ở Shield Advanced.
</details>

---

**Câu 18.** Cần tự động phát hiện và **sửa** Security Group mở SSH ra 0.0.0.0/0 trên mọi account. Chọn?

- A. GuardDuty
- B. AWS Config rule + auto remediation bằng SSM Automation
- C. Inspector
- D. SCP

<details><summary>Đáp án</summary>

**B.** Config phát hiện, SSM Automation sửa. SCP thì ngăn trước, không sửa cái đã có.
</details>

---

**Câu 19.** Phát hiện EC2 đang giao tiếp với IP đào tiền mã hóa đã biết. Dịch vụ nào phát hiện? Dịch vụ nào điều tra root cause?

- A. Inspector / Security Hub
- B. GuardDuty / Detective
- C. Macie / Config
- D. Config / CloudTrail

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Pipeline CI/CD cần quét lỗ hổng thư viện ngôn ngữ (vd npm, pip) trong container image khi push lên ECR và quét liên tục khi có CVE mới. Chọn?

- A. ECR basic scanning
- B. ECR enhanced scanning (Amazon Inspector)
- C. GuardDuty
- D. Macie

<details><summary>Đáp án</summary>

**B.** Basic chỉ quét package OS; enhanced quét cả programming language packages và liên tục.
</details>
