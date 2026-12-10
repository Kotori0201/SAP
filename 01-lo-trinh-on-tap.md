# Lộ trình ôn tập kiến thức SAP-C03 (bản sửa 10/12/2026)

> **Thời gian học:** Thứ 2–6: 1h/ngày · Thứ 7 & Chủ nhật: **4h/ngày** → **13h/tuần**
> **Không bao gồm thời gian thi thử** — xem lịch riêng ở [`02-lich-thi-thu.md`](02-lich-thi-thu.md).
> **Thời gian:** 11/12/2026 → 29/01/2027 (~90h)
> **Ngày thi:** 🎯 **Phương án A: T7 30/01/2027** (trước Tết Nguyên Đán 06/02/2027) · **Phương án B: 20–27/02/2027** (sau Tết, vẫn trước tháng 3)
> **Trọng số SAP-C03 (chính thức):** D1 Kiến trúc 25% · D2 Bảo mật 25% · D3 Chi phí 15% · D4 Resilience/Migration 15% · D5 Vận hành 20% — xem [`knowledge/00-sap-c02-vs-c03.md`](knowledge/00-sap-c02-vs-c03.md)
> **Ưu tiên:** bài có nhãn **⛔** (WorkSpaces, IoT, SES, Pinpoint, Service Catalog, Batch, Data Exchange, AI riêng lẻ…) đã ra khỏi phạm vi C03 → xem 2x hoặc bỏ qua; dồn giờ cho [`knowledge/16-c03-bo-sung/`](knowledge/16-c03-bo-sung/).

## Tiến độ

- [x] **Phần 01 – Identity & Federation** (hoàn thành trước 10/12)
- [ ] Phần 02 → 16 theo lịch bên dưới

## Nguồn học chính

| Nguồn | Dùng cho |
|---|---|
| Udemy – *Ultimate AWS Certified Solutions Architect Professional* (Stephane Maarek) | Kiến thức cốt lõi (khóa viết cho SAP-C02, slide-based, không hands-on) |
| [`knowledge/`](knowledge/) trong repo | Ghi chú theo section: định nghĩa, TONG-KET, 20 câu ON-TAP |
| [Exam guide SAP-C03](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html) | Danh sách task & dịch vụ in-scope |
| AWS Docs / FAQ / Skill Builder | Các chủ đề **mới của C03** (section 16) |

## Phân bổ giờ học

| Hạng mục | Thời gian | Giờ |
|---|---|---|
| Kiến thức phần 02–16 (video + ghi chú + ON-TAP) | 11/12 → 17/01 (tuần 1–6) | ~73h |
| Đào sâu domain yếu, lab, whitepaper | 18/01 → 24/01 (tuần 7) | ~13h |
| Tổng ôn trước thi | 25/01 → 29/01 (tuần 8) | ~5h |

## Khung tuần

- **Thứ 2–6 (1h):** 2–3 bài video (1.25x) + đọc file tương ứng trong `knowledge/`
- **Thứ 7 & Chủ nhật (4h):** khối video lớn + **làm ON-TAP** của section vừa xong + phần 🆕 section 16
- Mỗi khi xong 1 section: làm 20 câu `ON-TAP.md`, câu sai ghi vào [`notes/mistakes.md`](notes/mistakes.md)
- Học theo **thứ tự khóa Stephane** (section 02 → 15), chèn file section 16 ngay sau section liên quan

---

## Tuần 1 (11/12 – 13/12) · Security · 9h

- [ ] T6 11/12 – `02` CloudTrail, KMS
- [ ] T7 12/12 (4h) – `02` Parameter Store & Secrets Manager, ACM, CloudHSM, S3 security, RDS security, Shield/WAF/Firewall Manager, Inspector/Config/GuardDuty · ON-TAP 02
- [ ] CN 13/12 (4h) – 🆕 `16/02` Roles Anywhere, Pod Identity, Verified Access/Permissions · 🆕 `16/03` Security Lake, Artifact, data residency · `03` EC2, HPC, Auto Scaling

