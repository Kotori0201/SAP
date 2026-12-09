# 🆕 Chi phí theo SAP-C03: Database Savings Plans, Cost Categories, chi phí AI & observability (D3)

[⬅ Về mục lục section](README.md)

> Bổ sung cho [11-cost-control](../11-cost-control/README.md). Domain 3 chiếm **15%**.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Database Savings Plans** | Cam kết **$/giờ trong 1 năm** cho dịch vụ database managed, giảm tới **35%**, tự áp dụng bất kể engine, instance family, size, deployment, region. |
| **AWS Cost Categories** | Quy tắc **nhóm chi phí** theo account, tag, dịch vụ… thành các nhóm nghiệp vụ (team, sản phẩm) hiển thị trong Cost Explorer/CUR/Budgets. |
| **Split charge** | Quy tắc trong Cost Categories **chia chi phí dùng chung** (vd account shared) cho các nhóm khác theo tỷ lệ. |
| **Split cost allocation data** | Dữ liệu CUR chia chi phí **EC2 dùng chung** xuống **từng task ECS / pod EKS** theo CPU/memory sử dụng. |
| **Bedrock service tier** | Mức dịch vụ khi gọi model on-demand: **Priority** (nhanh, đắt hơn), **Standard** (mặc định), **Flex** (rẻ hơn, chậm hơn khi tải cao). |
| **Batch inference (Bedrock)** | Gửi **nhiều prompt một lần** qua file S3, xử lý bất đồng bộ, **giá thấp hơn** on-demand. |
| **Prompt caching** | Cache phần đầu prompt lặp lại (system prompt, tài liệu dài) → **giảm token tính phí và độ trễ**. |
| **Cross-Region inference** | **Inference profile** tự chuyển request tới region khác trong cùng vùng địa lý (hoặc global) để tăng throughput. |
| **Aurora I/O-Optimized** | Cấu hình lưu trữ Aurora **không tính phí theo I/O**, giá instance/storage cao hơn; lợi khi I/O lớn. |

## Nội dung chính

### Database Savings Plans

> 📖 **Định nghĩa:** Xem bảng trên.

- Áp cho: **Aurora, RDS, DynamoDB, ElastiCache (Valkey), DocumentDB, Neptune, Keyspaces, Timestream, DMS**; sau đó thêm **OpenSearch Service, Neptune Analytics** (danh sách có thể còn mở rộng).
- Áp cho cả **serverless** và **provisioned**; với instance là **thế hệ 7 trở lên**.
- Khác **RDS Reserved Instance**: RI gắn với engine/instance family/region; Database SP **linh hoạt** khi đổi engine, chuyển sang serverless, đổi region.
- Có thể **kết hợp**: RI/DynamoDB reserved capacity cho workload này, Database SP cho workload khác.

| Mua gì | Phạm vi | Kỳ hạn |
|---|---|---|
| **Compute SP** | EC2, Lambda, Fargate | 1 / 3 năm |
| **EC2 Instance SP** | Một instance family, một region | 1 / 3 năm |
| **Database SP** | Database managed (danh sách trên) | **1 năm** |
| **SageMaker SP** | SageMaker AI instance | 1 / 3 năm |
| **RDS RI / DynamoDB reserved capacity** | Cấu hình cố định | 1 / 3 năm |

### Chọn chế độ lưu trữ & capacity database

> 📖 **Định nghĩa:** Chọn cách tính phí phù hợp mẫu tải.

| Tình huống | Chọn |
|---|---|
| Aurora có **chi phí I/O > ~25%** tổng chi phí DB | **Aurora I/O-Optimized** |
| Aurora tải thất thường, dev/test | **Aurora Serverless v2** (scale về mức thấp) |
| DynamoDB tải khó đoán | **On-demand** |
| DynamoDB tải ổn định, dự đoán được | **Provisioned + auto scaling** (+ reserved capacity) |
| Snapshot EBS cũ tích tụ | **Data Lifecycle Manager** (tạo/xóa theo lịch) hoặc **AWS Backup** retention |

### Phân bổ chi phí: Cost Categories & split cost allocation

