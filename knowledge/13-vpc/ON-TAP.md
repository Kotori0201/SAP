# 📝 Ôn tập · VPC & Networking (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** EC2 trong private subnet ở 3 AZ cần ra Internet, chịu được lỗi một AZ. Thiết kế đúng?

- A. Một NAT Gateway ở AZ-a
- B. Một NAT Gateway mỗi AZ, route table mỗi subnet trỏ tới NAT cùng AZ
- C. NAT Instance
- D. Internet Gateway cho private subnet

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 2.** Một subnet /24 có bao nhiêu IP dùng được cho EC2?

- A. 256
- B. 254
- C. 251
- D. 250

<details><summary>Đáp án</summary>

**C.** AWS giữ 5 IP mỗi subnet.
</details>

---

**Câu 3.** Cần chặn ngay một dải IP đang tấn công vào subnet web. Chọn?

- A. Security Group Deny rule
- B. NACL Deny rule
- C. Route table
- D. IAM policy

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 4.** Instance IPv6 trong private subnet cần tải bản vá từ Internet nhưng không nhận kết nối IPv6 từ ngoài. Chọn?

- A. NAT Gateway
- B. Egress-Only Internet Gateway
- C. Internet Gateway
- D. VPC Endpoint

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 5.** VPC A peer với VPC B. VPC B có NAT Gateway. Instance ở VPC A có thể ra Internet qua NAT của VPC B không?

- A. Có, nếu sửa route table
- B. Không, VPC peering không hỗ trợ edge-to-edge routing
- C. Có, nếu cùng account
- D. Có, nếu cùng region

<details><summary>Đáp án</summary>

**B.** Dùng Transit Gateway + Egress VPC.
</details>

---

**Câu 6.** Công ty có 150 VPC ở nhiều account và 2 data center. Cần định tuyến transitive, cô lập Prod với Dev nhưng cả hai dùng chung Shared Services. Chọn?

- A. Full mesh VPC peering
- B. Transit Gateway với nhiều route table, chia sẻ qua RAM
- C. VPN CloudHub
- D. PrivateLink

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 7.** Ứng dụng cần IP Multicast giữa các VPC. Chọn?

- A. VPC Peering
- B. Transit Gateway
- C. PrivateLink
- D. Direct Connect

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 8.** EC2 trong private subnet cần đọc S3 khối lượng lớn, không qua NAT, chi phí thấp nhất. Chọn?

- A. Interface endpoint cho S3
- B. Gateway endpoint cho S3
- C. NAT Gateway
- D. PrivateLink

<details><summary>Đáp án</summary>

**B.** Gateway endpoint miễn phí.
</details>

---

**Câu 9.** Server on-prem qua Direct Connect cần truy cập S3 riêng tư qua VPC. Gateway endpoint không hoạt động. Vì sao và giải pháp?

- A. Thiếu route; thêm route
- B. Gateway endpoint không mở rộng ra ngoài VPC; dùng S3 interface endpoint qua Private VIF
- C. Thiếu IAM; thêm IAM
- D. Phải dùng NAT Gateway

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 10.** Bucket chứa dữ liệu nhạy cảm chỉ được truy cập qua một VPC endpoint cụ thể. Chọn?

- A. Bucket policy Deny khi `aws:SourceIp` khác IP private
- B. Bucket policy Deny khi `aws:sourceVpce` khác ID endpoint
- C. Security Group
- D. NACL

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 11.** Đã có endpoint policy cho phép `s3:GetObject` trên bucket X, nhưng EC2 vẫn bị AccessDenied. Có thể do đâu? (chọn 2)

- A. IAM role của EC2 không cho phép
- B. Bucket policy chặn
- C. Endpoint policy thay thế IAM nên IAM không quan trọng
- D. S3 không hỗ trợ endpoint policy

<details><summary>Đáp án</summary>

**A và B.** Endpoint policy không thay thế IAM hay bucket policy.
</details>

---

**Câu 12.** Công ty SaaS cần cung cấp API cho 800 khách hàng truy cập riêng tư từ VPC của họ; nhiều khách hàng dùng CIDR trùng nhau. Chọn?

- A. VPC Peering với từng khách hàng
- B. PrivateLink: NLB + VPC endpoint service
- C. Transit Gateway
- D. Public ALB + WAF

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 13.** Cần kết nối on-prem tới VPC trong 2 ngày, mã hóa, chi phí thấp. Chọn?

- A. Direct Connect
- B. Site-to-Site VPN
- C. Client VPN
- D. VPC Peering

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 14.** Đội mạng không muốn cập nhật route thủ công mỗi khi thêm dải IP on-prem. Cấu hình VPN thế nào?

- A. Static routing
- B. Dynamic routing với BGP (khai báo ASN) và bật route propagation
- C. Thêm NAT
- D. Dùng Client VPN

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 15.** On-prem muốn đi Internet thông qua VPC (qua VPN). Thiết kế nào hoạt động?

- A. Qua NAT Gateway trong VPC
- B. Qua NAT Instance tự quản lý trong public subnet
- C. Qua Gateway endpoint
- D. Qua Egress-Only IGW

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 16.** Nhân viên làm việc tại nhà cần truy cập tài nguyên trong VPC và hệ thống on-prem, xác thực bằng IdP SAML của công ty. Chọn?

- A. Site-to-Site VPN cho mỗi nhân viên
- B. AWS Client VPN với SAML federated authentication, kết hợp S2S VPN tới on-prem
- C. Bastion host public
- D. Direct Connect

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 17.** Doanh nghiệp dùng Direct Connect nhưng quy định yêu cầu mọi dữ liệu truyền phải mã hóa. Chọn?

- A. DX đã mã hóa sẵn
- B. IPsec VPN chạy trên DX (Public VIF) hoặc MACsec
- C. TLS trên NLB
- D. Thêm LAG

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 18.** Một kết nối DX tới data center cần truy cập VPC ở us-east-1, eu-west-1 và ap-southeast-1. Chọn?

- A. Một DX mỗi region
- B. Direct Connect Gateway với Private VIF (hoặc Transit VIF + TGW)
- C. VPC Peering
- D. CloudHub

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 19.** VPC Flow Logs cho thấy request inbound được ACCEPT nhưng traffic trả về outbound bị REJECT. Nguyên nhân?

- A. Security Group
- B. NACL (stateless) thiếu rule outbound cho ephemeral ports
- C. Route table
- D. IAM

<details><summary>Đáp án</summary>

**B.**
</details>

---

**Câu 20.** Microservice chạy trên EC2, EKS và Lambda ở 15 account (nhiều VPC CIDR trùng nhau) cần gọi nhau qua HTTP, phân quyền "service A được gọi service B" bằng IAM, ít vận hành nhất. Chọn?

- A. Transit Gateway + ALB nội bộ
- B. Amazon VPC Lattice service network chia sẻ qua RAM, auth policy
- C. VPC Peering
- D. ECS Service Connect

<details><summary>Đáp án</summary>

**B.**
</details>
