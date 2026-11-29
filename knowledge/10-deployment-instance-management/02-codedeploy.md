# AWS CodeDeploy

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS CodeDeploy** | Dịch vụ managed **tự động triển khai** ứng dụng lên **EC2/on-prem, ASG, ECS và Lambda**. |
| **appspec.yml** | File mô tả **cách deploy**: file nào chép đi đâu, chạy script nào ở mỗi **lifecycle hook**. |
| **In-place deployment** | Cập nhật ứng dụng **trên chính các instance hiện có** (theo đợt). |
| **Blue/Green deployment** | Tạo **tập tài nguyên mới** (instance/ASG/task set/version) với bản mới, chuyển traffic sang rồi bỏ bản cũ. |
| **Lifecycle hook (CodeDeploy)** | Điểm chạy script/test trong quá trình deploy (BeforeInstall, AfterInstall, ValidateService…). |
| **Traffic shifting** | Chuyển dần traffic sang bản mới theo kiểu **Canary, Linear hoặc AllAtOnce**. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** Xem bảng trên.

- Deploy tự động tới nhiều EC2 **không do Beanstalk quản lý**
- Thay thế cho công cụ mã nguồn mở (Ansible, Terraform, Chef, Puppet)
- Đích: **EC2, ASG, ECS, Lambda** (và on-prem server)

### CodeDeploy → EC2

> 📖 **Định nghĩa:** **Deployment configuration** là quy tắc bao nhiêu instance được cập nhật mỗi lần (OneAtATime, HalfAtATime, AllAtOnce, custom).

- Khai báo bằng **appspec.yml** + **deployment strategy**
- **In-place update** trên fleet EC2 (vd một nửa trước, nửa còn lại sau)
- **Hooks** kiểm tra sau mỗi giai đoạn

### CodeDeploy → ASG

> 📖 **Định nghĩa:** Xem *In-place* và *Blue/Green* ở bảng trên.

- **In-place**: cập nhật instance hiện có; instance **mới do ASG tạo** cũng được deploy tự động
- **Blue/Green**: tạo **ASG mới** (copy settings), chọn **giữ instance cũ bao lâu**; **bắt buộc có ELB**

### CodeDeploy → Lambda

> 📖 **Định nghĩa:** **Lambda alias** trỏ tới version; CodeDeploy dịch chuyển trọng số alias giữa hai version.

- **Traffic shifting** qua alias
- **Pre-traffic** và **Post-traffic hooks** (Lambda chạy test) để kiểm chứng
- **Rollback tự động** theo **CloudWatch Alarm**
- **SAM** dùng CodeDeploy natively

### CodeDeploy → ECS

> 📖 **Định nghĩa:** **Task set** là tập task ECS của một phiên bản trong blue/green deployment.

- Hỗ trợ **Blue/Green** cho **ECS và Fargate**
- Cấu hình trong **ECS service definition**
- Tạo **task set mới**, ALB chuyển traffic sang; ổn định X phút thì **terminate task set cũ**
- Hỗ trợ **Canary** (vd `Canary10Percent5Minutes`)
- 🆕 ECS nay có **blue/green native** (không cần CodeDeploy) — đối chiếu tài liệu

## 🎯 Mẹo thi

- "Deploy tự động lên EC2/on-prem không dùng Beanstalk" → **CodeDeploy**
- "Blue/green với ASG" → CodeDeploy tạo **ASG mới**, **bắt buộc ELB**
- "Lambda 10% traffic 5 phút rồi 100%, rollback theo alarm" → **CodeDeploy canary + alias + CloudWatch Alarm**
- "ECS blue/green canary" → **CodeDeploy** với task set
- "Chạy test trước khi chuyển traffic Lambda" → **Pre-traffic hook**
