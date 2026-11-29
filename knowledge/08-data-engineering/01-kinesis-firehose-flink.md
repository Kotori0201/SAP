# Kinesis Data Streams, Amazon Data Firehose & Managed Service for Apache Flink

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Streaming data** | Dữ liệu phát sinh **liên tục** theo thời gian thực (clickstream, log, IoT, metric). |
| **Amazon Kinesis Data Streams (KDS)** | Dịch vụ **thu thập và lưu trữ** dữ liệu streaming real-time, cho phép **nhiều consumer đọc và đọc lại (replay)**. |
| **Shard** | Đơn vị năng lực của KDS: **1 MB/s (1.000 record/s) vào, 2 MB/s ra**. |
| **Partition key** | Khóa quyết định record vào shard nào; record **cùng partition key giữ thứ tự**. |
| **KPL / KCL** | *Kinesis Producer Library* (ghi tối ưu) / *Kinesis Client Library* (đọc tối ưu, có checkpoint). |
| **Enhanced fan-out** | Mỗi consumer có **2 MB/s/shard riêng**, đẩy dữ liệu (push), độ trễ ~70 ms. |
| **Amazon Data Firehose** (trước là Kinesis Data Firehose) | Dịch vụ **nạp dữ liệu streaming fully managed** vào S3, Redshift, OpenSearch, Splunk, HTTP… theo **buffer**, gần real-time. |
| **Amazon Managed Service for Apache Flink** (trước là Kinesis Data Analytics) | Chạy ứng dụng **Apache Flink** (Java, Scala, SQL) managed để **xử lý/phân tích stream** real-time. |

## Nội dung chính

### Kinesis Data Streams

> 📖 **Định nghĩa:** **Replay** là consumer đọc lại dữ liệu cũ trong khoảng retention.

- Producer: ứng dụng, clickstream, IoT, metric & log, **Kinesis Agent**
- Consumer: ứng dụng (KCL), **Lambda**, **Firehose**, **Managed Flink**
- **Retention tới 365 ngày**, **replay** được
- **Không xóa được** dữ liệu cho đến khi hết hạn (immutable)
- Record tới **10 MiB** (🆕 trước là 1 MB) — use case điển hình là nhiều record **nhỏ** real-time
- **Thứ tự đảm bảo** cho dữ liệu cùng **partition key** (trong một shard)
- Mã hóa: **KMS at rest**, **HTTPS in-flight**
- **KPL** cho producer tối ưu, **KCL** cho consumer tối ưu

### Capacity Modes

> 📖 **Định nghĩa:** **Provisioned mode** là tự chọn số shard; **On-demand mode** là AWS tự scale theo lưu lượng.

| **Provisioned** | **On-demand** |
|---|---|
| Chọn **số shard** | Không cần quản lý capacity |
| Mỗi shard **1 MB/s vào** (1.000 record/s), **2 MB/s ra** | Mặc định **4 MB/s vào** (4.000 record/s) |
| **Scale thủ công** (split/merge shard) | **Tự scale** theo đỉnh **30 ngày** gần nhất |
| Trả theo **shard/giờ** | Trả theo **stream/giờ + GB vào/ra** |

### Amazon Data Firehose

> 📖 **Định nghĩa:** **Buffer** là vùng gom dữ liệu tạm; Firehose **xả (flush)** buffer khi đạt **kích thước** hoặc **thời gian**.

- **Fully managed**, không quản trị, **tự scale**
- **Near real-time** (buffer theo thời gian & kích thước; có thể tắt buffer)
- Nguồn: ứng dụng, client, **SDK**, **Kinesis Agent**, **KDS**, **CloudWatch Logs & Events**, **AWS IoT**
- Đích:
  - **AWS**: **S3**, **Redshift** (COPY qua S3), **OpenSearch**
  - **Bên thứ 3**: Splunk, Datadog, New Relic, MongoDB…
  - **Custom**: **HTTP endpoint**
- **Chuyển đổi định dạng** JSON → **Parquet / ORC** (chỉ khi đích là S3)
- **Biến đổi dữ liệu bằng Lambda** (vd CSV → JSON), có blueprint
- **Nén** khi đích S3: GZIP, ZIP, SNAPPY (chỉ **GZIP** nếu tiếp tục load vào Redshift)
- Backup **toàn bộ hoặc dữ liệu lỗi** vào **S3 backup bucket**
- Trả theo **lượng dữ liệu** đi qua
- ⚠️ **Spark / KCL không đọc từ Firehose**

### Firehose Buffer Sizing

> 📖 **Định nghĩa:** **Buffer size** (vd 32 MB) và **buffer interval** (vd 2 phút) là hai ngưỡng flush.

- Đạt **buffer size** → flush; đạt **buffer time** → flush
- Firehose có thể **tự tăng buffer size** để tăng throughput
- **Throughput cao** → chạm **buffer size**; **throughput thấp** → chạm **buffer time**

### KDS vs Firehose

> 📖 **Định nghĩa:** **Real-time** (~200 ms) vs **near real-time** (vài giây – phút do buffer).

| **Kinesis Data Streams** | **Firehose** |
|---|---|
| Phải **viết code** producer/consumer | **Fully managed**, gửi tới S3, Splunk, Redshift, OpenSearch |
| **Real-time** (~200 ms classic, **~70 ms enhanced fan-out**) | **Near real-time** |
| On-demand hoặc Provisioned | **Tự scale** |
| **Lưu 1–365 ngày, replay, nhiều consumer** | **Không lưu dữ liệu** |
| Kết hợp Lambda để ghi real-time vào OpenSearch | Biến đổi serverless bằng Lambda |

### Managed Service for Apache Flink

> 📖 **Định nghĩa:** **Checkpoint/snapshot** là bản lưu trạng thái ứng dụng Flink để khôi phục khi lỗi.

- Flink (Java, Scala, SQL) – framework xử lý **data stream**
- Nguồn: **Kinesis Data Streams**, **Amazon MSK**
- Chạy **bất kỳ ứng dụng Flink** trên cluster managed
- Compute provisioned, **tính toán song song, tự scale**
- **Backup ứng dụng** bằng checkpoint & snapshot
- ⚠️ **Flink không đọc từ Firehose**

## 🎯 Mẹo thi

- "Real-time, nhiều consumer, replay, giữ dữ liệu nhiều ngày" → **Kinesis Data Streams**
- "Nạp stream vào S3/Redshift/OpenSearch, không viết code" → **Firehose**
- "Chuyển JSON sang Parquet trước khi vào S3" → **Firehose format conversion**
- "Phân tích stream real-time (window, aggregation) bằng SQL/Java" → **Managed Flink**
- "Giữ thứ tự theo user" → **partition key = user_id**
- "Throughput tăng, ProvisionedThroughputExceeded" → thêm shard (split) hoặc **on-demand**
- "Nhiều consumer đọc cùng stream, độ trễ thấp" → **enhanced fan-out**
- "Firehose → Flink / Spark đọc" → ❌ không được
