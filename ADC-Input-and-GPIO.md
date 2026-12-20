## ADC Input and GPIO

This input goes into a Potential divider, allowing 5-75V DC/AC 
Voltage sensing.



The ADC input is measured on the ADS1115 ADC1 (CH1).
 GPIO (GP25 PWM)

The GPIO has two different functions:

 - **Input**.   
	 - This is 4.5 to 30V Tolerant, with a 3V3 Zener on the GPIO.
 - **Output**. 
	 - This provides 3V3 or PWM.

Both input and output are protected by two Schottky diodes.

![IPEM SIX - Default Jumpers ADC or GPIO](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20SIX%20-%20Default%20Jumpers%20ADC%20or%20GPIO.png)

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
