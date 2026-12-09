# Amazon WorkSpaces, AppStream 2.0 & AWS Device Farm ⛔

[⬅ Về mục lục section](README.md)

> ⛔ **Ngoài phạm vi SAP-C03:** **WorkSpaces, AppStream 2.0** (nhóm End User Computing) và **Device Farm** đã bị bỏ khỏi danh sách in-scope. Giữ lại để tham khảo, ưu tiên thấp; có thể gặp làm phương án nhiễu. Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **VDI (Virtual Desktop Infrastructure)** | Hạ tầng cung cấp **máy tính để bàn ảo** chạy trên server, người dùng truy cập từ xa. |
| **Amazon WorkSpaces** | Dịch vụ **desktop ảo managed** (Windows/Linux), thay VDI on-prem; trả theo giờ hoặc tháng. |
| **WorkSpaces Application Manager (WAM)** | Triển khai & quản lý ứng dụng dạng **container ứng dụng ảo hóa** trên WorkSpaces. |
| **IP Access Control Group** | Danh sách **IP/CIDR được phép kết nối** tới WorkSpaces (giống security group). |
| **Cross-Region Redirection** | Dùng **DNS (Route 53)** chuyển người dùng sang WorkSpaces ở **region dự phòng** khi region chính lỗi. |
| **Amazon AppStream 2.0** | Dịch vụ **stream ứng dụng desktop** tới **trình duyệt web**, không cần VDI. |
| **AWS Device Farm** | Dịch vụ **kiểm thử ứng dụng web và mobile** trên **trình duyệt và thiết bị thật**. |

## Nội dung chính

### Amazon WorkSpaces ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- **Cloud desktop** managed, an toàn → loại bỏ quản lý **VDI on-prem**
- Giá: **on-demand (theo giờ)** hoặc **monthly**
- Bảo mật, mã hóa, cô lập mạng
- Tích hợp **Microsoft Active Directory**

### WAM, Windows Updates, Maintenance Windows ⛔

> 📖 **Định nghĩa:** **AlwaysOn** – WorkSpace luôn chạy; **AutoStop** – tự dừng khi không dùng (tiết kiệm).

- **WAM**: provision ứng dụng ở quy mô lớn, giữ cập nhật
- **Windows Update** bật mặc định; bạn kiểm soát tần suất
- **Maintenance windows**:
  - **AlwaysOn**: mặc định **00h–04h sáng Chủ nhật**
  - **AutoStop**: tự khởi động **mỗi tháng một lần** để cài bản cập nhật
  - **Manual**: tự định nghĩa cửa sổ và tự bảo trì

### Cross-Region Redirection ⛔

> 📖 **Định nghĩa:** Xem bảng trên. **Connection alias** là tên miền (FQDN) dùng chung cho WorkSpaces ở nhiều region.

- Route 53 **TXT record failover** cho `desktop.example.com` → connection alias trỏ tới region chính hoặc region dự phòng (theo **health check/alarm**)
- Dữ liệu người dùng lưu bền (vd **WorkDocs**/profile)
- ⚠️ Region dự phòng dùng **AD Connector** (slide: không dùng được **AWS Managed Microsoft AD multi-region** cho trường hợp này)

### IP Access Control Groups ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- Danh sách IP/CIDR người dùng được phép kết nối từ đó
- Người dùng qua **VPN hoặc NAT** → phải cho phép **IP public của VPN/NAT** đó

### AppStream 2.0 ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- **Stream ứng dụng desktop**, giao tới mọi máy tính **không cần provision hạ tầng**
- Ứng dụng chạy **trong trình duyệt web**

### AppStream 2.0 vs WorkSpaces ⛔

> 📖 **Định nghĩa:** **Application streaming** chỉ stream **một ứng dụng**; **VDI** cung cấp **toàn bộ desktop**.

| **WorkSpaces** | **AppStream 2.0** |
|---|---|
| **VDI và desktop** đầy đủ, managed | **Stream một ứng dụng** tới trình duyệt (không cần VDI) |
| User kết nối VDI, mở ứng dụng native hoặc WAM | **Mọi thiết bị có trình duyệt** |
| On-demand hoặc always on | **Chọn instance type theo ứng dụng** (CPU, RAM, **GPU**) |

### AWS Device Farm ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- Test trên **trình duyệt và thiết bị mobile thật**
- **Tự động hóa** bằng framework test
- Nâng cao chất lượng app web/mobile
- Sinh **video và log** ghi lại lỗi
- **Đăng nhập từ xa** vào thiết bị để debug

## 🎯 Mẹo thi

- "Thay VDI on-prem cho 2.000 nhân viên" → **WorkSpaces**
- "Chỉ cho truy cập WorkSpaces từ IP văn phòng" → **IP Access Control Group** (nhớ IP public của NAT/VPN)
- "WorkSpaces vẫn dùng được khi region lỗi" → **Cross-Region Redirection** (Route 53 + connection alias)
- "Cung cấp phần mềm CAD cần GPU qua trình duyệt" → **AppStream 2.0**
- "Test app trên hàng trăm thiết bị Android/iOS thật" → **Device Farm**
