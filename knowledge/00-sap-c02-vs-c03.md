# 🔄 So sánh SAP-C02 và SAP-C03 (theo exam guide chính thức)

[⬅ Về mục lục knowledge](README.md)

> Nguồn: exam guide SAP-C03 và trang so sánh C02/C03 của AWS (đọc ngày 09/12/2026). Link ở cuối file.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **SAP-C02** | Phiên bản đề AWS Certified Solutions Architect – Professional dùng **tới 16/11/2026**, 4 domain. |
| **SAP-C03** | Phiên bản đề **từ 17/11/2026**, 5 domain, đưa AI/agentic AI vào phần tính điểm. |
| **Content domain** | Nhóm kiến thức lớn của đề, có **trọng số %** trên phần câu tính điểm. |
| **Task statement** | Nhiệm vụ cụ thể trong một domain (vd 2.3 Multi-account governance), gồm nhiều kỹ năng. |
| **In-scope service** | Dịch vụ AWS **có thể xuất hiện** trong đề. |
| **Out-of-scope service** | Dịch vụ AWS **không được kiểm tra**. Có thể vẫn xuất hiện làm phương án nhiễu. |
| **Compensatory scoring** | Chấm điểm bù trừ: chỉ cần **tổng điểm ≥ 750**, không cần đạt từng domain. |

## 1. Format thi (không đổi)

> 📖 **Định nghĩa:** Format là số câu, dạng câu, thời gian, cách chấm.

| | SAP-C02 | SAP-C03 |
|---|---|---|
| Số câu | 75 (65 tính điểm + 10 không tính) | **Giống** |
| Dạng câu | Chọn 1 (4 lựa chọn) · Chọn nhiều (≥ 2 đúng trong ≥ 5) | **Giống** |
| Điểm đạt | 750/1000, compensatory | **Giống** |
| Thời gian · lệ phí | 180 phút · 300 USD | Giống (theo nguồn bên thứ ba) |
| Trừ điểm sai | Không | **Không** → đừng bỏ trống |

## 2. Domain và trọng số

> 📖 **Định nghĩa:** Trọng số = % của **65 câu tính điểm**.

| SAP-C02 | % | SAP-C03 | % | ≈ câu (/65) | ≈ câu (/75) |
|---|---|---|---|---|---|
| D1 Design Solutions for Organizational Complexity | 26 | **D1 Architecture Design and Implementation Built for the Cloud** | **25** | 16 | 19 |
| D2 Design for New Solutions | 29 | **D2 Security, Compliance, and Governance** | **25** | 16 | 19 |
| D3 Continuous Improvement for Existing Solutions | 25 | **D3 Cost-Optimized Architecture Design** | **15** | 10 | 11 |
| D4 Accelerate Workload Migration and Modernization | 20 | **D4 Resilience, Migration, and Business Continuity** | **15** | 10 | 11 |
| — | — | **D5 Operational Excellence and Automation** | **20** | 13 | 15 |

**Cách hiểu nhanh:**
- C02 chia theo **tình huống** (tổ chức phức tạp, giải pháp mới, cải tiến, migration).
- C03 chia theo **trụ cột** (kiến trúc · bảo mật · chi phí · resilience · vận hành) → gần **Well-Architected**.
- AWS **không ghép 1-1** domain cũ với domain mới; kỹ năng C02 được rải sang cả 5 domain.
- **Bảo mật (25%)** và **vận hành (20%)** nặng hơn trước; **migration** chỉ còn một phần của D4 (15%).

## 3. Task statement của SAP-C03

### Domain 1 – Architecture Design and Implementation Built for the Cloud (25%)

> 📖 **Định nghĩa:** Thiết kế kiến trúc cloud-native, AI, hybrid, mạng và dữ liệu.

