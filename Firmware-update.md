Firmware on all OpenDeck boards can be updated using built-in bootloader, which eliminates the need for an external tool.

- [Getting new firmware](#getting-new-firmware)
- [Bootloader entry](#bootloader-entry)
  * [Software-based entry](#software-based-entry)
    + [Web UI](#web-ui)
    + [SysEx](#sysex)
  * [Hardware-based entry](#hardware-based-entry)
    + [Official OpenDeck board v1.1.x](#official-opendeck-board-v11x)
    + [Official OpenDeck boards v1.2.x](#official-opendeck-boards-v12x)
    + [Arduino Uno](#arduino-uno)
    + [Arduino Mega](#arduino-mega)
    + [Arduino Leonardo](#arduino-leonardo)
    + [Arduino Pro Micro](#arduino-pro-micro)
    + [Teensy++ 2.0](#teensy---20)
- [Updating firmware](#updating-firmware)
  * [Official OpenDeck boards v1.1.x and v1.2.0](#official-opendeck-boards-v11x-and-v120)
  * [Every other OpenDeck board](#every-other-opendeck-board)

## Getting new firmware

Latest OpenDeck firmware version can be always found in [releases](https://github.com/paradajz/OpenDeck/releases) GitHub section. Archive contains OpenDeck source code, compiled binaries and script used to update the firmware on any OpenDeck board.

## Bootloader entry

All OpenDeck boards with bootloader support two ways of activating firmware update (bootloader) mode. First one is through software, and second through hardware. Note that software trigger can be used only if OpenDeck firmware isn't corrupted. Hardware triggering differs depending on the board version. Once the board has received bootloader mode request, the board will first slowly fade out any connected and turned on LEDs on the board until they're turned off. After this two integrated LEDs on board will be turned on. Depending on the board variant, OpenDeck uses different bootloaders and therefore, different firmware update procedures.

### Software-based entry

To reset the board into bootloader mode using software trigger, Web interface can be used. Alternative is sending special SysEx command directly to the board without Web interface.

#### Web UI

To activate bootloader mode on OpenDeck board using Web UI first press info button on the bottom of sidebar:

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/webui_btldr_1.png)

After the info screen opens, press "Bootloader mode"

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/webui_btldr_2.png)

#### SysEx

To activate bootloader mode manually by sending SysEx message, send the following request to the board:

* Command: `F0 00 53 43 00 00 55 F7`

*Note: handshake message must be sent before sending any other SysEx commands. See [here](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#handshake-request).* 

### Hardware-based entry

Hardware-based bootloader entry can always be used even if OpenDeck firmware is corrupted. For this reason, it is not possible to "brick" the OpenDeck boards when firmware update is performed. This method varies on different boards.

#### Official OpenDeck board v1.1.x

This board can be booted into bootloader mode by using MIDI cable using following steps:

1) Unplug the board from PC
2) Connect MIDI in port to MIDI out port
3) Connect the board to PC
4) Verify that board is in bootloader mode (both integrated LEDs on board are turned on) and unplug MIDI cable from the board

#### Official OpenDeck boards v1.2.x

These board variants have two-pin header marked BTLDR underneath MIDI out connector, on the far-left side of the board. The board can be rebooted into bootloader mode with following steps:

1) Unplug the board from PC
2) Connect two pins on BTLDR header together
3) Connect the board to PC
4) Verify that board is in bootloader mode (both integrated LEDs on board are turned on)
5) After the board is in bootloader mode make sure pins on BTLDR header aren't connected anymore

#### Arduino Uno

#### Arduino Mega

Connect GND and MISO pins located on the ATmega2560 programming header together while the board is powered down. After the board is powered on, both RX and TX LEDs should be on. If they're not, manually reset the board by pressing the reset button once. Once both LEDs are on, make sure GND and MISO pins aren't connected together anymore. Two pins needed to enter bootloader mode are in red square on the picture below.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/arduino_mega_dfu_hw.jpg)

#### Arduino Leonardo

#### Arduino Pro Micro

#### Teensy++ 2.0

## Updating firmware

**IMPORTANT: After the firmware update, board sometimes initializes the internal EEPROM memory which can take some time. It is very important not to turn the board off during this process as the EEPROM memory can get corrupted in this case. After this process is done, LED indicators on the board blink alternatively few times.**

### Official OpenDeck boards v1.1.x and v1.2.0

These boards use [LUFA Mass storage bootloader](http://fourwalledcubicle.com/blog/2013/03/magic/) for firmware updating. When the board is in bootloader mode it will show on PC as removable drive called "OpenDeck".

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/btldr_disk.png)
_Windows OS showing the OpenDeck drive_

The drive contains two files: `EEPROM.BIN` and `FLASH.BIN`.

![OPENDECK drive contents](https://github.com/paradajz/OpenDeck/blob/master/bin/img/btldr_contents.png)

`EEPROM.BIN` file contains all configuration data stored on board. `FLASH.BIN` file is firmware currently on board.

If you're using macOS, please note that this bootloader is incompatible with Finder app. Finder tries to copy some files to every drive which "confuses" this bootloader. Because of this, firmware cannot be updated using Finder. Please use terminal to copy only `FLASH.bin` to OpenDeck drive or some other file manager.

When updating new firmware, several steps are necessary:

1) Enter bootloader mode
2) Delete the existing `FLASH.BIN` file
3) Copy new `FLASH.bin` on drive. If any warnings appear, ignore them. `FLASH.bin` can be located in directory under `bin/compiled/opendeck/` in extracted OpenDeck release.
4) Eject the drive - **Do not** just unplug the board from USB port because the board will stay in Firmware update mode that way, even though firmware will actually be updated. If using Windows, please use "Eject" command available when right-clicking the drive. **"Safely remove drive" option won't work in Windows**. When using other OS, use the appropriate command.

### Every other OpenDeck board

Official OpenDeck board version v1.2.1 and up, as well as all other Arduino/Teensy boards are using [LUFA HID bootloader](http://fourwalledcubicle.com/blog/2013/03/the-new-lufa-bootloader/).

To update the firmware on these boards, follow these steps:

1) Reboot board to bootloader mode
2) Extract downloaded OpenDeck release archive file and go to `scripts` directory
3) Depending on your OS, do the following:

* Windows: Open `hid_dfu_windows.bat`
* Mac OS X: Open terminal window in `scripts` directory and type the following:

`chmod +x hid_dfu_mac.sh && ./hid_dfu_mac.sh`

Note: Mac OS X 10.13 or higher is required.

* Linux: Open terminal window in `scripts` directory and type the following:

`chmod +x hid_dfu_linux.sh && ./hid_dfu_linux.sh`

4) Select the board on which to update the firmware. Following text should appear (taken on Linux):

        Info: In case of errors please run this script with super-user rights.
        Please select the board for which you want to update firmware:
        1 - Official OpenDeck board
        2 - Arduino Mega
        3 - Arduino Uno
        4 - Arduino Leonardo
        5 - Arduino Pro Micro
        6 - Teensy++ 2.0
        7 - Arduino Mega6mux

5) Once the board is selected, FW update process will be finished usually within 30 seconds, depending on the board. After that, terminal window will automatically close and board will automatically load the new firmware.

_The following screenshots are taken on Windows OS, but the output is the same on every OS_

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/dfu_hid_win_terminal_1.png)

_Start of firmware update procedure_

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/dfu_hid_win_terminal_2.png)

_End of firmware update procedure_
