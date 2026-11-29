# 🆕 Amazon VPC Lattice & VPC IPAM (bổ sung ngoài slide – chủ đề SAP-C03)

[⬅ Về mục lục section](README.md)

> Slide v38 không có phần này. Nội dung viết từ kiến thức về tài liệu AWS tới giữa 2026 — nên đối chiếu tài liệu mới nhất.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon VPC Lattice** | Dịch vụ **kết nối ứng dụng (application networking)** managed: cho các service ở **nhiều VPC, nhiều account** và **nhiều loại compute** (EC2, ECS, EKS, Lambda, IP) **tìm và gọi nhau**, với **auth policy** và giám sát tích hợp. |
| **Service network** | Ranh giới logic nhóm các **service** và **VPC** được phép kết nối với nhau; chia sẻ qua **RAM**. |
| **Service (Lattice)** | Một ứng dụng/microservice đăng ký vào Lattice, có listener, rule, target group. |
| **Auth policy** | Policy dạng IAM áp ở **service network hoặc service**, xác thực bằng **IAM SigV4** – phân quyền theo principal (zero trust). |
| **Amazon VPC IPAM** | *IP Address Manager* – **lập kế hoạch, cấp phát, theo dõi IP** cho VPC trên toàn Organization, tránh trùng CIDR. |
| **IPAM pool** | Nhóm dải CIDR được cấp phát theo quy tắc cho region/account/OU. |

## Nội dung chính

### VPC Lattice – vì sao cần

> 📖 **Định nghĩa:** **Service-to-service communication** là các microservice gọi nhau qua mạng.

- Kết nối microservice qua nhiều VPC/account thường cần **peering/TGW + load balancer + service mesh** → phức tạp
- Lattice: **không cần peering/TGW**, **CIDR trùng nhau vẫn được**, **không cần sidecar proxy**
- Hỗ trợ HTTP, HTTPS, gRPC, TCP (🆕 TCP/TLS passthrough)
- Routing theo path, header, method; **weighted target** (blue/green, canary)
- Target: **EC2, ECS, EKS (qua Gateway API controller), Lambda, IP, ALB**
- **Auth policy** (IAM SigV4) → kiểm soát **"service A được gọi service B"** ở mức ứng dụng
- Log & metric: CloudWatch, S3, Firehose
- 🆕 **Resource gateway / resource configuration**: chia sẻ **tài nguyên TCP** (vd RDS) qua service network

### Lattice vs các lựa chọn khác

> 📖 **Định nghĩa:** Bảng so sánh cách kết nối service.

| | **VPC Lattice** | **ECS Service Connect** | **PrivateLink** | **Transit Gateway** |
|---|---|---|---|---|
| Phạm vi | Đa VPC, đa account, **đa loại compute** | Trong **ECS** (cùng namespace) | Expose **một service** qua NLB | Kết nối **mạng** (L3) giữa VPC |
| Lớp | **Ứng dụng (L7)** + auth | L7 (proxy sidecar) | L4 | L3 |
| CIDR trùng | ✅ | ✅ | ✅ | ❌ |
| Phân quyền service-to-service | **Auth policy IAM** | Không (dùng SG) | Endpoint policy | SG/NACL |

### VPC IPAM

> 📖 **Định nghĩa:** Xem bảng trên.

- **Quản lý IP tập trung** cho toàn org (tích hợp Organizations)
- **Pool** theo region/OU/môi trường, **tự cấp CIDR không trùng** khi tạo VPC
- Theo dõi **mức dùng IP**, phát hiện **CIDR trùng**, lịch sử cấp phát
- Chia sẻ pool qua **RAM**; hỗ trợ **BYOIP** và IPv6

## 🎯 Mẹo thi

- "Microservice ở 20 account, nhiều VPC (CIDR trùng), EC2 + EKS + Lambda gọi nhau, phân quyền theo IAM, ít vận hành" → **VPC Lattice**
- "Service ECS gọi nhau trong một cluster/namespace" → **ECS Service Connect**
- "Expose một API cho khách hàng bên ngoài qua endpoint private" → **PrivateLink**
- "Định tuyến L3 giữa hàng trăm VPC và on-prem" → **Transit Gateway**
- "Tránh CIDR trùng khi các team tự tạo VPC" → **VPC IPAM**
