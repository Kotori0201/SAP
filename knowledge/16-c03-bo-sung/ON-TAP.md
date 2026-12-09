# 📝 Ôn tập · Bổ sung SAP-C03 (20 câu)

[⬅ Về mục lục section](README.md)

> Tự trả lời trước, rồi bấm **Đáp án**.

---

**Câu 1.** SaaS B2B có 2.000 tenant nhỏ dùng gói Basic và 15 tenant gói Enterprise yêu cầu dữ liệu và compute tách biệt hoàn toàn vì quy định. Muốn chi phí thấp cho Basic. Mô hình nào?

- A. Silo cho tất cả tenant
- B. Pool cho Basic, silo (account/stack riêng) cho Enterprise
- C. Pool cho tất cả, phân tách bằng `tenant_id`
- D. Mỗi tenant một region riêng

<details><summary>Đáp án</summary>

**B.** Mô hình theo tier (bridge): Basic dùng chung để rẻ, Enterprise silo để đáp ứng yêu cầu cô lập. A quá đắt; C không đáp ứng Enterprise; D vô lý về vận hành.
</details>

---

**Câu 2.** Các tenant dùng chung một bảng DynamoDB, partition key có dạng `TENANT#<id>#...`. Lambda dùng chung một role. Cần bảo đảm code lỗi cũng không đọc được dữ liệu tenant khác. Chọn?

- A. Kiểm tra `tenant_id` trong code ứng dụng
- B. Tạo một bảng cho mỗi tenant
- C. Assume role với **session tag** `tenant_id`, policy dùng condition **`dynamodb:LeadingKeys`** theo `${aws:PrincipalTag/tenant_id}`
- D. Bật DynamoDB encryption bằng KMS

<details><summary>Đáp án</summary>

**C.** Cô lập được ép ở tầng IAM (ABAC), không phụ thuộc code. A dễ lỗi; B là silo, tốn vận hành; D không phân quyền giữa tenant.
</details>

---

**Câu 3.** Khi tenant chấm dứt hợp đồng, công ty phải chứng minh dữ liệu tenant trong S3, DynamoDB và backup không còn đọc được, nhanh nhất. Thiết kế từ đầu thế nào?

- A. Mã hóa dữ liệu mỗi tenant bằng **KMS key riêng**, khi rời đi lên lịch xóa key
- B. Dùng SSE-S3 cho mọi dữ liệu
- C. Viết script xóa từng object và item
- D. Đặt S3 Object Lock compliance

<details><summary>Đáp án</summary>

**A.** Xóa key làm mọi bản sao mã hóa bằng key đó (kể cả backup) không giải mã được ("crypto-shredding"). B dùng chung key; C chậm và dễ sót backup; D ngược mục tiêu.
</details>

---

**Câu 4.** 300 server on-prem cần upload file lên S3. Chính sách bảo mật cấm access key dài hạn; công ty đã có PKI nội bộ cấp chứng chỉ cho server. Chọn?

- A. Tạo IAM user cho mỗi server, xoay key 90 ngày
- B. Site-to-Site VPN + S3 gateway endpoint
- C. Cognito identity pool
- D. **IAM Roles Anywhere** với trust anchor là CA nội bộ

<details><summary>Đáp án</summary>

**D.** Server dùng chứng chỉ X.509 để đổi lấy credential tạm thời. A vẫn là key dài hạn; B chỉ là đường mạng, không cấp quyền; C dành cho người dùng ứng dụng.
</details>

---

**Câu 5.** Công ty có 12 cluster EKS. Mỗi lần tạo cluster mới phải sửa trust policy của nhiều role theo OIDC provider của cluster đó. Muốn bỏ việc này. Chọn?

- A. Gắn quyền vào instance role của node
- B. **EKS Pod Identity** với association service account → role
- C. Lưu access key trong Kubernetes Secret
- D. IAM Roles Anywhere cho từng pod

<details><summary>Đáp án</summary>

**B.** Trust policy dùng principal `pods.eks.amazonaws.com`, dùng lại cho mọi cluster. A cấp quyền cho mọi pod trên node; C là key dài hạn; D không phải cách dành cho pod EKS.
</details>

---

**Câu 6.** Nhân viên cần truy cập 40 ứng dụng web nội bộ trên ALB private. Công ty muốn bỏ VPN; mỗi request phải kiểm tra người dùng thuộc nhóm phù hợp trong IAM Identity Center và laptop đạt chuẩn bảo mật (qua công cụ quản lý thiết bị). Chọn?

- A. **AWS Verified Access** với trust provider Identity Center + thiết bị
- B. Client VPN với Active Directory
- C. ALB authenticate với Cognito
- D. Đưa ALB ra Internet kèm WAF chặn IP

<details><summary>Đáp án</summary>

**A.** Zero trust theo từng ứng dụng, kiểm tra danh tính và thiết bị mỗi request. B vẫn là VPN, không kiểm tra thiết bị; C không có trạng thái thiết bị; D lộ ứng dụng nội bộ.
</details>

