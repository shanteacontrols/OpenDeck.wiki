This section will explain how to connect various components to OpenDeck-compatible boards.

# Table of contents

- [Supported boards](#supported-boards)
  * [Notes](#notes)
    + [General](#general)
- [Connections](#connections)
  * [Buttons](#buttons)
    + [Using buttons on analog inputs](#using-buttons-on-analog-inputs)
    + [Official OpenDeck board](#official-opendeck-board)
      - [Analog inputs](#analog-inputs)
        * [Before v2.0](#before-v20)
        * [v2.0 and above](#v20-and-above)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560)
      - [Analog inputs](#analog-inputs-1)
    + [Teensy++ 2.0](#teensy---20)
      - [Analog inputs](#analog-inputs-2)
    + [STM32F4DISCOVERY](#stm32f4discovery)
      - [Analog inputs](#analog-inputs-3)
    + [STM32F401 Black Pill](#stm32f401-black-pill)
      - [Analog inputs](#analog-inputs-4)
    + [STM32F411 Black Pill](#stm32f411-black-pill)
      - [Analog inputs](#analog-inputs-5)
    + [Waveshare Core405R](#waveshare-core405r)
      - [Analog inputs](#analog-inputs-6)
    + [Waveshare Core407I](#waveshare-core407i)
      - [Analog inputs](#analog-inputs-7)
    + [Waveshare Core407V](#waveshare-core407v)
      - [Analog inputs](#analog-inputs-8)
    + [STM32F4VE](#stm32f4ve)
      - [Analog inputs](#analog-inputs-9)
    + [TPyBoard](#tpyboard)
      - [Analog inputs](#analog-inputs-10)
  * [Rotary encoders](#rotary-encoders)
    + [Official OpenDeck board](#official-opendeck-board-1)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-1)
    + [Teensy++ 2.0](#teensy---20-1)
    + [STM32F4DISCOVERY](#stm32f4discovery-1)
    + [STM32F401 Black Pill](#stm32f401-black-pill-1)
    + [STM32F411 Black Pill](#stm32f411-black-pill-1)
    + [Waveshare Core405R](#waveshare-core405r-1)
    + [Waveshare Core407I](#waveshare-core407i-1)
    + [Waveshare Core407V](#waveshare-core407v-1)
    + [STM32F4VE](#stm32f4ve-1)
    + [TPyBoard](#tpyboard-1)
  * [Potentiometers](#potentiometers)
    + [Official OpenDeck board](#official-opendeck-board-2)
      - [Before v2.0](#before-v20-1)
      - [v2.0 and above](#v20-and-above-1)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-2)
    + [Teensy++ 2.0](#teensy---20-2)
    + [STM32F4DISCOVERY](#stm32f4discovery-2)
    + [STM32F401 Black Pill](#stm32f401-black-pill-2)
    + [STM32F411 Black Pill](#stm32f411-black-pill-2)
    + [Waveshare Core405R](#waveshare-core405r-2)
    + [Waveshare Core407I](#waveshare-core407i-2)
    + [Waveshare Core407V](#waveshare-core407v-2)
    + [STM32F4VE](#stm32f4ve-2)
    + [TPyBoard](#tpyboard-2)
  * [FSRs](#fsrs)
    + [Official OpenDeck board](#official-opendeck-board-3)
      - [Before v2.0](#before-v20-2)
      - [v2.0 and above](#v20-and-above-2)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-3)
    + [Teensy++ 2.0](#teensy---20-3)
    + [STM32F4DISCOVERY](#stm32f4discovery-3)
    + [STM32F401 Black Pill](#stm32f401-black-pill-3)
    + [STM32F411 Black Pill](#stm32f411-black-pill-3)
    + [Waveshare Core405R](#waveshare-core405r-3)
    + [Waveshare Core407I](#waveshare-core407i-3)
    + [Waveshare Core407V](#waveshare-core407v-3)
    + [STM32F4VE](#stm32f4ve-3)
    + [TPyBoard](#tpyboard-3)
  * [Single-color LEDs](#single-color-leds)
    + [Official OpenDeck board](#official-opendeck-board-4)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-4)
    + [Teensy++ 2.0](#teensy---20-4)
    + [STM32F4DISCOVERY](#stm32f4discovery-4)
    + [STM32F401 Black Pill](#stm32f401-black-pill-4)
    + [STM32F411 Black Pill](#stm32f411-black-pill-4)
    + [Waveshare Core405R](#waveshare-core405r-4)
    + [Waveshare Core407I](#waveshare-core407i-4)
    + [Waveshare Core407V](#waveshare-core407v-4)
    + [STM32F4VE](#stm32f4ve-4)
    + [TPyBoard](#tpyboard-4)
  * [RGB LEDs](#rgb-leds)
    + [Official OpenDeck board](#official-opendeck-board-5)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-5)
    + [Teensy++ 2.0](#teensy---20-5)
    + [STM32F4DISCOVERY](#stm32f4discovery-5)
    + [STM32F401 Black Pill](#stm32f401-black-pill-5)
    + [STM32F411 Black Pill](#stm32f411-black-pill-5)
    + [Waveshare Core405R](#waveshare-core405r-5)
    + [Waveshare Core407I](#waveshare-core407i-5)
    + [Waveshare Core407V](#waveshare-core407v-5)
    + [STM32F4VE](#stm32f4ve-5)
    + [TpyBoard](#tpyboard)
  * [Displays](#displays)
    + [Official OpenDeck board](#official-opendeck-board-6)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-6)
    + [Teensy++ 2.0](#teensy---20-6)
    + [STM32F4DISCOVERY](#stm32f4discovery-6)
    + [STM32F401 Black Pill](#stm32f401-black-pill-6)
    + [STM32F411 Black Pill](#stm32f411-black-pill-6)
    + [Waveshare Core405R](#waveshare-core405r-6)
    + [Waveshare Core407I](#waveshare-core407i-6)
    + [Waveshare Core407V](#waveshare-core407v-6)
    + [STM32F4VE](#stm32f4ve-6)
    + [TPyBoard](#tpyboard-5)
  * [DIN MIDI](#din-midi)
    + [Official OpenDeck board](#official-opendeck-board-7)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-7)
    + [Teensy++ 2.0](#teensy---20-7)
    + [STM32F4DISCOVERY](#stm32f4discovery-7)
    + [STM32F401 Black Pill](#stm32f401-black-pill-7)
    + [STM32F411 Black Pill](#stm32f411-black-pill-7)
    + [Waveshare Core405R](#waveshare-core405r-7)
    + [Waveshare Core407I](#waveshare-core407i-7)
    + [Waveshare Core407V](#waveshare-core407v-7)
    + [STM32F4VE](#stm32f4ve-7)
    + [TPyBoard](#tpyboard-6)
  * [Touchscreen](#touchscreen)
    + [Official OpenDeck board](#official-opendeck-board-8)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-8)
    + [STM32F4DISCOVERY](#stm32f4discovery-8)
    + [STM32F401 Black Pill](#stm32f401-black-pill-8)
    + [STM32F411 Black Pill](#stm32f411-black-pill-8)
    + [Waveshare Core405R](#waveshare-core405r-8)
    + [Waveshare Core407I](#waveshare-core407i-8)
    + [Waveshare Core407V](#waveshare-core407v-8)
    + [STM32F4VE](#stm32f4ve-8)
    + [TPyBoard](#tpyboard-7)
  * [DMX](#dmx)
    + [Official OpenDeck board](#official-opendeck-board-9)
    + [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-9)
    + [Teensy++ 2.0](#teensy---20-8)
    + [STM32F4DISCOVERY](#stm32f4discovery-9)
    + [STM32F401 Black Pill](#stm32f401-black-pill-9)
    + [STM32F411 Black Pill](#stm32f411-black-pill-9)
    + [Waveshare Core405R](#waveshare-core405r-9)
    + [Waveshare Core407I](#waveshare-core407i-9)
    + [Waveshare Core407V](#waveshare-core407v-9)
    + [STM32F4VE](#stm32f4ve-9)
    + [TPyBoard](#tpyboard-8)

# Supported boards

The table below contains basic information for all officially supported OpenDeck boards:

| Board                                                                                             | Power                             | MCU                     | DIN MIDI      | DMX            | LED indicators | Digital inputs | Digital outputs | Analog inputs | Schematic                                                                                                                                                                             |   |
|---------------------------------------------------------------------------------------------------|-----------------------------------|-------------------------|---------------|----------------|----------------|----------------|-----------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---|
| [Official OpenDeck board](https://www.tindie.com/products/paradajz/opendeck-diy-midi-platform/)   | USB B                             | STM32F405RG             | Yes           | Yes  [[5]](#5) | Yes            | 64             | 48              | 32            | [Link](https://github.com/paradajz/OpenDeck/blob/master/bin/sch/opendeck/v2.0.1/OpenDeck-r2.0.1.pdf)                                                                                  |   |
| [Arduino Mega2560](https://store.arduino.cc/products/arduino-mega-2560-rev3)                      | USB B, Power jack 7-12V [[1]](#1) | ATmega16u2 + ATmega2560 | Yes [[3]](#3) | Yes  [[5]](#5) | Yes            | 32             | 14              | 16            | [Link](https://www.arduino.cc/en/uploads/Main/arduino-mega2560_R3-sch.pdf)                                                                                                            |   |
| [Arduino Mega2560 Pro Mini / Meduino](http://wiki.epalsite.com/index.php?title=Mega2560_Pro_Mini) | Mini USB                          | ATmega16u2 + ATmega2560 | Yes [[3]](#3) | Yes  [[5]](#5) | Yes            | 32             | 14              | 16            | N/A                                                                                                                                                                                   |   |
| [Arduino Mega2560 w/ Mux Shield v2](https://mayhewlabs.com/products/mux-shield-2)                 | USB B, Power jack 7-12V [[1]](#1) | ATmega16u2 + ATmega2560 | Yes [[3]](#3) | Yes  [[5]](#5) | Yes            | 32             | 8               | 48            | [Link](https://mayhewlabs.com/media/Mux_Shield_II_Rev0%20Schematic.pdf)                                                                                                               |   |
| [Teensy++ 2.0](https://www.pjrc.com/store/teensypp.html)                                          | Mini USB                          | AT90USB1286             | Yes [[3]](#3) | Yes  [[5]](#5) | No             | 16             | 16              | 8             | [Link](https://www.pjrc.com/teensy/schematic2.gif)                                                                                                                                    |   |
| [STM32F4 Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html)                 | Mini USB [[2]](#2)                | STM32F407VG             | Yes [[4]](#4) | Yes  [[5]](#5) | Yes            | 18             | 16              | 7             | [Link](https://www.st.com/content/ccc/resource/technical/document/user_manual/70/fe/4a/3f/e7/e1/4f/7d/DM00039084.pdf/files/DM00039084.pdf/jcr:content/translations/en.DM00039084.pdf) |   |
| [STM32F401 Black Pill](https://stm32-base.org/boards/STM32F401CCU6-WeAct-Black-Pill-V1.2.html)    | USB C                             | STM32F401CE             | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 8              | 9               | 9             | [Link](https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F401CCU6_WeAct_Black_Pill_V1.2.pdf)                                                                           |   |
| [STM32F401 Black Pill](https://stm32-base.org/boards/STM32F411CEU6-WeAct-Black-Pill-V2.0)         | USB C                             | STM32F411CE             | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 8              | 9               | 9             | [Link](https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F411CEU6_WeAct_Black_Pill_V2.0.pdf)                                                                           |   |
| [Waveshare Core405R](https://www.waveshare.com/core405r.htm)                                      | Mini USB                          | STM32F405RG             | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 16             | 9               | 16            | [Link](https://www.waveshare.com/w/upload/0/05/CorexxxR-Schematic.pdf)                                                                                                                |   |
| [Waveshare Core407I](https://www.waveshare.com/core407i.htm)                                      | Mini USB                          | STM32F407IG             | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 64             | 48              | 16            | [Link](https://www.waveshare.com/w/upload/9/9f/CorexxxI-Schematic.pdf)                                                                                                                |   |
| [Waveshare Core407V](https://www.waveshare.com/core407v.htm)                                      | Mini USB                          | STM32F407VE             | Yes [[4]](#4) | Yes  [[5]](#5) | No             | 32             | 24              | 16            | [Link](https://www.waveshare.com/w/upload/5/58/CorexxxV-Schematic.pdf)                                                                                                                |   |
| [STM32 F4VE](https://stm32-base.org/boards/STM32F407VET6-STM32-F4VE-V2.0)                         | Mini USB                          | STM32F407VE             | Yes [[4]](#4) | Yes  [[5]](#5) | Yes            | 28             | 18              | 12            | [Link](https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F407VET6-STM32_F4VE_V2.0.pdf)                                                                                 |   |
| [TPyBoard (PyBoard Clone)](http://www.chinalctech.com/m/view.php?aid=338)                         | Micro USB                         | STM32F405RG             | Yes [[4]](#4) | Yes  [[5]](#5) | Yes            | 8              | 2               | 16            | [Link](http://www.mediafire.com/file/c3uhc337lrucmg6/LC-STM32-python_EN.zip/file)                                                                                                     |   |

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

Check the [DIN MIDI connections](Connections#din-midi) section for correct pinout.

### 4

This board doesn't have DIN MIDI connectors and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/sch_midi_stm32.png)

Check the [DIN MIDI connections](Connections#din-midi) section for correct pinout.

### 5

This board doesn't have DMX connector and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/dmx_sch.png)

Check the [DMX connections](Connections#dmx) section for correct pinout.

# Connections
  
## Buttons

Button is a very simple device which has only two states: on or off. Two of the most common types of switches are momentary and sliding. Momentary is in "on" state while button is pressed. Upon release, state becomes "off". Sliding or "latching" will stay in same state until it's pressed or moved again. Note that momentary buttons can be configured to act as latching ones using Web interface (or raw SysEx).

![](img/tactile_switch.png)

Momentary switches usually have two or four pins. In four-pin configuration, two pins close to each other are actually duplicates, so there are really only two pins. When connecting, use any two pins from opposite sides. Note that button pins are interchangeable and can be connected in any order.

![](img/slide_switch.jpg)

Slide switches usually have 3 pins. Only two pins should be connected: middle and any pin from edge. Depending on which border pin is connected, button will have different state when in left or right position.

### Using buttons on analog inputs

Additional buttons on all boards with OpenDeck firmware can be connected to analog inputs. Note that analog input has to be configured as digital input in Web interface (or via raw SysEx) in order to connect button to it. Button pin connected to signal pin should be also connected to GND via 10k resistor to avoid jumping of values. See the schematic below (note: depending on the board, one of the pins will be connected either to +3V or +5V).

![](img/button_to_analog_input.png)

### Official OpenDeck board

Buttons are connected to pin headers marked IH1-IH8 on board.

_Note: On the boards before revision v1.2.2. right side of pin header IH7 is labeled incorectly like this (top to bottom):_

_R5-R6-R5-R6-R5-R6-R5-R6_

_Correct labeling is this:_
_R5-R6-R6-R5-R7-R8-R8-R7_

_Thanks to Jazzy Gerard for reporting this!_

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | R1    | C1    | 
| 1        | R1    | C2    | 
| 2        | R1    | C3    | 
| 3        | R1    | C4    | 
| 4        | R1    | C5    | 
| 5        | R1    | C6    | 
| 6        | R1    | C7    | 
| 7        | R1    | C8    | 
| 8        | R2    | C1    | 
| 9        | R2    | C2    | 
| 10       | R2    | C3    | 
| 11       | R2    | C4    | 
| 12       | R2    | C5    | 
| 13       | R2    | C6    | 
| 14       | R2    | C7    | 
| 15       | R2    | C8    | 
| 16       | R3    | C1    | 
| 17       | R3    | C2    | 
| 18       | R3    | C3    | 
| 19       | R3    | C4    | 
| 20       | R3    | C5    | 
| 21       | R3    | C6    | 
| 22       | R3    | C7    | 
| 23       | R3    | C8    | 
| 24       | R4    | C1    | 
| 25       | R4    | C2    | 
| 26       | R4    | C3    | 
| 27       | R4    | C4    | 
| 28       | R4    | C5    | 
| 29       | R4    | C6    | 
| 30       | R4    | C7    | 
| 31       | R4    | C8    | 
| 32       | R5    | C1    | 
| 33       | R5    | C2    | 
| 34       | R5    | C3    | 
| 35       | R5    | C4    | 
| 36       | R5    | C5    | 
| 37       | R5    | C6    | 
| 38       | R5    | C7    | 
| 39       | R5    | C8    | 
| 40       | R6    | C1    | 
| 41       | R6    | C2    | 
| 42       | R6    | C3    | 
| 43       | R6    | C4    | 
| 44       | R6    | C5    | 
| 45       | R6    | C6    | 
| 46       | R6    | C7    | 
| 47       | R6    | C8    | 
| 48       | R7    | C1    | 
| 49       | R7    | C2    | 
| 50       | R7    | C3    | 
| 51       | R7    | C4    | 
| 52       | R7    | C5    | 
| 53       | R7    | C6    | 
| 54       | R7    | C7    | 
| 55       | R7    | C8    | 
| 56       | R8    | C1    | 
| 57       | R8    | C2    | 
| 58       | R8    | C3    | 
| 59       | R8    | C4    | 
| 60       | R8    | C5    | 
| 61       | R8    | C6    | 
| 62       | R8    | C7    | 
| 63       | R8    | C8    | 

#### Analog inputs

##### Before v2.0

| Button # | Pin 1   | Pin 1                 | Pin 2       | 
|----------|---------|-----------------------|-------------| 
| 64       | AH1-1   | GND with 10k resistor | AH2/AH4 3v3 | 
| 65       | AH1-2   | GND with 10k resistor | AH2/AH4 3v3 | 
| 66       | AH1-3   | GND with 10k resistor | AH2/AH4 3v3 | 
| 67       | AH1-4   | GND with 10k resistor | AH2/AH4 3v3 | 
| 68       | AH1-5   | GND with 10k resistor | AH2/AH4 3v3 | 
| 69       | AH1-6   | GND with 10k resistor | AH2/AH4 3v3 | 
| 70       | AH1-7   | GND with 10k resistor | AH2/AH4 3v3 | 
| 71       | AH1-8   | GND with 10k resistor | AH2/AH4 3v3 | 
| 72       | AH1-9   | GND with 10k resistor | AH2/AH4 3v3 | 
| 73       | AH1-10  | GND with 10k resistor | AH2/AH4 3v3 | 
| 74       | AH1-11  | GND with 10k resistor | AH2/AH4 3v3 | 
| 75       | AH1-12  | GND with 10k resistor | AH2/AH4 3v3 | 
| 76       | AH1-13  | GND with 10k resistor | AH2/AH4 3v3 | 
| 77       | AH1-14  | GND with 10k resistor | AH2/AH4 3v3 | 
| 78       | AH1-15  | GND with 10k resistor | AH2/AH4 3v3 | 
| 79       | AH1-16  | GND with 10k resistor | AH2/AH4 3v3 | 
| 80       | AH3-17  | GND with 10k resistor | AH2/AH4 3v3 | 
| 81       | AH3-18  | GND with 10k resistor | AH2/AH4 3v3 | 
| 82       | AH3-19  | GND with 10k resistor | AH2/AH4 3v3 | 
| 83       | AH3-20  | GND with 10k resistor | AH2/AH4 3v3 | 
| 84       | AH3-21  | GND with 10k resistor | AH2/AH4 3v3 | 
| 85       | AH3-22  | GND with 10k resistor | AH2/AH4 3v3 | 
| 86       | AH3-23  | GND with 10k resistor | AH2/AH4 3v3 | 
| 87       | AH3-24  | GND with 10k resistor | AH2/AH4 3v3 | 
| 88       | AH3-25  | GND with 10k resistor | AH2/AH4 3v3 | 
| 89       | AH3-26  | GND with 10k resistor | AH2/AH4 3v3 | 
| 90       | AH3-27  | GND with 10k resistor | AH2/AH4 3v3 | 
| 91       | AH3-28  | GND with 10k resistor | AH2/AH4 3v3 | 
| 92       | AH3-29  | GND with 10k resistor | AH2/AH4 3v3 | 
| 93       | AH3-30  | GND with 10k resistor | AH2/AH4 3v3 | 
| 94       | AH3-31  | GND with 10k resistor | AH2/AH4 3v3 | 
| 95       | AH3-32  | GND with 10k resistor | AH2/AH4 3v3 | 

##### v2.0 and above

| Button # | Pin 1                             | Pin 1            | Pin 2            | 
|----------|-----------------------------------|------------------|------------------| 
| 64       | Any AH left pin with 1k resistor  | AH1-0 middle pin | Any AH right pin | 
| 65       | Any AH left pin with 1k resistor  | AH1-1 middle pin | Any AH right pin | 
| 66       | Any AH left pin with 1k resistor  | AH1-2 middle pin | Any AH right pin | 
| 67       | Any AH left pin with 1k resistor  | AH1-3 middle pin | Any AH right pin | 
| 68       | Any AH left pin with 1k resistor  | AH1-4 middle pin | Any AH right pin | 
| 69       | Any AH left pin with 1k resistor  | AH1-5 middle pin | Any AH right pin | 
| 70       | Any AH left pin with 1k resistor  | AH1-6 middle pin | Any AH right pin | 
| 71       | Any AH left pin with 1k resistor  | AH1-7 middle pin | Any AH right pin | 
| 72       | Any AH left pin with 1k resistor  | AH2-0 middle pin | Any AH right pin | 
| 73       | Any AH left pin with 1k resistor  | AH2-1 middle pin | Any AH right pin | 
| 74       | Any AH left pin with 1k resistor  | AH2-2 middle pin | Any AH right pin | 
| 75       | Any AH left pin with 1k resistor  | AH2-3 middle pin | Any AH right pin | 
| 76       | Any AH left pin with 1k resistor  | AH2-4 middle pin | Any AH right pin | 
| 77       | Any AH left pin with 1k resistor  | AH2-5 middle pin | Any AH right pin | 
| 78       | Any AH left pin with 1k resistor  | AH2-6 middle pin | Any AH right pin | 
| 79       | Any AH left pin with 1k resistor  | AH2-7 middle pin | Any AH right pin | 
| 80       | Any AH left pin with 1k resistor  | AH3-0 middle pin | Any AH right pin | 
| 81       | Any AH left pin with 1k resistor  | AH3-1 middle pin | Any AH right pin | 
| 82       | Any AH left pin with 1k resistor  | AH3-2 middle pin | Any AH right pin | 
| 83       | Any AH left pin with 1k resistor  | AH3-3 middle pin | Any AH right pin | 
| 84       | Any AH left pin with 1k resistor  | AH3-4 middle pin | Any AH right pin | 
| 85       | Any AH left pin with 1k resistor  | AH3-5 middle pin | Any AH right pin | 
| 86       | Any AH left pin with 1k resistor  | AH3-6 middle pin | Any AH right pin | 
| 87       | Any AH left pin with 1k resistor  | AH3-7 middle pin | Any AH right pin | 
| 88       | Any AH left pin with 1k resistor  | AH4-0 middle pin | Any AH right pin | 
| 89       | Any AH left pin with 1k resistor  | AH4-1 middle pin | Any AH right pin | 
| 90       | Any AH left pin with 1k resistor  | AH4-2 middle pin | Any AH right pin | 
| 91       | Any AH left pin with 1k resistor  | AH4-3 middle pin | Any AH right pin | 
| 92       | Any AH left pin with 1k resistor  | AH4-4 middle pin | Any AH right pin | 
| 93       | Any AH left pin with 1k resistor  | AH4-5 middle pin | Any AH right pin | 
| 94       | Any AH left pin with 1k resistor  | AH4-6 middle pin | Any AH right pin | 
| 95       | Any AH left pin with 1k resistor  | AH4-7 middle pin | Any AH right pin | 

### Arduino Mega2560 / Meduino Mega2560

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | 52    | GND   | 
| 1        | 50    | GND   | 
| 2        | 48    | GND   | 
| 3        | 46    | GND   | 
| 4        | 44    | GND   | 
| 5        | 42    | GND   | 
| 6        | 40    | GND   | 
| 7        | 38    | GND   | 
| 8        | 36    | GND   | 
| 9        | 34    | GND   | 
| 10       | 32    | GND   | 
| 11       | 30    | GND   | 
| 12       | 28    | GND   | 
| 13       | 26    | GND   | 
| 14       | 24    | GND   | 
| 15       | 22    | GND   | 
| 16       | 53    | GND   | 
| 17       | 51    | GND   | 
| 18       | 49    | GND   | 
| 19       | 47    | GND   | 
| 20       | 45    | GND   | 
| 21       | 43    | GND   | 
| 22       | 41    | GND   | 
| 23       | 39    | GND   | 
| 24       | 37    | GND   | 
| 25       | 35    | GND   | 
| 26       | 33    | GND   | 
| 27       | 31    | GND   | 
| 28       | 29    | GND   | 
| 29       | 27    | GND   | 
| 30       | 25    | GND   | 
| 31       | 23    | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 32       | A0    | GND with 10k resistor | 5V    |
| 33       | A1    | GND with 10k resistor | 5V    |
| 34       | A2    | GND with 10k resistor | 5V    |
| 35       | A3    | GND with 10k resistor | 5V    |
| 36       | A4    | GND with 10k resistor | 5V    |
| 37       | A5    | GND with 10k resistor | 5V    |
| 38       | A6    | GND with 10k resistor | 5V    |
| 39       | A7    | GND with 10k resistor | 5V    |
| 40       | A8    | GND with 10k resistor | 5V    |
| 41       | A9    | GND with 10k resistor | 5V    |
| 42       | A10   | GND with 10k resistor | 5V    |
| 43       | A11   | GND with 10k resistor | 5V    |
| 44       | A12   | GND with 10k resistor | 5V    |
| 45       | A13   | GND with 10k resistor | 5V    |
| 46       | A14   | GND with 10k resistor | 5V    |
| 47       | A15   | GND with 10k resistor | 5V    |

### Teensy++ 2.0

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | B6    | GND   | 
| 1        | B5    | GND   | 
| 2        | B4    | GND   | 
| 3        | B3    | GND   | 
| 4        | B2    | GND   | 
| 5        | B1    | GND   | 
| 6        | B0    | GND   | 
| 7        | E7    | GND   | 
| 8        | E6    | GND   | 
| 9        | A0    | GND   | 
| 10       | A5    | GND   | 
| 11       | A1    | GND   | 
| 12       | A6    | GND   | 
| 13       | A2    | GND   | 
| 14       | A7    | GND   | 
| 15       | A3    | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 16       | F0    | GND with 10k resistor | 5V    | 
| 17       | F1    | GND with 10k resistor | 5V    | 
| 18       | F2    | GND with 10k resistor | 5V    | 
| 19       | F3    | GND with 10k resistor | 5V    | 
| 20       | F4    | GND with 10k resistor | 5V    | 
| 21       | F5    | GND with 10k resistor | 5V    | 
| 22       | F6    | GND with 10k resistor | 5V    | 
| 23       | F7    | GND with 10k resistor | 5V    | 

### STM32F4DISCOVERY

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | PC5   | GND   | 
| 1        | PE7   | GND   | 
| 2        | PE9   | GND   | 
| 3        | PE11  | GND   | 
| 4        | PE13  | GND   | 
| 5        | PE15  | GND   | 
| 6        | PD9   | GND   | 
| 7        | PD11  | GND   | 
| 8        | PE8   | GND   | 
| 9        | PE10  | GND   | 
| 10       | PE12  | GND   | 
| 11       | PE14  | GND   | 
| 12       | PB12  | GND   | 
| 13       | PD10  | GND   | 
| 14       | PC8   | GND   | 
| 15       | PC6   | GND   | 
| 16       | PC11  | GND   | 
| 17       | PA15  | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 18       | PA1   | GND with 10k resistor | 3V    | 
| 19       | PA2   | GND with 10k resistor | 3V    | 
| 20       | PA3   | GND with 10k resistor | 3V    | 
| 21       | PB0   | GND with 10k resistor | 3V    | 
| 22       | PB1   | GND with 10k resistor | 3V    | 
| 23       | PC1   | GND with 10k resistor | 3V    | 
| 24       | PC2   | GND with 10k resistor | 3V    | 
| 25       | PC4   | GND with 10k resistor | 3V    | 

### STM32F401 Black Pill

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | A0    | GND   | 
| 1        | B2    | GND   | 
| 2        | B10   | GND   | 
| 3        | B12   | GND   | 
| 4        | B13   | GND   | 
| 5        | B14   | GND   | 
| 6        | B15   | GND   | 
| 7        | A8    | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 8        | A1    | GND with 10k resistor | 3V    | 
| 9        | A2    | GND with 10k resistor | 3V    | 
| 10       | A3    | GND with 10k resistor | 3V    | 
| 11       | A4    | GND with 10k resistor | 3V    | 
| 12       | A5    | GND with 10k resistor | 3V    | 
| 13       | A6    | GND with 10k resistor | 3V    | 
| 14       | A7    | GND with 10k resistor | 3V    | 
| 15       | B0    | GND with 10k resistor | 3V    | 
| 16       | B1    | GND with 10k resistor | 3V    | 

### STM32F411 Black Pill

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | A0    | GND   | 
| 1        | B2    | GND   | 
| 2        | B10   | GND   | 
| 3        | B12   | GND   | 
| 4        | B13   | GND   | 
| 5        | B14   | GND   | 
| 6        | B15   | GND   | 
| 7        | A8    | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 8        | A1    | GND with 10k resistor | 3V    | 
| 9        | A2    | GND with 10k resistor | 3V    | 
| 10       | A3    | GND with 10k resistor | 3V    | 
| 11       | A4    | GND with 10k resistor | 3V    | 
| 12       | A5    | GND with 10k resistor | 3V    | 
| 13       | A6    | GND with 10k resistor | 3V    | 
| 14       | A7    | GND with 10k resistor | 3V    | 
| 15       | B0    | GND with 10k resistor | 3V    | 
| 15       | B1    | GND with 10k resistor | 3V    | 

### Waveshare Core405R

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | B12   | GND   | 
| 1        | B14   | GND   | 
| 2        | C8    | GND   | 
| 3        | A8    | GND   | 
| 4        | A14   | GND   | 
| 5        | C10   | GND   | 
| 6        | C12   | GND   | 
| 7        | B3    | GND   | 
| 8        | B13   | GND   | 
| 9        | B15   | GND   | 
| 10       | C9    | GND   | 
| 11       | A13   | GND   | 
| 12       | A15   | GND   | 
| 13       | C11   | GND   | 
| 14       | D2    | GND   | 
| 15       | B4    | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 16       | A0    | GND with 10k resistor | 3V    | 
| 17       | A1    | GND with 10k resistor | 3V    | 
| 18       | A2    | GND with 10k resistor | 3V    | 
| 19       | A3    | GND with 10k resistor | 3V    | 
| 20       | A4    | GND with 10k resistor | 3V    | 
| 21       | A5    | GND with 10k resistor | 3V    | 
| 22       | A6    | GND with 10k resistor | 3V    | 
| 23       | A7    | GND with 10k resistor | 3V    | 
| 24       | B0    | GND with 10k resistor | 3V    | 
| 25       | B1    | GND with 10k resistor | 3V    | 
| 26       | C0    | GND with 10k resistor | 3V    | 
| 27       | C1    | GND with 10k resistor | 3V    | 
| 28       | C2    | GND with 10k resistor | 3V    | 
| 29       | C3    | GND with 10k resistor | 3V    | 
| 30       | C4    | GND with 10k resistor | 3V    | 
| 31       | C5    | GND with 10k resistor | 3V    | 

### Waveshare Core407I

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | E2    | GND   | 
| 1        | E3    | GND   | 
| 2        | E4    | GND   | 
| 3        | E5    | GND   | 
| 4        | E6    | GND   | 
| 5        | I8    | GND   | 
| 6        | C13   | GND   | 
| 7        | C14   | GND   | 
| 8        | C15   | GND   | 
| 9        | I9    | GND   | 
| 10       | I10   | GND   | 
| 11       | I11   | GND   | 
| 12       | F0    | GND   | 
| 13       | F1    | GND   | 
| 14       | F2    | GND   | 
| 15       | F3    | GND   | 
| 16       | F4    | GND   | 
| 17       | F5    | GND   | 
| 18       | F6    | GND   | 
| 19       | F7    | GND   | 
| 20       | F8    | GND   | 
| 21       | F9    | GND   | 
| 22       | F10   | GND   | 
| 23       | H2    | GND   | 
| 24       | H3    | GND   | 
| 25       | H4    | GND   | 
| 26       | H5    | GND   | 
| 27       | F11   | GND   | 
| 28       | B2    | GND   | 
| 29       | F13   | GND   | 
| 30       | F12   | GND   | 
| 31       | F15   | GND   | 
| 32       | F14   | GND   | 
| 33       | G1    | GND   | 
| 34       | G0    | GND   | 
| 35       | E8    | GND   | 
| 36       | E7    | GND   | 
| 37       | E10   | GND   | 
| 38       | E9    | GND   | 
| 39       | E12   | GND   | 
| 40       | E11   | GND   | 
| 41       | E14   | GND   | 
| 42       | E13   | GND   | 
| 43       | B10   | GND   | 
| 44       | E15   | GND   | 
| 45       | H6    | GND   | 
| 46       | B11   | GND   | 
| 47       | H8    | GND   | 
| 48       | H7    | GND   | 
| 49       | H10   | GND   | 
| 50       | H9    | GND   | 
| 51       | H11   | GND   | 
| 52       | I7    | GND   | 
| 53       | I6    | GND   | 
| 54       | I5    | GND   | 
| 55       | I4    | GND   | 
| 56       | E1    | GND   | 
| 57       | E0    | GND   | 
| 58       | B9    | GND   | 
| 59       | B8    | GND   | 
| 60       | B5    | GND   | 
| 61       | B4    | GND   | 
| 62       | B3    | GND   | 
| 63       | G15   | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 64       | A0    | GND with 10k resistor | 3V    | 
| 65       | A1    | GND with 10k resistor | 3V    | 
| 66       | A2    | GND with 10k resistor | 3V    | 
| 67       | A3    | GND with 10k resistor | 3V    | 
| 68       | A4    | GND with 10k resistor | 3V    | 
| 69       | A5    | GND with 10k resistor | 3V    | 
| 70       | A6    | GND with 10k resistor | 3V    | 
| 71       | A7    | GND with 10k resistor | 3V    | 
| 72       | B0    | GND with 10k resistor | 3V    | 
| 73       | B1    | GND with 10k resistor | 3V    | 
| 74       | C0    | GND with 10k resistor | 3V    | 
| 75       | C1    | GND with 10k resistor | 3V    | 
| 76       | C2    | GND with 10k resistor | 3V    | 
| 77       | C3    | GND with 10k resistor | 3V    | 
| 78       | C4    | GND with 10k resistor | 3V    | 
| 79       | C5    | GND with 10k resistor | 3V    | 

### Waveshare Core407V

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | B12   | GND   | 
| 1        | B14   | GND   | 
| 2        | D8    | GND   | 
| 3        | D10   | GND   | 
| 4        | D12   | GND   | 
| 5        | D14   | GND   | 
| 6        | C8    | GND   | 
| 7        | A8    | GND   | 
| 8        | A15   | GND   | 
| 9        | C11   | GND   | 
| 10       | D0    | GND   | 
| 11       | D2    | GND   | 
| 12       | D4    | GND   | 
| 13       | D6    | GND   | 
| 14       | B3    | GND   | 
| 15       | B5    | GND   | 
| 16       | B13   | GND   | 
| 17       | B15   | GND   | 
| 18       | D9    | GND   | 
| 19       | D11   | GND   | 
| 20       | D13   | GND   | 
| 21       | D15   | GND   | 
| 22       | C9    | GND   | 
| 23       | A13   | GND   | 
| 24       | A14   | GND   | 
| 25       | C10   | GND   | 
| 26       | C12   | GND   | 
| 27       | D1    | GND   | 
| 28       | D3    | GND   | 
| 29       | D5    | GND   | 
| 30       | D7    | GND   | 
| 31       | B4    | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 32       | A0    | GND with 10k resistor | 3V    | 
| 33       | A1    | GND with 10k resistor | 3V    | 
| 34       | A2    | GND with 10k resistor | 3V    | 
| 35       | A3    | GND with 10k resistor | 3V    | 
| 36       | A4    | GND with 10k resistor | 3V    | 
| 37       | A5    | GND with 10k resistor | 3V    | 
| 38       | A6    | GND with 10k resistor | 3V    | 
| 39       | A7    | GND with 10k resistor | 3V    | 
| 40       | B0    | GND with 10k resistor | 3V    | 
| 41       | B1    | GND with 10k resistor | 3V    | 
| 42       | C0    | GND with 10k resistor | 3V    | 
| 43       | C1    | GND with 10k resistor | 3V    | 
| 44       | C2    | GND with 10k resistor | 3V    | 
| 45       | C3    | GND with 10k resistor | 3V    | 
| 46       | C4    | GND with 10k resistor | 3V    | 
| 47       | C5    | GND with 10k resistor | 3V    | 

### STM32F4VE

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | E2    | GND   | 
| 1        | E4    | GND   | 
| 2        | E6    | GND   | 
| 3        | E3    | GND   | 
| 4        | E5    | GND   | 
| 5        | C13   | GND   | 
| 6        | D7    | GND   | 
| 7        | D3    | GND   | 
| 8        | D1    | GND   | 
| 9        | C12   | GND   | 
| 10       | C10   | GND   | 
| 11       | C8    | GND   | 
| 12       | C6    | GND   | 
| 13       | D14   | GND   | 
| 14       | D12   | GND   | 
| 15       | D10   | GND   | 
| 16       | D8    | GND   | 
| 17       | D4    | GND   | 
| 18       | D2    | GND   | 
| 19       | D0    | GND   | 
| 20       | C11   | GND   | 
| 21       | A15   | GND   | 
| 22       | C7    | GND   | 
| 23       | D15   | GND   | 
| 24       | D13   | GND   | 
| 25       | D11   | GND   | 
| 26       | D9    | GND   | 
| 27       | B15   | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 28       | A0    | GND with 10k resistor | 3V    | 
| 29       | A1    | GND with 10k resistor | 3V    | 
| 30       | A2    | GND with 10k resistor | 3V    | 
| 31       | A3    | GND with 10k resistor | 3V    | 
| 32       | A4    | GND with 10k resistor | 3V    | 
| 33       | A5    | GND with 10k resistor | 3V    | 
| 34       | C0    | GND with 10k resistor | 3V    | 
| 35       | C1    | GND with 10k resistor | 3V    | 
| 36       | C2    | GND with 10k resistor | 3V    | 
| 37       | C3    | GND with 10k resistor | 3V    | 
| 38       | C4    | GND with 10k resistor | 3V    | 
| 39       | C5    | GND with 10k resistor | 3V    | 

### TPyBoard

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | B8    | GND   | 
| 1        | B9    | GND   | 
| 2        | B12   | GND   | 
| 3        | B13   | GND   | 
| 4        | B11   | GND   | 
| 5        | B10   | GND   | 
| 6        | C13   | GND   | 
| 7        | B3    | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 8        | A0    | GND with 10k resistor | 3V    | 
| 9        | A1    | GND with 10k resistor | 3V    | 
| 10       | A2    | GND with 10k resistor | 3V    | 
| 11       | A3    | GND with 10k resistor | 3V    | 
| 12       | A4    | GND with 10k resistor | 3V    | 
| 13       | A5    | GND with 10k resistor | 3V    | 
| 14       | C0    | GND with 10k resistor | 3V    | 
| 15       | C1    | GND with 10k resistor | 3V    | 
| 16       | C2    | GND with 10k resistor | 3V    | 
| 17       | C3    | GND with 10k resistor | 3V    | 
| 18       | C4    | GND with 10k resistor | 3V    | 
| 19       | C5    | GND with 10k resistor | 3V    | 

## Rotary encoders

Rotary encoder is a device which converts motion into a certain code (usually [Gray code](https://en.wikipedia.org/wiki/Gray_code)). Rotary encoder outputs two signals, called A and B. Those signals are 90 degree out of phase. This is called [quadrature signal](http://www.robotoid.com/appnotes/images/quad-encoding-waveform.png). Basically, encoder acts like two buttons with rapid state-switching, so in order to connect encoders on OpenDeck boards, digital inputs are used. Note that encoders, unlike buttons, cannot be connected to analog inputs. Encoder also must be enabled using Web interface (or via raw SysEx). Two inputs are needed to connect single encoder. Rotary encoder has three pins: A and B (left and right or 1 and 3) and ground connection in the middle (pin 2). Note that pins 1 and 3 can be reversed - the only thing that changes in that case is the direction of the encoder. 

![](img/rotary_encoder.jpg)

### Official OpenDeck board

Encoders are connected to same pin headers as buttons (IH1-IH8).

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | R1    | C1    | R2    | 
| 1         | R1    | C2    | R2    | 
| 2         | R1    | C3    | R2    | 
| 3         | R1    | C4    | R2    | 
| 4         | R1    | C5    | R2    | 
| 5         | R1    | C6    | R2    | 
| 6         | R1    | C7    | R2    | 
| 7         | R1    | C8    | R2    | 
| 8         | R3    | C1    | R4    | 
| 9         | R3    | C2    | R4    | 
| 10        | R3    | C3    | R4    | 
| 11        | R3    | C4    | R4    | 
| 12        | R3    | C5    | R4    | 
| 13        | R3    | C6    | R4    | 
| 14        | R3    | C7    | R4    | 
| 15        | R3    | C8    | R4    | 
| 16        | R5    | C1    | R6    | 
| 17        | R5    | C2    | R6    | 
| 18        | R5    | C3    | R6    | 
| 19        | R5    | C4    | R6    | 
| 20        | R5    | C5    | R6    | 
| 21        | R5    | C6    | R6    | 
| 22        | R5    | C7    | R6    | 
| 23        | R5    | C8    | R6    | 
| 24        | R7    | C1    | R8    | 
| 25        | R7    | C2    | R8    | 
| 26        | R7    | C3    | R8    | 
| 27        | R7    | C4    | R8    | 
| 28        | R7    | C5    | R8    | 
| 29        | R7    | C6    | R8    | 
| 30        | R7    | C7    | R8    | 
| 31        | R7    | C8    | R8    | 

### Arduino Mega2560 / Meduino Mega2560

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | 52    | GND   | 50    | 
| 1         | 48    | GND   | 46    | 
| 2         | 44    | GND   | 42    | 
| 3         | 40    | GND   | 38    | 
| 4         | 36    | GND   | 34    | 
| 5         | 32    | GND   | 30    | 
| 6         | 28    | GND   | 26    | 
| 7         | 24    | GND   | 22    | 
| 8         | 53    | GND   | 51    | 
| 9         | 49    | GND   | 47    | 
| 10        | 45    | GND   | 43    | 
| 11        | 41    | GND   | 39    | 
| 12        | 37    | GND   | 35    | 
| 13        | 33    | GND   | 31    | 
| 14        | 29    | GND   | 27    | 
| 15        | 25    | GND   | 23    | 

### Teensy++ 2.0

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | B6    | GND   | B5    | 
| 1         | B4    | GND   | B3    | 
| 2         | B2    | GND   | B1    | 
| 3         | B0    | GND   | E7    | 
| 4         | E6    | GND   | A0    | 
| 5         | A5    | GND   | A1    | 
| 6         | A6    | GND   | A2    | 
| 7         | A7    | GND   | A3    | 

### STM32F4DISCOVERY

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | PC5   | GND   | PE7    | 
| 1         | PE9   | GND   | PE11   | 
| 2         | PE13  | GND   | PE15   | 
| 3         | PD9   | GND   | PD9    | 
| 4         | PD11  | GND   | PD11   | 
| 5         | PE8   | GND   | PE10   | 
| 6         | PE12  | GND   | PD10   | 
| 7         | PC8   | GND   | PC6    | 
| 8         | PC11  | GND   | PA15   | 

### STM32F401 Black Pill

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | A0    | GND   | B2    | 
| 1         | B10   | GND   | B12   | 
| 2         | B13   | GND   | B14   | 
| 3         | B15   | GND   | A8    | 

### STM32F411 Black Pill

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | A0    | GND   | B2    | 
| 1         | B10   | GND   | B12   | 
| 2         | B13   | GND   | B14   | 
| 3         | B15   | GND   | A8    | 

### Waveshare Core405R

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | B12   | GND   | B14   | 
| 1         | C8    | GND   | A8    | 
| 2         | A14   | GND   | C10   | 
| 3         | C12   | GND   | B3    | 
| 4         | B13   | GND   | B15   | 
| 5         | C9    | GND   | A13   | 
| 6         | A15   | GND   | C11   | 
| 7         | D2    | GND   | B4    | 

### Waveshare Core407I

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | E2    | GND   | E3    | 
| 1         | E4    | GND   | E5    | 
| 2         | E6    | GND   | I8    | 
| 3         | C13   | GND   | C14   | 
| 4         | C15   | GND   | I9    | 
| 5         | I10   | GND   | I11   | 
| 6         | F0    | GND   | F1    | 
| 7         | F2    | GND   | F3    | 
| 8         | F4    | GND   | F5    | 
| 9         | F6    | GND   | F7    | 
| 10        | F8    | GND   | F9    | 
| 11        | F10   | GND   | H2    | 
| 12        | H3    | GND   | H4    | 
| 13        | H5    | GND   | F11   | 
| 14        | B2    | GND   | F13   | 
| 15        | F12   | GND   | F15   | 
| 16        | F14   | GND   | G1    | 
| 17        | G0    | GND   | E8    | 
| 18        | E7    | GND   | E10   | 
| 19        | E9    | GND   | E12   | 
| 20        | E11   | GND   | E14   | 
| 21        | E13   | GND   | B10   | 
| 22        | E15   | GND   | H6    | 
| 23        | B11   | GND   | H8    | 
| 24        | H7    | GND   | H10   | 
| 25        | H9    | GND   | H11   | 
| 26        | I7    | GND   | I6    | 
| 27        | I5    | GND   | I4    | 
| 28        | E1    | GND   | E0    | 
| 29        | B9    | GND   | B8    | 
| 30        | B5    | GND   | B4    | 
| 31        | B3    | GND   | G15   | 

### Waveshare Core407V

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | B12   | GND   | B14   | 
| 1         | D8    | GND   | D10   | 
| 2         | D12   | GND   | D14   | 
| 3         | C8    | GND   | A8    | 
| 4         | A15   | GND   | C11   | 
| 5         | D0    | GND   | D2    | 
| 6         | D4    | GND   | D6    | 
| 7         | B3    | GND   | B5    | 
| 8         | B13   | GND   | B15   | 
| 9         | D9    | GND   | D11   | 
| 10        | D13   | GND   | D15   | 
| 11        | C9    | GND   | A13   | 
| 12        | A14   | GND   | C10   | 
| 13        | C12   | GND   | D1    | 
| 14        | D3    | GND   | D5    | 
| 15        | D7    | GND   | B4    | 

### STM32F4VE

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | E2   | GND   | E4     | 
| 1         | E6   | GND   | E3     | 
| 2         | E5   | GND   | C13    | 
| 3         | D7   | GND   | D3     | 
| 4         | D1   | GND   | C12    | 
| 5         | C10  | GND   | C8     | 
| 6         | C6   | GND   | D14    | 
| 7         | D12  | GND   | D10    | 
| 8         | D8   | GND   | D4     | 
| 9         | D2   | GND   | D0     | 
| 10        | C11  | GND   | A15    | 
| 11        | C7   | GND   | D15    | 
| 12        | D13  | GND   | D11    | 
| 13        | D9   | GND   | B15    | 

### TPyBoard

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | B8    | GND   | B9     | 
| 0         | B12   | GND   | B13    | 
| 0         | B11   | GND   | B10    | 
| 0         | C13   | GND   | B3     | 

## Potentiometers

Potentiometer is a variable resistor. Depending on its position, resistance across potentiometer terminals changes which forms voltage divider. Two of the most common potentiometer types are rotary and sliding potentiometer.

![](img/rotary_potentiometer.jpg)

![](img/slide_potentiometer.jpg)

Potentiometer has three pins. On rotary potentiometers, left and right pin need to be connected to positive voltage source and ground. Those connections can be reversed, but potentiometer will change direction in that case. Middle pin is the signal. On sliding and other kinds of potentiometers, refer to datasheet to find the pinout. Recommended resistance for potentiometers on OpenDeck boards is 10k. Note that any analog input must first be enabled via Web interface (or via raw SysEx) because they are all disabled by default. Make sure that all analog inputs which don't have anything connected to them are disabled in order to avoid the board sending lots of junk values due to the floating state of unconnected input.

### Official OpenDeck board

_Note: On OpenDeck boards before v2.0 only 16 3v3/GND connections are available on the analog section on the board. On these boards daisy-chained 3v3/GND connections should be used in order to be able to connect all 32 analog components._ On OpenDeck board v2.0 and above all three pins (GND, signal, Vcc) are available for all analog components.

#### Before v2.0

| Potentiometer # | Pin 1          | Pin 2   | Pin 3          | 
|-----------------|----------------|---------|----------------| 
| 0               | AH2/AH4 GND    | AH1-1   | AH2/AH4 3v3    | 
| 1               | AH2/AH4 GND    | AH1-2   | AH2/AH4 3v3    | 
| 2               | AH2/AH4 GND    | AH1-3   | AH2/AH4 3v3    | 
| 3               | AH2/AH4 GND    | AH1-4   | AH2/AH4 3v3    | 
| 4               | AH2/AH4 GND    | AH1-5   | AH2/AH4 3v3    | 
| 5               | AH2/AH4 GND    | AH1-6   | AH2/AH4 3v3    | 
| 6               | AH2/AH4 GND    | AH1-7   | AH2/AH4 3v3    | 
| 7               | AH2/AH4 GND    | AH1-8   | AH2/AH4 3v3    | 
| 8               | AH2/AH4 GND    | AH1-9   | AH2/AH4 3v3    | 
| 9               | AH2/AH4 GND    | AH1-10  | AH2/AH4 3v3    | 
| 10              | AH2/AH4 GND    | AH1-11  | AH2/AH4 3v3    | 
| 11              | AH2/AH4 GND    | AH1-12  | AH2/AH4 3v3    | 
| 12              | AH2/AH4 GND    | AH1-13  | AH2/AH4 3v3    | 
| 13              | AH2/AH4 GND    | AH1-14  | AH2/AH4 3v3    | 
| 14              | AH2/AH4 GND    | AH1-15  | AH2/AH4 3v3    | 
| 15              | AH2/AH4 GND    | AH1-16  | AH2/AH4 3v3    | 
| 16              | AH2/AH4 GND    | AH3-17  | AH2/AH4 3v3    | 
| 17              | AH2/AH4 GND    | AH3-18  | AH2/AH4 3v3    | 
| 18              | AH2/AH4 GND    | AH3-19  | AH2/AH4 3v3    | 
| 19              | AH2/AH4 GND    | AH3-20  | AH2/AH4 3v3    | 
| 20              | AH2/AH4 GND    | AH3-21  | AH2/AH4 3v3    | 
| 21              | AH2/AH4 GND    | AH3-22  | AH2/AH4 3v3    | 
| 22              | AH2/AH4 GND    | AH3-23  | AH2/AH4 3v3    | 
| 23              | AH2/AH4 GND    | AH3-24  | AH2/AH4 3v3    | 
| 24              | AH2/AH4 GND    | AH3-25  | AH2/AH4 3v3    | 
| 25              | AH2/AH4 GND    | AH3-26  | AH2/AH4 3v3    | 
| 26              | AH2/AH4 GND    | AH3-27  | AH2/AH4 3v3    | 
| 27              | AH2/AH4 GND    | AH3-28  | AH2/AH4 3v3    | 
| 28              | AH2/AH4 GND    | AH3-29  | AH2/AH4 3v3    | 
| 29              | AH2/AH4 GND    | AH3-30  | AH2/AH4 3v3    | 
| 30              | AH2/AH4 GND    | AH3-31  | AH2/AH4 3v3    | 
| 31              | AH2/AH4 GND    | AH3-32  | AH2/AH4 3v3    | 

#### v2.0 and above

| Potentiometer # | Pin 1 (GND)     | Pin 2 (signal)   | Pin 3 (Vcc)      | 
|-----------------|-----------------|------------------|------------------| 
| 0               | Any AH left pin | AH1-0 middle pin | Any AH right pin | 
| 1               | Any AH left pin | AH1-1 middle pin | Any AH right pin | 
| 2               | Any AH left pin | AH1-2 middle pin | Any AH right pin | 
| 3               | Any AH left pin | AH1-3 middle pin | Any AH right pin |
| 4               | Any AH left pin | AH1-4 middle pin | Any AH right pin |
| 5               | Any AH left pin | AH1-5 middle pin | Any AH right pin |
| 6               | Any AH left pin | AH1-6 middle pin | Any AH right pin |
| 7               | Any AH left pin | AH1-7 middle pin | Any AH right pin |
| 8               | Any AH left pin | AH2-0 middle pin | Any AH right pin |
| 9               | Any AH left pin | AH2-1 middle pin | Any AH right pin |
| 10              | Any AH left pin | AH2-2 middle pin | Any AH right pin |
| 11              | Any AH left pin | AH2-3 middle pin | Any AH right pin |
| 12              | Any AH left pin | AH2-4 middle pin | Any AH right pin |
| 13              | Any AH left pin | AH2-5 middle pin | Any AH right pin |
| 14              | Any AH left pin | AH2-6 middle pin | Any AH right pin |
| 15              | Any AH left pin | AH2-7 middle pin | Any AH right pin |
| 16              | Any AH left pin | AH3-0 middle pin | Any AH right pin |
| 17              | Any AH left pin | AH3-1 middle pin | Any AH right pin |
| 18              | Any AH left pin | AH3-2 middle pin | Any AH right pin |
| 19              | Any AH left pin | AH3-3 middle pin | Any AH right pin |
| 20              | Any AH left pin | AH3-4 middle pin | Any AH right pin |
| 21              | Any AH left pin | AH3-5 middle pin | Any AH right pin |
| 22              | Any AH left pin | AH3-6 middle pin | Any AH right pin |
| 23              | Any AH left pin | AH3-7 middle pin | Any AH right pin |
| 24              | Any AH left pin | AH4-0 middle pin | Any AH right pin |
| 25              | Any AH left pin | AH4-1 middle pin | Any AH right pin |
| 26              | Any AH left pin | AH4-2 middle pin | Any AH right pin |
| 27              | Any AH left pin | AH4-3 middle pin | Any AH right pin |
| 28              | Any AH left pin | AH4-4 middle pin | Any AH right pin |
| 29              | Any AH left pin | AH4-5 middle pin | Any AH right pin |
| 30              | Any AH left pin | AH4-6 middle pin | Any AH right pin |
| 31              | Any AH left pin | AH4-7 middle pin | Any AH right pin |

### Arduino Mega2560 / Meduino Mega2560
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 5V    | A0    | GND   | 
| 1               | 5V    | A1    | GND   | 
| 2               | 5V    | A2    | GND   | 
| 3               | 5V    | A3    | GND   | 
| 4               | 5V    | A4    | GND   | 
| 5               | 5V    | A5    | GND   | 
| 6               | 5V    | A6    | GND   | 
| 7               | 5V    | A7    | GND   | 
| 8               | 5V    | A8    | GND   | 
| 9               | 5V    | A9    | GND   | 
| 10              | 5V    | A10   | GND   | 
| 11              | 5V    | A11   | GND   | 
| 12              | 5V    | A12   | GND   | 
| 13              | 5V    | A13   | GND   | 
| 14              | 5V    | A14   | GND   | 
| 15              | 5V    | A15   | GND   | 

### Teensy++ 2.0
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 5V    | F0    | GND   | 
| 1               | 5V    | F1    | GND   | 
| 2               | 5V    | F2    | GND   | 
| 3               | 5V    | F3    | GND   | 
| 4               | 5V    | F4    | GND   | 
| 5               | 5V    | F5    | GND   | 
| 6               | 5V    | F6    | GND   | 
| 7               | 5V    | F7    | GND   | 

### STM32F4DISCOVERY
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | PA2   | GND   | 
| 1               | 3V    | PA3   | GND   | 
| 2               | 3V    | PB0   | GND   | 
| 3               | 3V    | PB1   | GND   | 
| 4               | 3V    | PC1   | GND   | 
| 5               | 3V    | PC2   | GND   | 
| 6               | 3V    | PC4   | GND   | 

### STM32F401 Black Pill
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A1    | GND   | 
| 1               | 3V    | A2    | GND   | 
| 2               | 3V    | A3    | GND   | 
| 3               | 3V    | A4    | GND   | 
| 4               | 3V    | A5    | GND   | 
| 5               | 3V    | A6    | GND   | 
| 6               | 3V    | A7    | GND   | 
| 7               | 3V    | B0    | GND   | 
| 8               | 3V    | B1    | GND   | 

### STM32F411 Black Pill
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A1    | GND   | 
| 1               | 3V    | A2    | GND   | 
| 2               | 3V    | A3    | GND   | 
| 3               | 3V    | A4    | GND   | 
| 4               | 3V    | A5    | GND   | 
| 5               | 3V    | A6    | GND   | 
| 6               | 3V    | A7    | GND   | 
| 7               | 3V    | B0    | GND   | 
| 8               | 3V    | B1    | GND   | 

### Waveshare Core405R
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A0    | GND   | 
| 1               | 3V    | A1    | GND   | 
| 2               | 3V    | A2    | GND   | 
| 3               | 3V    | A3    | GND   | 
| 4               | 3V    | A4    | GND   | 
| 5               | 3V    | A5    | GND   | 
| 6               | 3V    | A6    | GND   | 
| 7               | 3V    | A7    | GND   | 
| 8               | 3V    | B0    | GND   | 
| 9               | 3V    | B1    | GND   | 
| 10              | 3V    | C0    | GND   | 
| 11              | 3V    | C1    | GND   | 
| 12              | 3V    | C2    | GND   | 
| 13              | 3V    | C3    | GND   | 
| 14              | 3V    | C4    | GND   | 
| 15              | 3V    | C5    | GND   | 

### Waveshare Core407I
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A0    | GND   | 
| 1               | 3V    | A1    | GND   | 
| 2               | 3V    | A2    | GND   | 
| 3               | 3V    | A3    | GND   | 
| 4               | 3V    | A4    | GND   | 
| 5               | 3V    | A5    | GND   | 
| 6               | 3V    | A6    | GND   | 
| 7               | 3V    | A7    | GND   | 
| 8               | 3V    | B0    | GND   | 
| 9               | 3V    | B1    | GND   | 
| 10              | 3V    | C0    | GND   | 
| 11              | 3V    | C1    | GND   | 
| 12              | 3V    | C2    | GND   | 
| 13              | 3V    | C3    | GND   | 
| 14              | 3V    | C4    | GND   | 
| 15              | 3V    | C5    | GND   | 

### Waveshare Core407V
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A0    | GND   | 
| 1               | 3V    | A1    | GND   | 
| 2               | 3V    | A2    | GND   | 
| 3               | 3V    | A3    | GND   | 
| 4               | 3V    | A4    | GND   | 
| 5               | 3V    | A5    | GND   | 
| 6               | 3V    | A6    | GND   | 
| 7               | 3V    | A7    | GND   | 
| 8               | 3V    | B0    | GND   | 
| 9               | 3V    | B1    | GND   | 
| 10              | 3V    | C0    | GND   | 
| 11              | 3V    | C1    | GND   | 
| 12              | 3V    | C2    | GND   | 
| 13              | 3V    | C3    | GND   | 
| 14              | 3V    | C4    | GND   | 
| 15              | 3V    | C5    | GND   | 

### STM32F4VE
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A0    | GND   | 
| 1               | 3V    | A1    | GND   | 
| 2               | 3V    | A2    | GND   | 
| 3               | 3V    | A3    | GND   | 
| 4               | 3V    | A4    | GND   | 
| 5               | 3V    | A5    | GND   | 
| 6               | 3V    | C0    | GND   | 
| 7               | 3V    | C1    | GND   | 
| 8               | 3V    | C2    | GND   | 
| 9               | 3V    | C3    | GND   | 
| 10              | 3V    | C4    | GND   | 
| 11              | 3V    | C5    | GND   | 

### TPyBoard
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A0    | GND   | 
| 1               | 3V    | A1    | GND   | 
| 2               | 3V    | A2    | GND   | 
| 3               | 3V    | A3    | GND   | 
| 4               | 3V    | A4    | GND   | 
| 5               | 3V    | A5    | GND   | 
| 6               | 3V    | A6    | GND   | 
| 7               | 3V    | A7    | GND   | 
| 8               | 3V    | B0    | GND   | 
| 9               | 3V    | B1    | GND   | 
| 10              | 3V    | C0    | GND   | 
| 11              | 3V    | C1    | GND   | 
| 12              | 3V    | C2    | GND   | 
| 13              | 3V    | C3    | GND   | 
| 14              | 3V    | C4    | GND   | 
| 15              | 3V    | C5    | GND   | 

## FSRs

FSR stands for Force Sensitive Resistor. It is a special kind of resistor which changes resistance when force or pressure is applied to it.

![](img/fsr.jpg)

While FSR can be used as standard potentiometer, it is recommended to set analog input on which FSR is connected to FSR type in Web interface (or via raw SysEx). In that case, FSR will act as a button, with velocity being initial pressure on FSR.
FSR requires 1k resistor connected between ground and signal pin, the same way as [button connected to analog input](img/button_to_analog_input.png). While not necessary, it is also recommended to connect external 10nF capacitor between FSR signal and ground for increased stability.

### Official OpenDeck board

#### Before v2.0

| FSR # | Pin 1       | Pin 2  | Pin 2                        | 
|-------|-------------|--------|------------------------------| 
| 0     | AH2/AH4 3v3 | AH1-1  | AH2/AH4 GND with 1k resistor | 
| 1     | AH2/AH4 3v3 | AH1-2  | AH2/AH4 GND with 1k resistor | 
| 2     | AH2/AH4 3v3 | AH1-3  | AH2/AH4 GND with 1k resistor | 
| 3     | AH2/AH4 3v3 | AH1-4  | AH2/AH4 GND with 1k resistor | 
| 4     | AH2/AH4 3v3 | AH1-5  | AH2/AH4 GND with 1k resistor | 
| 5     | AH2/AH4 3v3 | AH1-6  | AH2/AH4 GND with 1k resistor | 
| 6     | AH2/AH4 3v3 | AH1-7  | AH2/AH4 GND with 1k resistor | 
| 7     | AH2/AH4 3v3 | AH1-8  | AH2/AH4 GND with 1k resistor | 
| 8     | AH2/AH4 3v3 | AH1-9  | AH2/AH4 GND with 1k resistor | 
| 9     | AH2/AH4 3v3 | AH1-10 | AH2/AH4 GND with 1k resistor | 
| 10    | AH2/AH4 3v3 | AH1-11 | AH2/AH4 GND with 1k resistor | 
| 11    | AH2/AH4 3v3 | AH1-12 | AH2/AH4 GND with 1k resistor | 
| 12    | AH2/AH4 3v3 | AH1-13 | AH2/AH4 GND with 1k resistor | 
| 13    | AH2/AH4 3v3 | AH1-14 | AH2/AH4 GND with 1k resistor | 
| 14    | AH2/AH4 3v3 | AH1-15 | AH2/AH4 GND with 1k resistor | 
| 15    | AH2/AH4 3v3 | AH1-16 | AH2/AH4 GND with 1k resistor | 
| 16    | AH2/AH4 3v3 | AH3-17 | AH2/AH4 GND with 1k resistor | 
| 17    | AH2/AH4 3v3 | AH3-18 | AH2/AH4 GND with 1k resistor | 
| 18    | AH2/AH4 3v3 | AH3-19 | AH2/AH4 GND with 1k resistor | 
| 19    | AH2/AH4 3v3 | AH3-20 | AH2/AH4 GND with 1k resistor | 
| 20    | AH2/AH4 3v3 | AH3-21 | AH2/AH4 GND with 1k resistor | 
| 21    | AH2/AH4 3v3 | AH3-22 | AH2/AH4 GND with 1k resistor | 
| 22    | AH2/AH4 3v3 | AH3-23 | AH2/AH4 GND with 1k resistor | 
| 23    | AH2/AH4 3v3 | AH3-24 | AH2/AH4 GND with 1k resistor | 
| 24    | AH2/AH4 3v3 | AH3-25 | AH2/AH4 GND with 1k resistor | 
| 25    | AH2/AH4 3v3 | AH3-26 | AH2/AH4 GND with 1k resistor | 
| 26    | AH2/AH4 3v3 | AH3-27 | AH2/AH4 GND with 1k resistor | 
| 27    | AH2/AH4 3v3 | AH3-28 | AH2/AH4 GND with 1k resistor | 
| 28    | AH2/AH4 3v3 | AH3-29 | AH2/AH4 GND with 1k resistor | 
| 29    | AH2/AH4 3v3 | AH3-30 | AH2/AH4 GND with 1k resistor | 
| 30    | AH2/AH4 3v3 | AH3-31 | AH2/AH4 GND with 1k resistor | 
| 31    | AH2/AH4 3v3 | AH3-32 | AH2/AH4 GND with 1k resistor | 

#### v2.0 and above

| FSR # | Pin 1                            | Pin 1            | Pin 2            | 
|-------|----------------------------------|------------------|------------------| 
| 0     | Any AH left pin with 1k resistor | AH1-0 middle pin | Any AH right pin | 
| 1     | Any AH left pin with 1k resistor | AH1-1 middle pin | Any AH right pin | 
| 2     | Any AH left pin with 1k resistor | AH1-2 middle pin | Any AH right pin | 
| 3     | Any AH left pin with 1k resistor | AH1-3 middle pin | Any AH right pin |
| 4     | Any AH left pin with 1k resistor | AH1-4 middle pin | Any AH right pin |
| 5     | Any AH left pin with 1k resistor | AH1-5 middle pin | Any AH right pin |
| 6     | Any AH left pin with 1k resistor | AH1-6 middle pin | Any AH right pin |
| 7     | Any AH left pin with 1k resistor | AH1-7 middle pin | Any AH right pin |
| 8     | Any AH left pin with 1k resistor | AH2-0 middle pin | Any AH right pin |
| 9     | Any AH left pin with 1k resistor | AH2-1 middle pin | Any AH right pin |
| 10    | Any AH left pin with 1k resistor | AH2-2 middle pin | Any AH right pin |
| 11    | Any AH left pin with 1k resistor | AH2-3 middle pin | Any AH right pin |
| 12    | Any AH left pin with 1k resistor | AH2-4 middle pin | Any AH right pin |
| 13    | Any AH left pin with 1k resistor | AH2-5 middle pin | Any AH right pin |
| 14    | Any AH left pin with 1k resistor | AH2-6 middle pin | Any AH right pin |
| 15    | Any AH left pin with 1k resistor | AH2-7 middle pin | Any AH right pin |
| 16    | Any AH left pin with 1k resistor | AH3-0 middle pin | Any AH right pin |
| 17    | Any AH left pin with 1k resistor | AH3-1 middle pin | Any AH right pin |
| 18    | Any AH left pin with 1k resistor | AH3-2 middle pin | Any AH right pin |
| 19    | Any AH left pin with 1k resistor | AH3-3 middle pin | Any AH right pin |
| 20    | Any AH left pin with 1k resistor | AH3-4 middle pin | Any AH right pin |
| 21    | Any AH left pin with 1k resistor | AH3-5 middle pin | Any AH right pin |
| 22    | Any AH left pin with 1k resistor | AH3-6 middle pin | Any AH right pin |
| 23    | Any AH left pin with 1k resistor | AH3-7 middle pin | Any AH right pin |
| 24    | Any AH left pin with 1k resistor | AH4-0 middle pin | Any AH right pin |
| 25    | Any AH left pin with 1k resistor | AH4-1 middle pin | Any AH right pin |
| 26    | Any AH left pin with 1k resistor | AH4-2 middle pin | Any AH right pin |
| 27    | Any AH left pin with 1k resistor | AH4-3 middle pin | Any AH right pin |
| 28    | Any AH left pin with 1k resistor | AH4-4 middle pin | Any AH right pin |
| 29    | Any AH left pin with 1k resistor | AH4-5 middle pin | Any AH right pin |
| 30    | Any AH left pin with 1k resistor | AH4-6 middle pin | Any AH right pin |
| 31    | Any AH left pin with 1k resistor | AH4-7 middle pin | Any AH right pin |

### Arduino Mega2560 / Meduino Mega2560

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 5V    | A0   | GND with 1k resistor | 
| 1     | 5V    | A1   | GND with 1k resistor | 
| 2     | 5V    | A2   | GND with 1k resistor | 
| 3     | 5V    | A3   | GND with 1k resistor | 
| 4     | 5V    | A4   | GND with 1k resistor | 
| 5     | 5V    | A5   | GND with 1k resistor | 
| 6     | 5V    | A6   | GND with 1k resistor | 
| 7     | 5V    | A7   | GND with 1k resistor | 
| 8     | 5V    | A8   | GND with 1k resistor | 
| 9     | 5V    | A9   | GND with 1k resistor | 
| 10    | 5V    | A10  | GND with 1k resistor | 
| 11    | 5V    | A11  | GND with 1k resistor | 
| 12    | 5V    | A12  | GND with 1k resistor | 
| 13    | 5V    | A13  | GND with 1k resistor | 
| 14    | 5V    | A14  | GND with 1k resistor | 
| 15    | 5V    | A15  | GND with 1k resistor | 

### Teensy++ 2.0

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 5V    | F0   | GND with 1k resistor | 
| 1     | 5V    | F1   | GND with 1k resistor | 
| 2     | 5V    | F2   | GND with 1k resistor | 
| 3     | 5V    | F3   | GND with 1k resistor | 
| 4     | 5V    | F4   | GND with 1k resistor | 
| 5     | 5V    | F5   | GND with 1k resistor | 
| 6     | 5V    | F6   | GND with 1k resistor | 
| 7     | 5V    | F7   | GND with 1k resistor | 

### STM32F4DISCOVERY

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | PA1  | GND with 1k resistor | 
| 1     | 3V    | PA2  | GND with 1k resistor | 
| 2     | 3V    | PA3  | GND with 1k resistor | 
| 3     | 3V    | PB0  | GND with 1k resistor | 
| 4     | 3V    | PB1  | GND with 1k resistor | 
| 5     | 3V    | PC1  | GND with 1k resistor | 
| 6     | 3V    | PC2  | GND with 1k resistor | 
| 7     | 3V    | PC4  | GND with 1k resistor | 

### STM32F401 Black Pill

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A1   | GND with 1k resistor | 
| 1     | 3V    | A2   | GND with 1k resistor | 
| 2     | 3V    | A3   | GND with 1k resistor | 
| 3     | 3V    | A4   | GND with 1k resistor | 
| 4     | 3V    | A5   | GND with 1k resistor | 
| 5     | 3V    | A6   | GND with 1k resistor | 
| 6     | 3V    | A7   | GND with 1k resistor | 
| 7     | 3V    | B0   | GND with 1k resistor | 
| 8     | 3V    | B1   | GND with 1k resistor | 

### STM32F411 Black Pill

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A1   | GND with 1k resistor | 
| 1     | 3V    | A2   | GND with 1k resistor | 
| 2     | 3V    | A3   | GND with 1k resistor | 
| 3     | 3V    | A4   | GND with 1k resistor | 
| 4     | 3V    | A5   | GND with 1k resistor | 
| 5     | 3V    | A6   | GND with 1k resistor | 
| 6     | 3V    | A7   | GND with 1k resistor | 
| 7     | 3V    | B0   | GND with 1k resistor | 
| 8     | 3V    | B1   | GND with 1k resistor | 

### Waveshare Core405R

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A0   | GND with 1k resistor | 
| 1     | 3V    | A1   | GND with 1k resistor | 
| 2     | 3V    | A2   | GND with 1k resistor | 
| 3     | 3V    | A3   | GND with 1k resistor | 
| 4     | 3V    | A4   | GND with 1k resistor | 
| 5     | 3V    | A5   | GND with 1k resistor | 
| 6     | 3V    | A6   | GND with 1k resistor | 
| 7     | 3V    | A7   | GND with 1k resistor | 
| 8     | 3V    | B0   | GND with 1k resistor | 
| 9     | 3V    | B1   | GND with 1k resistor | 
| 10    | 3V    | C0   | GND with 1k resistor | 
| 11    | 3V    | C1   | GND with 1k resistor | 
| 12    | 3V    | C2   | GND with 1k resistor | 
| 13    | 3V    | C3   | GND with 1k resistor | 
| 14    | 3V    | C4   | GND with 1k resistor | 
| 15    | 3V    | C5   | GND with 1k resistor | 

### Waveshare Core407I

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A0   | GND with 1k resistor | 
| 1     | 3V    | A1   | GND with 1k resistor | 
| 2     | 3V    | A2   | GND with 1k resistor | 
| 3     | 3V    | A3   | GND with 1k resistor | 
| 4     | 3V    | A4   | GND with 1k resistor | 
| 5     | 3V    | A5   | GND with 1k resistor | 
| 6     | 3V    | A6   | GND with 1k resistor | 
| 7     | 3V    | A7   | GND with 1k resistor | 
| 8     | 3V    | B0   | GND with 1k resistor | 
| 9     | 3V    | B1   | GND with 1k resistor | 
| 10    | 3V    | C0   | GND with 1k resistor | 
| 11    | 3V    | C1   | GND with 1k resistor | 
| 12    | 3V    | C2   | GND with 1k resistor | 
| 13    | 3V    | C3   | GND with 1k resistor | 
| 14    | 3V    | C4   | GND with 1k resistor | 
| 15    | 3V    | C5   | GND with 1k resistor | 

### Waveshare Core407V

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A0   | GND with 1k resistor | 
| 1     | 3V    | A1   | GND with 1k resistor | 
| 2     | 3V    | A2   | GND with 1k resistor | 
| 3     | 3V    | A3   | GND with 1k resistor | 
| 4     | 3V    | A4   | GND with 1k resistor | 
| 5     | 3V    | A5   | GND with 1k resistor | 
| 6     | 3V    | A6   | GND with 1k resistor | 
| 7     | 3V    | A7   | GND with 1k resistor | 
| 8     | 3V    | B0   | GND with 1k resistor | 
| 9     | 3V    | B1   | GND with 1k resistor | 
| 10    | 3V    | C0   | GND with 1k resistor | 
| 11    | 3V    | C1   | GND with 1k resistor | 
| 12    | 3V    | C2   | GND with 1k resistor | 
| 13    | 3V    | C3   | GND with 1k resistor | 
| 14    | 3V    | C4   | GND with 1k resistor | 
| 15    | 3V    | C5   | GND with 1k resistor | 

### STM32F4VE

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A0   | GND with 1k resistor | 
| 1     | 3V    | A1   | GND with 1k resistor | 
| 2     | 3V    | A2   | GND with 1k resistor | 
| 3     | 3V    | A3   | GND with 1k resistor | 
| 4     | 3V    | A4   | GND with 1k resistor | 
| 5     | 3V    | A5   | GND with 1k resistor | 
| 6     | 3V    | C0   | GND with 1k resistor | 
| 7     | 3V    | C1   | GND with 1k resistor | 
| 8     | 3V    | C2   | GND with 1k resistor | 
| 9     | 3V    | C3   | GND with 1k resistor | 
| 10    | 3V    | C4   | GND with 1k resistor | 
| 11    | 3V    | C5   | GND with 1k resistor | 

### TPyBoard

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A0   | GND with 1k resistor | 
| 1     | 3V    | A1   | GND with 1k resistor | 
| 2     | 3V    | A2   | GND with 1k resistor | 
| 3     | 3V    | A3   | GND with 1k resistor | 
| 4     | 3V    | A4   | GND with 1k resistor | 
| 5     | 3V    | A5   | GND with 1k resistor | 
| 6     | 3V    | A6   | GND with 1k resistor | 
| 7     | 3V    | A7   | GND with 1k resistor | 
| 8     | 3V    | B0   | GND with 1k resistor | 
| 9     | 3V    | B1   | GND with 1k resistor | 
| 10    | 3V    | C0   | GND with 1k resistor | 
| 11    | 3V    | C1   | GND with 1k resistor | 
| 12    | 3V    | C2   | GND with 1k resistor | 
| 13    | 3V    | C3   | GND with 1k resistor | 
| 14    | 3V    | C4   | GND with 1k resistor | 
| 15    | 3V    | C5   | GND with 1k resistor | 

## Single-color LEDs

Single-color LED is a simple component which emits light when voltage is applied through anode and cathode.

![](img/led.jpg)

Anode is usually longer of the two LED pins and cathode is shorter leg. All LED colors are supported.

### Official OpenDeck board

LEDs are connected to pin headers marked OH1-OH8 on board.

__Note: OpenDeck board already contains resistors for LEDs, so external ones aren't required.__

| LED # | Anode | Cathode | 
|-------|-------|---------| 
| 0     | R1    | C1      | 
| 1     | R1    | C2      | 
| 2     | R1    | C3      | 
| 3     | R1    | C4      | 
| 4     | R1    | C5      | 
| 5     | R1    | C6      | 
| 6     | R1    | C7      | 
| 7     | R1    | C8      | 
| 8     | R2    | C1      | 
| 9     | R2    | C2      | 
| 10    | R2    | C3      | 
| 11    | R2    | C4      | 
| 12    | R2    | C5      | 
| 13    | R2    | C6      | 
| 14    | R2    | C7      | 
| 15    | R2    | C8      | 
| 16    | R3    | C1      | 
| 17    | R3    | C2      | 
| 18    | R3    | C3      | 
| 19    | R3    | C4      | 
| 20    | R3    | C5      | 
| 21    | R3    | C6      | 
| 22    | R3    | C7      | 
| 23    | R3    | C8      | 
| 24    | R4    | C1      | 
| 25    | R4    | C2      | 
| 26    | R4    | C3      | 
| 27    | R4    | C4      | 
| 28    | R4    | C5      | 
| 29    | R4    | C6      | 
| 30    | R4    | C7      | 
| 31    | R4    | C8      | 
| 32    | R5    | C1      | 
| 33    | R5    | C2      | 
| 34    | R5    | C3      | 
| 35    | R5    | C4      | 
| 36    | R5    | C5      | 
| 37    | R5    | C6      | 
| 38    | R5    | C7      | 
| 39    | R5    | C8      | 
| 40    | R6    | C1      | 
| 41    | R6    | C2      | 
| 42    | R6    | C3      | 
| 43    | R6    | C4      | 
| 44    | R6    | C5      | 
| 45    | R6    | C6      | 
| 46    | R6    | C7      | 
| 47    | R6    | C8      | 

### Arduino Mega2560 / Meduino Mega2560

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | 15    | GND     | 
| 1     | 14    | GND     | 
| 2     | 2     | GND     | 
| 3     | 3     | GND     | 
| 4     | 4     | GND     | 
| 5     | 5     | GND     | 
| 6     | 6     | GND     | 
| 7     | 7     | GND     | 
| 8     | 8     | GND     | 
| 9     | 9     | GND     | 
| 10    | 10    | GND     | 
| 11    | 11    | GND     | 
| 12    | 12    | GND     | 
| 13    | 13    | GND     | 

### Teensy++ 2.0

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | B7    | GND     | 
| 1     | D4    | GND     | 
| 2     | D5    | GND     | 
| 3     | D6    | GND     | 
| 4     | D7    | GND     | 
| 5     | E0    | GND     | 
| 6     | E1    | GND     | 
| 7     | C0    | GND     | 
| 8     | C1    | GND     | 
| 9     | C2    | GND     | 
| 10    | C3    | GND     | 
| 11    | C4    | GND     | 
| 12    | C5    | GND     | 
| 13    | C6    | GND     | 
| 14    | C7    | GND     | 
| 15    | A4    | GND     | 


### STM32F4DISCOVERY

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | PE6   | GND     | 
| 1     | PE4   | GND     | 
| 2     | PE2   | GND     | 
| 3     | PE0   | GND     | 
| 4     | PB8   | GND     | 
| 5     | PB4   | GND     | 
| 6     | PD7   | GND     | 
| 7     | PD3   | GND     | 
| 8     | PD1   | GND     | 
| 9     | PC13  | GND     | 
| 10    | PE5   | GND     | 
| 11    | PB7   | GND     | 
| 12    | PB5   | GND     | 
| 13    | PD6   | GND     | 
| 14    | PD2   | GND     | 
| 15    | PD0   | GND     | 

### STM32F401 Black Pill

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | A15   | GND     | 
| 1     | B3    | GND     | 
| 2     | B4    | GND     | 
| 3     | B5    | GND     | 
| 4     | B8    | GND     | 
| 5     | B9    | GND     | 
| 6     | C13   | GND     | 
| 7     | C14   | GND     | 
| 8     | C15   | GND     | 

### STM32F411 Black Pill

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | A15   | GND     | 
| 1     | B3    | GND     | 
| 2     | B4    | GND     | 
| 3     | B5    | GND     | 
| 4     | B8    | GND     | 
| 5     | B9    | GND     | 
| 6     | C13   | GND     | 
| 7     | C14   | GND     | 
| 8     | C15   | GND     | 

### Waveshare Core405R

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | B5    | GND     | 
| 1     | B8    | GND     | 
| 2     | B9    | GND     | 
| 3     | B11   | GND     | 
| 4     | B2    | GND     | 
| 5     | C15   | GND     | 
| 6     | C13   | GND     | 
| 7     | C10   | GND     | 
| 8     | C14   | GND     | 

### Waveshare Core407I

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | G14   | GND     | 
| 1     | G13   | GND     | 
| 2     | G12   | GND     | 
| 3     | G11   | GND     | 
| 4     | G10   | GND     | 
| 5     | G9    | GND     | 
| 6     | D7    | GND     | 
| 7     | D6    | GND     | 
| 8     | D5    | GND     | 
| 9     | D4    | GND     | 
| 10    | D3    | GND     | 
| 11    | D1    | GND     | 
| 12    | D0    | GND     | 
| 13    | A15   | GND     | 
| 14    | I3    | GND     | 
| 15    | I2    | GND     | 
| 16    | I1    | GND     | 
| 17    | H15   | GND     | 
| 18    | I0    | GND     | 
| 19    | H13   | GND     | 
| 20    | H14   | GND     | 
| 21    | A10   | GND     | 
| 22    | A9    | GND     | 
| 23    | A8    | GND     | 
| 24    | C9    | GND     | 
| 25    | C8    | GND     | 
| 26    | C7    | GND     | 
| 27    | C6    | GND     | 
| 28    | G8    | GND     | 
| 29    | G7    | GND     | 
| 30    | G6    | GND     | 
| 31    | G5    | GND     | 
| 32    | G4    | GND     | 
| 33    | G3    | GND     | 
| 34    | G2    | GND     | 
| 35    | D15   | GND     | 
| 36    | D14   | GND     | 
| 37    | D13   | GND     | 
| 38    | D12   | GND     | 
| 39    | D11   | GND     | 
| 40    | D10   | GND     | 
| 41    | D9    | GND     | 
| 42    | D8    | GND     | 
| 43    | B15   | GND     | 
| 44    | B14   | GND     | 
| 45    | B13   | GND     | 
| 46    | B12   | GND     | 
| 47    | H12   | GND     | 

### Waveshare Core407V

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | B8    | GND     | 
| 1     | E0    | GND     | 
| 2     | B9    | GND     | 
| 3     | B1    | GND     | 
| 4     | B11   | GND     | 
| 5     | E15   | GND     | 
| 6     | E13   | GND     | 
| 7     | E11   | GND     | 
| 8     | E9    | GND     | 
| 9     | E7    | GND     | 
| 10    | C14   | GND     | 
| 11    | E5    | GND     | 
| 12    | E3    | GND     | 
| 13    | B10   | GND     | 
| 14    | E14   | GND     | 
| 15    | E12   | GND     | 
| 16    | E10   | GND     | 
| 17    | E8    | GND     | 
| 18    | B2    | GND     | 
| 19    | C15   | GND     | 
| 20    | C13   | GND     | 
| 21    | E6    | GND     | 
| 22    | E4    | GND     | 
| 23    | E2    | GND     | 

### STM32F4VE

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | E7    | GND     | 
| 1     | E9    | GND     | 
| 2     | E11   | GND     | 
| 3     | E13   | GND     | 
| 4     | E15   | GND     | 
| 5     | B11   | GND     | 
| 6     | B13   | GND     | 
| 7     | B1    | GND     | 
| 8     | E8    | GND     | 
| 9     | E10   | GND     | 
| 10    | E12   | GND     | 
| 11    | E14   | GND     | 
| 12    | B10   | GND     | 
| 13    | B12   | GND     | 
| 14    | B14   | GND     | 
| 15    | E1    | GND     | 
| 16    | B9    | GND     | 
| 17    | E0    | GND     | 

### TPyBoard

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | B14    | GND     | 
| 0     | B15    | GND     | 

## RGB LEDs

RGB LED is a combination of three LEDs. Different combinations of three colors are used to produce a new color. In order to use RGB LED, it must first be [enabled using software](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#rgb-enable-or-disable). Note that RGB LEDs come in two configurations: one is common cathode and other is common anode. OpenDeck board supports only common cathode LEDs. In common cathode configuration, the longest LED pin connects to ground, while other three connect to positive voltage source. 

![](img/rgb_led.jpg)

RGB LEDs have four pins.

### Official OpenDeck board

RGB LEDs are connected to pin headers marked OH1-OH8 on board.

__Note: OpenDeck board already contains resistors for LEDs, so external ones aren't required.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | R1          | R2            | R3           | C1      | 
| 1          | R1          | R2            | R3           | C2      | 
| 2          | R1          | R2            | R3           | C3      | 
| 3          | R1          | R2            | R3           | C4      | 
| 4          | R1          | R2            | R3           | C5      | 
| 5          | R1          | R2            | R3           | C6      | 
| 6          | R1          | R2            | R3           | C7      | 
| 7          | R1          | R2            | R3           | C8      | 
| 8          | R4          | R5            | R6           | C1      | 
| 9          | R4          | R5            | R6           | C2      | 
| 10         | R4          | R5            | R6           | C3      | 
| 11         | R4          | R5            | R6           | C4      | 
| 12         | R4          | R5            | R6           | C5      | 
| 13         | R4          | R5            | R6           | C6      | 
| 14         | R4          | R5            | R6           | C7      | 
| 15         | R4          | R5            | R6           | C8      | 

### Arduino Mega2560 / Meduino Mega2560

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | 17          | 16            | 15           | GND     | 
| 1          | 14          | 2             | 3            | GND     | 
| 2          | 4           | 5             | 6            | GND     | 
| 3          | 7           | 8             | 9            | GND     | 
| 4          | 10          | 11            | 12           | GND     | 

### Teensy++ 2.0

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | B7          | D4            | D5           | GND     | 
| 1          | D6          | D7            | E0           | GND     | 
| 2          | E1          | C0            | C1           | GND     | 
| 3          | C2          | C3            | C1           | GND     | 
| 4          | C5          | C6            | C7           | GND     | 

### STM32F4DISCOVERY

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | PE6         | PE4           | PE2          | GND     | 
| 1          | PE0         | PB8           | PB4          | GND     | 
| 2          | PD7         | PD3           | PD1          | GND     | 
| 3          | PC13        | PE5           | PB7          | GND     | 
| 4          | PB5         | PD6           | PD2          | GND     | 

### STM32F401 Black Pill

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | A15         | B3            | B4           | GND     | 
| 1          | B5          | B8            | B9           | GND     | 
| 2          | C13         | C14           | C15          | GND     | 

### STM32F411 Black Pill

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | A15         | B3            | B4           | GND     | 
| 1          | B5          | B8            | B9           | GND     | 
| 2          | C13         | C14           | C15          | GND     | 

### Waveshare Core405R

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | B5          | B8            | B9           | GND     | 
| 1          | B11         | B2            | C15          | GND     | 
| 2          | C13         | C10           | C14          | GND     | 

### Waveshare Core407I

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | G14         | G13           | G12          | GND     | 
| 1          | G11         | G10           | G9           | GND     | 
| 2          | D7          | D6            | D5           | GND     | 
| 3          | D4          | D3            | D1           | GND     | 
| 4          | D0          | A15           | I3           | GND     | 
| 5          | I2          | I1            | H15          | GND     | 
| 6          | I0          | H13           | H14          | GND     | 
| 7          | A10         | A9            | A8           | GND     | 
| 8          | C9          | C8            | C7           | GND     | 
| 9          | C6          | G8            | G7           | GND     | 
| 10         | G6          | G5            | G4           | GND     | 
| 11         | G3          | G2            | D15          | GND     | 
| 12         | D14         | D13           | D12          | GND     | 
| 13         | D11         | D10           | D9           | GND     | 
| 14         | D8          | B15           | B14          | GND     | 
| 15         | B13         | B12           | H12          | GND     | 

### Waveshare Core407V

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | B8          | E0            | B9           | GND     | 
| 0          | E1          | B11           | E15          | GND     | 
| 0          | E13         | E11           | E9           | GND     | 
| 0          | E7          | C14           | E5           | GND     | 
| 0          | E3          | B10           | E14          | GND     | 
| 0          | E12         | E10           | E8           | GND     | 
| 0          | B2          | C15           | C13          | GND     | 
| 0          | E6          | E4            | E2           | GND     | 

### STM32F4VE

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | E7          | E9            | E11          | GND     | 
| 0          | E13         | E15           | B11          | GND     | 
| 0          | B13         | B1            | E8           | GND     | 
| 0          | E10         | E12           | E14          | GND     | 
| 0          | B10         | B12           | B14          | GND     | 
| 0          | E1          | B9            | E0           | GND     | 

### TpyBoard

This board doesn't support RGB LEDs in its default configuration.


## Displays

OpenDeck firmware currently supports the following OLED displays via I2C interface (SPI isn't supported):

* SSD1306, 128x64px

![](img/display_ssd1306_128x64.jpg)

* SSD1306, 128x32px

![](img/display_ssd1306_128x32.jpg)

Note that only one display can be connected at the time.

### Official OpenDeck board

_Note: Only boards v2.0 and above are supported._

| Signal | Display | Pin                  |
|--------|---------|---------------------------------------|
| Vcc    | Vcc     | Any +3V on analog headers (right pin) |
| GND    | GND     | CONN6 pin 3 (bottom)                  |
| SDA    | SDA     | CONN6 pin 1 (top)                     |
| SCL    | SCL     | CONN6 pin 2 (middle)                  |

### Arduino Mega2560 / Meduino Mega2560

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +5V         |
| GND    | GND     | GND         |
| SDA    | SDA     | 20          |
| SCL    | SCL     | 21          |

### Teensy++ 2.0

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +5V         |
| GND    | GND     | GND         |
| SDA    | SDA     | PD1         |
| SCL    | SCL     | PD0         |

### STM32F4DISCOVERY

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +5V         |
| GND    | GND     | GND         |
| SDA    | SDA     | PC9         |
| SCL    | SCL     | PA8         |

### STM32F401 Black Pill

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | B7          |
| SCL    | SCL     | B6          |

### STM32F411 Black Pill

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | B7          |
| SCL    | SCL     | B6          |

### Waveshare Core405R

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | B7          |
| SCL    | SCL     | B6          |

### Waveshare Core407I

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | B7          |
| SCL    | SCL     | B6          |

### Waveshare Core407V

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | B7          |
| SCL    | SCL     | B6          |

### STM32F4VE

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | C9          |
| SCL    | SCL     | A8          |

### TPyBoard

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | B7          |
| SCL    | SCL     | B6          |

## DIN MIDI

### Official OpenDeck board

Board contains two DIN MIDI connectors labeled input and output. 

### Arduino Mega2560 / Meduino Mega2560

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| Pin 19  | Pin 18   | 

### Teensy++ 2.0

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| PD2     | PD3      | 

### STM32F4DISCOVERY

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| PB11    | PD8      | 

### STM32F401 Black Pill

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| A10     | A9       | 

### STM32F411 Black Pill

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| A10     | A9       | 

### Waveshare Core405R

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| B11     | B10      | 

### Waveshare Core407I

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| C11     | C10      | 

### Waveshare Core407V

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| C11     | C10      | 

### STM32F4VE

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| A10     | A9       | 

### TPyBoard

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic.

| MIDI In | MIDI out | 
|---------|----------|
| C7      | C6       | 

## Touchscreen

OpenDeck supports all [Nextion](https://nextion.tech/datasheets/) touchscreens and all [Viewtech SDW](http://viewtech.cn/products/show.php?lang=cn&id=404) displays. [Stone HMI](http://stone-hmi.com/filedownload/172795) displays are supported as well, however they are just global variant of Viewtech displays - they both have the same instruction set and work the same way even though they use different model naming.

![Nextion touchscreen display](img/nextion_touchscreen.jpg)

*Nextion touchscreen display*

Common feature for all supported touchscreens is that they interface with the microcontroller using UART, so only 2 data lines are required: Rx and Tx.

__IMPORTANT: For screens larger than 5", regardless of manufacturer, use external power supply. Larger screens draw larger amounts of current which OpenDeck boards cannot provide by themselves. Smaller screens can usually be powered directly from the board if the board provides +5V pin. Always check the screen datasheet for power requirements. Most screens are operated from +5V, however some require larger voltage.__

### Official OpenDeck board

_Note: Only boards v2.0 and above are supported._

| Screen  | Pin                       |
|---------|---------------------------|
| Vcc     | N/A (use external supply) |
| GND     | CONN7 pin 3 (bottom)      |
| Rx      | CONN7 pin 2 (middle)      |
| Tx      | CONN7 pin 1 (top)         |

### Arduino Mega2560 / Meduino Mega2560

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | 17   |
| Tx      | 16   |

### STM32F4DISCOVERY

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | B10  |
| Tx      | B11  |

### STM32F401 Black Pill

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | A9   |
| Tx      | A10  |

### STM32F411 Black Pill

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | A9   |
| Tx      | A10  |

### Waveshare Core405R

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | C6   |
| Tx      | C7   |

### Waveshare Core407I

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | C12  |
| Tx      | D2   |

### Waveshare Core407V

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | C6   |
| Tx      | C7   |

### STM32F4VE

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | D5   |
| Tx      | D6   |

### TPyBoard

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | C6   |
| Tx      | C7   |

## DMX

Most OpenDeck boards support DMX transmitter (receiving isn't supported yet) with few additional components. Currently, none of the supported OpenDeck boards feature DMX connector and the required additional components. See the [Supported boards](https://github.com/paradajz/OpenDeck/wiki/Supported-boards) page for schematic to be used.

### Official OpenDeck board

_Note: Only boards v2.0 and above are supported._

| DMX     | Pin                       |
|---------|---------------------------|
| +3V     | +3V from analog headers   |
| GND     | CONN7 pin 3 (bottom)      |
| Tx      | CONN7 pin 1 (top)         |

### Arduino Mega2560 / Meduino Mega2560

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | 16   |

### Teensy++ 2.0

| DMX     | Pin  |
|---------|------|
| +5V     | +5V  |
| GND     | GND  |
| Tx      | PD3  |

### STM32F4DISCOVERY

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | B11  |

### STM32F401 Black Pill

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | A10  |

### STM32F411 Black Pill

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | A10  |

### Waveshare Core405R

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | B10  |

### Waveshare Core407I

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | C10  |

### Waveshare Core407V

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | C10  |

### STM32F4VE

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | A9   |

### TPyBoard

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | C6   |