# 🧩 Luyện tập từng câu – Mock Exam #2 (tiếng Anh)

[⬅ Về README](README.md) · [Làm như thi thật](DE-THI.md) · [Bảng đáp án](DAP-AN.md)

> Mỗi câu có nút **▶ Xem đáp án & giải thích** ngay bên dưới. Tự chọn đáp án trước rồi mới bấm.
> Lưu ý: dùng file này để luyện thì đề không còn dùng được như **thi thử 180 phút** nữa. Nếu muốn giữ đề để thi thử theo lịch, hãy luyện từng câu sau khi đã làm full.

## Luyện theo domain

| Domain | Câu |
|---|---|
| **D1** Architecture design built for the cloud (19) | [2](#question-2) · [5](#question-5) · [8](#question-8) · [11](#question-11) · [15](#question-15) · [20](#question-20) · [23](#question-23) · [27](#question-27) · [31](#question-31) · [34](#question-34) · [38](#question-38) · [43](#question-43) · [49](#question-49) · [51](#question-51) · [56](#question-56) · [61](#question-61) · [66](#question-66) · [68](#question-68) · [75](#question-75) |
| **D2** Security, compliance & governance (19) | [1](#question-1) · [6](#question-6) · [9](#question-9) · [13](#question-13) · [16](#question-16) · [21](#question-21) · [24](#question-24) · [26](#question-26) · [32](#question-32) · [35](#question-35) · [39](#question-39) · [44](#question-44) · [48](#question-48) · [52](#question-52) · [57](#question-57) · [60](#question-60) · [64](#question-64) · [70](#question-70) · [73](#question-73) |
| **D3** Cost-optimized architecture (11) | [3](#question-3) · [10](#question-10) · [17](#question-17) · [22](#question-22) · [28](#question-28) · [33](#question-33) · [40](#question-40) · [45](#question-45) · [55](#question-55) · [63](#question-63) · [71](#question-71) |
| **D4** Resilience, migration & business continuity (11) | [4](#question-4) · [12](#question-12) · [18](#question-18) · [29](#question-29) · [36](#question-36) · [41](#question-41) · [46](#question-46) · [53](#question-53) · [59](#question-59) · [65](#question-65) · [69](#question-69) |
| **D5** Operational excellence & automation (15) | [7](#question-7) · [14](#question-14) · [19](#question-19) · [25](#question-25) · [30](#question-30) · [37](#question-37) · [42](#question-42) · [47](#question-47) · [50](#question-50) · [54](#question-54) · [58](#question-58) · [62](#question-62) · [67](#question-67) · [72](#question-72) · [74](#question-74) |

---

### Question 1

A company lets developers in 40 workload accounts create IAM roles for their Lambda functions. The security team must ensure that any role a developer creates can never have more permissions than a defined set of services, and that developers cannot remove this limit from the roles they create. The solution must not block developers from creating roles. Which solution meets these requirements?

- A. Attach an SCP to the workload OUs that denies iam:CreateRole for all principals except the security team.
- B. Create an AWS Config rule that detects roles with AdministratorAccess and deletes them automatically.
- C. Create a permissions boundary policy. Allow developers to call iam:CreateRole and iam:PutRolePermissionsBoundary only when the iam:PermissionsBoundary condition key equals that policy ARN, and deny iam:DeleteRolePermissionsBoundary.
- D. Use IAM Access Analyzer to validate every new role policy and send findings to the security team.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**Permissions boundary** giới hạn quyền tối đa của role do developer tạo; điều kiện **`iam:PermissionsBoundary`** buộc mọi role mới phải gắn boundary, và chặn xóa boundary để không leo thang quyền. A chặn luôn việc tạo role; D chỉ kiểm tra, không ngăn; B phát hiện sau và chỉ bắt một trường hợp.

📚 **Ôn lại:** [01-identity-federation](../knowledge/01-identity-federation/README.md)

</details>

---

### Question 2

An e-commerce platform publishes order events from 25 microservice accounts. A central analytics account must receive all OrderPlaced and OrderCancelled events in near real time, and new accounts must be able to send events without changes in the analytics account. The company uses AWS Organizations. Which solution requires the LEAST operational overhead?

- A. Create a custom event bus in the analytics account with a resource-based policy that allows events:PutEvents when aws:PrincipalOrgID equals the organization ID. In each source account, create an EventBridge rule that targets the central event bus.
- B. Configure each microservice to write events to a Kinesis data stream in the analytics account by using cross-account IAM roles that are created for each source account.
- C. Use CloudTrail organization trails to capture the API calls that create orders and process the logs in the analytics account.
- D. Create an SNS topic in each source account and subscribe an SQS queue in the analytics account to every topic.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

EventBridge hỗ trợ gửi sự kiện **cross-account** tới event bus trung tâm; resource policy với **`aws:PrincipalOrgID`** cho phép mọi account trong org (kể cả account mới) mà không sửa từng lần. D phải thêm subscription cho mỗi topic mới; B phải tạo role cho từng account; C CloudTrail không chứa sự kiện nghiệp vụ và có độ trễ.

📚 **Ôn lại:** [07-service-communication](../knowledge/07-service-communication/README.md)

</details>

---

### Question 3

A company runs Amazon Aurora PostgreSQL, Amazon DynamoDB, Amazon ElastiCache (Valkey), and Amazon DocumentDB across three Regions. Over the next 12 months, the company plans to move several Aurora provisioned clusters to Aurora Serverless v2 and may relocate workloads between Regions. Usage is steady overall. The company wants to reduce database costs with a commitment that stays valid through these changes. Which purchasing option should a solutions architect recommend?

- A. Purchase a 3-year Compute Savings Plan that covers the database instances.
- B. Purchase a 1-year Database Savings Plan sized to the steady baseline of hourly database spend.
- C. Purchase DynamoDB reserved capacity and keep the other databases on demand.
- D. Purchase 3-year Amazon RDS Reserved Instances for each current Aurora instance class in each Region.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D3 – Cost-optimized architecture

**Database Savings Plans** cam kết $/giờ trong 1 năm, áp cho nhiều dịch vụ DB (Aurora, RDS, DynamoDB, ElastiCache, DocumentDB…), cả **serverless** lẫn provisioned, bất kể engine/region. D RI bị khóa vào instance class/region, không áp cho Serverless v2; A Compute SP không áp cho database managed; C chỉ giảm phần DynamoDB provisioned.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 4

A payment application runs in us-east-1 with an Aurora MySQL database. The business requires an RTO of 15 minutes and an RPO of 1 second if the Region becomes unavailable. Leadership wants to keep standby costs well below the cost of running full production capacity in two Regions. Which DR strategy meets these requirements MOST cost-effectively?

- A. Multi-site active/active: run full production capacity in both Regions with write forwarding enabled.
- B. Backup and restore: copy AWS Backup recovery points to us-west-2 every hour and restore them during a disaster.
- C. Pilot light: replicate the database with cross-Region automated backups and deploy the application tier from CloudFormation only after a disaster is declared.
- D. Warm standby: use an Aurora global database with a secondary cluster in us-west-2, run a scaled-down copy of the application tier in us-west-2 behind Route 53 failover records, and scale it out during failover.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D4 – Resilience, migration & business continuity

RPO 1 giây cần **Aurora Global Database** (lag thường < 1 giây); RTO 15 phút đạt được nhờ application tier **đã chạy sẵn ở quy mô nhỏ** rồi scale out. B RPO tới 1 giờ; A đạt yêu cầu nhưng tốn gấp đôi; C backup tự động cross-Region không đạt RPO 1 giây và dựng app từ đầu dễ vượt RTO.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Question 5

A logistics company processes shipment updates. Updates for the same shipment must be processed in the exact order they are received, but updates for different shipments can be processed in parallel. Peak volume is 20,000 messages per second, and duplicate messages within 5 minutes must be discarded. Which solution meets these requirements?

- A. Use an Amazon SQS FIFO queue with high throughput mode, set the message group ID to the shipment ID, and enable content-based deduplication or supply a deduplication ID.
- B. Use an Amazon SQS FIFO queue with a single message group ID for all messages.
- C. Use an Amazon SQS standard queue and have consumers sort messages by timestamp before processing.
- D. Use an Amazon SNS standard topic with a Lambda subscriber for each shipment.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**Message group ID = shipment ID** giữ thứ tự trong từng shipment nhưng xử lý song song giữa các group; **high throughput FIFO** đáp ứng tải lớn; dedup trong 5 phút là tính năng có sẵn của FIFO. C không đảm bảo thứ tự và có thể trùng; D không có thứ tự/dedup; B một group làm mọi thứ tuần tự, không đạt throughput.

📚 **Ôn lại:** [07-service-communication](../knowledge/07-service-communication/README.md)

</details>

---

### Question 6

A mobile app lets millions of users upload photos. Each user must be able to read and write only objects under their own prefix in an S3 bucket, directly from the app, without routing uploads through backend servers. Users sign in with email or social identity providers. Which solution meets these requirements?

- A. Create an IAM user for each app user and store the access keys in the app.
- B. Embed one IAM user's access keys in the app and validate prefixes in the app code.
- C. Use IAM Identity Center with social identity providers and assign a permission set per user.
- D. Use an Amazon Cognito user pool for sign-in and a Cognito identity pool to issue temporary AWS credentials. Grant access with an IAM policy that limits S3 keys to a prefix of ${cognito-identity.amazonaws.com:sub}.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

**User pool** để đăng nhập, **identity pool** đổi token thành credential tạm thời; biến chính sách **`${cognito-identity.amazonaws.com:sub}`** giới hạn mỗi người trong prefix riêng. A không khả thi ở quy mô hàng triệu và dùng key dài hạn; B lộ key, kiểm soát ở client không an toàn; C Identity Center dành cho nhân viên, không phải người dùng cuối của app.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 7

A platform team must deploy a baseline CloudFormation stack (IAM roles, AWS Config rules, and an SNS topic) to every account in two OUs. When new accounts are added to these OUs, the baseline must be deployed automatically, and when an account leaves an OU, the stack must be removed. Which solution meets these requirements with the LEAST operational overhead?

- A. Share the template through AWS RAM and ask account owners to deploy it.
- B. Use CloudFormation StackSets with self-managed permissions and add each new account ID to the stack set manually.
- C. Create an EventBridge rule for CreateAccount events that triggers a Lambda function to deploy the stack with cross-account roles.
- D. Use CloudFormation StackSets with service-managed permissions targeting the two OUs, with automatic deployment enabled and retain stacks disabled.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D5 – Operational excellence & automation

**StackSets service-managed** tích hợp Organizations: **automatic deployment** tự triển khai khi account vào OU và tự xóa stack khi rời OU (nếu không giữ lại). B thủ công; C tự xây và tự bảo trì; A RAM không chia sẻ template CloudFormation và phụ thuộc người dùng.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Question 8

A serverless API uses AWS Lambda to query an Amazon Aurora PostgreSQL cluster. During traffic spikes, thousands of concurrent Lambda invocations open connections, and the database fails with 'too many connections' errors. The team wants to fix this without rewriting the data access layer. Which solution should a solutions architect recommend?

- A. Set Lambda reserved concurrency to 1 for the functions.
- B. Move the database to Amazon DynamoDB.
- C. Place Amazon RDS Proxy in front of the Aurora cluster and point the Lambda functions to the proxy endpoint.
- D. Increase the max_connections parameter and scale the cluster to the largest instance class.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

**RDS Proxy** gom và tái sử dụng kết nối (connection pooling), hợp với Lambda có concurrency cao, không cần sửa code ngoài endpoint. D chỉ trì hoãn vấn đề và tốn kém; A làm API nghẽn; B là viết lại hoàn toàn.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Question 9

A company must share an encrypted Amazon EBS snapshot with a partner's AWS account so the partner can create volumes from it. The snapshot is currently encrypted with the AWS managed key aws/ebs. What should the solutions architect do?

- A. Share the existing snapshot with the partner account and add the partner account to the aws/ebs key policy.
- B. Make the snapshot public so the partner can copy it, then make it private again.
- C. Export the snapshot to Amazon S3 and share the bucket with the partner.
- D. Copy the snapshot and re-encrypt it with a customer managed KMS key, update the key policy to allow the partner account to use the key, and share the new snapshot with the partner account.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

Snapshot mã hóa bằng **AWS managed key không chia sẻ được** vì không sửa được key policy; phải **copy và mã hóa lại bằng customer managed key**, cấp quyền key cho account đối tác. A không sửa được policy của aws/ebs; B snapshot mã hóa không thể public và vi phạm bảo mật; C không có tính năng export snapshot EBS sang S3 kiểu này.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 10

A company's Aurora MySQL cluster runs an I/O-intensive OLTP workload. Cost reports show that I/O charges are about 40% of the total Aurora bill, and the workload is predictable. The company wants to lower costs without changing the application. Which action should a solutions architect take?

- A. Migrate the cluster to Aurora Serverless v2 with a low minimum capacity.
- B. Add more Aurora Replicas to spread the read I/O.
- C. Change the cluster storage configuration to Aurora I/O-Optimized.
- D. Move the database to Amazon RDS for MySQL with gp2 storage.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

**Aurora I/O-Optimized** không tính phí theo I/O (instance và storage đắt hơn); AWS khuyên dùng khi I/O chiếm **hơn ~25%** chi phí Aurora. A không giảm phí I/O với tải ổn định; B tăng chi phí instance mà I/O vẫn tính phí; D phải migrate, thay đổi kiến trúc và mất lợi ích Aurora.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 11

A chat application needs to push messages from the backend to connected browser clients in real time. Each client must receive only its own conversation messages. The backend is serverless, and the team wants to avoid managing servers or persistent connections themselves. Which solution meets these requirements?

- A. Have browsers poll a REST API in API Gateway every second.
- B. Send messages to clients through Amazon SNS mobile push notifications.
- C. Use an Amazon API Gateway WebSocket API with Lambda handlers for $connect and $disconnect, store connection IDs in DynamoDB, and post messages to clients with the @connections management API.
- D. Use an Application Load Balancer with sticky sessions in front of Lambda functions.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

**WebSocket API** giữ kết nối hai chiều do AWS quản lý; lưu **connectionId** ở DynamoDB và gửi tin bằng **`@connections`**. A tốn chi phí và có độ trễ; D Lambda sau ALB không giữ kết nối lâu dài; B push mobile không phục vụ trình duyệt theo kiểu này.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 12

A company runs an active/passive deployment across two Regions behind Amazon Route 53 failover records with health checks. During a recent partial outage, the health checks flapped and traffic moved back and forth between Regions, causing data inconsistencies. The company wants failover to be a deliberate, highly reliable action that operators trigger, and it wants to verify readiness of the standby Region continuously. Which solution meets these requirements?

- A. Lower the health check interval to 10 seconds and the failure threshold to 1.
- B. Use Amazon Application Recovery Controller (ARC) with routing controls and readiness checks, and switch traffic by changing routing control states.
- C. Use CloudWatch alarms to trigger a Lambda function that edits the Route 53 records during an outage.
- D. Replace the failover policy with weighted routing set to 50/50.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D4 – Resilience, migration & business continuity

**ARC routing control** là công tắc on/off có độ tin cậy cao (data plane đa region) để **operator chủ động** chuyển traffic; **readiness check** kiểm tra liên tục region dự phòng (quota, capacity, cấu hình). A càng dễ flapping hơn; D gửi traffic đi cả hai region, sai mô hình active/passive; C phụ thuộc control plane Route 53 và vẫn tự động, dễ flapping.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Question 13

A security team wants to make sure that EC2 instances in production VPCs can access only S3 buckets that belong to the company's AWS Organization, even if an attacker obtains valid credentials for an external account. All S3 traffic from the VPCs uses gateway VPC endpoints. Which solution meets this requirement?

- A. Attach an SCP that denies s3:* unless aws:PrincipalOrgID equals the organization ID.
- B. Configure security groups on the instances to allow outbound HTTPS only to the S3 prefix list.
- C. Add a bucket policy to every company bucket that denies requests from outside the organization.
- D. Attach a VPC endpoint policy to each S3 gateway endpoint that allows access only when aws:ResourceOrgID equals the company's organization ID.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

Đây là **data perimeter** phía mạng: **endpoint policy** với **`aws:ResourceOrgID`** chặn truy cập bucket không thuộc org đi qua endpoint, kể cả khi dùng credential của account ngoài. A SCP không áp cho credential của account bên ngoài; C bảo vệ bucket công ty, không ngăn đẩy dữ liệu ra bucket bên ngoài; B prefix list gồm mọi bucket S3 trong region.

📚 **Ôn lại:** [13-vpc](../knowledge/13-vpc/README.md)

</details>

---

### Question 14

A company builds its infrastructure with the AWS CDK in TypeScript. The cloud center of excellence wants every S3 bucket and SQS queue defined in any CDK app to be encrypted, and wants synthesis to fail with a clear error message when a developer forgets. The check should run on developer machines and in CI before anything is deployed. Which solution meets these requirements?

- A. Write a CloudTrail-based Lambda function that deletes unencrypted resources.
- B. Publish a shared CDK library that defines an Aspect that visits all constructs and adds an error annotation for unencrypted S3 buckets and SQS queues, and require apps to apply it.
- C. Enable AWS Security Hub CSPM in all accounts.
- D. Create AWS Config rules that detect unencrypted buckets and queues after deployment.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**CDK Aspects** duyệt toàn bộ cây construct lúc **synth**, thêm lỗi (Annotations) để chặn trước khi deploy, chạy được cả máy dev lẫn CI. D, C phát hiện sau khi đã tạo; A xóa tài nguyên là phản ứng sau và rủi ro.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 15

A media company stores 40 million image files in Amazon S3. It must run an image-processing Lambda function against every object once, with up to 10,000 concurrent executions, track failures, and retry only failed items. The team wants minimal custom orchestration code. Which solution meets these requirements?

- A. Use an Amazon SQS standard queue and manually load all 40 million keys into it.
- B. Write a script on an EC2 instance that lists the bucket and invokes Lambda in a loop.
- C. Use S3 Event Notifications to trigger the function for each existing object.
- D. Use an AWS Step Functions Distributed Map state that reads the S3 inventory or prefix listing and invokes the Lambda function for each item with configured concurrency and failure tolerance.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**Distributed Map** xử lý song song hàng triệu item từ S3 (tối đa 10.000 child execution), có **tolerated failure**, ghi kết quả và chạy lại phần lỗi. B tự viết orchestration; C event notification chỉ phát cho object **mới**; A phải tự nạp key và tự theo dõi lỗi.

📚 **Ôn lại:** [07-service-communication](../knowledge/07-service-communication/README.md)

</details>

---

### Question 16

A manufacturing company has 500 servers in its data centers that upload telemetry files to Amazon S3. A security audit found long-term IAM user access keys on these servers. The company already operates an internal certificate authority that issues X.509 certificates to every server. The company wants to eliminate long-term credentials with the LEAST operational effort. Which solution meets these requirements?

- A. Rotate the access keys every 30 days with an AWS Lambda function.
- B. Configure IAM Roles Anywhere with a trust anchor that references the internal CA, create a profile and an IAM role, and use the credential helper on each server to obtain temporary credentials.
- C. Install AWS Systems Manager Agent with hybrid activations and store access keys in Parameter Store.
- D. Establish an AWS Site-to-Site VPN and use an S3 interface endpoint without credentials.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**IAM Roles Anywhere** cho workload ngoài AWS dùng **chứng chỉ X.509** từ CA sẵn có để lấy **credential tạm thời**. A vẫn là key dài hạn; C lưu access key vẫn là credential dài hạn; D đường mạng riêng không thay thế được xác thực.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 17

A company serves 200 TB per month of public software downloads directly from an S3 bucket in one Region to users worldwide. Data transfer out charges are the largest item on the bill. The company wants to reduce costs and improve download speed. Which solution should a solutions architect recommend?

- A. Put an Amazon CloudFront distribution in front of the bucket with origin access control and serve downloads through CloudFront.
- B. Move the objects to S3 Intelligent-Tiering.
- C. Enable S3 Transfer Acceleration on the bucket.
- D. Replicate the bucket to four other Regions with S3 Cross-Region Replication.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D3 – Cost-optimized architecture

Truyền từ S3 tới CloudFront **không tính phí data transfer**, và giá data transfer out của CloudFront thường thấp hơn S3; cache ở edge giúp tải nhanh hơn. C tăng chi phí và dành cho upload/đường dài; D nhân chi phí lưu trữ và replication; B chỉ giảm phí lưu trữ, không giảm phí transfer.

📚 **Ôn lại:** [05-caching](../knowledge/05-caching/README.md)

</details>

---

### Question 18

A financial services company must keep EBS snapshots of its trading database for 7 years. Regulators require that no one, including administrators with full permissions, can delete the snapshots before the retention period ends. The company wants a short window after setup to correct configuration mistakes. Which solution meets these requirements?

- A. Attach an IAM policy that denies ec2:DeleteSnapshot to all administrators.
- B. Lock the snapshots with EBS snapshot lock in governance mode with a 7-year lock duration.
- C. Lock the snapshots with EBS snapshot lock in compliance mode with a 7-year lock duration and a cooling-off period of 48 hours.
- D. Use Amazon Data Lifecycle Manager to retain snapshots for 7 years.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D4 – Resilience, migration & business continuity

**Compliance mode** không ai xóa được sau khi hết **cooling-off period**; cooling-off cho phép sửa sai cấu hình. B governance cho phép user có quyền mở khóa; A admin có thể sửa policy; D DLM quản lý vòng đời, không chống xóa.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 19

Customers report that a single-page web application is slow in some countries, but server-side metrics show normal latency. The team wants to measure page load times, JavaScript errors, and Core Web Vitals from real user sessions, broken down by browser and geography, with minimal code changes. Which solution meets these requirements?

- A. Analyze Application Load Balancer access logs with Amazon Athena.
- B. Create CloudWatch Synthetics canaries in several Regions that load the home page every 5 minutes.
- C. Enable AWS X-Ray tracing on the backend API.
- D. Enable Amazon CloudWatch RUM for the application and add the generated JavaScript snippet to the web pages.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D5 – Operational excellence & automation

**CloudWatch RUM** thu dữ liệu từ **người dùng thật** trên trình duyệt (tải trang, lỗi JS, Web Vitals) theo trình duyệt/quốc gia, chỉ cần chèn đoạn script. B là người dùng giả lập, không phản ánh trải nghiệm thật; C, A chỉ thấy phía server.

📚 **Ôn lại:** [09-monitoring](../knowledge/09-monitoring/README.md)

</details>

---

### Question 20

A company already runs Amazon Aurora PostgreSQL for its product catalog. It wants to add a generative AI assistant that answers questions using 50,000 product manuals stored in Amazon S3, with source citations. The team wants to minimize the number of new services to operate and avoid building ingestion pipelines. Which solution meets these requirements?

- A. Fine-tune a foundation model on the 50,000 manuals every week.
- B. Deploy a self-managed vector database on Amazon EC2 and write a custom chunking and embedding pipeline with AWS Glue.
- C. Put the full text of all manuals in the prompt for each request.
- D. Create an Amazon Bedrock knowledge base with the S3 bucket as the data source and an Aurora PostgreSQL cluster with the pgvector extension as the vector store, and use the RetrieveAndGenerate API.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**Bedrock Knowledge Bases** lo phần ingest (chunk, embed, sync) và **RetrieveAndGenerate** trả lời kèm **citation**; dùng **Aurora pgvector** tận dụng engine đội đã vận hành. A tốn kém, không có citation, cập nhật chậm; B nhiều vận hành; C vượt context window và rất đắt.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 21

A company has 300 AWS accounts. A compliance requirement states that S3 buckets must never be made public in any account, and account administrators must not be able to change this setting. Which combination of actions provides this protection with the LEAST ongoing effort?

- A. Enable S3 Block Public Access at the account level in every account (for example, with CloudFormation StackSets), and attach an SCP that denies s3:PutAccountPublicAccessBlock to everyone except a security role.
- B. Use Amazon Macie to find public buckets and remove their policies.
- C. Enable Block Public Access on each existing bucket and review new buckets weekly.
- D. Use AWS Config to detect public buckets and notify owners.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**Block Public Access ở mức account** áp cho mọi bucket hiện tại và tương lai; **SCP** chặn tắt cài đặt này nên admin account không đổi được. C không phủ bucket mới và thủ công; D, B chỉ phát hiện sau.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 22

A company runs a generative AI feature that summarizes 3 million customer support transcripts every night with Amazon Bedrock. Results are needed by 8 AM the next day. On-demand invocation costs are too high. Which change will reduce costs the MOST while meeting the requirement?

- A. Switch the requests to the Priority service tier.
- B. Purchase Provisioned Throughput for 24 hours a day.
- C. Submit the nightly workload as a Bedrock batch inference job with input and output in Amazon S3.
- D. Increase the maximum output tokens so fewer requests are needed.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

**Batch inference** xử lý bất đồng bộ từ S3 với giá **thấp hơn on-demand**, hợp với tác vụ không cần kết quả ngay. B trả tiền cả ngày cho tải chỉ chạy ban đêm; A đắt hơn; D không giảm số tài liệu và tăng token tính phí.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 23

An Amazon EKS cluster runs a batch-heavy workload. Pods often remain in Pending state for several minutes during spikes because nodes are not added fast enough, and many nodes stay underutilized after spikes. The team wants pods to scale on CPU and memory, and nodes to be provisioned quickly with right-sized instance types. Which solution meets these requirements?

- A. Use the Horizontal Pod Autoscaler for pods and Karpenter to provision and consolidate nodes based on pending pod requirements.
- B. Use the Vertical Pod Autoscaler only.
- C. Schedule a Lambda function to add nodes every hour.
- D. Increase the minimum size of the managed node group to the peak node count.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**HPA** scale số pod theo metric; **Karpenter** tạo node đúng loại, đúng kích thước nhanh dựa trên pod pending và **gom (consolidate)** node thừa. D lãng phí; B không thêm node; C không theo tải thực tế.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Question 24

A bank is launching a customer-facing chatbot on Amazon Bedrock. The chatbot must refuse to give investment advice, block prompt injection attempts, and mask account numbers in responses. The controls must be applied consistently regardless of which foundation model the application uses. Which solution meets these requirements?

- A. Fine-tune the model with examples of refusals.
- B. Create an Amazon Bedrock guardrail with a denied topic for investment advice, a prompt attack filter, and a sensitive information filter that masks account numbers, and apply it to every model invocation.
- C. Add instructions to the system prompt telling the model not to give investment advice or reveal account numbers.
- D. Use Amazon Macie to scan chatbot responses.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**Bedrock Guardrails** áp dụng độc lập với model: **denied topics**, **prompt attack filter**, **sensitive information filter** (mask/block PII hoặc regex). C prompt có thể bị vượt qua bằng prompt injection; D Macie quét dữ liệu S3, không lọc phản hồi real-time; A tốn kém và không bảo đảm, không áp cho model khác.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 25

An Amazon ECS service on Fargate is deployed with the rolling update deployment type. A recent release contained a bug that caused new tasks to fail health checks repeatedly, and the deployment kept trying for hours. The team wants failed deployments to stop and roll back to the last working version automatically, with minimal changes. Which solution meets these requirements?

- A. Increase the health check grace period to 1 hour.
- B. Create a CloudWatch alarm that sends an email when tasks fail.
- C. Switch to blue/green deployments with AWS CodeDeploy and manual traffic shifting.
- D. Enable the ECS deployment circuit breaker with rollback on the service.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D5 – Operational excellence & automation

**Deployment circuit breaker** phát hiện task liên tục không lên được, **dừng triển khai và tự rollback**, chỉ cần bật trên service. C thay đổi lớn và vẫn thủ công; A làm lỗi phát hiện chậm hơn; B chỉ cảnh báo.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Question 26

A company wants to retire its client VPN. Employees need access to 30 internal web applications hosted behind internal Application Load Balancers. Each request must be evaluated against the user's group in IAM Identity Center and the device's security posture reported by the company's endpoint management tool. Which solution meets these requirements?

- A. Deploy AWS Verified Access with IAM Identity Center and the device management service as trust providers, create endpoints for the internal ALBs, and write group- and device-based access policies.
- B. Expose the ALBs publicly and use AWS WAF IP allow lists for office IP addresses.
- C. Put the applications behind Amazon Cognito authentication on the ALB.
- D. Keep AWS Client VPN and add certificate-based mutual authentication.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**Verified Access** là truy cập zero trust **không cần VPN**, đánh giá **từng request** theo danh tính (Identity Center) và **trạng thái thiết bị**. B không kiểm tra người dùng/thiết bị, nhân viên làm việc từ xa bị chặn; C không có thông tin thiết bị; D vẫn là VPN.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 27

A company is expanding its network to 12 Regions with more than 400 VPCs and 60 branch offices connected through SD-WAN appliances. Production, development, and shared services traffic must stay isolated globally, and traffic between production and shared services must pass through a firewall. The network team wants to define this centrally as policy instead of managing route tables in each Region. Which solution meets these requirements?

- A. Create VPC peering connections between every VPC that needs to communicate.
- B. Use Amazon VPC Lattice service networks for all VPC and branch traffic.
- C. Deploy a Transit Gateway in each Region, create inter-Region peering between all of them, and manage separate route tables per environment.
- D. Deploy AWS Cloud WAN with a core network policy that defines production, development, and shared segments, attachment policies based on tags, and a network function group for firewall inspection.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**Cloud WAN** là mạng toàn cầu cấu hình bằng **policy**: **segment** để cô lập môi trường, **attachment policy** theo tag, **network function group** để chèn firewall. C làm được nhưng vận hành rất nặng ở 12 region; A không mở rộng và không có transitive routing; B dành cho kết nối service-to-service, không phải WAN/chi nhánh.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 28

A company's networking and security services run in shared accounts. Finance wants monthly reports that show the full cost of each of six business units, including a fair share of the shared accounts allocated in proportion to each unit's direct spend. Accounts and tags already identify each business unit. Which solution meets this requirement with the LEAST effort?

- A. Export the Cost and Usage Report to Amazon S3 and write custom Athena queries every month.
- B. Create an AWS Cost Category with rules that map accounts and tags to business units, and add split charge rules that allocate the shared accounts' costs proportionally.
- C. Move all shared services into each business unit's accounts.
- D. Create AWS Budgets for each shared account.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D3 – Cost-optimized architecture

**Cost Categories** nhóm chi phí theo account/tag thành đơn vị kinh doanh; **split charge** chia chi phí dùng chung theo tỷ lệ chi tiêu (proportional). A tự làm hằng tháng; C thay đổi kiến trúc lớn, tốn kém; D chỉ theo dõi ngưỡng, không phân bổ.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 29

A global gaming company needs a player profile store that accepts writes in us-east-1, eu-west-1, and ap-northeast-1 with single-digit millisecond latency for local players. If one Region fails, players must continue reading and writing in the remaining Regions without any manual failover. Which solution meets these requirements?

- A. Use an Aurora global database with the primary in us-east-1 and write forwarding from the secondary Regions.
- B. Use Amazon RDS for PostgreSQL with cross-Region read replicas.
- C. Use one DynamoDB table in us-east-1 with DAX clusters in each Region.
- D. Use Amazon DynamoDB global tables with replicas in all three Regions.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D4 – Resilience, migration & business continuity

**DynamoDB global tables** là **multi-active**: ghi tại mọi region với độ trễ cục bộ, region lỗi thì các region khác vẫn đọc/ghi bình thường. A write forwarding vẫn ghi qua primary, mất primary phải failover; B replica chỉ đọc; C DAX chỉ cache đọc, ghi vẫn về một region.

📚 **Ôn lại:** [06-databases](../knowledge/06-databases/README.md)

</details>

---

### Question 30

A company stores application configuration such as feature flags and endpoint URLs for dev, test, and prod environments. CloudFormation templates must reference the correct value for each environment at deployment time, and some values are secrets such as API keys. The company wants to avoid hardcoding values in templates. Which solution meets these requirements?

- A. Store the values in an S3 bucket and download them with user data scripts.
- B. Pass all values, including secrets, as plaintext template parameters with default values.
- C. Store values in AWS Systems Manager Parameter Store under hierarchical paths such as /app/prod/..., store secrets in AWS Secrets Manager, and use dynamic references ({{resolve:ssm:...}} and {{resolve:secretsmanager:...}}) in the templates.
- D. Keep a separate copy of each template per environment with the values written in plain text.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D5 – Operational excellence & automation

**Parameter Store** theo đường dẫn phân cấp cho từng môi trường, **Secrets Manager** cho bí mật, **dynamic reference** lấy giá trị lúc deploy, không lưu trong template. D trùng lặp và lộ giá trị; A không tích hợp với CloudFormation và khó kiểm soát; B lộ secret trong template và console.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Question 31

An IoT analytics team receives 2 TB of JSON clickstream data per day. Data must land in Amazon S3 within 5 minutes, partitioned by customer_id and date, and stored in a columnar format so analysts can query it with Amazon Athena at low cost. The team wants a fully managed solution without custom code for partitioning or format conversion. Which solution meets these requirements?

- A. Load the data into Amazon Redshift and unload it to S3 daily.
- B. Use Amazon Data Firehose with dynamic partitioning on customer_id and date, record format conversion to Apache Parquet using an AWS Glue Data Catalog table, and an S3 destination.
- C. Write the data to S3 as raw JSON and run a nightly AWS Glue job to convert and partition it.
- D. Use Amazon Kinesis Data Streams and a fleet of EC2 consumers that write Parquet files.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

**Firehose** có sẵn **dynamic partitioning** và **chuyển định dạng sang Parquet** (dùng schema trong Glue Data Catalog), buffer vài phút rồi ghi S3. C không đạt 5 phút; D tự xây và vận hành; A phức tạp, chậm, tốn kém.

📚 **Ôn lại:** [08-data-engineering](../knowledge/08-data-engineering/README.md)

</details>

---

### Question 32

A company accepts document uploads from external partners into an S3 bucket. Uploaded files must be scanned for malware before downstream applications process them, and infected files must be tagged so they are never processed. The company wants a managed solution without deploying scanning servers. Which solution meets these requirements?

- A. Run antivirus software on an Auto Scaling group of EC2 instances that downloads every new object.
- B. Enable Amazon GuardDuty Malware Protection for S3 on the upload bucket, use object tags from the scan result, and configure downstream processing to read only objects tagged as clean.
- C. Use Amazon Macie to scan each uploaded object for malware.
- D. Use Amazon Inspector to scan the S3 bucket.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**GuardDuty Malware Protection for S3** tự quét object mới tải lên và **gắn tag kết quả**; có thể dùng tag trong bucket policy/xử lý hạ nguồn. C Macie tìm dữ liệu nhạy cảm, không quét malware; D Inspector quét lỗ hổng EC2/ECR/Lambda; A tự vận hành server.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 33

A company runs a nightly CI build farm and a stateless image-rendering job on EC2. Both workloads tolerate interruptions and can checkpoint progress. The current On-Demand bill is high, and previous Spot attempts suffered from frequent interruptions in a single instance type. Which TWO actions will reduce costs while minimizing interruptions? (Choose TWO.)

- A. Use Dedicated Hosts for the rendering job.
- B. Use an EC2 Auto Scaling group or EC2 Fleet with the price-capacity-optimized allocation strategy for Spot Instances.
- C. Use a single, newest instance type to maximize performance per dollar.
- D. Diversify across many instance types and sizes and across all Availability Zones in the Spot request.
- E. Purchase 3-year Standard Reserved Instances for the build farm.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B, D** · D3 – Cost-optimized architecture

**price-capacity-optimized** chọn pool Spot có dung lượng dư nhiều và giá thấp → ít bị thu hồi; **đa dạng hóa** loại instance và AZ tăng số pool có thể dùng. E trả tiền cho cả thời gian không chạy (chỉ chạy ban đêm); C chính là nguyên nhân bị thu hồi nhiều; A đắt nhất.

📚 **Ôn lại:** [11-cost-control](../knowledge/11-cost-control/README.md)

</details>

---

### Question 34

A company hosts a document-analysis model on Amazon SageMaker AI. Requests arrive irregularly, payloads are up to 500 MB, and inference takes up to 10 minutes. The company wants to avoid paying for idle instances when there are no requests. Which inference option should a solutions architect choose?

- A. SageMaker AI Asynchronous Inference with auto scaling that can scale the endpoint to zero instances.
- B. SageMaker AI real-time inference with a large instance running continuously.
- C. SageMaker AI Serverless Inference.
- D. Run the model in AWS Lambda behind API Gateway.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**Asynchronous Inference** nhận payload lớn (tới 1 GB) qua S3, xử lý lâu (tới 1 giờ), có hàng đợi và **scale về 0** khi không có request. B trả tiền khi rảnh; C serverless giới hạn payload và thời gian xử lý ngắn; D Lambda tối đa 15 phút, payload nhỏ và không có GPU.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 35

A European insurer must ensure that all workloads and data stay in eu-central-1 and eu-west-1. Developers in all accounts must be prevented from creating resources in other Regions, but global services such as IAM, CloudFront, and Route 53 must keep working. Which solution meets these requirements?

- A. Create IAM policies in each account that allow only the two Regions.
- B. Disable the other Regions in the AWS Management Console for each user.
- C. Attach an SCP to the organization root that denies all actions when aws:RequestedRegion is not eu-central-1 or eu-west-1, using NotAction to exempt global services.
- D. Use AWS Config rules to detect and delete resources in other Regions.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**SCP với `aws:RequestedRegion`** chặn tập trung ở mọi account; **NotAction** chừa các dịch vụ global (IAM, CloudFront, Route 53, Organizations…). Control Tower cũng có Region deny control tương tự. A phải quản lý từng account và admin sửa được; D phát hiện sau; B không phải cơ chế kiểm soát.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 36

A media company replicates video assets from an S3 bucket in us-east-1 to a bucket in us-west-2 for disaster recovery. A new contract requires that 99.99% of objects are replicated within 15 minutes and that the company is alerted when replication falls behind. Which solution meets these requirements?

- A. Run a scheduled AWS DataSync task every 15 minutes.
- B. Use S3 Batch Replication every hour.
- C. Enable S3 Transfer Acceleration on the source bucket.
- D. Enable S3 Replication Time Control (S3 RTC) on the replication rule and monitor the replication metrics and events.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D4 – Resilience, migration & business continuity

**S3 RTC** có SLA sao chép **99,99% object trong 15 phút**, kèm **replication metrics** và sự kiện khi trễ. A không có SLA và tốn vận hành; B dành cho object có sẵn/lỗi, không đáp ứng 15 phút; C dành cho upload từ client ở xa.

📚 **Ôn lại:** [04-storage](../knowledge/04-storage/README.md)

</details>

---

### Question 37

An online retailer wants to detect problems in its checkout flow (login, add to cart, payment page) before customers report them, including at night when traffic is low. Alerts should fire if any step fails or becomes slower than 3 seconds. Which solution meets these requirements?

- A. Enable CloudWatch RUM on the website.
- B. Enable VPC Flow Logs and alert on rejected traffic.
- C. Create Amazon CloudWatch Synthetics canaries that script the checkout flow on a schedule, and set CloudWatch alarms on canary success rate and duration.
- D. Review Application Load Balancer access logs every morning.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D5 – Operational excellence & automation

**Synthetics canary** chạy kịch bản người dùng **theo lịch**, phát hiện lỗi kể cả khi không có traffic thật; alarm theo tỷ lệ thành công và thời gian. A cần người dùng thật nên ban đêm ít dữ liệu; B, D không kiểm tra luồng nghiệp vụ, D còn không real-time.

📚 **Ôn lại:** [09-monitoring](../knowledge/09-monitoring/README.md)

</details>

---

### Question 38

A news website on CloudFront needs to redirect users to a country-specific path (for example, /vn/ or /de/) based on the CloudFront-Viewer-Country header, and add security headers to every response. The logic is lightweight, must run at the lowest possible latency and cost for 50 million requests per day, and does not need network access. Which solution meets these requirements?

- A. Use Lambda@Edge on origin request and origin response events.
- B. Use AWS WAF rules to rewrite URLs.
- C. Implement the logic in the origin web servers.
- D. Use CloudFront Functions for the viewer request redirect, and a response headers policy (or a viewer response function) for the security headers.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**CloudFront Functions** chạy ở mọi edge location, độ trễ dưới mili giây, rẻ hơn nhiều so với Lambda@Edge, phù hợp logic nhẹ trên viewer request/response; **response headers policy** thêm header bảo mật không cần code. A đắt và chậm hơn, chỉ cần khi gọi mạng/xử lý nặng; C mọi request phải về origin; B WAF không viết lại URL.

📚 **Ôn lại:** [05-caching](../knowledge/05-caching/README.md)

</details>

---

### Question 39

A B2B API is exposed through an Application Load Balancer. Each partner must authenticate with a client certificate issued by the company's private CA, and the backend needs the certificate subject to identify the partner. The company wants to avoid managing TLS termination on its own servers. Which solution meets these requirements?

- A. Use a Network Load Balancer with TCP passthrough and terminate TLS on each EC2 instance.
- B. Enable mutual TLS on the ALB HTTPS listener in verify mode with a trust store that contains the private CA certificate, and read the certificate details from the headers the ALB forwards to targets.
- C. Require partners to send an API key in a custom header.
- D. Use AWS WAF to match the partner IP addresses.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**ALB mTLS (verify mode)** kiểm tra chứng chỉ client dựa trên **trust store**, sau đó chuyển thông tin chứng chỉ (subject, serial…) qua header tới target. A phải tự vận hành TLS; C, D không phải xác thực bằng chứng chỉ.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 40

A customer support assistant built on Amazon Bedrock sends the same 30,000-token policy manual as context with every request, followed by a short user question. Token costs and latency are high. Which change will reduce both cost and latency with the LEAST effort?

- A. Fine-tune a model on the manual every day.
- B. Send each request twice and use the faster response.
- C. Enable prompt caching for the static manual prefix so repeated requests reuse the cached context.
- D. Switch to a larger model with a bigger context window.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

**Prompt caching** lưu phần đầu prompt lặp lại (tài liệu dài, system prompt) để các request sau **giảm token tính phí và độ trễ**. D đắt hơn; A tốn công và chi phí, khó cập nhật; B tăng gấp đôi chi phí.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 41

A company runs a critical application across three Availability Zones behind an Application Load Balancer. During an event where one AZ had degraded networking, the application suffered errors even though health checks still passed. The company wants to quickly and safely move traffic away from an impaired AZ, and later return it, without redeploying. Which solution meets this requirement?

- A. Delete the subnets in the impaired AZ.
- B. Increase the Auto Scaling group desired capacity.
- C. Replace the ALB with a Network Load Balancer.
- D. Enable Amazon Application Recovery Controller zonal shift (and zonal autoshift) for the load balancer resource.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D4 – Resilience, migration & business continuity

**Zonal shift** tạm thời dời traffic khỏi một AZ cho ALB/NLB (có thời hạn, có thể hủy), **zonal autoshift** để AWS tự dời khi phát hiện sự cố AZ. A phá hạ tầng; C, B không giải quyết AZ bị suy giảm.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Question 42

A company runs microservices on Amazon EKS and Lambda. The platform team wants vendor-neutral instrumentation so traces can go to AWS X-Ray today and metrics to Amazon Managed Service for Prometheus, while keeping the option to send the same telemetry to a third-party tool later without re-instrumenting code. Which solution meets these requirements?

- A. Instrument the services with OpenTelemetry SDKs and deploy the AWS Distro for OpenTelemetry (ADOT) collector and Lambda layer configured with exporters for X-Ray and Prometheus.
- B. Publish custom CloudWatch metrics from application code only.
- C. Use the X-Ray SDK in every service and write a custom exporter for Prometheus.
- D. Enable VPC Flow Logs and analyze them with Amazon Athena.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**ADOT** là bản phân phối OpenTelemetry của AWS: instrument **một lần theo chuẩn mở**, collector gửi tới nhiều đích (X-Ray, AMP, CloudWatch, bên thứ ba). C gắn chặt X-Ray, tự viết exporter; B không có trace; D không phải telemetry ứng dụng.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 43

A genomics company runs HPC simulations on thousands of EC2 instances. Input datasets of 300 TB are stored in Amazon S3. The jobs need a POSIX file system with hundreds of GB/s throughput and sub-millisecond latency, and results must be written back to S3. The file system is needed only while jobs run. Which solution meets these requirements?

- A. Create an Amazon FSx for Lustre scratch file system linked to the S3 bucket with a data repository association, run the jobs, export results to S3, and delete the file system.
- B. Use Amazon FSx for Windows File Server.
- C. Mount the S3 bucket on every instance with Mountpoint for Amazon S3 and write results with random writes.
- D. Use Amazon EFS with Elastic throughput.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**FSx for Lustre** cho HPC: throughput hàng trăm GB/s, độ trễ dưới ms, **liên kết S3** (lazy load, export kết quả); **scratch** rẻ cho dữ liệu tạm. C Mountpoint không hỗ trợ ghi ngẫu nhiên/sửa file; D không đạt mức throughput đó; B dành cho SMB/Windows.

📚 **Ôn lại:** [04-storage](../knowledge/04-storage/README.md)

</details>

---

### Question 44

A company is building an AI agent on Amazon Bedrock AgentCore that books meetings in employees' third-party calendar SaaS accounts. The agent must act on behalf of the signed-in employee using that employee's OAuth tokens, and developers must never handle or store the tokens in application code. Which solution meets these requirements?

- A. Store each employee's OAuth refresh token in an environment variable of the agent runtime.
- B. Create one shared service account in the SaaS calendar for all employees.
- C. Ask employees to paste access tokens into the chat.
- D. Use AgentCore Identity to manage inbound authentication and outbound OAuth credential providers so the agent obtains user-scoped tokens from a secure token vault at runtime.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

**AgentCore Identity** quản lý xác thực vào agent và **credential provider OAuth** ra bên ngoài, lưu token trong **token vault**, agent nhận token theo từng người dùng khi chạy. A lộ token; B không hành động thay từng người và vi phạm least privilege; C không an toàn.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 45

A company has 2,000 Amazon EBS gp2 volumes of 500 GiB each attached to application servers. The volumes need about 3,000 IOPS and 125 MiB/s. The company wants to reduce storage costs without downtime. Which action should a solutions architect recommend?

- A. Snapshot the volumes and restore them as st1 volumes.
- B. Migrate the volumes to io2 Block Express.
- C. Modify the volumes to gp3 by using Elastic Volumes; gp3 provides a 3,000 IOPS and 125 MiB/s baseline at a lower price per GiB.
- D. Move the data to EC2 instance store.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D3 – Cost-optimized architecture

**gp3** rẻ hơn gp2 khoảng 20% mỗi GiB, có baseline **3.000 IOPS và 125 MiB/s** không phụ thuộc dung lượng; **Elastic Volumes** đổi loại volume khi đang chạy. A st1 là HDD, không hợp tải ngẫu nhiên và cần downtime; B đắt hơn; D dữ liệu mất khi dừng instance.

📚 **Ôn lại:** [04-storage](../knowledge/04-storage/README.md)

</details>

---

### Question 46

A company is modernizing a large monolithic Java application that runs on premises. Leadership wants to move features to microservices on AWS incrementally, release each new service independently, and keep the monolith serving the remaining features with no big-bang cutover. Which approach should a solutions architect recommend?

- A. Apply the strangler fig pattern: place Amazon API Gateway (or an ALB) in front of the monolith, route specific paths to new microservices as they are built, and route the rest to the monolith.
- B. Rehost the monolith to EC2 with AWS Transform MGN and freeze new feature work for 12 months.
- C. Replatform the monolith to a larger on-premises server.
- D. Rewrite the entire application at once and switch DNS on a single cutover weekend.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D4 – Resilience, migration & business continuity

**Strangler fig**: một lớp định tuyến phía trước chuyển dần từng chức năng sang microservice mới, phần còn lại vẫn đi tới monolith → hiện đại hóa **dần dần**, rủi ro thấp. B chỉ rehost, không hiện đại hóa; D rủi ro big-bang; C không lên AWS.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Question 47

A company's workloads frequently hit AWS service quotas (for example, EC2 vCPU limits and Lambda concurrent executions) during product launches, causing failed deployments. The operations team wants to be warned before limits are reached across all accounts and Regions. Which solution meets these requirements?

- A. Check the AWS Health Dashboard daily.
- B. Use Service Quotas with CloudWatch alarms on quota utilization metrics, and request increases in advance (using Service Quotas request templates for new accounts).
- C. Enable AWS CloudTrail Insights.
- D. Increase every quota to the maximum value in all accounts.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**Service Quotas** cung cấp metric mức sử dụng so với quota để đặt **CloudWatch alarm**; **quota request template** tự xin tăng quota cho account mới trong org. A không theo dõi quota; D không khả thi; C phát hiện hoạt động API bất thường, không theo dõi quota.

📚 **Ôn lại:** [09-monitoring](../knowledge/09-monitoring/README.md)

</details>

---

### Question 48

A security operations team must aggregate CloudTrail management events, VPC Flow Logs, Route 53 Resolver query logs, and Security Hub findings from 120 accounts in 5 Regions into a single data lake in a normalized schema, keep the data for 2 years, and allow the SIEM to query it. The team wants the LEAST operational overhead. Which solution meets these requirements?

- A. Enable CloudTrail Lake and import the other log types manually.
- B. Create Amazon Data Firehose streams in each account and Region to deliver logs to a central bucket, and write Glue jobs to normalize them.
- C. Enable Amazon Security Lake from a delegated administrator account for the organization, configure a rollup Region and retention settings, and add the SIEM as a subscriber.
- D. Use AWS Security Hub cross-Region aggregation to store all logs.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**Security Lake** tự gom các nguồn log bảo mật của AWS trên toàn org, chuẩn hóa **OCSF**, lưu Parquet trên S3, có **rollup Region**, **retention** và **subscriber** cho SIEM. B tự xây; D Security Hub gom finding, không phải log thô; A CloudTrail Lake chủ yếu cho sự kiện CloudTrail.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 49

A company is running out of private IPv4 addresses and pays significant charges for public IPv4 addresses. New workloads should use IPv6. Instances in a new IPv6-only subnet must download updates from the internet, must not be reachable from the internet, and must still call a partner API that is reachable only over IPv4. Which solution meets these requirements?

- A. Add an egress-only internet gateway for outbound IPv6 traffic, enable DNS64 on the subnet, and route the 64:ff9b::/96 prefix to a NAT gateway to use NAT64 for the IPv4-only partner API.
- B. Use a NAT gateway only; IPv6 traffic does not need any additional configuration.
- C. Attach an internet gateway and assign Elastic IP addresses to the instances.
- D. Create a VPC peering connection with an IPv4 VPC that has internet access.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

**Egress-only IGW** cho IPv6 đi ra nhưng chặn kết nối từ ngoài vào; **DNS64 + NAT64** trên NAT gateway để workload IPv6-only gọi đích chỉ có IPv4. C dùng IPv4 public và mở inbound; B NAT gateway không tự xử lý IPv6 ra Internet; D peering không chuyển tiếp traffic ra Internet.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 50

A ticketing application's traffic rises sharply every weekday at 9 AM and drops at 6 PM. With target tracking alone, the Auto Scaling group lags behind the morning surge and users see errors for about 10 minutes. The pattern has been consistent for months. Which solution improves responsiveness with the LEAST manual effort?

- A. Replace target tracking with simple scaling using a lower CPU threshold.
- B. Set the desired capacity to the daily peak at all times.
- C. Create an EventBridge rule that reboots the instances at 8:50 AM.
- D. Add a predictive scaling policy (in forecast-and-scale mode) to the Auto Scaling group alongside the existing target tracking policy.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D5 – Operational excellence & automation

**Predictive scaling** học chu kỳ tải và **tăng capacity trước** đợt tăng; kết hợp target tracking để xử lý phần chênh lệch. A vẫn phản ứng sau; B lãng phí; C không thêm capacity.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Question 51

A SaaS company stores data for 3,000 tenants in a single Amazon DynamoDB table (pool model). The partition key begins with the tenant ID. All tenants are served by the same Lambda functions. After a code defect exposed one tenant's data to another tenant, the company wants tenant isolation enforced outside of application logic. Which solution meets this requirement?

- A. When a request arrives, have the function assume a shared tenant-access role with a session tag containing the tenant ID from the validated JWT, and use an IAM policy with the dynamodb:LeadingKeys condition that matches ${aws:PrincipalTag/tenant_id}.
- B. Create a separate DynamoDB table and AWS account for each of the 3,000 tenants.
- C. Encrypt the table with a customer managed KMS key.
- D. Add more unit tests that check the tenant ID in every query.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D1 – Architecture design built for the cloud

Credential mang **session tag tenant_id** + điều kiện **`dynamodb:LeadingKeys`** → IAM chỉ cho truy cập item có partition key của đúng tenant, kể cả khi code lỗi. B là silo, chi phí và vận hành rất lớn; D vẫn phụ thuộc code; C một key chung không phân tách tenant.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 52

A retail company uses an AI agent to resolve customer complaints. The agent can issue refunds by calling an internal API. Policy requires that any refund above USD 500 is approved by a human supervisor before it is executed, with a full audit trail, while smaller refunds proceed automatically. Which solution meets these requirements?

- A. Use Amazon Bedrock Guardrails to block responses that mention refunds.
- B. Orchestrate the refund action with AWS Step Functions: auto-approve amounts up to USD 500, and for larger amounts pause with a .waitForTaskToken callback that sends an approval request to supervisors, then continue or cancel based on their decision.
- C. Let the agent issue all refunds and have supervisors review a weekly report.
- D. Add an instruction to the agent's prompt to ask a supervisor for refunds above USD 500.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**Human-in-the-loop** bằng **Step Functions**: rẽ nhánh theo số tiền, **`.waitForTaskToken`** chờ người duyệt, lịch sử thực thi là audit trail. D prompt không phải kiểm soát bắt buộc; C duyệt sau khi đã chi tiền; A Guardrails lọc nội dung, không phải quy trình phê duyệt.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 53

A company is planning to migrate 800 on-premises servers. The applications have undocumented network dependencies, and the migration team must group servers into migration waves so that tightly coupled applications move together. Which solution provides the required dependency data?

- A. Use the Agentless Collector only, because it collects detailed process-level network connections from every server.
- B. Use AWS Trusted Advisor to analyze the on-premises servers.
- C. Install the AWS Application Discovery Service agent (Discovery Agent) on the servers to collect process and network connection data, and analyze dependencies to build migration waves.
- D. Export the CMDB spreadsheet and plan waves by server name.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D4 – Resilience, migration & business continuity

**Discovery Agent** thu thập tiến trình và **kết nối mạng** chi tiết trên từng server để vẽ phụ thuộc và lập **migration wave**. A agentless (VMware) chủ yếu thu inventory và hiệu năng, không có kết nối mạng theo tiến trình như agent; D CMDB thường thiếu và lỗi thời; B Trusted Advisor không phân tích server on-prem.

📚 **Ôn lại:** [12-migration-dr](../knowledge/12-migration-dr/README.md)

</details>

---

### Question 54

A company deploys an Amazon ECS service behind an Application Load Balancer through AWS CodePipeline. It wants each release to receive 10% of production traffic for 15 minutes, to roll back automatically if the 5XX error rate alarm fires, and otherwise to shift all traffic to the new version. Which solution meets these requirements?

- A. Deploy the new version to a separate cluster and ask testers to validate it.
- B. Use an AWS CodeDeploy blue/green deployment for Amazon ECS with the CodeDeployDefault.ECSCanary10Percent15Minutes configuration and a CloudWatch alarm configured for automatic rollback.
- C. Use the ECS rolling update deployment type with minimumHealthyPercent set to 90.
- D. Create a second ECS service and change Route 53 weighted records manually.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**CodeDeploy blue/green cho ECS** hỗ trợ cấu hình **canary 10% trong 15 phút** và **rollback tự động theo CloudWatch alarm**. C không chia traffic theo tỷ lệ cố định và không rollback theo alarm; D thủ công; A không dùng traffic thật.

📚 **Ôn lại:** [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

</details>

---

### Question 55

A company's CloudWatch Logs bill has tripled. Analysis shows that 400 log groups have the default retention setting, and most debug logs are queried only occasionally during incident investigations. Audit logs must be kept for 5 years. Which set of actions will reduce costs the MOST while meeting the requirements?

- A. Turn off logging for all applications.
- B. Set retention on every log group (for example, 30 days for application logs), use the Infrequent Access log class for rarely queried debug logs, and export or stream audit logs to Amazon S3 with a lifecycle rule to an archive storage class for 5 years.
- C. Keep all logs in CloudWatch Logs Standard class indefinitely and buy a Savings Plan.
- D. Increase the log level to DEBUG so investigations are faster.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D3 – Cost-optimized architecture

Mặc định log group **giữ vĩnh viễn**: đặt **retention**, dùng **Infrequent Access** cho log ít truy vấn, đưa log cần giữ lâu sang **S3 + lifecycle Glacier** rẻ hơn nhiều. C vẫn đắt, Savings Plans không áp cho CloudWatch Logs; A vi phạm yêu cầu; D tăng chi phí.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 56

A company with 60 AWS accounts wants application teams to use foundation models in Amazon Bedrock. The AI platform team must centrally control which models are allowed, enforce a standard guardrail, log every prompt and response in one place, and charge back token usage per team. Which architecture meets these requirements with the LEAST duplication of effort?

- A. Host open-source models on EC2 in each application account.
- B. Give every developer IAM user access keys for the AI account.
- C. Let each team enable Bedrock in its own account and configure its own guardrails and logging.
- D. Build a centralized generative AI gateway in a shared AI account (for example, API Gateway and Lambda in front of Bedrock with a standard guardrail, model invocation logging, and per-team application inference profiles with tags), and let application accounts call it through private connectivity.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D1 – Architecture design built for the cloud

**AI gateway tập trung** là mẫu **multi-account GenAI**: một nơi kiểm soát model được phép, guardrail chuẩn, **invocation logging** tập trung, **application inference profile có tag** để chia chi phí theo team. C trùng lặp, khó kiểm soát đồng nhất; B credential dài hạn; A tăng vận hành, mất tính năng managed.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 57

A healthcare startup must sign a Business Associate Addendum (BAA) with AWS before processing protected health information, and its auditors request AWS's latest SOC 2 report. Which solution meets these requirements?

- A. Open an AWS Support case and request a signed PDF of the SOC 2 report.
- B. Use AWS Audit Manager to sign the BAA.
- C. Use AWS Artifact to accept the BAA (for the account or the whole organization) and download the SOC 2 report.
- D. Enable AWS Security Hub CSPM with the HIPAA standard.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D2 – Security, compliance & governance

**AWS Artifact**: **Agreements** để chấp nhận BAA, **Reports** để tải báo cáo SOC/PCI/ISO của AWS. B Audit Manager thu thập bằng chứng **của bạn**; A không cần thiết, Artifact là kênh chính thức; D kiểm tra cấu hình, không phải thỏa thuận/báo cáo.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 58

A team wants to switch the foundation model behind its RAG application to a cheaper model. Before any change reaches production, the pipeline must automatically compare answer correctness, faithfulness to retrieved context, and harmfulness against the current model on a curated test dataset, and block the release if quality drops. Which solution meets these requirements?

- A. Switch the model in production and monitor customer complaints for two weeks.
- B. Run load tests with AWS Fault Injection Service.
- C. Add a pipeline stage that runs Amazon Bedrock Evaluations (RAG and model evaluation jobs with LLM-as-a-judge metrics) on the test dataset and fails the stage if scores fall below thresholds.
- D. Compare the per-token prices of the two models in the pipeline.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D5 – Operational excellence & automation

**Bedrock Evaluations** đánh giá model và **RAG/Knowledge Base** (correctness, faithfulness, harmfulness…) bằng **LLM-as-a-judge**, dùng làm **quality gate** trong CI/CD. A rủi ro với người dùng thật; D chỉ xét giá; B kiểm tra resilience, không phải chất lượng câu trả lời.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 59

A company runs a critical containerized application on Amazon EKS in us-east-1. It needs a DR plan with an RTO of 30 minutes if the Region fails. Container images are stored in Amazon ECR, Kubernetes manifests are in Git, and state is in DynamoDB. Which solution meets these requirements MOST reliably?

- A. Create a standby EKS cluster in a second Region, enable ECR cross-Region replication, use a GitOps tool to keep manifests deployed to both clusters, use DynamoDB global tables, and fail over traffic with Route 53 health checks or ARC.
- B. Store container images only in us-east-1 and rebuild them in the DR Region during a disaster.
- C. Run all nodes in a single Availability Zone with a larger instance type.
- D. Back up the EKS control plane with AWS Backup and restore it in another Region after a disaster.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D4 – Resilience, migration & business continuity

DR đa region cho container: **cluster chờ sẵn** ở region thứ hai, **ECR replication** để kéo image tại chỗ, **GitOps** giữ cấu hình đồng bộ, dữ liệu tách khỏi cluster bằng **global tables**, chuyển traffic bằng **Route 53/ARC**. D control plane EKS do AWS quản lý và dựng lại sau sự cố dễ vượt RTO; C giảm độ bền; B build lại chậm và phụ thuộc region lỗi.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 60

A company runs 15 Amazon EKS clusters. Pods need fine-grained AWS permissions. The current IRSA setup requires updating IAM role trust policies with each cluster's OIDC provider whenever a cluster is created or replaced. The team wants to simplify this and use session tags for ABAC. Which solution meets these requirements?

- A. Install the EKS Pod Identity Agent add-on and create pod identity associations that map Kubernetes service accounts to IAM roles whose trust policy allows pods.eks.amazonaws.com.
- B. Attach all required permissions to the node instance role.
- C. Use IAM Roles Anywhere certificates for every pod.
- D. Store IAM user access keys as Kubernetes secrets.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**EKS Pod Identity**: trust policy dùng principal **`pods.eks.amazonaws.com`** nên **dùng lại cho mọi cluster**, gắn **session tag** (cluster, namespace, service account) phục vụ ABAC. B mọi pod trên node có cùng quyền; D credential dài hạn; C dành cho workload ngoài AWS.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 61

A factory needs to run a quality-inspection application with single-digit millisecond latency to on-premises robotic equipment. Data must remain on premises for regulatory reasons, but the company wants to use the same AWS APIs, tools, and services (EC2, EBS, ECS) that it uses in the Region. Which solution meets these requirements?

- A. Use Amazon WorkSpaces in the factory.
- B. Deploy AWS Outposts racks in the factory and run the application on Outposts.
- C. Deploy the application in the nearest AWS Local Zone.
- D. Run the application in the nearest AWS Region and connect it with AWS Direct Connect.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

**Outposts** đặt hạ tầng AWS **ngay trong cơ sở của khách hàng**: cùng API/dịch vụ, độ trễ cực thấp tới thiết bị và **dữ liệu ở lại on-prem**. C Local Zone vẫn là hạ tầng của AWS ngoài nhà máy, dữ liệu rời khỏi cơ sở; D độ trễ cao hơn và dữ liệu lên region; A là dịch vụ desktop (⛔ ngoài phạm vi C03), không liên quan.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Question 62

A downstream partner API allows 100 requests per second. When the partner slows down, the company's order processors retry immediately, causing a retry storm that makes the outage longer, and some orders are lost. Which TWO changes will make the system more resilient? (Choose TWO.)

- A. Implement retries with exponential backoff and jitter, with a maximum number of attempts.
- B. Remove timeouts from the HTTP client.
- C. Increase the number of order processors so more requests are sent in parallel.
- D. Retry every failed request immediately without a limit until it succeeds.
- E. Buffer requests in an Amazon SQS queue, control consumer concurrency to stay under the partner limit, and send repeatedly failing messages to a dead-letter queue.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A, E** · D5 – Operational excellence & automation

**Exponential backoff + jitter** giãn và rải đều các lần thử lại, tránh retry storm; **SQS + giới hạn concurrency + DLQ** làm bộ đệm, giữ tốc độ dưới giới hạn đối tác và **không mất đơn**. C, D làm tải tăng thêm; B khiến tiến trình treo, cạn tài nguyên.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 63

A company keeps 80 TB of order history in an Amazon DynamoDB table. Items older than 90 days are read only a few times per month, but they must remain queryable through the same API with single-digit millisecond latency. Storage is the dominant cost of the table. Which solution reduces costs with the LEAST application change?

- A. Change the table class to DynamoDB Standard-Infrequent Access (Standard-IA).
- B. Switch the table from on-demand to provisioned capacity.
- C. Add a DAX cluster in front of the table.
- D. Export old items to Amazon S3 Glacier Deep Archive and delete them from the table.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D3 – Cost-optimized architecture

**Standard-IA table class** giảm mạnh giá lưu trữ (đổi lại phí đọc/ghi cao hơn), vẫn cùng API và hiệu năng — hợp bảng mà **storage chiếm phần lớn chi phí**. D không truy vấn được bằng API cũ, lấy lại mất nhiều giờ; B không giảm phí lưu trữ; C tăng chi phí.

📚 **Ôn lại:** [06-databases](../knowledge/06-databases/README.md)

</details>

---

### Question 64

A company signs firmware images for millions of IoT devices that will remain in the field for 15 years. Security architects require digital signatures that resist attacks by future quantum computers, and the private signing key must never leave a FIPS-validated HSM. Which solution meets these requirements?

- A. Create an AWS KMS asymmetric key with an ML-DSA key spec for signing and verification, and sign firmware images with the KMS Sign API.
- B. Use a symmetric KMS key with GenerateMac.
- C. Generate a key pair with OpenSSL on a build server and store the private key in Secrets Manager.
- D. Create an RSA 2048 key in AWS KMS.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D2 – Security, compliance & governance

**ML-DSA** là thuật toán chữ ký **hậu lượng tử** (FIPS 204) mà **AWS KMS** hỗ trợ cho khóa bất đối xứng; private key không rời HSM của KMS. D RSA không chống lượng tử; C private key rời HSM; B MAC dùng khóa đối xứng, thiết bị không thể xác minh mà không giữ khóa bí mật.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 65

A company runs 120 business applications on .NET Framework on Windows Server. Licensing costs are high, and leadership wants to port the applications to cross-platform .NET running on Linux as quickly as possible, with automated code analysis and transformation rather than manual rewrites. Which AWS service should the company use?

- A. AWS Elastic Disaster Recovery.
- B. AWS Database Migration Service.
- C. AWS Transform for .NET to analyze and modernize the codebases to cross-platform .NET.
- D. AWS Transform MGN (AWS Application Migration Service) to rehost the Windows servers on Amazon EC2.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D4 – Resilience, migration & business continuity

**AWS Transform** dùng agent AI để **phân tích và chuyển đổi mã .NET Framework sang .NET đa nền tảng** chạy Linux, giảm phí license Windows. D chỉ rehost, vẫn trả license Windows; B dành cho database; A dành cho DR.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 66

A company needs to migrate 60 TB from an on-premises NFS server to Amazon EFS, then keep the two in sync nightly for 3 weeks until cutover, transferring only changed files. The company has a 1 Gbps AWS Direct Connect link and wants integrity verification and bandwidth throttling during business hours. Which solution meets these requirements?

- A. Use S3 File Gateway to write the files to EFS.
- B. Copy the files with rsync from an EC2 instance mounted to EFS over the internet.
- C. Deploy an AWS DataSync agent on premises, create a task from the NFS location to the EFS location with a nightly schedule, bandwidth limits, and data verification enabled.
- D. Order an AWS Snowball Edge device every night.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

**DataSync** chuyển NFS → EFS, **chỉ chép phần thay đổi**, có **lịch chạy**, **giới hạn băng thông** và **kiểm tra toàn vẹn**. B tự vận hành, không có các tính năng này; D không phù hợp đồng bộ hằng đêm; A File Gateway ghi vào S3, không phải EFS.

📚 **Ôn lại:** [04-storage](../knowledge/04-storage/README.md)

</details>

---

### Question 67

An operations team running 25 Amazon EKS clusters needs CPU, memory, network, and restart metrics at the cluster, namespace, service, pod, and container levels, with curated dashboards and the ability to alarm on them, without operating Prometheus or Grafana servers. Which solution meets these requirements?

- A. Enable VPC Flow Logs for the cluster VPCs.
- B. Install the Amazon CloudWatch Observability EKS add-on to enable Container Insights with enhanced observability on each cluster.
- C. Enable AWS CloudTrail data events for Amazon EKS.
- D. Run kubectl top on a schedule and write the output to Amazon S3.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D5 – Operational excellence & automation

**Container Insights (enhanced observability)** qua **CloudWatch Observability add-on** thu metric tới cấp container, có dashboard và alarm, không phải vận hành Prometheus. A chỉ có luồng mạng; D tự làm, không có dashboard/alarm; C CloudTrail ghi API call.

📚 **Ôn lại:** [09-monitoring](../knowledge/09-monitoring/README.md)

</details>

---

### Question 68

A web application runs on an Auto Scaling group behind an ALB and keeps user sessions in local memory with sticky sessions. When instances scale in or fail, users are logged out, and scaling is uneven. The team wants a stateless web tier with sub-millisecond session access. Which solution meets these requirements?

- A. Increase the sticky session duration to 7 days.
- B. Store sessions in an S3 bucket and read them on every request.
- C. Store session data in Amazon ElastiCache (Valkey or Redis OSS) with a TTL and disable sticky sessions.
- D. Store sessions on an EBS volume attached to each instance.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: C** · D1 – Architecture design built for the cloud

Đưa **session ra ngoài** (ElastiCache, độ trễ dưới ms, TTL) để web tier **stateless**, scale và thay instance không mất phiên. A không giải quyết mất phiên; D vẫn gắn vào instance; B độ trễ cao.

📚 **Ôn lại:** [05-caching](../knowledge/05-caching/README.md)

</details>

---

### Question 69

A film production crew has 150 TB of raw footage on portable NVMe storage arrays after a shoot in Los Angeles. Editors in another city need the footage in Amazon S3 within the same day. The production office has only a 500 Mbps internet connection. Which solution meets this requirement?

- A. Upload the footage over the office internet connection with S3 multipart upload.
- B. Reserve a time slot at an AWS Data Transfer Terminal in Los Angeles, bring the storage arrays, and upload the data directly to Amazon S3 over the high-speed connection.
- C. Use S3 Transfer Acceleration from the office.
- D. Order AWS Snowball Edge devices and ship them back to AWS.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D4 – Resilience, migration & business continuity

**Data Transfer Terminal** là địa điểm vật lý của AWS: mang thiết bị tới và upload qua đường **tốc độ rất cao**, xong trong vài giờ. A 150 TB qua 500 Mbps mất khoảng **4 tuần**; D vận chuyển mất nhiều ngày; C vẫn bị giới hạn bởi đường truyền 500 Mbps.

📚 **Ôn lại:** [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

</details>

---

### Question 70

Auditors require proof that the organization's CloudTrail logs have not been modified or deleted after delivery, and the log archive must be protected even from administrators of the log archive account for 1 year. Which combination of actions meets these requirements?

- A. Encrypt the logs with SSE-S3 and restrict the bucket policy to the security team.
- B. Enable CloudTrail Insights and send findings to Security Hub.
- C. Enable S3 versioning on the log bucket only.
- D. Enable CloudTrail log file integrity validation on the organization trail, and store the logs in an S3 bucket with Object Lock in compliance mode and a 1-year default retention.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: D** · D2 – Security, compliance & governance

**Log file integrity validation** tạo digest file có chữ ký để **chứng minh log không bị sửa/xóa**; **Object Lock compliance** ngăn cả admin xóa trong thời hạn. C admin vẫn xóa được version; B Insights phát hiện hoạt động bất thường, không bảo vệ log; A admin có thể đổi policy.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 71

A company runs 400 Lambda functions written in Python and Node.js and a fleet of x86 EC2 instances running Java microservices on Amazon Linux. The company wants to reduce compute cost by about 20% with minimal code changes. Which action should a solutions architect recommend first?

- A. Move the Lambda functions to the arm64 architecture and migrate the EC2 instances to equivalent AWS Graviton-based instance types after testing compatibility.
- B. Rewrite the Java microservices in Go.
- C. Move all workloads to Dedicated Instances.
- D. Increase the Lambda memory of every function to 10 GB.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D3 – Cost-optimized architecture

**Graviton (arm64)** cho giá/hiệu năng tốt hơn x86 (Lambda arm64 rẻ hơn ~20% mỗi GB-giây); Python, Node.js, Java thường chạy được **gần như không sửa code**. D tăng chi phí; C đắt hơn; B tốn công lớn.

📚 **Ôn lại:** [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

</details>

---

### Question 72

A credit-risk model deployed on a SageMaker AI real-time endpoint was trained a year ago. Business teams suspect that customer behavior has changed and predictions are becoming less accurate. The ML team wants to be alerted automatically when the statistical distribution of live input data deviates from the training data. Which solution meets this requirement?

- A. Enable data capture on the endpoint and schedule SageMaker Model Monitor data quality monitoring jobs against a baseline created from the training data, with CloudWatch alarms on violations.
- B. Enable AWS X-Ray tracing for the endpoint.
- C. Retrain the model manually every day without monitoring.
- D. Increase the endpoint instance count.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**SageMaker Model Monitor** so sánh dữ liệu thật (qua **data capture**) với **baseline** từ dữ liệu huấn luyện để phát hiện **data drift**, phát metric/alarm CloudWatch. D không liên quan độ chính xác; B chỉ theo dõi độ trễ; C tốn kém và không phát hiện vấn đề.

📚 **Ôn lại:** [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

</details>

---

### Question 73

A company runs an active/passive application in us-east-1 and us-west-2. The application reads database credentials from AWS Secrets Manager with automatic rotation in us-east-1. During a DR test in us-west-2, the application failed because the secret did not exist there. The company wants the secret available in both Regions with the same value after every rotation. Which solution meets this requirement?

- A. Copy the secret value to Parameter Store in us-west-2 with a nightly script.
- B. Configure Secrets Manager replication of the secret to us-west-2 so that the replica secret is updated automatically when the primary secret is rotated.
- C. Create a separate secret in us-west-2 and rotate it independently.
- D. Hardcode the credentials in the DR application configuration.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D2 – Security, compliance & governance

**Secrets Manager replica secret** đồng bộ giá trị sang region khác, tự cập nhật khi secret chính được xoay vòng; có thể **promote** replica khi cần. C hai giá trị khác nhau, không khớp DB; A có độ trễ, tự vận hành; D lộ thông tin.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 74

When Amazon GuardDuty reports a high-severity finding that an EC2 instance is communicating with a known command-and-control server, the security team wants the instance automatically isolated, its EBS volumes snapshotted for forensics, and the incident team notified, within minutes and in a consistent way. Which solution meets these requirements?

- A. Create an EventBridge rule that matches the GuardDuty finding type and severity and starts an AWS Systems Manager Automation runbook that replaces the instance security group with an isolation group, snapshots the volumes, tags the instance, and publishes to an SNS topic.
- B. Terminate the instance immediately with a Lambda function.
- C. Enable GuardDuty Malware Protection only.
- D. Have the security team check GuardDuty findings each morning and act manually.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: A** · D5 – Operational excellence & automation

**EventBridge → SSM Automation runbook** tự động hóa ứng phó nhất quán: **cô lập** bằng security group, **snapshot** để điều tra, gắn tag, thông báo SNS. D chậm; B làm mất bằng chứng forensics; C chỉ quét, không ứng phó.

📚 **Ôn lại:** [02-security](../knowledge/02-security/README.md)

</details>

---

### Question 75

A streaming service must show different content catalogs to users in different countries because of licensing agreements. Users in countries without a license must be routed to a 'not available' site. The DNS-based solution must decide routing by the user's country, not by latency. Which Route 53 configuration meets these requirements?

- A. Use latency-based routing records for each Region.
- B. Use geolocation routing records for each licensed country and a default record that points to the 'not available' site.
- C. Use weighted routing records with equal weights.
- D. Use multivalue answer routing.

<details><summary>▶ Xem đáp án & giải thích</summary>

**Đáp án: B** · D1 – Architecture design built for the cloud

**Geolocation routing** định tuyến theo **vị trí địa lý của người dùng** (quốc gia/châu lục) — phù hợp yêu cầu bản quyền; **default record** bắt các vị trí không khớp. A theo độ trễ, có thể đưa người dùng sang nội dung sai quốc gia; C, D không xét vị trí.

📚 **Ôn lại:** [05-caching](../knowledge/05-caching/README.md)

</details>

---
