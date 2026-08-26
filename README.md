# ⚡ Tùng Lâm Automation

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=230&text=T%C3%B9ng%20L%C3%A2m%20Automation&fontAlign=50&fontAlignY=35&desc=Robotics%20Engineer%20%7C%20Embedded%20Realtime%20%7C%20ROS%202%20%7C%20Machine%20Vision&descAlign=50&descAlignY=58&color=gradient" />
</p>

<p align="center">
  <a href="https://github.com/Tunglam0605">
    <img src="https://img.shields.io/badge/GitHub-Tunglam0605-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <img src="https://img.shields.io/badge/Robotics-System%20Engineering-0A66C2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Embedded-STM32%20%7C%20ESP32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" />
  <img src="https://img.shields.io/badge/ROS%202-Robot%20Integration-22314E?style=for-the-badge&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/Vision-OpenCV%20%7C%20YOLO-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
</p>

<p align="center">
  <b>Robotics Engineer | Control & Automation Engineer</b><br/>
  Building reliable robotic systems from MCU realtime control to ROS 2, perception and system integration.
</p>

---

## 👨‍💻 About Me

I'm **Nguyễn Khắc Tùng Lâm — Tùng Lâm Automation**, a Robotics and Control & Automation Engineer focused on building real-world robotic and automation systems.

My work covers the complete robotics stack:

- ⚙️ **Realtime embedded control** — STM32, ESP32, FreeRTOS, DMA, timers, watchdogs
- 🎯 **Motion control** — PID/PID anti-windup, fuzzy control, encoder + IMU feedback, motion profiles
- 🤖 **Robot software** — ROS 2, TF2, navigation, mission supervisors, controller arbitration
- 👁️ **Machine vision** — OpenCV, YOLO, AprilTag, RealSense, ROI and coordinate mapping
- 🌐 **System integration** — MCU ↔ SBC/IPC ↔ PC, UART, USB CDC, CAN, Ethernet, MQTT
- 🛡️ **Reliability engineering** — diagnostics, fail-safe behavior, health monitoring, bootloader and OTA

> **Architecture first. Measure everything. Make failures observable.**

---

## 🧩 System Architecture

```text
Camera / LiDAR / Industrial Sensors
                │
                ▼
      Perception & Localization
   YOLO · AprilTag · OpenCV · TF
                │
                ▼
        ROS 2 / SBC / IPC Layer
 Navigation · Mission · Supervisors
 Controllers · Diagnostics · Logging
                │
                ▼
      Communication / Middleware
 UART · USB CDC · CAN · Ethernet · MQTT
                │
                ▼
        STM32 Realtime Control
 FreeRTOS · DMA · PID · Odometry · IMU
 Motion Profile · Safety · Watchdog
                │
                ▼
      Motors / Encoders / Actuators
```

The main engineering goal is not just to make each module work independently, but to make the **whole system deterministic, observable, recoverable and maintainable**.

---

## 🛠 Core Engineering Areas

### ⚙️ Embedded & Realtime

`STM32 F1/F4/H7` · `ESP32/ESP32-S3` · `C/C++` · `FreeRTOS` · `HAL/LL` · `DMA` · `UART` · `USB CDC` · `CAN` · `ADC` · `Timers` · `Encoder` · `Flash/NVS` · `Watchdog` · `Bootloader/OTA`

### 🎯 Motion Control & Robotics

`PID` · `PID Anti-Windup` · `Fuzzy Control` · `Velocity/Position Control` · `Trapezoidal Profile` · `Mecanum IK/FK` · `Omni/Swerve` · `Odometry` · `Encoder + IMU Fusion` · `Robot Arm`

### 🤖 ROS 2 & High-Level Control

`ROS 2` · `TF2` · `Navigation` · `Mission Supervisor` · `Command Arbitration` · `MCU Bridge` · `State Machines` · `Diagnostics` · `PySide6 Tools`

### 👁️ Vision & Perception

`OpenCV` · `YOLO` · `AprilTag` · `Intel RealSense` · `ROI Processing` · `Multi-camera Monitoring` · `Pixel-to-World Mapping` · `Vision-based Control`

### 🌐 Industrial & IoT Integration

