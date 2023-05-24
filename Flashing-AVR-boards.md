Check the [following Wiki page](https://github.com/shanteacontrols/OpenDeck/wiki/Supported-microcontrollers) for details on which AVR microcontrollers are supported.

Supported operating systems for flashing AVR boards are:

* Ubuntu 20.04
* macOS 10.15+

- [Required packages](#required-packages)
  * [Ubuntu](#ubuntu)
  * [macOS](#macos)
- [Getting the binaries](#getting-the-binaries)
- [Cloning OpenDeck repository](#cloning-OpenDeck-repository)
- [Flashing via Arduino](#flashing-via-arduino)
  * [Loading the ArduinoISP sketch to programmer board](#loading-the-arduinoisp-sketch-to-programmer-board)
  * [Wiring](#wiring)
    + [Programmer board pins](#programmer-board-pins)
      - [Arduino Uno](#arduino-uno)
      - [Arduino Leonardo](#arduino-leonardo)
      - [Arduino Pro Micro](#arduino-pro-micro)
      - [Arduino Mega2560](#arduino-mega2560)
      - [Target board pins](#target-board-pins)
      - [Arduino Mega2560](#arduino-mega2560-1)
      - [Teensy++ 2.0](#teensy---20)
- [Flashing](#flashing)

## Required packages

### Ubuntu

_If the instructions [from this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware#getting-the-packages) have already been followed and executed, this section should be skipped._

It is assumed here Ubuntu 20.04 is used. Earlier versions are not supported, and newer versions aren't tested.

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
cd && \
sudo apt install -y git wget xz-utils && \
wget https://downloads.arduino.cc/arduino-1.8.13-linux64.tar.xz -O arduino.tar.xz && \
tar -xf arduino.tar.xz && \
rm arduino.tar.xz && \
echo "export PATH=$(pwd)/arduino-1.8.13/hardware/tools/avr/bin:${PATH}" >> ~/.bashrc && \
sudo cp $(pwd)/arduino-1.8.13/hardware/tools/avr/etc/avrdude.conf /etc/avrdude.conf && \
source ~/.bashrc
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

Default binaries are provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) with the following naming:

* ATmega16u2: `mega16u2.bin`
* ATmega2560: `mega2560.bin`
* ATmega2560 for use with [Mux Shield v2](https://mayhewlabs.com/products/mux-shield-2): `mega2560_muxsh2.bin`
* Teensy++ 2.0: `teensy2pp.bin`

Make sure to either download the required binary (or binaries) before performing the next step or to prepare your own if you are using [custom board definition](https://github.com/shanteacontrols/OpenDeck/wiki/Creating-custom-board-variant).

## Flashing via Arduino

In order to program the supported AVR boards, another Arduino board can be used with ArduinoISP sketch loaded on it. Arduino loaded with ArduinoISP sketch serves as an *programmer* used to flash supported *target* board (this distinction will be used through the steps). Currently supported programmer Arduino boards are the following:

* Arduino Uno
* Arduino Leonardo
* Arduino Pro Micro
* Arduino Mega2560

Even though Arduino Uno/Pro Micro/Leonardo can be used as an programmer which will load OpenDeck firmware to a supported target board, those boards cannot run OpenDeck firmware. The reason for this is that those boards lack the necessary resources required for the OpenDeck firmware to run (flash/RAM/EEPROM).

### Loading the ArduinoISP sketch to programmer board

**Important: Before continuing, make sure that the target board you intend to program with the programmer board is not connected to the computer.**

To start with, make sure Arduino IDE is installed first. Arduino IDE can be downloaded from [official Arduino website](https://www.arduino.cc/en/software). Once the Arduino is downloaded, installed and started, under `Tools>Board` select the board you are intending to use as an programmer (not the target board on which you will flash the firmware). Also make sure to select the right port on which the board is enumerated under `Tools>Port`. Next, under `File>Examples` select `11.ArduinoISP>ArduinoISP`. Upload the sketch to Arduino programmer board.

![](img/arduinoisp_01_sketch.jpg)

### Wiring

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

#### Programmer board pins

Pictures below have marked required signals on each supported programmer board.

_Note 1: There is a difference in Reset signal on programmer board with Reset signal on target board! On all programmer boards pin 10 is used as Reset signal which then connects to actual Reset pin on target board._

_Note 2: Arduino Mega2560 and Arduino Uno require extra 10µF capacitor between Reset pin and GND (as shown on the picture below) when used as programmer board. __Important: If you're using electrolytic capacitor like the one in the picture below, make sure to connect positive (longer) pin to to "Reset" and negative (shorter) to GND.___

![](img/arduinoisp_02_cap.jpg "Capacitor between Reset and ground")

_Note 3: All pinouts below are modified to show only the required signals from their official documentation. For Arduino boards that's [store.arduino.cc](https://store.arduino.cc/) and [sparkfun.com](https://www.sparkfun.com/) and for Teensy that's [pjrc.com](https://www.pjrc.com/)_

##### Arduino Uno

![](img/avr-programmer-uno.jpg)

##### Arduino Leonardo

![](img/avr-programmer-leonardo.jpg)

##### Arduino Pro Micro

![](img/avr-programmer-promicro.jpg)

##### Arduino Mega2560

![](img/avr-programmer-mega2560.jpg)

##### Target board pins

Pictures below have marked required signals on each supported target board.

##### Arduino Mega2560

Arduino Mega has two microcontrollers. Each microcontroller has its own programming header. The lower one in the picture below is for ATmega2560 which is main MCU on Arduino Mega2560 board. Header in the upper right is for ATmega16u2. This MCU is responsible for USB communication between computer and main MCU. **Both MCUs need to be flashed in order for OpenDeck firmware to work. If your board has ATmega8u2 as USB MCU or it uses chip like CH340 USB-to-serial, you cannot load OpenDeck firmware to that board.**

![](img/avr-target-mega2560.jpg)

##### Teensy++ 2.0

![](img/avr-target-teensy2pp.jpg)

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