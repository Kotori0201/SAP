# 📝 Ôn tập · Databases (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Ứng dụng lưu hồ sơ user có ảnh đại diện 2 MB. Thiết kế DynamoDB đúng?

- A. Lưu ảnh trong attribute Binary
- B. Lưu ảnh ở S3, DynamoDB lưu key/URL
- C. Chia ảnh thành nhiều item
- D. Dùng LSI

<details><summary>Đáp án</summary>

**B.** Item tối đa 400 KB.
</details>

---

**Câu 2.** Sau khi tạo bảng, cần truy vấn theo `email` (không phải partition key). Chọn?

- A. LSI
- B. GSI
- C. Scan
- D. Tạo lại bảng

<details><summary>Đáp án</summary>

**B.** LSI chỉ tạo khi tạo bảng và giữ nguyên partition key.
</details>

---

**Câu 3.** Session trong DynamoDB cần tự xóa sau 24 giờ, không tốn công vận hành. Chọn?

- A. Lambda chạy định kỳ xóa
- B. DynamoDB TTL
- C. Streams
- D. PITR

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 4.** Mỗi khi đơn hàng được tạo trong DynamoDB, cần gửi email xác nhận. Chọn?

- A. DynamoDB Streams + Lambda
- B. Scan mỗi phút
- C. DAX
- D. Global Tables

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 5.** Cần giữ lịch sử thay đổi item DynamoDB trong 30 ngày và nhiều team phân tích độc lập. Chọn?

- A. DynamoDB Streams
- B. Kinesis Data Streams for DynamoDB
- C. PITR
- D. Export to S3 mỗi ngày

<details><summary>Đáp án</summary>

**B.** Streams chỉ giữ 24 giờ.
</details>

---

**Câu 6.** Ứng dụng toàn cầu cần người dùng ở 3 region **ghi** dữ liệu với độ trễ thấp, NoSQL. Chọn?

- A. DynamoDB + read replica
- B. DynamoDB Global Tables
- C. Aurora Global Database
- D. ElastiCache Global Datastore

<details><summary>Đáp án</summary>

**B.** Aurora Global chỉ ghi ở primary region (write forwarding vẫn ghi về primary).
</details>

---

**Câu 7.** Một sản phẩm "hot" khiến một partition DynamoDB bị đọc quá tải, cần độ trễ micro giây, không muốn sửa nhiều code. Chọn?

- A. ElastiCache
- B. DAX
- C. Tăng RCU
- D. GSI

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** Người dùng cần tìm sản phẩm theo một phần tên, mô tả (full-text) trên dữ liệu lưu ở DynamoDB. Chọn?

- A. DynamoDB Scan với `contains`
- B. DynamoDB Streams → Lambda → OpenSearch
- C. GSI trên tên
- D. Athena

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** Đưa CloudWatch Logs vào OpenSearch gần real-time, ít vận hành nhất. Chọn?

- A. Subscription filter → Lambda tự viết
- B. Subscription filter → Data Firehose → OpenSearch
- C. Export S3 → Glue
- D. CloudWatch Insights

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** RDS MySQL cần HA với failover tự động trong cùng region. Chọn?

- A. Read replica
- B. Multi-AZ
- C. Snapshot
- D. Cross-region replica

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Không muốn lưu password DB trong ứng dụng EC2 kết nối RDS PostgreSQL. Có thể dùng IAM role của EC2. Chọn?

- A. IAM database authentication
- B. Kerberos
- C. TDE
- D. Security Group

<details><summary>Đáp án</summary>

**A.** Token 15 phút, hỗ trợ MySQL, MariaDB, PostgreSQL.
</details>

---

**Câu 12.** Công ty cần Oracle RAC trên AWS. Chọn?

- A. RDS for Oracle Multi-AZ
- B. Oracle trên EC2
- C. Aurora PostgreSQL
- D. RDS Custom for SQL Server

<details><summary>Đáp án</summary>

**B.** RDS for Oracle không hỗ trợ RAC.
</details>

---

**Câu 13.** Cần chuyển RDS MySQL ra máy chủ MySQL on-prem với downtime thấp. Chọn?

- A. RMAN
- B. mysqldump export/import rồi thiết lập replication, dừng khi đồng bộ xong
- C. Snapshot RDS tải về
- D. DataSync

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Ứng dụng cần failover RDS sang region khác tự động khi primary lỗi. Kiến trúc?

- A. Multi-AZ
- B. Cross-region read replica + CloudWatch Alarm/Route 53 health check → Lambda promote replica và cập nhật DNS
- C. Snapshot hằng ngày
- D. RDS Proxy

<details><summary>Đáp án</summary>

**B.** (Hoặc dùng Aurora Global Database nếu được đổi engine.)
</details>

---

**Câu 15.** Trên Aurora, đội BI cần chạy truy vấn phân tích nặng trên 2 replica lớn riêng, không ảnh hưởng replica phục vụ app. Chọn?

- A. Reader endpoint
- B. Custom endpoint chứa 2 replica lớn
- C. Instance endpoint của writer
- D. Read replica cross-region

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Ứng dụng nội bộ chỉ dùng vài giờ mỗi tuần, tải khó đoán, muốn trả tiền theo mức dùng. Chọn?

- A. Aurora provisioned r6g.large
- B. Aurora Serverless v2
- C. RDS Multi-AZ
- D. DynamoDB provisioned

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** Lambda cần chạy SQL trên Aurora mà không quản lý connection pool và không chứa credential trong code. Chọn?

- A. JDBC trong Lambda
- B. Aurora Data API (với Secrets Manager)
- C. ElastiCache
- D. Read replica

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** Yêu cầu DR: RPO khoảng 1 giây, RTO dưới 1 phút sang region khác cho cơ sở dữ liệu MySQL-compatible, đồng thời giảm độ trễ đọc cho user châu Âu. Chọn?

- A. RDS cross-region read replica
- B. Aurora Global Database
- C. Snapshot copy
- D. DMS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Ứng dụng ở secondary region của Aurora Global Database thỉnh thoảng cần ghi, nhưng không muốn quản lý thêm endpoint của primary. Chọn?

- A. Promote secondary
- B. Write forwarding
- C. RDS Proxy
- D. Custom endpoint

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Chuyển RDS MySQL 2 TB sang Aurora MySQL với downtime tối thiểu. Chọn?

- A. Snapshot RDS → restore Aurora
- B. Tạo Aurora read replica từ RDS, chờ lag về 0 rồi promote
- C. mysqldump
- D. DataSync

<details><summary>Đáp án</summary>

**B.** Snapshot/restore yêu cầu dừng ghi lâu hơn.
</details>
