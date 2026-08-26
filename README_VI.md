<div align="center">

<img src="./assets/profile-hero.svg" width="100%" alt="Tung Lam Automation — Robotics Engineer" />

<br/>

[**English**](./README.md) &nbsp;·&nbsp; [**Tiếng Việt**](./README_VI.md)

</div>

<br/>

---

<div align="center">

## 01 · HỒ SƠ KỸ SƯ

**Nguyễn Khắc Tùng Lâm — Kỹ sư Robot / Điều khiển & Tự động hoá**

Tập trung xây dựng các hệ robot thực tế với ưu tiên **realtime, tích hợp hệ thống, khả năng quan sát lỗi và khả năng bảo trì dài hạn**.

`Kiến trúc trước` · `Realtime` · `Robustness` · `Diagnostics` · `System Integration`

</div>

---

<div align="center">

## 02 · KIẾN TRÚC HỆ THỐNG

Từ perception và điều phối cấp cao xuống tầng điều khiển MCU có tính xác định.

<br/>

<img src="./assets/system-stack.svg" width="100%" alt="Kiến trúc hệ thống robot" />

</div>

---

<div align="center">

## 03 · NĂNG LỰC KỸ THUẬT CỐT LÕI

Một stack cân bằng giữa embedded control, robotics software, motion và perception.

</div>

<table>
<tr>
<td width="50%" align="center" valign="top">

### EMBEDDED & REALTIME

**Firmware có tính xác định và giao tiếp phần cứng**

`STM32 F1/F4/H7` · `ESP32/S3`<br/>
`C/C++` · `FreeRTOS`<br/>
`DMA` · `UART` · `USB CDC` · `CAN`<br/>
`ADC` · `Timer` · `Encoder`<br/>
`Watchdog` · `Bootloader` · `OTA`

</td>
<td width="50%" align="center" valign="top">

### MOTION & CONTROL

**Điều khiển vòng kín cho robot di động và cơ cấu**

`PID / PIDAW` · `Fuzzy Control`<br/>
`Velocity / Position Control`<br/>
`Motion Profile` · `Odometry`<br/>
`Mecanum IK/FK` · `Omni/Swerve`<br/>
`Encoder + IMU` · `Robot Arm`

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

### ROS 2 & INTEGRATION

**Phần mềm robot phân tán và supervisory control**

`ROS 2` · `TF2` · `Nav2`<br/>
`Mission Supervisor` · `FSM`<br/>
`Command Arbitration`<br/>
`MCU Bridge` · `Diagnostics`<br/>
`PySide6 Engineering Tools`

</td>
<td width="50%" align="center" valign="top">

### VISION & SENSING

**Perception gắn trực tiếp với hành vi robot**

`OpenCV` · `YOLO` · `AprilTag`<br/>
`Intel RealSense` · `ROI`<br/>
`Pixel → World Mapping`<br/>
`Multi-camera Monitoring`<br/>
`SICK / ToF Sensors`

</td>
</tr>
</table>

---

<div align="center">

## 04 · DỰ ÁN KỸ THUẬT TIÊU BIỂU

Các repo public đại diện cho những tầng khác nhau trong robotics stack.

</div>

<table>
<tr>
<td width="50%" align="center" valign="top">

### [TungLamvsRoBo_2025](https://github.com/Tunglam0605/TungLamvsRoBo_2025)
**Nền tảng robot thi đấu**

Motion control · cơ cấu · tích hợp hệ thống

</td>
<td width="50%" align="center" valign="top">

### [TungLamvsSwerveDriver](https://github.com/Tunglam0605/TungLamvsSwerveDriver)
**Hệ điều khiển Swerve Drive**

Kinematics · embedded control · drivetrain integration

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

### [TungLamvsOmniSwerve](https://github.com/Tunglam0605/TungLamvsOmniSwerve)
**Kiến trúc robot di động**

Omni / swerve · motion experiments · control

</td>
<td width="50%" align="center" valign="top">

### [Ros2---Robot](https://github.com/Tunglam0605/Ros2---Robot)
**Workspace robot ROS 2**

Navigation · integration · high-level control

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

### [TungLamvsSTM32H745I-Discovery](https://github.com/Tunglam0605/TungLamvsSTM32H745I-Discovery)
**Embedded hiệu năng cao**

STM32H7 · realtime firmware · hardware bring-up

</td>
<td width="50%" align="center" valign="top">

### [TungLamvsSickDT50](https://github.com/Tunglam0605/TungLamvsSickDT50)
**Tích hợp cảm biến công nghiệp**

SICK DT50 · signal handling · automation interface

</td>
</tr>
</table>

<div align="center">

**Các hệ thống production-oriented ở repo private**  
AprilTag warehouse monitoring · ESP32 industrial gateways · Callbox OTA/WebUI · STM32 bootloaders · robot integration platforms

</div>

---

<div align="center">

## 05 · CÁCH TIẾP CẬN KỸ THUẬT

Cùng một bộ nguyên tắc được áp dụng từ firmware MCU tới toàn bộ hệ thống robot.

</div>

<table>
<tr>
<td width="33%" align="center" valign="top">

### DETERMINISTIC
Realtime phải dự đoán được và có giới hạn rõ ràng.

</td>
<td width="34%" align="center" valign="top">

### OBSERVABLE
Log, telemetry và health state phải giải thích được lỗi.

</td>
<td width="33%" align="center" valign="top">

### FAIL-SAFE
Mất kết nối và trạng thái sai phải có hành vi xác định.

</td>
</tr>
<tr>
<td width="33%" align="center" valign="top">

### MODULAR
Module có trách nhiệm rõ và interface ổn định.

</td>
<td width="34%" align="center" valign="top">

### MEASURED
Quyết định kỹ thuật dựa trên đo đạc và kiểm thử.

</td>
<td width="33%" align="center" valign="top">

### MAINTAINABLE
Sau nhiều tháng hệ thống vẫn phải dễ hiểu và bảo trì.

</td>
</tr>
</table>

---

<div align="center">

## 06 · KINH NGHIỆM & LIÊN HỆ

</div>

<table>
<tr>
<td width="50%" align="center" valign="top">

### KINH NGHIỆM ROBOTICS

**Robocon Vietnam**  
Kinh nghiệm cấp quốc gia · 2024–2026

**Robot Truy Tìm Kho Báu 2025**  
🥇 Giải Nhất

**UNETI Robotic 2025**  
🥈 Giải Nhì

**RoboBall Challenge 2024**  
🥇 Giải Nhất

</td>
<td width="50%" align="center" valign="top">

### LIÊN HỆ

**Nguyễn Khắc Tùng Lâm**  
Kỹ sư Robot / Điều khiển & Tự động hoá

📧 **tunglam652004@gmail.com**

💻 [**github.com/Tunglam0605**](https://github.com/Tunglam0605)

<br/>

**Tùng Lâm Automation**  
`Build · Measure · Debug · Improve`

</td>
</tr>
</table>

---

<div align="center">

**Robotics · Embedded Realtime · ROS 2 · Machine Vision · System Integration**

</div>