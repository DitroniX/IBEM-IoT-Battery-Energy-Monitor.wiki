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

**IBEM Specification and Features**

-   **Compatible Examples of Battery Types**

    -   LI, SLD, FLD, GEL, AGM, LFP, NiCd, NiMH, LiPO, LIFePO4, VRLA.

-   **MCU**

    -   **Espressif ESP32-C3 Mini** - 2.4GHz Wi-Fi (802.11b/g/n) and
        Bluetooth 5

        -   ESP32-C3-MINI-1-N4 *(PCB Antenna)*

        -   ESP32-C3-MINI-1U-N4 *(External Antenna via U. FL cable)*

-   **16 Bit ADC (I2C)**

    -   ADS1115 (Analog to Digital Converter)

        -   DC Current *(Two paralleled channels)*

        -   DC Input Voltage Monitoring

        -   NTC PCB Ambient Temperature

-   **DC Bi-Directional Current Sensor**

    -   Cross chip CC6921BSO-100A

    -   2 Paralleled sensors providing up to +- 100A (peak +- 150A).

    -   2 x M8 Stud Terminations

    -   Low Side DC Monitoring for Safety

    -   Current Sensor can be configured to be FULLY electrically
        isolated *(PCB link)*

-   **Type C Programming / Debug**

    -   Type C USB Connector

    -   CH340K USB UART 2Mbps Transceiver

    -   Easy programming. Select 'ESP32C3 Dev Module'

    -   BAUD rate up to 921600 to speed up Flashing

    -   Serial Monitoring Debug and Remote Logging

    -   Power Can Be Taken from USB 5V (when Flashing).

-   **EEPROM (I2C)**

    -   AT24C64 64Kbit

    -   On-board logging

    -   Firmware setup user parameters and configuration

-   **High Voltage SMPS DC-DC**

    -   Large Input Voltage Range 4.5V to 80V DC

    -   SSP9481 step-down switch-mode with a built-in power MOSFET

    -   Can be used on 12V, 24V, 36V and 48V Systems.

    -   Resettable PCB DC Input Fuse *(100mA continuous, 250mA Trip)*

    -   Board can be also powered from USB when programming

    -   DC input taken from battery under test (separate positive
        terminal)

-   **On-Board Temperature**

    -   NTC Ambient PCB Temperature Sensor

-   **External Temperature**

    -   Dallas OneWire Interface for External Temperatures

        -   *Example Probe Sensor to Battery Cells*

-   **DC Moving Coil Meter**

    -   PWM Output Interface to External Moving Coil Meter

    -   100uA single full scale, or centre zero

-   **RGB LED - Status**

    -   Configured to three GPIO's for easy Firmware control

-   **RGB LED -- Power**

    -   Power, UART TXD and USB Power Indicator

-   **I2C OLED Connector**

    -   Configurable 3V3 Pin 1 and 2 polarities

    -   PCB 4 Pin Header Connector

-   **Buttons**

    -   Reset

    -   User (Program or GP9 Detect)

-   **Compact Design and Easy to Use**

    -   PCB 53mm x 70mm

    -   4 x M3 mounting holes (one grounded to DC-DC ground)

    -   Operating Ambient Temperature -40 to +85 °C

    -   Optional Conformal Coating -- on request.
