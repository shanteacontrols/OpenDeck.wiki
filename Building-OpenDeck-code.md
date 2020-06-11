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

It is assumed here Ubuntu 16.04 or higher is used, or alternatively, same versions using [Windows subsystem for Linux on Windows 10](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Run the following commands from terminal to download the necessary packages:

```
cd
sudo apt-get install -y wget make srecord git avrdude
sudo snap install yq
git clone https://github.com/Synapseware/avr-toolchain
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

Notes if using Ubuntu 18.04:

Due to the [following bug](https://bugs.launchpad.net/ubuntu/+source/glibc/+bug/1772918), following commands should also be used on Ubuntu 18.04 for the time being:

    echo 'export LANG=C' >> ~/.bashrc
    source ~/.bashrc

## macOS

Run the following commands from terminal to download the necessary packages (assuming [Homebrew](https://brew.sh/) is installed):

```
cd
brew tap osx-cross/avr
brew install git wget avr-gcc coreutils findutils srecord avrdude grep yq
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

    make TARGETNAME=<target>

To compile the code for Arduino Leonardo as an example, first change directory to `OpenDeck/src`. Next, run the following command:

    make TARGETNAME=leonardo

If the command run was successful, output should look like the following:

```
paradajz@localhost:~/dev/OpenDeck/src$ make TARGETNAME=leonardo
Building: ../modules/lufa/LUFA/Drivers/USB/Core/AVR8/Device_AVR8.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/AVR8/EndpointStream_AVR8.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/AVR8/Endpoint_AVR8.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/AVR8/PipeStream_AVR8.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/AVR8/Pipe_AVR8.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/AVR8/USBController_AVR8.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/AVR8/USBInterrupt_AVR8.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/ConfigDescriptors.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/DeviceStandardReq.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/Events.c
Building: ../modules/lufa/LUFA/Drivers/USB/Core/USBTask.c
Building: ../modules/lufa/LUFA/Drivers/USB/Class/Device/AudioClassDevice.c
Building: ../modules/lufa/LUFA/Drivers/USB/Class/Device/MIDIClassDevice.c
Building: board/common/Common.cpp
Building: board/avr/variants/avr8/atmega32u4/leonardo/Map.cpp
Building: board/avr/variants/avr8/atmega32u4/leonardo/Setup.cpp
Building: board/avr/common/Bootloader.cpp
Building: board/avr/common/EEPROM.cpp
Building: board/avr/common/ISR.cpp
Building: board/avr/common/Init.cpp
Building: common/OpenDeckMIDIformat/OpenDeckMIDIformat.cpp
Building: board/avr/usb/midi/USB.cpp
Building: board/common/usb/descriptors/midi/Descriptors.c
Building: board/avr/uart/UART.cpp
Building: board/common/uart/UART.cpp
Building: board/common/io/Input.cpp
Building: board/common/io/Indicators.cpp
Building: board/common/io/Analog.cpp
Building: board/common/io/Output.cpp
Building: application/main.cpp
Building: application/database/Database.cpp
Building: application/OpenDeck/sysconfig/Get.cpp
Building: application/OpenDeck/sysconfig/Set.cpp
Building: application/OpenDeck/sysconfig/SysConfig.cpp
Building: application/OpenDeck/OpenDeck.cpp
Building: application/io/analog/Analog.cpp
Building: application/io/analog/FSR.cpp
Building: application/io/analog/Potentiometer.cpp
Building: application/io/buttons/Buttons.cpp
Building: application/io/buttons/Hooks.cpp
Building: application/io/common/Common.cpp
Building: application/io/encoders/Encoders.cpp
Building: application/io/leds/LEDs.cpp
Building: application/io/touchscreen/Touchscreen.cpp
Building: application/io/touchscreen/model/sdw/SDW.cpp
Building: application/io/touchscreen/model/nextion/Nextion.cpp
Building: ../modules/sysex/src/SysExConf.cpp
Building: ../modules/midi/src/MIDI.cpp
Building: ../modules/dbms/src/LESSDB.cpp
Creating executable: build/application/leonardo/release/leonardo.elf
srec_cat: warning: option "-Little_Endian_MAximum" is deprecated, please use
    "-MAximum_Little_Endian" instead
srec_cat: warning: option "-Little_Endian_Cyclic_Redundancy_Check_16" is
    deprecated, please use "-Cyclic_Redundancy_Check_16_Little_Endian" instead
AVR Memory Usage
----------------
Device: atmega32u4

Program:   30254 bytes (92.3% Full)
(.text + .data + .bootloader)

Data:       2180 bytes (85.2% Full)
(.data + .bss + .noinit)
```