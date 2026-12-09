# ✅ Đáp án & giải thích – Mock Exam SAP-C03

[⬅ Về README mock exam](README.md) · [Đề thi](DE-THI.md) · [Phiếu trả lời](PHIEU-TRA-LOI.md)

> ⚠️ Chỉ mở sau khi làm xong toàn bộ đề.

## 1. Bảng đáp án nhanh

| Câu | Đáp án | Domain | Câu | Đáp án | Domain | Câu | Đáp án | Domain |
|---|---|---|---|---|---|---|---|---|
| 1 | **B** | D2 | 26 | **D** | D5 | 51 | **D** | D2 |
| 2 | **C** | D1 | 27 | **A** | D2 | 52 | **A** | D5 |
| 3 | **C** | D4 | 28 | **C** | D4 | 53 | **B** | D1 |
| 4 | **B, C** | D3 | 29 | **B** | D1 | 54 | **C** | D3 |
| 5 | **A** | D2 | 30 | **A** | D3 | 55 | **A** | D2 |
| 6 | **B** | D1 | 31 | **B** | D2 | 56 | **C** | D1 |
| 7 | **D** | D2 | 32 | **C** | D5 | 57 | **D** | D1 |
| 8 | **B** | D4 | 33 | **A** | D1 | 58 | **B** | D2 |
| 9 | **A** | D5 | 34 | **D** | D4 | 59 | **A** | D5 |
| 10 | **C** | D1 | 35 | **B** | D3 | 60 | **C** | D2 |
| 11 | **B** | D3 | 36 | **C** | D2 | 61 | **B** | D4 |
| 12 | **A** | D2 | 37 | **A** | D1 | 62 | **D** | D5 |
| 13 | **A, C** | D4 | 38 | **B** | D5 | 63 | **A** | D2 |
| 14 | **D** | D1 | 39 | **C** | D4 | 64 | **C** | D1 |
| 15 | **B** | D5 | 40 | **B** | D5 | 65 | **B** | D5 |
| 16 | **C** | D2 | 41 | **A** | D3 | 66 | **A** | D1 |
| 17 | **A** | D1 | 42 | **A, C** | D2 | 67 | **D** | D4 |
| 18 | **C** | D3 | 43 | **D** | D4 | 68 | **B** | D2 |
| 19 | **B** | D4 | 44 | **C** | D2 | 69 | **C** | D3 |
| 20 | **A** | D5 | 45 | **B** | D1 | 70 | **A** | D5 |
| 21 | **D** | D1 | 46 | **A** | D2 | 71 | **C** | D1 |
| 22 | **B** | D2 | 47 | **D** | D3 | 72 | **B** | D5 |
| 23 | **A** | D1 | 48 | **A** | D4 | 73 | **D** | D2 |
| 24 | **C** | D3 | 49 | **C** | D1 | 74 | **A** | D3 |
| 25 | **B** | D1 | 50 | **B** | D5 | 75 | **B** | D5 |

**Domain:** **D1** Architecture design built for the cloud · **D2** Security, compliance & governance · **D3** Cost-optimized architecture · **D4** Resilience, migration & business continuity · **D5** Operational excellence & automation

## 2. Chấm điểm theo domain

| Domain | Số câu | Số câu đúng của bạn | Tỷ lệ |
|---|---|---|---|
| D1 – Architecture design built for the cloud (25%) | 19 |  |  |
| D2 – Security, compliance & governance (25%) | 19 |  |  |
| D3 – Cost-optimized architecture (15%) | 11 |  |  |
| D4 – Resilience, migration & business continuity (15%) | 11 |  |  |
| D5 – Operational excellence & automation (20%) | 15 |  |  |
| **Tổng** | **75** |  |  |

| Tỷ lệ đúng | Đánh giá |
|---|---|
| **≥ 75%** (≥ 57 câu) | Sẵn sàng thi |
| **65–74%** (49–56 câu) | Gần đạt – ôn lại domain yếu nhất, làm thêm 1 đề |
| **< 65%** (≤ 48 câu) | Chưa sẵn sàng – quay lại TONG-KET và ON-TAP của các section liên quan |

> Điểm thật của AWS là thang scaled 100–1000 (đạt 750) và có câu không tính điểm, nên tỷ lệ trên chỉ để tham khảo.

## 3. Giải thích từng câu

### Câu 1 — Đáp án: **B** · D2

