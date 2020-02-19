This section describes hardware for every board compatible with OpenDeck firmware.

- [Power](#power)
  * [Official OpenDeck board](#official-opendeck-board)
  * [Arduino Uno](#arduino-uno)
  * [Arduino Pro Micro](#arduino-pro-micro)
  * [Arduino Leonardo](#arduino-leonardo)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560)
  * [Teensy++ 2.0](#teensy---20)
  * [STM32F4DISCOVERY](#stm32f4discovery)
- [Microcontroller](#microcontroller)
  * [Official OpenDeck board](#official-opendeck-board-1)
  * [Arduino Uno](#arduino-uno-1)
  * [Arduino Pro Micro](#arduino-pro-micro-1)
  * [Arduino Leonardo](#arduino-leonardo-1)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-1)
  * [Teensy++ 2.0](#teensy---20-1)
  * [STM32F4DISCOVERY](#stm32f4discovery-1)
- [USB](#usb)
  * [Official OpenDeck board](#official-opendeck-board-2)
  * [Arduino Uno](#arduino-uno-2)
  * [Arduino Pro Micro](#arduino-pro-micro-2)
  * [Arduino Leonardo](#arduino-leonardo-2)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-2)
  * [Teensy++ 2.0](#teensy---20-2)
  * [STM32F4DISCOVERY](#stm32f4discovery-2)
- [DIN MIDI](#din-midi)
  * [Official OpenDeck board](#official-opendeck-board-3)
  * [Arduino Uno](#arduino-uno-3)
  * [Arduino Pro Micro](#arduino-pro-micro-3)
  * [Arduino Leonardo](#arduino-leonardo-3)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-3)
  * [Teensy++ 2.0](#teensy---20-3)
  * [STM32F4DISCOVERY](#stm32f4discovery-3)
- [LED indicators](#led-indicators)
  * [Official OpenDeck board](#official-opendeck-board-4)
  * [Arduino Uno](#arduino-uno-4)
  * [Arduino Pro Micro](#arduino-pro-micro-4)
  * [Arduino Leonardo](#arduino-leonardo-4)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-4)
  * [Teensy++ 2.0](#teensy---20-4)
  * [STM32F4DISCOVERY](#stm32f4discovery-4)
- [Digital inputs](#digital-inputs)
  * [Official OpenDeck board](#official-opendeck-board-5)
  * [Arduino Uno](#arduino-uno-5)
  * [Arduino Pro Micro](#arduino-pro-micro-5)
  * [Arduino Leonardo](#arduino-leonardo-5)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-5)
  * [Teensy++ 2.0](#teensy---20-5)
  * [STM32F4DISCOVERY](#stm32f4discovery-5)
- [Digital outputs](#digital-outputs)
  * [Official OpenDeck board](#official-opendeck-board-6)
  * [Arduino Uno](#arduino-uno-6)
  * [Arduino Pro Micro](#arduino-pro-micro-6)
  * [Arduino Leonardo](#arduino-leonardo-6)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-6)
  * [Teensy++ 2.0](#teensy---20-6)
  * [STM32F4DISCOVERY](#stm32f4discovery-6)
- [Analog inputs](#analog-inputs)
  * [Official OpenDeck board](#official-opendeck-board-7)
  * [Arduino Uno](#arduino-uno-7)
  * [Arduino Pro Micro](#arduino-pro-micro-7)
  * [Arduino Leonardo](#arduino-leonardo-7)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-7)
  * [Teensy++ 2.0](#teensy---20-7)
  * [STM32F4DISCOVERY](#stm32f4discovery-7)
- [Schematic](#schematic)
  * [Official OpenDeck board](#official-opendeck-board-8)
  * [Arduino Uno](#arduino-uno-8)
  * [Arduino Pro Micro](#arduino-pro-micro-8)
  * [Arduino Leonardo](#arduino-leonardo-8)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560---meduino-mega2560-8)
  * [Teensy++ 2.0](#teensy---20-8)
  * [STM32F4DISCOVERY](#stm32f4discovery-8)

## Power

All OpenDeck-supported boards can run in standalone mode without PC. The boards work normally with external power supply via DC jacks (if present on board) or with standard USB chargers.

### Official OpenDeck board

This board only uses USB B connector for power.

### Arduino Uno

This board has USB B connector and power jack which can accept 7-12V input. Power can be applied to any connector.

### Arduino Pro Micro

This board only uses micro USB connector for power.

### Arduino Leonardo

This board only uses micro USB connector for power.

### Arduino Mega2560 / Meduino Mega2560

This board has USB B connector and power jack which can accept 7-12V input. Power can be applied to any connector.

### Teensy++ 2.0

This board only uses mini USB connector for power.

### STM32F4DISCOVERY

Normally, this board is powered via mini USB connector present on board, while micro USB connector is used only for USB communication. To use only single micro USB for both power and USB communication, PA9 pin should be connected to any 5V pin on board __only__ if OpenDeck firmware is loaded on the board first to avoid damaging the board.

## Microcontroller

### Official OpenDeck board

This board is based on 8-bit Atmel [ATmega32u4](http://ww1.microchip.com/downloads/en/devicedoc/atmel-7766-8-bit-avr-atmega16u4-32u4_datasheet.pdf) AVR microcontroller. 

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_mcu.png)

Microcontroller runs at 16MHz and it's responsible for communication and hardware control of entire board. It has 1kB of EEPROM memory where all configuration parameters are stored even after the power is unplugged.

### Arduino Uno

This board is based on 8-bit Atmel [ATmega328P](http://ww1.microchip.com/downloads/en/DeviceDoc/ATmega328_P%20AVR%20MCU%20with%20picoPower%20Technology%20Data%20Sheet%2040001984A.pdf) AVR microcontroller. Microcontroller runs at 16MHz and it's responsible for communication and hardware control of entire board. It has 512 bytes of EEPROM memory where all configuration parameters are stored even after the power is unplugged. Additionally, this board features ATmega16u2 or ATmega8u2 microcontroller responsible for USB communication since ATmega328P doesn't have native USB capabilities.

### Arduino Pro Micro

This board is based on 8-bit Atmel [ATmega32u4](http://ww1.microchip.com/downloads/en/devicedoc/atmel-7766-8-bit-avr-atmega16u4-32u4_datasheet.pdf) AVR microcontroller. Microcontroller runs at 16MHz and it's responsible for communication and hardware control of entire board. It has 1kB of EEPROM memory where all configuration parameters are stored even after the power is unplugged.

### Arduino Leonardo

This board is based on 8-bit Atmel [ATmega32u4](http://ww1.microchip.com/downloads/en/devicedoc/atmel-7766-8-bit-avr-atmega16u4-32u4_datasheet.pdf) AVR microcontroller. Microcontroller runs at 16MHz and it's responsible for communication and hardware control of entire board. It has 1kB of EEPROM memory where all configuration parameters are stored even after the power is unplugged.

### Arduino Mega2560 / Meduino Mega2560

This board is based on 8-bit Atmel [ATmega2560](http://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-2549-8-bit-AVR-Microcontroller-ATmega640-1280-1281-2560-2561_datasheet.pdf) AVR microcontroller. Microcontroller runs at 16MHz and it's responsible for communication and hardware control of entire board. It has 4kB of EEPROM memory where all configuration parameters are stored even after the power is unplugged. Additionally, this board features ATmega16u2 or ATmega8u2 microcontroller responsible for USB communication since ATmega2560 doesn't have native USB capabilities.

### Teensy++ 2.0

This board is based on 8-bit Atmel [AT90USB1286](http://ww1.microchip.com/downloads/en/DeviceDoc/doc7593.pdf) AVR microcontroller. Microcontroller runs at 16MHz and it's responsible for communication and hardware control of entire board. It has 4kB of EEPROM memory where all configuration parameters are stored even after the power is unplugged.

### STM32F4DISCOVERY

This board is based on 32-bit ST [STM32F407VG](https://www.st.com/en/microcontrollers-microprocessors/stm32f407vg.html) ARM microcontroller. Microcontroller is configured to run at 84MHz and it's responsible for communication and hardware control of entire board. OpenDeck firmware uses emulated EEPROM memory using flash with a total capacity of 16kB where all configuration parameters are stored even after the power is unplugged.

## USB

### Official OpenDeck board

All communication between the board and PC is done via USB-B connector on board. In order to reduce chances of electrostatic discharge, and to reduce high-frequency noise to board, a protection diode for data lines and power supply is placed near the USB connector, as well as ferrite bead.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_usb.png)

### Arduino Uno

All communication between the board and PC is done via USB-B connector on board.

### Arduino Pro Micro

All communication between the board and PC is done via micro USB connector on board.

### Arduino Leonardo

All communication between the board and PC is done via micro USB connector on board.

### Arduino Mega2560 / Meduino Mega2560

All communication between the board and PC is done via USB-B connector on board.

### Teensy++ 2.0

All communication between the board and PC is done via mini USB connector on board.

### STM32F4DISCOVERY

All communication between the board and PC is done via micro USB connector on board.

## DIN MIDI

### Official OpenDeck board

Board contains two DIN MIDI connectors (input and ouput). Input connection uses 6N137 optocoupler, as it's one of fastest available. Input and output labels are below the connectors on bottom side of the board.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_midi.png)

### Arduino Uno

DIN MIDI isn't supported on this board.

### Arduino Pro Micro

This board doesn't have DIN MIDI connectors so they have to be added to the board. Table below lists the pins which should be used. Same schematic as on [official OpenDeck board](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_midi.png) should be used.

| MIDI In | MIDI out | 
|----------|---------|
| Pin 0    | Pin 1   | 

### Arduino Leonardo

This board doesn't have DIN MIDI connectors so they have to be added to the board. Table below lists the pins which should be used. Same schematic as on [official OpenDeck board](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_midi.png) should be used.

| MIDI In | MIDI out | 
|---------|----------|
| Pin 0   | Pin 1    | 

### Arduino Mega2560 / Meduino Mega2560

This board doesn't have DIN MIDI connectors so they have to be added to the board. Table below lists the pins which should be used. Same schematic as on [official OpenDeck board](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_midi.png) should be used.

| MIDI In | MIDI out | 
|---------|----------|
| Pin 19  | Pin 18   | 

### Teensy++ 2.0

This board doesn't have DIN MIDI connectors so they have to be added to the board. Table below lists the pins which should be used. Same schematic as on [official OpenDeck board](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_midi.png) should be used.

| MIDI In | MIDI out | 
|---------|----------|
| PD2     | PD3      | 

### STM32F4DISCOVERY

This board doesn't have DIN MIDI connectors so they have to be added to the board. Table below lists the pins which should be used. Same schematic as on [official OpenDeck board](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_midi.png) should be used.

| MIDI In | MIDI out | 
|---------|----------|
| PB11    | PD8      | 

## LED indicators

### Official OpenDeck board

In total, the board has three LED indicators: power, in and out.

* Power indicator (PWR label) is lighted up while board has power
* In indicator (IN label) is triggered when MIDI traffic is received, either from USB or in MIDI connector
* Out indicator (OUT label) is triggered when MIDI traffic is sent from board to USB or output MIDI connector

Once the board has been turned on, IN and OUT indicators indicate state of firmware:

* Both LED indicators switch on and off at the same time 3 times: OpenDeck firmware running, same firmware as last power on.
* LED indicators switch on and off alternatively 3 times: OpenDeck firmware running, new firmware detected.
* Both LED indicators are constantly on: OpenDeck bootloader is running. See [firmware update page](https://github.com/paradajz/OpenDeck/wiki/Firmware-update) for more information.

### Arduino Uno

Same LED indicator setup as [official OpenDeck board](https://github.com/paradajz/OpenDeck/wiki/Hardware#official-opendeck-board-4).

### Arduino Pro Micro

Same LED indicator setup as [official OpenDeck board](https://github.com/paradajz/OpenDeck/wiki/Hardware#official-opendeck-board-4).

### Arduino Leonardo

Same LED indicator setup as [official OpenDeck board](https://github.com/paradajz/OpenDeck/wiki/Hardware#official-opendeck-board-4).

### Arduino Mega2560 / Meduino Mega2560

Same LED indicator setup as [official OpenDeck board](https://github.com/paradajz/OpenDeck/wiki/Hardware#official-opendeck-board-4).

### Teensy++ 2.0

This board has only one integrated LED which is used only on startup as an indicator of firmware state:

* LED indicator switches on and off at the same time 3 times with 500ms delay: OpenDeck firmware running, same firmware as last power on.
* LED indicator switches on and off at the same time 3 times with 300ms delay: OpenDeck firmware running, new firmware detected.
* LED indicator is constantly on: OpenDeck bootloader is running. See [firmware update page](https://github.com/paradajz/OpenDeck/wiki/Firmware-update) for more information.

### STM32F4DISCOVERY

In total, the board has 7 LED indicators:

* USB power indicator: located left to the micro USB connector. Indicates that the USB power is active.
* Board power indicator: located right to the mini USB connector. Indicates that the board is powered up.
* LD1 indicator: RGB LED. Indicates the status of communication between the PC and integrated debugger present on board. If mini USB cable is connected to the board, this LED is green. If only micro USB cable is connected, LED is red.
* DIN MIDI in indicator (LD6): triggered when DIN MIDI traffic is received
* DIN MIDI out indicator (LD3): triggered when DIN MIDI traffic is sent
* USB MIDI in indicator (LD5): triggered when USB MIDI traffic is received
* USB MIDI out indicator (LD4): triggered when USB MIDI traffic is sent

Once the board has been turned on, MIDI traffic indicators indicate state of firmware:

* All MIDI traffic LED indicators switch on and off at the same time 3 times: OpenDeck firmware running, same firmware as last power on.
* MIDI traffic LED indicators switch on and off alternatively 3 times: OpenDeck firmware running, new firmware detected.
* All MIDI traffic LED indicators are constantly on: OpenDeck bootloader is running. See [firmware update page](https://github.com/paradajz/OpenDeck/wiki/Firmware-update) for more information.

## Digital inputs

### Official OpenDeck board

In total, board has 64 digital inputs which can be used to connect buttons or encoders. Those inputs use matrix circuit which utilities 8 rows and 8 columns.

![Input matrix schematic](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_input_matrix.png)

Only one column is active at the time, which means matrix uses row-scanning. It takes 500μs to scan entire matrix, so switching frequency is 2kHz. Fast scanning is used to read encoders connected to button matrix correctly and without skipping pulses. To avoid [ghosting problem](https://deskthority.net/wiki/Rollover,_blocking_and_ghosting#Ghosting), board has soldered diode across each input. All digital inputs on board use 2x8 pin headers labeled IH1-IH8. 

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_input_matrix_headers.png)

### Arduino Uno

In total, board has 6 digital inputs which can be used to connect buttons or encoders. 

### Arduino Pro Micro

In total, board has 6 digital inputs which can be used to connect buttons or encoders. 

### Arduino Leonardo

In total, board has 8 digital inputs which can be used to connect buttons or encoders.

### Arduino Mega2560 / Meduino Mega2560

In total, board has 32 inputs which can be used to connect buttons or encoders.

### Teensy++ 2.0

In total, board has 16 inputs which can be used to connect buttons or encoders.

### STM32F4DISCOVERY

In total, board has 18 inputs which can be used to connect buttons or encoders.

## Digital outputs

### Official OpenDeck board

Digital output section on board has total of 48 outputs. Those outputs can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 16 RGB LEDs can be connected at once. These outputs, like inputs, use matrix which utilities 6 rows and 8 columns. Just like in input matrix, only one column is active at the time so row-scanning is used. Column is switched every 1ms, which translates to 125Hz switching frequency. Although only 6 LEDs can actually be on at the time, due to the phenomenon called [peristence of vision](https://en.wikipedia.org/wiki/Persistence_of_vision), human eye cannot detect such rapid switching. Each row has connected resistor, so external resistors aren't required.

![Output matrix schematic](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_output_matrix.png)

Additional voltage regulator is used to power the output matrix. Regulator has rated voltage output of 4.5V and 250mA maximum current.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_leds_vr.png)

All digital outputs on board use 2x6 pin headers labeled OH1-OH8.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_output_matrix_headers.png)

### Arduino Uno

In total, board has 6 outputs which can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 2 RGB LEDs can be connected at once.

### Arduino Pro Micro

In total, board has 6 outputs which can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 2 RGB LEDs can be connected at once.

### Arduino Leonardo

In total, board has 6 outputs which can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 2 RGB LEDs can be connected at once.

### Arduino Mega2560 / Meduino Mega2560

In total, board has 16 outputs which can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 5 RGB LEDs can be connected at once.

### Teensy++ 2.0

In total, board has 16 outputs which can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 5 RGB LEDs can be connected at once.

### STM32F4DISCOVERY

In total, board has 16 outputs which can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 5 RGB LEDs can be connected at once.

## Analog inputs

### Official OpenDeck board

In total, board supports maximum of 32 analog inputs. Most common use of those inputs is to connect potentiometers or faders, however, FSR sensors are also supported. Each analog input can also be converted to digital input, so that button can be connected, increasing total number of possible button connections. Analog inputs are handled by two 16-input multiplexors.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog.png)

In order to stabilise analog values, voltage regulator is used to power multiplexors. Regulator has rated voltage output of 3.3V and 500mA current output.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog_vr.png)

All analog inputs on board use 2x8 and 1x8 pin headers labeled AH1-AH8.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog_headers.png)

### Arduino Uno

In total, board supports maximum of 6 analog inputs. 

### Arduino Pro Micro

In total, board supports maximum of 4 analog inputs. 

### Arduino Leonardo

In total, board supports maximum of 6 analog inputs. 

### Arduino Mega2560 / Meduino Mega2560

In total, board supports maximum of 16 analog inputs. 

### Teensy++ 2.0

In total, board supports maximum of 8 analog inputs. 

### STM32F4DISCOVERY

In total, board supports maximum of 8 analog inputs. 

## Schematic

### Official OpenDeck board

Available on [this link](https://github.com/paradajz/OpenDeck/blob/master/bin/sch/opendeck/v1.2.0/OpenDeck-r1.2.0.pdf).

### Arduino Uno

Available on [this link](https://www.arduino.cc/en/uploads/Main/Arduino_Uno_Rev3-schematic.pdf).

### Arduino Pro Micro

Available on [this link](http://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Pro_Micro_v13b.pdf).

### Arduino Leonardo

Available on [this link](https://www.arduino.cc/en/uploads/Main/arduino-leonardo-schematic_3b.pdf).

### Arduino Mega2560 / Meduino Mega2560

Available on [this link](https://www.arduino.cc/en/uploads/Main/arduino-mega2560_R3-sch.pdf).

### Teensy++ 2.0

Available on [this link](https://www.pjrc.com/teensy/schematic2.gif).

### STM32F4DISCOVERY

Available on [this link](https://www.st.com/content/ccc/resource/technical/document/user_manual/70/fe/4a/3f/e7/e1/4f/7d/DM00039084.pdf/files/DM00039084.pdf/jcr:content/translations/en.DM00039084.pdf).