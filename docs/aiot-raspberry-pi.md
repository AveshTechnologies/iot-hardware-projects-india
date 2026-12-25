# AIoT, Edge Vision & Raspberry Pi Projects — Hardware Architecture & Pinout Index (26 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/aiot-edge-vision-raspberry-pi/](https://aveshtech.in/projects/category/aiot-edge-vision-raspberry-pi/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1092` | [Raspberry Pi License Plate Recognition (ANPR) Smart Gate](#avesh-proj-1092) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/raspberry-pi-license-plate-recognition-anpr-gate/) |
| `AVESH-PROJ-1093` | [Edge AI Face Recognition Attendance System](#avesh-proj-1093) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/edge-ai-face-recognition-attendance-system/) |
| `AVESH-PROJ-1094` | [AIoT Plant Leaf Disease & Chlorophyll Detection Scanner](#avesh-proj-1094) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/aiot-plant-leaf-disease-chlorophyll-scanner/) |
| `AVESH-PROJ-1095` | [Raspberry Pi Offline Voice Assistant for Home Control](#avesh-proj-1095) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/raspberry-pi-offline-voice-assistant-home-control/) |
| `AVESH-PROJ-1096` | [AIoT Smart Retail Shelf Stock & Customer Counter](#avesh-proj-1096) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/aiot-smart-retail-shelf-stock-customer-counter/) |
| `AVESH-PROJ-1097` | [Edge AI Helmet & PPE Safety Compliance Camera](#avesh-proj-1097) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/edge-ai-helmet-ppe-safety-compliance-camera/) |
| `AVESH-PROJ-1098` | [IoT Autonomous Line-Following & Obstacle-Avoiding Delivery Bot](#avesh-proj-1098) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-autonomous-line-following-obstacle-delivery-bot/) |
| `AVESH-PROJ-1099` | [ESP32-CAM Wi-Fi FPV Surveillance Rover](#avesh-proj-1099) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp32-cam-wifi-fpv-surveillance-rover/) |
| `AVESH-PROJ-1100` | [AIoT Smart Waste Segregation Bin (Metal, Wet, Dry)](#avesh-proj-1100) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/aiot-smart-waste-segregation-bin-metal-wet-dry/) |
| `AVESH-PROJ-1101` | [Raspberry Pi Network-Wide Ad Blocker & Home IoT Hub](#avesh-proj-1101) | Raspberry Pi | Intermediate | [Specs & Kit](https://aveshtech.in/projects/raspberry-pi-network-wide-ad-blocker-iot-hub/) |
| `AVESH-PROJ-1102` | [AIoT Wildlife & Stray Animal Intrusion Deterrent Camera](#avesh-proj-1102) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/aiot-wildlife-stray-animal-intrusion-deterrent/) |
| `AVESH-PROJ-1103` | [Smart Gesture-Controlled Robotic Arm over Wi-Fi](#avesh-proj-1103) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-gesture-controlled-robotic-arm-wifi/) |
| `AVESH-PROJ-1104` | [IoT Piezoelectric Impact & Force Waveform Analyzer](#avesh-proj-1104) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-piezoelectric-impact-force-waveform-analyzer/) |
| `AVESH-PROJ-1105` | [Raspberry Pi Weather Satellite (NOAA) Image Receiver](#avesh-proj-1105) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/raspberry-pi-weather-satellite-noaa-receiver/) |
| `AVESH-PROJ-1106` | [ESP32-CAM Real-Time Snapshot Camera with OLED Live Trigger](#avesh-proj-1106) | ESP32-CAM | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp32-cam-oled-snapshot-camera-kit/) |
| `AVESH-PROJ-1109` | [ESP32 Handheld Retro Arcade Console with TFT Screen & Audio](#avesh-proj-1109) | ESP32 / ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp32-handheld-retro-gaming-console-tft/) |
| `AVESH-PROJ-1115` | [4WD Transparent Acrylic Pan-Scan Autonomous Telemetry Rover](#avesh-proj-1115) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/4wd-acrylic-pan-scan-autonomous-rover/) |
| `AVESH-PROJ-1134` | [Dual-Joystick Arduino Uno Two-Player OLED Arcade Console Kit](#avesh-proj-1134) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/dual-joystick-oled-two-player-arcade/) |
| `AVESH-PROJ-1135` | [Wireless Telemetry Rover with Onboard 16x2 LCD & RF Radio Link](#avesh-proj-1135) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/wireless-telemetry-rover-onboard-lcd-radio/) |
| `AVESH-PROJ-1145` | [3D-Printed Ultrasonic Biped Walking & Dancing Otto Companion Robot](#avesh-proj-1145) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/3d-printed-otto-biped-ultrasonic-robot/) |
| `AVESH-PROJ-1149` | [Arduino Nano 8-Servo Acrylic Quadruped Spider Walker with Sonar](#avesh-proj-1149) | Arduino Nano | Advanced | [Specs & Kit](https://aveshtech.in/projects/arduino-nano-8-servo-spider-walker-bot/) |
| `AVESH-PROJ-1153` | [Arduino Mega 2560 High-Speed SPI Color TFT Graphics & Starfield Rig](#avesh-proj-1153) | Arduino Mega 2560 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/arduino-mega-spi-tft-graphics-shield/) |
| `AVESH-PROJ-1154` | [6-Servo Animatronic Robotic Eyes Mechanism with PCA9685 I2C Driver](#avesh-proj-1154) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/6-servo-animatronic-eyes-pca9685-mechanism/) |
| `AVESH-PROJ-1158` | [Compact Breadboard-Chassis Telemetry & Obstacle-Avoiding Micro-Bot](#avesh-proj-1158) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/compact-breadboard-chassis-ultrasonic-bot/) |
| `AVESH-PROJ-1162` | [OLED-Face Articulated 3D-Printed 6-Servo Biped Companion Robot](#avesh-proj-1162) | ESP32 / Arduino Nano | Advanced | [Specs & Kit](https://aveshtech.in/projects/oled-face-articulated-biped-companion-robot/) |
| `AVESH-PROJ-1164` | [Raspberry Pi OpenCV Line-Follower & Live CSI Camera Patrol Rover](#avesh-proj-1164) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/raspberry-pi-opencv-csi-camera-patrol-rover/) |

---

## <a id="avesh-proj-1092"></a>AVESH-PROJ-1092 — Raspberry Pi License Plate Recognition (ANPR) Smart Gate

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4 (2GB/4GB), Pi Camera, SG90 Boom Gate, Ultrasonic, Display
- **Reference Page:** https://aveshtech.in/projects/raspberry-pi-license-plate-recognition-anpr-gate/ (DIY Kit ₹15,499 / Assembled ₹16,398)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B (2GB/4GB Ready) + Armor Cooling Case | Runs real-time OpenCV Contour + OCR plate pipeline | 1 |
| Raspberry Pi 5MP/8MP Camera Module + Flex Cable + 3D Stand | Sharp license plate capture at boom gate entry | 1 |
| Ultrasonic Approach Trigger + SG90 Barrier Gate + Status LEDs | Triggers OCR scan only when car stops at gate | 1 |
| 32GB Pre-Flashed OpenCV/Tesseract OS SD + 5V 3A Official PSU | Ships with working Indian plate whitelist demo! | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| Raspberry Pi 5MP/8MP Camera Module + Flex Cable + 3D Stand | MIPI CSI-2 | `15-pin CSI Ribbon` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| Ultrasonic Approach Trigger + SG90 Barrier Gate + Status LEDs | TRIG / ECHO Pulse | `GPIO17/Pin 11, GPIO27/Pin 13` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| 32GB Pre-Flashed OpenCV/Tesseract OS SD + 5V 3A Official PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Pre-imaged 32GB Raspberry Pi OS boots straight into our tuned OpenCV + Tesseract ANPR service without dependency compile failures.
2. Approach ultrasonic sensor wakes crisp full-res Pi Camera frame capture only when vehicles pause at the boom lane.
3. Edge contour & aspect-ratio morphological filters isolate rectangular metallic license plates away from headlights and bumpers.
4. Perspective-warped plate crops run fast character segmentation and regex cleanups tailored to Indian state codes (`MH`, `DL`, `PB`, `HR`, `CH`).

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1093"></a>AVESH-PROJ-1093 — Edge AI Face Recognition Attendance System

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4 (2GB), Pi Camera / Webcam, Relay Lock, MicroSD AI Image
- **Reference Page:** https://aveshtech.in/projects/edge-ai-face-recognition-attendance-system/ (DIY Kit ₹15,349 / Assembled ₹16,248)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B + Dual-Fan Armor Cooling Case | Smooth local 128-D face embedding inference | 1 |
| HD Pi Camera / USB UVC Wide Camera + Angled Kiosk Mount | Clean low-latency facial capture at desk height | 1 |
| Door Lock Relay + Entry Chime + Status RGB LED Indicator | Optionally unlocks studio doors on verified faces | 1 |
| 32GB Pre-Flashed OpenCV/Dlib AI SD Card + 5V 3A Certified PSU | Ready CSV/Google Sheet export + Anti-Spoof Blink check | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| HD Pi Camera / USB UVC Wide Camera + Angled Kiosk Mount | USB 2.0/3.0 | `USB Host Port` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| Door Lock Relay + Entry Chime + Status RGB LED Indicator | 1-Ch Opto GPIO | `GPIO17/Pin 11` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 32GB Pre-Flashed OpenCV/Dlib AI SD Card + 5V 3A Certified PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A pre-built Linux SD image initializes dlib/MobileFaceNet ONNX face embedding extraction cleanly at startup.
2. Web portal lets admins enroll fresh students/employees quickly from 3 clean camera snapshots without editing Python code.
3. On approach, rapid eye-blink / subtle landmark variation verifies a real live human face instead of a static smartphone selfie.
4. 128-dimensional Euclidean distance matching identifies registered personnel cleanly across mild glasses or beard shifts.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1094"></a>AVESH-PROJ-1094 — AIoT Plant Leaf Disease & Chlorophyll Detection Scanner

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4, Pi Camera + Leaf Macro Light Box, TCS3200/Color Ref
- **Reference Page:** https://aveshtech.in/projects/aiot-plant-leaf-disease-chlorophyll-scanner/ (DIY Kit ₹15,499 / Assembled ₹16,398)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B (2GB) + Thermal Case | Runs MobileNetV2 TFLite plant disease classifier offline | 1 |
| Pi Camera Module + Crisp White Macro Inspection Hood | Standardized glare-free botanical leaf capture bed | 1 |
| TCS3200 Spectral Color Ratio Helper (Leaf Greenness/Nitrogen) | Quantitative RGB greenness index correlating SPAD chlorophyll | 1 |
| 32GB Pre-Flashed TFLite Botanical AI SD + 5V 3A PSU | Pre-loaded PlantVillage multi-crop disease TFLite weights | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| Pi Camera Module + Crisp White Macro Inspection Hood | MIPI CSI-2 | `15-pin CSI Ribbon` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| TCS3200 Spectral Color Ratio Helper (Leaf Greenness/Nitrogen) | Freq-Out Digital | `GPIO17/Pin 11, GPIO27/Pin 13, GPIO22/Pin 15` | 3.3V / 5V + GND | Shield white LED ring from ambient glare and store RGB white/black reference counts. |
| 32GB Pre-Flashed TFLite Botanical AI SD + 5V 3A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A matte black 3D inspection chamber illuminates dropped leaves uniformly with neutral white LEDs—banning outdoor glare inconsistencies.
2. Pi Camera captures crisp cropped leaf scans processed locally by quantized MobileNetV2 TFLite inference inside `< 400ms`.
3. Simultaneously, spectral RGB greenness ratios (`G - R / G + R`) benchmark leaf chlorophyll richness for Nitrogen fertilizer insights.
4. Web portal & printable diagnosis readout present disease class, confidence %, and actionable ICAR-aligned organic/chemical cure steps.

> **Bench Tip:** Shield optical sensors from direct overhead flicker/sunlight and capture fresh white/black or ambient baseline thresholds inside the final demonstration room.

---

## <a id="avesh-proj-1095"></a>AVESH-PROJ-1095 — Raspberry Pi Offline Voice Assistant for Home Control

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4, USB Condenser Mic, 3W Amplifier Speaker, 4-Ch Relay
- **Reference Page:** https://aveshtech.in/projects/raspberry-pi-offline-voice-assistant-home-control/ (DIY Kit ₹15,349 / Assembled ₹16,248)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B (2GB) + Heatsink Armor Case | Runs Vosk/Whisper + Piper TTS 100% privately offline | 1 |
| Sensitive USB Omnidirectional Mic + Compact Powered Speaker | Clean far-field wake-word capture & clear voice replies | 1 |
| 4-Channel Opto-Isolated Relay Board (GPIO Appliance Switch) | Direct low-latency hardware switching (`<150ms`) | 1 |
| 32GB Pre-Flashed Vosk Offline AI OS Card + 5V 3A PSU | Works completely disconnected from the internet! | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| Sensitive USB Omnidirectional Mic + Compact Powered Speaker | Analog Input | `External ADS1115 via I2C1 (Pi has no native ADC)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 4-Channel Opto-Isolated Relay Board (GPIO Appliance Switch) | 4-Ch Opto GPIO | `GPIO17/Pin 11, GPIO27/Pin 13, GPIO22/Pin 15, GPIO23/Pin 16` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 32GB Pre-Flashed Vosk Offline AI OS Card + 5V 3A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A pre-configured 32GB Linux image boots headless Vosk lightweight acoustic model directly in RAM (`~350MB footprint`).
2. USB microphone continuously monitors lightweight local wake phrases strictly in volatile buffers—never recording or uploading audio.
3. Upon wake trigger, spoken intent phrases parse locally cleanly matching room light, fan, socket, and status queries.
4. Direct Raspberry Pi GPIO signals switch the 4-channel opto-isolated relay board instantly under 150ms—faster than cloud Alexa roundtrips!

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1096"></a>AVESH-PROJ-1096 — AIoT Smart Retail Shelf Stock & Customer Counter

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4 (2GB), HD USB Webcam, Pre-Flashed MobileNet-SSD OS
- **Reference Page:** https://aveshtech.in/projects/aiot-smart-retail-shelf-stock-customer-counter/ (DIY Kit ₹15,399 / Assembled ₹16,298)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B + Cooling Case | Runs MobileNet-SSD / OpenCV Centroid Tracker | 1 |
| Full-HD UVC Autofocus USB Webcam + Adjustable Desk Mount | Dual aisle footfall & shelf empty-gap vision | 1 |
| 32GB Pre-Flashed OpenCV Retail Vision SD + 5V 3A PSU | Outputs live Footfall In/Out & Empty-Shelf ROI% | 1 |
| Local Piezo Restock Alert + Web Analytics UI | Flags popular shelves running under 25% full | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| Full-HD UVC Autofocus USB Webcam + Adjustable Desk Mount | USB 2.0/3.0 | `USB Host Port` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| 32GB Pre-Flashed OpenCV Retail Vision SD + 5V 3A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Local Piezo Restock Alert + Web Analytics UI | Analog Input | `External ADS1115 via I2C1 (Pi has no native ADC)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |

### Architecture & Signal Flow

1. A pre-configured Linux image runs optimized MobileNet-SSD / OpenCV people-centroid tracking cleanly at real-time edge FPS.
2. Virtual line-crossing logic discriminates bidirectional doorway movement (`Entries`, `Exits`, and Current Store Crowd Occupancy).
3. User-selectable rectangular Shelf Zones compare live calibrated frame histograms & background edges against Full-Shelf baseline snapshots.
4. When shelf voids cross >70% missing merchandise for 2 minutes (filtering transient browsing shoppers cleanly), a Restock Alert flags the exact aisle.

> **Bench Tip:** For AIoT Smart Retail Shelf Stock & Customer Counter, never connect 5V sensor outputs directly to Raspberry Pi 3.3V GPIO headers without a logic level shifter or voltage divider, and confirm zero throttling with `vcgencmd get_throttled`.

---

## <a id="avesh-proj-1097"></a>AVESH-PROJ-1097 — Edge AI Helmet & PPE Safety Compliance Camera

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4 / 5, Pi Camera, Safety Siren/Relay, PPE Vision SD
- **Reference Page:** https://aveshtech.in/projects/edge-ai-helmet-ppe-safety-compliance-camera/ (DIY Kit ₹18,549 / Assembled ₹19,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 (4GB) / Pi 5 Ready Edge Inference Unit + Cooler | Executes ONNX/TFLite YOLOv8n PPE safety model | 1 |
| Pi Camera 8MP/5MP High-Clarity Lens + Swivel Mount | Detects Hard-Hat Helmet + Hi-Vis Safety Vest | 1 |
| Site Entry Turnstile Lock Relay + Beacon Siren | Refuses zone turnstile entry without full PPE! | 1 |
| 32GB Pre-Flashed PPE ONNX Vision Card + 5V 3A Official PSU | Ships with verified YOLOv8n Hard-Hat/Vest model | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi 4 (4GB) / Pi 5 Ready Edge Inference Unit + Cooler | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Pi Camera 8MP/5MP High-Clarity Lens + Swivel Mount | MIPI CSI-2 | `15-pin CSI Ribbon` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| Site Entry Turnstile Lock Relay + Beacon Siren | 1-Ch Opto GPIO | `GPIO17/Pin 11` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 32GB Pre-Flashed PPE ONNX Vision Card + 5V 3A Official PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A pre-installed 32GB Linux image initializes fast NCNN/ONNX Runtime PPE detection cleanly on boot without pip build headaches.
2. Camera continuously frames entering workers at the dock turnstile zone cleanly under normal indoor/outdoor shed lighting.
3. Inference classifies bounding boxes for `Person`, `Hardhat`, `No-Hardhat`, and `Safety Vest` across live frames.
4. Compliant workers trigger green status LEDs and pulse the isolated entry turnstile unlock relay automatically.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1098"></a>AVESH-PROJ-1098 — IoT Autonomous Line-Following & Obstacle-Avoiding Delivery Bot

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, 5-Ch PID IR Line Array, L298N, 4x Geared Motors, HC-SR04, Tray
- **Reference Page:** https://aveshtech.in/projects/iot-autonomous-line-following-obstacle-delivery-bot/ (DIY Kit ₹5,899 / Assembled ₹6,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi + Web Fleet Dispatch AGV Controller | Monitors station calls, PID gain sliders & battery | 1 |
| 5-Channel Precision IR Array + HC-SR04 Collision Ultrasonic | Proportional PID corner tracking + safe person pause | 1 |
| 4WD Geared Motor Chassis + Dual L298N Driver + Payload Tray | Sturdy hospital/restaurant delivery deck platform | 1 |
| Dual 18650 Battery Pack + Protection BMS + Track Floor Tape | Ships with black guidance tape + RFID/Station triggers | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi + Web Fleet Dispatch AGV Controller | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 5-Channel Precision IR Array + HC-SR04 Collision Ultrasonic | TRIG / ECHO Pulse | `GPIO25, GPIO26` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| 4WD Geared Motor Chassis + Dual L298N Driver + Payload Tray | PWM + Direction | `GPIO27, GPIO14, GPIO13, GPIO4` | 7.4V–12V Drive Rail | Remove L298N 5V jumper if powering MCU independently above 12V; use star-ground wiring. |
| Dual 18650 Battery Pack + Protection BMS + Track Floor Tape | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 5-channel optical floor sensor computes continuous weighted lateral line error (`-2.0` to `+2.0`) across tight corridor turns.
2. Real-time PID controller adjusts differential Left/Right L298N PWM speeds smoothly without jerky overshooting—tunable live via Wi-Fi sliders!
3. Front HC-SR04 ultrasonic scanning halts motors politely whenever obstacles stand under 25cm, resuming automatically once path clears.
4. Side optical station markers count intersection bars (`Station 1, Station 2, Home Dock`) accurately to stop cleanly beside the target desk.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1099"></a>AVESH-PROJ-1099 — ESP32-CAM Wi-Fi FPV Surveillance Rover

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32-CAM + ESP32/Drive Bridge, L298N, 4WD Chassis, Pan Servo, Flashlight
- **Reference Page:** https://aveshtech.in/projects/esp32-cam-wifi-fpv-surveillance-rover/ (DIY Kit ₹6,099 / Assembled ₹6,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32-CAM OV2640 + External High-Gain Antenna + Pan Servo | Smooth browser live MJPEG video + 180° camera pan | 1 |
| L298N Dual H-Bridge Driver + Regulated 5V Buck Isolation | Eliminates motor brownouts resetting Wi-Fi stream! | 1 |
| 4WD Heavy-Grip Robot Chassis + 4x BO Motors + Rubber Wheels | Climbs rugs & inspection crawlspaces cleanly | 1 |
| Dual 18650 Pack + High-Power Flashlight LED + USB Prog Base | On-screen touch joystick & night inspection beam | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32-CAM OV2640 + External High-Gain Antenna + Pan Servo | DVP 8-bit Parallel | `Dedicated Camera Bus (GPIO0/5/18–39)` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| L298N Dual H-Bridge Driver + Regulated 5V Buck Isolation | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Dual 18650 Pack + High-Power Flashlight LED + USB Prog Base | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-current 7.4V dual-18650 lithium supply feeds motors natively while an isolated regulator protects the ESP32-CAM Wi-Fi chip cleanly against inductive drops.
2. External IPEX antenna sustains crisp live VGA/QVGA video frames smoothly through walls across normal home/campus corridors.
3. Hosting an internal WebSocket / HTTP control UI directly on ESP32 lets any mobile phone steer effortlessly with zero external app install.
4. Touch controls drive tank-turn differential steering (`L298N PWM Speed Control`) alongside a smooth 180-degree camera panning servo.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1100"></a>AVESH-PROJ-1100 — AIoT Smart Waste Segregation Bin (Metal, Wet, Dry)

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno/ESP32, Inductive Metal Sensor, Capacitive Moisture, IR + Dual Servos
- **Reference Page:** https://aveshtech.in/projects/aiot-smart-waste-segregation-bin-metal-wet-dry/ (DIY Kit ₹6,249 / Assembled ₹7,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 / Arduino Mega/Uno Hybrid Telemetry Sorter | Runs multi-sensor drop cascade + tracks bin shares% | 1 |
| LJ12A3-4-Z/BX Industrial Inductive Metal Proximity Sensor | Senses aluminum cans, steel clips & foil packets reliably | 1 |
| Capacitive Touch/Moisture Drop Plate + IR Arrival Photogate | Separates Wet organic peels vs Dry paper/plastics | 1 |
| 2x High-Torque Servos (Rotating Carousel + Trapdoor Dump) | Physically drops trash into 3 separate Metal/Wet/Dry bins | 2 |
| 16x2 LCD Prompt + 3-Compartment 3D Turntable Carousel Frame | Complete interactive tabletop 3-bin sorter rig | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 / Arduino Mega/Uno Hybrid Telemetry Sorter | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| LJ12A3-4-Z/BX Industrial Inductive Metal Proximity Sensor | Digital GPIO | `D4` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Capacitive Touch/Moisture Drop Plate + IR Arrival Photogate | Analog Voltage | `A0` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 16x2 LCD Prompt + 3-Compartment 3D Turntable Carousel Frame | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Trash item placed onto the waiting inspection trapdoor trips an IR arrival sensor and begins a calm 1-second sensor stabilize scan.
2. Stage 1 polls the LJ12A3-4-Z/BX electromagnetic eddy-current probe (through safe 5V-to-3.3V divider) to catch steel/aluminum metals instantaneously.
3. Stage 2 reads capacitive dielectric conductivity across the drop chute to separate damp kitchen waste (`Wet Green`) cleanly from dry plastic/paper (`Dry Blue`).
4. Step-and-Hold turntable servo aligns the exact target bin slot (`Metal`, `Wet`, `Dry`) seamlessly underneath the drop chute.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1101"></a>AVESH-PROJ-1101 — Raspberry Pi Network-Wide Ad Blocker & Home IoT Hub

- **Controller:** Raspberry Pi | **Difficulty:** Intermediate | **Hardware Summary:** Raspberry Pi Zero 2 W / Pi 4, 3D Mini Tower OLED Stats Case, Pre-Flashed SD
- **Reference Page:** https://aveshtech.in/projects/raspberry-pi-network-wide-ad-blocker-iot-hub/ (DIY Kit ₹9,849 / Assembled ₹10,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi Zero 2 W / Pi 4 Quad-Core Mini Server Board | Silent low-watt 24x7 home DNS + Mosquitto MQTT hub | 1 |
| 0.96" I2C Mini Server OLED Status Screen + PWM Fan Case | Shows Live Queries Blocked %, CPU Temp & Local IP | 1 |
| 32GB High-Endurance Class-10 Pre-Flashed Pi-hole + MQTT SD | Instant plug-to-router setup (<5 mins config) | 1 |
| USB Ethernet Adapter + Braided 5V PSU + Setup Guide | Zero-dropout wired LAN router stability option | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi Zero 2 W / Pi 4 Quad-Core Mini Server Board | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 0.96" I2C Mini Server OLED Status Screen + PWM Fan Case | I2C (0x3C) | `GPIO2/Pin 3 (SDA1), GPIO3/Pin 5 (SCL1)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| USB Ethernet Adapter + Braided 5V PSU + Setup Guide | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-endurance pre-configured 32GB Linux image boots pre-tuned Pi-hole DNS + Unbound + Mosquitto MQTT + Node-RED services smoothly.
2. Plugging into any Airtel/Jio router via USB-Ethernet (or 2.4GHz static Wi-Fi) intercepts tracking domain queries (`ads.*`, telemetry pings) instantaneously across all LAN devices.
3. An integrated front 0.96" OLED mini-server screen updates real-time IP address, CPU temperature, and `% Ads Blocked Today` without opening a laptop.
4. Built-in local Mosquitto MQTT (`port 1883`) lets unlimited ESP32/ESP8266 projects talk cleanly on LAN under 5ms without paid cloud brokers.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1102"></a>AVESH-PROJ-1102 — AIoT Wildlife & Stray Animal Intrusion Deterrent Camera

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4, NoIR Night-Vision Camera + 850nm IR Array, Relay Horn, SD
- **Reference Page:** https://aveshtech.in/projects/aiot-wildlife-stray-animal-intrusion-deterrent/ (DIY Kit ₹15,749 / Assembled ₹16,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B + Armor Case | Runs MobileNet/YOLOv8 Animal Class Verification | 1 |
| Raspberry Pi NoIR Night Camera + Dual High-Power 850nm IR LEDs | Sees clearly across pitch-black crop fields at 10m | 1 |
| PIR Wake Trigger + High-Output Deterrent Horn/Floodlight Relay | Fires deterrent ONLY on cattle/boar/leopard—not humans! | 1 |
| 32GB Pre-Flashed Wildlife TFLite OS SD + 5V 3A PSU | Pushes labeled crop-raid photo proofs over Telegram/Wi-Fi | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| PIR Wake Trigger + High-Output Deterrent Horn/Floodlight Relay | Digital GPIO | `GPIO17/Pin 11` | 3.3V / 5V + GND | Allow 30–60s thermal settling after boot; tune sensitivity/delay pots conservatively. |
| 32GB Pre-Flashed Wildlife TFLite OS SD + 5V 3A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A light-dependent resistor engages dual invisible 850nm infrared spotlights automatically at sunset so NoIR optics record crisp monochrome field scenes.
2. Pre-loaded quantized MobileNet-SSD / YOLO classification inspects moving nighttime blobs inside 400ms directly on the Pi 4.
3. Class verification filters wind-blown corn leaves, dogs, and farm workers away from real agricultural crop-raiding animals.
4. Upon animal confirmation, heavy-duty relay switches high-lumen field scare floodlights + non-lethal acoustic deterrent horns instantaneously.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1103"></a>AVESH-PROJ-1103 — Smart Gesture-Controlled Robotic Arm over Wi-Fi

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** 2x ESP32 (Glove IMU + 4-DOF Arm Base), PCA9685, 4x MG90S/MG995 Servos, PSU
- **Reference Page:** https://aveshtech.in/projects/smart-gesture-controlled-robotic-arm-wifi/ (DIY Kit ₹8,349 / Assembled ₹9,248)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x ESP32 DevKit v1 Boards (Hand Teleoperation Glove + Arm Base) | Ultra-low-latency <15ms ESP-NOW wireless control | 2 |
| 4-DOF Articulated 3D Robotic Arm Frame + Claw Gripper | Base Waist + Shoulder + Elbow + Parallel Claw | 1 |
| 4x High-Torque Metal-Gear Servos + PCA9685 16-Ch I2C Driver | Jitter-free hardware 12-bit PWM servo control + external 5V PSU | 1 |
| MPU6050 Hand-Tilt IMU + Flex Grip Trigger + 5V 4A Arm PSU | Tilt wrist to lift arm, squeeze finger to clamp object! | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| 2x ESP32 DevKit v1 Boards (Hand Teleoperation Glove + Arm Base | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 4x High-Torque Metal-Gear Servos + PCA9685 16-Ch I2C Driver | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| MPU6050 Hand-Tilt IMU + Flex Grip Trigger + 5V 4A Arm PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A wearable Glove ESP32 reads complementary-filtered Pitch & Roll angles from an MPU6050 alongside a thumb/index pinch-grip flex/tactile input.
2. Exponential low-pass smoothing eliminates natural human hand jitter cleanly before beaming wireless structs over peer-to-peer ESP-NOW.
3. The heavy Robotic Arm Base receives targets under 15ms and computes safe structural angle bounds preventing self-collision crashes.
4. PCA9685 offloads jitter-free 50Hz hardware PWM duty timing independently of Wi-Fi interrupts, backed by a dedicated 5V 4A servo PSU.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1104"></a>AVESH-PROJ-1104 — IoT Piezoelectric Impact & Force Waveform Analyzer

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** NodeMCU ESP8266 / ESP32, Brass Piezo Discs, LM358 Dual Op-Amp Conditioner
- **Reference Page:** https://aveshtech.in/projects/iot-piezoelectric-impact-force-waveform-analyzer/ (DIY Kit ₹3,949 / Assembled ₹4,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 / ESP32 High-Speed ADC Capture MCU | Streams microsecond impact transients live via WebSockets | 1 |
| LM358 / MCP6002 Dual Op-Amp Precision Charge/Envelope Amp | Safe clamping + gain trim + peak-hold envelope stage | 1 |
| 3x Brass Piezoelectric Disc Transducers (27mm/35mm) + Res/Zener | Protected via 3.3V Zener diodes against high piezo spikes | 3 |
| Custom Impact Test Pad + Web Oscilloscope Live Viewer | Measures impact Newton force curves & impulse area! | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 / ESP32 High-Speed ADC Capture MCU | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 3x Brass Piezoelectric Disc Transducers (27mm/35mm) + Res/Zene | Analog Input | `A0 (10-bit 0–3.3V divider)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A 1M-ohm bleed resistor + bidirectional 3.3V Zener clamp tames raw piezoelectric ceramic voltage bursts safely ahead of analog electronics.
2. LM358 dual op-amp buffers high transducer impedance, adds adjustable potentiometer gain, and provides a dual raw-vs-envelope output.
3. High-speed ESP ADC sampling captures damped ringing impulse envelopes (`τ ~ 40ms`) across drop weights and finger knocks cleanly.
4. Live WebSocket packets draw interactive scrolling waveforms in Chrome showing Peak Volts, Impulse Integral Area (`N·s`), and Energy Class.

> **Bench Tip:** For IoT Piezoelectric Impact & Force Waveform Analyzer, avoid pulling NodeMCU boot-strapping pins (D3/GPIO0, D4/GPIO2, D8/GPIO15) to unexpected levels at power-on so flashing and cold resets succeed reliably.

---

## <a id="avesh-proj-1105"></a>AVESH-PROJ-1105 — Raspberry Pi Weather Satellite (NOAA) Image Receiver

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4, RTL-SDR V3/V4 Receiver, 137MHz V-Dipole Antenna, SD
- **Reference Page:** https://aveshtech.in/projects/raspberry-pi-weather-satellite-noaa-receiver/ (DIY Kit ₹19,449 / Assembled ₹20,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B (2GB/4GB) + Dual-Fan Case | Tracks TLE orbits + decodes live APT weather images | 1 |
| Genuine RTL2832U + R820T2/R860 RTL-SDR USB Receiver Dongle | High-stability 1PPM TCXO 137MHz VHF ground radio | 1 |
| Telescopic V-Dipole 137MHz Tuned Satellite Antenna + Coax Kit | 120-degree horizontal polarization tuned exactly for ~53cm legs | 1 |
| 32GB Pre-Flashed SatDump/Predict Ground Station SD + 5V 3A PSU | Zero manual DSP config—ships with automated pass scheduler! | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| 32GB Pre-Flashed SatDump/Predict Ground Station SD + 5V 3A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A pre-built Linux SD card updates Keplerian Two-Line Element (`TLE`) satellite orbit tracks automatically whenever connected briefly to Wi-Fi.
2. Extend both telescopic stainless dipole elements cleanly to `53.4 cm` forming a flat 120-degree horizontal V oriented roughly North-South outdoors.
3. Whenever an overhead pass rises cleanly past 20 degrees elevation over India, SatDump launches the RTL-SDR automatically correcting Doppler shift.
4. Automatic Picture Transmission (`APT`) audio sweeps demodulate cleanly into crisp 2400Hz subcarrier grayscale visible + thermal-IR imagery.

> **Bench Tip:** Confirm wheel/rotor spin polarity at 30% duty cycle before full speed tests and account for the ~1.4V–2V bipolar drop across L298N H-bridge outputs when sizing battery packs.

---

## <a id="avesh-proj-1106"></a>AVESH-PROJ-1106 — ESP32-CAM Real-Time Snapshot Camera with OLED Live Trigger

- **Controller:** ESP32-CAM | **Difficulty:** Intermediate | **Hardware Summary:** ESP32-CAM OV2640, 0.96" I2C OLED, Tactile Shutter, FTDI
- **Reference Page:** https://aveshtech.in/projects/esp32-cam-oled-snapshot-camera-kit/ (DIY Kit ₹4,649 / Assembled ₹5,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32-CAM AI-Thinker Board + OV2640 2MP Camera | PSRAM Wi-Fi vision module + SD slot | 1 |
| 0.96-Inch SSD1306 I2C OLED Status Display | Live frame count & IP readout | 1 |
| FT232RL USB-to-TTL Programmer & Tactile Shutter Switch | Bootloader flasher + hardware trigger | 1 |
| 400-Point Solderless Breadboard & 5V 2A Regulator Module | Brownout-free regulated camera rail | 1 |
| 16GB Class-10 microSD Card & Silicone Jumper Harness | Local JPEG burst capture storage | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32-CAM | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32-CAM AI-Thinker Board + OV2640 2MP Camera | DVP 8-bit Parallel | `Dedicated Camera Bus (GPIO0/5/18–39)` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| 0.96-Inch SSD1306 I2C OLED Status Display | I2C (0x3C) | `GPIO14 (SDA-SW), GPIO15 (SCL-SW)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| FT232RL USB-to-TTL Programmer & Tactile Shutter Switch | Digital Pull-Up | `GPIO12` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A regulated 5V supply stabilizes ESP32-CAM PSRAM and camera sensor peaks so brownout resets stay eliminated.
2. Pressing the debounced tactile shutter GPIO pulls the capture interrupt low and triggers an OV2640 exposure frame.
3. Frame buffers encode to hardware JPEG inside PSRAM and stream over SPI onto the FAT32 microSD card.
4. The SSD1306 OLED updates live Wi-Fi IP address, capture index, and storage health over software I2C pins.

> **Bench Tip:** ESP32-CAM Wi-Fi JPEG bursts draw short spikes near 400–500mA: use a clean 5V/2A feed on the 5V pin and solder a 470µF electrolytic across 5V/GND to eliminate brownout detector loops.

---

## <a id="avesh-proj-1109"></a>AVESH-PROJ-1109 — ESP32 Handheld Retro Arcade Console with TFT Screen & Audio

- **Controller:** ESP32 / ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** ESP MCU, 3.5" SPI TFT, D-Pad Buttons, Buzzer, TP4056
- **Reference Page:** https://aveshtech.in/projects/esp32-handheld-retro-gaming-console-tft/ (DIY Kit ₹5,449 / Assembled ₹6,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| High-Speed ESP Wi-Fi Controller + PSRAM Graphics Driver | 60fps SPI DMA framebuffer engine | 1 |
| 3.5-Inch 480x320 ILI9488 SPI Color TFT LCD Panel | Vibrant crisp handheld game display | 1 |
| D-Pad + A/B/Menu Color Tactile Pushbuttons & Caps | Low-bounce ergonomic console controls | 6 |
| Mini 8-Ohm Chassis Speaker + Audio Synth Filter + Perfboard | Chiptune SFX & background tone output | 1 |
| 3.7V Li-Po Cell + TP4056 USB-C Charge/Protect Board | Cordless portable handheld battery stage | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 / ESP8266 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 3.5-Inch 480x320 ILI9488 SPI Color TFT LCD Panel | SPI Display + Touch | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); TFT_CS: GPIO5` | 3.3V / 5V + GND | Use short (<10 cm) SPI leads to avoid screen flicker above 20 MHz clock. |
| 3.7V Li-Po Cell + TP4056 USB-C Charge/Protect Board | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 3.7V Li-Po battery feeds the ESP board and color backlight cleanly through a TP4056 USB protection circuit.
2. Hardware SPI with double-buffered sprites pushes platformer tiles and animations onto the 3.5-inch TFT.
3. Six debounced tactile switches scan D-pad movement, jump, and menu actions inside a dedicated input loop.
4. Timer-driven tone synthesis drives chiptune sound effects through the compact speaker output.

> **Bench Tip:** Inspect lithium cell polarity twice before inserting into holders; never draw >1C sustained current through unprotected cells or charge below 0°C.

---

## <a id="avesh-proj-1115"></a>AVESH-PROJ-1115 — 4WD Transparent Acrylic Pan-Scan Autonomous Telemetry Rover

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, L293D Motor Shield, 4x BO Motors, SG90, 18650
- **Reference Page:** https://aveshtech.in/projects/4wd-acrylic-pan-scan-autonomous-rover/ (DIY Kit ₹6,149 / Assembled ₹7,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 + L293D 4-Channel Motor Shield Stack | Clean direct-pin 4-motor + 2-servo shield | 1 |
| Transparent 4WD Double-Deck Acrylic Chassis + 4x BO Motors | High-traction rubber tires + 1:48 gearboxes | 1 |
| Top Servo Turret + Ultrasonic/IR Scan Head | 180° sweeping path-planning sensor rig | 1 |
| Dual 18650 Li-Ion High-Drain Pack + Holder + Switch | Independent 7.4V propulsion battery power | 1 |
| HC-05 Bluetooth Telemetry Link + Hardware Fasteners | Android joystick + live distance override | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Arduino Uno R3 + L293D 4-Channel Motor Shield Stack | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Top Servo Turret + Ultrasonic/IR Scan Head | TRIG / ECHO Pulse | `D5 (PWM), D6 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| Dual 18650 Li-Ion High-Drain Pack + Holder + Switch | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| HC-05 Bluetooth Telemetry Link + Hardware Fasteners | UART SPP (9600/38400) | `D2 (SoftRX), D3 (SoftTX)` | 5V VCC (3.3V RX Logic) | Use 1kΩ/2kΩ voltage divider on HC-05 RX when wired to a 5V Arduino TX pin. |

### Architecture & Signal Flow

1. A 7.4V dual-18650 pack powers the L293D shield directly while feeding clean regulated 5V to the logic core.
2. During forward cruise, the front ultrasonic head monitors clearance down the center travel lane.
3. If an obstacle enters 25 cm, all four BO geared motors brake cleanly and the servo sweeps 30° and 150°.
4. Firmware measures left vs right free distance and executes a calibrated differential skid-turn toward open space.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1134"></a>AVESH-PROJ-1134 — Dual-Joystick Arduino Uno Two-Player OLED Arcade Console Kit

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, 2x Dual-Axis Thumb Joysticks, 0.96" OLED, Buzzer
- **Reference Page:** https://aveshtech.in/projects/dual-joystick-oled-two-player-arcade/ (DIY Kit ₹3,949 / Assembled ₹4,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller + USB Cable | High-FPS I2C OLED game engine MCU | 1 |
| 2x KY-023 Dual-Axis Analog Thumb Joysticks + Click Keys | Left Player 1 + Right Player 2 paddles | 2 |
| 0.96-Inch 128x64 I2C OLED Monochrome Screen | High-contrast crisp Pong/Arena graphics | 1 |
| 830-Point Solderless Breadboard + Piezo SFX Buzzer | Symmetrical 2-player console layout | 1 |
| Colour-Coded Female-Male Jumper Set + 3 Game Sketches | Includes 2P Pong, Dodge & Snake games | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 Controller + USB Cable | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 0.96-Inch 128x64 I2C OLED Monochrome Screen | I2C (0x3C) | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 830-Point Solderless Breadboard + Piezo SFX Buzzer | Analog Input | `A0` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Player 1 and Player 2 XY joysticks feed continuous 0–1023 analog potentiometer coordinates into Uno A0–A3.
2. Software maps joystick deflection smoothly onto vertical OLED paddle heights without jitter.
3. A real-time physics step advances ball velocity vectors, boundary bounces, and paddle hits every 16ms.
4. Each wall ricochet and point scored fires distinct audible piezo tones while updating player scores.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1135"></a>AVESH-PROJ-1135 — Wireless Telemetry Rover with Onboard 16x2 LCD & RF Radio Link

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, 4WD Acrylic Bot, 16x2 LCD Deck, Wireless RF
- **Reference Page:** https://aveshtech.in/projects/wireless-telemetry-rover-onboard-lcd-radio/ (DIY Kit ₹5,849 / Assembled ₹6,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano + Top Soldered Copper Telemetry Deck | On-chassis status computation unit | 1 |
| 4WD Acrylic Chassis + 4x Geared BO Motors + L298N | Rugged differential rover drivetrain | 1 |
| Onboard 16x2 Backlit LCD Screen (Live Command & Speed) | Readable live status directly atop rover | 1 |
| HC-05 Bluetooth / RF Wireless Transceiver + Voltage Pack | Cable-free mobile drive telemetry | 1 |
| Dual 18650 Battery Bay + Toggle Switch + Wiring | Cordless long-run rover propulsion pack | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Onboard 16x2 Backlit LCD Screen (Live Command & Speed) | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| HC-05 Bluetooth / RF Wireless Transceiver + Voltage Pack | UART SPP (9600/38400) | `D2 (SoftRX), D3 (SoftTX)` | 5V VCC (3.3V RX Logic) | Use 1kΩ/2kΩ voltage divider on HC-05 RX when wired to a 5V Arduino TX pin. |
| Dual 18650 Battery Bay + Toggle Switch + Wiring | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 7.4V dual-18650 bay powers an L298N heavy H-bridge directly beneath the clear top platform.
2. Wireless drive bytes arrive via the onboard RF/Bluetooth receiver UART port and pass checksum filtering.
3. Arduino Nano splits parsed commands to differential left/right motor PWM channels smoothly.
4. Live state strings (e.g., "FWD PWM:210 LINK:OK") update immediately on the top-mounted 16x2 LCD.

> **Bench Tip:** Confirm wheel/rotor spin polarity at 30% duty cycle before full speed tests and account for the ~1.4V–2V bipolar drop across L298N H-bridge outputs when sizing battery packs.

---

## <a id="avesh-proj-1145"></a>AVESH-PROJ-1145 — 3D-Printed Ultrasonic Biped Walking & Dancing Otto Companion Robot

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Orange 3D-Printed Otto Body, Arduino Nano + Shield, 4x SG90, HC-SR04
- **Reference Page:** https://aveshtech.in/projects/3d-printed-otto-biped-ultrasonic-robot/ (DIY Kit ₹6,449 / Assembled ₹7,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Custom In-House Bambu Lab 3D-Printed Otto Shell & Feet | PLA+ vibrant orange head, torso & ankle joints | 1 |
| Arduino Nano + Nano I/O Servo Expansion Shield + Buzzer | Plug-and-play clean servo header stack | 1 |
| 4x High-Precision 9g / MG90S Metal-Gear Hip & Ankle Servos | Zero-strip geared biped gait actuators | 4 |
| HC-SR04 Ultrasonic Eye Sensor Module | Dual-eye obstacle avoid & hand-follow sense | 1 |
| 4xAA / 18650 Battery Pack + Choreographed Dance Library | Smooth moonwalk, dodge & chirp sequences | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Arduino Nano + Nano I/O Servo Expansion Shield + Buzzer | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| HC-SR04 Ultrasonic Eye Sensor Module | TRIG / ECHO Pulse | `D5 (PWM), D6 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| 4xAA / 18650 Battery Pack + Choreographed Dance Library | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-discharge battery holder feeds stable 5V servo current directly onto the Nano expansion power rail.
2. Four calibrated hip and foot servos tilt body center-of-mass before swinging the free leg forward smoothly.
3. Every step phase cycles through sine-interpolated gait arrays so movements flow cleanly rather than jerking.
4. The front HC-SR04 eyes spot hands or walls within 15 cm and trigger a cute sideways dodge or backward step.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1149"></a>AVESH-PROJ-1149 — Arduino Nano 8-Servo Acrylic Quadruped Spider Walker with Sonar

- **Controller:** Arduino Nano | **Difficulty:** Advanced | **Hardware Summary:** Arduino Nano Shield, Acrylic Spider Chassis, 8x SG90, HC-SR04
- **Reference Page:** https://aveshtech.in/projects/arduino-nano-8-servo-spider-walker-bot/ (DIY Kit ₹7,699 / Assembled ₹8,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Clear Laser-Cut 2-DOF Acrylic Quadruped Spider Kit | 4 legs × 2 joints sturdy transparent frame | 1 |
| Arduino Nano + Dedicated High-Current Servo Buck Shield | Clean 8-channel PWM gait sequencer | 1 |
| 8x Geared 9g / MG90S Servo Motors + Aluminum Servo Arms | Synchronized creeping crawl & wave gait | 8 |
| Front HC-SR04 Ultrasonic Sensor Eyes + Stand | Obstacle detection + head turn avoid | 1 |
| High-Drain 2S Battery Power Lead + Screw Hardware Pack | Ripple-free multi-servo current rail | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Arduino Nano + Dedicated High-Current Servo Buck Shield | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 8x Geared 9g / MG90S Servo Motors + Aluminum Servo Arms | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Front HC-SR04 Ultrasonic Sensor Eyes + Stand | TRIG / ECHO Pulse | `D5 (PWM), D6 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| High-Drain 2S Battery Power Lead + Screw Hardware Pack | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Four transparent acrylic legs mount two orthogonal servos each (horizontal swing yaw + vertical lift pitch).
2. An external buck power supply handles simultaneous multi-servo startup surges cleanly without browning out the Nano.
3. Pre-programmed trigonometric keyframe tables drive smooth non-blocking creep, wave, and crab-walk postures.
4. Front HC-SR04 ultrasonic eyes trigger backward step and 45° clockwise turn routines whenever objects enter 18 cm.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1153"></a>AVESH-PROJ-1153 — Arduino Mega 2560 High-Speed SPI Color TFT Graphics & Starfield Rig

- **Controller:** Arduino Mega 2560 | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Mega 2560, Custom Perfboard Header, Color SPI TFT Screen
- **Reference Page:** https://aveshtech.in/projects/arduino-mega-spi-tft-graphics-shield/ (DIY Kit ₹5,549 / Assembled ₹6,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Mega 2560 R3 ATmega2560 Controller | Fast hardware SPI + large bitmap flash | 1 |
| 2.2"/2.4" ILI9341 Full-Color SPI TFT LCD Panel | Sharp 65K-color embedded viewport | 1 |
| Soldered Veroboard Pin Adapter Bridge + Pull-ups | Zero-loose-wire rigid display bus | 1 |
| microSD Card Slot + 3D Projection Graphics Code Pack | Load BMP icons & 3D starfields | 1 |
| USB Data Cable + Protective Anti-Static Standoffs | Ready tabletop demonstration bundle | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Mega 2560 R3 ATmega2560 Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2.2"/2.4" ILI9341 Full-Color SPI TFT LCD Panel | SPI Display + Touch | `D52 (SCK), D50 (MISO), D51 (MOSI); TFT_CS: D53` | 3.3V / 5V + GND | Use short (<10 cm) SPI leads to avoid screen flicker above 20 MHz clock. |
| Soldered Veroboard Pin Adapter Bridge + Pull-ups | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A soldered copper bridge adapts Mega 50–53 hardware SPI signals directly with 3.3V series clamping safety.
2. Hardware SPI burst writes push color pixels at 8 MHz clock intervals to cut draw latency.
3. Fixed-point math projects 3D X/Y/Z particle coordinates cleanly onto 2D screen regions without FPU bottlenecks.
4. Included BMP loader streams menu icons directly from the display rear SD card socket.

> **Bench Tip:** Before final enclosure closure on Arduino Mega 2560 High-Speed SPI Color TFT Graphics & Starfield Rig, verify common GND continuity across every power rail and log 5 minutes of serial telemetry to catch loose jumper contacts early.

---

## <a id="avesh-proj-1154"></a>AVESH-PROJ-1154 — 6-Servo Animatronic Robotic Eyes Mechanism with PCA9685 I2C Driver

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Blue 3D-Printed Animatronic Eyes, 6x SG90, PCA9685 16-Ch, Arduino
- **Reference Page:** https://aveshtech.in/projects/6-servo-animatronic-eyes-pca9685-mechanism/ (DIY Kit ₹7,649 / Assembled ₹8,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Custom Bambu Lab 3D-Printed Blue Eyeball & Eyelid Rig | Split eyelids, orbital spheres & linkage rods | 1 |
| PCA9685 16-Channel 12-Bit I2C PWM Servo Controller | Ultra-smooth 2-wire multi-servo sync | 1 |
| 6x High-Speed SG90 Micro Servos (X/Y Eyes + 4x Eyelids) | Synchronized glance, blink & squint | 6 |
| Arduino Uno + Analog Joystick / Serial Emotion Test Rig | Smooth organic blink + tracking loops | 1 |
| 5V 3A Dedicated Servo PSU + Brass Pushrod Hardware | Quiet jitter-free synchronized motion | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| PCA9685 16-Channel 12-Bit I2C PWM Servo Controller | I2C 16-Ch PWM (0x40) | `A4 (SDA), A5 (SCL)` | 5V 3–5A V+ External | Feed servo V+ rail from dedicated UBEC/buck regulator — never through MCU USB diode. |
| 6x High-Speed SG90 Micro Servos (X/Y Eyes + 4x Eyelids) | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Arduino Uno + Analog Joystick / Serial Emotion Test Rig | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 5V 3A Dedicated Servo PSU + Brass Pushrod Hardware | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Two X/Y ball-joint linkages coordinate synchronous horizontal and vertical pupil tracking across both spheres.
2. Four dedicated eyelid servos pull realistic organic upper blinks and expressive squinting angles independently.
3. An external 5V 3A supply plugs straight into PCA9685 blue screw terminals so all six servos hold steady without jitter.
4. Arduino pushes 12-bit 50 Hz PWM frame commands across I2C SDA/SCL pins only.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1158"></a>AVESH-PROJ-1158 — Compact Breadboard-Chassis Telemetry & Obstacle-Avoiding Micro-Bot

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, TB6612FNG/Dual Driver, 830-Pt Breadboard Body, HC-SR04
- **Reference Page:** https://aveshtech.in/projects/compact-breadboard-chassis-ultrasonic-bot/ (DIY Kit ₹4,749 / Assembled ₹5,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 830-Point Solderless Breadboard Structural Chassis Base | Double-sided rapid-hack structural frame | 1 |
| Arduino Nano + Dual Efficient TB6612FNG MOSFET Driver | Cool high-efficiency micro-robot control | 1 |
| 2x High-Traction Rubber Wheels + Micro Metal/TT Motors | Sleek side-slung agile drive wheels | 2 |
| HC-SR04 Ultrasonic Front Radar + Micro Rear Skid | Low-clearance maze & desk navigation | 1 |
| Li-Po / 18650 Power Pack + Short Precision Patch Leads | Compact center-balanced power harness | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano + Dual Efficient TB6612FNG MOSFET Driver | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| HC-SR04 Ultrasonic Front Radar + Micro Rear Skid | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A high-efficiency TB6612FNG motor driver replaces wasteful L298N heat drops, letting compact batteries run longer.
2. Side-mounted wheels lock securely beneath the 830-point structural breadboard leaving massive open pin rows overhead.
3. The front HC-SR04 sensor measures free distance in front of the micro-bot bumper every 40ms.
4. Tight PID-style differential pivots steer cleanly away from desk objects without wide swinging arcs.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1162"></a>AVESH-PROJ-1162 — OLED-Face Articulated 3D-Printed 6-Servo Biped Companion Robot

- **Controller:** ESP32 / Arduino Nano | **Difficulty:** Advanced | **Hardware Summary:** White/Black 3D Articulated Biped, 1.3" OLED Eyes, 6x Servos
- **Reference Page:** https://aveshtech.in/projects/oled-face-articulated-biped-companion-robot/ (DIY Kit ₹8,999 / Assembled ₹9,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Custom Multi-Part Bambu Lab Articulated Biped Chassis | White-and-black high-strength PLA+ exo-legs | 1 |
| 1.3-Inch Expressive I2C OLED Head Visor Display | Animated happy/blink/sleep robot eyes | 1 |
| 6x MG90S Metal-Gear Articulated Hip, Knee & Ankle Servos | Articulated crouching & climbing strides | 6 |
| Compact ESP32 / Nano Expansion Carrier + UBEC Power | Wi-Fi / BLE emotion & walk controller | 1 |
| 2S High-Discharge Li-Ion Battery Holder + Fasteners | Wireless desktop companion autonomy | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 / Arduino Nano | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 1.3-Inch Expressive I2C OLED Head Visor Display | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Compact ESP32 / Nano Expansion Carrier + UBEC Power | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 2S High-Discharge Li-Ion Battery Holder + Fasteners | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. True dual-hip, dual-knee, and dual-ankle metal-gear MG90S links share ground stance weight gracefully.
2. High-current UBEC power regulation stops voltage spikes during six-servo stance weight shifts.
3. Smooth cubic interpolation curves articulate natural crouching salutes, turns, and forward walking gaits.
4. Synchronized over I2C, the 1.3-inch OLED face visor animates winking eyes, curious pupils, and sleep zzz states.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1164"></a>AVESH-PROJ-1164 — Raspberry Pi OpenCV Line-Follower & Live CSI Camera Patrol Rover

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi Board, CSI Pi Camera, 3x IR Array, L298N, 2WD Rover
- **Reference Page:** https://aveshtech.in/projects/raspberry-pi-opencv-csi-camera-patrol-rover/ (DIY Kit ₹15,849 / Assembled ₹16,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 / 3B+ Linux SBC Controller + Heatsinks | Quad-core OpenCV Python vision host | 1 |
| 5MP 1080p Pi CSI Ribbon Camera + 3D Pan-Tilt Mount | Direct MIPI zero-lag live MJPEG feed | 1 |
| 3-Channel Front IR Line Array + HC-SR04 Collision Eye | Hybrid floor track + sonar safety stop | 1 |
| Sturdy White Mobile Rover Chassis + BO Motors + L298N | Balanced wide deck SBC patrol frame | 1 |
| 5V 3A Dedicated Power Bank/Buck Rail + 32GB OS Image | Pre-loaded OpenCV Python patrol code | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi 4 / 3B+ Linux SBC Controller + Heatsinks | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 3-Channel Front IR Line Array + HC-SR04 Collision Eye | TRIG / ECHO Pulse | `GPIO17/Pin 11, GPIO27/Pin 13` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| 5V 3A Dedicated Power Bank/Buck Rail + 32GB OS Image | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-current 5V 3A buck rail keeps the Raspberry Pi cleanly powered under peak CPU load without undervoltage throttles.
2. The MIPI CSI ribbon camera captures 640x480 frames directly into OpenCV NumPy matrices at 25+ FPS.
3. Python Flask servers stream browser MJPEG cockpit feeds alongside live arrow drive buttons.
4. Lower-deck 3x IR floor sensors and front ultrasonic eyes handle automatic patrol track keeping and collision braking.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
