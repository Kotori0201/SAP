# 🆕 Multi-tenant SaaS & các mẫu cloud-native mới (task 1.1, 1.3)

[⬅ Về mục lục section](README.md)

> Chủ đề có trong exam guide SAP-C03 nhưng slide v38 chưa có hoặc chỉ nhắc qua.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Tenant** | Một khách hàng (công ty/tổ chức) dùng chung ứng dụng SaaS. |
| **Silo model** | Mỗi tenant có **tài nguyên riêng** (account/VPC/DB riêng) → cô lập mạnh, chi phí cao. |
| **Pool model** | Các tenant **dùng chung tài nguyên**, phân tách bằng `tenant_id` → rẻ, cô lập bằng logic. |
| **Bridge model** | Kết hợp: tầng này silo, tầng kia pool (vd compute pool, DB silo). |
| **Noisy neighbor** | Một tenant dùng quá nhiều tài nguyên chung làm chậm tenant khác. |
| **Tenant context** | Thông tin tenant (`tenant_id`, tier) đi kèm mỗi request, thường nằm trong **JWT**. |
| **Lambda durable functions** | Lambda có **checkpoint** và **wait**, viết workflow nhiều bước bằng code; tạm dừng không tốn phí compute. |
| **API Gateway WebSocket API** | API giữ **kết nối hai chiều lâu dài** giữa client và backend, server có thể chủ động đẩy tin. |
| **ECR lifecycle policy** | Quy tắc tự **xóa image cũ** trong repository ECR (theo số lượng, tuổi, tag). |
| **EKS Anywhere / ECS Anywhere** | Chạy Kubernetes (EKS distro) hoặc task ECS **trên hạ tầng on-prem** của khách hàng. |

## Nội dung chính

### Ba mô hình multi-tenant

> 📖 **Định nghĩa:** Cách chia tài nguyên giữa các tenant: silo, pool, bridge.

| | **Silo** | **Pool** | **Bridge** |
|---|---|---|---|
| Cô lập | Mạnh nhất (account/VPC/DB riêng) | Logic (`tenant_id`, policy) | Tùy tầng |
| Chi phí / tenant | Cao | Thấp | Trung bình |
| Vận hành | Nhiều stack, cần tự động hóa onboarding | Một stack | Trung bình |
| Noisy neighbor | Không | Có → cần throttle | Một phần |
| Khi chọn | Tenant **premium**, yêu cầu compliance riêng | Nhiều tenant nhỏ, tier free/basic | Tier khác nhau |

- Thường gặp: **tier premium = silo**, **tier basic = pool**.
- Onboarding tenant tự động bằng **IaC** (CloudFormation/CDK, StackSets cho account-per-tenant).

### Cô lập tenant trong pool model

> 📖 **Định nghĩa:** **Tenant isolation** là bảo đảm tenant A không đọc/ghi được dữ liệu tenant B dù dùng chung tài nguyên.

| Tầng | Cách cô lập |
|---|---|
| **Danh tính** | **Cognito user pool** gắn custom attribute `tenant_id` vào JWT; API Gateway authorizer đọc ra |
| **IAM** | Role chung + **session tag** `tenant_id` → policy **ABAC** dùng `${aws:PrincipalTag/tenant_id}` |
| **DynamoDB** | Partition key bắt đầu bằng `tenant_id` + condition **`dynamodb:LeadingKeys`** |
| **S3** | Prefix theo tenant + policy `s3:prefix` / ABAC |
| **RDS/Aurora PostgreSQL** | **Row-level security (RLS)** theo `tenant_id` trong session |
| **Mã hóa** | **KMS key riêng cho từng tenant** (hoặc encryption context chứa `tenant_id`) → xóa key = "crypto-shred" dữ liệu tenant |
| **Throttling** | **API Gateway usage plan + API key theo tier** chống noisy neighbor |

### Theo dõi chi phí theo tenant

> 📖 **Định nghĩa:** **Cost per tenant** là chi phí hạ tầng quy về từng tenant.

- Silo: tag `tenant_id` hoặc account riêng → **Cost Categories**/CUR tách được ngay.
- Pool: phải **đo usage** (request, token, GB) trong ứng dụng, ghi metric/log rồi phân bổ.
- EKS/ECS dùng chung: **split cost allocation data** chia chi phí theo pod/task (xem [06](06-cost-c03.md)).

