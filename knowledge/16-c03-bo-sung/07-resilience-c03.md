# 🆕 Chống ransomware, DR cho container & AWS Transform (D4)

[⬅ Về mục lục section](README.md)

> Bổ sung cho [12-migration-dr](../12-migration-dr/README.md). FIS, Resilience Hub, ARC đã có ở [12-migration-dr/06](../12-migration-dr/06-disaster-recovery-va-resilience.md).

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **EBS snapshot lock** | Khóa từng snapshot EBS để **không xóa được** trong thời hạn đặt, ở chế độ **governance** hoặc **compliance**. |
| **Cooling-off period** | Khoảng thời gian (tối đa 72 giờ) sau khi khóa compliance, còn **mở khóa/sửa** được; hết hạn thì không đổi được nữa. |
| **AWS Backup Vault Lock** | Khóa **backup vault** (WORM): không xóa recovery point, không rút ngắn retention. |
| **Logically air-gapped vault** | Vault AWS Backup **cô lập logic**, khóa compliance, có thể chia sẻ qua RAM để **khôi phục từ account khác**. |
| **Multi-cluster** | Chạy **nhiều cluster** EKS/ECS (nhiều AZ/region) cho cùng ứng dụng để chịu lỗi cả cluster hoặc region. |
| **AWS Transform** | Dịch vụ **agentic AI** hỗ trợ **migration và hiện đại hóa** (VMware, mainframe, .NET, Java…). |
| **AWS Transform MGN** | Tên mới (theo exam guide C03) của **AWS Application Migration Service** – rehost server bằng replication liên tục. |

## Nội dung chính

### Ba lớp khóa chống xóa (ransomware, xóa nhầm)

> 📖 **Định nghĩa:** **WORM** (*write once, read many*) = ghi một lần, không sửa/xóa được trong thời hạn.

| | **S3 Object Lock** | **EBS snapshot lock** | **Backup Vault Lock** |
|---|---|---|---|
| Đối tượng | Object S3 (version) | Từng snapshot EBS | Cả backup vault (mọi recovery point) |
| Governance | Người có quyền đặc biệt vẫn bỏ khóa được | Người có quyền vẫn mở khóa được | Có thể gỡ lock bằng quyền IAM |
| Compliance | **Không ai** xóa được, kể cả root | Sau cooling-off **không ai** xóa được; muốn xóa sớm chỉ còn cách **đóng account** | Sau grace time (≥ 3 ngày) **bất biến** |
| Ghi chú | Cần **versioning**; có **legal hold** | Snapshot khóa vẫn copy/share/archive được | Áp cho mọi loại tài nguyên AWS Backup hỗ trợ |

- Quy trình chuẩn: thử ở **governance** trước → chuyển **compliance** khi chắc chắn.
- Kết hợp **AWS Backup cross-account copy** sang account backup cô lập + **Vault Lock compliance** + SCP chặn xóa → chống kẻ tấn công có quyền admin account nguồn.
- **Logically air-gapped vault**: recovery point khóa sẵn, chia sẻ qua **RAM** sang account khôi phục khi account gốc bị chiếm.

### DR cho container nhiều cluster

> 📖 **Định nghĩa:** Thiết kế để một cluster hoặc cả region lỗi thì ứng dụng container vẫn chạy.

- **Trong region**: một cluster **trải nhiều AZ**; node group/capacity provider ở cả 3 AZ; **topology spread constraints** (EKS) / spread placement (ECS).
- **Nhiều cluster**: blue/green **cả cluster** khi nâng cấp phiên bản Kubernetes (giảm rủi ro so với in-place).
- **Nhiều region**: cluster ở region thứ hai (active-active hoặc warm standby) + **GitOps** (Argo CD/Flux) hoặc pipeline triển khai cả hai nơi để cấu hình giống nhau.
- **Image**: **ECR replication** cross-Region/cross-account để region DR kéo image tại chỗ.
- **Dữ liệu**: tách khỏi cluster – Aurora Global Database, DynamoDB global tables, S3 CRR; volume EBS dùng **AWS Backup** cho EKS (hoặc Velero).
- **Chuyển traffic**: **Route 53 health check / ARC** hoặc **Global Accelerator** giữa ALB/NLB của hai region.

### AWS Transform & AWS Transform MGN

> 📖 **Định nghĩa:** Xem bảng trên.

- **Transform MGN** (Application Migration Service cũ): agent replication liên tục → test → cutover; **rehost** server vật lý/VMware/cloud khác lên EC2.
- **AWS Transform**: agent AI phân tích và tự động hóa phần lớn việc **hiện đại hóa**:
  - **VMware** → EC2 (khám phá, lập wave, chuyển mạng);
  - **Mainframe** (COBOL) → Java;
  - **.NET Framework** → .NET đa nền tảng chạy Linux;
  - nâng cấp **Java** và mã nguồn tùy chỉnh.
- Đề thường hỏi theo mục tiêu: "**giảm công sức hiện đại hóa codebase lớn**" → AWS Transform; "**chuyển server nguyên trạng, ít downtime**" → MGN.

## 🎯 Mẹo thi

- "Backup không ai xóa được, kể cả admin account nguồn" → **AWS Backup copy sang account riêng + Vault Lock (compliance)**.
- "Snapshot EBS phải giữ 7 năm, chống xóa cố ý" → **EBS snapshot lock compliance** (hoặc AWS Backup + Vault Lock).
- "Nâng cấp phiên bản EKS không rủi ro, rollback nhanh" → **blue/green cluster** + chuyển traffic.
- "Chuyển ứng dụng .NET Framework sang Linux nhanh, ít công" → **AWS Transform**.
