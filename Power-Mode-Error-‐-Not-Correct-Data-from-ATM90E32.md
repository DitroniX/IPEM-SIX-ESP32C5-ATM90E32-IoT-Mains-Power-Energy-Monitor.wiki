The IPEM SIX communicates with the ATM90E32AS via SPI.

Part of this configuration requires the 'Power Mode' of each M90E32 device to be correctly set on the board.

 - Bank A: TWO jumpers are located next to the USB C socket
 - Bank B: TWO    jumpers are located above

![IPEM SIX - Power Mode Jumpers](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Power%20Mode%20Jumpers.png)

Also [see ](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Jumper-Configurations#power-modes-1)


When using FLIX Lite, should you see the below message in the serial monitor, it is because the 'Power Mode' jumpers are not correctly set.

	[Status Values]
	System Status:          S0:0xFFFF               S1:0xFFFF
	Meter Status:           E0:0xFFFF               E1:0xFFFF

	Dual ATM90E32 - Only ONE is tested
	───────────────────────────────────
	Note that only ONE of the ATM90E32AS circuits is tested in this bring up application.

	This confirms calibration and SPI communications for both Banks

	*********************************************************************
	* Error: Not Correct Data from ATM90E32 Energy Meter - Check Device *
	*********************************************************************

The correct message should be:

	[Status Values]
	System Status:          S0:0x370                S1:0x7F00
	Meter Status:           E0:0x270                E1:0x7F00

	Dual ATM90E32 - Only ONE is tested
	───────────────────────────────────
	Note that only ONE of the ATM90E32AS circuits is tested in this bring up application.

	This confirms calibration and SPI communications for both Banks