SCP gắn ở Root áp cho mọi account thành viên, **kể cả root user**, chỉ một chỗ cấu hình; dùng `ArnNotLike aws:PrincipalARN` để loại trừ role SecurityAdmin. A vận hành nặng và root user không bị IAM policy chặn; C chỉ phát hiện sau khi xảy ra; D không áp cho root user và không quản lý tập trung.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 2 — Đáp án: **C** · D1

VPC Lattice kết nối service ở nhiều VPC/account, **chấp nhận CIDR trùng**, hỗ trợ EC2/ECS/Lambda và **auth policy IAM**. A, B không chạy được khi CIDR trùng (peering/TGW cần CIDR không trùng); D làm được nhưng phải tạo NLB + endpoint cho từng service, không có phân quyền IAM service-to-service → nhiều vận hành.

📚 Ôn lại: [13-vpc](../knowledge/13-vpc/README.md)

### Câu 3 — Đáp án: **C** · D4

Cùng engine (MySQL → Aurora MySQL) nên **không cần SCT**; DMS **full load + CDC** giữ nguồn chạy và chỉ cần downtime lúc cutover. A downtime dài; B không giữ đồng bộ thay đổi; D thừa SCT và full load một lần không đáp ứng downtime vài phút.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 4 — Đáp án: **B, C** · D3

Job chỉ chạy 4 giờ → **transient cluster** bỏ chi phí 20 giờ rảnh, dữ liệu trên S3 (EMRFS) nên không mất khi tắt; **task node Spot** qua instance fleet rẻ mà không mất dữ liệu (task node không lưu HDFS). A vẫn trả cho thời gian rảnh; D sai vì HDFS mất khi tắt cluster; E rủi ro vì mất master là mất cả cluster.

📚 Ôn lại: [08-data-engineering](../knowledge/08-data-engineering/README.md)

### Câu 5 — Đáp án: **A** · D2

**Access Analyzer policy generation** đọc CloudTrail (tối đa 90 ngày) và sinh policy theo API thực sự đã gọi. B chỉ cho biết service dùng lần cuối, phải viết tay; C, D không cho biết API đã gọi.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 6 — Đáp án: **B** · D1

Dữ liệu đổi hằng ngày + cần trích dẫn → **RAG bằng Bedrock Knowledge Bases** (có connector S3, SharePoint, sync định kỳ); **Guardrails sensitive information filter** che PII trong output. A fine-tune không cập nhật kịp và không có citation; C, D nhiều vận hành hoặc không phù hợp.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 7 — Đáp án: **D** · D2

**Multi-Region key** có cùng key material ở nhiều region → giải mã tại chỗ, không gọi cross-region; phù hợp Global Tables + client-side encryption. A không dùng cho client-side và key khác nhau mỗi region; B phức tạp, sai thiết kế; C không liên quan DynamoDB.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 8 — Đáp án: **B** · D4

RPO 15 phút/RTO 1 giờ + chi phí thấp → **Pilot Light**: DB luôn replicate (Aurora Global, lag < 1s), app tier dựng bằng IaC khi sự cố. A RPO 24 giờ không đạt; C quá đắt; D không bảo vệ khi mất cả region.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 9 — Đáp án: **A** · D5

**Patch Manager** với patch group (tag), maintenance window riêng, `AWS-RunPatchBaseline` và báo cáo compliance là cách managed cho cả Windows và Linux. B, C vận hành nặng; D Inspector chỉ phát hiện lỗ hổng, không vá.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 10 — Đáp án: **C** · D1

API Gateway giới hạn payload **10 MB** và timeout ~29 giây → dùng **pre-signed URL** (multipart) để client upload thẳng lên S3. A không vượt được giới hạn payload; B, D không giải quyết giới hạn kích thước.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 11 — Đáp án: **B** · D3

**Requester Pays**: người tải trả phí request và data transfer, chủ bucket vẫn trả phí lưu trữ. A, D chủ bucket vẫn trả phí transfer; C nhân bản dữ liệu 300 TB rất tốn kém.

📚 Ôn lại: [11-cost-control](../knowledge/11-cost-control/README.md)

### Câu 12 — Đáp án: **A** · D2

Bên thứ 3 + nhiều account → role có điều kiện **`sts:ExternalId`** (chống confused deputy), triển khai hàng loạt bằng **StackSets**. B dùng credential dài hạn; C thiếu External ID; D IP không chống được confused deputy.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 13 — Đáp án: **A, C** · D4

