# FAQ

## USB HID commands don't seem to work / agent install is stuck on WAIT_FOR_USB_STORAGE_ACTIVITY
It seems that some devices don't get autodetected as HID keyboards when they should. You can check this by ensuring your device is running in the default serial/HID mode and checking if a new keyboard appears in the Windows Device manager when you plug in. You should see a new keyboard appear when you plug the USB Army Knife in - even without a script being on the SD. If you don't see a new device then the USB Army Knife / your machines USB stack is failing to enumerate the device correctly.

[People have reported](https://github.com/i-am-shodan/USBArmyKnife/issues/74) that blowing the USB_PHY_SEL efuse resolves this. However this is a one way operation and once the efuse is blown it cannot be undone. Check the installation page for more guidance on how to do this.

## I flashed the device using the web site but it doesn't come on
* Triple check the offsets for each file, these may not be in the same order as the image on the wiki

## I can't access the web site
* Has your device got an IP address?
* Are you using 'http://4.3.2.1:8080' for the URL? The protocol and port are important
* Turn off any VPN connection, cellular network and Bluetooth

## USB NCM doesn't work
* Have you changed the device setting like the script says?
* Does your OS support USB NCM?
* Had your OS loaded the driver?
* Does it appear in network connections or device manager?

## The agent doesn’t start
* Ensure your machine is 64-bit
* If you are using the examples ensure your victim machine is either using a UK or US keyboard layout, and you’re using the right script.

## It types in the wrong characters
* If your language is non-US you'll need to either:
  * Use the KEYBOARD_LAYOUT command - see the wiki for more details
  * Use the RAW_HID command - see the wiki for more details

To add a new keyboard layout you’ll need to uncomment the locale line into platformio.ini and reflash your device. The documentation for KEYBOARD_LAYOUT defines the exact name you need to use to activate layout. This is often different than the line in the ini file.

## How can I get debug logs without website access
* See https://github.com/i-am-shodan/USBArmyKnife/tree/master/tools