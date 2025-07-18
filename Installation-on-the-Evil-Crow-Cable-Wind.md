It is highly recommended that you flash this device with Visual Studio Code. This provides you with the easiest way to flash the code and deploy new DuckyScript files to the device.

* Follow the general installation instructions to download VS Code, setup platform.io and download the code.
* Select Evil-Crow-Cable-Wind as your platform
* Place a magnet on top of the device and plug in
* Click ‘Upload’ to flash the firmware
* Add the files for the flash filesystem, these are stored in the 'data' directory.
* Expand the Platform folder in the build menu from the previous step.
Click 'Upload Filesystem Image'.

Installation instructions (with pictures) are also available from the [Evil Crow Wind project itself](https://github.com/joelsernamoreno/EvilCrowCable-Wind?tab=readme-ov-file#alternative-firmware-usb-army-knife)

# IMPORTANT - Connecting to an access point
It is highly recommended you either disable WiFi or connect this device to an existing access point. If you don’t, the device will broadcast its own access point which will cause the device to overheat. This in turn will cause the WiFi to be temporarily turned off.

This [example](https://github.com/i-am-shodan/USBArmyKnife/blob/master/examples/wifi_connect_to_existing_ap/autorun.ds) can show you how to connect to an existing access point.

It is possible to connect to a wireless access point from the web ui whilst the device is broadcasting its own AP. BUT time is of the essence as the cable can only keep the access point up for 2-3m max. You’ll need to set the same settings that are referenced in the example file.

# IMPORTANT - Overheating
Whilst connecting to an existing access point works well, broadcasting over WiFi is known to cause the device to overheat. To protect the device from damage, any time an overheat condition occurs WiFi is disabled until the device has cooled down. You’ll most likely only see this if running ESP32 marauder attacks or broadcasting an AP.

The recommendation is to keep active WiFi attacks running for 1m at most with a 3m cool down period.

# WiFi power
The WiFi power output has been limited for this device in an attempt to reduce excess heat. Check the platformio.ini file to change this.