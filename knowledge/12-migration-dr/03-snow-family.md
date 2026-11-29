# AWS Snow Family (Snowball Edge)

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **AWS Snowball Edge** | Thiết bị vật lý **bảo mật, di động** để **thu thập/xử lý dữ liệu tại edge** và **chuyển dữ liệu vào/ra AWS** quy mô **tới petabyte**. |
| **Offline data transfer** | Chuyển dữ liệu bằng cách **gửi thiết bị qua đường vận chuyển** thay vì qua mạng. |
| **Edge computing** | Xử lý dữ liệu **ngay nơi phát sinh** (xe tải, tàu biển, mỏ) – nơi Internet hạn chế. |
| **Storage Optimized / Compute Optimized** | Hai biến thể Snowball Edge: tối ưu **dung lượng** hoặc tối ưu **tính toán** tại edge. |
| **S3 Adapter for Snowball** | Giao diện tương thích S3 API trên thiết bị, **nhanh hơn file interface** nhiều. |

## Nội dung chính

### Thiết bị

> 📖 **Định nghĩa:** Xem bảng trên.

| Thiết bị | vCPU | RAM | Storage (SSD) |
|---|---|---|---|
| **Snowball Edge Storage Optimized** | 104 | 416 GB | **210 TB** |
| **Snowball Edge Compute Optimized** | 104 | 416 GB | 28 TB |

- 🆕 AWS đã **ngừng Snowmobile và Snowcone**, và hạn chế một số dòng Snowball cũ — đề mới tập trung **Snowball Edge**; đối chiếu tài liệu

### Khi nào dùng Snowball

> 📖 **Định nghĩa:** **Time to transfer** là thời gian chuyển dữ liệu qua mạng với băng thông cho trước.

| Dung lượng | 100 Mbps | 1 Gbps | 10 Gbps |
|---|---|---|---|
| 10 TB | 12 ngày | 30 giờ | 3 giờ |
| 100 TB | 124 ngày | 12 ngày | 30 giờ |
| 1 PB | 3 năm | 124 ngày | 12 ngày |

- Thách thức mạng: kết nối hạn chế, băng thông thấp, **chi phí mạng cao**, băng thông dùng chung, kết nối không ổn định
- 🎯 **Quy tắc: nếu chuyển qua mạng mất hơn 1 tuần → dùng Snowball**
- Luồng: client → Snowball → **gửi về AWS** → **import vào S3 bucket**

### Edge Computing

> 📖 **Định nghĩa:** Xem bảng trên.

- Chạy **EC2 instance hoặc Lambda** trên thiết bị
- Use case: **tiền xử lý dữ liệu, ML, chuyển mã media** tại edge

### Tăng tốc độ chuyển dữ liệu

> 📖 **Định nghĩa:** **Batching small files** là gom nhiều file nhỏ thành file lớn (zip) để giảm overhead.

Từ hiệu quả nhất tới ít nhất:
1. **Nhiều thao tác ghi song song** từ nhiều terminal
2. **Gom file nhỏ thành batch** (zip tới ≥ 1 MB)
3. Không thao tác khác trên file trong lúc chuyển
4. Giảm sử dụng mạng cục bộ
5. Bỏ các hop không cần thiết (kết nối trực tiếp)

- **File interface**: ~**25–40 MB/s**
- **S3 Adapter for Snowball**: ~**250–400 MB/s** → dùng khi cần nhanh hơn

## 🎯 Mẹo thi

- "200 TB, đường truyền 100 Mbps, cần chuyển trong 2 tuần" → **Snowball Edge** (qua mạng mất hàng tháng)
- "Tàu biển thu thập dữ liệu, xử lý trước khi về bờ" → **Snowball Edge Compute Optimized** (EC2/Lambda)
- "Chuyển vào Snowball chậm" → **ghi song song**, **gom file nhỏ**, dùng **S3 Adapter**
- "Dữ liệu cần vào Glacier" → Snowball import vào **S3**, rồi **lifecycle** sang Glacier
