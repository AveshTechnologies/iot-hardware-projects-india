# Smart City, Traffic & Logistics — Hardware Architecture & Pinout Index (21 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/smart-city-traffic-logistics/](https://aveshtech.in/projects/category/smart-city-traffic-logistics/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1080` | [IoT Smart Parking Slot Availability & Booking System](#avesh-proj-1080) | ESP32 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-smart-parking-slot-availability-booking/) |
| `AVESH-PROJ-1081` | [Smart Garbage Bin Fill-Level & Route Optimization System](#avesh-proj-1081) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-garbage-bin-fill-level-route-optimization/) |
| `AVESH-PROJ-1082` | [IoT Density-Based Smart Traffic Light with Ambulance Priority](#avesh-proj-1082) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-density-based-smart-traffic-light-ambulance/) |
| `AVESH-PROJ-1083` | [Smart Cold-Chain Vaccine & Food Delivery GPS/Temp Tracker](#avesh-proj-1083) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/smart-cold-chain-vaccine-food-gps-temp-tracker/) |
| `AVESH-PROJ-1084` | [IoT Smart Bus Stop ETA Display & Live Tracking](#avesh-proj-1084) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-bus-stop-eta-display-tracking/) |
| `AVESH-PROJ-1085` | [Smart Water Distribution Pipeline Leak & Pressure Monitor](#avesh-proj-1085) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-water-distribution-pipeline-leak-pressure/) |
| `AVESH-PROJ-1086` | [IoT Automated Toll Plaza with RFID Fast-Tag Simulation](#avesh-proj-1086) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-automated-toll-plaza-rfid-fasttag-simulation/) |
| `AVESH-PROJ-1087` | [Smart Public Toilet Hygiene & Ammonia Odor Monitor](#avesh-proj-1087) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-public-toilet-hygiene-ammonia-odor-monitor/) |
| `AVESH-PROJ-1088` | [IoT Smart Pothole & Road Quality Logger for Vehicles](#avesh-proj-1088) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-pothole-road-quality-logger-vehicles/) |
| `AVESH-PROJ-1089` | [Smart Railway Level Crossing Automated Gate & Alert](#avesh-proj-1089) | Arduino | Beginner | [Specs & Kit](https://aveshtech.in/projects/smart-railway-level-crossing-automated-gate/) |
| `AVESH-PROJ-1090` | [IoT Smart Bike Sharing Lock with QR & Bluetooth Unlock](#avesh-proj-1090) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-bike-sharing-lock-qr-ble-unlock/) |
| `AVESH-PROJ-1091` | [Smart Underground Cable Fault Distance Locator](#avesh-proj-1091) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-underground-cable-fault-distance-locator/) |
| `AVESH-PROJ-1120` | [Compact OLED & RFID Automated Smart Parking Barrier Gate](#avesh-proj-1120) | Arduino Nano / Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/compact-oled-rfid-parking-barrier-gate/) |
| `AVESH-PROJ-1123` | [Dual-Gate Entry/Exit RFID & Ultrasonic Smart Parking Boom System](#avesh-proj-1123) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/dual-gate-rfid-ultrasonic-parking-system/) |
| `AVESH-PROJ-1126` | [SIM800L GSM & Neo-6M GPS Live Google-Maps SMS Location Tracker](#avesh-proj-1126) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/gsm-neo6m-gps-sms-maps-tracker/) |
| `AVESH-PROJ-1131` | [Visible-Light Li-Fi Optical Wireless Text & Data Transceiver Kit](#avesh-proj-1131) | Arduino / PIC | Advanced | [Specs & Kit](https://aveshtech.in/projects/visible-light-lifi-optical-data-transceiver/) |
| `AVESH-PROJ-1144` | [IoT Smart City Solar Streetlight, Microgrid & Traffic Diorama Model](#avesh-proj-1144) | Arduino + ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-city-solar-streetlight-diorama/) |
| `AVESH-PROJ-1148` | [Compact Red 2WD Bluetooth & Ultrasonic Obstacle-Avoiding Rover](#avesh-proj-1148) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/compact-red-2wd-bluetooth-ultrasonic-bot/) |
| `AVESH-PROJ-1155` | [Arduino UNO RFID Automated Highway Toll Gate & Vehicle Counter](#avesh-proj-1155) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/arduino-rfid-highway-toll-gate-barrier/) |
| `AVESH-PROJ-1161` | [Stainless-Steel Touchless Ultrasonic Lid & Fill-Sense Smart Bin](#avesh-proj-1161) | ATmega328P Custom PCB | Intermediate | [Specs & Kit](https://aveshtech.in/projects/stainless-steel-ultrasonic-smart-dustbin/) |
| `AVESH-PROJ-1168` | [4-Sensor IR Automated Dual-Barrier Railway Level Crossing Gate](#avesh-proj-1168) | Arduino Nano / Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/ir-dual-barrier-railway-crossing-controller/) |

---

## <a id="avesh-proj-1080"></a>AVESH-PROJ-1080 — IoT Smart Parking Slot Availability & Booking System

- **Controller:** ESP32 | **Difficulty:** Beginner | **Hardware Summary:** ESP32, 4x IR/Ultrasonic Slot Bay Array, 16x2 LCD, 2x SG90 Gate Servos
- **Reference Page:** https://aveshtech.in/projects/iot-smart-parking-slot-availability-booking/ (DIY Kit ₹4,649 / Assembled ₹5,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Real-Time Web Slot Booking Server | Syncs web reservations & entry boom gates live | 1 |
| 4x IR Slot Bay Presence Sensors (Bays P1–P4) + Status LEDs | Turns Red Occupied / Green Available / Amber Reserved | 4 |
| 2x SG90 Entry/Exit Barrier Servos + Entry/Exit Gate Sensors | Opens automatically when spaces remain or booked ID matches | 2 |
| 16x2 I2C Entrance Display Board + Scaled 3D Parking Deck Base | Shows live Free Slot Count & Reserved Bay numbers | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 2x SG90 Entry/Exit Barrier Servos + Entry/Exit Gate Sensors | 50 Hz PWM Signal | `GPIO25` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| 16x2 I2C Entrance Display Board + Scaled 3D Parking Deck Base | I2C (0x27 / 0x3F) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Four bay sensors continuously scan individual parking stalls (`P1–P4`) using 500ms anti-sunlight debounce checks.
2. Bay LEDs immediately shift Green (Free), Red (Parked Car), or Amber (Web Booked) physically right on the deck plinth.
3. ESP32 hosts a live responsive booking web app letting commuters inspect open stalls and lock temporary bay reservations.
4. Approaching Entry IR detects cars cleanly and lifts the Entry SG90 Boom Gate ONLY while total open slots (`Free > 0`) exist.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1081"></a>AVESH-PROJ-1081 — Smart Garbage Bin Fill-Level & Route Optimization System

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Waterproof Lid Ultrasonic, MQ-135 Odor/Methane, Buzzer, Lid Servo
- **Reference Page:** https://aveshtech.in/projects/smart-garbage-bin-fill-level-route-optimization/ (DIY Kit ₹4,599 / Assembled ₹5,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi + Fleet Route Optimization Web Map Node | Flags >80% bins & ranks shortest pickup sequence | 1 |
| JSN-SR04T Waterproof / HC-SR04 Lid Ultrasonic Fill Gauge | Computes 0–100% bin volume + auto-open hand wave | 1 |
| MQ-135 Putrefaction / Ammonia Gas + Flame/Fire Bin Sensor | Catches smelly wet rot & cigarette bin fires early | 1 |
| SG90/MG90S Touchless Lid Servo + 18650 Battery Pack + Case | Hygienic auto-open lid + remote municipal alerting | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| JSN-SR04T Waterproof / HC-SR04 Lid Ultrasonic Fill Gauge | TRIG / ECHO Pulse | `GPIO25, GPIO26` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| MQ-135 Putrefaction / Ammonia Gas + Flame/Fire Bin Sensor | Analog Gas Output | `GPIO34 (ADC1_CH6)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| SG90/MG90S Touchless Lid Servo + 18650 Battery Pack + Case | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A downward-facing sealed ultrasonic transducer measures air gap to trash pile height across 5 averaged readings after lid closure.
2. Side proximity detection triggers the hygienic MG90S motorized lid servo for 5 seconds when pedestrians walk up with waste.
3. Internal MQ-135 watches organic methane/ammonia spoilage gases so smelly half-full fish/fruit waste bins get priority pickup too!
4. Sudden lid heat/smoke spikes flash critical "Bin Fire Hazard" alarms instantaneously onto city control rooms.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1082"></a>AVESH-PROJ-1082 — IoT Density-Based Smart Traffic Light with Ambulance Priority

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Mega + ESP8266, 8x IR Lane Density Sensors, 4x RYG Poles, 433MHz/RF Ambulance TX
- **Reference Page:** https://aveshtech.in/projects/iot-density-based-smart-traffic-light-ambulance/ (DIY Kit ₹6,849 / Assembled ₹7,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Mega 2560 + ESP8266 Telemetry Co-Controller | Manages 4-way dynamic green timers + web logs | 1 |
| 8x IR Dual-Zone Queue Sensors (2 per N/S/E/W Approach) | Grades Low / Medium / High Jam Density live | 8 |
| 4x 3-LED RYG Signal Poles + 4x 7-Segment/OLED Wait Timers | Real 4-junction tabletop intersection board | 4 |
| Handheld/Toy Ambulance RF Emergency Transmitter Node | Clears immediate Green Corridor within <1s! | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Mega 2560 + ESP8266 Telemetry Co-Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 4x 3-LED RYG Signal Poles + 4x 7-Segment/OLED Wait Timers | I2C (0x3C) | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Eight IR queue sensors (Near + Far check per approach) measure real vehicle backlog along North, South, East, and West lanes.
2. Controller allocates adaptive Green intervals dynamically: 0s skip for empty approaches up to extended clear timers on backed-up arms.
3. A fairness anti-starvation counter ensures quiet cross-streets still get guaranteed clearance after two skipped busy cycles.
4. An included wireless RF Ambulance Beacon button simulates an approaching ambulance (`Road North/East`), latching Emergency Priority Mode.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1083"></a>AVESH-PROJ-1083 — Smart Cold-Chain Vaccine & Food Delivery GPS/Temp Tracker

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, DS18B20 Vaccine Probe, NEO-6M GPS, SIM800L GSM, SD Logger, Reed
- **Reference Page:** https://aveshtech.in/projects/smart-cold-chain-vaccine-food-gps-temp-tracker/ (DIY Kit ₹5,899 / Assembled ₹6,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 + MicroSD + DS3231 Tamper-Evident Chain Log | Records unbreakable cold-chain audit history | 1 |
| DS18B20 Stainless Probe + Optical Box-Lid Light/Reed Tamper | Detects unauthorized insulated box openings en route | 1 |
| NEO-6M GPS + SIM800L GSM Live Cloud Alert Modem | Maps exact highway spot where temp >8C occurred | 1 |
| 2600mAh Li-Ion Holdover Pack + OLED Readout + Insulated Pouch Probe | Shows cumulative thermal breach minutes live | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| NEO-6M GPS + SIM800L GSM Live Cloud Alert Modem | UART (9600 bps AT) | `GPIO16 (RX2), GPIO17 (TX2)` | 4.0V–4.2V 2A Peak | Requires >= 2A burst current during GPRS/SMS registration; never feed from MCU 3.3V pin. |
| 2600mAh Li-Ion Holdover Pack + OLED Readout + Insulated Pouch | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A sleek insulated box pass-through probe continuously records vaccine tray Celsius every 30 seconds alongside internal box light/reed tamper checks.
2. Each record locks cleanly onto MicroSD with DS3231 timestamp, GPS latitude/longitude, and excursion duration counters.
3. Cumulative Mean Kinetic Temperature & Total Minutes Above 8.0C (`MKT / MKT Breach Alarm`) compute live onboard the ESP32.
4. Instant threshold breach >8.0C for 5 consecutive minutes triggers cellular SMS alert directly to fleet managers with highway location pin.

> **Bench Tip:** SIM800L/GSM modules pull up to 2A burst current during network registration: supply 4.0–4.2V from a dedicated buck converter + 1000µF low-ESR cap and verify an active 2G/4G SIM with balance.

---

## <a id="avesh-proj-1084"></a>AVESH-PROJ-1084 — IoT Smart Bus Stop ETA Display & Live Tracking

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** 2x ESP32 (Bus GPS TX + Stop Display Board), NEO-6M GPS, OLED/Matrix
- **Reference Page:** https://aveshtech.in/projects/iot-smart-bus-stop-eta-display-tracking/ (DIY Kit ₹5,449 / Assembled ₹6,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x ESP32 Controllers (On-Bus GPS Tracker + Bus-Stop Signboard) | Complete working Bus-to-Stop live ETA demo pair | 2 |
| NEO-6M GPS Receiver + Active External Antenna (On-Bus Node) | Live route speed & distance-to-stop telemetry | 1 |
| 1.3"/0.96" Dual OLED / P10-Ready Stop ETA Display Module + Buzzer | Prints "Route 4B • 1.2 km • ETA: 4 Mins" | 1 |
| Passenger Arrival Alert Button + 2x USB-C Power Leads & Stands | Stop passenger button signals bus driver upcoming stop | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 2x ESP32 Controllers (On-Bus GPS Tracker + Bus-Stop Signboard) | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| NEO-6M GPS Receiver + Active External Antenna (On-Bus Node) | UART (9600 NMEA) | `GPIO32 (RX1), GPIO33 (TX1)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| 1.3"/0.96" Dual OLED / P10-Ready Stop ETA Display Module + Buz | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Passenger Arrival Alert Button + 2x USB-C Power Leads & Stands | Digital Pull-Up | `GPIO25` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. On-Bus Unit 1 acquires real-time satellite fixes (`Lat, Lon, km/h`) over u-blox NEO-6M GPS every 3 seconds.
2. Vehicle speed feeds exponential smoothing (`EMA`) to stop erratic stop-light velocity spikes from making ETA jump wildly.
3. Coordinates publish seamlessly to cloud MQTT / local wireless broker cleanly tagged with Route ID (`SHUTTLE-101`).
4. Bus-Stop Shelter Unit 2 computes exact remaining Haversine meters and prints clear Arrival ETA (`4 Mins • 850m Away`) on screen.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1085"></a>AVESH-PROJ-1085 — Smart Water Distribution Pipeline Leak & Pressure Monitor

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Dual YF-S201 Flow Meters, Pressure Sensor, 12V Valve, OLED
- **Reference Page:** https://aveshtech.in/projects/smart-water-distribution-pipeline-leak-pressure/ (DIY Kit ₹5,949 / Assembled ₹6,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Controller + Interrupt Pulse Flow Calculator | Compares Zone Inlet vs Outlet flow conservation | 1 |
| 2x YF-S201 Brass/Polymer Flow Turbines + Bypass Valve Rig | Simulates working main pipe + controlled middle leak tap | 2 |
| Inline Water Pressure Transducer + 12V Auto Shutoff Valve | Detects pressure collapse + seals ruptured pipe automatically | 1 |
| 0.96" OLED Live LPM Diff Gauge + Acoustic Leak Alarm | Displays exact Liters/Min Lost cleanly on screen | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Controller + Interrupt Pulse Flow Calculator | Pulse Interrupt | `GPIO25` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 2x YF-S201 Brass/Polymer Flow Turbines + Bypass Valve Rig | Pulse Interrupt | `GPIO26` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Inline Water Pressure Transducer + 12V Auto Shutoff Valve | Relay / MOSFET Switched | `Via Relay COM/NO` | 12V 2A Inductive Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| 0.96" OLED Live LPM Diff Gauge + Acoustic Leak Alarm | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A connectable desktop PVC manifold routes flow through Upstream Sensor Q1 -> Simulated Leak Tap -> Downstream Sensor Q2.
2. Dual hardware interrupts tally turbine Hall pulses synchronously on ESP32 every 1 second (`L/min` calibration accurate to +/-3%).
3. During normal flow, `Q1 - Q2` stays inside small 3% tolerance bands; opening the middle bypass valve spikes differential loss immediately.
4. Line pressure collapse paired with `ΔQ > 8%` distinguishes true pipe ruptures cleanly from partial sensor silt drag.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1086"></a>AVESH-PROJ-1086 — IoT Automated Toll Plaza with RFID Fast-Tag Simulation

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, RC522 RFID, Dual IR Vehicle Sensors, SG90 Boom Gate, 16x2 LCD
- **Reference Page:** https://aveshtech.in/projects/iot-automated-toll-plaza-rfid-fasttag-simulation/ (DIY Kit ₹4,349 / Assembled ₹5,248)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Toll Backend Controller | Maintains live FASTag vehicle balances + web logs | 1 |
| MFRC522 RFID Reader + 4x FASTag Smart Cards/Tags | Deduces vehicle class toll automatically upon scan | 1 |
| SG90 Boom Barrier Arm + Dual Lane IR Entry/Cleared Sensors | Never slams barrier early on long trucks/buses! | 1 |
| 16x2 I2C Toll Booth Display + 3D Printed Toll Arch & Plinth | Displays Car Type, Toll Fee ₹85 & Balance cleanly | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Toll Backend Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MFRC522 RFID Reader + 4x FASTag Smart Cards/Tags | SPI (13.56 MHz) | `D5/GPIO14 (SCK), D6/GPIO12 (MISO), D7/GPIO13 (MOSI); SS/SDA: D8/GPIO15` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| SG90 Boom Barrier Arm + Dual Lane IR Entry/Cleared Sensors | 50 Hz PWM Signal | `D0 (GPIO16)` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| 16x2 I2C Toll Booth Display + 3D Printed Toll Arch & Plinth | I2C (0x27 / 0x3F) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Vehicle approaching Entry IR wakes the toll booth gantry ("Welcome • Scan FASTag") and switches traffic LED Amber.
2. MFRC522 reads the tag UID (`Car / LCV / Blacklisted`), validating wallet rupee balance against cloud/EEPROM tariff tables.
3. Sufficient credit deducts exact toll instantly, switches gate signal Green, and raises the SG90 boom gate arm to 90 degrees.
4. Crucially, an exit-side IR clear sensor waits until the full vehicle length crosses cleanly before smoothly dropping the gate behind.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1087"></a>AVESH-PROJ-1087 — Smart Public Toilet Hygiene & Ammonia Odor Monitor

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, MQ-137 Ammonia Sensor, Dual-IR Footfall Counter, Feedback Buttons
- **Reference Page:** https://aveshtech.in/projects/smart-public-toilet-hygiene-ammonia-odor-monitor/ (DIY Kit ₹4,799 / Assembled ₹5,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Hygiene Telemetry MCU | Tracks Ammonia PPM + Usage Footfalls + Staff Slips | 1 |
| MQ-137 Dedicated Ammonia (NH3) Gas Sensor Module | High selectivity for urine/organic restroom odor | 1 |
| Directional Dual-IR Entry/Exit Footfall People Counter | Triggers auto-clean dispatch every 25 visits! | 1 |
| 3-Button Smiley Feedback Pod + Exhaust Relay + Janitor RFID | Logs Clean/Okay/Dirty ratings & verifies staff cleaning | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Hygiene Telemetry MCU | Analog Gas Output | `GPIO34 (ADC1_CH6)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| MQ-137 Dedicated Ammonia (NH3) Gas Sensor Module | Analog Gas Output | `GPIO35 (ADC1_CH7)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| 3-Button Smiley Feedback Pod + Exhaust Relay + Janitor RFID | SPI (13.56 MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); SS/SDA: GPIO5` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A directional dual-IR gate tracks `A->B` entries vs `B->A` exits at the doorway cleanly to increment exact Visits-Since-Last-Cleaning.
2. Dedicated MQ-137 tin-oxide gas sensor samples NH3 ammonia urine-odor levels every 10 seconds inside the stall ceiling.
3. Crossing ammonia thresholds switches ceiling exhaust fan relays ON immediately while raising cleaning urgency.
4. Traveler taps on the outside Smiley feedback box register live satisfaction metrics and dispatch alerts upon repeated Dirty votes.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1088"></a>AVESH-PROJ-1088 — IoT Smart Pothole & Road Quality Logger for Vehicles

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, MPU6050 6-Axis Vertical Z-Shock IMU, NEO-6M GPS, MicroSD
- **Reference Page:** https://aveshtech.in/projects/iot-smart-pothole-road-quality-logger-vehicles/ (DIY Kit ₹4,549 / Assembled ₹5,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi + High-Speed IMU Sampling Logger | Runs Z-axis vertical jerk & International Roughness Index | 1 |
| MPU6050 6-Axis IMU + Vibration Mount (Vehicle Floor Mount) | Measures vertical Z-axis jolt (`m/s^3`) cleanly at 200Hz | 1 |
| NEO-6M GPS Module + External Dash Antenna | Stamps exact road pothole Lat/Lon & vehicle km/h | 1 |
| MicroSD Heatmap CSV Logger + 12V Car USB Adapter Pod | Exports KML/GeoJSON heatmap pins for Google Maps | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi + High-Speed IMU Sampling Logger | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| MPU6050 6-Axis IMU + Vibration Mount (Vehicle Floor Mount) | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| NEO-6M GPS Module + External Dash Antenna | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| MicroSD Heatmap CSV Logger + 12V Car USB Adapter Pod | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A gravity-calibration startup step maps board mounting orientation cleanly via rotation matrices even if bolted slightly tilted on a scooter dash.
2. ESP32 polls MPU6050 Z-axis acceleration at 200Hz while NEO-6M streams real-time speed (`km/h`) and coordinates.
3. High-pass filtering computes Z-axis Jerk (`dAz/dt`) normalized against current GPS speed so slow speed-breakers don’t mimic violent potholes.
4. Detected impacts (`Severity: Minor / Moderate / Deep Crater`) append instantaneously with Lat/Lon onto MicroSD CSV + GeoJSON.

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1089"></a>AVESH-PROJ-1089 — Smart Railway Level Crossing Automated Gate & Alert

- **Controller:** Arduino | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno/ESP8266, 4x Long-Range Track IR Sensors, 2x Servo Gates, Siren
- **Reference Page:** https://aveshtech.in/projects/smart-railway-level-crossing-automated-gate/ (DIY Kit ₹4,649 / Assembled ₹5,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno / ESP8266 Directional Crossing Controller | Bidirectional track state machine + obstacle check | 1 |
| 4x Track IR Approach/Depart Sensors + Obstacle Road Check | Supports trains approaching cleanly from EITHER direction! | 4 |
| 2x Synchronized SG90 Servo Level-Crossing Gates | Left + Right dual barrier lowering w/ 4s warning | 2 |
| Alternating Red/Green Crossing Signal LEDs + Siren + 3D Track Rig | Complete tabletop crossing gantry model | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno / ESP8266 Directional Crossing Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2x Synchronized SG90 Servo Level-Crossing Gates | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Alternating Red/Green Crossing Signal LEDs + Siren + 3D Track | Digital / PWM Tone | `D5 (PWM)` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A directional two-sensor state machine identifies exact Left-to-Right vs Right-to-Left train approach direction at Track Entry.
2. Approach triggers Red road crossing warning strobes + siren cleanly for 4 seconds so vehicles clear the tracks ahead of gate movement.
3. An ultrasonic/IR track-bed occupancy check confirms center road clearance before dual synchronized SG90 road gates glide down cleanly.
4. Gates hold locked safely throughout passage until the far opposing departure sensor sees the train’s last carriage clear completely.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1090"></a>AVESH-PROJ-1090 — IoT Smart Bike Sharing Lock with QR & Bluetooth Unlock

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32 BLE+Wi-Fi, Heavy Solenoid/Servo Ring Lock, NEO-6M GPS, QR WebUI
- **Reference Page:** https://aveshtech.in/projects/iot-smart-bike-sharing-lock-qr-ble-unlock/ (DIY Kit ₹5,549 / Assembled ₹6,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Dual-Mode BLE + Wi-Fi Smart Lock MCU | Authenticates QR trip tokens & BLE proximity unlock | 1 |
| Heavy Solenoid Bolt / High-Torque Metal Gear Ring Lock Actuator | Positive locking clamp w/ locked-reed verification | 1 |
| NEO-6M GPS Location Tracker + MPU6050 Move Tamper | Stops unauthorized dragging + enforces campus geofence | 1 |
| 18650 Li-Ion Battery Pack + QR Asset Tag + Buzzer | Scan-to-Unlock smartphone browser PWA trip flow | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Dual-Mode BLE + Wi-Fi Smart Lock MCU | Digital GPIO | `GPIO25` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Heavy Solenoid Bolt / High-Torque Metal Gear Ring Lock Actuato | Digital GPIO | `GPIO26` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| NEO-6M GPS Location Tracker + MPU6050 Move Tamper | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| 18650 Li-Ion Battery Pack + QR Asset Tag + Buzzer | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Stands sleep calmly watching MPU6050 vibration; unauthorized dragging while locked triggers a loud onboard siren immediately.
2. Scanning the QR sticker opens a sleek mobile web rental card that sends a signed unlock token over BLE/Wi-Fi to the ESP32.
3. The metal actuator bolt snaps open cleanly, chimes Start Trip, and logs moving NEO-6M GPS campus tracks dynamically.
4. At trip end, rider slides the physical lock ring shut—a magnetic reed check confirms mechanical latch engagement before stopping billing.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1091"></a>AVESH-PROJ-1091 — Smart Underground Cable Fault Distance Locator

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32/Arduino, Precision Ohm-Law Resistor Feeder Array, 3-Phase Relays, LCD
- **Reference Page:** https://aveshtech.in/projects/smart-underground-cable-fault-distance-locator/ (DIY Kit ₹4,849 / Assembled ₹5,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + High-Resolution ADC Calibration | Scans R, Y, B lines sequentially & alerts exact km | 1 |
| 3-Phase Underground Wire Kilometric Resistor Test Matrix (4x 1km Steps) | Real switchable fault simulation board (`1,2,3,4 km`) | 1 |
| 4-Channel Scanning Relay Array + Precision Reference Shunt | Isolates R-Phase, Y-Phase & B-Phase fault checks | 1 |
| 16x2 I2C LCD Readout + 5V 2A Power Supply + Fault Test Switches | Prints e.g. "Y-PHASE SHORT @ 3.0 KM!" live + Wi-Fi map | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 4-Channel Scanning Relay Array + Precision Reference Shunt | 4-Ch Opto GPIO | `GPIO25, GPIO26, GPIO27, GPIO14` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 16x2 I2C LCD Readout + 5V 2A Power Supply + Fault Test Switche | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A dedicated 3-phase feeder simulator board models uniform line resistance (`1 km, 2 km, 3 km, 4 km`) with physical fault toggles per phase.
2. ESP32 steps a 4-channel scanning relay cleanly across Red, Yellow, and Blue phases sequentially every 2 seconds.
3. When any toggle fault shorts a conductor to Earth/Neutral at e.g. 3 km, voltage drop across a precision series reference resistor steps cleanly.
4. ESP32 reads steady voltage ratios via 12-bit calibrated ADC lookup tables, identifying BOTH faulted phase and exact kilometer span.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1120"></a>AVESH-PROJ-1120 — Compact OLED & RFID Automated Smart Parking Barrier Gate

- **Controller:** Arduino Nano / Uno | **Difficulty:** Beginner | **Hardware Summary:** MCU, RC522 RFID Tower, 0.96" OLED, SG90 Boom Gate, Deck
- **Reference Page:** https://aveshtech.in/projects/compact-oled-rfid-parking-barrier-gate/ (DIY Kit ₹4,099 / Assembled ₹4,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Compact Arduino Controller Board + SPI Expansion | UID validation & boom timing MCU | 1 |
| MFRC522 13.56MHz RFID Reader + Upright Display Stand + Tags | Vertical card-tap gantry reader | 1 |
| 0.96-Inch I2C OLED Gate Status Monitor ("ACCESS / DENIED") | Crisp miniature toll lane marquee | 1 |
| SG90 Micro Servo + Yellow Boom Barrier Arm + Base Lane | 3D/acrylic lane plate & rotating barrier | 1 |
| Piezo Buzzer + Lane LED Indicators + Harness | Audible beep & Go/Stop light bar | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano / Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| MFRC522 13.56MHz RFID Reader + Upright Display Stand + Tags | SPI (13.56 MHz) | `D13 (SCK), D12 (MISO), D11 (MOSI); SS/SDA: D10` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| 0.96-Inch I2C OLED Gate Status Monitor ("ACCESS / DENIED") | I2C (0x3C) | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| SG90 Micro Servo + Yellow Boom Barrier Arm + Base Lane | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Piezo Buzzer + Lane LED Indicators + Harness | Analog Input | `A0` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A sleek white roadway deck houses hidden wiring beneath a clean upright RC522 card reader tower.
2. Tapping an RFID tag reads its 4-byte UID over SPI in under 20ms and matches it against stored EEPROM passes.
3. Valid IDs trigger "WELCOME / GATE OPEN" on the 0.96-inch OLED display with a dual-tone confirmation chirp.
4. The SG90 boom motor sweeps smoothly to 90° vertical for 4 seconds before lowering back horizontally.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1123"></a>AVESH-PROJ-1123 — Dual-Gate Entry/Exit RFID & Ultrasonic Smart Parking Boom System

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, RFID Reader, OLED, Dual SG90 Booms, Road Base
- **Reference Page:** https://aveshtech.in/projects/dual-gate-rfid-ultrasonic-parking-system/ (DIY Kit ₹5,499 / Assembled ₹6,398)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller + Sensor Bus Expansion | Multi-lane entry/exit state machine | 1 |
| MFRC522 RFID Pass Reader + 0.96" OLED Bay Display | Slot remaining count & entry verification | 1 |
| Dual SG90 Servo Motor Barrier Arms (Entry + Exit) | Independent lane gate actuators | 2 |
| 2-Lane Striped Roadway Diorama Platform + Sensor Brackets | Complete dual-lane smart city layout | 1 |
| IR Slot Presence Sensors + Jumper Loom + 5V Supply | Prevents gate close while car crosses | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 Controller + Sensor Bus Expansion | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MFRC522 RFID Pass Reader + 0.96" OLED Bay Display | I2C (0x3C) | `A4 (SDA), A5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Dual SG90 Servo Motor Barrier Arms (Entry + Exit) | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. The OLED lot board starts calibrated to full slot count (e.g., 4 FREE) beside the red/white entry kiosk.
2. Scanning a valid RFID tag drops slot availability by 1, logs entry, and sweeps the entry servo boom up 90°.
3. If slot capacity reaches zero, the entry gate rejects further entries with "LOT FULL" on OLED while permitting exits.
4. Departing vehicles trigger the exit IR lane sensor, opening the exit servo arm cleanly and restoring free bay count.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1126"></a>AVESH-PROJ-1126 — SIM800L GSM & Neo-6M GPS Live Google-Maps SMS Location Tracker

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, SIM800L GSM, u-blox Neo-6M GPS, 16x2 LCD, 18650
- **Reference Page:** https://aveshtech.in/projects/gsm-neo6m-gps-sms-maps-tracker/ (DIY Kit ₹5,249 / Assembled ₹6,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P MCU Controller | NMEA parser & AT-command SMS host | 1 |
| u-blox Neo-6M GPS Receiver Module + Ceramic Antenna | Precision NMEA satellite lat/lng lock | 1 |
| SIM800L Quad-Band GSM/GPRS Module + Spring Antenna | Two-way cellular SMS & GPRS alerts | 1 |
| 18650 High-Drain Li-Ion Cell + TP4056 + Buck/Capacitor | 2A burst-capable GSM power regulation | 1 |
| 16x2 LCD Status Readout + Dual Soldered Perfboards | Live lat/lng display & cellular link indicators | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P MCU Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| u-blox Neo-6M GPS Receiver Module + Ceramic Antenna | UART (9600 NMEA) | `D2 (SoftRX), D3 (SoftTX)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| SIM800L Quad-Band GSM/GPRS Module + Spring Antenna | UART (9600 bps AT) | `D7 (SoftRX), D8 (SoftTX)` | 4.0V–4.2V 2A Peak | Requires >= 2A burst current during GPRS/SMS registration; never feed from MCU 3.3V pin. |
| 18650 High-Drain Li-Ion Cell + TP4056 + Buck/Capacitor | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 16x2 LCD Status Readout + Dual Soldered Perfboards | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |

### Architecture & Signal Flow

1. A high-discharge 18650 battery paired with low-ESR capacitors stabilizes SIM800L cellular network registration.
2. The Neo-6M GPS antenna locks NMEA GGA/RMC sentences and parses live coordinates at 1 Hz.
3. Real-time latitude, longitude, and satellite fix counts print on the local 16x2 status LCD.
4. On receiving an authorized SMS keyword or emergency trigger, Arduino builds a Google Maps query string.

> **Bench Tip:** SIM800L/GSM modules pull up to 2A burst current during network registration: supply 4.0–4.2V from a dedicated buck converter + 1000µF low-ESR cap and verify an active 2G/4G SIM with balance.

---

## <a id="avesh-proj-1131"></a>AVESH-PROJ-1131 — Visible-Light Li-Fi Optical Wireless Text & Data Transceiver Kit

- **Controller:** Arduino / PIC | **Difficulty:** Advanced | **Hardware Summary:** TX/RX MCU PCB, High-Speed White LED, Photodiode, HC-05, LCD
- **Reference Page:** https://aveshtech.in/projects/visible-light-lifi-optical-data-transceiver/ (DIY Kit ₹5,499 / Assembled ₹6,398)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Transmitter & Receiver Embedded Controller Boards | UART Manchester / OOK optical framing | 2 |
| High-Speed White/Warm Modulation LED Array + FET Driver | Rapid-switching visible-light carrier | 1 |
| Fast PIN Photodiode Optical Receiver + Comparator Stage | High-bandwidth light pulse decoder | 1 |
| HC-05 Bluetooth Phone Input Interface + 16x2 I2C LCD | Send live SMS messages via light beam | 1 |
| Matched Optical Bench Perfboards + Protective Tubing | Handheld aligned TX/RX pair | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino / PIC | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| HC-05 Bluetooth Phone Input Interface + 16x2 I2C LCD | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Users send custom text strings from an Android Bluetooth terminal into the Li-Fi Transmitter board.
2. Firmware encodes ASCII characters into OOK (On-Off Keying) light pulses switching the fast driver FET.
3. To human eyes the bright LED emitter appears steady, though carrier pulses flip thousands of times per second.
4. The Receiver PIN photodiode detects tiny optical brightness shifts and shapes crisp digital square waves.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1144"></a>AVESH-PROJ-1144 — IoT Smart City Solar Streetlight, Microgrid & Traffic Diorama Model

- **Controller:** Arduino + ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** Solar Gantry Array, IR Traffic Cars, Auto Streetlights, LCD, Board
- **Reference Page:** https://aveshtech.in/projects/iot-smart-city-solar-streetlight-diorama/ (DIY Kit ₹9,799 / Assembled ₹10,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Custom Multi-Zone Smart City Roadway Diorama Platform | Marked asphalt avenues, crossings & buildings | 1 |
| Overhead Solar PV Gantry Array + Charge Control & Battery | Clean solar microgrid street energy bus | 1 |
| Arduino Controller + ESP Telemetry + 16x2 Live City LCD | Coordinates traffic flow & solar load KPI | 1 |
| Automated LDR + IR Motion Smart LED Streetlight Poles | Dims to 30% idle & boosts on passing cars | 6 |
| Smart Traffic Signal LED Gantries + Miniature Vehicles | Multi-intersection synchronized exhibit kit | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino + ESP8266 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Overhead Solar PV Gantry Array + Charge Control & Battery | PV Charging Input | `Vin → Charge Reg / Panel` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Arduino Controller + ESP Telemetry + 16x2 Live City LCD | I2C (0x27 / 0x3F) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Automated LDR + IR Motion Smart LED Streetlight Poles | Analog Input | `A0 (10-bit 0–3.3V divider)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |

### Architecture & Signal Flow

1. The gantry-mounted solar panel charges a 5V microgrid storage pack feeding streetlight poles and signal gantries.
2. An ambient dusk LDR keeps public streetlights off by day and arms dim energy-saving twilight standby at night.
3. Recessed IR sensors along lane curbs detect approaching miniature vehicles ahead of each streetlight zone.
4. Controller PWM channels ramp upcoming LED poles smoothly to 100% brightness and softly dim trailing lights.

> **Bench Tip:** Inspect lithium cell polarity twice before inserting into holders; never draw >1C sustained current through unprotected cells or charge below 0°C.

---

## <a id="avesh-proj-1148"></a>AVESH-PROJ-1148 — Compact Red 2WD Bluetooth & Ultrasonic Obstacle-Avoiding Rover

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, Red 2WD Chassis, L298N, HC-05 BLE, HC-SR04
- **Reference Page:** https://aveshtech.in/projects/compact-red-2wd-bluetooth-ultrasonic-bot/ (DIY Kit ₹4,999 / Assembled ₹5,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller + Mini Breadboard Deck | Dual-mode auto/Bluetooth rover brain | 1 |
| Red 2WD Dual-Motor Acrylic Chassis + Castor Wheel + BO Gear | Nimble compact indoor robot platform | 1 |
| L298N Dual H-Bridge Driver + HC-SR04 Ultrasonic Sensor | Precision reverse/turn & wall sensing | 1 |
| HC-05 Bluetooth SPP Module + App Remote Firmware | Seamless Android mobile gamepad mode | 1 |
| Dual 18650 Battery Holder + Hardware Kit | Clean balanced center-of-mass power | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 Controller + Mini Breadboard Deck | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| L298N Dual H-Bridge Driver + HC-SR04 Ultrasonic Sensor | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| HC-05 Bluetooth SPP Module + App Remote Firmware | UART SPP (9600/38400) | `D2 (SoftRX), D3 (SoftTX)` | 5V VCC (3.3V RX Logic) | Use 1kΩ/2kΩ voltage divider on HC-05 RX when wired to a 5V Arduino TX pin. |
| Dual 18650 Battery Holder + Hardware Kit | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A balanced 2S battery holder feeds full drive current to the L298N H-bridge while regulating 5V cleanly for Arduino.
2. Front HC-SR04 ultrasonic sensors continuously sweep 20 cm ahead during autonomous roam mode.
3. Detecting an obstacle stops inner wheels, kicks briefly in reverse, and pivots right until path clearance returns.
4. Sending manual commands from any Android Bluetooth RC app temporarily yields agile differential control.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1155"></a>AVESH-PROJ-1155 — Arduino UNO RFID Automated Highway Toll Gate & Vehicle Counter

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, MFRC522 RFID, Servo Boom Gate, Status LEDs, Car
- **Reference Page:** https://aveshtech.in/projects/arduino-rfid-highway-toll-gate-barrier/ (DIY Kit ₹4,399 / Assembled ₹5,298)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller + Mini Breadboard Bridge | FASTag UID deduction & traffic logic | 1 |
| MFRC522 13.56MHz RFID Reader + Card + Keyfob Tags | Simulates windshield FASTag transponder | 1 |
| SG90 Boom Barrier Actuator + Traffic Stop/Go LEDs | Clean mechanical barrier & signal bay | 1 |
| Roadbed Display Diorama Board + Toy Car Prop | Ready desktop toll plaza demonstrator | 1 |
| Piezo Confirmation Buzzer + Jumper Set + 5V Cable | Audible toll deduction & gate chime | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| MFRC522 13.56MHz RFID Reader + Card + Keyfob Tags | SPI (13.56 MHz) | `D13 (SCK), D12 (MISO), D11 (MOSI); SS/SDA: D10` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| SG90 Boom Barrier Actuator + Traffic Stop/Go LEDs | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Piezo Confirmation Buzzer + Jumper Set + 5V Cable | Analog Input | `A0` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A toy test car carrying an attached RFID transponder rolls up to the red-beacon highway toll lane.
2. Scanning within 4 cm transfers its 32-bit UID over SPI into the Arduino toll controller.
3. Firmware verifies valid prepaid credit balance in volatile/EEPROM accounts and subtracts the lane fee.
4. Green LED indicators light up alongside a chime while the servo gate swings up smoothly to 90°.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1161"></a>AVESH-PROJ-1161 — Stainless-Steel Touchless Ultrasonic Lid & Fill-Sense Smart Bin

- **Controller:** ATmega328P Custom PCB | **Difficulty:** Intermediate | **Hardware Summary:** Brushed Steel Cylinder Bin, ATmega328P PCB, Ultrasonic, Dual Servo
- **Reference Page:** https://aveshtech.in/projects/stainless-steel-ultrasonic-smart-dustbin/ (DIY Kit ₹6,249 / Assembled ₹7,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Brushed Stainless-Steel Desktop Flip-Top Cylinder Bin | Clean durable clinic/office enclosure | 1 |
| Custom Etched ATmega328P Bare-Metal Control PCB | Dedicated MCU + crystal + servo driver | 1 |
| Dual Ultrasonic Proximity + Internal Fill-Level Sensor | Auto hand-open + full-bin lock indicator | 1 |
| Geared Stainless Lid Actuator Servo + Internal Arm | Smooth quiet weighted steel lid lift | 1 |
| Rechargeable Battery Harness + Indicator LEDs | Cordless hygienic placement anywhere | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ATmega328P Custom PCB | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Custom Etched ATmega328P Bare-Metal Control PCB | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Dual Ultrasonic Proximity + Internal Fill-Level Sensor | TRIG / ECHO Pulse | `D5 (PWM), D6 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| Geared Stainless Lid Actuator Servo + Internal Arm | 50 Hz PWM Signal | `D7` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Rechargeable Battery Harness + Indicator LEDs | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Front-aligned ultrasonic pulses sample approach zones every 75ms without wasting idle battery current.
2. Wave detection engages an internal high-torque servo pulling the balanced steel hinged lid wide open.
3. Simultaneously, a downward interior check samples waste pile height while the lid settles down.
4. Once garbage sits within 5 cm of top rim repeatedly, a panel Full LED locks open-prevent alerts cleanly.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1168"></a>AVESH-PROJ-1168 — 4-Sensor IR Automated Dual-Barrier Railway Level Crossing Gate

- **Controller:** Arduino Nano / Uno | **Difficulty:** Intermediate | **Hardware Summary:** Custom PCB/Arduino, 4x IR Track Sensors, Dual Boom Actuators, LCD
- **Reference Page:** https://aveshtech.in/projects/ir-dual-barrier-railway-crossing-controller/ (DIY Kit ₹6,199 / Assembled ₹7,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Railway Crossing Roadway Diorama + Dual Geared Booms | Opposing twin safety gates + toy car prop | 1 |
| Custom Embedded Controller PCB + 16x2 I2C Status LCD | Bidirectional train approach state machine | 1 |
| 4x Directional IR Track Arrival & Departure Sensors | Handles trains coming from either left/right | 4 |
| Dual Motor / Servo Boom Gate Drive Stages + H-Bridge | Synchronized opposing road closures | 2 |
| Warning Siren Buzzer + Signal Lights + Wiring Loom | Rail/road red/green interlocking beacons | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano / Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Custom Embedded Controller PCB + 16x2 I2C Status LCD | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Dual Motor / Servo Boom Gate Drive Stages + H-Bridge | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Warning Siren Buzzer + Signal Lights + Wiring Loom | Digital / PWM Tone | `D5 (PWM)` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Inner and outer IR track pairs identify train direction accurately whether arriving from east or west approaches.
2. Upstream trip alerts the controller, sounding trackside caution chimes and dropping road beacons to solid red.
3. Synchronized dual gate motors rotate twin opposing striped barriers cleanly across both highway lanes.
4. The 16x2 LCD tracks train crossing progress while rejecting nuisance single-pedestrian flickers via timeout debounce.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
