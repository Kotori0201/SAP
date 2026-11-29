# 📝 Ôn tập · Migration & Disaster Recovery (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Ứng dụng COBOL trên mainframe có nhiều phụ thuộc chưa rõ, không có giá trị kinh doanh để chuyển lúc này. Chiến lược?

- A. Rehost
- B. Retain
- C. Refactor
- D. Retire

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** Công ty chạy 2.000 VM trên VMware vSphere, muốn chuyển lên AWS nhanh mà giữ nguyên công cụ VMware. Chiến lược?

- A. Rehost bằng MGN
- B. Relocate sang VMware Cloud on AWS
- C. Replatform
- D. Repurchase

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 3.** Cần chuyển 300 server Windows/Linux lên EC2 với downtime cutover tối thiểu, không sửa ứng dụng. Chọn?

- A. AWS Application Migration Service (MGN)
- B. DMS
- C. DataSync
- D. Snowball

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 4.** Ứng dụng giữ nguyên, chỉ chuyển database MySQL tự quản lý sang Amazon RDS. Chiến lược?

- A. Rehost
- B. Replatform
- C. Refactor
- D. Relocate

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** Server on-prem cần lưu file vào S3 qua SMB, user xác thực bằng AD công ty, dữ liệu hay dùng phải truy cập nhanh. Chọn?

- A. Volume Gateway
- B. S3 File Gateway (SMB + AD, cache cục bộ)
- C. Tape Gateway
- D. DataSync

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Ứng dụng cần toàn bộ dữ liệu block ở on-prem với độ trễ thấp, đồng thời backup lên AWS để có thể khôi phục thành EBS. Chọn?

- A. Volume Gateway – cached volumes
- B. Volume Gateway – stored volumes
- C. S3 File Gateway
- D. EFS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Bộ phận IT dùng phần mềm backup với thư viện băng từ vật lý, muốn bỏ băng từ mà không đổi quy trình. Chọn?

- A. Tape Gateway
- B. S3 File Gateway
- C. AWS Backup
- D. Snowball

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 8.** Một file trong S3 được khôi phục về phiên bản cũ, nhưng client của File Gateway vẫn thấy bản mới. Cách xử lý?

- A. Khởi động lại gateway
- B. Gọi RefreshCache API trên gateway
- C. Bật CRR
- D. Xóa cache

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** Cần chuyển 400 TB về AWS trong 3 tuần, đường truyền 1 Gbps đang dùng chung cho văn phòng. Chọn?

- A. DataSync qua Internet
- B. Snowball Edge Storage Optimized (nhiều thiết bị)
- C. S3 Transfer Acceleration
- D. Direct Connect mới

<details><summary>Đáp án</summary>

**B.** 400 TB qua 1 Gbps mất khoảng 1,5 tháng ở tốc độ tối đa; DX mới mất nhiều tuần để thiết lập.
</details>

---

**Câu 10.** Đang chép dữ liệu vào Snowball Edge qua file interface chỉ đạt ~30 MB/s. Cách tăng tốc tốt nhất? (chọn 2)

- A. Dùng S3 Adapter for Snowball
- B. Ghi song song từ nhiều terminal, gom file nhỏ thành archive
- C. Chép từng file một
- D. Tăng băng thông Internet

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 11.** Migrate Oracle on-prem sang Aurora PostgreSQL, DB nguồn phải chạy tới lúc cutover. Chọn?

- A. DMS full load
- B. SCT chuyển schema + DMS full load + CDC
- C. Snapshot Oracle
- D. DataSync

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** Migrate PostgreSQL on-prem sang RDS PostgreSQL. Có cần SCT không?

- A. Có, luôn cần
- B. Không, cùng engine chỉ cần DMS (hoặc công cụ native)
- C. Chỉ khi có stored procedure
- D. Chỉ khi dùng CDC

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** Data warehouse Teradata 80 TB, băng thông hạn chế, cần chuyển sang Redshift và tiếp tục cập nhật thay đổi. Chọn?

- A. DMS qua VPN
- B. SCT trích dữ liệu ra Snowball Edge → S3 → DMS nạp vào Redshift, CDC ghi qua S3
- C. Glue
- D. Athena

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Trước migration, cần biết server nào gọi server nào và process nào đang chạy trên mỗi máy (Linux và Windows). Chọn?

- A. Agentless Collector
- B. Application Discovery Agent
- C. Migration Evaluator
- D. CloudWatch Agent

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** CFO cần một business case cho thấy chi phí dự kiến khi chuyển lên AWS so với hiện tại. Chọn?

- A. Cost Explorer
- B. Migration Evaluator
- C. Pricing Calculator duy nhất
- D. Trusted Advisor

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Cần DR cho SQL Server và SAP chạy on-prem lên AWS: RPO vài giây, RTO vài phút, có thể failback. Chọn?

- A. AWS Backup
- B. AWS Elastic Disaster Recovery
- C. MGN
- D. Snapshot hằng ngày

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** Yêu cầu RTO 30 phút, chi phí thấp: DB luôn replicate sang region DR, app server chỉ khởi chạy khi sự cố bằng CloudFormation. Chiến lược?

- A. Backup & Restore
- B. Pilot Light
- C. Warm Standby
- D. Multi-site

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** Công ty dùng Direct Connect làm kết nối chính, cần dự phòng với chi phí thấp. Chọn?

- A. Direct Connect thứ hai ở cùng location
- B. Site-to-Site VPN qua Internet làm backup
- C. VPC Peering
- D. Transit Gateway

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Muốn kiểm chứng ứng dụng ECS vẫn hoạt động khi một AZ mất mạng, thí nghiệm tự dừng nếu tỷ lệ lỗi vượt ngưỡng. Chọn?

- A. Thủ công tắt subnet
- B. AWS Fault Injection Service với stop condition là CloudWatch Alarm
- C. Resilience Hub
- D. Inspector

<details><summary>Đáp án</summary>

**B.** (Resilience Hub có thể đề xuất thí nghiệm FIS, nhưng FIS mới thực thi.)
</details>

---

**Câu 20.** Sau sự cố ransomware ở công ty khác, ban giám đốc yêu cầu không ai (kể cả root bị chiếm quyền) xóa được backup trong 1 năm. Chọn?

- A. Bật MFA cho root
- B. AWS Backup Vault Lock (compliance mode) với retention tối thiểu
- C. S3 versioning
- D. SCP chặn DeleteBackup

<details><summary>Đáp án</summary>

**B.**
</details>
