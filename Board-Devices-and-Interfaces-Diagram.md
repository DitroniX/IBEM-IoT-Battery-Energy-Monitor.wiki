# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/IBEM%E2%80%90ESP32C3%E2%80%90SDK-v1-2403%E2%80%90100-PROTO-Schematic) provide the component-level wiring.

## IBEM Battery Energy Monitor — 1.2404.102P

<a href="https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — IBEM Battery Energy Monitor — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.png" alt="IBEM Battery Energy Monitor board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- Two CC6921 current-sensor paths are shown.
- ADS1115 reads scaled DC, current, and NTC inputs.
- Battery supply → SSP9481 → board 3.3 V.

Schematic source: **IBEM-ESP32C3-1-N4-SDK v1.2404-102P (Updated Library DX24).sch**, 1 sheet. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 110 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| U1 | ESP32-C3-MINI-1-N4 | 1 | Controller and host |
| U2 | CC6921BSO-100A | 1 | GPIO, analogue, and local control |
| U5 | CC6921BSO-100A | 1 | GPIO, analogue, and local control |
| H1 | HOLE-PADM8 | 1 | GPIO, analogue, and local control |
| H2 | HOLE-PADM8 | 1 | GPIO, analogue, and local control |
| U3 | ADS1115 | 1 | I²C devices |
| S1 | TS36CA | 1 | Controller and host |
| S2 | TS36CA | 1 | Controller and host |
| H3 | HOLE-MOUNT | 1 | Supporting circuitry and interconnect |
| H4 | HOLE-MOUNT | 1 | Supporting circuitry and interconnect |
| H5 | HOLE-MOUNT | 1 | Supporting circuitry and interconnect |
| H6 | HOLE-PAD | 1 | Supporting circuitry and interconnect |
| C16 | 100n 100V | 1 | Supporting circuitry and interconnect |
| !PGM | TP | 1 | Controller and host |
| !RST | TP | 1 | Controller and host |
| D4 | 150V 1A | 1 | Supporting circuitry and interconnect |
| DTR | TP | 1 | Serial interfaces and programming |
| RTS | TP | 1 | Serial interfaces and programming |
| JP3 | PINHD-1X4R | 1 | I²C devices |
| C15 | 100n 100V | 1 | Supporting circuitry and interconnect |
| J1 | PAD-JUMPER-SMD-3 | 1 | Supporting circuitry and interconnect |
| J2 | PAD-JUMPER-SMD-3 | 1 | Supporting circuitry and interconnect |
| FID3 | TP | 1 | Supporting circuitry and interconnect |
| FID2 | TP | 1 | Supporting circuitry and interconnect |
| FID1 | TP | 1 | Supporting circuitry and interconnect |
| NTC1 | NTC 10k | 1 | GPIO, analogue, and local control |
| U4 | AT24C64 | 1 | I²C devices |
| C12 | 100n 100V | 1 | Supporting circuitry and interconnect |
| R27 | 10K0 | 1 | I²C devices |
| U6 | SSP9481 | 1 | Supply and power distribution |
| L1 | 15u 850mA | 1 | Supporting circuitry and interconnect |
| R28 | 49K9 | 1 | Supporting circuitry and interconnect |
| R32 | 16K2 | 1 | Supporting circuitry and interconnect |
| C22 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C17 | 100n 100V | 1 | Supporting circuitry and interconnect |
| D5 | 150V 1A | 1 | Supporting circuitry and interconnect |
| D6 | 150V 1A | 1 | Supporting circuitry and interconnect |
| R2 | 49K9 | 1 | Supporting circuitry and interconnect |
| R3 | 49K9 | 1 | Supporting circuitry and interconnect |
| R4 | 49K9 | 1 | I²C devices |
| R5 | 10K0 | 1 | I²C devices |
| R6 | 10K0 | 1 | I²C devices |
| C21 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C7 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C3 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C20 | 47u 100V | 1 | Supporting circuitry and interconnect |
| C23 | 330u 6V3 | 1 | Supporting circuitry and interconnect |
| J3 | TYPE C | 1 | Supporting circuitry and interconnect |
| C5 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C9 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C2 | 100n 100V | 1 | I²C devices |
| R15 | 2K55 | 1 | I²C devices |
| R26 | 2K55 | 1 | I²C devices |
| C8 | 100n 100V | 1 | I²C devices |
| C10 | 100n 100V | 1 | I²C devices |
| C14 | 100n 100V | 1 | I²C devices |
| VZCR | TP | 1 | Controller and host |
| VZCR1 | TP | 1 | GPIO, analogue, and local control |
| C19 | 100n 100V | 1 | Controller and host |
| C18 | 100n 100V | 1 | Controller and host |
| R7 | 2K55 | 1 | Controller and host |
| R8 | 2K55 | 1 | Controller and host |
| R9 | 2K55 | 1 | Controller and host |
| R10 | 2K55 | 1 | Supporting circuitry and interconnect |
| R17 | 10K0 | 1 | I²C devices |
| R18 | 10K0 | 1 | I²C devices |
| R19 | 10K0 | 1 | Controller and host |
| R23 | 10K0 | 1 | Controller and host |
| R24 | 10K0 | 1 | Controller and host |
| R20 | 2K55 | 1 | Supporting circuitry and interconnect |
| R25 | 10K0 | 1 | Controller and host |
| C11 | 100n 100V | 1 | Controller and host |
| C13 | 100n 100V | 1 | Controller and host |
| U8 | CH340K | 1 | Serial interfaces and programming |
| R11 | 2K55 | 1 | Controller and host |
| SJ3 | PAD-SJ1W-CLOSED | 1 | Supporting circuitry and interconnect |
| SJ4 | PAD-SJ1W-CLOSED | 1 | Supporting circuitry and interconnect |
| R29 | 2K55 | 1 | Supporting circuitry and interconnect |
| R30 | 2K55 | 1 | Supporting circuitry and interconnect |
| D1 | RGB-CC | 1 | Supporting circuitry and interconnect |
| D2 | RGB-CC | 1 | Supporting circuitry and interconnect |
| R1 | 2K55 | 1 | Supporting circuitry and interconnect |
| J4 | 1Pole | 1 | Supporting circuitry and interconnect |
| C1 | 12pF | 1 | Supporting circuitry and interconnect |
| C4 | 12pF | 1 | Supporting circuitry and interconnect |
| X1 | 32.768kHz | 1 | Controller and host |
| F1 | 100mA/250mA | 1 | Supporting circuitry and interconnect |
| R22 | 10K0 | 1 | Controller and host |
| R31 | 49K9 | 1 | Supporting circuitry and interconnect |
| SJ2 | PAD-SJ1W-CLOSED | 1 | GPIO, analogue, and local control |
| JP1 | PINHD-1X2 | 1 | Supporting circuitry and interconnect |
| R14 | 16K2 | 1 | Supporting circuitry and interconnect |
| R13 | 16K2 | 1 | Controller and host |
| D3 | 1N4007 | 1 | Supporting circuitry and interconnect |
| DCV | TP | 1 | I²C devices |
| CH1 | TP | 1 | I²C devices |
| CH2 | TP | 1 | I²C devices |
| NTC | TP | 1 | I²C devices |
| U9 | UMH3N | 1 | Serial interfaces and programming |
| U7 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| R12 | 2K55 | 1 | Supporting circuitry and interconnect |
| C6 | 100n 100V | 1 | Supporting circuitry and interconnect |
| +3V3 | TP | 1 | Supporting circuitry and interconnect |
| V+ | TP | 1 | Supporting circuitry and interconnect |
| JP2 | PINHD-1X3R | 1 | Controller and host |
| SJ1 | PAD-SJ1W-CLOSED | 1 | Controller and host |
| R16 | 10K0 | 1 | Supporting circuitry and interconnect |
| R34 | 2K55 | 1 | Supporting circuitry and interconnect |
| R33 | 2K55 | 1 | Supporting circuitry and interconnect |
| R21 | 2K55 | 1 | Supporting circuitry and interconnect |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/IBEM%E2%80%90ESP32C3%E2%80%90SDK-v1-2403%E2%80%90100-PROTO-Schematic)
