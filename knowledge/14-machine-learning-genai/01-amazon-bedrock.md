# Amazon Bedrock & Generative AI (🆕 trọng tâm SAP-C03)

[⬅ Về mục lục section](README.md)

> Slide v38 chỉ giới thiệu Bedrock ở mức cơ bản (3 trang). SAP-C03 bổ sung **11 kỹ năng GenAI/agentic AI**, nên phần lớn file này là **🆕 bổ sung** từ kiến thức tài liệu AWS tới giữa 2026 — hãy đối chiếu tài liệu Bedrock mới nhất.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Generative AI (GenAI)** | AI **tạo nội dung mới** (văn bản, ảnh, code, âm thanh) từ dữ liệu đã học. |
| **Foundation Model (FM)** | Mô hình lớn được huấn luyện trước trên dữ liệu khổng lồ, dùng cho nhiều tác vụ (vd Claude, Llama, Amazon Nova, Titan). |
| **LLM** | *Large Language Model* – FM chuyên về ngôn ngữ. |
| **Amazon Bedrock** | Dịch vụ **fully managed, serverless** truy cập nhiều FM qua **một API thống nhất**, kèm tính năng RAG, agent, guardrail, tùy chỉnh model; **trả theo mức dùng**. |
| **Prompt / Token** | Prompt là đầu vào cho model; token là đơn vị văn bản model xử lý và tính phí. |
| **RAG** | *Retrieval-Augmented Generation* – **truy xuất tài liệu liên quan** từ kho dữ liệu rồi đưa vào prompt để model trả lời **chính xác, có dẫn nguồn**, không cần huấn luyện lại. |
| **Embedding / Vector store** | Embedding là **vector số** biểu diễn ý nghĩa văn bản; vector store lưu và **tìm kiếm tương đồng** trên các vector. |
| **Bedrock Knowledge Bases** | Tính năng **RAG managed**: nạp dữ liệu (S3, web, Confluence, SharePoint…), chia nhỏ, tạo embedding, lưu vector store, truy xuất khi hỏi. |
| **Bedrock Guardrails** | Lớp **kiểm soát an toàn** áp lên input/output: chặn chủ đề, lọc nội dung độc hại, **che PII**, chống prompt injection, kiểm tra **grounding** (chống bịa). |
| **Bedrock Agents** | Agent managed dùng FM để **lập kế hoạch và gọi công cụ (action group – Lambda/API)** thực hiện tác vụ nhiều bước. |
| **Amazon Bedrock AgentCore** | Bộ dịch vụ để **triển khai và vận hành agent ở quy mô production** với framework bất kỳ: Runtime, Memory, Gateway (biến API thành tool), Identity, Browser, Code Interpreter, Observability. |
| **Fine-tuning / Continued pre-training** | Tùy chỉnh model bằng **dữ liệu có nhãn** (fine-tuning) hoặc **dữ liệu không nhãn** của lĩnh vực (continued pre-training). |
| **Provisioned Throughput** | Mua **năng lực xử lý cố định** cho model (bắt buộc với model đã tùy chỉnh), đảm bảo throughput. |
| **Human-in-the-loop** | Thiết kế có **con người duyệt/can thiệp** ở bước quan trọng (vd duyệt hành động agent, review nội dung). |

## Nội dung chính

### Tổng quan Bedrock (theo slide)

> 📖 **Định nghĩa:** Xem bảng trên.

- Xây ứng dụng GenAI trên AWS, **fully managed**, không quản lý server
- **Giữ quyền kiểm soát dữ liệu** dùng để tùy chỉnh model
- **Trả theo mức dùng**, **API thống nhất** cho mọi model
- Nhiều **foundation model** (Anthropic Claude, Meta Llama, Amazon Nova/Titan, Mistral, Cohere…)
- Tính năng có sẵn: **RAG, LLM Agents**
- Bảo mật, quyền riêng tư, quản trị, **Responsible AI**
- Bedrock **tạo bản sao FM chỉ dành cho bạn** khi fine-tune; **dữ liệu của bạn không dùng để huấn luyện FM gốc**
- Thành phần: **Playground** (thử nghiệm), **Knowledge Bases (RAG)**, **Fine-tuning**, **Unified API** cho ứng dụng

