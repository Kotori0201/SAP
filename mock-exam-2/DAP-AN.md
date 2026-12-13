# ✅ Đáp án & giải thích – Mock Exam #2 SAP-C03

[⬅ Về README mock exam](README.md) · [Đề thi](DE-THI.md) · [Phiếu trả lời](PHIEU-TRA-LOI.md)

> ⚠️ Chỉ mở sau khi làm xong toàn bộ đề.

## 1. Bảng đáp án nhanh

| Câu | Đáp án | Domain | Câu | Đáp án | Domain | Câu | Đáp án | Domain |
|---|---|---|---|---|---|---|---|---|
| 1 | **C** | D2 | 26 | **A** | D2 | 51 | **A** | D1 |
| 2 | **A** | D1 | 27 | **D** | D1 | 52 | **B** | D2 |
| 3 | **B** | D3 | 28 | **B** | D3 | 53 | **C** | D4 |
| 4 | **D** | D4 | 29 | **D** | D4 | 54 | **B** | D5 |
| 5 | **A** | D1 | 30 | **C** | D5 | 55 | **B** | D3 |
| 6 | **D** | D2 | 31 | **B** | D1 | 56 | **D** | D1 |
| 7 | **D** | D5 | 32 | **B** | D2 | 57 | **C** | D2 |
| 8 | **C** | D1 | 33 | **B, D** | D3 | 58 | **C** | D5 |
| 9 | **D** | D2 | 34 | **A** | D1 | 59 | **A** | D4 |
| 10 | **C** | D3 | 35 | **C** | D2 | 60 | **A** | D2 |
| 11 | **C** | D1 | 36 | **D** | D4 | 61 | **B** | D1 |
| 12 | **B** | D4 | 37 | **C** | D5 | 62 | **A, E** | D5 |
| 13 | **D** | D2 | 38 | **D** | D1 | 63 | **A** | D3 |
| 14 | **B** | D5 | 39 | **B** | D2 | 64 | **A** | D2 |
| 15 | **D** | D1 | 40 | **C** | D3 | 65 | **C** | D4 |
| 16 | **B** | D2 | 41 | **D** | D4 | 66 | **C** | D1 |
| 17 | **A** | D3 | 42 | **A** | D5 | 67 | **B** | D5 |
| 18 | **C** | D4 | 43 | **A** | D1 | 68 | **C** | D1 |
| 19 | **D** | D5 | 44 | **D** | D2 | 69 | **B** | D4 |
| 20 | **D** | D1 | 45 | **C** | D3 | 70 | **D** | D2 |
| 21 | **A** | D2 | 46 | **A** | D4 | 71 | **A** | D3 |
| 22 | **C** | D3 | 47 | **B** | D5 | 72 | **A** | D5 |
| 23 | **A** | D1 | 48 | **C** | D2 | 73 | **B** | D2 |
| 24 | **B** | D2 | 49 | **A** | D1 | 74 | **A** | D5 |
| 25 | **D** | D5 | 50 | **D** | D5 | 75 | **B** | D1 |

**Domain:** **D1** Architecture design built for the cloud · **D2** Security, compliance & governance · **D3** Cost-optimized architecture · **D4** Resilience, migration & business continuity · **D5** Operational excellence & automation

## 2. Chấm điểm theo domain

| Domain | Số câu | Số câu đúng của bạn | Tỷ lệ |
|---|---|---|---|
| D1 – Architecture design built for the cloud (25%) | 19 |  |  |
| D2 – Security, compliance & governance (25%) | 19 |  |  |
| D3 – Cost-optimized architecture (15%) | 11 |  |  |
| D4 – Resilience, migration & business continuity (15%) | 11 |  |  |
| D5 – Operational excellence & automation (20%) | 15 |  |  |
| **Tổng** | **75** |  |  |

| Tỷ lệ đúng | Đánh giá |
|---|---|
| **≥ 75%** (≥ 57 câu) | Sẵn sàng thi |
| **65–74%** (49–56 câu) | Gần đạt – ôn lại domain yếu nhất, làm thêm 1 đề |
| **< 65%** (≤ 48 câu) | Chưa sẵn sàng – quay lại TONG-KET và ON-TAP của các section liên quan |

> Điểm thật của AWS là thang scaled 100–1000 (đạt 750) và có câu không tính điểm, nên tỷ lệ trên chỉ để tham khảo.

