# Hi, I'm Marwa Rashwan 👋🏼 👩🏼‍🚀 👷🏻‍♀️ 💻
### Mechatronics Engineer | Robotics · Embedded Systems · Automation

- 🎓 B.Sc. Electrical Engineering (Mechatronics), Canadian University Dubai, 2026
- 🔭 Currently: Technical Project Manager at **Edutech**, running STEM & AI programs and improving software platforms and websites for clients such as **EGA**
- 🚀 R&D at RQ Science & Technology: 5-DOF space rover arm & Smart EV Explorer
- 🛠️ Core focus: autonomous control systems, ROS 2, embedded systems (Arduino, ESP32, Raspberry Pi, PLC) & AI/ML
- 📄 Co-author of an IEEE paper · 🏆 winner of two IEEE competitions


About me:
Graduate Electrical Engineer (Fresh) from Canadian University Dubai specializing in Mechatronics, Embedded Systems and Industrial Automation.

I enjoy making theory into reality in engineering. As part of my internship at Besomi Electronics, I ordered up an Arduino Opta PLC system, and wrote a Python-based real-time control bridge for a robotics simulation environment, and designed a cross-platform ROS 2 simulation environment (writing it up along the way so it can be handed off cleanly). In a year-long R&D internship with RQ Science & Technology, in collaboration with CUD, I participated in a space exploration rover project with the focus on fault-tolerant systems and precision control in a 5-DOF robotic arm.

Academically, I have created PLC-based automation systems (traffic light control, conveyor sorting, motor sequencing), designed sensor-driven navigation and sorting systems, and co-authored a published IEEE paper for impedance matching of piezoelectric smart-pavement systems.

I also gave Arduino/STEM workshops to 60+ students, was leading cross-functional technical projects with partners such as EGA and Al Ghurair Foundation, and have won two IEEE competitions in the process.

Experience: Software programming (Python, C++, Java) | Circuit Design & Signal Processing | PLC programming | SolidWorks | AI/ML basics

Someone who wants to share hands-on technical skills and a deep interest in addressing real engineering problems to a team that is tackling relevant energy and automation challenges.


## ⚡ Case Study #1: Smart Piezoelectric Energy-Harvesting Walkway
**From a published IEEE paper to an IoT-enabled smart city node**

📄 **IEEE paper:** *Comparative Study of Fixed and Adaptive Impedance Matching for Piezoelectric Smart-Pavements: Powering Integrated Pathway Illumination on Viscoelastic Surfaces*
👥 Co-authored and presented with the Canadian University Dubai team

Energy-harvesting floor tiles that turn footsteps into electricity for pathway lighting, upgraded after publication into a connected mechatronics system.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bd6a50da-8857-43bc-8f67-a707115b2d3e" width="55%">
  <img src="https://github.com/user-attachments/assets/99d5a9b5-2bd9-480a-b1c3-1ba159231224" width="35%">
</p>

### 🔬 Phase 1: Research & the AIM algorithm (published in IEEE)
Piezo harvesters lose power when step force and walking speed change. I developed an **Adaptive Impedance Matching (AIM)** algorithm in MATLAB that keeps adjusting the load resistance (30 kΩ – 200 kΩ) to match each footstep.

| Result | vs. fixed-impedance systems |
|---|---|
| ⚡ Harvested energy | **+25–35%** |
| 💡 LED lighting time | **+30%** |
| 🧱 Tiles needed | **28 → 20 (−28.5%)**, saving ~580 AED under a UAE cost model |

### 🚀 Phase 2: Upgrade to an IoT mechatronics node
After publishing, I turned the static prototype into a connected **ESP32** system, simulated in **Wokwi**. It shows live energy data, sends it to the cloud and can be controlled remotely.

```
[Piezo tile] → [Rectifier + 1000µF cap] → [ESP32 + AIM logic] → [Pathway LED / battery]
                                                   ↓
                         [TFT screen + NeoPixel ring] → [Adafruit IO cloud dashboard (MQTT)]
```

<details>
<summary><b>🛠️ Technical details (click to expand)</b></summary>

**Hardware (Phase 1)**
- 35 mm PZT discs in a 40 × 40 cm acrylic-foam tile
- 1N4007 full-wave bridge rectifier + 1000 µF storage capacitor driving pathway LEDs

**Embedded & IoT (Phase 2)**
- **ESP32 DevKit V1:** control logic, display and Wi-Fi
- **Slide potentiometer (D32):** simulates footstep pressure
- **Streetlight LED (D13, 220 Ω):** turns on when stored energy passes a threshold
- **ILI9341 TFT:** live step count, capacitor voltage and battery level
- **NeoPixel ring:** energy level by colour (red = low, yellow = medium, green = full)
- **Adafruit IO over MQTT:** 4 live feeds (voltage, steps, battery, step strength), sent every 3 s to respect rate limits, plus a **remote reset** switch from the cloud

**Prototype v1 → Upgraded v2**

