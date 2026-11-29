# 13 · Amazon VPC & Networking

> Nguồn: Slide Stephane Maarek SAP v38 (trang 657–723) + section *VPC* trên Udemy, có bổ sung cập nhật AWS (🆕 VPC Lattice, IPAM). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Cloud-native architecture (VPC Lattice, multi-account networking) · Security · Resilience (hybrid connectivity)

## 📖 Định nghĩa tổng quan

- **VPC networking:** thiết kế mạng ảo (CIDR, subnet, route, gateway, firewall).
- **VPC-to-VPC connectivity:** nối các VPC (Peering, Transit Gateway, PrivateLink, Lattice).
- **Hybrid connectivity:** nối on-prem với AWS (Site-to-Site VPN, Direct Connect, Client VPN).
- **Private access to AWS services:** gọi dịch vụ AWS không qua Internet (VPC endpoints).
- **Network security:** NACL, SG, Network Firewall, Flow Logs.

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | VPC cơ bản (CIDR, subnet, IGW, NAT, NACL, SG, IPv6) | [01-vpc-co-ban.md](01-vpc-co-ban.md) |
| 2 | VPC Peering & Transit Gateway | [02-vpc-peering-transit-gateway.md](02-vpc-peering-transit-gateway.md) |
| 3 | VPC Endpoints & PrivateLink | [03-vpc-endpoints-privatelink.md](03-vpc-endpoints-privatelink.md) |
| 4 | Site-to-Site VPN, CloudHub, Client VPN | [04-site-to-site-vpn-client-vpn.md](04-site-to-site-vpn-client-vpn.md) |
| 5 | Direct Connect | [05-direct-connect.md](05-direct-connect.md) |
| 6 | VPC Flow Logs & Network Firewall | [06-vpc-flow-logs-network-firewall.md](06-vpc-flow-logs-network-firewall.md) |
| 7 | 🆕 VPC Lattice & VPC IPAM | [07-vpc-lattice-va-ipam.md](07-vpc-lattice-va-ipam.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

> Route 53 Resolver & hybrid DNS: [03-compute-load-balancing/11-route-53.md](../03-compute-load-balancing/11-route-53.md) · VPC sharing qua RAM: [01-identity-federation/12-aws-ram.md](../01-identity-federation/12-aws-ram.md)

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Private subnet ra Internet, HA | **NAT Gateway mỗi AZ** |
| Chặn IP nhanh | **NACL Deny** |
| IPv6 private chỉ đi ra | **Egress-Only IGW** |
| Hết IP trong VPC | **Secondary CIDR** |
| Nối vài VPC | **VPC Peering** |
| Hàng trăm VPC + on-prem | **Transit Gateway** |
| Dùng NAT của VPC khác | **TGW + Egress VPC** (không qua peering) |
| Cô lập Prod/Dev trên TGW | **Nhiều TGW route table** |
| Multicast | **Transit Gateway** |
| EC2 private → S3/DynamoDB rẻ | **Gateway Endpoint** |
| On-prem → S3 private | **S3 Interface Endpoint** |
| Bucket chỉ cho endpoint X | **`aws:sourceVpce`** |
| Expose service cho nhiều VPC khách | **PrivateLink (NLB)** |
| On-prem nhanh, mã hóa, rẻ | **Site-to-Site VPN** |
| Tự động quảng bá route | **BGP** |
| Nối nhiều chi nhánh qua AWS | **VPN CloudHub** |
| Nhân viên remote | **Client VPN** |
| Băng thông ổn định, riêng tư | **Direct Connect** |
| DX cần mã hóa | **VPN over DX / MACsec** |
| DX tới nhiều region | **Direct Connect Gateway** |
| DX tới nhiều VPC transitive | **DXGW + TGW (Transit VIF)** |
| Dự phòng DX rẻ | **VPN backup** |
| Gộp băng thông DX | **LAG** |
| Nối 2 DC công ty qua AWS | **SiteLink** |
| Vì sao kết nối bị chặn | **VPC Flow Logs** |
| Lọc outbound theo domain, IPS | **Network Firewall** |
| Kiểm tra tập trung North-South/East-West | **Inspection VPC + TGW + Network Firewall** |
| Service đa account/VPC/compute, auth IAM | **VPC Lattice** 🆕 |
| Tránh CIDR trùng toàn org | **VPC IPAM** 🆕 |

## Bẫy hay gặp trong đề

- ❌ "VPC peering transitive" → **không**.
- ❌ "Dùng NAT GW/IGW/VPN của VPC peer" → **edge-to-edge không được**.
- ❌ "Gateway endpoint dùng từ on-prem/peering/TGW" → **không**, dùng interface endpoint.
- ❌ "`aws:SourceIp` lọc traffic qua VPC endpoint" → dùng `aws:sourceVpce`/`aws:sourceVpc`.
- ❌ "Endpoint policy thay thế bucket/IAM policy" → **cả hai đều phải cho phép**.
- ❌ "On-prem ra Internet qua NAT Gateway trong VPC" → **không được**.
- ❌ "Direct Connect mã hóa sẵn" → **không mã hóa** (riêng tư thôi).
- ❌ "DX dự phòng sẵn" → **không**, phải thiết kế.
- ❌ "Thiết lập DX trong vài ngày" → thường **> 1 tháng**.
- ❌ "LAG khác tốc độ / khác endpoint" → phải **cùng tốc độ, cùng endpoint**.
- ❌ "NAT Gateway một cái là HA đa AZ" → chỉ **trong một AZ**.
- ❌ "Security Group có Deny" → **chỉ Allow**.
