# AWS Storage Gateway

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Storage Gateway** | Dịch vụ **cầu nối** giữa lưu trữ on-prem và AWS: ứng dụng on-prem dùng giao thức quen thuộc (NFS, SMB, iSCSI) trong khi dữ liệu lưu trên S3/EBS/Glacier. |
| **S3 File Gateway** | Gateway cho phép truy cập **S3 bucket qua NFS/SMB**, cache dữ liệu dùng gần nhất. |
| **Volume Gateway** | Gateway cung cấp **block storage iSCSI** lưu trên S3, sao lưu bằng **EBS snapshot**. |
| **Cached volume** | Volume Gateway giữ **dữ liệu chính trên S3**, chỉ cache dữ liệu gần đây on-prem. |
| **Stored volume** | Volume Gateway giữ **toàn bộ dữ liệu on-prem**, backup định kỳ lên S3. |
| **Tape Gateway** | Gateway giả lập **thư viện băng từ ảo (VTL)** qua iSCSI, lưu trên S3 và Glacier. |
| **RefreshCache API** | API yêu cầu File Gateway làm mới danh sách file khi object S3 thay đổi từ bên ngoài. |

## Nội dung chính

### Use case

> 📖 **Định nghĩa:** **Tiered storage** là dữ liệu nóng lưu cục bộ, dữ liệu lạnh đẩy lên cloud.

- **Disaster recovery**, **backup & restore**, **tiered storage**, **cache on-prem & truy cập file độ trễ thấp**
- 3 loại: **S3 File Gateway, Volume Gateway, Tape Gateway**
- Triển khai dạng **VM** (VMware, Hyper-V, KVM) hoặc **hardware appliance**
- Kết nối qua **Internet hoặc Direct Connect**, mã hóa in transit

### S3 File Gateway

> 📖 **Định nghĩa:** Xem bảng trên.

- Bucket truy cập bằng **NFS và SMB**
- **Cache** dữ liệu dùng gần nhất
- Hỗ trợ **S3 Standard, Standard-IA, One Zone-IA, Intelligent-Tiering**
- Sang **Glacier bằng Lifecycle Policy**
- Mỗi gateway truy cập bucket bằng **IAM role**
- **SMB tích hợp Active Directory** để xác thực user
- **Mở rộng**: S3 Events → Lambda; dữ liệu dùng được bởi **Athena, Redshift Spectrum, EMR**; **CRR** sang region khác; nhiều gateway ở nhiều văn phòng đọc **read-only replica**
- **Versioning**: khôi phục file/cả file system về phiên bản trước → gọi **RefreshCache** để gateway biết
- **Object Lock**: dữ liệu **WORM** qua File Gateway (sửa/đổi tên tạo **version mới**, bản khóa giữ nguyên)

### Volume Gateway

> 📖 **Định nghĩa:** Xem *Cached / Stored volume* ở bảng trên.

- **Block storage iSCSI**, backed by S3
- Sao lưu bằng **EBS snapshot** → restore volume on-prem (hoặc tạo EBS trên AWS)
- **Cached volumes**: độ trễ thấp cho dữ liệu **gần đây**
- **Stored volumes**: **toàn bộ dataset on-prem**, backup định kỳ lên S3

### Tape Gateway

> 📖 **Định nghĩa:** Xem bảng trên.

- Công ty vẫn backup bằng **băng từ vật lý** → giữ nguyên quy trình nhưng trên cloud
- **Virtual Tape Library (VTL)** backed by **S3 và Glacier** (băng archive vào **Glacier / Deep Archive**)
- Dùng quy trình backup sẵn có qua **iSCSI**
- Tương thích phần mềm backup phổ biến

### Bảng tổng hợp

> 📖 **Định nghĩa:** **Backend storage** là nơi dữ liệu thực sự nằm trên AWS.

| Gateway | Giao thức on-prem | Lưu trên AWS |
|---|---|---|
| **S3 File** | **NFS / SMB** | S3 (mọi class trừ Glacier trực tiếp; Glacier qua lifecycle) |
| **Volume** | **iSCSI** | S3 + **EBS snapshot** |
| **Tape** | **iSCSI VTL** | S3 + **Glacier / Deep Archive** |
| 🆕 **FSx File Gateway** | SMB | **FSx for Windows** (⚠️ AWS đã ngừng nhận khách hàng mới — kiểm tra lại) |

## 🎯 Mẹo thi

- "Server on-prem truy cập S3 qua NFS/SMB, cache cục bộ" → **S3 File Gateway**
- "Người dùng Windows dùng share SMB với AD, dữ liệu trên S3" → **S3 File Gateway (SMB + AD)**
- "Block storage iSCSI backup lên AWS" → **Volume Gateway**
- "Toàn bộ dữ liệu cần ở on-prem, backup lên AWS" → **Stored volumes**
- "Thay thư viện băng từ vật lý" → **Tape Gateway**
- "File sửa từ phía S3 không hiện trên gateway" → **RefreshCache**
- "Dữ liệu qua gateway phải WORM" → **S3 Object Lock**