### Chọn cách tùy biến model

> 📖 **Định nghĩa:** **Prompt engineering** là cải thiện kết quả bằng cách viết prompt tốt hơn (chỉ dẫn, ví dụ, ngữ cảnh).

| Cách | Khi nào | Chi phí / công sức |
|---|---|---|
| **Prompt engineering** | Bắt đầu, đủ cho nhiều bài toán | Thấp nhất |
| **RAG (Knowledge Bases)** | Cần trả lời theo **dữ liệu riêng, thay đổi thường xuyên**, cần **dẫn nguồn** | Trung bình, **không huấn luyện** |
| **Fine-tuning** | Cần đổi **phong cách/định dạng/tác vụ** cụ thể với dữ liệu có nhãn | Cao, cần Provisioned Throughput (thường) |
| **Continued pre-training** | Cần model hiểu **thuật ngữ lĩnh vực** từ dữ liệu không nhãn lớn | Cao nhất |
| **Model distillation** 🆕 | Muốn model nhỏ, rẻ, nhanh học từ model lớn | Trung bình |

> 🎯 Đề hay hỏi: "dữ liệu nội bộ thay đổi hằng ngày, cần câu trả lời có nguồn, ít công sức" → **RAG**, **không phải fine-tuning**.

### Kiến trúc RAG với Knowledge Bases

> 📖 **Định nghĩa:** **Chunking** là chia tài liệu thành đoạn nhỏ trước khi tạo embedding.

```mermaid
flowchart LR
  D[(S3 / SharePoint / Confluence / Web)] --> KB[Bedrock Knowledge Base<br/>chunking + embedding model]
  KB --> V[(Vector store<br/>OpenSearch Serverless / Aurora pgvector /<br/>S3 Vectors / Pinecone…)]
  U[User] --> APP[Ứng dụng / API Gateway + Lambda]
  APP -- RetrieveAndGenerate --> KB
  KB -- tài liệu liên quan --> FM[Foundation Model]
  FM -- câu trả lời + citation --> APP
```

- **Nguồn dữ liệu**: S3, web crawler, Confluence, SharePoint, Salesforce…
- **Vector store**: **OpenSearch Serverless** (mặc định phổ biến), **Aurora PostgreSQL (pgvector)**, Neptune Analytics, **S3 Vectors** 🆕, Pinecone, Redis, MongoDB Atlas
- **Đồng bộ (sync)** dữ liệu khi nguồn thay đổi
- **Metadata filtering** để giới hạn tài liệu theo quyền/thuộc tính
- 🆕 **Structured data** (truy vấn Redshift bằng ngôn ngữ tự nhiên) và **GraphRAG** (Neptune)

### Bedrock Guardrails

> 📖 **Định nghĩa:** **Prompt injection** là kỹ thuật chèn chỉ dẫn độc hại vào input để model làm sai; **hallucination** là model **bịa** thông tin.

- **Denied topics** – chặn chủ đề (vd tư vấn đầu tư)
- **Content filters** – lọc thù ghét, bạo lực, tình dục, **prompt attack**
- **Word filters** – chặn từ cụ thể
- **Sensitive information filters** – phát hiện & **che/chặn PII** (regex tùy chỉnh)
- **Contextual grounding check** – phát hiện câu trả lời **không dựa trên nguồn** (chống hallucination)
- 🆕 **Automated Reasoning checks** – kiểm chứng câu trả lời theo quy tắc logic
- Áp dụng cho **mọi model** (cả model ngoài Bedrock qua `ApplyGuardrail` API)
- Có thể **ép dùng guardrail bằng IAM condition** (`bedrock:GuardrailIdentifier`)

### Agents & Agentic AI

> 📖 **Định nghĩa:** **Agentic AI** là hệ thống AI **tự lập kế hoạch, gọi công cụ và hành động** nhiều bước để đạt mục tiêu.

