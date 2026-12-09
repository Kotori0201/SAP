# 🎯 Mock Exam SAP-C03 – Đề thi

> **75 câu · 180 phút · Đạt ≈ 750/1000 (tương đương khoảng 72–75% câu đúng)**
> Làm liền một lần, không tra cứu. Ghi đáp án vào [PHIEU-TRA-LOI.md](PHIEU-TRA-LOI.md), làm xong mới mở [DAP-AN.md](DAP-AN.md).
> Câu có ghi **(Chọn HAI)** phải chọn đủ 2 đáp án mới tính đúng.

⏱️ Mốc thời gian gợi ý: **câu 25 ở phút 60 · câu 50 ở phút 120 · xong câu 75 ở phút 165 · 15 phút cuối xem lại câu đã đánh dấu.**

---

### Câu 1
Một tập đoàn có 200 AWS account trong AWS Organizations (All Features). Đội bảo mật yêu cầu: không account thành viên nào (kể cả root user) được phép rời Organization, tắt CloudTrail hoặc xóa GuardDuty detector. Chỉ role `SecurityAdmin` của đội bảo mật được làm các việc này. Giải pháp nào ít vận hành nhất?

- A. Tạo IAM policy Deny trong từng account và gắn cho mọi user, role.
- B. Tạo một SCP Deny `organizations:LeaveOrganization`, `cloudtrail:StopLogging`, `cloudtrail:DeleteTrail`, `guardduty:DeleteDetector` với điều kiện loại trừ ARN role `SecurityAdmin`, gắn vào Root.
- C. Tạo AWS Config rule phát hiện CloudTrail bị tắt và tự bật lại bằng SSM Automation.
- D. Gắn permission boundary cho mọi IAM role trong các account thành viên.

### Câu 2
Một công ty có microservice chạy trên EC2, ECS Fargate và Lambda, rải trên 12 account với nhiều VPC có **CIDR trùng nhau**. Các service cần gọi nhau qua HTTPS và đội bảo mật muốn phân quyền "service nào được gọi service nào" bằng IAM. Đội mạng muốn tránh quản lý peering, Transit Gateway và load balancer nội bộ. Giải pháp phù hợp nhất?

- A. Transit Gateway chia sẻ qua RAM, mỗi service đặt sau một internal ALB.
- B. VPC Peering full mesh giữa các VPC, dùng Security Group tham chiếu chéo.
- C. Amazon VPC Lattice: tạo service network chia sẻ qua RAM, đăng ký các service và áp auth policy dùng IAM.
- D. Tạo một PrivateLink endpoint service (NLB) cho từng microservice và interface endpoint ở mọi VPC tiêu thụ.

### Câu 3
Công ty cần chuyển database MySQL 5 TB từ data center lên Amazon Aurora MySQL. Ứng dụng phải chạy liên tục, chỉ chấp nhận downtime vài phút lúc cutover. Đã có Direct Connect 1 Gbps. Giải pháp nào phù hợp nhất?

- A. Dùng `mysqldump` trong cửa sổ bảo trì cuối tuần rồi import vào Aurora.
- B. Copy dữ liệu bằng Snowball Edge, import vào S3 rồi load vào Aurora.
- C. Dùng AWS DMS với chế độ full load + CDC từ MySQL on-prem sang Aurora MySQL, cutover khi độ trễ replication gần bằng 0.
- D. Dùng AWS SCT chuyển schema rồi dùng DMS full load một lần.

### Câu 4
Một job phân tích Spark chạy mỗi đêm khoảng 4 giờ trên một EMR cluster chạy liên tục 24/7 (master và core node On-Demand). Dữ liệu đầu vào và đầu ra nằm trên S3. Công ty muốn giảm chi phí nhiều nhất mà không làm job kém tin cậy. **(Chọn HAI)**

- A. Mua Reserved Instances 3 năm cho toàn bộ cluster đang chạy liên tục.
- B. Chuyển sang transient cluster tự tạo khi job bắt đầu và tự terminate khi xong, dữ liệu đọc/ghi trên S3 qua EMRFS.
- C. Dùng instance fleets với Spot cho task node.
- D. Lưu dữ liệu trung gian lâu dài trên HDFS của core node để giảm request S3.
- E. Chạy master node bằng Spot Instance.

### Câu 5
Một IAM role dùng cho ứng dụng đang có policy `AdministratorAccess`. Đội bảo mật muốn thay bằng policy least-privilege dựa trên các API mà role thực sự đã gọi trong 60 ngày qua, với ít công sức nhất. Chọn giải pháp?

- A. Dùng IAM Access Analyzer policy generation dựa trên CloudTrail trail của account.
- B. Dùng IAM Access Advisor rồi viết policy thủ công cho từng service.
- C. Bật AWS Config và đọc lịch sử cấu hình của role.
- D. Dùng Trusted Advisor security checks.

### Câu 6
Công ty muốn xây trợ lý GenAI cho nhân viên trả lời câu hỏi dựa trên tài liệu nội bộ trong S3 và SharePoint. Tài liệu cập nhật hằng ngày, câu trả lời phải kèm nguồn trích dẫn, không được để lộ số CMND/số tài khoản trong câu trả lời. Đội muốn ít vận hành nhất. Chọn giải pháp?

- A. Fine-tune một foundation model trên Amazon Bedrock mỗi tuần bằng toàn bộ tài liệu, dùng Amazon Comprehend lọc PII.
- B. Amazon Bedrock Knowledge Bases với data source S3 và SharePoint, vector store OpenSearch Serverless, đồng bộ định kỳ, và Bedrock Guardrails với sensitive information filter.
- C. Triển khai model mã nguồn mở trên SageMaker endpoint, tự viết pipeline embedding và lưu vector trong DynamoDB.
- D. Xây chatbot Amazon Lex với intent thủ công cho từng tài liệu.