## 3. Giải thích từng câu

### Câu 1 — Đáp án: **C** · D2

**Permissions boundary** giới hạn quyền tối đa của role do developer tạo; điều kiện **`iam:PermissionsBoundary`** buộc mọi role mới phải gắn boundary, và chặn xóa boundary để không leo thang quyền. A chặn luôn việc tạo role; D chỉ kiểm tra, không ngăn; B phát hiện sau và chỉ bắt một trường hợp.

📚 Ôn lại: [01-identity-federation](../knowledge/01-identity-federation/README.md)

### Câu 2 — Đáp án: **A** · D1

EventBridge hỗ trợ gửi sự kiện **cross-account** tới event bus trung tâm; resource policy với **`aws:PrincipalOrgID`** cho phép mọi account trong org (kể cả account mới) mà không sửa từng lần. D phải thêm subscription cho mỗi topic mới; B phải tạo role cho từng account; C CloudTrail không chứa sự kiện nghiệp vụ và có độ trễ.

📚 Ôn lại: [07-service-communication](../knowledge/07-service-communication/README.md)

### Câu 3 — Đáp án: **B** · D3

**Database Savings Plans** cam kết $/giờ trong 1 năm, áp cho nhiều dịch vụ DB (Aurora, RDS, DynamoDB, ElastiCache, DocumentDB…), cả **serverless** lẫn provisioned, bất kể engine/region. D RI bị khóa vào instance class/region, không áp cho Serverless v2; A Compute SP không áp cho database managed; C chỉ giảm phần DynamoDB provisioned.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 4 — Đáp án: **D** · D4

RPO 1 giây cần **Aurora Global Database** (lag thường < 1 giây); RTO 15 phút đạt được nhờ application tier **đã chạy sẵn ở quy mô nhỏ** rồi scale out. B RPO tới 1 giờ; A đạt yêu cầu nhưng tốn gấp đôi; C backup tự động cross-Region không đạt RPO 1 giây và dựng app từ đầu dễ vượt RTO.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 5 — Đáp án: **A** · D1

**Message group ID = shipment ID** giữ thứ tự trong từng shipment nhưng xử lý song song giữa các group; **high throughput FIFO** đáp ứng tải lớn; dedup trong 5 phút là tính năng có sẵn của FIFO. C không đảm bảo thứ tự và có thể trùng; D không có thứ tự/dedup; B một group làm mọi thứ tuần tự, không đạt throughput.

📚 Ôn lại: [07-service-communication](../knowledge/07-service-communication/README.md)

### Câu 6 — Đáp án: **D** · D2

**User pool** để đăng nhập, **identity pool** đổi token thành credential tạm thời; biến chính sách **`${cognito-identity.amazonaws.com:sub}`** giới hạn mỗi người trong prefix riêng. A không khả thi ở quy mô hàng triệu và dùng key dài hạn; B lộ key, kiểm soát ở client không an toàn; C Identity Center dành cho nhân viên, không phải người dùng cuối của app.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 7 — Đáp án: **D** · D5

**StackSets service-managed** tích hợp Organizations: **automatic deployment** tự triển khai khi account vào OU và tự xóa stack khi rời OU (nếu không giữ lại). B thủ công; C tự xây và tự bảo trì; A RAM không chia sẻ template CloudFormation và phụ thuộc người dùng.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 8 — Đáp án: **C** · D1

**RDS Proxy** gom và tái sử dụng kết nối (connection pooling), hợp với Lambda có concurrency cao, không cần sửa code ngoài endpoint. D chỉ trì hoãn vấn đề và tốn kém; A làm API nghẽn; B là viết lại hoàn toàn.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 9 — Đáp án: **D** · D2

Snapshot mã hóa bằng **AWS managed key không chia sẻ được** vì không sửa được key policy; phải **copy và mã hóa lại bằng customer managed key**, cấp quyền key cho account đối tác. A không sửa được policy của aws/ebs; B snapshot mã hóa không thể public và vi phạm bảo mật; C không có tính năng export snapshot EBS sang S3 kiểu này.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 10 — Đáp án: **C** · D3

**Aurora I/O-Optimized** không tính phí theo I/O (instance và storage đắt hơn); AWS khuyên dùng khi I/O chiếm **hơn ~25%** chi phí Aurora. A không giảm phí I/O với tải ổn định; B tăng chi phí instance mà I/O vẫn tính phí; D phải migrate, thay đổi kiến trúc và mất lợi ích Aurora.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 11 — Đáp án: **C** · D1