## Tuần 2 (14/12 – 20/12) · Compute, Storage, Caching · 13h

- [ ] T2 – `03` Spot & Spot Fleet, ECS/Fargate/ECR
- [ ] T3 – `03` EKS, Lambda
- [ ] T4 – `03` Elastic Load Balancing, API Gateway · ON-TAP 03
- [ ] T5 – `04` EBS & instance store, EFS
- [ ] T6 – `04` S3 storage classes/replication/events, S3 performance & analytics
- [ ] T7 (4h) – `04` FSx, DataSync, Transfer Family (Data Exchange ⛔), kiến trúc & chi phí storage · ON-TAP 04 · `05` CloudFront, CloudFront Functions & Lambda@Edge
- [ ] CN (4h) – `05` ElastiCache, xử lý tải cực lớn · ON-TAP 05 · 🆕 `16/01` multi-tenant, durable workflow, WebSocket

## Tuần 3 (21/12 – 27/12) · Database, Integration, Data · 13h · ⚠️ Giáng sinh

- [ ] T2 – `06` DynamoDB
- [ ] T3 – `06` OpenSearch, RDS
- [ ] T4 – `06` Aurora · ON-TAP 06
- [ ] T5 – `07` Step Functions, SQS
- [ ] T6 25/12 – `07` Amazon MQ, SNS · ON-TAP 07 *(nếu bận Noel → dồn sang T7)*
- [ ] T7 (4h) – `08` Kinesis/Firehose/Flink, MSK, EMR, Glue & lakehouse (AWS Batch ⛔ bỏ qua)
- [ ] CN (4h) – `08` Redshift, DocumentDB/Timestream, Athena/QuickSight, kiến trúc pipeline · ON-TAP 08 · 🆕 `16/05` MemoryDB, Clean Rooms, Data Transfer Terminal

## Tuần 4 (28/12 – 03/01) · Monitoring, Deployment, Cost, Migration · 12h · ⚠️ Tết dương lịch

- [ ] T2 – `09` CloudWatch metrics/alarms/Synthetics, CloudWatch Logs
- [ ] T3 – `09` EventBridge, X-Ray (Health Dashboard ⛔ lướt) · ON-TAP 09
- [ ] T4 – `10` Elastic Beanstalk, CodeDeploy
- [ ] T5 – `10` CloudFormation/SAM/CDK (Service Catalog ⛔), Systems Manager & Cloud Map · ON-TAP 10
- [ ] T6 01/01 – Nghỉ Tết dương lịch (hoặc học bù phần còn nợ)
- [ ] T7 (4h) – `11` toàn bộ (tags/Trusted Advisor, pricing & Savings Plans, S3 cost, Budgets/Cost Explorer/Compute Optimizer) · ON-TAP 11 · 🆕 `16/06` Database Savings Plans, Cost Categories, chi phí GenAI
- [ ] CN (4h) – `12` chiến lược 7R, Storage Gateway, Snow Family, DMS & SCT

## Tuần 5 (04/01 – 10/01) · Migration/DR, VPC, GenAI · 13h

- [ ] T2 – `12` Discovery, MGN, DRS, Migration Evaluator
- [ ] T3 – `12` Disaster recovery & resilience (FIS, Resilience Hub, ARC)
- [ ] T4 – `12` AWS Backup · ON-TAP 12 · 🆕 `16/07` snapshot lock, Vault Lock, DR container, AWS Transform
- [ ] T5 – `13` VPC cơ bản, VPC peering & Transit Gateway
- [ ] T6 – `13` VPC endpoints & PrivateLink, Site-to-Site VPN & Client VPN
- [ ] T7 (4h) – `13` Direct Connect, Flow Logs & Network Firewall, VPC Lattice & IPAM · ON-TAP 13 · 🆕 `16/04` Cloud WAN, IPv6, Origin Shield
- [ ] CN (4h) – `14` Amazon Bedrock (RAG, Guardrails, Agents, AgentCore), SageMaker & Amazon Q (AI services ⛔ lướt) · ON-TAP 14