### Câu 7
Một ứng dụng dùng DynamoDB Global Tables ở `us-east-1` và `eu-west-1`. Một số trường được **mã hóa phía client** bằng AWS KMS trước khi ghi. Người dùng ở châu Âu đọc dữ liệu ở `eu-west-1` phải giải mã được mà không gọi API KMS sang `us-east-1`. Chọn giải pháp?

- A. Dùng AWS managed key `aws/dynamodb` ở mỗi region.
- B. Tạo hai customer managed key độc lập ở mỗi region và mã hóa dữ liệu hai lần.
- C. Dùng SSE-S3.
- D. Dùng KMS multi-Region key: primary ở `us-east-1`, replica ở `eu-west-1`.

### Câu 8
Ứng dụng web chạy EC2 Auto Scaling + Aurora MySQL ở `ap-southeast-1`. Yêu cầu DR sang `ap-northeast-1`: **RPO 15 phút, RTO 1 giờ**, chi phí càng thấp càng tốt. Chọn chiến lược?

- A. Snapshot Aurora và AMI hằng ngày, copy sang region DR, khôi phục khi có sự cố.
- B. Aurora Global Database với secondary cluster ở region DR, copy AMI sang region DR; khi sự cố dùng CloudFormation dựng ASG và chuyển Route 53 failover.
- C. Chạy active-active đầy đủ quy mô production ở cả hai region.
- D. Bật Aurora Multi-AZ và ASG trải 3 AZ trong region hiện tại.

### Câu 9
Công ty có 2.000 EC2 (Windows và Linux) thuộc môi trường dev và prod. Dev được vá vào tối thứ Ba, prod vào 2 giờ sáng Chủ nhật; ban kiểm toán cần báo cáo tuân thủ vá lỗi. Giải pháp ít vận hành nhất?

- A. AWS Systems Manager Patch Manager: patch baseline, patch group theo tag, hai maintenance window chạy `AWS-RunPatchBaseline`, theo dõi bằng Patch compliance.
- B. Tạo AMI mới mỗi tháng và thay toàn bộ instance.
- C. Cron job trên từng máy gọi `yum update`/Windows Update.
- D. Amazon Inspector tự động vá lỗi phát hiện được.

### Câu 10
Ứng dụng mobile cho phép người dùng upload video tới 2 GB qua REST API (API Gateway + Lambda) rồi lưu vào S3. Upload thường thất bại. Giải pháp tốt nhất?

- A. Tăng timeout của API Gateway lên tối đa và tăng RAM Lambda.
- B. Dùng API Gateway WebSocket API để upload theo luồng.
- C. API trả về S3 pre-signed URL (multipart upload), client upload thẳng lên S3.
- D. Đặt CloudFront trước API Gateway.

### Câu 11
Một viện nghiên cứu chia sẻ bộ dữ liệu 300 TB trên S3 cho hàng trăm tổ chức đối tác (mỗi đối tác có AWS account riêng). Viện muốn đối tác tự trả chi phí request và data transfer khi tải dữ liệu. Chọn?

- A. Phân phối qua CloudFront và tính phí đối tác.
- B. Bật S3 Requester Pays trên bucket.
- C. Copy dữ liệu sang bucket của từng đối tác.
- D. Tạo pre-signed URL cho từng đối tác.

### Câu 12
Một nhà cung cấp SaaS giám sát cần quyền read-only vào 50 account của công ty. Đội bảo mật lo ngại vấn đề **confused deputy**. Giải pháp nào đúng và dễ triển khai hàng loạt nhất?

- A. Dùng CloudFormation StackSets tạo IAM role ở mọi account, trust policy cho phép account của nhà cung cấp với điều kiện `sts:ExternalId` bằng giá trị nhà cung cấp cấp cho công ty.
- B. Tạo IAM user có access key read-only ở mỗi account và gửi cho nhà cung cấp.
- C. Tạo role tin tưởng account nhà cung cấp, không cần điều kiện vì đã giới hạn read-only.
- D. Thêm điều kiện `aws:SourceIp` theo IP của nhà cung cấp vào trust policy.

### Câu 13
Công ty chuẩn bị chuyển 400 VM từ VMware lên EC2 theo hướng rehost. Trước tiên cần thu thập cấu hình, hiệu năng mà **không cài agent** trên VM, sau đó migrate với downtime tối thiểu. **(Chọn HAI)**

- A. Triển khai AWS Application Discovery Service Agentless Collector trên VMware vCenter.
- B. Chỉ dùng AWS Migration Evaluator để migrate VM.
- C. Dùng AWS Application Migration Service (MGN) để replicate liên tục và cutover.
- D. Dùng AWS DataSync copy file disk VM lên S3.
- E. Dùng Snowball Edge cho mỗi đợt migrate.

### Câu 14
Bảng DynamoDB phục vụ trang sản phẩm; vài sản phẩm "hot" bị đọc hàng trăm nghìn lần mỗi giây gây throttling. Yêu cầu độ trễ micro giây và **không sửa nhiều code**. Chọn?

- A. Tăng RCU lên gấp đôi.
- B. Đặt ElastiCache Redis trước DynamoDB và viết logic cache-aside.
- C. Tạo GSI trên khóa sản phẩm.
- D. Dùng DynamoDB Accelerator (DAX).

### Câu 15
Công ty có 60 account, mỗi account ghi log ứng dụng vào CloudWatch Logs. Đội SIEM cần toàn bộ log đổ về một bucket S3 trung tâm ở account Log Archive **gần real-time**. Chọn giải pháp?

- A. Chạy `CreateExportTask` hằng giờ ở mỗi account.
- B. Tạo subscription filter ở mỗi account gửi tới một CloudWatch Logs destination ở account trung tâm, đằng sau là Kinesis Data Firehose ghi vào S3.
- C. Bật CloudWatch cross-account observability.
- D. Dùng AWS Config aggregator.

