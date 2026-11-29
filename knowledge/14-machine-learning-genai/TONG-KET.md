# ⭐ Tổng kết · Machine Learning & Generative AI

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ | Là gì (1 dòng) | Điểm phải nhớ | Chọn khi |
|---|---|---|---|
| **Bedrock** | GenAI serverless nhiều FM | Unified API · dữ liệu không train FM | Ứng dụng GenAI |
| **Knowledge Bases** | RAG managed | Nguồn S3/SharePoint… · vector store · citation | Trả lời theo dữ liệu riêng |
| **Guardrails** | An toàn GenAI | Denied topics · content/PII filter · grounding | Responsible AI |
| **Bedrock Agents** | Agent managed | Action group (Lambda/OpenAPI) · user confirmation | Tác vụ nhiều bước |
| **AgentCore** | Hạ tầng agent production | Runtime · Memory · Gateway · Identity · Observability | Agent tự xây |
| **Provisioned Throughput** | Năng lực cố định | Bắt buộc với model tùy chỉnh | Throughput đảm bảo |
| **Rekognition** | Ảnh/video | Moderation + A2I | Thị giác máy |
| **Transcribe** | Speech → text | Redaction PII · nhận diện ngôn ngữ | Phụ đề, call log |
| **Polly** | Text → speech | Lexicon · SSML | Ứng dụng biết nói |
| **Translate** | Dịch | – | Bản địa hóa |
| **Lex** | Chatbot | ASR + NLU (intent) | Bot |
| **Connect** | Contact center | Rẻ hơn ~80% | Tổng đài |
| **Comprehend** | NLP | Sentiment, entity, topic | Phân tích văn bản |
| **Comprehend Medical** | NLP y khoa | DetectPHI | Hồ sơ y tế |
| **Textract** | Trích dữ liệu tài liệu | Form, bảng, chữ viết tay | Hóa đơn, ID |
| **Kendra** | Enterprise search | Ngôn ngữ tự nhiên | Tìm tài liệu |
| **Personalize** | Gợi ý | Real-time | Recommendation |
| **SageMaker AI** | Nền tảng ML | Train, deploy, Model Monitor | ML tùy biến |

## 2. So sánh quan trọng

### Prompt vs RAG vs Fine-tuning vs Continued pre-training

| | Prompt | RAG | Fine-tuning | Continued pre-training |
|---|---|---|---|---|
| Dữ liệu | Không | Tài liệu riêng (không cần nhãn) | Có nhãn | Không nhãn, lớn |
| Đổi model | Không | Không | Có | Có |
| Dữ liệu mới nhất | ❌ | ✅ | ❌ (phải train lại) | ❌ |
| Chi phí | $ | $$ | $$$ | $$$$ |

### Bedrock Agents vs AgentCore vs Step Functions

| Bedrock Agents | AgentCore | Step Functions + Bedrock |
|---|---|---|
| Agent managed, cấu hình nhanh | Chạy agent tự xây (mọi framework) ở production | Luồng **xác định trước**, kiểm soát từng bước |

### AI services vs Bedrock vs SageMaker

| AI services | Bedrock | SageMaker |
|---|---|---|
| API dựng sẵn tác vụ cụ thể | GenAI với FM | Tự xây/huấn luyện ML |

### Cặp hay nhầm

| Cặp | Phân biệt |
|---|---|
| Transcribe vs Polly | Speech→Text vs Text→Speech |
| Lex vs Connect | Bot vs Contact center |
| Comprehend vs Textract | Hiểu văn bản vs Trích văn bản từ tài liệu |
| Kendra vs OpenSearch | Search ngôn ngữ tự nhiên trên tài liệu vs search engine tổng quát |
| Rekognition vs Textract | Ảnh/khuôn mặt/cảnh vs tài liệu/form |

## 3. Tip nhớ nhanh

- 🧠 **"Dữ liệu đổi → RAG; Phong cách đổi → Fine-tune"**.
- 🧠 **"Guardrails = Gác cổng: Chủ đề – Nội dung – PII – Bịa"**.
- 🧠 **"Agent cần người duyệt = User confirmation / Return of control"**.
- 🧠 **"AgentCore = Runtime + Memory + Gateway + Identity + Observability"**.
- 🧠 **"Model tùy chỉnh = Provisioned Throughput"**.
- 🧠 **"Prompt/response audit = Invocation logging, không phải CloudTrail"**.
- 🧠 **"Throttle → Cross-region inference"**.
- 🧠 **"Rekognition = Nhận diện hình, Textract = Trích chữ tài liệu"**.
- 🧠 **"Transcribe = Tai nghe (nghe → viết), Polly = Polly con vẹt (đọc → nói)"**.
- 🧠 **"Lex = Lời (bot), Connect = Cuộc gọi"**.
- 🧠 **"Comprehend = Cảm xúc + Chủ đề"**; **"Medical = PHI"**.
- 🧠 **"Personalize = Phù hợp từng người"**.
- 🧠 **"Có sẵn → AI services; GenAI → Bedrock; Tự làm → SageMaker"**.
