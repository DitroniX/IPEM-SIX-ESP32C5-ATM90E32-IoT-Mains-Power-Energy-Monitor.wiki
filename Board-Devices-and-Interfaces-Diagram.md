# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Schematic-Diagram) provide the component-level wiring.

## IPEM SIX — 1.2607.102

<a href="https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM SIX — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2.png" alt="IPEM SIX board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- Two ATM90E32AS banks; independent chip selects.
- Six current channels share three voltage references.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.

Schematic source: **IPEM SIX ESP32-C5-WROOM-1-N8R8 ATM90E32AS 1.2607.102.sch**, 4 sheets. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 316 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-six-Board-Devices-and-Interfaces-1.2607.102-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| J1 | JST12P | 1 | I²C devices |
| 3V1 | TP | 2 | Supporting circuitry and interconnect |
| 12V | TP | 2 | Supporting circuitry and interconnect |
| U9 | AP63203WU-7 | 2 | Supply and power distribution |
| C32 | 100n 100V | 2 | Supporting circuitry and interconnect |
| L1 | 6u8 2.4A | 2 | Supporting circuitry and interconnect |
| C23 | 100n 100V | 2 | Supporting circuitry and interconnect |
| D15 | RB168VAM150 | 2 | Supporting circuitry and interconnect |
| C29 | 220u 35V | 2 | Supporting circuitry and interconnect |
| C34 | 100n 100V | 2 | Supporting circuitry and interconnect |
| D18 | Red | 3 | Supporting circuitry and interconnect |
| D19 | Green | 3 | Supporting circuitry and interconnect |
| D20 | Blue | 3 | Supporting circuitry and interconnect |
| D21 | Yellow | 3 | Supporting circuitry and interconnect |
| R2 | 5K1 | 1 | SPI, radio, and storage |
| R3 | 5K1 | 1 | Serial interfaces and programming |
| R4 | 5K1 | 1 | I²C devices |
| R5 | 5K1 | 1 | I²C devices |
| R9 | 5K1 | 1 | Controller and host |
| R6 | 5K1 | 1 | SPI, radio, and storage |
| R7 | 5K1 | 1 | SPI, radio, and storage |
| R8 | 5K1 | 1 | SPI, radio, and storage |
| R50 | 5K1 | 3 | SPI, radio, and storage |
| R51 | 5K1 | 3 | SPI, radio, and storage |
| R52 | 5K1 | 3 | SPI, radio, and storage |
| R53 | 5K1 | 3 | SPI, radio, and storage |
| D8 | Green | 2 | Supporting circuitry and interconnect |
| R26 | 23K7 | 2 | Supporting circuitry and interconnect |
| +VBUS | TP | 2 | Supporting circuitry and interconnect |
| H3 | HOLE-MOUNT2.5 | 1 | Supporting circuitry and interconnect |
| H2 | HOLE-MOUNT2.5 | 1 | Supporting circuitry and interconnect |
| H1 | HOLE-MOUNT2.5 | 1 | Supporting circuitry and interconnect |
| C3 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C2 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| S1 | SW | 1 | Serial interfaces and programming |
| C7 | 100n 10V | 1 | Serial interfaces and programming |
| S2 | SW | 1 | Serial interfaces and programming |
| C8 | 100n 10V | 1 | Serial interfaces and programming |
| U8 | TMP102 | 2 | I²C devices |
| C20 | 100n 10V | 2 | Supporting circuitry and interconnect |
| U2 | P24C64C | 1 | I²C devices |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R38 | 5K1 | 2 | I²C devices |
| R11 | 5K1 | 1 | Controller and host |
| D1 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| J3 | TYPE C | 1 | Serial interfaces and programming |
| R17 | 5K1 | 1 | Supporting circuitry and interconnect |
| R18 | 5K1 | 1 | Supporting circuitry and interconnect |
| U3 | UMH3N | 1 | Serial interfaces and programming |
| U4 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| U5 | CH343P | 1 | Serial interfaces and programming |
| C15 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C14 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C11 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C13 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U6 | CS48520AD | 2 | Serial interfaces and programming |
| R31 | 23K7 | 2 | Supporting circuitry and interconnect |
| R33 | 5K1 | 2 | Supporting circuitry and interconnect |
| R22 | 5K1 | 2 | Supporting circuitry and interconnect |
| R30 | 120R | 2 | Serial interfaces and programming |
| R21 | 5K1 | 2 | Serial interfaces and programming |
| R32 | 5K1 | 2 | Serial interfaces and programming |
| D3 | SM712 | 2 | Serial interfaces and programming |
| JP4 | 2P | 2 | Serial interfaces and programming |
| JP1 | PINHD-1X4R | 1 | I²C devices |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| D12 | Red | 2 | Serial interfaces and programming |
| D11 | Green | 2 | Supporting circuitry and interconnect |
| R29 | 23K7 | 2 | Supporting circuitry and interconnect |
| D13 | WS2812B | 2 | GPIO, analogue, and local control |
| C22 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| D4 | Yellow | 2 | Serial interfaces and programming |
| C16 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C12 | 100n 10V | 1 | Supporting circuitry and interconnect |
| +5V_ISO | TP | 2 | Supporting circuitry and interconnect |
| R12 | 5K1 | 1 | GPIO, analogue, and local control |
| R1 | 5K1 | 1 | Serial interfaces and programming |
| ALM | TP | 2 | I²C devices |
| D7 | Red | 2 | Supporting circuitry and interconnect |
| U11 | PC817C | 2 | GPIO, analogue, and local control |
| R25 | 23K7 | 2 | Supporting circuitry and interconnect |
| D6 | Red | 2 | Supporting circuitry and interconnect |
| R24 | 23K7 | 2 | Controller and host |
| U1 | ESP32-C5-WROOM-1-N8R8 | 1 | Controller and host |
| R13 | 100K | 1 | SPI, radio, and storage |
| R15 | 100K | 1 | SPI, radio, and storage |
| R19 | 100K | 1 | SPI, radio, and storage |
| R14 | 1K0 | 1 | SPI, radio, and storage |
| R16 | 1K0 | 1 | SPI, radio, and storage |
| R20 | 1K0 | 1 | SPI, radio, and storage |
| JP2 | 2P | 1 | Supporting circuitry and interconnect |
| JP3 | 2P | 1 | Supporting circuitry and interconnect |
| JP6 | 2P | 2 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C6 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R39 | 124K | 2 | Supporting circuitry and interconnect |
| R41 | 5K1 | 2 | I²C devices |
| R42 | 5K1 | 2 | Supporting circuitry and interconnect |
| C21 | 100n 10V | 2 | I²C devices |
| R40 | 124K | 2 | I²C devices |
| R34 | 124K | 2 | I²C devices |
| VDC | TP | 2 | I²C devices |
| C17 | 100n 10V | 2 | I²C devices |
| C18 | 100n 10V | 2 | Supporting circuitry and interconnect |
| U7 | ADS1115 | 2 | I²C devices |
| C19 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| ADC2 | TP | 2 | I²C devices |
| ADC1 | TP | 2 | I²C devices |
| ADC3 | TP | 2 | I²C devices |
| R36 | 5K1 | 2 | Supporting circuitry and interconnect |
| J2 | JST6P-V | 1 | SPI, radio, and storage |
| R10 | 5K1 | 1 | Controller and host |
| C10 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| D10 | Green | 2 | Supporting circuitry and interconnect |
| R28 | 124K | 2 | Supporting circuitry and interconnect |
| TB5 | TB2-OR | 1 | Supporting circuitry and interconnect |
| TB4 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB3 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB2 | TB3-GN | 1 | GPIO, analogue, and local control |
| TB1 | TB3-BK | 1 | Serial interfaces and programming |
| U10 | LM2775DSGR | 2 | Supply and power distribution |
| C26 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C24 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| C25 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| C27 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C28 | 100n 10V | 2 | Supporting circuitry and interconnect |
| D5 | Red | 2 | Controller and host |
| R23 | 23K7 | 2 | Supporting circuitry and interconnect |
| ADC_ALRT | TP | 2 | Controller and host |
| C33 | 1000u 6V3 | 2 | Supporting circuitry and interconnect |
| GP1 | TP | 2 | Controller and host |
| D9 | Green | 2 | Supporting circuitry and interconnect |
| R27 | 23K7 | 2 | Supporting circuitry and interconnect |
| C1 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C31 | 10u 35V | 2 | Supporting circuitry and interconnect |
| R46 | 5K1 | 2 | Controller and host |
| R35 | 5K1 | 2 | I²C devices |
| R37 | 5K1 | 2 | Supporting circuitry and interconnect |
| D17 | RB168VAM150 | 2 | Supporting circuitry and interconnect |
| C30 | 100n 100V | 2 | Supporting circuitry and interconnect |
| C69 | 22u 6V3 | 4 | Supporting circuitry and interconnect |
| C70 | 100n 10V | 4 | Supporting circuitry and interconnect |
| U13 | ATM90E32AS | 4 | SPI, radio, and storage |
| X2 | 16.384 MHz | 4 | SPI, radio, and storage |
| C61 | 100n 10V | 4 | Supporting circuitry and interconnect |
| C60 | 22u 6V3 | 4 | Supporting circuitry and interconnect |
| C62 | 22u 6V3 | 4 | Supporting circuitry and interconnect |
| C63 | 100n 10V | 4 | Supporting circuitry and interconnect |
| C65 | 100n 10V | 4 | SPI, radio, and storage |
| R93 | DNP | 4 | Supporting circuitry and interconnect |
| JP37 | 2P | 4 | SPI, radio, and storage |
| JP40 | 2P | 4 | SPI, radio, and storage |
| JP29 | 3P | 4 | SPI, radio, and storage |
| JP32 | 3P | 4 | SPI, radio, and storage |
| R85 | 5K1 | 4 | Supporting circuitry and interconnect |
| R89 | 5K1 | 4 | Supporting circuitry and interconnect |
| R75 | 2R4 | 4 | Supporting circuitry and interconnect |
| R82 | 2R4 | 4 | Supporting circuitry and interconnect |
| C66 | 18n | 4 | SPI, radio, and storage |
| R83 | 1K0 | 4 | SPI, radio, and storage |
| R76 | 1K0 | 4 | SPI, radio, and storage |
| R84 | 1K0 | 4 | Supporting circuitry and interconnect |
| R77 | 1K0 | 4 | Supporting circuitry and interconnect |
| C68 | 18n | 4 | Supporting circuitry and interconnect |
| C64 | 18n | 4 | Supporting circuitry and interconnect |
| JP26 | 3P | 4 | Supporting circuitry and interconnect |
| JP28 | 3P | 4 | Supporting circuitry and interconnect |
| JP25 | 3P | 4 | Supporting circuitry and interconnect |
| JP27 | 3P | 4 | Supporting circuitry and interconnect |
| C67 | 18n | 4 | SPI, radio, and storage |
| R86 | 2R4 | 4 | Supporting circuitry and interconnect |
| R90 | 2R4 | 4 | Supporting circuitry and interconnect |
| C72 | 18n | 4 | SPI, radio, and storage |
| R91 | 1K0 | 4 | SPI, radio, and storage |
| R87 | 1K0 | 4 | SPI, radio, and storage |
| R92 | 1K0 | 4 | Supporting circuitry and interconnect |
| R88 | 1K0 | 4 | Supporting circuitry and interconnect |
| C74 | 18n | 4 | Supporting circuitry and interconnect |
| C71 | 18n | 4 | Supporting circuitry and interconnect |
| JP31 | 3P | 4 | Supporting circuitry and interconnect |
| JP34 | 3P | 4 | Supporting circuitry and interconnect |
| JP30 | 3P | 4 | Supporting circuitry and interconnect |
| JP33 | 3P | 4 | Supporting circuitry and interconnect |
| C73 | 18n | 4 | SPI, radio, and storage |
| R94 | 2R4 | 4 | Supporting circuitry and interconnect |
| R97 | 2R4 | 4 | Supporting circuitry and interconnect |
| C76 | 18n | 4 | SPI, radio, and storage |
| R98 | 1K0 | 4 | SPI, radio, and storage |
| R95 | 1K0 | 4 | SPI, radio, and storage |
| R99 | 1K0 | 4 | Supporting circuitry and interconnect |
| R96 | 1K0 | 4 | Supporting circuitry and interconnect |
| C78 | 18n | 4 | Supporting circuitry and interconnect |
| C75 | 18n | 4 | Supporting circuitry and interconnect |
| JP36 | 3P | 4 | Supporting circuitry and interconnect |
| JP39 | 3P | 4 | Supporting circuitry and interconnect |
| JP35 | 3P | 4 | Supporting circuitry and interconnect |
| JP38 | 3P | 4 | Supporting circuitry and interconnect |
| C77 | 18n | 4 | SPI, radio, and storage |
| TB9 | TB2-GY | 4 | Supporting circuitry and interconnect |
| TB10 | TB2-GY | 4 | Supporting circuitry and interconnect |
| TB11 | TB2-GY | 4 | Supporting circuitry and interconnect |
| C44 | 22u 6V3 | 3 | Supporting circuitry and interconnect |
| C45 | 100n 10V | 3 | Supporting circuitry and interconnect |
| U12 | ATM90E32AS | 3 | SPI, radio, and storage |
| X1 | 16.384 MHz | 3 | SPI, radio, and storage |
| C36 | 100n 10V | 3 | Supporting circuitry and interconnect |
| C35 | 22u 6V3 | 3 | Supporting circuitry and interconnect |
| C37 | 22u 6V3 | 3 | Supporting circuitry and interconnect |
| C38 | 100n 10V | 3 | Supporting circuitry and interconnect |
| C41 | 100n 10V | 3 | SPI, radio, and storage |
| C54 | 18n | 3 | SPI, radio, and storage |
| C55 | 18n | 3 | SPI, radio, and storage |
| C56 | 18n | 3 | SPI, radio, and storage |
| C57 | 18n | 3 | SPI, radio, and storage |
| C58 | 18n | 3 | SPI, radio, and storage |
| C59 | 18n | 3 | SPI, radio, and storage |
| R65 | DNP | 3 | Supporting circuitry and interconnect |
| R72 | 1K0 | 3 | SPI, radio, and storage |
| R73 | 1K0 | 3 | SPI, radio, and storage |
| R74 | 1K0 | 3 | SPI, radio, and storage |
| JP21 | 2P | 3 | SPI, radio, and storage |
| JP22 | 2P | 3 | SPI, radio, and storage |
| JP11 | 3P | 3 | SPI, radio, and storage |
| JP14 | 3P | 3 | SPI, radio, and storage |
| R57 | 5K1 | 3 | Supporting circuitry and interconnect |
| R61 | 5K1 | 3 | Supporting circuitry and interconnect |
| JP23 | 2P | 3 | SPI, radio, and storage |
| JP24 | 2P | 3 | SPI, radio, and storage |
| R47 | 2R4 | 3 | Supporting circuitry and interconnect |
| R54 | 2R4 | 3 | Supporting circuitry and interconnect |
| C40 | 18n | 3 | SPI, radio, and storage |
| R55 | 1K0 | 3 | SPI, radio, and storage |
| R48 | 1K0 | 3 | SPI, radio, and storage |
| R56 | 1K0 | 3 | Supporting circuitry and interconnect |
| R49 | 1K0 | 3 | Supporting circuitry and interconnect |
| C43 | 18n | 3 | Supporting circuitry and interconnect |
| C39 | 18n | 3 | Supporting circuitry and interconnect |
| JP8 | 3P | 3 | Supporting circuitry and interconnect |
| JP10 | 3P | 3 | Supporting circuitry and interconnect |
| JP7 | 3P | 3 | Supporting circuitry and interconnect |
| JP9 | 3P | 3 | Supporting circuitry and interconnect |
| C42 | 18n | 3 | SPI, radio, and storage |
| R58 | 2R4 | 3 | Supporting circuitry and interconnect |
| R62 | 2R4 | 3 | Supporting circuitry and interconnect |
| C47 | 18n | 3 | SPI, radio, and storage |
| R63 | 1K0 | 3 | SPI, radio, and storage |
| R59 | 1K0 | 3 | SPI, radio, and storage |
| R64 | 1K0 | 3 | Supporting circuitry and interconnect |
| R60 | 1K0 | 3 | Supporting circuitry and interconnect |
| C49 | 18n | 3 | Supporting circuitry and interconnect |
| C46 | 18n | 3 | Supporting circuitry and interconnect |
| JP13 | 3P | 3 | Supporting circuitry and interconnect |
| JP16 | 3P | 3 | Supporting circuitry and interconnect |
| JP12 | 3P | 3 | Supporting circuitry and interconnect |
| JP15 | 3P | 3 | Supporting circuitry and interconnect |
| C48 | 18n | 3 | SPI, radio, and storage |
| R66 | 2R4 | 3 | Supporting circuitry and interconnect |
| R69 | 2R4 | 3 | Supporting circuitry and interconnect |
| C51 | 18n | 3 | SPI, radio, and storage |
| R70 | 1K0 | 3 | SPI, radio, and storage |
| R67 | 1K0 | 3 | SPI, radio, and storage |
| R71 | 1K0 | 3 | Supporting circuitry and interconnect |
| R68 | 1K0 | 3 | Supporting circuitry and interconnect |
| C53 | 18n | 3 | Supporting circuitry and interconnect |
| C50 | 18n | 3 | Supporting circuitry and interconnect |
| JP18 | 3P | 3 | Supporting circuitry and interconnect |
| JP20 | 3P | 3 | Supporting circuitry and interconnect |
| JP17 | 3P | 3 | Supporting circuitry and interconnect |
| JP19 | 3P | 3 | Supporting circuitry and interconnect |
| C52 | 18n | 3 | SPI, radio, and storage |
| TB6 | TB2-GY | 3 | Supporting circuitry and interconnect |
| TB7 | TB2-GY | 3 | Supporting circuitry and interconnect |
| TB8 | TB2-GY | 3 | Supporting circuitry and interconnect |
| D22 | Red | 4 | Supporting circuitry and interconnect |
| D23 | Green | 4 | Supporting circuitry and interconnect |
| D24 | Blue | 4 | Supporting circuitry and interconnect |
| D25 | Yellow | 4 | Supporting circuitry and interconnect |
| R78 | 5K1 | 4 | SPI, radio, and storage |
| R79 | 5K1 | 4 | SPI, radio, and storage |
| R80 | 5K1 | 4 | SPI, radio, and storage |
| R81 | 5K1 | 4 | SPI, radio, and storage |
| CFA1 | TP | 3 | SPI, radio, and storage |
| CFA2 | TP | 3 | SPI, radio, and storage |
| ZXA0 | TP | 3 | SPI, radio, and storage |
| WOA | TP | 3 | SPI, radio, and storage |
| CFA3 | TP | 3 | SPI, radio, and storage |
| CFA4 | TP | 3 | SPI, radio, and storage |
| ZXA1 | TP | 3 | SPI, radio, and storage |
| ZXA2 | TP | 3 | SPI, radio, and storage |
| IRQA0 | TP | 3 | SPI, radio, and storage |
| IRQA1 | TP | 3 | SPI, radio, and storage |
| VP1P | TP | 3 | SPI, radio, and storage |
| VP2P | TP | 3 | SPI, radio, and storage |
| VP3P | TP | 3 | SPI, radio, and storage |
| RST_ATM | TP | 3 | SPI, radio, and storage |
| CFB1 | TP | 4 | SPI, radio, and storage |
| CFB2 | TP | 4 | SPI, radio, and storage |
| ZXB0 | TP | 4 | SPI, radio, and storage |
| CFB3 | TP | 4 | SPI, radio, and storage |
| CFB4 | TP | 4 | SPI, radio, and storage |
| ZXB1 | TP | 4 | SPI, radio, and storage |
| ZXB2 | TP | 4 | SPI, radio, and storage |
| IRQB0 | TP | 4 | SPI, radio, and storage |
| IRQB1 | TP | 4 | SPI, radio, and storage |
| Z1 | BZX584C3V3 | 2 | Supporting circuitry and interconnect |
| R43 | 16K2 | 2 | Supporting circuitry and interconnect |
| R45 | 5K1 | 2 | Controller and host |
| R44 | 5K1 | 2 | Controller and host |
| D16 | RB168VAM150 | 2 | Supporting circuitry and interconnect |
| D14 | RB168VAM150 | 2 | Supporting circuitry and interconnect |
| JP5 | 3P | 1 | Supporting circuitry and interconnect |
| D2 | Green | 2 | Serial interfaces and programming |
| WOB | TP | 4 | SPI, radio, and storage |
| GPIO5 | TP | 2 | Controller and host |
| C79 | 100n 10V | 1 | Supporting circuitry and interconnect |
| SJ1 | PAD-SJ1W | 2 | GPIO, analogue, and local control |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Schematic-Diagram)
- [I2C](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/I2C)
