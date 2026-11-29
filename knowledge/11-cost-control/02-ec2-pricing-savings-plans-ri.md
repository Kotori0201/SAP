# EC2 Pricing, Savings Plans & Reserved Instances

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Savings Plans** | Mô hình giá **cam kết chi một số tiền/giờ** (vd $10/giờ) trong **1 hoặc 3 năm** để được giảm giá; vượt mức cam kết tính giá On-Demand. |
| **EC2 Instance Savings Plan** | Savings Plan gắn với **một instance family trong một region**, giảm tới **72%**. |
| **Compute Savings Plan** | Savings Plan linh hoạt **đổi family, region, EC2/Fargate/Lambda, OS, tenancy**, giảm tới **66%**. |
| **Reserved Instance (RI)** | Đặt trước instance (≥ 1 năm) để giảm giá; **Standard** (giảm nhiều) hoặc **Convertible** (đổi loại được). |
| **RI sharing** | Trong Organization, mức giảm RI/SP **dùng chung** giữa các account. |
| **Queued RI purchase** | Lên lịch mua RI trước để **gia hạn liền mạch** khi RI cũ hết hạn. |

## Nội dung chính

### Các hình thức mua EC2

> 📖 **Định nghĩa:** Xem section 03 – EC2 Purchasing options.

| Loại | Dùng khi |
|---|---|
| **On-Demand** | Workload ngắn, giá dự đoán được, tin cậy |
| **Spot** | Workload ngắn, rẻ, có thể mất instance |
| **Reserved (≥ 1 năm)** | Workload dài; **Convertible** khi cần linh hoạt loại instance |
| **Dedicated Instance** | Không chia sẻ phần cứng |
| **Dedicated Host** | Nguyên server; **license theo core/socket**; **host affinity** (reboot vẫn trên cùng host) |

### Savings Plans

> 📖 **Định nghĩa:** Xem bảng trên.

| Loại | Giảm tối đa | Linh hoạt |
|---|---|---|
| **EC2 Instance SP** | **72%** (= Standard RI) | Chọn **instance family** (M5, C5…) **và region**; linh hoạt **size**, **OS**, **tenancy** |
| **Compute SP** | **66%** (= Convertible RI) | Đổi **family**, **region**, **compute type (EC2, Fargate, Lambda)**, OS, tenancy |
| **SageMaker SP** | **64%** | Cho SageMaker |

- Mức dùng **vượt cam kết** → giá On-Demand

### Reserved Instances trong Organization

> 📖 **Định nghĩa:** Xem *RI sharing* ở bảng trên.

- **Mọi account dùng chung** RI và Savings Plans
- **Management (payer) account** có thể **tắt chia sẻ** discount cho bất kỳ account nào (kể cả chính nó)
- **Gia hạn RI**: **queue** (đặt lịch mua trước) để RI mới bắt đầu khi RI cũ hết

## 🎯 Mẹo thi

- "Workload ổn định 3 năm, cùng instance family, một region" → **EC2 Instance SP** (hoặc Standard RI)
- "Sẽ chuyển dần sang Fargate/Lambda và đổi region" → **Compute Savings Plan**
- "Không cho account dev hưởng RI của prod" → management account **tắt RI/SP sharing** cho account đó
- "RI sắp hết hạn, không muốn gián đoạn giảm giá" → **queued RI purchase**
- "License theo socket" → **Dedicated Host**