### Câu 16
Bucket S3 chứa dữ liệu thanh toán chỉ được truy cập qua VPC endpoint `vpce-0abc` của VPC xử lý thanh toán; mọi truy cập khác (kể cả từ console) phải bị chặn. Chọn?

- A. Security Group của endpoint chỉ cho phép subnet thanh toán.
- B. Bucket policy Deny khi `aws:SourceIp` không thuộc CIDR của VPC.
- C. Bucket policy Deny mọi `s3:*` khi `aws:SourceVpce` khác `vpce-0abc`.
- D. NACL của subnet thanh toán.

### Câu 17
Công ty có 40 VPC ở nhiều account và data center on-prem kết nối qua Direct Connect. Yêu cầu: server on-prem phân giải được record trong private hosted zone `aws.corp`, còn EC2 trong mọi VPC phân giải được `corp.local` của DNS on-prem. Quản lý tập trung, ít vận hành. Chọn?

- A. Tạo Route 53 Resolver inbound và outbound endpoint trong VPC networking dùng chung; DNS on-prem forward `aws.corp` tới inbound endpoint; tạo forwarding rule `corp.local` qua outbound endpoint, chia sẻ rule qua RAM và associate với các VPC; associate private hosted zone với các VPC.
- B. Chạy DNS server BIND trên EC2 trong mỗi VPC.
- C. Tạo outbound endpoint trong cả 40 VPC.
- D. Chuyển toàn bộ record on-prem lên public hosted zone.

### Câu 18
Công ty dự kiến chuyển dần workload từ EC2 sang ECS Fargate và Lambda trong năm tới, có thể dời một phần sang region khác. Mức chi tiêu compute ổn định khoảng $40/giờ. Muốn giảm giá bằng cam kết 1 năm. Chọn?

- A. Standard Reserved Instances 1 năm.
- B. EC2 Instance Savings Plan.
- C. Compute Savings Plan.
- D. Spot Instances cho toàn bộ workload.

### Câu 19
Đội SRE muốn kiểm chứng ứng dụng ECS trên 3 AZ vẫn phục vụ được khi một AZ mất kết nối mạng, và thí nghiệm phải tự dừng nếu tỷ lệ lỗi 5xx vượt 2%. Chọn?

- A. Tắt thủ công subnet của một AZ trong giờ thấp điểm.
- B. AWS Fault Injection Service với action gây gián đoạn mạng ở một AZ và stop condition là CloudWatch Alarm tỷ lệ 5xx.
- C. AWS Resilience Hub chạy assessment.
- D. Amazon Inspector network reachability.

### Câu 20
Đội phát triển muốn deploy phiên bản Lambda mới: 10% traffic trong 10 phút đầu, sau đó 100%; tự rollback nếu tỷ lệ lỗi tăng. Chọn?

- A. AWS CodeDeploy với deployment config `Canary10Percent10Minutes` trên Lambda alias, gắn CloudWatch Alarm để rollback.
- B. Route 53 weighted record 10/90.
- C. Tạo API Gateway stage mới và chuyển dần.
- D. Cập nhật `$LATEST` và theo dõi thủ công.

### Câu 21
Hệ thống thương mại điện tử phát sự kiện "đơn hàng mới" cần đi tới dịch vụ thanh toán, kho và email; mỗi dịch vụ xử lý độc lập, có retry, không mất sự kiện khi dịch vụ tạm ngừng. Riêng dịch vụ email chỉ nhận đơn có `tier = premium`. Chọn?

- A. Một SQS queue dùng chung, ba consumer cùng đọc.
- B. Lambda nhận sự kiện rồi gọi đồng bộ lần lượt ba dịch vụ.
- C. Kinesis Data Streams với một shard.
- D. SNS topic fan-out tới ba SQS queue; subscription của queue email có filter policy `tier = premium`.

### Câu 22
Ban kiểm toán yêu cầu ghi lại **ai đã đọc từng object** trong bucket chứa hồ sơ y tế. Chọn?

- A. CloudTrail management events.
- B. CloudTrail data events cho S3 (`GetObject`) trên bucket đó.
- C. VPC Flow Logs.
- D. S3 Storage Lens.

### Câu 23
File server Windows on-prem phục vụ người dùng qua SMB, xác thực bằng Active Directory. Công ty muốn dữ liệu lưu trên S3 (sau đó chuyển dần sang Glacier bằng lifecycle), người dùng vẫn truy cập file share như cũ với dữ liệu hay dùng được cache cục bộ. Chọn?

- A. Amazon S3 File Gateway với SMB tích hợp AD.
- B. Volume Gateway – cached volumes.
- C. Tape Gateway.
- D. AWS DataSync chạy mỗi giờ.

### Câu 24
Công ty nghi ngờ nhiều EC2 bị cấp thừa tài nguyên, đặc biệt về **bộ nhớ**, và muốn nhận khuyến nghị đổi instance type dựa trên dữ liệu sử dụng thực tế. Chọn?

- A. Cost Explorer rightsizing theo CPU.
- B. Trusted Advisor low utilization check.
- C. Bật AWS Compute Optimizer và cài CloudWatch Agent để gửi metric bộ nhớ.
- D. AWS Budgets.

### Câu 25
Clickstream từ website cần được 10 ứng dụng khác nhau tiêu thụ real-time với độ trễ thấp; sự kiện của mỗi user phải theo đúng thứ tự; khi một consumer lỗi, phải đọc lại được dữ liệu của 7 ngày trước. Chọn?

- A. Amazon Data Firehose ghi vào S3.
- B. Kinesis Data Streams với partition key là `userId`, retention 7 ngày, consumer dùng enhanced fan-out.
- C. SQS FIFO với Message Group ID là `userId`.
- D. SNS FIFO tới 10 queue.

### Câu 26
Công ty dùng AWS Organizations và muốn mỗi account mới tự động có VPC chuẩn, bộ guardrail phòng ngừa/phát hiện, CloudTrail và Config tập trung, và quyền truy cập SSO cho đúng nhóm. Ít công sức nhất?

