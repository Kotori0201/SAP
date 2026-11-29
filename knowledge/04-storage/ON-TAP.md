# 📝 Ôn tập · Storage (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Cần chuyển một EBS volume từ `ap-southeast-1a` sang `ap-southeast-1b`. Cách làm?

- A. Detach rồi attach sang instance ở AZ khác
- B. Tạo snapshot rồi restore volume ở AZ mới
- C. Dùng DataSync
- D. Bật Multi-Attach

<details><summary>Đáp án</summary>

**B.** EBS gắn với một AZ.
</details>

---

**Câu 2.** Database OLTP cần 100.000 IOPS ổn định, độ trễ thấp. Volume nào?

- A. gp2
- B. st1
- C. io2 Block Express
- D. sc1

<details><summary>Đáp án</summary>

**C.**
</details>

---

**Câu 3.** Volume restore từ snapshot phải đạt hiệu năng đầy đủ ngay lập tức cho DR. Chọn?

- A. Đọc toàn bộ volume bằng `dd`
- B. Fast Snapshot Restore
- C. gp3
- D. Snapshot Archive

<details><summary>Đáp án</summary>

**B.** (A cũng khử độ trễ nhưng mất thời gian, không "ngay lập tức".)
</details>

---

**Câu 4.** Ứng dụng cluster Linux cần nhiều EC2 cùng ghi một block volume trong cùng AZ. Điều kiện? (chọn 2)

- A. io1/io2 với Multi-Attach
- B. gp3 với Multi-Attach
- C. File system cluster-aware
- D. EXT4

<details><summary>Đáp án</summary>

**A và C.**
</details>

---

**Câu 5.** Mọi volume và snapshot EBS mới trong account phải được mã hóa tự động. Chọn?

- A. SCP
- B. EBS encryption by default (bật ở từng region)
- C. Config rule
- D. DLM

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Web server Linux ở 3 AZ cần dùng chung thư mục upload, POSIX, serverless. Chọn?

- A. EBS Multi-Attach
- B. EFS
- C. FSx for Windows
- D. S3

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Môi trường dev dùng EFS, muốn giảm chi phí tối đa, chấp nhận dữ liệu chỉ ở 1 AZ. Chọn?

- A. EFS Standard
- B. EFS One Zone-IA
- C. EFS Max I/O
- D. EFS Provisioned throughput

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** Nhiều ứng dụng dùng chung EFS, mỗi app chỉ được thấy thư mục riêng với UID/GID cố định. Chọn?

- A. Security Group
- B. EFS Access Points
- C. IAM user
- D. NFS export

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** Dữ liệu có mẫu truy cập không đoán được, muốn tự động tối ưu chi phí, không phí truy xuất. Chọn?

- A. Standard-IA
- B. Intelligent-Tiering
- C. One Zone-IA
- D. Glacier Instant

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** Lưu hồ sơ tuân thủ 10 năm, hầu như không truy cập, chấp nhận lấy dữ liệu trong 48 giờ, chi phí thấp nhất. Chọn?

- A. Glacier Flexible Retrieval
- B. Glacier Deep Archive
- C. Glacier Instant Retrieval
- D. Standard-IA

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Quy định yêu cầu 99,99% object được replicate sang region khác trong 15 phút, có metric chứng minh. Chọn?

- A. CRR thường
- B. CRR với S3 Replication Time Control
- C. DataSync
- D. Batch Replication

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** Vừa bật CRR nhưng hàng triệu object cũ không được sao chép. Cách xử lý?

- A. Tắt bật lại replication
- B. S3 Batch Replication
- C. Copy thủ công bằng console
- D. Bật versioning

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** Cần gửi cùng sự kiện `ObjectCreated` của prefix `images/` tới 3 hệ thống khác nhau, lọc theo kích thước object. Chọn?

- A. 3 event notification cùng prefix
- B. Bật S3 → EventBridge, dùng rule lọc nâng cao
- C. S3 → Lambda
- D. CloudTrail

<details><summary>Đáp án</summary>

**B.** S3 event notification chỉ một rule cho cùng event type + prefix; EventBridge lọc nâng cao và nhiều đích.
</details>

---

**Câu 14.** Ứng dụng đọc S3 với tốc độ 20.000 GET/s bị 503 SlowDown. Cách khắc phục?

- A. Bật Transfer Acceleration
- B. Phân bổ object ra nhiều prefix
- C. Dùng Glacier
- D. Multi-part upload

<details><summary>Đáp án</summary>

**B.** Mỗi prefix ~5.500 GET/s.
</details>

---

**Câu 15.** Hóa đơn S3 tăng dù số object không đổi; phát hiện nhiều multi-part upload dở dang. Cách xử lý lâu dài?

- A. Xóa thủ công
- B. Lifecycle rule `AbortIncompleteMultipartUpload`
- C. Bật Intelligent-Tiering
- D. Storage Lens

<details><summary>Đáp án</summary>

**B.** (Storage Lens giúp phát hiện, lifecycle mới xử lý.)
</details>

---

**Câu 16.** CISO muốn biết bucket nào trong toàn bộ 200 account chưa bật versioning hoặc mã hóa SSE-KMS. Chọn?

- A. Storage Class Analysis
- B. S3 Storage Lens (dashboard cấp Organization)
- C. Trusted Advisor từng account
- D. Athena

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** Ứng dụng Windows on-prem dùng file share SMB với ACL và AD, cần chuyển lên AWS với HA. Chọn?

- A. EFS
- B. FSx for Windows File Server Multi-AZ
- C. FSx for Lustre
- D. S3

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** Job ML training ngắn hạn cần đọc dataset 50 TB trong S3 với throughput rất cao, chi phí thấp, chấp nhận mất dữ liệu tạm. Chọn?

- A. FSx for Lustre Persistent
- B. FSx for Lustre Scratch liên kết S3
- C. EFS
- D. EBS st1

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Cần giảm dung lượng của FSx for Windows từ 10 TB xuống 4 TB. Cách làm?

- A. Sửa storage capacity
- B. Tạo FSx mới 4 TB, dùng DataSync đồng bộ dữ liệu, chuyển ứng dụng
- C. Restore backup vào FSx 4 TB
- D. Không thể

<details><summary>Đáp án</summary>

**B.** FSx chỉ tăng; backup phải restore cùng kích thước.
</details>

---

**Câu 20.** Đối tác gửi file hằng ngày bằng SFTP vào S3; đối tác yêu cầu IP tĩnh để mở firewall, bạn muốn giới hạn IP nguồn. Chọn?

- A. Transfer Family public endpoint
- B. Transfer Family VPC endpoint internet-facing với Elastic IP + Security Group
- C. EC2 chạy SFTP server
- D. DataSync

<details><summary>Đáp án</summary>

**B.** Public endpoint có IP thay đổi và không lọc IP nguồn được.
</details>
