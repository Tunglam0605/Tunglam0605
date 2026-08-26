# ⚡ Tùng Lâm Automation

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=225&text=T%C3%B9ng%20L%C3%A2m%20Automation&fontAlign=50&fontAlignY=35&desc=Robotics%20Engineer%20%7C%20Realtime%20Embedded%20%7C%20ROS%202%20%7C%20Machine%20Vision&descAlign=50&descAlignY=58&color=0:00C6FF,50:3B82F6,100:8B5CF6" />

### Robotics Engineer · Control & Automation Engineer

**From deterministic MCU control to ROS 2, perception, diagnostics and complete robot integration.**

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/English-README-2563EB?style=for-the-badge" /></a>
  <a href="./README_VI.md"><img src="https://img.shields.io/badge/Ti%E1%BA%BFng%20Vi%E1%BB%87t-README-14B8A6?style=for-the-badge" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/STM32-Realtime%20Control-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" />
  <img src="https://img.shields.io/badge/ROS%202-System%20Integration-22314E?style=for-the-badge&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/Vision-YOLO%20%7C%20AprilTag-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ESP32-Gateway%20%7C%20OTA-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
</p>

</div>

---

## 👨‍💻 Engineer Profile

I'm **Nguyễn Khắc Tùng Lâm**, a **Robotics / Control & Automation Engineer** building real-world robotic and automation systems across the full stack:

- ⚙️ **Realtime embedded control** — STM32, ESP32, FreeRTOS, DMA, timers, watchdogs
- 🎯 **Motion control** — PID/PIDAW, fuzzy control, encoder + IMU feedback, motion profiles
- 🤖 **ROS 2 systems** — TF2, navigation, supervisors, controller arbitration, MCU bridges
- 👁️ **Machine vision** — OpenCV, YOLO, AprilTag, RealSense, ROI and coordinate mapping
- 🌐 **System integration** — MCU ↔ SBC/IPC ↔ PC, UART, USB CDC, CAN, Ethernet, MQTT
- 🛡️ **Reliability** — diagnostics, fail-safe behavior, health monitoring, bootloader and OTA

> **Architecture first. Measure everything. Make failures observable.**

---

## 🧩 System Architecture

```mermaid
flowchart LR
    A[Perception & Sensors<br/>Camera · LiDAR · AprilTag · YOLO] --> B[ROS 2 / SBC / IPC<br/>TF · Navigation · Diagnostics]
    B --> C[Mission & Supervisory Control<br/>FSM · Arbitration · Planning]
    C --> D[Communication Layer<br/>UART · USB CDC · CAN · Ethernet · MQTT]
    D --> E[STM32 Realtime Control<br/>FreeRTOS · DMA · PID · Odometry]
    E --> F[Motors · Encoders · Actuators · Mechanisms]
```

The engineering target is not only to make each module work, but to make the **complete system deterministic, observable, recoverable and maintainable**.

---

## 🛠 Core Engineering Areas

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ Embedded & Realtime

`STM32 F1/F4/H7`  
`ESP32 / ESP32-S3`  
`C / C++` · `FreeRTOS`  
`DMA` · `UART` · `USB CDC` · `CAN`  
`ADC` · `Timers` · `Encoders`  
`Flash / NVS` · `Watchdog`  
`Bootloader` · `OTA`

</td>
<td width="50%" valign="top">

### 🎯 Motion & Robotics

`PID / PID Anti-Windup`  
`Fuzzy Control`  
`Velocity / Position Control`  
`Trapezoidal / Triangular Profile`  
`Mecanum IK / FK`  
`Omni / Swerve` · `Odometry`  
`Encoder + IMU Fusion` · `Robot Arm`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 ROS 2 & Integration

`ROS 2` · `TF2`  
`Navigation`  
`Mission Supervisor`  
`Command Arbitration`  
`MCU Bridge` · `State Machines`  
`Diagnostics` · `Health Monitoring`  
`PySide6 Engineering Tools`

</td>
<td width="50%" valign="top">

### 👁️ Vision & Industrial Sensing

`OpenCV` · `YOLO` · `AprilTag`  
`Intel RealSense`  
`ROI Processing`  
`Pixel-to-World Mapping`  
`Multi-camera Monitoring`  
`SICK / ToF Sensors`  
`Vision-based Control`

