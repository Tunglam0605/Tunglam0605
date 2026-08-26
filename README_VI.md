# ⚡ Tùng Lâm Automation

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=225&text=T%C3%B9ng%20L%C3%A2m%20Automation&fontAlign=50&fontAlignY=35&desc=K%E1%BB%B9%20s%C6%B0%20Robot%20%7C%20Embedded%20Realtime%20%7C%20ROS%202%20%7C%20Th%E1%BB%8B%20gi%C3%A1c%20m%C3%A1y&descAlign=50&descAlignY=58&color=0:00C6FF,50:3B82F6,100:8B5CF6" />

### Kỹ sư Robot · Kỹ sư Điều khiển & Tự động hoá

**Từ điều khiển MCU realtime đến ROS 2, perception, diagnostics và tích hợp robot hoàn chỉnh.**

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

## 👨‍💻 Hồ sơ kỹ sư

Mình là **Nguyễn Khắc Tùng Lâm**, một **Kỹ sư Robot / Điều khiển & Tự động hoá** tập trung xây dựng các hệ robot và automation thực tế trên toàn bộ stack:

- ⚙️ **Điều khiển nhúng realtime** — STM32, ESP32, FreeRTOS, DMA, timer, watchdog
- 🎯 **Điều khiển chuyển động** — PID/PIDAW, fuzzy control, encoder + IMU, motion profile
- 🤖 **Hệ thống ROS 2** — TF2, navigation, supervisor, controller arbitration, MCU bridge
- 👁️ **Thị giác máy** — OpenCV, YOLO, AprilTag, RealSense, ROI và mapping toạ độ
- 🌐 **Tích hợp hệ thống** — MCU ↔ SBC/IPC ↔ PC, UART, USB CDC, CAN, Ethernet, MQTT
- 🛡️ **Độ tin cậy** — diagnostics, fail-safe, health monitoring, bootloader và OTA

> **Kiến trúc trước. Đo đạc đầy đủ. Biến lỗi thành thứ có thể quan sát được.**

---

## 🧩 Kiến trúc hệ thống

```mermaid
flowchart LR
    A[Perception & Cảm biến<br/>Camera · LiDAR · AprilTag · YOLO] --> B[ROS 2 / SBC / IPC<br/>TF · Navigation · Diagnostics]
    B --> C[Mission & Supervisory Control<br/>FSM · Arbitration · Planning]
    C --> D[Tầng truyền thông<br/>UART · USB CDC · CAN · Ethernet · MQTT]
    D --> E[STM32 Realtime Control<br/>FreeRTOS · DMA · PID · Odometry]
    E --> F[Motor · Encoder · Cơ cấu chấp hành]
```

Mục tiêu kỹ thuật không chỉ là làm từng module chạy được, mà là làm cho **toàn bộ hệ thống có tính xác định, quan sát được, phục hồi được và dễ bảo trì**.

---

## 🛠 Các mảng kỹ thuật chính

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ Embedded & Realtime

`STM32 F1/F4/H7`  
`ESP32 / ESP32-S3`  
`C / C++` · `FreeRTOS`  
`DMA` · `UART` · `USB CDC` · `CAN`  
`ADC` · `Timer` · `Encoder`  
`Flash / NVS` · `Watchdog`  
`Bootloader` · `OTA`

</td>
<td width="50%" valign="top">

### 🎯 Điều khiển & Robotics

`PID / PID Anti-Windup`  
`Fuzzy Control`  
`Điều khiển tốc độ / vị trí`  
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
`MCU Bridge` · `State Machine`  
`Diagnostics` · `Health Monitoring`  
`PySide6 Engineering Tools`

</td>
<td width="50%" valign="top">

### 👁️ Vision & Cảm biến công nghiệp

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

## 🚀 Một số dự án public tiêu biểu

