Use these ATM90E32AS settings with **IPEM SIX** and the standard IPEM/EPEM **YHDC SCT-013-000, 100 A / 50 mA** current-output clamp. Start with the board’s CT input configuration. Select the correct meter instance or chip select. Each of the two ATM90E32AS devices supplies three current channels. Read and configure the selected IC separately.

[CT Clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [Current and Power Monitoring](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring)

## FliX and FLEX reference defaults

The values below were extracted from DitroniX’s **FliX Lite Development Code for IPEM SIX** profile in `include/Hardware.h`. Use the branch for your metering chip and the frequency and wiring of your fixture. Calibration values depend on the installed CT, input burden and voltage transformer. [Firmware code and examples](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/tree/main/Code/FliX%20Lite%20Development%20Code%20for%20IPEM%20SIX)

<table width="100%">
<thead><tr><th width="340">Configuration field</th><th width="660">Source value</th></tr></thead>
<tbody>
<tr><td><code>LineFreq</code> → <code>MMode0</code> (0x33)</td><td>389 (<code>0x0185</code>) in the 50 Hz example, with integration off. This is a mode word, not a plain frequency value.</td></tr>
<tr><td><code>PGAGain</code> → <code>MMode1</code> (0x34)</td><td><code>0x557F</code> in the source. See the register correction below.</td></tr>
<tr><td><code>CurrentGainCT1</code> → <code>IgainA</code> (0x62)</td><td>38,500 (0x9664); the same starting coefficient is used for the three phase-current inputs in the profile.</td></tr>
<tr><td><code>VoltageGain1</code></td><td>38,300 (0x959C) in the shared voltage-reference branch, 38,800 (0x9790) in the separate voltage-input branch; calibrate for the installed voltage sensor.</td></tr>
</tbody>
</table>

The source initializes `PGAGain` to **`0x557F`** and passes it through to `MMode1`. The ATM90E32AS defines only bits 5:0 for current PGA, and code `11` in a channel field is unsupported. Use a documented value such as **`0x0015`** for three 2× current PGAs, then recalibrate. The table below uses **valid example settings**, not an assumed interpretation of the source initializer. [ATM90E32AS configuration registers](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46003-SE-M90E32AS-Datasheet.pdf#page=57)

## Full-range current readout

The FliX/FLEX example getter divides the unsigned upper `IrmsA` (`0xDD`) word by 1,000. That word can hold **65,535 counts**, so a 1× application readout calibrated in primary amperes has a **65.535 A reporting ceiling**. For **0–100 A**, target **50,000 counts at 100 A** and multiply the driver's reading by **2.0** once in the application. Its displayed step is 2 mA per count. The clamp and ADC still have to remain linear at the intended endpoint. [Current RMS register format](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46003-SE-M90E32AS-Datasheet.pdf#page=75)

Use these starting values only if the baseline `Igain` of **38,500 (0x9664)** was calibrated on this channel at the example **2× analogue gain**. If the baseline differs, use the calibrated value in the calculation. The 50 A and 20 A examples double the CT1 analogue gain to 4× and target the same 50,000 register counts at their selected endpoints.

<table width="100%">
<thead><tr><th width="150">CT1 range</th><th width="210"><code>MMode1</code> example</th><th width="230">Starting <code>IgainA</code></th><th width="185">Display multiplier</th><th width="225">Target at range top</th></tr></thead>
<tbody>
<tr><td>0–100 A</td><td><code>0x0015</code> (2×)</td><td>19,250 (0x4B32)</td><td>2.0</td><td>50,000 counts</td></tr>
<tr><td>0–50 A</td><td><code>0x0016</code> (4× on I1)</td><td>19,250 (0x4B32)</td><td>1.0</td><td>50,000 counts</td></tr>
<tr><td>0–20 A</td><td><code>0x0016</code> (4× on I1)</td><td>48,125 (0xBBFD)</td><td>0.4</td><td>50,000 counts</td></tr>
</tbody>
</table>

### Applying the settings

For example, in `include/Hardware.h`, the 0–100 A setup uses:

```cpp
unsigned short PGAGain = 0x0015;
unsigned short CurrentGainCT1 = 0x4B32;
```

Use the table row for 50 A or 20 A instead when working at those ranges. Replace the existing declarations in the active device branch. Preserve the other channels’ fields when the firmware already uses a different gain word. Use one scale factor at the display or telemetry readout, after the driver has converted the register to amperes:

```cpp
constexpr double currentScaleCT1 = 2.0;  // Select 2.0, 1.0, or 0.4 from the table.
double primaryAmps = meter.GetLineCurrentCT1() * currentScaleCT1;
```

Here `meter` is the instance for the selected IC. Apply equivalent scaling in the host application if it reads the registers directly. Keep power and energy calibration separate.

## Raw Rogowski coil example

Select the burden-free input path described in the [Rogowski guide](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils#wiring-and-input-design). Enable the raw-coil integrator by setting **`MMode0.didtEn` (bit 10)**. For example, setting that bit in the 50 Hz configuration word `0x0185` gives `0x0585`. Preserve the actual wiring and frequency fields. The integrator applies to the IC, so use an appropriate signal path if mixing sensor types. For a coil with an external integrator, use compatible voltage input and leave the IC integrator off. Calibrate each coil against a reference current. [ATM90E32AS metering method](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/Atmel-46003-SE-M90E32AS-Datasheet.pdf#page=56)

## Bench checks

1. Use the [board’s CT or Rogowski setup](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring) and an isolated low-voltage AC current loop. Pass the conductor through the sensor in one direction and keep the return outside. Five passes carrying 10 A give 50 A equivalent primary current.
2. Compare the reference and meter at zero, a low point, and the chosen endpoint. At the endpoint, the range-specific examples target **50,000 raw counts**, which becomes 100 A, 50 A or 20 A after scaling.
3. Adjust the current calibration below clipping using `new Igain = old Igain × reference amps ÷ displayed amps`. Repeat the sweep. If tracking breaks down, inspect for CT saturation, input clipping and register limits separately. A calculation gives starting values. The bench sweep establishes the usable range.

[FliX and FLEX source documentation](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware/tree/main/Code)
