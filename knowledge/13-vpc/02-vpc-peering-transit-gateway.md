# VPC Peering & AWS Transit Gateway

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **VPC Peering** | Kết nối **riêng tư giữa hai VPC** qua mạng AWS, như cùng một mạng; **không bắc cầu (non-transitive)**. |
| **Transitive routing** | Traffic đi qua một mạng trung gian để tới mạng thứ ba (A → B → C). |
| **Longest prefix match** | Quy tắc chọn route **cụ thể nhất** (prefix dài nhất) khi nhiều route khớp. |
| **Edge-to-edge routing** | Dùng IGW/NAT/VPN/DX/gateway endpoint **của VPC kia** qua peering – **không được hỗ trợ**. |
| **AWS Transit Gateway (TGW)** | **Hub định tuyến trung tâm (hub-and-spoke)** kết nối hàng nghìn VPC và mạng on-prem, **hỗ trợ transitive**. |
| **TGW attachment** | Kết nối của một VPC, VPN, DX Gateway hoặc TGW peering vào Transit Gateway. |
| **TGW route table** | Bảng định tuyến của TGW, quyết định attachment nào **nói chuyện được** với attachment nào. |

## Nội dung chính

### VPC Peering

> 📖 **Định nghĩa:** Xem bảng trên.

- Kết nối 2 VPC riêng tư qua mạng AWS
- **CIDR không được trùng**
- **Không transitive**: phải peering từng cặp (A↔B, A↔C, B↔C)
- Peering được **cross-account** và **inter-region**
- Phải **cập nhật route table** ở mỗi VPC
- **Tham chiếu SG** của VPC peer (cả cross-account; cùng region)

### Longest Prefix Match

> 📖 **Định nghĩa:** Xem bảng trên.

- VPC A peer với B và C có **CIDR trùng nhau** → route `10.0.0.77/32` (cụ thể hơn) đưa traffic tới đúng instance ở VPC mong muốn

### Cấu hình không hợp lệ

> 📖 **Định nghĩa:** Xem *Edge-to-edge routing* ở bảng trên.

- **CIDR IPv4 trùng nhau**
- **Transitive peering** (A → B → C)
- **Edge-to-edge routing**: dùng **VPN, Direct Connect, IGW, NAT Gateway, Gateway VPC Endpoint (S3/DynamoDB)** của VPC kia
- Ví dụ: VPC A peer Central VPC để dùng **NAT Gateway** của Central → **không được**

### Transit Gateway

> 📖 **Định nghĩa:** Xem bảng trên.

- **Transitive peering** giữa **hàng nghìn VPC và on-prem**, mô hình **hub-and-spoke (star)**
- **Tài nguyên regional**, hoạt động cross-region (**TGW peering**)
- **Chia sẻ cross-account qua RAM**
- **Route table** giới hạn VPC nào nói với VPC nào
- Kết nối **Direct Connect Gateway**, **VPN**
- Hỗ trợ **IP Multicast** (dịch vụ AWS duy nhất)
- Instance trong VPC truy cập được **NAT Gateway, NLB, PrivateLink, EFS** ở VPC khác cùng gắn TGW

### Kiến trúc với TGW

> 📖 **Định nghĩa:** **Egress VPC** là VPC trung tâm chứa NAT Gateway cho mọi VPC khác đi ra Internet.

- **Central NAT Gateway**: NAT GW ở **Egress VPC**, các App VPC private ra Internet qua TGW; route table TGW có thể **chặn App VPC nói chuyện với nhau**
- **Chia sẻ qua RAM**: Account A share TGW → Account B accept → gắn VPC
- **Route table khác nhau để cô lập**: Prod route table chỉ chứa VPC Prod + Shared Services; Staging route table chỉ chứa Staging + Dev…
- **TGW + Direct Connect Gateway**: một DX tới nhiều region qua DXGW + TGW ở mỗi region (có TGW peering)
- **Peering inter & intra region**: tính phí **theo giờ mỗi peering attachment**, **không phí data processing** cho peering (data cross-region tính phí chuẩn)

## 🎯 Mẹo thi

- "Kết nối 2–3 VPC, ít chi phí" → **VPC Peering**
- "Hàng trăm VPC + on-prem, transitive" → **Transit Gateway**
- "VPC A dùng NAT Gateway của VPC B qua peering" → ❌ không được → **TGW + Egress VPC**
- "Cô lập Prod và Dev nhưng cùng dùng Shared Services" → **nhiều TGW route table**
- "Chia sẻ TGW cho account khác" → **RAM**
- "IP Multicast" → **Transit Gateway**
- "Hai VPC peer có CIDR trùng" → không peering được (hoặc dùng route /32 cụ thể khi peer với VPC thứ ba)
