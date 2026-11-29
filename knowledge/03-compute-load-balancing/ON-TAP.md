# 📝 Ôn tập · Compute & Load Balancing (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** Mô phỏng CFD dùng MPI, các node trao đổi dữ liệu liên tục, cần độ trễ mạng thấp nhất. Chọn? (chọn 2)

- A. Spread placement group
- B. Cluster placement group
- C. Elastic Fabric Adapter (EFA)
- D. Instance trải nhiều AZ

<details><summary>Đáp án</summary>

**B và C.**
</details>

---

**Câu 2.** Cụm Kafka 30 broker cần đảm bảo lỗi một rack không ảnh hưởng toàn bộ, broker biết mình ở partition nào. Chọn?

- A. Cluster
- B. Spread
- C. Partition placement group
- D. Dedicated Host

<details><summary>Đáp án</summary>

**C.** Spread tối đa 7 instance/AZ, không đủ 30.
</details>

---

**Câu 3.** Phần mềm license theo số socket vật lý, cần kiểm soát instance chạy trên server nào. Chọn?

- A. Dedicated Instance
- B. Dedicated Host
- C. Reserved Instance
- D. Spot

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 4.** ASG thay thế instance liên tục mỗi khi database gặp sự cố, dù web server vẫn chạy. Nguyên nhân?

- A. Thiếu scaling policy
- B. Health check endpoint của ALB phụ thuộc kết nối DB
- C. Launch template sai
- D. Cooldown quá ngắn

<details><summary>Đáp án</summary>

**B.** Health check nên kiểm tra đúng web server, không phụ thuộc DB.
</details>

---

**Câu 5.** Cần cập nhật AMI cho toàn bộ ASG 50 instance, luôn giữ ít nhất 90% capacity khỏe. Chọn?

- A. Terminate thủ công từng instance
- B. Cập nhật launch template + Instance Refresh với minimum healthy 90%
- C. Tạo ASG mới
- D. Suspend process `Launch`

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 6.** Batch xử lý video chạy trên Spot thường bị gián đoạn. Muốn giảm gián đoạn mà chi phí vẫn thấp. Chọn?

- A. `lowestPrice` với 1 instance type
- B. `priceCapacityOptimized` với nhiều instance type và AZ
- C. Chuyển sang On-Demand
- D. Dedicated Host

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Mỗi microservice trên ECS cần quyền AWS khác nhau và Security Group riêng. Chọn? (chọn 2)

- A. EC2 instance profile chung
- B. Task IAM role cho từng task definition
- C. Network mode `awsvpc`
- D. Network mode `bridge`

<details><summary>Đáp án</summary>

**B và C.**
</details>

---

**Câu 8.** Các service ECS cần gọi nhau bằng tên ngắn, có retry, timeout và metric traffic, không muốn tự vận hành service mesh. Chọn?

- A. ALB nội bộ cho mỗi service
- B. ECS Service Connect
- C. Route 53 public
- D. App Mesh

<details><summary>Đáp án</summary>

**B.** App Mesh đang bị AWS ngừng hỗ trợ.
</details>

---

**Câu 9.** Công ty có cluster Kubernetes on-prem ở nhà máy, có lúc mất kết nối Internet hoàn toàn, muốn dùng bản phân phối EKS. Chọn?

- A. ECS Anywhere
- B. EKS Anywhere
- C. EKS trên Outposts
- D. Fargate

<details><summary>Đáp án</summary>

**B.** ECS Anywhere bắt buộc có kết nối tới region.
</details>

---

**Câu 10.** Lambda ở private subnet cần gọi API đối tác; đối tác chỉ whitelist một IP cố định. Chọn?

- A. Lambda ở public subnet
- B. NAT Gateway có Elastic IP
- C. VPC endpoint
- D. Global Accelerator

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Một function Lambda bị spam qua ALB khiến các function khác của account bị throttle. Cách khắc phục?

- A. Provisioned concurrency
- B. Reserved concurrency cho function bị spam (giới hạn nó)
- C. Tăng RAM
- D. Bật X-Ray

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 12.** Hàng nghìn Lambda kết nối Aurora gây lỗi TooManyConnections. Chọn?

- A. Tăng instance Aurora
- B. RDS Proxy (Lambda trong VPC)
- C. ElastiCache
- D. Read replica

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** Ứng dụng TCP tùy chỉnh cần IP tĩnh để khách hàng whitelist, xử lý hàng triệu request/giây. Chọn?

- A. ALB
- B. NLB với Elastic IP mỗi AZ
- C. CLB
- D. API Gateway

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Cần đưa toàn bộ traffic vào/ra VPC qua fleet firewall bên thứ 3 một cách trong suốt và scale được. Chọn?

- A. NLB
- B. Gateway Load Balancer
- C. Network Firewall
- D. WAF

<details><summary>Đáp án</summary>

**B.** GWLB dùng GENEVE 6081 cho appliance bên thứ 3.
</details>

---

**Câu 15.** Người dùng upload video 200 MB qua API Gateway + Lambda bị lỗi. Giải pháp đúng?

- A. Tăng timeout API Gateway
- B. API trả S3 pre-signed URL, client upload thẳng lên S3
- C. Tăng RAM Lambda
- D. Dùng WebSocket API

<details><summary>Đáp án</summary>

**B.** API Gateway giới hạn payload 10 MB.
</details>

---

**Câu 16.** Ứng dụng chat cần server chủ động đẩy tin nhắn tới client real-time, serverless. Chọn?

- A. REST API + polling
- B. API Gateway WebSocket API + Lambda + DynamoDB lưu connectionId
- C. ALB
- D. SNS mobile push

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** API nội bộ chỉ được gọi từ VPC của 3 account khác trong công ty, không qua Internet. Chọn?

- A. Edge-optimized API
- B. Private API + interface VPC endpoint + resource policy `aws:SourceVpce`
- C. Regional API + WAF
- D. API key

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** Cần chuyển 10% traffic sang môi trường mới ở region khác qua DNS, có health check. Chọn?

- A. Simple routing
- B. Weighted routing
- C. Geolocation
- D. Multi-value

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** Route 53 failover cần kiểm tra sức khỏe một RDS ở private subnet. Health checker không truy cập được. Cách đúng?

- A. Mở RDS public
- B. Health check dựa trên CloudWatch Alarm của RDS
- C. Multi-value routing
- D. Calculated health check trên IP private

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Game multiplayer dùng UDP, người chơi toàn cầu, cần độ trễ thấp và failover giữa region dưới 1 phút, không phụ thuộc DNS cache. Chọn?

- A. CloudFront
- B. Global Accelerator
- C. Route 53 latency routing
- D. NLB đa region

<details><summary>Đáp án</summary>

**B.**
</details>
