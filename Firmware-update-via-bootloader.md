Firmware on boards already loaded with OpenDeck firmware can be updated using built-in bootloader, which eliminates the need for an external tool.

- [Bootloader entry](#bootloader-entry)
  * [Software-based entry](#software-based-entry)
    + [Web UI](#web-ui)
    + [SysEx](#sysex)
  * [Hardware-based entry](#hardware-based-entry)
    + [Official OpenDeck boards](#official-opendeck-boards)
    + [Arduino Mega](#arduino-mega)
    + [Teensy++ 2.0](#teensy---20)
- [Updating firmware](#updating-firmware)

## Bootloader entry

All OpenDeck boards have two ways of activating firmware update (bootloader) mode. First one is through software, and second through hardware. Note that software trigger can be used only if OpenDeck firmware isn't corrupted. Hardware triggering differs depending on the board version. Once the board has received bootloader mode request, it will automatically reboot. After this two integrated LEDs on board will be turned on.

### Software-based entry

To reset the board into bootloader mode using software trigger, Web interface can be used. Alternative is sending special SysEx command directly to the board without Web interface.

#### Web UI

To activate bootloader mode on OpenDeck board using Web UI first press info button on the bottom of sidebar:

![](img/webui_btldr_1.png)

After the info screen opens, press "Bootloader mode"

![](img/webui_btldr_2.png)

#### SysEx

To activate bootloader mode manually by sending SysEx message, send the following request to the board:

* Command: `F0 00 53 43 00 00 55 F7`

*Note: handshake message must be sent before sending any other SysEx commands. See [here](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#handshake-request).* 

### Hardware-based entry

Hardware-based bootloader entry can always be used even if OpenDeck firmware is corrupted. For this reason, it is not possible to "brick" the OpenDeck boards when firmware update is performed. This method varies on different boards.

#### Official OpenDeck boards

These board variants have two-pin header marked BTLDR underneath MIDI out connector, on the far-left side of the board. The board can be rebooted into bootloader mode with following steps:

1) Unplug the board from PC
2) Connect two pins on BTLDR header together
3) Connect the board to PC
4) Verify that board is in bootloader mode (both integrated LEDs on board are turned on)
5) After the board is in bootloader mode make sure pins on BTLDR header aren't connected anymore

#### Arduino Mega

Connect GND and MISO pins located on the ATmega2560 programming header together while the board is powered down. After the board is powered on, both RX and TX LEDs should be on. If they're not, manually reset the board by pressing the reset button once. Once both LEDs are on, make sure GND and MISO pins aren't connected together anymore. Two pins needed to enter bootloader mode are in red square on the picture below.

![](img/arduino_mega_dfu_hw.jpg)

#### Teensy++ 2.0

## Updating firmware
