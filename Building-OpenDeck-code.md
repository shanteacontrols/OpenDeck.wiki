This document will explain how to build OpenDeck code.

- [Getting the packages](#getting-the-packages)
  * [Ubuntu/WSL](#ubuntu-wsl)
  * [macOS](#macos)
- [Cloning OpenDeck repository](#cloning-opendeck-repository)
- [Building the code](#building-the-code)
- [Uploading the compiled code](#uploading-the-compiled-code)


# Getting the packages

The commands listed below are used to install necessary packages in order for the OpenDeck project to be buildable (but also required for flashing).

## Ubuntu/WSL

It is assumed here Ubuntu 20 or higher is used, or alternatively, same versions using [Windows subsystem for Linux on Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Run the following commands from terminal to download the necessary packages:

```
cd
sudo apt-get install -y wget make srecord git avrdude
git clone https://github.com/Synapseware/avr-toolchain
curl -L https://github.com/mikefarah/yq/releases/download/3.4.1/yq_linux_amd64 > yq
chmod +x yq
sudo mv $(pwd)/yq /usr/local/bin/yq
tar xzf avr-toolchain/toolchain/avr8-gnu-toolchain-3.6.2.1759-linux.any.x86_64.tar.gz
rm avrtoolchain.tar.gz
sudo ln -s $(pwd)/avr8-gnu-toolchain-linux_x86_64/ /usr/local/avr
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/9-2019q4/RC2.1/gcc-arm-none-eabi-9-2019-q4-major-x86_64-linux.tar.bz2 -O armtoolchain.tar.bz2
tar xjf armtoolchain.tar.bz2
rm armtoolchain.tar.bz2
sudo ln -s $(pwd)/gcc-arm-none-eabi-9-2019-q4-major/ /usr/local/arm-none-eabi
echo 'export PATH="/usr/local/avr/bin:/usr/local/arm-none-eabi/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## macOS

Run the following commands from terminal to download the necessary packages (assuming [Homebrew](https://brew.sh/) is installed):

```
cd
brew tap osx-cross/avr
brew install git wget avr-gcc coreutils findutils srecord avrdude grep
curl -L https://github.com/mikefarah/yq/releases/download/3.4.1/yq_darwin_amd64 > yq
chmod +x yq
sudo mv $(pwd)/yq /usr/local/bin/yq
wget https://developer.arm.com/-/media/Files/downloads/gnu-rm/9-2019q4/gcc-arm-none-eabi-9-2019-q4-major-mac.tar.bz2 -O armtoolchain.tar.bz2
tar xjf armtoolchain.tar.bz2
rm armtoolchain.tar.bz2
sudo ln -s $(pwd)/gcc-arm-none-eabi-9-2019-q4-major/ /usr/local/arm-none-eabi
echo 'export PATH="/usr/local/arm-none-eabi/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

# Cloning OpenDeck repository

OpenDeck repository uses [several Git sub-modules](https://github.com/paradajz/OpenDeck/tree/master/modules). Therefore, running `git clone url` won't work since those sub-modules won't be cloned. Use the following command to clone an entire repository with sub-modules:

    git clone --recursive https://github.com/paradajz/OpenDeck.git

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
Building: board/avr/common/ISR.cpp
Building: board/avr/common/Flash.cpp
Building: board/avr/common/FlashPages.cpp
Building: board/avr/common/ShiftRegistersWait.cpp
Building: board/avr/common/Bootloader.cpp
Building: board/avr/common/Init.cpp
Building: board/avr/common/NVM.cpp
Building: board/avr/common/Multiplexer.cpp
Building: common/OpenDeckMIDIformat/OpenDeckMIDIformat.cpp
Building: board/avr/uart/UART.cpp
Building: board/common/uart/UART.cpp
Building: application/main.cpp
Building: application/database/CustomInit.cpp
Building: application/database/Database.cpp
Building: application/system/Set.cpp
Building: application/system/System.cpp
Building: application/system/Get.cpp
Building: application/sysex/SysEx.cpp
Building: application/io/common/Common.cpp
Building: ../modules/sysex/src/SysExConf.cpp
Building: ../modules/midi/src/MIDI.cpp
Building: ../modules/dbms/src/LESSDB.cpp
Building: board/common/io/Stubs.cpp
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
Building: ../modules/u8g2/csrc/u8x8_u8toa.c
Building: ../modules/u8g2/csrc/u8x8_8x8.c
Building: ../modules/u8g2/csrc/u8x8_u16toa.c
Building: ../modules/u8g2/csrc/u8x8_display.c
Building: ../modules/u8g2/csrc/u8x8_fonts.c
Building: ../modules/u8g2/csrc/u8x8_byte.c
Building: ../modules/u8g2/csrc/u8x8_cad.c
Building: ../modules/u8g2/csrc/u8x8_gpio.c
Building: ../modules/u8g2/csrc/u8x8_d_ssd1306_128x64_noname.c
Building: ../modules/u8g2/csrc/u8x8_d_ssd1306_128x32.c
Creating executable: build/app/mega2560/release/mega2560.elf
AVR Memory Usage
----------------
Device: atmega2560

Program:   50454 bytes (19.2% Full)
(.text + .data + .bootloader)

Data:       5024 bytes (61.3% Full)
(.data + .bss + .noinit)


Building bootloader...
Building: board/gen/mega2560/Pins.cpp
Building: board/common/Common.cpp
Building: board/avr/variants/avr8/atmega2560/Common.cpp
Building: board/common/bootloader/Bootloader.cpp
Building: board/common/io/Indicators.cpp
Building: board/avr/common/Bootloader.cpp
Building: board/avr/common/Init.cpp
Building: board/avr/common/ShiftRegistersWait.cpp
Building: board/avr/common/Flash.cpp
Building: board/avr/common/FlashPages.cpp
Building: bootloader/updater/Updater.cpp
Building: bootloader/main.cpp
Building: bootloader/SysExParser/SysExParser.cpp
Building: board/avr/uart/UART.cpp
Building: board/common/uart/UART.cpp
Building: common/OpenDeckMIDIformat/OpenDeckMIDIformat.cpp
Creating executable: build/boot/mega2560/release/mega2560.elf
AVR Memory Usage
----------------
Device: atmega2560

Program:    3936 bytes (1.5% Full)
(.text + .data + .bootloader)

Data:        788 bytes (9.6% Full)
(.data + .bss + .noinit)


Merged binary created: ./build/merged/mega2560.hex

```
```