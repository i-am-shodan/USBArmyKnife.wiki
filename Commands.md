## USB Army Knife commands
### Display / UI
| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| TFT_OFF | Turns the hardware display off | No | TFT_OFF  | TFT_OFF |
| DISPLAY_PNG | Displays a suitably formatted PNG file on the hardware display | No | DISPLAY_PNG <FILENAME> | DISPLAY_PNG /1.png |
| DISPLAY_TEXT| Displays text on the hardware display | No | DISPLAY_TEXT <X> <Y> <TEXT> | DISPLAY_TEXT 0 20 Hello World |
| DISPLAY_CLEAR| Clears the hardware display | No | DISPLAY_CLEAR | DISPLAY_CLEAR |
| LED| Enables detailed control of the hardware LED's colour and brightness | No | LED <HUE> <SAT> <LUM> <BRIGHTNESS> | LED 0 100 100 255 |

### Device / Hardware

| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| WEB_OFF| Turns the web interface off | No | WEB_OFF | WEB_OFF |
| WEB_ON| Turns the web interface on | No | WEB_ON | WEB_ON |
| WIFI_OFF | Turns WiFi Off | No | WIFI_OFF | WIFI_OFF |
| WIFI_ON| Turns WiFI On | No | WIFI_ON | WIFI_ON |
| SERIAL| Sets the speed on the serial interface | No | SERIAL <BAUD> | SERIAL 115200 |
| BUTTON_LONG_PRESS()| After a call to WAIT_FOR_BUTTON_PRESS this function returns TRUE if is was a long press | No | BUTTON_LONG_PRESS() | IF (BUTTON_LONG_PRESS()) |
| BUTTON_SHORT_PRESS()| After a call to WAIT_FOR_BUTTON_PRESS this function returns TRUE if is was a long press | No | BUTTON_SHORT_PRESS() | IF (BUTTON_SHORT_PRESS()) |

The following commands are all related to USB functionality
| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| USB_MOUNT_DISK_READ_ONLY| Mount a file on the SD card as a read only mass storage device | No | USB_MOUNT_DISK_READ_ONLY FILE | USB_MOUNT_DISK_READ_ONLY /a.img |
| USB_NCM_PCAP_ON| Start PCAPing the connected network interface, this will create a file named usbncm_0.pcap on the SD card | No | USB_NCM_PCAP_ON | USB_NCM_PCAP_ON |
| USB_NCM_PCAP_OFF| Stop PCAPing the connected network interface | No | USB_NCM_PCAP_OFF| USB_NCM_PCAP_OFF|
| WAIT_FOR_USB_STORAGE_ACTIVITY| Pauses script execution until read or writes to the USB mass storage device occur | Yes | WAIT_FOR_USB_STORAGE_ACTIVITY | WAIT_FOR_USB_STORAGE_ACTIVITY  |
| WAIT_FOR_USB_STORAGE_ACTIVITY_TO_STOP| Pauses script execution until read or writes to the USB mass storage stop for 1 second | Yes | WAIT_FOR_USB_STORAGE_ACTIVITY_TO_STOP| WAIT_FOR_USB_STORAGE_ACTIVITY_TO_STOP|
| RAW_HID| Write raw USB HID keycodes | No | RAW_HID <OPTIONAL MODIFIER> <KEY> | RAW_HID SHIFT 0x64 |

### Agent

| Command     | Description | Blocks execution | Syntax      | Example      |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| AGENT_RUN| Runs a command using the agents execution interface, results appear in the log | No | AGENT_RUN <cmd> |AGENT_RUN dir |
| AGENT_CONNECTED()| Function which returns TRUE if the agent is connected | No | AGENT_CONNECTED() | IF (AGENT_CONNECTED()) |

### File handling

| Command     | Syntax      | Example      |
| ------------- | ------------- | ------------- |
| FILE_EXISTS()| Cell 1, Row 2 | Cell 2, Row 1 |
| CREATE_FILE()| Cell 1, Row 2 | Cell 2, Row 1 |
| DELETE_FILE()| Cell 1, Row 2 | Cell 2, Row 1 |
| LOAD_FILES_FROM_SD()| Cell 1, Row 2 | Cell 2, Row 1 |
| FILE_INDEX_VALID()| Cell 1, Row 2 | Cell 2, Row 1 |

### Other

| Command     | Syntax      | Example      |
| ------------- | ------------- | ------------- |
| CALC| Cell 1, Row 2 | Cell 2, Row 1 |
| ESP32M| Cell 1, Row 2 | Cell 2, Row 1 |
| RUN_PAYLOAD| Cell 1, Row 2 | Cell 2, Row 1 |

## Supported Ducky commands

## ESP32 Marauder

