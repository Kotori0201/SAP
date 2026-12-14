# 🎯 Mock Exam #2 SAP-C03 – Thi thử như thật (đề tiếng Anh)

| File | Nội dung |
|---|---|
| [DE-THI.md](DE-THI.md) | **75 câu hỏi tình huống bằng tiếng Anh**, không kèm đáp án |
| [PHIEU-TRA-LOI.md](PHIEU-TRA-LOI.md) | Phiếu ghi đáp án, đánh dấu 🚩, tổng kết theo domain |
| [DAP-AN.md](DAP-AN.md) | Bảng đáp án, **chấm điểm theo domain**, giải thích **tiếng Việt** từng câu kèm link ôn lại |
| [LUYEN-TAP.md](LUYEN-TAP.md) | 🧩 **Luyện từng câu**: đáp án & giải thích ẩn ngay dưới mỗi câu (bấm để mở), có mục lục theo domain |

## Khác gì so với Mock Exam #1

- Đề viết **bằng tiếng Anh**, văn phong giống đề thật (LEAST operational overhead, MOST cost-effective…) để luyện đọc nhanh.
- **75 câu mới hoàn toàn**, không trùng tình huống với [Mock Exam #1](../mock-exam/README.md).
- Dùng nhiều chủ đề mới của C03 từ [section 16](../knowledge/16-c03-bo-sung/README.md): multi-tenant, IAM Roles Anywhere, EKS Pod Identity, Verified Access, Security Lake, AWS Artifact, Cloud WAN, IPv6/NAT64, Database Savings Plans, Aurora I/O-Optimized, Cost Categories, prompt caching, batch inference, EBS snapshot lock, ARC, zonal shift, AWS Transform, Data Transfer Terminal, CDK Aspects, ADOT, RUM, Container Insights, Bedrock Evaluations, AgentCore Identity, KMS ML-DSA.

## Thể lệ (mô phỏng đề thật)

- **75 câu · 180 phút**, làm **liền một lần**, không tra cứu tài liệu
- Câu tình huống, 4 lựa chọn; **2 câu (Choose TWO.)** có 5 lựa chọn – phải đúng cả hai mới tính điểm
- Không trừ điểm câu sai → **không bỏ trống**
- Mốc thời gian: **câu 25 ở phút 60 · câu 50 ở phút 120 · xong ở phút 165 · 15 phút xem lại**
- Mục tiêu: **≥ 75%** (≥ 57 câu đúng)

## Phân bổ theo domain SAP-C03

| Domain | Trọng số chính thức | Số câu trong đề |
|---|---|---|
| D1 – Architecture design and implementation built for the cloud | 25% | 19 |
| D2 – Security, compliance & governance | 25% | 19 |
| D3 – Cost-optimized architecture | 15% | 11 |
| D4 – Resilience, migration & business continuity | 15% | 11 |
| D5 – Operational excellence & automation | 20% | 15 |

Đáp án đúng được phân bố đều giữa A/B/C/D.

## Khi nào làm

Theo [lịch thi thử](../02-lich-thi-thu.md): dùng cho **Đề full #2 – CN 24/01/2027**, sau khi đã chữa xong Mock Exam #1 (17/01).

## Cách làm hiệu quả

1. Đặt hẹn giờ **180 phút**, mở [DE-THI.md](DE-THI.md), ghi đáp án vào [PHIEU-TRA-LOI.md](PHIEU-TRA-LOI.md)
2. Làm xong mới mở [DAP-AN.md](DAP-AN.md), chấm và điền **bảng điểm theo domain**
3. Với mỗi câu sai: đọc giải thích → mở link **📚 Ôn lại** → chép vào `notes/mistakes.md`
4. Ghi kết quả vào bảng điểm trong [`02-lich-thi-thu.md`](../02-lich-thi-thu.md)
5. Mẹo đọc đề tiếng Anh: gạch chân **yêu cầu ràng buộc** (LEAST operational overhead, MOST cost-effective, without code changes, RTO/RPO) trước khi đọc đáp án

> ⚠️ Đây là đề tự biên soạn để luyện tập, không phải câu hỏi thật của AWS. Một số tính năng mới (AgentCore Identity, Bedrock service tiers, Data Transfer Terminal, KMS ML-DSA…) có thể thay đổi – hãy đối chiếu tài liệu AWS mới nhất.
