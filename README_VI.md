<div align="center">

<img src="./assets/profile-banner.svg" width="100%" alt="Nguyễn Khắc Tùng Lâm — Robotics & Embedded Systems Engineer" />

<br />

[![Email](https://img.shields.io/badge/EMAIL-25364B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tunglam652004@gmail.com)
[![GitHub](https://img.shields.io/badge/PROJECTS-25364B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tunglam0605?tab=repositories)

[English](./README.md) &nbsp;·&nbsp; [Tiếng Việt](./README_VI.md)

</div>

## Xây dựng hệ thống thực tế

Tôi phát triển hệ thống robot từ firmware, điều khiển chuyển động, thị giác máy đến truyền thông công nghiệp — kết nối vi điều khiển, SBC và phần mềm robot cấp cao thành một hệ thống hoàn chỉnh.

**Kỹ sư Điều khiển & Tự động hóa** · Tốt nghiệp UNETI (2026) · Hiện đang học cao học.

<table>
<tr>
<td width="50%" valign="top"><h3>01 · Embedded & Realtime</h3>STM32 F1/F4/H7 · ESP32 · FreeRTOS · Zephyr<br />Thiết kế task, DMA, IPC, watchdog, bootloader và OTA.</td>
<td width="50%" valign="top"><h3>02 · Robotics & Điều khiển</h3>Mecanum · Omni · Swerve · PID / Fuzzy PID<br />Động học, quỹ đạo, encoder / IMU và odometry.</td>
</tr>
<tr>
<td valign="top"><h3>03 · ROS 2 & Thị giác</h3>ROS 2 · micro-ROS · OpenCV · YOLO · AprilTag<br />Navigation, tích hợp cảm biến và phần mềm robot.</td>
<td valign="top"><h3>04 · Tích hợp công nghiệp</h3>CANopen · RS485 · Modbus · MQTT · Ethernet<br />Giao tiếp hệ thống, diagnostics và vòng đời firmware.</td>
</tr>
</table>

## Dự án tiêu biểu

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/STM32-micro-ROS">Real-time MCU × ROS 2</a></h3>
<p>Firmware nghiên cứu STM32F407 với task 1 kHz độc lập. Đang nghiệm thu phần cứng.</p>
<sub><b>STM32 · FreeRTOS · ROS 2</b></sub><br />
<a href="https://github.com/Tunglam0605/STM32-micro-ROS">Xem dự án &rarr;</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/TungLam-FuzzyPID">Reusable control algorithms</a></h3>
<p>PID và fuzzy gain scheduling độc lập phần cứng, có bộ lọc và anti-windup.</p>
<sub><b>C/C++ · Control</b></sub><br />
<a href="https://github.com/Tunglam0605/TungLam-FuzzyPID">Xem dự án &rarr;</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/TungLam-OmniMecanum-4WD">Mobile robot foundations</a></h3>
<p>Thư viện điều khiển robot Mecanum / Omni bốn bánh trên Arduino Mega.</p>
<sub><b>Kinematics · Arduino</b></sub><br />
<a href="https://github.com/Tunglam0605/TungLam-OmniMecanum-4WD">Xem dự án &rarr;</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/Ros2---Robot">Robot software integration</a></h3>
<p>Navigation và tích hợp điều khiển robot cấp cao với ROS 2.</p>
<sub><b>ROS 2 · Navigation</b></sub><br />
<a href="https://github.com/Tunglam0605/Ros2---Robot">Xem dự án &rarr;</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/remote-workstation-mcp">Remote Workstation MCP</a></h3>
<p>Điều phối workstation có phân quyền, diagnostics và quy trình kỹ thuật.</p>
<sub><b>MCP · Engineering Tools</b></sub><br />
<a href="https://github.com/Tunglam0605/remote-workstation-mcp">Xem dự án &rarr;</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/engineering-agent-stack">Engineering Agent Stack</a></h3>
<p>Điều phối AI Engineering có giới hạn quyền ghi và kiểm chứng độc lập.</p>
<sub><b>AI Agents · Automation</b></sub><br />
<a href="https://github.com/Tunglam0605/engineering-agent-stack">Xem dự án &rarr;</a>
</td>
</tr>
</table>

[Xem toàn bộ repository →](https://github.com/Tunglam0605?tab=repositories)

Firmware robot công nghiệp, chuyển đổi RTOS và tích hợp private chỉ được mô tả ở mức lĩnh vực; chi tiết triển khai nội bộ không công khai.

## Phong cách kỹ thuật

<img src="./assets/firmware-architecture.svg" width="100%" alt="Kiến trúc tham chiếu: host, gateway, logic center, control, BSP; phản hồi cảm biến và bảo vệ độc lập." />

> **Kiến trúc trước code. Trách nhiệm rõ ràng. Nghiệm thu thực tế.**

- **Thiết kế trước triển khai:** xác định interface, timing, bộ nhớ và tình huống lỗi.
- **Tập trung quyết định, phân tán thực thi:** Logic sở hữu trạng thái; Control sở hữu quyền điều khiển; Driver sở hữu truy cập phần cứng.
- **Đảm bảo tính xác định realtime:** tách công việc blocking; sử dụng task điều khiển 1 kHz khi phù hợp.
- **SOLID, không over-engineering:** trách nhiệm rõ, module tái sử dụng, giao diện có giới hạn.
- **Kiểm chứng trước phát hành:** build, đo, test, nghiệm thu phần cứng; thiết kế bảo vệ độc lập khi cần.

Sơ đồ là kiến trúc tham chiếu, không áp dụng máy móc cho mọi dự án. Tần số task và cơ chế an toàn phụ thuộc ứng dụng.

## Công nghệ & công cụ

<div align="center">
<img src="https://skillicons.dev/icons?i=c,cpp,python,linux,git,docker,qt,opencv&perline=8" alt="C, C++, Python, Linux, Git, Docker, Qt and OpenCV" />

<br />

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-24734C?style=flat-square)
![Zephyr](https://img.shields.io/badge/Zephyr-6554C0?style=flat-square)
![ROS2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![microROS](https://img.shields.io/badge/micro--ROS-334E68?style=flat-square)

</div>

<div align="center"><sub>Keil MDK · STM32CubeMX · ESP-IDF · CMake · West · GDB · OpenOCD · ST-Link</sub></div>

## Hành trình & dấu mốc

**2026 – nay** · Cao học Điều khiển & Tự động hóa — UNETI  
**2022 – 2026** · Tốt nghiệp đại học ngành Điều khiển & Tự động hóa — UNETI  
**2025 – 2026** · Học bổng Toyota  
**2024 – 2026** · Robocon Việt Nam — kinh nghiệm thi đấu cấp quốc gia; đội trưởng năm 2026  

<details>
<summary><b>Thành tích Robotics & mentoring</b></summary>

- Robot Truy Tìm Kho Báu 2025 — Giải Nhất.
- UNETI Robotic Contest 2025 — Giải Nhì.
- RoboBall Challenge 2024 — Giải Nhất.
- Robot Gắp Vật 2024 — Giải Nhì.
- Robot Pickleball 2024 — Giải Thiết kế ấn tượng.
- Phát triển đội nhóm robotics và mentoring kỹ thuật.

</details>

**Định hướng hiện tại:** kiến trúc firmware Zephyr native, nền tảng điều khiển robot tái sử dụng, micro-ROS, regression test tự động, hardware-in-the-loop và AI Engineering.

---

<div align="center">

**TÙNG LÂM AUTOMATION**

*Xây cả hệ thống. Kiểm chứng từng tầng. Liên tục cải tiến.*

Việt Nam · [Liên hệ](mailto:tunglam652004@gmail.com)

</div>
