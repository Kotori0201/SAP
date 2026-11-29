# Application Discovery Service, MGN, Elastic Disaster Recovery & Migration Evaluator

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Application Discovery Service** | Dịch vụ **thu thập thông tin server on-prem** (cấu hình, hiệu năng, phụ thuộc) để **lập kế hoạch migration**. |
| **Agentless Discovery** | Thu thập qua **Agentless Collector** (gói OVA cài trên VMware) – inventory VM, CPU/RAM/disk, **không phụ thuộc OS**. |
| **Agent-based Discovery** | Cài **Discovery Agent** trên từng server – thu thập **process đang chạy** và **kết nối mạng giữa các hệ thống**. |
| **AWS Migration Hub** | Nơi **theo dõi tập trung** tiến độ migration và xem dữ liệu discovery. |
| **AWS Application Migration Service (MGN)** | Giải pháp **rehost (lift-and-shift)**: replicate liên tục server vật lý/ảo/cloud sang AWS rồi **cutover**; kế nhiệm CloudEndure Migration và SMS. |
| **AWS Elastic Disaster Recovery (DRS)** | Dịch vụ **DR**: replicate liên tục mức block server sang AWS, **failover trong vài phút**, hỗ trợ **failback**; trước là CloudEndure DR. |
| **AWS Migration Evaluator** | Dịch vụ xây **business case** (chi phí) cho migration dựa trên dữ liệu thực tế on-prem. |
| **CMDB** | *Configuration Management Database* – cơ sở dữ liệu cấu hình IT của doanh nghiệp. |

## Nội dung chính

### Application Discovery Service

> 📖 **Định nghĩa:** Xem bảng trên. **Dependency mapping** là bản đồ các server/ứng dụng phụ thuộc nhau.

- Lập kế hoạch migration bằng thông tin **utilization** và **dependency mapping**
- **Agentless** (Agentless Collector, OVA trên VMware): inventory VM, cấu hình, lịch sử CPU/RAM/disk; **OS agnostic**
- **Agent-based** (Discovery Agent): cấu hình hệ thống, hiệu năng, **process đang chạy**, **kết nối mạng giữa các hệ thống**; hỗ trợ Windows Server, Amazon Linux, Ubuntu, RHEL, CentOS, SUSE…
- Kết quả export **CSV** hoặc xem trong **Migration Hub**
- **Data exploration**: dữ liệu tự lưu vào **S3** định kỳ → truy vấn bằng **Athena** (query có sẵn hoặc tùy chỉnh, vd loại process trên từng server) → **QuickSight**; upload thêm **CMDB export**

### Application Migration Service (MGN)

> 📖 **Định nghĩa:** **Cutover** là thời điểm chuyển hệ thống thật sang chạy trên AWS.

- **Rehost**, đơn giản hóa migrate ứng dụng
- Chuyển server **vật lý, ảo, cloud** chạy native trên AWS
- Hỗ trợ nhiều platform, OS, database
- **Downtime tối thiểu**, giảm chi phí
- Luồng: cài **AWS Replication Agent** → **continuous replication** vào **staging** (EC2/EBS giá rẻ) → **cutover** sang **EC2 production**

### Elastic Disaster Recovery (DRS)

> 📖 **Định nghĩa:** **Failback** là chuyển hệ thống từ môi trường DR **trở về** môi trường gốc sau khi sự cố được khắc phục.

- Khôi phục nhanh server vật lý, ảo, cloud **vào AWS**
- Bảo vệ **DB quan trọng** (Oracle, MySQL, SQL Server), ứng dụng enterprise (**SAP**), chống **ransomware**
- **Replicate liên tục mức block** (độ trễ **vài giây**)
- **Failover trong vài phút**, hỗ trợ **failback**

### Chiến lược on-prem với AWS

> 📖 **Định nghĩa:** **Amazon Linux 2 VM image** là bản Amazon Linux tải về chạy được on-prem.

- Tải **Amazon Linux 2 AMI dạng VM** (.iso) cho VMware, KVM, VirtualBox, Hyper-V
- **Application Discovery Service** → thu thập & lập kế hoạch, theo dõi qua **Migration Hub**
- **MGN** → replicate tăng dần server đang chạy, migrate **toàn bộ VM**
- **DRS** → khôi phục workload on-prem lên AWS
- **DMS** → replicate DB on-prem → AWS, AWS → AWS, **AWS → on-prem**

### Migration Evaluator

> 📖 **Định nghĩa:** **Business case** là tài liệu chứng minh lợi ích chi phí/giá trị của việc migration.

- Xây **business case dựa trên dữ liệu**
- Baseline rõ ràng hiện trạng
- Cài **Agentless Collector** để discovery rộng; snapshot footprint on-prem, phụ thuộc server
- Có thể **import dữ liệu** từ công cụ bên thứ 3 hoặc Application Discovery Service
- Kết quả: **Quick Insights report** (chi phí) và **business case** với hướng dẫn chuyên gia
- 🆕 AWS đã giới thiệu **AWS Transform** (agentic AI hỗ trợ migration/modernization VMware, mainframe, .NET) — kiểm tra lại phạm vi

## 🎯 Mẹo thi

- "Cần biết server nào phụ thuộc server nào, process nào đang chạy" → **Discovery Agent (agent-based)**
- "Chỉ có VMware, không được cài agent" → **Agentless Collector**
- "Phân tích dữ liệu discovery bằng SQL" → **Migration Hub data exploration (S3 + Athena)**
- "Lift-and-shift hàng trăm server, downtime thấp" → **MGN**
- "DR cho server on-prem lên AWS, RPO giây, RTO phút" → **Elastic Disaster Recovery**
- "Xây business case chi phí trước khi migrate" → **Migration Evaluator**
- "Theo dõi tiến độ migration nhiều công cụ" → **Migration Hub**
