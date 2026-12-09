# 🆕 Cloud WAN, IPv6/dual-stack & CloudFront Origin Shield (task 1.4, 3.2)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Cloud WAN** | Dịch vụ **WAN toàn cầu managed**: nối VPC, data center, chi nhánh qua nhiều region bằng **một policy khai báo** (JSON). |
| **Core network** | Mạng lõi do AWS quản lý trong Cloud WAN, có **core network edge (CNE)** ở mỗi region khai báo. |
| **Core network policy** | Tài liệu JSON mô tả **region, segment, quy tắc gắn attachment, chia sẻ route**. |
| **Segment** | **Miền định tuyến cô lập** (vd prod, dev, shared); mặc định chỉ attachment cùng segment nói chuyện được. |
| **Network function group** | Nhóm attachment làm **service insertion** (vd firewall kiểm tra traffic giữa segment). |
| **Dual-stack** | Tài nguyên có **cả IPv4 và IPv6**. |
| **Egress-only Internet Gateway** | Cho IPv6 **đi ra** Internet, chặn kết nối khởi tạo từ ngoài vào (tương đương NAT cho IPv6). |
| **NAT64 / DNS64** | Cho workload **chỉ có IPv6** gọi được đích **chỉ có IPv4** qua NAT Gateway. |
| **CloudFront Origin Shield** | **Lớp cache bổ sung** ở một region trước origin, gom request từ các edge để **tăng cache hit, giảm tải origin**. |

## Nội dung chính

### AWS Cloud WAN

> 📖 **Định nghĩa:** Xem bảng trên. Có thể hiểu là "Transit Gateway toàn cầu do AWS vận hành, cấu hình bằng policy".

- **Attachment**: VPC, Site-to-Site VPN, Connect (SD-WAN), Direct Connect gateway, **TGW route table** (peering với Transit Gateway có sẵn).
- **Segment** thay cho việc tự quản nhiều TGW route table ở nhiều region.
- **Attachment policy**: tự gắn VPC vào segment theo **tag** (vd `env=prod` → segment prod), có thể yêu cầu duyệt.
- **Segment action**: share route giữa segment, **send-via / send-to** network function group để chèn firewall.
- Quản lý qua **AWS Network Manager**, xem topology toàn cầu.

| | **Transit Gateway** | **Cloud WAN** |
|---|---|---|
| Phạm vi | **Regional** (nối region khác bằng TGW peering) | **Toàn cầu**, một core network |
| Cấu hình | Route table, propagation, peering thủ công từng region | **Policy JSON khai báo** |
| Phân tách | Nhiều route table | **Segment** |
| Khi chọn | Vài region, kiểm soát chi tiết | **Nhiều region + chi nhánh**, muốn tự động, phân tách theo môi trường toàn cầu |

### IPv6 & dual-stack

> 📖 **Định nghĩa:** Xem bảng trên. Động lực: **phí IPv4 public** (tính theo giờ cho mọi IPv4 public từ 2024) và cạn địa chỉ IPv4.

- **VPC**: thêm khối IPv6 (/56 do Amazon cấp, BYOIP hoặc từ **IPAM**); subnet IPv6 /64.
- IPv6 là **địa chỉ public toàn cầu** → không cần NAT; ra ngoài một chiều dùng **egress-only IGW**.
- **Subnet IPv6-only** + **DNS64** + **NAT64 trên NAT Gateway** để gọi dịch vụ chỉ có IPv4.
- **ALB/NLB dual-stack**, **CloudFront** và **Global Accelerator** hỗ trợ IPv6 → client IPv6 vào được, backend vẫn IPv4.
- Security group / NACL cần rule **riêng cho IPv6** (`::/0`).
- Lộ trình di chuyển: (1) dual-stack ở rìa (CloudFront, ALB) → (2) VPC/subnet dual-stack → (3) workload mới **IPv6-only**.

### CloudFront Origin Shield

> 📖 **Định nghĩa:** Xem bảng trên.

- Bật cho từng origin, chọn **region gần origin nhất**.
- Mọi regional edge cache đi qua Origin Shield → **ít request tới origin hơn**, tránh "thundering herd".
- Hữu ích khi: người dùng ở **nhiều châu lục**, origin **đắt hoặc yếu** (on-prem, MediaPackage, ứng dụng tính toán nặng), hoặc chi phí **data transfer từ origin** cao.
- Có phí thêm theo request; với lưu lượng nhỏ, một region thì không cần.

## 🎯 Mẹo thi

- "Mạng toàn cầu 10 region + 50 chi nhánh SD-WAN, tách prod/dev, cấu hình tập trung" → **Cloud WAN** với segment.
- "Giảm chi phí IPv4 public, client mới dùng IPv6" → **dual-stack** ở ALB/CloudFront, workload mới **IPv6-only + NAT64/DNS64**.
- "Instance chỉ IPv6 cần ra Internet nhưng không nhận kết nối vào" → **egress-only Internet Gateway**.
- "Origin on-prem quá tải do nhiều edge location cùng lấy nội dung" → **CloudFront Origin Shield**.
