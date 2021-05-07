This document will explain how to build OpenDeck code. Building the code is needed only when creating own board variants since compiled binaries are the part of [OpenDeck releases](https://github.com/paradajz/OpenDeck/releases).

- [Getting the packages](#getting-the-packages)
  * [Ubuntu/WSL](#ubuntu-wsl)
  * [macOS](#macos)
- [Cloning OpenDeck repository](#cloning-opendeck-repository)
- [Building the code](#building-the-code)

# Getting the packages

The commands listed below are used to install necessary packages in order for the OpenDeck project to be buildable (but also required for flashing).

## Ubuntu/WSL

It is assumed here Ubuntu 20.04 or higher is used, or alternatively, same versions using [Windows subsystem for Linux on Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10). Earlier versions are not supported.

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
cd && \
sudo apt-get install -y make srecord git git-lfs curl wget gcc g++ gdb imagemagick dfu-util && \
curl -s https://api.github.com/repos/tomwright/dasel/releases/latest | grep browser_download_url | grep linux_amd64 | cut -d '"' -f 4 | wget -qi - && \
chmod +x dasel_linux_amd64 && \
sudo mv $(pwd)/dasel_linux_amd64 /usr/local/bin/dasel && \
wget https://downloads.arduino.cc/arduino-1.8.13-linux64.tar.xz -O arduino.tar.xz && \
tar -xf arduino.tar.xz && \
rm arduino.tar.xz && \
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/10-2020q4/gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2 && \
tar -xf gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2 && \
rm gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2 && \
echo "export PATH=$(pwd)/arduino-1.8.13/hardware/tools/avr/bin:$(pwd)/gcc-arm-none-eabi-10-2020-q4-major/bin:${PATH}" >> ~/.bashrc && \
sudo cp $(pwd)/arduino-1.8.13/hardware/tools/avr/etc/avrdude.conf /etc/avrdude.conf && \
source ~/.bashrc
```

## macOS

__Note: M1 macs aren't tested.__

It is assumed here macOS Catalina or higher is used. Earlier versions are not supported. Run the following commands from terminal to download the necessary packages (assuming [Homebrew](https://brew.sh/) is installed).

Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
cd && \
brew tap ArmMbed/homebrew-formulae && \
brew install bash srecord git git-lfs arm-none-eabi-gcc dasel gdb imagemagick binutils findutils coreutils unzip wget dfu-util || \
git lfs install && \
wget https://downloads.arduino.cc/arduino-1.8.13-macosx.zip -O arduino.zip && \
unzip arduino.zip && \
rm arduino.zip && \
mv Arduino.app arduino-1.8.13 && \
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/10-2020q4/gcc-arm-none-eabi-10-2020-q4-major-mac.tar.bz2 && \
tar -xf gcc-arm-none-eabi-10-2020-q4-major-mac.tar.bz2 && \
rm gcc-arm-none-eabi-10-2020-q4-major-mac.tar.bz2 && \
echo "export PATH=$(pwd)/arduino-1.8.13/Contents/Java/hardware/tools/avr/bin:$(pwd)/gcc-arm-none-eabi-10-2020-q4-major/bin:/usr/local/opt/binutils/bin:${PATH}" >> ~/.profile && \
sudo cp $(pwd)/arduino-1.8.13/Contents/Java/hardware/tools/avr/etc/avrdude.conf /etc/avrdude.conf && \
source ~/.profile
```

# Cloning OpenDeck repository

OpenDeck repository uses [several Git sub-modules](https://github.com/paradajz/OpenDeck/tree/master/modules). Therefore, running `git clone url` won't work since those sub-modules won't be cloned. Use the following command to clone an entire repository with sub-modules:

    GIT_LFS_SKIP_SMUDGE=1 git clone --recursive https://github.com/paradajz/OpenDeck.git
    cd OpenDeck

Several binaries are stored with [Git LFS](https://git-lfs.github.com/), but are not needed for the build, hence the `GIT_LFS_SKIP_SMUDGE` part.

# Building the code

OpenDeck build process uses Makefile. Using that file, code can be compiled for several targets. To see which targets are available, open `targets` directory in root directory of repository.

The following syntax must be used:

    make TARGET=<target>

To compile the code for Arduino Mega2560 as an example, first change directory to `OpenDeck/src`. Next, run the following command:

    make TARGET=mega2560

If the command run was successful, output should look like the following:

```
paradajz@localhost ~/dev/git/OpenDeck/src master
> make TARGET=mega2560
Building application...                                                         
Generating pins...                                                              
Building: board/gen/mega2560/Pins.cpp                                           
Building: board/common/Common.cpp                                               
Building: board/avr/variants/avr8/atmega2560/Common.cpp                         
Building: board/common/io/Stubs.cpp                                             
Building: board/avr/common/ISR.cpp                                              
Building: board/avr/common/Flash.cpp                                            
Building: board/avr/common/FlashPages.cpp                                       
Building: board/avr/common/ShiftRegistersWait.cpp                               
Building: board/avr/common/Bootloader.cpp                                       
Building: board/avr/common/Init.cpp                                             
Building: board/avr/common/NVM.cpp                                              
Building: board/avr/common/Multiplexer.cpp                                      
Building: board/common/USBMIDIOverSerial/USBMIDIOverSerial.cpp                  
Building: board/avr/uart/UART.cpp                                               
Building: board/common/uart/UART.cpp                                            
Building: application/main.cpp                                                  
Building: application/database/CustomInit.cpp                                   
Building: application/database/Database.cpp                                     
Building: application/system/Set.cpp                                            
Building: application/system/System.cpp                                         
Building: application/system/Get.cpp                                            
Building: application/io/common/Common.cpp                                      
Building: ../modules/sysex/src/SysExConf.cpp
Building: ../modules/midi/src/MIDI.cpp
Building: ../modules/dbms/src/LESSDB.cpp 
Building: application/io/analog/Analog.cpp
Building: board/common/io/Analog.cpp
Building: application/io/leds/LEDs.cpp
Building: board/common/io/Output.cpp
Building: application/io/buttons/Buttons.cpp
Building: application/io/encoders/Encoders.cpp
Building: board/common/io/Input.cpp
Building: application/io/touchscreen/Touchscreen.cpp
Building: application/io/touchscreen/model/viewtech/Viewtech.cpp
Building: application/io/touchscreen/model/nextion/Nextion.cpp
Building: application/io/display/U8X8/U8X8.cpp
Building: application/io/display/Display.cpp
Building: application/io/display/strings/Strings.cpp
Building: board/avr/i2c/I2C.cpp
Building: ../modules/u8g2/csrc/u8x8_string.c
Building: ../modules/u8g2/csrc/u8x8_setup.c
Building: ../modules/u8g2/csrc/u8x8_8x8.c
Building: ../modules/u8g2/csrc/u8x8_u8toa.c
Building: ../modules/u8g2/csrc/u8x8_u16toa.c
Building: ../modules/u8g2/csrc/u8x8_display.c
Building: ../modules/u8g2/csrc/u8x8_fonts.c
Building: ../modules/u8g2/csrc/u8x8_byte.c
Building: ../modules/u8g2/csrc/u8x8_cad.c
Building: ../modules/u8g2/csrc/u8x8_gpio.c
Building: ../modules/u8g2/csrc/u8x8_d_ssd1306_128x64_noname.c
Building: ../modules/u8g2/csrc/u8x8_d_ssd1306_128x32.c
Creating executable: build/app/mega2560/release/mega2560.elf
/usr/lib64/gcc/avr/10/ld: warning: -z relro ignored
AVR Memory Usage
----------------
Device: atmega2560

Program:   49752 bytes (19.0% Full)
(.text + .data + .bootloader)

Data:       4883 bytes (59.6% Full)
(.data + .bss + .noinit)


Building bootloader...
Building: board/gen/mega2560/Pins.cpp
Building: board/common/Common.cpp
Building: board/avr/variants/avr8/atmega2560/Common.cpp
Building: board/common/io/Stubs.cpp
Building: board/common/bootloader/Bootloader.cpp
Building: board/common/io/Indicators.cpp
Building: board/avr/common/Bootloader.cpp
Building: board/avr/common/Init.cpp
Building: board/avr/common/ShiftRegistersWait.cpp
Building: board/avr/common/Flash.cpp
Building: board/avr/common/FlashPages.cpp
Building: bootloader/FwSelector/FwSelector.cpp
Building: bootloader/updater/Updater.cpp
Building: bootloader/main.cpp
Building: bootloader/SysExParser/SysExParser.cpp
Building: board/avr/uart/UART.cpp
Building: board/common/uart/UART.cpp
Building: board/common/USBMIDIOverSerial/USBMIDIOverSerial.cpp
Creating executable: build/boot/mega2560/release/mega2560.elf
/usr/lib64/gcc/avr/10/ld: warning: -z relro ignored
AVR Memory Usage
----------------
Device: atmega2560

Program:    4558 bytes (1.7% Full)
(.text + .data + .bootloader)

Data:        809 bytes (9.9% Full)
(.data + .bss + .noinit)


Merged binary created: ./build/merged/mega2560/release/mega2560.hex

```

Build process creates binaries in `src/build` directory. Binaries in `merged` directory are the ones which are flashed on boards, all other directories are intermediate. For instructions on how to flash compiled binary to the board, follow [this page](https://github.com/paradajz/OpenDeck/wiki/Flashing-the-OpenDeck-firmware).