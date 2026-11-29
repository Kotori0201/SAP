# ⭐ Tổng kết · Migration & Disaster Recovery

[⬅ Về mục lục section](README.md)

## 1. Bảng tổng hợp kiến thức

| Dịch vụ | Là gì (1 dòng) | Con số / điểm phải nhớ | Chọn khi |
|---|---|---|---|
| **7R** | 7 chiến lược migration | Retire 10–20% · Rehost tới 30% | Quyết định cách migrate |
| **S3 File Gateway** | NFS/SMB → S3 | Cache, AD cho SMB, RefreshCache | File share hybrid |
| **Volume Gateway** | iSCSI → S3 + EBS snapshot | Cached vs Stored | Block hybrid, backup |
| **Tape Gateway** | VTL → S3/Glacier | iSCSI | Thay băng từ |
| **Snowball Edge** | Thiết bị chuyển dữ liệu | Storage **210 TB** · file **25–40 MB/s** · S3 Adapter **250–400 MB/s** · > **1 tuần** qua mạng | Dữ liệu lớn, edge |
| **DMS** | Migrate DB | Full / Full+CDC / CDC · replication instance | Migrate & replicate DB |
| **SCT** | Chuyển schema | Không cần khi cùng engine | Đổi engine |
| **Application Discovery** | Thu thập hiện trạng | Agentless (VMware) / Agent (process, network) | Lập kế hoạch |
| **MGN** | Rehost | Replication agent → staging → cutover | Lift-and-shift |
| **Elastic DR** | DR server | Replicate **giây**, failover **phút**, failback | DR on-prem/cloud → AWS |
| **Migration Evaluator** | Business case | Agentless Collector | Chứng minh chi phí |
| **FIS** | Chaos engineering | Stop condition = alarm | Kiểm chứng chịu lỗi |
| **Resilience Hub** 🆕 | Đánh giá RTO/RPO | Resiliency policy | Đạt mục tiêu phục hồi? |
| **ARC** 🆕 | Kiểm soát failover | Zonal shift, routing control, readiness | Failover có kiểm soát |
| **AWS Backup** | Backup tập trung | Cross-region/account · Vault Lock WORM | Backup nhiều dịch vụ |

## 2. So sánh quan trọng

### 7R (ít thay đổi → nhiều thay đổi)

| Retire | Retain | Relocate | Rehost | Replatform | Repurchase | Refactor |
|---|---|---|---|---|---|---|
| Tắt | Giữ | Đổi chỗ (VMware) | Nhấc nguyên | Nhấc + chỉnh nhẹ | Mua SaaS | Viết lại |

### Storage Gateway

| | File | Volume | Tape |
|---|---|---|---|
| Giao thức | NFS/SMB | iSCSI | iSCSI VTL |
| Backend | S3 | S3 + EBS snapshot | S3 + Glacier |

### Cached vs Stored volume

| Cached | Stored |
|---|---|
| Dữ liệu chính trên S3, cache gần đây | Toàn bộ on-prem, backup lên S3 |

### 4 chiến lược DR

| | Backup & Restore | Pilot Light | Warm Standby | Multi-site |
|---|---|---|---|---|
| Đang chạy | Không gì | Lõi (DB) | Toàn bộ, nhỏ | Toàn bộ, đầy đủ |
| RTO | Giờ | Chục phút – giờ | Phút | Giây – phút |
| Chi phí | $ | $$ | $$$ | $$$$ |

### MGN vs DRS vs DMS vs DataSync

| MGN | Elastic DR | DMS | DataSync |
|---|---|---|---|
| Migrate server (rehost) | DR server, failback | Migrate/replicate DB | Chuyển file |

### Agentless vs Agent-based Discovery

| Agentless | Agent-based |
|---|---|
| VMware, OS agnostic | Process, kết nối mạng giữa hệ thống |

## 3. Tip nhớ nhanh

- 🧠 **"7R: Bỏ – Giữ – Dời – Nhấc – Chỉnh – Mua – Viết lại"**.
- 🧠 **"Retain = mainframe"**; **"Relocate = VMware"**; **"Rehost = MGN"**.
- 🧠 **"File = NFS/SMB, Volume = iSCSI, Tape = VTL"**.
- 🧠 **"Cached = Cloud chính, Stored = Server chính"**.
- 🧠 **"Mạng > 1 tuần → Snowball"**.
- 🧠 **"S3 Adapter nhanh gấp 10 file interface"**.
- 🧠 **"Đổi engine = SCT + DMS, cùng engine = DMS"**.
- 🧠 **"OpenSearch chỉ làm đích DMS"**.
- 🧠 **"Agent thấy process & network, Agentless thấy VM"**.
- 🧠 **"MGN = Migrate, DRS = Dự phòng (có failback)"**.
- 🧠 **"RPO = Dữ liệu mất, RTO = Thời gian chết"**.
- 🧠 **"Pilot = chỉ ngọn lửa mồi (DB), Warm = cả nhà thu nhỏ, Multi = hai nhà đầy đủ"**.
- 🧠 **"DX chính, VPN dự phòng"**.
- 🧠 **"FIS = Phá có kiểm soát, Resilience Hub = Chấm điểm, ARC = Cầu dao"**.
- 🧠 **"Vault Lock = Root cũng thua"**.
