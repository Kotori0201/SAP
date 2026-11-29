# AWS Direct Connect (DX)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Direct Connect** | **Kết nối mạng riêng, chuyên dụng** từ mạng của bạn tới AWS tại **Direct Connect location**, không đi qua Internet. |
| **Direct Connect location** | Trung tâm dữ liệu đối tác nơi router AWS và router khách hàng/đối tác kết nối vật lý. |
| **VIF (Virtual Interface)** | Giao diện logic (VLAN) trên DX: **Public VIF, Private VIF, Transit VIF**. |
| **Dedicated connection** | Cổng Ethernet vật lý **dành riêng** cho một khách hàng. |
| **Hosted connection** | Kết nối do **đối tác DX** cung cấp, dung lượng linh hoạt. |
| **LAG (Link Aggregation Group)** | Gộp nhiều kết nối DX thành **một kết nối logic** để tăng băng thông và chịu lỗi. |
| **Direct Connect Gateway (DXGW)** | Tài nguyên **global** để một DX kết nối tới **nhiều VPC ở nhiều region** (cùng hoặc khác account). |
| **SiteLink** | Tính năng gửi dữ liệu **giữa các DX location** (giữa các data center của bạn) **không đi qua region AWS**. |
| **MACsec** | Mã hóa lớp 2 (IEEE 802.1AE) trên kết nối DX dedicated. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** Xem bảng trên.

- Kết nối **chuyên dụng, riêng tư** từ mạng remote tới VPC
- Thiết lập kết nối giữa DC của bạn và **DX location**
- **Đắt hơn VPN**
- Truy cập dịch vụ AWS qua **VIF**
- **Bỏ qua ISP**, giảm chi phí mạng, **tăng băng thông và ổn định**
- ⚠️ **Không dự phòng mặc định** → cần DX thứ hai hoặc **VPN dự phòng**

### Virtual Interfaces

> 📖 **Định nghĩa:** Xem *VIF* ở bảng trên.

| VIF | Kết nối tới |
|---|---|
| **Public VIF** | **Endpoint public** của AWS (S3, EC2 API, mọi dịch vụ AWS) |
| **Private VIF** | Tài nguyên **trong VPC** (EC2, ALB…) qua VGW hoặc DXGW |
| **Transit VIF** | VPC qua **Transit Gateway** (qua DXGW) |

- **Interface VPC Endpoint** truy cập được qua **Private VIF**

### Connection Types

> 📖 **Định nghĩa:** Xem *Dedicated / Hosted* ở bảng trên.

| **Dedicated** | **Hosted** |
|---|---|
| **1 Gbps – 400 Gbps** | **50 Mbps – 25 Gbps** |
| Cổng vật lý riêng; yêu cầu gửi **AWS trước**, đối tác hoàn tất | Yêu cầu qua **đối tác DX** |
| | **Thêm/bớt capacity theo nhu cầu** |

- ⚠️ **Thời gian thiết lập thường > 1 tháng**

### Encryption

> 📖 **Định nghĩa:** **VPN over DX** là chạy IPsec VPN trên kết nối DX (qua Public VIF) để mã hóa.

- Dữ liệu trên DX **không mã hóa** nhưng **riêng tư**
- **DX + VPN** = kết nối riêng **mã hóa IPsec** (VPN qua **Public VIF**)
- Bảo mật thêm nhưng phức tạp hơn một chút
- 🆕 **MACsec** cho dedicated connection 10/100/400 Gbps

### LAG

> 📖 **Định nghĩa:** Xem bảng trên.

- Tăng tốc độ và failover bằng **gộp các kết nối DX**
- Tới **4 kết nối** (active-active)
- Thêm kết nối dần theo thời gian
- Điều kiện: **dedicated**, **cùng băng thông**, **cùng DX endpoint**
- Đặt **số kết nối tối thiểu** để LAG hoạt động

### Direct Connect Gateway

> 📖 **Định nghĩa:** Xem bảng trên.

- Một DX tới **một hoặc nhiều VPC ở nhiều region** (cùng/khác account) → **phải dùng DXGW**
- DXGW + **Transit Gateway**: DX → DXGW → TGW ở mỗi region → nhiều VPC (kèm VPN connection dự phòng)

### High Availability

> 📖 **Định nghĩa:** **Resiliency model** là mức dự phòng: nhiều kết nối, nhiều location, VPN backup.

| Mô hình | Mô tả |
|---|---|
| **Maximum resiliency** | **Nhiều kết nối ở nhiều DX location** (mỗi location ≥ 2 kết nối) |
| **High resiliency** | Một kết nối ở **mỗi** trong 2 DX location |
| **Backup VPN** | DX chính + **Site-to-Site VPN** dự phòng (rẻ) |
| **Active-Active VPN** | Hai data center, mỗi nơi một VPN tới VGW |

### SiteLink

> 📖 **Định nghĩa:** Xem bảng trên.

- Gửi dữ liệu **từ DX location này tới DX location khác**, **bỏ qua AWS Region**
- Use case: mạng riêng **giữa các data center on-prem** bằng cách nối chúng vào DX location
- Dữ liệu đi **đường nhanh nhất** giữa các DX location

## 🎯 Mẹo thi

- "Băng thông ổn định, riêng tư, khối lượng lớn" → **Direct Connect**
- "Cần kết nối trong 1 tuần" → **VPN** (DX mất > 1 tháng)
- "DX nhưng dữ liệu phải mã hóa" → **VPN over DX (Public VIF)** hoặc **MACsec**
- "DX tới VPC ở 3 region" → **Direct Connect Gateway**
- "DX tới hàng chục VPC, transitive" → **DXGW + Transit Gateway (Transit VIF)**
- "Truy cập S3 qua DX không đi Internet" → **Public VIF** hoặc **Private VIF + S3 interface endpoint**
- "Dự phòng DX rẻ" → **Site-to-Site VPN backup**
- "Dự phòng tối đa" → **nhiều kết nối ở nhiều DX location**
- "Tăng băng thông DX hiện có" → **LAG** (cùng tốc độ, cùng endpoint)
- "Nối 2 data center của công ty qua mạng AWS" → **SiteLink**
