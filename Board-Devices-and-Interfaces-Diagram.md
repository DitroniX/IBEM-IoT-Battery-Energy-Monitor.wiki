# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/IBEM%E2%80%90ESP32C3%E2%80%90SDK-v1-2403%E2%80%90100-PROTO-Schematic) provide the component-level wiring.

## IBEM Battery Energy Monitor — 1.2404.102P

<a href="https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/d40da4619bb728c5db82521692f4826eff5b363e/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.pdf?v=22f1a568f659e09c" target="_blank" rel="noopener noreferrer">Printable PDF — IBEM Battery Energy Monitor — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/d40da4619bb728c5db82521692f4826eff5b363e/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.svg?v=5fa001ef63d31f55" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/d40da4619bb728c5db82521692f4826eff5b363e/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.png?v=69f886c111f9bfaa" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/d40da4619bb728c5db82521692f4826eff5b363e/Datasheets%20and%20Information/Diagrams/ibem-Board-Devices-and-Interfaces-1.2404.102P-r2.png?v=69f886c111f9bfaa" alt="IBEM Battery Energy Monitor board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- Two CC6921 current-sensor paths are shown.
- ADS1115 reads scaled DC, current, and NTC inputs.
- Battery supply → SSP9481 → board 3.3 V.


## Related references

- [Board devices and functions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/IBEM%E2%80%90ESP32C3%E2%80%90SDK-v1-2403%E2%80%90100-PROTO-Schematic)
