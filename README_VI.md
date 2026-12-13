# Xin chào, tôi là Tùng Lâm 👋

**Kỹ sư Robotics & Hệ thống nhúng | Tùng Lâm Automation**

Tôi xây dựng các hệ thống robot thực tế, từ firmware STM32 realtime và điều khiển chuyển động đến ROS 2, thị giác máy và truyền thông công nghiệp. Tôi tốt nghiệp ngành Điều khiển & Tự động hóa tại **UNETI** năm 2026 và hiện đang học cao học cùng chuyên ngành.

[**Repositories**](https://github.com/Tunglam0605?tab=repositories) · [**Email**](mailto:tunglam652004@gmail.com) · [**English**](./README.md)

## Lĩnh vực kỹ thuật

- **Embedded:** STM32 F1/F4/H7, ESP32, FreeRTOS, Zephyr, task realtime, DMA và OTA.
- **Robotics:** robot mecanum và robot di động, PID/Fuzzy PID, động học, odometry, ROS 2 / micro-ROS.
- **Vision & Integration:** OpenCV, YOLO, AprilTag, CANopen, RS485, Modbus và MQTT.

## Phong cách kỹ thuật

> Kiến trúc trước code. Kiểm chứng trước phát hành.

`Gateway → Logic Center → Real-time Control → BSP / Drivers`

Tôi thiết kế dựa trên **SOLID, phân quyền rõ ràng, trừu tượng hóa phần cứng và tính xác định realtime**. Ưu tiên module nhỏ, tái sử dụng được, không over-engineering và nghiệm thu trên phần cứng thực tế thay vì chỉ dừng ở Build PASS.

## Dự án tiêu biểu

- **[STM32 micro-ROS](https://github.com/Tunglam0605/STM32-micro-ROS)** · Firmware nghiên cứu STM32F407 với task 1 kHz độc lập; đang nghiệm thu phần cứng.
- **[FuzzyPID](https://github.com/Tunglam0605/TungLam-FuzzyPID)** · Thư viện PID và fuzzy gain scheduling độc lập phần cứng.
- **[OmniMecanum 4WD](https://github.com/Tunglam0605/TungLam-OmniMecanum-4WD)** · Thư viện điều khiển đế robot bốn bánh tái sử dụng.
- **[ROS 2 Robot](https://github.com/Tunglam0605/Ros2---Robot)** · Navigation và tích hợp phần mềm robot.
- **[Remote Workstation MCP](https://github.com/Tunglam0605/remote-workstation-mcp)** · Quy trình kỹ thuật từ xa có phân quyền.
- **[Engineering Agent Stack](https://github.com/Tunglam0605/engineering-agent-stack)** · Điều phối AI Engineering theo vai trò và kiểm chứng độc lập.

## Công nghệ & công cụ

<img src="https://skillicons.dev/icons?i=c,cpp,python,ros,opencv,linux,git,docker&perline=8" alt="C, C++, Python, ROS, OpenCV, Linux, Git, Docker" />

`STM32` · `ESP32` · `FreeRTOS` · `Zephyr` · `micro-ROS` · `Keil` · `CubeMX` · `ESP-IDF`

## Hành trình

Robocon Việt Nam (2024–2026) · Đội trưởng (2026) · Học bổng Toyota (2025–2026) · Mentoring Robotics.

*Xây cả hệ thống. Kiểm chứng từng tầng. Liên tục cải tiến.*
