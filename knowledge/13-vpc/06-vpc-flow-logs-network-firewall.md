# VPC Flow Logs & AWS Network Firewall

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **VPC Flow Logs** | Ghi lại **metadata của traffic IP** đi vào/ra network interface (mức VPC, subnet, ENI). |
| **Flow log record** | Một dòng log gồm: version, account-id, interface-id, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, **action**, log-status. |
| **ACTION field** | Kết quả **ACCEPT / REJECT** do **Security Group hoặc NACL** quyết định. |
| **CloudWatch Contributor Insights** | Tính năng tìm **top contributor** (vd top-10 IP) từ log. |
| **AWS Network Firewall** | Tường lửa mạng managed **bảo vệ cả VPC**, lớp **3 → 7**, có **IPS**, lọc theo domain, regex… |
| **Stateful domain list** | Rule group cho phép/chặn traffic theo **tên miền** (vd chỉ cho ra `*.mycorp.com`). |
| **IPS (Intrusion Prevention System)** | Hệ thống phát hiện và **chặn xâm nhập** bằng kiểm tra luồng dữ liệu. |

## Nội dung chính

### VPC Flow Logs

> 📖 **Định nghĩa:** Xem bảng trên.

- Mức: **VPC, Subnet, ENI**
- Giám sát & **khắc phục sự cố kết nối**
- Đích: **S3, CloudWatch Logs, Kinesis Data Firehose**
- Ghi cả interface của **dịch vụ AWS managed**: ELB, RDS, ElastiCache, Redshift, WorkSpaces, **NAT GW, Transit Gateway**…

### Syntax & phân tích

> 📖 **Định nghĩa:** Xem *Flow log record* ở bảng trên.

- `srcaddr` & `dstaddr` → tìm **IP có vấn đề**
- `srcport` & `dstport` → tìm **port có vấn đề**
- `action` → thành công/thất bại do **SG/NACL**
- Phân tích mẫu sử dụng, **hành vi độc hại**
- Query bằng **Athena** (trên S3) hoặc **CloudWatch Logs Insights**

### Troubleshoot SG vs NACL

> 📖 **Định nghĩa:** SG **stateful** (chiều về tự cho phép), NACL **stateless** (chiều về cần rule).

| Request **đi vào** | Request **đi ra** |
|---|---|
| Inbound **REJECT** → NACL **hoặc** SG | Outbound **REJECT** → NACL **hoặc** SG |
| Inbound **ACCEPT**, Outbound **REJECT** → **NACL** | Outbound **ACCEPT**, Inbound **REJECT** → **NACL** |

### Kiến trúc

> 📖 **Định nghĩa:** **Metric filter** biến log thành metric để đặt alarm.

- Flow Logs → CloudWatch Logs → **Contributor Insights** → **top-10 IP**
- Flow Logs → CloudWatch Logs → **Metric filter** (SSH, RDP…) → **Alarm** → **SNS**
- Flow Logs → **S3** → **Athena** → **QuickSight**

### Flow Logs với NAT Gateway

> 📖 **Định nghĩa:** **Unsolicited traffic** là traffic gửi tới mà không phải phản hồi của kết nối do bên trong khởi tạo.

- Thấy `ACTION = ACCEPT` cho traffic từ IP public vào NAT GW → **SG/NACL cho phép**, nhưng **NAT Gateway drop** traffic không được yêu cầu
- Kiểm chứng bằng query Logs Insights: traffic chỉ thấy ở **IP private của NAT GW**, không đi tiếp

### Bảo vệ mạng trên AWS

> 📖 **Định nghĩa:** **Defense in depth** là nhiều lớp bảo vệ chồng lên nhau.

- **NACL**, **Security Group**, **WAF** (request độc hại), **Shield / Shield Advanced**, **Firewall Manager** (quản lý nhiều account)
- Muốn bảo vệ **toàn bộ VPC** một cách tinh vi → **Network Firewall**

### AWS Network Firewall

> 📖 **Định nghĩa:** Xem bảng trên.

- Bảo vệ **toàn bộ VPC**, **Layer 3 → Layer 7**
- Kiểm tra **mọi chiều**: VPC ↔ VPC, **outbound Internet**, inbound Internet, **tới/từ Direct Connect & VPN**
- Bên trong dùng **Gateway Load Balancer**
- Rule quản lý tập trung cross-account bằng **Firewall Manager**

### Fine-grained controls

> 📖 **Định nghĩa:** Xem *Stateful domain list* và *IPS* ở bảng trên.

- Hàng nghìn rule
- **IP & port** (hàng chục nghìn IP)
- **Protocol** (vd chặn **SMB** outbound)
- **Stateful domain list** (chỉ cho outbound tới `*.mycorp.com` hoặc repo phần mềm bên thứ 3)
- **Regex** pattern matching
- Hành động: **Allow, drop, alert**
- **Active flow inspection** chống mối đe dọa (**IPS**) – như GWLB nhưng AWS quản lý hết
- Log rule match → **S3, CloudWatch Logs, Firehose**
- 🆕 **TLS inspection** (giải mã kiểm tra traffic mã hóa)

### Kiến trúc Network Firewall

> 📖 **Định nghĩa:** **North-South** là traffic giữa VPC và bên ngoài (Internet, on-prem); **East-West** là traffic giữa các VPC.

- **Inspection VPC** chứa Network Firewall, gắn **Transit Gateway**
- **North-South**: VPC → Internet (qua Egress VPC: NAT GW + IGW), VPC → VPN/Direct Connect
- **East-West**: VPC ↔ VPC đều đi qua Inspection VPC

## 🎯 Mẹo thi

- "Tìm vì sao kết nối bị chặn" → **VPC Flow Logs** (action REJECT)
- "Inbound ACCEPT nhưng outbound REJECT" → **NACL** (stateless)
- "Top-10 IP gửi nhiều traffic nhất" → **Contributor Insights**
- "Cảnh báo khi có SSH vào subnet" → Flow Logs → **metric filter** → alarm
- "Phân tích Flow Logs bằng SQL" → **S3 + Athena**
- "Chỉ cho EC2 ra Internet tới domain được phép" → **Network Firewall stateful domain list**
- "Kiểm tra traffic giữa các VPC và ra Internet tập trung" → **Inspection VPC + Network Firewall + TGW**
- "IPS managed cho VPC" → **Network Firewall** (GWLB + appliance bên thứ 3 nếu cần sản phẩm riêng)
