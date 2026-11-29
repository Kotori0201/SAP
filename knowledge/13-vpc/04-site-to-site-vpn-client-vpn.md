# Site-to-Site VPN, VPN CloudHub & Client VPN

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Site-to-Site VPN** | Kết nối **IPsec mã hóa qua Internet** giữa mạng on-prem và VPC (AWS managed). |
| **Customer Gateway (CGW)** | Tài nguyên AWS **đại diện thiết bị VPN on-prem** (IP public của appliance). |
| **Virtual Private Gateway (VGW)** | Gateway VPN **phía AWS**, gắn vào VPC. |
| **Tunnel** | Mỗi kết nối VPN có **2 tunnel IPsec** để dự phòng. |
| **BGP / ASN** | *Border Gateway Protocol* – giao thức **trao đổi route tự động**; *ASN* là số định danh hệ thống tự trị. |
| **Static vs Dynamic routing** | Static: tự khai báo route; Dynamic: **BGP** tự quảng bá route. |
| **AWS VPN CloudHub** | Mô hình hub-and-spoke **giá rẻ** nối **nhiều site on-prem** với nhau qua VGW (tối đa 10 CGW). |
| **AWS Client VPN** | VPN **từ máy tính cá nhân** (OpenVPN) vào VPC và on-prem. |

## Nội dung chính

### Site-to-Site VPN

> 📖 **Định nghĩa:** Xem bảng trên.

- **On-prem**: VPN appliance (phần mềm/phần cứng) có **IP public**
- **AWS**: tạo **VGW** gắn VPC; tạo **CGW** trỏ tới appliance on-prem
- **Hai tunnel** IPsec để dự phòng
- Tăng tốc cho mạng toàn cầu bằng **Global Accelerator** (Accelerated VPN – dùng với TGW)

### Route Propagation

> 📖 **Định nghĩa:** Xem *Static vs Dynamic routing* ở bảng trên.

- **Static**: route on-prem `10.0.0.1/24 → CGW`; route AWS `10.3.0.0/20 → VGW`
- **Dynamic (BGP)**: chia sẻ route tự động; chỉ cần khai báo **ASN** của CGW và VGW; bật **route propagation** trên route table

### VPN & Internet Access

> 📖 **Định nghĩa:** Câu hỏi: on-prem có đi Internet **qua VPC** được không?

| Kiến trúc | Kết quả |
|---|---|
| On-prem → VPN/DX → **NAT Gateway** → IGW | ❌ **Không được** (NAT GW không nhận traffic từ VPN/DX) |
| On-prem → VPN/DX → **NAT Instance** (tự quản lý) → IGW | ✅ Được |
| Ngược lại: VPC private → VPN → **NAT on-prem** → Internet | ✅ Được |

### VPN CloudHub

> 📖 **Định nghĩa:** Xem bảng trên.

- Tới **10 CGW** mỗi VGW
- Hub-and-spoke **giá rẻ** cho kết nối chính hoặc dự phòng giữa các site
- Liên lạc an toàn giữa site; **đi qua Internet công cộng**
- Làm **failover** giữa các văn phòng on-prem

### VPN tới nhiều VPC & Shared Services VPC

> 📖 **Định nghĩa:** **Shared Services VPC** là VPC trung tâm chứa dịch vụ dùng chung (AD, proxy, DNS) cho các VPC khác.

- Khách hàng VPN: AWS khuyến nghị **một VPN connection riêng cho mỗi VPC** (hoặc dùng **TGW**); với DX nên dùng **Direct Connect Gateway**
- **Shared Services VPC**: VPN on-prem ↔ Shared Services VPC; **replicate dịch vụ** hoặc đặt **proxy** ở đó; các VPC khác **peering** vào Shared Services (không cần VPN riêng)

### Client VPN

> 📖 **Định nghĩa:** Xem bảng trên.

- Kết nối từ máy tính bằng **OpenVPN** vào VPC (dùng IP private) và **on-prem** (qua S2S VPN)
- **Tương thích VPC peering** (truy cập VPC peer)
- Truy cập **on-prem** qua Client VPN → VPC → S2S VPN
- **Internet access**: Client VPN ENI trong subnet → NAT GW → IGW (route `0.0.0.0/0`)
- **Kết hợp Transit Gateway** để truy cập nhiều VPC và on-prem (qua DX)
- Xác thực: Active Directory, **SAML (federated)**, mutual certificate

## 🎯 Mẹo thi

- "Kết nối on-prem nhanh, mã hóa, rẻ, chấp nhận Internet" → **Site-to-Site VPN**
- "Không muốn cập nhật route thủ công" → **BGP (dynamic routing)**
- "On-prem đi Internet qua NAT Gateway trong VPC" → ❌ → NAT Instance hoặc NAT on-prem
- "Nối 5 chi nhánh với nhau qua AWS giá rẻ" → **VPN CloudHub**
- "Nhân viên làm việc từ xa truy cập VPC và on-prem" → **Client VPN** (+ SAML/AD)
- "VPN cho mạng toàn cầu, giảm jitter" → **Accelerated Site-to-Site VPN** (Global Accelerator)
