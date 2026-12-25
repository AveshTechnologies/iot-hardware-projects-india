# Healthcare, Wearables & Assistive Tech — Hardware Architecture & Pinout Index (19 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/healthcare-wearables-assistive/](https://aveshtech.in/projects/category/healthcare-wearables-assistive/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1031` | [IoT Remote Patient Heart Rate & SpO2 Monitor](#avesh-proj-1031) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-remote-patient-heart-rate-spo2-monitor/) |
| `AVESH-PROJ-1032` | [Smart Fall Detection Wearable for Elderly with SOS Alert](#avesh-proj-1032) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-fall-detection-wearable-elderly-sos/) |
| `AVESH-PROJ-1033` | [IoT Smart Medicine Pill Box with Reminder & Alert](#avesh-proj-1033) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-smart-medicine-pill-box-reminder/) |
| `AVESH-PROJ-1034` | [Wireless ECG Monitoring System with Cloud Dashboard](#avesh-proj-1034) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/wireless-ecg-monitoring-system-cloud-dashboard/) |
| `AVESH-PROJ-1035` | [Smart Blind Stick with Ultrasonic Obstacle & Water Detection](#avesh-proj-1035) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-blind-stick-ultrasonic-water-gps/) |
| `AVESH-PROJ-1036` | [IoT IV Drip Fluid Level & Flow Rate Monitor](#avesh-proj-1036) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-iv-drip-fluid-level-flow-rate-monitor/) |
| `AVESH-PROJ-1037` | [Sign Language to Speech & Text Smart Glove](#avesh-proj-1037) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/sign-language-speech-text-smart-glove/) |
| `AVESH-PROJ-1038` | [IoT Contactless Body Temperature Screening Kiosk](#avesh-proj-1038) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-contactless-body-temperature-screening-kiosk/) |
| `AVESH-PROJ-1039` | [Smart Posture Correction Wearable with Vibration Feedback](#avesh-proj-1039) | Arduino | Beginner | [Specs & Kit](https://aveshtech.in/projects/smart-posture-correction-wearable-vibration/) |
| `AVESH-PROJ-1040` | [IoT Baby Cradle Monitor (Cry, Wetness & Auto Swing)](#avesh-proj-1040) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-baby-cradle-monitor-cry-wetness-swing/) |
| `AVESH-PROJ-1041` | [Smart Wheelchair Controller with Gesture & Obstacle Stop](#avesh-proj-1041) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-wheelchair-gesture-obstacle-stop/) |
| `AVESH-PROJ-1042` | [IoT Asthma & Air Pollution Trigger Alert Badge](#avesh-proj-1042) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-asthma-air-pollution-trigger-alert-badge/) |
| `AVESH-PROJ-1110` | [ESP32 BLE Smart Fitness Pedometer & Gait Tracker (BMI160 IMU)](#avesh-proj-1110) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp32-ble-bmi160-smart-pedometer-oled/) |
| `AVESH-PROJ-1117` | [Touchless Capacitive Wire-Loop Field Theremin & Gesture Synth](#avesh-proj-1117) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/capacitive-field-touchless-arduino-theremin/) |
| `AVESH-PROJ-1121` | [Digital Arduino Steady-Hand Buzz-Wire Coordination & Timer Rig](#avesh-proj-1121) | Arduino Nano | Beginner | [Specs & Kit](https://aveshtech.in/projects/digital-arduino-buzz-wire-coordination-game/) |
| `AVESH-PROJ-1128` | [RTC-Synchronized 3-Compartment Automated Medicine Pill Reminder](#avesh-proj-1128) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/rtc-3-slot-automated-medicine-pill-reminder/) |
| `AVESH-PROJ-1136` | [Fingertip Optical Pulse BPM & Nurse-Alert Hospital Bedside Monitor](#avesh-proj-1136) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/fingertip-pulse-bpm-bedside-health-monitor/) |
| `AVESH-PROJ-1138` | [Arduino Millisecond Optical Reflex & Neural Reaction Latency Tester](#avesh-proj-1138) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/arduino-reflex-latency-reaction-tester/) |
| `AVESH-PROJ-1146` | [Dual-Servo 3D-Printed Ball Labyrinth Maze & Joystick Rehab Trainer](#avesh-proj-1146) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/dual-servo-tilting-labyrinth-balance-trainer/) |

---

## <a id="avesh-proj-1031"></a>AVESH-PROJ-1031 — IoT Remote Patient Heart Rate & SpO2 Monitor

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, MAX30102 Optical PPG Sensor, 0.96" I2C OLED, Buzzer
- **Reference Page:** https://aveshtech.in/projects/iot-remote-patient-heart-rate-spo2-monitor/ (DIY Kit ₹4,249 / Assembled ₹5,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi+BLE Controller | Runs PPG DSP filtering & MQTT cloud sync | 1 |
| MAX30102 High-Sensitivity Red/IR Pulse Oximeter Sensor | Optical fingertip BPM & SpO2 blood oxygenation | 1 |
| 0.96" I2C OLED Bedside Readout + Active Buzzer Alert | Displays real-time BPM waveform + low SpO2 chime | 1 |
| 3D-Printed Ergonomic Finger Clip + 1000mAh LiPo + BMS | Ambient-light shielded wearable clamp | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi+BLE Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MAX30102 High-Sensitivity Red/IR Pulse Oximeter Sensor | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| 0.96" I2C OLED Bedside Readout + Active Buzzer Alert | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 3D-Printed Ergonomic Finger Clip + 1000mAh LiPo + BMS | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 3D-printed matte black finger saddle holds the fingertip gently against the MAX30102 LEDs while blocking fluorescent 50Hz room light interference.
2. Dual 660nm red and 880nm IR photodiodes sample oxy-hemoglobin pulse pulsatile waveforms at 100Hz over I2C.
3. ESP32 DSP routines remove DC motion baseline drift, detect systolic R-wave peaks for BPM, and compute calibrated SpO2 ratio curves.
4. Live BPM pulse bars and oxygen saturation percentages render smoothly onto a crisp 0.96" OLED bedside monitor.

> **Bench Tip:** Inspect lithium cell polarity twice before inserting into holders; never draw >1C sustained current through unprotected cells or charge below 0°C.

---

## <a id="avesh-proj-1032"></a>AVESH-PROJ-1032 — Smart Fall Detection Wearable for Elderly with SOS Alert

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, MPU6050 6-Axis IMU, NEO-6M GPS, SOS Button, Buzzer
- **Reference Page:** https://aveshtech.in/projects/smart-fall-detection-wearable-elderly-sos/ (DIY Kit ₹4,599 / Assembled ₹5,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Compact ESP32-C3 / DevKit Wi-Fi+BLE Wearable MCU | Multi-stage impact & posture vector state machine | 1 |
| MPU6050 6-Axis Accelerometer + Gyroscope IMU | Detects free-fall + impact + post-fall stillness | 1 |
| NEO-6M GPS Module + High-Brightness SOS Panic Button | Locates outdoor falls cleanly + manual panic trigger | 1 |
| Piezo Alert Buzzer + 850mAh LiPo + USB-C Charger + Belt Pod | 15s false-alarm cancel countdown before SOS dispatch | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Compact ESP32-C3 / DevKit Wi-Fi+BLE Wearable MCU | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MPU6050 6-Axis Accelerometer + Gyroscope IMU | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| NEO-6M GPS Module + High-Brightness SOS Panic Button | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| Piezo Alert Buzzer + 850mAh LiPo + USB-C Charger + Belt Pod | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. MPU6050 samples 3-axis linear acceleration and pitch/roll angular velocity continuously inside a compact waist/belt clip pod.
2. State 1 flags brief free-fall dips below 0.4g followed immediately within 400ms by a floor impact spike exceeding 2.6g.
3. State 2 tracks post-impact orientation via quaternion/Kalman pitch angle and checks motion energy over the next 8 seconds.
4. If horizontal stillness persists, a gentle countdown buzzer chirps for 15 seconds so false drops or sitting can be canceled cleanly by tap.

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1033"></a>AVESH-PROJ-1033 — IoT Smart Medicine Pill Box with Reminder & Alert

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, DS3231 Precision RTC, 4x IR Slot LEDs, Buzzer, LCD
- **Reference Page:** https://aveshtech.in/projects/iot-smart-medicine-pill-box-reminder/ (DIY Kit ₹4,249 / Assembled ₹5,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU + 4-Slot 3D Organizer Tray | Tracks pill pickup & sends missed-dose alerts | 1 |
| DS3231 Precision RTC Clock w/ CR2032 Coin Battery Backup | Keeps exact morning/noon/night schedule offline | 1 |
| 4x High-Brightness Slot LEDs + 4x Reed/IR Lid Sensors | Lights exact slot & verifies dose was actually taken | 4 |
| 16x2 I2C OLED/LCD Prompt Screen + Dual-Tone Buzzer + PSU | Displays exact tablet name & dosage prompt | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU + 4-Slot 3D Organizer Tray | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| DS3231 Precision RTC Clock w/ CR2032 Coin Battery Backup | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 4x High-Brightness Slot LEDs + 4x Reed/IR Lid Sensors | Digital GPIO | `D0 (GPIO16)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 16x2 I2C OLED/LCD Prompt Screen + Dual-Tone Buzzer + PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A temperature-compensated DS3231 RTC stores Morning, Afternoon, Evening, and Night medication alarms safely across grid cuts.
2. At dosage minute, NodeMCU lights the bright green LED beneath the matching slot and sounds gentle progressive reminder chimes.
3. Built-in optical/reed switches on each compartment verify whether the patient physically opened that exact compartment lid.
4. Opening the lid silences the buzzer, resets the compartment indicator, and uploads a verified Dose-Taken timestamp.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1034"></a>AVESH-PROJ-1034 — Wireless ECG Monitoring System with Cloud Dashboard

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, AD8232 Single-Lead ECG Front-End, Ag/Cl Pads, LiPo
- **Reference Page:** https://aveshtech.in/projects/wireless-ecg-monitoring-system-cloud-dashboard/ (DIY Kit ₹4,849 / Assembled ₹5,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller (Isolated Battery Operation) | 250Hz ECG streaming + QRS peak detection | 1 |
| AD8232 Single-Lead Analog ECG Front-End Module + 3-Lead Cable | Biopotential instrumentation amplifier + RLD noise ref | 1 |
| 10x Disposable Ag/AgCl Pre-Gelled Medical ECG Electrodes | Clean low-impedance Einthoven triangle contact | 1 |
| 1000mAh LiPo Battery + Charger + 0.96" OLED Live Waveform Screen | Battery isolation prevents dangerous 50Hz mains shock | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller (Isolated Battery Operation) | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| AD8232 Single-Lead Analog ECG Front-End Module + 3-Lead Cable | Analog Signal + LO | `GPIO34 (ADC1_CH6)` | 3.3V Battery-Isolated | Run strictly on battery power (never plugged-in AC adapter) when attaching body electrodes. |
| 10x Disposable Ag/AgCl Pre-Gelled Medical ECG Electrodes | Analog Signal + LO | `GPIO35 (ADC1_CH7)` | 3.3V Battery-Isolated | Run strictly on battery power (never plugged-in AC adapter) when attaching body electrodes. |
| 1000mAh LiPo Battery + Charger + 0.96" OLED Live Waveform Scre | AC/DC Isolated PSU | `5V / VIN + Common GND` | 230V AC → 5V DC Isolated | Keep high-voltage AC creepage >= 4 mm from low-voltage MCU traces; add inline fuse. |

### Architecture & Signal Flow

1. Three skin-safe Ag/AgCl electrodes attach across the standard RA, LA, and RL Lead-I chest triangle.
2. The AD8232 instrumentation amp rejects common-mode muscle and mains hum via Right Leg Drive while amplifying 1mV cardiac potentials.
3. ESP32 samples raw ADC traces at a steady 250Hz timer interrupt ONLY while running safely isolated on its internal LiPo battery.
4. A Pan-Tompkins-style adaptive derivative threshold identifies R-wave spikes cleanly for live beat-to-beat heart rate calculation.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1035"></a>AVESH-PROJ-1035 — Smart Blind Stick with Ultrasonic Obstacle & Water Detection

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, Dual HC-SR04 Ultrasonic, Water Puddle Sensor, GPS, Vibe Motor
- **Reference Page:** https://aveshtech.in/projects/smart-blind-stick-ultrasonic-water-gps/ (DIY Kit ₹4,949 / Assembled ₹5,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano V3 + Custom Handle Sensor Breakout Shield | Multi-zone hazard fusion + haptic PWM motor | 1 |
| 2x HC-SR04 Ultrasonic Sensors (Waist + Pothole/Knee Height) | Catches overhangs & low steps simultaneously | 2 |
| Tip Puddle/Water Probe + Coin Haptic Vibration Motor + Buzzer | Distinct buzz patterns distinguish puddles vs walls | 1 |
| NEO-6M GPS + Emergency SOS RF/Button Module + 18650 Battery | Caregiver location dispatch on SOS panic hold | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 2x HC-SR04 Ultrasonic Sensors (Waist + Pothole/Knee Height) | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| Tip Puddle/Water Probe + Coin Haptic Vibration Motor + Buzzer | Digital GPIO | `D6 (PWM)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| NEO-6M GPS + Emergency SOS RF/Button Module + 18650 Battery | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Paired HC-SR04 ultrasonic sensors fire alternating 40kHz pings (staggered by 35ms) to avoid acoustic cross-echo interference.
2. Minimum forward distance scales haptic vibration motor PWM duty cycle smoothly: slow pulses at 1.2m sharpening to solid buzz under 40cm.
3. A moisture-resistance probe near the cane rubber tip detects standing puddles or wet stairs, pulsing a distinct double-tap haptic code.
4. An integrated NEO-6M GPS tracks latest coordinates quietly inside UART buffers without heavy power draw.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1036"></a>AVESH-PROJ-1036 — IoT IV Drip Fluid Level & Flow Rate Monitor

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** ESP8266, 1kg Hanging Load Cell, HX711, IR Drop Counter, OLED
- **Reference Page:** https://aveshtech.in/projects/iot-iv-drip-fluid-level-flow-rate-monitor/ (DIY Kit ₹4,199 / Assembled ₹5,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Nursing Telemetry Controller | Broadcasts Ward Bed status to Nurse Station | 1 |
| 1kg Hanging S-Beam / Bar Load Cell + HX711 24-Bit ADC | Weighs saline bottle non-invasively in grams | 1 |
| Optical IR Slot Interrupter Module (Drip Chamber Counter) | Counts live drops-per-minute (DPM) flow rate | 1 |
| 0.96" OLED Ward Display + Nursing Buzzer + 3D Hook Mount | Non-contact hook assembly + urgent empty warning | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Nursing Telemetry Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 1kg Hanging S-Beam / Bar Load Cell + HX711 24-Bit ADC | 2-Wire Serial (DT/SCK) | `D0 (GPIO16), D3 (GPIO0)` | 5V DC + GND | Shield E+/E-/A+/A- bridge leads from motor noise; tare zero and calibrate with a known gram mass. |
| Optical IR Slot Interrupter Module (Drip Chamber Counter) | Pulse Interrupt | `D4 (GPIO2)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 0.96" OLED Ward Display + Nursing Buzzer + 3D Hook Mount | I2C (0x3C) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Hanging a standard 500ml saline bottle from the 3D load-cell bracket establishes initial tare reference dynamically via button press.
2. An optical IR photogate straddles the clear Murphy drip chamber cleanly to count every falling saline droplet in real time.
3. Firmware computes live flow rate (`ml/hr` and `drops/min`) alongside remaining fluid percentage inside the bag.
4. Sudden zero-drop pauses while fluid remains trigger an urgent "Drip Blocked / Tubing Kink" alert automatically.

> **Bench Tip:** Keep HX711 four-wire bridge leads short and twisted; tare zero at idle and verify linearity with two known calibration weights (e.g., 100g & 500g) before saving the scale factor.

---

## <a id="avesh-proj-1037"></a>AVESH-PROJ-1037 — Sign Language to Speech & Text Smart Glove

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, 5x Flex Bend Sensors, MPU6050 IMU, OLED, DFPlayer Audio
- **Reference Page:** https://aveshtech.in/projects/sign-language-speech-text-smart-glove/ (DIY Kit ₹7,149 / Assembled ₹8,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi + BLE Controller Board (5x ADC Channels) | Multi-finger pattern classification + BLE HID | 1 |
| 5x 2.2-inch / 4.5-inch Conductive Flex Bend Sensors + Resistors | Captures exact thumb & finger curl angles | 5 |
| MPU6050 6-Axis Wrist Tilt Accelerometer/Gyro | Differentiates identical curls rotated up/down | 1 |
| DFPlayer Mini MP3 + 3W Speaker + OLED Text + Fabric Glove | Speaks aloud phrases & displays words on screen | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| MPU6050 6-Axis Wrist Tilt Accelerometer/Gyro | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| DFPlayer Mini MP3 + 3W Speaker + OLED Text + Fabric Glove | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A voltage-divider array conditioned across ESP32 ADC1 channels reads smooth finger curl resistance across Thumb, Index, Middle, Ring, and Pinky.
2. Calibration mode learns open-palm 0% and closed-fist 100% limits per wearer for natural hand size compensation.
3. MPU6050 tracks palm-up vs palm-down and vertical wrist waves to multiply gesture dictionary capacity smoothly.
4. Cosine-similarity vector matching compares steady gesture poses against stored phrase signatures ("Hello", "Need Water", "Doctor", "Emergency").

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1038"></a>AVESH-PROJ-1038 — IoT Contactless Body Temperature Screening Kiosk

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, MLX90614 Medical IR Temp Sensor, VL53L0X/Ultrasonic, OLED
- **Reference Page:** https://aveshtech.in/projects/iot-contactless-body-temperature-screening-kiosk/ (DIY Kit ₹4,949 / Assembled ₹5,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Dev Board | Logs entry screening pass/fever timestamps | 1 |
| GY-906 MLX90614 Non-Contact Infrared Thermopile Sensor | Medical-grade +/-0.5C body surface IR read | 1 |
| HC-SR04 Ultrasonic Proximity Alignment Guide + RGB Beacon | Ensures accurate 3–5cm forehead/wrist spacing | 1 |
| 0.96" OLED + High-Decibel Fever Alarm + Gate Relay Output | Triggers clinic turnstile or entry buzzer | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| GY-906 MLX90614 Non-Contact Infrared Thermopile Sensor | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| HC-SR04 Ultrasonic Proximity Alignment Guide + RGB Beacon | TRIG / ECHO Pulse | `GPIO25, GPIO26` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| 0.96" OLED + High-Decibel Fever Alarm + Gate Relay Output | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A sleek 3D stand aims the MLX90614 narrow optical lens perpendicular to forehead or inner-wrist height.
2. Proximity gating rejects invalid distant readings until the visitor approaches strictly inside the 3–6 cm accuracy zone.
3. MLX90614 reads both internal ambient die temperature and blackbody infrared target flux cleanly over I2C.
4. Skin-to-core clinical offset calibration compensates ambient AC room coolness smoothly.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1039"></a>AVESH-PROJ-1039 — Smart Posture Correction Wearable with Vibration Feedback

- **Controller:** Arduino | **Difficulty:** Beginner | **Hardware Summary:** Arduino Pro Mini / ESP32-C3, MPU6050 IMU, Coin Vibe Motor, LiPo
- **Reference Page:** https://aveshtech.in/projects/smart-posture-correction-wearable-vibration/ (DIY Kit ₹3,699 / Assembled ₹4,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Ultra-Compact Arduino Pro Mini / ESP32-C3 MCU | Featherweight spine wearable processing | 1 |
| MPU6050 6-Axis IMU + Complementary Tilt Filter | Tracks upper thoracic slouch angle smoothly | 1 |
| Micro Coin Haptic Vibration Motor + 2N2222 Transistor Stage | Quiet discreet spinal nudge vibration | 1 |
| 400mAh Flat LiPo + TP4056 Charger + Soft Elastic Strap Pod | All-day desk wearable weight < 38 grams | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Ultra-Compact Arduino Pro Mini / ESP32-C3 MCU | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MPU6050 6-Axis IMU + Complementary Tilt Filter | I2C (0x68 / 0x69) | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| Micro Coin Haptic Vibration Motor + 2N2222 Transistor Stage | Digital GPIO | `D4` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 400mAh Flat LiPo + TP4056 Charger + Soft Elastic Strap Pod | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Sitting upright and tapping the Zero Calibration button stores your healthy neutral spine pitch angle cleanly in memory.
2. A high-frequency complementary filter blends accelerometer gravity vector and gyroscope rate to reject brisk walking/desk bounces.
3. Slouching forward >18 degrees starts a quiet 20-second tolerance grace timer so quick reaches to grab coffee never annoy you.
4. Remaining slouched beyond 20 seconds gently pulses the skin-safe coin vibration motor via PWM until shoulders straighten back.

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1040"></a>AVESH-PROJ-1040 — IoT Baby Cradle Monitor (Cry, Wetness & Auto Swing)

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Sound Cry Detector, Moisture Sheet Pad, High-Torque Swing Servo
- **Reference Page:** https://aveshtech.in/projects/iot-baby-cradle-monitor-cry-wetness-swing/ (DIY Kit ₹4,699 / Assembled ₹5,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Gentle Lullaby Piezo Player | Multi-sensor soothing automation + phone alerts | 1 |
| Adjustable Analog Sound Cry Sensor + DHT11 Nursery Climate | Distinguishes sustained cry bursts from single claps | 1 |
| Gold-Plated Baby Mat Wetness Strip Sensor | Alerts parents immediately upon diaper/pad wetness | 1 |
| MG996R Metal-Gear Cradle Rocker Servo + 5V 3A Dedicated PSU | Smooth speed-ramped gentle rocking linkage | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Controller + Gentle Lullaby Piezo Player | Analog Input | `GPIO34 (ADC1_CH6)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Adjustable Analog Sound Cry Sensor + DHT11 Nursery Climate | Single-Bus Digital | `GPIO25` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| MG996R Metal-Gear Cradle Rocker Servo + 5V 3A Dedicated PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A buffered sound sensor tracks acoustic energy bursts across a 6-second sliding window to confirm genuine infant crying rather than brief claps.
2. Upon sustained cry detection, the ESP32 engages soft sinusoidal easing curves on the MG996R rocking arm while notifying parents.
3. Gentle piezo melody tones soothe mild waking restlessness cleanly and power down smoothly once quiet returns for 2 minutes.
4. An under-sheet gold-plated moisture sensor triggers an urgent priority Diaper Check alert without jolting the sleeping cradle.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1041"></a>AVESH-PROJ-1041 — Smart Wheelchair Controller with Gesture & Obstacle Stop

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Mega / Uno, MPU6050 Hand Tilt, L298N, 2x Ultrasonic, 4WD
- **Reference Page:** https://aveshtech.in/projects/smart-wheelchair-gesture-obstacle-stop/ (DIY Kit ₹6,699 / Assembled ₹7,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Mega 2560 Controller + Sensor Expansion Shield | Deterministic motor safety interrupt handling | 1 |
| MPU6050 6-Axis Hand/Head Tilt Gesture Module (I2C) | Smooth proportional tilt steering (Zero-Finger Grip) | 1 |
| 2x HC-SR04 Collision-Guard Ultrasonic + L298N Dual H-Bridge | Auto-brakes before hitting curbs or walls | 1 |
| Scaled Robotic Wheelchair Drive Chassis + Geared Motors + Li-Ion | Working scaled tabletop wheelchair prototype | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| MPU6050 6-Axis Hand/Head Tilt Gesture Module (I2C) | I2C (0x68 / 0x69) | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| 2x HC-SR04 Collision-Guard Ultrasonic + L298N Dual H-Bridge | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A lightweight MPU6050 orientation pod straps smoothly onto the forearm, palm, or headrest cap with a neutral 8-degree dead-zone.
2. Arduino computes real-time pitch and roll angles via complementary filtering, mapping tilt angle smoothly onto differential motor PWM speeds.
3. Dual front & rear HC-SR04 ultrasonic beams enforce hard collision braking below 30 cm regardless of user tilt input.
4. A dead-man enable switch guarantees inadvertent head nods or spasms never launch the chassis unexpectedly.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1042"></a>AVESH-PROJ-1042 — IoT Asthma & Air Pollution Trigger Alert Badge

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Sharp GP2Y1010 Optical Dust, BME280, Vibration, LiPo
- **Reference Page:** https://aveshtech.in/projects/iot-asthma-air-pollution-trigger-alert-badge/ (DIY Kit ₹4,749 / Assembled ₹5,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Compact ESP32 Controller Board (BLE + Wi-Fi) | Captures microsecond IR dust pulse timing | 1 |
| Sharp GP2Y1010AU0F Optical Particle/Smoke Dust Sensor + Cap/Res | Detects sudden traffic exhaust & incense dust plumes | 1 |
| BME280 Temp/Humidity + Coin Vibe Motor + 0.96" Badge OLED | Flags cold dry air & dust double triggers quietly | 1 |
| 600mAh LiPo + TP4056 + Lanyard/Chest Clip 3D Badge Shell | Wearable chest-level breathing zone monitor | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Sharp GP2Y1010AU0F Optical Particle/Smoke Dust Sensor + Cap/Re | Analog Gas Output | `GPIO34 (ADC1_CH6)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| BME280 Temp/Humidity + Coin Vibe Motor + 0.96" Badge OLED | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 600mAh LiPo + TP4056 + Lanyard/Chest Clip 3D Badge Shell | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 150-ohm resistor and 220uF reservoir capacitor drive precise 320us LED pulse bursts inside the GP2Y1010 optical baffle.
2. ESP32 captures analog photodiode reflection exactly at the 280us sweet spot for clean dust density (`ug/m3`) calculation.
3. Simultaneously, BME280 samples ambient temperature and absolute humidity to compute cold-dry airway irritation risk.
4. When localized traffic exhaust or construction dust crosses personal limits, a subtle chest coin vibe motor alerts the wearer discreetly.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1110"></a>AVESH-PROJ-1110 — ESP32 BLE Smart Fitness Pedometer & Gait Tracker (BMI160 IMU)

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32 DevKit, BMI160 6-Axis IMU, 1.3" OLED, BLE Sync
- **Reference Page:** https://aveshtech.in/projects/esp32-ble-bmi160-smart-pedometer-oled/ (DIY Kit ₹4,199 / Assembled ₹5,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit Dual-Core BLE + Wi-Fi Board | Low-energy GATT telemetry transmitter | 1 |
| BMI160 6-Axis Accelerometer + Gyroscope Sensor Module | Hardware built-in step counter register | 1 |
| 0.96/1.3-Inch I2C OLED Wearable Readout Screen | Crisp live step & distance telemetry | 1 |
| Soldered Compact Perfboard Carrier + Tactile Reset Key | Wrist-prototype carrier layout | 1 |
| 3.7V Li-Po Battery + TP4056 Charger + Strap Housing | Portable gait-tracking battery stage | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit Dual-Core BLE + Wi-Fi Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| BMI160 6-Axis Accelerometer + Gyroscope Sensor Module | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| 0.96/1.3-Inch I2C OLED Wearable Readout Screen | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 3.7V Li-Po Battery + TP4056 Charger + Strap Housing | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. The BMI160 accelerometer samples 3-axis locomotion vectors at 100 Hz using hardware-embedded pedometer filtering.
2. Verified foot-strike peaks increment the internal step counter register and trigger INT1/I2C flags on the ESP32.
3. The ESP32 refreshes live step totals, calorie estimates, and BLE connection status on the I2C OLED display.
4. Simultaneously, Bluetooth Low Energy GATT characteristics push live JSON/binary telemetry to paired smartphones.

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1117"></a>AVESH-PROJ-1117 — Touchless Capacitive Wire-Loop Field Theremin & Gesture Synth

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, Precision Loop Coil Antenna, Op-Amp/RC, Speaker
- **Reference Page:** https://aveshtech.in/projects/capacitive-field-touchless-arduino-theremin/ (DIY Kit ₹3,849 / Assembled ₹4,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller | High-speed timer pitch synthesis MCU | 1 |
| Rigid Copper/Steel Sensing Loop Antenna + Mount Post | 3D capacitive hand-proximity field loop | 1 |
| Mega-Ohm Sense Resistor & RC Stabilization Network | Clean electrostatic field shift detection | 1 |
| External 40mm 3W Transducer Speaker + Driver Stage | Clear audible pitch modulation output | 1 |
| Compact Carrier PCB + Ground Reference Plate + USB Cable | Zero-drift capacitive bench mount | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Rigid Copper/Steel Sensing Loop Antenna + Mount Post | Digital GPIO | `D4` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| External 40mm 3W Transducer Speaker + Driver Stage | Digital / PWM Tone | `D5 (PWM)` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A high-ohm bias resistor charges and discharges the circular wire antenna loop at calibrated microsecond intervals.
2. Approaching a hand adds human body capacitance across the loop, slowing voltage rise times measurably.
3. The Arduino measures threshold crossing latency across multiple oversampled bursts to stabilize noise.
4. Smoothed proximity deltas map logarithmically onto musical frequencies via hardware Timer1 interrupts.

> **Bench Tip:** Before final enclosure closure on Touchless Capacitive Wire-Loop Field Theremin & Gesture Synth, verify common GND continuity across every power rail and log 5 minutes of serial telemetry to catch loose jumper contacts early.

---

## <a id="avesh-proj-1121"></a>AVESH-PROJ-1121 — Digital Arduino Steady-Hand Buzz-Wire Coordination & Timer Rig

- **Controller:** Arduino Nano | **Difficulty:** Beginner | **Hardware Summary:** Arduino Nano, 7-Segment LED Counter, Copper Loop Track, Buzzer
- **Reference Page:** https://aveshtech.in/projects/digital-arduino-buzz-wire-coordination-game/ (DIY Kit ₹3,999 / Assembled ₹4,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller | Millisecond contact & lives tracker MCU | 1 |
| Common-Cathode 7-Segment LED Digital Readout + Resistors | Clear remaining-lives / fault score | 1 |
| Formable Bare Copper Maze Wire + Insulated Wand Loop | Configurable obstacle difficulty track | 1 |
| Active Buzzer + Start/Reset Switches + Wooden Base Track | Ready physical motor-skill board | 1 |
| Breadboard Bus + AA/USB Power Kit + Jumper Wires | Safe low-voltage clinic tabletop trainer | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Active Buzzer + Start/Reset Switches + Wooden Base Track | Digital / PWM Tone | `D4` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A formed bare-copper obstacle wire sits anchored between wooden pillar posts at ground potential.
2. Guiding the handheld insulated metal loop along the bends checks continuity via internal pull-up inputs.
3. Even a brief 5-millisecond tremor touch pulls the sense pin low and debounces cleanly for 400ms.
4. Remaining attempts decrement across the 7-segment LED display while the piezo buzzer signals the touch.

> **Bench Tip:** Before final enclosure closure on Digital Arduino Steady-Hand Buzz-Wire Coordination & Timer Rig, verify common GND continuity across every power rail and log 5 minutes of serial telemetry to catch loose jumper contacts early.

---

## <a id="avesh-proj-1128"></a>AVESH-PROJ-1128 — RTC-Synchronized 3-Compartment Automated Medicine Pill Reminder

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, DS3231 RTC, 16x2 I2C LCD, 3x LED Pill Boxes, Buzzer
- **Reference Page:** https://aveshtech.in/projects/rtc-3-slot-automated-medicine-pill-reminder/ (DIY Kit ₹4,549 / Assembled ₹5,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller | Multi-alarm schedule comparator MCU | 1 |
| DS3231 Precision Real-Time Clock + CR2032 Coin Backup | Keeps exact time even during outages | 1 |
| 3x Translucent Snap-Lid Pill Boxes with Indicator LEDs | Color-cued Morning/Afternoon/Night slots | 3 |
| 16x2 I2C LCD Screen + Buzzer + Acknowledge Reset Key | Shows time, active dose slot & alert chime | 1 |
| Soldered Veroboard Control Deck + Wiring Harness | Tidy elderly-care tabletop assembly | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| DS3231 Precision Real-Time Clock + CR2032 Coin Backup | I2C Bus | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Verify CR2032 coin cell voltage (>= 2.9V) so time persists across power cuts. |
| 16x2 I2C LCD Screen + Buzzer + Acknowledge Reset Key | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A temperature-compensated DS3231 clock module keeps accurate 24-hour scheduling using its CR2032 backup cell.
2. The 16x2 LCD displays live digital time, upcoming slot countdown, and clear medication prompts.
3. When Morning, Noon, or Night alarms trigger, that specific snap-lid pill container illuminates cleanly via LED.
4. Simultaneous gentle piezo chime sequences alert the caregiver/patient without harsh screeching.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1136"></a>AVESH-PROJ-1136 — Fingertip Optical Pulse BPM & Nurse-Alert Hospital Bedside Monitor

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, Optical PPG Pulse Clip, 16x2 LCD, Buzzer, LEDs
- **Reference Page:** https://aveshtech.in/projects/fingertip-pulse-bpm-bedside-health-monitor/ (DIY Kit ₹4,099 / Assembled ₹4,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller | Analog PPG peak-interval heart-rate MCU | 1 |
| Photoplethysmography (PPG) Fingertip Strap Optical Sensor | Green LED + ambient-filtered photodiode | 1 |
| 16x2 Backlit LCD Screen ("PULSE: 72 BPM" + Beat Symbol) | Crisp patient heart-rate monitor display | 1 |
| 830-Point Breadboard + Heartbeat Sync LED + Buzzer | Audiovisual pulse-beep & threshold alarm | 1 |
| Serial USB Plotter Firmware + Calibration Harness | Real-time PPG waveform export to PC | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 16x2 Backlit LCD Screen ("PULSE: 72 BPM" + Beat Symbol) | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 830-Point Breadboard + Heartbeat Sync LED + Buzzer | Digital / PWM Tone | `D4` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. The fingertip Velcro strap shines a regulated green LED into capillary beds while reading reflected light.
2. Timer-driven 500 Hz ADC interrupts capture crisp systolic pulse peaks smoothly even under indoor light.
3. Firmware validates beat-to-beat intervals (IBI) across 10 recent heartbeats to prevent noisy spikes.
4. The calibrated Beats Per Minute value prints clearly beside an animated heart icon on the 16x2 LCD.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1138"></a>AVESH-PROJ-1138 — Arduino Millisecond Optical Reflex & Neural Reaction Latency Tester

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, 8-LED Sequence Array, Tactile Switch, Piezo Buzzer
- **Reference Page:** https://aveshtech.in/projects/arduino-reflex-latency-reaction-tester/ (DIY Kit ₹3,699 / Assembled ₹4,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller + Serial Logger USB | Microsecond hardware reaction timer | 1 |
| High-Brightness 8-LED Bar Array + Limiting Resistors | Visual chase & random cue targets | 1 |
| Instant-Response Tactile Pushbuttons + Active Buzzer | Audiovisual reaction test trigger | 1 |
| 830-Point Breadboard + Shielded Jumper Matrix | Clean visual stimulus deck | 1 |
| Annotated Latency Scoring & Statistical CSV Sketch | Logs reaction time in milliseconds to PC | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 Controller + Serial Logger USB | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Instant-Response Tactile Pushbuttons + Active Buzzer | Digital / PWM Tone | `D4` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A pseudo-random wait generator seeds unpredictable 1.5–4.5 second pauses to stop players anticipating cues.
2. Suddenly lighting the target LED (or firing an audio beep) captures the exact start timestamp via micros().
3. Hardware interrupt pins detect subject switch press immediately down to sub-millisecond timing.
4. Premature hits before the light cue flash an immediate fault buzz across the full red LED row.

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1146"></a>AVESH-PROJ-1146 — Dual-Servo 3D-Printed Ball Labyrinth Maze & Joystick Rehab Trainer

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, 3D-Printed Maze Gimbal, 2x SG90 Servos, XY Joystick
- **Reference Page:** https://aveshtech.in/projects/dual-servo-tilting-labyrinth-balance-trainer/ (DIY Kit ₹5,749 / Assembled ₹6,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 3D-Printed Circular Maze Track & 2-Axis Gimbal Rings | Custom dual-color PLA+ concentric ring maze | 1 |
| Arduino Uno R3 Controller + Sensor Expansion Interface | Smooth exponential joystick tilt controller | 1 |
| 2x Geared TowerPro Servos + Orthogonal Pitch/Roll Pushrods | Precision ±18° smooth platform tilt | 2 |
| KY-023 Thumb Analog Joystick Module + Steel Maze Marble | Proportional XY wrist/thumb tilt input | 1 |
| Wooden Tabletop Base Stand + 5V 2A Servo Supply | Stable zero-wobble mechanical stand | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| 3D-Printed Circular Maze Track & 2-Axis Gimbal Rings | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Arduino Uno R3 Controller + Sensor Expansion Interface | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| KY-023 Thumb Analog Joystick Module + Steel Maze Marble | Dual Analog + SW | `A0, A1` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |
| Wooden Tabletop Base Stand + 5V 2A Servo Supply | 50 Hz PWM Signal | `D5 (PWM)` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A low-pass exponential filter smooths raw X/Y analog voltage coming off the handheld thumb joystick.
2. Filtered deflection angles scale cleanly inside safe ±18° bounds around horizontal balance neutral.
3. Orthogonal pitch and roll servos push ring linkages smoothly without gimbal binding.
4. Optional auto-solver calibration sweeps figure-eight warmups cleanly on startup.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