**Agentless Collector** thu thập inventory/hiệu năng VMware không cần agent; **MGN** replicate liên tục và cutover với downtime thấp. B chỉ xây business case; D, E không phải công cụ rehost server.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 14 — Đáp án: **D** · D1

**DAX** cache item ở mức micro giây, API tương thích DynamoDB nên **gần như không sửa code**, giải quyết hot key. A tốn kém, không giải quyết hot partition; B phải sửa code nhiều; C không giảm tải đọc trên cùng item.

📚 Ôn lại: [06-databases](../knowledge/06-databases/README.md)

### Câu 15 — Đáp án: **B** · D5

**Subscription filter → cross-account log destination → Firehose → S3** cho near real-time về bucket trung tâm. A export có thể trễ tới 12 giờ; C cho phép xem nhưng không đưa log vào S3 cho SIEM; D không liên quan log ứng dụng.

📚 Ôn lại: [09-monitoring](../knowledge/09-monitoring/README.md)

### Câu 16 — Đáp án: **C** · D2

**`aws:SourceVpce`** trong bucket policy là cách chặn mọi truy cập không đi qua endpoint cụ thể. B sai vì `aws:SourceIp` không áp dụng cho traffic qua VPC endpoint; A, D không chặn truy cập từ nơi khác (console, Internet).

📚 Ôn lại: [13-vpc](../knowledge/13-vpc/README.md)

### Câu 17 — Đáp án: **A** · D1

Mô hình hybrid DNS chuẩn: **inbound endpoint** cho on-prem hỏi vào AWS, **outbound endpoint + forwarding rule** cho VPC hỏi ra on-prem, **chia sẻ rule qua RAM** để quản lý tập trung. B, C nhiều vận hành; D làm lộ record nội bộ.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 18 — Đáp án: **C** · D3

**Compute Savings Plan** áp cho EC2, **Fargate, Lambda**, đổi được family và **region**. A, B bị khóa vào EC2/family/region; D Spot không phù hợp cho mọi workload và không phải cam kết.

📚 Ôn lại: [11-cost-control](../knowledge/11-cost-control/README.md)

### Câu 19 — Đáp án: **B** · D4

**FIS** thực thi thí nghiệm gây lỗi có **stop condition** bằng CloudWatch Alarm. A thủ công, rủi ro, không tự dừng; C đánh giá nhưng không tự gây lỗi; D không phải chaos engineering.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 20 — Đáp án: **A** · D5

**CodeDeploy** dịch chuyển traffic qua **Lambda alias** với cấu hình canary và rollback theo **CloudWatch Alarm**. B Route 53 không chia traffic giữa version Lambda; C, D không có rollback tự động.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 21 — Đáp án: **D** · D1

**SNS fan-out → SQS** cho mỗi consumer: độc lập, retry, bền vững khi consumer tạm ngừng; **filter policy** cho queue email. A các consumer tranh nhau message; B ghép chặt, lỗi dây chuyền; C một shard giới hạn throughput và không lọc theo subscriber.

📚 Ôn lại: [07-service-communication](../knowledge/07-service-communication/README.md)

### Câu 22 — Đáp án: **B** · D2

Đọc object là **data event**; CloudTrail mặc định chỉ ghi management event → bật **S3 data events**. A không ghi `GetObject`; C không có danh tính người gọi; D chỉ là thống kê.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 23 — Đáp án: **A** · D1

**S3 File Gateway (SMB + AD)** giữ giao thức file share quen thuộc, cache cục bộ, dữ liệu trên S3, lifecycle sang Glacier. B là block iSCSI; C là băng từ ảo; D chỉ đồng bộ, người dùng không truy cập file share trên S3. (C03 xếp đồng bộ dữ liệu hybrid vào task 1.3.)

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 24 — Đáp án: **C** · D3

**Compute Optimizer** gợi ý right-size bằng ML; metric **bộ nhớ cần CloudWatch Agent**. A, B chủ yếu theo CPU; D không gợi ý kích thước.

📚 Ôn lại: [11-cost-control](../knowledge/11-cost-control/README.md)

### Câu 25 — Đáp án: **B** · D1

Nhiều consumer + **replay** + thứ tự theo user → **Kinesis Data Streams** (partition key userId, retention 7 ngày, enhanced fan-out cho độ trễ thấp). A Firehose không lưu/replay; C SQS FIFO một message chỉ một consumer xử lý; D SNS không lưu để replay.

