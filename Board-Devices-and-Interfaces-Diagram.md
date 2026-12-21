# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Schematic-Diagram) provide the component-level wiring.

## IPEM SIX — 1.2607.102

<a href="https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/8226093a8c6a95aa7d1deef5221aa8bd4b83022b/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.pdf?v=79823ce31687621a" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM SIX — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/8226093a8c6a95aa7d1deef5221aa8bd4b83022b/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.svg?v=9be34ed60386b326" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/8226093a8c6a95aa7d1deef5221aa8bd4b83022b/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.png?v=76874adf5b6a57a2" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/8226093a8c6a95aa7d1deef5221aa8bd4b83022b/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.png?v=76874adf5b6a57a2" alt="IPEM SIX board devices and interfaces diagram" /></a>

**Open the image in a new tab, then click it to zoom to 100%.** The browser initially fits the image to the window. The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- Two ATM90E32AS banks; independent chip selects.
- Six current channels share three voltage references.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.


## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Schematic-Diagram)
- [I2C](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/I2C)
