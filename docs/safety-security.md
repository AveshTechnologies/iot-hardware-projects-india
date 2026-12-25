# Safety, Security & Surveillance — Hardware Architecture & Pinout Index (21 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/safety-security-surveillance/](https://aveshtech.in/projects/category/safety-security-surveillance/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1043` | [ESP32-CAM Wi-Fi Security Camera with Telegram Motion Alerts](#avesh-proj-1043) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp32-cam-wifi-security-camera-telegram-alerts/) |
| `AVESH-PROJ-1044` | [IoT Biometric Fingerprint Attendance & Access System](#avesh-proj-1044) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-biometric-fingerprint-attendance-access/) |
| `AVESH-PROJ-1045` | [Smart Anti-Theft Bike & Vehicle GPS Immobilizer](#avesh-proj-1045) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/smart-anti-theft-bike-vehicle-gps-immobilizer/) |
| `AVESH-PROJ-1046` | [IoT Smart Smoke, Fire & Sprinkler Auto-Activation System](#avesh-proj-1046) | ESP32 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-smart-smoke-fire-sprinkler-auto-activation/) |
| `AVESH-PROJ-1047` | [Smart Helmet with Accident Detection & Alcohol Interlock](#avesh-proj-1047) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-helmet-accident-detection-alcohol-interlock/) |
| `AVESH-PROJ-1048` | [IoT Laser Tripwire Perimeter Intrusion Alarm](#avesh-proj-1048) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-laser-tripwire-perimeter-intrusion-alarm/) |
| `AVESH-PROJ-1049` | [Smart Women Safety SOS Panic Device with Live Location](#avesh-proj-1049) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-women-safety-sos-panic-device-live-location/) |
| `AVESH-PROJ-1050` | [IoT Flood & Drain Water Level Early Warning System](#avesh-proj-1050) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-flood-drain-water-level-early-warning/) |
| `AVESH-PROJ-1051` | [Smart Earthquake & Structural Vibration Alert Node](#avesh-proj-1051) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-earthquake-structural-vibration-alert-node/) |
| `AVESH-PROJ-1052` | [IoT Smart Parcel Delivery Drop-Box with OTP Unlock](#avesh-proj-1052) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-parcel-delivery-dropbox-otp-unlock/) |
| `AVESH-PROJ-1053` | [Smart Coal Mine & Confined Space Toxic Gas Monitor](#avesh-proj-1053) | LoRa | Advanced | [Specs & Kit](https://aveshtech.in/projects/smart-coal-mine-confined-space-gas-monitor/) |
| `AVESH-PROJ-1054` | [IoT RFID School Bus Student Boarding & Parent SMS System](#avesh-proj-1054) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-rfid-school-bus-boarding-parent-sms/) |
| `AVESH-PROJ-1055` | [Smart Doorbell with Two-Way Notification & Snapshot](#avesh-proj-1055) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-doorbell-two-way-notification-snapshot/) |
| `AVESH-PROJ-1056` | [IoT Server Room Temperature, Humidity & Water Leak Alarm](#avesh-proj-1056) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-server-room-temp-humidity-water-leak-alarm/) |
| `AVESH-PROJ-1057` | [Smart Drowsiness & Alcohol Detection Dashboard for Drivers](#avesh-proj-1057) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/smart-drowsiness-alcohol-detection-driver-dashboard/) |
| `AVESH-PROJ-1107` | [Long-Range Wireless Voice Walkie-Talkie & Emergency Intercom Pair](#avesh-proj-1107) | Arduino Nano | Advanced | [Specs & Kit](https://aveshtech.in/projects/nrf24-wireless-voice-walkie-talkie-intercom/) |
| `AVESH-PROJ-1130` | [Optical 650nm Red-Laser & LDR Perimeter Tripwire Intrusion Alarm](#avesh-proj-1130) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/red-laser-ldr-tripwire-security-detector/) |
| `AVESH-PROJ-1140` | [OLED Biometric Fingerprint Deadbolt Lock with Auto-Lock Timer](#avesh-proj-1140) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/oled-biometric-fingerprint-deadbolt-lock/) |
| `AVESH-PROJ-1157` | [IR-Remote Selectable Multi-Mode Ultrasonic Security & Ranging Bench](#avesh-proj-1157) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/ir-remote-multi-mode-ultrasonic-ranging-kit/) |
| `AVESH-PROJ-1159` | [Arduino Nano RFID Solenoid Deadbolt Lock with Live LCD Gate Prompt](#avesh-proj-1159) | Arduino Nano | Beginner | [Specs & Kit](https://aveshtech.in/projects/arduino-nano-rfid-solenoid-lcd-lock/) |
| `AVESH-PROJ-1160` | [ESP8266 Mini Wi-Fi Smart Keychain Finder & Anti-Loss Buzzer Tag](#avesh-proj-1160) | ESP8266 (ESP-12F) | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp8266-smart-keychain-anti-loss-finder/) |

---

## <a id="avesh-proj-1043"></a>AVESH-PROJ-1043 — ESP32-CAM Wi-Fi Security Camera with Telegram Motion Alerts

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32-CAM OV2640, AM312/HC-SR501 PIR, FTDI Programmer, 5V PSU
- **Reference Page:** https://aveshtech.in/projects/esp32-cam-wifi-security-camera-telegram-alerts/ (DIY Kit ₹4,299 / Assembled ₹5,198)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32-CAM OV2640 2MP Wi-Fi Camera + ESP32-CAM-MB USB Programmer | Zero-fumble USB flashing & live MJPEG stream | 1 |
| Low-Noise AM312 / HC-SR501 PIR Motion Sensor + Transistor Trigger | Wakes snapshot capture only on warm body motion | 1 |
| 2.4GHz External IPEX Gain Antenna (Boosts Garage/Porch Range) | Eliminates dropped frames from tiny PCB trace | 1 |
| Regulated 5V 2A Low-Ripple PSU + 3D Wall Swivel Camera Pod | Prevents brownout crashes during Wi-Fi JPEG send | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32-CAM OV2640 2MP Wi-Fi Camera + ESP32-CAM-MB USB Programme | DVP 8-bit Parallel | `Dedicated Camera Bus (GPIO0/5/18–39)` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| Low-Noise AM312 / HC-SR501 PIR Motion Sensor + Transistor Trig | Digital GPIO | `GPIO12` | 3.3V / 5V + GND | Allow 30–60s thermal settling after boot; tune sensitivity/delay pots conservatively. |
| Regulated 5V 2A Low-Ripple PSU + 3D Wall Swivel Camera Pod | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A dedicated low-ripple 5V 2A power adapter prevents the notorious ESP32-CAM "Brownout Detector" reset when firing Wi-Fi TX + Flash LED.
2. An AM312 passive infrared sensor guards doorways calmly without blowing through power saving CPU cycles.
3. Motion edges pull GPIO 13 HIGH, waking the OV2640 module to capture crisp high-resolution frames into onboard 4MB PSRAM.
4. Over TLS HTTPS POST multipart requests, the raw JPEG uploads directly to your private Telegram Bot API—surviving intruder camera destruction.

> **Bench Tip:** ESP32-CAM Wi-Fi JPEG bursts draw short spikes near 400–500mA: use a clean 5V/2A feed on the 5V pin and solder a 470µF electrolytic across 5V/GND to eliminate brownout detector loops.

---

## <a id="avesh-proj-1044"></a>AVESH-PROJ-1044 — IoT Biometric Fingerprint Attendance & Access System

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, R307 Optical Fingerprint Module, 0.96" OLED, Buzzer, Sheet Sync
- **Reference Page:** https://aveshtech.in/projects/iot-biometric-fingerprint-attendance-access/ (DIY Kit ₹5,149 / Assembled ₹6,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Board | Matches templates + pushes Google Sheets logs | 1 |
| R307 Optical Biometric Fingerprint Scanner Module | Stores up to 1,000 templates onboard w/ UART TTL | 1 |
| 0.96" I2C OLED Greeting Screen + Enroll/Delete Key Buttons | Shows Employee/Student Name + Timestamp live | 1 |
| 5V Relay (Optional Door Strike) + Buzzer + Sloped Desk Enclosure | Ergonomic angled biometric desktop kiosk | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| R307 Optical Biometric Fingerprint Scanner Module | UART (57600 bps) | `GPIO16 (RX2), GPIO17 (TX2)` | 5V DC (<= 120mA) | Use twisted RX/TX jumper pair and level-shift TX down to 3.3V on ESP32/ESP8266. |
| 0.96" I2C OLED Greeting Screen + Enroll/Delete Key Buttons | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 5V Relay (Optional Door Strike) + Buzzer + Sloped Desk Enclosu | UART (57600 bps) | `GPIO32 (RX1), GPIO33 (TX1)` | 5V DC (<= 120mA) | Use twisted RX/TX jumper pair and level-shift TX down to 3.3V on ESP32/ESP8266. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Hardware UART2 communicates reliably at 57600 baud with the R307 optical scanner DSP.
2. Dedicated Enroll/Clear tactile buttons or web admin console assign numeric IDs cleanly mapped to employee/student names.
3. Valid finger placement captures minutiae ridges, searches 1,000 stored templates inside <800ms, and returns confidence score.
4. OLED displays personalized check-in confirmation ("Welcome Rahul • 09:04 AM") alongside buzzer tone feedback.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1045"></a>AVESH-PROJ-1045 — Smart Anti-Theft Bike & Vehicle GPS Immobilizer

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, NEO-6M GPS, SIM800L GSM, 30A Ignition Relay, MPU6050
- **Reference Page:** https://aveshtech.in/projects/smart-anti-theft-bike-vehicle-gps-immobilizer/ (DIY Kit ₹5,799 / Assembled ₹6,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Controller + MPU6050 Vibration/Lift Tamper Sensor | Detects hotwiring, wheel lock break & towing | 1 |
| u-blox NEO-6M GPS Receiver + Active External Antenna | Precision outdoor satellite location locking | 1 |
| SIM800L Quad-Band GSM/GPRS Modem + 12V-to-4V Buck Stage | Automotive 12V battery tolerant power conditioning | 1 |
| 30A 12V Automotive Immobilizer Relay + Backup Li-Ion UPS Cell | Cuts ignition coil remotely & survives battery cut | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Controller + MPU6050 Vibration/Lift Tamper Sensor | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| u-blox NEO-6M GPS Receiver + Active External Antenna | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| SIM800L Quad-Band GSM/GPRS Modem + 12V-to-4V Buck Stage | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 30A 12V Automotive Immobilizer Relay + Backup Li-Ion UPS Cell | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A rugged automotive 12V-to-5V/4.1V buck converter protects sensitive electronics from motorcycle alternator voltage spikes while charging an internal backup cell.
2. Arming parking mode puts ESP32 into vibration-interrupt monitoring on the MPU6050 accelerometer.
3. Sustained handlebar tampering or movement >30 meters from parked GPS coordinates triggers immediate SMS/call alerts.
4. Owner SMS command `#LOC` returns live coordinates and speed; `#CUTOFF` queues the 30A normally-closed ignition relay cleanly.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1046"></a>AVESH-PROJ-1046 — IoT Smart Smoke, Fire & Sprinkler Auto-Activation System

- **Controller:** ESP32 | **Difficulty:** Beginner | **Hardware Summary:** ESP32, MQ-2 Smoke, Dual IR Flame Sensor, Water Pump Sprinkler, Relay
- **Reference Page:** https://aveshtech.in/projects/iot-smart-smoke-fire-sprinkler-auto-activation/ (DIY Kit ₹4,599 / Assembled ₹5,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Fire Panel Controller | Sensor-fused fire verification + Telegram alerts | 1 |
| MQ-2 Combustible Smoke Sensor + IR Flame Sensor + DS18B20 Heat | 3-channel corroboration stops burnt-toast false sprays | 1 |
| 2-Channel Opto Relay + Mini 12V Sprinkler Pump + Brass Nozzle | Working mist/water suppression demo pump | 1 |
| 100dB Fire Siren + Strobe Beacon + 12V 2A Power Supply | Instant evacuation strobe & high-SPL warning | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| MQ-2 Combustible Smoke Sensor + IR Flame Sensor + DS18B20 Heat | 1-Wire Digital | `GPIO25` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| 2-Channel Opto Relay + Mini 12V Sprinkler Pump + Brass Nozzle | 2-Ch Opto GPIO | `GPIO26, GPIO27` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 100dB Fire Siren + Strobe Beacon + 12V 2A Power Supply | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Three orthogonal physical channels poll continuously: MQ-2 optical/chemical smoke PPM, 940nm flame emission, and DS18B20 temperature slope.
2. Single-channel kitchen toast smoke triggers Warning Chime + Push Alert only, preventing unnecessary water damage.
3. Dual-channel verification (Flame + Smoke OR Smoke + Heat Rise >8C/min) immediately triggers emergency Fire Suppression State.
4. Relay 1 kills power to local equipment outlets to eliminate electrical arcing while Relay 2 runs the pressurized water mist nozzle.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1047"></a>AVESH-PROJ-1047 — Smart Helmet with Accident Detection & Alcohol Interlock

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano + ESP8266/NRF24, MQ-3 Alcohol, FSR Wear Sensor, MPU6050, GSM
- **Reference Page:** https://aveshtech.in/projects/smart-helmet-accident-detection-alcohol-interlock/ (DIY Kit ₹6,099 / Assembled ₹6,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x Arduino Nano Boards (Helmet TX Unit + Bike Ignition RX Unit) | True two-piece wireless helmet-to-bike interlock | 2 |
| 2x NRF24L01 Wireless RF Modules + Relay Bike Starter Interlock | Prevents ignition unless helmet worn & sober | 1 |
| MQ-3 Breath Ethanol Alcohol Sensor + FSR Force Wear Strip | Verifies strap buckle/head fit + zero alcohol breath | 1 |
| MPU6050 Crash Impact Sensor + SIM800L GSM + NEO-6M GPS | Auto-sends Google Maps crash SOS upon hard impact | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| 2x Arduino Nano Boards (Helmet TX Unit + Bike Ignition RX Unit | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2x NRF24L01 Wireless RF Modules + Relay Bike Starter Interlock | 1-Ch Opto GPIO | `D4` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| MQ-3 Breath Ethanol Alcohol Sensor + FSR Force Wear Strip | Analog Gas Output | `A0` | 5V Heater Rail (150mA) | Allow 3–5 min heater warm-up (24h first burn-in) before recording clean-air R0 baseline. |
| MPU6050 Crash Impact Sensor + SIM800L GSM + NEO-6M GPS | UART (9600 bps AT) | `D2 (SoftRX), D3 (SoftTX)` | 4.0V–4.2V 2A Peak | Requires >= 2A burst current during GPRS/SMS registration; never feed from MCU 3.3V pin. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A slim force-sensitive pad inside the helmet liner confirms real skull wear (foil/hand tricks rejected cleanly via dynamic resistance bands).
2. Rider exhales briefly near the MQ-3 cheek-guard intake; ethanol under 0.03% BAC clears sobriety check.
3. Helmet Arduino transmits an encrypted 2.4GHz NRF24L01 clearance packet to the bike ignition module, closing the starter interlock relay.
4. During riding, onboard MPU6050 watches for violent >4.5g crash decelerations paired with horizontal rest tilt.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1048"></a>AVESH-PROJ-1048 — IoT Laser Tripwire Perimeter Intrusion Alarm

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, 650nm Laser Diode, Recessed Shrouded LDR, Siren, Mirrors
- **Reference Page:** https://aveshtech.in/projects/iot-laser-tripwire-perimeter-intrusion-alarm/ (DIY Kit ₹3,649 / Assembled ₹4,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Intrusion Controller | Pushes silent or siren breach alerts over Wi-Fi | 1 |
| 2x 5mW 650nm Focusable Brass Laser Diode Emitters + Mounts | Multi-bounce beam grid across gates/windows | 2 |
| Light-Shrouded Phototransistor/LDR + 2x Alignment Mirrors | Rejects sunlit daylight false drops cleanly | 1 |
| 100dB Security Siren + Silent-Arm Mode Toggle + 5V 2A PSU | Supports audible deterrent or stealth Telegram alert | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Intrusion Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2x 5mW 650nm Focusable Brass Laser Diode Emitters + Mounts | Digital GPIO | `D0 (GPIO16)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Light-Shrouded Phototransistor/LDR + 2x Alignment Mirrors | Analog Input | `A0 (10-bit 0–3.3V divider)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 100dB Security Siren + Silent-Arm Mode Toggle + 5V 2A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A focusable 650nm brass laser bounces cleanly across precision corner alignment mirrors onto a matte-black recessed optical receiver tunnel.
2. ESP8266 samples ambient baseline vs illuminated phototransistor voltage at 200Hz to resist smooth cloud/sunlight changes.
3. Any rapid opaque silhouette interruption lasting >25ms (eliminating flying mosquitoes/moths cleanly) trips an intrusion flag.
4. User-selectable Arm Modes toggle between Silent Intruder Alert (Telegram + App push) or Full 100dB Siren + Relay Floodlight.

> **Bench Tip:** Shield optical sensors from direct overhead flicker/sunlight and capture fresh white/black or ambient baseline thresholds inside the final demonstration room.

---

## <a id="avesh-proj-1049"></a>AVESH-PROJ-1049 — Smart Women Safety SOS Panic Device with Live Location

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, NEO-6M GPS, SIM800L GSM, Taser/Buzzer Warning, LiPo
- **Reference Page:** https://aveshtech.in/projects/smart-women-safety-sos-panic-device-live-location/ (DIY Kit ₹5,199 / Assembled ₹6,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Compact ESP32 MCU + 105dB Personal Rape-Whistle Piezo Siren | Instant attention-drawing panic strobe & buzzer | 1 |
| u-blox NEO-6M GPS Receiver + Ceramic Patch Antenna | Continuous live breadcrumb coordinates every 45s | 1 |
| SIM800L GSM Cellular Modem + High-Pulse LiPo Supply | Dials emergency contact + sends SMS live map pins | 1 |
| Recessed Anti-Pocket-False Dual-Tap SOS Switch + 1500mAh LiPo | Requires intentional 1.5s hold / double tap to fire | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Compact ESP32 MCU + 105dB Personal Rape-Whistle Piezo Siren | Analog Input | `GPIO34 (ADC1_CH6)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| u-blox NEO-6M GPS Receiver + Ceramic Patch Antenna | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| SIM800L GSM Cellular Modem + High-Pulse LiPo Supply | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Recessed Anti-Pocket-False Dual-Tap SOS Switch + 1500mAh LiPo | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Stays quietly in ultra-low battery watch mode with recessed switch requiring intentional 1.5s hold or rapid triple-press.
2. Triggering SOS activates both a blinding attention-grabbing LED strobe and piercing 105dB siren (with Silent Stealth toggle option).
3. NEO-6M acquires crisp latitude/longitude fixes cleanly and feeds formatted emergency maps URLs to the SIM800L modem.
4. SIM800L sends sequential SMS alerts to up to 3 registered guardian phone numbers and automatically initiates an emergency voice call.

> **Bench Tip:** SIM800L/GSM modules pull up to 2A burst current during network registration: supply 4.0–4.2V from a dedicated buck converter + 1000µF low-ESR cap and verify an active 2G/4G SIM with balance.

---

## <a id="avesh-proj-1050"></a>AVESH-PROJ-1050 — IoT Flood & Drain Water Level Early Warning System

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Waterproof JSN-SR04T Ultrasonic, Rain Gauge, LoRa/GSM
- **Reference Page:** https://aveshtech.in/projects/iot-flood-drain-water-level-early-warning/ (DIY Kit ₹5,649 / Assembled ₹6,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Controller + Waterproof PG7 Cable Gland IP65 Box | Computes water-level rise velocity (cm/min) | 1 |
| JSN-SR04T IP66 Waterproof Bridge/Culvert Ultrasonic Probe | Zero-contact flash flood depth measurement | 1 |
| Tipping/Optical Rain Gauge + SIM800L / LoRa Base Alert Link | Correlates upstream cloudbursts with culvert surge | 1 |
| 12V Solar / 18650 Pack + High-Visibility Road Strobe Beacon | Flashes roadside underpass flood caution automatically | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| JSN-SR04T IP66 Waterproof Bridge/Culvert Ultrasonic Probe | TRIG / ECHO Pulse | `GPIO25, GPIO26` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| Tipping/Optical Rain Gauge + SIM800L / LoRa Base Alert Link | SPI (433/868MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); NSS/CS: GPIO5` | 3.3V Regulated + GND | Never power on TX mode without the matched spring/whip antenna attached. |
| 12V Solar / 18650 Pack + High-Visibility Road Strobe Beacon | PV Charging Input | `Vin → Charge Reg / Panel` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A sealed automotive JSN-SR04T ultrasonic transducer mounts safely overhead on bridge piers away from floating logs and trash.
2. Kalman/median smoothing cleans turbulent monsoon wave ripples to compute exact water surface elevation above roadbed zero.
3. Derivative rate math flags rapid >3 cm/min flash-flood velocity surges well ahead of road overtopping.
4. Three tiered warning levels escalate cleanly from Advisory Watch -> Amber Caution -> Red Evacuation Siren/Strobe.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1051"></a>AVESH-PROJ-1051 — Smart Earthquake & Structural Vibration Alert Node

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, ADXL345 High-Res 3-Axis Accelerometer, SW-420, Siren, Gas Relay
- **Reference Page:** https://aveshtech.in/projects/smart-earthquake-structural-vibration-alert-node/ (DIY Kit ₹4,149 / Assembled ₹5,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Dual-Core Telemetry MCU | Runs STA/LTA seismic P-wave trigger ratio | 1 |
| ADXL345 13-Bit Precision 3-Axis Digital Accelerometer | Captures subtle 3.9mg seismic floor tremors | 1 |
| SW-420 Shock Switch + Active Gas/Mains Safety Cutoff Relay | Instant shutoff relay for building valves/power | 1 |
| 95dB Evacuation Buzzer + Emergency Exit White Flood LED + Battery | Lights dark hallways immediately during shakes | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ADXL345 13-Bit Precision 3-Axis Digital Accelerometer | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| SW-420 Shock Switch + Active Gas/Mains Safety Cutoff Relay | Digital GPIO | `GPIO25` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 95dB Evacuation Buzzer + Emergency Exit White Flood LED + Batt | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A precision ADXL345 digital accelerometer mounted flat inside a rigid wall pod samples triaxial ground acceleration at 100Hz over SPI/I2C.
2. High-pass filtering strips static 1g gravity tilt cleanly so structural vector magnitude isolates dynamic floor shaking.
3. Short-Term Average (1s) vs Long-Term Average (30s) ratio rejects single short door slams while catching sustained seismic P-wave pulses.
4. Confirmed tremors fire instant battery-backed evacuation strobes and sound loud alarm tones so families take Drop-Cover-Hold action.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1052"></a>AVESH-PROJ-1052 — IoT Smart Parcel Delivery Drop-Box with OTP Unlock

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, 4x4 Keypad, 16x2 I2C LCD, 12V Solenoid Lock, IR Drop Check
- **Reference Page:** https://aveshtech.in/projects/iot-smart-parcel-delivery-dropbox-otp-unlock/ (DIY Kit ₹4,749 / Assembled ₹5,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi + Cryptographic TOTP Controller | Generates & validates single-use 6-digit OTPs | 1 |
| 4x4 Membrane Matrix Keypad + 16x2 I2C LCD Prompt Screen | Courier enters dynamic 1-time unlock PIN | 1 |
| 12V Heavy Solenoid Deadbolt + Interior IR Drop Confirmation | Verifies box closes & parcel sits safely inside | 1 |
| Reed Lid Switch + 12V 2A Power Supply + Buzzer Alert | Alerts owner immediately when parcel lands inside | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 4x4 Membrane Matrix Keypad + 16x2 I2C LCD Prompt Screen | I2C (0x27 / 0x3F) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 12V Heavy Solenoid Deadbolt + Interior IR Drop Confirmation | Relay / MOSFET Switched | `Via Relay COM/NO` | 12V 2A Inductive Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| Reed Lid Switch + 12V 2A Power Supply + Buzzer Alert | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Homeowner clicks "Issue One-Time Courier PIN" from mobile web UI or Telegram Bot, generating a random 6-digit code active for 10 minutes.
2. Delivery executive enters that OTP onto the weather-resistant exterior keypad guided by clear instructions on the 16x2 LCD.
3. ESP32 matches PIN, burns that OTP token permanently so it cannot be reused later, and energizes the 12V solenoid bolt for 8 seconds.
4. Inside the vault, an IR drop-beam + magnetic lid reed switch detect parcel placement and latch closing reliably.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1053"></a>AVESH-PROJ-1053 — Smart Coal Mine & Confined Space Toxic Gas Monitor

- **Controller:** LoRa | **Difficulty:** Advanced | **Hardware Summary:** ESP32, MQ-7 (CO), MQ-4 (Methane), MQ-135, SX1278 LoRa, OLED
- **Reference Page:** https://aveshtech.in/projects/smart-coal-mine-confined-space-gas-monitor/ (DIY Kit ₹7,349 / Assembled ₹8,248)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x ESP32 Controllers + 2x SX1278 LoRa Modules + Antennas | Penetrates tunnels/sewers where zero Wi-Fi/4G works | 2 |
| MQ-7 (Carbon Monoxide) + MQ-4 (Methane CH4) + MQ-135 (NH3/H2S) | Full underground toxic & explosive atmosphere matrix | 1 |
| 0.96" OLED Local Helmet/Belt PPM Readout + SOS Vibration/Siren | Immediate worker evacuation warning underground | 1 |
| 18650 High-Capacity Battery Pack + MOSFET Duty Heater Circuit | High-current regulated MQ-7 heating cycle | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| LoRa | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 2x ESP32 Controllers + 2x SX1278 LoRa Modules + Antennas | SPI (433/868MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); NSS/CS: GPIO5` | 3.3V Regulated + GND | Never power on TX mode without the matched spring/whip antenna attached. |
| MQ-7 (Carbon Monoxide) + MQ-4 (Methane CH4) + MQ-135 (NH3/H2S) | Analog Gas Output | `GPIO34 (ADC1_CH6)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| 0.96" OLED Local Helmet/Belt PPM Readout + SOS Vibration/Siren | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 18650 High-Capacity Battery Pack + MOSFET Duty Heater Circuit | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A PWM transistor stage drives authentic 5V/1.4V dual-temperature cycling on the MQ-7 sensor so Carbon Monoxide sensitivity stays accurate rather than biased.
2. ESP32 continuously reads MQ-7 (CO), MQ-4 (Explosive CH4), and MQ-135 alongside shaft temperature/humidity.
3. Whenever toxic PPM approaches NIOSH exposure thresholds, high-SPL local buzzers & flashing red LEDs alert underground personnel.
4. Real-time gas vectors plus worker Panic-Button status broadcast over 433/866MHz LoRa through dense concrete and shafts to surface receivers.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1054"></a>AVESH-PROJ-1054 — IoT RFID School Bus Student Boarding & Parent SMS System

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** NodeMCU ESP8266, RC522 RFID, NEO-6M GPS, SIM800L GSM, LCD
- **Reference Page:** https://aveshtech.in/projects/iot-rfid-school-bus-boarding-parent-sms/ (DIY Kit ₹5,099 / Assembled ₹5,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi + Fleet Portal Logger | Tracks student seat toggle In-Bus vs Dropped-Off | 1 |
| MFRC522 RFID Boarding Scanner + 4x Student ID Cards + Tags | Fast contactless card tap at bus doorway | 1 |
| NEO-6M GPS Module + SIM800L GSM Cellular SMS Gateway | Sends boarding/drop timestamp + GPS pin to parents | 1 |
| 16x2 I2C Driver LCD ("No Child Left Behind Check") + Buzzer | Warns driver if any student card stays onboard at end | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi + Fleet Portal Logger | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MFRC522 RFID Boarding Scanner + 4x Student ID Cards + Tags | SPI (13.56 MHz) | `D5/GPIO14 (SCK), D6/GPIO12 (MISO), D7/GPIO13 (MOSI); SS/SDA: D8/GPIO15` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| NEO-6M GPS Module + SIM800L GSM Cellular SMS Gateway | UART (9600 bps AT) | `D6/GPIO12 (SoftRX), D5/GPIO14 (SoftTX)` | 4.0V–4.2V 2A Peak | Requires >= 2A burst current during GPRS/SMS registration; never feed from MCU 3.3V pin. |
| 16x2 I2C Driver LCD ("No Child Left Behind Check") + Buzzer | I2C (0x27 / 0x3F) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Students tap passive RFID backpack cards against the bus step reader during morning pickup and afternoon drop-off.
2. NodeMCU flips each UID state cleanly in memory between `BOARDED` and `DEBOARDED` while logging timestamp + GPS coordinates.
3. SIM800L dispatches immediate automated SMS confirmations to mapped guardian phone numbers with exact Google Maps boarding pin.
4. The driver console LCD keeps a persistent live "Onboard Students Count" counter visible throughout the trip.

> **Bench Tip:** SIM800L/GSM modules pull up to 2A burst current during network registration: supply 4.0–4.2V from a dedicated buck converter + 1000µF low-ESR cap and verify an active 2G/4G SIM with balance.

---

## <a id="avesh-proj-1055"></a>AVESH-PROJ-1055 — Smart Doorbell with Two-Way Notification & Snapshot

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32-CAM OV2640, Illuminated Chime Button, Indoor Chime Relay, PSU
- **Reference Page:** https://aveshtech.in/projects/smart-doorbell-two-way-notification-snapshot/ (DIY Kit ₹4,599 / Assembled ₹5,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32-CAM OV2640 Camera + USB-C Programmer Base | Captures high-clarity crisp visitor portraits | 1 |
| Metal Backlit Momentary Doorbell Ring Push Switch | Tactile backlit visitor push-to-ring interface | 1 |
| Indoor Wireless Relay Chime Speaker + External IPEX Antenna | Rings physical foyer bell + boosts door Wi-Fi | 1 |
| 5V 2A Supply + Weather-Hooded Wall Angled Bezel Case | Tilts lens cleanly onto visitor faces cleanly | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32-CAM OV2640 Camera + USB-C Programmer Base | DVP 8-bit Parallel | `Dedicated Camera Bus (GPIO0/5/18–39)` | 5V 2A Dedicated Rail | Requires clean 5V/2A feed to prevent brownout resets during Wi-Fi JPEG bursts. |
| Metal Backlit Momentary Doorbell Ring Push Switch | Digital Pull-Up | `GPIO12` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |
| Indoor Wireless Relay Chime Speaker + External IPEX Antenna | 1-Ch Opto GPIO | `GPIO13` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Hardware debounce filtering detects momentary press on the weather-sealed illuminated front doorbell ring button.
2. Within 200ms, the indoor foyer bell chime sounds cleanly via an isolated relay trigger while external strobe illuminates faces softly at night.
3. ESP32-CAM snaps a sharp portrait frame into PSRAM and posts directly to your family Telegram group within 1.5 seconds.
4. Owners click inline Telegram buttons to launch a live MJPEG video stream inside local browsers or fire an optional gate-unlock pulse.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1056"></a>AVESH-PROJ-1056 — IoT Server Room Temperature, Humidity & Water Leak Alarm

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Dual SHT31/DHT22 Precision Probes, Floor Rope Water Leak, Relay
- **Reference Page:** https://aveshtech.in/projects/iot-server-room-temp-humidity-water-leak-alarm/ (DIY Kit ₹4,599 / Assembled ₹5,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + Ethernet/MQTT Ready Controller | Dual-probe rack thermal delta + leak alarm | 1 |
| 2x High-Accuracy Digital Climate Probes (Intake vs Exhaust) | Measures rack ΔT thermal efficiency cleanly | 2 |
| 2-Meter Conductive Rope Floor Water Leak Detector Strip | Catches split-AC condensation drain overflows early | 1 |
| Backup AC Failover Relay Output + OLED + Loud Piezo Alarm | Switches standby cooling unit if primary AC trips | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + Ethernet/MQTT Ready Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Backup AC Failover Relay Output + OLED + Loud Piezo Alarm | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Dual digital temp/humidity probes sample Cold Rack Intake vs Hot Server Exhaust air every 5 seconds with 0.2C repeatability.
2. Floor-mounted dual-conductor sensing cable watches micro-amperage resistance shifts indicating AC pipe condensation drips.
3. Smart ΔT alerts recognize server cooling failure within 2 minutes of compressor trip—hours before CPU thermal shutdowns.
4. Emergency relay switches on standby exhaust blowers or backup split-AC control paths automatically.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1057"></a>AVESH-PROJ-1057 — Smart Drowsiness & Alcohol Detection Dashboard for Drivers

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4 (2GB), Pi Camera + IR Illuminator, MQ-3 Alcohol, Buzzer, OLED
- **Reference Page:** https://aveshtech.in/projects/smart-drowsiness-alcohol-detection-driver-dashboard/ (DIY Kit ₹15,899 / Assembled ₹16,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B (2GB RAM) + Armor Cooling Heatsinks | Real-time OpenCV Eye-Aspect-Ratio (EAR) inference | 1 |
| Raspberry Pi 5MP Camera + 850nm IR Night Vision Illumination LED | Tracks driver eyelid blinks accurately in dark cabs | 1 |
| MQ-3 Alcohol Sensor w/ MCP3008 / ESP8266 Co-Processor + Relay | Dual-factor DUI breath interlock + speed cutoff | 1 |
| 32GB Pre-Configured OpenCV/MediaPipe MicroSD + Buzzer + 5V 3A PSU | Zero manual dependency nightmare at boot | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi 4 Model B (2GB RAM) + Armor Cooling Heatsinks | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MQ-3 Alcohol Sensor w/ MCP3008 / ESP8266 Co-Processor + Relay | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 32GB Pre-Configured OpenCV/MediaPipe MicroSD + Buzzer + 5V 3A | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A pre-imaged 32GB Linux MicroSD boots directly into our Python OpenCV + MediaPipe FaceMesh tracking loop without manual pip compilation.
2. Dashboard camera + 850nm invisible IR light tracks 6 eyelid landmarks per frame at 20+ FPS regardless of cabin darkness or spectacles.
3. Continuous Eye Aspect Ratio (`EAR < 0.22`) across 15+ consecutive frames distinguishes deliberate sleeping nods from rapid normal blinks.
4. Co-processor reads MQ-3 ethanol vapors cleanly at cabin startup, holding vehicle ignition relay open unless sober check passes.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1107"></a>AVESH-PROJ-1107 — Long-Range Wireless Voice Walkie-Talkie & Emergency Intercom Pair

- **Controller:** Arduino Nano | **Difficulty:** Advanced | **Hardware Summary:** 2x Arduino Nano, 2x NRF24L01+PA, Mics, 2x 18650 BMS
- **Reference Page:** https://aveshtech.in/projects/nrf24-wireless-voice-walkie-talkie-intercom/ (DIY Kit ₹6,299 / Assembled ₹7,198)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller Pair (Pre-Flashed) | Matched dual-node RF transceiver MCUs | 2 |
| NRF24L01+PA+LNA 2.4GHz RF Transceivers + 3.3V Adapters | Long-range 1100m wireless audio packets | 2 |
| MAX9814 Auto-Gain Mic Modules + 3W Speakers + PAM8403 Amp | Half-duplex push-to-talk audio chain | 2 |
| 18650 2200mAh Li-Ion Cells + TP4056 BMS Chargers | Rechargeable portable handset power | 2 |
| Dual Soldered Perfboards + Push-to-Talk Switches & Wiring | Bench-soldered dual-unit hardware harness | 2 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller Pair (Pre-Flashed) | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| NRF24L01+PA+LNA 2.4GHz RF Transceivers + 3.3V Adapters | SPI (2.4 GHz) | `D13 (SCK), D12 (MISO), D11 (MOSI); CE/CSN: D10` | 3.3V Decoupled (10µF) | Place 10µF electrolytic directly across VCC/GND pins on NRF24L01 to suppress TX sag. |
| MAX9814 Auto-Gain Mic Modules + 3W Speakers + PAM8403 Amp | Digital GPIO | `D4` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 18650 2200mAh Li-Ion Cells + TP4056 BMS Chargers | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Both handsets boot from onboard 18650 Li-ion cells regulated cleanly through TP4056 protection and 3.3V RF adapters.
2. Pressing the Push-to-Talk switch flips the NRF24L01 radio from listen mode into high-speed 2Mbps TX streaming.
3. MAX9814 microphone modules apply automatic gain control to keep speech clear inside Arduino ADC sampling bounds.
4. The receiving Nano unpacks arriving RF payloads into high-frequency PWM audio driving the PAM8403 speaker stage.

> **Bench Tip:** Inspect lithium cell polarity twice before inserting into holders; never draw >1C sustained current through unprotected cells or charge below 0°C.

---

## <a id="avesh-proj-1130"></a>AVESH-PROJ-1130 — Optical 650nm Red-Laser & LDR Perimeter Tripwire Intrusion Alarm

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, 650nm Laser Diode, LDR Optical Receiver, Buzzer
- **Reference Page:** https://aveshtech.in/projects/red-laser-ldr-tripwire-security-detector/ (DIY Kit ₹3,749 / Assembled ₹4,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller | Instant optical trip interrupt MCU | 1 |
| 650nm 5mW Focusable Red Laser Transmitter Diode | Collimated visible security beam | 1 |
| LDR Photoresistor Divider Module + Alignment Shade Tube | Ambient-light immune target eye | 1 |
| High-Decibel Active Piezo Alarm + Latch Reset Button | Continuous latched intrusion siren | 1 |
| Mirror Deflector Chips + Adjustable Stand Brackets + USB | Multi-bounce zig-zag perimeter kit | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 650nm 5mW Focusable Red Laser Transmitter Diode | Digital GPIO | `D4` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| LDR Photoresistor Divider Module + Alignment Shade Tube | Digital GPIO | `D5 (PWM)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| High-Decibel Active Piezo Alarm + Latch Reset Button | Analog Input | `A0` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A regulated 5V supply powers the focusable 650nm red laser module pointed smoothly at the LDR receiver.
2. An opaque alignment cowl shields the LDR photoresistor so classroom ceiling lights never mask beam breaks.
3. While uninterrupted, the illuminated LDR maintains low resistance and keeps ADC telemetry above trigger bounds.
4. Any hand, vehicle, or intruder crossing the beam drops LDR signal below threshold in under 15ms.

> **Bench Tip:** Shield optical sensors from direct overhead flicker/sunlight and capture fresh white/black or ambient baseline thresholds inside the final demonstration room.

---

## <a id="avesh-proj-1140"></a>AVESH-PROJ-1140 — OLED Biometric Fingerprint Deadbolt Lock with Auto-Lock Timer

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, R307 Optical Fingerprint, OLED, Relay, 12V Solenoid
- **Reference Page:** https://aveshtech.in/projects/oled-biometric-fingerprint-deadbolt-lock/ (DIY Kit ₹5,749 / Assembled ₹6,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller | Adafruit Fingerprint UART security MCU | 1 |
| R307 / AS608 Optical Fingerprint Scanner Module | 1000-template hardware biometric matcher | 1 |
| 0.96-Inch SSD1306 I2C OLED Display ("LOCKED / ACCESS") | Crisp lock state & enroll prompt HUD | 1 |
| 12V Heavy Solenoid Deadbolt + 1-Ch Opto Relay + 1N4007 | Metal latch actuator with spike guard | 1 |
| 12V 2A Regulated Adapter + 830-Pt Breadboard + Buck | Dual-rail lock power & clean wiring | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| R307 / AS608 Optical Fingerprint Scanner Module | UART (57600 bps) | `D2 (SoftRX), D3 (SoftTX)` | 5V DC (<= 120mA) | Use twisted RX/TX jumper pair and level-shift TX down to 3.3V on ESP32/ESP8266. |
| 0.96-Inch SSD1306 I2C OLED Display ("LOCKED / ACCESS") | I2C (0x3C) | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 12V Heavy Solenoid Deadbolt + 1-Ch Opto Relay + 1N4007 | 1-Ch Opto GPIO | `D4` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 12V 2A Regulated Adapter + 830-Pt Breadboard + Buck | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A regulated 12V 2A barrel supply feeds the solenoid deadbolt coil and steps cleanly down to 5V for Nano logic.
2. Placing an enrolled thumb on the glowing R307 window triggers high-speed optical ridge capture and template matching.
3. Once confidence score clears threshold, the Arduino OLED switches state to display verified ID # and unlock countdown.
4. An opto-isolated relay pulls the steel solenoid pin inward against spring pressure for 5 seconds.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1157"></a>AVESH-PROJ-1157 — IR-Remote Selectable Multi-Mode Ultrasonic Security & Ranging Bench

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, 16x2 LCD, 38kHz IR Remote, HC-SR04, 4-LED Stage
- **Reference Page:** https://aveshtech.in/projects/ir-remote-multi-mode-ultrasonic-ranging-kit/ (DIY Kit ₹4,249 / Assembled ₹5,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller + 2x Paired 400-Pt Breadboards | Structured dual-deck mode-select testbench | 1 |
| 38kHz IR Receiver Diode + Hand-Held IR Remote Controller | Switch security/ranging modes wire-free | 1 |
| 16x2 I2C LCD Screen ("MODE: 1 ULTRASONIC" Readout) | Menu state & zone alert monitor | 1 |
| HC-SR04 Ultrasonic Head + 4-Zone Warning LEDs + Buzzer | Escalating proximity alert visual array | 1 |
| Color-Coded Silicone Jumper Loom + USB Cable | Orderly color-routed lab wiring | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 Controller + 2x Paired 400-Pt Breadboards | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 16x2 I2C LCD Screen ("MODE: 1 ULTRASONIC" Readout) | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| HC-SR04 Ultrasonic Head + 4-Zone Warning LEDs + Buzzer | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A 38 kHz IR receiver listens continuously for NEC protocol key codes off the handheld mini remote.
2. Pressing Mode keys switches live firmware cleanly between Precision Rangefinder (cm/in), Vault Proximity Alarm, and Dim Mode.
3. The 16x2 I2C display immediately shows the active state banner ("MODE: 1 ULTRASONIC") beside live target distance.
4. In Security Mode, four escalating colored LEDs light progressively as intruders approach inside 50 cm -> 10 cm.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1159"></a>AVESH-PROJ-1159 — Arduino Nano RFID Solenoid Deadbolt Lock with Live LCD Gate Prompt

- **Controller:** Arduino Nano | **Difficulty:** Beginner | **Hardware Summary:** Arduino Nano, RC522 RFID, 16x2 I2C LCD, 1-Ch Relay, 12V Deadbolt
- **Reference Page:** https://aveshtech.in/projects/arduino-nano-rfid-solenoid-lcd-lock/ (DIY Kit ₹4,749 / Assembled ₹5,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller | SPI RFID UID whitelist + timer MCU | 1 |
| MFRC522 13.56MHz RFID Reader + Card & Keyfob Tags | Fast contactless key verification | 1 |
| 16x2 I2C LCD Status Screen ("Door is Close Now!") | Clear readable cabinet/hostel state | 1 |
| 12V Electric Solenoid Deadbolt + 1-Ch Opto Relay + Diode | Heavy spring-loaded latch bolt | 1 |
| 830-Point Breadboard + 12V Buck Power Kit | Zero-solder clean demonstrator layout | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MFRC522 13.56MHz RFID Reader + Card & Keyfob Tags | SPI (13.56 MHz) | `D13 (SCK), D12 (MISO), D11 (MOSI); SS/SDA: D10` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| 16x2 I2C LCD Status Screen ("Door is Close Now!") | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 12V Electric Solenoid Deadbolt + 1-Ch Opto Relay + Diode | 1-Ch Opto GPIO | `D4` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 830-Point Breadboard + 12V Buck Power Kit | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 12V regulated supply drives the mechanical deadbolt coil while a step-down buck feeds clean 5V to Nano and LCD rails.
2. SPI polling scans continuously for 13.56MHz Mifare RFID tokens hovering near the blue RC522 coil.
3. Authorized UID matches illuminate the green welcome prompt on the 16x2 I2C screen.
4. A protected opto-relay retracts the brass-tongue 12V solenoid lock for 4 seconds with automatic re-latch.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1160"></a>AVESH-PROJ-1160 — ESP8266 Mini Wi-Fi Smart Keychain Finder & Anti-Loss Buzzer Tag

- **Controller:** ESP8266 (ESP-12F) | **Difficulty:** Intermediate | **Hardware Summary:** ESP-12F Wi-Fi PCB, Custom Keyfob Board, Piezo Buzzer, Coin Battery
- **Reference Page:** https://aveshtech.in/projects/esp8266-smart-keychain-anti-loss-finder/ (DIY Kit ₹4,699 / Assembled ₹5,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Custom Ultra-Mini Keyfob Double-Sided Green PCB | Precision key-ring wearable SMD footprint | 1 |
| ESP-12F Low-Power Wi-Fi RF Core + Tactile Panic Switch | Deep-sleep beacon & find-me trigger | 1 |
| High-dB Mini SMD Magnetic Piezo Buzzer | Audible 85dB ring inside couch/bag | 1 |
| CR2032 / Mini Li-Po Cell Holder + FTDI Clip Programmer | Low-profile keychain pocket energy + flasher | 1 |
| Keyring Hardware + SMD Pull-Up Resistors & Boot Kit | Pre-soldered compact pocket smart tracker | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP8266 (ESP-12F) | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP-12F Low-Power Wi-Fi RF Core + Tactile Panic Switch | Digital Pull-Up | `D0 (GPIO16)` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |
| High-dB Mini SMD Magnetic Piezo Buzzer | Analog Input | `A0 (10-bit 0–3.3V divider)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Microcontroller firmware rests primarily inside ultra-low-current light/deep sleep waking periodically to check phone pings.
2. Reversing the interaction, pressing the tiny onboard tactile fob switch fires an instant "Find My Phone" webhook.
3. Pressing Ring Keychain from the included mobile dashboard latches the buzzer in modulated attention tones.
4. Custom keyhole trace routing withstands pocket keys safely on reinforced PCB fiberglass.

> **Bench Tip:** For ESP8266 Mini Wi-Fi Smart Keychain Finder & Anti-Loss Buzzer Tag, avoid pulling NodeMCU boot-strapping pins (D3/GPIO0, D4/GPIO2, D8/GPIO15) to unexpected levels at power-on so flashing and cold resets succeed reliably.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
