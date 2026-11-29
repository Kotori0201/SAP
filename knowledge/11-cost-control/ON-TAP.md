# 📝 Ôn tập · Cost Control (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Ban tài chính muốn báo cáo chi phí theo tag `Project`. Tag đã có trên tài nguyên nhưng không thấy trong báo cáo. Cần làm gì?

- A. Tạo lại tài nguyên
- B. Kích hoạt `Project` là Cost Allocation Tag trong Billing và chờ tới 24 giờ
- C. Bật Tag Policy
- D. Dùng Tag Editor

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** Cần tìm mọi tài nguyên thiếu tag `Owner` trên mọi region và gắn bổ sung hàng loạt. Chọn?

- A. Tag Editor
- B. Cost Explorer
- C. Trusted Advisor
- D. Budgets

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 3.** Muốn hệ thống tự động truy vấn kết quả Trusted Advisor đầy đủ và tích hợp vào ticketing. Điều kiện?

- A. Basic support
- B. Developer support
- C. Business hoặc Enterprise support (Support API)
- D. Không cần gì

<details><summary>Đáp án</summary>

**C.**
</details>

---

**Câu 4.** Muốn được cảnh báo khi số Lambda concurrent executions đạt 80% quota. Chọn?

- A. Service Quotas – tạo CloudWatch alarm
- B. Budgets
- C. Cost Explorer
- D. Compute Optimizer

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 5.** Trusted Advisor báo bucket không public, nhưng bảo mật lo ngại một số object được public qua ACL. Cách kiểm tra phù hợp?

- A. Trusted Advisor Security check
- B. AWS Config rules / Macie / IAM Access Analyzer for S3
- C. Cost Explorer
- D. Tag Editor

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Workload EC2 họ M chạy ổn định 3 năm ở một region, muốn giảm giá tối đa nhưng vẫn đổi được size và OS. Chọn?

- A. Compute Savings Plan
- B. EC2 Instance Savings Plan
- C. Spot
- D. On-Demand

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Công ty sẽ dần chuyển từ EC2 sang Fargate và Lambda, có thể đổi region trong 2 năm tới. Muốn cam kết giảm giá. Chọn?

- A. Standard RI
- B. EC2 Instance Savings Plan
- C. Compute Savings Plan
- D. Dedicated Host

<details><summary>Đáp án</summary>

**C.**
</details>

---

**Câu 8.** Trong Organization, account Sandbox đang "ăn" mất RI của account Production. Cách xử lý?

- A. Chuyển Sandbox sang org khác
- B. Management account tắt RI/Savings Plans discount sharing cho account Sandbox
- C. Dùng SCP
- D. Mua thêm RI

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** RI 1 năm sắp hết hạn tuần sau; muốn RI mới bắt đầu ngay khi RI cũ hết. Chọn?

- A. Mua RI ngay hôm nay
- B. Queue RI purchase theo ngày hết hạn
- C. Chuyển sang On-Demand
- D. Savings Plan

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** Viện nghiên cứu chia sẻ dataset 500 TB trên S3 cho các đối tác; muốn đối tác tự trả phí tải dữ liệu. Chọn?

- A. CloudFront
- B. S3 Requester Pays
- C. Pre-signed URL
- D. Transfer Acceleration

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Với bucket Requester Pays, đối tác assume một IAM role thuộc account của viện để tải dữ liệu. Ai trả phí request?

- A. Đối tác
- B. Account sở hữu role (viện)
- C. Chia đôi
- D. AWS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** Cần lấy gấp 1 file từ Glacier Flexible Retrieval trong vài phút. Chọn?

- A. Bulk
- B. Standard
- C. Expedited
- D. Không thể

<details><summary>Đáp án</summary>

**C.**
</details>

---

**Câu 13.** Data lake có hàng tỷ object với mẫu truy cập không đoán trước, muốn tối ưu chi phí tự động và tránh phí truy xuất. Chọn?

- A. Standard-IA
- B. Intelligent-Tiering
- C. One Zone-IA
- D. Glacier Instant

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Cần cảnh báo qua email khi chi phí **dự báo** của tháng vượt $50.000. Chọn?

- A. Cost Explorer
- B. AWS Budgets (cost budget, forecasted alert)
- C. CloudWatch billing alarm chỉ theo thực tế
- D. Trusted Advisor

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** Khi chi phí của Dev OU vượt ngân sách, phải tự động ngăn tạo thêm EC2 mới trong OU đó. Chọn?

- A. Budget alert email
- B. Budget Action áp SCP hạn chế lên Dev OU
- C. Lambda xóa EC2
- D. Config rule

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Muốn tự động **stop** các instance RDS dev khi vượt ngân sách, có bước phê duyệt của trưởng nhóm. Chọn?

- A. Budget Action (stop RDS) với workflow approval
- B. SSM Automation thủ công
- C. Trusted Advisor
- D. Cost Anomaly Detection

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 17.** Management account muốn khi member account vượt ngân sách thì account đó bị chuyển sang OU "Restricted" có SCP chặt. Kiến trúc?

- A. Budgets (lọc theo account) → SNS → Lambda di chuyển account sang OU Restricted
- B. StackSets
- C. Config aggregator
- D. Service Catalog

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 18.** CFO muốn xem chi phí theo dịch vụ 6 tháng qua và dự báo 12 tháng tới, đồng thời gợi ý Savings Plan. Chọn?

- A. AWS Budgets
- B. Cost Explorer
- C. Compute Optimizer
- D. CUR

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Muốn gợi ý right-size EC2 dựa trên cả CPU và RAM. Cần gì? (chọn 2)

- A. Bật Compute Optimizer
- B. Cài CloudWatch Agent để gửi metric RAM
- C. Bật detailed monitoring
- D. Bật Trusted Advisor

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 20.** Muốn được báo khi chi tiêu một dịch vụ tăng đột biến bất thường (vd do lỗi cấu hình) mà không phải đặt ngưỡng thủ công. Chọn?

- A. Budgets cố định
- B. Cost Anomaly Detection
- C. Service Quotas
- D. Tag Editor

<details><summary>Đáp án</summary>

**B.**
</details>
