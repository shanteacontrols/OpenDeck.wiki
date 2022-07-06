Check the [following Wiki page](https://github.com/shanteacontrols/OpenDeck/wiki/Supported-microcontrollers) for details on which AVR microcontrollers are supported.

Supported operating systems for flashing AVR boards are:

* Ubuntu 20.04
* macOS 10.15+
* Windows 10+

- [Required packages](#required-packages)
  * [Ubuntu](#ubuntu)
  * [macOS](#macos)
  * [Windows](#windows)
- [Getting the binaries](#getting-the-binaries)
- [Flashing STM32 Black Pill boards](#flashing-stm32-black-pill-boards)
  * [Bootloader mode](#bootloader-mode)
  * [Flashing](#flashing)
    + [macOS and Linux](#macos-and-linux)
    + [Windows](#windows-1)
- [Flashing Waveshare Core STM32 boards](#flashing-waveshare-core-stm32-boards)
  * [Preparation and bootloader mode](#preparation-and-bootloader-mode)
    + [Waveshare Core405R](#waveshare-core405r)
    + [Waveshare Core407I](#waveshare-core407i)
    + [Waveshare Core407V](#waveshare-core407v)
  * [Flashing](#flashing-1)
- [Flashing STM32F4 Discovery board](#flashing-stm32f4-discovery-board)
  * [Bootloader mode and flashing](#bootloader-mode-and-flashing)
- [Flashing STM32F4VE board](#flashing-stm32f4ve-board)
  * [Bootloader mode](#bootloader-mode-1)
  * [Flashing](#flashing-2)
- [Flashing TPyBoard board](#flashing-tpyboard-board)
  * [Bootloader mode](#bootloader-mode-2)
  * [Flashing](#flashing-3)

## Required packages

### Ubuntu

_If the instructions [from this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here Ubuntu 20.04 is used. Earlier versions are not supported, and newer versions aren't tested.

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
sudo apt install dfu-util
```

### macOS

_Note: M1 macs aren't tested._

_If the instructions [from this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here macOS Catalina or higher is used. Earlier versions are not supported. Run the following commands from terminal to download the necessary packages (assuming [Homebrew](https://brew.sh/) is installed).

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
brew install dfu-util
```

### Windows 

Download [Particle CLI tools](https://binaries.particle.io/cli/installer/windows/ParticleCLISetup.exe) which includes `dfu-util` for Windows and install it. More information on Particle CLI tools can be found on [this link](https://docs.particle.io/tutorials/developer-tools/cli/).

Note: While installing this tool, it will look like it stopped responding for a while. Just leave it until it finishes - it takes a few minutes. At one point it will ask you to install some drivers. Click on yes.

Connect the Black Pill board to your computer and enter [bootloader mode](#bootloader-mode). 

Next, download [Zadig tool](https://zadig.akeo.ie/), install it and launch it. In dropdown, make sure STM32 BOOTLOADER is selected. If STM32 BOOTLOADER isn't available, repeat the bootloader mode procedure. If the tool displays (NONE) or anything other than the `libUSBK` under Driver, select `libUSBK` and click on Install driver. This will take a while.

![](img/zadig.png)

## Getting the binaries

Default binaries are provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) with the following naming:

* STM32F401CC Black Pill: `blackpill401cc.bin`
* STM32F401CE Black Pill: `blackpill401ce.bin`
* STM32F411 Black Pill: `blackpill411.bin`
* Waveshare Core405R: `ws_core405r.bin`
* Waveshare Core407I: `ws_core407i.bin`
* Waveshare Core407V: `ws_core407v.bin`
* STM32F4 Discovery: `discovery.bin`
* STM32F4VE: `stm32f4ve.bin`
* TPyBoard: `tpyboard.bin`

Make sure to either download the required binary (or binaries) before performing the next step or to prepare your own if you are using [custom board definition](https://github.com/shanteacontrols/OpenDeck/wiki/Creating-custom-board-variant).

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

1) Connect the board to computer with USB C cable
2) Hold down BOOT0 button
3) While holding down BOOT0 button, press and hold NRST button for 1 second
4) Release NRST button while still holding BOOT0 button for another 1 second
5) Release BOOT0 button

### Flashing

To flash these boards with built-in bootloader, `dfu-util` tool is used. The procedure on how to use it differs depending on used operating system. This tool uses `.bin` files to flash the firmware.

#### macOS and Linux

_Note: M1 macs aren't tested._

Run the following command in your terminal:

 * macOS: `dfu-util -l`
 * Linux: `sudo dfu-util -l`

When the board is in bootloader mode, output will look like following:

```
paradajzs-MacBook-Pro:~ paradajz$ dfu-util -l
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
paradajzs-MacBook-Pro:~ paradajz$ dfu-util -l
dfu-util 0.10

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2020 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Deducing device DFU version from functional descriptor length
Found Runtime: [05ac:8213] ver=0208, devnum=4, cfg=1, intf=3, path="6-6.1", alt=0, name="UNKNOWN", serial="C8BCC8B0C70E"
paradajzs-MacBook-Pro:~ paradajz$ 
```

repeat the bootloader mode procedure until you get the output as in first block.

Once your output is correct, execute the following command:

 * macOS: `dfu-util -d 0483:df11 -a 0 -i 0 -s 0x8000000:leave -D blackpill411.bin`
 * Linux: `sudo dfu-util -d 0483:df11 -a 0 -i 0 -s 0x8000000:leave -D blackpill411.bin`   

`blackpill411.bin` should be replaced by the correct location and name of compiled binary (eg. `~/Downloads/blackpill411.bin` or your own custom name). If you are running this command in the same directory where this binary is located, then the name of the binary is enough.

Successful output will look like this:

```
dfu-util 0.10

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2020 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

dfu-util: Warning: Invalid DFU suffix signature
dfu-util: A valid DFU suffix will be required in a future dfu-util release!!!
Opening DFU capable USB device...
ID 0483:df11
Run-time device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Setting #0 ...
Determining device status: state = dfuERROR, status = 10
dfuERROR, clearing status
Determining device status: state = dfuIDLE, status = 0
dfuIDLE, continuing
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
Downloading element to address = 0x08000000, size = 198400
Erase           [=========================] 100%       198400 bytes
Erase    done.
Download        [=========================] 100%       198400 bytes
Download done.
File downloaded successfully
Transitioning to dfuMANIFEST state
```

#### Windows

Open Windows Powershell and enter the following command in Powershell:

    dfu-util -l

When the board is in bootloader mode, output will look like following:

```
PS C:\Users\paradajz> dfu-util -l
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to dfu-util@lists.gnumonks.org

Found DFU: [0483:df11] ver=2200, devnum=3, cfg=1, intf=0, alt=3, name="@Device Feature/0xFFFF0000/01*004 e", serial="319534513030"
Found DFU: [0483:df11] ver=2200, devnum=3, cfg=1, intf=0, alt=2, name="@OTP Memory /0x1FFF7800/01*512 e,01*016 e", serial="319534513030"
Found DFU: [0483:df11] ver=2200, devnum=3, cfg=1, intf=0, alt=1, name="@Option Bytes  /0x1FFFC000/01*016 e", serial="319534513030"
Found DFU: [0483:df11] ver=2200, devnum=3, cfg=1, intf=0, alt=0, name="@Internal Flash  /0x08000000/04*016Kg,01*064Kg,03*128Kg", serial="319534513030"
PS C:\Users\paradajz>
```

In case your output looks like this:

```
PS C:\Users\paradajz> dfu-util -l
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to dfu-util@lists.gnumonks.org

PS C:\Users\paradajz>
```

repeat the bootloader mode procedure until you get the output as in first block.

Next, run the following command:

    dfu-util -d 0483:df11 -a 0 -i 0 -s 0x8000000:leave -D blackpill411.bin  

`blackpill411.bin` should be replaced by the correct location and name of compiled binary (eg. `C:\Users\paradajz\Downloads\blackpill411.bin` or your own custom name). If you are running this command in the same directory where this binary is located, then the name of the binary is enough.

Successful output will look like this:

```
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to dfu-util@lists.gnumonks.org

Invalid DFU suffix signature
A valid DFU suffix will be required in a future dfu-util release!!!
Opening DFU capable USB device...
ID 0483:df11
Run-time device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Setting #0 ...
Determining device status: state = dfuERROR, status = 10
dfuERROR, clearing status
Determining device status: state = dfuIDLE, status = 0
dfuIDLE, continuing
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
Downloading to address = 0x08000000, size = 198400
Download        [=========================] 100%       198400 bytes
Download done.
File downloaded successfully
Transitioning to dfuMANIFEST state
```

You can verify that the procedure was successful by checking device manager under Sound category. If OpenDeck device appears, flashing was successful (the name of the device will differ depending on the board you have flashed).

![](img/dev_mgr_opendeck.png)

## Flashing Waveshare Core STM32 boards

Just like Black Pill boards, all supported Waveshare Core boards have built-in bootloader which can be used to program them without the need for external tool.

### Preparation and bootloader mode

Before plugging the Core boards to computer, make sure the jumpers on the board match with the picture for specific Core board (pictures below). All boards have a switch which is marked in red square on each picture. Pay close attention to it - when the switch is in `Flash` position, this means that the board boots whatever firmware is currently on the MCU. When the board is new, no firmware is loaded. Putting the switch in `System` position will make the board boot into DFU (Device Firmware Update) mode which will allow you to flash the board. **Before flashing, make sure the switch is in `System` position, but after flashing, the switch must be in `Flash` position**.

#### Waveshare Core405R

![](img/ws_core_405r_jumpers.jpg)

#### Waveshare Core407I

![](img/ws_core_407i_jumpers.jpg)

#### Waveshare Core407V

![](img/ws_core_407v_jumpers.jpg)

### Flashing

These boards follow the same method of flashing like Black Pill boards. Because of this, same procedure as for Black Pill boards can be followed starting from [this section](#required-packages).

## Flashing STM32F4 Discovery board

![](img/stm32f4discovery.jpg "STM32F4 Discovery")

### Bootloader mode and flashing

This board ships with mass-storage bootloader, which means that once it's plugged into computer via mini USB cable, it will show up as disk drive named `DIS_F407VG`. To flash the board, simply downloaded binary from previous step to the drive. After a few seconds, the board will reboot and the integrated LEDs on board will flash 4 times, indicating that the firmware is loaded. To actually use the board as OpenDeck device, connect the micro USB cable to the board. More info about using this board without mini USB cable is available [here](https://github.com/shanteacontrols/OpenDeck/wiki/STM32F4-Discovery#1).

## Flashing STM32F4VE board

This board has built-in bootloader which can be used to program it without the need for external tool.

![](img/stm32f4ve.jpg)

### Bootloader mode

To enter bootloader mode on this board, make sure to connect BT0 pin together with 3V pin, as shown in the picture below **before turning the board on**.

![](img/stm32f4ve_btldr_jumper.jpg)

Once those pins are connected, connect the board to the computer and then remove the jumper.

### Flashing

This board follows the same method of flashing like Black Pill boards. Because of this, same procedure as for Black Pill boards can be followed starting from [this section](#required-packages).

## Flashing TPyBoard board

This board has built-in bootloader which can be used to program it without the need for external tool.

![](img/tpyboard.jpg)

### Bootloader mode

To enter bootloader mode on this board, make sure to connect B0 pin together with 3V pin, as shown in the picture below **before turning the board on**.

![](img/tpyboard_btldr_jumper.jpg)

Once those pins are connected, connect the board to the computer and then remove the jumper.

### Flashing

This board follows the same method of flashing like Black Pill boards. Because of this, same procedure as for Black Pill boards can be followed starting from [this section](#required-packages).