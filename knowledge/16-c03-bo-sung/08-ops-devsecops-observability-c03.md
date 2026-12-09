# 🆕 Policy as code, DevSecOps, observability & tự động hóa an toàn (D5)

[⬅ Về mục lục section](README.md)

> Domain 5 chiếm **20%** và là domain mới hoàn toàn. Bổ sung cho [09-monitoring](../09-monitoring/README.md), [10-deployment](../10-deployment-instance-management/README.md), [15-other-services/01 CI/CD](../15-other-services/01-cicd-va-ec2-image-builder.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Policy as code** | Viết quy tắc tuân thủ thành **code**, tự động kiểm tra/chặn khi triển khai. |
| **CloudFormation Hooks** | Kiểm tra **trước khi** CloudFormation (hoặc Cloud Control API) tạo/sửa/xóa tài nguyên; có thể **fail** hoặc **warn**. |
| **CDK Aspects** | Cơ chế CDK **duyệt mọi construct** trong app để kiểm tra hoặc tự sửa (vd bắt buộc bật mã hóa). |
| **AWS Signer** | Dịch vụ **ký số** artifact: code Lambda và **container image** (qua Notation). |
| **Amazon Bedrock Evaluations** | Đánh giá **model** và **RAG/Knowledge Base** bằng metric tự động, **LLM-as-a-judge** hoặc người đánh giá. |
| **ADOT** | *AWS Distro for OpenTelemetry* – bản phân phối OpenTelemetry của AWS, thu **metric, log, trace** theo chuẩn mở. |
| **CloudWatch Application Signals** | Tự đo **SLI** (latency, lỗi, khả dụng) của service, vẽ service map, tạo **SLO** và cảnh báo. |
| **SLI / SLO** | **SLI**: chỉ số đo được (vd % request < 300 ms). **SLO**: mục tiêu cho SLI (vd 99,9% trong 30 ngày). |
| **Error budget** | Phần được phép "hỏng" = 100% − SLO; cạn budget → dừng phát hành tính năng, tập trung ổn định. |
| **CloudWatch RUM** | *Real User Monitoring* – đo trải nghiệm **người dùng thật** trên trình duyệt (tải trang, lỗi JS, Web Vitals). |
| **Circuit breaker** | Ngắt gọi tới thành phần đang lỗi sau ngưỡng lỗi, thử lại sau → tránh lỗi dây chuyền. |
| **Bulkhead** | Chia tài nguyên thành **ngăn riêng** để lỗi một ngăn không kéo sập phần còn lại. |

## Nội dung chính

### Policy as code: chặn sớm hay phát hiện sau

> 📖 **Định nghĩa:** **Proactive** = chặn trước khi tạo; **detective** = phát hiện sau khi đã tạo; **preventive** = cấm ở mức quyền.

| Thời điểm | Công cụ | Ví dụ |
|---|---|---|
| Lúc viết code | **CDK Aspects**, cfn-lint, **cfn-guard** | Báo lỗi nếu bucket không mã hóa |
| Trước khi deploy | **CloudFormation Hooks** (Guard rule, Lambda hook) · Control Tower **proactive controls** | Stack fail nếu RDS không Multi-AZ |
| Ở mức quyền | **SCP / RCP**, permission boundary | Cấm tắt CloudTrail |
| Sau khi tạo | **Config rules** (+ remediation SSM), Security Hub CSPM | Phát hiện SG mở 0.0.0.0/0 và tự sửa |
| Drift | **CloudFormation drift detection** | Ai đó sửa tay tài nguyên |

- Secrets trong IaC: tham chiếu `{{resolve:secretsmanager:...}}` / `ssm-secure`, **không** hard-code; CDK `Secret.fromSecretNameV2`.
- Multi-account/region: **StackSets** (service-managed với Organizations, auto-deploy cho account mới).

### DevSecOps pipeline

> 📖 **Định nghĩa:** Đưa kiểm tra bảo mật vào **mọi bước** CI/CD thay vì kiểm tra cuối.

```mermaid
flowchart LR
  A["Commit"] --> B["SAST + secret scan"]
  B --> C["Build image"]
  C --> D["Inspector / ECR scan"]
  D -->|"CVE CRITICAL"| X["Dừng pipeline"]
  D --> E["Ký image (Signer)"]
  E --> F["Deploy staging"]
  F --> G["Test + duyệt thủ công"]
  G --> H["Deploy prod (account khác)"]
```

- **Quét lỗ hổng**: **Inspector** (ECR enhanced scanning, Lambda, EC2) – có thể gọi trong CodeBuild để **chặn build**; SBOM export.
- **Ký artifact**: **AWS Signer** ký image/code; phía chạy (Lambda code signing config, admission controller trên EKS) **chỉ chấp nhận artifact đã ký**.
- **Cross-account**: pipeline ở **Tooling account** assume role ở **Dev/Prod account**; artifact S3 mã hóa **KMS CMK** có key policy cho các account đích; **artifact promotion** = cùng một artifact đã kiểm thử đi qua các môi trường, không build lại.
- **Rollback**: CodeDeploy (blue/green, canary, linear) + **CloudWatch alarm tự rollback**; ECS **deployment circuit breaker**.
- **AI/ML trong pipeline**: chạy **Bedrock Evaluations** (chất lượng câu trả lời, độ chính xác RAG, độc hại) làm **quality gate** trước khi đổi prompt/model.

### Observability theo chuẩn mở & SLO

> 📖 **Định nghĩa:** **Observability** = hiểu trạng thái hệ thống qua **metric, log, trace**.

- **ADOT / OpenTelemetry**: instrument một lần, gửi tới CloudWatch, X-Ray, Amazon Managed Prometheus hoặc công cụ khác.
- **Application Signals**: auto-instrument (Java, Python, .NET, Node.js) trên EKS, ECS, EC2, Lambda → service map + **SLO** + alarm **burn rate**.
- **Container Insights** (ECS, EKS): CPU/memory theo cluster, service, task/pod; **enhanced observability** cho EKS tới mức container.
- **Gom nhiều account**: **CloudWatch cross-account observability** (Observability Access Manager: monitoring account + source accounts); log → **subscription filter** cross-account → Firehose → S3.
- **Trải nghiệm người dùng**:
  - **Synthetics canary** = giả lập người dùng theo lịch (chủ động, cả khi không có traffic);
  - **RUM** = người dùng thật (thụ động, theo trình duyệt/thiết bị/vị trí).
- **Giám sát AI**:
  - Bedrock: metric **InvocationLatency**, **token**, **throttle**, **invocation logging**;
  - **AgentCore Observability**: trace từng bước agent (tool call, latency, lỗi);
  - SageMaker **Model Monitor**: **data drift**, **model quality drift**, bias drift.

### Tự động hóa vận hành có giới hạn an toàn

> 📖 **Định nghĩa:** **Controlled remediation** = tự động sửa lỗi nhưng có **giới hạn** để không tự gây sự cố lớn hơn.

| Mẫu | Ý nghĩa | Ví dụ AWS |
|---|---|---|
| **Circuit breaker** | Ngừng khi lỗi vượt ngưỡng | ECS **deployment circuit breaker**; CodeDeploy rollback theo alarm |
| **Rate limit** | Giới hạn tốc độ thực hiện | SSM Automation/Run Command **MaxConcurrency, MaxErrors**; API Gateway throttling |
| **Bulkhead** | Cô lập phạm vi ảnh hưởng | **Cell-based architecture**, shuffle sharding, account/ASG riêng |
| **Retry + exponential backoff + jitter** | Thử lại giãn dần, ngẫu nhiên | AWS SDK retry mode, Step Functions `Retry`, Lambda async retry |
| **Stop condition** | Tự dừng khi chạm alarm | **FIS stop condition**, SSM Automation hủy khi alarm |

- **Runbook tự động**: EventBridge (sự kiện/alarm) → **SSM Automation** runbook (patch, restart, scale, cô lập instance) → thông báo SNS; có **approval step** cho thao tác rủi ro.
- **Patch**: **Patch Manager** + maintenance window + patch baseline, chạy theo **tỷ lệ** (vd 10% mỗi lần).
- **Capacity**: **Service Quotas** + CloudWatch alarm khi gần chạm quota; **predictive scaling** cho tải có chu kỳ, **target tracking** cho tải thường, **scheduled** cho sự kiện biết trước.

## 🎯 Mẹo thi

- "Chặn stack tạo bucket không mã hóa **trước khi** tài nguyên được tạo" → **CloudFormation Hooks** (không phải Config rule).
- "Chỉ cho chạy image đã quét và ký" → **Inspector scan + AWS Signer**, kiểm tra chữ ký khi deploy.
- "Định nghĩa SLO 99,9% và cảnh báo khi tiêu hao error budget nhanh" → **CloudWatch Application Signals**.
- "Biết người dùng thật ở châu Âu tải trang chậm" → **CloudWatch RUM**; "kiểm tra luồng đăng nhập mỗi 5 phút" → **Synthetics**.
- "Tự vá 2.000 instance nhưng dừng ngay nếu lỗi nhiều" → **SSM với MaxConcurrency/MaxErrors**.
