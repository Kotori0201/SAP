# Amazon MQ

[⬅ Về mục lục section](README.md)

## 📖 Định nghĩa

| Thuật ngữ | Định nghĩa |
|---|---|
| **Message broker** | Phần mềm trung gian nhận, lưu và chuyển message giữa các ứng dụng theo **giao thức chuẩn**. |
| **Amazon MQ** | Dịch vụ **message broker managed** cho **Apache ActiveMQ** và **RabbitMQ**. |
| **Open protocol** | Giao thức nhắn tin chuẩn mở: **MQTT, AMQP, STOMP, OpenWire, WSS** (khác giao thức riêng của SQS/SNS). |
| **Re-platform** | Chuyển ứng dụng lên cloud với **thay đổi nhỏ** (đổi nền tảng managed) mà không viết lại kiến trúc. |

## Nội dung chính

### Khi nào dùng Amazon MQ

> 📖 **Định nghĩa:** **Cloud-native service** (SQS, SNS) dùng **API/giao thức riêng của AWS**.

- SQS, SNS là dịch vụ **cloud-native**: giao thức riêng của AWS
- Ứng dụng truyền thống on-prem dùng **giao thức mở**: **MQTT, AMQP, STOMP, OpenWire, WSS**
- Migrate lên cloud: thay vì **viết lại** app để dùng SQS/SNS → dùng **Amazon MQ**
- ⚠️ Amazon MQ **không scale** bằng SQS/SNS
- Chạy trên **server** (có instance type), có thể **Multi-AZ với failover** (active/standby, lưu trữ trên **EFS** cho ActiveMQ)
- Có cả tính năng **queue (~SQS)** và **topic (~SNS)**

### Re-platform

> 📖 **Định nghĩa:** Xem bảng trên.

- **IBM MQ, TIBCO EMS, RabbitMQ, Apache ActiveMQ** có thể migrate sang Amazon MQ
- Cách tiếp cận theo **từng giai đoạn (phased)**: chạy song song broker cũ và Amazon MQ, chuyển dần producer/consumer

### Amazon MQ vs SQS/SNS

> 📖 **Định nghĩa:** **Scalability** là khả năng tăng năng lực theo tải.

| | **SQS / SNS** | **Amazon MQ** |
|---|---|---|
| Giao thức | API riêng AWS | **Chuẩn mở** (MQTT, AMQP, STOMP, OpenWire, WSS) |
| Hạ tầng | Serverless | **Broker trên instance** |
| Scale | **Gần như không giới hạn** | Giới hạn theo instance |
| HA | Mặc định | **Multi-AZ active/standby** |
| Dùng khi | Ứng dụng mới, cloud-native | **Migrate** ứng dụng dùng broker có sẵn |

## 🎯 Mẹo thi

- "App on-prem dùng **AMQP/MQTT/STOMP/JMS**, migrate không sửa code" → **Amazon MQ**
- "Đang dùng IBM MQ / TIBCO / ActiveMQ / RabbitMQ" → **Amazon MQ**
- "Ứng dụng mới, scale vô hạn" → **SQS/SNS**
- "HA cho Amazon MQ" → **Multi-AZ active/standby**
