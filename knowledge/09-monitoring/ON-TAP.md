# 📝 Ôn tập · Monitoring (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Cần tạo alarm khi bộ nhớ (RAM) của EC2 vượt 85%. Cần làm gì trước?

- A. Bật detailed monitoring
- B. Cài CloudWatch Agent để gửi metric RAM
- C. Dùng CloudTrail
- D. Bật Enhanced Networking

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** Ứng dụng trading cần metric độ trễ với độ phân giải 1 giây. Chọn?

- A. Detailed monitoring
- B. High-resolution custom metric
- C. Logs Insights
- D. X-Ray

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 3.** EC2 không có Auto Scaling, cần tự động khôi phục khi phần cứng host lỗi mà giữ nguyên IP. Chọn?

- A. Alarm `StatusCheckFailed_System` với action Recover
- B. Alarm CPU với action Reboot
- C. EventBridge schedule
- D. Health Dashboard

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 4.** Muốn phát hiện luồng đăng nhập website bị lỗi trước khi khách hàng phản ánh, kiểm tra mỗi 5 phút. Chọn?

- A. Route 53 health check
- B. CloudWatch Synthetics canary (GUI workflow)
- C. X-Ray
- D. CloudTrail

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** Đội vận hành nhận quá nhiều cảnh báo giả. Chỉ muốn báo khi CPU cao **và** tỷ lệ lỗi 5xx tăng cùng lúc. Chọn?

- A. Hai alarm riêng
- B. Composite alarm
- C. Metric Math
- D. Anomaly detection

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Cần đếm số lần xuất hiện chuỗi "PaymentFailed" trong log và cảnh báo khi > 10 lần/phút. Chọn?

- A. Logs Insights
- B. Metric filter + CloudWatch Alarm
- C. Export S3 + Athena
- D. Subscription filter

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Cần đưa log ứng dụng vào S3 gần real-time để phân tích bằng Athena. Chọn?

- A. CreateExportTask mỗi giờ
- B. Subscription filter → Data Firehose → S3
- C. Logs Insights
- D. CloudTrail

<details><summary>Đáp án</summary>

**B.** Export có thể trễ tới 12 giờ.
</details>

---

**Câu 8.** Gom log từ 20 account ở 3 region về một bucket S3 trung tâm. Kiến trúc?

- A. Export từng account
- B. Subscription filter mỗi account → Kinesis Data Streams ở account trung tâm (qua log destination) → Firehose → S3
- C. CloudTrail organization trail
- D. Config aggregator

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** Cần cài CloudWatch Agent lên mọi EC2 hiện tại và tương lai, cấu hình đồng nhất. Ít vận hành nhất?

- A. User data thủ công
- B. SSM State Manager (AWS-ConfigureAWSPackage) + config trong Parameter Store
- C. SSH từng máy
- D. AMI tùy chỉnh mỗi lần đổi config

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** Cần chạy một Lambda dọn dẹp mỗi ngày lúc 2 giờ sáng. Chọn?

- A. EC2 cron
- B. EventBridge schedule / Scheduler
- C. SQS delay
- D. Step Functions Wait

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Bảo mật muốn nhận email ngay khi root user đăng nhập console. Chọn?

- A. CloudWatch metric
- B. EventBridge rule khớp sự kiện sign-in của root → SNS
- C. Config rule
- D. Trusted Advisor

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** Mọi sự kiện GuardDuty ở 50 account phải về một account bảo mật để xử lý tập trung bằng EventBridge. Chọn?

- A. SNS mỗi account
- B. Central event bus với resource-based policy cho phép `PutEvents` từ các account trong org
- C. CloudTrail
- D. S3 replication

<details><summary>Đáp án</summary>

**B.** (Cũng có thể dùng delegated admin của GuardDuty/Security Hub.)
</details>

---

**Câu 13.** Consumer bị lỗi 2 ngày khiến bỏ lỡ sự kiện từ custom event bus. Sau khi sửa, cần xử lý lại. Chọn?

- A. Không thể
- B. EventBridge Archive & Replay (nếu đã bật archive)
- C. CloudTrail Lake
- D. SQS DLQ

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Developer muốn sinh code biết trước cấu trúc sự kiện trên event bus. Chọn?

- A. Schema Registry
- B. Glue Data Catalog
- C. X-Ray
- D. AppSync

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 15.** API Gateway → Lambda → DynamoDB thỉnh thoảng trả 504. Cần xác định chặng nào chậm. Chọn?

- A. CloudTrail
- B. X-Ray tracing
- C. Config
- D. VPC Flow Logs

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Ứng dụng Elastic Beanstalk cần tracing. Cần cài gì?

- A. Không cần cài agent, chỉ bật X-Ray (daemon có sẵn) và cấp quyền IAM
- B. Cài X-Ray agent thủ công
- C. CloudWatch Agent
- D. ADOT bắt buộc

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 17.** Muốn tự động stop/start EC2 khi AWS lên lịch retire host chạy instance đó. Chọn?

- A. AWS Health event → EventBridge → Lambda
- B. CloudWatch Alarm CPU
- C. Trusted Advisor
- D. Config

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 18.** ⛔ Ban quản lý muốn biết sự cố AWS ở region nào đang ảnh hưởng tài nguyên của các account trong org. Chọn?

- A. Service Health Dashboard công khai
- B. AWS Health Dashboard – organizational view
- C. CloudWatch Dashboards
- D. Security Hub

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Đội SRE muốn một monitoring account xem metric, log và trace của 30 account workload. Chọn?

- A. Copy dashboard sang từng account
- B. CloudWatch cross-account observability
- C. CloudTrail
- D. Export S3

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Ứng dụng GenAI gọi Bedrock; cần lưu lại prompt và response để audit và phân tích chất lượng. Chọn?

- A. CloudTrail management events
- B. Bật Bedrock model invocation logging tới CloudWatch Logs/S3
- C. X-Ray
- D. VPC Flow Logs

<details><summary>Đáp án</summary>

**B.** CloudTrail ghi API call nhưng không lưu nội dung prompt/response.
</details>
