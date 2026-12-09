# 14 · Machine Learning & Generative AI

> Nguồn: Slide Stephane Maarek SAP v38 (trang 724–741) + section *Machine Learning* trên Udemy. **Phần Bedrock/GenAI/Agentic AI được mở rộng nhiều (🆕)** vì đây là nhóm 11 kỹ năng mới của SAP-C03. Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Cloud-native architecture (GenAI & agentic AI: Bedrock, AgentCore, RAG, Guardrails, human oversight) · Operational excellence (AI/ML monitoring)

## 📖 Định nghĩa tổng quan

- **Machine Learning:** máy học mẫu từ dữ liệu để dự đoán/ra quyết định.
- **Generative AI:** AI tạo nội dung mới dựa trên foundation model.
- **AI services:** API AI dựng sẵn cho tác vụ phổ biến (ảnh, giọng nói, văn bản).
- **RAG:** truy xuất dữ liệu riêng đưa vào prompt để model trả lời chính xác.
- **Agentic AI:** AI tự lập kế hoạch và gọi công cụ để hoàn thành tác vụ nhiều bước.
- **Responsible AI:** an toàn, công bằng, minh bạch, quyền riêng tư (Guardrails, human-in-the-loop).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | 🆕 Amazon Bedrock & GenAI (RAG, Guardrails, Agents, AgentCore) | [01-amazon-bedrock.md](01-amazon-bedrock.md) |
| 2 | ⛔ AI Services (Rekognition, Transcribe, Polly, Translate, Lex, Connect, Comprehend, Textract, Kendra, Personalize) | [02-ai-services.md](02-ai-services.md) |
| 3 | SageMaker AI & 🆕 Amazon Q | [03-sagemaker-va-amazon-q.md](03-sagemaker-va-amazon-q.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

> ⛔ = ngoài phạm vi SAP-C03 (giữ lại để tham khảo, ưu tiên thấp). Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Ứng dụng GenAI nhiều model, serverless | **Bedrock** |
| Chatbot theo tài liệu nội bộ, có trích dẫn | **Bedrock Knowledge Bases (RAG)** |
| Vector store serverless | **OpenSearch Serverless** / Aurora pgvector |
| Dữ liệu đổi thường xuyên | **RAG**, không fine-tune |
| Đổi phong cách/định dạng đầu ra | **Fine-tuning** |
| Chặn chủ đề, che PII | **Guardrails** |
| Giảm hallucination | **RAG + grounding check** |
| Agent gọi API nội bộ, người duyệt | **Bedrock Agents + user confirmation** |
| Agent tự xây ở production | **AgentCore** |
| Luồng GenAI cố định | **Step Functions + Bedrock** |
| Gọi Bedrock private | **VPC interface endpoint** |
| Audit prompt/response | **Model invocation logging** |
| Throttle khi gọi model | **Cross-region inference** / Provisioned Throughput |
| Xử lý hàng loạt rẻ | **Batch inference** |
| Kiểm duyệt ảnh + người duyệt | **Rekognition + A2I** |
| Chép lời, che PII | **Transcribe** |
| Văn bản → giọng nói | **Polly** (+ lexicon/SSML) |
| Sentiment, thực thể | **Comprehend** |
| PHI y khoa | **Comprehend Medical** |
| Trích form/bảng từ scan | **Textract** |
| Call center + bot | **Connect + Lex** |
| Tìm kiếm tài liệu doanh nghiệp | **Kendra** / Q Business |
| Gợi ý sản phẩm | **Personalize** |
| Model ML tùy biến | **SageMaker AI** |
| Model drift | **SageMaker Model Monitor** |

## Bẫy hay gặp trong đề

- ❌ "Dữ liệu của bạn được dùng để train FM gốc trong Bedrock" → **không**.
- ❌ "Fine-tune để model biết tài liệu cập nhật hằng ngày" → dùng **RAG**.
- ❌ "Model đã fine-tune chạy on-demand" → thường cần **Provisioned Throughput**.
- ❌ "CloudTrail lưu nội dung prompt" → bật **model invocation logging**.
- ❌ "Rekognition chép lời video" → chép lời là **Transcribe**.
- ❌ "Polly = speech to text" → Polly là **text to speech**.
- ❌ "Lex là contact center" → contact center là **Connect**; Lex là bot.
- ❌ "Comprehend đọc chữ trong ảnh scan" → đọc chữ là **Textract**.
- ❌ "Cần SageMaker để làm chatbot RAG" → **Bedrock** đơn giản hơn.