> 📖 **Định nghĩa:** **Chargeback** = tính tiền lại cho từng team; **showback** = chỉ cho team xem chi phí của mình.

- **Cost Categories**: quy tắc theo account, tag, dịch vụ, charge type; có **default value** cho phần chưa khớp; dùng trong **Cost Explorer, CUR, Budgets**, và có thể làm phạm vi chia sẻ **Savings Plans/RI**.
- **Split charge**: chia chi phí account shared (network, security) cho các team theo **tỷ lệ cố định, đều, hoặc theo chi phí**.
- **Split cost allocation data** (ECS, EKS): chi phí theo **task/pod** thay vì cả instance; bật trong CUR.
- **Theo dõi token Bedrock**: metric `InputTokenCount`/`OutputTokenCount`, **application inference profile** gắn **tag** cho từng team/ứng dụng → chia chi phí GenAI.
- Bắt buộc tag: **tag policy** (Organizations) + SCP `aws:RequestTag` + Config rule `required-tags`.

### Tối ưu chi phí GenAI

> 📖 **Định nghĩa:** Giảm chi phí suy luận model mà vẫn đạt yêu cầu chất lượng/độ trễ.

| Đòn bẩy | Khi dùng |
|---|---|
| **Chọn model nhỏ hơn / model distillation** | Tác vụ đơn giản không cần model lớn |
| **Intelligent prompt routing** | Tự chuyển prompt dễ sang model rẻ trong cùng họ |
| **Batch inference** | Xử lý offline hàng loạt (tóm tắt, phân loại) |
| **Flex tier** | Tác vụ **không tương tác**, chịu được độ trễ (đánh giá model, tóm tắt, agent chạy nền) |
| **Priority tier** | Ứng dụng **khách hàng tương tác**, cần độ trễ thấp kể cả lúc cao điểm |
| **Prompt caching** | Prompt dài lặp lại (system prompt, tài liệu, few-shot) |
| **Provisioned Throughput** | Throughput **cố định, đảm bảo**, bắt buộc với **custom model** |
| **RAG thay vì fine-tune** | Kiến thức thay đổi thường xuyên |
| **Semantic cache** (ElastiCache/MemoryDB vector) | Câu hỏi trùng ý lặp lại nhiều |

- **Cross-Region inference**: tăng throughput, chịu lỗi region; AWS không tính phí định tuyến riêng, giá tính theo region nguồn. Chú ý **data residency** → dùng profile theo **vùng địa lý** thay vì global khi cần.
- SageMaker AI: **Serverless Inference** cho tải ít, **Asynchronous Inference** cho request lớn/lâu (scale về 0), **Multi-model endpoint** cho nhiều model nhỏ, **Savings Plans** cho tải ổn định.

### Chi phí observability

> 📖 **Định nghĩa:** Chi phí log, metric, trace tăng nhanh khi hệ thống lớn.

- **Log**: đặt **retention** cho mọi log group (mặc định là giữ mãi); dùng **Infrequent Access log class** cho log ít truy vấn; **lọc** bớt log debug ở nguồn.
- Gom log nhiều account → archive **S3 + lifecycle sang Glacier** thay vì giữ lâu trong CloudWatch Logs.
- **Metric**: tránh custom metric có **dimension cardinality cao** (vd userId); dùng **Embedded Metric Format**/metric filter có chủ đích; gộp metric.
- **Trace**: đặt **sampling rule** X-Ray/ADOT thay vì trace 100%.
- **Flow Logs**: chỉ bật nơi cần, chọn trường, gửi S3 (rẻ hơn CloudWatch Logs).

## 🎯 Mẹo thi

- "Nhiều engine DB, sắp chuyển sang serverless và đổi region, muốn cam kết linh hoạt" → **Database Savings Plans**.
- "Chi phí account network dùng chung phải chia lại cho 5 team" → **Cost Categories + split charge**.
- "Chi phí cluster EKS dùng chung theo từng team/namespace" → **split cost allocation data**.
- "Tóm tắt 1 triệu tài liệu qua đêm, rẻ nhất" → **Bedrock batch inference** (hoặc Flex tier).
- "Hóa đơn CloudWatch Logs tăng mạnh" → **retention + Infrequent Access + archive S3**.
