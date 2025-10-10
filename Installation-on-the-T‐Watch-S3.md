# Running the USB Army Knife firmware on a T-Watch S3 watch

When running on a watch two different firmware are used:
* The watchface - an 'everyday' firmware used to tell the time and crucially power down the device to save battery
* USB Army Knife - used for your attacks, runs the device at full power.
Each firmware has an option to swap to the alternative one. This process currently uses the ESP32 ability to support updates and so swapping between modes can take 20-30sec. Please be patient.

As a result of these two firmwares, and the watch device itself, the flashing process is slightly different. You'll need to flash the device with a web browser then format the flash filesystem with Visual Studio Code. 

If you forget to flash the file system, UAK will try to do this for you but it can take a long time and isn't recommended. Once the device is up and running files can be moved over with the web UI.

## Flashing with a web browser

1. Download the firmware for the watchface
    * [Visit this page](https://github.com/i-am-shodan/USBArmyKnife-WatchFirmware/actions)
    * Select the first/top most entry (this is the latest build)
    * In the Artifacts section click download
    * Extract the downloaded files to a directory called watchface, rename firmware.bin to watchface.bin
1. Download the USB Army knife firmware for your watch device
    * [Visit this page](https://github.com/i-am-shodan/USBArmyKnife/actions/workflows/main.yml?query=is%3Asuccess+branch%3Amaster)
    * Select the first/top most entry (this is the latest build)
    * In the Artifacts section click download next to the model of watch you have
    * Extract the downloaded files to a directory called usbarmyknife, rename firmware.bin to usbarmyknife.bin
1. Download [boot_app0.bin](https://github.com/espressif/arduino-esp32/blob/master/tools/partitions/boot_app0.bin). Make sure you press the 'Download raw file' button.
1. Plug in your device
    * For the TWatch S3 you now need to:
        1. open the back
        1. depress the boot button
        1. hold the crown button for 10sec
        1. release and press again
    * Struggling with this step? There are a few guides:
        * [see their FAQ](https://github.com/Xinyuan-LilyGO/TTGO_TWatch_Library/tree/t-watch-s3)
        * [Flashing meshtastic](https://store.rokland.com/en-de/pages/lilygo-t-watch-s3-firmware-flashing-guide-meshtastic)
        * [Another meshtastic guide](https://meshtastic.org/docs/hardware/devices/lilygo/twatch/)
    * The screen should be black but a COM port should be connected to your machine.
1. Visit [https://esp.huhn.me/](https://esp.huhn.me/)
1. Click Connect, select your watch device and select Connect again
   * For me it appears as 'USB JTAG / serial debug unit'
1. Add the files and offsets seen in the image below. You need to pay special attention to the offsets for each file. Delete any other entries. Be aware these offsets are different from other devices you may have flashed

TODO

1. Do not reset your device like the web page says, instead proceed to flashing a filesystem.
    * We have noted that in many cases you will need to put your watch into bootloader mode a second time

## Flashing a filesystem
1. Install [Visual Studio Code](https://code.visualstudio.com/Download)
1. Install [PlatformIO Visual Studio Code extension](https://platformio.org/platformio-ide)
1. Clone the repository:
    ```sh
    git clone https://github.com/i-am-shodan/USBArmyKnife.git
    ```
1. Now you've cloned the repo you need to pull down the submodules. Run this command in the directory you just cloned to. If you don't do this you will get errors related to ESP32Maurauder
    ```sh
    git submodule update --init 
    ```
1. Open VS Code and then Open the USB Army Knife directory
1. Add the files you wanted added to the the flash filesystem to the 'data' directory. You should start with all the files in the [Watch examples directory](https://github.com/i-am-shodan/USBArmyKnife/tree/master/examples/watch) 
1. Click the PlatformIO icon (Alien icon)
1. Expand the Platform folder in the build menu from the previous step. Select your watch platform (LILYGO-T-Watch-S3)
1. Click 'Upload Filesystem Image'.
1. When the upload has completed, reset the device

## Activating and deactivating USB Army Knife mode

### Activating the USB Army Knife firmware from watchface firmware
1. 


### Deactivating USB Army Knife firmware

If you're using the example script you can press the 'Back to watch face' option. Alternatively you can execute the command `PARTITION_SWAP`.

## Troubleshooting

### I've lost the tape on top of the T Watch S3 button and now it wont flash

I've done the same. The easiest thing to do is get a crocodile clip, connect one end to the outside of the USB connect and then touch the other end to the pad/button thing. It works fine.