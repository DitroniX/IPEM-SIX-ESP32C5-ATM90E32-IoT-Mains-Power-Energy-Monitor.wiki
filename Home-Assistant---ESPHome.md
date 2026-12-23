Use ESPHome to connect IPEM SIX to Home Assistant and expose its energy-monitoring readings as Home Assistant entities. The [DitroniX Home Assistant and ESPHome area](https://docs.ditronix.net/projects/home-assistant/) brings together setup guidance, YAML examples and supporting components for DitroniX boards.

## IPEM SIX examples

The provided IPEM SIX configurations target the **ESP32-C5** board with **two ATM90E32 metering devices**. The main examples are based on **single-phase monitoring with six current channels**; check the selected YAML and its README for the functions and wiring it supports.

| Resource | What it provides |
| --- | --- |
| [IPEM SIX ESPHome examples](https://docs.ditronix.net/code/Home-Assistant-Dev/YAML%20Examples/IPEM%20SIX/) | Board-specific YAML configurations, setup notes, firmware overview and dashboard information. |
| [IPEM SIX basic examples](https://docs.ditronix.net/code/Home-Assistant-Dev/YAML%20Examples/IPEM%20SIX/Basic%20Examples/) | Smaller examples for checking the two metering devices and the RGB LED before using the fuller configuration. |
| [Home Assistant and ESPHome guide](https://docs.ditronix.net/projects/home-assistant/) | General DitroniX integration guidance and the wider example collection. |

## ESPHome component support

**ATM90E32 is supported directly within ESPHome** through the built-in [`atm90e32` sensor platform](https://esphome.io/components/sensor/atm90e32/). IPEM SIX uses two instances of this platform, one for each metering device, sharing the SPI bus with separate chip-select signals.

The IPEM SIX examples do **not** require the DitroniX `components/ATM90E36` external component. That component is for ATM90E36-based boards, such as EPEM E36; it is not the component used by the SIX metering devices.

For the board's other devices and interfaces, see [Board devices and functions](https://docs.ditronix.net/projects/ipem-six/Board-Devices-and-Functions). Use the selected YAML to identify which of those devices the example actually configures.

## Getting started

1. Open the [IPEM SIX example collection](https://docs.ditronix.net/code/Home-Assistant-Dev/YAML%20Examples/IPEM%20SIX/) and read the accompanying README before choosing a YAML file.
2. Check the board revision, jumper settings, sensor connections, SPI pins and chip-select signals against the board documentation. The examples target `esp32-c5-devkitc-1`.
3. Supply your own network credentials and API/OTA settings. Keep any required `!secret` values in your local `secrets.yaml`.
4. Review the mains frequency, sensor configuration and calibration values for your installation. Do not assume that a single-phase example also implements split-phase or three-phase operation.
5. Validate the configuration in ESPHome Device Builder before installing it, then add the device through the Home Assistant ESPHome integration.
