# AWS AI Services (Rekognition, Transcribe, Polly, Translate, Lex, Connect, Comprehend, Textract, Kendra, Personalize) ⛔

[⬅ Về mục lục section](README.md)

> ⛔ **Ngoài phạm vi SAP-C03:** Các dịch vụ AI riêng lẻ (**Rekognition, Transcribe, Polly, Translate, Lex, Comprehend, Textract, Kendra, Personalize**) đã bị bỏ khỏi danh sách in-scope; C03 chỉ liệt kê **Amazon Bedrock** và **SageMaker AI** làm mục cha. **Comprehend Medical** bị đưa vào out-of-scope. Giữ lại để tham khảo, ưu tiên thấp; có thể gặp làm phương án nhiễu. Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AI service (pre-trained)** | Dịch vụ AI **đã huấn luyện sẵn**, gọi qua API, **không cần kiến thức ML**. |
| **Amazon Rekognition** | Phân tích **ảnh và video**: đối tượng, người, chữ, cảnh, khuôn mặt, kiểm duyệt nội dung. |
| **Amazon Augmented AI (A2I)** | Dịch vụ đưa kết quả ML có độ tin cậy thấp sang **con người review**. |
| **Amazon Transcribe** | **Giọng nói → văn bản** (ASR), có **che PII** và tự nhận diện ngôn ngữ. |
| **Amazon Polly** | **Văn bản → giọng nói** tự nhiên. |
| **SSML / Lexicon** | *Speech Synthesis Markup Language* để tùy chỉnh cách đọc; lexicon tùy chỉnh **cách phát âm từ**. |
| **Amazon Translate** | **Dịch máy** ngôn ngữ tự nhiên. |
| **Amazon Lex** | Xây **chatbot/voicebot** (công nghệ của Alexa): ASR + hiểu ý định (NLU). |
| **Amazon Connect** | **Contact center trên cloud**: nhận cuộc gọi, contact flow, tích hợp CRM. |
| **Amazon Comprehend** | **NLP**: ngôn ngữ, thực thể, cụm từ khóa, **cảm xúc (sentiment)**, chủ đề. |
| **Amazon Comprehend Medical** | NLP cho **văn bản y khoa**, phát hiện **PHI** (`DetectPHI`). |
| **Amazon Textract** | Trích **văn bản, chữ viết tay, bảng, form** từ tài liệu scan. |
| **Amazon Kendra** | **Tìm kiếm tài liệu doanh nghiệp** bằng ngôn ngữ tự nhiên, trích câu trả lời. |
| **Amazon Personalize** | **Gợi ý cá nhân hóa real-time** (công nghệ của Amazon.com). |

## Nội dung chính

### Amazon Rekognition ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- Tìm **đối tượng, người, chữ, cảnh** trong ảnh và video
- **Phân tích & tìm kiếm khuôn mặt** (xác minh người dùng, đếm người); database "khuôn mặt quen"; nhận diện người nổi tiếng
- Use case: labeling, **content moderation**, text detection, face analysis (độ tuổi, cảm xúc…), face search, celebrity, **pathing** (phân tích trận đấu)
- **Content moderation**: phát hiện nội dung không phù hợp; đặt **Minimum Confidence Threshold**; đẩy nội dung nhạy cảm sang **A2I** để người duyệt; hỗ trợ tuân thủ

### Amazon Transcribe ⛔

> 📖 **Định nghĩa:** **ASR** là *Automatic Speech Recognition* – nhận dạng giọng nói tự động.

- Speech → text bằng deep learning
- **Redaction**: tự **xóa PII**
- **Automatic Language Identification** cho audio đa ngôn ngữ
- Use case: chép lời **cuộc gọi chăm sóc khách hàng**, **phụ đề tự động**, metadata cho kho media tìm kiếm được

### Amazon Polly ⛔

> 📖 **Định nghĩa:** Xem *SSML / Lexicon* ở bảng trên.

- Text → giọng nói tự nhiên
- **Pronunciation lexicons**: từ cách điệu (`St3ph4ne` → "Stephane"), viết tắt (`AWS` → "Amazon Web Services"); dùng trong `SynthesizeSpeech`
- **SSML**: nhấn mạnh từ, phát âm theo ngữ âm, tiếng thở, thì thầm, giọng **Newscaster**

### Amazon Translate ⛔

