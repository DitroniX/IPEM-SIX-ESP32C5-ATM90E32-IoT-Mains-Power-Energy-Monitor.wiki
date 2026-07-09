This information relates to PIO (Platform IO), and the Espressif ESP32-C5.

# platformio.ini examples

    [env:esp32c5]
    platform = https://github.com/pioarduino/platform-espressif32/releases/download/stable/platform-espressif32.zip
    board = esp32-c5-devkitc-1
    framework = arduino
    
	upload_speed = 921600
	monitor_speed = 115200

	; Optional Fixed Com Port. This is useful if you have other COM devices and Auto does not work.
	; upload_port = COM68
	; monitor_port = COM68

or

    [env:esp32-c5-devkitc-1]
    platform = https://github.com/pioarduino/platform-espressif32/releases/download/stable/platform-espressif32.zip
    board = esp32-c5-devkitc-1
    framework = arduino
    
	upload_speed = 921600
	monitor_speed = 115200

	; Optional Fixed Com Port. This is useful if you have other COM devices and Auto does not work.
	; upload_port = COM68
	; monitor_port = COM68


# Potential Platform IO Errors when initially configuring the ESP32-C5

## Information below is at the users risk

These are examples which I used to resolve the errors when initially configuring a project for the ESP32-C5 but cannot guarantee it will resolve your installations.

Once the corrupted packages were removed from the folder, I found it was necessary to reboot the computer, and once PIO was restarted, with the above examples, PIO automatically rebuilt and all worked fine.

The main folder which contained the corrupted PIO packages was:
 C:\Users\\<your_user>\\.platformio\packages

## Unknown Board

Processing esp32-c5-devkitc-1 (platform: espressif32@6.7.0; board: esp32-c5-devkitc-1; framework: arduino)
-----------------------------------------------------------------------------
UnknownBoard: Unknown board ID 'esp32-c5-devkitc-1'

### Clear Corrupted Packages
 - Delete the folder(s) that start like:
   **C:\Users\\<your_user>\\.platformio\packages\framework-arduinoespressif32**
   to ensure a clean download of the updated framework.

### Build Again
- Run the build command in VSCode. 
- PlatformIO will download the correct framework using the above examples.


## Missing SConscript file

Error for the ESP32-C5 occurs because PlatformIO is trying to use an older framework structure or a broken package that does not contain the required build scripts for this new MCU.

### Clear Corrupted Packages

 - Delete the folder(s) that start like:
   **C:\Users\<your_user>\\.platformio\\.packages\framework-arduinoespressif32**
   to ensure a clean download of the updated framework.

### Build Again

 - Run the build command in VSCode.  
 - PlatformIO will download the correct framework and the SConscript error should be resolved.
