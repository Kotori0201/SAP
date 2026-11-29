# AWS Step Functions

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Step Functions** | Dịch vụ **orchestration serverless**: điều phối nhiều bước (Lambda, ECS, Batch, DynamoDB…) thành một **workflow trực quan** có trạng thái. |
| **State machine** | Định nghĩa workflow dạng **JSON (Amazon States Language – ASL)**, gồm các **state** và chuyển tiếp giữa chúng. |
| **State** | Một bước trong workflow: Task, Choice, Parallel, Map, Wait, Pass, Succeed, Fail. |
| **Execution** | Một lần chạy cụ thể của state machine với input riêng. |
| **Orchestration vs Choreography** | Orchestration: một bộ điều phối trung tâm (Step Functions) quyết định thứ tự. Choreography: các service tự phản ứng với event (EventBridge, SNS). |
| **Standard workflow** | Workflow chạy lâu (tới **1 năm**), **exactly-once**, có lịch sử chi tiết, tính phí theo **state transition**. |
| **Express workflow** | Workflow ngắn (tới **5 phút**), tần suất rất cao, **at-least-once**, tính phí theo **số lần chạy, thời gian, bộ nhớ**. |
| **Activity task** | Task do **worker bên ngoài** (EC2, on-prem, mobile) **poll** Step Functions để nhận việc và trả kết quả. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** **Human approval** là bước dừng workflow chờ con người xác nhận (dùng callback task token).

- Workflow **trực quan, serverless** điều phối Lambda và dịch vụ khác
- Flow biểu diễn dưới dạng **JSON state machine**
- Tính năng: **tuần tự, song song, điều kiện, timeout, xử lý lỗi**…
- Thời gian chạy tối đa **1 năm** (Standard)
- Hỗ trợ **phê duyệt thủ công (human approval)** — dùng pattern **`.waitForTaskToken`**
- ⚠️ Chuỗi Lambda qua Step Functions **có thêm độ trễ** giữa các bước

### Integrations

> 📖 **Định nghĩa:** **Optimized integration** là tích hợp được tối ưu riêng cho từng dịch vụ (hỗ trợ `.sync` chờ hoàn tất, `.waitForTaskToken`); **AWS SDK integration** gọi trực tiếp **200+ dịch vụ** như SDK API thông thường.

- **Optimized Integrations**:
  - Gọi **Lambda**
  - Chạy **Batch job**
  - Chạy **ECS task và chờ hoàn tất** (`.sync`)
  - Ghi item **DynamoDB**
  - Publish **SNS, SQS**
  - Chạy **EMR, Glue, SageMaker** job
  - Gọi **workflow Step Functions khác** (nested)
- **AWS SDK Integrations**: truy cập **200+ dịch vụ AWS** từ state machine, hoạt động như SDK API call
- 🆕 **HTTP Task**: gọi trực tiếp **HTTPS API bên thứ 3** (dùng EventBridge connection để lưu credential); **Bedrock integration** để gọi model GenAI trong workflow

### Workflow Triggers

> 📖 **Định nghĩa:** **`StartExecution`** là API khởi chạy một execution mới của state machine.

Kích hoạt state machine bằng:
- **Console**, **SDK** (`StartExecution`), **CLI** (`start-execution`)
- **Lambda** (gọi `StartExecution`)
- **API Gateway** (service proxy)
- **EventBridge** (rule / Scheduler)
- **CodePipeline**
- **Step Functions** khác

### Các loại Task

> 📖 **Định nghĩa:** **Task state** là state thực hiện một đơn vị công việc.

| Loại | Mô tả |
|---|---|
| **Lambda Task** | Gọi Lambda function |
| **Activity Task** | **Worker (HTTP), EC2, mobile, on-prem** **poll** Step Functions để lấy việc |
| **Service Task** | Kết nối dịch vụ AWS: Lambda, ECS task, Fargate, DynamoDB, Batch, SNS, SQS… |
| **Wait Task** | Chờ một khoảng thời gian hoặc tới timestamp |