📚 Ôn lại: [08-data-engineering](../knowledge/08-data-engineering/README.md)

### Câu 26 — Đáp án: **D** · D5

**Control Tower** dựng landing zone, guardrail, logging tập trung, tích hợp IAM Identity Center; **Account Factory/AFT** tạo account theo baseline. A, C tự xây, nhiều công sức; B chỉ phân phối template.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 27 — Đáp án: **A** · D2

**Secrets Manager managed rotation** cho RDS + ECS inject secret qua `secrets` trong task definition. B phải tự viết rotation; C vi phạm yêu cầu; D token IAM chỉ có hiệu lực 15 phút và không phải cơ chế "30 ngày".

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 28 — Đáp án: **C** · D4

**Aurora Global Database**: đọc ở region phụ, lag < 1 giây, promote region phụ với **RTO < 1 phút**. A chỉ trong một region; B không phải PostgreSQL; D RPO tới 1 giờ.

📚 Ôn lại: [06-databases](../knowledge/06-databases/README.md)

### Câu 29 — Đáp án: **B** · D1

Luồng **xác định trước**, chờ người duyệt tới 7 ngày, cần audit → **Standard workflow** (chạy tới 1 năm) + **task token**. A agent tự quyết, khó audit/kiểm soát; C Express tối đa 5 phút; D khó theo dõi và quản lý trạng thái.

📚 Ôn lại: [07-service-communication](../knowledge/07-service-communication/README.md)

### Câu 30 — Đáp án: **A** · D3

Theo mẫu truy cập: IA sau 30 ngày, Glacier Flexible sau 90 ngày, **Deep Archive sau 1 năm** (lấy lại 12–48 giờ, rẻ nhất), xóa sau 7 năm. B không tối ưu; C One Zone-IA rủi ro và sai mẫu truy cập; D Deep Archive ngay từ đầu làm truy cập 30 ngày đầu rất đắt và chậm.

📚 Ôn lại: [11-cost-control](../knowledge/11-cost-control/README.md)

### Câu 31 — Đáp án: **B** · D2

"Ngăn chặn" ở mọi account → **SCP** với điều kiện **`ec2:Encrypted = false`**. A chỉ phát hiện sau khi tạo; C, D không liên quan.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 32 — Đáp án: **C** · D5

**Session Manager** không cần port 22/bastion, log phiên vào S3/CloudWatch; instance không có Internet nên cần **VPC endpoint ssm, ssmmessages, ec2messages**. A cần đường mạng và port 22; B vẫn dùng bastion; D không giải quyết shell và log lệnh.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 33 — Đáp án: **A** · D1

**Global Accelerator**: 2 IP Anycast tĩnh, hỗ trợ **UDP**, failover region **< 1 phút**, không phụ thuộc DNS cache. B phụ thuộc TTL/cache; C CloudFront không phục vụ UDP game; D nhiều IP, không failover toàn cầu.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 34 — Đáp án: **D** · D4

**AWS Backup cross-account copy** sang account cô lập + **Vault Lock compliance mode** (kể cả root không xóa/rút ngắn được). A, C không chống xóa; B SCP không áp cho management account và có thể bị gỡ.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 35 — Đáp án: **B** · D3

**Gateway endpoint** cho S3 và DynamoDB **miễn phí**, traffic không qua NAT Gateway → hết phí data processing. A vẫn tốn và kém HA; C giảm bảo mật; D không liên quan.

📚 Ôn lại: [13-vpc](../knowledge/13-vpc/README.md)

### Câu 36 — Đáp án: **C** · D2

**RCP** đặt giới hạn tối đa **trên resource** cho toàn org, chặn principal ngoài org kể cả khi bucket policy cho phép `*`. A không chặn principal của account khác được cấp quyền; B phản ứng thủ công; D không chặn policy đã có và cản trở vận hành.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 37 — Đáp án: **A** · D1

**ECS Service Connect**: discovery bằng tên ngắn, proxy managed có retry/timeout, metric theo service trong ECS. B App Mesh đang bị AWS ngừng hỗ trợ và phải vận hành sidecar; C, D nhiều vận hành hoặc thiếu retry/metric.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 38 — Đáp án: **B** · D5

**Config rule + auto remediation SSM Automation**, triển khai toàn org bằng **conformance pack**. A drift chỉ phát hiện, không sửa, và chỉ với tài nguyên của stack; C, D không phải công cụ tuân thủ cấu hình.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 39 — Đáp án: **C** · D4

