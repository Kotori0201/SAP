# Chiến lược làm bài SAP-C03

[⬅ Về mục lục section](README.md)

> Tổng hợp từ phần *Exam Preparation* trong slide (trang 769–826, phân tích câu hỏi mẫu) và kinh nghiệm luyện đề. Ghi chú viết lại, không chép câu hỏi mẫu.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Constraint keyword** | Từ khóa ràng buộc trong đề quyết định đáp án: *least operational overhead, most cost-effective, lowest latency, highest availability, minimal downtime, most secure*. |
| **Distractor** | Đáp án **nghe hợp lý** nhưng vi phạm một ràng buộc nhỏ trong đề. |
| **Elimination** | Kỹ thuật **loại trừ** đáp án sai trước khi chọn. |
| **Multiple response** | Câu hỏi chọn **2 hoặc 3 đáp án** (đề ghi rõ "Choose TWO/THREE"). |

## Nội dung chính

### Định dạng đề

> 📖 **Định nghĩa:** **Scaled score** là điểm quy đổi 100–1000; SAP cần **750** để đỗ.

- **75 câu, 180 phút** (~**2,4 phút/câu**), thi tại Pearson VUE hoặc online
- Câu **dài**, nhiều đoạn mô tả hiện trạng + yêu cầu; đáp án cũng dài, khác nhau **một vài chi tiết**
- Một số câu **không tính điểm** (unscored) để thử nghiệm
- Đạt **750/1000** (scaled)
- Đề **khó, kiểm tra kinh nghiệm** thực tế

### Quy trình 5 bước cho mỗi câu

> 📖 **Định nghĩa:** Quy trình đọc – lọc – loại – chọn – đánh dấu.

1. **Đọc câu hỏi cuối trước** (dòng "Which solution…") để biết đang tìm gì
2. **Gạch chân ràng buộc**: chi phí, vận hành, độ trễ, RPO/RTO, bảo mật, "không đổi code", "đa account"
3. **Loại đáp án vi phạm ràng buộc** (thường loại được 2 ngay)
4. So 2 đáp án còn lại **từng chi tiết**: dịch vụ có làm được việc đó **thật không**? (giới hạn, region, tính năng)
5. Không chắc → **chọn tạm + Flag**, đi tiếp; quay lại sau

### Đọc từ khóa ràng buộc

> 📖 **Định nghĩa:** Xem *Constraint keyword* ở bảng trên.

| Từ khóa | Thường nghiêng về |
|---|---|
| **Least operational overhead** | Dịch vụ **managed/serverless**, tính năng native (Identity Center, Control Tower, Firewall Manager, Secrets Manager rotation) |
| **Most cost-effective** | Spot, Savings Plans, S3 lifecycle/Intelligent-Tiering, serverless trả theo dùng, **tránh** NAT/data transfer thừa |
| **Lowest latency / highest performance** | Cache (CloudFront, DAX, ElastiCache), placement group, Global Accelerator, read replica gần user |
| **Highest availability** | Multi-AZ, multi-region, Route 53 failover, Aurora Global, DynamoDB Global Tables |
| **Minimal downtime migration** | Replication liên tục (DMS CDC, MGN, Aurora read replica rồi promote) |
| **Most secure** | Least privilege, KMS CMK, PrivateLink/VPC endpoint, SCP, không credential dài hạn |
| **Without changing code** | Replatform/rehost, DAX (thay vì ElastiCache), RDS Proxy, Amazon MQ |
| **Each team keeps full control of their account** | Ràng buộc ở **mức org** (SCP, Budgets Actions) thay vì IAM trong account |

### Bẫy đáp án thường gặp

> 📖 **Định nghĩa:** Xem *Distractor* ở bảng trên.

- Đáp án **đúng kỹ thuật nhưng nhiều vận hành** (tự viết Lambda/script) khi đề yêu cầu "least overhead"
- Dịch vụ **không hỗ trợ** việc được mô tả (vd gateway endpoint dùng từ on-prem, SCP áp management account, Firehose cho replay)
- **Sai một con số** (Lambda 15 phút, API Gateway 29 giây, SQS 1 MB, DynamoDB 400 KB)
- **Sai phạm vi** (giải pháp một account khi đề nói nhiều account; một region khi cần DR region)
- Cấu hình **thừa** (thêm thứ không cần, tăng chi phí)

### Quản lý thời gian

> 📖 **Định nghĩa:** **Time checkpoint** là mốc thời gian kiểm tra tiến độ.

| Mốc | Nên đạt |
|---|---|
| 60 phút | ~ câu 25 |
| 120 phút | ~ câu 50 |
| 165 phút | Xong 75 câu |
| 15 phút cuối | Xem lại câu đã Flag |

- Không bỏ trống câu nào (không trừ điểm sai)
- Câu quá dài/khó → chọn tạm, Flag, đi tiếp
- Nếu tiếng Anh không phải tiếng mẹ đẻ: đăng ký **ESL +30 phút** trước khi đặt lịch (kiểm tra chính sách hiện hành)

### Danh sách con số "phải thuộc"

> 📖 **Định nghĩa:** Các giới hạn hay xuất hiện để loại đáp án.

| Dịch vụ | Con số |
|---|---|
| Lambda | 15 phút · 10 GB RAM · 1.000 concurrency · 6 MB sync |
| API Gateway | 29 giây · 10 MB · 10.000 rps |
| SQS | 1 MB · 14 ngày · FIFO 300/3.000 msg/s |
| DynamoDB | Item 400 KB · Streams 24h · PITR 35 ngày |
| Kinesis | Shard 1 MB/s in, 2 MB/s out · retention 365 ngày |
| S3 | 3.500 PUT / 5.500 GET mỗi prefix · MPU bắt buộc > 5 GB · RTC 15 phút |
| Aurora | 15 replica · failover < 30s · Global DB lag < 1s, RTO < 1 phút |
| EBS | gp2 16k · io1 64k · io2 BE 256k IOPS |
| Spread placement | 7 instance/AZ |
| STS | 15 phút – 12 giờ |
| Direct Connect | > 1 tháng thiết lập · LAG 4 kết nối |
| Snowball | Mạng > 1 tuần → dùng Snowball |
| Savings Plans | EC2 Instance 72% · Compute 66% |

## 🎯 Mẹo thi

- Đọc **câu hỏi cuối** trước, **gạch chân ràng buộc**
- **Loại 2 đáp án** nhanh, so kỹ 2 đáp án còn lại
- "Least overhead" → **managed/native**; "cost" → **đúng kích cỡ, trả theo dùng**
- Không chắc → **chọn + Flag + đi tiếp**; giữ nhịp **~2,4 phút/câu**
