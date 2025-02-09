# FAQ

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