> 📖 **Định nghĩa:** **Localization** là bản địa hóa nội dung cho người dùng ở ngôn ngữ/vùng khác.

- Dịch tự nhiên, chính xác; **bản địa hóa** website, ứng dụng; dịch khối lượng lớn

### Amazon Lex & Connect ⛔

> 📖 **Định nghĩa:** **Intent** là ý định người dùng mà bot nhận ra (vd "đặt lịch hẹn").

- **Lex**: ASR + **NLU** nhận diện intent → chatbot, call center bot
- **Connect**: nhận cuộc gọi, **contact flow**, contact center ảo; tích hợp CRM/AWS; **không trả trước**, rẻ hơn ~80% giải pháp truyền thống
- Luồng: cuộc gọi → **Connect** → stream → **Lex** (nhận intent) → **Lambda** → CRM (đặt lịch)

### Amazon Comprehend & Comprehend Medical ⛔

> 📖 **Định nghĩa:** **NLP** là *Natural Language Processing* – xử lý ngôn ngữ tự nhiên.

- **Comprehend**: fully managed, serverless; ngôn ngữ, **key phrases, địa điểm, người, thương hiệu, sự kiện**, **sentiment**, tokenization, **topic modeling**
  - Use case: phân tích email khách hàng tìm nguyên nhân trải nghiệm tốt/xấu; nhóm bài viết theo chủ đề
- **Comprehend Medical**: ghi chú bác sĩ, tóm tắt xuất viện, kết quả xét nghiệm; phát hiện **PHI** (`DetectPHI`); kết hợp S3, Firehose, Transcribe

### Amazon Textract ⛔

> 📖 **Định nghĩa:** **OCR** là nhận dạng ký tự quang học; Textract mạnh hơn OCR thường vì hiểu **form và bảng**.

- Trích text, **chữ viết tay**, dữ liệu từ tài liệu scan → JSON
- Trích **form và bảng**; đọc PDF, ảnh…
- Use case: tài chính (hóa đơn, báo cáo), y tế (hồ sơ, bảo hiểm), khu vực công (tờ khai thuế, **CMND, hộ chiếu**)

### Amazon Kendra ⛔

> 📖 **Định nghĩa:** **Incremental learning** là hệ thống học từ phản hồi/tương tác của người dùng để cải thiện kết quả.

- Tìm kiếm tài liệu bằng ML: **trích câu trả lời** từ text, PDF, HTML, PowerPoint, Word, FAQ
- Nguồn: S3, RDS, Google Drive, SharePoint, OneDrive, bên thứ 3…
- **Tìm kiếm ngôn ngữ tự nhiên** ("Bàn IT support ở đâu?" → "Tầng 1")
- **Học từ tương tác**; tinh chỉnh kết quả thủ công (độ quan trọng, độ mới…)
- 🆕 Có thể làm **retriever cho RAG** (GenAI Index)

### Amazon Personalize ⛔

> 📖 **Định nghĩa:** **Recommendation engine** là hệ thống gợi ý sản phẩm/nội dung phù hợp cho từng người.

- Gợi ý **cá nhân hóa real-time**, re-ranking, marketing trực tiếp
- Ví dụ: mua dụng cụ làm vườn → gợi ý món tiếp theo
- Đọc dữ liệu từ **S3** + tích hợp **real-time**; API cho website, mobile, SMS, email
- **Triển khai trong vài ngày**, không cần tự xây/train/deploy ML

## 🎯 Mẹo thi

- "Kiểm duyệt ảnh user upload, cần người duyệt trường hợp nghi ngờ" → **Rekognition + A2I**
- "Chép lời cuộc gọi và che số thẻ" → **Transcribe redaction**
- "Phân tích cảm xúc review/email" → **Comprehend**
- "Trích thông tin từ hóa đơn/hộ chiếu scan" → **Textract**
- "Phát hiện thông tin sức khỏe (PHI) trong ghi chú bác sĩ" → **Comprehend Medical**
- "Call center: nhận cuộc gọi, bot hiểu ý định, gọi CRM" → **Connect + Lex + Lambda**
- "Đọc thông báo bằng giọng nói, phát âm đúng tên thương hiệu" → **Polly + lexicon**
- "Tìm kiếm ngôn ngữ tự nhiên trên SharePoint/S3 nội bộ" → **Kendra** (hoặc Q Business)
- "Gợi ý sản phẩm" → **Personalize**
- "Dịch nội dung website" → **Translate**
