# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/d40da4619bb728c5db82521692f4826eff5b363e/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.pdf?v=22f1a568f659e09c" target="_blank" rel="noopener noreferrer">Printable PDF — IBEM Battery Energy Monitor — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/d40da4619bb728c5db82521692f4826eff5b363e/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.png?v=69f886c111f9bfaa" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/d40da4619bb728c5db82521692f4826eff5b363e/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.png?v=69f886c111f9bfaa" alt="IBEM Battery Energy Monitor board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **IBEM Battery Energy Monitor**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest schematic CAD reviewed for the diagram: **IBEM-ESP32C3-1-N4-SDK v1.2404-102P (Updated Library DX24).sch**. The published 1.2404.102P schematic is available from the schematic page.

An older PDF filename identifies v1.2404.101P, while its title block prints v1.2403.101P. Check the PCB marking and this source document when identifying a physical board.

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C3 | Runs the application and reads the board sensors. | ESP32-C3 framework; peripheral GPIO, I2C, and UART APIs |
| CC6921BS-100A current-sensor circuit | Converts bidirectional battery current into an analogue signal for measurement. | Analogue output into ADS1115; application offset and current calibration |
| ADS1115 | Four-channel, 16-bit ADC for the connected analogue sensor and divider circuits. | I2C; ADS1115 driver or explicit register access; scaling is board-specific |
| NTC temperature-sensing circuit | Provides a resistance-dependent analogue temperature input. | ADS1115 analogue measurement with the appropriate thermistor conversion |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| Discrete RGB/status LEDs | Provide local firmware and power indications. | Individual GPIO levels or PWM for software-controlled channels; supply LEDs need no driver |

## Interface and component references

- [IBEM ESP32‐C3 Pin Mapping](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/IBEM-ESP32%E2%80%90C3-Pin-Mapping)
- [IBEM External Waterproof DS18B20‐Compatible Temperature Probe](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/IBEM-External-Waterproof-DS18B20%E2%80%90Compatible-Temperature-Probe)
- [IBEM‐ESP32C3‐SDK v1 2403‐100 PROTO Schematic](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/IBEM%E2%80%90ESP32C3%E2%80%90SDK-v1-2403%E2%80%90100-PROTO-Schematic)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### IBEM ESP32C3 SDK 1.00 Firmware

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%201.00%20Firmware/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%201.00%20Firmware/README)

- `wollewald/ADS1115_WE@^1.5.0`
- `gyverlibs/GyverOLED@^1.6.1`
- `argandas/serialEEPROM@^2.0.1`
- `knolleary/PubSubClient @ ^2.8`
- `ayushsharma82/ElegantOTA @ ^2.2.9`
- `me-no-dev/ESP Async WebServer @ ^1.2.3`
- `arduino-libraries/NTPClient@^3.2.1`
- `jchristensen/Timezone@^1.2.4`
- `wilmouths/RGB @ ^1.0.10`
- `mathworks/ThingSpeak @ ^2.0.0`
- `paulstoffregen/OneWire @ ^2.3.7`
- `milesburton/DallasTemperature @ ^3.11.0`

### IBEM ESP32C3 SDK ADC Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20ADC%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20ADC%20Test/README.md)

- `wilmouths/RGB @ ^1.0.10`
- `wollewald/ADS1115_WE@^1.5.0`

### IBEM ESP32C3 SDK DC Voltage Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20DC%20Voltage%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20DC%20Voltage%20Test/README.md)

- `wilmouths/RGB @ ^1.0.10`
- `wollewald/ADS1115_WE@^1.5.0`

### IBEM ESP32C3 SDK OLED Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20OLED%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20OLED%20Test/README.md)

- `wilmouths/RGB @ ^1.0.10`
- `gyverlibs/GyverOLED@^1.6.1`

### IBEM ESP32C3 SDK OneWire Temperature Sensor Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20OneWire%20Temperature%20Sensor%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20OneWire%20Temperature%20Sensor%20Test/README.md)

- `paulstoffregen/OneWire @ ^2.3.7`
- `wilmouths/RGB @ ^1.0.10`
- `gyverlibs/GyverOLED@^1.6.1`

### IBEM ESP32C3 SDK PWM DC Meter Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20PWM%20DC%20Meter%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20PWM%20DC%20Meter%20Test/README.md)

No external `lib_deps` entries are declared in this configuration. Check the source includes and framework for its drivers.

### IBEM ESP32C3 SDK RGB LED Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20RGB%20LED%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20RGB%20LED%20Test/README.md)

- `wilmouths/RGB @ ^1.0.10`

### IBEM ESP32C3 SDK USER Button Interrupt Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20USER%20Button%20Interrupt%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20USER%20Button%20Interrupt%20Test/README.md)

- `wilmouths/RGB @ ^1.0.10`

### IBEM ESP32C3 SDK USER Button Test

[Build configuration](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20USER%20Button%20Test/platformio.ini) · [Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Code/IBEM%20ESP32C3%20SDK%20USER%20Button%20Test/README.md)

- `wilmouths/RGB @ ^1.0.10`

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
