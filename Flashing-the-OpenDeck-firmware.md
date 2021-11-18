This document explains how to flash OpenDeck firmware on supported boards.

Supported operating systems for flashing are:

* Windows 10 (STM32 boards only)
* Ubuntu 20.04
* macOS 10.15+

- [Flashing AVR boards](#flashing-avr-boards)
  - [Loading the ArduinoISP sketch to programmer board](#loading-the-arduinoisp-sketch-to-programmer-board)
  - [Wiring](#wiring)
    - [Programmer board pinout](#programmer-board-pinout)
    - [Target board pinout](#target-board-pinout)
    - [Arduino Mega](#arduino-mega)
  - [Required packages](#required-packages)
    - [Ubuntu](#ubuntu)
    - [macOS](#macos)
  - [Getting the binaries](#getting-the-binaries)
  - [Flashing](#flashing)
- [Flashing STM32 Black Pill boards](#flashing-stm32-black-pill-boards)
  - [Getting the binaries](#getting-the-binaries-1)
  - [Bootloader mode](#bootloader-mode)
  - [Required packages](#required-packages-1)
    - [Ubuntu](#ubuntu)
    - [macOS](#macos)
    - [Windows](#windows)
  - [Flashing](#flashing)
    - [macOS and Linux](#macos-and-linux)
    - [Windows](#windows)
- [Flashing Waveshare Core STM32 boards](#flashing-waveshare-core-stm32-boards)
  - [Getting the binaries](#getting-the-binaries-2)
  - [Preparation and bootloader mode](#preparation-and-bootloader-mode)
    - [Waveshare Core405R](#waveshare-core405r)
    - [Waveshare Core407I](#waveshare-core407i)
    - [Waveshare Core407V](#waveshare-core407v)
  - [Flashing](#flashing)
- [Flashing STM32F4 Discovery board](#flashing-stm32f4-discovery-board)
  - [Getting the binary](#getting-the-binary)
  - [Bootloader mode and flashing](#bootloader-mode-and-flashing)

# Flashing AVR boards

_Note: Flashing AVR boards on Windows isn't supported._

Currently supported AVR boards are the following:

* Arduino Mega2560 (and the small Meduino variant, exactly the same pinout)
  * Mux Shield v2 firmware variant which runs on the same board
* Teensy++ 2.0

In order to program the supported AVR boards, another Arduino board is used with ArduinoISP sketch loaded on it. Arduino loaded with ArduinoISP sketch serves as an *programmer* used to flash supported *target* board (this distinction will be used through the steps). Currently supported programmer Arduino boards are the following:

* Arduino Mega2560
* Arduino Uno
* Arduino Pro Micro
* Arduino Leonardo

Even though you can use Arduino Uno/Pro Micro/Leonardo as an an programmer which will load OpenDeck firmware to a supported target board, those boards cannot run OpenDeck firmware. The reason for this is that those boards lack the necessary resources required for the OpenDeck firmware to run (flash/RAM/EEPROM). Of all the supported programmer boards, Arduino Leonardo or Pro Micro are recommended. Arduino Mega2560 and Arduino Uno require extra 10uF capacitor between Reset pin and GND (as shown on the picture below), although any other supported programmer board will work as well.

![](img/arduinoisp_02_cap.jpg "Capacitor between Reset and ground")

## Loading the ArduinoISP sketch to programmer board

**Important: Before continuing, make sure that the target board you intend to program with the programmer board is not connected to the PC.**

To start with, make sure Arduino IDE is installed first. Arduino IDE can be downloaded from www.arduino.cc. Once the Arduino is downloaded, installed and started, under `Tools>Board` select the board you are intending to use as an programmer (not the target board on which you will flash the firmware). Also make sure to select the right port on which the board is enumerated under `Tools>Port`. Next, under `File>Examples` select `11.ArduinoISP>ArduinoISP`. Upload the sketch to Arduino programmer board.

![](img/arduinoisp_01_sketch.jpg)

## Wiring

Before flashing, Arduino as an programmer must be connected to the target board. Flashing uses a total of 6 signals (MOSI, MISO, SCK, GND, 5V and Reset). The tables below list the correct way of connecting the pins between the programmer and target board.

### Programmer board pinout

The table below lists the location of required signals on programmer boards.

| Signal | Pin/Uno | Pin/Leonardo | Pin/Pro Micro | Pin/Mega |
|--------|---------|--------------|---------------|----------|
| MOSI   | 11      | 10*          | 16            | 51       |
| MISO   | 12      | 11*          | 14            | 50       |
| SCK    | 13      | 9*           | 15            | 52       |
| GND    | GND     | GND          | GND           | GND      |
| 5V     | 5V      | 5V           | 5V            | 5V       |
| Reset  | 10      | 10           | 10            | 10       |

_Note*: Pins 10*, 11* and 9* on Arduino Leonardo are located on ICSP header. Not to be confused with normal pins 10, 11 and 9 on the right header._

Each Arduino board contains ICSP header on which all the listed signals are located, except for the reset signal - for this use case use pin 10. Don't confuse Reset __signal__ with Reset __pin__! Pin 10 is used on all programmer boards as reset __signal__ which is connected to Reset __pin__ on target board, as mentioned in the table below.

![](img/icsp.jpg "ICSP pinout")

If Arduino Uno is being used as programmer, 10uF capacitor connected between "Reset pin" and "GND" is needed.

_Important: If you're using electrolytic capacitor like the one in the picture, make sure to connect positive (longer) pin to to "Reset" and negative (shorter) to GND._

### Target board pinout

The table below lists the location of required signals on target boards which will be flashed with OpenDeck firmware.

| Signal | Pin/Mega2560/ATmega2560 | Pin/Mega2560/ATmega16u2 | Pin/Teensy++ 2.0 |
|--------|-------------------------|-------------------------|------------------|
| MOSI   | 51                      | MOSI                    | PB2              |
| MISO   | 50                      | MISO                    | PB3              |
| SCK    | 52                      | SCK                     | PB1              |
| GND    | GND                     | GND                     | GND              |
| 5V     | 5V                      | 5V                      | 5V               |
| Reset  | Reset                   | Reset                   | Reset            |

_Note: don't connect target board to USB to avoid confusion with ports later in the flashing process._

### Arduino Mega

Arduino Mega has two microcontrollers. Each microcontroller has its own programming header. First header is for ATmega16u2, or ATmega8u2 (unsupported) on older Arduino revisions. This MCU is responsible for USB communication between PC and main MCU. Second header is for ATmega2560 (main MCU). **Both MCUs need to be flashed in order for OpenDeck firmware to work.**

![](img/mega_headers.jpg "Programming headers on Arduino Mega")

Pinout for the entire Mega2560 board can be found [here](https://osoyoo.com/wp-content/uploads/2017/08/arduino_mega_2560_pinout.png).

## Required packages

### Ubuntu

_If the instructions [from this page](https://github.com/paradajz/OpenDeck/wiki/Building-OpenDeck-code#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here Ubuntu 20.04 is used. Earlier versions are not supported, and newer versions aren't tested.

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
cd && \
wget https://downloads.arduino.cc/arduino-1.8.13-linux64.tar.xz -O arduino.tar.xz && \
tar -xf arduino.tar.xz && \
rm arduino.tar.xz && \
echo "export PATH=$(pwd)/arduino-1.8.13/hardware/tools/avr/bin:${PATH}" >> ~/.bashrc && \
sudo cp $(pwd)/arduino-1.8.13/hardware/tools/avr/etc/avrdude.conf /etc/avrdude.conf && \
source ~/.bashrc
```

### macOS

_Note: M1 macs aren't tested._

_If the instructions [from this page](https://github.com/paradajz/OpenDeck/wiki/Building-OpenDeck-code#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here macOS Catalina or higher is used. Earlier versions are not supported. Run the following commands from terminal to download the necessary packages (assuming [Homebrew](https://brew.sh/) is installed).

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
cd && \
brew install bash findutils coreutils || \
wget https://downloads.arduino.cc/arduino-1.8.13-macosx.zip -O arduino.zip && \
unzip arduino.zip && \
rm arduino.zip && \
mv Arduino.app arduino-1.8.13 && \
echo "export PATH=$(pwd)/arduino-1.8.13/Contents/Java/hardware/tools/avr/bin:/usr/local/opt/binutils/bin:${PATH}" >> ~/.profile && \
sudo cp $(pwd)/arduino-1.8.13/Contents/Java/hardware/tools/avr/etc/avrdude.conf /etc/avrdude.conf && \
source ~/.profile
```

## Getting the binaries

Default binaries for AVR boards provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) are named like this:

* ATmega16u2: `mega16u2.hex`
* ATmega2560: `mega2560.hex`
* ATmega2560 for use with [Mux Shield v2](https://mayhewlabs.com/products/mux-shield-2): `mega2560_muxsh2.hex`
* Teensy++ 2.0: `teensy2pp.hex`

Make sure to download the required binary (or binaries) before performing the next step.

## Flashing

`flash.sh` script in `scripts` directory is designed to guide the user through AVR flashing process. On Linux, the script should be run either with sudo or the current user should be added to the `dialout` group in order for read/write access to serial ports to work. To run the script, enter this command in terminal (make sure you're positioned in root OpenDeck directory):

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
    * WSL: ttySX (where X corresponds with COMX port name from Windows)                                            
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
download appropriate .hex file: https://github.com/paradajz/OpenDeck/releases
.hex file can be found in release assets.

Tip: you can also drag .hex file to the terminal - path to the binary will be printed.
Path: '/home/paradajz/Downloads/mega16u2.hex' 
Connect programmer to programming header on the board and then press enter.


avrdude: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.00s

avrdude: Device signature = 0x1e9489 (probably m16u2)
avrdude: erasing chip
avrdude: reading input file "0xff"
avrdude: writing lock (1 bytes):

Writing |                                                    | 0% 0.00s ***failed;  
Writing | ################################################## | 100% 0.06s

avrdude: 1 bytes of lock written
avrdude: reading input file "0xf8"
avrdude: writing efuse (1 bytes):

Writing | ################################################## | 100% 0.00s

avrdude: 1 bytes of efuse written
avrdude: reading input file "0xd0"
avrdude: writing hfuse (1 bytes):

Writing | ################################################## | 100% 0.00s

avrdude: 1 bytes of hfuse written
avrdude: reading input file "0xff"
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
avrdude: reading input file "/home/paradajz/Downloads/mega16u2.hex"
avrdude: input file /home/paradajz/Downloads/mega16u2.hex auto detected as Intel Hex
avrdude: writing flash (16226 bytes):

Writing | ################################################## | 100% 2.14s

avrdude: 16226 bytes of flash written
avrdude: verifying flash memory against /home/paradajz/Downloads/mega16u2.hex:
avrdude: load data flash data from input file /home/paradajz/Downloads/mega16u2.hex:
avrdude: input file /home/paradajz/Downloads/mega16u2.hex auto detected as Intel Hex
avrdude: input file /home/paradajz/Downloads/mega16u2.hex contains 16226 bytes
avrdude: reading on-chip flash data:

Reading | ################################################## | 100% 1.18s

avrdude: verifying ...
avrdude: 16226 bytes of flash verified

avrdude: safemode: Fuses OK (E:F8, H:D0, L:FF)

avrdude done.  Thank you.


avrdude: AVR device initialized and ready to accept instructions

Reading | ################################################## | 100% 0.00s

avrdude: Device signature = 0x1e9489 (probably m16u2)
avrdude: reading input file "0xef"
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

If you get errors that target isn't responding, double check the wiring between the target board and programmer (ArduinoISP).

# Flashing STM32 Black Pill boards

OpenDeck currently supports [STM32F401 Black Pill](https://stm32-base.org/boards/STM32F401CCU6-WeAct-Black-Pill-V1.2.html) and [STM32F411 Black Pill](https://stm32-base.org/boards/STM32F411CEU6-WeAct-Black-Pill-V2.0.html) development boards.

Both boards look identical with the only difference being slightly different MCU - even the pinout is the same.

![](https://stm32-base.org/assets/img/boards/STM32F411CEU6_WeAct_Black_Pill_V2.0-2.jpg)

These boards have built-in bootloader which can be used to program them without the need for external tool.

## Getting the binaries

Default binaries for Black Pill boards provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) are named like this:

* STM32F401 Black Pill: `blackpill401.hex`
* STM32F411 Black Pill: `blackpill411.hex`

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

_If the instructions [from this page](https://github.com/paradajz/OpenDeck/wiki/Building-OpenDeck-code#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here Ubuntu 20.04 is used. Earlier versions are not supported, and newer versions aren't tested.

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
sudo apt install dfu-util
```

### macOS

_Note: M1 macs aren't tested._

_If the instructions [from this page](https://github.com/paradajz/OpenDeck/wiki/Building-OpenDeck-code#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here macOS Catalina or higher is used. Earlier versions are not supported. Run the following commands from terminal to download the necessary packages (assuming [Homebrew](https://brew.sh/) is installed).

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
brew install dfu-util
```

### Windows 

Download [Particle CLI tools](https://binaries.particle.io/cli/installer/windows/ParticleCLISetup.exe) which includes `dfu-util` for Windows and install it. More information on Particle CLI tools can be found on [this link](https://docs.particle.io/tutorials/developer-tools/cli/).

Note: While installing this tool, it will look like it stopped responding for a while. Just leave it until it finishes - it takes a few minutes. At one point it will ask you to install some drivers. Click on yes.

Connect the Black Pill board to your PC and enter [bootloader mode](#bootloader-mode). 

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

Before plugging the Core boards to PC, make sure the jumpers on the board match with the picture for specific Core board (pictures below). All boards have a switch which is marked in red square on each picture. Pay close attention to it - when the switch is in `Flash` position, this means that the board boots whatever firmware is currently on the MCU. When the board is new, no firmware is loaded. Putting the switch in `System` position will make the board boot into DFU (Device Firmware Update) mode which will allow you to flash the board. **Before flashing, make sure the switch is in `System` position, but after flashing, the switch must be in `Flash` position**.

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

This board ships with mass-storage bootloader, which means that once it's plugged into PC via mini USB cable, it will show up as disk drive named `DIS_F407VG`. To flash the board, simply downloaded binary from previous step to the drive. After a few seconds, the board will reboot and the integrated LEDs on board will flash 3 times, indicating that the firmware is loaded. To actually use the board as OpenDeck device, connect the micro USB cable to the board. More info about using this board without mini USB cable is available [here](https://github.com/shanteacontrols/OpenDeck/wiki/Supported-boards#2).