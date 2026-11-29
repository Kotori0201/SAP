# Amazon SageMaker AI & 🆕 Amazon Q

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon SageMaker AI** | Dịch vụ fully managed để developer/data scientist **xây dựng, huấn luyện, tinh chỉnh và triển khai model ML** ở một nơi. |
| **Training / Inference** | Training là học model từ dữ liệu lịch sử; inference là **dùng model để dự đoán** trên dữ liệu mới. |
| **Label** | Giá trị đầu ra đúng trong dữ liệu huấn luyện (vd điểm thi). |
| **Endpoint (SageMaker)** | Dịch vụ triển khai model để **gọi dự đoán real-time** (có cả serverless, async, batch transform). |
| **SageMaker Model Monitor** | Theo dõi **chất lượng dữ liệu/model drift** trên endpoint production. |
| **Amazon Q Business** 🆕 | Trợ lý GenAI cho doanh nghiệp, trả lời dựa trên **dữ liệu nội bộ** (connector tới S3, SharePoint, Confluence…), tôn trọng quyền truy cập. |
| **Amazon Q Developer** 🆕 | Trợ lý GenAI cho lập trình viên và vận hành AWS (viết code, nâng cấp, chẩn đoán). |

## Nội dung chính

### SageMaker AI

> 📖 **Định nghĩa:** Xem bảng trên.

- Fully managed cho developer/data scientist **build ML model**
- Bình thường rất khó làm mọi bước ở một nơi + tự provision server
- Quy trình (đơn giản): **dữ liệu lịch sử có label** (số năm kinh nghiệm IT, kinh nghiệm AWS, thời gian học…) → **build** → **train & tune** → **ML model** → áp dụng cho **dữ liệu mới** → dự đoán (vd "PASS với 906 điểm")
- Thành phần tiêu biểu: **Studio / Unified Studio**, training jobs, **JumpStart** (model dựng sẵn), endpoints (real-time, **serverless**, **async**, **batch transform**), **Model Monitor**, **Clarify** (bias, giải thích), **Pipelines** (MLOps)
- **SageMaker Savings Plan** giảm tới **64%** (xem Cost Control)

### Bedrock vs SageMaker

> 📖 **Định nghĩa:** **Build vs buy** – tự xây/huấn luyện model hay dùng model dựng sẵn qua API.

| | **Bedrock** | **SageMaker AI** |
|---|---|---|
| Mục đích | **Dùng FM có sẵn** qua API, RAG, agent | **Xây/huấn luyện/triển khai** model của riêng bạn (hoặc FM mở) |
| Hạ tầng | Serverless | Chọn instance (có serverless inference) |
| Kỹ năng | Developer | Data scientist / ML engineer |
| Tùy biến | Prompt, RAG, fine-tune giới hạn | **Toàn quyền** (thuật toán, framework, dữ liệu) |

### Chọn dịch vụ AI nào

> 📖 **Định nghĩa:** Ba tầng AI trên AWS: **AI services** (API dựng sẵn) → **Bedrock** (GenAI với FM) → **SageMaker** (tự xây ML).

| Nhu cầu | Chọn |
|---|---|
| Tác vụ AI phổ biến (ảnh, giọng nói, văn bản, tài liệu) | **AI services** (Rekognition, Transcribe, Comprehend, Textract…) |
| Ứng dụng GenAI (chatbot, tóm tắt, RAG, agent) | **Bedrock** |
| Trợ lý GenAI cho nhân viên trên dữ liệu công ty, ít code | **Amazon Q Business** 🆕 |
| Model ML tùy biến (dự báo, phân loại riêng) | **SageMaker AI** |

### 🆕 Amazon Q

> 📖 **Định nghĩa:** Xem bảng trên.

- **Q Business**: connector tới nguồn dữ liệu doanh nghiệp, **ACL-aware** (chỉ trả lời từ tài liệu user được xem), tích hợp **IAM Identity Center**; plugin hành động (Jira, ServiceNow…); **Q Apps**
- **Q Developer**: hỗ trợ code, **nâng cấp/hiện đại hóa** (Java, .NET), trả lời câu hỏi về tài nguyên AWS, chẩn đoán lỗi
- ⚠️ Tên/phạm vi sản phẩm Q thay đổi nhanh — đối chiếu tài liệu

## 🎯 Mẹo thi

- "Data scientist cần train model dự đoán tùy biến, MLOps" → **SageMaker AI**
- "Phát hiện model drift trên production" → **SageMaker Model Monitor**
- "Dùng FM có sẵn, không quản lý hạ tầng" → **Bedrock**
- "Nhân viên hỏi đáp trên SharePoint/Confluence, tôn trọng quyền xem" → **Amazon Q Business** (hoặc Bedrock KB nếu tự xây)
- "Dự đoán không cần real-time cho cả bộ dữ liệu" → **batch transform**
- "Tải dự đoán thất thường, muốn trả theo request" → **serverless inference**
