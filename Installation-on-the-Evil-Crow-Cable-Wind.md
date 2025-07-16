It is highly recommended that you flash this device with Visual Studio Code. This provides you with the easiest way to flash the code and deploy new DuckyScript files to the device.

* Follow the general installation instructions to download VS Code, setup platform io and download the code.
* Select Evil-Crow-Cable-Wind as your platform
* Place a magnet on top of the device and plug in
* Click ‘Upload’ to flash the firmware
* Add the files for the flash filesystem, these are stored in the 'data' directory.
* Expand the Platform folder in the build menu from the previous step.
Click 'Upload Filesystem Image'.

It is highly recommended you either disable WiFi or connect this device to an existing access point. If you don’t, the device will try to host an access point then overheat which will cause the WiFi to be temporarily turned off.

This example https://github.com/i-am-shodan/USBArmyKnife/blob/master/examples/wifi_connect_to_existing_ap/autorun.ds can show you how to connect to an existing access point.