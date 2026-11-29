# AWS Backup

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Backup** | Dịch vụ fully managed **quản lý và tự động hóa backup tập trung** cho nhiều dịch vụ AWS. |
| **Backup Plan** | Chính sách backup: **tần suất, cửa sổ backup, chuyển sang cold storage, thời gian giữ**. |
| **Backup Vault** | Kho chứa các recovery point (bản backup), mã hóa bằng KMS. |
| **Backup Vault Lock** | Ép trạng thái **WORM** cho mọi backup trong vault: **không xóa, không rút ngắn retention**, kể cả root. |
| **Recovery point** | Một bản backup tại một thời điểm. |
| **Logically air-gapped vault** 🆕 | Vault cô lập logic, lưu bản sao được khóa, có thể chia sẻ qua RAM để khôi phục từ account khác. |

## Nội dung chính

### Tổng quan

> 📖 **Định nghĩa:** Xem bảng trên.

- Fully managed, **quản lý tập trung** backup trên nhiều dịch vụ
- **Không cần script** và quy trình thủ công
- Dịch vụ hỗ trợ: **EC2/EBS, S3, RDS (mọi engine), Aurora, DynamoDB, DocumentDB, Neptune, EFS, FSx (Lustre & Windows), Storage Gateway (Volume Gateway)** (và thêm nhiều dịch vụ khác theo thời gian)
- **Cross-region** và **cross-account** backup

### Backup Plans

> 📖 **Định nghĩa:** Xem *Backup Plan* ở bảng trên.

- **PITR** cho dịch vụ hỗ trợ
- **On-demand** và **scheduled**
- **Tag-based backup policies** (gán tài nguyên theo tag)
- Thiết lập:
  - **Tần suất**: mỗi 12 giờ, hằng ngày, tuần, tháng, **cron**
  - **Backup window**
  - **Chuyển sang cold storage**: never, ngày, tuần, tháng, năm
  - **Retention**: always, ngày, tuần, tháng, năm
- Toàn org: **Organizations backup policies** (xem section 01)

### Backup Vault Lock

> 📖 **Định nghĩa:** Xem bảng trên.

- Ép **WORM** cho mọi backup trong vault
- Thêm lớp bảo vệ chống:
  - **Xóa nhầm hoặc cố ý** (vd ransomware, admin bị chiếm quyền)
  - **Cập nhật rút ngắn/sửa retention**
- Khi bật, **kể cả root user cũng không xóa được** backup (compliance mode)

## 🎯 Mẹo thi

- "Backup tập trung EBS, RDS, DynamoDB, EFS theo một chính sách" → **AWS Backup**
- "Backup tự động theo tag `Backup=daily`" → **tag-based backup plan**
- "Bản sao backup ở region khác / account khác" → **cross-region / cross-account copy**
- "Chống ransomware xóa backup, kể cả root" → **Backup Vault Lock**
- "Áp backup plan cho mọi account trong org" → **Organizations backup policy**
- "Chỉ cần snapshot EBS theo tag" → DLM cũng được, nhưng nhiều dịch vụ → **AWS Backup**
