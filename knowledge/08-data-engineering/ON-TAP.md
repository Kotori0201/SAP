# 📝 Ôn tập · Data Engineering (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Clickstream cần được 3 ứng dụng khác nhau đọc real-time, và có thể đọc lại dữ liệu 7 ngày trước khi có lỗi. Chọn?

- A. Data Firehose
- B. Kinesis Data Streams (retention 7 ngày)
- C. SQS
- D. SNS

<details><summary>Đáp án</summary>

**B.** Firehose không lưu và không replay.
</details>

---

**Câu 2.** Cần đưa log ứng dụng vào S3 dạng Parquet, gần real-time, không viết code consumer. Chọn?

- A. Kinesis Data Streams + KCL
- B. Data Firehose với record format conversion
- C. SQS + Lambda
- D. MSK

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 3.** Stream nhận 5 MB/s với 3.000 record/s ở provisioned mode. Tối thiểu cần bao nhiêu shard?

- A. 3
- B. 5
- C. 2
- D. 10

<details><summary>Đáp án</summary>

**B.** Mỗi shard 1 MB/s vào → cần 5 shard (giới hạn MB/s chặt hơn record/s).
</details>

---

**Câu 4.** Sự kiện của mỗi thiết bị IoT phải được xử lý đúng thứ tự trong Kinesis. Cách đảm bảo?

- A. Dùng nhiều consumer
- B. Đặt partition key = deviceId
- C. Bật enhanced fan-out
- D. Dùng on-demand mode

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** Cần tính trung bình nhiệt độ theo cửa sổ 5 phút trên stream real-time bằng SQL/Java. Chọn?

- A. Data Firehose
- B. Managed Service for Apache Flink
- C. Athena
- D. Glue Crawler

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Kiến trúc đề xuất: Firehose → Managed Flink để phân tích. Điều gì sai?

- A. Flink không đọc từ Firehose
- B. Firehose không hỗ trợ JSON
- C. Flink chỉ đọc S3
- D. Không có gì sai

<details><summary>Đáp án</summary>

**A.** Flink đọc từ KDS hoặc MSK.
</details>

---

**Câu 7.** Công ty dùng Kafka on-prem với message tới 8 MB, muốn chuyển lên AWS giữ nguyên API Kafka. Chọn?

- A. Kinesis Data Streams
- B. Amazon MSK
- C. SQS
- D. Amazon MQ

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** ⛔ Job xử lý gen chạy 6 giờ trong container, cần hàng nghìn job song song, chi phí thấp. Chọn?

- A. Lambda
- B. AWS Batch với Spot
- C. Step Functions Express
- D. EMR

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** ⛔ AWS Batch managed compute environment trong private subnet không khởi chạy được job. Nguyên nhân phổ biến?

- A. Thiếu IAM user
- B. Subnet không truy cập được ECS service (thiếu NAT hoặc VPC endpoint cho ECS)
- C. Dùng Spot
- D. Thiếu ECR

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** ⛔ Job HPC tightly coupled trên Batch cần nhiều node cùng chạy một job. Cấu hình đúng?

- A. Multi-node parallel job trên Spot
- B. Multi-node parallel job trên On-Demand trong cluster placement group
- C. Array job
- D. Fargate

<details><summary>Đáp án</summary>

**B.** Multi-node không hỗ trợ Spot.
</details>

---

**Câu 11.** Cụm EMR chạy Spark mỗi đêm 3 giờ rồi rảnh. Muốn giảm chi phí tối đa mà dữ liệu vẫn còn. Chọn? (chọn 2)

- A. Transient cluster, lưu dữ liệu trên S3 (EMRFS)
- B. Task node chạy Spot
- C. Lưu dữ liệu lâu dài trên HDFS
- D. Master node chạy Spot

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 12.** Dữ liệu CSV mới đổ vào S3 hằng ngày, cần tự động nhận diện schema để Athena truy vấn. Chọn?

- A. Glue Crawler cập nhật Glue Data Catalog
- B. Athena CREATE TABLE thủ công mỗi ngày
- C. Redshift COPY
- D. Lambda

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 13.** Data lake dùng chung cho nhiều phòng ban; phòng Marketing không được thấy cột `email` và chỉ thấy dòng thuộc khu vực của mình. Chọn?

- A. S3 bucket policy
- B. AWS Lake Formation (column-level + row-level security)
- C. IAM policy theo prefix
- D. Athena workgroup

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Cần cập nhật/xóa từng bản ghi (GDPR) và truy vấn dữ liệu ở thời điểm trong quá khứ trên data lake S3. Chọn?

- A. CSV partition theo ngày
- B. Bảng Apache Iceberg (S3 Tables) truy vấn bằng Athena
- C. Glacier
- D. Redshift Spectrum với CSV

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** BI cần chạy SQL phức tạp, join nhiều bảng lớn, dùng liên tục cả ngày cho 200 analyst. Chọn?

- A. Athena
- B. Redshift
- C. DynamoDB
- D. EMR Hive

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Redshift cluster mã hóa KMS cần tự động copy snapshot sang region khác. Cần cấu hình gì thêm?

- A. Không cần gì
- B. Snapshot copy grant dùng KMS key ở region đích
- C. S3 CRR
- D. Multi-Region KMS key bắt buộc

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** Analyst than phiền truy vấn ngắn trên Redshift bị chờ sau các báo cáo dài; giờ cao điểm thì số user đồng thời tăng gấp ba. Giải pháp? (chọn 2)

- A. Workload Management (WLM) tách queue ngắn/dài
- B. Concurrency Scaling
- C. Tăng snapshot frequency
- D. Enhanced VPC Routing

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 18.** Hóa đơn Athena cao do quét JSON lớn. Cách giảm chi phí? (chọn 2)

- A. Chuyển dữ liệu sang Parquet bằng Glue
- B. Partition dữ liệu theo ngày và lọc theo partition
- C. Chia thành nhiều file 1 MB
- D. Dùng Redshift Spectrum

<details><summary>Đáp án</summary>

**A và B.** Nên dùng file lớn (> 128 MB), không phải file nhỏ.
</details>

---

**Câu 19.** Cảm biến nhà máy gửi hàng tỷ điểm dữ liệu mỗi ngày, cần truy vấn xu hướng theo thời gian, dữ liệu mới nhanh, dữ liệu cũ rẻ. Chọn?

- A. DynamoDB
- B. Amazon Timestream
- C. DocumentDB
- D. RDS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Pipeline IoT báo cáo hằng ngày, yêu cầu serverless hoàn toàn và chi phí thấp. Kiến trúc phù hợp nhất?

- A. KDS → EC2 consumer → RDS → QuickSight
- B. KDS → Firehose → S3 → Athena → QuickSight
- C. MSK → EMR → Redshift provisioned
- D. SQS → Lambda → DynamoDB → Excel

<details><summary>Đáp án</summary>

**B.**
</details>