### Durable workflow: Step Functions vs Lambda durable functions

> 📖 **Định nghĩa:** **Durable execution** là workflow nhiều bước tự lưu tiến trình, chạy lại từ checkpoint khi lỗi.

| | **Step Functions** | **Lambda durable functions** |
|---|---|---|
| Cách viết | State machine (ASL/JSON, Workflow Studio) | **Code thường** (Python, Node.js, Java…) + SDK durable execution |
| Tích hợp | **200+ dịch vụ AWS trực tiếp**, không cần code | Gọi dịch vụ trong code |
| Chờ lâu | Standard tới **1 năm**; `.waitForTaskToken` | Tạm dừng tới **1 năm**, không tính phí duration khi chờ (on-demand) |
| Quan sát | Sơ đồ trực quan từng bước | Log/trace như Lambda |
| Khi chọn | Điều phối **nhiều dịch vụ**, cần **nhìn thấy luồng**, human approval | Team muốn **giữ logic trong code**, workflow gắn chặt một ứng dụng |

- Cả hai đều phù hợp **human-in-the-loop** và **AI agent workflow**.
- Đề thường ưu tiên **Step Functions** khi có cụm "orchestrate nhiều dịch vụ AWS, ít code".

### Real-time: WebSocket & pub/sub

> 📖 **Định nghĩa:** **Pub/sub real-time** là server đẩy tin tới nhiều client đang kết nối.

- **API Gateway WebSocket API**: route `$connect`, `$disconnect`, `$default` → Lambda; lưu `connectionId` vào **DynamoDB**; backend gửi tin qua **`@connections` API**.
- **AppSync** (GraphQL subscriptions / Events API) cũng làm pub/sub real-time, managed hơn.
- **ALB** hỗ trợ WebSocket khi backend là EC2/ECS tự quản lý kết nối.
- Chat, dashboard live, thông báo → WebSocket API hoặc AppSync, **không** polling REST.

### Container image: ECR scan & lifecycle

> 📖 **Định nghĩa:** **Image scanning** là quét lỗ hổng (CVE) trong image container.

- **Basic scanning**: quét khi push (CVE OS).
- **Enhanced scanning** = **Amazon Inspector**: quét **liên tục**, cả OS lẫn **package ngôn ngữ**, tự quét lại khi có CVE mới.
- **Lifecycle policy**: giữ N image gần nhất, xóa image `untagged` sau X ngày → **giảm chi phí** lưu trữ.
- **Tag immutability**: cấm ghi đè tag (tránh `latest` bị thay ngầm).
- Kết hợp pipeline: chặn deploy nếu có CVE **CRITICAL** (xem [08](08-ops-devsecops-observability-c03.md)).

### Hybrid compute

> 📖 **Định nghĩa:** **Hybrid compute** là chạy workload AWS-managed trên hạ tầng ngoài region AWS.

| Lựa chọn | Hạ tầng | Khi chọn |
|---|---|---|
| **ECS Anywhere** | Server của khách hàng, control plane ECS trên AWS | Đã dùng ECS, cần chạy container on-prem |
| **EKS Anywhere** | Cluster Kubernetes tự quản lý on-prem (EKS distro) | Chuẩn Kubernetes on-prem, có thể chạy ngắt kết nối |
| **Outposts** | **Rack AWS** đặt tại data center khách hàng | Cần API/dịch vụ AWS on-prem, độ trễ cực thấp, dữ liệu ở lại |
| **Local Zones** | Hạ tầng AWS ở **thành phố gần người dùng** | Độ trễ một chữ số ms cho người dùng ở đô thị lớn |

## 🎯 Mẹo thi

- "Tenant premium cần cô lập hoàn toàn, tenant thường chia sẻ" → **bridge/tier-based**: silo cho premium, pool cho thường.
- "Ngăn tenant đọc dữ liệu tenant khác trong DynamoDB dùng chung" → **`dynamodb:LeadingKeys` + session tag tenant**.
- "Xóa vĩnh viễn dữ liệu khi tenant rời đi" → **KMS key riêng theo tenant**, xóa key.
- "Server đẩy cập nhật real-time tới trình duyệt" → **API Gateway WebSocket API** hoặc **AppSync**.