---

**Câu 7.** Ứng dụng quản lý tài liệu có quy tắc phân quyền phức tạp (chủ sở hữu, phòng ban, mức mật). Quy tắc nằm rải rác trong code, khó audit. Muốn tách ra, quản lý tập trung. Chọn?

- A. IAM policy cho từng người dùng cuối
- B. Cognito user pool groups
- C. **Amazon Verified Permissions** với policy Cedar
- D. Lưu bảng phân quyền trong DynamoDB, tự viết logic

<details><summary>Đáp án</summary>

**C.** Phân quyền tài nguyên của ứng dụng bằng Cedar, gọi `IsAuthorized`, audit được. A dành cho tài nguyên AWS; B chỉ là nhóm thô; D vẫn tự viết logic.
</details>

---

**Câu 8.** Đội bảo mật cần gom CloudTrail, VPC Flow Logs, Route 53 Resolver logs và Security Hub findings từ 150 account, 6 region, theo một schema chuẩn để SIEM đọc, ít vận hành. Chọn?

- A. Tự xây pipeline Firehose → S3 cho từng nguồn
- B. Security Hub với cross-Region aggregation
- C. CloudTrail Lake
- D. **Amazon Security Lake** bật qua delegated admin, có rollup Region, SIEM là subscriber

<details><summary>Đáp án</summary>

**D.** Security Lake tự gom, chuẩn hóa OCSF, lưu S3 Parquet. A tốn vận hành; B chỉ là finding; C chỉ có sự kiện CloudTrail.
</details>

---

**Câu 9.** Auditor của khách hàng yêu cầu báo cáo SOC 2 Type II của AWS và công ty cần ký BAA để chạy dữ liệu y tế. Chọn?

- A. AWS Audit Manager
- B. **AWS Artifact** (Reports và Agreements)
- C. Security Hub CSPM
- D. Mở support case xin báo cáo

<details><summary>Đáp án</summary>

**B.** Artifact cung cấp báo cáo compliance của AWS và thỏa thuận như BAA. A thu thập bằng chứng phần trách nhiệm của bạn; C kiểm tra cấu hình.
</details>

---

**Câu 10.** Công ty có 14 region, 300 VPC và 80 chi nhánh dùng SD-WAN. Cần tách prod/dev/shared trên toàn cầu, chèn firewall giữa các phân đoạn và cấu hình tập trung. Chọn?

- A. Transit Gateway mỗi region + peering full mesh
- B. VPC peering
- C. **AWS Cloud WAN** với segment và network function group
- D. VPC Lattice

<details><summary>Đáp án</summary>

**C.** Cloud WAN: một core network toàn cầu, segment, policy JSON, service insertion. A làm được nhưng vận hành rất nặng; B không mở rộng; D là kết nối ứng dụng, không phải WAN.
</details>

---

**Câu 11.** Workload mới chạy trong subnet **chỉ có IPv6** để tiết kiệm phí IPv4 public, nhưng phải gọi một API đối tác chỉ có IPv4. Chọn?

- A. Bật **DNS64** trên subnet và route `64:ff9b::/96` tới **NAT Gateway (NAT64)**
- B. Egress-only Internet Gateway
- C. Gán Elastic IP cho từng instance
- D. Internet Gateway với route `::/0`

<details><summary>Đáp án</summary>

**A.** DNS64 tổng hợp địa chỉ IPv6, NAT Gateway dịch sang IPv4. B, D chỉ đi IPv6; C quay lại dùng IPv4.
</details>

---

**Câu 12.** Website video dùng CloudFront, người dùng ở 5 châu lục, origin là cụm packager on-prem bị quá tải do nhiều regional edge cache cùng lấy một nội dung. Cách giảm tải origin nhanh nhất?

- A. Tăng TTL lên 1 năm
- B. Thêm Global Accelerator trước origin
- C. Chuyển sang S3 Transfer Acceleration
- D. Bật **CloudFront Origin Shield** ở region gần origin

<details><summary>Đáp án</summary>

**D.** Origin Shield gom request từ các edge thành một lớp, tăng cache hit. A ảnh hưởng nội dung cập nhật; B, C không phải cache.
</details>

---

**Câu 13.** Ứng dụng leaderboard đang dùng ElastiCache (Redis) làm cache trước Aurora. Đội muốn bỏ Aurora, dùng một kho dữ liệu duy nhất có Redis API, đọc micro giây, **không mất dữ liệu khi node lỗi**. Chọn?

- A. ElastiCache bật backup hằng ngày
- B. DynamoDB + DAX
- C. **Amazon MemoryDB**
- D. Redis tự cài trên EC2 với AOF

<details><summary>Đáp án</summary>

**C.** MemoryDB là database in-memory bền (transaction log Multi-AZ), tương thích Redis/Valkey. A vẫn mất dữ liệu giữa hai lần backup; B không phải Redis API; D vận hành nặng.
</details>

---

