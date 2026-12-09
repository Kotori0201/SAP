# 📝 Ôn tập · Machine Learning & Generative AI (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Công ty muốn xây chatbot nội bộ trả lời câu hỏi dựa trên 50.000 tài liệu chính sách lưu trong S3, tài liệu cập nhật hằng tuần, câu trả lời phải trích dẫn nguồn. Ít vận hành nhất?

- A. Fine-tune một FM trên Bedrock mỗi tuần
- B. Bedrock Knowledge Bases với S3 làm nguồn và đồng bộ định kỳ
- C. SageMaker huấn luyện model riêng
- D. Comprehend

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** Cần vector store **serverless** cho Bedrock Knowledge Base, không quản lý cluster. Chọn?

- A. OpenSearch Serverless (vector search collection)
- B. RDS MySQL
- C. DynamoDB
- D. ElastiCache Memcached

<details><summary>Đáp án</summary>

**A.** (Aurora PostgreSQL pgvector cũng được nếu đã dùng Aurora.)
</details>

---

**Câu 3.** Model cần trả lời theo **định dạng báo cáo cố định** và giọng văn riêng của công ty; đã có 10.000 cặp ví dụ input–output. Chọn?

- A. RAG
- B. Fine-tuning
- C. Continued pre-training
- D. Prompt caching

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 4.** Sau khi fine-tune model trên Bedrock, ứng dụng không gọi được model bằng on-demand. Cần gì?

- A. Tăng quota on-demand
- B. Mua Provisioned Throughput cho model tùy chỉnh
- C. Dùng batch inference
- D. Bật Guardrails

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** Chatbot ngân hàng không được tư vấn đầu tư và phải che số tài khoản/CMND trong cả input lẫn output. Chọn?

- A. IAM policy
- B. Bedrock Guardrails: denied topic + sensitive information filter
- C. Comprehend
- D. WAF

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Câu trả lời RAG đôi khi chứa thông tin không có trong tài liệu nguồn. Cách giảm thiểu?

- A. Tăng temperature
- B. Bật contextual grounding check trong Guardrails
- C. Bỏ Knowledge Base
- D. Dùng model nhỏ hơn

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Bảo mật yêu cầu mọi ứng dụng gọi Bedrock **bắt buộc** áp guardrail đã duyệt. Cách ép?

- A. Nhắc developer
- B. IAM policy với điều kiện `bedrock:GuardrailIdentifier` khi `InvokeModel`
- C. SCP chặn Bedrock
- D. CloudTrail

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** Agent hỗ trợ khách hàng cần tra cứu đơn hàng qua API nội bộ và tạo phiếu hoàn tiền, nhưng **hoàn tiền phải được nhân viên xác nhận**. Chọn?

- A. Lambda gọi model trực tiếp
- B. Bedrock Agent với action group (Lambda/OpenAPI) và user confirmation / return of control cho hành động hoàn tiền
- C. Kendra
- D. Lex không có Lambda

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 9.** Team đã viết agent bằng LangGraph, cần chạy production serverless với memory giữa các phiên, xác thực OAuth để gọi API thay người dùng và trace đầy đủ. Chọn?

- A. EC2 tự quản lý
- B. Amazon Bedrock AgentCore (Runtime, Memory, Identity, Observability)
- C. SageMaker endpoint
- D. Step Functions Express

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** Quy trình xử lý hồ sơ bảo hiểm gồm các bước cố định: trích xuất (Textract) → tóm tắt (Bedrock) → kiểm tra quy tắc → người duyệt. Muốn kiểm soát và audit từng bước. Chọn?

- A. Bedrock Agent tự quyết định
- B. Step Functions điều phối Textract, Bedrock và bước chờ duyệt (task token)
- C. Lambda đệ quy
- D. SQS

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Ứng dụng trong private subnet gọi Bedrock; quy định cấm traffic đi Internet. Chọn?

- A. NAT Gateway
- B. VPC interface endpoint (PrivateLink) cho Bedrock runtime
- C. Gateway endpoint
- D. Direct Connect public VIF

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** Kiểm toán yêu cầu lưu nội dung prompt và response của mọi lần gọi model trong 1 năm. Chọn?

- A. CloudTrail management events
- B. Bedrock model invocation logging tới S3/CloudWatch Logs
- C. VPC Flow Logs
- D. X-Ray

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** Ứng dụng bị `ThrottlingException` khi gọi model on-demand vào giờ cao điểm, không muốn cam kết năng lực cố định. Chọn?

- A. Provisioned Throughput
- B. Cross-region inference profile
- C. Đổi sang SageMaker
- D. Tăng Lambda concurrency

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Cần tóm tắt 2 triệu tài liệu mỗi đêm, không cần kết quả real-time, tối ưu chi phí. Chọn?

- A. On-demand gọi tuần tự
- B. Bedrock batch inference
- C. Provisioned Throughput
- D. Agents

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** ⛔ Mạng xã hội cần tự động phát hiện ảnh không phù hợp; ảnh có độ tin cậy thấp phải được người kiểm duyệt. Chọn?

- A. Comprehend
- B. Rekognition content moderation + Amazon A2I
- C. Textract
- D. Bedrock Guardrails

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** ⛔ Call center muốn chép lời cuộc gọi, tự che số thẻ tín dụng, rồi phân tích cảm xúc khách hàng. Chọn?

- A. Polly + Translate
- B. Transcribe (PII redaction) + Comprehend (sentiment)
- C. Rekognition + Lex
- D. Textract + Kendra

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** ⛔ Ngân hàng cần trích dữ liệu từ đơn vay scan (form, bảng, chữ viết tay) thành JSON. Chọn?

- A. Rekognition
- B. Textract
- C. Comprehend
- D. Transcribe

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** ⛔ Bệnh viện cần phát hiện thông tin sức khỏe được bảo vệ (PHI) trong ghi chú của bác sĩ. Chọn?

- A. Comprehend Medical (DetectPHI)
- B. Macie
- C. Textract
- D. Kendra

<details><summary>Đáp án</summary>

**A.**
</details>

---

**Câu 19.** ⛔ Công ty muốn tổng đài trên cloud, khách gọi điện đặt lịch hẹn bằng giọng nói, bot hiểu ý định và ghi vào CRM. Chọn?

- A. Polly + SNS
- B. Amazon Connect + Lex + Lambda
- C. Transcribe + SQS
- D. Pinpoint

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Data scientist cần huấn luyện model dự báo nhu cầu tùy biến, triển khai endpoint và phát hiện drift dữ liệu trên production. Chọn?

- A. Bedrock
- B. SageMaker AI (training, endpoint, Model Monitor)
- C. Personalize
- D. Comprehend

<details><summary>Đáp án</summary>

**B.**
</details>
