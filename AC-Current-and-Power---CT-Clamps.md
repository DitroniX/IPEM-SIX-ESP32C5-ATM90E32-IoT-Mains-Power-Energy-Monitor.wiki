[Back to IPEM SIX AC Current and Power Monitoring](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

## Quick start with a 100 A / 50 mA clamp

Use the **YHDC SCT-013-000 (100 A / 50 mA, current output)** or an equivalent clamp. This is the standard IPEM/EPEM calibration reference.

1. With power off, configure the desired current input for a conventional CT. Use the CT position on the selected channel and connect to its terminal pair. Match the bank and phase to the correct one of the two metering ICs. [IPEM SIX board settings](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations)
2. With the circuit de-energized, close the clamp fully around **one insulated conductor** and follow the polarity marking. For power readings, pair it with the matching voltage phase.
3. Run the board’s firmware or host application in CT mode. Apply a known load and check the current reading and power direction. Calibrate against a reference meter for accurate readings.

For a full **0–100 A** readout, see [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values).

**On this page** · [Choose a CT](#choose-a-ct) · [Voltage-output clamps](#voltage-output-clamps) · [Wiring](#wiring-and-input-design) · [Troubleshooting](#checking-for-saturation-and-reporting-limits)

## Choose a CT

For the standard CT input, choose a **current-output clamp**. Its secondary current flows through the onboard burden resistor, which converts that current to the voltage read by the ADC.

### Ratings

Choose the primary rating for the highest expected current and check the specified accuracy at the low end of your range. A higher-rated CT gives less signal at light loads for the same secondary rating. Peaks or a load beyond the rated range can saturate the core and distort readings.

### Lower-current CT clamps (5–60 A)

#### Choosing a current-output clamp

For a low-current branch circuit, size the clamp for the highest expected RMS current.

A current-output CT rated for **50 mA RMS** at that primary current uses the same nominal input span as the reference 100 A / 50 mA clamp.

For example, a **20 A / 50 mA** CT has a **400:1 current ratio** and a nominal **1:400 primary-to-secondary turns ratio** with one primary pass. At 5 A it delivers 12.5 mA, compared with 2.5 mA from the 100 A / 50 mA clamp. Choose a CT whose specified accuracy and permitted burden cover the application, then calibrate the channel.

#### Lower-current clamp examples

The lower-current rows use **1× display scaling**. The **100 A / 50 mA reference row** uses **2×** for full-range readout. **1× means no extra scaling in the application.** The driver divides the raw `Irms` count by 1,000, and the application displays that value in amps. For example, **20,000 counts → 20.000 A**. In the high-current table, a separate multiplier converts the driver reading to primary amps. For example, **25,000 counts → 25.000 A × 8 → 200 A**. See [Using the register guide values](#using-the-register-guide-values) for the calibration assumptions.

<details open>
<summary><strong>Lower-current clamp comparison</strong></summary>

<table width="100%">
  <thead>
    <tr>
      <th width="190">Example clamp or rating</th>
      <th width="105">Nominal primary span</th>
      <th width="125">Rated output and ratio</th>
      <th width="270">Suitability on IPEM SIX</th>
      <th width="120">Starting <code>Igain</code><br>Decimal / hex</th>
      <th width="190">Target <code>Irms</code><br>Counts at rated current</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>20 A / 50 mA current-output CT (target specification)</td>
      <td>0–20 A</td>
      <td>50 mA, 400:1 current ratio</td>
      <td>Suitable in standard CT mode when the board burden and leads meet the CT specification.</td>
      <td>7,700<br><code>0x1A2C</code></td>
      <td>20,000</td>
    </tr>
    <tr>
      <td>YHDC SCT010T, 20 A / 20 mA version</td>
      <td>0–20 A</td>
      <td>20 mA, 1,000:1 current ratio</td>
      <td>Candidate for standard CT mode. Check the specified 10 Ω sampling resistance against the board burden and leads, then verify calibration and low-current readings.</td>
      <td>19,250<br><code>0x4B32</code></td>
      <td>20,000</td>
    </tr>
    <tr>
      <td>YHDC SCT010T, 50 A / 50 mA version</td>
      <td>0–50 A</td>
      <td>50 mA, 1,000:1 current ratio</td>
      <td>Candidate for standard CT mode. Check the specified 10 Ω sampling resistance against the board burden and leads.</td>
      <td>19,250<br><code>0x4B32</code></td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>YHDC SCT-013-005, -010, -020, -030 or -050</td>
      <td>0–5, 0–10, 0–20, 0–30 or 0–50 A, respectively</td>
      <td>1 V RMS at the rated current</td>
      <td>Requires a compatible high-impedance voltage interface with suitable scaling.</td>
      <td>Calibrate with fitted voltage interface</td>
      <td>1,000 counts per primary amp at 1&#215; display scaling, within the verified input range</td>
    </tr>
    <tr>
      <td>OPCT10AL, 60 A / 1 V jack version</td>
      <td>0–60 A</td>
      <td>1 V RMS at 60 A</td>
      <td>Requires the same voltage-interface checks. Confirm the output marked on the clamp.</td>
      <td>Calibrate with fitted voltage interface</td>
      <td>1,000 counts per primary amp at 1&#215; display scaling, within the verified input range</td>
    </tr>
    <tr>
      <td>OPCT10AL, 60 A wired version marked 1,000:1</td>
      <td>0–60 A</td>
      <td>60 mA calculated at 60 A if it is the current-output version</td>
      <td>Verify the exact variant and burden rating. It reaches the nominal 50 mA board design target at 50 A. Use the full 60 A span only if the board and gain setting are verified for it.</td>
      <td>19,250<br><code>0x4B32</code><br>If current-output</td>
      <td>60,000 if the full 60 A span is verified</td>
    </tr>
    <tr>
      <td><strong>YHDC SCT-013-000, 100 A / 50 mA</strong><br>Standard IPEM/EPEM reference</td>
      <td>0–100 A</td>
      <td>50 mA, 2,000:1 current ratio</td>
      <td>Use standard CT mode with the onboard burden. For full-range readout, use the recommended starting gain and a 2× application multiplier.</td>
      <td><strong>19,250</strong><br><code>0x4B32</code></td>
      <td>50,000 at 100 A with 2× display scaling</td>
    </tr>
  </tbody>
</table>

</details>

The FliX Lite E32 fixture coefficient is **38,500** (`0x9664`). Verify a valid PGA setting and calibrate before using that number. If that value is calibrated for the fitted clamp, halve it to **19,250** (`0x4B32`) as the recommended starting point for 0–100 A readout. Confirm both the gain and the 2× readout against a reference current.

[YHDC SCT010T specification](https://manuals.plus/m/daef96a17f94194b398eb4f0b6131104c3dc9f19e4ed6ca7939956e19e883c93) · [YHDC SCT-013 series datasheet](https://www.electronicoscaldas.com/datasheet/SCT-013-Series_YHDC.pdf#page=1)

### High-current CT clamps (100–500 A)

For the standard IPEM SIX CT input with its onboard burden, choose a **current-output CT rated for 50 mA RMS at its rated primary current**. The YHDC SCT-013-000 (100 A / 50 mA) is the reference example. For higher primary currents, use the same secondary rating and calibrate each channel for the fitted CT.

<details open>
<summary><strong>High-current clamp comparison</strong></summary>

<table width="100%">
  <thead>
    <tr>
      <th width="145">Nominal primary span (A RMS)</th>
      <th width="165">CT rating (primary / secondary)</th>
      <th width="145">Current ratio (primary:secondary)</th>
      <th width="145">Turns ratio (primary:secondary)</th>
      <th width="110">Starting <code>Igain</code><br>Decimal / hex</th>
      <th width="125">Display multiplier</th>
      <th width="165">Target <code>Irms</code><br>Counts at rated current</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0–100 A</td>
      <td>100 A / 50 mA</td>
      <td>2,000:1</td>
      <td>1:2,000</td>
      <td>19,250<br><code>0x4B32</code></td>
      <td>2&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–200 A</td>
      <td>200 A / 50 mA</td>
      <td>4,000:1</td>
      <td>1:4,000</td>
      <td>19,250<br><code>0x4B32</code></td>
      <td>4&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–300 A</td>
      <td>300 A / 50 mA</td>
      <td>6,000:1</td>
      <td>1:6,000</td>
      <td>19,250<br><code>0x4B32</code></td>
      <td>6&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–400 A</td>
      <td>400 A / 50 mA</td>
      <td>8,000:1</td>
      <td>1:8,000</td>
      <td>19,250<br><code>0x4B32</code></td>
      <td>8&#215;</td>
      <td>50,000</td>
    </tr>
    <tr>
      <td>0–500 A</td>
      <td>500 A / 50 mA</td>
      <td>10,000:1</td>
      <td>1:10,000</td>
      <td>19,250<br><code>0x4B32</code></td>
      <td>10&#215;</td>
      <td>50,000</td>
    </tr>
  </tbody>
</table>

</details>

#### Using the register guide values

The register values in these tables are worked examples based on the standard 100 A / 50 mA clamp, a 4.8 Ω burden, a calibrated `Igain` of **38,500 (`0x9664`)**, and an unchanged, valid PGA configuration. Verify the actual PGA setting and recalibrate before using these values. For a current-output CT on the same input path:

`Starting Igain ≈ 38500 × (50 mA / rated secondary mA) × (rated primary A / 100 A) ÷ display multiplier`

Use `IgainA` (`0x62`) for phase A, `IgainB` (`0x66`) for phase B and `IgainC` (`0x6A`) for phase C. Select the correct IC bank first. The unsigned upper RMS word, `IrmsA` (`0xDD`) for phase A, targets **primary amps × 1000 ÷ display multiplier**. It can hold **65,535 counts**. Multiply the driver's reading in amps by the display multiplier once.

For voltage-output clamps, measure and calibrate with the actual voltage interface and gain in place. At **20 A** on a 60 A / 1 V clamp, for example, the nominal clamp output is **333 mV RMS**. With a 1× display multiplier, the register target is **20,000 counts** if the signal path has enough headroom. Verify headroom at the maximum expected current before calibrating the range. [Metering register reference](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32-Registers) · [Firmware calibration examples](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values)

The high-current table targets **50,000 counts** at rated current so the raw `Irms` word has headroom. For example, a 400 A / 50 mA CT starts with `Igain = 19250` (`0x4B32`) and an **8×** display multiplier. At 200 A it delivers 25 mA, targeting **25,000 counts** and a displayed **200 A**.

#### Current and turns ratios

The ratios assume one pass of the primary conductor through the CT. Each row maps its nominal primary span to **0–50 mA RMS** at the IPEM SIX input. For example, a 400 A / 50 mA CT delivers about 25 mA at 200 A. Use 50 mA as the design target for the maximum expected measurement current.

#### Accuracy and burden

Choose the lowest primary rating that covers the maximum expected current.

Check the CT datasheet for its specified accuracy range, frequency and permitted burden, including the board burden and lead resistance.

The spans in the table are nominal. The lowest usable current depends on the CT, meter and calibration, and a higher primary rating produces less signal at low loads. Allow for peaks and verify that the meter input stays within range for the expected waveform.

#### Using a 5 A secondary

A **400 A / 5 A** CT requires an interposing metering CT or a suitable 5 A interface. A **5 A / 50 mA** interposing CT gives an overall 400 A / 50 mA rating. Verify the burden seen by both CTs and calibrate the complete assembly.

Keep a 5 A secondary connected to its rated burden or shorted via a CT shorting block whenever primary current can flow. [CT secondary and shorting guidance](https://www.se.com/us/en/faqs/FA125574/)

## Voltage-output clamps

### Using a 100 A / 1 V clamp at lower currents

A **100 A / 1 V** clamp, such as the YHDC SCT-013-000V, gives nominally **10 mV per amp** at its specified load. It gives about **50 mV at 5 A**, **100 mV at 10 A** and **200 mV at 20 A**.

A **20 A / 1 V** clamp gives five times the signal at the same current. Both clamp types have an internal burden. Check the CT datasheet for the winding ratio.

### Burden-free input and firmware settings

With power off, select the burden-free sensor path. Use the Rogowski position on the selected terminal pair. Match the bank and phase to the correct metering IC. Configure the integrator on that IC. [IPEM SIX board settings](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations) Check input loading, signal limits and waveform headroom before connecting a voltage-output clamp. Leave the IC integrator disabled for a voltage-output clamp.

### Estimated ADC clipping point

With **2× analogue PGA**, a **100 A / 1 V** clamp is expected to reach the ADC input limit at **about 36 A RMS**. The calculation divides the ADC limit of **360 mV RMS differential** by the clamp sensitivity of **10 mV/A**. It assumes a 50/60 Hz sine wave and approximately unity transfer through the traced analogue path at mains frequency.

<details open>
<summary><strong>PGA and clipping limits</strong></summary>

<table width="100%">
  <thead>
    <tr>
      <th width="310">Analogue PGA gain</th>
      <th width="310">ADC differential limit</th>
      <th width="380">Estimated primary current at the ADC limit</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1&#215;</td>
      <td>720 mV RMS</td>
      <td>72 A RMS</td>
    </tr>
    <tr>
      <td><strong>2&#215;</strong></td>
      <td><strong>360 mV RMS</strong></td>
      <td><strong>36 A RMS</strong></td>
    </tr>
    <tr>
      <td>4&#215;</td>
      <td>180 mV RMS</td>
      <td>18 A RMS</td>
    </tr>
  </tbody>
</table>

</details>

A 20 A sine-wave load gives about **200 mV RMS** at the clamp and has headroom at 2× under these assumptions. Allow for clamp tolerance and waveform peaks. The clipping point is an estimate and has yet to be measured on the IPEM SIX board. [ATM90E32AS electrical specifications](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46003-SE-M90E32AS-Datasheet.pdf#page=72)

### Bench test on IPEM SIX

<details open>
<summary><strong>Bench procedure and expected limits</strong></summary>

1. **Set up one channel.** With the board powered off, select the burden-free input path for the channel. Boot in CT processing mode and verify **2× analogue PGA** for the channel in `MMode1` (`0x34`). Use an isolated low-voltage bench setup.
2. **Sweep the input.** Disconnect the clamp from the channel. Apply a floating, zero-offset **50 or 60 Hz sine wave** from an isolated generator across the selected sensor input pair. Start at **100 mV RMS**, measured across the connected input. Increase in small steps, around **5–10 mV RMS** near **360 mV RMS**. Use an isolated differential probe or floating meter so neither input lead is grounded by the instrument.
3. **Record the limit.** Observe the raw ADC waveform if available. Record the highest terminal voltage with clean peaks and the first voltage where the peaks flatten. If only RMS readings are available, compare the reported current against the measured input voltage and record where it first departs from the low-level linear trend. Treat that result as an estimate, since a reporting limit can also cause flattening. Log the board revision, channel, frequency and gain readback.
4. **Convert the result to primary current.** Multiply the measured input limit in volts RMS by **100 A/V** for a 100 A / 1 V clamp or **60 A/V** for a 60 A / 1 V clamp. To verify the complete sensor chain, repeat with the clamp connected around a conductor driven by an isolated low-voltage AC current source. With multiple passes in the same direction, multiply the measured loop current by the number of passes to obtain the equivalent single-pass primary current.

<table width="100%">
  <thead>
    <tr>
      <th width="240">Voltage-output clamp</th>
      <th width="210">Nominal sensitivity</th>
      <th width="200">Output at 10 A RMS</th>
      <th width="350">Estimated limit if clipping starts at 360 mV RMS at the terminals</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>100 A / 1 V</td>
      <td>10 mV/A</td>
      <td>100 mV RMS</td>
      <td>36 A RMS</td>
    </tr>
    <tr>
      <td>60 A / 1 V</td>
      <td>16.7 mV/A</td>
      <td>167 mV RMS</td>
      <td>21.6 A RMS</td>
    </tr>
  </tbody>
</table>

The **60 A / 1 V** clamp gives about **67% more signal** at the same low current. It reaches the ADC limit at a lower primary current. Use the measured limit to set the range and leave headroom for peaks. [ATM90E36A ADC input limits](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46004-SE-M90E36A-Datasheet.pdf#page=73)

</details>

### Measuring up to 100 A

At 100 A the clamp delivers 1 V RMS. To measure its full range, use a verified high-impedance attenuator or voltage interface that keeps the signal at the ADC within the selected gain range, with headroom. Calibrate the assembled channel against a reference meter.

## Wiring and input design

### Atmel reference design check

On the reviewed IPEM SIX **1.2607.102** (bank A input 1 R47/R54 and bank B input 1 R75/R82), two **2.4 Ω** resistors form a **4.8 Ω differential burden** in CT mode. Each ADC input leg has a **1 kΩ / 18 nF** filter stage. Confirm the input path against your board revision. [ATM90E32AS application note](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46103-SE-M90E32AS-ApplicationNote.pdf#page=4)

### Cables

Follow the sensor maker’s lead-length and burden limits. Include the resistance of both leads in the CT burden check. Use twisted-pair wiring if an extension is required, and recheck low-current accuracy with the finished cable.

## Firmware settings

IPEM SIX uses two ATM90E32AS devices. Apply a setting to the IC serving the selected bank and channel. See [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values) for the verified firmware baseline, gain examples and bench method.

### Checking for saturation and reporting limits

At 100 A, the reference clamp produces about **240 mV RMS** across **4.8 Ω**. With 2× analogue PGA, the nominal differential ADC ceiling is **360 mV RMS** for a sine wave. If the reading stops tracking the reference, check the clamp waveform, ADC input and RMS register separately. A distorted clamp waveform can indicate CT saturation. A clean waveform with a reading that flattens or wraps may indicate a register or application limit. [ATM90E32AS gain and range guidance](https://www.microchip.com/content/dam/mchp/documents/OTH/ApplicationNotes/ApplicationNotes/Atmel-46103-SE-M90E32AS-ApplicationNote.pdf#page=21)

For a two-scale 0–100 A example and a low-voltage bench sweep, see [ATM90E32AS firmware example values](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32AS-firmware-example-values). [YHDC SCT-013 series datasheet](https://www.electronicoscaldas.com/datasheet/SCT-013-Series_YHDC.pdf#page=1) · [Rogowski coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils)

## Installation example

![IPEM SIX with YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20CT%20Clamp%20connected%20to%20Consumer%20Unit%20Tails.jpg)
