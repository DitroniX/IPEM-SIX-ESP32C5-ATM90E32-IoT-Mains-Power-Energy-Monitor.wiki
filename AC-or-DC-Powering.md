The **IPEM SIX** is able to be powered from either AC or DC.

## Power Options

 - DC supply can be from either:
	 - USB (5V VBUS)
	 - DC input via the Terminal Block (5-20V)

 - AC supply can be from the AC V1 Terminal Block, to Ground.
	 - 9 to 19V AC RMS

All three could equally be connected at the same time.  The higher voltage of the 3, will drive the SMPS Power Supply.

## Protection

All supplies are individually Schottky Diode Protected.

## Jumpers

Fitting the ‘AC to DC’ Jumper allows the IPEM Plus to be powered from either:
AC V1, DC or USB.

**NOTE**: If two, split or three phase AC inputs are used.  Then leave the V1-V2 and V2-V3 jumpers OFF!  AC power will be taken from V1 only.

[See Jumper Settings](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations#board-power)

<img width="2000" alt="image" src="https://github.com/user-attachments/assets/479ae590-c958-4261-8287-cfae35cad023" />

Further information and discussion can also be found in the [AC Powering of IPEM Boards](https://github.com/DitroniX/DitroniX/discussions/8) 
