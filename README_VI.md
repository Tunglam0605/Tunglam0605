<div align="center">

<img src="https://github.com/Tunglam0605.png" width="112" alt="Tùng Lâm Automation" />

# Nguyễn Khắc Tùng Lâm

**TÙNG LÂM AUTOMATION**

### Kỹ sư Robotics & Hệ thống nhúng

Firmware thời gian thực · Tự động hóa công nghiệp · ROS 2 · Thị giác máy

*Từ điều khiển cấp vi điều khiển đến tích hợp hệ robot hoàn chỉnh.*

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-24734C?style=flat-square)
![Zephyr](https://img.shields.io/badge/Zephyr_RTOS-6554C0?style=flat-square)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)

[English](./README.md) · [Tiếng Việt](./README_VI.md) · [Email](mailto:tunglam652004@gmail.com) · [Kho mã nguồn](https://github.com/Tunglam0605?tab=repositories)

</div>

---

## 01 / Về tôi

Tôi là kỹ sư Điều khiển & Tự động hóa, tập trung xây dựng hệ thống robot thực tế: firmware nhúng, điều khiển chuyển động, truyền thông công nghiệp, thị giác máy và tích hợp hệ thống.

Tôi tốt nghiệp Đại học Kinh tế – Kỹ thuật Công nghiệp (UNETI) năm 2026 và hiện tiếp tục học cao học ngành Điều khiển & Tự động hóa.

Triết lý kỹ thuật của tôi: **kiến trúc trước code, trách nhiệm rõ ràng, thực thi có tính xác định và nghiệm thu trên phần cứng thực tế.** Mục tiêu không chỉ là thiết bị chạy được, mà là hệ thống có thể kiểm thử, bảo trì và phát triển lâu dài.

| Lĩnh vực trọng tâm | Nội dung |
| :--- | :--- |
| **Hệ thống nhúng realtime** | STM32 F1/F4/H7, ESP32, FreeRTOS, Zephyr, Task Scheduling, DMA, Watchdog, vòng đời firmware |
| **Robotics & điều khiển** | Mecanum, Omni, Swerve, PID/Fuzzy PID, động học, odometry, encoder và IMU |
| **Robot software & thị giác** | ROS 2, micro-ROS, Nav2, OpenCV, YOLO, AprilTag, camera chiều sâu |
| **Tích hợp công nghiệp** | CAN/CANopen, RS485, Modbus, UART, USB CDC, Ethernet, MQTT, diagnostics và OTA |
| **Tự động hóa kỹ thuật** | Phát triển với AI, điều phối workstation, công cụ tái sử dụng và quy trình kiểm chứng |

## 02 / Phong cách thiết kế firmware

Kiến trúc tham chiếu cho các dự án robot realtime. Tần số task, cơ chế IPC và ranh giới an toàn được lựa chọn theo phần cứng và yêu cầu ứng dụng.

```mermaid
flowchart TD
    HOST["PC / SBC / ROS 2 / HMI"] <-->|Lệnh và telemetry| GW["Gateway / Protocol"]
    GW <-->|Lệnh hợp lệ / trạng thái| LC["Logic Center - Trạng thái và phân quyền"]
    SENSOR["Sensor acquisition - Đo lường"] --> LC
    LC -->|Setpoint được cấp quyền| CTRL["Real-time Control - PID / Kinematics"]
    SENSOR -->|Phản hồi đo lường| CTRL
    CTRL --> BSP["BSP / Driver / HAL"]
    BSP --> HW["Động cơ / Cơ cấu / Phần cứng"]
    HW --> SENSOR
    SAFE["Bảo vệ độc lập / Timeout"] --> CTRL
    SAFE --> HW
    LC -->|Snapshot trạng thái| DIAG["Diagnostics / Services"]
```

| Nguyên tắc | Ý nghĩa |
| :--- | :--- |
| Architecture First | Chốt timing, tài nguyên, interface và tình huống lỗi trước khi viết code. |
| Single Responsibility & Ownership | Tách quyền quyết định nghiệp vụ, thực thi điều khiển, truyền thông và truy cập phần cứng. |
| Real-time by Design | Tách điều khiển xác định thời gian khỏi truyền thông blocking và dịch vụ; dùng task 1 kHz khi phù hợp. |
| Safety by Design | Kiểm tra lệnh, timeout và duy trì các lớp bảo vệ độc lập khi cần. |
| Hardware Independence | Giữ logic ứng dụng có khả năng chuyển đổi giữa các board và MCU. |
| SOLID, không over-engineering | Chỉ trừu tượng hóa khi thực sự giảm phụ thuộc hoặc cải thiện kiểm thử. |
| Evidence Before Release | Build, test, đo lường và nghiệm thu thực tế trước khi khẳng định mức độ hoàn thiện. |

## 03 / Dự án public tiêu biểu

### Robotics & điều khiển nhúng

| Repository | Trọng tâm kỹ thuật |
| :--- | :--- |
| [**STM32-micro-ROS**](https://github.com/Tunglam0605/STM32-micro-ROS) | Firmware nghiên cứu STM32F407 + FreeRTOS + ROS 2, task 1 kHz độc lập; đang tiếp tục nghiệm thu phần cứng. |
| [**TungLam-OmniMecanum-4WD**](https://github.com/Tunglam0605/TungLam-OmniMecanum-4WD) | Thư viện Arduino Mega điều khiển đế robot Mecanum và Omni bốn bánh. |
| [**TungLam-FuzzyPID**](https://github.com/Tunglam0605/TungLam-FuzzyPID) | Thư viện PID và fuzzy gain scheduling độc lập phần cứng, lọc đạo hàm và anti-windup. |
| [**TungLamvsSwerveDriver**](https://github.com/Tunglam0605/TungLamvsSwerveDriver) | Điều khiển Swerve, động học và tích hợp drivetrain. |
| [**Ros2---Robot**](https://github.com/Tunglam0605/Ros2---Robot) | Tích hợp robot ROS 2, navigation và điều khiển cấp cao. |
| [**TungLamvsRoBo_2025**](https://github.com/Tunglam0605/TungLamvsRoBo_2025) | Robot thi đấu, điều khiển chuyển động và tích hợp cơ cấu. |

### Công cụ & tự động hóa kỹ thuật

| Repository | Trọng tâm kỹ thuật |
| :--- | :--- |
| [**Remote Workstation MCP**](https://github.com/Tunglam0605/remote-workstation-mcp) | Nền tảng điều khiển workstation có chính sách phân quyền, diagnostics và quy trình kỹ thuật có cấu trúc. |
| [**Engineering Agent Stack**](https://github.com/Tunglam0605/engineering-agent-stack) | Điều phối AI Engineering theo vai trò, giới hạn quyền ghi và kiểm chứng độc lập. |
| [**TungLam-DriverPID-UART**](https://github.com/Tunglam0605/TungLam-DriverPID-UART) | Thư viện giao tiếp điều khiển động cơ qua UART. |
| [**TungLamvsSickDT50**](https://github.com/Tunglam0605/TungLamvsSickDT50) | Tích hợp cảm biến khoảng cách công nghiệp. |

> Các công việc khác gồm firmware robot công nghiệp, chuyển đổi RTOS, IoT nhúng và tích hợp hệ thống. Chi tiết triển khai dự án private và dự án công ty không được công bố tại đây.

## 04 / Công nghệ & công cụ

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,python,linux,git,github,vscode,qt,opencv,docker&perline=10" alt="C, C++, Python, Linux, Git, GitHub, VS Code, Qt, OpenCV, Docker" />

</div>

| Tầng kỹ thuật | Công nghệ |
| :--- | :--- |
| MCU & SBC | STM32 F1/F4/H7 · ESP32/S3 · Raspberry Pi · Jetson |
| Firmware & RTOS | STM32 HAL / SPL · FreeRTOS · Zephyr · ESP-IDF · CMSIS |
| Điều khiển | PID · Fuzzy PID · motion profile · động học · odometry |
| Robotics & Vision | ROS 2 · micro-ROS · Nav2 · TF2 · OpenCV · YOLO · AprilTag |
| Truyền thông | CAN/CANopen · UART · SPI · I2C · RS485 · Modbus · MQTT · USB CDC |
| Phát triển & kiểm thử | Keil MDK · STM32CubeMX · CMake · West · Git · GDB · OpenOCD · ST-Link |

## 05 / Định hướng kỹ thuật hiện tại

- Xây dựng kiến trúc điều khiển nhúng tái sử dụng cho robot di động.
- Đào sâu driver, kernel và Devicetree theo kiến trúc native của Zephyr.
- Tích hợp điều khiển MCU xác định thời gian với ROS 2 và micro-ROS.
- Tăng cường regression test, hardware-in-the-loop và đo lường hiệu năng realtime.
- Phát triển công cụ AI Engineering có phân quyền, khả năng tái lập và kiểm chứng.

## 06 / Học vấn & hành trình Robotics

| Thời gian | Dấu mốc |
| :--- | :--- |
| **2026 – nay** | Học cao học Điều khiển & Tự động hóa, UNETI |
| **2022 – 2026** | Tốt nghiệp đại học ngành Điều khiển & Tự động hóa, UNETI |
| **2025 – 2026** | Học bổng Toyota |
| **2024 – 2026** | Robocon Việt Nam — kinh nghiệm thi đấu cấp quốc gia; đội trưởng năm 2026 |
| **2025** | Giải Nhất Robot Truy Tìm Kho Báu; Giải Nhì UNETI Robotic Contest |
| **2024** | Giải Nhất RoboBall; Giải Nhì Robot Gắp Vật; Giải Thiết kế ấn tượng Robot Pickleball |

Phát triển đội nhóm robotics, mentoring kỹ thuật và tích hợp phần cứng thực tế là những phần quan trọng trong hành trình của tôi.

---

<div align="center">

### Kiến trúc trước code. Kiểm chứng trước khẳng định.

Xây cả hệ thống. Kiểm chứng từng tầng. Liên tục cải tiến.

**Tùng Lâm Automation** · Việt Nam · [Liên hệ](mailto:tunglam652004@gmail.com)

</div>