**WebSocket API** giữ kết nối hai chiều do AWS quản lý; lưu **connectionId** ở DynamoDB và gửi tin bằng **`@connections`**. A tốn chi phí và có độ trễ; D Lambda sau ALB không giữ kết nối lâu dài; B push mobile không phục vụ trình duyệt theo kiểu này.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 12 — Đáp án: **B** · D4

**ARC routing control** là công tắc on/off có độ tin cậy cao (data plane đa region) để **operator chủ động** chuyển traffic; **readiness check** kiểm tra liên tục region dự phòng (quota, capacity, cấu hình). A càng dễ flapping hơn; D gửi traffic đi cả hai region, sai mô hình active/passive; C phụ thuộc control plane Route 53 và vẫn tự động, dễ flapping.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 13 — Đáp án: **D** · D2

Đây là **data perimeter** phía mạng: **endpoint policy** với **`aws:ResourceOrgID`** chặn truy cập bucket không thuộc org đi qua endpoint, kể cả khi dùng credential của account ngoài. A SCP không áp cho credential của account bên ngoài; C bảo vệ bucket công ty, không ngăn đẩy dữ liệu ra bucket bên ngoài; B prefix list gồm mọi bucket S3 trong region.

📚 Ôn lại: [13-vpc](../knowledge/13-vpc/README.md)

### Câu 14 — Đáp án: **B** · D5

**CDK Aspects** duyệt toàn bộ cây construct lúc **synth**, thêm lỗi (Annotations) để chặn trước khi deploy, chạy được cả máy dev lẫn CI. D, C phát hiện sau khi đã tạo; A xóa tài nguyên là phản ứng sau và rủi ro.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 15 — Đáp án: **D** · D1

**Distributed Map** xử lý song song hàng triệu item từ S3 (tối đa 10.000 child execution), có **tolerated failure**, ghi kết quả và chạy lại phần lỗi. B tự viết orchestration; C event notification chỉ phát cho object **mới**; A phải tự nạp key và tự theo dõi lỗi.

📚 Ôn lại: [07-service-communication](../knowledge/07-service-communication/README.md)

### Câu 16 — Đáp án: **B** · D2

**IAM Roles Anywhere** cho workload ngoài AWS dùng **chứng chỉ X.509** từ CA sẵn có để lấy **credential tạm thời**. A vẫn là key dài hạn; C lưu access key vẫn là credential dài hạn; D đường mạng riêng không thay thế được xác thực.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 17 — Đáp án: **A** · D3

Truyền từ S3 tới CloudFront **không tính phí data transfer**, và giá data transfer out của CloudFront thường thấp hơn S3; cache ở edge giúp tải nhanh hơn. C tăng chi phí và dành cho upload/đường dài; D nhân chi phí lưu trữ và replication; B chỉ giảm phí lưu trữ, không giảm phí transfer.

📚 Ôn lại: [05-caching](../knowledge/05-caching/README.md)

### Câu 18 — Đáp án: **C** · D4

**Compliance mode** không ai xóa được sau khi hết **cooling-off period**; cooling-off cho phép sửa sai cấu hình. B governance cho phép user có quyền mở khóa; A admin có thể sửa policy; D DLM quản lý vòng đời, không chống xóa.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 19 — Đáp án: **D** · D5

**CloudWatch RUM** thu dữ liệu từ **người dùng thật** trên trình duyệt (tải trang, lỗi JS, Web Vitals) theo trình duyệt/quốc gia, chỉ cần chèn đoạn script. B là người dùng giả lập, không phản ánh trải nghiệm thật; C, A chỉ thấy phía server.

📚 Ôn lại: [09-monitoring](../knowledge/09-monitoring/README.md)

### Câu 20 — Đáp án: **D** · D1

**Bedrock Knowledge Bases** lo phần ingest (chunk, embed, sync) và **RetrieveAndGenerate** trả lời kèm **citation**; dùng **Aurora pgvector** tận dụng engine đội đã vận hành. A tốn kém, không có citation, cập nhật chậm; B nhiều vận hành; C vượt context window và rất đắt.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 21 — Đáp án: **A** · D2

