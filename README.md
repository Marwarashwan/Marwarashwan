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
---

<img width="1472" height="704" alt="PHOTO-2026-01-30-17-56-35" src="https://github.com/user-attachments/assets/bd6a50da-8857-43bc-8f67-a707115b2d3e" />
<img width="899" height="874" alt="047DC596-4FF5-4681-B9CA-C1B6E8FF6CAB_1_105_c" src="https://github.com/user-attachments/assets/99d5a9b5-2bd9-480a-b1c3-1ba159231224" />

https://www.canva.com/design/DAHJHUYjjDU/Q_skyJPyaM1heRoFM90Q0w/edit


## 🌱 Case Study #2: GAITH — Urban Farming Robot
**WRO 2025 — Future Innovators (Senior)** · Role: [technical mentor / volunteer engineer for a high-school team]

Agriculture uses about 70% of the world's freshwater, and much of it is lost to inefficient irrigation. **GAITH** is a multifunctional urban farming robot that combines IoT sensors, computer vision and automation to water crops precisely, monitor soil health and support crop growth in cities.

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


<img width="1280" height="880" alt="WhatsApp Image 2025-08-13 at 22 41 13" src="https://github.com/user-attachments/assets/b50e7b47-43c0-4d47-9897-7f943dc0d63e" />
<img width="1024" height="1536" alt="WhatsApp Image 2025-08-16 at 17 50 09" src="https://github.com/user-attachments/assets/794062bd-9ea8-43bb-b6cb-79331b1648a4" />


## 🔬 Case Study #3: Science Box — Automated Sample Collection for a Space Rover
**RQ Science & Technology** · Part of the space rover project, alongside the 5-DOF robotic arm

I designed and built the **Science Box**, an autonomous drilling and sample-collection subsystem inspired by real planetary rover payloads.


### ⚙️ How it works
1. 🔩 **Positioning:** a stepper motor lowers the drill dock, with limit switches marking the exact depth boundary
2. 🌀 **Drilling:** a DC motor spins the drill shaft down to a **30 cm** target depth
3. 🧪 **Collection:** a servo opens the sample container's lid so material funnels into the chamber as the drill cuts through the layers
4. ⚖️ **Weighing:** an HX711 load cell measures the sample to a target mass (e.g. **10 g**), calibrated for offset, gain drift and motor vibration

### 🛠️ Engineering focus
- **Safety-first, non-blocking control:** limit switches are always checked first for an instant motor cutoff
- **Multi-motor coordination:** stepper (positioning) + DC motor (drilling) + servo (containment)
- **Precision sensing:** small-mass load-cell calibration in a noisy, vibrating environment
- **Modular design:** built to plug into the rover's chassis, robotic arm and control system

**Tech:** Arduino · stepper / DC / servo motors · HX711 load cell · limit switches · embedded C++

<img width="1120" height="837" alt="Screenshot 2025-10-06 at 3 32 34 PM" src="https://github.com/user-attachments/assets/3b8e8643-de4f-4da1-8432-7495bd5832f0" />
<img width="646" height="203" alt="Screenshot 2025-09-08 at 3 27 44 PM" src="https://github.com/user-attachments/assets/4e5f4ea4-e991-4e30-a178-9afed7a448b5" /> <img width="1280" height="748" alt="PHOTO-2025-09-11-23-32-19" src="https://github.com/user-attachments/assets/2d1e7f14-556e-4e44-b892-2d542322affe" />
<img width="1280" height="1024" alt="PHOTO-2025-09-08-16-27-00" src="https://github.com/user-attachments/assets/74f2d390-ca8e-4aa8-baa2-c7093354e211" />

