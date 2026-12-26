# DMA and waveform data — IPEM SIX

[DMA basics](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode) · [Measured waveform examples](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Waveform-Comparisons) · [Firmware and PC tools](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/) · [Transformer analysis](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis)

## What DMA means here

DMA means **Direct Memory Access**. It lets a receiving microcontroller move incoming data into memory with less CPU copying.

On the **ATM90E36A**, raw-data mode also changes the metering interface's bus roles: the meter streams ADC samples as SPI master and the host receives as slave. Ordinary metering uses the host as SPI master to read calculated registers. These roles need a coordinated handover; they must not drive the bus at the same time.

## Check which metering chip is fitted

| Data or task | ATM90E32AS / E32-based boards | ATM90E36A / E36-based boards |
|---|---|---|
| Ordinary monitoring | RMS voltage/current, frequency, power factor, power and energy registers, according to the fitted device. | RMS voltage/current, frequency, power factor, power and energy registers. |
| Fundamental/harmonic information | ATM90E32AS includes fundamental and aggregate harmonic active-power/energy registers. This is not an exported sampled waveform or a per-harmonic FFT trace. | Includes harmonic-related metering functions; raw samples can also support separate host-side waveform/harmonic analysis. |
| Raw waveform stream used in the S3 examples | No documented E36-style raw ADC DMA stream. Do not assume an E36 DMA example works on E32. | The raw-data interface can stream selected voltage/current inputs when properly configured and received. |
| Microcontroller SPI DMA | May help transfer ordinary SPI transactions; it cannot create raw samples the metering IC does not export. | May be used by the host receiver; hardware routing, frame format, buffering and timing still matter. |

**IPEM SIX uses two ATM90E32AS devices. EPEM has E32 and E36 variants.** The E32 metering registers remain useful for monitoring and fundamental/harmonic power or energy comparisons, but they are not the raw waveform samples shown in the S3 DMA plots. Check the fitted chip and board revision first.

## This board's control route

- **Meter capability:** Two ATM90E32AS devices: no documented E36-style raw DMA stream.
- **Documented hardware route:** Normal SPI metering; a generic schematic-symbol DMA label is not proof of a connected/supported streaming function.
- The S3 firmware is a worked example, not a drop-in port for other boards. Review pin mapping, mode selection, receiver support and electrical limits before adapting it.
- **GPIO42, JP9 removal and the illustrated PM0/PM1 positions are S3-AI-specific instructions.** Use this board's [devices and functions](https://docs.ditronix.net/projects/ipem-six/Board-Devices-and-Functions), schematics and jumper documentation for its own configuration.

Control-route notes for the other boards are schematic/document checks, not claims that the S3 firmware has been compiled or physically tested on them. Pin labels on a generic schematic symbol alone do not prove a connected function.

## Follow the examples

1. [Start with DMA basics](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Mode): purpose, bus roles and the S3 setup graphics.
2. [Set up a computer or Android terminal](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Computer-Setup), then [run the examples](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Examples). Prove SPI communication before switching to DMA.
3. [View the measured waveform comparisons](https://docs.ditronix.net/projects/ipem-s3-ai/ATM90E36A-DMA-Waveform-Comparisons) and their saved capture data.
4. [Browse the firmware and PC tools](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/) and [how the code works](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/DMA/WIP/docs/_files/CODE_TOUR.md/). The S3 repository is the maintained home for these examples.
5. [Read the transformer analysis](https://docs.ditronix.net/projects/ipem-s3-ai/AC-Mains-Transformer-Analysis), [use its dedicated utility](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Code/Tools/Transformer-Analysis/) or [download its test samples and settings](https://docs.ditronix.net/code/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor/Documents/AC-Mains-Transformer-Analysis/).

Raw counts require suitable scaling, calibration and timing verification before being treated as engineering measurements. A waveform THD estimate is not a voltage-error percentage or proof of transformer accuracy. The transformer utility targets S3-AI; the principles can inform other boards after their separate hardware checks.

**Electrical safety:** isolate every supply before changing connections or jumpers. Mains work requires suitable training and competence. Keep the board's input limits separate from software gain/calibration. See this board's [voltage sense input](https://docs.ditronix.net/projects/ipem-six/AC-Mains-Voltage-Sense-Input) and [transformer guide](https://docs.ditronix.net/projects/ipem-six/AC-Mains-Voltage-Transformers).

## Related monitor pages

[IPEM S3-AI](https://docs.ditronix.net/projects/ipem-s3-ai/DMA-Overview) · [IPEM SIX](https://docs.ditronix.net/projects/ipem-six/DMA-Overview) · [IPEM Plus](https://docs.ditronix.net/projects/ipem-plus/DMA-Overview) · [EPEM](https://docs.ditronix.net/projects/epem/DMA-Overview) · [IPEM NB-IoT](https://docs.ditronix.net/projects/ipem-nb-iot/DMA-Overview) · [IPEM PiHat](https://docs.ditronix.net/projects/ipem-pihat/DMA-Overview) · [IPEM Power and Energy Monitor](https://docs.ditronix.net/projects/ipem/DMA-Overview)

## Device references

- [Microchip ATM90E32AS datasheet](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46003-SE-M90E32AS-Datasheet.pdf): metering/measurement registers, including fundamental/harmonic active power and energy.
- [Microchip ATM90E36A datasheet](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf): metering functions and raw-data interface.

DitroniX.net
