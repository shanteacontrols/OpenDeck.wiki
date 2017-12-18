Hardware for official OpenDeck boards consists of printed circuit board (PCB) with various components and connectors. 

This section describes hardware for every board compatible with OpenDeck firmware.

* [Official OpenDeck board](#official-opendeck-board)
* [Arduino Pro Micro board](#arduino-pro-micro-board)
* [Arduino Leonardo board](#arduino-leonarod-board)
* [Arduino Mega2560 board](#arduino-mega2560-board)

# Official OpenDeck board

Hardware on this board is grouped into several sections:

* [Microcontroller](#microcontroller)
* [USB](#usb)
* [DIN MIDI](#din-midi)
* [LED indicators](#led-indicators)
* [Digital inputs](#digital-inputs)
* [Digital outputs](#digital-outputs)
* [Analog inputs](#analog-inputs)

Board has only one connector for power: USB-B connector. Board can be used either via PC or as standalone MIDI board. 

Entire schematic is available [here](https://github.com/paradajz/OpenDeck/blob/master/bin/sch/OpenDeck-r1.1.0.pdf).

## Microcontroller

This board is based on 8-bit Atmel [ATmega 32u4](www.atmel.com/Images/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf) AVR microcontroller.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_mcu.png)

Microcontroller runs at 16MHz and it's responsible for communication and hardware control of entire board. It has 1024kB of EEPROM memory where all configuration parameters are stored even after the power is unplugged.

## USB

All communication between the board and PCB is done via USB-B connector on board. In order to reduce chances of electrostatic discharge, and to reduce high-frequency noise to board, a protection diode for data lines and power supply is placed near the USB connector, as well as ferrite bead.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_usb.png)

## DIN MIDI

Board contains two DIN MIDI connectors (input and ouput). Input connection uses 6N137 optocoupler, as it's one of fastest available. Input and output labels are below the connectors on bottom side of the board.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_midi.png)

## LED indicators

In total, the board has three LED indicators: power, in and out.

* Power indicator is a green LED which is lighted up while board has power.
* In indicator is a yellow LED which is triggered when MIDI traffic is received, either from USB or in MIDI connector.
* Out indicator is a red LED which is triggered when MIDI traffic is sent from board to USB or output MIDI connector

Additional usage of in/out indicators is when board is in [firmware update mode](https://github.com/paradajz/OpenDeck/wiki/Firmware-update). In that case, both indicators are lighted up while firmware update mode is active.

## Digital inputs

In total, board has 64 digital inputs which can be used to connect buttons or encoders. Those inputs use matrix circuit which utilities 8 rows and 8 columns.

![Input matrix schematic](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_input_matrix.png)

Only one column is active at the time, which means matrix uses row-scanning. It takes 500μs to scan entire matrix, so switching frequency is 2kHz. Fast scanning is used to read encoders connected to button matrix correctly and without skipping pulses. To avoid [ghosting problem](https://www.microsoft.com/appliedsciences/antighostingexplained.mspx) preset in input matrices, board has soldered diode across each input. All digital inputs on board use 2x8 pin headers labeled IH1-IH8. 

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_input_matrix_headers.png)

## Digital outputs

Digital output section on board has total of 48 outputs. Those outputs can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 16 RGB LEDs can be connected at once. These outputs, like inputs, use matrix which utilities 8 rows and 8 columns. Just like in input matrix, only one column is active at the time so row-scanning is used. Column is switched every 1.5ms, which translates to about 83Hz switching frequency. Although only 8 LEDs can actually be on at the time, due to the phenomenon called [peristence of vision](https://en.wikipedia.org/wiki/Persistence_of_vision), human eye cannot detect such rapid switching. Each row has connected resistor, so external resistors aren't required.

![Output matrix schematic](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_output_matrix.png)

Additional voltage regulator is used to power the output matrix. Regulator has rated voltage output of 4.5V and 250mA maximum current.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_leds_vr.png)

All digital outputs on board use 2x6 pin headers labeled OH1-OH8.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_output_matrix_headers.png)

## Analog inputs

In total, board supports maximum of 32 analog inputs. Most common use of those inputs is to connect potentiometers, however, FSR sensors are also supported. Each analog input can also be converted to digital input, so that button can be connected, increasing total number of possible button connections. Analog inputs are handled by two 16-input multiplexors.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog.png)

In order to stabilise analog values, voltage regulator is used to power multiplexors. Regulator has rated voltage output of 3.3V and 500mA current output.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog_vr.png)

All analog inputs on board use 2x8 and 1x8 pin headers labeled AH1-AH8.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog_headers.png)

# Arduino Pro Micro board

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/arduino_promicro.jpg)

[Arduino Pro Micro](https://www.sparkfun.com/products/12640) is a development board developed by [Sparkfun](https://www.sparkfun.com/) designed to be compatible with official Arduino software framework. Board is actually [Arduino Leonardo](https://store.arduino.cc/arduino-leonardo-with-headers) in a smaller, breadboard-friendly package. Pro Micro board uses [ATmega32u4](www.atmel.com/Images/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf) microcontroller, same MCU as in official OpenDeck board. It runs on 16MHz and has 1024kB of EEPROM memory for storing configuration data.

Pro Micro schematic is freely available on Sparkfun's site.

When flashed with OpenDeck firmware, board offers:
* 6 analog inputs
* 6 digital outputs (PWM isn't supported on this board) - note that resistors are required for LEDs (220ohm value is recommended)
* 8 digital inputs