- **Bedrock Agents** (managed): định nghĩa chỉ dẫn, **action groups** (Lambda / OpenAPI schema), gắn **Knowledge Base**, **Guardrail**
  - **Return of control** / **user confirmation** → **human-in-the-loop** trước hành động quan trọng
  - **Multi-agent collaboration** (supervisor agent điều phối sub-agent)
- **Amazon Bedrock AgentCore** (cho agent tự xây bằng framework như Strands, LangGraph, CrewAI):
  - **Runtime** – chạy agent serverless, cô lập phiên, chạy lâu
  - **Memory** – bộ nhớ ngắn hạn/dài hạn
  - **Gateway** – biến **API/Lambda thành tool (MCP)** cho agent
  - **Identity** – xác thực agent và **ủy quyền truy cập** thay người dùng (OAuth)
  - **Browser / Code Interpreter** – công cụ tích hợp
  - **Observability** – trace, metric (OpenTelemetry → CloudWatch)
- **Step Functions** cũng điều phối được GenAI workflow (tích hợp Bedrock) khi luồng **xác định trước**

> 🎯 "Luồng cố định, cần kiểm soát từng bước" → **Step Functions + Bedrock**; "Model tự quyết định gọi tool nào" → **Bedrock Agents / AgentCore**.

### Bảo mật, quản trị, chi phí

> 📖 **Định nghĩa:** **Cross-region inference** là Bedrock tự định tuyến request sang region khác trong cùng **inference profile** để tăng throughput.

- **Dữ liệu**: không dùng để huấn luyện FM; mã hóa **KMS**; truy cập private qua **VPC interface endpoint (PrivateLink)**
- **IAM**: giới hạn model nào được gọi (`bedrock:InvokeModel` theo ARN model), ép guardrail
- **Model invocation logging** → CloudWatch Logs / S3 (audit prompt & response); **CloudTrail** ghi API call
- **Giám sát**: CloudWatch metric (invocations, latency, input/output tokens, throttles)
- **Chi phí & throughput**:
  - **On-demand** (theo token) – mặc định
  - **Batch inference** – rẻ hơn cho xử lý hàng loạt không cần real-time
  - **Provisioned Throughput** – năng lực cố định, cần cho model tùy chỉnh
  - **Cross-region inference profiles** – tăng throughput, giảm throttling
  - **Prompt caching** – giảm chi phí/độ trễ khi prompt lặp lại
  - **Intelligent prompt routing** – chuyển request giữa model lớn/nhỏ theo độ khó
- **Đánh giá model**: Bedrock **Model Evaluation** (tự động hoặc con người)

## 🎯 Mẹo thi

- "Ứng dụng GenAI dùng nhiều model, serverless, không quản lý hạ tầng" → **Bedrock**
- "Chatbot trả lời theo tài liệu nội bộ, có trích dẫn, dữ liệu đổi thường xuyên" → **Bedrock Knowledge Bases (RAG)**
- "Vector store serverless cho RAG" → **OpenSearch Serverless** (hoặc Aurora pgvector nếu đã có Aurora)
- "Chặn chatbot nói về chủ đề cấm, che số thẻ/CMND" → **Guardrails** (denied topics + sensitive info filter)
- "Giảm hallucination" → **RAG + contextual grounding check**
- "Agent đặt lịch, gọi API nội bộ, cần người duyệt trước khi thanh toán" → **Bedrock Agents + action group + user confirmation**
- "Chạy agent tự xây (LangGraph/Strands) ở production, có memory, identity, observability" → **AgentCore**
- "Gọi Bedrock không qua Internet" → **VPC interface endpoint**
- "Audit nội dung prompt/response" → **model invocation logging**
- "Bị throttle khi gọi model" → **cross-region inference** / Provisioned Throughput
- "Xử lý 1 triệu tài liệu qua đêm, rẻ" → **batch inference**
- "Model tùy chỉnh (fine-tuned)" → cần **Provisioned Throughput**