| | v1 | v2 |
|---|---|---|
| Controller | Arduino Mega | ESP32 (Wi-Fi/Bluetooth) |
| Display | I2C LCD | TFT screen + NeoPixel ring |
| Cloud | None | Adafruit IO dashboard (MQTT) |
| Control | Manual reset | Remote cloud reset |
| Testing | Physical (parts wear out) | Wokwi simulation (repeatable) |
| AIM visibility | Only in MATLAB graphs | Live colour feedback |

</details>

**Why it matters:** low-cost, modular nodes that can scale across walkways, transport hubs and parks, and let city engineers monitor foot traffic and energy remotely.

**Tech:** MATLAB · ESP32 · Arduino · MQTT · Adafruit IO · Wokwi · power electronics · AutoCAD / SolidWorks

🎨 [View the project poster](PASTE-VIEW-ONLY-CANVA-LINK)

---


## 🌱 Case Study #2: GAITH — Urban Farming Robot
**WRO 2025 — Future Innovators (Senior)** · Role: [technical mentor / volunteer engineer for a high-school team]

Agriculture uses about 70% of the world's freshwater, and much of it is lost to inefficient irrigation. **GAITH** is a multifunctional urban farming robot that combines IoT sensors, computer vision and automation to water crops precisely, monitor soil health and support crop growth in cities.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b50e7b47-43c0-4d47-9897-7f943dc0d63e" width="60%">
  <img src="https://github.com/user-attachments/assets/794062bd-9ea8-43bb-b6cb-79331b1648a4" width="27%">
</p>

**How it works:** 💧 smart irrigation · 🌡️ soil monitoring (moisture, NPK, pH) · 🌿 crop-health detection

### My contributions
- 💡 **Concept & architecture:** proposed GAITH as an integrated farming system rather than a single-function device, and designed its **Sense → Decide → Act** control loop
- 💻 **Edge AI & computer vision:** Python + OpenCV + TensorFlow Lite on Raspberry Pi to detect plant discoloration and compare it with soil hydration thresholds
- ⚡ **Embedded systems:** Arduino with a 7-in-1 soil sensor and climate probes; servo-controlled valves that irrigate automatically based on water-level readings
- ☁️ **IoT:** Flask server on the Raspberry Pi as a telemetry gateway, with MQTT data sent to a live dashboard
- ⚙️ **Mechanical:** helped mount and test the chassis for tight urban-farm spaces; analysed power and water-delivery efficiency
- 📑 **Documentation:** prototype iteration records, comparison matrices (weight reduction, dual-pump design) and the final Innovation Framework

**Result:** [e.g. competed at WRO UAE 2025 National Finals / award]

**Tech:** Python · OpenCV · TensorFlow Lite · Raspberry Pi · Arduino · Flask · MQTT

---

## 🔬 Case Study #3: Science Box — Automated Sample Collection for a Space Rover
**RQ Science & Technology** · Part of the space rover project, alongside the 5-DOF robotic arm

I designed and built the **Science Box**, an autonomous drilling and sample-collection subsystem inspired by real planetary rover payloads.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2d1e7f14-556e-4e44-b892-2d542322affe" width="52%">
  <img src="https://github.com/user-attachments/assets/74f2d390-ca8e-4aa8-baa2-c7093354e211" width="38%">
</p>

### ⚙️ How it works
1. 🔩 **Positioning:** a stepper motor lowers the drill dock, with limit switches marking the exact depth boundary
2. 🌀 **Drilling:** a DC motor spins the drill shaft down to a **30 cm** target depth
3. 🧪 **Collection:** a servo opens the sample container's lid so material funnels into the chamber as the drill cuts through the layers
4. ⚖️ **Weighing:** an HX711 load cell measures the sample to a target mass (e.g. **10 g**), calibrated for offset, gain drift and motor vibration

<p align="center">
  <img src="https://github.com/user-attachments/assets/3b8e8643-de4f-4da1-8432-7495bd5832f0" width="60%">
  <br>
  <img src="https://github.com/user-attachments/assets/4e5f4ea4-e991-4e30-a178-9afed7a448b5" width="55%">
</p>

### 🛠️ Engineering focus
- **Safety-first, non-blocking control:** limit switches are always checked first for an instant motor cutoff
- **Multi-motor coordination:** stepper (positioning) + DC motor (drilling) + servo (containment)
- **Precision sensing:** small-mass load-cell calibration in a noisy, vibrating environment
- **Modular design:** built to plug into the rover's chassis, robotic arm and control system

**Tech:** Arduino · stepper / DC / servo motors · HX711 load cell · limit switches · embedded C++