- A. Viết script Lambda gọi `CreateAccount` rồi chạy CloudFormation.
- B. Dùng Service Catalog với template VPC.
- C. Tự cấu hình Organizations, Config và CloudTrail organization trail.
- D. Thiết lập AWS Control Tower landing zone và tạo account bằng Account Factory (hoặc AFT).

### Câu 27
Ứng dụng chạy trên ECS Fargate kết nối Amazon RDS PostgreSQL. Chính sách yêu cầu đổi mật khẩu database mỗi 30 ngày, ứng dụng không được lưu mật khẩu trong code hay image. Ít vận hành nhất?

- A. Lưu mật khẩu trong AWS Secrets Manager với managed rotation cho RDS, task definition tham chiếu secret trong phần `secrets`.
- B. Lưu trong SSM Parameter Store SecureString và tự viết Lambda đổi mật khẩu theo lịch EventBridge.
- C. Lưu trong biến môi trường của task definition và đổi thủ công.
- D. Dùng IAM database authentication với token 30 ngày.

### Câu 28
Ứng dụng tài chính dùng PostgreSQL cần: người dùng ở 3 châu lục đọc với độ trễ thấp từ region gần nhất, DR với RPO khoảng 1 giây và RTO dưới 1 phút khi region chính sập. Chọn?

- A. RDS PostgreSQL Multi-AZ với read replica cùng region.
- B. DynamoDB Global Tables.
- C. Aurora PostgreSQL Global Database với secondary cluster ở 2 region còn lại.
- D. Snapshot RDS copy sang các region mỗi giờ.

### Câu 29
Quy trình xử lý hồ sơ bảo hiểm: trích xuất dữ liệu từ ảnh scan, dùng LLM tóm tắt, kiểm tra quy tắc nghiệp vụ; nếu số tiền > $10.000 thì chờ chuyên viên phê duyệt (có thể mất tới 7 ngày). Cần audit từng bước. Chọn?

- A. Bedrock Agent tự quyết định các bước.
- B. AWS Step Functions Standard workflow điều phối Textract, Bedrock, Lambda và bước chờ phê duyệt bằng `.waitForTaskToken`.
- C. Step Functions Express workflow với Wait state 7 ngày.
- D. Chuỗi Lambda gọi nhau qua SQS.

### Câu 30
Bucket S3 lưu 1 PB log: truy cập nhiều trong 30 ngày đầu, ít truy cập từ ngày 30–90, hầu như không truy cập sau 1 năm nhưng phải giữ 7 năm; sau năm đầu, chấp nhận chờ tới 12 giờ khi cần lấy lại. Chọn lifecycle tối ưu chi phí?

- A. Standard → Standard-IA sau 30 ngày → Glacier Flexible Retrieval sau 90 ngày → Glacier Deep Archive sau 365 ngày → xóa sau 7 năm.
- B. Giữ ở Standard và bật Intelligent-Tiering sau 7 năm.
- C. Standard → One Zone-IA sau 1 ngày → xóa sau 7 năm.
- D. Glacier Deep Archive ngay từ ngày đầu.

### Câu 31
Đội bảo mật muốn **ngăn chặn** việc tạo EBS volume không mã hóa ở mọi account và region trong Organization. Chọn biện pháp phòng ngừa?

- A. AWS Config rule `encrypted-volumes` với thông báo SNS.
- B. SCP Deny `ec2:CreateVolume` và `ec2:RunInstances` khi điều kiện `ec2:Encrypted` là `false`, gắn ở Root.
- C. Trusted Advisor security check.
- D. Amazon Macie.

### Câu 32
EC2 trong private subnet không có đường ra Internet (không NAT). Admin cần shell vào instance, không dùng bastion, không mở port 22, mọi lệnh phải được ghi lại. Chọn? 

- A. EC2 Instance Connect qua Internet.
- B. Bastion host trong public subnet với log CloudTrail.
- C. SSM Session Manager với interface VPC endpoint cho `ssm`, `ssmmessages`, `ec2messages`, IAM instance profile phù hợp, ghi log phiên vào S3/CloudWatch Logs.
- D. Site-to-Site VPN cho từng admin.

### Câu 33
Game multiplayer dùng UDP, server chạy ở 3 region. Đối tác ISP chỉ whitelist được vài IP cố định; khi một region lỗi, người chơi phải được chuyển sang region khác trong dưới 1 phút, không phụ thuộc DNS cache. Chọn?

- A. AWS Global Accelerator với endpoint group ở 3 region.
- B. Route 53 latency-based routing với TTL 60 giây.
- C. CloudFront với origin là NLB.
- D. NLB với Elastic IP ở mỗi region.

### Câu 34
Sau một vụ ransomware ở công ty khác, ban giám đốc yêu cầu: bản backup của mọi account phải được sao chép sang một account cô lập, **không ai (kể cả root của account nguồn hay account backup)** xóa hay rút ngắn thời gian lưu được trong 1 năm. Chọn?

- A. Bật S3 Versioning cho bucket backup.
- B. SCP Deny `backup:DeleteRecoveryPoint`.
- C. Snapshot EBS thủ công và copy sang account khác.
- D. AWS Backup cross-account copy sang backup vault ở account cô lập, bật Backup Vault Lock chế độ compliance với retention tối thiểu 1 năm.

### Câu 35
Hóa đơn cho thấy chi phí **NAT Gateway data processing** rất cao. Phân tích cho thấy phần lớn traffic là EC2 trong private subnet đọc/ghi S3 và DynamoDB cùng region. Cách giảm chi phí hiệu quả nhất?

- A. Thay NAT Gateway bằng NAT Instance lớn hơn.
- B. Tạo gateway VPC endpoint cho S3 và DynamoDB, cập nhật route table của private subnet.
- C. Chuyển EC2 sang public subnet.
- D. Bật S3 Transfer Acceleration.