| Project | Trọng tâm kỹ thuật |
|---|---|
| [**TungLamvsRoBo_2025**](https://github.com/Tunglam0605/TungLamvsRoBo_2025) | Nền tảng robot thi đấu, điều khiển chuyển động và tích hợp hệ thống |
| [**TungLamvsSwerveDriver**](https://github.com/Tunglam0605/TungLamvsSwerveDriver) | Điều khiển swerve-drive, động học và embedded integration |
| [**TungLamvsOmniSwerve**](https://github.com/Tunglam0605/TungLamvsOmniSwerve) | Kiến trúc robot di động omni / swerve |
| [**Ros2---Robot**](https://github.com/Tunglam0605/Ros2---Robot) | Tích hợp robot với ROS 2 và navigation |
| [**TungLamvsSTM32H745I-Discovery**](https://github.com/Tunglam0605/TungLamvsSTM32H745I-Discovery) | Phát triển embedded hiệu năng cao trên STM32H7 |
| [**TungLamvsSickDT50**](https://github.com/Tunglam0605/TungLamvsSickDT50) | Tích hợp cảm biến công nghiệp SICK DT50 |

### 🔒 Các hệ thống production-oriented

Một số dự án đang hoạt động được giữ ở repo private, bao gồm:

`AprilTag warehouse monitoring` · `ESP32 industrial gateways` · `OTA/WebUI systems` · `STM32 bootloaders` · `robot integration platforms`

---

## 🔬 Trọng tâm kỹ thuật hiện tại

<div align="center">

**Realtime** → **Robustness** → **Observability** → **Modularity** → **System Integration**

</div>

- Robot di động tự hành / mecanum
- Kiến trúc điều khiển phân tán ROS 2 + STM32
- Vision-based control và multi-camera monitoring
- Gateway cảm biến công nghiệp và MQTT
- ESP32 Ethernet / Wi-Fi / WebUI / OTA
- Bootloader và kiến trúc cập nhật firmware
- Hệ thống chạy dài hạn với diagnostics và fault recovery

---

## 🧠 Nguyên tắc kỹ thuật

| Nguyên tắc | Ý nghĩa trong thực tế |
|---|---|
| **Deterministic** | Thời gian thực thi realtime phải dự đoán và giới hạn được |
| **Observable** | Log, telemetry và health state phải giải thích được lỗi |
| **Fail-safe** | Mất kết nối hoặc trạng thái sai phải có hành vi xác định |
| **Modular** | Mỗi module có trách nhiệm và interface rõ ràng |
| **Maintainable** | Sau nhiều tháng hệ thống vẫn phải dễ hiểu và bảo trì |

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

## 🏆 Kinh nghiệm & Thành tích Robotics

- 🤖 **Robocon Vietnam** — kinh nghiệm thi đấu cấp quốc gia giai đoạn 2024–2026
- 🏆 **Robot Truy Tìm Kho Báu 2025** — Giải Nhất
- 🥈 **UNETI Robotic 2025** — Giải Nhì
- 🥇 **RoboBall Challenge 2024** — Giải Nhất
- 🥈 **Robot Gắp Vật 2024** — Giải Nhì
- 🎯 **Robot Ném Bóng Pickleball 2024** — Giải Thiết kế ấn tượng
- ⛳ **Robot Đánh Golf 2023** — Giải pháp sáng tạo
- 👨‍🏫 Hỗ trợ kỹ thuật và mentoring cho các đội/CLB robot

---

## 📊 GitHub

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=Tunglam0605&show_icons=true&hide_border=true&rank_icon=github" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tunglam0605&layout=compact&hide_border=true" height="165" />

</div>

---

## 📫 Liên hệ

<div align="center">

**Nguyễn Khắc Tùng Lâm**  
Kỹ sư Robot / Điều khiển & Tự động hoá

📧 **tunglam652004@gmail.com**  
💻 [**github.com/Tunglam0605**](https://github.com/Tunglam0605)

<br/>

### ⚡ Tùng Lâm Automation

**Build. Measure. Debug. Improve.**

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:8B5CF6,50:3B82F6,100:00C6FF" />

</div>
