# 16 · 🆕 Bổ sung SAP-C03 (theo exam guide chính thức)

> Section này **không có trong slide v38**. Nội dung lấy từ danh sách task và dịch vụ in-scope của exam guide SAP-C03 (đọc ngày 09/12/2026), viết lại để ôn tập. So sánh đầy đủ C02/C03: [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

**Domain SAP-C03:** cả 5 domain – mỗi file ghi rõ task statement liên quan.

## 📖 Định nghĩa tổng quan

- **Multi-tenant SaaS:** một ứng dụng phục vụ nhiều khách hàng (tenant), cần cô lập và đo chi phí theo tenant.
- **Zero trust:** không tin mặc định theo vị trí mạng; kiểm tra danh tính và thiết bị ở **từng request**.
- **Policy as code:** quy tắc tuân thủ viết thành code, chặn hoặc phát hiện tự động.
- **Observability:** hiểu hệ thống qua metric, log, trace và đo theo **SLO**.
- **Controlled remediation:** tự động sửa lỗi có giới hạn an toàn (rate limit, circuit breaker, stop condition).

## Mục lục

| # | Chủ đề | Task C03 | File |
|---|---|---|---|
| 1 | Multi-tenant, durable workflow, WebSocket, ECR, hybrid compute | 1.1, 1.3 | [01-multi-tenant-va-cloud-native-moi.md](01-multi-tenant-va-cloud-native-moi.md) |
| 2 | IAM Roles Anywhere, EKS Pod Identity, Cognito, Verified Permissions, Verified Access | 2.1 | [02-identity-va-zero-trust.md](02-identity-va-zero-trust.md) |
| 3 | Security Lake, log AI, AWS Artifact, data residency, threat modeling | 2.3, 2.4 | [03-security-governance-compliance.md](03-security-governance-compliance.md) |
| 4 | Cloud WAN, IPv6/dual-stack, Origin Shield | 1.4, 3.2 | [04-network-c03.md](04-network-c03.md) |
| 5 | MemoryDB, Clean Rooms, Data Transfer Terminal | 1.5, 4.1 | [05-data-va-database-c03.md](05-data-va-database-c03.md) |
| 6 | Database Savings Plans, Cost Categories, chi phí GenAI & observability | 3.1–3.4 | [06-cost-c03.md](06-cost-c03.md) |
| 7 | Snapshot lock, Vault Lock, DR container, AWS Transform | 4.1–4.3 | [07-resilience-c03.md](07-resilience-c03.md) |
| 8 | Policy as code, DevSecOps, ADOT, Application Signals, RUM, remediation an toàn | 5.1–5.4 | [08-ops-devsecops-observability-c03.md](08-ops-devsecops-observability-c03.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | | [ON-TAP.md](ON-TAP.md) |

> Các mục C03 khác đã có ở section trước: Bedrock/AgentCore/Guardrails ([14](../14-machine-learning-genai/README.md)), VPC Lattice & IPAM ([13](../13-vpc/07-vpc-lattice-va-ipam.md)), KMS post-quantum ([02](../02-security/02-kms.md)), FIS/Resilience Hub/ARC ([12](../12-migration-dr/06-disaster-recovery-va-resilience.md)), Lake Formation & Iceberg ([08](../08-data-engineering/05-glue-va-lakehouse.md)).

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Tenant premium cô lập hoàn toàn, tenant thường chia sẻ | **Silo cho premium, pool cho thường** |
| Tenant không đọc được dữ liệu của nhau trong DynamoDB chung | **Session tag tenant + `dynamodb:LeadingKeys`** |
| Workflow nhiều bước viết bằng code, chờ lâu không tốn tiền | **Lambda durable functions** |
| Điều phối nhiều dịch vụ AWS + bước người duyệt | **Step Functions** (`.waitForTaskToken`) |
| Server on-prem gọi AWS, cấm access key dài hạn | **IAM Roles Anywhere** |
| Truy cập app nội bộ không VPN, kiểm tra thiết bị | **Verified Access** |
| Phân quyền chi tiết trong ứng dụng | **Verified Permissions (Cedar)** |
| Gom log bảo mật nhiều account, chuẩn OCSF | **Security Lake** |
| Báo cáo compliance của AWS cho auditor | **AWS Artifact** |
| WAN toàn cầu nhiều region + chi nhánh, phân đoạn | **Cloud WAN** |
| Giảm phí IPv4 public | **Dual-stack / IPv6-only + NAT64** |
| Redis API nhưng dữ liệu không được mất | **MemoryDB** |
| Hai công ty phân tích chung, không lộ dữ liệu thô | **Clean Rooms** |
| Cam kết chi phí linh hoạt cho nhiều engine DB | **Database Savings Plans** |
| Chia chi phí dùng chung cho team | **Cost Categories + split charge** |
| GenAI xử lý nền giá rẻ | **Batch inference / Flex tier** |
| Snapshot không ai xóa được | **EBS snapshot lock (compliance)** |
| Chặn tài nguyên sai chuẩn **trước** khi tạo | **CloudFormation Hooks** |
| SLO + cảnh báo error budget | **CloudWatch Application Signals** |
| Trải nghiệm người dùng thật | **CloudWatch RUM** |

## ⚠️ Bẫy hay gặp

- ❌ "Config rule chặn tạo tài nguyên" → Config **phát hiện sau**; chặn trước là **Hooks** hoặc **SCP**.
- ❌ "Security Hub lưu log thô dài hạn" → Security Hub tổng hợp **finding**; lưu log là **Security Lake**.
- ❌ "ElastiCache làm database chính bền vững" → dùng **MemoryDB**.
- ❌ "Global cross-Region inference cho dữ liệu phải ở EU" → dùng profile **theo vùng địa lý**.
- ❌ "Governance mode chống được admin cố ý xóa" → cần **compliance mode**.
- ❌ "Lake Formation cho hai công ty khác nhau không thấy dữ liệu thô của nhau" → **Clean Rooms**.