### Câu 36
Công ty muốn xây **data perimeter**: chỉ danh tính thuộc Organization mới được truy cập S3 bucket và KMS key của Organization, kể cả khi một team vô tình viết bucket policy cho phép `Principal: *`. Giải pháp tập trung nhất?

- A. Bật S3 Block Public Access ở từng bucket.
- B. Dùng IAM Access Analyzer để phát hiện và sửa thủ công.
- C. Resource Control Policy (RCP) ở Root Deny truy cập S3/KMS khi `aws:PrincipalOrgID` khác ID của Organization (trừ AWS service principal).
- D. SCP Deny `s3:PutBucketPolicy`.

### Câu 37
Một ứng dụng gồm 15 service trên cùng ECS cluster cần gọi nhau bằng tên ngắn, có retry, timeout và metric độ trễ/lỗi theo từng service, không muốn tự vận hành service mesh hay ALB nội bộ cho từng service. Chọn?

- A. Amazon ECS Service Connect.
- B. AWS App Mesh với Envoy sidecar.
- C. Một internal ALB cho mỗi service.
- D. Route 53 private hosted zone record thủ công.

### Câu 38
Công ty dùng nhiều stack CloudFormation trên 80 account. Thỉnh thoảng có người sửa Security Group bằng console để mở SSH ra `0.0.0.0/0`. Cần tự động phát hiện và **khắc phục** trên toàn bộ account. Chọn?

- A. Chạy CloudFormation drift detection hằng ngày và gửi email.
- B. AWS Config managed rule `restricted-ssh` triển khai qua conformance pack cho Organization, với auto remediation bằng SSM Automation gỡ rule vi phạm.
- C. Amazon GuardDuty.
- D. Amazon Inspector network reachability.

### Câu 39
Công ty cần chuyển 2 PB dữ liệu lưu trữ từ on-prem lên S3 Glacier Deep Archive trong 2 tháng. Đường truyền Internet 500 Mbps đang dùng chung cho văn phòng. Chọn?

- A. AWS DataSync qua Internet với giới hạn băng thông.
- B. S3 Transfer Acceleration.
- C. Nhiều thiết bị AWS Snowball Edge Storage Optimized, import vào S3 rồi dùng lifecycle rule chuyển sang Glacier Deep Archive.
- D. Lắp Direct Connect mới 10 Gbps.

### Câu 40
Đội nền tảng quản lý 120 account bằng CloudFormation (pipeline và StackSets). Quy định mới: mọi RDS DB instance phải bật Multi-AZ và mã hóa storage; stack vi phạm phải **bị từ chối trước khi tài nguyên được tạo**, áp dụng cho mọi account. Giải pháp nào ít vận hành nhất?

- A. AWS Config managed rule kèm auto-remediation bằng SSM Automation để bật Multi-AZ và mã hóa sau khi tạo.
- B. CloudFormation Hooks dùng Guard rule kiểm tra `AWS::RDS::DBInstance`, chế độ FAIL, kích hoạt ở mọi account bằng StackSets.
- C. Security Hub CSPM với tiêu chuẩn AWS Foundational Security Best Practices, gửi finding cho đội ứng dụng.
- D. Bắt buộc review template thủ công trước mỗi lần merge.

### Câu 41
Công ty có 40 account sandbox cho developer. Khi chi phí tháng của một account vượt ngân sách, phải tự động chặn việc tạo instance mới trong account đó, đồng thời thông báo cho chủ account. Ít vận hành nhất?

- A. AWS Budgets với Budget Action áp SCP hạn chế lên account (hoặc OU) và thông báo SNS.
- B. Lambda chạy mỗi giờ đọc Cost Explorer rồi xóa instance.
- C. CloudWatch billing alarm gửi email.
- D. Trusted Advisor cost optimization.

### Câu 42
Một ALB public phục vụ website qua CloudFront. Người dùng có thể gọi thẳng DNS của ALB và bỏ qua WAF gắn trên CloudFront. ALB phải tiếp tục là public. Cách ngăn truy cập trực tiếp hiệu quả nhất? **(Chọn HAI)**

- A. CloudFront thêm custom header bí mật vào origin request; listener rule của ALB chỉ forward request có header đúng, các request khác trả 403.
- B. NACL của subnet ALB chỉ cho phép danh sách IP CloudFront nhập tay.
- C. Security Group của ALB chỉ cho phép inbound từ AWS-managed prefix list `com.amazonaws.global.cloudfront.origin-facing`.
- D. Bật Shield Advanced trên ALB.
- E. Đặt Global Accelerator trước ALB.

### Câu 43
Công ty chuyển Oracle on-prem (nhiều stored procedure, package PL/SQL) sang Aurora PostgreSQL, database nguồn phải chạy tới lúc cutover. Chọn?

- A. AWS DMS full load, không cần chuyển schema.
- B. Oracle Data Pump export rồi import vào Aurora.
- C. AWS Snowball Edge.
- D. Chuyển schema và code bằng AWS SCT (hoặc DMS Schema Conversion), sau đó AWS DMS full load + CDC.

### Câu 44
Đội bảo mật muốn một dashboard duy nhất hiển thị finding từ GuardDuty, Inspector, Macie và kết quả kiểm tra CIS AWS Foundations Benchmark của toàn bộ 150 account. Chọn?

- A. CloudWatch dashboard cross-account.
- B. Amazon Detective.
- C. AWS Security Hub với delegated administrator account, bật AWS Config và standard CIS ở các account.
- D. AWS Trusted Advisor organizational view.

### Câu 45
Nhà máy có 50.000 cảm biến gửi số đo mỗi giây. Cần truy vấn xu hướng của giờ gần nhất rất nhanh, dữ liệu cũ hơn lưu rẻ hơn nhưng vẫn truy vấn SQL được, serverless. Chọn database?

- A. Amazon RDS PostgreSQL.
- B. Amazon Timestream.
- C. Amazon DocumentDB.
- D. Amazon Redshift provisioned.

