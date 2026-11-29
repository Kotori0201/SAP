# CloudWatch Metrics, Alarms, Dashboards & Synthetics

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Amazon CloudWatch** | Dịch vụ **giám sát và quan sát (observability)** của AWS: thu thập metric, log, alarm, dashboard cho tài nguyên và ứng dụng. |
| **Metric** | Chuỗi giá trị số theo thời gian (vd CPUUtilization), thuộc một **namespace** và có **dimension** (thuộc tính lọc như InstanceId). |
| **Resolution** | Độ chi tiết thời gian của metric: **standard** (1 phút) hoặc **high resolution** (1 giây). |
| **Detailed monitoring** | Tùy chọn trả phí để EC2 gửi metric **mỗi 1 phút** thay vì 5 phút. |
| **Custom metric** | Metric do ứng dụng/agent tự đẩy lên CloudWatch (`PutMetricData`). |
| **CloudWatch Alarm** | Quy tắc theo dõi metric, chuyển trạng thái **OK / ALARM / INSUFFICIENT_DATA** và thực hiện hành động. |
| **Composite alarm** | Alarm kết hợp trạng thái **nhiều alarm** bằng AND/OR để giảm cảnh báo nhiễu. |
| **CloudWatch Synthetics Canary** | Script chạy theo lịch **mô phỏng hành vi người dùng** (gọi API, mở trang web) để phát hiện lỗi **trước khi khách hàng gặp**. |

## Nội dung chính

### CloudWatch Metrics

> 📖 **Định nghĩa:** Xem *Metric*, *Resolution*, *Detailed monitoring* ở bảng trên.

- Nhiều dịch vụ AWS **cung cấp sẵn** metric
- **EC2**: standard **5 phút**, detailed monitoring **1 phút**
- ⚠️ **RAM của EC2 không phải metric có sẵn** → CloudWatch Agent
- Custom metric: **standard 1 phút**, **high resolution tới 1 giây**
- 🆕 **Metric Math**, **Anomaly Detection** (ML dự báo dải bình thường), **Metric Streams** (đẩy metric gần real-time tới Firehose/đối tác)

### CloudWatch Alarms

> 📖 **Định nghĩa:** Xem *CloudWatch Alarm* và *Composite alarm* ở bảng trên.

- Hành động: **EC2 action** (reboot, stop, terminate, **recover**), **Auto Scaling**, **SNS**
- Sự kiện thay đổi trạng thái alarm được **EventBridge** bắt → Lambda, Step Functions, SQS, Kinesis…
- **Composite alarm** giảm nhiễu (vd chỉ báo khi CPU cao **VÀ** lỗi 5xx tăng)

### CloudWatch Dashboards

> 📖 **Định nghĩa:** **Dashboard** là trang hiển thị nhiều biểu đồ metric và alarm.

- Hiển thị metric và alarm
- **Hiển thị metric của nhiều region** (và nhiều account với cross-account observability)

### CloudWatch Synthetics

> 📖 **Định nghĩa:** Xem *Synthetics Canary* ở bảng trên. **Headless browser** là trình duyệt chạy không có giao diện, điều khiển bằng code.

- Script **Node.js hoặc Python**, truy cập **headless Google Chrome**
- Kiểm tra **khả dụng và độ trễ** endpoint; lưu thời gian tải và **ảnh chụp UI**
- Tích hợp **CloudWatch Alarm**
- Chạy **một lần** hoặc **theo lịch**
- Kiến trúc mẫu: canary ở us-east-1 phát hiện lỗi → Alarm → Lambda **cập nhật DNS Route 53** sang region dự phòng

**Blueprints:**

| Blueprint | Chức năng |
|---|---|
| **Heartbeat Monitor** | Tải URL, lưu screenshot và file HTTP archive |
| **API Canary** | Kiểm tra đọc/ghi cơ bản của REST API |
| **Broken Link Checker** | Kiểm tra mọi link trong trang |
| **Visual Monitoring** | So sánh screenshot với **ảnh baseline** |
| **Canary Recorder** | Ghi lại thao tác trên web → tự sinh script |
| **GUI Workflow Builder** | Kiểm tra luồng thao tác (vd form đăng nhập) |

### 🆕 Observability mở rộng (bổ sung ngoài slide)

> 📖 **Định nghĩa:** **Observability** là khả năng hiểu trạng thái bên trong hệ thống qua **metric, log, trace**.

- **Cross-account observability** (OAM): một **monitoring account** xem metric/log/trace của nhiều **source account**
- **Container Insights** (ECS/EKS), **Lambda Insights**, **Application Signals** (SLO, APM), **Internet Monitor**, **RUM** (người dùng thật)
- **Giám sát AI/ML** (chủ đề C03): metric invocation/latency/token của **Bedrock**, **model invocation logging** (CloudWatch Logs/S3), SageMaker Model Monitor (drift)

## 🎯 Mẹo thi

- "Theo dõi RAM/disk EC2" → **CloudWatch Agent** (custom metric)
- "Metric mỗi giây" → **high-resolution custom metric**
- "Tự khôi phục EC2 khi lỗi phần cứng" → Alarm **StatusCheckFailed_System** → **Recover**
- "Phát hiện website lỗi trước khách hàng" → **Synthetics Canary**
- "Phát hiện thay đổi giao diện trang" → **Visual Monitoring blueprint**
- "Giảm cảnh báo nhiễu" → **Composite alarm**
- "Một nơi xem metric của 50 account" → **cross-account observability**
