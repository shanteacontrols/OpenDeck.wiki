Supported operating system for flashing STM32 boards other than STM32F4 Discovery is Ubuntu 22.04 only. For STM32F4 Discovery board, any operating system can be used. 

- [Prerequisites](#prerequisites)
- [Flashing STM32 Black Pill boards](#flashing-stm32-black-pill-boards)
  - [Bootloader mode](#bootloader-mode)
  - [Flashing](#flashing)
    - [STM32F401CC Black Pill](#stm32f401cc-black-pill)
    - [STM32F401CE Black Pill](#stm32f401ce-black-pill)
    - [STM32F411 Black Pill](#stm32f411-black-pill)
- [Flashing Waveshare Core STM32 boards](#flashing-waveshare-core-stm32-boards)
  - [Preparation and bootloader mode](#preparation-and-bootloader-mode)
    - [Waveshare Core405R](#waveshare-core405r)
    - [Waveshare Core407I](#waveshare-core407i)
    - [Waveshare Core407V](#waveshare-core407v)
  - [Flashing](#flashing)
    - [Waveshare Core405R](#waveshare-core405r)
    - [Waveshare Core407I](#waveshare-core407i)
    - [Waveshare Core407V](#waveshare-core407v)
- [Flashing STM32F4VE board](#flashing-stm32f4ve-board)
  - [Bootloader mode](#bootloader-mode)
  - [Flashing](#flashing)
- [Flashing TPyBoard board](#flashing-tpyboard-board)
  - [Bootloader mode](#bootloader-mode)
  - [Flashing](#flashing)
- [Flashing STM32F4 Discovery board](#flashing-stm32f4-discovery-board)
  - [Bootloader mode](#bootloader-mode)
  - [Flashing](#flashing)

## Prerequisites

This section can be skipped if flashing [STM32F4 Discovery](#flashing-stm32f4-discovery-board) board. 

Follow [this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware) up to the "Building the firmware section".

## Flashing STM32 Black Pill boards

OpenDeck currently supports the following Black Pill boards:

* [STM32F401CC Black Pill](https://stm32-base.org/boards/STM32F401CCU6-WeAct-Black-Pill-V1.2.html)
* [STM32F401CE Black Pill](https://stm32-base.org/boards/STM32F401CEU6-WeAct-Black-Pill-V3.0)
* [STM32F411 Black Pill](https://stm32-base.org/boards/STM32F411CEU6-WeAct-Black-Pill-V2.0.html)

All boards look identical with the only difference being slightly different MCU - even the pinout is the same. STM32F401CC might miss "Key" button but that is irrelevant for the OpenDeck firmware.

![](https://stm32-base.org/assets/img/boards/STM32F411CEU6_WeAct_Black_Pill_V2.0-2.jpg)

These boards have built-in bootloader which can be used to program them without the need for external tool.

### Bootloader mode

To enter bootloader mode on these boards, follow this procedure:

1) Connect the board to the computer with a USB-C cable
2) Hold down BOOT0 button
3) While holding down BOOT0 button, press and hold NRST button for 1 second
4) Release NRST button while still holding BOOT0 button for another 1 second
5) Release BOOT0 button
6) Run the following command in the container: `sudo dfu-util -l`

When the board is in bootloader mode, output will look like the following:

```
(.venv) ubuntu@opendeck ~/workspace/OpenDeck master
> sudo dfu-util -l
dfu-util 0.10

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2020 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Deducing device DFU version from functional descriptor length
Found Runtime: [05ac:8213] ver=0208, devnum=4, cfg=1, intf=3, path="6-6.1", alt=0, name="UNKNOWN", serial="C8BCC8B0C70E"
Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, path="6-4", alt=3, name="@Device Feature/0xFFFF0000/01*004 e", serial="319534513030"
Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, path="6-4", alt=2, name="@OTP Memory /0x1FFF7800/01*512 e,01*016 e", serial="319534513030"
Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, path="6-4", alt=1, name="@Option Bytes  /0x1FFFC000/01*016 e", serial="319534513030"
Found DFU: [0483:df11] ver=2200, devnum=5, cfg=1, intf=0, path="6-4", alt=0, name="@Internal Flash  /0x08000000/04*016Kg,01*064Kg,03*128Kg", serial="319534513030"
```

In case your output looks like this:

```
(.venv) ubuntu@opendeck ~/workspace/OpenDeck master
> sudo dfu-util -l
dfu-util 0.10

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2020 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Deducing device DFU version from functional descriptor length
Found Runtime: [05ac:8213] ver=0208, devnum=4, cfg=1, intf=3, path="6-6.1", alt=0, name="UNKNOWN", serial="C8BCC8B0C70E"
```

Repeat the bootloader mode procedure until you get the output as in first block.

### Flashing

#### STM32F401CC Black Pill

Execute the following command in the container:

    make flash TARGET=blackpill401cc FLASH_TOOL=dfu

#### STM32F401CE Black Pill

Execute the following command in the container:

    make flash TARGET=blackpill401ce FLASH_TOOL=dfu

#### STM32F411 Black Pill

Execute the following command in the container:

    make flash TARGET=blackpill411 FLASH_TOOL=dfu

## Flashing Waveshare Core STM32 boards

Just like Black Pill boards, all supported Waveshare Core boards have built-in bootloader which can be used to program them without the need for external tool.

### Preparation and bootloader mode

Before plugging the Core boards to the computer, make sure the jumpers on the board match with the picture for specific Core board (pictures below). All boards have a switch which is marked in red square on each picture. Pay close attention to it - when the switch is in `Flash` position, this means that the board boots whatever firmware is currently on the MCU. When the board is new, no firmware is loaded. Putting the switch in `System` position will make the board boot into DFU (Device Firmware Update) mode which will allow you to flash the board. **Before flashing, make sure the switch is in `System` position, but after flashing, the switch must be in `Flash` position**.

#### Waveshare Core405R

![](img/ws_core_405r_jumpers.jpg)

#### Waveshare Core407I

![](img/ws_core_407i_jumpers.jpg)

#### Waveshare Core407V

![](img/ws_core_407v_jumpers.jpg)

### Flashing

#### Waveshare Core405R

Execute the following command in the container:

    make flash TARGET=ws_core405r FLASH_TOOL=dfu

#### Waveshare Core407I

Execute the following command in the container:

    make flash TARGET=ws_core407i FLASH_TOOL=dfu

#### Waveshare Core407V

Execute the following command in the container:

    make flash TARGET=ws_core407v FLASH_TOOL=dfu

## Flashing STM32F4VE board

This board has built-in bootloader which can be used to program it without the need for external tool.

![](img/stm32f4ve.jpg)

### Bootloader mode

To enter bootloader mode on this board, make sure to connect BT0 pin together with 3V pin, as shown in the picture below **before turning the board on**.

![](img/stm32f4ve_btldr_jumper.jpg)

Once those pins are connected, connect the board to the computer and then remove the jumper.

### Flashing

Execute the following command in the container:

    make flash TARGET=stm32f4ve FLASH_TOOL=dfu

## Flashing TPyBoard board

This board has built-in bootloader which can be used to program it without the need for external tool.

![](img/tpyboard.jpg)

### Bootloader mode

To enter bootloader mode on this board, make sure to connect B0 pin together with 3V pin, as shown in the picture below **before turning the board on**.

![](img/tpyboard_btldr_jumper.jpg)

Once those pins are connected, connect the board to the computer and then remove the jumper.

### Flashing

Execute the following command in the container:

    make flash TARGET=tpyboard FLASH_TOOL=dfu

## Flashing STM32F4 Discovery board

![](img/stm32f4discovery.jpg "STM32F4 Discovery")

### Bootloader mode

This board ships with mass-storage bootloader, which means that once it's plugged into the computer via mini USB cable, it will show up as disk drive named `DIS_F407VG`. The disk drive can then be used to flash the board.

### Flashing

To flash the board, simply download the binary from `discovery.bin` file from the [latest OpenDeck release](https://github.com/shanteacontrols/OpenDeck/releases/latest) to the drive. After a few seconds, the board will reboot and the integrated LEDs on board will flash 4 times, indicating that the firmware is loaded. To actually use the board as OpenDeck device, connect the micro USB cable to the board. More info about using this board without mini USB cable is available [here](https://github.com/shanteacontrols/OpenDeck/wiki/STM32F4-Discovery#1).