### Câu 46
Nhân viên đăng nhập bằng Microsoft Entra ID. Công ty có 80 AWS account và muốn: đồng bộ user/group tự động, SSO vào mọi account, phân quyền theo thuộc tính `department` của user mà không phải tạo permission set riêng cho từng phòng ban. Chọn?

- A. IAM Identity Center với Entra ID làm external IdP (SAML 2.0 + SCIM), bật attributes for access control và dùng `aws:PrincipalTag/department` trong permission set.
- B. Tạo SAML provider trong IAM ở từng account.
- C. Cognito User Pool liên kết Entra ID.
- D. AD Connector tới Entra ID.

### Câu 47
Một dịch vụ chạy trên ECS Fargate có tải nền ổn định 10 task và có đỉnh tải khó đoán lên tới 60 task. Ứng dụng stateless, chịu được việc task bị dừng. Muốn giảm chi phí mà vẫn giữ năng lực nền ổn định. Chọn?

- A. Chuyển toàn bộ sang EC2 Reserved Instances.
- B. Chỉ dùng FARGATE_SPOT cho mọi task.
- C. Mua Compute Savings Plan cho 60 task.
- D. Capacity provider strategy: `FARGATE` với `base = 10`, phần tăng thêm phân bổ chủ yếu cho `FARGATE_SPOT`.

### Câu 48
Công ty chạy SQL Server và SAP trên server vật lý ở data center. Cần giải pháp DR lên AWS: RPO tính bằng giây, RTO tính bằng phút, chi phí ở trạng thái chờ thấp, có thể failback về data center sau sự cố. Chọn?

- A. AWS Elastic Disaster Recovery.
- B. AWS Application Migration Service.
- C. AWS Backup với lịch backup mỗi giờ.
- D. Snowball Edge gửi dữ liệu mỗi tuần.

### Câu 49
Data lake trên S3 phục vụ nhiều phòng ban ở nhiều account. Phòng Marketing không được thấy cột `email` và chỉ thấy dòng thuộc khu vực của mình; phòng Finance ở account khác cần truy vấn cùng bảng **mà không copy dữ liệu**. Truy vấn bằng Athena. Chọn?

- A. Bucket policy theo prefix cho từng phòng ban.
- B. Tạo view Athena riêng cho mỗi phòng ban và copy dữ liệu sang bucket của họ.
- C. AWS Lake Formation: data filter cấp cột/hàng, chia sẻ cross-account (qua RAM) cho account Finance.
- D. IAM policy trên Glue Data Catalog.

### Câu 50
Pipeline CI/CD nằm ở account Tooling, cần deploy CloudFormation vào account Prod. Artifact lưu trong S3 ở Tooling, mã hóa bằng KMS. Cấu hình nào đúng?

- A. Dùng AWS managed key `aws/s3` và tạo IAM user ở Prod.
- B. Tạo role ở Prod cho phép CodePipeline của Tooling assume; dùng customer managed KMS key với key policy cho phép role Prod giải mã; bucket policy artifact cho phép role Prod đọc.
- C. Copy artifact sang Prod bằng S3 Replication rồi deploy thủ công.
- D. Đặt pipeline trực tiếp trong Prod và cấp quyền admin cho developer.

### Câu 51
Yêu cầu tuân thủ: private key TLS của website **không bao giờ rời thiết bị phần cứng** do công ty kiểm soát độc quyền, và cần giảm tải xử lý TLS cho web server NGINX trên EC2. Chọn?

- A. ACM certificate gắn trên ALB.
- B. AWS KMS asymmetric key.
- C. NLB TLS listener với ACM.
- D. AWS CloudHSM với SSL/TLS offload cho NGINX.

### Câu 52
Công ty chạy 40 microservice trên Amazon EKS và Amazon ECS. Đội SRE muốn định nghĩa SLO cho từng service (99,9% request thành công và p99 latency dưới 500 ms trong 30 ngày), cảnh báo khi error budget bị tiêu hao nhanh và xem service map các phụ thuộc. Yêu cầu ít công instrument nhất. Chọn?

- A. Bật Amazon CloudWatch Application Signals (auto-instrumentation qua CloudWatch agent/AWS Distro for OpenTelemetry), tạo SLO cho từng service và alarm theo burn rate.
- B. Tạo CloudWatch Synthetics canary gọi từng API mỗi phút và đặt alarm theo tỷ lệ thành công của canary.
- C. Thêm code đẩy custom metric latency từ mỗi service, viết Lambda chạy hằng giờ để tính error budget.
- D. Bật CloudWatch RUM trên frontend web.

### Câu 53
Công ty bán API cho khách hàng theo gói Basic (10 request/giây, 10.000 request/ngày) và Premium (100 request/giây, không giới hạn quota). API dùng API Gateway REST. Chọn?

- A. Lambda authorizer đếm request trong DynamoDB.
- B. Usage plans với API keys cho từng khách hàng, cấu hình throttle và quota theo gói.
- C. WAF rate-based rule theo IP.
- D. Hai API riêng cho hai gói.

### Câu 54
Team phân tích chạy Athena trên log JSON thô lưu S3 (nhiều TB, hàng triệu file nhỏ), chi phí quét rất cao. Cách giảm chi phí hiệu quả nhất?

- A. Chuyển sang Redshift provisioned.
- B. Nén file JSON bằng ZIP.
- C. Dùng AWS Glue ETL chuyển sang Parquet, gộp thành file lớn, partition theo ngày, và lọc theo partition trong truy vấn.
- D. Bật S3 Intelligent-Tiering.

### Câu 55
Đội quản trị muốn đảm bảo mọi ứng dụng trong Organization chỉ gọi được các foundation model đã được phê duyệt trên Amazon Bedrock và **luôn** áp guardrail đã duyệt. Cách thực thi tập trung nhất?

