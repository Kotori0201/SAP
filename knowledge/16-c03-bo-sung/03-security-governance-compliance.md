# 🆕 Security Lake, compliance evidence, data residency & threat modeling (task 2.3, 2.4)

[⬅ Về mục lục section](README.md)

> KMS post-quantum (ML-DSA, ML-KEM) đã có ở [02-security/02-kms.md](../02-security/02-kms.md). File này bổ sung phần còn thiếu của task 2.3–2.4.

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon Security Lake** | Data lake bảo mật managed: **tự gom log bảo mật** từ nhiều account/region về S3, chuẩn hóa theo **OCSF**. |
| **OCSF** | *Open Cybersecurity Schema Framework* – schema mở chuẩn hóa dữ liệu sự kiện bảo mật. |
| **Rollup Region** | Region gom dữ liệu Security Lake từ các region khác (contributing Regions). |
| **Subscriber** | Bên được dùng dữ liệu Security Lake: **data access** (đọc S3/nhận thông báo) hoặc **query access** (Athena qua Lake Formation). |
| **AWS Artifact** | Cổng tải **báo cáo compliance của AWS** (SOC, PCI, ISO…) và chấp nhận **thỏa thuận** (vd BAA cho HIPAA). |
| **Data residency** | Yêu cầu dữ liệu chỉ được **lưu và xử lý tại quốc gia/region cho phép**. |
| **Data sovereignty** | Dữ liệu chịu **luật của quốc gia** nơi nó được lưu. |
| **Threat modeling** | Quy trình tìm **mối đe dọa** với kiến trúc (vd theo **STRIDE**) và chọn biện pháp giảm thiểu, làm từ khi thiết kế. |
| **Security Hub CSPM** | Phần **kiểm tra cấu hình** của Security Hub theo các tiêu chuẩn (FSBP, CIS, PCI DSS…). |

## Nội dung chính

### Amazon Security Lake

> 📖 **Định nghĩa:** Xem bảng trên. Thay cho việc tự xây pipeline gom log bảo mật.

- **Nguồn AWS sẵn có**: CloudTrail (management + data events), VPC Flow Logs, Route 53 Resolver query logs, **Security Hub findings**, EKS audit logs, WAF logs, Lambda data events.
- **Nguồn tùy chỉnh / bên thứ ba** ghi theo OCSF.
- Lưu ở **S3 trong account của bạn**, định dạng **Parquet**, quản lý quyền bằng **Lake Formation**.
- Bật qua **delegated administrator** trong Organizations → áp cho mọi account.
- **Rollup Region** gom dữ liệu nhiều region về một nơi (hỗ trợ **data residency** nếu chọn đúng region).
- Cấu hình **lifecycle/retention** theo storage class để giảm chi phí.
- SIEM (Splunk, OpenSearch…) đọc qua **subscriber**.

| | **Security Lake** | **Security Hub** | **CloudTrail Lake** |
|---|---|---|---|
| Vai trò | **Lưu trữ & chuẩn hóa** log bảo mật dài hạn | **Tổng hợp finding**, chấm điểm cấu hình | Truy vấn SQL **sự kiện CloudTrail** |
| Định dạng | OCSF, Parquet trên S3 | ASFF / OCSF | Event data store |
| Khi chọn | Gom log nhiều nguồn cho SIEM/điều tra | Xem tư thế bảo mật tổng thể | Audit API call |

### Log gọi model AI cho audit

> 📖 **Định nghĩa:** **Model invocation logging** là ghi lại prompt/response và metadata khi gọi Bedrock.

- Bật **Bedrock model invocation logging** → CloudWatch Logs và/hoặc S3.
- **CloudTrail** ghi API call Bedrock (ai gọi, model nào).
- Gom về account log trung tâm như các log khác (task 2.3.2 và 2.4.3 nhắc rõ "kể cả dịch vụ AI").
- Nếu log chứa dữ liệu nhạy cảm → mã hóa KMS, hạn chế quyền đọc, xem xét **Guardrails** che PII trước.

### AWS Artifact

> 📖 **Định nghĩa:** Xem bảng trên.

- **Artifact Reports**: báo cáo kiểm toán của **AWS** (bằng chứng phần trách nhiệm của AWS) để đưa cho auditor.
- **Artifact Agreements**: chấp nhận **BAA** (HIPAA), thỏa thuận theo account hoặc **cả Organization**.
- Bằng chứng phần trách nhiệm **của bạn** → **AWS Audit Manager** (thu thập evidence tự động từ Config, CloudTrail, Security Hub).

| Cần gì | Dịch vụ |
|---|---|
| Báo cáo SOC 2 / PCI của AWS | **AWS Artifact** |
| Ký BAA cho workload y tế | **AWS Artifact** (Agreements) |
| Thu thập bằng chứng kiểm soát của chính mình | **Audit Manager** |
| Kiểm tra cấu hình theo chuẩn liên tục | **Config conformance pack / Security Hub CSPM** |

### Data residency & sovereignty

> 📖 **Định nghĩa:** Xem bảng trên.

- **Chặn region**: SCP `Deny` khi `aws:RequestedRegion` không thuộc danh sách (chừa dịch vụ global như IAM, Route 53, CloudFront…).
- **Control Tower Region deny control** + các control data residency có sẵn.
- **Chặn sao chép ra ngoài**: SCP cấm `s3:PutReplicationConfiguration`, cross-Region copy snapshot/AMI, cấm tạo KMS multi-Region key.
- **Bedrock**: dùng **cross-Region inference profile theo vùng địa lý** (vd EU) thay vì global nếu dữ liệu phải ở trong vùng.
- **Security Lake / log**: chọn rollup Region trong vùng cho phép.
- Dữ liệu phải ở trong data center của khách hàng → **Outposts**; cần gần người dùng trong nước → **Local Zones** (nếu có).

### Threat modeling

> 📖 **Định nghĩa:** Xem bảng trên.

- **STRIDE**: **S**poofing (giả danh) · **T**ampering (sửa dữ liệu) · **R**epudiation (chối bỏ) · **I**nformation disclosure (lộ thông tin) · **D**enial of service · **E**levation of privilege.
- Bốn câu hỏi: *Ta đang xây gì? Điều gì có thể sai? Ta làm gì với nó? Đã làm đủ chưa?*
- Công cụ: **Threat Composer** (mã nguồn mở của AWS) để ghi threat statement và mitigation.
- Ánh xạ mitigation: Spoofing → MFA, IAM Roles Anywhere; Tampering → KMS, Object Lock, ký artifact; Repudiation → CloudTrail + log file validation; Disclosure → mã hóa, Macie; DoS → Shield, WAF, throttling; Elevation → least privilege, permission boundary, SCP.

## 🎯 Mẹo thi

- "Gom log bảo mật từ 200 account về một chỗ, chuẩn hóa để SIEM đọc, ít vận hành" → **Security Lake**.
- "Auditor cần báo cáo SOC 2 của AWS" → **AWS Artifact**.
- "Dữ liệu chỉ được ở trong EU, kể cả khi dùng GenAI" → **SCP chặn region + inference profile theo vùng EU**.
- "Đánh giá rủi ro bảo mật từ giai đoạn thiết kế" → **threat modeling (STRIDE)**.
