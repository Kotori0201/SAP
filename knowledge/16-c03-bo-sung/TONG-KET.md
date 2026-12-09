# ⭐ Tổng kết · Bổ sung SAP-C03

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ / khái niệm | Là gì (1 dòng) | Điểm phải nhớ | Domain |
|---|---|---|---|
| **Silo / Pool / Bridge** | Mô hình multi-tenant | Silo cô lập mạnh, đắt · Pool rẻ, cần cô lập logic | D1 |
| **Lambda durable functions** | Workflow bằng code trong Lambda | Checkpoint, wait tới **1 năm**, chờ không tính phí | D1 |
| **API GW WebSocket** | Kết nối hai chiều | `connectionId` lưu DynamoDB · `@connections` | D1 |
| **ECR lifecycle + Inspector** | Dọn image + quét CVE liên tục | Enhanced scanning = Inspector | D1/D5 |
| **IAM Roles Anywhere** | Credential tạm cho workload ngoài AWS | X.509 · trust anchor · profile | D2 |
| **EKS Pod Identity** | Role cho pod | Không cần OIDC mỗi cluster · session tag | D2 |
| **Verified Permissions** | Phân quyền trong app | **Cedar** · `IsAuthorized` | D2 |
| **Verified Access** | Truy cập app không VPN | Danh tính + **thiết bị** · từng request | D2 |
| **Security Lake** | Data lake bảo mật | **OCSF** · Parquet · rollup Region · subscriber | D2 |
| **AWS Artifact** | Báo cáo compliance của AWS | SOC/PCI/ISO · **BAA** | D2 |
| **Cloud WAN** | WAN toàn cầu managed | Policy JSON · **segment** · CNE mỗi region | D1 |
| **Dual-stack / IPv6-only** | Dùng IPv6 | Egress-only IGW · **NAT64/DNS64** | D1 |
| **Origin Shield** | Lớp cache trước origin | Tăng cache hit, giảm tải origin | D3 |
| **MemoryDB** | In-memory DB bền | Redis/Valkey API · transaction log Multi-AZ | D1 |
| **Clean Rooms** | Phân tích chung không lộ dữ liệu | Analysis rule: aggregation/list/custom | D1 |
| **Data Transfer Terminal** | Địa điểm upload dữ liệu | Mang ổ tới · đường 100G · Enterprise Support | D4 |
| **Database Savings Plans** | Cam kết $/h cho DB | **1 năm** · tới **35%** · linh hoạt engine/region | D3 |
| **Cost Categories** | Nhóm chi phí nghiệp vụ | **Split charge** chia chi phí dùng chung | D3 |
| **Split cost allocation** | Chi phí theo task/pod | ECS, EKS trong CUR | D3 |
| **Bedrock tiers** | Priority / Standard / Flex (+ Reserved) | Flex rẻ cho tác vụ nền | D3 |
| **EBS snapshot lock** | Khóa snapshot | Governance / **compliance** · cooling-off ≤ 72h | D4 |
| **Backup Vault Lock** | Khóa cả vault | Compliance bất biến sau grace time | D4 |
| **AWS Transform** | Agent AI hiện đại hóa | VMware, mainframe, .NET, Java | D4 |
| **CloudFormation Hooks** | Kiểm tra trước khi tạo | Fail/warn · Guard hoặc Lambda | D5 |
| **AWS Signer** | Ký artifact | Lambda code signing · image (Notation) | D5 |
| **Bedrock Evaluations** | Đánh giá model/RAG | LLM-as-a-judge · quality gate | D5 |
| **ADOT** | OpenTelemetry của AWS | Metric + log + trace chuẩn mở | D5 |
| **Application Signals** | SLI/SLO tự động | Service map · burn rate alarm | D5 |
| **CloudWatch RUM** | Người dùng thật | Web Vitals · lỗi JS | D5 |

## 2. So sánh

### Chặn sớm vs phát hiện sau

| | **CDK Aspects** | **CloudFormation Hooks** | **SCP / RCP** | **Config rule** |
|---|---|---|---|---|
| Lúc nào | Khi synth code | Trước khi tạo/sửa tài nguyên | Mọi API call | Sau khi tạo |
| Loại | Proactive (dev) | **Proactive** | **Preventive** | **Detective** (+ remediation) |
| Phạm vi | App CDK | Stack CloudFormation / Cloud Control | Cả account/OU | Tài nguyên đã tồn tại |

### Lấy quyền AWS cho workload

| Workload | Cách |
|---|---|
| EC2 | Instance profile |
| Pod EKS | **Pod Identity** (hoặc IRSA) |
| On-prem có PKI | **Roles Anywhere** |
| On-prem do SSM quản lý | SSM hybrid activation |
| CI bên ngoài (GitHub Actions) | **OIDC federation** |
| Người dùng app | **Cognito identity pool** |

### Truy cập ứng dụng nội bộ

| | **Client VPN** | **Verified Access** | **Identity Center** |
|---|---|---|---|
| Vào đâu | **Cả mạng** VPC | **Từng ứng dụng** | AWS account + app SAML |
| Kiểm tra thiết bị | Không | **Có** | Không |
| Đánh giá | Lúc kết nối | **Mỗi request** | Lúc đăng nhập |

### Gom dữ liệu bảo mật

| | **Security Lake** | **Security Hub** | **CloudTrail Lake** | **GuardDuty** |
|---|---|---|---|---|
| Làm gì | Lưu & chuẩn hóa log | Tổng hợp finding, CSPM | SQL trên sự kiện API | Phát hiện mối đe dọa |

### Truyền dữ liệu lớn lên AWS

| | **Data Transfer Terminal** | **Snowball Edge** | **DataSync** | **Direct Connect** |
|---|---|---|---|---|
| Ai di chuyển | **Bạn** mang ổ tới | AWS gửi thiết bị | Qua mạng | Đường riêng |
| Nhanh nhất khi | Dữ liệu trên ổ di động, gần terminal | Mạng yếu, ở xa | Băng thông đủ | Truyền liên tục |

### Synthetics vs RUM vs Application Signals

| | **Synthetics** | **RUM** | **Application Signals** |
|---|---|---|---|
| Dữ liệu | Script giả lập | Người dùng thật | Request phía server |
| Khi nào biết lỗi | Kể cả khi không có traffic | Khi người dùng gặp | Theo SLI/SLO |

## 3. Tip nhớ nhanh

- **"25-25-15-15-20"** = trọng số D1→D5.
- Multi-tenant: **"Silo đắt-an toàn, Pool rẻ-cần khóa logic"**; khóa logic = **session tag + LeadingKeys + RLS + KMS theo tenant**.
- **"Ngoài AWS cần role → Roles Anywhere; trong pod → Pod Identity."**
- **"Permissions = trong app (Cedar); Access = vào app (không VPN)."**
- **"Lake = lưu log; Hub = điểm finding."**
- **"WAN = toàn cầu + segment; TGW = theo region."**
- **"Memory**DB** = Redis có trí nhớ (bền)."**
- **"Clean Rooms = phòng sạch: cùng phân tích, không ai mang dữ liệu ra."**
- **"Database SP = 1 năm, 35%, mọi engine."**
- Khóa chống xóa: **governance = thử; compliance = thật**.
- **"Hooks chặn trước, Config bắt sau."**
- **"Synthetics = robot; RUM = người thật; Signals = SLO."**
- Tự động sửa lỗi luôn kèm **phanh**: MaxConcurrency, MaxErrors, stop condition, circuit breaker.
