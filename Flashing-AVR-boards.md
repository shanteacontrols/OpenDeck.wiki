Check the [following Wiki page](https://github.com/shanteacontrols/OpenDeck/wiki/AVR) for details on which AVR microcontrollers are supported.

Supported operating systems for flashing AVR boards is Ubuntu only.

- [Prerequisites](#prerequisites)
- [Flashing via Arduino](#flashing-via-arduino)
  - [Loading the ArduinoISP sketch to programmer board](#loading-the-arduinoisp-sketch-to-programmer-board)
  - [Wiring](#wiring)
    - [Programmer board pins](#programmer-board-pins)
      - [Arduino Uno](#arduino-uno)
      - [Arduino Leonardo](#arduino-leonardo)
      - [Arduino Pro Micro](#arduino-pro-micro)
      - [Arduino Mega2560](#arduino-mega2560)
      - [Target board pins](#target-board-pins)
      - [Arduino Mega2560](#arduino-mega2560)
      - [Teensy++ 2.0](#teensy---20)
- [Flashing](#flashing)
  - [Arduino Mega](#arduino-mega)
  - [Teensy++ 2.0](#teensy-20)

## Prerequisites

Follow [this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware) up to the "Building the firmware section". On the host machine, ensure that your user account is in `dialout` group with the following command:

    sudo usermod -a -G dialout $USER

This will ensure that serial ports can be accessed without root priviledges. Logout after executing this command for it to take the effect.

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

Once the development environment is ready, the firmware can be built and flashed.

### Arduino Mega

For the Mega board, first, connect the programmer to the ATmega16u2 MCU and then execute the following command inside the container:

`make flash TARGET=mega16u2 FLASH_TOOL=arduino PORT=ttyXYZ`

Next, connect the programmer to the ATmega2560 MCU and then execute the following command inside the container:

`make flash TARGET=mega2560 FLASH_TOOL=arduino PORT=ttyXYZ`

Replace `ttyXYZ` with the port on which the Arduino programmer is connected. This is usually `ttyACM0`.

The same procedure should be followed for the Arduino mega variant with the mux shield, just with different target name (`mega2560_muxsh2`).

### Teensy++ 2.0

Connect the programmer to the required pins and then execute the following command inside the container:

`make flash TARGET=teensy2pp FLASH_TOOL=arduino PORT=ttyXYZ`