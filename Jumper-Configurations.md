The **IPEM SIX** has a number of jumpers, which help configure the board.

These are all 2mm Jumpers.  Some just connect two pins, some are used on three pin headers, so be aware if which side of the three.

![IPEM SIX - Terminal Connections](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Terminal%20Connections.png)

## Jumper 'Areas'

The jumpers have areas of the board which can be configured.

* Board Power
* AC Voltage Inputs
* Current Inputs
* ATM90E32 Configuration
* RS485 120R Terminating Load
* GPIO or ADC Input
* Power Modes

## Board Power

The first thing you will need to do is power the board.  This can be from any of the below:

* USB Power (Typically when developing Code, although the board will power from this)
* DC Power (Using the AC/DC Input 5-20V)
* AC Power (Using the AC/DC Input 5-20V)
* AC Input for Voltage sampling and 'bridging' the AC to AC/DC Supply

![IPEM SIX - AC - DC Power](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20AC%20-%20DC%20Power.png)

![IPEM SIX - Default Jumpers AC Power](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20AC%20Power.png)

## Default (Baseline)

The default board jumpers are those that relate to Single Phase, Six Current input operation.

![IPEM SIX - Baseline Default Jumpers Single Phase](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Baseline%20Default%20Jumpers%20Single%20Phase.png)

## DUAL ATM90E32AS

The **IPEM SIX** has TWO independent ATM90E32AS Mains monitoring devices.  

Although these share the same mains AC sense inputs, the current monitoring is totally independent, so 2 Banks of 3 current inputs = 6 Inputs.

## Voltage

### Single Phase

![IPEM SIX - Default Jumpers Single Phase Voltage](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Single%20Phase%20Voltage.png)

### Split Phase

![IPEM SIX - Default Jumpers Split Phase Voltage](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Split%20Phase%20Voltage.png)

### Three Phase

![IPEM SIX - Default Jumpers Three Phase Voltage](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Three%20Phase%20Voltage.png)

## Current

### Default CT Clamps

![IPEM SIX - Default Jumpers CT Current Clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20CT%20Current%20Clamps.png)

### Default Rogowski Coils

![IPEM SIX - Default Jumpers Rogowski Coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Rogowski%20Coils.png)

## ATM90E32

### Power Modes



# RS485

### Termination 120 Ohm Resistor Load

![IPEM SIX - Default Jumpers RS485](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20RS485.png)

## ADC Input and GPIO

![IPEM SIX - Default Jumpers ADC or GPIO](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20ADC%20or%20GPIO.png)

## Galvanically Isolated OPTO Isolator Output

![IPEM SIX - OPTO Isolator Output](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20OPTO%20Isolator%20Output.png)

## Power Modes

The ATM90E32 devices have a Power Mode setting.  However for the normal everyday use, this should be set as shown below.

![IPEM SIX - Default Jumpers Power Mode](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Power%20Mode.png)

Also [see](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Power-Mode-Error-%E2%80%90-Not-Correct-Data-from-ATM90E32)







