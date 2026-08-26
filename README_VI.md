<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&text=T%C3%B9ng%20L%C3%A2m%20Automation&fontAlign=50&fontAlignY=34&fontSize=48&desc=K%E1%BB%B9%20s%C6%B0%20Robot%20%C2%B7%20Embedded%20Realtime%20%C2%B7%20ROS%202%20%C2%B7%20Th%E1%BB%8B%20gi%C3%A1c%20m%C3%A1y&descAlign=50&descAlignY=58&color=0:22D3EE,50:3B82F6,100:8B5CF6" />

### Kỹ sư Robot · Kỹ sư Điều khiển & Tự động hoá

**Xây dựng hệ robot hoàn chỉnh — từ điều khiển MCU realtime đến ROS 2, perception, diagnostics và tích hợp thực tế.**

<a href="./README.md"><img src="https://img.shields.io/badge/EN-English-2563EB?style=flat-square" /></a>
<a href="./README_VI.md"><img src="https://img.shields.io/badge/VI-Ti%E1%BA%BFng%20Vi%E1%BB%87t-14B8A6?style=flat-square" /></a>

<br/><br/>

<img src="https://img.shields.io/badge/STM32-Realtime-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
<img src="https://img.shields.io/badge/ROS%202-Integration-22314E?style=flat-square&logo=ros&logoColor=white" />
<img src="https://img.shields.io/badge/Vision-YOLO%20%C2%B7%20AprilTag-7C3AED?style=flat-square" />
<img src="https://img.shields.io/badge/ESP32-Gateway%20%C2%B7%20OTA-E7352C?style=flat-square&logo=espressif&logoColor=white" />

</div>

---

## 👨‍💻 Hồ sơ kỹ sư

<div align="center">

**Nguyễn Khắc Tùng Lâm — Tùng Lâm Automation**

Kỹ sư Robot / Điều khiển & Tự động hoá, tập trung vào **realtime control, system integration, reliability và kiến trúc robot dễ bảo trì**.

> **Kiến trúc trước · Đo đạc đầy đủ · Biến lỗi thành thứ có thể quan sát được**

</div>

---

## 🧩 Kiến trúc hệ thống

<div align="center">
  <img src="./assets/system-stack.svg" width="100%" alt="Kiến trúc hệ thống robot" />
</div>

---

## 🛠 Các mảng kỹ thuật

<table>
<tr>
<td width="50%" align="center" valign="top">

<h3>⚙️ Embedded & Realtime</h3>

<code>STM32 F1/F4/H7</code> · <code>ESP32/S3</code><br/>
<code>C/C++</code> · <code>FreeRTOS</code><br/>
<code>DMA</code> · <code>UART</code> · <code>USB CDC</code> · <code>CAN</code><br/>
<code>ADC</code> · <code>Timer</code> · <code>Encoder</code><br/>
<code>Watchdog</code> · <code>Bootloader</code> · <code>OTA</code>

</td>
<td width="50%" align="center" valign="top">

<h3>🎯 Điều khiển & Chuyển động</h3>

<code>PID / PIDAW</code> · <code>Fuzzy</code><br/>
<code>Velocity / Position</code><br/>
<code>Motion Profile</code> · <code>Odometry</code><br/>
<code>Mecanum IK/FK</code> · <code>Omni/Swerve</code><br/>
<code>Encoder + IMU</code> · <code>Robot Arm</code>

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

<h3>🤖 ROS 2 & Integration</h3>

<code>ROS 2</code> · <code>TF2</code> · <code>Nav2</code><br/>
<code>Mission Supervisor</code><br/>
<code>Command Arbitration</code> · <code>FSM</code><br/>
<code>MCU Bridge</code> · <code>Diagnostics</code><br/>
<code>PySide6 Engineering Tools</code>

</td>
<td width="50%" align="center" valign="top">

<h3>👁️ Vision & Cảm biến công nghiệp</h3>

<code>OpenCV</code> · <code>YOLO</code> · <code>AprilTag</code><br/>
<code>Intel RealSense</code> · <code>ROI</code><br/>
<code>Pixel → World Mapping</code><br/>
<code>Multi-camera Monitoring</code><br/>
<code>SICK / ToF Sensors</code>

</td>
</tr>
</table>

---

## 🚀 Dự án kỹ thuật tiêu biểu

<table>
<tr>
<td width="50%" align="center" valign="top">

### 🏎️ [TungLamvsRoBo_2025](https://github.com/Tunglam0605/TungLamvsRoBo_2025)
Nền tảng robot thi đấu<br/>
<sub>Motion control · cơ cấu · tích hợp hệ thống</sub>

</td>
<td width="50%" align="center" valign="top">

### 🛞 [TungLamvsSwerveDriver](https://github.com/Tunglam0605/TungLamvsSwerveDriver)
Hệ điều khiển swerve-drive<br/>
<sub>Kinematics · embedded control · drivetrain integration</sub>

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