| Task | Kỹ năng chính (ví dụ dịch vụ) | Ôn ở |
|---|---|---|
| 1.1 Kiến trúc cloud | Event-driven (EventBridge, SQS FIFO, SNS, Kinesis partition key) · stateless + state ngoài · serverless pipeline (Kinesis, Glue, Athena, Lambda) · **durable workflow (Step Functions, Lambda durable functions)** · event cross-account/region · EKS/ECS/Fargate · **service mesh (VPC Lattice, ECS Service Connect)** · **ECR scan + lifecycle** · auto scaling (Lambda concurrency, HPA, Cluster Autoscaler, Application Auto Scaling) · ingress (ALB, NLB, LB Controller, API GW) · edge (CloudFront Functions, Lambda@Edge) · **WebSocket API** · **multi-tenant** | 03, 05, 07, 08, 13, **16** |
| 1.2 Tích hợp AI/ML | Bedrock multi-account · **agent (AgentCore, Knowledge Bases)** · SageMaker AI endpoint · **RAG** | 14 |
| 1.3 Hybrid | DX + VPN + TGW có failover · DataSync, Storage Gateway, Transfer Family · API GW, Lambda, Amazon MQ (hiện đại hóa legacy) · **hybrid DNS** (Resolver endpoint, split-horizon) · **EKS/ECS Anywhere, Outposts, Local Zones** | 03, 04, 12, 13 |
| 1.4 Network | Peering, PrivateLink · IPAM, subnet · Network Firewall, WAF, GWLB, SG, NACL, Flow Logs · **IPv6/dual-stack** · Route 53 routing, Global Accelerator | 13, **16** |
| 1.5 Data/storage/DB | **Lakehouse (S3, Lake Formation, Redshift Spectrum, Iceberg)** · EMR, Redshift, MSK, AppFlow · chọn DB · Aurora Global DB, DynamoDB global tables · S3/EBS/EFS/FSx · ElastiCache, DAX · **Glue Data Catalog, Lake Formation, Clean Rooms** | 04, 05, 06, 08, **16** |

### Domain 2 – Security, Compliance, and Governance (25%)

> 📖 **Định nghĩa:** Danh tính, mã hóa, quản trị nhiều account, compliance và kiểm soát AI.

| Task | Kỹ năng chính | Ôn ở |
|---|---|---|
| 2.1 Identity | Identity Center, SAML, OIDC, SCIM · **Cognito, OAuth 2.0, EKS Pod Identity** · least privilege (boundary, external ID, session policy, ABAC) · Access Analyzer, endpoint policy, **Verified Access** · **IAM Roles Anywhere** | 01, **16** |
| 2.2 Mã hóa | KMS CMK + rotation · TLS 1.3, ACM, Private CA · CloudHSM · **post-quantum (ML-DSA, ML-KEM)** | 02 |
| 2.3 Multi-account | Organizations, Control Tower, Account Factory · CloudTrail org trail, Config aggregator, GuardDuty, **Security Lake**, Security Hub (kể cả **log gọi model AI**) · RAM · **SCP + RCP** · Config rules, **Security Hub CSPM** · Inspector, Patch Manager | 01, 02, 10, **16** |
| 2.4 Compliance | Bảo vệ dữ liệu · data sovereignty · audit trail (kể cả AI) · **data residency** · **AWS Artifact** · **threat modeling** | 02, **16** |
| 2.5 Responsible AI | **Bedrock Guardrails** · **AgentCore Identity** · con người duyệt bằng **Step Functions** | 14 |

### Domain 3 – Cost-Optimized Architecture Design (15%)

> 📖 **Định nghĩa:** Chọn mô hình giá, giảm chi phí mạng, phân bổ và giảm chi phí storage/DB.

