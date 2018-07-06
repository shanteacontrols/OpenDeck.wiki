This document explains how to flash various Arduino boards with OpenDeck firmware using Windows and Linux. In order to program the Arduino boards, additional Arduino is used with ArduinoISP sketch loaded on it.

- [Arduino as an programmer](#arduino-as-an-programmer)
  * [Arduino IDE](#arduino-ide)
  * [Wiring](#wiring)
    + [Arduino Uno pinout](#arduino-uno-pinout)
    + [Arduino Leonardo pinout](#arduino-leonardo-pinout)
    + [Target board pinout](#target-board-pinout)
- [Flashing](#flashing)

# Arduino as an programmer

Arduino loaded with ArduinoISP sketch serves as an programmer used to flash AVR microcontrollers. Any version of Arduino Uno works, although Arduino Leonardo is recommended option since it doesn't require extra 10uF capacitor between Reset pin and GND (it is also much faster due to native USB capability).

## Arduino IDE

If Arduino IDE isn't installed, it can be downloaded from www.arduino.cc. Write down the Arduino installation directory since it will be needed later. Once Arduino IDE is opened, under "Tools>Board" select "Arduino/Genuino Uno or Arduino Leonardo". Make sure to select the right port under "Tools>Port". Next, under "File>Examples" select "11.ArduinoISP>ArduinoISP". Upload the sketch to Arduino.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/arduinoisp_01_sketch.jpg)

## Wiring

Before flashing, Arduino as an programmer must be connected to the target board.

### Arduino Uno pinout

| ArduinoISP pin | Target pin |
|---------|------------|
| 10      | Reset      |
| 11      | MOSI       |
| 12      | MISO       |
| 13      | SCK        |
| 5V      | 5V         |
| GND     | GND        |

If Arduino Uno is being used as programmer, 10uF capacitor connected between "Reset pin" and "GND" is needed.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/arduinoisp_02_cap.jpg "Capacitor between Reset and ground")

_Important: If you're using electrolytic capacitor like the one in the picture, make sure to connect positive (longer) pin to to "Reset" and negative (shorter) to GND._

### Arduino Leonardo pinout

| ArduinoISP pin | Target pin |
|----------------|------------|
| 10             | Reset      |
| 16             | MOSI       |
| 14             | MISO       |
| 15             | SCK        |
| 5V             | 5V         |
| GND            | GND        |

_Note: Pins 14, 15 and 16 on Arduino Leonardo are located on ICSP header._

### Target board pinout

Table below shows pinout for various boards.

| Signal | Uno   | Leonardo | Pro Micro | Mega  |
|--------|-------|----------|-----------|-------|
| MOSI   | 11    | 16       | 16        | 51    |
| MISO   | 12    | 14       | 14        | 50    |
| SCK    | 13    | 15       | 15        | 52    |
| GND    | GND   | GND      | GND       | GND   |
| 5V     | 5V    | 5V       | 5V        | 5V    |
| Reset  | Reset | Reset    | Reset     | Reset |

Note that Arduino Mega and Arduino Uno come with two programming headers. First one is ATmega16u2, or ATmega8u2 on older Arduino revisions. This MCU is responsible for USB communication between PC and main MCU. Second is to program the main MCU - ATmega2560 for Mega and ATmega328P for Uno. Table above lists pinout for the second header (for the main MCU).

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/mega_headers.jpg "Programming headers on Arduino Mega")

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/uno_headers.jpg "Programming headers on Arduino Uno")

Easiest way to connect Uno, Leonardo and Mega target boards to ArduinoISP is to use 6-pin IDC cable from programming header on Arduino used as ISP to appropriate header on target board, with reset wire on cable from ArduinoISP (second wire from the left on the cable) being cut and connected to pin 10 on ArduinoISP, as shown on the picture below.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/arduinoisp_03_target.jpg "Connection between programmer and target board.")

# Flashing

Depending on your operating system, launch `upload_windows.bat` or `upload_linux.sh` script which will guide you through flashing process.

If using Linux, script must be first marked as "executable". To do this, enter this command in terminal (make sure you're positioned in directory where script is located):

    chmod +x upload_linux.sh

On Linux, script should be run with sudo command:

    sudo ./upload_linux.sh

If you get errors that target isn't responding, double check the wiring between the target board and programmer (ArduinoISP). Output below shows output from successful flashing procedure of Arduino Leonardo on Windows.

    This is a list of all available COM ports:
    COM17 = \Device\Serial2
    Please type in correct COM port on which ArduinoISP is connected (number only): 17
    Please type in path to Arduino installation directory (no spaces!): D:\Applications\arduino-1.8.5
    Please select board you want to flash and then press enter:
    1 - Arduino Uno with ATmega8u2
    2 - Arduino Uno with ATmega16u2 (more common)
    3 - Arduino Mega2560 with ATmega8u2
    4 - Arduino Mega2560 with ATmega16u2 (more common)
    5 - Arduino Leonardo
    6 - Arduino Pro Micro
    Enter board number: 5
    Connect programmer to ATmega32u4 programming header on Arduino Leonardo board and then press enter.


    avrdude.exe: AVR device initialized and ready to accept instructions

    Reading | ################################################## | 100% 0.03s

    avrdude.exe: Device signature = 0x1e9587 (probably m32u4)
    avrdude.exe: erasing chip
    avrdude.exe: reading input file "0x3f"
    avrdude.exe: writing lock (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude.exe: 1 bytes of lock written
    avrdude.exe: verifying lock memory against 0x3f:
    avrdude.exe: load data lock data from input file 0x3f:
    avrdude.exe: input file 0x3f contains 1 bytes
    avrdude.exe: reading on-chip lock data:

    Reading | ################################################## | 100% 0.01s

    avrdude.exe: verifying ...
    avrdude.exe: 1 bytes of lock verified
    avrdude.exe: reading input file "0xc8"
    avrdude.exe: writing efuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude.exe: 1 bytes of efuse written
    avrdude.exe: verifying efuse memory against 0xc8:
    avrdude.exe: load data efuse data from input file 0xc8:
    avrdude.exe: input file 0xc8 contains 1 bytes
    avrdude.exe: reading on-chip efuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude.exe: verifying ...
    avrdude.exe: 1 bytes of efuse verified
    avrdude.exe: reading input file "0xd0"
    avrdude.exe: writing hfuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude.exe: 1 bytes of hfuse written
    avrdude.exe: verifying hfuse memory against 0xd0:
    avrdude.exe: load data hfuse data from input file 0xd0:
    avrdude.exe: input file 0xd0 contains 1 bytes
    avrdude.exe: reading on-chip hfuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude.exe: verifying ...
    avrdude.exe: 1 bytes of hfuse verified
    avrdude.exe: reading input file "0xff"
    avrdude.exe: writing lfuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude.exe: 1 bytes of lfuse written
    avrdude.exe: verifying lfuse memory against 0xff:
    avrdude.exe: load data lfuse data from input file 0xff:
    avrdude.exe: input file 0xff contains 1 bytes
    avrdude.exe: reading on-chip lfuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude.exe: verifying ...
    avrdude.exe: 1 bytes of lfuse verified

    avrdude.exe: safemode: Fuses OK (E:C8, H:D0, L:FF)

    avrdude.exe done.  Thank you.


    avrdude.exe: AVR device initialized and ready to accept instructions

    Reading | ################################################## | 100% 0.03s

    avrdude.exe: Device signature = 0x1e9587 (probably m32u4)
    avrdude.exe: NOTE: "flash" memory has been specified, an erase cycle will be performed
                To disable this feature, specify the -D option.
    avrdude.exe: erasing chip
    avrdude.exe: reading input file "bin\fw_leonardo.hex"
    avrdude.exe: input file bin\fw_leonardo.hex auto detected as Intel Hex
    avrdude.exe: writing flash (23688 bytes):

    Writing | ################################################## | 100% 26.38s

    avrdude.exe: 23688 bytes of flash written
    avrdude.exe: verifying flash memory against bin\fw_leonardo.hex:
    avrdude.exe: load data flash data from input file bin\fw_leonardo.hex:
    avrdude.exe: input file bin\fw_leonardo.hex auto detected as Intel Hex
    avrdude.exe: input file bin\fw_leonardo.hex contains 23688 bytes
    avrdude.exe: reading on-chip flash data:

    Reading | ################################################## | 100% 14.77s

    avrdude.exe: verifying ...
    avrdude.exe: 23688 bytes of flash verified
    avrdude.exe: reading input file "0x2f"
    avrdude.exe: writing lock (1 bytes):

    Writing | ################################################## | 100% 0.02s

    avrdude.exe: 1 bytes of lock written
    avrdude.exe: verifying lock memory against 0x2f:
    avrdude.exe: load data lock data from input file 0x2f:
    avrdude.exe: input file 0x2f contains 1 bytes
    avrdude.exe: reading on-chip lock data:

    Reading | ################################################## | 100% 0.01s

    avrdude.exe: verifying ...
    avrdude.exe: 1 bytes of lock verified

    avrdude.exe: safemode: Fuses OK (E:C8, H:D0, L:FF)

    avrdude.exe done.  Thank you.

    Press any key to continue . . .

Flashing Arduino Mega2560 board under Linux is shown below.

    paradajz@paradajz-VirtualBox:~/Desktop/OpenDeck_arduino$ chmod +x upload_linux.sh 
    paradajz@paradajz-VirtualBox:~/Desktop/OpenDeck_arduino$ sudo ./upload_linux.sh 
    This is a list of all available COM ports:
    [    0.004000] console [tty0] enabled
    [    7.340129] usb 1-2: ch341-uart converter now attached to ttyUSB0
    Please type in correct tty port on which ArduinoISP is connected (ie. ttyUSB0):
    ttyUSB0
    Please type in path to Arduino installation directory (no spaces!):
    /home/paradajz/Downloads/arduino-1.8.5/
    Please select board you want to flash and then press enter:
    1 - Arduino Uno with ATmega8u2
    2 - Arduino Uno with ATmega16u2 (more common)
    3 - Arduino Mega2560 with ATmega8u2
    4 - Arduino Mega2560 with ATmega16u2 (more common)
    5 - Arduino Leonardo
    6 - Arduino Pro Micro
    4
    Connect programmer to ATmega16u2 programming header on Arduino Mega2560 board and then press enter.


    avrdude: AVR device initialized and ready to accept instructions

    Reading | ################################################## | 100% 0.03s

    avrdude: Device signature = 0x1e9489 (probably m16u2)
    avrdude: erasing chip
    avrdude: reading input file "0x3f"
    avrdude: writing lock (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of lock written
    avrdude: verifying lock memory against 0x3f:
    avrdude: load data lock data from input file 0x3f:
    avrdude: input file 0x3f contains 1 bytes
    avrdude: reading on-chip lock data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of lock verified
    avrdude: reading input file "0xf0"
    avrdude: writing efuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of efuse written
    avrdude: verifying efuse memory against 0xf0:
    avrdude: load data efuse data from input file 0xf0:
    avrdude: input file 0xf0 contains 1 bytes
    avrdude: reading on-chip efuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of efuse verified
    avrdude: reading input file "0xd3"
    avrdude: writing hfuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of hfuse written
    avrdude: verifying hfuse memory against 0xd3:
    avrdude: load data hfuse data from input file 0xd3:
    avrdude: input file 0xd3 contains 1 bytes
    avrdude: reading on-chip hfuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of hfuse verified
    avrdude: reading input file "0xff"
    avrdude: writing lfuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of lfuse written
    avrdude: verifying lfuse memory against 0xff:
    avrdude: load data lfuse data from input file 0xff:
    avrdude: input file 0xff contains 1 bytes
    avrdude: reading on-chip lfuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of lfuse verified

    avrdude: safemode: Fuses OK (E:F0, H:D3, L:FF)

    avrdude done.  Thank you.


    avrdude: AVR device initialized and ready to accept instructions

    Reading | ################################################## | 100% 0.02s

    avrdude: Device signature = 0x1e9489 (probably m16u2)
    avrdude: NOTE: "flash" memory has been specified, an erase cycle will be performed
            To disable this feature, specify the -D option.
    avrdude: erasing chip
    avrdude: reading input file "bin/fw_16u2.hex"
    avrdude: input file bin/fw_16u2.hex auto detected as Intel Hex
    avrdude: writing flash (7484 bytes):

    Writing | ################################################## | 100% 8.71s

    avrdude: 7484 bytes of flash written
    avrdude: verifying flash memory against bin/fw_16u2.hex:
    avrdude: load data flash data from input file bin/fw_16u2.hex:
    avrdude: input file bin/fw_16u2.hex auto detected as Intel Hex
    avrdude: input file bin/fw_16u2.hex contains 7484 bytes
    avrdude: reading on-chip flash data:

    Reading | ################################################## | 100% 4.81s

    avrdude: verifying ...
    avrdude: 7484 bytes of flash verified
    avrdude: reading input file "0x2f"
    avrdude: writing lock (1 bytes):

    Writing | ################################################## | 100% 0.02s

    avrdude: 1 bytes of lock written
    avrdude: verifying lock memory against 0x2f:
    avrdude: load data lock data from input file 0x2f:
    avrdude: input file 0x2f contains 1 bytes
    avrdude: reading on-chip lock data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of lock verified

    avrdude: safemode: Fuses OK (E:F0, H:D3, L:FF)

    avrdude done.  Thank you.

    Connect programmer to ATmega2560 programming header on Arduino Mega2560 board and then press enter.


    avrdude: AVR device initialized and ready to accept instructions

    Reading | ################################################## | 100% 0.03s

    avrdude: Device signature = 0x1e9801 (probably m2560)
    avrdude: erasing chip
    avrdude: reading input file "0x3f"
    avrdude: writing lock (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of lock written
    avrdude: verifying lock memory against 0x3f:
    avrdude: load data lock data from input file 0x3f:
    avrdude: input file 0x3f contains 1 bytes
    avrdude: reading on-chip lock data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of lock verified
    avrdude: reading input file "0xfc"
    avrdude: writing efuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of efuse written
    avrdude: verifying efuse memory against 0xfc:
    avrdude: load data efuse data from input file 0xfc:
    avrdude: input file 0xfc contains 1 bytes
    avrdude: reading on-chip efuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of efuse verified
    avrdude: reading input file "0xd6"
    avrdude: writing hfuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of hfuse written
    avrdude: verifying hfuse memory against 0xd6:
    avrdude: load data hfuse data from input file 0xd6:
    avrdude: input file 0xd6 contains 1 bytes
    avrdude: reading on-chip hfuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of hfuse verified
    avrdude: reading input file "0xff"
    avrdude: writing lfuse (1 bytes):

    Writing | ################################################## | 100% 0.01s

    avrdude: 1 bytes of lfuse written
    avrdude: verifying lfuse memory against 0xff:
    avrdude: load data lfuse data from input file 0xff:
    avrdude: input file 0xff contains 1 bytes
    avrdude: reading on-chip lfuse data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of lfuse verified

    avrdude: safemode: Fuses OK (E:FC, H:D6, L:FF)

    avrdude done.  Thank you.


    avrdude: AVR device initialized and ready to accept instructions

    Reading | ################################################## | 100% 0.02s

    avrdude: Device signature = 0x1e9801 (probably m2560)
    avrdude: NOTE: "flash" memory has been specified, an erase cycle will be performed
            To disable this feature, specify the -D option.
    avrdude: erasing chip
    avrdude: reading input file "bin/fw_mega.hex"
    avrdude: input file bin/fw_mega.hex auto detected as Intel Hex
    avrdude: writing flash (20762 bytes):

    Writing | ################################################## | 100% 20.38s

    avrdude: 20762 bytes of flash written
    avrdude: verifying flash memory against bin/fw_mega.hex:
    avrdude: load data flash data from input file bin/fw_mega.hex:
    avrdude: input file bin/fw_mega.hex auto detected as Intel Hex
    avrdude: input file bin/fw_mega.hex contains 20762 bytes
    avrdude: reading on-chip flash data:

    Reading | ################################################## | 100% 12.19s

    avrdude: verifying ...
    avrdude: 20762 bytes of flash verified
    avrdude: reading input file "0x2f"
    avrdude: writing lock (1 bytes):

    Writing | ################################################## | 100% 0.02s

    avrdude: 1 bytes of lock written
    avrdude: verifying lock memory against 0x2f:
    avrdude: load data lock data from input file 0x2f:
    avrdude: input file 0x2f contains 1 bytes
    avrdude: reading on-chip lock data:

    Reading | ################################################## | 100% 0.01s

    avrdude: verifying ...
    avrdude: 1 bytes of lock verified

    avrdude: safemode: Fuses OK (E:FC, H:D6, L:FF)

    avrdude done.  Thank you.

    paradajz@paradajz-VirtualBox:~/Desktop/OpenDeck_arduino$ 