`Ethernet` · `Wi-Fi` · `MQTT` · `WebUI` · `Sensor Gateway` · `Remote Diagnostics` · `OTA` · `SICK Sensors` · `ToF Sensors`

---

## 🚀 Selected Public Projects

| Project | Engineering focus |
|---|---|
| [TungLamvsRoBo_2025](https://github.com/Tunglam0605/TungLamvsRoBo_2025) | Competition robot platform, motion control and system integration |
| [TungLamvsSwerveDriver](https://github.com/Tunglam0605/TungLamvsSwerveDriver) | Swerve-drive control and kinematics |
| [TungLamvsOmniSwerve](https://github.com/Tunglam0605/TungLamvsOmniSwerve) | Omni/swerve mobile robot architecture |
| [Ros2---Robot](https://github.com/Tunglam0605/Ros2---Robot) | ROS 2 robot integration and navigation |
| [TungLamvsSTM32H745I-Discovery](https://github.com/Tunglam0605/TungLamvsSTM32H745I-Discovery) | STM32H7 high-performance embedded development |
| [TungLamvsPosition-STM32F1-USB](https://github.com/Tunglam0605/TungLamvsPosition-STM32F1-USB) | Position control with STM32F1 and USB communication |
| [TungLamvsSickDT50](https://github.com/Tunglam0605/TungLamvsSickDT50) | Industrial SICK DT50 sensor integration |
| [TungLamvsRobotHand](https://github.com/Tunglam0605/TungLamvsRobotHand) | Robotic arm / actuator control |

> Some production-oriented robotics, gateway, OTA and machine-vision projects are maintained in private repositories.

---

## 🔬 Current Engineering Focus

```text
Realtime Control
      +
Robustness
      +
Observability
      +
Modularity
      +
System Integration
```

Current areas of development include:

- Autonomous and mecanum mobile robots
- ROS 2 + STM32 distributed control architectures
- Vision-based control and multi-camera monitoring
- Industrial sensor gateways
- ESP32 WebUI / Ethernet / MQTT systems
- Embedded bootloader and OTA architectures
- Long-running systems with diagnostics and fault recovery

---

## 🧰 Technology Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,python,linux,git,github,vscode,qt,opencv&perline=9" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STM32-Realtime%20Embedded-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" />
  <img src="https://img.shields.io/badge/ESP32-IoT%20%26%20Gateway-E7352C?style=flat-square&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/FreeRTOS-RTOS-00979D?style=flat-square" />
  <img src="https://img.shields.io/badge/ROS%202-Robotics-22314E?style=flat-square&logo=ros&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Machine%20Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
</p>

---

## 🏆 Robotics Experience & Achievements

- 🤖 **Robocon Vietnam** — national finals participation across multiple seasons
- 🏆 **Robot Truy Tìm Kho Báu 2025** — First Prize
- 🥈 **UNETI Robotic 2025** — Second Prize
- 🥇 **RoboBall Challenge 2024** — First Prize
- 🥈 **Robot Gắp Vật 2024** — Second Prize
- 🎯 **Robot Ném Bóng Pickleball 2024** — Impressive Design Award
- ⛳ **Robot Đánh Golf 2023** — Innovative Solution Award
- 👨‍🏫 Technical mentoring and robotics team support

---

## 🧠 Engineering Principles

**Deterministic** — realtime components should execute predictably.  
**Observable** — failures should be explainable through telemetry, logs and health states.  
**Fail-safe** — communication loss, sensor faults and invalid states need defined behavior.  
**Modular** — firmware and software modules should have clear responsibilities and interfaces.  
**Maintainable** — the system should still be understandable months after deployment.

---

## 📊 GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Tunglam0605&show_icons=true&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tunglam0605&layout=compact&hide_border=true" />
</p>

---

## 📫 Contact

**Nguyễn Khắc Tùng Lâm**  
Robotics / Control & Automation Engineer

📧 **Email:** tunglam652004@gmail.com  
💻 **GitHub:** [github.com/Tunglam0605](https://github.com/Tunglam0605)

---

<p align="center">
  <b>⚡ Tùng Lâm Automation</b><br/>
  <i>Build. Measure. Debug. Improve.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=gradient" />
</p>