> Slide ghi: Step Functions **không tích hợp native** với **Mechanical Turk** (con người làm task) — với SDK integration hiện nay vẫn gọi API được, nhưng không phải optimized integration.

### Standard vs Express

> 📖 **Định nghĩa:** **Exactly-once** là mỗi bước chạy đúng một lần; **at-least-once** là có thể chạy lặp → code phải **idempotent**.

| | **Standard** | **Express** |
|---|---|---|
| Thời gian tối đa | **1 năm** | **5 phút** |
| Tốc độ khởi chạy | > 2.000 / giây | **> 100.000 / giây** |
| State transition | > 4.000 / giây / account | Gần như không giới hạn |
| Giá | Theo **state transition** (đắt hơn) | Theo **số execution, thời gian, bộ nhớ** (rẻ hơn) |
| Lịch sử | API + **debug trực quan trên console** (+ CloudWatch Logs) | **CloudWatch Logs** (phải bật logging) |
| Ngữ nghĩa | **Exactly-once** | **At-least-once** |
| Use case | Quy trình nghiệp vụ dài, phê duyệt, ETL dài | IoT ingestion, xử lý stream, microservice orchestration tần suất cao |

### Express: Synchronous vs Asynchronous

> 📖 **Định nghĩa:** **Synchronous Express** chờ workflow xong rồi trả kết quả; **Asynchronous Express** trả xác nhận đã khởi chạy ngay, không chờ.

| **Synchronous Express** | **Asynchronous Express** |
|---|---|
| Chờ workflow **hoàn tất** rồi trả kết quả | **Không chờ** workflow xong |
| Ví dụ: API Gateway → workflow điều phối microservice, xử lý lỗi, retry, song song → trả kết quả cho user | Ví dụ: workflow không cần phản hồi ngay, messaging |

### Error Handling

> 📖 **Định nghĩa:** **Retry** là thử lại bước lỗi theo cấu hình (số lần, backoff); **Catch** là chuyển sang nhánh xử lý khi lỗi.

- Cấu hình **Retry** (MaxAttempts, IntervalSeconds, BackoffRate) và **Catch** trong state machine
- Cảnh báo: execution thất bại → **EventBridge** (Execution Failure Event) → **SNS** → email

### Solution Architecture

> 📖 **Định nghĩa:** **Service proxy** là API Gateway gọi thẳng dịch vụ AWS (ở đây là `StartExecution`) không cần Lambda trung gian.

- **API Gateway** (REST, service proxy) → Step Functions
- **EventBridge** trigger → Step Functions
- **AWS SDK / CLI** → Step Functions
- Step Functions → Lambda, **DynamoDB**, **SQS**…

### 🆕 Distributed Map (bổ sung ngoài slide)

> 📖 **Định nghĩa:** **Distributed Map** là chế độ của Map state chạy **tới 10.000 child workflow song song**, đọc input từ **S3** (hàng triệu object/dòng CSV/JSON).

- Xử lý dữ liệu lớn quy mô **serverless** (vd xử lý hàng triệu file trong S3) — liên quan **serverless data pipelines** của SAP-C03
- **Inline Map** (cũ): song song tối đa 40, trong một execution

## 🎯 Mẹo thi

- "Điều phối nhiều Lambda/ECS với retry, nhánh, song song" → **Step Functions**
- "Workflow chạy nhiều ngày, cần phê duyệt của con người" → **Standard** + `.waitForTaskToken`
- "100.000 sự kiện/giây, mỗi workflow vài giây, rẻ" → **Express**
- "Exactly-once" → **Standard**; Express là at-least-once → **idempotent**
- "Worker on-prem lấy việc từ workflow" → **Activity task**
- "Chạy ECS task và chờ xong" → **optimized integration `.sync`**
- "Xử lý song song hàng triệu object S3" → **Distributed Map** 🆕
- "Cảnh báo khi workflow lỗi" → **EventBridge → SNS**