## Tuần 6 (11/01 – 17/01) · DevSecOps, Ops & hoàn thành kiến thức 🎯 · 13h

- [ ] T2 – `15` CI/CD & EC2 Image Builder, Macie (WorkSpaces/IoT/SES/Pinpoint ⛔ lướt)
- [ ] T3 – 🆕 `16/08` policy as code (CloudFormation Hooks, CDK Aspects), DevSecOps pipeline
- [ ] T4 – 🆕 `16/08` ADOT, Application Signals (SLO), RUM, remediation an toàn · ON-TAP 15 + ON-TAP 16
- [ ] T5 – `15` chiến lược làm bài SAP + exam tips của Stephane
- [ ] T6 – Đọc [`00-sap-c02-vs-c03.md`](knowledge/00-sap-c02-vs-c03.md), tự chấm từng task: biết rõ / mơ hồ / chưa biết
- [ ] T7 (4h) – Ôn TONG-KET các section thuộc **D1 + D2** (01, 02, 03, 05, 06, 07, 08, 13, 14) · vẽ lại 2 sơ đồ: landing zone đa tài khoản, hybrid network
- [ ] CN (4h) – Ôn TONG-KET các section thuộc **D3 + D4 + D5** (09, 10, 11, 12, 15, 16) · *(tối: Đề full #1 – xem lịch thi thử)*

## Tuần 7 (18/01 – 24/01) · Đào sâu domain yếu · 13h

- [ ] T2 – Chữa Đề full #1: đọc lại toàn bộ câu sai/đoán
- [ ] T3 – Domain yếu nhất #1
- [ ] T4 – Domain yếu nhất #1 (tiếp)
- [ ] T5 – Domain yếu nhất #2
- [ ] T6 – Domain yếu nhất #3
- [ ] T7 (4h) – Lab nhỏ: Bedrock Knowledge Base RAG **hoặc** FIS experiment · Whitepaper *Disaster Recovery of Workloads on AWS*
- [ ] CN (4h) – Whitepaper *Organizing Your AWS Environment Using Multiple Accounts* · đọc lại `notes/mistakes.md` · *(Đề full #2)*

## Tuần 8 (25/01 – 29/01) · Tổng ôn · 5h

- [ ] T2 – Ôn D1 & D2 (README cheat-sheet các section)
- [ ] T3 – Ôn D3 & D4 · *(tối: Đề full #3)*
- [ ] T4 – Chữa Đề full #3, ôn D5 + section 16
- [ ] T5 – Đọc lại toàn bộ `notes/mistakes.md`
- [ ] T6 – Nghỉ nhẹ, xem lại bảng "Tình huống → Giải pháp", kiểm tra lịch thi & giấy tờ
- [ ] **T7 30/01 – THI SAP-C03 (phương án A)** 🎓

---

## Phương án B: dời sang sau Tết (nếu Đề #2/#3 < 75%)

| Thời gian | Việc |
|---|---|
| 30/01 – 05/02 | Tiếp tục domain yếu (1h/ngày thường, 4h cuối tuần) + 1 đề full |
| 06/02 – 14/02 | **Nghỉ Tết** – tùy ý đọc TONG-KET 30 phút/ngày |
| 15/02 – 19/02 | Tổng ôn + Đề full #4 |
| **20/02 – 27/02** | **Thi** – chậm nhất **27/02/2027** để kịp trước tháng 3 |

## Mẹo

- Phần trùng SAA đã chắc (EC2, S3, EBS, RDS cơ bản) → xem **1.5x** hoặc chỉ đọc file `knowledge/`.
- **Mốc kiểm tra:** hết **CN 27/12** phải xong section 08. Trễ hơn 1 tuần → chuyển sang phương án B ngay, đừng dồn ép.
- Tuần 3–4 trùng Giáng sinh và Tết dương lịch: nếu biết trước ngày bận, học bù vào thứ 7/CN gần nhất.
- Trước khi đặt lịch, kiểm tra trong tài khoản AWS Certification: **voucher 50%** từ SAA, **ESL +30 phút** (đăng ký trước khi book) và **chính sách đổi lịch thi**.