**Block Public Access ở mức account** áp cho mọi bucket hiện tại và tương lai; **SCP** chặn tắt cài đặt này nên admin account không đổi được. C không phủ bucket mới và thủ công; D, B chỉ phát hiện sau.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 22 — Đáp án: **C** · D3

**Batch inference** xử lý bất đồng bộ từ S3 với giá **thấp hơn on-demand**, hợp với tác vụ không cần kết quả ngay. B trả tiền cả ngày cho tải chỉ chạy ban đêm; A đắt hơn; D không giảm số tài liệu và tăng token tính phí.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 23 — Đáp án: **A** · D1

**HPA** scale số pod theo metric; **Karpenter** tạo node đúng loại, đúng kích thước nhanh dựa trên pod pending và **gom (consolidate)** node thừa. D lãng phí; B không thêm node; C không theo tải thực tế.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 24 — Đáp án: **B** · D2

**Bedrock Guardrails** áp dụng độc lập với model: **denied topics**, **prompt attack filter**, **sensitive information filter** (mask/block PII hoặc regex). C prompt có thể bị vượt qua bằng prompt injection; D Macie quét dữ liệu S3, không lọc phản hồi real-time; A tốn kém và không bảo đảm, không áp cho model khác.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 25 — Đáp án: **D** · D5

**Deployment circuit breaker** phát hiện task liên tục không lên được, **dừng triển khai và tự rollback**, chỉ cần bật trên service. C thay đổi lớn và vẫn thủ công; A làm lỗi phát hiện chậm hơn; B chỉ cảnh báo.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 26 — Đáp án: **A** · D2

**Verified Access** là truy cập zero trust **không cần VPN**, đánh giá **từng request** theo danh tính (Identity Center) và **trạng thái thiết bị**. B không kiểm tra người dùng/thiết bị, nhân viên làm việc từ xa bị chặn; C không có thông tin thiết bị; D vẫn là VPN.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 27 — Đáp án: **D** · D1

**Cloud WAN** là mạng toàn cầu cấu hình bằng **policy**: **segment** để cô lập môi trường, **attachment policy** theo tag, **network function group** để chèn firewall. C làm được nhưng vận hành rất nặng ở 12 region; A không mở rộng và không có transitive routing; B dành cho kết nối service-to-service, không phải WAN/chi nhánh.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 28 — Đáp án: **B** · D3

**Cost Categories** nhóm chi phí theo account/tag thành đơn vị kinh doanh; **split charge** chia chi phí dùng chung theo tỷ lệ chi tiêu (proportional). A tự làm hằng tháng; C thay đổi kiến trúc lớn, tốn kém; D chỉ theo dõi ngưỡng, không phân bổ.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 29 — Đáp án: **D** · D4

**DynamoDB global tables** là **multi-active**: ghi tại mọi region với độ trễ cục bộ, region lỗi thì các region khác vẫn đọc/ghi bình thường. A write forwarding vẫn ghi qua primary, mất primary phải failover; B replica chỉ đọc; C DAX chỉ cache đọc, ghi vẫn về một region.

📚 Ôn lại: [06-databases](../knowledge/06-databases/README.md)

### Câu 30 — Đáp án: **C** · D5

**Parameter Store** theo đường dẫn phân cấp cho từng môi trường, **Secrets Manager** cho bí mật, **dynamic reference** lấy giá trị lúc deploy, không lưu trong template. D trùng lặp và lộ giá trị; A không tích hợp với CloudFormation và khó kiểm soát; B lộ secret trong template và console.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 31 — Đáp án: **B** · D1

**Firehose** có sẵn **dynamic partitioning** và **chuyển định dạng sang Parquet** (dùng schema trong Glue Data Catalog), buffer vài phút rồi ghi S3. C không đạt 5 phút; D tự xây và vận hành; A phức tạp, chậm, tốn kém.

📚 Ôn lại: [08-data-engineering](../knowledge/08-data-engineering/README.md)

### Câu 32 — Đáp án: **B** · D2

**GuardDuty Malware Protection for S3** tự quét object mới tải lên và **gắn tag kết quả**; có thể dùng tag trong bucket policy/xử lý hạ nguồn. C Macie tìm dữ liệu nhạy cảm, không quét malware; D Inspector quét lỗ hổng EC2/ECR/Lambda; A tự vận hành server.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 33 — Đáp án: **B, D** · D3

