# AWS Elastic Beanstalk

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Elastic Beanstalk** | Dịch vụ PaaS **hướng developer**: upload code, Beanstalk tự dựng EC2, ASG, ELB, RDS… và quản lý triển khai; **miễn phí**, chỉ trả cho tài nguyên bên dưới. |
| **Environment** | Một bộ tài nguyên chạy một phiên bản ứng dụng (dev, prod…). |
| **Web server tier** | Môi trường xử lý request HTTP (**ELB + EC2**). |
| **Worker tier** | Môi trường xử lý tác vụ nền từ **SQS** (**SQS + EC2**). |
| **Swap URLs (CNAME swap)** | Hoán đổi DNS giữa hai environment để chuyển toàn bộ traffic sang bản mới (blue/green). |
| **cron.yaml** | File định nghĩa **tác vụ định kỳ** cho worker environment. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** **Replatform** là chuyển ứng dụng lên nền tảng managed với thay đổi nhỏ.

- Góc nhìn **developer** để deploy ứng dụng trên AWS, dùng các thành phần quen thuộc (EC2, ASG, ELB, RDS)
- Vẫn **toàn quyền cấu hình** từng thành phần
- Platform: Go, Java SE, Java/Tomcat, .NET/IIS, Node.js, PHP, Python, Ruby, Packer Builder, Docker (single, multi, preconfigured)
- Rất tốt để **Replatform** ứng dụng từ on-prem lên cloud
- Managed: OS & cấu hình instance do Beanstalk lo, **chiến lược deploy cấu hình được**; developer chỉ lo **code**

### Ba mô hình kiến trúc

> 📖 **Định nghĩa:** Xem *Web server tier* và *Worker tier* ở bảng trên.

| Mô hình | Dùng cho |
|---|---|
| **Single instance** (Elastic IP) | **Dev** |
| **LB + ASG** (Multi-AZ, RDS Multi-AZ) | **Production** web app |
| **ASG only** | **Non-web** production (worker…) |

### Web Server vs Worker

> 📖 **Định nghĩa:** **Offload** là chuyển tác vụ nặng ra khỏi luồng xử lý request chính.

- Tác vụ **lâu** → đẩy sang **worker environment** (vd xử lý video, tạo file zip)
- Tách ứng dụng thành **hai tier** là mô hình phổ biến
- **Tác vụ định kỳ** khai báo trong **`cron.yaml`**
- Web tier `PUT` message vào **SQS** → Worker tier poll và xử lý

### Blue/Green trên Beanstalk

> 📖 **Định nghĩa:** Xem *Swap URLs* ở bảng trên.

- **Không phải tính năng trực tiếp** của Beanstalk
- **Zero downtime**: tạo environment mới (green) deploy v2, kiểm thử độc lập, rollback nếu lỗi
- Có thể dùng **Route 53 weighted** chuyển một phần traffic sang green
- Xong → **Swap URLs** (DNS swap)

## 🎯 Mẹo thi

- "Developer chỉ muốn deploy code, ít quản lý hạ tầng" → **Elastic Beanstalk**
- "Tác vụ nền lâu tách khỏi web" → **Worker tier (SQS)**
- "Chạy job định kỳ trong Beanstalk" → **cron.yaml** ở worker
- "Deploy không downtime, rollback nhanh" → **blue/green + Swap URLs**