| Task | Kỹ năng chính | Ôn ở |
|---|---|---|
| 3.1 Pricing model | RI, Savings Plans, Spot, On-Demand · Graviton, Step Functions Standard/Express, Lambda · Compute Optimizer, Fargate Spot · **chi phí AI (tier, batching, caching)** | 11, 14, **16** |
| 3.2 Data transfer | CloudFront, **Origin Shield** · VPC endpoint, NAT, thiết kế theo AZ · S3 CRR, global tables · TGW, PrivateLink pricing · **cross-Region inference** | 05, 11, 13, **16** |
| 3.3 Phân bổ chi phí | Tag · Cost Explorer, CUR · tag policy, SCP, Config · **Cost Categories, split cost allocation, theo dõi token Bedrock** · Budgets, Cost Anomaly Detection | 11, **16** |
| 3.4 Storage/DB | S3 Intelligent-Tiering, Lifecycle, Glacier, EFS lifecycle · gp3/gp2/io · DynamoDB capacity mode, RDS RI, Aurora Serverless, **Aurora I/O-Optimized**, **Database Savings Plans** · AWS Backup, **Data Lifecycle Manager** · **chi phí observability** | 04, 06, 11, **16** |

### Domain 4 – Resilience, Migration, and Business Continuity (15%)

> 📖 **Định nghĩa:** Migration, DR và business continuity.

| Task | Kỹ năng chính | Ôn ở |
|---|---|---|
| 4.1 Migration | Discovery, migration wave · **AWS Transform MGN** (tên mới của Application Migration Service), **AWS Transform** · DMS, DataSync · replatform (RDS, Aurora, ECS, Lambda) · refactor (strangler fig) · mainframe | 12, **16** |
| 4.2 DR | RTO/RPO · Elastic DR · **Resilience Hub, SSM runbook** · Route 53, Global Accelerator, **ARC** · **multi-cluster container (EKS, ECS)** | 12, **16** |
| 4.3 Business continuity | AWS Backup cross-account · **FIS**, Route 53 health check · self-healing · **S3 Object Lock, EBS snapshot lock, Backup Vault Lock** · chaos engineering | 12, **16** |

### Domain 5 – Operational Excellence and Automation (20%) · mới hoàn toàn

> 📖 **Định nghĩa:** IaC, CI/CD và DevSecOps, observability, tự động hóa vận hành.

| Task | Kỹ năng chính | Ôn ở |
|---|---|---|
| 5.1 IaC | CloudFormation, CDK · **policy as code (CloudFormation Hooks, CDK aspects, Config, SCP)** · Secrets Manager, Parameter Store · StackSets | 10, **16** |
| 5.2 CI/CD & DevSecOps | CodePipeline, CodeBuild, CodeDeploy, CodeCommit · **Inspector, ECR scan, ký artifact** · pipeline cross-account/region · **Bedrock Evaluations** · blue/green, canary, rolling | 10, 15, **16** |
| 5.3 Observability | CloudWatch, X-Ray, **ADOT** · **Container Insights** · gom log nhiều account · alarm, SNS · **giám sát AI (drift, latency, agent)** · **Synthetics, RUM** · **SLO (Application Signals)** | 09, **16** |
| 5.4 Automation | Health, capacity, Service Quotas · **circuit breaker, rate limit, bulkhead, exponential backoff** · target tracking, predictive scaling · tự phục hồi · **runbook tự động** | 03, 10, **16** |

## 4. Nội dung bị bỏ và gộp

> 📖 **Định nghĩa:** **Removed** = không còn trong blueprint; **Recategorized** = chuyển sang task khác, không giảm mức quan trọng.

**Bỏ khỏi blueprint:** "Application upgrade path", "Delegating to AWS" (C02 2.1), "Migration-tool security" (C02 4.2). AWS lưu ý các ý này **có thể vẫn ngầm xuất hiện** trong kỹ năng khác.

**Gộp đáng chú ý:**

