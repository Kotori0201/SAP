# Chiến lược Migration: 7R

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Cloud migration** | Quá trình chuyển ứng dụng, dữ liệu, hạ tầng từ on-prem (hoặc cloud khác) lên AWS. |
| **7R** | Bảy chiến lược migration của AWS: **Retire, Retain, Relocate, Rehost, Replatform, Repurchase, Refactor**. |
| **Lift and shift** | Tên gọi khác của **Rehost**: chuyển nguyên trạng, không tối ưu. |
| **Lift and reshape** | Tên gọi khác của **Replatform**: chuyển với vài tối ưu cloud nhỏ. |
| **Drop and shop** | Tên gọi khác của **Repurchase**: bỏ phần mềm cũ, mua sản phẩm (thường SaaS) mới. |
| **AWS CART** | *Cloud Adoption Readiness Tool* – bảng câu hỏi theo 6 góc nhìn để đánh giá **mức sẵn sàng migration**. |

## Nội dung chính

### Bảy chiến lược

> 📖 **Định nghĩa:** Xem bảng trên. Thứ tự dưới đây đi từ **ít thay đổi nhất** tới **thay đổi nhiều nhất**.

| R | Ý nghĩa | Ví dụ / lợi ích |
|---|---|---|
| **Retire** | **Tắt** thứ không cần | Giảm bề mặt tấn công, tiết kiệm **10–20%**, tập trung vào thứ cần duy trì |
| **Retain** | **Giữ nguyên**, chưa chuyển (vẫn là một quyết định) | Lý do: bảo mật, tuân thủ dữ liệu, hiệu năng, phụ thuộc chưa giải quyết, không có giá trị kinh doanh; **mainframe, mid-range, Unix non-x86** |
| **Relocate** | Chuyển ứng dụng sang **phiên bản cloud** của nền tảng; chuyển EC2 sang VPC/account/region khác | **VMware SDDC → VMware Cloud on AWS** |
| **Rehost** (lift & shift) | Chuyển nguyên trạng máy (vật lý, ảo, cloud khác) lên AWS, **không tối ưu** | Tiết kiệm **tới 30%**; công cụ **AWS Application Migration Service (MGN)** |
| **Replatform** (lift & reshape) | **Không đổi kiến trúc lõi**, tận dụng dịch vụ managed | DB → **RDS**; app → **Elastic Beanstalk** |
| **Repurchase** (drop & shop) | Chuyển sang **sản phẩm khác**, thường **SaaS** | CRM → **Salesforce**, HR → **Workday**, CMS → Drupal; tốn kém ngắn hạn nhưng triển khai nhanh |
| **Refactor / Re-architect** | **Thiết kế lại** bằng tính năng cloud-native | Monolith → **microservices**, **serverless**, dùng S3; vì nhu cầu tính năng, scale, hiệu năng, bảo mật, agility |

### Đánh giá sẵn sàng – CART

> 📖 **Định nghĩa:** Xem bảng trên.

- Biến ý tưởng lên cloud thành **kế hoạch chi tiết** theo best practice
- Trả lời câu hỏi theo **6 góc nhìn**: **business, people, process, platform, operations, security**
- Sinh **báo cáo mức sẵn sàng** migration

## 🎯 Mẹo thi

- "Ứng dụng mainframe / Unix không x86, chưa chuyển" → **Retain**
- "Ứng dụng không ai dùng" → **Retire**
- "VMware lên VMware Cloud on AWS" → **Relocate**
- "Chuyển nhanh nhất, không sửa code" → **Rehost (MGN)**
- "Chuyển DB lên RDS, không đổi app" → **Replatform**
- "Thay CRM tự viết bằng Salesforce" → **Repurchase**
- "Viết lại thành serverless để scale" → **Refactor**
