# VPC Endpoints & AWS PrivateLink

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **VPC Endpoint** | Cho phép kết nối tới dịch vụ AWS **qua mạng private** thay vì Internet; không cần IGW/NAT. |
| **Gateway Endpoint** | Endpoint dạng **target trong route table**, chỉ cho **S3 và DynamoDB**, **miễn phí**. |
| **Interface Endpoint** | Endpoint dạng **ENI có IP private** trong subnet, cho **hầu hết dịch vụ AWS** (dùng PrivateLink), tính phí theo giờ + GB. |
| **Endpoint policy** | Policy JSON gắn vào endpoint để **giới hạn hành động/tài nguyên** truy cập qua endpoint. |
| **Private DNS** | Tùy chọn để **hostname public của dịch vụ** phân giải về **IP private** của interface endpoint. |
| **AWS PrivateLink (VPC Endpoint Service)** | Cách **expose dịch vụ của bạn** cho hàng nghìn VPC (của mình hoặc account khác) **riêng tư**, qua **NLB** phía provider và **ENI** phía consumer. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** Xem bảng trên.

- Kết nối dịch vụ AWS **qua mạng private**
- **Scale ngang, dự phòng** sẵn
- Không cần IGW, NAT để gọi dịch vụ AWS
- **Gateway** (S3, DynamoDB) vs **Interface** (mọi dịch vụ)
- Lỗi: kiểm tra **DNS resolution** của VPC, **route table**
- Hỗ trợ **cross-region** endpoint (🆕 interface endpoint cross-region cho một số dịch vụ)

### Gateway Endpoint

> 📖 **Định nghĩa:** Xem bảng trên.

- **Chỉ S3 và DynamoDB**, mỗi VPC một gateway
- Phải **cập nhật route table**
- Định nghĩa ở **mức VPC**
- **DNS resolution** phải bật
- Dùng **cùng hostname public** của S3
- ⚠️ **Không mở rộng ra ngoài VPC** được (VPN, DX, TGW, peering) → on-prem muốn dùng S3 private phải dùng **interface endpoint**

### Interface Endpoint

> 📖 **Định nghĩa:** Xem bảng trên.

- Cấp **ENI** với hostname endpoint private
- Bảo mật bằng **Security Group**
- **Private DNS**: hostname public phân giải về interface endpoint
- VPC phải bật **"Enable DNS hostnames"** và **"Enable DNS Support"**
- Có DNS regional và DNS theo từng AZ (vd `vpce-xxx-us-east-1a.athena...`)
- **Truy cập được từ Direct Connect và Site-to-Site VPN**

### Endpoint Policies

> 📖 **Định nghĩa:** Xem *Endpoint policy* ở bảng trên.

- **Không ghi đè/thay thế** IAM policy hay resource policy (bucket policy) → cả hai đều phải cho phép
- Ví dụ: endpoint policy SQS chỉ cho `SendMessage` vào một queue; ⚠️ user **vẫn gọi API SQS khác từ ngoài endpoint** → thêm **SQS queue policy Deny** mọi action không qua endpoint
- S3: endpoint policy giới hạn chỉ bucket `my_secure_bucket`; hoặc cho phép truy cập **repo Amazon Linux** (bucket của AWS) để `yum update`

### S3 bucket policy với endpoint

> 📖 **Định nghĩa:** **`aws:sourceVpce`** khớp ID endpoint; **`aws:sourceVpc`** khớp ID VPC (qua mọi endpoint của VPC).

- `aws:sourceVpce: vpce-1a2b3c4d` → Deny mọi traffic không qua endpoint cụ thể (**an toàn hơn**)
- `aws:sourceVpc: vpc-111bbb22` → cho cả VPC (nhiều endpoint)
- `aws:sourceVpc` **chỉ hoạt động với VPC endpoint**
- Bucket policy giới hạn theo **IP public/EIP**, **không theo IP private** → `aws:SourceIp` **không áp dụng** cho VPC endpoint

### Troubleshooting S3 qua Gateway Endpoint

> 📖 **Định nghĩa:** Checklist các lớp có thể chặn truy cập.

1. **IAM permissions**
2. **Security Group outbound** rules
3. **Route table** có route tới S3 (prefix list) qua gateway
4. **VPC Endpoint Policy**
5. **S3 bucket policy**
6. **VPC DNS settings** (DNS resolution bật)

### AWS PrivateLink (Endpoint Services)

> 📖 **Định nghĩa:** Xem bảng trên.

- Cách **an toàn & scale nhất** để expose dịch vụ cho **hàng nghìn VPC** (của mình hoặc account khác)
- **Không cần** VPC peering, IGW, NAT, route table…
- Cần **NLB** (Service VPC) và **ENI** (Customer VPC)
- NLB nhiều AZ + ENI nhiều AZ → **chịu lỗi**
- CIDR **trùng nhau vẫn được** (chỉ expose một service, không nối mạng)
- 🆕 Hỗ trợ **cross-region PrivateLink** và chia sẻ tài nguyên VPC (resource endpoints)

### PrivateLink cho S3 với Direct Connect

> 📖 **Định nghĩa:** **Private VIF** đi vào VPC; **Public VIF** đi tới endpoint public của AWS.

- On-prem → **Direct Connect Private VIF** → **Interface VPC Endpoint cho S3** → S3 (private, không qua Internet)
- Hoặc dùng **Public VIF** tới endpoint public của S3

## 🎯 Mẹo thi

- "EC2 private truy cập S3/DynamoDB không qua NAT, rẻ nhất" → **Gateway Endpoint**
- "On-prem qua DX/VPN truy cập S3 private" → **S3 Interface Endpoint** (gateway không mở rộng được)
- "Chỉ cho bucket này truy cập từ VPC endpoint" → bucket policy **`aws:sourceVpce`**
- "Chỉ cho EC2 truy cập đúng một bucket qua endpoint" → **endpoint policy**
- "Instance private gọi SQS/KMS/Secrets Manager không Internet" → **Interface Endpoint**
- "Expose dịch vụ cho 500 khách hàng VPC, CIDR có thể trùng" → **PrivateLink (NLB + endpoint service)**
- "Interface endpoint không phân giải tên dịch vụ" → bật **Private DNS**, **enableDnsHostnames/Support**
