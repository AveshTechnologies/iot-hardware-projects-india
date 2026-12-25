# Industrial IoT (IIoT) & Smart Manufacturing — Hardware Architecture & Pinout Index (21 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/industrial-iot-manufacturing/](https://aveshtech.in/projects/category/industrial-iot-manufacturing/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1058` | [IoT Predictive Maintenance Vibration Monitor for Motors](#avesh-proj-1058) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/iot-predictive-maintenance-vibration-monitor-motors/) |
| `AVESH-PROJ-1059` | [Modbus RTU RS485 to MQTT Industrial Gateway](#avesh-proj-1059) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/modbus-rtu-rs485-mqtt-industrial-gateway/) |
| `AVESH-PROJ-1060` | [IoT Smart Conveyor Belt Object Counter & Defect Sorter](#avesh-proj-1060) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-conveyor-belt-object-counter-sorter/) |
| `AVESH-PROJ-1061` | [Automated 3-Phase Motor Protection & Starter Controller](#avesh-proj-1061) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/automated-3-phase-motor-protection-starter/) |
| `AVESH-PROJ-1062` | [IoT Industrial Boiler Pressure & Temperature SCADA Node](#avesh-proj-1062) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-industrial-boiler-pressure-temp-scada-node/) |
| `AVESH-PROJ-1063` | [Smart Warehouse Inventory Weight-Tracking Shelf](#avesh-proj-1063) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-warehouse-inventory-weight-tracking-shelf/) |
| `AVESH-PROJ-1064` | [IoT Compressed Air & Pneumatic Leak Flow Monitor](#avesh-proj-1064) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-compressed-air-pneumatic-leak-flow-monitor/) |
| `AVESH-PROJ-1065` | [Smart CNC / 3D Printer Enclosure Thermal & Smoke Cutoff](#avesh-proj-1065) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-cnc-3d-printer-enclosure-thermal-smoke-cutoff/) |
| `AVESH-PROJ-1066` | [IoT Diesel Generator Fuel Level & Runtime Monitor](#avesh-proj-1066) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-diesel-generator-fuel-level-runtime-monitor/) |
| `AVESH-PROJ-1067` | [Smart Factory Noise Pollution & Decibel Compliance Logger](#avesh-proj-1067) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-factory-noise-pollution-decibel-logger/) |
| `AVESH-PROJ-1068` | [IoT RFID Asset & Tool Tracking System for Workshops](#avesh-proj-1068) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-rfid-asset-tool-tracking-workshops/) |
| `AVESH-PROJ-1069` | [Automated Dip Coating / Lab Process Stepper Controller](#avesh-proj-1069) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/automated-dip-coating-lab-process-stepper/) |
| `AVESH-PROJ-1112` | [Automated Waterproof DS18B20 Liquid Heater Temperature Controller](#avesh-proj-1112) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/automated-ds18b20-liquid-heater-thermostat/) |
| `AVESH-PROJ-1114` | [Portable TFT Biometric & Sensor Waveform Data Logger Enclosure](#avesh-proj-1114) | Arduino / ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/portable-tft-sensor-field-data-logger-box/) |
| `AVESH-PROJ-1116` | [Automated TCS3200 RGB Color Sensor Ball & Object Sorting Machine](#avesh-proj-1116) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/automated-tcs3200-color-object-sorting-machine/) |
| `AVESH-PROJ-1122` | [Pocket Handheld Ultrasonic Digital Distance Meter & Surface Tape](#avesh-proj-1122) | Arduino Pro Mini | Beginner | [Specs & Kit](https://aveshtech.in/projects/handheld-ultrasonic-digital-rangefinder-meter/) |
| `AVESH-PROJ-1125` | [Microcontroller Automated 74xx/40xx Digital IC Logic Tester (ZIF)](#avesh-proj-1125) | Arduino Nano | Advanced | [Specs & Kit](https://aveshtech.in/projects/automated-zif-socket-digital-ic-tester/) |
| `AVESH-PROJ-1132` | [Arduino Mega 2560 High-Speed SPI TFT Vector HUD Instrumentation Kit](#avesh-proj-1132) | Arduino Mega 2560 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/arduino-mega-vector-hud-instrumentation-kit/) |
| `AVESH-PROJ-1141` | [All-Terrain Metal Tracked Tank Robot with Wi-Fi Telemetry Control](#avesh-proj-1141) | ESP8266 / Arduino | Advanced | [Specs & Kit](https://aveshtech.in/projects/metal-tracked-tank-robot-wifi-telemetry/) |
| `AVESH-PROJ-1147` | [Vertical PID Closed-Loop Ultrasonic Ball Control & Observer Rig](#avesh-proj-1147) | Arduino Uno | Advanced | [Specs & Kit](https://aveshtech.in/projects/vertical-pid-ultrasonic-ball-control-rig/) |
| `AVESH-PROJ-1151` | [Autonomous 4WD Mobile Platform with 4-DOF Gripper Robotic Arm](#avesh-proj-1151) | Arduino Uno | Advanced | [Specs & Kit](https://aveshtech.in/projects/autonomous-4wd-mobile-4dof-gripper-arm/) |

---

## <a id="avesh-proj-1058"></a>AVESH-PROJ-1058 — IoT Predictive Maintenance Vibration Monitor for Motors

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, ADXL345/MPU6050 SPI Accelerometer, DS18B20 Bearing Temp, FFT
- **Reference Page:** https://aveshtech.in/projects/iot-predictive-maintenance-vibration-monitor-motors/ (DIY Kit ₹4,699 / Assembled ₹5,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Dual-Core DSP Controller | Runs 512-point real-time Cooley-Tukey FFT | 1 |
| ADXL345 / MPU6050 High-Speed SPI Vibration Sensor Pod | 3200Hz ODR triaxial motor bearing harmonics | 1 |
| DS18B20 Magnetic Stator Bearing Temp Probe + 0.96" OLED | Correlates friction heat + RMS velocity (mm/s) | 1 |
| Industrial Magnetic Mounting Pod + Shielded Cat5 Probe Cable | Attaches directly to motor housing steel | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ADXL345 / MPU6050 High-Speed SPI Vibration Sensor Pod | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| DS18B20 Magnetic Stator Bearing Temp Probe + 0.96" OLED | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A neodymium-mounted metal sensor pod transfers motor bearing vibration cleanly over shielded SPI cable to the main controller box.
2. ESP32 DMA timer interrupts capture 512 triaxial acceleration bursts at 1.6 kHz and strip DC gravity cleanly.
3. A windowed 512-point FFT converts time shocks into harmonic spectral frequency bins, isolating shaft imbalance (`1X RPM`) from worn bearing chatter.
4. RMS vibration velocity (`mm/s`) combines with stator housing temperature to classify Healthy / Satisfactory / Unsatisfactory / Trip risk per ISO 10816.

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1059"></a>AVESH-PROJ-1059 — Modbus RTU RS485 to MQTT Industrial Gateway

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, Dual MAX485 Auto-Direction / Isolated RS485, DIN Case
- **Reference Page:** https://aveshtech.in/projects/modbus-rtu-rs485-mqtt-industrial-gateway/ (DIY Kit ₹4,899 / Assembled ₹5,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Hardware UART2 Bridge | Async MQTT client + Modbus polling scheduler | 1 |
| Industrial Isolated/TVS-Protected RS485 MAX485 Module | 120-ohm termination + differential A/B ESD guard | 1 |
| Simulated Modbus RTU Slave Test Node (Arduino + Temp/Pot) | Pre-wired live Modbus slave so you can test day 1 | 1 |
| DIN-Rail 3D Mountable Control Case + 12V/24V Industrial Buck PSU | Runs directly off 24V PLC cabinet rails cleanly | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Controller + Hardware UART2 Bridge | UART → RS485 Diff | `GPIO16 (RX2), GPIO17 (TX2) + DE/RE GPIO25` | 5V DC + GND (A/B Pair) | Add 120Ω termination resistor across A–B differential pair on long industrial runs. |
| Industrial Isolated/TVS-Protected RS485 MAX485 Module | UART → RS485 Diff | `GPIO32 (RX1), GPIO33 (TX1) + DE/RE GPIO26` | 5V DC + GND (A/B Pair) | Add 120Ω termination resistor across A–B differential pair on long industrial runs. |
| Simulated Modbus RTU Slave Test Node (Arduino + Temp/Pot) | UART → RS485 Diff | `GPIO26 (RX), GPIO27 (TX) + DE/RE GPIO27` | 5V DC + GND (A/B Pair) | Add 120Ω termination resistor across A–B differential pair on long industrial runs. |
| DIN-Rail 3D Mountable Control Case + 12V/24V Industrial Buck P | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Industrial DC buck regulation drops standard 24V PLC control cabinet power smoothly to ripple-free 5V/3.3V logic.
2. Configured via simple web UI (Slave IDs, Baud rate, Start Register, Function Codes 03/04/06), the ESP32 schedules deterministic RS485 bus polls.
3. MAX485 DE/RE transceiver lines switch half-duplex RS485 pairs reliably across up to 1,000 meters of industrial shielded cable.
4. Validated CRC-16 responses map register words (Int16, Float32 ABCD/CDAB) directly into typed MQTT JSON payloads (`vfd/rpm`, `meter/kwh`).

> **Bench Tip:** Rest the assembly flat and motionless for the first 2 seconds after power-on while firmware samples gyro zero-rate bias offsets to prevent continuous angular drift.

---

## <a id="avesh-proj-1060"></a>AVESH-PROJ-1060 — IoT Smart Conveyor Belt Object Counter & Defect Sorter

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Mini DC Conveyor Belt Frame, TCS3200 Color, IR Gate, MG90S
- **Reference Page:** https://aveshtech.in/projects/iot-smart-conveyor-belt-object-counter-sorter/ (DIY Kit ₹6,249 / Assembled ₹7,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi PLC Logic & Tally Controller | Publishes Pass/Reject shifts & OEE rates live | 1 |
| 3D-Printed Motorized Tabletop Conveyor Belt Mechanism (12V) | Smooth rubber/grip belt rollers + DC drive motor | 1 |
| TCS3200 RGB Optical Color/Defect Sensor + IR Entry Photogate | Detects package presence + rejects wrong-color units | 1 |
| MG90S Divert Gate Servo + L298N Speed Driver + 16x2 I2C LCD | Deflects defective units into reject chute + tallies OEE | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| TCS3200 RGB Optical Color/Defect Sensor + IR Entry Photogate | Freq-Out Digital | `GPIO25, GPIO26, GPIO27` | 3.3V / 5V + GND | Shield white LED ring from ambient glare and store RGB white/black reference counts. |
| MG90S Divert Gate Servo + L298N Speed Driver + 16x2 I2C LCD | I2C (0x27 / 0x3F) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A variable-speed PWM L298N driver turns the precision 3D-printed roller conveyor smoothly without slipping test blocks.
2. When a test block breaks the entry IR photogate beam, conveyor timing pauses briefly or windows optical capture cleanly beneath the white-LED illuminated hood.
3. TCS3200 scans RGB photodiode frequencies across R/G/B filter banks and checks normalized Euclidean ratio against learned OK color profiles.
4. Off-color/defective parts schedule an encoder/timed MG90S servo arm sweep deflecting the item cleanly down the reject ramp.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1061"></a>AVESH-PROJ-1061 — Automated 3-Phase Motor Protection & Starter Controller

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, 3x ZMPT101B Voltage, ACS712/CT Current, Relay Contactor
- **Reference Page:** https://aveshtech.in/projects/automated-3-phase-motor-protection-starter/ (DIY Kit ₹5,299 / Assembled ₹6,198)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + RMS Sample Math Core | Phase imbalance + dry-run fault detection | 1 |
| 3x ZMPT101B Precision AC Voltage Transformers (R-Y-B Phases) | Monitors single-phasing, over/under-voltage safely | 3 |
| ACS712 20A / SCT-013 Current Sensor + Phase Sequence Logic | Catches locked-rotor stall & dry-run no-load current | 1 |
| 2-Channel 10A Contactor Hold/Trip Relay + OLED + Indicator LEDs | Replaces manual Green/Red Dol starter push buttons | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ACS712 20A / SCT-013 Current Sensor + Phase Sequence Logic | Analog Output | `GPIO34 (ADC1_CH6)` | 5V / 3.3V + GND | Zero-offset calibrate at 0A load (2.5V mid-rail on ACS712 5V) using >= 64 samples. |
| 2-Channel 10A Contactor Hold/Trip Relay + OLED + Indicator LED | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Three independent ZMPT101B transformer-isolated modules step down R, Y, and B AC sine waves cleanly across ESP32 ADC channels.
2. Firmware samples true Root-Mean-Square (`Vrms`) across 5 full 50Hz AC cycles to measure each phase accurately free of ripple noise.
3. Auto-start sequence waits a configurable 30s grid-stabilization timer only when all 3 phases stand balanced between 190V and 255V phase-to-neutral.
4. Monitoring continuous motor current (`Irms`) differentiates blocked rotor overloads cleanly from under-current dry-well loss.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1062"></a>AVESH-PROJ-1062 — IoT Industrial Boiler Pressure & Temperature SCADA Node

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, MAX6675 K-Type Thermocouple, 0-12 Bar Pressure Transducer
- **Reference Page:** https://aveshtech.in/projects/iot-industrial-boiler-pressure-temp-scada-node/ (DIY Kit ₹5,499 / Assembled ₹6,398)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + 0.96" OLED Local Gauge | Publishes high-heat SCADA alerts & curves | 1 |
| MAX6675 K-Type Thermocouple + Stainless M6 High-Temp Probe | Reads furnace/steam lines accurately up to 800C | 1 |
| 0.5–4.5V Steel 0–1.2 MPa (0–12 Bar) Pressure Transducer (G1/4") | Linear voltage scaling to PSI/Bar steam limits | 1 |
| Safety Vent Solenoid Relay + High-SPL Alarm + Divider Board | Auto pressure-relief valve & emergency fuel trip | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Controller + 0.96" OLED Local Gauge | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Safety Vent Solenoid Relay + High-SPL Alarm + Divider Board | 1-Ch Opto GPIO | `GPIO25` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A shielded K-Type thermocouple junction terminates into the MAX6675 SPI converter with automated cold-junction ambient compensation.
2. A precision 5V-to-3.3V resistor divider scales the 0.5–4.5V steel transducer signal cleanly into linearized Bar & PSI engineering units.
3. ESP32 evaluates pressure-rate escalation (`dP/dt`) and high-temp cutouts simultaneously at 5Hz loop frequency.
4. Crossing Warning limits activates a panel strobe alarm; Critical ceiling pressure opens the safety relief/burner trip relay cleanly.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1063"></a>AVESH-PROJ-1063 — Smart Warehouse Inventory Weight-Tracking Shelf

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, 2x/4x Load Cells, Dual HX711 ADCs, OLED Bin Screen
- **Reference Page:** https://aveshtech.in/projects/smart-warehouse-inventory-weight-tracking-shelf/ (DIY Kit ₹5,299 / Assembled ₹6,198)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Warehouse Bin Telemetry Controller | Divides net shelf grams by exact unit SKU weight | 1 |
| 2x Precision Bar Load Cells (5kg + 10kg Multi-Zone) + 2x HX711 ADCs | Tracks two distinct hardware fastener bins live | 2 |
| 0.96" OLED Bin Count Display + Tare/Re-Learn Push Keys | Shows live Screw/Bolt/Part Qty & Reorder Status | 1 |
| 3D-Printed Dual Weighing Platter Trays + 5V USB-C Supply | Ready tabletop warehouse shelf rack demo | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Warehouse Bin Telemetry Controller | 2-Wire Serial (DT/SCK) | `GPIO25, GPIO26` | 5V DC + GND | Shield E+/E-/A+/A- bridge leads from motor noise; tare zero and calibrate with a known gram mass. |
| 0.96" OLED Bin Count Display + Tare/Re-Learn Push Keys | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A sleek 3D twin-bin rack mounts two rigid aluminum bar load cells bolted safely to minimize bending corner torque error.
2. Pressing "Learn Sample Unit" places 10 identical screws/parts on a bin to compute precise average unit weight down to ~0.2 grams.
3. Continuous 10Hz HX711 polling captures bin removals cleanly once platter vibration settles for 1.5 seconds.
4. ESP32 converts net grams into integer remaining unit count (`floor(net_grams / unit_grams)`) displayed directly on the shelf OLED.

> **Bench Tip:** Keep HX711 four-wire bridge leads short and twisted; tare zero at idle and verify linearity with two known calibration weights (e.g., 100g & 500g) before saving the scale factor.

---

## <a id="avesh-proj-1064"></a>AVESH-PROJ-1064 — IoT Compressed Air & Pneumatic Leak Flow Monitor

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Dual Hall Flow Sensors, Pressure Transducer, Solenoid Cutoff
- **Reference Page:** https://aveshtech.in/projects/iot-compressed-air-pneumatic-leak-flow-monitor/ (DIY Kit ₹5,849 / Assembled ₹6,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Hardware Pulse Interrupt Counters | Captures high-speed flow pulses accurately | 1 |
| 2x YF-S201 / Brass Hall-Effect Inline Flow Sensors (1/2" BSP) | Measures upstream vs downstream delta flow loss | 2 |
| 0–12 Bar Pressure Sensor + 12V Shutoff Solenoid Valve + Relay | Isolates non-working branch overnight upon leak | 1 |
| 0.96" OLED Live LPM/PSI Display + 12V 2A Power Supply | Shows leak rate (L/min) & monthly rupee waste | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Controller + Hardware Pulse Interrupt Counters | Pulse Interrupt | `GPIO25` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 2x YF-S201 / Brass Hall-Effect Inline Flow Sensors (1/2" BSP) | Pulse Interrupt | `GPIO26` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 0–12 Bar Pressure Sensor + 12V Shutoff Solenoid Valve + Relay | 1-Ch Opto GPIO | `GPIO27` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 0.96" OLED Live LPM/PSI Display + 12V 2A Power Supply | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Dual Hall-effect rotor sensors trigger crisp rising-edge hardware GPIO interrupts on the ESP32 to compute volumetric L/min accurately.
2. An inline pressure transducer tracks header air/water PSI stability simultaneously during idle machine periods.
3. Idle-Leak Detection checks compare upstream flow vs downstream usage (`ΔFlow > 8%` indicates burst line leakage cleanly).
4. During configured night/holiday off-hours, persistent residual creep triggers leak alarms and closes the 12V isolation solenoid.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1065"></a>AVESH-PROJ-1065 — Smart CNC / 3D Printer Enclosure Thermal & Smoke Cutoff

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, High-Precision Thermistor/DS18B20, MQ-2 Smoke, 25A SSR AC Cutoff
- **Reference Page:** https://aveshtech.in/projects/smart-cnc-3d-printer-enclosure-thermal-smoke-cutoff/ (DIY Kit ₹4,799 / Assembled ₹5,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Watchdog Controller + Chamber Fan PWM | Monitors overnight prints & controls exhaust fan | 1 |
| Fotek SSR-25DA 25A Solid-State Relay + Aluminum Heatsink | Sparkless optical AC power kill switch (Zero Arc!) | 1 |
| MQ-2 Electrical/ABS Smoke Sensor + Flame IR + NTC Chamber Probe | Triple-redundant runaway fire detector | 1 |
| 12V Chamber Exhaust Fan + High-SPL Buzzer + Manual Latch Reset | Safe manual inspect reset before power restores | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Watchdog Controller + Chamber Fan PWM | Relay / MOSFET Switched | `Via Relay COM/NO` | 5V External Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| Fotek SSR-25DA 25A Solid-State Relay + Aluminum Heatsink | 1-Ch Opto GPIO | `GPIO25` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| MQ-2 Electrical/ABS Smoke Sensor + Flame IR + NTC Chamber Prob | Analog Gas Output | `GPIO34 (ADC1_CH6)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| 12V Chamber Exhaust Fan + High-SPL Buzzer + Manual Latch Reset | Relay / MOSFET Switched | `Via Relay COM/NO` | 12V 2A Inductive Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A ceiling-mounted NTC/DS18B20 thermal probe regulates enclosure exhaust fan PWM smoothly during long PETG/ABS prints without warping parts.
2. Continuous watchdog firmware cross-checks sudden smoke PPM spikes (MQ-2) and 760–1100nm infrared flare fluctuations.
3. Any thermal runaway (>58C enclosure) or smoke event drops the Fotek SSR control signal immediately at AC zero-crossing with zero electrical spark.
4. A manual Latching Safety State forbids cloud reboot power-on until someone physically walks up to inspect the print bed and tap Reset.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1066"></a>AVESH-PROJ-1066 — IoT Diesel Generator Fuel Level & Runtime Monitor

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Non-Contact Fuel Float/Ultrasonic, SCT-013 CT Clamp, DS18B20
- **Reference Page:** https://aveshtech.in/projects/iot-diesel-generator-fuel-level-runtime-monitor/ (DIY Kit ₹5,149 / Assembled ₹6,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi + DS3231 RTC Engine Runtime Logger | Logs exact generator ON/OFF timestamps & fuel delta | 1 |
| Stainless Diesel-Proof Level Float / Ultrasonic Top-Cap Probe | Non-spark safe diesel tank level tracking (Liters) | 1 |
| SCT-013-030 Non-Invasive 30A/100A AC Output Current Transformer | Detects true loaded runtime vs idle running cleanly | 1 |
| DS18B20 Coolant Temp + Battery Cranking Volt Monitor + OLED | Flags dead DG cranking battery before blackouts hit | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi + DS3231 RTC Engine Runtime Logger | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify CR2032 coin cell voltage (>= 2.9V) so time persists across power cuts. |
| Stainless Diesel-Proof Level Float / Ultrasonic Top-Cap Probe | Analog Voltage | `GPIO34 (ADC1_CH6)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| DS18B20 Coolant Temp + Battery Cranking Volt Monitor + OLED | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A snap-on split-core SCT-013 AC CT reads true alternator output current without disturbing heavy DG breaker busbars.
2. A resistive/sealed diesel-safe top-tank probe tracks fuel volume (`Liters`) averaged over slosh-damping windows.
3. Whenever output current jumps above zero, RTC timestamps Generator Start and monitors running kVA consumption per liter (`L/hr`).
4. If fuel volume drops >3 liters rapidly while alternator CT current reads 0A, firmware flags immediate Off-Shift Fuel Siphoning alerts.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1067"></a>AVESH-PROJ-1067 — Smart Factory Noise Pollution & Decibel Compliance Logger

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, INMP441 I2S Digital MEMS Microphone, MicroSD, RGB Stack Light
- **Reference Page:** https://aveshtech.in/projects/smart-factory-noise-pollution-decibel-logger/ (DIY Kit ₹4,249 / Assembled ₹5,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Controller w/ Hardware I2S DMA Audio Bus | Computes digital A-weighted RMS dB(A) cleanly | 1 |
| INMP441 Omnidirectional 24-Bit I2S Digital MEMS Microphone | Flat frequency accuracy replacing uncalibrated pots | 1 |
| MicroSD Compliance Card Logger + High-Visibility LED Stack Alert | Lights Ear-PPE Warning beacon >85 dB(A) shift | 1 |
| 0.96" OLED Real-Time dB Meter + 5V USB-C Industrial Supply | Shows Peak Max & 8hr Time-Weighted Average (TWA) | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| MicroSD Compliance Card Logger + High-Visibility LED Stack Ale | SPI (FAT32) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); SD_CS: GPIO5` | 3.3V / 5V + GND | Format microSD as FAT32 (<= 32GB) and close log file handles periodically to prevent corruption. |
| 0.96" OLED Real-Time dB Meter + 5V USB-C Industrial Supply | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. ESP32 hardware I2S DMA streams clean 24-bit digital audio samples at 44.1 kHz cleanly from the INMP441 MEMS silicon diaphragm.
2. Digital Biquad A-weighting filtering attenuates sub-bass rumble just like human hearing before calculating frame RMS power.
3. Mapped cleanly from digital Full-Scale (`dBFS`) using the INMP441 `-26 dBFS @ 94 dB SPL` datasheet spec into genuine `dB(A)` values.
4. Continuous sliding integration tracks Peak Max, `LAeq` 1-min average, and 8-hour TWA noise dose on OLED + MicroSD logs.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1068"></a>AVESH-PROJ-1068 — IoT RFID Asset & Tool Tracking System for Workshops

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Long-Range 13.56MHz/PN532 + RC522 Dual RFID, OLED, Check-In Log
- **Reference Page:** https://aveshtech.in/projects/iot-rfid-asset-tool-tracking-workshops/ (DIY Kit ₹4,899 / Assembled ₹5,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Asset Registry & Google Sheet Logger | Maps Employee Card <-> Borrowed Tool UID pair | 1 |
| PN532 High-Sensitivity NFC/RFID Reader + Dual RC522 Station | Reads rugged metal-mount tool tags smoothly | 1 |
| 10x Rugged Epoxy Keyfobs + 10x Anti-Metal Adhesive Asset Tags | Stick directly onto drills, calipers & multimeters | 20 |
| 0.96" OLED Check-Out Terminal + Status Buzzer + Wall Pod | Shows live Custody Holder & Overdue Reminders | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| PN532 High-Sensitivity NFC/RFID Reader + Dual RC522 Station | SPI (13.56 MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); SS/SDA: GPIO5` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| 0.96" OLED Check-Out Terminal + Status Buzzer + Wall Pod | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A PN532 / RC522 multi-protocol contactless desk pad reads both staff ID badges and specialized ferrite-backed anti-metal tool stickers cleanly.
2. Firmware implements a crisp 2-step state machine: Staff Tap (Authorizes Custody Window) -> Tool Tag Taps (Checks multiple tools out fast).
3. Returning any tool requires only a single quick tap on the desk pad—marking status `IN CRIB` automatically without typing.
4. Local OLED immediately echoes human-readable confirmations ("Fluke 17B+ -> Check-Out: Amit") with crisp success chimes.

> **Bench Tip:** Power the RC522 strictly at 3.3V and confirm solid header solder joints — intermittent SPI breadboard wires are the #1 cause of 0x00 / 0xFF version read failures.

---

## <a id="avesh-proj-1069"></a>AVESH-PROJ-1069 — Automated Dip Coating / Lab Process Stepper Controller

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, CNC Shield V3, A4988, NEMA 17, T8 Leadscrew Linear Rig
- **Reference Page:** https://aveshtech.in/projects/automated-dip-coating-lab-process-stepper/ (DIY Kit ₹6,849 / Assembled ₹7,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 + CNC Shield V3 + Silent A4988 Stepper Driver | Microstepped precision vertical Z-axis motion | 1 |
| NEMA 17 Stepper + T8 200mm Leadscrew + Smooth Linear Rod/Bearing | True vertical slide table—not bare loose parts | 1 |
| Top/Bottom Optical Limit End-Stops + Sample Slide Clip | Repeatable zero-home calibration across dips | 1 |
| 16x2 I2C LCD + Rotary Menu Knob + 12V 3A Bench PSU | Set mm/s speed, soak dwell seconds & cycles live | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Arduino Uno R3 + CNC Shield V3 + Silent A4988 Stepper Driver | STEP/DIR or 4-Phase | `D4, D5 (PWM)` | 5V–12V Motor Rail | Tune A4988/DRV8825 Vref current pot before powering coils; never hot-unplug stepper leads. |
| NEMA 17 Stepper + T8 200mm Leadscrew + Smooth Linear Rod/Beari | STEP/DIR or 4-Phase | `D6 (PWM), D7` | 5V–12V Motor Rail | Tune A4988/DRV8825 Vref current pot before powering coils; never hot-unplug stepper leads. |
| 16x2 I2C LCD + Rotary Menu Knob + 12V 3A Bench PSU | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 12V 3A PSU powers the NEMA 17 motor through an A4988 microstepping driver mounted neatly inside CNC Shield V3.
2. On startup, the vertical slide travels upward cleanly until hitting the upper optical home end-stop to establish zero position.
3. Researchers dial withdrawal velocity (`mm/min`), travel stroke (`mm`), soak hold time (`s`), and coat count (`1–50 dips`) via the rotary push encoder.
4. Accelerations ease smoothly (`AccelStepper` profile) when dipping and pulling substrates vertically out of chemical beakers to prevent surface ripples.

> **Bench Tip:** Set A4988/DRV8825 Vref current-limit potentiometer prior to full stepping and verify shaft freedom at low speed to prevent skipped microsteps or driver thermal shutdown.

---

## <a id="avesh-proj-1112"></a>AVESH-PROJ-1112 — Automated Waterproof DS18B20 Liquid Heater Temperature Controller

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, DS18B20 Probe, 16x2 LCD, Opto Relay, Keypad
- **Reference Page:** https://aveshtech.in/projects/automated-ds18b20-liquid-heater-thermostat/ (DIY Kit ₹4,049 / Assembled ₹4,948)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller | OneWire + hysteresis PID relay logic | 1 |
| Waterproof Stainless-Steel DS18B20 Thermal Probe (1m) | Digital ±0.5°C immersion probe (-55°C to 125°C) | 1 |
| 16x2 LCD Screen + 4 Tactile Setpoint Adjustment Keys | Live process vs target temperature UI | 1 |
| 1-Channel 10A 250V Opto-Isolated Heater Relay + Buzzer | Safe AC/DC immersion load switching | 1 |
| Soldered Veroboard Panel + Pull-Up Network + 5V Supply | Ready industrial bench prototype board | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Waterproof Stainless-Steel DS18B20 Thermal Probe (1m) | 1-Wire Digital | `D4` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| 16x2 LCD Screen + 4 Tactile Setpoint Adjustment Keys | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 1-Channel 10A 250V Opto-Isolated Heater Relay + Buzzer | 1-Ch Opto GPIO | `D5 (PWM)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. The submersible stainless DS18B20 probe streams calibrated 12-bit digital Celsius readings over OneWire protocol.
2. Four panel pushbuttons let operators dial target setpoints cleanly in 0.5°C or 1.0°C increments.
3. Firmware compares live temperature against setpoint minus a ±1.5°C deadband to stop relay chatter.
4. When liquid cools below threshold, the opto-isolated 10A relay latches the connected heater load ON.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1114"></a>AVESH-PROJ-1114 — Portable TFT Biometric & Sensor Waveform Data Logger Enclosure

- **Controller:** Arduino / ESP32 | **Difficulty:** Advanced | **Hardware Summary:** Controller, 2.4" SPI TFT, Optical Scanner/Sensor, Black Case
- **Reference Page:** https://aveshtech.in/projects/portable-tft-sensor-field-data-logger-box/ (DIY Kit ₹6,099 / Assembled ₹6,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Dual-Core MCU Board + microSD SPI Logging Slot | High-speed sample acquisition & CSV save | 1 |
| 2.4-Inch Color ILI9341 SPI TFT Screen | Live graphical waveform & status HUD | 1 |
| Top-Mounted Optical / Analog Diagnostic Sensor Stage | Modular external test input head | 1 |
| Laser-Cut Matte Black Acrylic Diagnostic Chassis | Panel-mounted screws & inspection window | 1 |
| 5V USB-C Power Distribution PCB + Tactile Menu Keys | Clean internal harnessing & switch bus | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino / ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Dual-Core MCU Board + microSD SPI Logging Slot | SPI (FAT32) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); SD_CS: GPIO5` | 3.3V / 5V + GND | Format microSD as FAT32 (<= 32GB) and close log file handles periodically to prevent corruption. |
| 2.4-Inch Color ILI9341 SPI TFT Screen | SPI Display + Touch | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); TFT_CS: GPIO15` | 3.3V / 5V + GND | Use short (<10 cm) SPI leads to avoid screen flicker above 20 MHz clock. |
| Laser-Cut Matte Black Acrylic Diagnostic Chassis | Digital GPIO | `GPIO25` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 5V USB-C Power Distribution PCB + Tactile Menu Keys | Digital Pull-Up | `GPIO26` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A top-mounted optical/sensor transducer feeds live UART or analog signal streams into the enclosed acquisition board.
2. The controller filters readings through a rolling buffer and plots real-time graphical waveforms on the color TFT.
3. Onboard inspection status badges highlight signal quality, frame match rate, or out-of-range fault warnings.
4. Accepted diagnostic events write CSV rows with uptime timestamps to an internal SPI microSD card.

> **Bench Tip:** Shield optical sensors from direct overhead flicker/sunlight and capture fresh white/black or ambient baseline thresholds inside the final demonstration room.

---

## <a id="avesh-proj-1116"></a>AVESH-PROJ-1116 — Automated TCS3200 RGB Color Sensor Ball & Object Sorting Machine

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, TCS3200 RGB Sensor, 2x MG90S Servo, Chute
- **Reference Page:** https://aveshtech.in/projects/automated-tcs3200-color-object-sorting-machine/ (DIY Kit ₹5,999 / Assembled ₹6,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller | Frequency-counting RGB classifier MCU | 1 |
| TCS3200 RGB Color Sensor Module (4-LED Hooded Lens) | Photodiode frequency matrix for R/G/B | 1 |
| Dual Servo Feeder Wheel + Diverter Ramp (MG90S/SG90) | Feed indexing & 4-bin chute aiming | 2 |
| Rigid Foamboard Gravity Chute + Pipe Hopper + 4 Collection Cups | Pre-fabricated multi-tier sorter structure | 1 |
| Calibrated Coloured Test Spheres + 5V 2A DC Adapter + Wiring | Red, blue, green & yellow test spheres included | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| TCS3200 RGB Color Sensor Module (4-LED Hooded Lens) | Freq-Out Digital | `D4, D5 (PWM), D6 (PWM)` | 3.3V / 5V + GND | Shield white LED ring from ambient glare and store RGB white/black reference counts. |
| Dual Servo Feeder Wheel + Diverter Ramp (MG90S/SG90) | 50 Hz PWM Signal | `D7` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Calibrated Coloured Test Spheres + 5V 2A DC Adapter + Wiring | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Mixed colored balls drop one at a time down the vertical hopper tube onto the upper indexing wheel.
2. Servo #1 indexes 90° to park the captured ball directly under the shrouded white-LED TCS3200 optical aperture.
3. Arduino toggles S2/S3 color filter pins sequentially to sample red, green, and blue pulse frequencies via pulseIn().
4. A calibrated lookup matrix maps RGB ratios to bin angles while rejecting stray ambient room glare.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1122"></a>AVESH-PROJ-1122 — Pocket Handheld Ultrasonic Digital Distance Meter & Surface Tape

- **Controller:** Arduino Pro Mini | **Difficulty:** Beginner | **Hardware Summary:** Arduino Pro Mini, HC-SR04, 16x2 LCD, 9V Perfboard Tool
- **Reference Page:** https://aveshtech.in/projects/handheld-ultrasonic-digital-rangefinder-meter/ (DIY Kit ₹3,749 / Assembled ₹4,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Pro Mini 5V + FTDI Programming Cable | Ultra-compact handheld distance MCU | 1 |
| HC-SR04 Acoustic Ultrasonic Sensor (Top-Mounted) | 2cm–400cm precision non-contact ranging | 1 |
| 16x2 Alphanumeric LCD + Contrast Trimmer Pot | Dual-unit cm / inch / feet display | 1 |
| Compact Clad Veroboard + 9V Battery Clip + 9V Cell | All-in-one cable-free pocket form factor | 1 |
| Hold/Unit Mode Tactile Switch + 7805 5V Regulator | Clean portable 9V-to-5V power bus | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Pro Mini | Host MCU / SoC | `Core (5V / 3.3V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| HC-SR04 Acoustic Ultrasonic Sensor (Top-Mounted) | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| 16x2 Alphanumeric LCD + Contrast Trimmer Pot | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Compact Clad Veroboard + 9V Battery Clip + 9V Cell | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Hold/Unit Mode Tactile Switch + 7805 5V Regulator | Digital Pull-Up | `D6 (PWM)` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |

### Architecture & Signal Flow

1. A 9V snap battery feeds a 7805 linear regulator to keep ultrasonic timing reference voltage steady.
2. Aiming the top HC-SR04 sensor at any wall triggers a clean 10-microsecond pulse burst.
3. Echo duration converts mathematically using 343 m/s speed of sound across 5 averaged samples.
4. The 16x2 LCD refreshes both metric centimeters and imperial inches on separate clean rows.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1125"></a>AVESH-PROJ-1125 — Microcontroller Automated 74xx/40xx Digital IC Logic Tester (ZIF)

- **Controller:** Arduino Nano | **Difficulty:** Advanced | **Hardware Summary:** Arduino Nano, 16-Pin ZIF Socket, 24C256 EEPROM, 16x2 LCD
- **Reference Page:** https://aveshtech.in/projects/automated-zif-socket-digital-ic-tester/ (DIY Kit ₹4,799 / Assembled ₹5,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P MCU Controller | Truth-table dynamic pin driver engine | 1 |
| 16-Pin Zero Insertion Force (ZIF) Test Socket | Zero-bend gold-plated universal DIP slot | 1 |
| AT24C256 External I2C EEPROM IC Database Chip | Stores 100+ 74xx & 40xx gate signatures | 1 |
| 16x2 Alphanumeric LCD + Mode Pushbuttons | Displays auto-detected part number & pass/fail | 1 |
| Bench-Soldered Perfboard + Sample Good/Bad 74xx ICs | Includes 7400/7404/7408/7432 test chips | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P MCU Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 16x2 Alphanumeric LCD + Mode Pushbuttons | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Dynamic I/O routines probe VCC/GND orientations from the external I2C EEPROM IC-database table safely.
2. Firmware steps through exhaustive binary input permutations on every internal logic gate simultaneously.
3. Actual IC pin outputs compare bitwise against stored truth tables loaded from EEPROM ("Database V0004").
4. Matching chips display their exact identified part code ("IC 7400 OK") across the 16x2 LCD.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1132"></a>AVESH-PROJ-1132 — Arduino Mega 2560 High-Speed SPI TFT Vector HUD Instrumentation Kit

- **Controller:** Arduino Mega 2560 | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Mega 2560 R3, 2.4"/2.8" SPI Color TFT, Breadboard Bus
- **Reference Page:** https://aveshtech.in/projects/arduino-mega-vector-hud-instrumentation-kit/ (DIY Kit ₹5,549 / Assembled ₹6,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Mega 2560 R3 ATmega2560 Controller + USB | 54 I/O pins + 256KB vector font flash | 1 |
| High-Contrast SPI Color TFT LCD Panel (320x240) | Anti-aliased telemetry dial & HUD canvas | 1 |
| Logic Level Shifter + Potentiometer Analog Test Input | Clean 3.3V SPI protection + demo dial | 1 |
| 400-Point Breadboard + Precision Jumper Harness | Flicker-free SPI bus wiring | 1 |
| Telemetry UI Graphics Library & Annotated Gauge Source | Pre-configured TFT_eSPI / Adafruit GFX kit | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Mega 2560 R3 ATmega2560 Controller + USB | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| High-Contrast SPI Color TFT LCD Panel (320x240) | SPI Display + Touch | `D52 (SCK), D50 (MISO), D51 (MOSI); TFT_CS: D53` | 3.3V / 5V + GND | Use short (<10 cm) SPI leads to avoid screen flicker above 20 MHz clock. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A bidirectional level-shifter bridge converts Mega 5V SPI logic lines cleanly down to 3.3V TFT levels.
2. Boot routines draw stationary dial rings, tick marks, and scale labels once into GRAM frame memory.
3. Live analog potentiometer or sensor inputs calculate sine/cosine pointer coordinates continuously.
4. Smart erase-previous-line logic updates only the moving needle pixels for smooth tear-free 30fps motion.

> **Bench Tip:** Before final enclosure closure on Arduino Mega 2560 High-Speed SPI TFT Vector HUD Instrumentation Kit, verify common GND continuity across every power rail and log 5 minutes of serial telemetry to catch loose jumper contacts early.

---

## <a id="avesh-proj-1141"></a>AVESH-PROJ-1141 — All-Terrain Metal Tracked Tank Robot with Wi-Fi Telemetry Control

- **Controller:** ESP8266 / Arduino | **Difficulty:** Advanced | **Hardware Summary:** Metal Tank Chassis, Dual High-Torque DC Motors, NodeMCU Shield
- **Reference Page:** https://aveshtech.in/projects/metal-tracked-tank-robot-wifi-telemetry/ (DIY Kit ₹11,399 / Assembled ₹12,298)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| CNC Aluminum All-Terrain Tracked Tank Chassis + Bearings | Industrial dual-tread caterpillar crawler | 1 |
| Twin 12V High-Torque 37mm Metal-Gear DC Motors + Couplers | Heavy payload climbing drivetrain | 2 |
| NodeMCU ESP8266 + High-Current Motor Driver Shield | Browser Wi-Fi dashboard crawler host | 1 |
| Dual-Rail 11.1V 3S Li-Ion / BMS Battery Holder + XT60 | High-drain power rail + safety switch | 1 |
| Hardware Mounting Rail, Fasteners & Step-Down Buck PSU | Ready top-deck industrial payload plate | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP8266 / Arduino | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| NodeMCU ESP8266 + High-Current Motor Driver Shield | PWM + Direction | `D0 (GPIO16), D3 (GPIO0), D4 (GPIO2), D5 (GPIO14)` | 7.4V–12V Drive Rail | Remove L298N 5V jumper if powering MCU independently above 12V; use star-ground wiring. |
| Dual-Rail 11.1V 3S Li-Ion / BMS Battery Holder + XT60 | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Hardware Mounting Rail, Fasteners & Step-Down Buck PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 3S regulated high-current power bus supplies twin 37mm metal-gear drive motors without starving the Wi-Fi MCU.
2. The NodeMCU carrier boots its onboard soft-AP / LAN WebSocket server with tactile mobile D-pad sliders.
3. Forward, reverse, and zero-radius tank pivot commands translate into smooth dual-channel PWM drive speed.
4. Dual steel-linked tank treads distribute traction across cables, stair risers, and uneven rubble strips.

> **Bench Tip:** Inspect lithium cell polarity twice before inserting into holders; never draw >1C sustained current through unprotected cells or charge below 0°C.

---

## <a id="avesh-proj-1147"></a>AVESH-PROJ-1147 — Vertical PID Closed-Loop Ultrasonic Ball Control & Observer Rig

- **Controller:** Arduino Uno | **Difficulty:** Advanced | **Hardware Summary:** Arduino Uno, HC-SR04, High-Static PWM Fan/Driver, 16x2 LCD Tower
- **Reference Page:** https://aveshtech.in/projects/vertical-pid-ultrasonic-ball-control-rig/ (DIY Kit ₹7,699 / Assembled ₹8,598)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Acrylic Vertical Observer Column + Base Frame Assembly | Clear vertical chamber + ball stop grille | 1 |
| Arduino Uno R3 + MOSFET High-Frequency PWM Fan Driver | Real-time PID Kp/Ki/Kd solver MCU | 1 |
| High-Static Pressure PWM Blower Fan + Flow Straightener | Smooth laminar airflow suspension column | 1 |
| HC-SR04 Ultrasonic Ping-Pong Height Sensor + 16x2 LCD | Reads live ball height ("Observer at 26") | 1 |
| 12V 2A Power Supply + Serial Plotter Live PID Tuner Sketch | Visual live error-curve step response demo | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 + MOSFET High-Frequency PWM Fan Driver | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| High-Static Pressure PWM Blower Fan + Flow Straightener | Pulse Interrupt | `D4` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| HC-SR04 Ultrasonic Ping-Pong Height Sensor + 16x2 LCD | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 12V 2A Power Supply + Serial Plotter Live PID Tuner Sketch | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-static blower pushes laminar airflow through a straightening grid into the clear vertical acrylic column.
2. The bottom HC-SR04 sensor tracks instantaneous height of the green ping-pong sphere at 50 Hz.
3. Firmware computes Setpoint Error, Integral drift sum, and Derivative velocity damping on every tick.
4. A logic-level N-channel MOSFET modulates 12V blower RPM rapidly to hold steady hovering height.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1151"></a>AVESH-PROJ-1151 — Autonomous 4WD Mobile Platform with 4-DOF Gripper Robotic Arm

- **Controller:** Arduino Uno | **Difficulty:** Advanced | **Hardware Summary:** 4WD Mobile Base, 4-DOF Servo Gripper Arm, Arduino Uno, Motor Shield
- **Reference Page:** https://aveshtech.in/projects/autonomous-4wd-mobile-4dof-gripper-arm/ (DIY Kit ₹11,449 / Assembled ₹12,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Rigid White 4WD Wheeled Mobile Manipulator Platform | Stable low-center-of-gravity arm rover | 1 |
| 3D-Printed 4-DOF Articulated Blue/White Robotic Arm | Base yaw, shoulder, elbow & claw gripper | 1 |
| 4x MG90S Metal-Gear Arm Servos + 4x Rover BO Gear Motors | Full synchronized base + pick-and-place | 1 |
| Arduino Uno + Multi-Servo Motor Drive Carrier + UBEC | High-current independent arm servo bus | 1 |
| Ultrasonic Object Aligner + Dual 18650 High-Drain Bay | Automated target locate, grab & carry | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno + Multi-Servo Motor Drive Carrier + UBEC | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Ultrasonic Object Aligner + Dual 18650 High-Drain Bay | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-capacity 2S/3S battery splits clean motor H-bridge power away from a dedicated 5V UBEC feeding all 4 arm servos.
2. Ultrasonic ranging halts the 4WD base squarely at optimal gripper reach right in front of a tabletop cube.
3. Arduino steps inverse-keyframe trajectories smoothly through Shoulder, Elbow, and Waist joints without jerk.
4. Claw tips close gently around the object before elevating payload safely clear of the front tires.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