- A. SCP/IAM policy chỉ cho phép `bedrock:InvokeModel` trên ARN model được duyệt và Deny khi điều kiện `bedrock:GuardrailIdentifier` không khớp guardrail đã duyệt.
- B. Gửi hướng dẫn cho các team phát triển.
- C. Bật model invocation logging và review hằng tuần.
- D. Đặt WAF trước Bedrock endpoint.

### Câu 56
Công ty dùng Direct Connect 10 Gbps làm kết nối chính tới VPC. Cần đường dự phòng chi phí thấp, tự chuyển khi DX lỗi. Chọn?

- A. Direct Connect thứ hai ở cùng location.
- B. VPC Peering.
- C. AWS Site-to-Site VPN qua Internet tới cùng VGW/TGW, dùng BGP để route tự chuyển khi DX lỗi.
- D. AWS Client VPN.

### Câu 57
Đội dữ liệu muốn chạy Apache Kafka trên AWS, giữ nguyên Kafka API, nhưng không muốn lập kế hoạch capacity broker hay quản lý scale. Chọn?

- A. Kinesis Data Streams on-demand.
- B. Kafka tự cài trên EC2 Auto Scaling.
- C. Amazon MQ.
- D. Amazon MSK Serverless.

### Câu 58
Đội tuân thủ cần tự động quét toàn bộ S3 bucket của 100 account để tìm dữ liệu nhạy cảm (số thẻ, CMND) và gửi cảnh báo về account bảo mật. Chọn?

- A. GuardDuty S3 Protection.
- B. Amazon Macie với delegated administrator, automated sensitive data discovery, finding gửi qua EventBridge.
- C. Amazon Inspector.
- D. AWS Config rule `s3-bucket-public-read-prohibited`.

### Câu 59
Organization có 80 account. Yêu cầu: log ứng dụng trong CloudWatch Logs của mọi account phải được gom **gần thời gian thực** về account Log Archive, lưu **7 năm** với chi phí thấp, và truy vấn được bằng SQL khi điều tra sự cố. Chọn?

- A. Tạo subscription filter (hoặc account-level subscription policy) ở mỗi account gửi tới CloudWatch Logs destination trong account Log Archive → Amazon Data Firehose → S3, lifecycle chuyển sang lớp Glacier sau 90 ngày; truy vấn bằng Athena.
- B. Giữ log tại từng account với retention 7 năm, dùng CloudWatch cross-account observability để xem tập trung.
- C. Lambda chạy hằng ngày gọi `CreateExportTask` ở mọi account để xuất log sang S3.
- D. Bật CloudTrail organization trail ghi vào account Log Archive.

### Câu 60
GuardDuty báo một IAM role có hành vi bất thường. Đội bảo mật cần điều tra: role này đã gọi API gì, từ IP nào, liên quan tới instance nào trong 2 tuần qua, dưới dạng trực quan. Chọn?

- A. Amazon Inspector.
- B. AWS Config timeline.
- C. Amazon Detective.
- D. Trusted Advisor.

### Câu 61
Website tĩnh trên S3 ở `us-east-1` phục vụ qua CloudFront. Yêu cầu website vẫn hoạt động nếu S3 ở `us-east-1` gặp sự cố. Chọn?

- A. Tăng TTL của CloudFront lên 1 năm.
- B. S3 Cross-Region Replication sang bucket ở region khác; cấu hình CloudFront origin group với bucket thứ hai làm secondary origin.
- C. Route 53 latency routing tới hai S3 website endpoint.
- D. Bật S3 Versioning.

### Câu 62
Amazon Inspector phát hiện một CVE nghiêm trọng ảnh hưởng 4.000 EC2 instance chạy sau nhiều Auto Scaling group. Công ty muốn **tự động vá** khi có finding, nhưng mỗi lúc chỉ được vá **tối đa 10%** số instance và phải **dừng ngay** nếu quá **3%** instance vá lỗi; kết quả gửi cho đội vận hành. Chọn?

- A. Lambda nhận finding và SSH song song vào toàn bộ instance để chạy lệnh cập nhật.
- B. Cập nhật launch template sang AMI mới và terminate toàn bộ instance cùng lúc.
- C. Patch Manager với maintenance window chạy trên tất cả instance cùng lúc, bỏ qua lỗi để hoàn tất nhanh.
- D. EventBridge rule nhận finding Inspector, kích hoạt SSM Automation runbook chạy `AWS-RunPatchBaseline` qua Run Command với **MaxConcurrency 10%** và **MaxErrors 3%**, thông báo qua SNS.

### Câu 63
Công ty chứng khoán phải lưu bản ghi giao dịch dạng WORM trong 7 năm; không ai, kể cả root user, được xóa hay rút ngắn thời gian lưu. Chọn?

- A. S3 Object Lock chế độ compliance với retention 7 năm (bật versioning).
- B. S3 Object Lock chế độ governance.
- C. Bucket policy Deny `s3:DeleteObject`.
- D. MFA Delete.

### Câu 64
500 người dùng Windows cần file share SMB có ACL NTFS, xác thực AD, sẵn sàng cao giữa 2 AZ; dữ liệu chủ yếu là tài liệu văn phòng, ưu tiên chi phí. Chọn?

- A. Amazon EFS One Zone.
- B. Amazon FSx for Lustre.
- C. Amazon FSx for Windows File Server Multi-AZ với storage HDD.
- D. EC2 Windows file server tự quản lý trên EBS gp3.

### Câu 65
Trước khi Auto Scaling terminate một instance, ứng dụng phải upload log cuối cùng lên S3 và tự deregister khỏi hệ thống bên ngoài. Chọn?

- A. Viết script trong user data.
- B. ASG lifecycle hook (Terminating:Wait) + EventBridge rule kích hoạt SSM Automation/Run Command chạy script, rồi `CompleteLifecycleAction`.
- C. Đặt DeletionPolicy Retain cho instance.
- D. Suspend process `Terminate`.

