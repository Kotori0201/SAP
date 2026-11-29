# Tối ưu chi phí S3

[⬅ Về mục lục section](README.md)

> Bảng storage class đầy đủ: [04-storage/03-s3-storage-classes-replication-events.md](../04-storage/03-s3-storage-classes-replication-events.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **S3 Lifecycle rule** | Quy tắc tự **chuyển object giữa storage class** hoặc **xóa** theo tuổi. |
| **S3 Requester Pays** | Cấu hình bucket để **người yêu cầu** (requester) trả phí request và data transfer khi tải dữ liệu, thay vì chủ bucket. |
| **Glacier retrieval option** | Tốc độ lấy dữ liệu từ Glacier: **Expedited, Standard, Bulk** – càng nhanh càng đắt. |
| **Intelligent-Tiering access tier** | Các tầng tự động trong Intelligent-Tiering theo số ngày không truy cập. |

## Nội dung chính

### Các cách tiết kiệm khác

> 📖 **Định nghĩa:** Xem *Lifecycle rule* và *Requester Pays* ở bảng trên.

- **Lifecycle rules** chuyển object giữa các tier
- **Nén object** để giảm dung lượng
- **Requester Pays**:
  - Thông thường chủ bucket trả **mọi phí lưu trữ và data transfer**
  - Bật Requester Pays → **requester trả phí request và download**
  - **Chủ bucket luôn trả phí lưu trữ**
  - Hữu ích khi **chia sẻ dataset lớn** cho account khác
  - Nếu requester **assume IAM role**, **account sở hữu role đó** trả phí

### Durability & Availability

> 📖 **Định nghĩa:** **Durability** – không mất dữ liệu; **Availability** – truy cập được khi cần.

- **Durability 11 số 9** cho **mọi storage class** (lưu 10 triệu object → trung bình mất 1 object mỗi 10.000 năm)
- **Availability** khác nhau theo class (Standard **99,99%** ≈ 53 phút/năm không khả dụng)
- Standard chịu được **2 sự cố cơ sở hạ tầng đồng thời**

### Glacier retrieval

> 📖 **Định nghĩa:** Xem *Glacier retrieval option* ở bảng trên.

| Class | Expedited | Standard | Bulk | Lưu tối thiểu |
|---|---|---|---|---|
| **Glacier Instant Retrieval** | – (ms) | – | – | 90 ngày |
| **Glacier Flexible Retrieval** | **1–5 phút** | **3–5 giờ** | **5–12 giờ (miễn phí)** | 90 ngày |
| **Glacier Deep Archive** | – | **12 giờ** | **48 giờ** | 180 ngày |

- Glacier Instant: dữ liệu truy cập **khoảng mỗi quý**

### Intelligent-Tiering

> 📖 **Định nghĩa:** Xem bảng trên.

- Phí **giám sát & auto-tiering** nhỏ mỗi tháng; **không phí truy xuất**

| Tier | Khi nào |
|---|---|
| **Frequent Access** (tự động) | Mặc định |
| **Infrequent Access** (tự động) | Không truy cập **30 ngày** |
| **Archive Instant Access** (tự động) | Không truy cập **90 ngày** |
| **Archive Access** (tùy chọn) | Cấu hình **90 → 700+ ngày** |
| **Deep Archive Access** (tùy chọn) | Cấu hình **180 → 700+ ngày** |

## 🎯 Mẹo thi

- "Chia sẻ dataset lớn cho đối tác, đối tác trả tiền tải" → **Requester Pays**
- "Lấy gấp dữ liệu Glacier Flexible trong vài phút" → **Expedited**
- "Lấy hàng TB từ Glacier không gấp, rẻ nhất" → **Bulk** (Flexible: miễn phí)
- "Không biết mẫu truy cập, tránh phí retrieval" → **Intelligent-Tiering**
- "Dữ liệu cũ hơn 90 ngày chuyển IA, 1 năm chuyển Deep Archive" → **Lifecycle rule**
