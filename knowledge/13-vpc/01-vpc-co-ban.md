# VPC cơ bản: CIDR, Subnet, Route Table, IGW, NAT, NACL, Security Group, IPv6

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon VPC** | *Virtual Private Cloud* – **mạng ảo riêng** cô lập logic trong AWS, nơi bạn đặt tài nguyên và kiểm soát IP, subnet, định tuyến, bảo mật. |
| **CIDR** | *Classless Inter-Domain Routing* – cách biểu diễn **dải IP** (vd `192.168.0.0/26` = 64 IP). |
| **Subnet** | Dải con của CIDR VPC, nằm trong **một AZ**. |
| **Route table** | Bảng quy tắc quyết định **traffic đi đâu**; gắn với subnet. |
| **Internet Gateway (IGW)** | Cổng cho VPC **kết nối Internet**, HA, tự scale, NAT cho instance có IP public. |
| **NAT Gateway** | Dịch vụ NAT managed cho instance **private subnet ra Internet** (không cho Internet vào). |
| **NAT Instance** | EC2 tự quản lý làm NAT (cách cũ). |
| **NACL (Network ACL)** | Tường lửa **stateless** ở mức **subnet**, có **Allow và Deny**. |
| **Security Group** | Tường lửa **stateful** ở mức **ENI/instance**, **chỉ Allow**. |
| **Bastion host** | EC2 ở public subnet dùng làm "bàn đạp" SSH vào instance private. |
| **Egress-Only Internet Gateway** | Cổng cho instance **IPv6** trong private subnet **đi ra** Internet nhưng **không nhận kết nối vào**. |

## Nội dung chính

### CIDR & IP private

> 📖 **Định nghĩa:** Xem *CIDR* ở bảng trên.

- Dùng trong security group, route table, VPC, subnet…
- **IP private** (RFC 1918):
  - `10.0.0.0/8` (10.0.0.0 – 10.255.255.255) – mạng lớn
  - `172.16.0.0/12` (172.16.0.0 – 172.31.255.255)
  - `192.168.0.0/16` – mạng gia đình
- Còn lại là **IP public**

### VPC & Subnet

> 📖 **Định nghĩa:** Xem *VPC*, *Subnet* ở bảng trên.

- VPC có danh sách CIDR; mỗi CIDR **tối thiểu /28, tối đa /16** (65.536 IP); có thể **thêm secondary CIDR**
- VPC private → chỉ dùng dải IP private
- Mỗi subnet: **AWS giữ 5 IP** (**4 đầu + 1 cuối**)
- **Route table**: rule **cụ thể nhất (longest prefix)** luôn thắng (`192.168.0.1/24` thắng `0.0.0.0/0`)

### Internet Gateway, Public & Private Subnet

> 📖 **Định nghĩa:** **Public subnet** có route `0.0.0.0/0 → IGW`; **private subnet** không có.

- **Public subnet**: route `0.0.0.0/0 → IGW`; instance **phải có IPv4 public** để ra Internet
- **Private subnet**: ra Internet qua **NAT Instance / NAT Gateway** đặt ở **public subnet**, route `0.0.0.0/0 → NAT`

### NAT Instance vs NAT Gateway

> 📖 **Định nghĩa:** **Source/Destination Check** là kiểm tra EC2 chỉ nhận/gửi traffic của chính nó; NAT instance phải **tắt** tính năng này.

| **NAT Instance** | **NAT Gateway** |
|---|---|
| EC2 trong public subnet | **Managed**, băng thông **tự scale** |
| **Không chịu lỗi**, băng thông theo instance type, rẻ | **Chịu lỗi trong một AZ** |
| **Tự quản lý failover** | Muốn HA → **một NAT Gateway mỗi AZ** |
| Phải **tắt Source/Destination Check** | Có **Elastic IP**, bên ngoài thấy IP của NAT GW |
| Bên thứ 3 whitelist **Elastic IP** | Bên thứ 3 whitelist **EIP của NAT GW** |

### NACL vs Security Group

> 📖 **Định nghĩa:** **Stateless** – traffic chiều về phải có rule riêng; **Stateful** – chiều về tự động được phép.

| **NACL** | **Security Group** |
|---|---|
| Mức **subnet**, áp cho mọi instance | Mức **instance/ENI** |
| **Allow và Deny** | **Chỉ Allow** |
| **Stateless** | **Stateful** |
| Chặn **IP cụ thể nhanh, rẻ** | **Tham chiếu SG khác** cùng region (VPC peered, cross-account) |

### VPC Flow Logs & Bastion (giới thiệu)

> 📖 **Định nghĩa:** Xem *Bastion host* ở bảng trên.

- **Flow Logs**: ghi traffic IP qua VPC (mức VPC/subnet/ENI), bắt **traffic bị từ chối**, gửi CloudWatch Logs/S3 (chi tiết ở file 06)
- **Bastion host**: SSH vào EC2 private qua EC2 public; **tự quản lý** failover
- → **SSM Session Manager** an toàn hơn, không cần SSH

### IPv6

> 📖 **Định nghĩa:** Xem *Egress-Only IGW* ở bảng trên.

- **Mọi IPv6 đều public**, 3,4×10³⁸ địa chỉ (so với 4,3 tỷ IPv4); khó quét vì quá nhiều
- Tạo **IPv6 CIDR** cho VPC & dùng **IGW** (hỗ trợ IPv6)
- **Public subnet**: instance có IPv6, route `::/0 → IGW`
- **Private subnet** (không nhận kết nối IPv6 từ ngoài, nhưng đi ra được): **Egress-Only IGW**, route `::/0 → EIGW`

## 🎯 Mẹo thi

- "Instance private ra Internet, managed, HA" → **NAT Gateway mỗi AZ**
- "Đối tác whitelist IP nguồn cố định" → **EIP của NAT Gateway**
- "Chặn một IP độc hại nhanh" → **NACL Deny**
- "Cho phép traffic từ tier app" → **SG tham chiếu SG**
- "IPv6 private đi ra Internet không cho vào" → **Egress-Only IGW**
- "Subnet /24 có bao nhiêu IP dùng được" → 256 − 5 = **251**
- "Hết IP trong VPC" → **thêm secondary CIDR**