### 🧭 [TungLamvsOmniSwerve](https://github.com/Tunglam0605/TungLamvsOmniSwerve)
Kiến trúc robot di động<br/>
<sub>Omni / swerve · motion experiments · control</sub>

</td>
<td width="50%" align="center" valign="top">

### 🤖 [Ros2---Robot](https://github.com/Tunglam0605/Ros2---Robot)
Workspace robot ROS 2<br/>
<sub>Navigation · integration · high-level control</sub>

</td>
</tr>
<tr>
<td width="50%" align="center" valign="top">

### ⚡ [TungLamvsSTM32H745I-Discovery](https://github.com/Tunglam0605/TungLamvsSTM32H745I-Discovery)
Embedded hiệu năng cao<br/>
<sub>STM32H7 · realtime firmware · hardware bring-up</sub>

</td>
<td width="50%" align="center" valign="top">

### 📡 [TungLamvsSickDT50](https://github.com/Tunglam0605/TungLamvsSickDT50)
Tích hợp cảm biến công nghiệp<br/>
<sub>SICK DT50 · signal handling · automation interface</sub>

</td>
</tr>
</table>

<div align="center">

### 🔒 Hệ thống hướng production

`AprilTag Warehouse Monitoring` · `ESP32 Industrial Gateway` · `Callbox OTA/WebUI` · `STM32 Bootloader` · `Robot Integration Platforms`

<sub>Các hệ thống đang hoạt động được duy trì trong repo private.</sub>

</div>

---

## 🔬 Trọng tâm hiện tại

<div align="center">

<img src="https://img.shields.io/badge/01-Realtime-0891B2?style=for-the-badge" />
<img src="https://img.shields.io/badge/02-Robustness-2563EB?style=for-the-badge" />
<img src="https://img.shields.io/badge/03-Observability-4F46E5?style=for-the-badge" />
<img src="https://img.shields.io/badge/04-Modularity-7C3AED?style=for-the-badge" />
<img src="https://img.shields.io/badge/05-Integration-A855F7?style=for-the-badge" />

<br/><br/>

Robot di động tự hành · ROS 2 + STM32 distributed control · Vision-based control<br/>
Industrial gateway · Multi-camera monitoring · Bootloader / OTA · Fault recovery

</div>

---

## 🧠 Nguyên tắc kỹ thuật

<table>
<tr>
<td width="33%" align="center"><b>Deterministic</b><br/><sub>Realtime có tính xác định</sub></td>
<td width="34%" align="center"><b>Observable</b><br/><sub>Log, telemetry, health state</sub></td>
<td width="33%" align="center"><b>Fail-safe</b><br/><sub>Hành vi rõ ràng khi có lỗi</sub></td>
</tr>
<tr>
<td width="33%" align="center"><b>Modular</b><br/><sub>Trách nhiệm và interface rõ</sub></td>
<td width="34%" align="center"><b>Maintainable</b><br/><sub>Dễ hiểu sau nhiều tháng</sub></td>
<td width="33%" align="center"><b>Measured</b><br/><sub>Quyết định dựa trên dữ liệu</sub></td>
</tr>
</table>

---

## 🧰 Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,python,linux,git,github,vscode,qt,opencv&perline=9" />

<br/><br/>

<img src="https://img.shields.io/badge/STM32-HAL%20%C2%B7%20DMA%20%C2%B7%20Timers-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
<img src="https://img.shields.io/badge/ESP32-IoT%20%C2%B7%20Gateway-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/FreeRTOS-Realtime-00979D?style=flat-square" />
<img src="https://img.shields.io/badge/ROS%202-Robotics-22314E?style=flat-square&logo=ros&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-Integration-660066?style=flat-square&logo=mqtt&logoColor=white" />

</div>

---

## 🏆 Kinh nghiệm Robotics

<table>
<tr>
<td width="50%" align="center"><b>Robocon Vietnam</b><br/><sub>Kinh nghiệm cấp quốc gia · 2024–2026</sub></td>
<td width="50%" align="center"><b>Robot Truy Tìm Kho Báu 2025</b><br/><sub>🥇 Giải Nhất</sub></td>
</tr>
<tr>
<td width="50%" align="center"><b>UNETI Robotic 2025</b><br/><sub>🥈 Giải Nhì</sub></td>
<td width="50%" align="center"><b>RoboBall Challenge 2024</b><br/><sub>🥇 Giải Nhất</sub></td>
</tr>
</table>

<div align="center">
<sub>Ngoài ra: Robot Gắp Vật · Robot Pickleball · Robot Golf · Hỗ trợ kỹ thuật & mentoring đội nhóm</sub>
</div>

---

<div align="center">

## 📫 Liên hệ

### Nguyễn Khắc Tùng Lâm
**Kỹ sư Robot / Điều khiển & Tự động hoá**

📧 **tunglam652004@gmail.com**  
💻 [**github.com/Tunglam0605**](https://github.com/Tunglam0605)

<br/>

### ⚡ Tùng Lâm Automation
**Build · Measure · Debug · Improve**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:8B5CF6,50:3B82F6,100:22D3EE" />

</div>