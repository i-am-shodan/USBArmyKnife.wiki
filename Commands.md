## USB Army Knife commands
### Display / UI
| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| TFT_OFF | Turns the hardware display off | No | TFT_OFF  | TFT_OFF |
| TFT_ON | Turns the hardware display on | No | TFT_ON  | TFT_ON |
| DISPLAY_PNG | Displays a suitably formatted PNG file on the hardware display | No | DISPLAY_PNG \<FILENAME\> | DISPLAY_PNG /1.png |
| DISPLAY_TEXT| Displays text on the hardware display | No | DISPLAY_TEXT \<X\> \<Y\> \<TEXT\> | DISPLAY_TEXT 0 20 Hello World |
| DISPLAY_CLEAR| Clears the hardware display | No | DISPLAY_CLEAR | DISPLAY_CLEAR |
| DISPLAY_SET_TEXT_SIZE| Sets the font size used for displaying text. 10 is the default value, 20 doubles the size. | No | DISPLAY_SET_TEXT_SIZE \<SCALE\> | DISPLAY_SET_TEXT_SIZE 20 | 
| LED| Enables custom control of the hardware LED's HSL colour and brightness. HUE(0-255) SAT(0-100) LUM(0-100) BRIGHTNESS(0-255) | No | LED \<HUE\> \<SAT\>  \<LUM\> \<BRIGHTNESS\> | LED 0 100 100 255 |
| LED_OFF| Turns the LED off Command is already included in DuckyScript | No | LED_OFF | LED_OFF |
| LED_B| Sets the LED to blue at full brightness This is an extension of the LED_R and LED_G commands already included in DuckyScript | No | LED_B | LED_B |
| WAIT_FOR_TOUCH | Pauses script execution until a touch event occurs | Yes | WAIT_FOR_TOUCH | WAIT_FOR_TOUCH  |
| GET_X_POS() | Gets the last X coordinate, usually from a touch screen device | No | GET_X_POS() | GET_X_POS() |
| GET_Y_POS() | Gets the last Y coordinate, usually from a touch screen device | No | GET_Y_POS() | GET_Y_POS() |

### Device / Hardware

| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| WEB_OFF| Turns the web interface off | No | WEB_OFF | WEB_OFF |
| WIFI_OFF | Turns WiFi Off | No | WIFI_OFF | WIFI_OFF |
| WIFI_ON| Turns WiFI On | No | WIFI_ON | WIFI_ON |
| WIFI_CONNECTED() | Returns true if the device is connected to a station or running in AP mode | No | WIFI_CONNECTED() | IF (WIFI_CONNECTED()) |
| SERIAL| Sets the speed on the serial interface | No | SERIAL <BAUD> | SERIAL 115200 |
| BUTTON_LONG_PRESS()| After a call to WAIT_FOR_BUTTON_PRESS this function returns TRUE if is was a long press | No | BUTTON_LONG_PRESS() | IF (BUTTON_LONG_PRESS()) |
| BUTTON_SHORT_PRESS()| After a call to WAIT_FOR_BUTTON_PRESS this function returns TRUE if is was a long press | No | BUTTON_SHORT_PRESS() | IF (BUTTON_SHORT_PRESS()) |
| SET_SETTING_BOOL| Sets a device setting to the boolean value | No | SET_SETTING_BOOL <SETTING> <VALUE> | SET_SETTING_BOOL agentPollingEnabled 0 |
| SET_SETTING_INT16| Sets a device setting to the int16 value | No | SET_SETTING_INT16 <SETTING> <VALUE> | SET_SETTING_BOOL agentPollingTime 60 |
| SET_SETTING_UINT16| Sets a device setting to the uint16 value | No | SET_SETTING_UINT16 <SETTING> <VALUE> | SET_SETTING_BOOL usbDeviceType 2 |
| SET_SETTING_STRING| Sets a device setting to the uint16 value | No | SET_SETTING_UINT16 <SETTING> <VALUE> | SET_SETTING_STRING usbDeviceManufacturer test  |
| GET_SETTING_VALUE() | Gets a setting as a numeric value, not supported on string types | No | GET_SETTING_VALUE() | IF (GET_SETTING_VALUE() != 2)  |

