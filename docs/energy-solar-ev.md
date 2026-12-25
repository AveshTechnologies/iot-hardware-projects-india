# Smart Energy, Solar & EV Tech — Hardware Architecture & Pinout Index (16 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/smart-energy-solar-ev/](https://aveshtech.in/projects/category/smart-energy-solar-ev/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1070` | [IoT Dual-Axis Solar Tracker with Power Generation Dashboard](#avesh-proj-1070) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-dual-axis-solar-tracker-power-dashboard/) |
| `AVESH-PROJ-1071` | [Smart EV Battery Management & Cell Monitoring (BMS) Node](#avesh-proj-1071) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/smart-ev-battery-management-bms-node/) |
| `AVESH-PROJ-1072` | [IoT Smart EV Charging Station with RFID Billing](#avesh-proj-1072) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-ev-charging-station-rfid-billing/) |
| `AVESH-PROJ-1073` | [Smart Solar Panel Dust Detection & Auto Cleaning Wiper](#avesh-proj-1073) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-solar-panel-dust-detection-auto-cleaning-wiper/) |
| `AVESH-PROJ-1074` | [IoT Prepaid Electricity Meter with GSM Recharge](#avesh-proj-1074) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-prepaid-electricity-meter-gsm-recharge/) |
| `AVESH-PROJ-1075` | [Smart Street Light Controller with Auto Dimming & Fault Alert](#avesh-proj-1075) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/smart-street-light-auto-dimming-fault-alert/) |
| `AVESH-PROJ-1076` | [IoT Inverter & UPS Battery Health & Backup Time Estimator](#avesh-proj-1076) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-inverter-ups-battery-health-backup-estimator/) |
| `AVESH-PROJ-1077` | [Smart Wind Turbine RPM & Output Power Logger](#avesh-proj-1077) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-wind-turbine-rpm-output-power-logger/) |
| `AVESH-PROJ-1078` | [IoT Power Factor Measurement & Auto Capacitor Bank Corrector](#avesh-proj-1078) | Arduino | Advanced | [Specs & Kit](https://aveshtech.in/projects/iot-power-factor-auto-capacitor-bank-corrector/) |
| `AVESH-PROJ-1079` | [Smart Peak-Load Shedding Controller for Homes & Shops](#avesh-proj-1079) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-peak-load-shedding-controller-homes-shops/) |
| `AVESH-PROJ-1111` | [Arduino Smart 12V Lead-Acid / Li-Ion Battery Voltage & Load Analyzer](#avesh-proj-1111) | Arduino Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/arduino-smart-battery-voltage-capacity-tester/) |
| `AVESH-PROJ-1129` | [Live AC Load Wattage, Current & Electricity Bill Tariff Calculator](#avesh-proj-1129) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/live-ac-wattage-current-tariff-calculator/) |
| `AVESH-PROJ-1133` | [LDR-Guided Auto-Orienting Solar Panel Tracking & Voltage Rig](#avesh-proj-1133) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/ldr-guided-solar-panel-servo-tracker/) |
| `AVESH-PROJ-1156` | [IoT Micro Wind Turbine RPM, Voltage & Power Harvesting Trainer](#avesh-proj-1156) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-micro-wind-turbine-power-trainer/) |
| `AVESH-PROJ-1163` | [Blynk IoT Live AC Voltage, Current, Power & kWh Meter (PZEM-004T)](#avesh-proj-1163) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/blynk-iot-live-ac-pzem-energy-meter/) |
| `AVESH-PROJ-1170` | [Dual-Tile 12-Disc Piezoelectric Footstep Power Harvester & Counter](#avesh-proj-1170) | Arduino Uno / Nano | Intermediate | [Specs & Kit](https://aveshtech.in/projects/dual-tile-piezoelectric-footstep-harvester/) |

---

## <a id="avesh-proj-1070"></a>AVESH-PROJ-1070 — IoT Dual-Axis Solar Tracker with Power Generation Dashboard

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, 4x LDR Quadrant Array, 2x MG90S Pan-Tilt, Solar Panel, INA219
- **Reference Page:** https://aveshtech.in/projects/iot-dual-axis-solar-tracker-power-dashboard/ (DIY Kit ₹5,199 / Assembled ₹6,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Power Telemetry Web Server | Logs live Voltage, Amps, Watts & Sun Angle | 1 |
| 6V 3W Solar Panel + INA219 High-Side I2C Wattmeter Sensor | Measures real power boost vs fixed tilt angle | 1 |
| 2x MG90S Metal-Gear Pan-Tilt Gimbal Servos + 3D Sun Cross-Baffle | Azimuth + Elevation sun tracking without jitter | 2 |
| 4x LDR Sensors + Matched Pull-Down Resistors + Li-Ion Charge Path | Quadrant shadow differential sun tracking | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 6V 3W Solar Panel + INA219 High-Side I2C Wattmeter Sensor | PV Charging Input | `Vin → Charge Reg / Panel` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 2x MG90S Metal-Gear Pan-Tilt Gimbal Servos + 3D Sun Cross-Baff | 50 Hz PWM Signal | `GPIO25` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| 4x LDR Sensors + Matched Pull-Down Resistors + Li-Ion Charge P | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Four matched LDR dividers sit separated by opaque 3D quadrant cross-fins casting clean directional shadows whenever sun incidence tilts.
2. ESP32 compares Top vs Bottom and Left vs Right irradiance differentials with an anti-hunting deadband tolerance.
3. Smooth PWM angle sweeps adjust dual MG90S metal-gear pan and tilt servos steadily toward optimal perpendicular alignment.
4. INA219 continuously monitors real panel load voltage (`V`), harvest current (`mA`), and instantaneous power (`mW`) over I2C.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1071"></a>AVESH-PROJ-1071 — Smart EV Battery Management & Cell Monitoring (BMS) Node

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, Precision Cell Voltage Dividers, INA219/ACS712, NTC Temp, OLED
- **Reference Page:** https://aveshtech.in/projects/smart-ev-battery-management-bms-node/ (DIY Kit ₹5,649 / Assembled ₹6,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi + BLE EV Telemetry Controller | Computes SoC%, SoH Balance & Thermal Cutoff | 1 |
| 3S 18650 Battery Pack Test Bank + Protected BMS Holder + Cells Opt | Real multi-cell unbalanced test load + MOSFET trip | 1 |
| INA219 Current/Voltage Sensor + Precision 0.1% Tap Res Matrix | Reads individual Cell 1, Cell 2, Cell 3 voltages cleanly | 1 |
| 2x NTC Cell Thermistors + High-Side Protection Relay + OLED | Thermal runaway & cell-imbalance cutoff demo | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 3S 18650 Battery Pack Test Bank + Protected BMS Holder + Cells | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| INA219 Current/Voltage Sensor + Precision 0.1% Tap Res Matrix | I2C (0x40) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V / 3.3V + GND | Connect shunt IN+/IN- in series on high-side load rail. |
| 2x NTC Cell Thermistors + High-Side Protection Relay + OLED | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |

### Architecture & Signal Flow

1. A differential precision voltage-tap ladder safely scales 3S pack nodes (`4.2V`, `8.4V`, `12.6V`) into calibrated per-cell readings (`V1`, `V2`, `V3`).
2. INA219 bidirectional I2C shunt sensing captures real charge vs load discharge amps for active Coulomb-Counting SoC% integration.
3. Dual glass-bead NTC thermistors monitor core vs ambient cell temperatures continuously against thermal runaway onset.
4. Software computes max-minus-min cell delta (`ΔV mV`); imbalance >120mV triggers Pack Health Warning automatically.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1072"></a>AVESH-PROJ-1072 — IoT Smart EV Charging Station with RFID Billing

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, RC522 RFID, PZEM-004T AC Meter, 30A Contactor Relay, OLED
- **Reference Page:** https://aveshtech.in/projects/iot-smart-ev-charging-station-rfid-billing/ (DIY Kit ₹5,499 / Assembled ₹6,398)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Charging Session Billing Backend | Maintains driver wallet INR balance + kWh receipts | 1 |
| MFRC522 RFID Card Scanner + 3x EV Driver Balance Cards | Tap-to-Start / Tap-to-Stop EV charging session | 1 |
| PZEM-004T v3.0 AC Metering Module w/ 100A CT Clamp | Measures true kWh dispensed + live charger watts | 1 |
| 30A Opto-Isolated Charger Socket Relay + 16x2 I2C LCD + PSU | Handles 15A/16A Indian scooter/EV portable chargers | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| MFRC522 RFID Card Scanner + 3x EV Driver Balance Cards | SPI (13.56 MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); SS/SDA: GPIO5` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| PZEM-004T v3.0 AC Metering Module w/ 100A CT Clamp | UART Opto-Isolated | `GPIO16 (RX2), GPIO17 (TX2)` | 5V Logic / 230V AC Load | Clamp CT coil around Live (L) conductor only — never both Live and Neutral together. |
| 30A Opto-Isolated Charger Socket Relay + 16x2 I2C LCD + PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A sleek wall-kiosk LCD invites drivers ("Tap RFID EV Card • Bal: ₹420") before holding AC outlet completely dead for anti-theft security.
2. Valid RFID tap validates prepaid account balance, latches the 30A high-inrush charging relay, and zeroes session kWh deltas.
3. PZEM-004T v3.0 samples RMS AC Volts, Charger Current (Amps), Watts, and true cumulative kWh every second over UART.
4. Smart trickle-current cutoff detects when scooter chargers finish topping up (`Watts < 15W` for 3 mins) and turns power off safely.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1073"></a>AVESH-PROJ-1073 — Smart Solar Panel Dust Detection & Auto Cleaning Wiper

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Dual Reference vs Panel LDR/INA219, Stepper/Gear Wiper, Spray Pump
- **Reference Page:** https://aveshtech.in/projects/smart-solar-panel-dust-detection-auto-cleaning-wiper/ (DIY Kit ₹5,749 / Assembled ₹6,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Solar Efficiency Monitor | Compares expected clear-sky power vs actual watts | 1 |
| 6V 3W Demo Solar Panel + Clean Reference Lux Cell + INA219 | Separates overcast clouds from genuine dust grime! | 1 |
| Motorized Wiper Arm Mechanism + L298N Gear Motor + Limit Stops | Working sliding microfiber wiper across panel face | 1 |
| 5V Rinse Spray Nozzle Pump + Relay + Tubing + OLED | Mists water gently before mechanical dry wiping | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 6V 3W Demo Solar Panel + Clean Reference Lux Cell + INA219 | PV Charging Input | `Vin → Charge Reg / Panel` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Motorized Wiper Arm Mechanism + L298N Gear Motor + Limit Stops | PWM + Direction | `GPIO25, GPIO26, GPIO27, GPIO14` | 7.4V–12V Drive Rail | Remove L298N 5V jumper if powering MCU independently above 12V; use star-ground wiring. |
| 5V Rinse Spray Nozzle Pump + Relay + Tubing + OLED | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |

### Architecture & Signal Flow

1. A clean tiny reference photocell measures ambient sun brightness independently of main PV glass dust buildup.
2. ESP32 compares main PV generated power (`mW` via INA219) against clean reference sun ratio (`Soiling Index %`).
3. Overcast monsoon clouds reduce both sensors equally, avoiding pointless water cleaning when skies simply turn cloudy.
4. When daytime dust loss exceeds 18%, firmware schedules cleaning cleanly at cool 6:30 AM dawn to protect hot glass from thermal cracking.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1074"></a>AVESH-PROJ-1074 — IoT Prepaid Electricity Meter with GSM Recharge

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, Calibrated AC Pulse Meter, SIM800L GSM, 30A Relay, LCD
- **Reference Page:** https://aveshtech.in/projects/iot-prepaid-electricity-meter-gsm-recharge/ (DIY Kit ₹5,899 / Assembled ₹6,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 + Non-Volatile EEPROM Balance Storage | Tracks live INR credit across utility outages | 1 |
| Opto-Isolated AC Energy Meter Pulse Module / PZEM Sensor | Real kWh load metering with 1600/3200 imp/kWh pulse | 1 |
| SIM800L GSM Cellular Modem + 16x2 I2C LCD Credit Screen | Processes encrypted SMS recharge top-up coupons | 1 |
| 30A Mains Disconnection Relay + Load Holder + Buzzer Alert | Cuts power cleanly when balance hits ₹0 + Emergency Loan | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 + Non-Volatile EEPROM Balance Storage | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Opto-Isolated AC Energy Meter Pulse Module / PZEM Sensor | UART Opto-Isolated | `D2 (SoftRX), D3 (SoftTX)` | 5V Logic / 230V AC Load | Clamp CT coil around Live (L) conductor only — never both Live and Neutral together. |
| SIM800L GSM Cellular Modem + 16x2 I2C LCD Credit Screen | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 30A Mains Disconnection Relay + Load Holder + Buzzer Alert | 1-Ch Opto GPIO | `D4` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. True AC load measurement ticks calibrated kWh energy increments onto Arduino EEPROM cleanly with zero pulse loss on outages.
2. Live Rupee deduction continuously subtracts unit energy charges and updates Remaining Balance + Load Watts on the 16x2 LCD.
3. Crossing Low-Credit (₹25) chirps the panel buzzer and texts automated low-balance warnings over SIM800L GSM.
4. Reaching ₹0 opens the 30A supply contactor relay safely (supporting an optional one-time "Friendly ₹20 Emergency Night Loan" button!).

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1075"></a>AVESH-PROJ-1075 — Smart Street Light Controller with Auto Dimming & Fault Alert

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, LDR Dusk Switch, 3x IR/PIR Traffic Sensors, PWM LEDs, ACS712 Fault
- **Reference Page:** https://aveshtech.in/projects/smart-street-light-auto-dimming-fault-alert/ (DIY Kit ₹4,099 / Assembled ₹4,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Street Node Controller | PWM dimming scheduler + instant lamp fault alert | 1 |
| 3x High-Bright LED Streetlamp Poles + MOSFET PWM Drivers | Demonstrates 3 sequential intelligent street poles | 3 |
| 3x IR / Ultrasonic Vehicle Sensors + Ambient Daylight LDR | Boosts pole brightness from 25% dim -> 100% ahead of cars | 1 |
| ACS712 / Shunt Current Sense + Broken-Lamp Alert Telemetry | Flags fused dead LEDs immediately to city portal | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Street Node Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 3x High-Bright LED Streetlamp Poles + MOSFET PWM Drivers | PWM + Direction | `D0 (GPIO16), D3 (GPIO0), D4 (GPIO2), D5 (GPIO14)` | 7.4V–12V Drive Rail | Remove L298N 5V jumper if powering MCU independently above 12V; use star-ground wiring. |
| 3x IR / Ultrasonic Vehicle Sensors + Ambient Daylight LDR | TRIG / ECHO Pulse | `D6 (GPIO12), D7 (GPIO13)` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| ACS712 / Shunt Current Sense + Broken-Lamp Alert Telemetry | Analog Output | `A0 (10-bit 0–3.3V divider)` | 5V / 3.3V + GND | Zero-offset calibrate at 0A load (2.5V mid-rail on ACS712 5V) using >= 64 samples. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A filtered ambient LDR confirms sunset dusk levels smoothly without reacting to brief passing car headlights.
2. Once evening begins, all three street poles enter energy-saving 25% PWM glow—cutting empty-road power draw dramatically.
3. IR/motion vehicle detectors wake approaching poles sequentially into crisp 100% illumination ahead of moving cars, holding 6 seconds smoothly.
4. During active lamp cycles, inline current sensing verifies whether real amps flow through each pole LED array.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1076"></a>AVESH-PROJ-1076 — IoT Inverter & UPS Battery Health & Backup Time Estimator

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, High-Current 100A/30A Hall Shunt, 0-25V Voltage Divider, OLED
- **Reference Page:** https://aveshtech.in/projects/iot-inverter-ups-battery-health-backup-estimator/ (DIY Kit ₹4,199 / Assembled ₹5,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Peukert Remaining-Runtime Math | Calculates exact minutes remaining under live load | 1 |
| Bidirectional 30A Hall Current Sensor (DC Side Charge/Drain) | Tracks 12V tubular battery charge vs discharge amps | 1 |
| 0–30V Precision Resistor Sense + DS18B20 Distilled Water / Temp | Tracks lead-acid heat stress + 12V/24V float health | 1 |
| 0.96" OLED Live Backup Screen + Power-Cut Push Notifier | Alerts "Power Out • AC Load 180W • 3h 40m Left" | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Bidirectional 30A Hall Current Sensor (DC Side Charge/Drain) | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 0–30V Precision Resistor Sense + DS18B20 Distilled Water / Tem | 1-Wire Digital | `GPIO25` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| 0.96" OLED Live Backup Screen + Power-Cut Push Notifier | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |

### Architecture & Signal Flow

1. Connected directly across the 12V (or 24V dual) tubular battery terminal via protected fuse leads with precision DC Hall current clamp.
2. ESP32 distinguishes Mains Charging Float (`+Amps`) from Inverter Backup Mode (`-Amps`) cleanly.
3. Instantaneous load (`Volts × Drain Amps`) feeds non-linear **Peukert’s Law** (`C / I^1.2`) to predict honest remaining backup minutes accurately.
4. Grid outage events immediately trigger Telegram/Wi-Fi mobile alerts showing live watt draw (so users know if shutting off a cooler adds 2 hours!).

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1077"></a>AVESH-PROJ-1077 — Smart Wind Turbine RPM & Output Power Logger

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, 3D Savonius/HAWT Rotor Generator, Hall Tachometer, INA219, Load
- **Reference Page:** https://aveshtech.in/projects/smart-wind-turbine-rpm-output-power-logger/ (DIY Kit ₹5,349 / Assembled ₹6,248)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Hardware Interrupt Tachometer | Logs live Rotor RPM, Power (mW) & Cut-Out Brake | 1 |
| Mini DC Permanent-Magnet Wind Generator + 3D Printed Rotor Blades | Real spinning wind turbine model generating voltage | 1 |
| A3144 Hall Effect Magnetic Sensor + Neodymium Hub Magnet | Zero-friction optical/magnetic RPM tachometer | 1 |
| INA219 Output Power Monitor + Variable Load Bank + Overspeed Brake | Graphs Power vs RPM curves + dumps high wind safely | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| A3144 Hall Effect Magnetic Sensor + Neodymium Hub Magnet | Digital GPIO | `GPIO25` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| INA219 Output Power Monitor + Variable Load Bank + Overspeed B | I2C (0x40) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V / 3.3V + GND | Connect shunt IN+/IN- in series on high-side load rail. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A balanced 3D-printed aerodynamic rotor hub drives a miniature permanent-magnet DC generator cleanly under table fan or natural breeze.
2. An A3144 Hall-effect switch counts magnet passes cleanly via falling-edge interrupts to calculate exact instantaneous RPM.
3. Generator output passes through Schottky low-drop diodes into the INA219 sensor measuring live rectified Voltage, Amps, and Milliwatts.
4. Browser WebSockets trace classic wind turbine bell-curve Power vs RPM analytics in real time as wind speeds vary.

> **Bench Tip:** For Smart Wind Turbine RPM & Output Power Logger, assign all analog readings strictly to ESP32 ADC1 pins (GPIO32–39) because ADC2 channels conflict internally whenever 2.4 GHz Wi-Fi is active.

---

## <a id="avesh-proj-1078"></a>AVESH-PROJ-1078 — IoT Power Factor Measurement & Auto Capacitor Bank Corrector

- **Controller:** Arduino | **Difficulty:** Advanced | **Hardware Summary:** Arduino Uno/ESP32, Dual Zero-Crossing Detectors, Shunt, Relay Cap Bank
- **Reference Page:** https://aveshtech.in/projects/iot-power-factor-auto-capacitor-bank-corrector/ (DIY Kit ₹6,099 / Assembled ₹6,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno / ESP32 High-Speed Phase Capture MCU | Measures µs phase lag Δt between V and I waves | 1 |
| Isolated Voltage + Current Zero-Crossing XOR Phase Detector | Microsecond hardware edge capture (cos φ math) | 1 |
| Stepped AC Motor-Run Capacitor Bank (2.5uF + 4uF + 10uF) + 4-Ch Relay | Switches exact binary kVAR steps cleanly | 1 |
| 20x4 I2C LCD Panel + Inductive Choke Test Load + Mains Cord | Proves PF boost live from 0.65 lag -> 0.98 unity! | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno / ESP32 High-Speed Phase Capture MCU | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Stepped AC Motor-Run Capacitor Bank (2.5uF + 4uF + 10uF) + 4-C | 4-Ch Opto GPIO | `D4, D5 (PWM), D6 (PWM), D7` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 20x4 I2C LCD Panel + Inductive Choke Test Load + Mains Cord | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A transformer-isolated voltage wave and CT-coupled current wave pass through precision optocoupler/op-amp zero-crossing pulse shapers.
2. Hardware timers capture exact phase delay `Δt` in microseconds (`θ = Δt × 360° / 20ms`) and evaluate `Power Factor = cos(θ)`.
3. Connected pure inductive loads (ballast choke/motor fan) clearly drop displayed PF down into the ~0.65–0.75 penalty zone.
4. APFC closed-loop logic calculates required compensating leading VAR and steps binary relays (`2.5uF`, `4uF`, `10uF` AC capacitors) smoothly.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1079"></a>AVESH-PROJ-1079 — Smart Peak-Load Shedding Controller for Homes & Shops

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, SCT-013 Main CT Clamp, 4-Ch Priority Shedding Relay, OLED
- **Reference Page:** https://aveshtech.in/projects/smart-peak-load-shedding-controller-homes-shops/ (DIY Kit ₹4,549 / Assembled ₹5,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Load Controller | Monitors sanctioned kW ceiling & sheds loads gracefully | 1 |
| SCT-013-030 / 100A Split-Core AC Main Line CT Sensor | Non-invasive total building current monitor | 1 |
| 4-Channel 10A Priority Relay Output Module + Status LEDs | Priority levels: P1 Critical / P2 / P3 / P4 Geyser/EV | 1 |
| 0.96" OLED Live kW Meter + Override Button + 5V 2A Supply | Prevents 1kW/3kW sanction meter MCB tripping | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 4-Channel 10A Priority Relay Output Module + Status LEDs | 4-Ch Opto GPIO | `GPIO25, GPIO26, GPIO27, GPIO14` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 0.96" OLED Live kW Meter + Override Button + 5V 2A Supply | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A non-invasive split-core SCT-013 CT sensor clamps around the incoming utility main phase conductor inside the MCB box.
2. ESP32 samples total RMS current continuously to track live whole-home kW against the homeowner’s configured Sanctioned Ceiling.
3. Loads wire into 4 ranked Priority Tiers (`P4: Geyser/Motor` shed first, `P3: Split AC` second, `P2: Sockets`, `P1: Lights/Fridge Never Shed`).
4. Exceeding limit continuously for 5 seconds gracefully sheds P4 first—often dropping load enough without touching ACs or lighting.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1111"></a>AVESH-PROJ-1111 — Arduino Smart 12V Lead-Acid / Li-Ion Battery Voltage & Load Analyzer

- **Controller:** Arduino Nano | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Nano, Precision Divider, 16x2 I2C LCD, Load Strip
- **Reference Page:** https://aveshtech.in/projects/arduino-smart-battery-voltage-capacity-tester/ (DIY Kit ₹3,999 / Assembled ₹4,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P MCU Board | Oversampled 10-bit ADC telemetry core | 1 |
| Precision 5:1 Resistor Divider + ACS712 Current Sensor | Safe up to 25V DC & load current capture | 1 |
| 16x2 I2C Backlit LCD Screen + Relay Cut-Off Stage | Real-time voltage, SOC% & load LED readout | 1 |
| 12V Test Load LED Bar + Heavy Crocodile Test Leads | Calibrated constant discharge visual load | 1 |
| Zero-Ohm Copper Perfboard + Terminal Blocks + Calibration Trim | Soldered testbench carrier board | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P MCU Board | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Precision 5:1 Resistor Divider + ACS712 Current Sensor | Analog Output | `A0` | 5V / 3.3V + GND | Zero-offset calibrate at 0A load (2.5V mid-rail on ACS712 5V) using >= 64 samples. |
| 16x2 I2C Backlit LCD Screen + Relay Cut-Off Stage | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A high-impedance 5:1 precision voltage divider steps up to 25V DC inputs safely down to Arduino Nano ADC bounds.
2. Software oversampling averages 64 ADC conversions per update cycle to reject ripple and display stable voltage.
3. When connected across the test LED/resistive load strip, ACS712 senses instantaneous draw in milliamps.
4. Firmware integrates mAh discharged over elapsed millis() time and maps curve voltage into SOC%.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1129"></a>AVESH-PROJ-1129 — Live AC Load Wattage, Current & Electricity Bill Tariff Calculator

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** ESP8266/Arduino, ACS712 20A, ZMPT/Bulb Load, 16x2 LCD
- **Reference Page:** https://aveshtech.in/projects/live-ac-wattage-current-tariff-calculator/ (DIY Kit ₹4,299 / Assembled ₹5,198)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP8266 Wi-Fi / Arduino Acquisition Controller | RMS current & energy accumulator MCU | 1 |
| ACS712 20A Hall-Effect Isolated Current Sensor | Magnetically isolated AC current sense | 1 |
| 16x2 I2C Backlit LCD Screen (Live V / A / W / ₹) | Real-time power & rupee bill counter | 1 |
| AC Test Bulb Holder + Incandescent Test Load + Cord | Ready live load demonstration harness | 1 |
| 5V Isolated Power Stage + Perfboard + Safety Fuse | Soldered test bench board with protection | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP8266 Wi-Fi / Arduino Acquisition Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| ACS712 20A Hall-Effect Isolated Current Sensor | Analog Output | `A0 (10-bit 0–3.3V divider)` | 5V / 3.3V + GND | Zero-offset calibrate at 0A load (2.5V mid-rail on ACS712 5V) using >= 64 samples. |
| 16x2 I2C Backlit LCD Screen (Live V / A / W / ₹) | I2C (0x27 / 0x3F) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A 50 Hz AC test bulb load passes through the magnetically isolated ACS712 20A Hall sensor coil.
2. High-speed ADC sampling sweeps 200 readings across two full 20ms AC sine periods to extract true I_RMS.
3. Calculated apparent power (W) integrates every second into cumulative kWh energy registers.
4. Firmware multiplies consumed kWh by configurable state ₹/unit tariff slabs directly onto the 16x2 LCD.

> **Bench Tip:** Confirm wheel/rotor spin polarity at 30% duty cycle before full speed tests and account for the ~1.4V–2V bipolar drop across L298N H-bridge outputs when sizing battery packs.

---

## <a id="avesh-proj-1133"></a>AVESH-PROJ-1133 — LDR-Guided Auto-Orienting Solar Panel Tracking & Voltage Rig

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, 6V Solar Panel, 4x LDR Quadrant, Dual Servos
- **Reference Page:** https://aveshtech.in/projects/ldr-guided-solar-panel-servo-tracker/ (DIY Kit ₹5,199 / Assembled ₹6,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 Controller + Sensor Expansion Shield | Quadrant differential comparator MCU | 1 |
| 6V 1.5W Polycrystalline Solar Photovoltaic Panel | High-output miniature PV cell array | 1 |
| 4x High-Sensitivity LDRs + Cross-Baffle Light Divider | Azimuth + elevation sun vector sensor | 4 |
| 2x Geared TowerPro Servo Actuators + Pan/Tilt Gimbal | Sturdy single/dual-axis tracker mount | 2 |
| White Wooden Stand Base + Column + Voltage Display Wire | Finished benchtop demonstrator rig | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 6V 1.5W Polycrystalline Solar Photovoltaic Panel | PV Charging Input | `Vin → Charge Reg / Panel` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 2x Geared TowerPro Servo Actuators + Pan/Tilt Gimbal | 50 Hz PWM Signal | `D4` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |

### Architecture & Signal Flow

1. Four matched LDR dividers mount symmetrically around an opaque cross-vane affixed to the solar panel face.
2. As an overhead lamp or flashlight shifts laterally, the baffle casts a sharp shadow across opposite LDR cells.
3. Arduino samples analog light imbalance continuously across Top/Bottom and Left/Right axis pairs.
4. Feedback loops drive the gimbal servo gears in small 2° increments toward equal light intensity within a quiet deadband.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1156"></a>AVESH-PROJ-1156 — IoT Micro Wind Turbine RPM, Voltage & Power Harvesting Trainer

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** NodeMCU ESP8266, 3-Blade Wind Rotor, Generator PCB, INA219/LCD
- **Reference Page:** https://aveshtech.in/projects/iot-micro-wind-turbine-power-trainer/ (DIY Kit ₹5,549 / Assembled ₹6,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 3-Blade Aerodynamic Wind Rotor + Permanent-Magnet DC Gen | High-efficiency low-wind micro turbine | 1 |
| Custom Yellow Etched Testbed PCB + Vertical Steel Tower | Clean integrated generator measurement rig | 1 |
| NodeMCU ESP8266 Wi-Fi + Voltage/Current Sense Bridge | Logs real-time generated mV/mW to phone | 1 |
| Load LED Bank + Schottky Blocking Stage + Capacitor | Prevents reverse drain + stabilizes ripple | 1 |
| Optical/Back-EMF RPM Telemetry + Mounting Base Standoffs | Measures wind power curve dynamically | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi + Voltage/Current Sense Bridge | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Desktop fan or natural breeze spins the lightweight red 3-blade aerodynamic hub attached cleanly atop the vertical mast.
2. A low-cogging permanent magnet DC dynamo turns kinetic rotation cleanly into analog DC power.
3. A low-drop Schottky blocking diode feeds harvested current onto an energy storage capacitor and LED indicator bank.
4. Analog ADC dividers + precision sense networks route live generated millivolts into the ESP8266 Wi-Fi board.

> **Bench Tip:** For IoT Micro Wind Turbine RPM, Voltage & Power Harvesting Trainer, avoid pulling NodeMCU boot-strapping pins (D3/GPIO0, D4/GPIO2, D8/GPIO15) to unexpected levels at power-on so flashing and cold resets succeed reliably.

---

## <a id="avesh-proj-1163"></a>AVESH-PROJ-1163 — Blynk IoT Live AC Voltage, Current, Power & kWh Meter (PZEM-004T)

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** NodeMCU ESP8266, PZEM-004T v3 AC Meter, 16x2 I2C LCD, Bulb Rig
- **Reference Page:** https://aveshtech.in/projects/blynk-iot-live-ac-pzem-energy-meter/ (DIY Kit ₹5,549 / Assembled ₹6,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Controller | UART Modbus to Blynk Cloud stream | 1 |
| Peacefair PZEM-004T v3.0 100A AC Power + CT Clamp Sensor | True RMS V, I, Active W, PF, Hz & kWh | 1 |
| 16x2 I2C LCD Local Panel + Relay Overload Cutout | Displays live 230V/W beside auto-trip guard | 1 |
| Test AC Bulb Holder + 40W Filament Load + Cord Set | Immediate live watt demonstration load | 1 |
| Breadboard + Safety Enclosure Strip + Blynk Template | Pre-mapped smartphone dashboard gauges | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Peacefair PZEM-004T v3.0 100A AC Power + CT Clamp Sensor | UART Opto-Isolated | `D6/GPIO12 (SoftRX), D5/GPIO14 (SoftTX)` | 5V Logic / 230V AC Load | Clamp CT coil around Live (L) conductor only — never both Live and Neutral together. |
| 16x2 I2C LCD Local Panel + Relay Overload Cutout | I2C (0x27 / 0x3F) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Test AC Bulb Holder + 40W Filament Load + Cord Set | Relay / MOSFET Switched | `Via Relay COM/NO` | 5V External Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A non-invasive CT coil clasps around the live phase wire feeding an included test incandescent lamp socket.
2. The onboard opto-isolated PZEM-004T metrology IC calculates True RMS Voltage, Current, Active Watts, and Power Factor.
3. NodeMCU polls calibrated Modbus registers cleanly over SoftwareSerial without touching live 230V conductors directly.
4. Readings update concurrently across the desktop 16x2 LCD and cloud Blynk smartphone gauge UI.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1170"></a>AVESH-PROJ-1170 — Dual-Tile 12-Disc Piezoelectric Footstep Power Harvester & Counter

- **Controller:** Arduino Uno / Nano | **Difficulty:** Intermediate | **Hardware Summary:** Twin 6-Disc Transparent Floor Tiles (12x Piezo), Rectifiers, LCD
- **Reference Page:** https://aveshtech.in/projects/dual-tile-piezoelectric-footstep-harvester/ (DIY Kit ₹5,999 / Assembled ₹6,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x Transparent Dual-Layer Pressure Tiles + 12x Brass Piezos | High-output series/parallel transducer mats | 2 |
| Full-Wave Bridge Rectifiers + Supercap / Li-Ion Storage | Converts AC piezo spikes to DC battery charge | 1 |
| Arduino Controller + 16x2 LCD Voltage & Step Counter | Live Voltage + harvested charge telemetry | 1 |
| Load Demonstration LEDs + USB Charge Out Stage | Powers corridor beacons from stepped energy | 1 |
| Zener Clamping Protection + Foam Pressure Pads | Safe piezo crystal flexing without cracking | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno / Nano | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Full-Wave Bridge Rectifiers + Supercap / Li-Ion Storage | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| Arduino Controller + 16x2 LCD Voltage & Step Counter | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Zener Clamping Protection + Foam Pressure Pads | Analog Input | `A0` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |

### Architecture & Signal Flow

1. Two floor tiles connect twelve pressure-flexed piezo brass discs cleanly across parallel/series rectification rails.
2. Stepping on either tile flexes piezo ceramics, emitting clean pulsed alternating current.
3. Full-wave low-drop bridge rectifiers funnel every step pulse forward into an energy capacitor / rechargeable cell.
4. Zener protection clamps peak spikes safely to protect battery health and Arduino ADC measurement pins.

> **Bench Tip:** Inspect lithium cell polarity twice before inserting into holders; never draw >1C sustained current through unprotected cells or charge below 0°C.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
