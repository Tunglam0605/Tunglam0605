<div align="center">

<img src="./assets/profile-banner.svg" width="100%" alt="Nguyễn Khắc Tùng Lâm — Robotics & Embedded Systems Engineer" />

<br />

[![Email](https://img.shields.io/badge/EMAIL-25364B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tunglam652004@gmail.com)
[![GitHub](https://img.shields.io/badge/PROJECTS-25364B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tunglam0605?tab=repositories)

[English](./README.md) &nbsp;·&nbsp; [Tiếng Việt](./README_VI.md)

</div>

## Engineering real systems

I build robotic systems across firmware, motion control, perception and industrial communication — connecting microcontrollers, SBCs and higher-level robot software into a complete system.

**Control & Automation Engineer** · UNETI graduate (2026) · Currently pursuing postgraduate studies.

<table>
<tr>
<td width="50%" valign="top"><h3>01 · Embedded & Real-time</h3>STM32 F1/F4/H7 · ESP32 · FreeRTOS · Zephyr<br />Task design, DMA, IPC, watchdogs, bootloaders and OTA.</td>
<td width="50%" valign="top"><h3>02 · Robotics & Control</h3>Mecanum · Omni · Swerve · PID / Fuzzy PID<br />Kinematics, motion profiles, encoder / IMU feedback and odometry.</td>
</tr>
<tr>
<td valign="top"><h3>03 · ROS 2 & Perception</h3>ROS 2 · micro-ROS · OpenCV · YOLO · AprilTag<br />Navigation, sensor integration and robot software.</td>
<td valign="top"><h3>04 · Industrial Integration</h3>CANopen · RS485 · Modbus · MQTT · Ethernet<br />System interfaces, diagnostics and firmware lifecycle.</td>
</tr>
</table>

## Selected work

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/STM32-micro-ROS">Real-time MCU × ROS 2</a></h3>
<p>STM32F407 research firmware with an independent 1 kHz task. Hardware qualification ongoing.</p>
<sub><b>STM32 · FreeRTOS · ROS 2</b></sub><br />
<a href="https://github.com/Tunglam0605/STM32-micro-ROS">Explore repository &rarr;</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/TungLam-FuzzyPID">Reusable control algorithms</a></h3>
<p>Hardware-independent PID and fuzzy gain scheduling, with filtering and anti-windup.</p>
<sub><b>C/C++ · Control</b></sub><br />
<a href="https://github.com/Tunglam0605/TungLam-FuzzyPID">Explore repository &rarr;</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/TungLam-OmniMecanum-4WD">Mobile robot foundations</a></h3>
<p>Reusable mecanum / omni four-wheel control library for Arduino Mega.</p>
<sub><b>Kinematics · Arduino</b></sub><br />
<a href="https://github.com/Tunglam0605/TungLam-OmniMecanum-4WD">Explore repository &rarr;</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/Ros2---Robot">Robot software integration</a></h3>
<p>ROS 2 navigation and integration of high-level robot control.</p>
<sub><b>ROS 2 · Navigation</b></sub><br />
<a href="https://github.com/Tunglam0605/Ros2---Robot">Explore repository &rarr;</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/remote-workstation-mcp">Remote Workstation MCP</a></h3>
<p>Policy-controlled engineering workstations, diagnostics and structured workflows.</p>
<sub><b>MCP · Engineering Tools</b></sub><br />
<a href="https://github.com/Tunglam0605/remote-workstation-mcp">Explore repository &rarr;</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Tunglam0605/engineering-agent-stack">Engineering Agent Stack</a></h3>
<p>AI engineering orchestration with bounded writes and independent verification.</p>
<sub><b>AI Agents · Automation</b></sub><br />
<a href="https://github.com/Tunglam0605/engineering-agent-stack">Explore repository &rarr;</a>
</td>
</tr>
</table>

[Explore all repositories →](https://github.com/Tunglam0605?tab=repositories)

Industrial robot firmware, RTOS migration and private integrations are described only at a high level; internal implementations remain private.

## How I engineer

<img src="./assets/firmware-architecture.svg" width="100%" alt="Reference architecture: host, gateway, logic center, control, BSP; sensor feedback and independent safety paths." />

> **Architecture first. Clear ownership. Real hardware validation.**

- **Design before implementation:** define interfaces, timing, memory constraints and failure modes.
- **Centralize decisions, distribute execution:** logic owns state; control owns actuation; drivers own hardware access.
- **Keep real-time paths deterministic:** isolate blocking work and use 1 kHz control tasks where justified.
- **SOLID, not over-engineered:** prefer clear responsibilities, portable modules and bounded interfaces.
- **Evidence before release:** build, measure, test and validate on hardware; design independent safety paths where required.

The diagram is a reference pattern, not a universal architecture. Task rates and safety mechanisms depend on the application.

## Technology stack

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

## Journey & milestones

**2026 – present** · Postgraduate studies, Control & Automation Engineering — UNETI  
**2022 – 2026** · Control & Automation Engineering degree — UNETI  
**2025 – 2026** · Toyota Scholarship  
**2024 – 2026** · Robocon Vietnam — national-level competition experience; team leader in 2026  

<details>
<summary><b>Robotics awards & mentoring</b></summary>

- Robot Treasure Hunt 2025 — First Prize.
- UNETI Robotic Contest 2025 — Second Prize.
- RoboBall Challenge 2024 — First Prize.
- Robot Pick & Place 2024 — Second Prize.
- Pickleball Robot 2024 — Impressive Design Award.
- Robotics team development and technical mentoring.

</details>

**Currently exploring:** Zephyr-native firmware architecture, reusable robot control platforms, micro-ROS integration, automated regression and hardware-in-the-loop testing, and AI-assisted engineering workflows.

---

<div align="center">

**TÙNG LÂM AUTOMATION**

*Build the whole system. Verify every layer. Keep improving.*

Vietnam · [Get in touch](mailto:tunglam652004@gmail.com)

</div>