| Từ C02 | Sang C03 |
|---|---|
| 1.4 Organizations, landing zone, logging tập trung, SCP/RCP | **2.3** |
| 1.2 Federation, least privilege, data perimeter | **2.1** |
| 2.6 / 3.3 / 3.5 các ý về chi phí | **3.1 – 3.4** |
| 2.2 / 3.1 Multi-region DR, DR test | **4.2** |
| 3.1 FIS, chaos engineering · 3.2 ransomware | **4.3** |
| 2.1 IaC · 3.2 policy as code, secrets | **5.1** |
| 3.1 Observability · 3.3 SLO · 1.4 log nhiều account | **5.3** |
| 2.4 Auto scaling policy · 3.1 health, capacity | **5.4** |

## 5. Dịch vụ thêm và bớt

> 📖 **Định nghĩa:** Danh sách in-scope chỉ ghi **tên dịch vụ cha**; tính năng con được hiểu là có.

### ➕ Thêm vào in-scope

Amazon Bedrock · Data Lifecycle Manager · **MemoryDB** · **Security Lake** · **Verified Permissions** · VPC Lattice · Application Auto Scaling · CDK · **Clean Rooms** · **Cloud WAN** · CodeCommit · **Cost Categories** · **Data Transfer Terminal** · Distro for OpenTelemetry · Fault Injection Service · Local Zones · Resilience Hub · **AWS Transform** · **Verified Access** · Reserved Instances

### ⛔ Bỏ khỏi in-scope

| Nhóm | Dịch vụ |
|---|---|
| Cả nhóm | **Toàn bộ IoT** · End User Computing (**WorkSpaces, AppStream 2.0**) · Media (Elastic Transcoder, **Kinesis Video Streams**) |
| AI riêng lẻ (thay bằng Bedrock & SageMaker AI) | Comprehend, Fraud Detector, Kendra, Lex, Personalize, Polly, Rekognition, Textract, Transcribe, Translate |
| Lẻ | CodeGuru, Lightsail, Managed Blockchain, **Pinpoint**, **SES**, Amplify, App Runner, **AWS Batch**, CodeArtifact, **Data Exchange**, **Device Farm**, **Health Dashboard**, License Manager, Proton, **Service Catalog**, **Wavelength** |

**Mới bị đưa vào out-of-scope:** Braket, Comprehend Medical, IVS, Lightsail, RDS Custom for Oracle, Transcribe Medical, DeepComposer, DeepRacer, Elemental MediaConvert, MediaLive, Ground Station.

> 💡 Dịch vụ ngoài phạm vi vẫn có thể xuất hiện làm **phương án nhiễu**. Biết sơ qua là đủ, không cần học sâu.

## 6. Cách đánh dấu trong bộ tài liệu này

> 📖 **Định nghĩa:** Ký hiệu dùng trong `knowledge/` để biết mức ưu tiên.

| Ký hiệu | Ý nghĩa |
|---|---|
| 🆕 | Nội dung mới/bổ sung ngoài slide v38, liên quan C03 |
| ⛔ | **Ngoài phạm vi C03** – giữ lại để tham khảo, ưu tiên thấp |
| Section **16** | Bổ sung các mục C03 mà slide v38 chưa có |

## 7. Tip nhớ nhanh

- **"25-25-15-15-20"** → Kiến trúc 25 · Bảo mật 25 · Chi phí 15 · Resilience 15 · Vận hành 20.
- C03 = **"Well-Architected + AI"**: mỗi domain có ít nhất một ý về AI (1.2, 2.5, 3.1/3.2, 5.2/5.3).
- Thấy WorkSpaces, IoT, SES, Pinpoint, Service Catalog, Batch trong đáp án → thường là **phương án nhiễu**.
- Migration giảm trọng số nhưng **DR + resilience (FIS, Resilience Hub, ARC, lock chống ransomware)** tăng.

## Nguồn

- [Exam guide SAP-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html)
- [So sánh SAP-C02 và SAP-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-comparison.html)
- [In-scope / out-of-scope services](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/sap-03-in-scope-services.html)
- Task statement từng domain: [D1](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain1.html) · [D2](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain2.html) · [D3](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain3.html) · [D4](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain4.html) · [D5](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03-domain5.html)
