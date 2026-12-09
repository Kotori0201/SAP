# Kinesis Video Streams & AWS IoT Core ⛔

[⬅ Về mục lục section](README.md)

> ⛔ **Ngoài phạm vi SAP-C03:** **Kinesis Video Streams** (nhóm Media) và **toàn bộ dịch vụ IoT** đã bị bỏ khỏi danh sách in-scope. Giữ lại để tham khảo, ưu tiên thấp; có thể gặp làm phương án nhiễu. Xem [00-sap-c02-vs-c03.md](../00-sap-c02-vs-c03.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon Kinesis Video Streams (KVS)** | Dịch vụ **thu nhận, lưu trữ và xử lý luồng video** từ thiết bị (camera an ninh, body cam, điện thoại). |
| **KVS Producer / Parser Library** | Thư viện gửi video lên KVS (producer) và đọc/tách frame (parser). |
| **Rekognition Video** | Tính năng Rekognition phân tích **video stream** (vd nhận diện khuôn mặt theo face collection). |
| **IoT (Internet of Things)** | Mạng các **thiết bị kết nối Internet** thu thập và truyền dữ liệu. |
| **AWS IoT Core** | Dịch vụ **kết nối thiết bị IoT tới AWS** serverless, bảo mật, scale tới tỷ thiết bị; mô hình **publish/subscribe** qua **MQTT**. |
| **IoT Topic** | Kênh MQTT thiết bị publish/subscribe message. |
| **IoT Rules / Rules Actions** | Quy tắc SQL-like trên message IoT để **định tuyến tới dịch vụ AWS** (Lambda, Kinesis, DynamoDB, S3…). |

## Nội dung chính

### Kinesis Video Streams ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- **Một video stream mỗi thiết bị** (producer): camera an ninh, body cam, smartphone
- Dùng **KVS Producer library**
- Dữ liệu lưu bên dưới trong **S3** (nhưng **không truy cập trực tiếp** được)
- ⚠️ **Không output stream ra S3** trực tiếp (phải tự xây giải pháp)
- **Consumer**: EC2 phân tích real-time hoặc batch, **KVS Parser Library**
- Tích hợp **Rekognition** để nhận diện khuôn mặt

### Video Streaming & Rekognition ⛔

> 📖 **Định nghĩa:** **Face collection** là tập khuôn mặt đã biết dùng để so khớp.

- Producer → **KVS** → **Rekognition Video** (so với **face collection**) → **metadata stream** → **Kinesis Data Streams** → consumer (EC2/KCL, Firehose, Flink)

### AWS IoT Core ⛔

> 📖 **Định nghĩa:** Xem bảng trên.

- Kết nối thiết bị IoT tới AWS dễ dàng
- **Serverless, bảo mật, scale** tới **tỷ thiết bị, nghìn tỷ message**
- Tích hợp nhiều dịch vụ (Lambda, S3, SageMaker…)
- Xây ứng dụng IoT **thu thập, xử lý, phân tích, hành động** trên dữ liệu

### IoT Rules – Integrations ⛔

> 📖 **Định nghĩa:** Xem *IoT Rules* ở bảng trên.

- IoT Topic → **IoT Rules** → Rules Actions: **Kinesis, DynamoDB, SQS, MSK, SNS, S3, Lambda**…
- Kiến trúc phổ biến: **IoT Core → Kinesis Data Firehose** (tùy chọn Lambda biến đổi) → **S3 / Redshift / OpenSearch**
- Lưu time series: IoT Core → **Timestream** (xem Data Engineering)

## 🎯 Mẹo thi

- "Ingest video từ hàng nghìn camera, phân tích khuôn mặt" → **Kinesis Video Streams + Rekognition Video**
- "Ghi video KVS thẳng vào S3" → ❌ không có sẵn, phải tự xây consumer
- "Hàng triệu thiết bị gửi dữ liệu qua MQTT" → **IoT Core**
- "Định tuyến message IoT tới DynamoDB/Kinesis/Lambda" → **IoT Rules actions**
- "Lưu dữ liệu IoT vào S3 gần real-time" → **IoT Core → Firehose → S3**
