This document explains how to flash OpenDeck firmware on supported boards.

Supported operating systems for flashing are:

* Windows 10 (STM32 boards only)
* Ubuntu 20.04
* macOS 10.15+

**DISCLAIMER: I take no responsibility if you manage to destroy any board or equipment while following the steps laid out in this document. Flashing OpenDeck firmware to any supported AVR board means that they will not be usable from Arduino IDE anymore, that is, you will not be able to upload sketches to them after the OpenDeck is loaded unless original firmwares and fuse settings are restored. This is beyond the scope of this document. For Teensy++ 2.0 restoration of the ability of uploading sketches with Teensy loader is NOT possible after the OpenDeck firmware is loaded. Proceed at your own risk.**

- [Flashing AVR boards](#flashing-avr-boards)
  * [Loading the ArduinoISP sketch to programmer board](#loading-the-arduinoisp-sketch-to-programmer-board)
  * [Wiring](#wiring)
    + [Programmer board pins](#programmer-board-pins)
      - [Arduino Uno](#arduino-uno)
      - [Arduino Leonardo](#arduino-leonardo)
      - [Arduino Pro Micro](#arduino-pro-micro)
    + [Arduino Mega2560](#arduino-mega2560)
    + [Target board pins](#target-board-pins)
      - [Arduino Mega2560](#arduino-mega2560-1)
      - [Teensy++ 2.0](#teensy-20)
  * [Required packages](#required-packages)
    + [Ubuntu](#ubuntu)
    + [macOS](#macos)
  * [Cloning OpenDeck repository](#cloning-opendeck-repository)
  * [Getting the binaries](#getting-the-binaries)
  * [Flashing](#flashing)
- [Flashing STM32 Black Pill boards](#flashing-stm32-black-pill-boards)
  * [Getting the binaries](#getting-the-binaries-1)
  * [Bootloader mode](#bootloader-mode)
  * [Required packages](#required-packages-1)
    + [Ubuntu](#ubuntu-1)
    + [macOS](#macos-1)
    + [Windows](#windows)
  * [Flashing](#flashing-1)
    + [macOS and Linux](#macos-and-linux)
    + [Windows](#windows-1)
- [Flashing Waveshare Core STM32 boards](#flashing-waveshare-core-stm32-boards)
  * [Getting the binaries](#getting-the-binaries-2)
  * [Preparation and bootloader mode](#preparation-and-bootloader-mode)
    + [Waveshare Core405R](#waveshare-core405r)
    + [Waveshare Core407I](#waveshare-core407i)
    + [Waveshare Core407V](#waveshare-core407v)
  * [Flashing](#flashing-2)
- [Flashing STM32F4 Discovery board](#flashing-stm32f4-discovery-board)
  * [Getting the binary](#getting-the-binary)
  * [Bootloader mode and flashing](#bootloader-mode-and-flashing)
- [Flashing STM32F4VE board](#flashing-stm32f4ve-board)
  * [Getting the binary](#getting-the-binary-1)
  * [Bootloader mode](#bootloader-mode-1)
  * [Flashing](#flashing-3)
- [Flashing TPyBoard board](#flashing-tpyboard-board)
  * [Getting the binary](#getting-the-binary-2)
  * [Bootloader mode](#bootloader-mode-2)
  * [Flashing](#flashing-4)

# Flashing AVR boards

_Note: Flashing AVR boards on Windows isn't supported._

Currently supported AVR boards are the following:

* Arduino Mega2560 (and the small Meduino variant, exactly the same pinout)
  * Mux Shield v2 firmware variant which runs on the same board
* Teensy++ 2.0

In order to program the supported AVR boards, another Arduino board is used with ArduinoISP sketch loaded on it. Arduino loaded with ArduinoISP sketch serves as an *programmer* used to flash supported *target* board (this distinction will be used through the steps). Currently supported programmer Arduino boards are the following:

* Arduino Uno
* Arduino Leonardo
* Arduino Pro Micro
* Arduino Mega2560

Even though Arduino Uno/Pro Micro/Leonardo can be used as an programmer which will load OpenDeck firmware to a supported target board, those boards cannot run OpenDeck firmware. The reason for this is that those boards lack the necessary resources required for the OpenDeck firmware to run (flash/RAM/EEPROM).

## Loading the ArduinoISP sketch to programmer board

**Important: Before continuing, make sure that the target board you intend to program with the programmer board is not connected to the computer.**

To start with, make sure Arduino IDE is installed first. Arduino IDE can be downloaded from [official Arduino website](https://www.arduino.cc/en/software). Once the Arduino is downloaded, installed and started, under `Tools>Board` select the board you are intending to use as an programmer (not the target board on which you will flash the firmware). Also make sure to select the right port on which the board is enumerated under `Tools>Port`. Next, under `File>Examples` select `11.ArduinoISP>ArduinoISP`. Upload the sketch to Arduino programmer board.

![](img/arduinoisp_01_sketch.jpg)

## Wiring

AVR flashing uses a total of 6 pins which need to be connected between two devices:

* MOSI
* MISO
* SCK
* GND
* 5V
* Reset

MOSI from programmer board goes to MOSI on target board, MISO from programmer board goes to MISO on target board etc. All listed pins need to be connected between programmer and target board. For connecting the signals standard breadboard cables can be used (shown on the picture below).

![](img/breadboard_cables.jpg)

Next sections will show where the required pins are located on each supported programmer and target board.

### Programmer board pins

Pictures below have marked required signals on each supported programmer board.

_Note 1: There is a difference in Reset signal on programmer board with Reset signal on target board! On all programmer boards pin 10 is used as Reset signal which then connects to actual Reset pin on target board._

_Note 2: Arduino Mega2560 and Arduino Uno require extra 10µF capacitor between Reset pin and GND (as shown on the picture below) when used as programmer board. __Important: If you're using electrolytic capacitor like the one in the picture below, make sure to connect positive (longer) pin to to "Reset" and negative (shorter) to GND.___

![](img/arduinoisp_02_cap.jpg "Capacitor between Reset and ground")

_Note 3: All pinouts below are modified to show only the required signals from their official documentation. For Arduino boards that's [store.arduino.cc](https://store.arduino.cc/) and [sparkfun.com](https://www.sparkfun.com/) and for Teensy that's [pjrc.com](https://www.pjrc.com/)_

#### Arduino Uno

![](img/avr-programmer-uno.jpg)

#### Arduino Leonardo

![](img/avr-programmer-leonardo.jpg)

#### Arduino Pro Micro

![](img/avr-programmer-promicro.jpg)

### Arduino Mega2560

![](img/avr-programmer-mega2560.jpg)

### Target board pins

Pictures below have marked required signals on each supported target board.

#### Arduino Mega2560

Arduino Mega has two microcontrollers. Each microcontroller has its own programming header. The lower one in the picture below is for ATmega2560 which is main MCU on Arduino Mega2560 board. Header in the upper right is for ATmega16u2. This MCU is responsible for USB communication between computer and main MCU. **Both MCUs need to be flashed in order for OpenDeck firmware to work. If your board has ATmega8u2 as USB MCU or it uses chip like CH340 USB-to-serial, you cannot load OpenDeck firmware to that board.**

![](img/avr-target-mega2560.jpg)

#### Teensy++ 2.0

![](img/avr-target-teensy2pp.jpg)

## Required packages

### Ubuntu

_If the instructions [from this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here Ubuntu 20.04 is used. Earlier versions are not supported, and newer versions aren't tested.

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
cd && \
wget https://downloads.arduino.cc/arduino-1.8.13-linux64.tar.xz -O arduino.tar.xz && \
tar -xf arduino.tar.xz && \
rm arduino.tar.xz && \
echo "export PATH=$(pwd)/arduino-1.8.13/hardware/tools/avr/bin:${PATH}" >> ~/.bashrc && \
sudo cp $(pwd)/arduino-1.8.13/hardware/tools/avr/etc/avrdude.conf /etc/avrdude.conf && \
source ~/.bashrc && \
sudo apt install git
```

### macOS

_Note: M1 macs aren't tested._

_If the instructions [from this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here macOS Catalina or higher is used. Earlier versions are not supported. Run the following commands from terminal to download the necessary packages (assuming [Homebrew](https://brew.sh/) is installed).

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
cd && \
brew install bash findutils coreutils git || \
wget https://downloads.arduino.cc/arduino-1.8.13-macosx.zip -O arduino.zip && \
unzip arduino.zip && \
rm arduino.zip && \
mv Arduino.app arduino-1.8.13 && \
echo "export PATH=$(pwd)/arduino-1.8.13/Contents/Java/hardware/tools/avr/bin:/usr/local/opt/binutils/bin:${PATH}" >> ~/.profile && \
sudo cp $(pwd)/arduino-1.8.13/Contents/Java/hardware/tools/avr/etc/avrdude.conf /etc/avrdude.conf && \
source ~/.profile
```

## Cloning OpenDeck repository

_If the OpenDeck repository is already cloned to your computer, skip this section._

Common requirement for both Ubuntu and macOS when it comes to flashing AVR boards is the presence of OpenDeck repository on your computer. `flash.sh` script is needed to flash the boards and that script is a part of OpenDeck repository. Use the following command to clone the repository (select the entire block and paste in into terminal):

```
cd && \
GIT_LFS_SKIP_SMUDGE=1 git clone --recursive https://github.com/shanteacontrols/OpenDeck.git && \
cd OpenDeck
```

The command can be used on both Ubuntu and macOS.

## Getting the binaries

Default binaries for AVR boards provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) are named like this:

* ATmega16u2: `mega16u2.bin`
* ATmega2560: `mega2560.bin`
* ATmega2560 for use with [Mux Shield v2](https://mayhewlabs.com/products/mux-shield-2): `mega2560_muxsh2.bin`
* Teensy++ 2.0: `teensy2pp.bin`

Make sure to download the required binary (or binaries) before performing the next step.

## Flashing

`flash.sh` script in `scripts` directory in OpenDeck repository is designed to guide the user through AVR flashing process. On Linux, the script should be run either with sudo or the current user should be added to the `dialout` group in order for read/write access to serial ports to work. To run the script, enter this command in terminal (make sure you're positioned in root OpenDeck repository directory):

    ./scripts/flash.sh

Running the same command with sudo:

    sudo ./scripts/flash.sh

Flashing of ATmega16u2 MCU on Arduino Mega board is shown below.

```
paradajz@localhost ~/dev/git/OpenDeck master
> ./scripts/flash.sh                                                                                               
Please type the serial port on which ArduinoISP is connected, without /dev/ part.                                  
Port name usually has the following pattern, where X is number representing the port:                              
    * Linux: ttyACMX (or ttyUSBX)                                                                                  
    * macOS: cu.usbmodemXXX                                                                                       
If unsure, open Arduino IDE and check where your Arduino as an programmer is connected to under Tools/Port.        
Port: ttyACM2                                                                                                      
Please select AVR MCU you want to flash and then press enter:                                                      
     1  at90usb1286                                                                                                
     2  atmega2560                                                                                                 
     3  atmega16u2                                                                                                 
Board number: 3                                                                                                  
                                                                                                                   
Please wait...                                                                                                     

Type the path (location) of the binary you want to flash. 
If you want to flash official binary from OpenDeck repository, go to the following link and
download appropriate .bin file: https://github.com/shanteacontrols/OpenDeck/releases
.bin file can be found in release assets.

Tip: you can also drag .bin file to the terminal - path to the binary will be printed.
Path: '/home/paradajz/Downloads/mega16u2.bin'
Connect programmer to programming header on the board and then press enter.


avrdude: AVR device initialized and ready to accept instructions                                                           
                                                                                                                           
Reading | ################################################## | 100% 0.00s                                                  
                                                                                                                           
avrdude: Device signature = 0x1e9489 (probably m16u2)                                                                      
avrdude: erasing chip                                                                                                      
avrdude: reading input file "0xFF"                                                                                         
avrdude: writing lock (1 bytes):                                                                                           

Writing |                                                    | 0% 0.00s ***failed;                                         
Writing | ################################################## | 100% 0.06s                                                  

avrdude: 1 bytes of lock written                             
avrdude: reading input file "0xF8"                           
avrdude: writing efuse (1 bytes):                            

Writing | ################################################## | 100% 0.01s                                                  

avrdude: 1 bytes of efuse written                            
avrdude: reading input file "0xD0"                           
avrdude: writing hfuse (1 bytes):                            

Writing | ################################################## | 100% 0.01s                                                  

avrdude: 1 bytes of hfuse written                            
avrdude: reading input file "0xFF"                           
avrdude: writing lfuse (1 bytes):                            

Writing | ################################################## | 100% 0.00s                                                  

avrdude: 1 bytes of lfuse written                            

avrdude done.  Thank you.                                    


avrdude: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.00s

avrdude: Device signature = 0x1e9489 (probably m16u2)
avrdude: NOTE: "flash" memory has been specified, an erase cycle will be performed
         To disable this feature, specify the -D option.
avrdude: erasing chip
avrdude: reading input file "/home/paradajz/Downloads/mega16u2.bin"
avrdude: input file /home/paradajz/Downloads/mega16u2.bin auto detected as raw binary
avrdude: writing flash (16358 bytes):

Writing | ################################################## | 100% 3.90s

avrdude: 16358 bytes of flash written
avrdude: verifying flash memory against /home/paradajz/Downloads/mega16u2.bin:
avrdude: load data flash data from input file /home/paradajz/Downloads/mega16u2.bin:
avrdude: input file /home/paradajz/Downloads/mega16u2.bin auto detected as raw binary
avrdude: input file /home/paradajz/Downloads/mega16u2.bin contains 16358 bytes
avrdude: reading on-chip flash data:

Reading | ################################################## | 100% 5.17s

avrdude: verifying ...
avrdude: 16358 bytes of flash verified

avrdude: safemode: Fuses OK (E:F8, H:D0, L:FF)

avrdude done.  Thank you.


avrdude: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.00s

avrdude: Device signature = 0x1e9489 (probably m16u2)
avrdude: reading input file "0xEF"
avrdude: writing lock (1 bytes):

Writing |                                                    | 0% 0.00s ***failed;  
Writing | ################################################## | 100% 0.06s

avrdude: 1 bytes of lock written

avrdude done.  Thank you.
```

During the flashing, avrdude can display error like this (it's also present in the example flashing above):

    Writing |                                                    | 0% 0.00s ***failed;  
    Writing | ################################################## | 100% 0.07s

This error is misleading and can be safely ignored.

If you get errors that target isn't responding, double check the wiring between the target board and programmer board.

# Flashing STM32 Black Pill boards

OpenDeck currently supports the following Black Pill boards:

* [STM32F401CC Black Pill](https://stm32-base.org/boards/STM32F401CCU6-WeAct-Black-Pill-V1.2.html)
* [STM32F401CE Black Pill](https://stm32-base.org/boards/STM32F401CEU6-WeAct-Black-Pill-V3.0)
* [STM32F411 Black Pill](https://stm32-base.org/boards/STM32F411CEU6-WeAct-Black-Pill-V2.0.html)

All boards look identical with the only difference being slightly different MCU - even the pinout is the same. STM32F401CC might miss "Key" button but that is irrelevant for the OpenDeck firmware.

![](https://stm32-base.org/assets/img/boards/STM32F411CEU6_WeAct_Black_Pill_V2.0-2.jpg)

These boards have built-in bootloader which can be used to program them without the need for external tool.

## Getting the binaries

Default binaries for Black Pill boards provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) are named like this:

* STM32F401CC Black Pill: `blackpill401cc.bin`
* STM32F401CE Black Pill: `blackpill401ce.bin`
* STM32F411 Black Pill: `blackpill411.bin`

Make sure to download the required binary (or binaries) before performing the next step.

## Bootloader mode

To enter bootloader mode on these boards, follow this procedure:

1) Connect the board to computer with USB C cable
2) Hold down BOOT0 button
3) While holding down BOOT0 button, press and hold NRST button for 1 second
4) Release NRST button while still holding BOOT0 button for another 1 second
5) Release BOOT0 button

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

## Flashing

To flash these boards with built-in bootloader, `dfu-util` tool is used. The procedure on how to use it differs depending on used operating system. This tool uses `.bin` files to flash the firmware.

### macOS and Linux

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

`blackpill411.bin` should be replaced by the correct location and name of compiled binary (eg. `~/Downloads/blackpill411.bin`). If you are running this command in the same directory where this binary is located, then the name of the binary is enough.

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

### Windows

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

`blackpill411.bin` should be replaced by the correct location and name of compiled binary (eg. ` C:\Users\paradajz\Downloads\blackpill411.bin`). If you are running this command in the same directory where this binary is located, then the name of the binary is enough.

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

# Flashing Waveshare Core STM32 boards

Just like Black Pill boards, all supported Waveshare Core boards have built-in bootloader which can be used to program them without the need for external tool.

## Getting the binaries

Default binaries for Waveshare Core boards provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) are named like this:

* Waveshare Core405R: `ws_core405r.bin`
* Waveshare Core407I: `ws_core407i.bin`
* Waveshare Core407V: `ws_core407v.bin`

Make sure to download the required binary (or binaries) before performing the next step.

## Preparation and bootloader mode

Before plugging the Core boards to computer, make sure the jumpers on the board match with the picture for specific Core board (pictures below). All boards have a switch which is marked in red square on each picture. Pay close attention to it - when the switch is in `Flash` position, this means that the board boots whatever firmware is currently on the MCU. When the board is new, no firmware is loaded. Putting the switch in `System` position will make the board boot into DFU (Device Firmware Update) mode which will allow you to flash the board. **Before flashing, make sure the switch is in `System` position, but after flashing, the switch must be in `Flash` position**.

### Waveshare Core405R

![](img/ws_core_405r_jumpers.jpg)

### Waveshare Core407I

![](img/ws_core_407i_jumpers.jpg)

### Waveshare Core407V

![](img/ws_core_407v_jumpers.jpg)

## Flashing

These boards follow the same method of flashing like Black Pill boards. Because of this, same procedure as for Black Pill boards can be followed starting from [this section](#required-packages-1).

# Flashing STM32F4 Discovery board

![](img/stm32f4discovery.jpg "STM32F4 Discovery")

## Getting the binary

Default binary for STM32F4 Discovery board provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) is named `discovery.bin`. Make sure to download the required binary before performing the next step.

## Bootloader mode and flashing

This board ships with mass-storage bootloader, which means that once it's plugged into computer via mini USB cable, it will show up as disk drive named `DIS_F407VG`. To flash the board, simply downloaded binary from previous step to the drive. After a few seconds, the board will reboot and the integrated LEDs on board will flash 4 times, indicating that the firmware is loaded. To actually use the board as OpenDeck device, connect the micro USB cable to the board. More info about using this board without mini USB cable is available [here](https://github.com/shanteacontrols/OpenDeck/wiki/Connecting-components-to-OpenDeck#2).

# Flashing STM32F4VE board

This board has built-in bootloader which can be used to program it without the need for external tool.

![](img/stm32f4ve.jpg)

## Getting the binary

Default binary for STM32F4VE board provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) is named `stm32f4ve.bin`. Make sure to download the required binary before performing the next step.

## Bootloader mode

To enter bootloader mode on this board, make sure to connect BT0 pin together with 3V pin, as shown in the picture below **before turning the board on**.

![](img/stm32f4ve_btldr_jumper.jpg)

Once those pins are connected, connect the board to the computer and then remove the jumper.

## Flashing

This board follows the same method of flashing like Black Pill boards. Because of this, same procedure as for Black Pill boards can be followed starting from [this section](#required-packages-1).

# Flashing TPyBoard board

This board has built-in bootloader which can be used to program it without the need for external tool.

![](img/tpyboard.jpg)

## Getting the binary

Default binary for TPyBoard board provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) is named `tpyboard.bin`. Make sure to download the required binary before performing the next step.

## Bootloader mode

To enter bootloader mode on this board, make sure to connect B0 pin together with 3V pin, as shown in the picture below **before turning the board on**.

![](img/tpyboard_btldr_jumper.jpg)

Once those pins are connected, connect the board to the computer and then remove the jumper.

## Flashing

This board follows the same method of flashing like Black Pill boards. Because of this, same procedure as for Black Pill boards can be followed starting from [this section](#required-packages-1).