The following commands are all related to USB functionality
| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| USB_MOUNT_DISK_READ_ONLY| Mount a file on the SD card as a read only mass storage device | No | USB_MOUNT_DISK_READ_ONLY FILE | USB_MOUNT_DISK_READ_ONLY /a.img |
| USB_MOUNT_CDROM_READ_ONLY| Mount a file on the SD card as a read only CDROM device | No | USB_MOUNT_CDROM_READ_ONLY FILE | USB_MOUNT_CDROM_READ_ONLY /a.iso |
| USB_NCM_PCAP_ON| Start PCAPing the connected network interface, this will create a file named usbncm_0.pcap on the SD card | No | USB_NCM_PCAP_ON | USB_NCM_PCAP_ON |
| USB_NCM_PCAP_OFF| Stop PCAPing the connected network interface | No | USB_NCM_PCAP_OFF| USB_NCM_PCAP_OFF|
| WAIT_FOR_USB_STORAGE_ACTIVITY| Pauses script execution until read or writes to the USB mass storage device occur | Yes | WAIT_FOR_USB_STORAGE_ACTIVITY | WAIT_FOR_USB_STORAGE_ACTIVITY  |
| WAIT_FOR_USB_STORAGE_ACTIVITY_TO_STOP| Pauses script execution until read or writes to the USB mass storage stop for 1 second | Yes | WAIT_FOR_USB_STORAGE_ACTIVITY_TO_STOP| WAIT_FOR_USB_STORAGE_ACTIVITY_TO_STOP|
| RAW_HID| Write raw USB HID keycodes | No | RAW_HID <OPTIONAL MODIFIER> <KEY> | RAW_HID SHIFT 0x64 |
| MOUSE_JIGGLE| Wiggle the mouse to keep the display alive | No | MOUSE_JIGGLE | MOUSE_JIGGLE |
| MOUSE_MOVE| Move the mouse the relative X and Y amounts | No | MOUSE_MOVE <XPOS> <YPOS> | MOUSE_MOVE 10 10 |

### On host agent

| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| AGENT_RUN| Runs a command using the agents execution interface, results appear in the log | No | AGENT_RUN <cmd> |AGENT_RUN dir |
| WAIT_FOR_AGENT_RUN_RESULT | Waits until the results from an AGENT_RUN command have returned. Ensure the agent is connected and a command has been run prior to calling this command. | No | WAIT_FOR_AGENT_RUN_RESULT | WAIT_FOR_AGENT_RUN_RESULT |
| AGENT_CONNECTED()| Function which returns TRUE if the agent is connected | No | AGENT_CONNECTED() | IF (AGENT_CONNECTED()) |

### File handling
Many of the following commands require that a constant called #FILE exists. Define this via:
```
DEFINE #FILE /file
```

| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| FILE_EXISTS()| Function which returns TRUE if the file referenced by #FILE exists | No | FILE_EXISTS() | IF ( FILE_EXISTS() ) |
| CREATE_FILE()| Create a 0 byte file from filename #FILE, returns true on success | No | CREATE_FILE() | IF ( CREATE_FILE() ) |
| DELETE_FILE()| Deletes a file #FILE, returns true on success | No | DELETE_FILE() | IF ( DELETE_FILE() ) |
| LOAD_FILES_FROM_SD()| Loads files from the SD card for later iteration, true on success | No | LOAD_FILES_FROM_SD() | IF ( LOAD_FILES_FROM_SD() ) |
| LOAD_DS_FILES_FROM_SD()| Loads only Ducky Script files from the SD card for later iteration, true on success | No | LOAD_DS_FILES_FROM_SD() | IF ( LOAD_DS_FILES_FROM_SD() ) |
| FILE_INDEX_VALID()| Determines if the variable $FILE_INDEX is a valid index for a file loaded from the SD card | No | FILE_INDEX_VALID() | IF ( FILE_INDEX_VALID() ) |

### Other

| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| CALC| Uses USB HID Consumer Device Control to spawn calc | No | CALC | CALC |
| ESP32M| Runs an ESP32 Marauder command | No | ESP32M <CMD> <ARGS> | ESP32M attack -t rickroll |
| RUN_PAYLOAD| Runs another payload file or loads a PNG from the SD card | No | RUN_PAYLOAD <FILE> | RUN_PAYLOAD new.ds |
| PARTITION_SWAP | Used on the watch firmware to swap to the other firmware partition | No | PARTITION_SWAP  | PARTITION_SWAP  |
| KEYBOARD_LAYOUT | Set the keyboard layout for USB key presses. See [DuckScriptInterpreter library](https://github.com/i-am-shodan/DuckScriptInterpreter) for a list of available layouts and the [UAK example for further guidance and syntax](https://github.com/i-am-shodan/USBArmyKnife/blob/master/examples/multiple_keyboard_layouts/autorun.ds). Languages need to be 'compiled in' through changes to the [platformio.ini](https://github.com/i-am-shodan/USBArmyKnife/blob/master/platformio.ini) | No | KEYBOARD_LAYOUT <locale name> | KEYBOARD_LAYOUT win_en-GB |

## DuckyScript3 commands

Script handling is achieved through the [DuckScriptInterpreter library](https://github.com/i-am-shodan/DuckScriptInterpreter) which provides pretty good support for most DuckyScript3 syntax. See that project for a full list of commands.

[Documentation for the commands we do have support for is here](https://docs.hak5.org/hak5-usb-rubber-ducky/duckyscript-quick-reference/)
* DELAY
* STRING (and STRING blocks)
* STRINGLN (and STRINGLN blocks)
* System keypresses (GUI, LSHIFT etc)
* WAIT_FOR_BUTTON_PRESS
* LED functions including LED_ON, LED_OFF, LED_R ,LEDG
* REM
* IF/ELSE IF
* FUNCTION
* VAR
* WHILE
* DEFINE
* ATTACKMODE
* RESTART_PAYLOAD
* RESET

Key presses use the US keyboard layout by default. These can be changed with the command KEYBOARD_LAYOUT.

## ESP32 Marauder commands
The ESP32 Marauder is a tool designed for WiFi and Bluetooth analysis and attacks. It offers a range of offensive and defensive capabilities, such as frame capture, device enumeration, and frame transmission. It supports a variety of commands which can be run by using the ESP32M prefix:
```
ESP32M scanap
DELAY 10000
ESP32M stopscan
```

For more details on how to use ESP32Marauder check out the projects documentation.
* [attack](https://github.com/justcallmekoko/ESP32Marauder/wiki/attack)
* [btspamall](https://github.com/justcallmekoko/ESP32Marauder/wiki/bt-spam-all)
* [btwardrive](https://github.com/justcallmekoko/ESP32Marauder/wiki/bluetooth-wardrive)
* [channel](https://github.com/justcallmekoko/ESP32Marauder/wiki/channel)
* [clearlist](https://github.com/justcallmekoko/ESP32Marauder/wiki/clearlist)
* [evilportal](https://github.com/justcallmekoko/ESP32Marauder/wiki/evilportal)
* [gpsdata](https://github.com/justcallmekoko/ESP32Marauder/wiki/gpsdata)
* [help](https://github.com/justcallmekoko/ESP32Marauder/wiki/help)
* [led](https://github.com/justcallmekoko/ESP32Marauder/wiki/led)
* [list](https://github.com/justcallmekoko/ESP32Marauder/wiki/list)
* [load](https://github.com/justcallmekoko/ESP32Marauder/wiki/load-cmd)
* [reboot](https://github.com/justcallmekoko/ESP32Marauder/wiki/reboot-cmd)
* [save](https://github.com/justcallmekoko/ESP32Marauder/wiki/save-cmd)
* [scanap](https://github.com/justcallmekoko/ESP32Marauder/wiki/scanap)
* [scansta](https://github.com/justcallmekoko/ESP32Marauder/wiki/scansta)
* [select](https://github.com/justcallmekoko/ESP32Marauder/wiki/select)
* [settings](https://github.com/justcallmekoko/ESP32Marauder/wiki/settings-cmd)
* [sigmon](https://github.com/justcallmekoko/ESP32Marauder/wiki/sigmon)
* [sniffraw](https://github.com/justcallmekoko/ESP32Marauder/wiki/sniffraw)
* [sniffbeacon](https://github.com/justcallmekoko/ESP32Marauder/wiki/sniffbeacon)
* [sniffdeauth](https://github.com/justcallmekoko/ESP32Marauder/wiki/sniffdeauth)
* [sniffesp](https://github.com/justcallmekoko/ESP32Marauder/wiki/sniffesp)
* [sniffpmkid](https://github.com/justcallmekoko/ESP32Marauder/wiki/sniffpmkid)
* [sniffpwn](https://github.com/justcallmekoko/ESP32Marauder/wiki/sniffpwn)
* [sourapple](https://github.com/justcallmekoko/ESP32Marauder/wiki/sour-apple)
* [ssid](https://github.com/justcallmekoko/ESP32Marauder/wiki/ssid)
* [stopscan](https://github.com/justcallmekoko/ESP32Marauder/wiki/stopscan)
* [samsungblespam](https://github.com/justcallmekoko/ESP32Marauder/wiki/samsung-ble-spam)
* [swiftpair](https://github.com/justcallmekoko/ESP32Marauder/wiki/swiftpair-spam)
* [update](https://github.com/justcallmekoko/ESP32Marauder/wiki/update)
* [wardrive](https://github.com/justcallmekoko/ESP32Marauder/wiki/wardrive)
