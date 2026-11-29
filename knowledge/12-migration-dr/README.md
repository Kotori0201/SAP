# 12 · Migration & Disaster Recovery

> Nguồn: Slide Stephane Maarek SAP v38 (trang 611–656) + section *Migration* trên Udemy, có bổ sung cập nhật AWS (🆕). Ghi chú viết lại để ôn tập.

**Domain SAP-C03:** Resilience, migration & business continuity (resilience engineering: FIS, Resilience Hub, ARC, SSM runbooks)

## 📖 Định nghĩa tổng quan

- **Migration:** chuyển workload lên AWS theo một trong 7 chiến lược (7R).
- **Discovery & planning:** thu thập hiện trạng, phụ thuộc, chi phí trước khi migrate.
- **Data migration:** chuyển dữ liệu qua mạng (DataSync, DMS) hoặc offline (Snowball).
- **Hybrid storage:** on-prem dùng lưu trữ AWS qua giao thức quen thuộc (Storage Gateway).
- **Disaster Recovery:** chuẩn bị khôi phục theo **RPO/RTO** mục tiêu.
- **Resilience engineering:** chủ động kiểm chứng và cải thiện khả năng phục hồi (FIS, Resilience Hub, ARC).

## Mục lục

| # | Chủ đề | File |
|---|---|---|
| 1 | Chiến lược 7R & CART | [01-chien-luoc-7r.md](01-chien-luoc-7r.md) |
| 2 | Storage Gateway | [02-storage-gateway.md](02-storage-gateway.md) |
| 3 | Snow Family | [03-snow-family.md](03-snow-family.md) |
| 4 | DMS & SCT | [04-dms-sct.md](04-dms-sct.md) |
| 5 | Discovery, MGN, Elastic DR, Migration Evaluator | [05-discovery-mgn-drs-evaluator.md](05-discovery-mgn-drs-evaluator.md) |
| 6 | Disaster Recovery & 🆕 Resilience (FIS, Resilience Hub, ARC) | [06-disaster-recovery-va-resilience.md](06-disaster-recovery-va-resilience.md) |
| 7 | AWS Backup | [07-aws-backup.md](07-aws-backup.md) |
| ⭐ | **Tổng kết, so sánh & tip nhớ nhanh** | [TONG-KET.md](TONG-KET.md) |
| 📝 | **20 câu hỏi ôn tập** | [ON-TAP.md](ON-TAP.md) |

> DataSync, Transfer Family: [04-storage](../04-storage/README.md)

## Cheat-sheet: Tình huống → Giải pháp

| Tình huống trong đề | Giải pháp |
|---|---|
| Mainframe/Unix non-x86 chưa chuyển | **Retain** |
| VMware → VMware Cloud on AWS | **Relocate** |
| Lift-and-shift nhanh | **Rehost (MGN)** |
| DB → RDS, không đổi app | **Replatform** |
| Chuyển sang SaaS | **Repurchase** |
| Viết lại serverless | **Refactor** |
| On-prem truy cập S3 qua NFS/SMB | **S3 File Gateway** |
| Block iSCSI backup lên AWS | **Volume Gateway** |
| Thay băng từ | **Tape Gateway** |
| Chuyển mạng > 1 tuần | **Snowball Edge** |
| Xử lý dữ liệu tại edge (tàu, xe) | **Snowball Edge Compute** |
| Snowball chuyển chậm | Ghi song song, gom file, **S3 Adapter** |
| Đổi engine DB | **SCT + DMS** |
| Cùng engine DB | **DMS** (không cần SCT) |
| Giữ DB nguồn chạy tới cutover | **Full load + CDC** |
| DB rất lớn, băng thông thấp | **SCT + Snowball + DMS** |
| Biết phụ thuộc & process server | **Discovery Agent** |
| VMware không cài agent | **Agentless Collector** |
| Business case chi phí | **Migration Evaluator** |
| DR server on-prem lên AWS | **Elastic Disaster Recovery** |
| DR rẻ nhất | **Backup & Restore** |
| DB replicate, app tắt | **Pilot Light** |
| Thu nhỏ luôn chạy | **Warm Standby** |
| RTO ~0 | **Multi-site** |
| Dự phòng Direct Connect | **Site-to-Site VPN** |
| Kiểm chứng chịu lỗi | **FIS** |
| Đánh giá đạt RTO/RPO | **Resilience Hub** 🆕 |
| Rút traffic khỏi AZ lỗi | **ARC zonal shift** 🆕 |
| Backup tập trung nhiều dịch vụ | **AWS Backup** |
| Chống xóa backup kể cả root | **Backup Vault Lock** |

## Bẫy hay gặp trong đề

- ❌ "Retain = không quyết định" → Retain **cũng là quyết định**.
- ❌ "Cần SCT cho PostgreSQL → RDS PostgreSQL" → **không cần**.
- ❌ "DMS replicate OpenSearch" → OpenSearch **không làm nguồn**.
- ❌ "Stored volume chỉ cache dữ liệu gần đây" → đó là **cached volume**.
- ❌ "File Gateway ghi thẳng vào Glacier" → qua **lifecycle policy**.
- ❌ "Snowball import thẳng vào Glacier" → vào **S3** rồi lifecycle.
- ❌ "Pilot Light chạy toàn bộ hệ thống thu nhỏ" → đó là **Warm Standby**.
- ❌ "MGN dùng cho DR" → DR dùng **Elastic Disaster Recovery**.
- ❌ "Root vẫn xóa được backup khi bật Vault Lock" → **không**.
