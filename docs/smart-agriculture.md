# Smart Agriculture & Environment — Hardware Architecture & Pinout Index (23 Projects)

> Open engineering reference compiled from bench-tested prototypes at the [Avesh Technologies](https://aveshtech.in/) Mohali / Chandigarh hardware lab. Updated: 2026-12-25.
> Browse full kits, downloadable schematics, and Viva notes at [https://aveshtech.in/projects/category/smart-agriculture-environment/](https://aveshtech.in/projects/category/smart-agriculture-environment/).

## Quick Navigation

| ID | Project | MCU | Difficulty | Reference |
| --- | --- | --- | --- | --- |
| `AVESH-PROJ-1016` | [IoT Automated Drip Irrigation System with Weather Forecast](#avesh-proj-1016) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-automated-drip-irrigation-weather-forecast/) |
| `AVESH-PROJ-1017` | [Smart Greenhouse Climate & Humidity Controller](#avesh-proj-1017) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-greenhouse-climate-humidity-controller/) |
| `AVESH-PROJ-1018` | [IoT Soil NPK, pH & EC Monitoring Station](#avesh-proj-1018) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/iot-soil-npk-ph-ec-monitoring-station/) |
| `AVESH-PROJ-1019` | [Solar-Powered LoRaWAN Weather Station for Farms](#avesh-proj-1019) | LoRa | Advanced | [Specs & Kit](https://aveshtech.in/projects/solar-powered-lorawan-weather-station-farms/) |
| `AVESH-PROJ-1020` | [Smart Hydroponics Nutrient & pH Automation System](#avesh-proj-1020) | ESP32 | Advanced | [Specs & Kit](https://aveshtech.in/projects/smart-hydroponics-nutrient-ph-automation/) |
| `AVESH-PROJ-1021` | [IoT Crop Storage & Cold Room Temperature Logger](#avesh-proj-1021) | ESP32 | Beginner | [Specs & Kit](https://aveshtech.in/projects/iot-crop-storage-cold-room-temperature-logger/) |
| `AVESH-PROJ-1022` | [Automated Solar Poultry Farm Temperature & Feeder System](#avesh-proj-1022) | Arduino | Intermediate | [Specs & Kit](https://aveshtech.in/projects/automated-solar-poultry-farm-temperature-feeder/) |
| `AVESH-PROJ-1023` | [IoT Smart Beehive Weight & Temperature Monitor](#avesh-proj-1023) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-smart-beehive-weight-temperature-monitor/) |
| `AVESH-PROJ-1024` | [Smart River & Pond Water Quality Monitor (pH, Turbidity, DO)](#avesh-proj-1024) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-river-pond-water-quality-monitor/) |
| `AVESH-PROJ-1025` | [IoT Ultrasonic Pest & Bird Repeller for Orchards](#avesh-proj-1025) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-ultrasonic-pest-bird-repeller-orchards/) |
| `AVESH-PROJ-1026` | [LoRa-Based Forest Fire Early Detection Node](#avesh-proj-1026) | LoRa | Advanced | [Specs & Kit](https://aveshtech.in/projects/lora-forest-fire-early-detection-node/) |
| `AVESH-PROJ-1027` | [Smart Rainwater Harvesting Tank Quality & Valve Controller](#avesh-proj-1027) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/smart-rainwater-harvesting-tank-quality-valve/) |
| `AVESH-PROJ-1028` | [IoT Livestock GPS Collar & Geofencing Tracker](#avesh-proj-1028) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/iot-livestock-gps-collar-geofencing-tracker/) |
| `AVESH-PROJ-1029` | [Smart Compost Bin Moisture & Methane Monitor](#avesh-proj-1029) | ESP8266 | Beginner | [Specs & Kit](https://aveshtech.in/projects/smart-compost-bin-moisture-methane-monitor/) |
| `AVESH-PROJ-1030` | [Leaf Wetness & Orchard Disease Prediction Node](#avesh-proj-1030) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/leaf-wetness-orchard-disease-prediction-node/) |
| `AVESH-PROJ-1108` | [ESP-NOW Dual-Node Microclimate Sensor Mesh & Live Dashboard](#avesh-proj-1108) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp-now-dual-node-weather-telemetry-hub/) |
| `AVESH-PROJ-1119` | [Arduino Uno Relay-Driven Submersible Soil Moisture Irrigation Kit](#avesh-proj-1119) | Arduino Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/arduino-relay-soil-moisture-irrigation-rig/) |
| `AVESH-PROJ-1127` | [Telemetry LCD Potted-Plant Automated Drip Irrigation Station](#avesh-proj-1127) | Arduino Nano | Beginner | [Specs & Kit](https://aveshtech.in/projects/lcd-telemetry-potted-plant-irrigation-station/) |
| `AVESH-PROJ-1165` | [Dual NodeMCU ESP8266 4-Zone Farm Soil Moisture & Microclimate Grid](#avesh-proj-1165) | ESP8266 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp8266-4-zone-soil-moisture-climate-grid/) |
| `AVESH-PROJ-1166` | [ESP32 Color TFT Desktop Barometric Weather Station (Temp, RH, hPa)](#avesh-proj-1166) | ESP32 | Intermediate | [Specs & Kit](https://aveshtech.in/projects/esp32-tft-desktop-barometric-weather-station/) |
| `AVESH-PROJ-1167` | [Autonomous Agri-Rover with Onboard Reservoir Tank & Field Spray Pump](#avesh-proj-1167) | Arduino Uno | Intermediate | [Specs & Kit](https://aveshtech.in/projects/autonomous-agri-rover-liquid-spray-pump/) |
| `AVESH-PROJ-1169` | [Self-Contained Transparent Water-Reservoir Automated Plant Care Unit](#avesh-proj-1169) | Arduino Nano / Uno | Beginner | [Specs & Kit](https://aveshtech.in/projects/reservoir-automated-plant-care-system/) |
| `AVESH-PROJ-1172` | [Desktop Automated Greenhouse Enclosure with Dual Fans & Mist Control](#avesh-proj-1172) | ESP32 / Arduino + BLE/Wi-Fi | Intermediate | [Specs & Kit](https://aveshtech.in/projects/desktop-smart-greenhouse-fans-mist-app/) |

---

## <a id="avesh-proj-1016"></a>AVESH-PROJ-1016 — IoT Automated Drip Irrigation System with Weather Forecast

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Capacitive Soil Array, 12V Solenoid Valve, Rain API
- **Reference Page:** https://aveshtech.in/projects/iot-automated-drip-irrigation-weather-forecast/ (DIY Kit ₹5,249 / Assembled ₹6,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Dev Board + External IP65 Sensor Terminal | Weather API + dual-zone moisture PID | 1 |
| 2x Heavy Capacitive Soil Moisture Probes (Weatherproofed) | Root-zone depth soil tension reading | 2 |
| 1/2" 12V Normally-Closed Brass Solenoid Irrigation Valve | Automated main line drip valve actuation | 1 |
| YF-S201 Water Flow Sensor + DHT22 + 12V 2A PSU + Opto Relay | Logs exact liters applied per irrigation cycle | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Dev Board + External IP65 Sensor Terminal | Analog Voltage | `GPIO34 (ADC1_CH6)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 2x Heavy Capacitive Soil Moisture Probes (Weatherproofed) | Analog Voltage | `GPIO35 (ADC1_CH7)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 1/2" 12V Normally-Closed Brass Solenoid Irrigation Valve | Relay / MOSFET Switched | `Via Relay COM/NO` | 12V 2A Inductive Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| YF-S201 Water Flow Sensor + DHT22 + 12V 2A PSU + Opto Relay | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Dual epoxy-sealed capacitive probes buried at root depth capture spatially averaged moisture levels free of salt drift.
2. At scheduled dawn or evening evaluation windows, ESP32 pulls local 6-hour precipitation forecasts over HTTPS JSON APIs.
3. If root zone drops below crop threshold AND zero rain is forecasted, a 12V relay energizes the brass solenoid drip valve.
4. YF-S201 Hall-effect flow pulses track actual cumulative liters delivered so valve malfunction or dry pipe runs raise instant faults.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1017"></a>AVESH-PROJ-1017 — Smart Greenhouse Climate & Humidity Controller

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, SHT31 / DHT22, 4-Ch Relay, Ultrasonic Mist, Fan
- **Reference Page:** https://aveshtech.in/projects/smart-greenhouse-climate-humidity-controller/ (DIY Kit ₹5,449 / Assembled ₹6,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller | Computes Vapor Pressure Deficit (VPD) live | 1 |
| SHT31 / DHT22 Precision Climate Probe (Sintered Dust Cap) | Survives 95% polyhouse condensation | 1 |
| 4-Channel Opto-Isolated Relay Board (Fan / Mister / Grow LED) | Hysteresis dead-band actuator switching | 1 |
| Ultrasonic 5V Mist Atomizer + 12V Axial Exhaust Fan + LDR | Complete tabletop polyhouse demo actuators | 1 |
| 20x4 I2C LCD Local Panel + 12V 2A Power Supply | Full farm climate monitor inside enclosure | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| SHT31 / DHT22 Precision Climate Probe (Sintered Dust Cap) | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| 4-Channel Opto-Isolated Relay Board (Fan / Mister / Grow LED) | 4-Ch Opto GPIO | `GPIO25, GPIO26, GPIO27, GPIO14` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Ultrasonic 5V Mist Atomizer + 12V Axial Exhaust Fan + LDR | TRIG / ECHO Pulse | `GPIO13, GPIO4` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| 20x4 I2C LCD Local Panel + 12V 2A Power Supply | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A sintered PTFE-capped digital climate sensor prevents water condensation damage while capturing temperature and %RH every 2 seconds.
2. ESP32 calculates exact Saturation Vapor Pressure and live VPD (kPa) tailored to crop vegetative vs flowering growth profiles.
3. Dead-band hysteresis logic switches Relay 1 (Exhaust Fan) and Relay 2 (Misting Humidifier) smoothly without rapid chattering.
4. Ambient lux tracking toggles supplementary grow-LED panels automatically when daylight falls short of daily integral hours.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1018"></a>AVESH-PROJ-1018 — IoT Soil NPK, pH & EC Monitoring Station

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, Industrial RS485 7-in-1 Soil NPK/pH/EC Probe, MAX485
- **Reference Page:** https://aveshtech.in/projects/iot-soil-npk-ph-ec-monitoring-station/ (DIY Kit ₹11,199 / Assembled ₹12,098)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller Board | Modbus RTU master + fertilizer advisory UI | 1 |
| Industrial RS485 5-Pin Soil NPK, pH, EC, Moisture & Temp Probe | Epoxy waterproof stainless-steel prong sensor | 1 |
| MAX485 TTL-to-RS485 Half-Duplex Transceiver + Step-Up Rail | Clean 12V excitation + differential RS485 bus | 1 |
| 1.3" OLED Local Field Display + 18650 Battery Pack + BMS | Handheld or field-post portable operation | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Controller Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Industrial RS485 5-Pin Soil NPK, pH, EC, Moisture & Temp Probe | UART → RS485 Diff | `GPIO16 (RX2), GPIO17 (TX2) + DE/RE GPIO25` | 5V DC + GND (A/B Pair) | Add 120Ω termination resistor across A–B differential pair on long industrial runs. |
| MAX485 TTL-to-RS485 Half-Duplex Transceiver + Step-Up Rail | UART → RS485 Diff | `GPIO32 (RX1), GPIO33 (TX1) + DE/RE GPIO26` | 5V DC + GND (A/B Pair) | Add 120Ω termination resistor across A–B differential pair on long industrial runs. |
| 1.3" OLED Local Field Display + 18650 Battery Pack + BMS | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Internal boost conversion supplies noise-free 12V DC sensor excitation while driving ESP32 logic at 3.3V.
2. MAX485 hardware DE/RE pin timing sends standardized 8-byte Modbus RTU CRC-16 query frames cleanly along shielded RS485 twisted pairs.
3. The submersible epoxy probe returns multi-register 16-bit integer payloads covering N, P, K, pH (x0.1), EC (uS/cm), Temp, and Moisture.
4. Firmware validates CRC checksums to eliminate line noise before plotting clear fertilizer deficit guides on the crisp OLED screen.

> **Bench Tip:** Calibrate probes with a two-point baseline in firmware (dry-air vs submerged reference solution) and coat exposed top PCB edges in conformal lacquer to prevent condensation drift.

---

## <a id="avesh-proj-1019"></a>AVESH-PROJ-1019 — Solar-Powered LoRaWAN Weather Station for Farms

- **Controller:** LoRa | **Difficulty:** Advanced | **Hardware Summary:** ESP32, SX1278 433MHz LoRa, BME280, Solar Panel, Anemometer
- **Reference Page:** https://aveshtech.in/projects/solar-powered-lorawan-weather-station-farms/ (DIY Kit ₹7,999 / Assembled ₹8,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x ESP32 Dev Boards (Remote Field TX + Base Gateway RX) | Full end-to-end tested 2-node RF link | 2 |
| 2x SX1278 Ra-02 433MHz / 868MHz LoRa Modules + Spring/IPEX Antennas | Long-range 2–5 km farm radio telemetry | 2 |
| BME280 Pressure/Temp/Hum + UV/Lux + Optical Rain Gauge Sensor | Multi-variable agricultural microclimate sensing | 1 |
| 6V 5W Polycrystalline Solar Panel + CN3791 MPPT Charger + 18650 | Self-sustaining off-grid solar harvest | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| LoRa | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 2x SX1278 Ra-02 433MHz / 868MHz LoRa Modules + Spring/IPEX Ant | SPI (433/868MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); NSS/CS: GPIO5` | 3.3V Regulated + GND | Never power on TX mode without the matched spring/whip antenna attached. |
| BME280 Pressure/Temp/Hum + UV/Lux + Optical Rain Gauge Sensor | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| 6V 5W Polycrystalline Solar Panel + CN3791 MPPT Charger + 1865 | PV Charging Input | `Vin → Charge Reg / Panel` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 6V 5W solar panel feeds a dedicated CN3791 solar charger maintaining a high-capacity 18650 cell comfortably year-round.
2. Every 10 minutes, the field ESP32 wakes, powers sensors cleanly via MOSFET high-side switching, and captures BME280/UV/Rain readings.
3. Payload packets serialize compact binary telemetry encrypted with CRC and transmit via SX1278 LoRa modulation (SF9/BW125kHz).
4. The indoor base ESP32+LoRa Gateway receives RF packets miles away, logs RSSI/SNR link quality, and mirrors metrics onto Wi-Fi dashboards.

> **Bench Tip:** Never transmit on the SX1278 LoRa module without the matched antenna screwed on; verify matching frequency (433 vs 868 MHz) and sync word on both TX/RX nodes.

---

## <a id="avesh-proj-1020"></a>AVESH-PROJ-1020 — Smart Hydroponics Nutrient & pH Automation System

- **Controller:** ESP32 | **Difficulty:** Advanced | **Hardware Summary:** ESP32, TDS/EC Probe, pH Electrode, Dual Peristaltic Dosing Pumps
- **Reference Page:** https://aveshtech.in/projects/smart-hydroponics-nutrient-ph-automation/ (DIY Kit ₹7,799 / Assembled ₹8,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller Board + ADS1115 16-Bit Precision ADC | Eliminates noisy ESP32 ADC drift on pH millivolts | 1 |
| BNC Analog Industrial pH Electrode + Interface Amplifier + Buffers | Measures nutrient acidity 0–14 pH cleanly | 1 |
| Waterproof TDS / EC Probe + DS18B20 Solution Temp Compensation | Nutrient PPM auto-compensated for solution heat | 1 |
| 2x 12V Peristaltic Dosing Pumps + MOSFET Drivers + 12V 2A PSU | Automated pH-Down & A/B nutrient dosing shots | 2 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Controller Board + ADS1115 16-Bit Precision ADC | I2C 16-bit ADC (0x48) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Set PGA gain (±4.096V default) matching sensor full-scale output; never exceed VDD+0.3V. |
| Waterproof TDS / EC Probe + DS18B20 Solution Temp Compensation | 1-Wire Digital | `GPIO25` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| 2x 12V Peristaltic Dosing Pumps + MOSFET Drivers + 12V 2A PSU | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A shielded DS18B20 thermistor reads tank water temperature to dynamically compensate both pH slope and electrical conductivity.
2. The ADS1115 16-bit I2C ADC samples voltage cleanly from the BNC pH preamp and TDS board free of microcontroller switching ripple.
3. If pH creeps above 6.5 (common in hard Indian tap water), Pump 1 injects a micro-dose of pH-Down acid solution safely.
4. If nutrient TDS drops below your vegetative target (e.g., 850 ppm), Pump 2 injects calibrated nutrient concentrate followed by a 10-minute mix lock.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1021"></a>AVESH-PROJ-1021 — IoT Crop Storage & Cold Room Temperature Logger

- **Controller:** ESP32 | **Difficulty:** Beginner | **Hardware Summary:** ESP32, Dual DS18B20 Stainless Probes, SD Card, RTC, OLED
- **Reference Page:** https://aveshtech.in/projects/iot-crop-storage-cold-room-temperature-logger/ (DIY Kit ₹4,249 / Assembled ₹5,148)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Board | NTP time + cloud CSV upload + alert trigger | 1 |
| 2x DS18B20 Waterproof Stainless Steel Probes (2m) | Monitors both core evaporator & storage air | 2 |
| MicroSD Card SPI Logger Module + DS3231 Precision RTC | Fail-safe offline CSV recording across outages | 1 |
| Door Reed Switch + 0.96" OLED + 95dB Alarm + Battery Backup | Door-left-open warning + 4hr outage reserve | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2x DS18B20 Waterproof Stainless Steel Probes (2m) | 1-Wire Digital | `GPIO25` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| MicroSD Card SPI Logger Module + DS3231 Precision RTC | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify CR2032 coin cell voltage (>= 2.9V) so time persists across power cuts. |
| Door Reed Switch + 0.96" OLED + 95dB Alarm + Battery Backup | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Two calibrated stainless-steel DS18B20 probes query precise -55C to +125C temperatures cleanly over a single 3-wire bus.
2. Every 60 seconds, the ESP32 stamps each sample with accurate DS3231 hardware RTC time and appends a clean CSV line onto MicroSD.
3. Simultaneously, readings stream over Wi-Fi to live dashboards showing 24-hour thermal stability and door-open duration.
4. If freezer door reed switches remain open past 240 seconds, a local siren alerts dock staff immediately to prevent warm air ingress.

> **Bench Tip:** Keep digital temperature sensors away from warm linear regulators or ESP32 RF cans to avoid +2°C to +4°C self-heating offsets; poll DHT modules no faster than every 2 seconds.

---

## <a id="avesh-proj-1022"></a>AVESH-PROJ-1022 — Automated Solar Poultry Farm Temperature & Feeder System

- **Controller:** Arduino | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Mega 2560, DHT22, 4-Ch Relay, MQ135 Ammonia, Servo, GSM
- **Reference Page:** https://aveshtech.in/projects/automated-solar-poultry-farm-temperature-feeder/ (DIY Kit ₹6,999 / Assembled ₹7,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Mega 2560 R3 Development Board + USB Cable | Rich I/O for brooder heaters, fans & GSM | 1 |
| SIM800L GSM Cellular SMS Module + Helical Antenna | Rural shed alerts without farm Wi-Fi | 1 |
| DHT22 Temperature Sensor + MQ-135 Ammonia Litter Monitor | Tracks heat stress + toxic shed ammonia PPM | 1 |
| 4-Channel Opto Relay + Feeder Servo + 16x2 I2C LCD + Solar Reg | Switches brooder bulb, cooling fan & feed gate | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Mega 2560 R3 Development Board + USB Cable | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| SIM800L GSM Cellular SMS Module + Helical Antenna | UART (9600 bps AT) | `D2 (SoftRX), D3 (SoftTX)` | 4.0V–4.2V 2A Peak | Requires >= 2A burst current during GPRS/SMS registration; never feed from MCU 3.3V pin. |
| DHT22 Temperature Sensor + MQ-135 Ammonia Litter Monitor | Single-Bus Digital | `D4` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| 4-Channel Opto Relay + Feeder Servo + 16x2 I2C LCD + Solar Reg | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A regulated 4.1V buck converter powers the SIM800L GSM module safely during peak 2A rural cellular transmit bursts.
2. The Arduino Mega polls shed canopy DHT22 temperature/humidity and MQ-135 litter ammonia levels every 5 seconds.
3. Relay 1 triggers brooder warmers when chilly nights dip below flock age temperature curves; Relay 2 runs exhaust cooling above 31C.
4. Ammonia alerts override static cooling timers to purge hazardous air cleanly while displaying current flock metrics on a 16x2 LCD.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1023"></a>AVESH-PROJ-1023 — IoT Smart Beehive Weight & Temperature Monitor

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, 4x 50kg Load Cells, HX711, DS18B20, Sound Sensor
- **Reference Page:** https://aveshtech.in/projects/iot-smart-beehive-weight-temperature-monitor/ (DIY Kit ₹4,999 / Assembled ₹5,898)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + Deep Sleep MCU | Low-power hive burst telemetry | 1 |
| 4x 50kg Half-Bridge Load Cells + HX711 Combinator Scale ADC | 200kg weatherproof under-hive weight frame | 1 |
| DS18B20 Brood Probe + Electret Sound Frequency Mic | Measures 35C brood health + pre-swarm buzz | 1 |
| 18650 Battery Holder + Micro Solar Panel + Tilt Tamper Guard | Detects honey theft or wind topple immediately | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi + Deep Sleep MCU | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 4x 50kg Half-Bridge Load Cells + HX711 Combinator Scale ADC | 2-Wire Serial (DT/SCK) | `GPIO25, GPIO26` | 5V DC + GND | Shield E+/E-/A+/A- bridge leads from motor noise; tare zero and calibrate with a known gram mass. |
| DS18B20 Brood Probe + Electret Sound Frequency Mic | 1-Wire Digital | `GPIO27` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| 18650 Battery Holder + Micro Solar Panel + Tilt Tamper Guard | PV Charging Input | `Vin → Charge Reg / Panel` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Four 50kg Wheatstone half-bridge strain gauges wire inside a full-bridge HX711 24-bit ADC supporting up to 200kg beehive boxes.
2. Software temperature-slope calibration compensates morning-to-afternoon steel creep shifts for true gram-level honey gain curves.
3. A sleek DS18B20 wire slips cleanly between frames to report central brood warmth without disturbing honeybees.
4. A MEMS/electret sound channel captures 200Hz–500Hz acoustic wing-beat shifts predictive of colony queenlessness or imminent swarming.

> **Bench Tip:** Keep HX711 four-wire bridge leads short and twisted; tare zero at idle and verify linearity with two known calibration weights (e.g., 100g & 500g) before saving the scale factor.

---

## <a id="avesh-proj-1024"></a>AVESH-PROJ-1024 — Smart River & Pond Water Quality Monitor (pH, Turbidity, DO)

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Turbidity Probe, BNC pH Sensor, TDS, DS18B20 Temp
- **Reference Page:** https://aveshtech.in/projects/smart-river-pond-water-quality-monitor/ (DIY Kit ₹7,149 / Assembled ₹8,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Board + ADS1115 ADC Converter | Clean multi-probe analog isolation | 1 |
| Industrial BNC pH Sensor + Amplifier Module + Buffers | Tracks pond pH 0–14 for fish survival | 1 |
| Optical Turbidity Suspended Solids Sensor + TDS Sensor | Detects silt runoff, algae & dissolved ions | 1 |
| DS18B20 Waterproof Temp Probe + Aerator Pump Relay + Buoy Box | Estimates Dissolved Oxygen saturation & controls aerator | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit v1 Wi-Fi Board + ADS1115 ADC Converter | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Industrial BNC pH Sensor + Amplifier Module + Buffers | Analog Voltage | `GPIO34 (ADC1_CH6)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Optical Turbidity Suspended Solids Sensor + TDS Sensor | Analog Voltage | `GPIO35 (ADC1_CH7)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| DS18B20 Waterproof Temp Probe + Aerator Pump Relay + Buoy Box | 1-Wire Digital | `GPIO25` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Isolated voltage regulation prevents ground-loop electrochemical noise between submerged pH glass bulbs and TDS conductivity pins.
2. An optical infrared turbidity probe measures forward light scattering in NTU to catch muddy runoff or dense plankton blooms.
3. DS18B20 temperature captures surface thermal peaks used alongside time-of-day to warn of pre-dawn dissolved oxygen depletion risk.
4. A 16-bit ADS1115 ADC stabilizes pH and turbidity signals cleanly for publication over ESP32 Wi-Fi or local OLED field checks.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1025"></a>AVESH-PROJ-1025 — IoT Ultrasonic Pest & Bird Repeller for Orchards

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Dual PIR Radar, High-SPL Ultrasonic Transducer, Solar
- **Reference Page:** https://aveshtech.in/projects/iot-ultrasonic-pest-bird-repeller-orchards/ (DIY Kit ₹5,299 / Assembled ₹6,198)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi MCU Controller + MOSFET Amplifier Stage | Sweeps variable ultrasonic & deterrent bursts | 1 |
| High-SPL Piezoelectric Horn Tweeter + 40kHz Ultrasonic Array | 110dB non-habituating swept frequencies | 2 |
| 2x Wide-Angle HC-SR501 PIR Motion Detectors + Strobe LED | Day/night selective pest trigger logic | 1 |
| 6V 5W Solar Panel + 18650 Battery Pack + Weatherproof Dome | All-weather orchard mast deployment | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi MCU Controller + MOSFET Amplifier Stage | TRIG / ECHO Pulse | `GPIO25, GPIO26` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| High-SPL Piezoelectric Horn Tweeter + 40kHz Ultrasonic Array | TRIG / ECHO Pulse | `GPIO27, GPIO14` | 5V DC + GND | Place 1kΩ/2kΩ divider on 5V ECHO pin to protect 3.3V GPIO input. |
| 2x Wide-Angle HC-SR501 PIR Motion Detectors + Strobe LED | Digital GPIO | `GPIO13` | 3.3V / 5V + GND | Allow 30–60s thermal settling after boot; tune sensitivity/delay pots conservatively. |
| 6V 5W Solar Panel + 18650 Battery Pack + Weatherproof Dome | PV Charging Input | `Vin → Charge Reg / Panel` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A 5W solar module continuously tops up an internal Li-Ion bank powering motion detectors cleanly 24 hours a day.
2. Dual angled PIR detectors eliminate single-sensor wind/leaf false triggers across orchard boundaries.
3. Upon confirmed motion, ESP32 LEDC hardware PWM sweeps randomized non-repeating patterns across 18–45kHz through a H-bridge/MOSFET boost stage.
4. An integrated LDR shifts mode smoothly between avian/squirrel daytime sweeps and nocturnal wild boar/rodent strobe+ultrasonic patterns.

> **Bench Tip:** On 3.3V MCUs (ESP32/ESP8266/Pi), drop the ultrasonic ECHO pulse through a 1kΩ/2kΩ voltage divider; insert >= 60ms between pings to avoid ghost echoes inside tanks or tubes.

---

## <a id="avesh-proj-1026"></a>AVESH-PROJ-1026 — LoRa-Based Forest Fire Early Detection Node

- **Controller:** LoRa | **Difficulty:** Advanced | **Hardware Summary:** ESP32, SX1278 LoRa, IR Flame Sensor, MQ-2 Smoke, BME280, Solar
- **Reference Page:** https://aveshtech.in/projects/lora-forest-fire-early-detection-node/ (DIY Kit ₹7,449 / Assembled ₹8,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| 2x ESP32 Controllers + 2x SX1278 LoRa Radio Nodes w/ Antennas | Long-range tree-canopy hop link (Node + Base) | 2 |
| Dual IR Spectrum (760–1100nm) Flame Sensor + MQ-2 Smoke | Sensor fusion eliminates sunlight false alarms | 1 |
| BME280 Canopy Temp & Humidity Probe + GPS/ID Payload | Computes sudden heat + zero-humidity fire spikes | 1 |
| 6V Solar Panel + Li-Ion Battery Pack + Pole Clamp Bracket | Maintenance-free hillside deployment | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| LoRa | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 2x ESP32 Controllers + 2x SX1278 LoRa Radio Nodes w/ Antennas | SPI (433/868MHz) | `GPIO18 (SCK), GPIO19 (MISO), GPIO23 (MOSI); NSS/CS: GPIO5` | 3.3V Regulated + GND | Never power on TX mode without the matched spring/whip antenna attached. |
| Dual IR Spectrum (760–1100nm) Flame Sensor + MQ-2 Smoke | Analog Gas Output | `GPIO34 (ADC1_CH6)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| BME280 Canopy Temp & Humidity Probe + GPS/ID Payload | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| 6V Solar Panel + Li-Ion Battery Pack + Pole Clamp Bracket | PV Charging Input | `Vin → Charge Reg / Panel` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A hillside node sleeps quietly on solar Li-Ion power, sampling canopy BME280 temperature/humidity and MQ-2 smoke briefly every 30 seconds.
2. Sunlight rejection filters compare rapid 3–15Hz flame flicker waveforms on the 760–1100nm IR photodiode against ambient IR intensity.
3. When two independent criteria correlate (e.g., smoke rise + temperature surge OR IR flicker + heat slope), an emergency state latches immediately.
4. GPS location tag, Node ID, and temperature jump serialize into LoRa Spread-Factor-11 emergency packets retried until ACK from base.

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1027"></a>AVESH-PROJ-1027 — Smart Rainwater Harvesting Tank Quality & Valve Controller

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** NodeMCU ESP8266, Rain Sensor, Turbidity Sensor, 12V Motorized Valve
- **Reference Page:** https://aveshtech.in/projects/smart-rainwater-harvesting-tank-quality-valve/ (DIY Kit ₹5,049 / Assembled ₹5,948)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Controller Board | Manages First-Flush diversion + tank capacity logs | 1 |
| Gold-Plated Rain Drop Detector + Optical Roof Runoff Turbidity Probe | Diverts dirty dusty initial roof wash | 1 |
| 1/2" 12V Solenoid / Motorized 2-Way Diverter Valve + Relay | Automates clean vs drain path routing | 1 |
| Ultrasonic Level Sensor + OLED + 12V 2A Power Supply | Logs total rainwater liters harvested per season | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Controller Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Gold-Plated Rain Drop Detector + Optical Roof Runoff Turbidity | Analog Voltage | `A0 (10-bit 0–3.3V divider)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 1/2" 12V Solenoid / Motorized 2-Way Diverter Valve + Relay | 1-Ch Opto GPIO | `D0 (GPIO16)` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Ultrasonic Level Sensor + OLED + 12V 2A Power Supply | Power Rail | `5V / VIN + Common GND` | 12V DC Rail | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A heated/gold-plated rooftop rainfall pad triggers an instant interrupt wakeup on the NodeMCU when rain starts falling.
2. By default fail-safe, initial roof wash bypasses cleanly out the storm drain to avoid contaminating the clean sump.
3. An inline optical turbidity sensor monitors runoff clarity downpipe until particulate load falls below clean threshold.
4. Upon clearing turbidity + minimum flush timer, the 12V diverter relay directs clean rainwater safely into the main underground tank.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1028"></a>AVESH-PROJ-1028 — IoT Livestock GPS Collar & Geofencing Tracker

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, NEO-6M GPS, SIM800L GSM, MPU6050 Activity, Collar Case
- **Reference Page:** https://aveshtech.in/projects/iot-livestock-gps-collar-geofencing-tracker/ (DIY Kit ₹5,749 / Assembled ₹6,648)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Controller + MPU6050 Activity Accelerometer | Tracks grazing vs lying/distress motion | 1 |
| u-blox NEO-6M GPS Receiver + High-Gain Ceramic Antenna | Precision Haversine perimeter calculation | 1 |
| SIM800L Quad-Band GSM/GPRS Modem + 4V 2A Buck Converter | Sends Google Maps SMS pin outside pasture fence | 1 |
| 2600mAh 18650 Cell + USB Charger + Tough PETG Collar Housing | Rugged water-resistant pasture housing | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Controller + MPU6050 Activity Accelerometer | I2C (0x68 / 0x69) | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Keep board stationary for 2s during startup gyro-bias offset calibration. |
| u-blox NEO-6M GPS Receiver + High-Gain Ceramic Antenna | UART (9600 NMEA) | `GPIO16 (RX2), GPIO17 (TX2)` | 3.3V / 5V + GND | Keep ceramic patch antenna facing sky away from high-frequency buck inductors for 3D lock. |
| SIM800L Quad-Band GSM/GPRS Modem + 4V 2A Buck Converter | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |
| 2600mAh 18650 Cell + USB Charger + Tough PETG Collar Housing | Power Rail | `5V / VIN + Common GND` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A high-sensitivity ceramic GPS antenna acquires 4+ satellites outdoors cleanly within 35 seconds of cold start.
2. ESP32 computes real-time geodesic Haversine meters between live Lat/Lon and the stored pasture center coordinates.
3. An integrated MPU6050 tracks hourly head-step cadence to alert herd owners if an animal collapses or stays immobile over 45 minutes.
4. Crossing the virtual boundary triggers SIM800L GSM SMS transmission with a clickable `maps.google.com/?q=lat,lon` rescue link.

> **Bench Tip:** SIM800L/GSM modules pull up to 2A burst current during network registration: supply 4.0–4.2V from a dedicated buck converter + 1000µF low-ESR cap and verify an active 2G/4G SIM with balance.

---

## <a id="avesh-proj-1029"></a>AVESH-PROJ-1029 — Smart Compost Bin Moisture & Methane Monitor

- **Controller:** ESP8266 | **Difficulty:** Beginner | **Hardware Summary:** ESP8266, MQ-4 Methane Gas, Stainless Temp Probe, Soil Moisture
- **Reference Page:** https://aveshtech.in/projects/smart-compost-bin-moisture-methane-monitor/ (DIY Kit ₹3,949 / Assembled ₹4,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Telemetry MCU | Logs thermophilic core heat + aeration alerts | 1 |
| MQ-4 Methane (CH4) Gas Sensor Module | Flags oxygen-starved anaerobic rot early | 1 |
| DS18B20 Stainless Core Temp Probe + Long Capacitive Soil Probe | Tracks 55C pathogen kill & 50% moisture sweet spot | 1 |
| 0.96" I2C OLED Lid Gauge + Buzzer + 5V Supply | Shows "Turn Bin / Add Browns / Healthy" prompts | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Telemetry MCU | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| MQ-4 Methane (CH4) Gas Sensor Module | Analog Gas Output | `A0 (10-bit 0–3.3V divider)` | 5V Heater Rail (150mA) | Heater requires 5V; scale AO with 1kΩ/2kΩ divider so peak stays <= 3.3V on ADC. |
| DS18B20 Stainless Core Temp Probe + Long Capacitive Soil Probe | 1-Wire Digital | `D0 (GPIO16)` | 3.3V / 5V + GND | Fit 4.7kΩ pull-up resistor between DQ and VCC. |
| 0.96" I2C OLED Lid Gauge + Buzzer + 5V Supply | I2C (0x3C) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A long-stemmed DS18B20 stainless probe plunges directly into the compost core center to track microbial heat curves.
2. A sealed capacitive probe continuously tracks pile wetness to keep hydration inside the optimal 45%–60% sponge zone.
3. Inside the lid headspace, an MQ-4 sensor monitors methane gas accumulation caused by compacted anaerobic wet pockets.
4. Decision logic translates raw sensor trends into clear plain-English status prompts ("Core Active 54C", "Too Wet – Add Dry Leaves", "Turn Bin Now").

> **Bench Tip:** MQ-series gas sensors require a 3–5 minute heater preheat (and 24h initial burn-in) before locking the clean-air baseline R0; power the heater from a solid 5V rail, never a sagging USB hub.

---

## <a id="avesh-proj-1030"></a>AVESH-PROJ-1030 — Leaf Wetness & Orchard Disease Prediction Node

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32, Capacitive Leaf Wetness Plate, DHT22, Solar Pack
- **Reference Page:** https://aveshtech.in/projects/leaf-wetness-orchard-disease-prediction-node/ (DIY Kit ₹4,949 / Assembled ₹5,848)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 Wi-Fi Controller + Buzzer Alert Node | Computes Mills Apple/Grape fungal risk index | 1 |
| PCB Dielectric Capacitive Leaf Wetness Sensor Plate | Mimics leaf thermal mass & dew condensation | 1 |
| DHT22 Precision Canopy Temp & Relative Humidity Sensor | Captures exact temperature during wet hours | 1 |
| 5W Mini Solar Panel + 18650 Holder + Canopy Mounting Arm | Self-powered hanging beneath orchard leaves | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| ESP32 Wi-Fi Controller + Buzzer Alert Node | Digital / PWM Tone | `GPIO25` | 5V / 3.3V + GND | Use active-high transistor driver for >30mA magnetic buzzers or 12V sirens. |
| DHT22 Precision Canopy Temp & Relative Humidity Sensor | Single-Bus Digital | `GPIO26` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| 5W Mini Solar Panel + 18650 Holder + Canopy Mounting Arm | PV Charging Input | `Vin → Charge Reg / Panel` | 3.7V–7.4V Battery Pack | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A matte-green angled dielectric capacitive plate simulates real leaf heat radiation so evening dew condenses identically onto the sensor.
2. ESP32 samples plate capacitance and canopy DHT22 air temperature every 15 minutes while deep-sleeping cleanly on solar battery.
3. An embedded state counter tracks continuous consecutive Hours of Leaf Wetness (`LWD`) alongside running mean wet temperature.
4. Real-time Mills Table lookup matrices map Wetness Hours x Mean Temp directly into Low, Moderate, or High spore infection warnings.

> **Bench Tip:** Keep digital temperature sensors away from warm linear regulators or ESP32 RF cans to avoid +2°C to +4°C self-heating offsets; poll DHT modules no faster than every 2 seconds.

---

## <a id="avesh-proj-1108"></a>AVESH-PROJ-1108 — ESP-NOW Dual-Node Microclimate Sensor Mesh & Live Dashboard

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** Dual NodeMCU ESP8266, 2x DHT11, 2x 0.96" OLED, Receiver
- **Reference Page:** https://aveshtech.in/projects/esp-now-dual-node-weather-telemetry-hub/ (DIY Kit ₹5,149 / Assembled ₹6,048)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Boards (Tx Mesh Nodes + Rx Gateway) | Router-free ESP-NOW peer protocol nodes | 3 |
| 0.96-Inch I2C OLED Displays (Local Node Readouts) | On-board real-time temperature/humidity display | 2 |
| DHT11 Calibrated Digital Temperature & Humidity Sensors | Dual-zone environmental sensing probes | 2 |
| Dual Soldered Perfboard Shields + 5V USB Power Leads | Ruggedized field transmitter boards | 2 |
| Gateway Smartphone Dashboard Web UI & MAC Config Pack | Local mobile monitor displaying Board 1 & 2 | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| NodeMCU ESP8266 Wi-Fi Boards (Tx Mesh Nodes + Rx Gateway) | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 0.96-Inch I2C OLED Displays (Local Node Readouts) | I2C (0x3C) | `D2/GPIO4 (SDA), D1/GPIO5 (SCL)` | 3.3V / 5V + GND | Shares I2C bus safely; verify address 0x3C vs 0x3D on I2C scanner before flashing. |
| DHT11 Calibrated Digital Temperature & Humidity Sensors | Single-Bus Digital | `D0 (GPIO16)` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Transmitter Node #1 and Node #2 sample DHT11 temperature and relative humidity cycles every 2 seconds.
2. Local values render immediately on each board’s I2C OLED screen for instant walkthrough checks.
3. Firmware packs node ID, temperature, and humidity into an encrypted ESP-NOW broadcast payload.
4. The gateway ESP8266 catches frames from both MAC addresses asynchronously and refreshes an interactive web dashboard.

> **Bench Tip:** Keep digital temperature sensors away from warm linear regulators or ESP32 RF cans to avoid +2°C to +4°C self-heating offsets; poll DHT modules no faster than every 2 seconds.

---

## <a id="avesh-proj-1119"></a>AVESH-PROJ-1119 — Arduino Uno Relay-Driven Submersible Soil Moisture Irrigation Kit

- **Controller:** Arduino Uno | **Difficulty:** Beginner | **Hardware Summary:** Arduino Uno, Soil Moisture Comparator, Relay, Mini Pump, Base
- **Reference Page:** https://aveshtech.in/projects/arduino-relay-soil-moisture-irrigation-rig/ (DIY Kit ₹4,099 / Assembled ₹4,998)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller | Analog threshold & hysteresis pump MCU | 1 |
| Anti-Corrosion Soil Moisture Probe + Comparator Board | Adjustable dry threshold trimpot | 1 |
| 1-Channel 5V Opto-Isolated Relay + 1N4007 Flyback Guard | Safe high-current inductive pump switching | 1 |
| Micro Submersible 5V DC Water Pump + 1m Clear Tubing | Quiet garden drip delivery motor | 1 |
| Rigid Wooden Demonstration Board + Separate Pump Battery Case | Clean tabletop agri-lab mounting | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 DIP/SMD Controller | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| Anti-Corrosion Soil Moisture Probe + Comparator Board | Analog Voltage | `A0` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| 1-Channel 5V Opto-Isolated Relay + 1N4007 Flyback Guard | Digital GPIO | `D4` | 3.3V / 5V + GND | Add software debounce (20–50ms) or moving average to reject false edge triggers. |
| Micro Submersible 5V DC Water Pump + 1m Clear Tubing | Relay / MOSFET Switched | `Via Relay COM/NO` | 5V External Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| Rigid Wooden Demonstration Board + Separate Pump Battery Case | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. A forked moisture sensor embedded in test soil measures conductivity changes proportional to water saturation.
2. Arduino samples both analog moisture % and the LM393 comparator digital alarm across moving averages.
3. Dry readings energize an opto-isolated relay channeling separate battery current into the submersible pump.
4. Clear vinyl tubing routes measured water directly onto the root zone for a controlled 5-second burst.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1127"></a>AVESH-PROJ-1127 — Telemetry LCD Potted-Plant Automated Drip Irrigation Station

- **Controller:** Arduino Nano | **Difficulty:** Beginner | **Hardware Summary:** Arduino Nano, 16x2 I2C LCD, Capacitive/Soil Probe, Relay, Pump
- **Reference Page:** https://aveshtech.in/projects/lcd-telemetry-potted-plant-irrigation-station/ (DIY Kit ₹4,649 / Assembled ₹5,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Nano + Expansion Carrier + Splash-Guard Case | Protected electronics control tray | 1 |
| 16x2 I2C Backlit LCD Telemetry Panel | Displays live Moisture % + PUMP ON/OFF | 1 |
| Soil Moisture Probe + 5V Relay + Flyback Diode Stage | Accurate root-zone hydration control | 1 |
| Submersible Micro Water Pump + Feeder Drip Tube | Quiet reservoir-to-pot delivery line | 1 |
| Nursery Pot + Herb Planter Tray + Separate Reservoir Bucket | Complete desktop plant showcase bundle | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| 16x2 I2C Backlit LCD Telemetry Panel | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Soil Moisture Probe + 5V Relay + Flyback Diode Stage | Analog Voltage | `A0` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Submersible Micro Water Pump + Feeder Drip Tube | Relay / MOSFET Switched | `Via Relay COM/NO` | 5V External Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A buried root-zone moisture sensor samples dielectric humidity continuously while ignoring brief splash transients.
2. The weather-shielded 16x2 I2C LCD presents calibrated percentage readout and current Pump Standby/Active state.
3. Crossing below 35% moisture switches the opto-isolated relay to pump clean water from the external reservoir.
4. Water feeds steadily across the top soil ring for a 6-second cycle before entering a 20-second absorption pause.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1165"></a>AVESH-PROJ-1165 — Dual NodeMCU ESP8266 4-Zone Farm Soil Moisture & Microclimate Grid

- **Controller:** ESP8266 | **Difficulty:** Intermediate | **Hardware Summary:** Dual NodeMCU ESP8266, 4x Soil Moisture Probes + Comparators, DHT11
- **Reference Page:** https://aveshtech.in/projects/esp8266-4-zone-soil-moisture-climate-grid/ (DIY Kit ₹5,649 / Assembled ₹6,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Soil Plot Test Tub + 4x Zone Soil Moisture Probes + Amps | Individual 4-quadrant field moisture nodes | 4 |
| Dual NodeMCU ESP8266 + Analog Mux / Multi-Board Deck | Reads 4 soil channels + cloud sync | 2 |
| DHT11 Ambient Temp/Humidity + Micro Climate Sensors | Correlates soil drying vs heat stress | 1 |
| Etched Copper Multi-Zone Perfboard + Zone Status LEDs | Clean mounted field controller board | 1 |
| Display Scale Farm Trees + Calibration Harness | Ready multi-plot tabletop farm diorama | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Soil Plot Test Tub + 4x Zone Soil Moisture Probes + Amps | Analog Voltage | `A0 (10-bit 0–3.3V divider)` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Dual NodeMCU ESP8266 + Analog Mux / Multi-Board Deck | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| DHT11 Ambient Temp/Humidity + Micro Climate Sensors | Single-Bus Digital | `D0 (GPIO16)` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Four separated soil probes anchor into distinct crop quadrants inside a demonstration soil tray.
2. Dedicated comparator amplifiers provide crisp dry-alert digital triggers plus calibrated analog levels to twin NodeMCUs.
3. Canopy DHT11 monitoring pairs air temperature and relative humidity with subsurface soil drying trends.
4. Soldered perfboard zoning strips flag dry quadrants immediately via corner alert LEDs.

> **Bench Tip:** Calibrate probes with a two-point baseline in firmware (dry-air vs submerged reference solution) and coat exposed top PCB edges in conformal lacquer to prevent condensation drift.

---

## <a id="avesh-proj-1166"></a>AVESH-PROJ-1166 — ESP32 Color TFT Desktop Barometric Weather Station (Temp, RH, hPa)

- **Controller:** ESP32 | **Difficulty:** Intermediate | **Hardware Summary:** ESP32 DevKit, 2.4" SPI Color TFT, BMP280 Barometer, DHT11
- **Reference Page:** https://aveshtech.in/projects/esp32-tft-desktop-barometric-weather-station/ (DIY Kit ₹4,649 / Assembled ₹5,548)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| ESP32 DevKit Wi-Fi + BLE Board | SPI TFT + OpenWeather/NTP sync MCU | 1 |
| 2.4-Inch Color SPI TFT LCD Display ("Weather Station") | Crisp multi-metric desktop forecast UI | 1 |
| BMP280 Precision I2C Barometric Pressure & Altitude IC | Detects weather fronts & storm drops (hPa) | 1 |
| DHT11 Digital Humidity & Room Temperature Sensor + LED | Reliable indoor/greenhouse RH% | 1 |
| 830-Point Breadboard + USB Cable + Jumper Bundle | Clean tabletop weather lab wiring | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 DevKit Wi-Fi + BLE Board | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated 3.3V Rail | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 2.4-Inch Color SPI TFT LCD Display ("Weather Station") | I2C (0x27 / 0x3F) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| BMP280 Precision I2C Barometric Pressure & Altitude IC | I2C Bus | `GPIO21 (SDA), GPIO22 (SCL)` | 3.3V / 5V + GND | Verify 7-bit I2C address via bus scan before polling; keep away from heat-emitting regulators. |
| DHT11 Digital Humidity & Room Temperature Sensor + LED | Single-Bus Digital | `GPIO25` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. The BMP280 precision MEMS barometer polls ambient air pressure across I2C down to 0.12 hPa resolution.
2. DHT11 captures complementary relative humidity alongside redundant ambient thermal checking.
3. ESP32 runs dual sensor fusion over I2C/digital buses cleanly while hosting optional LAN JSON endpoints.
4. Formatted color panels refresh Temperature (°C), Humidity (%), and Pressure (hPa) crisply on the 2.4" TFT.

> **Bench Tip:** Keep digital temperature sensors away from warm linear regulators or ESP32 RF cans to avoid +2°C to +4°C self-heating offsets; poll DHT modules no faster than every 2 seconds.

---

## <a id="avesh-proj-1167"></a>AVESH-PROJ-1167 — Autonomous Agri-Rover with Onboard Reservoir Tank & Field Spray Pump

- **Controller:** Arduino Uno | **Difficulty:** Intermediate | **Hardware Summary:** Arduino Uno, 2WD Heavy Agri Deck, Submersible Pump, Tank, Nozzle
- **Reference Page:** https://aveshtech.in/projects/autonomous-agri-rover-liquid-spray-pump/ (DIY Kit ₹6,449 / Assembled ₹7,348)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Arduino Uno R3 + Sealed Plastic Logic Housing | Water-splash shielded farm rover brain | 1 |
| Heavy Flat Agri-Deck Chassis + Dual High-Torque Motors | Carries full 500ml water tank load smoothly | 1 |
| 500ml Leak-Proof Reservoir Jar + Submersible Spray Pump | Onboard misting nozzle + flexible line | 1 |
| L298N Dual H-Bridge + Relay Spray Valve Driver | Synced drive + pulse-mist dosing | 1 |
| Separate AA / Li-Ion Logic & Pump Battery Packs | Dual-battery field isolation safety | 2 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Uno R3 + Sealed Plastic Logic Housing | Host MCU / SoC | `Core (5V TTL)` | 5V USB / 7–9V VIN | Primary controller — tie all external sensor/actuator GNDs to common ground bus. |
| 500ml Leak-Proof Reservoir Jar + Submersible Spray Pump | Relay / MOSFET Switched | `Via Relay COM/NO` | 5V External Rail | Fit 1N4007 flyback diode across DC coil terminals (cathode to +V) to clamp inductive spikes. |
| L298N Dual H-Bridge + Relay Spray Valve Driver | PWM + Direction | `D4, D5 (PWM), D6 (PWM), D7` | 7.4V–12V Drive Rail | Remove L298N 5V jumper if powering MCU independently above 12V; use star-ground wiring. |
| Separate AA / Li-Ion Logic & Pump Battery Packs | Power Rail | `5V / VIN + Common GND` | 5V Regulated DC | Decouple power rail with 470µF–1000µF electrolytic cap near inductive loads. |

### Architecture & Signal Flow

1. Separate battery banks keep high-current wheel motors and submersible spray pumps isolated from controller logic.
2. Sealed transparent plastic housings guard the Arduino Uno and motor driver cleanly against stray mist drift.
3. Row-following timing or remote Bluetooth cues steer the heavy deck steadily between greenhouse beds.
4. Software energizes the pump relay in controlled burst intervals feeding the front directional misting nozzle.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1169"></a>AVESH-PROJ-1169 — Self-Contained Transparent Water-Reservoir Automated Plant Care Unit

- **Controller:** Arduino Nano / Uno | **Difficulty:** Beginner | **Hardware Summary:** Clear Reservoir Chassis, 16x2 LCD ("Moisture: 76%"), Probe, Pump
- **Reference Page:** https://aveshtech.in/projects/reservoir-automated-plant-care-system/ (DIY Kit ₹5,399 / Assembled ₹6,298)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Clear Desktop Reservoir Tub + Structural Deck Tower | Integrated self-contained plant tank | 1 |
| Arduino Controller + 16x2 Backlit LCD Readout ("Moisture %") | Shows live soil moisture & Pump status | 1 |
| Soil Moisture Sensor Probe + Relay + Mini DC Pump | Automated calibrated closed-loop watering | 1 |
| Nursery Herb Pot + Drip Tube Manifold + Wire Harness | Clean indoor desk greenhouse aesthetic | 1 |
| Float / Water Level Guard + 5V USB Power Cable | Protects pump against dry-tank burnout | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| Arduino Nano / Uno | Host MCU / SoC | `Core (5V TTL)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Arduino Controller + 16x2 Backlit LCD Readout ("Moisture %") | I2C (0x27 / 0x3F) | `A4 (SDA), A5 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Soil Moisture Sensor Probe + Relay + Mini DC Pump | Analog Voltage | `A0` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Float / Water Level Guard + 5V USB Power Cable | Analog Voltage | `A1` | 3.3V / 5V + GND | Record raw dry-air vs immersed values in firmware constants for two-point linear mapping. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. A submerged 5V quiet micro-pump rests directly inside the clear lower tank base eliminating external hose puddles.
2. Controller polls the soil probe buried next to plant roots while checking tank water reserve height.
3. Live readings print intuitively on the front-facing 16x2 LCD ("Moisture: 76% / Pump: OFF").
4. Whenever soil saturation drops below configured dryness targets, the relay opens a brief hydration cycle.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

## <a id="avesh-proj-1172"></a>AVESH-PROJ-1172 — Desktop Automated Greenhouse Enclosure with Dual Fans & Mist Control

- **Controller:** ESP32 / Arduino + BLE/Wi-Fi | **Difficulty:** Intermediate | **Hardware Summary:** Mini Glasshouse Shell, Dual 5V Exhaust Fans, Mist Pump, LCD, App
- **Reference Page:** https://aveshtech.in/projects/desktop-smart-greenhouse-fans-mist-app/ (DIY Kit ₹8,799 / Assembled ₹9,698)

### Bill of Materials (BOM)

| Module | Specification | Qty |
| --- | --- | --- |
| Architectural Mini Greenhouse Enclosure Shell + Hinged Roof | Transparent paneled polyhouse test model | 1 |
| Microcontroller Climate Hub + 16x2 I2C Canopy LCD | Displays Temp, RH%, Lux & Fan state live | 1 |
| Dual Gable-Mounted 5V Exhaust & Intake Circulation Fans | Automated thermal & humidity venting | 2 |
| Micro Misting Pump + Drip Manifold + Soil/DHT22 Probes | Active moisture balance inside glasshouse | 1 |
| Multi-Channel Relay Driver + Mobile Climate Dashboard App | Auto thresholds + remote manual fan toggle | 1 |

### Pin-to-Pin Interface Summary

| Subsystem | Bus / Protocol | MCU Pins | Power Rail | Note |
| --- | --- | --- | --- | --- |
| ESP32 / Arduino + BLE/Wi-Fi | Host MCU / SoC | `Core (3.3V CMOS)` | 5V USB / Regulated Rail | Primary controller — tie all module GNDs together at a single common ground bus. |
| Microcontroller Climate Hub + 16x2 I2C Canopy LCD | I2C (0x27 / 0x3F) | `GPIO21 (SDA), GPIO22 (SCL)` | 5V DC + GND | Adjust rear blue contrast trimmer pot until solid character blocks appear. |
| Micro Misting Pump + Drip Manifold + Soil/DHT22 Probes | Single-Bus Digital | `GPIO25` | 3.3V / 5V + GND | Respect minimum 2-second sampling interval between DHT reads to avoid NaN timeouts. |
| Multi-Channel Relay Driver + Mobile Climate Dashboard App | 1-Ch Opto GPIO | `GPIO26` | 5V Coil Rail + GND | Most relay modules are active-LOW; initialize pin HIGH before OUTPUT mode to prevent boot click. |
| Common Power & Ground Distribution | Power Rail | `5V / 3.3V + Star GND` | 5V Regulated USB / PSU | Maintain common reference GND across controller, sensors, and external actuator supply. |

### Architecture & Signal Flow

1. Internal temperature/humidity and soil moisture probes continuously monitor microclimate conditions inside the clear house.
2. When interior temperature clears thermal thresholds, both gable circulation fans accelerate smoothly to exhaust hot air.
3. Whenever potting mix dries out, the external micro-pump feeds controlled hydration across indoor planters.
4. Live metrics and active actuator states display simultaneously across the front 16x2 panel and mobile app toggles.

> **Bench Tip:** Inductive relays, pumps, and solenoids generate back-EMF spikes on turn-off: add a 1N4007 flyback diode across DC coils and keep relay/motor supply decoupled from the MCU reset pin.

---

[&larr; Back to Master Index](../README.md) | [Full Store Directory](https://aveshtech.in/directory/) | [All 172 Projects](https://aveshtech.in/projects/)