**price-capacity-optimized** chọn pool Spot có dung lượng dư nhiều và giá thấp → ít bị thu hồi; **đa dạng hóa** loại instance và AZ tăng số pool có thể dùng. E trả tiền cho cả thời gian không chạy (chỉ chạy ban đêm); C chính là nguyên nhân bị thu hồi nhiều; A đắt nhất.

📚 Ôn lại: [11-cost-control](../knowledge/11-cost-control/README.md)

### Câu 34 — Đáp án: **A** · D1

**Asynchronous Inference** nhận payload lớn (tới 1 GB) qua S3, xử lý lâu (tới 1 giờ), có hàng đợi và **scale về 0** khi không có request. B trả tiền khi rảnh; C serverless giới hạn payload và thời gian xử lý ngắn; D Lambda tối đa 15 phút, payload nhỏ và không có GPU.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 35 — Đáp án: **C** · D2

**SCP với `aws:RequestedRegion`** chặn tập trung ở mọi account; **NotAction** chừa các dịch vụ global (IAM, CloudFront, Route 53, Organizations…). Control Tower cũng có Region deny control tương tự. A phải quản lý từng account và admin sửa được; D phát hiện sau; B không phải cơ chế kiểm soát.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 36 — Đáp án: **D** · D4

**S3 RTC** có SLA sao chép **99,99% object trong 15 phút**, kèm **replication metrics** và sự kiện khi trễ. A không có SLA và tốn vận hành; B dành cho object có sẵn/lỗi, không đáp ứng 15 phút; C dành cho upload từ client ở xa.

📚 Ôn lại: [04-storage](../knowledge/04-storage/README.md)

### Câu 37 — Đáp án: **C** · D5

**Synthetics canary** chạy kịch bản người dùng **theo lịch**, phát hiện lỗi kể cả khi không có traffic thật; alarm theo tỷ lệ thành công và thời gian. A cần người dùng thật nên ban đêm ít dữ liệu; B, D không kiểm tra luồng nghiệp vụ, D còn không real-time.

📚 Ôn lại: [09-monitoring](../knowledge/09-monitoring/README.md)

### Câu 38 — Đáp án: **D** · D1

**CloudFront Functions** chạy ở mọi edge location, độ trễ dưới mili giây, rẻ hơn nhiều so với Lambda@Edge, phù hợp logic nhẹ trên viewer request/response; **response headers policy** thêm header bảo mật không cần code. A đắt và chậm hơn, chỉ cần khi gọi mạng/xử lý nặng; C mọi request phải về origin; B WAF không viết lại URL.

📚 Ôn lại: [05-caching](../knowledge/05-caching/README.md)

### Câu 39 — Đáp án: **B** · D2

**ALB mTLS (verify mode)** kiểm tra chứng chỉ client dựa trên **trust store**, sau đó chuyển thông tin chứng chỉ (subject, serial…) qua header tới target. A phải tự vận hành TLS; C, D không phải xác thực bằng chứng chỉ.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 40 — Đáp án: **C** · D3

**Prompt caching** lưu phần đầu prompt lặp lại (tài liệu dài, system prompt) để các request sau **giảm token tính phí và độ trễ**. D đắt hơn; A tốn công và chi phí, khó cập nhật; B tăng gấp đôi chi phí.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 41 — Đáp án: **D** · D4

**Zonal shift** tạm thời dời traffic khỏi một AZ cho ALB/NLB (có thời hạn, có thể hủy), **zonal autoshift** để AWS tự dời khi phát hiện sự cố AZ. A phá hạ tầng; C, B không giải quyết AZ bị suy giảm.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 42 — Đáp án: **A** · D5

**ADOT** là bản phân phối OpenTelemetry của AWS: instrument **một lần theo chuẩn mở**, collector gửi tới nhiều đích (X-Ray, AMP, CloudWatch, bên thứ ba). C gắn chặt X-Ray, tự viết exporter; B không có trace; D không phải telemetry ứng dụng.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 43 — Đáp án: **A** · D1

**FSx for Lustre** cho HPC: throughput hàng trăm GB/s, độ trễ dưới ms, **liên kết S3** (lazy load, export kết quả); **scratch** rẻ cho dữ liệu tạm. C Mountpoint không hỗ trợ ghi ngẫu nhiên/sửa file; D không đạt mức throughput đó; B dành cho SMB/Windows.

📚 Ôn lại: [04-storage](../knowledge/04-storage/README.md)

### Câu 44 — Đáp án: **D** · D2

