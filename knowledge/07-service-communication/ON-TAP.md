# 📝 Ôn tập · Service Communication (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Quy trình duyệt khoản vay gồm nhiều bước Lambda, có bước chờ nhân viên phê duyệt có thể mất 5 ngày. Chọn?

- A. Step Functions Express
- B. Step Functions Standard với `.waitForTaskToken`
- C. SQS delay queue
- D. Lambda gọi nhau

<details><summary>Đáp án</summary>

**B.** Express tối đa 5 phút.
</details>

---

**Câu 2.** Xử lý 50.000 sự kiện IoT/giây, mỗi workflow chạy vài giây, cần chi phí thấp. Chọn?

- A. Standard workflow
- B. Express workflow
- C. AWS Batch
- D. SNS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 3.** Workflow thanh toán yêu cầu mỗi bước chạy **đúng một lần**. Chọn?

- A. Express workflow
- B. Standard workflow
- C. SQS Standard
- D. SNS

<details><summary>Đáp án</summary>

**B.** Express là at-least-once.
</details>

---

**Câu 4.** API Gateway cần gọi một workflow ngắn và trả kết quả cuối cùng cho client trong cùng request. Chọn?

- A. Asynchronous Express
- B. Synchronous Express
- C. Standard
- D. Activity task

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** Một bước trong workflow phải do server on-prem thực hiện; server không nhận kết nối inbound. Chọn?

- A. Lambda task
- B. Activity task (worker poll Step Functions)
- C. HTTP task
- D. SNS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Workflow cần chạy một ECS task và chỉ chuyển bước tiếp theo khi task hoàn tất. Chọn?

- A. SDK integration `RunTask`
- B. Optimized integration `ecs:runTask.sync`
- C. Wait state 10 phút
- D. Lambda poll ECS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Cần xử lý song song 5 triệu file CSV trong S3 bằng serverless. Chọn?

- A. Inline Map
- B. Distributed Map
- C. Lambda đệ quy
- D. SQS FIFO

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** Đơn hàng phải được xử lý đúng thứ tự cho từng khách hàng và không trùng. Chọn?

- A. SQS Standard
- B. SQS FIFO với Message Group ID = customerId
- C. SNS Standard
- D. Kinesis với 1 shard

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** Message cần gửi qua SQS có kích thước 20 MB. Chọn?

- A. Tăng giới hạn SQS
- B. Lưu payload vào S3, gửi pointer (SQS Extended Client Library)
- C. Nén message
- D. Dùng SNS

<details><summary>Đáp án</summary>

**B.** SQS tối đa 1 MB.
</details>

---

**Câu 10.** Một message lỗi định dạng làm consumer thất bại lặp vô hạn. Cách xử lý và sau khi sửa code thì xử lý lại? (chọn 2)

- A. Cấu hình DLQ với `maxReceiveCount`
- B. Redrive message từ DLQ về queue nguồn
- C. Tăng retention lên 14 ngày ở queue nguồn
- D. Xóa queue

<details><summary>Đáp án</summary>

**A và B.**
</details>

---

**Câu 11.** Lambda đọc SQS, timeout 2 phút. Message thường bị xử lý trùng. Nên đặt visibility timeout bao nhiêu?

- A. 30 giây
- B. 2 phút
- C. 12 phút
- D. 14 ngày

<details><summary>Đáp án</summary>

**C.** Khuyến nghị 6x timeout Lambda.
</details>

---

**Câu 12.** Lambda xử lý SQS, cần lưu message lỗi để debug. DLQ đặt ở đâu?

- A. DLQ của Lambda function
- B. Redrive policy trên SQS queue nguồn (hoặc Lambda on-failure destination)
- C. SNS topic
- D. CloudWatch Logs

<details><summary>Đáp án</summary>

**B.** DLQ của Lambda chỉ áp cho async invocation.
</details>

---

**Câu 13.** Consumer có thể nhận một message 2 lần. Ghi vào DynamoDB thế nào để không tạo bản ghi trùng?

- A. Insert với ID ngẫu nhiên
- B. Upsert (PutItem theo khóa chính là messageId/orderId)
- C. Scan trước khi ghi
- D. Dùng SNS

<details><summary>Đáp án</summary>

**B.** Thiết kế idempotent.
</details>

---

**Câu 14.** Ứng dụng on-prem dùng ActiveMQ với giao thức OpenWire/AMQP, muốn chuyển lên AWS không sửa code. Chọn?

- A. SQS
- B. Amazon MQ
- C. SNS
- D. Kinesis

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** Sự kiện "đơn hàng mới" cần đi tới dịch vụ thanh toán, kho và email, mỗi dịch vụ xử lý độc lập, có retry và không mất dữ liệu. Chọn?

- A. SQS một queue cho cả 3
- B. SNS topic fan-out tới 3 SQS queue
- C. Lambda gọi lần lượt 3 dịch vụ
- D. Kinesis

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Đã cấu hình SNS fan-out nhưng SQS queue không nhận message. Nguyên nhân thường gặp?

- A. Thiếu DLQ
- B. SQS access policy chưa cho phép SNS topic gửi message
- C. Queue là Standard
- D. Thiếu filter policy

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** Cần fan-out nhưng vẫn giữ thứ tự và khử trùng lặp. Chọn?

- A. SNS Standard + SQS FIFO
- B. SNS FIFO + SQS FIFO
- C. SNS FIFO + Lambda
- D. EventBridge

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** Subscriber "Hủy đơn" chỉ muốn nhận message có `State = Cancelled`. Chọn?

- A. Tạo topic riêng
- B. SNS subscription filter policy
- C. Lambda lọc
- D. SQS FIFO

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Message SNS gửi tới HTTP endpoint của đối tác bị mất khi endpoint down nhiều giờ. Cách bảo toàn message?

- A. Tăng retry vô hạn
- B. Gắn SQS DLQ vào subscription HTTP
- C. Gắn DLQ vào topic
- D. Dùng SNS FIFO

<details><summary>Đáp án</summary>

**B.** DLQ gắn vào subscription. Với HTTP/S có thể tùy chỉnh delivery policy.
</details>

---

**Câu 20.** Cần lưu toàn bộ message publish lên SNS vào S3 để phân tích sau, không viết code. Chọn?

- A. SNS → Lambda → S3
- B. SNS → Data Firehose subscription → S3
- C. SNS → SQS → S3
- D. CloudTrail

<details><summary>Đáp án</summary>

**B.**
</details>
