All OpenDeck boards with bootloader support two ways of activating firmware update (bootloader) mode. First one is through software, and second through hardware. Note that software trigger can be used only if OpenDeck firmware isn't corrupted. Hardware triggering differs depending on the board version. Once the board has received bootloader mode request, the board will first slowly fade out any connected and turned on LEDs on the board until they're turned off. After this two integrated LEDs on board will be turned on. Depending on the board variant, OpenDeck uses different bootloaders and therefore, different firmware update procedures. 

- [Getting new firmware](#getting-new-firmware)
- [Software-based triggering of bootloader mode](#software-based-triggering-of-bootloader-mode)
  * [Web UI](#web-ui)
  * [SysEx](#sysex)
- [Boards v1.1.x and v1.2.0](#boards-v11x-and-v120)
  * [Hardware-based triggering of bootloader mode](#hardware-based-triggering-of-bootloader-mode)
    + [v1.1.x](#v11x)
    + [v1.2.0](#v120)
  * [Updating firmware](#updating-firmware)
    + [Mac OS X Finder](#mac-os-x-finder)
- [Boards v1.2.1 and above](#boards-v121-and-above)
  * [Hardware-based triggering of bootloader mode](#hardware-based-triggering-of-bootloader-mode-1)
  * [Updating firmware](#updating-firmware-1)

## Getting new firmware

Latest OpenDeck firmware version can be always found in [releases](https://github.com/paradajz/OpenDeck/releases) GitHub section.

In downloaded archive, actual compiled binaries are located under `bin/compiled/board/opendeck` directory. Currently, that directory contains two sub-directories, one for the each currently supported OpenDeck board:

* v1.1.x
* v1.2.x

Revision (last number in version) is irrelevant in software and it's used only to indicate minor board tweaks, such as silk screen or position of certain elements.

## Software-based triggering of bootloader mode

To reset the board into bootloader mode using software trigger, Web interface can be used. Alternative is sending special SysEx command directly to the board without Web interface.

### Web UI

To activate bootloader mode on OpenDeck board using Web UI first press info button on the bottom of sidebar:

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/webui_btldr_1.png)

After the info screen opens, press "Bootloader mode"

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/webui_btldr_2.png)

### SysEx

To activate bootloader mode manually by sending SysEx message, send the following request to the board:

* Command: `F0 00 53 43 00 00 55 F7`

*Note: handshake message must be sent before sending any other SysEx commands. See [here](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#handshake-request).*

## Boards v1.1.x and v1.2.0

These boards use [LUFA Mass storage bootloader](http://fourwalledcubicle.com/blog/2013/03/magic/) for firmware updating. When new firmware version is relased, update can be performed easily without any additional PC software. When the board is in bootloader mode it will show on PC as removable drive called "OpenDeck".

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/btldr_disk.png)
_Windows OS showing the OpenDeck drive_

The drive contains two files: `EEPROM.BIN` and `FLASH.BIN`.

![OPENDECK drive contents](https://github.com/paradajz/OpenDeck/blob/master/bin/img/btldr_contents.png)

`EEPROM.BIN` file contains all configuration data stored on board. `FLASH.BIN` file is firmware currently on board.

### Hardware-based triggering of bootloader mode

#### v1.1.x

These boards can be booted into bootloader mode by using MIDI cable using following steps:

1) Unplug the board from PC
2) Connect MIDI in port to MIDI out port
3) Connect the board to PC
4) Verify that board is in bootloader mode (both integrated LEDs on board are turned on) and unplug MIDI cable from the board

#### v1.2.0

This board variant has two-pin header marked BTLDR underneath MIDI out connector, on the far-left side of the board. The board can be rebooted into bootloader mode with following steps:

1) Unplug the board from PC
2) Connect two pins on BTLDR header together
3) Connect the board to PC
4) Verify that board is in bootloader mode (both integrated LEDs on board are turned on) and make sure pins on BTLDR header aren't connected anymore

### Updating firmware

When updating new firmware, several steps are neccessary:

1) Enter bootloader mode
2) Delete the existing `FLASH.BIN` file
3) Copy new `FLASH.bin` on drive. If any warnings appear, ignore them. `FLASH.bin` can be located in directory under `bin/compiled/board/opendeck/v1.1.x` or `bin/compiled/board/opendeck/v1.2.x` directory in extracted OpenDeck release.
4) Eject the drive - **Do not** just unplug the board from USB port because the board will stay in Firmware update mode that way, even though firmware will actually be updated. If using Windows, please use "Eject" command available when right-clicking the drive. **"Safely remove drive" option won't work in Windows**. When using other OS, use the appropriate command.

#### Mac OS X Finder

If you're using Mac OS X, please note that this bootloader is incompatible with Finder app. Finder tries to copy some files to every drive which "confuses" this bootloader. Because of this, firmware cannot be updated using Finder. Please use terminal to copy only `FLASH.bin` to OpenDeck drive or some other file manager.

## Boards v1.2.1 and above

Since OpenDeck board version v1.2.0, [LUFA HID bootloader](http://fourwalledcubicle.com/blog/2013/03/the-new-lufa-bootloader/) is used.

### Hardware-based triggering of bootloader mode

These board variants use the same procedure as the [board v1.2.0](#v120).

### Updating firmware

1) Reboot board to bootloader mode
2) Extract downloaded OpenDeck release archive file and go to `scripts` directory
3) Depending on your OS, do the following:

* Windows: Open `hid_dfu_windows.bat`
* Mac OS X: Open terminal window in `scripts` directory and type the following:

`chmod 755 hid_dfu_mac.sh && ./hid_dfu_mac.sh`

Note: Mac OS X 10.13 or higher is required.

* Linux: Open terminal window in `scripts` directory and type the following:

`chmod 755 hid_dfu_linux.sh && ./hid_dfu_linux.sh`

4) After a few seconds FW update process will be finished after which terminal window will automatically close and board will automatically load the new firmware

_The following screenshots are taken on Windows OS, but the output is the same on every OS_

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/dfu_hid_win_terminal_1.png)

_Start of firmware update procedure_

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/dfu_hid_win_terminal_2.png)

_End of firmware update procedure_