**AgentCore Identity** quản lý xác thực vào agent và **credential provider OAuth** ra bên ngoài, lưu token trong **token vault**, agent nhận token theo từng người dùng khi chạy. A lộ token; B không hành động thay từng người và vi phạm least privilege; C không an toàn.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 45 — Đáp án: **C** · D3

**gp3** rẻ hơn gp2 khoảng 20% mỗi GiB, có baseline **3.000 IOPS và 125 MiB/s** không phụ thuộc dung lượng; **Elastic Volumes** đổi loại volume khi đang chạy. A st1 là HDD, không hợp tải ngẫu nhiên và cần downtime; B đắt hơn; D dữ liệu mất khi dừng instance.

📚 Ôn lại: [04-storage](../knowledge/04-storage/README.md)

### Câu 46 — Đáp án: **A** · D4

**Strangler fig**: một lớp định tuyến phía trước chuyển dần từng chức năng sang microservice mới, phần còn lại vẫn đi tới monolith → hiện đại hóa **dần dần**, rủi ro thấp. B chỉ rehost, không hiện đại hóa; D rủi ro big-bang; C không lên AWS.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 47 — Đáp án: **B** · D5

**Service Quotas** cung cấp metric mức sử dụng so với quota để đặt **CloudWatch alarm**; **quota request template** tự xin tăng quota cho account mới trong org. A không theo dõi quota; D không khả thi; C phát hiện hoạt động API bất thường, không theo dõi quota.

📚 Ôn lại: [09-monitoring](../knowledge/09-monitoring/README.md)

### Câu 48 — Đáp án: **C** · D2

**Security Lake** tự gom các nguồn log bảo mật của AWS trên toàn org, chuẩn hóa **OCSF**, lưu Parquet trên S3, có **rollup Region**, **retention** và **subscriber** cho SIEM. B tự xây; D Security Hub gom finding, không phải log thô; A CloudTrail Lake chủ yếu cho sự kiện CloudTrail.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 49 — Đáp án: **A** · D1

**Egress-only IGW** cho IPv6 đi ra nhưng chặn kết nối từ ngoài vào; **DNS64 + NAT64** trên NAT gateway để workload IPv6-only gọi đích chỉ có IPv4. C dùng IPv4 public và mở inbound; B NAT gateway không tự xử lý IPv6 ra Internet; D peering không chuyển tiếp traffic ra Internet.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 50 — Đáp án: **D** · D5

**Predictive scaling** học chu kỳ tải và **tăng capacity trước** đợt tăng; kết hợp target tracking để xử lý phần chênh lệch. A vẫn phản ứng sau; B lãng phí; C không thêm capacity.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 51 — Đáp án: **A** · D1

Credential mang **session tag tenant_id** + điều kiện **`dynamodb:LeadingKeys`** → IAM chỉ cho truy cập item có partition key của đúng tenant, kể cả khi code lỗi. B là silo, chi phí và vận hành rất lớn; D vẫn phụ thuộc code; C một key chung không phân tách tenant.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 52 — Đáp án: **B** · D2

**Human-in-the-loop** bằng **Step Functions**: rẽ nhánh theo số tiền, **`.waitForTaskToken`** chờ người duyệt, lịch sử thực thi là audit trail. D prompt không phải kiểm soát bắt buộc; C duyệt sau khi đã chi tiền; A Guardrails lọc nội dung, không phải quy trình phê duyệt.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 53 — Đáp án: **C** · D4

**Discovery Agent** thu thập tiến trình và **kết nối mạng** chi tiết trên từng server để vẽ phụ thuộc và lập **migration wave**. A agentless (VMware) chủ yếu thu inventory và hiệu năng, không có kết nối mạng theo tiến trình như agent; D CMDB thường thiếu và lỗi thời; B Trusted Advisor không phân tích server on-prem.

📚 Ôn lại: [12-migration-dr](../knowledge/12-migration-dr/README.md)

### Câu 54 — Đáp án: **B** · D5

**CodeDeploy blue/green cho ECS** hỗ trợ cấu hình **canary 10% trong 15 phút** và **rollback tự động theo CloudWatch alarm**. C không chia traffic theo tỷ lệ cố định và không rollback theo alarm; D thủ công; A không dùng traffic thật.

📚 Ôn lại: [10-deployment-instance-management](../knowledge/10-deployment-instance-management/README.md)