(https://drive.google.com/drive/folders/1QmFFqN8Sg-0dtF8WG9kC8Mo-zma0Cf8U?usp=sharing)

More to come on the 5-DOF robotic arm and full rover integration 👇

# 🦾 5-DOF Space Rover Robotic Arm

**RQ Science & Technology × Canadian University Dubai** · R&D project

A lab-scale robotic arm for a planetary exploration rover, designed for precise sampling, inspection and safe stowing in a harsh, unpredictable environment.

<p align="center">
  <img src="images/arm-cad.png" width="45%">
  <img src="images/arm-prototype.jpg" width="45%">
</p>

## 🌍 The challenge
Rover arms on Mars and the Moon have to:
- **Handle irregular samples** (rocks, regolith) with fine, multi-axis control
- **Use very little power** and survive faults, because nobody can repair them
- **Act on their own**: with up to ~20 minutes of delay to Mars, real-time control from Earth isn't possible, so safety checks and error recovery must run on board

## 🛠️ Design
| Joint | Function |
|---|---|
| 1. Base rotation | Swings the whole arm side to side |
| 2. Shoulder | Raises / lowers the arm |
| 3. Elbow | Extends or shortens reach |
| 4. Wrist pitch | Fine angle adjustment of the end effector |
| 5. Gripper | Grabs and holds samples |

Plus a fixed sampling tool (drill / probe) near the base. Modelled in **SolidWorks**.

## 💻 Development pipeline
1. **Simulation:** kinematics, workspace limits and joint paths tested in **RoboDK**, driven from Python (VS Code) through the RoboDK API, so collisions are caught before touching hardware. Chosen for a lightweight, cross-platform workflow.
2. **Hardware:** validated logic moved to efficient **C++ on an Arduino**, driving the motor drivers, actuators and position feedback of the prototype.
3. **Control interface:** a Python controller (`rover_arm.py`) talks to the microcontroller over serial.

## ⚙️ Control software features (`rover_arm.py`)
- **Mission presets:** stowed, deploy, sample, inspect, calibrate
- **Smooth motion:** linear interpolation between poses, with every target clamped to joint limits
- **Automated sequences:** full sample collection (deploy → open gripper → sample → drill → close → stow) and inspection
- **Safety:** emergency stop that cuts torque and blocks movement mid-sequence, plus a background monitoring thread that trips the stop on over-temperature (> 60 °C) or over-current (> 1000 mA)
- **Logging:** timestamped telemetry log, exportable to JSON; save / load positions

## ▶️ Run it
```bash
pip install pyserial
python rover_arm.py
```
The script tries common serial ports (`/dev/ttyUSB0`, `COM3`…) and opens a menu (1 = Stowed, 2 = Deploy, 3 = Sample, E = Emergency stop…).

## 🧰 Tech
Python · pyserial · threading · C++ / Arduino · RoboDK API · SolidWorks


## Arm Design 
<img width="445" height="421" alt="Screenshot 2026-06-29 at 4 45 49 pm" src="https://github.com/user-attachments/assets/75271b12-b029-4c9f-b8c5-f527f250209c" />
<img width="645" height="569" alt="Screenshot 2026-06-29 at 4 40 48 pm" src="https://github.com/user-attachments/assets/e9f3adee-a4aa-4ad1-b84e-d7c9097235cb" />
<img width="645" height="723" alt="Screenshot 2026-06-29 at 4 40 27 pm" src="https://github.com/user-attachments/assets/a1c22eda-41d9-4e23-871f-67f2645dc908" />
<img width="645" height="723" alt="Screenshot 2026-06-29 at 4 39 42 pm" src="https://github.com/user-attachments/assets/4e28b538-f18c-43a6-af4d-90a9b90d0554" />


👉 [Code & full write-up](https://github.com/Marwarashwan/ROVER-ARM-CODE)

https://drive.google.com/drive/folders/1EyuNtq7RZq964N6GeBAfjuCYEUS0A0SB?usp=drive_link

# Mini Projects:
## JumpMan Game 🕹️ - OLED Arduino Runner Game
Side-scroller game that is interactive and retro, developed, programmed and rendered with the U8g2 graphics library to the 0.96" SSD1306 OLED display for the Arduino Uno microcontroller. Features include real time obstacle generation, custom state driven character animation, collision detection, interrupt controlled user input and real time score tracking.

## Technical Overview
Programming: C/C++

Display Interfacing: 0.96" I2C Monochrome OLED (128x64 resolution, SSD1306 controller) with U8g2lib library

Input Management: Hardware Interrupt (INT0 / Pin 2) falling edge, low latency jump detection with debouncing function.

## Game Engine Mechanics:

This is a procedural terrain generator which runs on real-time by shifting the arrays.

A number of states have given a parabolic jump trajectory physics.

Real-time bounding-box collision detection and avoidance.

All rendering is double buffered by default and uses a standard sendBuffer()


https://drive.google.com/drive/folders/1ceytcDmY1UAn5KLfDPXkrkF4eAEmAagk?usp=drive_link
<img width="800" height="618" alt="Screenshot 2025-06-30 at 12 08 52 PM" src="https://github.com/user-attachments/assets/ec1cd2e2-a779-40d9-993d-3727bcf9dfea" />
<img width="592" height="355" alt="Arduino-Wiring-for-Connecting-SPI-OLED-Display-Module" src="https://github.com/user-attachments/assets/6e00d009-890b-42db-b7be-5911bb40eb8e" />
<img width="452" height="339" alt="Screenshot 2026-09-10 at 10 20 14 am" src="https://github.com/user-attachments/assets/0ccfaab2-d369-4640-853c-3afdb68f8729" />


## THE CODE: USING OLED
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

# motion sensor self-moving shopping carts
A self-moving shopping cart motion sensor is plausible, with advanced sensors, motors, and
Arduino, transforming the retail experiences. These cutting-edge carts relieve customers of the
strain of pushing bulky trolleys and manoeuvring through busy aisles by self-navigating through
retail aisles. This allows customers to browse the store hands-free and effortlessly.
These self-moving carts empowers people with restricted mobility to move around the
store more easily and freely by doing away with the need to manually push a cart. Personalized
shopping experiences are made possible by the integration of cutting-edge technology like a
ultrasonic sensors.
All things considered, the introduction of self-moving shopping carts is a innovated
technological development that will enhance the consumer experience. These cutting-edge carts
have the potential to completely change how we buy and engage with retail sectors by offering a
smooth, practical, and customized shopping experience.

## schematic diagram
<img width="1088" height="842" alt="Screenshot 2026-09-10 at 1 46 21 pm" src="https://github.com/user-attachments/assets/b50a34a4-0503-4c25-b0f5-e11d8ca00875" />

https://drive.google.com/drive/folders/1vMEcKopv4xDqmv40k_ApJpQxSIRGCSjE?usp=sharing


# Raspberry Pi & Edge IoT Automation Lab
A one-board computing lab for embedded Linux automation, GPIO control of hardware, integration with the cloud and cross-platform telemetry for the game engine. This project showcases the full application of edge computing, including automatic OS configuration, real-time hardware interfacing; cloud data deployment, and the real-time serial integration with 3D game engines.

## 1. Technical Overview
For interfacing analog sensor suite, Raspberry Pi 4 / 3B+, Arduino Uno / ESP32, camera module (CSI/USB), PIR motion sensors and LEDs are required.

Operating System & Scripting: Raspberry Pi OS (headless setup with automatic scripts in Bash/Python), SSH remote management.

Backend & Web Infrastructure: Python 3, RPi.GPIO / gpiozero, Flask web framework, Open Source Computer Vision (OpenCV).

Cloud & IoT Integration: AWS IoT Core (MQTT over TLS) and ThingSpeak REST API for sensor telemetry.

Game Engine Telemetry: Real-time serial interface (pySerial / C scripts) and bridging Arduino/Raspberry Pi physical sensors right into the gameplay of the Game Engines: Unity / Unreal.

In addition to the key modules, there are also practical activities.
Installing an OS automatically and using a headless OS.
Automated set-up of environment with Python and Shell programming. Sets system parameters, activates I2C/SPI interfaces, sets up static IP routing and sets up secure headless SSH connections without external peripherals.

## 2. GPIO Hardware Control.
Low-level (hardware) interfacing with python. Includes pulse-width modulation (PWM) and digital output control for LEDs and input reading of a state, and real-time signal timing through the Raspberry Pi GPIO headers.

## 3. Deployment to Edge Web Server.
A light-weight Flask web app right on the Raspberry Pi. Offers a browser-based user interface to monitor, switch and control physical devices remotely within local network.

## 4. A security camera system using the number π.4. Pi-based Security Camera System.
An edge surveillance system using Pi Camera Module and Python. Uses motion detection algorithms to record video streams, log events, and automatically send live video stream via Flask web interface.

## 5. Data Visualization using Grafana & AWS/Elasticstack Integration
Integration of IoT cloud with MQTT and HTTPS protocols. Pushes physical sensor metrics to ThingSpeak for real-time data visualization and pushes the encrypted states of the devices to AWS IoT Core for scalable cloud processing.

## 6. 3D Pipeline Building (Blender / 3D Max)
Physical to Virtual-I/O bridge connecting external microcontroller sensors with 3D game environments. Physical inputs (such as motion sensors, potentiometers, switches) are mapped to variables within the game, allowing for hardware-based interaction in the game within realtime, for example by using these features to control variables inside the game.

## 7. The three-part series concludes with a look at debugging, scalability and market trends.
System Diagnostics: System loggers for CPU performance, memory usage, thermal throttling and hardware interrupt handling.

Scalability Path: Move from a prototype board into field-deployed edge nodes through container based (Docker) deployment and centralized device management.

Industry context: Covers real-world developments in Edge AI, Industrial IoT/IIoT, smart home automation and hybrid physical-digital experiences/phygital/simulators.

```cpp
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
# SIMON SAYS 💻 - GAMING EVENT - Arduino Memory & Audio Pattern Game
## Technical Architecture
Microcontroller Platform: Arduino Uno R3 (ATmega328P)

Input Architecture: 4x Momentary Push Buttons configured with internal pull-up resistors (INPUT_PULLUP), software non-blocking debouncing, and release-wait state machines.

Output Architecture: 4x Colored LEDs driven via digital outputs with current-limiting resistors; 1x Piezo Speaker generating square wave musical tones via standard frequency modulation (tone()).

Randomization: Floating pin analog noise sampling (analogRead(A0)) to seed the pseudo-random generator, ensuring unique sequence generation upon every power cycle.

Timing & Timeout: Non-blocking 5000ms user input window using millis() timing loops to handle inactivity timeouts.

## Core Features & Mechanics1. 
Audio-Visual Sequence PlaybackEach button and LED is tied to a specific musical note frequency ($G_3$, $A_3$, $B_3$, and $C_4$). 

1. When the sequence advances, the controller flashes the associated LED while concurrently outputting the corresponding tone through the piezo buzzer.

2. Progressive Pattern EngineUpon successfully completing a sequence round, the game appends a new random step (0 to 3) to the sequence array, scaling up to a maximum length of 100 levels.
  
3. Failure State & Timeout RecoveryIf an incorrect button is pressed or if the 5-second input timeout elapses, the controller triggers a dedicated failure melody (flashing all LEDs in unison), logs the final level reached to Serial Monitor at 9600 baud, and resets back to Level 1.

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

<img width="1312" height="741" alt="Screenshot 2025-07-03 at 10 51 57 AM" src="https://github.com/user-attachments/assets/755c77fd-e1b2-43dd-99ad-a9724838305b" />

https://drive.google.com/drive/folders/12FowygUPu44nWeBRfpdcKDznqO_vq1hH?usp=drive_link

# SMALL DEMOS AND PROPOSALS
## EGA WEBSITE ENHANCEMENTS
Managed and delivered various STEM-based initiatives in the UAE, including AI, robotics, sustainability and entrepreneurship; managed scope, timelines and stakeholder engagement from planning to execution.

Concurrently coordinated end-to-end project life cycles for multiple projects, apply structured project management practices for on-time delivery and quality through the technical and educational programs

https://drive.google.com/drive/folders/1VXCQt6_N0C5eDBFyvMH5nesWOBRlNz6n?usp=drive_link
<img width="400" height="393" alt="final website improvemnets prototype" src="https://github.com/user-attachments/assets/d9077899-066c-4c68-8192-775c08e2bf4d" />
<img width="400" height="325" alt="final prototype" src="https://github.com/user-attachments/assets/3cde7fb6-6a30-4596-9784-54def105013c" />


# HIT (Hybrid Intersection Technology) — RTA Mobility Innovation Challenge

HIT introduces a new decentralized AI Edge Mesh layer on top of Dubai's current traffic signals network that reduces emergency delays, slow centralized responses, snake-effect congestion and wasted green time. Each of the smart edge boxes was equipped with a camera, speed sensor, AI processor, Safety Kernel, mesh module and V2I receiver, which were installed on existing signal poles and communicate with each other locally in real-time while simultaneously reporting to the Central Hub for oversight. HIT is not meant to supplant RTA's SCOOT/UTC systems; it's meant to augment them, reducing the amount of data being loaded at the hub level and permitting decisions at the junction level and prioritizing emergency corridors to be made faster. The proposed location is a simulated pilot in a 3–5 junction corridor, requesting permission to do so.

<img width="1010" height="567" alt="PHOTO-2026-07-05-13-31-06" src="https://github.com/user-attachments/assets/5ab6e79e-f53c-4eb7-b87a-a258f121ccd1" />