**Câu 14.** Hãng bán lẻ và một công ty truyền thông muốn đếm số khách hàng chung để đo hiệu quả quảng cáo. Không bên nào được xem danh sách khách hàng của bên kia; chỉ được kết quả tổng hợp với ngưỡng tối thiểu. Chọn?

- A. Chia sẻ bảng qua Lake Formation cross-account
- B. **AWS Clean Rooms** với analysis rule aggregation
- C. Export CSV mã hóa gửi cho nhau
- D. Redshift data sharing

<details><summary>Đáp án</summary>

**B.** Clean Rooms cho phân tích chung, dữ liệu thô không rời account, chỉ trả kết quả gộp. A, D cho bên kia đọc dữ liệu; C lộ dữ liệu.
</details>

---

**Câu 15.** Công ty chạy Aurora, DynamoDB, ElastiCache Valkey và DocumentDB; dự định trong năm chuyển một phần sang Aurora Serverless v2 và mở thêm region. Muốn cam kết chi phí linh hoạt nhất. Chọn?

- A. **Database Savings Plans** 1 năm
- B. RDS Reserved Instances 3 năm
- C. Compute Savings Plans
- D. DynamoDB reserved capacity

<details><summary>Đáp án</summary>

**A.** Áp cho nhiều dịch vụ DB, cả serverless, mọi region, bất kể engine. B cứng theo cấu hình; C không áp cho DB; D chỉ DynamoDB provisioned.
</details>

---

**Câu 16.** Một ứng dụng GenAI nội bộ cần tóm tắt 2 triệu tài liệu mỗi tuần, không cần kết quả ngay. Đồng thời chatbot khách hàng cần độ trễ thấp kể cả giờ cao điểm. Cách tối ưu chi phí hợp lý?

- A. Dùng Provisioned Throughput cho cả hai
- B. Fine-tune model nhỏ cho cả hai
- C. Cả hai dùng Standard tier
- D. Tóm tắt bằng **batch inference** (hoặc Flex tier); chatbot dùng **Priority tier**

<details><summary>Đáp án</summary>

**D.** Tác vụ nền dùng lựa chọn rẻ, chịu độ trễ; tác vụ tương tác dùng Priority. A đắt; B tốn công và không giải quyết độ trễ cao điểm; C không tối ưu.
</details>

---

**Câu 17.** Yêu cầu tuân thủ: snapshot EBS của hệ thống thanh toán phải giữ 7 năm, **không ai** (kể cả admin) xóa được, nhưng đội muốn có 2 ngày để sửa nếu cấu hình sai. Chọn?

- A. Snapshot lock **governance**
- B. **Snapshot lock compliance** với cooling-off period 48 giờ, thời hạn 7 năm
- C. IAM policy deny `ec2:DeleteSnapshot`
- D. Data Lifecycle Manager giữ 7 năm

<details><summary>Đáp án</summary>

**B.** Compliance bất biến sau cooling-off; cooling-off cho phép sửa trong 48 giờ. A người có quyền vẫn mở được; C admin sửa được policy; D không chống xóa.
</details>

---

**Câu 18.** Đội nền tảng muốn mọi stack CloudFormation ở mọi account **bị từ chối trước khi tạo** nếu có bucket S3 không chặn public access. Chọn?

- A. Config rule + remediation tự bật Block Public Access
- B. Security Hub CSPM
- C. **CloudFormation Hooks** (Guard rule), triển khai qua StackSets
- D. Review code thủ công

<details><summary>Đáp án</summary>

**C.** Hooks chạy trước khi tạo tài nguyên, fail stack. A, B phát hiện sau khi tạo; D không tự động.
</details>

---

**Câu 19.** Team SRE cần SLO "99,9% request API có latency < 400 ms trong 28 ngày" cho các service trên EKS và cảnh báo khi error budget bị tiêu hao nhanh, ít công instrument. Chọn?

- A. **CloudWatch Application Signals** (auto-instrumentation) với SLO và alarm burn rate
- B. CloudWatch Synthetics canary mỗi phút
- C. X-Ray sampling 100% + dashboard tự vẽ
- D. CloudWatch RUM

<details><summary>Đáp án</summary>

**A.** Application Signals tự thu SLI và quản lý SLO. B chỉ đo request giả lập; C tốn chi phí và tự làm; D đo phía trình duyệt.
</details>

---

**Câu 20.** Runbook tự động vá 3.000 instance phải dừng ngay nếu quá 2% instance lỗi và mỗi lúc chỉ chạy trên 5% instance để tránh ảnh hưởng dịch vụ. Chọn?

- A. Lambda lặp qua toàn bộ instance và gọi SSH
- B. User data chạy `yum update` khi khởi động
- C. EC2 Image Builder tạo AMI mới
- D. **SSM Patch Manager / Run Command** với **MaxConcurrency 5%** và **MaxErrors 2%**

<details><summary>Đáp án</summary>

**D.** Rate limit và ngưỡng lỗi là "phanh" có sẵn của SSM. A không có kiểm soát; B chỉ áp khi khởi động; C cần thay instance, không phải vá tại chỗ.
</details>
