**It is important to understand the ABC basics** of **IPEM SIX** and how the board safely measures a range of information from your Mains Electricity installation.


# Connections

![IPEM SIX Connections](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Terminal%20Connections.png)

# Jumpers

A range of jumper configurations are made available.  [Further details](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations)

# Measurement Options

The **IPEM SIX** is capable of measuring a range of Mains electrical  installation configurations.

-   Single phases (Up to 3 individual current inputs on the same installation, such as ring, kitchen and garage)
-   Two phase, Dual phase and Split phase (Typically for USA i.e. 2 x 110V)
-   Three-phase three-wire (3P3W, Y or Δ), systems (3 x Live)

These measurement options are through a combination of 

## Accurate Monitoring

In order to accurately monitor both the AC Voltage and Current, the **IPEM SIX** incorporates TWO dedicated ATM90E32AS high-performance, poly-phase energy metering IC designed for precise AC mains power monitoring.

The **IPEM SIX** board interfaces the two ATM90E32's, at the correct electrical levels, in order that it performs with the accuracy of your property electric meter.  Data is then collected via the ESP32-C5 and sent out, via Wi-Fi, or RS485, to your Home Automation, or other IoT system in use.

![ATM90E32](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/ATM90E32A%20Block%20Diagram.png)

[ATM90E32 Datasheet](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Atmel-46003-SE-M90E32AS-Datasheet.pdf)

# AC Inputs

The **IPEM SIX** board has the following inputs:

 - Three Mains AC Voltage sensing Inputs V1, V2 and V3. 
 - TWO times Three Current AC sensing Inputs Ch1, Ch2, Ch3 (Bank A), and Ch1, Ch2, Ch3 (Bank B)

## Mains Voltage

The [Mains AC Voltage sensing Inputs](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input) are used to sense:
 - Mains Voltage (i.e. 110V, 240V)
 - Mains Frequency (i.e. 50Hz or 60Hz).
 - Direction of Power Flow (Such as Import or Export).

This is safely achieved via a Mains Transformer to provide a low ~12V AC voltage (such as from a Bell Transformer).  

The transformer also provides the important Galvanic Isolation, Electrical Safety, between the Mains electricity and the low voltage board.  

Most users use a Bell Transformer, such as a GreenBrook DAT01A. or TLC TC TR7.  

**Important: You could use a 'wall wart' type AC power supply but this MUST be an AC _transformer _type and NOT a switched mode.**


### Single Phase

When sensing Single phase installation, only V1 is used.  

A [single mains transformer](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input#transformers) is used across all three AC inputs V1, V2, and V3.

 In this instance, set of '[PCB jumpers](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Single%20Phase%20Voltage.png)' are used to 'electrically short' V1, V2 and V3 together.  

*NB. You could also do the same simply by externally electrically linking V1, V2 and V3.*


### Split Phase

When sensing Split phase installation, only V1 and V3 are used.   In this instance, set of '[PCB jumpers](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Split%20Phase%20Voltage.png)' are used to correctly configure the unused inputs.

Separate AC inputs are used for each phase, so you need to use [V1 and V3](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input#transformers).  

### Three Phases

When sensing voltages in a Three phase installation, all three AC Voltage inputs are used, V1, V2 and V3.   

In this instance, no '[PCB jumpers](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Three%20Phase%20Voltage.png)' are used.  

Separate AC inputs are used for each phase, so you need to use [V1, V2 and V3](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input#transformers).  

## Mains Current Monitoring

[Mains AC Current](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power-Monitoring) is typically monitored via a Current CT Clamp but could equally be a Rogowski Current Transformer (although these are normally used for high current monitoring such as over 150A).

Two banks of Three Current inputs are provided and each are configured via [CT Clamps](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20CT%20Current%20Clamps.png), [Rogowski Coils](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20Rogowski%20Coils.png)and to configure the type of current sensor.

### Current Clamp or Rogowski Cables

Most current sensors come with a short cable but in the real world, we need longer cables to go from the **IPEM Plus** and the meter tails, or consumer unit, for example.

You may extend the two wires from the current sensors but ideally using twisted pair or screened cable.   This is to prevent electrical noise being picked up and interfering with the sensors low voltage output.

The ideal cable is CAT5 Ethernet cable, as this has four twisted pairs and is also sometimes screened.

If using CAT5, you only need to use ONE pair and this cable can be up to around 100M long!  This obviously depends on your installation but long runs work fine and is a cheap way to extend the cable length.

It is also possible to connect a current sensor to each pair, so up to four pairs, one a single cable.

# Configurations

## [Single Phases](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations#single-phase)

Up to 3 individual current inputs on the same installation, such as ring, kitchen and garage.

Only the AC Voltage V1 is used.  You need to set the PCB Jumpers

AC Voltage sense input is from a transformer.

THREE Current inputs may be used, to CT1, CT2 and CT3


## [Two Phase, Dual Phase and Split Phase](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations#split-phase)

Typically for USA i.e. 2 x 110V

AC Voltage sense inputs from transformer, are to V1 and V3.

TWO Current inputs are to CT1 and CT3

## [Three-Phase](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations#three-phase) Three-Wire (3P3W, Y or Δ), Systems (3 x Live)

AC Voltage sense inputs from transformer, are to V1, V2 and V3.

THREE Current inputs are to CT1, CT2 and CT3

AC Voltage sense inputs from transformer, are to V1, V2 and V3.

Two Banks of Three Current inputs are to CT1, CT2 and CT3