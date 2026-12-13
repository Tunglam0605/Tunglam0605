<div align="center">

<img src="https://github.com/Tunglam0605.png" width="112" alt="Tùng Lâm Automation" />

# Nguyễn Khắc Tùng Lâm

**TÙNG LÂM AUTOMATION**

### Robotics & Embedded Systems Engineer

Real-time firmware · Industrial automation · ROS 2 · Machine vision

*From microcontroller-level control to complete robotic systems.*

[![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)](https://www.st.com/stm32)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-24734C?style=flat-square)
![Zephyr](https://img.shields.io/badge/Zephyr_RTOS-6554C0?style=flat-square)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)

[English](./README.md) · [Tiếng Việt](./README_VI.md) · [Email](mailto:tunglam652004@gmail.com) · [Repositories](https://github.com/Tunglam0605?tab=repositories)

</div>

---

## 01 / About me

I am a Control & Automation Engineer focused on building real robotic systems: embedded firmware, motion control, industrial communication, perception and system integration.

I graduated from the University of Economics – Technology for Industries (UNETI) in 2026 and am continuing postgraduate studies in Control & Automation Engineering.

My engineering philosophy is simple: **architecture first, clear ownership, deterministic execution, and validation on real hardware.** I aim to build systems that remain understandable, testable and maintainable as they grow.

| Core engineering focus | What I work on |
| :--- | :--- |
| **Real-time embedded systems** | STM32 F1/F4/H7, ESP32, FreeRTOS, Zephyr, task scheduling, DMA, watchdogs and firmware lifecycle |
| **Robotics & motion control** | Mecanum, omni and swerve platforms, PID/Fuzzy PID, kinematics, odometry, encoders and IMUs |
| **Robot software & perception** | ROS 2, micro-ROS, Nav2, OpenCV, YOLO, AprilTag and depth cameras |
| **Industrial integration** | CAN/CANopen, RS485, Modbus, UART, USB CDC, Ethernet, MQTT, diagnostics and OTA |
| **Engineering automation** | AI-assisted development, remote workstation orchestration, reusable tooling and verification workflows |

## 02 / How I design firmware

A reference architecture for my real-time robot projects. The actual task rates, IPC mechanisms and safety boundaries depend on hardware and application requirements.

```mermaid
flowchart TD
    HOST["PC / SBC / ROS 2 / HMI"] <-->|Commands and telemetry| GW["Gateway / Protocol"]
    GW <-->|Validated commands / state| LC["Logic Center - State and arbitration"]
    SENSOR["Sensor acquisition"] --> LC
    LC -->|Authorized setpoints| CTRL["Real-time Control - PID / Kinematics"]
    SENSOR -->|Measurement feedback| CTRL
    CTRL --> BSP["BSP / Drivers / HAL"]
    BSP --> HW["Actuators and hardware"]
    HW --> SENSOR
    SAFE["Independent safety interlocks / timeouts"] --> CTRL
    SAFE --> HW
    LC -->|State snapshot| DIAG["Diagnostics / Services"]
```

| Principle | Engineering intent |
| :--- | :--- |
| Architecture first | Define timing, resources, interfaces and failure modes before implementation. |
| Single responsibility & ownership | Keep business decisions, control execution, communication and hardware access separate. |
| Real-time by design | Separate deterministic control from blocking communication and services; use 1 kHz control tasks where justified. |
| Safety by design | Validate commands, enforce timeouts and retain independent safety paths where required. |
| Hardware independence | Keep application logic portable across board and MCU implementations. |
| SOLID, not over-engineered | Use abstractions when they reduce coupling or improve verification. |
| Evidence before release | Build, test, measure, review and validate the actual system before claiming readiness. |

## 03 / Featured public projects

### Robotics & embedded control

| Repository | Engineering focus |
| :--- | :--- |
| [**STM32-micro-ROS**](https://github.com/Tunglam0605/STM32-micro-ROS) | STM32F407 + FreeRTOS + ROS 2 research firmware with an independent 1 kHz task; hardware qualification remains ongoing. |
| [**TungLam-OmniMecanum-4WD**](https://github.com/Tunglam0605/TungLam-OmniMecanum-4WD) | Reusable Arduino Mega library for four-wheel mecanum and omni robot bases. |
| [**TungLam-FuzzyPID**](https://github.com/Tunglam0605/TungLam-FuzzyPID) | Hardware-independent PID and fuzzy gain scheduling library, with filtering and anti-windup. |
| [**TungLamvsSwerveDriver**](https://github.com/Tunglam0605/TungLamvsSwerveDriver) | Swerve-drive control, kinematics and drivetrain integration. |
| [**Ros2---Robot**](https://github.com/Tunglam0605/Ros2---Robot) | ROS 2 robot integration, navigation and higher-level control. |
| [**TungLamvsRoBo_2025**](https://github.com/Tunglam0605/TungLamvsRoBo_2025) | Competition robotics, motion control and mechanism integration. |

### Engineering tools & automation

| Repository | Engineering focus |
| :--- | :--- |
| [**Remote Workstation MCP**](https://github.com/Tunglam0605/remote-workstation-mcp) | Policy-controlled remote engineering workstation platform, diagnostics and structured workflows. |
| [**Engineering Agent Stack**](https://github.com/Tunglam0605/engineering-agent-stack) | AI engineering orchestration with focused roles, bounded writes and independent verification. |
| [**TungLam-DriverPID-UART**](https://github.com/Tunglam0605/TungLam-DriverPID-UART) | Reusable UART motor-control interface library. |
| [**TungLamvsSickDT50**](https://github.com/Tunglam0605/TungLamvsSickDT50) | Industrial distance-sensor integration. |

> Other work includes industrial mobile robot firmware, RTOS migration, embedded IoT and system integration. Private and company-related implementations are intentionally not linked or disclosed here.

## 04 / Technical toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=c,cpp,python,linux,git,github,vscode,qt,opencv,docker&perline=10" alt="C, C++, Python, Linux, Git, GitHub, VS Code, Qt, OpenCV, Docker" />

</div>

| Layer | Technologies |
| :--- | :--- |
| MCU & SBC | STM32 F1/F4/H7 · ESP32/S3 · Raspberry Pi · Jetson |
| Firmware & RTOS | STM32 HAL / SPL · FreeRTOS · Zephyr · ESP-IDF · CMSIS |
| Control | PID · Fuzzy PID · motion profiles · kinematics · odometry |
| Robotics & vision | ROS 2 · micro-ROS · Nav2 · TF2 · OpenCV · YOLO · AprilTag |
| Connectivity | CAN/CANopen · UART · SPI · I2C · RS485 · Modbus · MQTT · USB CDC |
| Development & validation | Keil MDK · STM32CubeMX · CMake · West · Git · GDB · OpenOCD · ST-Link |

## 05 / Current engineering direction

- Develop reusable embedded control architectures for mobile robots.
- Deepen Zephyr-native driver, kernel and Devicetree integration.
- Bridge deterministic MCU control with ROS 2 and micro-ROS.
- Strengthen regression testing, hardware-in-the-loop validation and measurable real-time performance.
- Build AI-assisted engineering tools with explicit ownership, reproducibility and verification.

## 06 / Education & robotics journey

| Milestone | Experience |
| :--- | :--- |
| **2026 – present** | Postgraduate studies in Control & Automation Engineering, UNETI |
| **2022 – 2026** | Undergraduate degree in Control & Automation Engineering, UNETI |
| **2025 – 2026** | Toyota Scholarship |
| **2024 – 2026** | Robocon Vietnam — national-level competition experience; team leader in 2026 |
| **2025** | Robot Treasure Hunt — First Prize; UNETI Robotic Contest — Second Prize |
| **2024** | RoboBall — First Prize; Robot Pick & Place — Second Prize; Pickleball Robot — Impressive Design Award |

Robotics team development, technical mentoring and hands-on hardware integration are important parts of my engineering journey.

---

<div align="center">

### Architecture before code. Evidence before claims.

Build the whole system. Verify every layer. Keep improving.

**Tùng Lâm Automation** · Vietnam · [Get in touch](mailto:tunglam652004@gmail.com)

</div>
