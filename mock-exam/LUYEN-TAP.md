# 🧩 Luyện tập từng câu – Mock Exam #1

[⬅ Về README](README.md) · [Làm như thi thật](DE-THI.md) · [Bảng đáp án](DAP-AN.md)

> Mỗi câu có nút **▶ Xem đáp án & giải thích** ngay bên dưới. Tự chọn đáp án trước rồi mới bấm.
> Lưu ý: dùng file này để luyện thì đề không còn dùng được như **thi thử 180 phút** nữa. Nếu muốn giữ đề để thi thử theo lịch, hãy luyện từng câu sau khi đã làm full.

## Luyện theo domain

| Domain | Câu |
|---|---|
| **D1** Architecture design built for the cloud (19) | [2](#câu-2) · [6](#câu-6) · [10](#câu-10) · [14](#câu-14) · [17](#câu-17) · [21](#câu-21) · [23](#câu-23) · [25](#câu-25) · [29](#câu-29) · [33](#câu-33) · [37](#câu-37) · [45](#câu-45) · [49](#câu-49) · [53](#câu-53) · [56](#câu-56) · [57](#câu-57) · [64](#câu-64) · [66](#câu-66) · [71](#câu-71) |
| **D2** Security, compliance & governance (19) | [1](#câu-1) · [5](#câu-5) · [7](#câu-7) · [12](#câu-12) · [16](#câu-16) · [22](#câu-22) · [27](#câu-27) · [31](#câu-31) · [36](#câu-36) · [42](#câu-42) · [44](#câu-44) · [46](#câu-46) · [51](#câu-51) · [55](#câu-55) · [58](#câu-58) · [60](#câu-60) · [63](#câu-63) · [68](#câu-68) · [73](#câu-73) |
| **D3** Cost-optimized architecture (11) | [4](#câu-4) · [11](#câu-11) · [18](#câu-18) · [24](#câu-24) · [30](#câu-30) · [35](#câu-35) · [41](#câu-41) · [47](#câu-47) · [54](#câu-54) · [69](#câu-69) · [74](#câu-74) |
| **D4** Resilience, migration & business continuity (11) | [3](#câu-3) · [8](#câu-8) · [13](#câu-13) · [19](#câu-19) · [28](#câu-28) · [34](#câu-34) · [39](#câu-39) · [43](#câu-43) · [48](#câu-48) · [61](#câu-61) · [67](#câu-67) |
| **D5** Operational excellence & automation (15) | [9](#câu-9) · [15](#câu-15) · [20](#câu-20) · [26](#câu-26) · [32](#câu-32) · [38](#câu-38) · [40](#câu-40) · [50](#câu-50) · [52](#câu-52) · [59](#câu-59) · [62](#câu-62) · [65](#câu-65) · [70](#câu-70) · [72](#câu-72) · [75](#câu-75) |

---

### Câu 1

Một tập đoàn có 200 AWS account trong AWS Organizations (All Features). Đội bảo mật yêu cầu: không account thành viên nào (kể cả root user) được phép rời Organization, tắt CloudTrail hoặc xóa GuardDuty detector. Chỉ role `SecurityAdmin` của đội bảo mật được làm các việc này. Giải pháp nào ít vận hành nhất?

- A. Tạo IAM policy Deny trong từng account và gắn cho mọi user, role.
- B. Tạo một SCP Deny `organizations:LeaveOrganization`, `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail`, `guardduty:DeleteDetector` với điều kiện loại trừ ARN role `SecurityAdmin`, gắn vào Root.
- C. Tạo AWS Config rule phát hiện CloudTrail bị tắt và tự bật lại bằng SSM Automation.
- D. Gắn permission boundary cho mọi IAM role trong các account thành viên.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

SCP gắn ở Root áp cho mọi account thành viên, **kể cả root user**, chỉ một chỗ cấu hình; dùng `ArnNotLike aws:PrincipalARN` để loại trừ role SecurityAdmin. A vận hành nặng và root user không bị IAM policy chặn; C chỉ phát hiện sau khi xảy ra; D không áp cho root user và không quản lý tập trung.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Câu 2

Một công ty có microservice chạy trên EC2, ECS Fargate và Lambda, rải trên 12 account với nhiều VPC có **CIDR trùng nhau**. Các service cần gọi nhau qua HTTPS và đội bảo mật muốn phân quyền "service nào được gọi service nào" bằng IAM. Đội mạng muốn tránh quản lý peering, Transit Gateway và load balancer nội bộ. Giải pháp phù hợp nhất?

- A. Transit Gateway chia sẻ qua RAM, mỗi service đặt sau một internal ALB.
- B. VPC Peering full mesh giữa các VPC, dùng Security Group tham chiếu chéo.
- C. Amazon VPC Lattice: tạo service network chia sẻ qua RAM, đăng ký các service và áp auth policy dùng IAM.
- D. Tạo một PrivateLink endpoint service (NLB) cho từng microservice và interface endpoint ở mọi VPC tiêu thụ.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

VPC Lattice kết nối service ở nhiều VPC/account, **chấp nhận CIDR trùng**, hỗ trợ EC2/ECS/Lambda và **auth policy IAM**. A, B không chạy được khi CIDR trùng (peering/TGW cần CIDR không trùng); D làm được nhưng phải tạo NLB + endpoint cho từng service, không có phân quyền IAM service-to-service → nhiều vận hành.

📚 **Ôn lại:** [13-vpc](../knowledge/13-vpc/README.md)

</details>

---

### Câu 3

Công ty cần chuyển database MySQL 5 TB từ data center lên Amazon Aurora MySQL. Ứng dụng phải chạy liên tục, chỉ chấp nhận downtime vài phút lúc cutover. Đã có Direct Connect 1 Gbps. Giải pháp nào phù hợp nhất?

- A. Dùng `mysqldump` trong cửa sổ bảo trì cuối tuần rồi import vào Aurora.
- B. Copy dữ liệu bằng Snowball Edge, import vào S3 rồi load vào Aurora.
- C. Dùng AWS DMS với chế độ full load + CDC từ MySQL on-prem sang Aurora MySQL, cutover khi độ trễ replication gần bằng 0.
- D. Dùng AWS SCT chuyển schema rồi dùng DMS full load một lần.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D4 – Resilience, migration & business continuity

Cùng engine (MySQL → Aurora MySQL) nên **không cần SCT**; DMS **full load + CDC** giữ nguồn chạy và chỉ cần downtime lúc cutover. A downtime dài; B không giữ đồng bộ thay đổi; D thừa SCT và full load một lần không đáp ứng downtime vài phút.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 4

Một job phân tích Spark chạy mỗi đêm khoảng 4 giờ trên một EMR cluster chạy liên tục 24/7 (master và core node On-Demand). Dữ liệu đầu vào và đầu ra nằm trên S3. Công ty muốn giảm chi phí nhiều nhất mà không làm job kém tin cậy. **(Chọn HAI)**

- A. Mua Reserved Instances 3 năm cho toàn bộ cluster đang chạy liên tục.
- B. Chuyển sang transient cluster tự tạo khi job bắt đầu và tự terminate khi xong, dữ liệu đọc/ghi trên S3 qua EMRFS.
- C. Dùng instance fleets với Spot cho task node.
- D. Lưu dữ liệu trung gian lâu dài trên HDFS của core node để giảm request S3.
- E. Chạy master node bằng Spot Instance.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B, C** · D3 – Cost-optimized architecture

Job chỉ chạy 4 giờ → **transient cluster** bỏ chi phí 20 giờ rảnh, dữ liệu trên S3 (EMRFS) nên không mất khi tắt; **task node Spot** qua instance fleet rẻ mà không mất dữ liệu (task node không lưu HDFS). A vẫn trả cho thời gian rảnh; D sai vì HDFS mất khi tắt cluster; E rủi ro vì mất master là mất cả cluster.

📚 **Ôn lại:** [08-data-engineering](../knowledge/08-data-engineering/README.md)

</details>

---

### Câu 5

Một IAM role dùng cho ứng dụng đang có policy `AdministratorAccess`. Đội bảo mật muốn thay bằng policy least-privilege dựa trên các API mà role thực sự đã gọi trong 60 ngày qua, với ít công sức nhất. Chọn giải pháp?

- A. Dùng IAM Access Analyzer policy generation dựa trên CloudTrail trail của account.
- B. Dùng IAM Access Advisor rồi viết policy thủ công cho từng service.
- C. Bật AWS Config và đọc lịch sử cấu hình của role.
- D. Dùng Trusted Advisor security checks.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**Access Analyzer policy generation** đọc CloudTrail (tối đa 90 ngày) và sinh policy theo API thực sự đã gọi. B chỉ cho biết service dùng lần cuối, phải viết tay; C, D không cho biết API đã gọi.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Câu 6

Công ty muốn xây trợ lý GenAI cho nhân viên trả lời câu hỏi dựa trên tài liệu nội bộ trong S3 và SharePoint. Tài liệu cập nhật hằng ngày, câu trả lời phải kèm nguồn trích dẫn, không được để lộ số CMND/số tài khoản trong câu trả lời. Đội muốn ít vận hành nhất. Chọn giải pháp?

- A. Fine-tune một foundation model trên Amazon Bedrock mỗi tuần bằng toàn bộ tài liệu, dùng Amazon Comprehend lọc PII.
- B. Amazon Bedrock Knowledge Bases với data source S3 và SharePoint, vector store OpenSearch Serverless, đồng bộ định kỳ, và Bedrock Guardrails với sensitive information filter.
- C. Triển khai model mã nguồn mở trên SageMaker endpoint, tự viết pipeline embedding và lưu vector trong DynamoDB.
- D. Xây chatbot Amazon Lex với intent thủ công cho từng tài liệu.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

Dữ liệu đổi hằng ngày + cần trích dẫn → **RAG bằng Bedrock Knowledge Bases** (có connector S3, SharePoint, sync định kỳ); **Guardrails sensitive information filter** che PII trong output. A fine-tune không cập nhật kịp và không có citation; C, D nhiều vận hành hoặc không phù hợp.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Câu 7

Một ứng dụng dùng DynamoDB Global Tables ở `us-east-1` và `eu-west-1`. Một số trường được **mã hóa phía client** bằng AWS KMS trước khi ghi. Người dùng ở châu Âu đọc dữ liệu ở `eu-west-1` phải giải mã được mà không gọi API KMS sang `us-east-1`. Chọn giải pháp?

- A. Dùng AWS managed key `aws/dynamodb` ở mỗi region.
- B. Tạo hai customer managed key độc lập ở mỗi region và mã hóa dữ liệu hai lần.
- C. Dùng SSE-S3.
- D. Dùng KMS multi-Region key: primary ở `us-east-1`, replica ở `eu-west-1`.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

**Multi-Region key** có cùng key material ở nhiều region → giải mã tại chỗ, không gọi cross-region; phù hợp Global Tables + client-side encryption. A không dùng cho client-side và key khác nhau mỗi region; B phức tạp, sai thiết kế; C không liên quan DynamoDB.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 8

Ứng dụng web chạy EC2 Auto Scaling + Aurora MySQL ở `ap-southeast-1`. Yêu cầu DR sang `ap-northeast-1`: **RPO 15 phút, RTO 1 giờ**, chi phí càng thấp càng tốt. Chọn chiến lược?

- A. Snapshot Aurora và AMI hằng ngày, copy sang region DR, khôi phục khi có sự cố.
- B. Aurora Global Database với secondary cluster ở region DR, copy AMI sang region DR; khi sự cố dùng CloudFormation dựng ASG và chuyển Route 53 failover.
- C. Chạy active-active đầy đủ quy mô production ở cả hai region.
- D. Bật Aurora Multi-AZ và ASG trải 3 AZ trong region hiện tại.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D4 – Resilience, migration & business continuity

RPO 15 phút/RTO 1 giờ + chi phí thấp → **Pilot Light**: DB luôn replicate (Aurora Global, lag < 1s), app tier dựng bằng IaC khi sự cố. A RPO 24 giờ không đạt; C quá đắt; D không bảo vệ khi mất cả region.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 9

Công ty có 2.000 EC2 (Windows và Linux) thuộc môi trường dev và prod. Dev được vá vào tối thứ Ba, prod vào 2 giờ sáng Chủ nhật; ban kiểm toán cần báo cáo tuân thủ vá lỗi. Giải pháp ít vận hành nhất?

- A. AWS Systems Manager Patch Manager: patch baseline, patch group theo tag, hai maintenance window chạy `AWS-RunPatchBaseline`, theo dõi bằng Patch compliance.
- B. Tạo AMI mới mỗi tháng và thay toàn bộ instance.
- C. Cron job trên từng máy gọi `yum update`/Windows Update.
- D. Amazon Inspector tự động vá lỗi phát hiện được.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**Patch Manager** với patch group (tag), maintenance window riêng, `AWS-RunPatchBaseline` và báo cáo compliance là cách managed cho cả Windows và Linux. B, C vận hành nặng; D Inspector chỉ phát hiện lỗ hổng, không vá.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Câu 10

Ứng dụng mobile cho phép người dùng upload video tới 2 GB qua REST API (API Gateway + Lambda) rồi lưu vào S3. Upload thường thất bại. Giải pháp tốt nhất?

- A. Tăng timeout của API Gateway lên tối đa và tăng RAM Lambda.
- B. Dùng API Gateway WebSocket API để upload theo luồng.
- C. API trả về S3 pre-signed URL (multipart upload), client upload thẳng lên S3.
- D. Đặt CloudFront trước API Gateway.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

API Gateway giới hạn payload **10 MB** và timeout ~29 giây → dùng **pre-signed URL** (multipart) để client upload thẳng lên S3. A không vượt được giới hạn payload; B, D không giải quyết giới hạn kích thước.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Câu 11

Một viện nghiên cứu chia sẻ bộ dữ liệu 300 TB trên S3 cho hàng trăm tổ chức đối tác (mỗi đối tác có AWS account riêng). Viện muốn đối tác tự trả chi phí request và data transfer khi tải dữ liệu. Chọn?

- A. Phân phối qua CloudFront và tính phí đối tác.
- B. Bật S3 Requester Pays trên bucket.
- C. Copy dữ liệu sang bucket của từng đối tác.
- D. Tạo pre-signed URL cho từng đối tác.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D3 – Cost-optimized architecture

**Requester Pays**: người tải trả phí request và data transfer, chủ bucket vẫn trả phí lưu trữ. A, D chủ bucket vẫn trả phí transfer; C nhân bản dữ liệu 300 TB rất tốn kém.

📚 **Ôn lại:** [11-cost-control](../knowledge/11-cost-control/README.md)

</details>

---

### Câu 12

Một nhà cung cấp SaaS giám sát cần quyền read-only vào 50 account của công ty. Đội bảo mật lo ngại vấn đề **confused deputy**. Giải pháp nào đúng và dễ triển khai hàng loạt nhất?

- A. Dùng CloudFormation StackSets tạo IAM role ở mọi account, trust policy cho phép account của nhà cung cấp với điều kiện `sts:ExternalId` bằng giá trị nhà cung cấp cấp cho công ty.
- B. Tạo IAM user có access key read-only ở mỗi account và gửi cho nhà cung cấp.
- C. Tạo role tin tưởng account nhà cung cấp, không cần điều kiện vì đã giới hạn read-only.
- D. Thêm điều kiện `aws:SourceIp` theo IP của nhà cung cấp vào trust policy.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

Bên thứ 3 + nhiều account → role có điều kiện **`sts:ExternalId`** (chống confused deputy), triển khai hàng loạt bằng **StackSets**. B dùng credential dài hạn; C thiếu External ID; D IP không chống được confused deputy.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Câu 13

Công ty chuẩn bị chuyển 400 VM từ VMware lên EC2 theo hướng rehost. Trước tiên cần thu thập cấu hình, hiệu năng mà **không cài agent** trên VM, sau đó migrate với downtime tối thiểu. **(Chọn HAI)**

- A. Triển khai AWS Application Discovery Service Agentless Collector trên VMware vCenter.
- B. Chỉ dùng AWS Migration Evaluator để migrate VM.
- C. Dùng AWS Application Migration Service (MGN) để replicate liên tục và cutover.
- D. Dùng AWS DataSync copy file disk VM lên S3.
- E. Dùng Snowball Edge cho mỗi đợt migrate.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A, C** · D4 – Resilience, migration & business continuity

**Agentless Collector** thu thập inventory/hiệu năng VMware không cần agent; **MGN** replicate liên tục và cutover với downtime thấp. B chỉ xây business case; D, E không phải công cụ rehost server.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 14

Bảng DynamoDB phục vụ trang sản phẩm; vài sản phẩm "hot" bị đọc hàng trăm nghìn lần mỗi giây gây throttling. Yêu cầu độ trễ micro giây và **không sửa nhiều code**. Chọn?

- A. Tăng RCU lên gấp đôi.
- B. Đặt ElastiCache Redis trước DynamoDB và viết logic cache-aside.
- C. Tạo GSI trên khóa sản phẩm.
- D. Dùng DynamoDB Accelerator (DAX).

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**DAX** cache item ở mức micro giây, API tương thích DynamoDB nên **gần như không sửa code**, giải quyết hot key. A tốn kém, không giải quyết hot partition; B phải sửa code nhiều; C không giảm tải đọc trên cùng item.

📚 **Ôn lại:** [06-databases](../knowledge/06-databases/README.md)

</details>

---

### Câu 15

Công ty có 60 account, mỗi account ghi log ứng dụng vào CloudWatch Logs. Đội SIEM cần toàn bộ log đổ về một bucket S3 trung tâm ở account Log Archive **gần real-time**. Chọn giải pháp?

- A. Chạy `CreateExportTask` hằng giờ ở mỗi account.
- B. Tạo subscription filter ở mỗi account gửi tới một CloudWatch Logs destination ở account trung tâm, đằng sau là Kinesis Data Firehose ghi vào S3.
- C. Bật CloudWatch cross-account observability.
- D. Dùng AWS Config aggregator.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**Subscription filter → cross-account log destination → Firehose → S3** cho near real-time về bucket trung tâm. A export có thể trễ tới 12 giờ; C cho phép xem nhưng không đưa log vào S3 cho SIEM; D không liên quan log ứng dụng.

📚 **Ôn lại:** [09-monitoring](../knowledge/09-monitoring/README.md)

</details>

---

### Câu 16

Bucket S3 chứa dữ liệu thanh toán chỉ được truy cập qua VPC endpoint `vpce-0abc` của VPC xử lý thanh toán; mọi truy cập khác (kể cả từ console) phải bị chặn. Chọn?

- A. Security Group của endpoint chỉ cho phép subnet thanh toán.
- B. Bucket policy Deny khi `aws:SourceIp` không thuộc CIDR của VPC.
- C. Bucket policy Deny mọi `s3:*` khi `aws:SourceVpce` khác `vpce-0abc`.
- D. NACL của subnet thanh toán.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**`aws:SourceVpce`** trong bucket policy là cách chặn mọi truy cập không đi qua endpoint cụ thể. B sai vì `aws:SourceIp` không áp dụng cho traffic qua VPC endpoint; A, D không chặn truy cập từ nơi khác (console, Internet).

📚 **Ôn lại:** [13-vpc](../knowledge/13-vpc/README.md)

</details>

---

### Câu 17

Công ty có 40 VPC ở nhiều account và data center on-prem kết nối qua Direct Connect. Yêu cầu: server on-prem phân giải được record trong private hosted zone `aws.corp`, còn EC2 trong mọi VPC phân giải được `corp.local` của DNS on-prem. Quản lý tập trung, ít vận hành. Chọn?

- A. Tạo Route 53 Resolver inbound và outbound endpoint trong VPC networking dùng chung; DNS on-prem forward `aws.corp` tới inbound endpoint; tạo forwarding rule `corp.local` qua outbound endpoint, chia sẻ rule qua RAM và associate với các VPC; associate private hosted zone với các VPC.
- B. Chạy DNS server BIND trên EC2 trong mỗi VPC.
- C. Tạo outbound endpoint trong cả 40 VPC.
- D. Chuyển toàn bộ record on-prem lên public hosted zone.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

Mô hình hybrid DNS chuẩn: **inbound endpoint** cho on-prem hỏi vào AWS, **outbound endpoint + forwarding rule** cho VPC hỏi ra on-prem, **chia sẻ rule qua RAM** để quản lý tập trung. B, C nhiều vận hành; D làm lộ record nội bộ.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Câu 18

Công ty dự kiến chuyển dần workload từ EC2 sang ECS Fargate và Lambda trong năm tới, có thể dời một phần sang region khác. Mức chi tiêu compute ổn định khoảng $40/giờ. Muốn giảm giá bằng cam kết 1 năm. Chọn?

- A. Standard Reserved Instances 1 năm.
- B. EC2 Instance Savings Plan.
- C. Compute Savings Plan.
- D. Spot Instances cho toàn bộ workload.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

**Compute Savings Plan** áp cho EC2, **Fargate, Lambda**, đổi được family và **region**. A, B bị khóa vào EC2/family/region; D Spot không phù hợp cho mọi workload và không phải cam kết.

📚 **Ôn lại:** [11-cost-control](../knowledge/11-cost-control/README.md)

</details>

---

### Câu 19

Đội SRE muốn kiểm chứng ứng dụng ECS trên 3 AZ vẫn phục vụ được khi một AZ mất kết nối mạng, và thí nghiệm phải tự dừng nếu tỷ lệ lỗi 5xx vượt 2%. Chọn?

- A. Tắt thủ công subnet của một AZ trong giờ thấp điểm.
- B. AWS Fault Injection Service với action gây gián đoạn mạng ở một AZ và stop condition là CloudWatch Alarm tỷ lệ 5xx.
- C. AWS Resilience Hub chạy assessment.
- D. Amazon Inspector network reachability.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D4 – Resilience, migration & business continuity

**FIS** thực thi thí nghiệm gây lỗi có **stop condition** bằng CloudWatch Alarm. A thủ công, rủi ro, không tự dừng; C đánh giá nhưng không tự gây lỗi; D không phải chaos engineering.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 20

Đội phát triển muốn deploy phiên bản Lambda mới: 10% traffic trong 10 phút đầu, sau đó 100%; tự rollback nếu tỷ lệ lỗi tăng. Chọn?

- A. AWS CodeDeploy với deployment config `Canary10Percent10Minutes` trên Lambda alias, gắn CloudWatch Alarm để rollback.
- B. Route 53 weighted record 10/90.
- C. Tạo API Gateway stage mới và chuyển dần.
- D. Cập nhật `$LATEST` và theo dõi thủ công.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**CodeDeploy** dịch chuyển traffic qua **Lambda alias** với cấu hình canary và rollback theo **CloudWatch Alarm**. B Route 53 không chia traffic giữa version Lambda; C, D không có rollback tự động.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Câu 21

Hệ thống thương mại điện tử phát sự kiện "đơn hàng mới" cần đi tới dịch vụ thanh toán, kho và email; mỗi dịch vụ xử lý độc lập, có retry, không mất sự kiện khi dịch vụ tạm ngừng. Riêng dịch vụ email chỉ nhận đơn có `tier = premium`. Chọn?

- A. Một SQS queue dùng chung, ba consumer cùng đọc.
- B. Lambda nhận sự kiện rồi gọi đồng bộ lần lượt ba dịch vụ.
- C. Kinesis Data Streams với một shard.
- D. SNS topic fan-out tới ba SQS queue; subscription của queue email có filter policy `tier = premium`.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**SNS fan-out → SQS** cho mỗi consumer: độc lập, retry, bền vững khi consumer tạm ngừng; **filter policy** cho queue email. A các consumer tranh nhau message; B ghép chặt, lỗi dây chuyền; C một shard giới hạn throughput và không lọc theo subscriber.

📚 **Ôn lại:** [07-service-communication](../knowledge/07-service-communication/README.md)

</details>

---

### Câu 22

Ban kiểm toán yêu cầu ghi lại **ai đã đọc từng object** trong bucket chứa hồ sơ y tế. Chọn?

- A. CloudTrail management events.
- B. CloudTrail data events cho S3 (`GetObject`) trên bucket đó.
- C. VPC Flow Logs.
- D. S3 Storage Lens.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

Đọc object là **data event**; CloudTrail mặc định chỉ ghi management event → bật **S3 data events**. A không ghi `GetObject`; C không có danh tính người gọi; D chỉ là thống kê.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 23

File server Windows on-prem phục vụ người dùng qua SMB, xác thực bằng Active Directory. Công ty muốn dữ liệu lưu trên S3 (sau đó chuyển dần sang Glacier bằng lifecycle), người dùng vẫn truy cập file share như cũ với dữ liệu hay dùng được cache cục bộ. Chọn?

- A. Amazon S3 File Gateway với SMB tích hợp AD.
- B. Volume Gateway – cached volumes.
- C. Tape Gateway.
- D. AWS DataSync chạy mỗi giờ.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**S3 File Gateway (SMB + AD)** giữ giao thức file share quen thuộc, cache cục bộ, dữ liệu trên S3, lifecycle sang Glacier. B là block iSCSI; C là băng từ ảo; D chỉ đồng bộ, người dùng không truy cập file share trên S3. (C03 xếp đồng bộ dữ liệu hybrid vào task 1.3.)

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 24

Công ty nghi ngờ nhiều EC2 bị cấp thừa tài nguyên, đặc biệt về **bộ nhớ**, và muốn nhận khuyến nghị đổi instance type dựa trên dữ liệu sử dụng thực tế. Chọn?

- A. Cost Explorer rightsizing theo CPU.
- B. Trusted Advisor low utilization check.
- C. Bật AWS Compute Optimizer và cài CloudWatch Agent để gửi metric bộ nhớ.
- D. AWS Budgets.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

**Compute Optimizer** gợi ý right-size bằng ML; metric **bộ nhớ cần CloudWatch Agent**. A, B chủ yếu theo CPU; D không gợi ý kích thước.

📚 **Ôn lại:** [11-cost-control](../knowledge/11-cost-control/README.md)

</details>

---

### Câu 25

Clickstream từ website cần được 10 ứng dụng khác nhau tiêu thụ real-time với độ trễ thấp; sự kiện của mỗi user phải theo đúng thứ tự; khi một consumer lỗi, phải đọc lại được dữ liệu của 7 ngày trước. Chọn?

- A. Amazon Data Firehose ghi vào S3.
- B. Kinesis Data Streams với partition key là `userId`, retention 7 ngày, consumer dùng enhanced fan-out.
- C. SQS FIFO với Message Group ID là `userId`.
- D. SNS FIFO tới 10 queue.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

Nhiều consumer + **replay** + thứ tự theo user → **Kinesis Data Streams** (partition key userId, retention 7 ngày, enhanced fan-out cho độ trễ thấp). A Firehose không lưu/replay; C SQS FIFO một message chỉ một consumer xử lý; D SNS không lưu để replay.

📚 **Ôn lại:** [08-data-engineering](../knowledge/08-data-engineering/README.md)

</details>

---

### Câu 26

Công ty dùng AWS Organizations và muốn mỗi account mới tự động có VPC chuẩn, bộ guardrail phòng ngừa/phát hiện, CloudTrail và Config tập trung, và quyền truy cập SSO cho đúng nhóm. Ít công sức nhất?

- A. Viết script Lambda gọi `CreateAccount` rồi chạy CloudFormation.
- B. Dùng Service Catalog với template VPC.
- C. Tự cấu hình Organizations, Config và CloudTrail organization trail.
- D. Thiết lập AWS Control Tower landing zone và tạo account bằng Account Factory (hoặc AFT).

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D5 – Operational excellence & automation

**Control Tower** dựng landing zone, guardrail, logging tập trung, tích hợp IAM Identity Center; **Account Factory/AFT** tạo account theo baseline. A, C tự xây, nhiều công sức; B chỉ phân phối template.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Câu 27

Ứng dụng chạy trên ECS Fargate kết nối Amazon RDS PostgreSQL. Chính sách yêu cầu đổi mật khẩu database mỗi 30 ngày, ứng dụng không được lưu mật khẩu trong code hay image. Ít vận hành nhất?

- A. Lưu mật khẩu trong AWS Secrets Manager với managed rotation cho RDS, task definition tham chiếu secret trong phần `secrets`.
- B. Lưu trong SSM Parameter Store SecureString và tự viết Lambda đổi mật khẩu theo lịch EventBridge.
- C. Lưu trong biến môi trường của task definition và đổi thủ công.
- D. Dùng IAM database authentication với token 30 ngày.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**Secrets Manager managed rotation** cho RDS + ECS inject secret qua `secrets` trong task definition. B phải tự viết rotation; C vi phạm yêu cầu; D token IAM chỉ có hiệu lực 15 phút và không phải cơ chế "30 ngày".

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 28

Ứng dụng tài chính dùng PostgreSQL cần: người dùng ở 3 châu lục đọc với độ trễ thấp từ region gần nhất, DR với RPO khoảng 1 giây và RTO dưới 1 phút khi region chính sập. Chọn?

- A. RDS PostgreSQL Multi-AZ với read replica cùng region.
- B. DynamoDB Global Tables.
- C. Aurora PostgreSQL Global Database với secondary cluster ở 2 region còn lại.
- D. Snapshot RDS copy sang các region mỗi giờ.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D4 – Resilience, migration & business continuity

**Aurora Global Database**: đọc ở region phụ, lag < 1 giây, promote region phụ với **RTO < 1 phút**. A chỉ trong một region; B không phải PostgreSQL; D RPO tới 1 giờ.

📚 **Ôn lại:** [06-databases](../knowledge/06-databases/README.md)

</details>

---

### Câu 29

Quy trình xử lý hồ sơ bảo hiểm: trích xuất dữ liệu từ ảnh scan, dùng LLM tóm tắt, kiểm tra quy tắc nghiệp vụ; nếu số tiền > $10.000 thì chờ chuyên viên phê duyệt (có thể mất tới 7 ngày). Cần audit từng bước. Chọn?

- A. Bedrock Agent tự quyết định các bước.
- B. AWS Step Functions Standard workflow điều phối Textract, Bedrock, Lambda và bước chờ phê duyệt bằng `.waitForTaskToken`.
- C. Step Functions Express workflow với Wait state 7 ngày.
- D. Chuỗi Lambda gọi nhau qua SQS.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

Luồng **xác định trước**, chờ người duyệt tới 7 ngày, cần audit → **Standard workflow** (chạy tới 1 năm) + **task token**. A agent tự quyết, khó audit/kiểm soát; C Express tối đa 5 phút; D khó theo dõi và quản lý trạng thái.

📚 **Ôn lại:** [07-service-communication](../knowledge/07-service-communication/README.md)

</details>

---

### Câu 30

Bucket S3 lưu 1 PB log: truy cập nhiều trong 30 ngày đầu, ít truy cập từ ngày 30–90, hầu như không truy cập sau 1 năm nhưng phải giữ 7 năm; sau năm đầu, chấp nhận chờ tới 12 giờ khi cần lấy lại. Chọn lifecycle tối ưu chi phí?

- A. Standard → Standard-IA sau 30 ngày → Glacier Flexible Retrieval sau 90 ngày → Glacier Deep Archive sau 365 ngày → xóa sau 7 năm.
- B. Giữ ở Standard và bật Intelligent-Tiering sau 7 năm.
- C. Standard → One Zone-IA sau 1 ngày → xóa sau 7 năm.
- D. Glacier Deep Archive ngay từ ngày đầu.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D3 – Cost-optimized architecture

Theo mẫu truy cập: IA sau 30 ngày, Glacier Flexible sau 90 ngày, **Deep Archive sau 1 năm** (lấy lại 12–48 giờ, rẻ nhất), xóa sau 7 năm. B không tối ưu; C One Zone-IA rủi ro và sai mẫu truy cập; D Deep Archive ngay từ đầu làm truy cập 30 ngày đầu rất đắt và chậm.

📚 **Ôn lại:** [11-cost-control](../knowledge/11-cost-control/README.md)

</details>

---

### Câu 31

Đội bảo mật muốn **ngăn chặn** việc tạo EBS volume không mã hóa ở mọi account và region trong Organization. Chọn biện pháp phòng ngừa?

- A. AWS Config rule `encrypted-volumes` với thông báo SNS.
- B. SCP Deny `ec2:CreateVolume` và `ec2:RunInstances` khi điều kiện `ec2:Encrypted` là `false`, gắn ở Root.
- C. Trusted Advisor security check.
- D. Amazon Macie.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

"Ngăn chặn" ở mọi account → **SCP** với điều kiện **`ec2:Encrypted = false`**. A chỉ phát hiện sau khi tạo; C, D không liên quan.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Câu 32

EC2 trong private subnet không có đường ra Internet (không NAT). Admin cần shell vào instance, không dùng bastion, không mở port 22, mọi lệnh phải được ghi lại. Chọn? 

- A. EC2 Instance Connect qua Internet.
- B. Bastion host trong public subnet với log CloudTrail.
- C. SSM Session Manager với interface VPC endpoint cho `ssm`, `ssmmessages`, `ec2messages`, IAM instance profile phù hợp, ghi log phiên vào S3/CloudWatch Logs.
- D. Site-to-Site VPN cho từng admin.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D5 – Operational excellence & automation

**Session Manager** không cần port 22/bastion, log phiên vào S3/CloudWatch; instance không có Internet nên cần **VPC endpoint ssm, ssmmessages, ec2messages**. A cần đường mạng và port 22; B vẫn dùng bastion; D không giải quyết shell và log lệnh.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Câu 33

Game multiplayer dùng UDP, server chạy ở 3 region. Đối tác ISP chỉ whitelist được vài IP cố định; khi một region lỗi, người chơi phải được chuyển sang region khác trong dưới 1 phút, không phụ thuộc DNS cache. Chọn?

- A. AWS Global Accelerator với endpoint group ở 3 region.
- B. Route 53 latency-based routing với TTL 60 giây.
- C. CloudFront với origin là NLB.
- D. NLB với Elastic IP ở mỗi region.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**Global Accelerator**: 2 IP Anycast tĩnh, hỗ trợ **UDP**, failover region **< 1 phút**, không phụ thuộc DNS cache. B phụ thuộc TTL/cache; C CloudFront không phục vụ UDP game; D nhiều IP, không failover toàn cầu.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Câu 34

Sau một vụ ransomware ở công ty khác, ban giám đốc yêu cầu: bản backup của mọi account phải được sao chép sang một account cô lập, **không ai (kể cả root của account nguồn hay account backup)** xóa hay rút ngắn thời gian lưu được trong 1 năm. Chọn?

- A. Bật S3 Versioning cho bucket backup.
- B. SCP Deny `backup:DeleteRecoveryPoint`.
- C. Snapshot EBS thủ công và copy sang account khác.
- D. AWS Backup cross-account copy sang backup vault ở account cô lập, bật Backup Vault Lock chế độ compliance với retention tối thiểu 1 năm.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D4 – Resilience, migration & business continuity

**AWS Backup cross-account copy** sang account cô lập + **Vault Lock compliance mode** (kể cả root không xóa/rút ngắn được). A, C không chống xóa; B SCP không áp cho management account và có thể bị gỡ.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 35

Hóa đơn cho thấy chi phí **NAT Gateway data processing** rất cao. Phân tích cho thấy phần lớn traffic là EC2 trong private subnet đọc/ghi S3 và DynamoDB cùng region. Cách giảm chi phí hiệu quả nhất?

- A. Thay NAT Gateway bằng NAT Instance lớn hơn.
- B. Tạo gateway VPC endpoint cho S3 và DynamoDB, cập nhật route table của private subnet.
- C. Chuyển EC2 sang public subnet.
- D. Bật S3 Transfer Acceleration.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D3 – Cost-optimized architecture

**Gateway endpoint** cho S3 và DynamoDB **miễn phí**, traffic không qua NAT Gateway → hết phí data processing. A vẫn tốn và kém HA; C giảm bảo mật; D không liên quan.

📚 **Ôn lại:** [13-vpc](../knowledge/13-vpc/README.md)

</details>

---

### Câu 36

Công ty muốn xây **data perimeter**: chỉ danh tính thuộc Organization mới được truy cập S3 bucket và KMS key của Organization, kể cả khi một team vô tình viết bucket policy cho phép `Principal: *`. Giải pháp tập trung nhất?

- A. Bật S3 Block Public Access ở từng bucket.
- B. Dùng IAM Access Analyzer để phát hiện và sửa thủ công.
- C. Resource Control Policy (RCP) ở Root Deny truy cập S3/KMS khi `aws:PrincipalOrgID` khác ID của Organization (trừ AWS service principal).
- D. SCP Deny `s3:PutBucketPolicy`.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**RCP** đặt giới hạn tối đa **trên resource** cho toàn org, chặn principal ngoài org kể cả khi bucket policy cho phép `*`. A không chặn principal của account khác được cấp quyền; B phản ứng thủ công; D không chặn policy đã có và cản trở vận hành.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Câu 37

Một ứng dụng gồm 15 service trên cùng ECS cluster cần gọi nhau bằng tên ngắn, có retry, timeout và metric độ trễ/lỗi theo từng service, không muốn tự vận hành service mesh hay ALB nội bộ cho từng service. Chọn?

- A. Amazon ECS Service Connect.
- B. AWS App Mesh với Envoy sidecar.
- C. Một internal ALB cho mỗi service.
- D. Route 53 private hosted zone record thủ công.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**ECS Service Connect**: discovery bằng tên ngắn, proxy managed có retry/timeout, metric theo service trong ECS. B App Mesh đang bị AWS ngừng hỗ trợ và phải vận hành sidecar; C, D nhiều vận hành hoặc thiếu retry/metric.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Câu 38

Công ty dùng nhiều stack CloudFormation trên 80 account. Thỉnh thoảng có người sửa Security Group bằng console để mở SSH ra `0.0.0.0/0`. Cần tự động phát hiện và **khắc phục** trên toàn bộ account. Chọn?

- A. Chạy CloudFormation drift detection hằng ngày và gửi email.
- B. AWS Config managed rule `restricted-ssh` triển khai qua conformance pack cho Organization, với auto remediation bằng SSM Automation gỡ rule vi phạm.
- C. Amazon GuardDuty.
- D. Amazon Inspector network reachability.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**Config rule + auto remediation SSM Automation**, triển khai toàn org bằng **conformance pack**. A drift chỉ phát hiện, không sửa, và chỉ với tài nguyên của stack; C, D không phải công cụ tuân thủ cấu hình.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 39

Công ty cần chuyển 2 PB dữ liệu lưu trữ từ on-prem lên S3 Glacier Deep Archive trong 2 tháng. Đường truyền Internet 500 Mbps đang dùng chung cho văn phòng. Chọn?

- A. AWS DataSync qua Internet với giới hạn băng thông.
- B. S3 Transfer Acceleration.
- C. Nhiều thiết bị AWS Snowball Edge Storage Optimized, import vào S3 rồi dùng lifecycle rule chuyển sang Glacier Deep Archive.
- D. Lắp Direct Connect mới 10 Gbps.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D4 – Resilience, migration & business continuity

2 PB qua 500 Mbps mất **hơn 1 năm** → **Snowball Edge** (nhiều thiết bị), import vào S3 rồi **lifecycle** sang Deep Archive (Snowball không import thẳng vào Glacier). A, B quá chậm; D lắp đặt mất nhiều tuần – tháng và vẫn tốn thời gian chuyển.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 40

Đội nền tảng quản lý 120 account bằng CloudFormation (pipeline và StackSets). Quy định mới: mọi RDS DB instance phải bật Multi-AZ và mã hóa storage; stack vi phạm phải **bị từ chối trước khi tài nguyên được tạo**, áp dụng cho mọi account. Giải pháp nào ít vận hành nhất?

- A. AWS Config managed rule kèm auto-remediation bằng SSM Automation để bật Multi-AZ và mã hóa sau khi tạo.
- B. CloudFormation Hooks dùng Guard rule kiểm tra `AWS::RDS::DBInstance`, chế độ FAIL, kích hoạt ở mọi account bằng StackSets.
- C. Security Hub CSPM với tiêu chuẩn AWS Foundational Security Best Practices, gửi finding cho đội ứng dụng.
- D. Bắt buộc review template thủ công trước mỗi lần merge.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**CloudFormation Hooks** chạy **trước khi** CloudFormation tạo/sửa tài nguyên và làm stack thất bại nếu vi phạm (policy as code, proactive); StackSets triển khai hook cho toàn Organization. A, C chỉ **phát hiện/sửa sau** khi tài nguyên đã tồn tại (và mã hóa storage không bật được tại chỗ); D không tự động, dễ sót.

📚 **Ôn lại:** [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

</details>

---

### Câu 41

Công ty có 40 account sandbox cho developer. Khi chi phí tháng của một account vượt ngân sách, phải tự động chặn việc tạo instance mới trong account đó, đồng thời thông báo cho chủ account. Ít vận hành nhất?

- A. AWS Budgets với Budget Action áp SCP hạn chế lên account (hoặc OU) và thông báo SNS.
- B. Lambda chạy mỗi giờ đọc Cost Explorer rồi xóa instance.
- C. CloudWatch billing alarm gửi email.
- D. Trusted Advisor cost optimization.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D3 – Cost-optimized architecture

**Budget Actions** áp **SCP** (hoặc IAM policy) tự động khi vượt ngưỡng + thông báo. B tự viết, rủi ro xóa nhầm; C chỉ cảnh báo; D không thực thi.

📚 **Ôn lại:** [11-cost-control](../knowledge/11-cost-control/README.md)

</details>

---

### Câu 42

Một ALB public phục vụ website qua CloudFront. Người dùng có thể gọi thẳng DNS của ALB và bỏ qua WAF gắn trên CloudFront. ALB phải tiếp tục là public. Cách ngăn truy cập trực tiếp hiệu quả nhất? **(Chọn HAI)**

- A. CloudFront thêm custom header bí mật vào origin request; listener rule của ALB chỉ forward request có header đúng, các request khác trả 403.
- B. NACL của subnet ALB chỉ cho phép danh sách IP CloudFront nhập tay.
- C. Security Group của ALB chỉ cho phép inbound từ AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing`.
- D. Bật Shield Advanced trên ALB.
- E. Đặt Global Accelerator trước ALB.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A, C** · D2 – Security, compliance & governance

**Custom header bí mật** + listener rule (hoặc WAF) trên ALB, kết hợp **managed prefix list origin-facing của CloudFront** trong Security Group. B danh sách IP thay đổi, nhập tay dễ sai; D, E không ngăn truy cập trực tiếp.

📚 **Ôn lại:** [05-caching](../knowledge/05-caching/README.md)

</details>

---

### Câu 43

Công ty chuyển Oracle on-prem (nhiều stored procedure, package PL/SQL) sang Aurora PostgreSQL, database nguồn phải chạy tới lúc cutover. Chọn?

- A. AWS DMS full load, không cần chuyển schema.
- B. Oracle Data Pump export rồi import vào Aurora.
- C. AWS Snowball Edge.
- D. Chuyển schema và code bằng AWS SCT (hoặc DMS Schema Conversion), sau đó AWS DMS full load + CDC.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D4 – Resilience, migration & business continuity

Khác engine + có stored procedure → **SCT/DMS Schema Conversion** chuyển schema và code, **DMS full load + CDC** cho dữ liệu. A thiếu chuyển schema; B Data Pump chỉ dùng cho Oracle → Oracle; C không giữ đồng bộ.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 44

Đội bảo mật muốn một dashboard duy nhất hiển thị finding từ GuardDuty, Inspector, Macie và kết quả kiểm tra CIS AWS Foundations Benchmark của toàn bộ 150 account. Chọn?

- A. CloudWatch dashboard cross-account.
- B. Amazon Detective.
- C. AWS Security Hub với delegated administrator account, bật AWS Config và standard CIS ở các account.
- D. AWS Trusted Advisor organizational view.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**Security Hub** gom finding từ GuardDuty, Inspector, Macie; standard **CIS** chạy bằng **Config**; **delegated admin** cho toàn org. A không có finding bảo mật; B dùng để điều tra; D không gom finding các dịch vụ này.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 45

Nhà máy có 50.000 cảm biến gửi số đo mỗi giây. Cần truy vấn xu hướng của giờ gần nhất rất nhanh, dữ liệu cũ hơn lưu rẻ hơn nhưng vẫn truy vấn SQL được, serverless. Chọn database?

- A. Amazon RDS PostgreSQL.
- B. Amazon Timestream.
- C. Amazon DocumentDB.
- D. Amazon Redshift provisioned.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

**Timestream**: time series serverless, **memory store** cho dữ liệu gần đây, **magnetic store** rẻ cho dữ liệu cũ, truy vấn SQL. A, D không serverless và không tối ưu time series; C không phải time series.

📚 **Ôn lại:** [08-data-engineering](../knowledge/08-data-engineering/README.md)

</details>

---

### Câu 46

Nhân viên đăng nhập bằng Microsoft Entra ID. Công ty có 80 AWS account và muốn: đồng bộ user/group tự động, SSO vào mọi account, phân quyền theo thuộc tính `department` của user mà không phải tạo permission set riêng cho từng phòng ban. Chọn?

- A. IAM Identity Center với Entra ID làm external IdP (SAML 2.0 + SCIM), bật attributes for access control và dùng `aws:PrincipalTag/department` trong permission set.
- B. Tạo SAML provider trong IAM ở từng account.
- C. Cognito User Pool liên kết Entra ID.
- D. AD Connector tới Entra ID.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**Identity Center + Entra ID (SAML + SCIM)** đồng bộ user/group; **attributes for access control** biến `department` thành session tag cho **ABAC**. B quản lý từng account; C dành cho ứng dụng khách hàng; D AD Connector dành cho AD on-prem.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Câu 47

Một dịch vụ chạy trên ECS Fargate có tải nền ổn định 10 task và có đỉnh tải khó đoán lên tới 60 task. Ứng dụng stateless, chịu được việc task bị dừng. Muốn giảm chi phí mà vẫn giữ năng lực nền ổn định. Chọn?

- A. Chuyển toàn bộ sang EC2 Reserved Instances.
- B. Chỉ dùng FARGATE_SPOT cho mọi task.
- C. Mua Compute Savings Plan cho 60 task.
- D. Capacity provider strategy: `FARGATE` với `base = 10`, phần tăng thêm phân bổ chủ yếu cho `FARGATE_SPOT`.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D3 – Cost-optimized architecture

Capacity provider strategy: **base 10 task FARGATE** (ổn định), phần tăng thêm **FARGATE_SPOT** (rẻ). A sai mô hình; B nền tảng không ổn định; C cam kết cho đỉnh 60 task là lãng phí.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Câu 48

Công ty chạy SQL Server và SAP trên server vật lý ở data center. Cần giải pháp DR lên AWS: RPO tính bằng giây, RTO tính bằng phút, chi phí ở trạng thái chờ thấp, có thể failback về data center sau sự cố. Chọn?

- A. AWS Elastic Disaster Recovery.
- B. AWS Application Migration Service.
- C. AWS Backup với lịch backup mỗi giờ.
- D. Snowball Edge gửi dữ liệu mỗi tuần.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D4 – Resilience, migration & business continuity

**Elastic Disaster Recovery**: replicate block liên tục (RPO giây), failover vài phút, staging chi phí thấp, **có failback**. B dùng cho migration; C RPO 1 giờ, RTO dài; D không đáp ứng.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 49

Data lake trên S3 phục vụ nhiều phòng ban ở nhiều account. Phòng Marketing không được thấy cột `email` và chỉ thấy dòng thuộc khu vực của mình; phòng Finance ở account khác cần truy vấn cùng bảng **mà không copy dữ liệu**. Truy vấn bằng Athena. Chọn?

- A. Bucket policy theo prefix cho từng phòng ban.
- B. Tạo view Athena riêng cho mỗi phòng ban và copy dữ liệu sang bucket của họ.
- C. AWS Lake Formation: data filter cấp cột/hàng, chia sẻ cross-account (qua RAM) cho account Finance.
- D. IAM policy trên Glue Data Catalog.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

**Lake Formation**: data filter cấp **cột/hàng**, chia sẻ **cross-account không copy dữ liệu**, áp quyền cho Athena. A không lọc cột/hàng; B copy dữ liệu; D IAM trên catalog không lọc cột/hàng.

📚 **Ôn lại:** [08-data-engineering](../knowledge/08-data-engineering/README.md)

</details>

---

### Câu 50

Pipeline CI/CD nằm ở account Tooling, cần deploy CloudFormation vào account Prod. Artifact lưu trong S3 ở Tooling, mã hóa bằng KMS. Cấu hình nào đúng?

- A. Dùng AWS managed key `aws/s3` và tạo IAM user ở Prod.
- B. Tạo role ở Prod cho phép CodePipeline của Tooling assume; dùng customer managed KMS key với key policy cho phép role Prod giải mã; bucket policy artifact cho phép role Prod đọc.
- C. Copy artifact sang Prod bằng S3 Replication rồi deploy thủ công.
- D. Đặt pipeline trực tiếp trong Prod và cấp quyền admin cho developer.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

Pipeline cross-account cần: **role ở account đích** cho Tooling assume, **customer managed KMS key** có key policy cho role đích, **bucket policy** artifact cho phép đọc. A `aws/s3` không chia sẻ cross-account; C, D sai mô hình.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Câu 51

Yêu cầu tuân thủ: private key TLS của website **không bao giờ rời thiết bị phần cứng** do công ty kiểm soát độc quyền, và cần giảm tải xử lý TLS cho web server NGINX trên EC2. Chọn?

- A. ACM certificate gắn trên ALB.
- B. AWS KMS asymmetric key.
- C. NLB TLS listener với ACM.
- D. AWS CloudHSM với SSL/TLS offload cho NGINX.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

**CloudHSM** single-tenant, private key không rời HSM, hỗ trợ **SSL/TLS offload** cho NGINX/Apache. A, C dùng ACM (không phải HSM độc quyền của bạn); B KMS không làm TLS offload cho web server.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 52

Công ty chạy 40 microservice trên Amazon EKS và Amazon ECS. Đội SRE muốn định nghĩa SLO cho từng service (99,9% request thành công và p99 latency dưới 500 ms trong 30 ngày), cảnh báo khi error budget bị tiêu hao nhanh và xem service map các phụ thuộc. Yêu cầu ít công instrument nhất. Chọn?

- A. Bật Amazon CloudWatch Application Signals (auto-instrumentation qua CloudWatch agent/AWS Distro for OpenTelemetry), tạo SLO cho từng service và alarm theo burn rate.
- B. Tạo CloudWatch Synthetics canary gọi từng API mỗi phút và đặt alarm theo tỷ lệ thành công của canary.
- C. Thêm code đẩy custom metric latency từ mỗi service, viết Lambda chạy hằng giờ để tính error budget.
- D. Bật CloudWatch RUM trên frontend web.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**Application Signals** tự thu SLI (latency, lỗi, khả dụng) từ request thật, có **service map**, quản lý **SLO** và alarm **burn rate**, auto-instrument nên ít công. B chỉ đo request giả lập, không phản ánh toàn bộ traffic; C tự làm, tốn công; D đo phía trình duyệt, không phải SLO từng service backend.

📚 **Ôn lại:** [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

</details>

---

### Câu 53

Công ty bán API cho khách hàng theo gói Basic (10 request/giây, 10.000 request/ngày) và Premium (100 request/giây, không giới hạn quota). API dùng API Gateway REST. Chọn?

- A. Lambda authorizer đếm request trong DynamoDB.
- B. Usage plans với API keys cho từng khách hàng, cấu hình throttle và quota theo gói.
- C. WAF rate-based rule theo IP.
- D. Hai API riêng cho hai gói.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

**Usage plans + API keys** cấu hình **throttle** và **quota** theo từng gói khách hàng. A tự xây; C theo IP chứ không theo khách hàng; D nhân đôi vận hành.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Câu 54

Team phân tích chạy Athena trên log JSON thô lưu S3 (nhiều TB, hàng triệu file nhỏ), chi phí quét rất cao. Cách giảm chi phí hiệu quả nhất?

- A. Chuyển sang Redshift provisioned.
- B. Nén file JSON bằng ZIP.
- C. Dùng AWS Glue ETL chuyển sang Parquet, gộp thành file lớn, partition theo ngày, và lọc theo partition trong truy vấn.
- D. Bật S3 Intelligent-Tiering.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

Athena tính phí theo dữ liệu quét → **Parquet (dạng cột) + file lớn + partition + lọc partition** giảm mạnh. A đắt hơn cho phân tích ad-hoc; B ZIP không tách được (splittable); D không giảm lượng quét.

📚 **Ôn lại:** [08-data-engineering](../knowledge/08-data-engineering/README.md)

</details>

---

### Câu 55

Đội quản trị muốn đảm bảo mọi ứng dụng trong Organization chỉ gọi được các foundation model đã được phê duyệt trên Amazon Bedrock và **luôn** áp guardrail đã duyệt. Cách thực thi tập trung nhất?

- A. SCP/IAM policy chỉ cho phép `bedrock:InvokeModel` trên ARN model được duyệt và Deny khi điều kiện `bedrock:GuardrailIdentifier` không khớp guardrail đã duyệt.
- B. Gửi hướng dẫn cho các team phát triển.
- C. Bật model invocation logging và review hằng tuần.
- D. Đặt WAF trước Bedrock endpoint.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

Thực thi tập trung bằng **policy**: giới hạn resource ARN model được phép và điều kiện **`bedrock:GuardrailIdentifier`**. B, C không thực thi; D WAF không đặt trước Bedrock API.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Câu 56

Công ty dùng Direct Connect 10 Gbps làm kết nối chính tới VPC. Cần đường dự phòng chi phí thấp, tự chuyển khi DX lỗi. Chọn?

- A. Direct Connect thứ hai ở cùng location.
- B. VPC Peering.
- C. AWS Site-to-Site VPN qua Internet tới cùng VGW/TGW, dùng BGP để route tự chuyển khi DX lỗi.
- D. AWS Client VPN.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

**Site-to-Site VPN backup** qua Internet là dự phòng rẻ, **BGP** tự chuyển route khi DX lỗi. A đắt hơn và cùng location vẫn chung điểm lỗi; B, D không phải kết nối on-prem site-to-site. (C03 xếp hybrid connectivity có failover vào task 1.3.)

📚 **Ôn lại:** [13-vpc](../knowledge/13-vpc/README.md)

</details>

---

### Câu 57

Đội dữ liệu muốn chạy Apache Kafka trên AWS, giữ nguyên Kafka API, nhưng không muốn lập kế hoạch capacity broker hay quản lý scale. Chọn?

- A. Kinesis Data Streams on-demand.
- B. Kafka tự cài trên EC2 Auto Scaling.
- C. Amazon MQ.
- D. Amazon MSK Serverless.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**MSK Serverless**: Kafka API, không quản lý capacity broker. A không phải Kafka API; B tự vận hành; C là ActiveMQ/RabbitMQ.

📚 **Ôn lại:** [08-data-engineering](../knowledge/08-data-engineering/README.md)

</details>

---

### Câu 58

Đội tuân thủ cần tự động quét toàn bộ S3 bucket của 100 account để tìm dữ liệu nhạy cảm (số thẻ, CMND) và gửi cảnh báo về account bảo mật. Chọn?

- A. GuardDuty S3 Protection.
- B. Amazon Macie với delegated administrator, automated sensitive data discovery, finding gửi qua EventBridge.
- C. Amazon Inspector.
- D. AWS Config rule `s3-bucket-public-read-prohibited`.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**Macie** phát hiện dữ liệu nhạy cảm trong S3; **delegated admin** + **automated sensitive data discovery** cho toàn org; finding qua EventBridge. A phát hiện mối đe dọa; C quét lỗ hổng; D chỉ kiểm tra public.

📚 **Ôn lại:** [15-other-services](../knowledge/15-other-services/README.md)

</details>

---

### Câu 59

Organization có 80 account. Yêu cầu: log ứng dụng trong CloudWatch Logs của mọi account phải được gom **gần thời gian thực** về account Log Archive, lưu **7 năm** với chi phí thấp, và truy vấn được bằng SQL khi điều tra sự cố. Chọn?

- A. Tạo subscription filter (hoặc account-level subscription policy) ở mỗi account gửi tới CloudWatch Logs destination trong account Log Archive → Amazon Data Firehose → S3, lifecycle chuyển sang lớp Glacier sau 90 ngày; truy vấn bằng Athena.
- B. Giữ log tại từng account với retention 7 năm, dùng CloudWatch cross-account observability để xem tập trung.
- C. Lambda chạy hằng ngày gọi `CreateExportTask` ở mọi account để xuất log sang S3.
- D. Bật CloudTrail organization trail ghi vào account Log Archive.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**Cross-account subscription → Firehose → S3** gom gần real-time, lưu lâu dài rẻ nhờ **S3 lifecycle**, truy vấn bằng **Athena**. B lưu 7 năm trong CloudWatch Logs rất đắt; C không gần real-time và export task bị giới hạn đồng thời; D chỉ chứa sự kiện API, không phải log ứng dụng.

📚 **Ôn lại:** [09-monitoring/02-cloudwatch-logs](../knowledge/09-monitoring/02-cloudwatch-logs.md)

</details>

---

### Câu 60

GuardDuty báo một IAM role có hành vi bất thường. Đội bảo mật cần điều tra: role này đã gọi API gì, từ IP nào, liên quan tới instance nào trong 2 tuần qua, dưới dạng trực quan. Chọn?

- A. Amazon Inspector.
- B. AWS Config timeline.
- C. Amazon Detective.
- D. Trusted Advisor.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**Detective** dựng behavior graph từ CloudTrail, VPC Flow Logs, GuardDuty để **điều tra root cause** trực quan. A quét lỗ hổng; B theo dõi cấu hình; D best practice.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 61

Website tĩnh trên S3 ở `us-east-1` phục vụ qua CloudFront. Yêu cầu website vẫn hoạt động nếu S3 ở `us-east-1` gặp sự cố. Chọn?

- A. Tăng TTL của CloudFront lên 1 năm.
- B. S3 Cross-Region Replication sang bucket ở region khác; cấu hình CloudFront origin group với bucket thứ hai làm secondary origin.
- C. Route 53 latency routing tới hai S3 website endpoint.
- D. Bật S3 Versioning.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D4 – Resilience, migration & business continuity

**Origin group** (primary + secondary) với bucket ở region khác được **CRR** → CloudFront tự failover theo mã lỗi. A chỉ phục vụ được nội dung đã cache; C S3 website endpoint không có health check tốt và mất tính năng CloudFront; D không giúp khi region lỗi.

📚 **Ôn lại:** [05-caching](../knowledge/05-caching/README.md)

</details>

---

### Câu 62

Amazon Inspector phát hiện một CVE nghiêm trọng ảnh hưởng 4.000 EC2 instance chạy sau nhiều Auto Scaling group. Công ty muốn **tự động vá** khi có finding, nhưng mỗi lúc chỉ được vá **tối đa 10%** số instance và phải **dừng ngay** nếu quá **3%** instance vá lỗi; kết quả gửi cho đội vận hành. Chọn?

- A. Lambda nhận finding và SSH song song vào toàn bộ instance để chạy lệnh cập nhật.
- B. Cập nhật launch template sang AMI mới và terminate toàn bộ instance cùng lúc.
- C. Patch Manager với maintenance window chạy trên tất cả instance cùng lúc, bỏ qua lỗi để hoàn tất nhanh.
- D. EventBridge rule nhận finding Inspector, kích hoạt SSM Automation runbook chạy `AWS-RunPatchBaseline` qua Run Command với **MaxConcurrency 10%** và **MaxErrors 3%**, thông báo qua SNS.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D5 – Operational excellence & automation

Đây là **controlled remediation**: SSM có sẵn **rate control** (MaxConcurrency) và **ngưỡng lỗi** (MaxErrors) để dừng khi có sự cố; EventBridge tự kích hoạt runbook. A không có giới hạn an toàn và cần mở SSH; B gây gián đoạn toàn bộ; C vi phạm yêu cầu 10%/3%.

📚 **Ôn lại:** [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

</details>

---

### Câu 63

Công ty chứng khoán phải lưu bản ghi giao dịch dạng WORM trong 7 năm; không ai, kể cả root user, được xóa hay rút ngắn thời gian lưu. Chọn?

- A. S3 Object Lock chế độ compliance với retention 7 năm (bật versioning).
- B. S3 Object Lock chế độ governance.
- C. Bucket policy Deny `s3:DeleteObject`.
- D. MFA Delete.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**Object Lock compliance mode**: không ai (kể cả root) xóa hay rút ngắn retention. B governance cho phép user có quyền đặc biệt bỏ qua; C, D có thể bị gỡ bởi admin/root.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 64

500 người dùng Windows cần file share SMB có ACL NTFS, xác thực AD, sẵn sàng cao giữa 2 AZ; dữ liệu chủ yếu là tài liệu văn phòng, ưu tiên chi phí. Chọn?

- A. Amazon EFS One Zone.
- B. Amazon FSx for Lustre.
- C. Amazon FSx for Windows File Server Multi-AZ với storage HDD.
- D. EC2 Windows file server tự quản lý trên EBS gp3.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

**FSx for Windows File Server**: SMB, NTFS ACL, AD, **Multi-AZ**, **HDD** rẻ cho tài liệu văn phòng. A EFS không hỗ trợ SMB/Windows; B Lustre cho HPC; D tự quản lý, HA phức tạp. (C03 xếp chọn storage theo access pattern vào task 1.5.)

📚 **Ôn lại:** [04-storage](../knowledge/04-storage/README.md)

</details>

---

### Câu 65

Trước khi Auto Scaling terminate một instance, ứng dụng phải upload log cuối cùng lên S3 và tự deregister khỏi hệ thống bên ngoài. Chọn?

- A. Viết script trong user data.
- B. ASG lifecycle hook (Terminating:Wait) + EventBridge rule kích hoạt SSM Automation/Run Command chạy script, rồi `CompleteLifecycleAction`.
- C. Đặt DeletionPolicy Retain cho instance.
- D. Suspend process `Terminate`.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**Lifecycle hook** giữ instance ở Terminating:Wait, **EventBridge** kích hoạt **SSM** chạy script, sau đó complete action. A user data chạy lúc khởi động; C, D sai cơ chế.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Câu 66

Lambda function trong VPC cần gọi API của đối tác; đối tác chỉ cho phép một địa chỉ IP nguồn cố định. Chọn?

- A. Đặt Lambda trong private subnet, route `0.0.0.0/0` qua NAT Gateway có Elastic IP; đối tác whitelist EIP đó.
- B. Đặt Lambda trong public subnet và gán Elastic IP cho Lambda.
- C. Dùng VPC endpoint tới đối tác.
- D. Dùng Global Accelerator trước Lambda.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

Lambda trong VPC **không có IP public** → ra Internet qua **NAT Gateway có EIP** cố định. B không gán EIP cho Lambda được và public subnet không cho Lambda ra Internet; C, D không áp dụng.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Câu 67

Đội kiến trúc muốn đánh giá định kỳ (và trong pipeline CI/CD trước khi deploy) xem ứng dụng có đáp ứng RTO 30 phút / RPO 5 phút cho sự cố AZ và region không, kèm khuyến nghị cải thiện và đề xuất alarm, SOP. Chọn?

- A. AWS Trusted Advisor.
- B. AWS Fault Injection Service.
- C. Amazon Inspector.
- D. AWS Resilience Hub với resiliency policy RTO/RPO.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D4 – Resilience, migration & business continuity

**Resilience Hub** đánh giá ứng dụng theo **resiliency policy (RTO/RPO)**, đưa khuyến nghị, đề xuất alarm/SOP/thí nghiệm, tích hợp CI/CD. A không đo RTO/RPO; B thực thi thí nghiệm chứ không đánh giá chính sách; C quét lỗ hổng.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Câu 68

Ứng dụng web sau ALB bị tấn công SQL injection, bot cào dữ liệu và một số IP gửi hàng nghìn request/phút. Chọn giải pháp quản lý tập trung trên ALB?

- A. Security Group chặn IP.
- B. AWS WAF web ACL trên ALB với AWS Managed Rules (SQLi), Bot Control và rate-based rule.
- C. Shield Standard.
- D. Network Firewall.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**WAF**: managed rule SQLi, **Bot Control**, **rate-based rule** gắn trên ALB. A SG không có Deny; C Shield Standard chống DDoS L3/L4; D Network Firewall không phải WAF lớp HTTP chuyên dụng cho ứng dụng.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Câu 69

Ban tài chính muốn báo cáo chi phí theo từng team, và mọi tài nguyên phải gắn tag `Team` với giá trị thuộc danh sách chuẩn. Chọn kết hợp phù hợp?

- A. Chỉ dùng Tag Editor gắn tag hằng tháng.
- B. Cost Explorer lọc theo service.
- C. Tag Policy chuẩn hóa giá trị `Team` toàn Organization, SCP Deny tạo tài nguyên thiếu tag `Team`, và kích hoạt `Team` là Cost Allocation Tag.
- D. AWS Budgets cho từng team.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

**Tag Policy** chuẩn hóa giá trị, **SCP + Null condition** bắt buộc có tag, **Cost Allocation Tag** để báo cáo chi phí. A thủ công; B không theo team; D không đảm bảo gắn tag.

📚 **Ôn lại:** [11-cost-control](../knowledge/11-cost-control/README.md)

</details>

---

### Câu 70

Consumer của một custom event bus EventBridge bị lỗi trong 3 ngày khiến các sự kiện không được xử lý. Event bus đã bật archive. Sau khi sửa lỗi, cần xử lý lại các sự kiện trong 3 ngày đó. Chọn?

- A. Replay sự kiện từ EventBridge archive cho khoảng thời gian 3 ngày.
- B. Lấy sự kiện từ CloudTrail và gửi lại thủ công.
- C. Không thể, EventBridge không lưu sự kiện.
- D. Đọc lại từ SQS DLQ.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**EventBridge Archive & Replay** phát lại sự kiện trong khoảng thời gian chọn. B CloudTrail không chứa custom event; C sai vì đã bật archive; D không có DLQ trong kịch bản.

📚 **Ôn lại:** [09-monitoring](../knowledge/09-monitoring/README.md)

</details>

---

### Câu 71

Team đã xây agent bằng framework mã nguồn mở (Strands Agents). Agent cần chạy production serverless với phiên cô lập, bộ nhớ dài hạn giữa các cuộc hội thoại, biến các API nội bộ thành tool (MCP), xác thực OAuth để thay người dùng gọi hệ thống khác, và trace đầy đủ. Chọn?

- A. Chạy agent trên EC2 Auto Scaling và tự xây các thành phần.
- B. Amazon Lex V2.
- C. Amazon Bedrock AgentCore (Runtime, Memory, Gateway, Identity, Observability).
- D. SageMaker real-time endpoint.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

**AgentCore** cung cấp **Runtime** (phiên cô lập, serverless), **Memory**, **Gateway** (API → tool MCP), **Identity** (OAuth), **Observability** cho agent dùng framework bất kỳ. A tự xây; B là chatbot intent; D chỉ host model.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Câu 72

Pipeline CodePipeline build container image và triển khai lên Amazon EKS ở account Production. Yêu cầu bảo mật mới: (1) image có lỗ hổng mức CRITICAL **không được deploy**; (2) cluster **chỉ chạy image đã đi qua pipeline**, chứng minh được nguồn gốc. Chọn?

- A. Bật ECR basic scanning và để đội bảo mật xem kết quả hằng tuần.
- B. Trong CodeBuild, quét image bằng Amazon Inspector và cho build thất bại khi có CVE CRITICAL; ký image bằng AWS Signer (Notation); cluster dùng admission controller chỉ chấp nhận image có chữ ký hợp lệ.
- C. Chỉ dùng tag `latest` và bật tag immutability trên ECR.
- D. Bật GuardDuty EKS Runtime Monitoring để phát hiện container độc hại.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

DevSecOps: **quét trong pipeline** (Inspector) chặn image lỗi trước khi deploy, **ký artifact** (Signer) và **kiểm tra chữ ký khi chạy** bảo đảm nguồn gốc. A không chặn và quá chậm; C tag immutability không chứng minh nguồn gốc (và `latest` không nên immutable); D phát hiện hành vi lúc chạy, không ngăn CVE trước deploy.

📚 **Ôn lại:** [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

</details>

---

### Câu 73

Đội an ninh mạng yêu cầu EC2 trong 30 VPC chỉ được ra Internet tới các domain trong danh sách cho phép (vd `*.corp-partner.com`, repo phần mềm), có IPS, kiểm soát tập trung. Các VPC đã gắn Transit Gateway. Chọn?

- A. Security Group outbound theo IP của domain.
- B. NACL outbound.
- C. Route 53 Resolver DNS Firewall riêng lẻ trong từng VPC, không kiểm tra traffic.
- D. Inspection VPC chứa AWS Network Firewall với stateful domain list rule group, định tuyến egress của mọi VPC qua Transit Gateway tới inspection VPC rồi NAT Gateway.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

**Network Firewall** trong **inspection VPC** + **TGW**: lọc **domain allow list** (stateful), có **IPS**, quản lý tập trung. A IP của domain thay đổi; B NACL không lọc domain; C DNS Firewall không kiểm tra traffic và không phải IPS.

📚 **Ôn lại:** [13-vpc](../knowledge/13-vpc/README.md)

</details>

---

### Câu 74

Data lake có hàng tỷ object với mẫu truy cập thay đổi liên tục, không đoán trước; công ty muốn tự động tối ưu chi phí lưu trữ và tránh phí truy xuất bất ngờ. Chọn?

- A. S3 Intelligent-Tiering (bật thêm Archive Access tier cho dữ liệu rất lâu không dùng).
- B. S3 Standard-IA cho toàn bộ.
- C. S3 One Zone-IA.
- D. S3 Glacier Instant Retrieval cho toàn bộ.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D3 – Cost-optimized architecture

**Intelligent-Tiering** tự chuyển tier theo truy cập, **không phí truy xuất**, có Archive tier tùy chọn. B, C, D có phí truy xuất và không thích ứng mẫu truy cập.

📚 **Ôn lại:** [04-storage](../knowledge/04-storage/README.md)

</details>

---

### Câu 75

Đội SRE cần một **monitoring account** xem được metric, log và trace (X-Ray) của 30 account workload trong cùng Organization, tạo dashboard và alarm tập trung, không copy dữ liệu thủ công. Chọn?

- A. CloudWatch Logs export sang S3 trung tâm rồi dùng Athena.
- B. CloudWatch cross-account observability: liên kết các source account với monitoring account.
- C. AWS Config aggregator.
- D. Security Hub.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**CloudWatch cross-account observability** liên kết source account với monitoring account để xem **metric, log, trace** và tạo dashboard/alarm tập trung. A chỉ log và không real-time; C, D không phải công cụ observability.

📚 **Ôn lại:** [09-monitoring](../knowledge/09-monitoring/README.md)

</details>

---
