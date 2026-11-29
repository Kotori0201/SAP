# AWS Systems Manager & AWS Cloud Map

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Systems Manager (SSM)** | Bộ công cụ **quản lý EC2 và server on-prem quy mô lớn**: chạy lệnh, vá lỗi, phiên shell, tự động hóa, inventory; **miễn phí** (đa số tính năng). |
| **SSM Agent** | Phần mềm cài trên máy để SSM điều khiển; **cài sẵn** trên Amazon Linux và một số Ubuntu AMI. |
| **SSM Document** | Tài liệu JSON/YAML mô tả hành động (script, cấu hình) mà SSM thực thi. |
| **Run Command** | Chạy document/lệnh trên **nhiều instance**, **không cần SSH**. |
| **SSM Automation** | Chạy **runbook** nhiều bước tự động (vd tạo AMI, khắc phục sự cố). |
| **Patch Manager** | Tự động **vá lỗi OS/ứng dụng** theo patch baseline và maintenance window. |
| **Session Manager** | Mở **shell an toàn** vào EC2/on-prem **không cần SSH, bastion, key**, có log phiên. |
| **OpsCenter** | Nơi tập trung xử lý **OpsItem** (sự cố, cảnh báo) với thông tin liên quan và runbook. |
| **AWS Cloud Map** | Dịch vụ **service discovery** managed: đăng ký vị trí, thuộc tính, sức khỏe của service để ứng dụng tra cứu động. |

## Nội dung chính

### Tổng quan Systems Manager

> 📖 **Định nghĩa:** Xem bảng trên.

- Quản lý **EC2 và on-prem** quy mô lớn; insight vận hành; phát hiện vấn đề
- **Tự động vá** để tuân thủ
- **Windows và Linux**
- Tích hợp **CloudWatch** và **AWS Config**
- **Miễn phí**

### Cách hoạt động

> 📖 **Định nghĩa:** **Managed node** là máy đã có SSM Agent và đăng ký với SSM.

- Cài **SSM Agent** lên máy cần quản lý
- Instance không điều khiển được bằng SSM → **thường do agent** (hoặc mạng/IAM)
- EC2 cần **IAM role** cho phép SSM (vd `AmazonSSMManagedInstanceCore`)
- Instance private không Internet → cần **VPC endpoint** cho `ssm`, `ssmmessages`, `ec2messages`

### Run Command

> 📖 **Định nghĩa:** **Rate control / Error control** là giới hạn số máy chạy cùng lúc và ngưỡng lỗi để dừng.

- Chạy document hoặc lệnh trên **nhiều instance** (theo **resource group / tag**)
- **Rate control / Error control**
- Tích hợp **IAM & CloudTrail**
- **Không cần SSH**; kết quả hiện trên console

### Chạy lệnh trước khi ASG terminate instance

> 📖 **Định nghĩa:** **Terminating:Wait** là trạng thái instance bị giữ lại bởi lifecycle hook trước khi terminate.

1. ASG **Lifecycle Hook** đặt instance vào **Terminating:Wait**
2. **EventBridge** bắt sự kiện
3. Kích hoạt **SSM Automation** document → `SendCommand` (vd gom log, deregister) trước khi terminate

### Patch Manager – các bước

> 📖 **Định nghĩa:** **Patch baseline** là quy tắc chọn bản vá được phép; **Patch group** là nhóm instance theo tag; **Maintenance window** là khung giờ cho phép thực hiện tác vụ.

1. Định nghĩa **patch baseline** (một hoặc nhiều theo môi trường)
2. Định nghĩa **patch group** theo tag (`Patch Group`: dev, test, prod)
3. Định nghĩa **Maintenance Window** (lịch, thời lượng, target, task)
4. Thêm Run Command **`AWS-RunPatchBaseline`** vào task (Linux & Windows)
5. Đặt **rate control** (concurrency, error threshold)
6. Theo dõi tuân thủ bằng **SSM Inventory** / Patch compliance
- 🆕 **Patch policies** trong **Quick Setup** vá toàn org

### Session Manager

> 📖 **Định nghĩa:** Xem bảng trên.

- Truy cập qua Console, CLI, SDK
- **Không cần** SSH, bastion host, SSH key; không mở port 22
- Linux, macOS, Windows
- **Log kết nối và lệnh đã chạy** → **S3** hoặc **CloudWatch Logs**
- **CloudTrail** ghi sự kiện `StartSession`
- Quyền kiểm soát bằng **IAM**

### OpsCenter

> 📖 **Định nghĩa:** **OpsItem** là một vấn đề/sự kiện/cảnh báo vận hành cần xử lý.

- Gom thông tin để giải quyết OpsItem: **Config changes**, **CloudTrail logs**, **CloudWatch Alarms**, **CloudFormation stack info**
- Cung cấp **Automation runbooks** để khắc phục
- **EventBridge** hoặc **CloudWatch Alarm** tạo OpsItem

### AWS Cloud Map

> 📖 **Định nghĩa:** Xem bảng trên.

- Không có Cloud Map: đổi phiên bản backend → **phải sửa code** frontend
- Có Cloud Map: cập nhật endpoint v1 → v2 trong Cloud Map → frontend **tra cứu động** → kết nối v2
- **Health check tích hợp** (ngừng gửi traffic tới endpoint lỗi)
- Truy vấn qua **SDK, API hoặc DNS**
- Là nền tảng của **ECS Service Discovery / Service Connect**

## 🎯 Mẹo thi

- "Chạy script trên 500 instance không SSH" → **Run Command**
- "Vá OS theo lịch cho dev/prod khác nhau" → **Patch Manager** + patch group (tag) + maintenance window
- "Shell vào instance private, không bastion, có audit" → **Session Manager** (+ VPC endpoints nếu không Internet)
- "Instance không xuất hiện trong SSM" → kiểm tra **agent, IAM role, đường mạng**
- "Gom log trước khi ASG terminate" → **lifecycle hook + EventBridge + SSM Automation**
- "Một nơi xử lý sự cố vận hành kèm runbook" → **OpsCenter**
- "Frontend tìm backend động, không sửa code khi đổi version" → **Cloud Map**