2 PB qua 500 Mbps mất **hơn 1 năm** → **Snowball Edge** (nhiều thiết bị), import vào S3 rồi **lifecycle** sang Deep Archive (Snowball không import thẳng vào Glacier). A, B quá chậm; D lắp đặt mất nhiều tuần – tháng và vẫn tốn thời gian chuyển.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 40 — Đáp án: **B** · D5

**CloudFormation Hooks** chạy **trước khi** CloudFormation tạo/sửa tài nguyên và làm stack thất bại nếu vi phạm (policy as code, proactive); StackSets triển khai hook cho toàn Organization. A, C chỉ **phát hiện/sửa sau** khi tài nguyên đã tồn tại (và mã hóa storage không bật được tại chỗ); D không tự động, dễ sót.

📚 Ôn lại: [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

### Câu 41 — Đáp án: **A** · D3

**Budget Actions** áp **SCP** (hoặc IAM policy) tự động khi vượt ngưỡng + thông báo. B tự viết, rủi ro xóa nhầm; C chỉ cảnh báo; D không thực thi.

📚 Ôn lại: [11-cost-control](../knowledge/11-cost-control/README.md)

### Câu 42 — Đáp án: **A, C** · D2

**Custom header bí mật** + listener rule (hoặc WAF) trên ALB, kết hợp **managed prefix list origin-facing của CloudFront** trong Security Group. B danh sách IP thay đổi, nhập tay dễ sai; D, E không ngăn truy cập trực tiếp.

📚 Ôn lại: [05-caching](../knowledge/05-caching/README.md)

### Câu 43 — Đáp án: **D** · D4

Khác engine + có stored procedure → **SCT/DMS Schema Conversion** chuyển schema và code, **DMS full load + CDC** cho dữ liệu. A thiếu chuyển schema; B Data Pump chỉ dùng cho Oracle → Oracle; C không giữ đồng bộ.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 44 — Đáp án: **C** · D2

**Security Hub** gom finding từ GuardDuty, Inspector, Macie; standard **CIS** chạy bằng **Config**; **delegated admin** cho toàn org. A không có finding bảo mật; B dùng để điều tra; D không gom finding các dịch vụ này.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 45 — Đáp án: **B** · D1

**Timestream**: time series serverless, **memory store** cho dữ liệu gần đây, **magnetic store** rẻ cho dữ liệu cũ, truy vấn SQL. A, D không serverless và không tối ưu time series; C không phải time series.

📚 Ôn lại: [08-data-engineering](../knowledge/08-data-engineering/README.md)

### Câu 46 — Đáp án: **A** · D2

**Identity Center + Entra ID (SAML + SCIM)** đồng bộ user/group; **attributes for access control** biến `department` thành session tag cho **ABAC**. B quản lý từng account; C dành cho ứng dụng khách hàng; D AD Connector dành cho AD on-prem.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 47 — Đáp án: **D** · D3

Capacity provider strategy: **base 10 task FARGATE** (ổn định), phần tăng thêm **FARGATE_SPOT** (rẻ). A sai mô hình; B nền tảng không ổn định; C cam kết cho đỉnh 60 task là lãng phí.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 48 — Đáp án: **A** · D4

**Elastic Disaster Recovery**: replicate block liên tục (RPO giây), failover vài phút, staging chi phí thấp, **có failback**. B dùng cho migration; C RPO 1 giờ, RTO dài; D không đáp ứng.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 49 — Đáp án: **C** · D1

**Lake Formation**: data filter cấp **cột/hàng**, chia sẻ **cross-account không copy dữ liệu**, áp quyền cho Athena. A không lọc cột/hàng; B copy dữ liệu; D IAM trên catalog không lọc cột/hàng.

📚 Ôn lại: [08-data-engineering](../knowledge/08-data-engineering/README.md)

### Câu 50 — Đáp án: **B** · D5

Pipeline cross-account cần: **role ở account đích** cho Tooling assume, **customer managed KMS key** có key policy cho role đích, **bucket policy** artifact cho phép đọc. A `aws/s3` không chia sẻ cross-account; C, D sai mô hình.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 51 — Đáp án: **D** · D2

**CloudHSM** single-tenant, private key không rời HSM, hỗ trợ **SSL/TLS offload** cho NGINX/Apache. A, C dùng ACM (không phải HSM độc quyền của bạn); B KMS không làm TLS offload cho web server.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 52 — Đáp án: **A** · D5

**Application Signals** tự thu SLI (latency, lỗi, khả dụng) từ request thật, có **service map**, quản lý **SLO** và alarm **burn rate**, auto-instrument nên ít công. B chỉ đo request giả lập, không phản ánh toàn bộ traffic; C tự làm, tốn công; D đo phía trình duyệt, không phải SLO từng service backend.

📚 Ôn lại: [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

### Câu 53 — Đáp án: **B** · D1

**Usage plans + API keys** cấu hình **throttle** và **quota** theo từng gói khách hàng. A tự xây; C theo IP chứ không theo khách hàng; D nhân đôi vận hành.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 54 — Đáp án: **C** · D3

Athena tính phí theo dữ liệu quét → **Parquet (dạng cột) + file lớn + partition + lọc partition** giảm mạnh. A đắt hơn cho phân tích ad-hoc; B ZIP không tách được (splittable); D không giảm lượng quét.

📚 Ôn lại: [08-data-engineering](../knowledge/08-data-engineering/README.md)

### Câu 55 — Đáp án: **A** · D2

Thực thi tập trung bằng **policy**: giới hạn resource ARN model được phép và điều kiện **`bedrock:GuardrailIdentifier`**. B, C không thực thi; D WAF không đặt trước Bedrock API.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 56 — Đáp án: **C** · D1

**Site-to-Site VPN backup** qua Internet là dự phòng rẻ, **BGP** tự chuyển route khi DX lỗi. A đắt hơn và cùng location vẫn chung điểm lỗi; B, D không phải kết nối on-prem site-to-site. (C03 xếp hybrid connectivity có failover vào task 1.3.)

📚 Ôn lại: [13-vpc](../knowledge/13-vpc/README.md)

### Câu 57 — Đáp án: **D** · D1

**MSK Serverless**: Kafka API, không quản lý capacity broker. A không phải Kafka API; B tự vận hành; C là ActiveMQ/RabbitMQ.

📚 Ôn lại: [08-data-engineering](../knowledge/08-data-engineering/README.md)

### Câu 58 — Đáp án: **B** · D2

**Macie** phát hiện dữ liệu nhạy cảm trong S3; **delegated admin** + **automated sensitive data discovery** cho toàn org; finding qua EventBridge. A phát hiện mối đe dọa; C quét lỗ hổng; D chỉ kiểm tra public.

📚 Ôn lại: [15-other-services](../knowledge/15-other-services/README.md)

### Câu 59 — Đáp án: **A** · D5

**Cross-account subscription → Firehose → S3** gom gần real-time, lưu lâu dài rẻ nhờ **S3 lifecycle**, truy vấn bằng **Athena**. B lưu 7 năm trong CloudWatch Logs rất đắt; C không gần real-time và export task bị giới hạn đồng thời; D chỉ chứa sự kiện API, không phải log ứng dụng.

📚 Ôn lại: [09-monitoring/02-cloudwatch-logs](../knowledge/09-monitoring/02-cloudwatch-logs.md)

### Câu 60 — Đáp án: **C** · D2

**Detective** dựng behavior graph từ CloudTrail, VPC Flow Logs, GuardDuty để **điều tra root cause** trực quan. A quét lỗ hổng; B theo dõi cấu hình; D best practice.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 61 — Đáp án: **B** · D4

**Origin group** (primary + secondary) với bucket ở region khác được **CRR** → CloudFront tự failover theo mã lỗi. A chỉ phục vụ được nội dung đã cache; C S3 website endpoint không có health check tốt và mất tính năng CloudFront; D không giúp khi region lỗi.

📚 Ôn lại: [05-caching](../knowledge/05-caching/README.md)

### Câu 62 — Đáp án: **D** · D5

Đây là **controlled remediation**: SSM có sẵn **rate control** (MaxConcurrency) và **ngưỡng lỗi** (MaxErrors) để dừng khi có sự cố; EventBridge tự kích hoạt runbook. A không có giới hạn an toàn và cần mở SSH; B gây gián đoạn toàn bộ; C vi phạm yêu cầu 10%/3%.

📚 Ôn lại: [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

### Câu 63 — Đáp án: **A** · D2

**Object Lock compliance mode**: không ai (kể cả root) xóa hay rút ngắn retention. B governance cho phép user có quyền đặc biệt bỏ qua; C, D có thể bị gỡ bởi admin/root.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 64 — Đáp án: **C** · D1

**FSx for Windows File Server**: SMB, NTFS ACL, AD, **Multi-AZ**, **HDD** rẻ cho tài liệu văn phòng. A EFS không hỗ trợ SMB/Windows; B Lustre cho HPC; D tự quản lý, HA phức tạp. (C03 xếp chọn storage theo access pattern vào task 1.5.)

📚 Ôn lại: [04-storage](../knowledge/04-storage/README.md)

### Câu 65 — Đáp án: **B** · D5

**Lifecycle hook** giữ instance ở Terminating:Wait, **EventBridge** kích hoạt **SSM** chạy script, sau đó complete action. A user data chạy lúc khởi động; C, D sai cơ chế.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 66 — Đáp án: **A** · D1

Lambda trong VPC **không có IP public** → ra Internet qua **NAT Gateway có EIP** cố định. B không gán EIP cho Lambda được và public subnet không cho Lambda ra Internet; C, D không áp dụng.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 67 — Đáp án: **D** · D4

**Resilience Hub** đánh giá ứng dụng theo **resiliency policy (RTO/RPO)**, đưa khuyến nghị, đề xuất alarm/SOP/thí nghiệm, tích hợp CI/CD. A không đo RTO/RPO; B thực thi thí nghiệm chứ không đánh giá chính sách; C quét lỗ hổng.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 68 — Đáp án: **B** · D2

**WAF**: managed rule SQLi, **Bot Control**, **rate-based rule** gắn trên ALB. A SG không có Deny; C Shield Standard chống DDoS L3/L4; D Network Firewall không phải WAF lớp HTTP chuyên dụng cho ứng dụng.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 69 — Đáp án: **C** · D3

**Tag Policy** chuẩn hóa giá trị, **SCP + Null condition** bắt buộc có tag, **Cost Allocation Tag** để báo cáo chi phí. A thủ công; B không theo team; D không đảm bảo gắn tag.

📚 Ôn lại: [11-cost-control](../knowledge/11-cost-control/README.md)

### Câu 70 — Đáp án: **A** · D5

**EventBridge Archive & Replay** phát lại sự kiện trong khoảng thời gian chọn. B CloudTrail không chứa custom event; C sai vì đã bật archive; D không có DLQ trong kịch bản.

📚 Ôn lại: [09-monitoring](../knowledge/09-monitoring/README.md)

### Câu 71 — Đáp án: **C** · D1

**AgentCore** cung cấp **Runtime** (phiên cô lập, serverless), **Memory**, **Gateway** (API → tool MCP), **Identity** (OAuth), **Observability** cho agent dùng framework bất kỳ. A tự xây; B là chatbot intent; D chỉ host model.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 72 — Đáp án: **B** · D5

DevSecOps: **quét trong pipeline** (Inspector) chặn image lỗi trước khi deploy, **ký artifact** (Signer) và **kiểm tra chữ ký khi chạy** bảo đảm nguồn gốc. A không chặn và quá chậm; C tag immutability không chứng minh nguồn gốc (và `latest` không nên immutable); D phát hiện hành vi lúc chạy, không ngăn CVE trước deploy.

📚 Ôn lại: [16-c03-bo-sung/08-ops-devsecops-observability-c03](../knowledge/16-c03-bo-sung/08-ops-devsecops-observability-c03.md)

### Câu 73 — Đáp án: **D** · D2

**Network Firewall** trong **inspection VPC** + **TGW**: lọc **domain allow list** (stateful), có **IPS**, quản lý tập trung. A IP của domain thay đổi; B NACL không lọc domain; C DNS Firewall không kiểm tra traffic và không phải IPS.

📚 Ôn lại: [13-vpc](../knowledge/13-vpc/README.md)

### Câu 74 — Đáp án: **A** · D3

**Intelligent-Tiering** tự chuyển tier theo truy cập, **không phí truy xuất**, có Archive tier tùy chọn. B, C, D có phí truy xuất và không thích ứng mẫu truy cập.

📚 Ôn lại: [04-storage](../knowledge/04-storage/README.md)

### Câu 75 — Đáp án: **B** · D5

**CloudWatch cross-account observability** liên kết source account với monitoring account để xem **metric, log, trace** và tạo dashboard/alarm tập trung. A chỉ log và không real-time; C, D không phải công cụ observability.

📚 Ôn lại: [09-monitoring](../knowledge/09-monitoring/README.md)
