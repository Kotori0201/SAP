# Disaster Recovery & 🆕 Resilience Engineering (FIS, Resilience Hub, ARC)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Disaster** | Bất kỳ sự kiện nào gây **ảnh hưởng tiêu cực** tới tính liên tục kinh doanh hoặc tài chính. |
| **Disaster Recovery (DR)** | Chuẩn bị và **khôi phục** sau thảm họa. |
| **RPO (Recovery Point Objective)** | **Lượng dữ liệu tối đa chấp nhận mất**, đo bằng thời gian từ lần backup/replicate cuối tới lúc sự cố. |
| **RTO (Recovery Time Objective)** | **Thời gian tối đa chấp nhận hệ thống ngừng** từ lúc sự cố tới lúc khôi phục. |
| **Chaos engineering** | Chủ động **gây sự cố có kiểm soát** để quan sát và cải thiện khả năng chịu lỗi. |
| **AWS Fault Injection Service (FIS)** | Dịch vụ managed chạy **thí nghiệm tiêm lỗi** (fault injection) lên workload AWS. |
| **AWS Resilience Hub** 🆕 | Dịch vụ **đánh giá khả năng phục hồi** của ứng dụng so với **RPO/RTO mục tiêu** và đưa khuyến nghị. |
| **Amazon Application Recovery Controller (ARC)** 🆕 | Dịch vụ **kiểm soát failover** (routing controls, zonal shift, readiness check) cho ứng dụng đa AZ/đa region. |

## Nội dung chính

### Các loại DR

> 📖 **Định nghĩa:** **Hybrid recovery** là DR từ on-prem sang cloud.

- On-prem → on-prem: DR truyền thống, **rất đắt**
- On-prem → AWS: **hybrid recovery**
- AWS Region A → AWS Region B

### RPO & RTO

> 📖 **Định nghĩa:** Xem bảng trên.

```
  ← Data loss (RPO) ─── [ Disaster ] ─── Downtime (RTO) →
```

### Bốn chiến lược DR

> 📖 **Định nghĩa:** Bốn chiến lược xếp theo **RTO giảm dần** (nhanh hơn) và **chi phí tăng dần**.

| Chiến lược | Mô tả | RPO/RTO | Chi phí |
|---|---|---|---|
| **Backup & Restore** | Backup định kỳ lên S3/Glacier (Storage Gateway, Snowball, EBS/RDS/Redshift snapshot, AMI); khi sự cố mới dựng lại | **Cao** (giờ) | **Thấp nhất** |
| **Pilot Light** | **Phần lõi tối thiểu luôn chạy** (vd **RDS đang replicate**), EC2 chưa chạy; khi sự cố bật phần còn lại | Phút – giờ | Thấp |
| **Warm Standby** | **Toàn bộ hệ thống chạy ở quy mô tối thiểu** (ELB + ASG min + RDS replica); khi sự cố **scale lên production** | Phút | Trung bình |
| **Multi Site / Hot Site** | **Toàn bộ quy mô production chạy song song** (active-active) | **Phút/giây** | **Cao nhất** |
| **All AWS Multi-Region** | Active-active 2 region, Route 53 failover, **Aurora Global Database** | Giây | Cao |

### DR Tips

> 📖 **Định nghĩa:** **Automation** trong DR là tái tạo môi trường bằng code để giảm RTO.

- **Backup**: EBS snapshot, RDS automated backup/snapshot; đẩy lên **S3/S3 IA/Glacier**, lifecycle, **CRR**; từ on-prem: **Snowball, Storage Gateway**
- **High Availability**: **Route 53** chuyển DNS giữa region; **RDS Multi-AZ, ElastiCache Multi-AZ, EFS, S3**; **Site-to-Site VPN dự phòng cho Direct Connect**
- **Replication**: RDS cross-region, **Aurora Global Database**, replicate DB on-prem → RDS, Storage Gateway
- **Automation**: **CloudFormation / Elastic Beanstalk** dựng lại môi trường; **CloudWatch** recover/reboot EC2; **Lambda** tự động hóa tùy biến
- **Chaos**: Netflix "simian army" terminate EC2 ngẫu nhiên

### AWS Fault Injection Service (FIS)

> 📖 **Định nghĩa:** Xem bảng trên. **Experiment template** định nghĩa hành động gây lỗi, mục tiêu và **điều kiện dừng**.

- Dựa trên **Chaos Engineering**: tạo sự kiện gây gián đoạn (tăng CPU/RAM đột ngột…), quan sát hệ thống phản ứng, cải thiện
- Tìm **bug ẩn và nút thắt hiệu năng**
- Hỗ trợ: **EC2, ECS, EKS, RDS**… (🆕 thêm network disruption, AZ power interruption, Lambda…)
- **Template dựng sẵn**
- **Stop condition**: dừng khi xong hoặc **CloudWatch alarm kích hoạt**
- Theo dõi bằng **CloudWatch, EventBridge**

### 🆕 Resilience Hub & Application Recovery Controller (chủ đề mới SAP-C03)

> 📖 **Định nghĩa:** **Zonal shift** là chuyển traffic **ra khỏi một AZ** bị suy giảm; **routing control** là "công tắc" bật/tắt traffic tới cell/region; **readiness check** kiểm tra môi trường dự phòng có sẵn sàng (capacity, cấu hình) không.

- **Resilience Hub**:
  - Định nghĩa ứng dụng (từ CloudFormation, Terraform, tag, resource group) + **resiliency policy** (RTO/RPO mục tiêu cho AZ, region, infrastructure, application)
  - **Đánh giá** và chỉ ra chỗ **không đạt** mục tiêu, đề xuất alarm, SOP, **thí nghiệm FIS**
  - Tích hợp **CI/CD** để kiểm tra trước khi deploy
- **Application Recovery Controller (ARC)**:
  - **Zonal shift / zonal autoshift** cho ALB, NLB, EC2 ASG… khi một AZ suy giảm
  - **Routing controls** (data plane có độ sẵn sàng cao) để **failover region có kiểm soát**, không phụ thuộc control plane
  - **Readiness checks** đảm bảo region dự phòng đủ capacity/quota
  - 🆕 **Region switch** điều phối failover đa region (2025) — kiểm tra lại
- **Systems Manager runbooks (Automation)**: tự động hóa quy trình khôi phục (SOP)

## 🎯 Mẹo thi

- "RPO 24h, RTO vài giờ, rẻ nhất" → **Backup & Restore**
- "DB luôn replicate, app server chỉ bật khi sự cố" → **Pilot Light**
- "Hệ thống thu nhỏ luôn chạy, scale khi sự cố, RTO phút" → **Warm Standby**
- "RTO gần 0, chạy song song 2 nơi" → **Multi-site / active-active**
- "Direct Connect là đường chính, cần dự phòng rẻ" → **Site-to-Site VPN backup**
- "Kiểm chứng ứng dụng chịu được mất AZ" → **FIS** (stop condition bằng alarm)
- "Đánh giá ứng dụng có đạt RTO/RPO mục tiêu không" → **Resilience Hub** 🆕
- "Chuyển traffic khỏi AZ bị suy giảm nhanh" → **ARC zonal shift** 🆕
- "Failover region có kiểm soát, không phụ thuộc control plane" → **ARC routing controls** 🆕
