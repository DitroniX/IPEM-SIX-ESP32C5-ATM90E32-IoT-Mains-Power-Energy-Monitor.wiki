## Can I mix Current Sensors such a CT Types and even Rogowski Coils?

Yes, Each Current input is Hardware configurable with PCB jumpers to select the type of current sensor used, CT or Rogowski.

In addition, each input is Software configurable, in the current sensor type and value.  This enables each current input to be a different type, if needed.  This enables smaller and larger currents to be monitored.

## What Voltage range can the board can be powered from?

IPEM SIX can be powered from a voltage range, 5V through to 20V, with an absolute maximum voltage of 32V DC, or RMS AC.

It may also be powered from the USB C.

## Is the EEPROM on the SPI bus?

No, the EEPROM is on the I2C bus.

## Is the RS-485 on its own UART, or is it shared?

The RS-485 port is on its own UART port.

## Can I mix the current sensors, so CT and Rogowski?

Yes, you can mix and match the sensors on the different inputs, if required.  

See this video, the functionality, and settings, may assist.
https://www.youtube.com/watch?v=qVG5GQhBSsg&t=360s

## Do I have to use the SCT-013-100 100A/50mA?

Absolutely not. This CT is simply the CT I use a as a baseline and for testing.   

You could use other CT, of different makes and current ranges.   

The ATM90E36A Registers IgainA, IgainB, IgainC and IgainN, would be adjusted to suite the CTs in use.

For register details see the [Wiki Register](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E32-Registers) Page

## What is the maximum current of the OPTO output?

The OPTO is a PC817C and has a absolute maximum collector current (Ic), of 50mA

## Can I use the ADC input as a means of control?

Absolutely, the ADS1115 can be used as a 'binary' input, or a voltage input.  

Just read the ADC input an apply your firmware logic as needed.

## What is the ADC voltage input range?

The ADC input is controllable.  0 to 3V3, or 0 to 75V maximum.