### Câu 55 — Đáp án: **B** · D3

Mặc định log group **giữ vĩnh viễn**: đặt **retention**, dùng **Infrequent Access** cho log ít truy vấn, đưa log cần giữ lâu sang **S3 + lifecycle Glacier** rẻ hơn nhiều. C vẫn đắt, Savings Plans không áp cho CloudWatch Logs; A vi phạm yêu cầu; D tăng chi phí.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 56 — Đáp án: **D** · D1

**AI gateway tập trung** là mẫu **multi-account GenAI**: một nơi kiểm soát model được phép, guardrail chuẩn, **invocation logging** tập trung, **application inference profile có tag** để chia chi phí theo team. C trùng lặp, khó kiểm soát đồng nhất; B credential dài hạn; A tăng vận hành, mất tính năng managed.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 57 — Đáp án: **C** · D2

**AWS Artifact**: **Agreements** để chấp nhận BAA, **Reports** để tải báo cáo SOC/PCI/ISO của AWS. B Audit Manager thu thập bằng chứng **của bạn**; A không cần thiết, Artifact là kênh chính thức; D kiểm tra cấu hình, không phải thỏa thuận/báo cáo.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 58 — Đáp án: **C** · D5

**Bedrock Evaluations** đánh giá model và **RAG/Knowledge Base** (correctness, faithfulness, harmfulness…) bằng **LLM-as-a-judge**, dùng làm **quality gate** trong CI/CD. A rủi ro với người dùng thật; D chỉ xét giá; B kiểm tra resilience, không phải chất lượng câu trả lời.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 59 — Đáp án: **A** · D4

DR đa region cho container: **cluster chờ sẵn** ở region thứ hai, **ECR replication** để kéo image tại chỗ, **GitOps** giữ cấu hình đồng bộ, dữ liệu tách khỏi cluster bằng **global tables**, chuyển traffic bằng **Route 53/ARC**. D control plane EKS do AWS quản lý và dựng lại sau sự cố dễ vượt RTO; C giảm độ bền; B build lại chậm và phụ thuộc region lỗi.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 60 — Đáp án: **A** · D2

**EKS Pod Identity**: trust policy dùng principal **`pods.eks.amazonaws.com`** nên **dùng lại cho mọi cluster**, gắn **session tag** (cluster, namespace, service account) phục vụ ABAC. B mọi pod trên node có cùng quyền; D credential dài hạn; C dành cho workload ngoài AWS.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 61 — Đáp án: **B** · D1

**Outposts** đặt hạ tầng AWS **ngay trong cơ sở của khách hàng**: cùng API/dịch vụ, độ trễ cực thấp tới thiết bị và **dữ liệu ở lại on-prem**. C Local Zone vẫn là hạ tầng của AWS ngoài nhà máy, dữ liệu rời khỏi cơ sở; D độ trễ cao hơn và dữ liệu lên region; A là dịch vụ desktop (⛔ ngoài phạm vi C03), không liên quan.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 62 — Đáp án: **A, E** · D5

**Exponential backoff + jitter** giãn và rải đều các lần thử lại, tránh retry storm; **SQS + giới hạn concurrency + DLQ** làm bộ đệm, giữ tốc độ dưới giới hạn đối tác và **không mất đơn**. C, D làm tải tăng thêm; B khiến tiến trình treo, cạn tài nguyên.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 63 — Đáp án: **A** · D3

**Standard-IA table class** giảm mạnh giá lưu trữ (đổi lại phí đọc/ghi cao hơn), vẫn cùng API và hiệu năng — hợp bảng mà **storage chiếm phần lớn chi phí**. D không truy vấn được bằng API cũ, lấy lại mất nhiều giờ; B không giảm phí lưu trữ; C tăng chi phí.

📚 Ôn lại: [06-databases](../knowledge/06-databases/README.md)

### Câu 64 — Đáp án: **A** · D2

**ML-DSA** là thuật toán chữ ký **hậu lượng tử** (FIPS 204) mà **AWS KMS** hỗ trợ cho khóa bất đối xứng; private key không rời HSM của KMS. D RSA không chống lượng tử; C private key rời HSM; B MAC dùng khóa đối xứng, thiết bị không thể xác minh mà không giữ khóa bí mật.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 65 — Đáp án: **C** · D4

