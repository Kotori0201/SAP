# 🎯 Mock Exam SAP-C03 – Thi thử như thật

| File | Nội dung |
|---|---|
| [DE-THI.md](DE-THI.md) | **75 câu hỏi tình huống**, không kèm đáp án |
| [PHIEU-TRA-LOI.md](PHIEU-TRA-LOI.md) | Phiếu ghi đáp án, đánh dấu 🚩, ghi chú câu sai |
| [DAP-AN.md](DAP-AN.md) | Bảng đáp án, **chấm điểm theo domain**, giải thích từng câu kèm link ôn lại |
| [LUYEN-TAP.md](LUYEN-TAP.md) | 🧩 **Luyện từng câu**: đáp án & giải thích ẩn ngay dưới mỗi câu (bấm để mở), có mục lục theo domain |

## Thể lệ (mô phỏng đề thật)

- **75 câu · 180 phút**, làm **liền một lần**, không tra cứu tài liệu
- Câu dạng tình huống dài, 4 lựa chọn; một số câu **(Chọn HAI)** trong 5 lựa chọn – phải đúng cả hai mới tính điểm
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

> Phân bổ đã cân lại theo trọng số chính thức trong exam guide SAP-C03 (cập nhật 09/12/2026): thay 5 câu (40, 52, 59, 62, 72) bằng câu D5 về policy as code, SLO, gom log nhiều account, remediation an toàn, DevSecOps; xếp lại câu 23, 56, 64 sang D1 theo task 1.3/1.5. Đề có các chủ đề mới của C03: **VPC Lattice, ECS Service Connect, Bedrock (Knowledge Bases, Guardrails, AgentCore), FIS, Resilience Hub, RCP, Lake Formation, multi-account pipeline, CloudFormation Hooks, Application Signals, Inspector + Signer**. Dịch vụ ⛔ ngoài phạm vi chỉ xuất hiện làm phương án nhiễu hoặc thành phần phụ, không câu nào kiểm tra trực tiếp chúng.

## Cách làm hiệu quả

1. Đặt hẹn giờ **180 phút**, mở [DE-THI.md](DE-THI.md), ghi đáp án vào [PHIEU-TRA-LOI.md](PHIEU-TRA-LOI.md)
2. Làm xong mới mở [DAP-AN.md](DAP-AN.md), chấm và điền **bảng điểm theo domain**
3. Với mỗi câu sai: đọc giải thích → mở link **📚 Ôn lại** → chép vào `notes/mistakes.md`
4. Ghi kết quả vào bảng điểm trong [`02-lich-thi-thu.md`](../02-lich-thi-thu.md)
5. Domain nào < 70% → ôn lại `TONG-KET.md` + `ON-TAP.md` của các section liên quan trước đề tiếp theo

> ⚠️ Đây là đề tự biên soạn để luyện tập, không phải câu hỏi thật của AWS. Một số chủ đề 🆕 (Bedrock AgentCore, RCP, VPC Lattice…) dựa trên kiến thức tới giữa 2026 – hãy đối chiếu tài liệu AWS mới nhất.