### Câu 66
Lambda function trong VPC cần gọi API của đối tác; đối tác chỉ cho phép một địa chỉ IP nguồn cố định. Chọn?

- A. Đặt Lambda trong private subnet, route `0.0.0.0/0` qua NAT Gateway có Elastic IP; đối tác whitelist EIP đó.
- B. Đặt Lambda trong public subnet và gán Elastic IP cho Lambda.
- C. Dùng VPC endpoint tới đối tác.
- D. Dùng Global Accelerator trước Lambda.

### Câu 67
Đội kiến trúc muốn đánh giá định kỳ (và trong pipeline CI/CD trước khi deploy) xem ứng dụng có đáp ứng RTO 30 phút / RPO 5 phút cho sự cố AZ và region không, kèm khuyến nghị cải thiện và đề xuất alarm, SOP. Chọn?

- A. AWS Trusted Advisor.
- B. AWS Fault Injection Service.
- C. Amazon Inspector.
- D. AWS Resilience Hub với resiliency policy RTO/RPO.

### Câu 68
Ứng dụng web sau ALB bị tấn công SQL injection, bot cào dữ liệu và một số IP gửi hàng nghìn request/phút. Chọn giải pháp quản lý tập trung trên ALB?

- A. Security Group chặn IP.
- B. AWS WAF web ACL trên ALB với AWS Managed Rules (SQLi), Bot Control và rate-based rule.
- C. Shield Standard.
- D. Network Firewall.

### Câu 69
Ban tài chính muốn báo cáo chi phí theo từng team, và mọi tài nguyên phải gắn tag `Team` với giá trị thuộc danh sách chuẩn. Chọn kết hợp phù hợp?

- A. Chỉ dùng Tag Editor gắn tag hằng tháng.
- B. Cost Explorer lọc theo service.
- C. Tag Policy chuẩn hóa giá trị `Team` toàn Organization, SCP Deny tạo tài nguyên thiếu tag `Team`, và kích hoạt `Team` là Cost Allocation Tag.
- D. AWS Budgets cho từng team.

### Câu 70
Consumer của một custom event bus EventBridge bị lỗi trong 3 ngày khiến các sự kiện không được xử lý. Event bus đã bật archive. Sau khi sửa lỗi, cần xử lý lại các sự kiện trong 3 ngày đó. Chọn?

- A. Replay sự kiện từ EventBridge archive cho khoảng thời gian 3 ngày.
- B. Lấy sự kiện từ CloudTrail và gửi lại thủ công.
- C. Không thể, EventBridge không lưu sự kiện.
- D. Đọc lại từ SQS DLQ.

### Câu 71
Team đã xây agent bằng framework mã nguồn mở (Strands Agents). Agent cần chạy production serverless với phiên cô lập, bộ nhớ dài hạn giữa các cuộc hội thoại, biến các API nội bộ thành tool (MCP), xác thực OAuth để thay người dùng gọi hệ thống khác, và trace đầy đủ. Chọn?

- A. Chạy agent trên EC2 Auto Scaling và tự xây các thành phần.
- B. Amazon Lex V2.
- C. Amazon Bedrock AgentCore (Runtime, Memory, Gateway, Identity, Observability).
- D. SageMaker real-time endpoint.

### Câu 72
Pipeline CodePipeline build container image và triển khai lên Amazon EKS ở account Production. Yêu cầu bảo mật mới: (1) image có lỗ hổng mức CRITICAL **không được deploy**; (2) cluster **chỉ chạy image đã đi qua pipeline**, chứng minh được nguồn gốc. Chọn?

- A. Bật ECR basic scanning và để đội bảo mật xem kết quả hằng tuần.
- B. Trong CodeBuild, quét image bằng Amazon Inspector và cho build thất bại khi có CVE CRITICAL; ký image bằng AWS Signer (Notation); cluster dùng admission controller chỉ chấp nhận image có chữ ký hợp lệ.
- C. Chỉ dùng tag `latest` và bật tag immutability trên ECR.
- D. Bật GuardDuty EKS Runtime Monitoring để phát hiện container độc hại.

### Câu 73
Đội an ninh mạng yêu cầu EC2 trong 30 VPC chỉ được ra Internet tới các domain trong danh sách cho phép (vd `*.corp-partner.com`, repo phần mềm), có IPS, kiểm soát tập trung. Các VPC đã gắn Transit Gateway. Chọn?

- A. Security Group outbound theo IP của domain.
- B. NACL outbound.
- C. Route 53 Resolver DNS Firewall riêng lẻ trong từng VPC, không kiểm tra traffic.
- D. Inspection VPC chứa AWS Network Firewall với stateful domain list rule group, định tuyến egress của mọi VPC qua Transit Gateway tới inspection VPC rồi NAT Gateway.

### Câu 74
Data lake có hàng tỷ object với mẫu truy cập thay đổi liên tục, không đoán trước; công ty muốn tự động tối ưu chi phí lưu trữ và tránh phí truy xuất bất ngờ. Chọn?

- A. S3 Intelligent-Tiering (bật thêm Archive Access tier cho dữ liệu rất lâu không dùng).
- B. S3 Standard-IA cho toàn bộ.
- C. S3 One Zone-IA.
- D. S3 Glacier Instant Retrieval cho toàn bộ.

### Câu 75
Đội SRE cần một **monitoring account** xem được metric, log và trace (X-Ray) của 30 account workload trong cùng Organization, tạo dashboard và alarm tập trung, không copy dữ liệu thủ công. Chọn?

- A. CloudWatch Logs export sang S3 trung tâm rồi dùng Athena.
- B. CloudWatch cross-account observability: liên kết các source account với monitoring account.
- C. AWS Config aggregator.
- D. Security Hub.

---

✅ **Hết đề.** Ghi lại thời gian làm bài, rồi chấm điểm bằng [DAP-AN.md](DAP-AN.md).
