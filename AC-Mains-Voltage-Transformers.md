# AC Mains Voltage Transformers

The table below illustrates some of the available mains transformers that may be used for voltage sensing and/or powering the board, provided the transformer has a suitable VA rating.

> **Note:** Mains voltage is dangerous. Have a competent person carry out any mains-side electrical work. For a solder-free installation, choose a chassis-mounted, other panel-mounted, or DIN-rail transformer with screw terminals. Check the datasheet for the exact model to confirm the terminal type. [HSE electrical safety guidance](https://www.hse.gov.uk/Electricity/withequip.htm)

<!-- transformer-analysis-links -->
## Transformer analysis and measured comparisons

See [AC Mains Transformer Analysis](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis) for the recorded setup, transformer comparisons, off-load voltages, waveform/THD examples and the meaning of the gain settings.

- The measurements were made on **IPEM S3-AI**, not this board. Check this board's metering IC, divider, input limits and control wiring before applying the method or selecting a transformer.
- SPI RMS calibration and raw-waveform DMA capability are different features. Do not assume an ATM90E32AS board supports the ATM90E36A streaming mode or runs the S3 firmware unchanged.
- [Related IPEM/EPEM voltage and transformer pages](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#other-ipem-and-epem-monitors) link the corresponding board-specific guides.

<!-- /transformer-analysis-links -->


## Transformer examples

A dash indicates a value that was unavailable in the source table. Values marked † are calculated by multiplying the listed secondary voltage by the listed secondary current in amperes. These values are not manufacturer-published values.

| Manufacturer | <span style="white-space: nowrap">Part</span> | PRI<br>(V AC) | SEC<br>(V AC) | VA | Current | Off-load*<br>(V AC) | THD est.<br>(%) | Notes |
|---|---|---:|---:|---:|---|---:|---:|---|
| ASN | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">AF2006-E-0035-090-S</span> | 230 | 9 | <span style="white-space: nowrap">0.35</span> | 39 mA | 14.5 | — | PCB |
| ASN | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">AF2006-E-0035-120-S</span> | 230 | 12 | <span style="white-space: nowrap">0.35</span> | 39 mA | 19.5 | — | PCB |
| ASN | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">AF2006-U-0035-090-S</span> | 115 | 9 | <span style="white-space: nowrap">0.35</span> | 39 mA | 14.5 | — | PCB |
| ASN | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">AF2006-U-0035-120-S</span> | 115 | 12 | <span style="white-space: nowrap">0.35</span> | 39 mA | 19.5 | — | PCB |
| BLOCK | <span id="transformer-block-vb035112"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">VB 0,35/1/12</span> | 230 | 12 | <span style="white-space: nowrap">0.35</span> | 29 mA | 20.26 initial;<br>19.0 return | 29.86* (on)<br>25.33* (off)<br>23.88* (return)<br>OOR series | <strong>Not recommended:</strong> high distortion and observed off-load heating (~40 C, my estimate). Initial input above range. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-block">Analysis</a>. |
| Carel | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">TRA12UN100</span> | 240 | 12 | <span style="white-space: nowrap">3</span> | 300 mA | 13.8 | — | Chassis |
| Carel | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">TRA12UN111</span> | 110 | 12 | <span style="white-space: nowrap">3</span> | 300 mA | 13.8 | — | Chassis |
| Unconfirmed | <span id="transformer-bl-12v1000"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">BL-12V1000</span> | 230-240 | 12 | 12 | 1 A | 15.1* | 4.61* | 12 VA on label; legacy CBE attribution unverified. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-bl">Analysis</a>. |
| China | <span id="transformer-blue-12v-60ma"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">—</span> | 220 | 12 | <span style="white-space: nowrap">0.72</span> | 60 mA | 14.92* | 12.95* | Blue PCB; no maker/model shown; 0.72 VA calculated. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-blue">Analysis</a>. |
| Fusebox | <span id="transformer-abtr-8v"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">ABTR</span> | 220 | 8 | <span style="white-space: nowrap">8 †</span> | 1 A | 11.8* | 5.16* | DIN; tested at 1x. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-abtr8">Analysis</a>. |
| Fusebox | <span id="transformer-abtr-12v"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">ABTR</span> | 220 | 12 | <span style="white-space: nowrap">8.04 †</span> | 0.67 A | 16.7* | 5.38* | DIN; tested at 1x. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-abtr8">Analysis</a>. |
| Fusebox | <span id="transformer-abtr-24v"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">ABTR</span> | 220 | 24 | — | — | 29.2 (ref.) | N/A | External reference only; never applied to IPEM. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-abtr8">Analysis</a>. |
| Greenbrook | <span id="transformer-dat01a-4v"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">DAT01A</span> | 220 | 4 | — | — | 6.3* | 5.29* (2x)<br>5.23* (4x) | SWITCHED unit; 4 V tap confirmed; current/VA unconfirmed. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-dat4">Analysis</a>. |
| Greenbrook | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">DAT01A</span> | 220 | 8 | <span style="white-space: nowrap">8 †</span> | 1 A | — | — | Mounted |
| Greenbrook | <span id="transformer-dat01a-12v"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">DAT01A</span> | 220 | 12 | <span style="white-space: nowrap">12 †</span> | 1 A | 18.6* | 4.96* | CAL unit baseline; separate from SWITCHED unit. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-cal">Analysis</a>. |
| Hammond | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">166E12</span> | 115 | 12 | <span style="white-space: nowrap">1.8</span> | 150 mA | — | — | Leaded Chassis |
| Myrra | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">44087</span> | 230 | 12 | <span style="white-space: nowrap">1.5</span> | — | 18.5 | — | PCB |
| Vigortronix | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">VTX-121-3832-209</span> | 230 | 9 + 9 | <span style="white-space: nowrap">3.2</span> | 177 mA | — | — | PCB |
| Vigortronix | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">VTX-121-3832-212</span> | 230 | 12 + 12 | <span style="white-space: nowrap">3.2</span> | 133 mA | — | — | PCB |
| Vigortronix | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">VTX-121-3840-209</span> | 230 | 9 + 9 | <span style="white-space: nowrap">4</span> | 220 mA | — | — | PCB |
| Vigortronix | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">VTX-121-3840-212</span> | 230 | 12 + 12 | <span style="white-space: nowrap">4</span> | 167 mA | — | — | PCB |
| Vigortronix | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">VTX-126-006-412</span> | 2 × 115 | 12 + 12 | <span style="white-space: nowrap">6</span> | — | — | — | Chassis |
| Wenzhou (unit label) | <span id="transformer-wenzhou-12v-2va"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">—</span> | 220 | 12 | <span style="white-space: nowrap">2</span> | — | 13.8* | 5.96* | Fixed 241 V reference; legacy WLE attribution unverified. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-w2">Analysis</a>. |
| Wenzhou (unit label) | <span id="transformer-wenzhou-12v-1va"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">EI28×14</span> | 220 | 12 | <span style="white-space: nowrap">1</span> | — | 13.7* | 6.56* | Fixed 242 V reference; EI28x14 / WLE mapping provisional. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-w1">Analysis</a>. |
| Zettler | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">BV301S09012</span> | 110 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 12.5 | — | Brown PCB |
| Zettler | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">BV301S12012</span> | 230 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 16.6 | — | Brown PCB |
| Zettler | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">BV302S09012</span> | 230 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 12.5 | — | Brown PCB |
| Zettler | <span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">BV302S12012</span> | 230 | 9 | <span style="white-space: nowrap">1.2</span> | 133 mA | 16.6 | — | Brown PCB |
| EBERLE | <span id="transformer-eberle-bv33287"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">BV33287</span> | 220 | 14 + 14 | 2 x 0.9 | ~64 mA per winding (calculated) | 22.4 each (OCV) | 3.95*<br>OOR | <strong>OUT OF RANGE: 22.4 V.</strong> 220 V / 2 x 0.9 VA on label; no auto calibration. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-eberle">Analysis</a>. |
| Caixing / Profuse retailer | <span id="transformer-cx-4120"></span><span style="white-space: nowrap; overflow-wrap: normal; word-break: normal">CX-4120</span> | 220 | 12 | 4.99 † | 416 mA | 15.4* | 4.80* | Chassis; label 5 W; supplier 416 mA; 50 Hz. <a href="https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis#results-cx">Analysis</a>. |
| Example | Measurement | 90 V, 60 Hz | 250 V, 50 Hz |
| --- | --- | ---: | ---: |
| 12 V | Magnetising current | 2.2 mA | 16.4 mA |
| 12 V | OCV, output 1 | 5.71 V | 15.77 V |
| 12 V | OCV, output 2 | 5.71 V | 15.77 V |
| 9 V | Magnetising current | 2.4 mA | 16.5 mA |
| 9 V | OCV, output 1 | 4.46 V | 12.33 V |
| 9 V | OCV, output 2 | 4.46 V | 12.33 V |

## Vigortronix 12 V and 9 V transformer examples for Japan and the UK/EU

These measurements are for the primary test conditions shown. OCV means open-circuit voltage.

At the 90 V, 60 Hz test point for Japan, the secondary voltage is low for voltage sensing. The 12 V transformer may still provide enough signal. Check that the board reports a stable reading at the actual supply voltage. The voltage scale is for reference and guidance only.

| Example | Measurement | 90 V, 60 Hz | 250 V, 50 Hz |
| --- | --- | ---: | ---: |
| 12 V | Magnetising current | 2.2 mA | 16.4 mA |
| 12 V | OCV, output 1 | 5.71 V | 15.77 V |
| 12 V | OCV, output 2 | 5.71 V | 15.77 V |
| 9 V | Magnetising current | 2.4 mA | 16.5 mA |
| 9 V | OCV, output 1 | 4.46 V | 12.33 V |
| 9 V | OCV, output 2 | 4.46 V | 12.33 V |

## Transformer connection diagram

![Transformer Connections](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/IPEM%20SIX%20AC%20Input.png)

[Transformer Connections PDF](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/IPEM%20SIX%20AC%20Input.pdf)

[Back to AC Mains Voltage Sense Input](AC-Mains-Voltage-Sense-Input)

DitroniX.net


The starred off-load voltages and THD estimates come from my [IPEM S3-AI transformer analysis](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis). They describe that sensing setup, not an operating-range approval or calibration for this board. Check the board-specific input limits and calibration requirements.

DitroniX.net
