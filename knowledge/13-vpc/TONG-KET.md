# ⭐ Tổng kết · VPC & Networking

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Thành phần | Là gì (1 dòng) | Con số / điểm phải nhớ | Chọn khi |
|---|---|---|---|
| **VPC CIDR** | Dải IP của VPC | **/28 – /16** · subnet mất **5 IP** | Thiết kế mạng |
| **NAT Gateway** | NAT managed | HA **trong 1 AZ** · có EIP | Private ra Internet |
| **NACL** | Firewall subnet | Stateless · Allow + Deny | Chặn IP |
| **Security Group** | Firewall ENI | Stateful · chỉ Allow · tham chiếu SG | Kiểm soát instance |
| **Egress-Only IGW** | IPv6 chỉ đi ra | – | IPv6 private |
| **VPC Peering** | Nối 2 VPC | Không transitive, không trùng CIDR, không edge-to-edge | Vài VPC |
| **Transit Gateway** | Hub định tuyến | Transitive · RAM · route tables · **Multicast** | Nhiều VPC + on-prem |
| **Gateway Endpoint** | S3/DynamoDB private | Miễn phí · route table · không ra ngoài VPC | EC2 → S3 |
| **Interface Endpoint** | ENI private cho dịch vụ | Có phí · Private DNS · dùng được từ VPN/DX | Mọi dịch vụ, on-prem |
| **PrivateLink** | Expose service | **NLB** + ENI · CIDR trùng vẫn OK | SaaS cho nhiều VPC |
| **Site-to-Site VPN** | IPsec qua Internet | **2 tunnel** · CGW + VGW · BGP | Hybrid nhanh, rẻ |
| **VPN CloudHub** | Hub VPN nhiều site | **10 CGW / VGW** | Nối chi nhánh |
| **Client VPN** | VPN người dùng | OpenVPN | Remote access |
| **Direct Connect** | Kết nối riêng | Dedicated **1–400 Gbps** · Hosted **50 Mbps–25 Gbps** · > **1 tháng** | Băng thông ổn định |
| **LAG** | Gộp DX | **4** kết nối · cùng tốc độ & endpoint | Tăng băng thông |
| **DX Gateway** | DX tới nhiều region | Global | Nhiều region/account |
| **Flow Logs** | Log traffic IP | VPC/subnet/ENI · S3/CWL/Firehose | Troubleshoot |
| **Network Firewall** | Firewall cả VPC | L3–L7 · domain list · IPS · dùng GWLB | Kiểm tra tập trung |
| **VPC Lattice** 🆕 | Kết nối ứng dụng | Auth policy IAM · đa compute | Microservices đa account |

## 2. So sánh quan trọng

### Peering vs Transit Gateway vs PrivateLink vs Lattice

| | Peering | Transit Gateway | PrivateLink | VPC Lattice |
|---|---|---|---|---|
| Lớp | L3 | L3 | L4 | L7 |
| Transitive | ❌ | ✅ | – | – |
| CIDR trùng | ❌ | ❌ | ✅ | ✅ |
| Quy mô | Ít VPC | Hàng nghìn | Một service → nhiều VPC | Nhiều service, nhiều VPC |
| Chi phí | Rẻ (chỉ data) | Theo attachment + data | Theo endpoint + data | Theo service + request |

### Gateway vs Interface Endpoint

| Gateway | Interface |
|---|---|
| S3, DynamoDB | Hầu hết dịch vụ (cả S3) |
| Route table | ENI + SG |
| Miễn phí | Có phí |
| Chỉ trong VPC | Từ VPN/DX/peering được |

### VPN vs Direct Connect

| Site-to-Site VPN | Direct Connect |
|---|---|
| Qua Internet, **mã hóa** IPsec | Riêng tư, **không mã hóa** |
| Thiết lập nhanh (phút) | Thiết lập lâu (> 1 tháng) |
| Băng thông/độ trễ không ổn định | Ổn định, cao |
| Rẻ | Đắt |

### Các loại VIF

| Public VIF | Private VIF | Transit VIF |
|---|---|---|
| Endpoint public AWS (S3…) | VPC qua VGW/DXGW | VPC qua TGW |

### Flow Logs: SG hay NACL?

| Thấy | Kết luận |
|---|---|
| Inbound REJECT | SG **hoặc** NACL |
| Inbound ACCEPT, outbound REJECT | **NACL** |

### Firewall nào?

| Nhu cầu | Chọn |
|---|---|
| Chặn IP subnet | NACL |
| Cho phép theo port/SG | Security Group |
| Lọc HTTP (SQLi, XSS) | WAF |
| DDoS | Shield |
| Lọc cả VPC, domain, IPS | **Network Firewall** |
| Appliance bên thứ 3 | **GWLB** |
| Quản lý tập trung | Firewall Manager |

## 3. Tip nhớ nhanh

- 🧠 **"/16 to nhất, /28 nhỏ nhất, mất 5 IP mỗi subnet"**.
- 🧠 **"NAT Gateway = 1 AZ, muốn HA thì mỗi AZ một cái"**.
- 🧠 **"NACL = Nhớ cả hai chiều (stateless), SG = Self nhớ (stateful)"**.
- 🧠 **"Peering không bắc cầu, không đi nhờ cửa"** (non-transitive, no edge-to-edge).
- 🧠 **"Nhiều VPC = TGW, Multicast = TGW"**.
- 🧠 **"Gateway endpoint = Gói gọn trong VPC (S3, DynamoDB)"**.
- 🧠 **"On-prem → S3 private = Interface endpoint"**.
- 🧠 **"PrivateLink = NLB + ENI"**.
- 🧠 **"VPN = 2 tunnel, CloudHub = 10 site"**.
- 🧠 **"DX: riêng nhưng không mã hóa, lâu (> 1 tháng), không tự dự phòng"**.
- 🧠 **"DX nhiều region = DXGW, nhiều VPC transitive = DXGW + TGW"**.
- 🧠 **"LAG = 4 dây cùng cỡ cùng chỗ"**.
- 🧠 **"SiteLink = DC ↔ DC qua AWS, không qua region"**.
- 🧠 **"Accept vào, Reject ra = NACL"**.
- 🧠 **"Domain allow list = Network Firewall"**.
- 🧠 **"Lattice = L7 + IAM auth + CIDR trùng vẫn OK"**.
