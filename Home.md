# IBEM Battery Energy Monitor

<!-- ditronix-project-overview -->
IBEM monitors battery-system voltage and bidirectional DC current, with documentation for the ESP32-C3 board and an ESP32-C6 redesign in progress.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Code docs](https://docs.ditronix.net/code/IBEM-IoT-Battery-Energy-Monitor/) · [FAQ](https://docs.ditronix.net/projects/ibem/FAQ) · [Board devices](https://docs.ditronix.net/projects/ibem/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/ibem/Updates) · [Discussions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Documented hardware | ESP32-C3-based battery energy monitor. |
| Sensing | Bidirectional current sensing and ADS1115 measurements. |
| Interfaces | USB-C programming, I²C and external temperature-sensor connections. |
| Power | Battery-derived DC input and USB development power. |
| Development | ESP32-C6, revised current sensing and RS-485 redesign announced; not the existing C3 specification. |
<!-- /ditronix-project-at-a-glance -->

**Development update — 1 December 2026:** A new IBEM revision is in design, with an ESP32-C6 MCU, new current sensing and RS-485.

## IBEM ESP32C3 IoT Battery Energy Monitor SDK 

IBEM ESP32-C3 board, revision 1.2404.102P
![Single IBEM ESP32-C3 board with two M8 terminals](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM-1%20ESP32-C3-1U%20IoT%20Battery%20Energy%20Monitor%20SDK%20Board.jpg?raw=true)

IBEM-ESP32C3-SDK v1 2403-100 PROTO Bring-Up Test
![Display-Type-B](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM-ESP32C3-SDK%20v1%202403-100%20PROTO%20Bring-Up%20Test.jpg?raw=true)

IBEM-ESP32C3-SDK U.FL Version 3D (New April 2024)
![Display-Type-B](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM-1%20ESP32-C3-1U%20IoT%20Battery%20Energy%20Monitor%203D.jpg?raw=true)

**IBEM Overview**

**IBEM** is a compact, self-contained, Solar System IoT Battery Energy
Monitor, which can accurately measure current flow nominally up
to +-100A (+-200A Peak), and voltage up to 80V DC.  This board
essentially providing a complete voltage and power monitoring solution
for your 48V, 36V, 24V or 12V batteries.

Based on the new Espressif ESP32C3 Mini, which has both Wi-Fi and BT,
the IBEM SDK board is provided with onboard bi-directional DC current
sensor, via M8 bolt terminals, into a 16-bit ADS1115 four channel ADC.
*No external shunts required.*

Using the onboard 4.5 to 80V DC-DC SMPS, the board can easily be safely
powered directly from the battery source -- This also providing
continuous monitoring of the battery voltage.

Interface for programming, and development, is thought a standard Type C
USB, into the onboard UART and ESP32C3, so making development and use,
completely self-contained.

Using the provided I2C interface, an OLED display can be plugged
directly into the board, if required, for local monitoring and status
information.

Opensource IBEM Firmware is provided on our GitHub, using the standard
PlatformIO platform. This monitors Current, Voltage (and Temperature),
to derive Power Energy information, which can then be sent to your Home
Automation, or cloud service, via provided MQTT or Domoticz, as
standard.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.


[Graphical board diagram and printable PDF](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) · [Schematic diagrams](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Schematic-Diagrams)
