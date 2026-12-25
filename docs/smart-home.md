# Smart Home & Automation — Hardware Architecture & Pinout Index (25 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/smart-home-automation/](https://aveshtech.in/projects/category/smart-home-automation/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1001` | [ESP32 Voice & App Controlled 4-Channel Smart Home Relay](#avesh-proj-1001) | ESP32 | Beginner | [Specs & Kit](https://aveshtech.in/projects/esp32-voice-app-4ch-smart-home-relay/) |
| `AVESH-PROJ-1002` | [Wi-Fi Smart Door Lock with RFID & Keypad](#avesh-proj-1002) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/wifi-smart-door-lock-rfid-keypad/) |
| `AVESH-PROJ-1003` | [Automated Curtain & Blind Opener with Light Sensor](#avesh-proj-1003) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/automated-curtain-blind-opener-ldr/) |
| `AVESH-PROJ-1004` | [IoT Smart Water Tank Level Monitor & Auto Pump Controller](#avesh-proj-1004) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-smart-water-tank-level-pump-controller/) |
| `AVESH-PROJ-1005` | [Smart Energy Meter with Real-Time Bill & Overload Alert](#avesh-proj-1005) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-energy-meter-bill-overload-alert/) |
| `AVESH-PROJ-1006` | [Smart Indoor Air Quality Monitor (CO2, VOC, PM2.5)](#avesh-proj-1006) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-indoor-air-quality-monitor-co2-voc-pm25/) |
| `AVESH-PROJ-1007` | [IoT Smart Pet Feeder with Scheduled Dispensing](#avesh-proj-1007) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-pet-feeder-scheduled-dispensing/) |
| `AVESH-PROJ-1008` | [Smart IR Blaster for AC & TV Control via Phone](#avesh-proj-1008) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/smart-ir-blaster-ac-tv-control/) |
| `AVESH-PROJ-1009` | [Automated Plant Watering System for Indoor Pots](#avesh-proj-1009) | ESP32 | Beginner | [Specs & Kit](https://aveshtech.in/projects/automated-indoor-plant-watering-system/) |
| `AVESH-PROJ-1010` | [Smart Motion-Activated Staircase LED Controller](#avesh-proj-1010) | Arduino | Beginner | [Specs & Kit](https://aveshtech.in/projects/smart-motion-activated-staircase-led-controller/) |
| `AVESH-PROJ-1011` | [Wi-Fi Smart Garage Door Opener with Status Alert](#avesh-proj-1011) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/wifi-smart-garage-door-opener-alert/) |
| `AVESH-PROJ-1012` | [IoT LPG Gas Leak Detector with Auto Exhaust Fan](#avesh-proj-1012) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-lpg-gas-leak-detector-exhaust-fan/) |
| `AVESH-PROJ-1013` | [Smart Mailbox Notifier with Deep Sleep Battery Mode](#avesh-proj-1013) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-mailbox-notifier-deep-sleep/) |
| `AVESH-PROJ-1014` | [IoT Smart Mirror with Weather, News & Calendar](#avesh-proj-1014) | Raspberry Pi | Advanced | [Specs & Kit](https://aveshtech.in/projects/iot-smart-mirror-weather-news-calendar/) |
| `AVESH-PROJ-1015` | [Smart Touchless Soap & Sanitizer Dispenser with Level Alert](#avesh-proj-1015) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/smart-touchless-soap-sanitizer-dispenser/) |
| `AVESH-PROJ-1113` | [Arduino Uno Touchless Ultrasonic Smart Dustbin Lid Controller](#avesh-proj-1113) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/arduino-touchless-ultrasonic-servo-dustbin/) |
| `AVESH-PROJ-1118` | [Addressable WS2812B 8-Blade Radial LED Visualizer & POV Spinner](#avesh-proj-1118) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/ws2812b-radial-led-pov-spinner-controller/) |
| `AVESH-PROJ-1124` | [Multi-Gas (MQ-2, MQ-7, MQ-135) Indoor Air Purity Percentage Monitor](#avesh-proj-1124) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/multi-gas-mq-array-air-purity-monitor/) |
| `AVESH-PROJ-1137` | [Wooden Architectural Smart Home Automation Model with Keypad & Solar](#avesh-proj-1137) | Arduino Mega / Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/wooden-smart-home-architectural-automation-model/) |
| `AVESH-PROJ-1142` | [DS3231 Precision Real-Time Clock & Programmable Relay Timer](#avesh-proj-1142) | Arduino Nano | Beginner | [Specs & Kit](https://aveshtech.in/projects/ds3231-precision-rtc-programmable-alarm-clock/) |
| `AVESH-PROJ-1143` | [Custom-PCB NodeMCU ESP8266 4-Relay DIN-Mount Wi-Fi Appliance Hub](#avesh-proj-1143) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/custom-pcb-esp8266-4-relay-appliance-hub/) |
| `AVESH-PROJ-1150` | [Proximity-Sensing Automated Servo Lid & Timed Smart Pet Feeder Bowl](#avesh-proj-1150) | Arduino Nano | Beginner | [Specs & Kit](https://aveshtech.in/projects/proximity-servo-lid-smart-pet-feeder/) |
| `AVESH-PROJ-1152` | [Arduino Uno 4x4x4 (64-LED) Volumetric 3D LED Cube & Sequencer](#avesh-proj-1152) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/arduino-4x4x4-volumetric-3d-led-cube/) |
| `AVESH-PROJ-1171` | [Dual-Bulb AC Transformer & ESP8266 Wall-Panel Home Automation Rig](#avesh-proj-1171) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/dual-bulb-ac-panel-esp8266-automation/) |
| `AVESH-PROJ-1173` | [Dual-Room 8-Channel Color Bulb Wi-Fi Smart Home Bench (Dual Phone Control)](#avesh-proj-1173) | Dual NodeMCU ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/dual-room-8ch-smart-home-relay-bench/) |

---

## <a id="avesh-proj-1001"></a>AVESH-PROJ-1001 — ESP32 Voice & App Controlled 4-Channel Smart Home Relay

- **Controller:** ESP32 | **Difficulty:** Beginner | **Hardware Summary:** ESP32, 4-Ch Opto-Isolated Relay, Hi-Link 5V PSU
- **Reference Page:** https://aveshtech.in/projects/esp32-voice-app-4ch-smart-home-relay/ (DIY Kit ₹3,949 / Assembled ₹4,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + BLE Board (USB-C) | Dual-Core 240MHz MCU | 1 |
| 4-Channel 5V Opto-Isolated Relay Module (10A/250V) | Optical isolation + flyback diodes | 1 |
| Hi-Link HLK-PM01 230V AC to 5V DC Isolated Module | Onboard mains step-down supply | 1 |
| DIN / Wall-Mount Flame-Retardant Terminal Strip & Fuse | 4-way screw blocks + MOV surge guard | 1 |
| Silicone Hookup Wire Harness & Tactile Override Switches | Manual fallback switches per channel | 4 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + BLE Board (USB-C) | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 4-Channel 5V Opto-Isolated Relay Module (10A/250V) | 4-Ch Opto GPIO | `GPIO25, GPIO26, GPIO27, GPIO14` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Hi-Link HLK-PM01 230V AC to 5V DC Isolated Module | AC/DC Isolated PSU | `5V / VIN + Common GND` | 230V AC → 5V DC Isolated | Keep high-voltage AC creepage >= 4 mm from low-voltage MCU traces; add inline fuse. |

### Architecture & Signal Flow

1. A 230V AC input passes through an inline fuse and MOV surge absorber into the Hi-Link 5V DC module powering both the ESP32 and relay coils safely.
2. GPIO outputs (16, 17, 18, 19) drive opto-couplers on the 4-channel relay board, electrically separating 3.3V logic from 230V AC loads.
3. On boot, the ESP32 connects to local Wi-Fi and establishes an encrypted MQTT / ESP RainMaker WebSocket session while restoring saved states from NVS EEPROM.
4. Voice commands from Alexa or taps on the smartphone dashboard flip relay channels under 120ms and echo live ON/OFF status telemetry back to the UI.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1002"></a>AVESH-PROJ-1002 — Wi-Fi Smart Door Lock with RFID & Keypad

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, RC522 RFID, 4x4 Matrix Keypad, 12V Solenoid Lock
- **Reference Page:** https://aveshtech.in/projects/wifi-smart-door-lock-rfid-keypad/ (DIY Kit ₹4,999 / Assembled ₹5,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller | SPI + MQTT remote unlock MCU | 1 |
| MFRC522 13.56 MHz RFID Reader + 2 Cards + 2 Keyfobs | Contactless ISO14443A UID reader | 1 |
| 4x4 Membrane Matrix Keypad & 16x2 I2C LCD Display | PIN prompt & lockout feedback | 1 |
| 12V Heavy-Duty Solenoid Deadbolt + 1N4007 Flyback Relay | Stainless steel bolt actuator | 1 |
| 12V 2A Regulated Adapter + LM2596 5V Buck + Active Buzzer | Dual-rail lock + MCU power supply | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MFRC522 13.56 MHz RFID Reader + 2 Cards + 2 Keyfobs | SPI (13.56 MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); SS/SDA: GPIO5` | 3.3V ONLY + GND | Strictly 3.3V supply; powering RC522 VCC from 5V permanently damages the IC. |
| 4x4 Membrane Matrix Keypad & 16x2 I2C LCD Display | I2C (0x27 / 0x3F) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 12V Heavy-Duty Solenoid Deadbolt + 1N4007 Flyback Relay | 1-Ch Opto GPIO | `GPIO25` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 12V 2A Regulated Adapter + LM2596 5V Buck + Active Buzzer | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 12V 2A regulated DC power brick feeds the solenoid deadbolt directly and steps down to clean 5V via an LM2596 buck converter for the ESP32 and LCD.
2. The MFRC522 module continuously polls over SPI for nearby 13.56MHz RFID cards/keyfobs while the keypad scans rows for 4-digit PIN entry.
3. Matched credentials or authenticated remote unlock payloads sent via Wi-Fi trigger an opto-isolated relay channel paired with a 1N4007 flyback diode.
4. The energized 12V solenoid retracts the spring deadbolt for a configurable 4-second window while logging UID, mode, and timestamp to cloud webhooks.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1003"></a>AVESH-PROJ-1003 — Automated Curtain & Blind Opener with Light Sensor

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** ESP8266, NEMA 17 Stepper, A4988 Driver, LDR
- **Reference Page:** https://aveshtech.in/projects/automated-curtain-blind-opener-ldr/ (DIY Kit ₹4,949 / Assembled ₹5,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU Board | Web UI + NTP dawn/dusk scheduler | 1 |
| NEMA 17 High-Torque Stepper Motor (4.2 kg-cm) + GT2 Pulley | Smooth precision bead-chain drive | 1 |
| A4988 / TMC2208 Stepper Driver + Expansion CNC Shield | 1/16 microstepping + heatsink | 1 |
| Digital BH1750 / LDR Sunlight Lux Module + 2x Limit Switches | Daylight threshold + end-stop calibration | 1 |
| 12V 2A Power Adapter + 3D-Printed Wall Bracket & Coupler | Fits standard ball chain / rod rail | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| NEMA 17 High-Torque Stepper Motor (4.2 kg-cm) + GT2 Pulley | STEP/DIR or 4-Phase | `D0 (GPIO16), D3 (GPIO0)` | 5V–12V Motor Rail | Tune A4988/DRV8825 Vref current pot before powering coils; never hot-unplug stepper leads. |
| A4988 / TMC2208 Stepper Driver + Expansion CNC Shield | STEP/DIR or 4-Phase | `D4 (GPIO2), D5 (GPIO14)` | 5V–12V Motor Rail | Tune A4988/DRV8825 Vref current pot before powering coils; never hot-unplug stepper leads. |
| Digital BH1750 / LDR Sunlight Lux Module + 2x Limit Switches | I2C Bus | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| 12V 2A Power Adapter + 3D-Printed Wall Bracket & Coupler | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 12V 2A power adapter feeds the stepper driver motor VMOT rail while an onboard 5V regulator powers the NodeMCU ESP8266 logic.
2. An ambient LDR/lux divider continuously samples window brightness, filtering short cloud shadows via a 60-second moving average.
3. When scheduled sunrise or lux thresholds trigger, GPIO step and direction pulses drive the NEMA 17 stepper through microstepped steps.
4. Physical limit switches or calibrated step counts saved in flash track exact curtain position between 0% closed and 100% open.

> **Bench Tip:** Set A4988/DRV8825 Vref current-limit potentiometer prior to full stepping and verify shaft freedom at low speed to prevent skipped microsteps or driver thermal shutdown.

---

## <a id="avesh-proj-1004"></a>AVESH-PROJ-1004 — IoT Smart Water Tank Level Monitor & Auto Pump Controller

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, Waterproof JSN-SR04T Ultrasonic, 30A Relay
- **Reference Page:** https://aveshtech.in/projects/iot-smart-water-tank-level-pump-controller/ (DIY Kit ₹4,049 / Assembled ₹4,948)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Development Board | Real-time water telemetry & web server | 1 |
| JSN-SR04T Waterproof Ultrasonic Sensor (2.5m Cable) | Corrosion-proof sealed tank probe | 1 |
| Heavy-Duty 30A Opto-Isolated Relay Module (1HP Motor Rated) | High-inrush AC submersible motor switching | 1 |
| 5V 1A Power Supply Module + Terminal Box + Dry-Run Sensor Probe | Protection against overhead/sump dry runs | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Development Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| JSN-SR04T Waterproof Ultrasonic Sensor (2.5m Cable) | TRIG / ECHO Pulse | `D0 (GPIO16), D3 (GPIO0)` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| Heavy-Duty 30A Opto-Isolated Relay Module (1HP Motor Rated) | 1-Ch Opto GPIO | `D4 (GPIO2)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 5V 1A Power Supply Module + Terminal Box + Dry-Run Sensor Prob | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. The sealed JSN-SR04T piezoelectric transducer pulses 40kHz acoustic bursts downward toward the tank water surface every 2 seconds.
2. A median-of-five echo filter eliminates surface ripples during inlet filling and computes exact water column height in centimeters.
3. When level dips below the user-set start threshold (e.g., 20%), GPIO energizes the 30A relay contactor coil to switch ON the booster pump.
4. Flow safety logic verifies level rises by at least 2cm within 120 seconds; otherwise it assumes an empty sump/borewell and cuts pump power safely.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1005"></a>AVESH-PROJ-1005 — Smart Energy Meter with Real-Time Bill & Overload Alert

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, PZEM-004T v3.0 AC Meter, 100A CT Clamp, OLED
- **Reference Page:** https://aveshtech.in/projects/smart-energy-meter-bill-overload-alert/ (DIY Kit ₹4,949 / Assembled ₹5,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi+BLE Controller | Dual-core Modbus telemetry + alert push | 1 |
| PZEM-004T v3.0 AC Energy Module w/ 100A Split-Core CT Clamp | Measures V, I, kW, kWh, Hz, Power Factor | 1 |
| 0.96" I2C OLED Local Display Module | Live instantaneous wattage & bill readout | 1 |
| 230V AC 5V USB Power Supply + Heavy Contactor/Overload Relay | Surge-protected panel rail & cutoff option | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi+BLE Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| PZEM-004T v3.0 AC Energy Module w/ 100A Split-Core CT Clamp | UART Opto-Isolated | `GPIO16 (RX2), GPIO17 (TX2)` | 5V Logic / 230V AC Load | Clamp CT coil around Live (L) conductor only — never both Live and Neutral together. |
| 0.96" I2C OLED Local Display Module | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| 230V AC 5V USB Power Supply + Heavy Contactor/Overload Relay | AC/DC Isolated PSU | `5V / VIN + Common GND` | 230V AC → 5V DC Isolated | Keep high-voltage AC creepage >= 4 mm from low-voltage MCU traces; add inline fuse. |

### Architecture & Signal Flow

1. A clip-on 100A split-core current transformer clamps cleanly around the live AC phase conductor entering the distribution board.
2. The PZEM-004T v3.0 samples both voltage waveform and secondary CT current to calculate active power, power factor, and non-volatile kWh energy.
3. ESP32 UART2 polls PZEM registers reliably through an opto-isolated TTL level interface at 1Hz intervals.
4. Firmware computes projected monthly rupee expenditure across tiered Indian utility slabs and detects sustained current draw above safe amperage limits.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1006"></a>AVESH-PROJ-1006 — Smart Indoor Air Quality Monitor (CO2, VOC, PM2.5)

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, PMS5003 Laser PM2.5, MQ135 Gas, BME280, OLED
- **Reference Page:** https://aveshtech.in/projects/smart-indoor-air-quality-monitor-co2-voc-pm25/ (DIY Kit ₹6,399 / Assembled ₹7,298)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + BLE Board | Cloud AQI analytics & LED status control | 1 |
| Plantower PMS5003 Laser Scattering PM2.5 / PM10 Sensor | True laser particulate concentration | 1 |
| MQ-135 Air/VOC/CO2 Proxy Gas Sensor + BME280 Temp/Hum | Compensates gas readings for humidity | 1 |
| 0.96" I2C OLED Display + WS2812B AQI Ring LED + USB-C PSU | Instant Green/Amber/Red desk readout | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + BLE Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Plantower PMS5003 Laser Scattering PM2.5 / PM10 Sensor | UART (9600 bps) | `GPIO16 (RX2), GPIO17 (TX2)` | 5V DC (Laser/Fan) | Orient laser dust inlet unobstructed vertically; wait 30s post-boot for fan airflow stabilization. |
| MQ-135 Air/VOC/CO2 Proxy Gas Sensor + BME280 Temp/Hum | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| 0.96" I2C OLED Display + WS2812B AQI Ring LED + USB-C PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A quiet internal micro-blower inside the PMS5003 pulls ambient room air past a focused laser diode and photodiode detector.
2. UART packets report true mass concentration (PM1.0, PM2.5, PM10) every second while BME280 supplies accurate relative humidity.
3. ESP32 compensates analog MQ-135 VOC resistance curves against humidity drift to output stable indoor ventilation scores.
4. Calculated CPCB AQI levels appear on a 0.96" I2C OLED display alongside trend graphs hosted on a local ESP32 WebSocket UI.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1007"></a>AVESH-PROJ-1007 — IoT Smart Pet Feeder with Scheduled Dispensing

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** ESP8266, High-Torque MG995 Servo, 3D Auger, HX711 Scale
- **Reference Page:** https://aveshtech.in/projects/iot-smart-pet-feeder-scheduled-dispensing/ (DIY Kit ₹4,999 / Assembled ₹5,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Controller Board | NTP schedule sync + Telegram dispense logs | 1 |
| MG995 360-Degree High-Torque Metal-Gear Servo | Jams-resistant kibble auger drive | 1 |
| 1kg Load Cell + HX711 24-bit ADC Weighing Bridge | Measures exact gram portions + low hopper alert | 1 |
| Ultrasonic Hopper Sensor + Active Buzzer + 5V 3A PSU | Kibble hopper fill indicator & meal call tone | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Controller Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MG995 360-Degree High-Torque Metal-Gear Servo | 50 Hz PWM Signal | `D0 (GPIO16)` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| 1kg Load Cell + HX711 24-bit ADC Weighing Bridge | 2-Wire Serial (DT/SCK) | `D3 (GPIO0), D4 (GPIO2)` | 5V DC + GND | Shield E+/E-/A+/A- bridge leads from motor noise; tare zero and calibrate with a known gram mass. |
| Ultrasonic Hopper Sensor + Active Buzzer + 5V 3A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. NTP time synchronization keeps scheduled morning, noon, and evening feeding slots accurate without external RTC battery drift.
2. Before feeding, a gentle piezoelectric chime sounds to call your dog or cat while the HX711 ADC zeroes the bowl tare offset.
3. The MG995 metal-gear servo rotates the 3D-printed helical auger forward and pulses reverse briefly if motor torque stalls.
4. Bowl weight is polled at 10Hz until dispensed kibble reaches the programmed gram target (e.g., 85g), stopping the auger precisely.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1008"></a>AVESH-PROJ-1008 — Smart IR Blaster for AC & TV Control via Phone

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, High-Power 940nm IR Array, TSOP1738, DHT22
- **Reference Page:** https://aveshtech.in/projects/smart-ir-blaster-ac-tv-control/ (DIY Kit ₹3,549 / Assembled ₹4,448)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 / Wemos D1 Mini Controller | IRremoteESP8266 protocol decoder/sender | 1 |
| Dual High-Output 940nm IR Emitter + 2N2222 Transistor Driver | Wide-angle 10m room bounce coverage | 1 |
| TSOP1738 / VS1838B 38kHz IR Learning Receiver | Clones any Indian AC, Set-Top Box or TV remote | 1 |
| DHT22 Precision Room Temperature Sensor + 5V USB-C Lead | Closes AC auto-24C comfort control loop | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 / Wemos D1 Mini Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| DHT22 Precision Room Temperature Sensor + 5V USB-C Lead | Single-Bus Digital | `D0 (GPIO16)` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A built-in 38kHz TSOP1738 demodulator captures raw timing frames when an unknown remote button is pressed during Learning Mode.
2. Captured hex frames are saved cleanly to LittleFS flash storage alongside native multi-byte HVAC packets for Indian AC brands.
3. Mobile app sliders or scheduled comfort rules transmit modulated 38kHz pulse bursts via an NPN 2N2222 transistor amplification stage.
4. High-radiance dual 940nm IR diodes flood walls and ceilings so appliances respond across 10 meters without direct line of sight.

> **Bench Tip:** Keep digital temperature sensors away from warm linear regulators or ESP32 RF cans to avoid +2°C to +4°C self-heating offsets; poll DHT modules no faster than every 2 seconds.

---

## <a id="avesh-proj-1009"></a>AVESH-PROJ-1009 — Automated Plant Watering System for Indoor Pots

- **Controller:** ESP32 | **Difficulty:** Beginner | **Hardware Summary:** ESP32, Capacitive Soil Probe v1.2, 5V Pump, OLED
- **Reference Page:** https://aveshtech.in/projects/automated-indoor-plant-watering-system/ (DIY Kit ₹3,999 / Assembled ₹4,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Dev Board (ADC Calibration + Web UI) | Reliable 12-bit analog moisture sampling | 1 |
| Capacitive Soil Moisture Sensor v1.2 (Corrosion-Proof) | Non-electrolysis dielectric potting probe | 1 |
| Submersible 5V DC Quiet Micro Water Pump + 1.5m Silicone Tube | Zero-noise balcony/desk drip irrigation | 1 |
| Single-Channel Opto Relay + Float Empty-Bucket Cutoff + OLED | Prevents dry-pump burnout & displays moisture% | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Dev Board (ADC Calibration + Web UI) | Analog Voltage | `GPIO34 (ADC1_CH6)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Capacitive Soil Moisture Sensor v1.2 (Corrosion-Proof) | Analog Voltage | `GPIO35 (ADC1_CH7)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Submersible 5V DC Quiet Micro Water Pump + 1.5m Silicone Tube | Relay / MOSFET Switched | `Via Relay COM/NO` | 5V External Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| Single-Channel Opto Relay + Float Empty-Bucket Cutoff + OLED | I2C (0x3C) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A capacitive v1.2 probe measures soil dielectric permittivity non-conductively without leaching copper ions or corroding over months.
2. ESP32 ADC sampling uses multi-sample averaging and dry/wet two-point calibration to convert raw voltages to an accurate 0–100% moisture scale.
3. Before running the pump, an optical/float reservoir switch verifies water remains inside the supply jar so the pump never runs dry.
4. Upon passing hydration threshold, the pump runs for controlled 4-second drip pulses with soaking pauses to eliminate saucer spills.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1010"></a>AVESH-PROJ-1010 — Smart Motion-Activated Staircase LED Controller

- **Controller:** Arduino | **Difficulty:** Beginner | **Hardware Summary:** Arduino Nano, 2x PIR Sensors, WS2812B Addressable Strip, LDR
- **Reference Page:** https://aveshtech.in/projects/smart-motion-activated-staircase-led-controller/ (DIY Kit ₹4,949 / Assembled ₹5,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano V3.0 ATmega328P + Screw Terminal Shield | Compact staircase step sequencing MCU | 1 |
| 2x HC-SR501 PIR Infrared Motion Sensors (Top & Bottom) | Bidirectional cascade detection | 2 |
| WS2812B Individually Addressable 5m Warm/RGB LED Strip (IP65) | Step-by-step cascading lighting effect | 1 |
| 5V 4A Regulated Power Supply + Ambient LDR Daylight Lockout | Prevents daytime firing + safe high current | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 2x HC-SR501 PIR Infrared Motion Sensors (Top & Bottom) | Digital GPIO | `D4` | 3.3V / 5V + GND | Allow 30–60s thermal settling after boot; tune sensitivity/delay pots conservatively. |
| 5V 4A Regulated Power Supply + Ambient LDR Daylight Lockout | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-current 5V 4A DC power supply feeds both the addressable LED power rail (with 470uF smoothing capacitor) and Arduino Nano VIN.
2. An ambient light LDR checks staircase brightness; automation stays sleeping while natural sunlight illuminates the steps.
3. Triggering the lower PIR motion sensor begins a sequential step-up sweep across FastLED pixel segments toward the top landing.
4. Triggering the upper PIR reverses animation direction, gliding soft guide light downward ahead of descending footsteps.

> **Bench Tip:** Cap global brightness in software when powering from USB to prevent trace heating, and place a 330Ω resistor in series on the DIN data line to suppress signal ringing.

---

## <a id="avesh-proj-1011"></a>AVESH-PROJ-1011 — Wi-Fi Smart Garage Door Opener with Status Alert

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, Heavy Magnetic Reed Switch, Relay, Buzzer
- **Reference Page:** https://aveshtech.in/projects/wifi-smart-garage-door-opener-alert/ (DIY Kit ₹3,599 / Assembled ₹4,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Module | Real-time shutter state + push alerts | 1 |
| Heavy-Duty Armored Magnetic Reed Switch (3m Lead) | Detects shutter closed vs ajar position | 1 |
| 1-Channel 5V Opto Relay Module (Dry Contact Pulse) | Parallels existing motorized opener wall button | 1 |
| Pre-Closure Warning Buzzer + 5V 2A Power Adapter | 3-second audible chime before remote closing | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Module | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Heavy-Duty Armored Magnetic Reed Switch (3m Lead) | Digital GPIO | `D0 (GPIO16)` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 1-Channel 5V Opto Relay Module (Dry Contact Pulse) | 1-Ch Opto GPIO | `D3 (GPIO0)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Pre-Closure Warning Buzzer + 5V 2A Power Adapter | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. The armored floor-mounted magnetic reed contact stays closed only when the shutter reaches full bottom travel, pulling an ESP8266 GPIO cleanly LOW.
2. Debounced state logic differentiates true movement from brief wind vibration and updates Open/Closed status telemetry over Wi-Fi.
3. Triggering Open/Close remotely fires a 3-second local audible warning chime before pulsing the dry-contact relay for 500ms.
4. Night-watch timer rules evaluate elapsed open duration after 9 PM and send urgent push alerts if the shutter stays ajar.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1012"></a>AVESH-PROJ-1012 — IoT LPG Gas Leak Detector with Auto Exhaust Fan

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** NodeMCU ESP8266, MQ-6 LPG Sensor, Relay, Loud Siren
- **Reference Page:** https://aveshtech.in/projects/iot-lpg-gas-leak-detector-exhaust-fan/ (DIY Kit ₹3,599 / Assembled ₹4,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU Board | Reads gas PPM curve & sends Telegram SOS | 1 |
| MQ-6 High-Sensitivity LPG / Isobutane Gas Sensor Module | Calibrated specifically for LPG & CNG cylinders | 1 |
| Dual-Channel Opto-Isolated Relay Board (10A) | Switches kitchen exhaust fan + solenoid valve | 1 |
| 95dB High-Decibel Siren Buzzer + 5V 2A Power Supply | Instant local alarm + stable heater voltage | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MQ-6 High-Sensitivity LPG / Isobutane Gas Sensor Module | Analog Gas Output | `A0 (10-bit 0–3.3V divider)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| Dual-Channel Opto-Isolated Relay Board (10A) | 1-Ch Opto GPIO | `D0 (GPIO16)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 95dB High-Decibel Siren Buzzer + 5V 2A Power Supply | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. An independent regulated 5V heater rail stabilizes the MQ-6 SnO2 sensing element to ignore temporary cooking steam spikes.
2. ESP8266 A0 analog channel samples MQ-6 load voltage continuously every 500ms against baseline clean-air calibration.
3. Crossing Stage-1 threshold illuminates an Amber caution LED and dispatches a phone notification without screaming false alarms.
4. Crossing Stage-2 LPG leak threshold locks the 95dB siren ON and fires Relay-1 to start the exhaust fan and vent gas outward.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1013"></a>AVESH-PROJ-1013 — Smart Mailbox Notifier with Deep Sleep Battery Mode

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32 Low-Power, Reed Switch, LiFePO4/LiPo + TP4056
- **Reference Page:** https://aveshtech.in/projects/smart-mailbox-notifier-deep-sleep/ (DIY Kit ₹3,999 / Assembled ₹4,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32-C3 / Low-Quiescent Deep-Sleep Dev Board | Microamp sleep wake via GPIO ext0 trigger | 1 |
| 2x Waterproof Magnetic Reed Switches (Flap + Door) | Distinguishes mail drop vs collection pickup | 2 |
| 1200mAh Protected LiPo Battery + TP4056 USB-C Charger | 6+ months battery runtime per charge | 1 |
| External Antenna / PCB Ceramic + Weather-Seal 3D Pod | Reliable Wi-Fi push through metal boxes | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32-C3 / Low-Quiescent Deep-Sleep Dev Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2x Waterproof Magnetic Reed Switches (Flap + Door) | Digital GPIO | `GPIO25` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| 1200mAh Protected LiPo Battery + TP4056 USB-C Charger | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Normally-open magnetic reed switches consume literally zero standby current while waiting on the mailbox flap or front gate.
2. Opening the mail flap shifts magnet proximity, driving RTC GPIO pin HIGH to wake the ESP32 from ~20uA Deep Sleep hardware reset.
3. Using saved BSSID, Wi-Fi channel, and static IP skips slow DHCP discovery, cutting full Wi-Fi transmit window under 1.9 seconds.
4. An ADC divider measures battery state of charge cleanly using a high-megaohm switch path before publishing a lightweight alert.

> **Bench Tip:** Confirm wheel/rotor spin polarity at 30% duty cycle before full speed tests and account for the ~1.4V–2V bipolar drop across L298N H-bridge outputs when sizing battery packs.

---

## <a id="avesh-proj-1014"></a>AVESH-PROJ-1014 — IoT Smart Mirror with Weather, News & Calendar

- **Controller:** Raspberry Pi | **Difficulty:** Advanced | **Hardware Summary:** Raspberry Pi 4 (2GB), Two-Way Acrylic Mirror, PIR Motion, Frame
- **Reference Page:** https://aveshtech.in/projects/iot-smart-mirror-weather-news-calendar/ (DIY Kit ₹22,049 / Assembled ₹22,948)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Raspberry Pi 4 Model B (2GB RAM) + Armor Heatsink Case | Runs MagicMirror2 OS + Chromium smoothly | 1 |
| 7-inch / 10-inch IPS HDMI Driver Display Panel + Ribbon | High-contrast OLED-black background LCD | 1 |
| Custom Cut 30x22cm Optical Two-Way Mirror Acrylic Plate | Crisp silver reflection with crisp text pass-through | 1 |
| RCWL-0516 Microwave Motion Sensor + 5V 3A Certified PSU | Wakes display automatically upon approach | 1 |
| 32GB UHS-I Pre-Flashed OS MicroSD + Micro-HDMI Cable | Plug-and-play preconfigured Indian locale image | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Raspberry Pi | Host MCU / SoC | `Core (3.3V CMOS (Non-5V Tolerant))` | 5V 3A USB-C Regulated | Primary controller — tie all module GNDs together at a single common ground bus. |
| 7-inch / 10-inch IPS HDMI Driver Display Panel + Ribbon | I2C (0x3C) | `GPIO2/Pin 3 (SDA1), GPIO3/Pin 5 (SCL1)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| RCWL-0516 Microwave Motion Sensor + 5V 3A Certified PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A pre-imaged 32GB Raspberry Pi OS MicroSD launches MagicMirror2 Electron/Chromium UI automatically in fullscreen portrait mode at boot.
2. High-brightness pure white widgets contrast cleanly against black screen regions through the 70/30 optical two-way reflective sheet.
3. Background Node modules fetch OpenWeatherMap forecast, iCal calendars, RSS headlines, and local ESP32 home MQTT temperatures.
4. An RCWL-0516 Doppler radar detects human presence cleanly even behind thin acrylic without visible lenses, waking the backlight via GPIO.

> **Bench Tip:** Run a quick I2C scanner sketch if the display stays blank (confirming 0x3C/0x3D for OLED or 0x27/0x3F for LCD backpack) and verify 4.7kΩ SDA/SCL pull-ups.

---

## <a id="avesh-proj-1015"></a>AVESH-PROJ-1015 — Smart Touchless Soap & Sanitizer Dispenser with Level Alert

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, VL53L0X ToF Sensor, Mini Pump, Ultrasonic Tank Check
- **Reference Page:** https://aveshtech.in/projects/smart-touchless-soap-sanitizer-dispenser/ (DIY Kit ₹3,899 / Assembled ₹4,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Controller Board | Pump timing + facility low-refill Wi-Fi alerts | 1 |
| VL53L0X Time-of-Flight Laser Hand Sensor (Sunlight Immune) | Replaces false-tripping cheap IR obstacle modules | 1 |
| 5V Self-Priming Peristaltic / Diaphragm Liquid Pump + Nozzle | Anti-drip dosage control | 1 |
| IRF520 MOSFET Driver + Optical Liquid-Low Sensor + 5V 2A PSU | No mechanical wear + instant low-fluid alert | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Controller Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| VL53L0X Time-of-Flight Laser Hand Sensor (Sunlight Immune) | I2C Bus | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| 5V Self-Priming Peristaltic / Diaphragm Liquid Pump + Nozzle | Relay / MOSFET Switched | `Via Relay COM/NO` | 5V External Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| IRF520 MOSFET Driver + Optical Liquid-Low Sensor + 5V 2A PSU | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 940nm Class-1 VL53L0X laser sensor scans downward every 100ms over I2C to measure exact palm distance to the nozzle.
2. Holding a hand cleanly between 3cm and 12cm triggers one smooth MOSFET-driven PWM pump cycle without waiting for release bounces.
3. Requiring hand withdrawal prevents accidental continuous liquid dumps if debris sits beneath the nozzle.
4. Before every dispense, an optical side-wall sensor verifies reservoir fluid presence and tallies dispense counts to flash memory.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1113"></a>AVESH-PROJ-1113 — Arduino Uno Touchless Ultrasonic Smart Dustbin Lid Controller

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno R3, HC-SR04 Ultrasonic, SG90 Servo, Bin Model
- **Reference Page:** https://aveshtech.in/projects/arduino-touchless-ultrasonic-servo-dustbin/ (DIY Kit ₹4,149 / Assembled ₹5,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller + USB Cable | ATmega328P ultrasonic servo host | 1 |
| HC-SR04 Ultrasonic Distance Sensor + Mounting Bracket | 2cm–35cm proximity hand trigger | 1 |
| TowerPro SG90 / MG90S High-Torque Servo + Horn Linkage | 90° damped bin lid actuator | 1 |
| Compact Desktop Flip-Top Bin Model + Servo Arm Rod | Demonstration enclosure ready for viva | 1 |
| Regulated 5V Power Cable + Colour-Coded Jumper Loom | Dedicated jitter-free servo supply line | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller + USB Cable | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| HC-SR04 Ultrasonic Distance Sensor + Mounting Bracket | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| TowerPro SG90 / MG90S High-Torque Servo + Horn Linkage | 50 Hz PWM Signal | `D6 (PWM)` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Compact Desktop Flip-Top Bin Model + Servo Arm Rod | 50 Hz PWM Signal | `D7` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Regulated 5V Power Cable + Colour-Coded Jumper Loom | 50 Hz PWM Signal | `D8` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. The HC-SR04 module fires 40 kHz acoustic bursts every 80ms to scan the approach zone in front of the bin.
2. A three-sample median distance filter verifies intentional proximity within 25 cm before acting.
3. Arduino PWM outputs drive the SG90/MG90S servo arm smoothly from 0° closed to 95° open position.
4. A non-blocking timer keeps the lid lifted as long as movement remains nearby plus a 3-second clear delay.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1118"></a>AVESH-PROJ-1118 — Addressable WS2812B 8-Blade Radial LED Visualizer & POV Spinner

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** NodeMCU ESP8266, 8-Blade WS2812B Starburst, Hall/Potentiometer
- **Reference Page:** https://aveshtech.in/projects/ws2812b-radial-led-pov-spinner-controller/ (DIY Kit ₹4,999 / Assembled ₹5,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Controller | FastLED DMA + WLED web palette controller | 1 |
| Custom 8-Blade Acrylic Diffuser + 48x WS2812B Strips | Individual 24-bit RGB pixel petals | 1 |
| Breadboard Control Bus + Logic Level Shifter (74AHCT125) | Clean 3.3V-to-5V NeoPixel data signal | 1 |
| Rotary Dimmer Potentiometer + Mode Switch + 330Ω Guard | Physical speed/pattern hardware dial | 1 |
| 5V 3A Dedicated Regulated Power Supply + DC Barrel Jack | High-current surge-free pixel driving | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Rotary Dimmer Potentiometer + Mode Switch + 330Ω Guard | Digital Pull-Up | `D0 (GPIO16)` | Logic Rail / GND | Enable internal INPUT_PULLUP and apply 25ms debounce timer on tactile keys. |
| 5V 3A Dedicated Regulated Power Supply + DC Barrel Jack | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-current 5V 3A barrel supply powers all 8 frosted pixel blades cleanly in parallel without voltage sag.
2. NodeMCU generates microsecond-timed FastLED / WLED serial frames boosted cleanly to 5V logic.
3. Each LED daisy-chains radially across blades 1 through 8, supporting fireworks, pinwheels, and VU effects.
4. Turning the onboard analog potentiometer overrides brightness or swirl velocity instantaneously.

> **Bench Tip:** Cap global brightness in software when powering from USB to prevent trace heating, and place a 330Ω resistor in series on the DIN data line to suppress signal ringing.

---

## <a id="avesh-proj-1124"></a>AVESH-PROJ-1124 — Multi-Gas (MQ-2, MQ-7, MQ-135) Indoor Air Purity Percentage Monitor

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, MQ-2, MQ-7 CO, MQ-135 VOC, DHT11, 16x2 I2C LCD
- **Reference Page:** https://aveshtech.in/projects/multi-gas-mq-array-air-purity-monitor/ (DIY Kit ₹4,799 / Assembled ₹5,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller | Multi-channel analog gas fusion MCU | 1 |
| MQ-2 (LPG/Smoke), MQ-7 (CO) & MQ-135 (VOC/NH3) Trio | Matched 3-spectrum toxic gas array | 3 |
| 16x2 I2C LCD Display + DHT11 Ambient Temp/Humidity | Shows live Air Quality % & GOOD/POOR | 1 |
| 830-Point Breadboard + Active Buzzer + RGB Status LED | Clean tabletop array & audible threshold | 1 |
| 5V 2A Dedicated Adapter + Wiring Kit | Clean heater current for 3 MQ coils | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MQ-2 (LPG/Smoke), MQ-7 (CO) & MQ-135 (VOC/NH3) Trio | Analog Gas Output | `A0` | 5V Heater Rail (150mA) | Allow 3–5 min heater warm-up (24h first burn-in) before recording clean-air R0 baseline. |
| 16x2 I2C LCD Display + DHT11 Ambient Temp/Humidity | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| 830-Point Breadboard + Active Buzzer + RGB Status LED | Digital / PWM Tone | `D4` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| 5V 2A Dedicated Adapter + Wiring Kit | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-current 5V supply pre-heats internal SnO2 filaments across MQ-2, MQ-7, and MQ-135 sensing heads simultaneously.
2. Arduino samples analog voltages across A0, A1, and A2 every 500ms while reading DHT11 ambient conditions.
3. Baseline clean-air calibration offsets scale each chemical channel into an easy 0–100% purity index.
4. The 16x2 I2C LCD alternates clean overall Purity % status ("GOOD!" / "MODERATE" / "HAZARD!") and raw gas channels.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1137"></a>AVESH-PROJ-1137 — Wooden Architectural Smart Home Automation Model with Keypad & Solar

- **Controller:** Arduino Mega / Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino, Wooden House Shell, Solar Roof, LCD, Keypad, Sensors
- **Reference Page:** https://aveshtech.in/projects/wooden-smart-home-architectural-automation-model/ (DIY Kit ₹7,149 / Assembled ₹8,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Laser-Cut Wooden Smart House Enclosure Model | Precision multi-sensor architectural house | 1 |
| Arduino Controller + 16x2 I2C LCD Security Keypad Panel | Front door password unlock + LED status | 1 |
| Rooftop Solar Cell + Servo Exhaust Fan + Ambient Rain/Gas | Full automated green-home sensor suite | 1 |
| PIR Motion Light + Button Controls + Micro Door Servo | Interactive automated garage/door actuators | 1 |
| USB-C Power Bus + Complete Labeled Wiring Loom | Plug-and-play classroom model harness | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Mega / Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Laser-Cut Wooden Smart House Enclosure Model | Digital GPIO | `D22` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Arduino Controller + 16x2 I2C LCD Security Keypad Panel | I2C (0x27 / 0x3F) | `D20 (SDA), D21 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Rooftop Solar Cell + Servo Exhaust Fan + Ambient Rain/Gas | 50 Hz PWM Signal | `D23` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| PIR Motion Light + Button Controls + Micro Door Servo | Digital GPIO | `D24` | 3.3V / 5V + GND | Allow 30–60s thermal settling after boot; tune sensitivity/delay pots conservatively. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A sleek laser-cut wooden home puts sensors cleanly inside recessed facade cutouts without loose desk clutter.
2. Entering the secret passcode on front tactile buttons or keypad unlocks the entry servo on LCD.
3. Rooftop ambient solar cells charge backup storage while automated dusk LDRs illuminate interior LED lamps.
4. Temperature or gas threshold triggers spin up the bright red exterior ventilation blade via PWM driver.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1142"></a>AVESH-PROJ-1142 — DS3231 Precision Real-Time Clock & Programmable Relay Timer

- **Controller:** Arduino Nano | **Difficulty:** Beginner | **Hardware Summary:** Arduino Nano, DS3231 RTC, 16x2 I2C LCD, 3 Buttons, Buzzer
- **Reference Page:** https://aveshtech.in/projects/ds3231-precision-rtc-programmable-alarm-clock/ (DIY Kit ₹3,849 / Assembled ₹4,748)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano ATmega328P Controller | I2C clock menu & alarm state MCU | 1 |
| DS3231 Precision TCXO RTC Module + CR2032 Coin Battery | ±2ppm temperature-compensated clock | 1 |
| 16x2 I2C Backlit LCD Screen + Contrast Trimpot | Displays Time HH:MM:SS, Day & Date | 1 |
| 3x Tactile Set/Mode Buttons + Dual 400-Pt Breadboard Deck | Full menu edit without computer code | 1 |
| Active Alarm Buzzer + Relay Trigger Option + Jumper Kit | Programmable bell / appliance alarm out | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano ATmega328P Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| DS3231 Precision TCXO RTC Module + CR2032 Coin Battery | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 16x2 I2C Backlit LCD Screen + Contrast Trimpot | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Active Alarm Buzzer + Relay Trigger Option + Jumper Kit | 1-Ch Opto GPIO | `D4` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |

### Architecture & Signal Flow

1. A CR2032 backup coin battery keeps the DS3231 32 kHz crystal oscillator ticking continuously when main USB disconnects.
2. Arduino Nano polls packed BCD time, weekday, and date registers over two I2C lines every 500ms.
3. Live second-by-second time ("Time: 13:59:49") and calendar ("Fri. 26.02.2021") render smoothly on two clean LCD rows.
4. Pressing the Menu tactile key steps across Set Time, Set Date, and Alarm Threshold edit screens cleanly.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1143"></a>AVESH-PROJ-1143 — Custom-PCB NodeMCU ESP8266 4-Relay DIN-Mount Wi-Fi Appliance Hub

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** NodeMCU ESP8266, Custom Gold Carrier PCB, 4x 10A Songle Relays
- **Reference Page:** https://aveshtech.in/projects/custom-pcb-esp8266-4-relay-appliance-hub/ (DIY Kit ₹5,199 / Assembled ₹6,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU (Socketed Carrier) | Blynk / SinricPro / local HTTP host | 1 |
| Custom Etched Gold-Trace 4-Relay Integration Carrier PCB | Zero-jumper rigid clean board traces | 1 |
| 4x High-Isolation 10A 250VAC Relay Drivers + Flyback Diodes | Handles lights, fans, exhausts & pumps | 4 |
| 4x Heavy Screw Terminal Connectors + 5V Regulator Stage | Clean stripped-wire mains AC connections | 1 |
| Status LEDs + Boot-Safe Pulldown Resistors + Standoffs | Boot-glitch free GPIO relay latch guard | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi MCU (Socketed Carrier) | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Custom Etched Gold-Trace 4-Relay Integration Carrier PCB | 4-Ch Opto GPIO | `D0 (GPIO16), D3 (GPIO0), D4 (GPIO2), D5 (GPIO14)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| 4x High-Isolation 10A 250VAC Relay Drivers + Flyback Diodes | 1-Ch Opto GPIO | `D6 (GPIO12)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Status LEDs + Boot-Safe Pulldown Resistors + Standoffs | 1-Ch Opto GPIO | `D7 (GPIO13)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Regulated 5V DC feeds the onboard power plane supplying relay coils and dropping cleanly via NodeMCU AMS1117.
2. Hardware pulldowns keep boot-sensitive GPIOs clean during startup so connected bulbs never flash briefly on power recovery.
3. Wi-Fi commands over Blynk, MQTT, or mobile browser trigger NPN/opto driver stages cleanly onto each 10A Songle relay.
4. Individual corner PCB screw blocks clamp external appliance wires firmly without fragile DuPont headers.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1150"></a>AVESH-PROJ-1150 — Proximity-Sensing Automated Servo Lid & Timed Smart Pet Feeder Bowl

- **Controller:** Arduino Nano | **Difficulty:** Beginner | **Hardware Summary:** Arduino Nano, HC-SR04, High-Torque Lid Servo, Circular Bowl Enclosure
- **Reference Page:** https://aveshtech.in/projects/proximity-servo-lid-smart-pet-feeder/ (DIY Kit ₹4,899 / Assembled ₹5,798)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Controller + Stable Base Mount Board | Approach timer & anti-pinch closing MCU | 1 |
| Circular Hygienic Bowl Chassis + Hinged Rotary Cover | Keeps kibble fresh from ants & humidity | 1 |
| HC-SR04 Ultrasonic Approach Sensor Module | Spots pet approach within 25 cm gently | 1 |
| High-Torque Metal-Gear Servo + Hinge Arm Bracket | Smooth quiet lid opening without spook noise | 1 |
| 5V USB Power Lead + Battery Backup Harness | Cordless kitchen corner placement | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| HC-SR04 Ultrasonic Approach Sensor Module | TRIG / ECHO Pulse | `D4, D5 (PWM)` | 5V DC + GND | Use 60ms delay between pings to eliminate echo crosstalk inside tanks or narrow corridors. |
| High-Torque Metal-Gear Servo + Hinge Arm Bracket | 50 Hz PWM Signal | `D6 (PWM)` | 5V External (1–3A) | Separate high-current servo rail from MCU VIN and tie GND common to prevent brownout resets. |
| 5V USB Power Lead + Battery Backup Harness | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A low-noise ultrasonic burst scans gently across the 5 cm–30 cm approach arc right in front of the dish.
2. Debounced persistence filters ignore hurried footsteps walking past the bowl vs stopping to eat.
3. Verified pet proximity drives a soft-ramped servo curve lifting the circular hatch smoothly.
4. Ongoing ultrasonic echo checks keep the bowl open continuously for as long as the pet stays seated.

> **Bench Tip:** Feed servo power rails via a dedicated 5V buck/UBEC (1–3A+) with a 470µF–1000µF smoothing cap so simultaneous stall currents never brownout-reset the microcontroller.

---

## <a id="avesh-proj-1152"></a>AVESH-PROJ-1152 — Arduino Uno 4x4x4 (64-LED) Volumetric 3D LED Cube & Sequencer

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, Pre-Built 64x Blue 3D LED Matrix PCB, Ribbon Bus
- **Reference Page:** https://aveshtech.in/projects/arduino-4x4x4-volumetric-3d-led-cube/ (DIY Kit ₹6,249 / Assembled ₹7,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Pre-Soldered 4x4x4 (64-LED) Crystal Blue 3D Wireframe Matrix | Bench-jigged aligned cubic lattice | 1 |
| Arduino Uno R3 Controller + 16-Channel Bus Ribbon Cable | High-speed POV layer multiplexer MCU | 1 |
| 16x Current-Limiting Column Resistors + 4x NPN Layer Drivers | Protected bright ghost-free switching | 1 |
| Sturdy Copper-Clad Matrix Perfboard Base + USB Cable | Plug-and-play clean display pedestal | 1 |
| 20+ 3D Volumetric Animation Patterns Sketch Pack | Rain, spinning plane, helix & fireworks | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Sixteen vertical cathode columns connect through uniform current-limiting resistors onto Arduino port buses.
2. Four horizontal anode layer planes switch rapidly through high-gain NPN/MOSFET transistors.
3. Timer interrupts clear active planes briefly between layer transitions (blanking time) to prevent ghosting.
4. Persistence of vision tricks human retinas into seeing a stable glowing 64-voxel sculpture suspended in air.

> **Bench Tip:** Before final enclosure closure on Arduino Uno 4x4x4 (64-LED) Volumetric 3D LED Cube & Sequencer, verify common GND continuity across every power rail and log 5 minutes of serial telemetry to catch loose jumper contacts early.

---

## <a id="avesh-proj-1171"></a>AVESH-PROJ-1171 — Dual-Bulb AC Transformer & ESP8266 Wall-Panel Home Automation Rig

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** Wooden Demo Board, Dual AC LED Bulbs, Step-Down Transformer, LCD, ESP8266
- **Reference Page:** https://aveshtech.in/projects/dual-bulb-ac-panel-esp8266-automation/ (DIY Kit ₹5,799 / Assembled ₹6,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Labeled Wooden Demonstration Panel + Heavy AC Cord | Vertical / desktop ready wall switchboard rig | 1 |
| 2x E27/B22 AC LED Dome Bulbs + Panel Lamp Holders | Real high-brightness 230V load bulbs | 2 |
| 12V Step-Down Linear Transformer + Bridge + 7805 Stage | Built-in clean AC mains step-down PSU | 1 |
| NodeMCU / ESP8266 + Dual 10A Relays + 16x2 LCD | Shows Wi-Fi link & Load 1/2 ON-OFF state | 1 |
| Pre-Wired Smartphone Control App & Safety Fuse Block | Instant toggle switches right from phone UI | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| 12V Step-Down Linear Transformer + Bridge + 7805 Stage | AC/DC Isolated PSU | `5V / VIN + Common GND` | 230V AC → 5V DC Isolated | Keep high-voltage AC creepage >= 4 mm from low-voltage MCU traces; add inline fuse. |
| NodeMCU / ESP8266 + Dual 10A Relays + 16x2 LCD | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |

### Architecture & Signal Flow

1. Inline fused 230V AC mains feeds the onboard step-down transformer supplying clean isolated DC power to the board.
2. ESP8266 joins home Wi-Fi or hotspot immediately and displays local status and device IP right on the 16x2 LCD.
3. Tapping Lamp 1 or Lamp 2 inside the mobile control app triggers opto-isolated 10A relays in under 100ms.
4. Bright twin domestic AC ceiling bulbs illuminate cleanly alongside live LCD load indicators.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

## <a id="avesh-proj-1173"></a>AVESH-PROJ-1173 — Dual-Room 8-Channel Color Bulb Wi-Fi Smart Home Bench (Dual Phone Control)

- **Controller:** Dual NodeMCU ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** Dual NodeMCU ESP8266, 2x 4-Ch Relays, 8x E27 Bulbs, Dual Room UI
- **Reference Page:** https://aveshtech.in/projects/dual-room-8ch-smart-home-relay-bench/ (DIY Kit ₹8,599 / Assembled ₹9,498)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x NodeMCU ESP8266 Wi-Fi Boards (Room 1 + Room 2 Hubs) | Synchronized multi-room local Wi-Fi nodes | 2 |
| 2x 4-Channel 10A Opto-Isolated Relay Modules (8 Loads Total) | Independent 8-appliance mains switching | 2 |
| 8x Color/Warm E27 Bulbs + Dual 4-Way Wooden Lamp Racks | High-impact multi-room color load bank | 8 |
| PVC Electrical Distribution Box + Terminal Wiring Harness | Tidy room-to-room insulated cabling | 1 |
| Dual Android Control Apps / Multi-Room Web Interface | Independent phone control for Room 1 & Room 2 | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| 2x NodeMCU ESP8266 Wi-Fi Boards (Room 1 + Room 2 Hubs) | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2x 4-Channel 10A Opto-Isolated Relay Modules (8 Loads Total) | 4-Ch Opto GPIO | `D0 (GPIO16), D3 (GPIO0), D4 (GPIO2), D5 (GPIO14)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A neat PVC central distribution enclosure routes fused mains power safely to Room 1 and Room 2 4-channel relay racks.
2. Dual NodeMCU ESP8266 modules maintain independent synchronized state topics over local home Wi-Fi.
3. Up to eight colorful E27 lamps mount neatly inside twin 4-way hardwood tabletop racks for clear visibility.
4. Multiple phones run independent Room 1 and Room 2 app toggles updating bulb status instantaneously.

> **Bench Tip:** Isolate AC mains conductors with heat-shrink/enclosure barriers keeping >= 4 mm creepage from logic headers; clamp the CT coil strictly around Live (L) only during live kWh/wattage testing.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