**AWS Transform** dùng agent AI để **phân tích và chuyển đổi mã .NET Framework sang .NET đa nền tảng** chạy Linux, giảm phí license Windows. D chỉ rehost, vẫn trả license Windows; B dành cho database; A dành cho DR.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 66 — Đáp án: **C** · D1

**DataSync** chuyển NFS → EFS, **chỉ chép phần thay đổi**, có **lịch chạy**, **giới hạn băng thông** và **kiểm tra toàn vẹn**. B tự vận hành, không có các tính năng này; D không phù hợp đồng bộ hằng đêm; A File Gateway ghi vào S3, không phải EFS.

📚 Ôn lại: [04-storage](../knowledge/04-storage/README.md)

### Câu 67 — Đáp án: **B** · D5

**Container Insights (enhanced observability)** qua **CloudWatch Observability add-on** thu metric tới cấp container, có dashboard và alarm, không phải vận hành Prometheus. A chỉ có luồng mạng; D tự làm, không có dashboard/alarm; C CloudTrail ghi API call.

📚 Ôn lại: [09-monitoring](../knowledge/09-monitoring/README.md)

### Câu 68 — Đáp án: **C** · D1

Đưa **session ra ngoài** (ElastiCache, độ trễ dưới ms, TTL) để web tier **stateless**, scale và thay instance không mất phiên. A không giải quyết mất phiên; D vẫn gắn vào instance; B độ trễ cao.

📚 Ôn lại: [05-caching](../knowledge/05-caching/README.md)

### Câu 69 — Đáp án: **B** · D4

**Data Transfer Terminal** là địa điểm vật lý của AWS: mang thiết bị tới và upload qua đường **tốc độ rất cao**, xong trong vài giờ. A 150 TB qua 500 Mbps mất khoảng **4 tuần**; D vận chuyển mất nhiều ngày; C vẫn bị giới hạn bởi đường truyền 500 Mbps.

📚 Ôn lại: [16-c03-bo-sung](../knowledge/16-c03-bo-sung/README.md)

### Câu 70 — Đáp án: **D** · D2

**Log file integrity validation** tạo digest file có chữ ký để **chứng minh log không bị sửa/xóa**; **Object Lock compliance** ngăn cả admin xóa trong thời hạn. C admin vẫn xóa được version; B Insights phát hiện hoạt động bất thường, không bảo vệ log; A admin có thể đổi policy.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 71 — Đáp án: **A** · D3

**Graviton (arm64)** cho giá/hiệu năng tốt hơn x86 (Lambda arm64 rẻ hơn ~20% mỗi GB-giây); Python, Node.js, Java thường chạy được **gần như không sửa code**. D tăng chi phí; C đắt hơn; B tốn công lớn.

📚 Ôn lại: [03-compute-load-balancing](../knowledge/03-compute-load-balancing/README.md)

### Câu 72 — Đáp án: **A** · D5

**SageMaker Model Monitor** so sánh dữ liệu thật (qua **data capture**) với **baseline** từ dữ liệu huấn luyện để phát hiện **data drift**, phát metric/alarm CloudWatch. D không liên quan độ chính xác; B chỉ theo dõi độ trễ; C tốn kém và không phát hiện vấn đề.

📚 Ôn lại: [14-machine-learning-genai](../knowledge/14-machine-learning-genai/README.md)

### Câu 73 — Đáp án: **B** · D2

**Secrets Manager replica secret** đồng bộ giá trị sang region khác, tự cập nhật khi secret chính được xoay vòng; có thể **promote** replica khi cần. C hai giá trị khác nhau, không khớp DB; A có độ trễ, tự vận hành; D lộ thông tin.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 74 — Đáp án: **A** · D5

**EventBridge → SSM Automation runbook** tự động hóa ứng phó nhất quán: **cô lập** bằng security group, **snapshot** để điều tra, gắn tag, thông báo SNS. D chậm; B làm mất bằng chứng forensics; C chỉ quét, không ứng phó.

📚 Ôn lại: [02-security](../knowledge/02-security/README.md)

### Câu 75 — Đáp án: **B** · D1

**Geolocation routing** định tuyến theo **vị trí địa lý của người dùng** (quốc gia/châu lục) — phù hợp yêu cầu bản quyền; **default record** bắt các vị trí không khớp. A theo độ trễ, có thể đưa người dùng sang nội dung sai quốc gia; C, D không xét vị trí.

📚 Ôn lại: [05-caching](../knowledge/05-caching/README.md)