📁 [More photos & videos](https://drive.google.com/drive/folders/1QmFFqN8Sg-0dtF8WG9kC8Mo-zma0Cf8U?usp=sharing)

➡️ The arm it works with: **Case Study #4** below

---

## 🦾 Case Study #4: 5-DOF Space Rover Robotic Arm
**RQ Science & Technology × Canadian University Dubai** · R&D project

A lab-scale robotic arm for a planetary exploration rover, designed for precise sampling, inspection and safe stowing in a harsh, unpredictable environment.

<p align="center">
  <img src="https://github.com/user-attachments/assets/75271b12-b029-4c9f-b8c5-f527f250209c" width="44%">
  <img src="https://github.com/user-attachments/assets/e9f3adee-a4aa-4ad1-b84e-d7c9097235cb" width="46%">
</p>

### 🌍 The challenge
Rover arms on Mars and the Moon have to:
- **Handle irregular samples** (rocks, regolith) with fine, multi-axis control
- **Use very little power** and survive faults, because nobody can repair them
- **Act on their own**: with up to ~20 minutes of delay to Mars, real-time control from Earth isn't possible, so safety checks and error recovery must run on board

### 🛠️ Design
| Joint | Function |
|---|---|
| 1. Base rotation | Swings the whole arm side to side |
| 2. Shoulder | Raises / lowers the arm |
| 3. Elbow | Extends or shortens reach |
| 4. Wrist pitch | Fine angle adjustment of the end effector |
| 5. Gripper | Grabs and holds samples |

Plus a fixed sampling tool (drill / probe) near the base. Modelled in **SolidWorks**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a1c22eda-41d9-4e23-871f-67f2645dc908" width="40%">
  <img src="https://github.com/user-attachments/assets/4e28b538-f18c-43a6-af4d-90a9b90d0554" width="40%">
</p>

### 💻 Development pipeline
1. **Simulation:** kinematics, workspace limits and joint paths tested in **RoboDK**, driven from Python (VS Code) through the RoboDK API, so collisions are caught before touching hardware
2. **Hardware:** validated logic moved to efficient **C++ on an Arduino**, driving the motor drivers, actuators and position feedback of the prototype
3. **Control interface:** a Python controller (`rover_arm.py`) talks to the microcontroller over serial

### ⚙️ Control software features
- **Mission presets:** stowed, deploy, sample, inspect, calibrate
- **Smooth motion:** linear interpolation between poses, with every target clamped to joint limits
- **Automated sequences:** full sample collection (deploy → open gripper → sample → drill → close → stow) and inspection
- **Safety:** emergency stop that cuts torque and blocks movement mid-sequence, plus a background thread that trips the stop on over-temperature (> 60 °C) or over-current (> 1000 mA)
- **Logging:** timestamped telemetry log, exportable to JSON; save / load positions

**Tech:** Python · pyserial · threading · C++ / Arduino · RoboDK API · SolidWorks

👉 [Code & full write-up](https://github.com/Marwarashwan/ROVER-ARM-CODE) · 📁 [Photos & videos](https://drive.google.com/drive/folders/1EyuNtq7RZq964N6GeBAfjuCYEUS0A0SB?usp=drive_link)

---
<!--
  Case Study 5: Smart EV Explorer (portfolio README)
  Image placeholders are marked with comments that start with "IMAGE:".
  Put your pictures in an  images/  folder next to this file and keep the file names,
  or change the paths. Delete any image line you do not need.
-->

## 🚗⚡ Case Study #5: Smart EV Explorer
**An autonomous-ready electric buggy with a two-computer control and sensing backbone** · RQ Science & Technology, Sharjah

![Status](https://img.shields.io/badge/status-in%20development-orange)
![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros)
![Jetson](https://img.shields.io/badge/NVIDIA-Jetson%20Orin%20Nano-76B900?logo=nvidia&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-C51A4A?logo=raspberrypi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

<p align="center">
  <img src="https://github.com/user-attachments/assets/17a0d39c-d704-435d-b9e2-4b1f6ebb3683" width="55%">
</p>

### Overview
Smart EV Explorer turns a 48 V electric buggy into a sensing, data-logging research platform. A **Jetson Orin Nano** runs perception (stereo depth camera, LiDAR, IMU, GPS) on ROS 2, while a **Raspberry Pi 4** acts as the vehicle control unit for ultrasonic sensing, safety relays and driver feedback. A hardware emergency stop cuts power to the whole system.

The project started in **September 2026** and covers mechanical design, electrical integration, software, and a research study on stereo-camera depth accuracy for embedded hardware.

**My role:**
- Electrical documentation: wiring schematic of the power and sensing backbone (Fritzing)
- Jetson and ZED 2i camera bring-up
- Technical report and user manual
- Test tooling: Jetson pre-check, recording and analysis scripts
- Research planning for the camera-mode study
- Gazebo simulation of the buggy *(in progress)*

### ✨ Highlights
| | |
|---|---|
| 🧠 **Two-computer architecture** | Jetson for perception, Raspberry Pi for low-level control, linked over Ethernet |
| 👁️ **Multi-sensor perception** | ZED 2i stereo depth camera, RPLIDAR S3, WT901 IMU, M9N GPS |
| 🛑 **Layered safety** | Hardware e-stop, relay interlocks on motor and reverse, software safety states |
| 📊 **Reproducible testing** | One-command recording and analysis, from raw data to paper-ready figures |

### 🔌 System architecture
<p align="center">
  <img src="https://github.com/user-attachments/assets/0f54549d-fff4-47ad-9897-669fcce41d91" width="54%">
  <img src="https://github.com/user-attachments/assets/e4d7a37a-fbb9-4368-958e-cb6b25094fc0" width="36%">
  <br>
  <img src="https://github.com/user-attachments/assets/28add882-7f64-41a7-a8b9-a1265232824c" width="60%">
</p>

```mermaid
flowchart LR
    BAT[48 V battery] --> FUSE[Fuse + master switch] --> ESTOP[Emergency stop]
    ESTOP --> R12[48 V to 12 V]
    ESTOP --> R5[48 V to 5 V]
    R12 --> JET[Jetson Orin Nano<br/>ROS 2 Jazzy]
    R12 --> RT[Router]
    R5 --> PI[Raspberry Pi 4<br/>vehicle control unit]
    JET <-- Ethernet --> RT <-- Ethernet --> PI
    ZED[ZED 2i depth camera] -- USB --> JET
    LID[RPLIDAR S3] -- USB --> JET
    IMU[WT901 IMU] -- USB --> JET
    GPS[M9N GPS] -- USB --> JET
    US[8 x ultrasonic sensors] --> PI
    PI --> REL[Relays: motor interlock, reverse]
    PI --> HMI[LED strip, buzzer, NFC, temperature]
```

<details>
<summary><b>🛠️ Hardware & software details (click to expand)</b></summary>

**Hardware**

| Subsystem | Components |
|---|---|
| Power | 48 V battery, fuse and master switch, hardware e-stop, 48→12 V and 48→5 V regulators, common ground |
| High-level computer | NVIDIA Jetson Orin Nano, ROS 2 Jazzy |
| Perception | Stereolabs ZED 2i (stereo depth), Slamtec RPLIDAR S3 (2D LiDAR), WitMotion WT901 (IMU), u-blox M9N (GPS) |
| Vehicle control unit | Raspberry Pi 4 |
| Low-level sensing | 8 × HC-SR04 ultrasonic (5 V echo through 1k/2k dividers), DHT11 temperature and humidity |
| Driver interface | RC522 NFC reader, addressable LED strip, buzzer |
| Actuation safety | Active-low relays for motor interlock and reverse |
| Network | Router linking both computers over Ethernet |

**Software**
- **ROS 2 Jazzy** workspace with one package per subsystem, so each part can be tested on its own
- **TF2** transform tree rooted at `base_link` for every sensor
- **Safety state machine** on the Raspberry Pi driving the relays, LEDs and buzzer
- **Dashboard** for live camera, sensor and system status

</details>

### 🏗️ Development

**Prototype 1: frame design.** A scaled model of the tubular frame, used for stress and load checks and team design reviews. The tubular frame was chosen over ladder and monocoque options.

<p align="center">
  <img src="https://github.com/user-attachments/assets/3eb93da3-a271-4725-b220-b086007bfc00" width="40%">
  <img src="https://github.com/user-attachments/assets/b5dc802a-8c28-4e0d-8e1c-a3fae462e488" width="50%">
</p>

**Prototype 2: electrical and sensing integration.** The full power, computing and sensor backbone: the Jetson and Raspberry Pi split, the sensor suite, the safety relays and the emergency stop.

<!-- Add a photo of the electronics on the buggy here when you have one -->

### 🔬 Research & simulation (in progress)
> *Which ZED 2i camera settings give accurate distances at a usable processing speed on the Jetson?*

A higher resolution may give better depth, but it costs processing time on embedded hardware. The study compares two camera modes (HD720 and HD1080 at 30 FPS) on a board target at 1–10 m, measuring depth error, missing depth readings, frame rate and CPU/GPU load on the Jetson.

**Status:** the test tooling is ready, and we are now working on the **paper testing** and a **Gazebo simulation** of the buggy. A paper is in preparation.

<details>
<summary><b>📊 Test pipeline (click to expand)</b></summary>

```mermaid
flowchart LR
    A[precheck.sh<br/>Jetson ready?] --> B[camera.sh<br/>set mode]
    B --> C[record.sh<br/>named clip + load log]
    C --> D[analyze_depth.py<br/>error, missing %, FPS]
    D --> E[make_figures.py<br/>IEEE figures + table]
```

| Tool | What it does |
|---|---|
| `precheck.sh` | Checks power mode, ZED SDK and model, camera, disk and clock: OK / WARN / FAIL |
| `camera.sh` | Starts the ZED 2i in a chosen mode with locked settings |
| `record.sh` | Records one clip with a consistent name, CPU/GPU log and run-log entry |
| `analyze_depth.py` | Reads ROS 2 recordings (no ROS needed) and writes per-clip and summary CSVs |
| `make_figures.py` | Produces IEEE-sized figures, a LaTeX/Word table and key numbers |

</details>

### 💡 What I learned
- Splitting perception and control across two computers keeps safety logic simple and testable.
- Designing tests before data collection (locked settings, named recordings, scripted analysis) saves days and makes results reproducible.

**Tech:** ROS 2 · NVIDIA Jetson · Raspberry Pi · stereo vision · LiDAR · sensor integration · power & safety design · Fritzing · SolidWorks · Python · Bash

*Developed with the engineering team at RQ Science & Technology, Sharjah, UAE.*


## 🏭 Case Study #6: Industrial Quality Inspection → MATLAB → Gazebo Factory Cell
**Personal project** · computer vision + machine learning + robotics + simulation

A vision inspector finds and measures industrial parts in a photo. The same measurements then drive a MATLAB gear-train model and a Gazebo work cell where a robot arm picks those exact parts from a tray.

<p align="center">
  <img src="https://github.com/user-attachments/assets/77b72b3d-92d4-4ca7-a074-a68483b787b0" width="46%">
  <img src="https://github.com/user-attachments/assets/563b4baa-7e61-4591-a1d1-eeede0c3b519" width="44%">
</p>

```
photo → vision inspector (OpenCV + Random Forest) → gear_params.json ─┬→ MATLAB gear-train model
                                                                      └→ Gazebo world → ROS 2 pick-and-place
```

### 🔍 Stage 1: Vision inspector (OpenCV + Random Forest)
Started with hand-written OpenCV rules (solidity, circularity, aspect ratio), found where they broke on rust, shadows and worn teeth, then replaced them with a **Random Forest** trained on 14 shape features.

- Classifies **gears, bearings / rings and non-gear objects**, and measures tooth count, tip / root / pitch radius, bore size and bore concentricity
- Logs every object to CSV and writes `gear_params.json` for the simulations
- Includes a review loop: correct `review_me.csv`, then retrain with `--learn`

| Result | |
|---|---|
| 🎯 Hold-out accuracy (1,800 synthetic examples never seen in training) | **99.4%** |
| 🔁 5-fold cross-validation | **99.4% ± 0.1%** |
| 🧪 Test images with known ground truth (gears 20/24/51 teeth, centred and off-centre bearings, thin washer, gear + bearing together) | **6 / 6 correct** |
| 🧠 Top features the model relies on | bore ratio, bore concentricity, dominant tooth frequency |

<p align="center">
  <img src="https://github.com/user-attachments/assets/23c1c055-c2f7-4221-9b74-2c7a89e4449d" width="70%">
  <br><sub>Inspection summary: every detected object with its measurements and classification</sub>
</p>

### ⚙️ Stage 2: MATLAB gear-train model
- Animates the detected gear train with **real involute tooth profiles**, a live speed slider and play / pause
- Propagates an input torque through every meshing pair and estimates torque and tangential force per gear (ideal, lossless estimate)

<p align="center">
  <img src="https://github.com/user-attachments/assets/cd99efed-6537-44f6-a818-0440a187b010" width="40%">
</p>

### 🤖 Stage 3: Gazebo factory cell (ROS 2)
- **World generator:** turns the inspector's measurements into a full work cell: platform, tray, camera station with ring light, control cabinet with stack light and E-STOP, and a realistic model of each part
- **Kinematics:** closed-form forward and inverse kinematics for a 4-joint arm
- **ROS 2 node:** runs the full pick → retreat → place cycle and waits for joint-state confirmation at every move
- **Layout logic:** separates parts that overlap in the photo and spaces the place row by each part's real footprint

| Verified before Gazebo | Result |
|---|---|
| IK ↔ FK round trip | max error **2.0e-16 m** |
| Simulated arm vs kinematics (500 random poses) | max difference **2.3e-16 m** |
| Joint controllers | overshoot **≤ 5.7%**, settle in **≤ 0.7 s** |
| Every pick / place point | inside reach and joint limits ✅ |

**Status:** running the cell in a live Gazebo is in progress. Next: measure pose error, add **OpenPLC** supervisory logic (start / stop / E-STOP), real grasping, and a physical capture rig.

<details>
<summary><b>⚠️ Honest limits (click to expand)</b></summary>

- The 99.4% is measured on **synthetic** images. Accuracy on real factory photos still needs a labelled real-photo test set.
- MATLAB torque and force figures are ideal upper bounds: a photo gives geometry, not load or friction.
- In Gazebo, the "pick" relocates the part; it is not physical grasping yet.

</details>

**Tech:** Python · OpenCV · scikit-learn · MATLAB · ROS 2 · Gazebo Sim · ros_gz_bridge · three.js

👉 [Code, results & setup guide](https://github.com/Marwarashwan/industrial-quality-inspection)

---

---
## 🧩 Mini Projects

### 🕹️ JumpMan: Arduino OLED Runner Game
A retro side-scrolling runner game on an Arduino Uno with a 0.96" SSD1306 OLED (128×64), drawn with the U8g2 library.

- **Input:** button on a hardware interrupt (INT0, pin 2) for low-latency jumps
- **Game loop:** randomly generated obstacles scrolled through a terrain array, a multi-stage jump, bounding-box collision detection and a live score
- **Rendering:** full-frame buffer redrawn every tick with `sendBuffer()`

<p align="center">
  <img src="https://github.com/user-attachments/assets/ec1cd2e2-a779-40d9-993d-3727bcf9dfea" width="30%">
  <img src="https://github.com/user-attachments/assets/6e00d009-890b-42db-b7be-5911bb40eb8e" width="30%">
  <img src="https://github.com/user-attachments/assets/0ccfaab2-d369-4640-853c-3afdb68f8729" width="30%">
</p>

<details>
<summary><b>💻 Code (click to expand)</b></summary>

```cpp
#include <U8g2lib.h>
#include <Wire.h>

// Initialize OLED display
U8G2_SSD1306_128X64_NONAME_F_HW_I2C display(U8G2_R0, /* reset=*/ U8X8_PIN_NONE);

#define BUTTON_PIN 2
#define TERRAIN_WIDTH 21
char terrain[TERRAIN_WIDTH];

#define HERO_X 12 // Fixed horizontal position
bool buttonPressed = false;

// Hero animation states
#define RUN1 1
#define RUN2 2
#define JUMP1 3
#define JUMP8 10

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  attachInterrupt(digitalPinToInterrupt(BUTTON_PIN), []{ buttonPressed = true; }, FALLING);

  display.begin();
  display.clearBuffer();
  display.setFont(u8g2_font_6x10_tf);
  display.drawStr(20, 30, "Jumpman Starting...");
  display.sendBuffer();
  delay(1000);

  // Initialize empty terrain
  for (int i = 0; i < TERRAIN_WIDTH; i++) {
    terrain[i] = ' ';
  }
}

void drawHero(int state, bool step) {
  int y = 32; // Default ground position
  
  // Adjust Y position based on jump state
  if (state >= 5 && state <= 8) y = 16;    // Upper jump
  else if (state == 4 || state == 9) y = 24; // Mid jump

  // Draw hero (alternates between filled and outline)
  if (step)
    display.drawBox(HERO_X, y - 6, 6, 6);  // Filled
  else
    display.drawFrame(HERO_X, y - 6, 6, 6); // Outline
}

void scrollTerrain(bool block) {
  // Shift terrain left
  for (int i = 0; i < TERRAIN_WIDTH - 1; i++) {
    terrain[i] = terrain[i + 1];
  }
  // Add new terrain block at end
  terrain[TERRAIN_WIDTH - 1] = block ? '#' : ' ';
}

void loop() {
  static int heroState = RUN1;
  static int terrainState = 0;
  static int terrainDuration = 1;
  static int score = 0;
  static bool step = false;
  static bool playing = true;

  display.clearBuffer();

  // Game over screen
  if (!playing) {
    display.setCursor(30, 30);
    display.print("Game Over!");
    display.setCursor(30, 45);
    display.print("Score: ");
    display.print(score / 8);
    display.sendBuffer();
    
    if (buttonPressed) {
      // Reset game
      for (int i = 0; i < TERRAIN_WIDTH; i++) terrain[i] = ' ';
      score = 0;
      heroState = RUN1;
      playing = true;
      buttonPressed = false;
    }
    delay(100);
    return;
  }

  // Generate terrain
  scrollTerrain(terrainState == 1);

  if (--terrainDuration <= 0) {
    terrainState = (terrainState == 0) ? 1 : 0;
    terrainDuration = 4 + random(5);
  }

  // Jump input
  if (buttonPressed && heroState <= RUN2) {
    heroState = JUMP1;
    buttonPressed = false;
  }

  // Collision detection
  if (terrain[HERO_X / 6] == '#' && !(heroState >= 5 && heroState <= 8)) {
    playing = false;
  }

  // Update hero animation
  heroState++;
  if (heroState > JUMP8) heroState = RUN1;

  // Draw terrain
  for (int i = 0; i < TERRAIN_WIDTH; i++) {
    if (terrain[i] == '#') {
      display.drawBox(i * 6, 32, 6, 6);
    }
  }

  // Draw hero
  drawHero(heroState, step);

  // Draw score
  display.setCursor(90, 10);
  display.print("Score:");
  display.print(score / 8);

  display.sendBuffer();
  
  score++;
  step = !step;
  delay(100); // Game speed
}

```
</details>

📁 [Photos & video](https://drive.google.com/drive/folders/1ceytcDmY1UAn5KLfDPXkrkF4eAEmAagk?usp=drive_link)

---

### 🛒 Self-Moving Shopping Cart
An Arduino cart that follows the shopper using ultrasonic sensors and DC motors, so people (especially those with limited mobility) can shop hands-free.

- **Sensing:** [number] ultrasonic sensors to measure distance to the shopper and detect obstacles
- **Motion:** [motor driver, e.g. L298N] driving [2/4] DC motors; the cart keeps a set following distance and stops when something is too close
- **Result:** [what it could do in the demo, e.g. followed a person down a corridor at ~X m distance]

<p align="center">
  <img src="https://github.com/user-attachments/assets/b50a34a4-0503-4c25-b0f5-e11d8ca00875" width="60%">
</p>

📁 [Photos & video](https://drive.google.com/drive/folders/1vMEcKopv4xDqmv40k_ApJpQxSIRGCSjE?usp=sharing)

---

### 🍓 Raspberry Pi & Edge IoT Automation Lab
[A hands-on lab / workshop series I designed and taught], covering embedded Linux, hardware control and IoT on the Raspberry Pi.

| Module | What it covers |
|---|---|
| Headless setup | Automated Raspberry Pi OS setup with Bash/Python: I2C/SPI, static IP, secure SSH |
| GPIO control | LEDs, PWM and input reading with RPi.GPIO / gpiozero |
| Edge web server | Flask dashboard to monitor and switch devices over the local network |
| Security camera | Pi Camera + OpenCV motion detection, event logging and live stream in Flask |
| Cloud IoT | Sensor data to ThingSpeak (REST) and AWS IoT Core (MQTT over TLS) |
| Physical → game bridge | Arduino/Pi sensors mapped to game variables over serial (pySerial) in Unity |
| Diagnostics & scaling | CPU, memory and thermal logging; path to Docker-based edge deployment |

<details>
<summary><b>💻 Example: Flask LED controller (click to expand)</b></summary>

```python
from flask import Flask, render_template_string, request
import RPi.GPIO as GPIO

app = Flask(__name__)

# Pin Configuration
LED_PIN = 18
GPIO.setmode(GPIO.BCM)
GPIO.setup(LED_PIN, GPIO.OUT)

HTML_TEMPLATE = """
<!DOCTYPE html>
<html>
<head>
    <title>Raspberry Pi Edge Controller</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; margin-top: 50px; background-color: #1e1e2e; color: #fff; }
        .btn { padding: 15px 30px; font-size: 18px; border: none; border-radius: 5px; cursor: pointer; margin: 10px; }
        .on { background-color: #4CAF50; color: white; }
        .off { background-color: #f44336; color: white; }
    </style>
</head>
<body>
    <h1>Edge Automation Dashboard</h1>
    <p>Status: <strong>{{ status }}</strong></p>
    <a href="/led/on"><button class="btn on">Turn ON</button></a>
    <a href="/led/off"><button class="btn off">Turn OFF</button></a>
</body>
</html>
"""

@app.route("/")
def index():
    state = "ON" if GPIO.input(LED_PIN) else "OFF"
    return render_template_string(HTML_TEMPLATE, status=state)

@app.route("/led/<action>")
def led_action(action):
    if action == "on":
        GPIO.output(LED_PIN, GPIO.HIGH)
    elif action == "off":
        GPIO.output(LED_PIN, GPIO.LOW)
    return index()

if __name__ == "__main__":
    try:
        app.run(host="0.0.0.0", port=5000, debug=False)
    finally:
        GPIO.cleanup()
```
</details>

---

### 🎵 Simon Says: Arduino Memory & Sound Game
*Built for a gaming event.* The classic memory game on an Arduino Uno: repeat a growing pattern of lights and tones.

- **Hardware:** 4 buttons (internal pull-ups), 4 LEDs, piezo speaker with a note per colour (G3, A3, B3, C4)
- **Game engine:** a random step is added every round, up to 100 levels; random seed from analog noise on A0 so every game is different
- **Input handling:** debouncing, wait-for-release, and a 5-second timeout per press using `millis()`
- **Game over:** failure melody with all LEDs flashing, final level logged over Serial, auto-restart

<p align="center">
  <img src="https://github.com/user-attachments/assets/755c77fd-e1b2-43dd-99ad-a9724838305b" width="60%">
</p>

<details>
<summary><b>💻 Code (click to expand)</b></summary>

```cpp
// ===== MUSICAL NOTE DEFINITIONS =====
#define NOTE_C3  131
#define NOTE_G3  196
#define NOTE_A3  220
#define NOTE_B3  247
#define NOTE_C4  262

// ===== PINS =====
const int SPEAKER_PIN = 6;
const int BUTTON_PINS[] = {2, 3, 4, 5};   // Buttons
const int LED_PINS[] = {8, 9, 10, 11};    // LEDs
const int TONES[] = {NOTE_G3, NOTE_A3, NOTE_B3, NOTE_C4}; // Pitch per button

// ===== SETTINGS =====
const int DEBOUNCE_MS = 50;
const int SEQUENCE_LENGTH = 100;
const int STEP_DELAY = 500;  // Time each LED stays on during sequence

// ===== GAME VARIABLES =====
int sequence[SEQUENCE_LENGTH];
int currentLevel = 0;
bool gameActive = false;

void setup() {
  Serial.begin(9600);
  
  // Initialize buttons and LEDs
  for (int i = 0; i < 4; i++) {
    pinMode(BUTTON_PINS[i], INPUT_PULLUP); // Buttons connected to GND
    pinMode(LED_PINS[i], OUTPUT);
    digitalWrite(LED_PINS[i], LOW);
  }

  pinMode(SPEAKER_PIN, OUTPUT);
  randomSeed(analogRead(A0)); // Seed random sequence generator

  testAllComponents();
  welcomeSequence();
  gameActive = true;
}

void loop() {
  if (gameActive) {
    // Append new random step to sequence
    sequence[currentLevel] = random(0, 4); 
    
    // Play current sequence
    playSequence();

    // Read player input and evaluate correctness
    if (!getPlayerInput()) {
      gameOver();
    } else {
      currentLevel++;
      if (currentLevel >= SEQUENCE_LENGTH) {
        gameWin();
      }
      delay(1000); // Pause between levels
    }
  }
}

void testAllComponents() {
  Serial.println("Testing all components...");
  for (int i = 0; i < 4; i++) {
    digitalWrite(LED_PINS[i], HIGH);
    tone(SPEAKER_PIN, TONES[i], 200);
    delay(500);
    digitalWrite(LED_PINS[i], LOW);
    noTone(SPEAKER_PIN);
  }
}

void playSequence() {
  Serial.print("Level ");
  Serial.println(currentLevel + 1);
  
  for (int i = 0; i <= currentLevel; i++) {
    int buttonIndex = sequence[i];
    digitalWrite(LED_PINS[buttonIndex], HIGH);
    tone(SPEAKER_PIN, TONES[buttonIndex]);
    delay(STEP_DELAY);
    digitalWrite(LED_PINS[buttonIndex], LOW);
    noTone(SPEAKER_PIN);
    delay(200);
  }
}

bool getPlayerInput() {
  for (int step = 0; step <= currentLevel; step++) {
    bool inputReceived = false;
    unsigned long timeout = millis() + 5000; // 5 second input window

    while (!inputReceived && millis() < timeout) {
      for (int i = 0; i < 4; i++) {
        if (digitalRead(BUTTON_PINS[i]) == LOW) { // Button active low
          delay(DEBOUNCE_MS);
          while (digitalRead(BUTTON_PINS[i]) == LOW); // Wait for button release
          
          // Audio-visual feedback on press
          digitalWrite(LED_PINS[i], HIGH);
          tone(SPEAKER_PIN, TONES[i], 200);
          delay(200);
          digitalWrite(LED_PINS[i], LOW);
          noTone(SPEAKER_PIN);
          
          if (i != sequence[step]) {
            return false; // Incorrect input sequence
          }
          
          inputReceived = true;
          break;
        }
      }
    }
    
    if (!inputReceived) {
      Serial.println("Timeout!");
      return false; // Input timeout elapsed
    }
  }
  return true;
}

void welcomeSequence() {
  Serial.println("Simon Says Game Ready!");
  for (int i = 0; i < 4; i++) {
    digitalWrite(LED_PINS[i], HIGH);
    tone(SPEAKER_PIN, TONES[i], 200);
    delay(200);
    digitalWrite(LED_PINS[i], LOW);
    noTone(SPEAKER_PIN);
  }
}

void gameOver() {
  Serial.print("Game Over at level ");
  Serial.println(currentLevel + 1);

  for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 4; j++) digitalWrite(LED_PINS[j], HIGH);
    tone(SPEAKER_PIN, NOTE_C3, 200);
    delay(200);
    for (int j = 0; j < 4; j++) digitalWrite(LED_PINS[j], LOW);
    tone(SPEAKER_PIN, NOTE_G3, 200);
    delay(200);
  }
  noTone(SPEAKER_PIN);

  currentLevel = 0;
  gameActive = false;
  delay(1000);
  welcomeSequence();
  gameActive = true;
}

void gameWin() {
  Serial.println("You Win!");
  for (int i = 0; i < 4; i++) {
    for (int j = 0; j < 4; j++) {
      digitalWrite(LED_PINS[j], HIGH);
      tone(SPEAKER_PIN, TONES[j], 100);
      delay(100);
      digitalWrite(LED_PINS[j], LOW);
      noTone(SPEAKER_PIN);
    }
  }

  currentLevel = 0;
  gameActive = false;
  delay(1000);
  welcomeSequence();
  gameActive = true;
}
```
</details>

📁 [Photos & video](https://drive.google.com/drive/folders/12FowygUPu44nWeBRfpdcKDznqO_vq1hH?usp=drive_link)

---

## 💡 Demos & Proposals

### 🌐 EGA Website Enhancements (Edutech)
Prototype improvements for EGA's STEM programme website, delivered as Technical Project Manager at Edutech.

- [What you improved, e.g. redesigned the programme page layout, made registration easier, improved mobile view]
- [Who used it / result, e.g. presented to EGA's team, adopted for the 2026 programme]

<p align="center">
  <img src="https://github.com/user-attachments/assets/d9077899-066c-4c68-8192-775c08e2bf4d" width="45%">
  <img src="https://github.com/user-attachments/assets/3cde7fb6-6a30-4596-9784-54def105013c" width="45%">
</p>

📁 [Prototype files](https://drive.google.com/drive/folders/1VXCQt6_N0C5eDBFyvMH5nesWOBRlNz6n?usp=drive_link)

---

### 🚦 HIT (Hybrid Intersection Technology): RTA Mobility Innovation Challenge
A proposal for a decentralized **AI edge mesh** on top of Dubai's existing traffic signals, to cut emergency-vehicle delays, slow central responses, "snake-effect" congestion and wasted green time.

- **Edge box on each signal pole:** camera, speed sensor, AI processor, safety kernel, mesh module and V2I receiver
- **Local decisions:** junctions talk to each other in real time and prioritise emergency corridors, while still reporting to the central hub
- **Works with RTA's SCOOT/UTC systems** instead of replacing them, and reduces the data load on the hub
- **Proposed pilot:** a simulated 3–5 junction corridor

<p align="center">
  <img src="https://github.com/user-attachments/assets/5ab6e79e-f53c-4eb7-b87a-a258f121ccd1" width="70%">
</p>
