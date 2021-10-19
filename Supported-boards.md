The table below contains basic information for all officially supported OpenDeck boards:

| Board                                                                                           | Power                             | MCU         | DIN MIDI      | DMX            | LED indicators | Digital inputs | Digital outputs | Analog inputs | Schematic                                                                                                                                                                             |   |
|-------------------------------------------------------------------------------------------------|-----------------------------------|-------------|---------------|----------------|----------------|----------------|-----------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| [Official OpenDeck board](https://www.tindie.com/products/paradajz/opendeck-diy-midi-platform/) | USB B                             | STM32F405RG | Yes           | Yes  [[5]](#5) | Yes            | 64             | 48              | 32            | [Link](https://github.com/paradajz/OpenDeck/blob/master/bin/sch/opendeck/v2.0.1/OpenDeck-r2.0.1.pdf)                                                                                  |   |
| [Arduino Mega2560](https://store.arduino.cc/products/arduino-mega-2560-rev3)                    | USB B, Power jack 7-12V [[1]](#1) | ATmega2560  | Yes [[3]](#3) | Yes  [[5]](#5) | Yes            | 32             | 14              | 16            | [Link](https://www.arduino.cc/en/uploads/Main/arduino-mega2560_R3-sch.pdf)                                                                                                            |   |
| [Arduino Mega2560 w/ Mux Shield v2](https://mayhewlabs.com/products/mux-shield-2)               | USB B, Power jack 7-12V [[1]](#1) | ATmega2560  | Yes [[3]](#3) | Yes  [[5]](#5) | Yes            | 32             | 8               | 48            | [Link](https://mayhewlabs.com/media/Mux_Shield_II_Rev0%20Schematic.pdf)                                                                                                               |   |
| [Teensy++ 2.0](https://www.pjrc.com/store/teensypp.html)                                        | Mini USB                          | AT90USB1286 | Yes [[3]](#3) | Yes  [[5]](#5) | No             | 16             | 16              | 8             | [Link](https://www.pjrc.com/teensy/schematic2.gif)                                                                                                                                    |   |
| [STM32F4 Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html)               | Mini USB [[2]](#2)                | STM32F407VG | Yes [[4]](#4) | Yes  [[5]](#5) | Yes            | 18             | 16              | 7             | [Link](https://www.st.com/content/ccc/resource/technical/document/user_manual/70/fe/4a/3f/e7/e1/4f/7d/DM00039084.pdf/files/DM00039084.pdf/jcr:content/translations/en.DM00039084.pdf) |   |
| [STM32F401 Black Pill](https://stm32-base.org/boards/STM32F401CCU6-WeAct-Black-Pill-V1.2.html)  | USB C                             | STM32F401CE | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 8              | 9               | 9             | [Link](https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F401CCU6_WeAct_Black_Pill_V1.2.pdf)                                                                           |   |
| [STM32F401 Black Pill](https://stm32-base.org/boards/STM32F411CEU6-WeAct-Black-Pill-V2.0)       | USB C                             | STM32F411CE | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 8              | 9               | 9             | [Link](https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F411CEU6_WeAct_Black_Pill_V2.0.pdf)                                                                           |   |
| [Waveshare Core407I](https://www.waveshare.com/core407i.htm)                                    | Mini USB                          | STM32F407IG | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 64             | 48              | 16            | [Link](https://www.waveshare.com/w/upload/5/58/CorexxxV-Schematic.pdf)                                                                                                                |   |

## Notes

Amount of IO is fixed in hardware only for official OpenDeck board - all the other boards can be modified by editing [YAML configuration](https://github.com/shanteacontrols/OpenDeck/wiki/Creating-custom-board-variant) and adding input or output shift registers or multiplexers.

### General

All OpenDeck-supported boards can run in standalone mode without PC. The boards work normally with external power supply via DC jacks (if present on board) or with standard USB chargers.

### 1

Power can be applied to any connector.

### 2

Normally, this board is powered via mini USB connector present on board, while micro USB connector is used only for USB communication. To use only single micro USB for both power and USB communication, PA9 pin should be connected to any 5V pin on board __only__ if OpenDeck firmware is loaded on the board first to avoid damaging the board.

### 3

This board doesn't have DIN MIDI connectors and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/sch_midi_atmega.png)

Check the [Connections](https://github.com/paradajz/OpenDeck/wiki/Connections#din-midi) wiki page for correct pinout.

### 4

This board doesn't have DIN MIDI connectors and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/sch_midi_stm32.png)

Check the [Connections](https://github.com/paradajz/OpenDeck/wiki/Connections#din-midi) wiki page for correct pinout.

### 5

This board doesn't have DMX connector and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/dmx_sch.png)

Check the [Connections](https://github.com/paradajz/OpenDeck/wiki/Connections#dmx) wiki page for correct pinout.