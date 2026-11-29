# Amazon EventBridge

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon EventBridge** (trước là CloudWatch Events) | **Event bus serverless**: nhận sự kiện từ dịch vụ AWS, SaaS, ứng dụng tùy biến và **định tuyến** tới target theo rule. |
| **Event** | Bản ghi JSON mô tả một thay đổi trạng thái (vd EC2 chuyển sang running). |
| **Event bus** | Kênh nhận sự kiện: **default** (dịch vụ AWS), **partner** (SaaS), **custom** (ứng dụng của bạn). |
| **Rule / Event pattern** | Quy tắc khớp sự kiện theo mẫu JSON và gửi tới target. |
| **Schedule** | Rule chạy theo **cron/rate** (nay khuyến nghị **EventBridge Scheduler**). |
| **Archive & Replay** | Lưu sự kiện gửi vào bus (toàn bộ/lọc, vô thời hạn hoặc có hạn) và **phát lại** sau. |
| **Schema Registry** | Kho schema sự kiện EventBridge **tự suy ra**, dùng để **sinh code** cho ứng dụng. |
| **EventBridge Pipes** 🆕 | Kết nối **point-to-point** nguồn → (lọc, làm giàu) → đích, không cần code. |

## Nội dung chính

### Hai kiểu rule

> 📖 **Định nghĩa:** Xem *Rule* và *Schedule* ở bảng trên.

- **Schedule**: cron job (vd mỗi giờ → Lambda)
- **Event pattern**: phản ứng khi dịch vụ làm gì đó (vd **root user đăng nhập** → SNS email)
- Target: Lambda, SQS, SNS…

### Nguồn & đích

> 📖 **Định nghĩa:** **Target** là đích nhận sự kiện khi rule khớp.

- **Nguồn**: EC2 (Start Instance), CodeBuild (build lỗi), S3 Event, Trusted Advisor (finding mới), **CloudTrail (mọi API call)**, Schedule
- **Đích**:
  - **Compute**: Lambda, Batch, ECS Task
  - **Integration**: SQS, SNS, Kinesis Data Streams
  - **Orchestration**: Step Functions, CodePipeline, CodeBuild
  - **Maintenance**: SSM, EC2 Actions
  - 🆕 **API destination** (HTTP endpoint bên ngoài), event bus khác (cross-account/region)

### Event Buses

> 📖 **Định nghĩa:** Xem *Event bus* ở bảng trên.

- **Default** (dịch vụ AWS), **Partner** (SaaS: Zendesk, Datadog…), **Custom** (ứng dụng)
- Truy cập từ **account khác** bằng **resource-based policy**
- **Archive** sự kiện (toàn bộ hoặc lọc, vô thời hạn hoặc theo khoảng)
- **Replay** sự kiện đã archive

### Schema Registry

> 📖 **Định nghĩa:** Xem bảng trên.

- Phân tích sự kiện trên bus và **suy ra schema**
- **Sinh code** cho ứng dụng biết trước cấu trúc dữ liệu
- Schema có **version**

### Resource-based Policy

> 📖 **Định nghĩa:** **Central event bus** là bus ở một account gom sự kiện của toàn org.

- Quản lý quyền cho **một event bus cụ thể**
- Cho phép/chặn sự kiện từ **account khác hoặc region khác**
- Use case: **gom mọi sự kiện của Organization** về một account/region (`PutEvents` cross-account, điều kiện `aws:PrincipalOrgID`)

## 🎯 Mẹo thi

- "Chạy Lambda mỗi giờ" → **EventBridge schedule / Scheduler**
- "Báo khi root đăng nhập" → **EventBridge rule (sign-in event) → SNS**
- "Phản ứng với bất kỳ API call nào" → **EventBridge + CloudTrail event**
- "Gom sự kiện bảo mật của toàn org" → **central event bus + resource policy**
- "Phát lại sự kiện sau khi sửa lỗi consumer" → **Archive & Replay**
- "Sinh code từ cấu trúc sự kiện" → **Schema Registry**
- "Nối SQS → lọc → Step Functions không code" → **EventBridge Pipes** 🆕