</td>
</tr>
</table>

---

## 🚀 Selected Public Projects

| Project | Engineering focus |
|---|---|
| [**TungLamvsRoBo_2025**](https://github.com/Tunglam0605/TungLamvsRoBo_2025) | Competition robot platform, motion control and system integration |
| [**TungLamvsSwerveDriver**](https://github.com/Tunglam0605/TungLamvsSwerveDriver) | Swerve-drive control, kinematics and embedded integration |
| [**TungLamvsOmniSwerve**](https://github.com/Tunglam0605/TungLamvsOmniSwerve) | Omni / swerve mobile robot architecture |
| [**Ros2---Robot**](https://github.com/Tunglam0605/Ros2---Robot) | ROS 2 robot integration and navigation |
| [**TungLamvsSTM32H745I-Discovery**](https://github.com/Tunglam0605/TungLamvsSTM32H745I-Discovery) | STM32H7 high-performance embedded development |
| [**TungLamvsSickDT50**](https://github.com/Tunglam0605/TungLamvsSickDT50) | Industrial SICK DT50 sensor integration |

### 🔒 Production-oriented work

Some active engineering work is maintained in private repositories, including:

`AprilTag warehouse monitoring` · `ESP32 industrial gateways` · `OTA/WebUI systems` · `STM32 bootloaders` · `robot integration platforms`

---

## 🔬 Current Engineering Focus

<div align="center">

**Realtime** → **Robustness** → **Observability** → **Modularity** → **System Integration**

</div>

- Autonomous / mecanum mobile robots
- ROS 2 + STM32 distributed architectures
- Vision-based control and multi-camera monitoring
- Industrial sensor and MQTT gateways
- ESP32 Ethernet / Wi-Fi / WebUI / OTA systems
- Embedded bootloader and firmware-update architectures
- Long-running systems with diagnostics and fault recovery

---

## 🧠 Engineering Principles

| Principle | What it means in practice |
|---|---|
| **Deterministic** | Realtime execution should be predictable and bounded |
| **Observable** | Logs, telemetry and health states must explain failures |
| **Fail-safe** | Communication loss and invalid states need defined behavior |
| **Modular** | Modules own clear responsibilities and interfaces |
| **Maintainable** | The system should remain understandable months after deployment |

---

## 🧰 Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,python,linux,git,github,vscode,qt,opencv&perline=9" />

<br/>

<img src="https://img.shields.io/badge/STM32-HAL%20%7C%20DMA%20%7C%20Timers-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
<img src="https://img.shields.io/badge/ESP32-IoT%20%7C%20Gateway-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/FreeRTOS-Realtime-00979D?style=flat-square" />
<img src="https://img.shields.io/badge/ROS%202-Robotics-22314E?style=flat-square&logo=ros&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-Machine%20Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-Integration-660066?style=flat-square&logo=mqtt&logoColor=white" />

</div>

---

## 🏆 Robotics Experience & Achievements

- 🤖 **Robocon Vietnam** — national-level competition experience across 2024–2026
- 🏆 **Robot Truy Tìm Kho Báu 2025** — First Prize
- 🥈 **UNETI Robotic 2025** — Second Prize
- 🥇 **RoboBall Challenge 2024** — First Prize
- 🥈 **Robot Gắp Vật 2024** — Second Prize
- 🎯 **Robot Ném Bóng Pickleball 2024** — Impressive Design Award
- ⛳ **Robot Đánh Golf 2023** — Innovative Solution Award
- 👨‍🏫 Technical mentoring and robotics team support

---

## 📊 GitHub

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Tunglam0605&show_icons=true&hide_border=true&rank_icon=github" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tunglam0605&layout=compact&hide_border=true" height="165" />

</div>

---

## 📫 Contact

<div align="center">

**Nguyễn Khắc Tùng Lâm**  
Robotics / Control & Automation Engineer

📧 **tunglam652004@gmail.com**  
💻 [**github.com/Tunglam0605**](https://github.com/Tunglam0605)

<br/>

### ⚡ Tùng Lâm Automation

**Build. Measure. Debug. Improve.**

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:8B5CF6,50:3B82F6,100:00C6FF" />

</div>
