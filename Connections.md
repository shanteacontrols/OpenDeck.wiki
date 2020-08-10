This section will explain how to connect various components to OpenDeck-compatible boards.

- [Buttons](#buttons)
  * [Official OpenDeck board](#official-opendeck-board)
  * [Arduino Uno](#arduino-uno)
  * [Arduino Pro Micro](#arduino-pro-micro)
  * [Arduino Leonardo](#arduino-leonardo)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560)
  * [Teensy++ 2.0](#teensy---20)
  * [STM32F4DISCOVERY](#stm32f4discovery)
- [Rotary encoders](#rotary-encoders)
  * [Official OpenDeck board](#official-opendeck-board-1)
  * [Arduino Uno](#arduino-uno-1)
  * [Arduino Pro Micro](#arduino-pro-micro-1)
  * [Arduino Leonardo](#arduino-leonardo-1)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560-1)
  * [Teensy++ 2.0](#teensy---20-1)
  * [STM32F4DISCOVERY](#stm32f4discovery-1)
- [Potentiometers](#potentiometers)
  * [Official OpenDeck board](#official-opendeck-board-2)
  * [Arduino Uno](#arduino-uno-2)
  * [Arduino Pro Micro](#arduino-pro-micro-2)
  * [Arduino Leonardo](#arduino-leonardo-2)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560-2)
  * [Teensy++ 2.0](#teensy---20-2)
  * [STM32F4DISCOVERY](#stm32f4discovery-2)
- [FSRs](#fsrs)
  * [Official OpenDeck board](#official-opendeck-board-3)
  * [Arduino Uno](#arduino-uno-3)
  * [Arduino Pro Micro](#arduino-pro-micro-3)
  * [Arduino Leonardo](#arduino-leonardo-3)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560-3)
  * [Teensy++ 2.0](#teensy---20-3)
  * [STM32F4DISCOVERY](#stm32f4discovery-3)
- [Single-color LEDs](#single-color-leds)
  * [Official OpenDeck board](#official-opendeck-board-4)
  * [Arduino Uno](#arduino-uno-4)
  * [Arduino Pro Micro](#arduino-pro-micro-4)
  * [Arduino Leonardo](#arduino-leonardo-4)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560-4)
  * [Teensy++ 2.0](#teensy---20-4)
  * [STM32F4DISCOVERY](#stm32f4discovery-4)
- [RGB LEDs](#rgb-leds)
  * [Official OpenDeck board](#official-opendeck-board-5)
  * [Arduino Uno](#arduino-uno-5)
  * [Arduino Pro Micro](#arduino-pro-micro-5)
  * [Arduino Leonardo](#arduino-leonardo-5)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560-5)
  * [Teensy++ 2.0](#teensy---20-5)
  * [STM32F4DISCOVERY](#stm32f4discovery-5)
- [Displays](#displays)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560-6)
  * [Teensy++ 2.0](#teensy---20-6)
  * [STM32F4DISCOVERY](#stm32f4discovery-6)
- [DIN MIDI](#din-midi)
  * [Official OpenDeck board](#official-opendeck-board-6)
  * [Arduino Uno](#arduino-uno-6)
  * [Arduino Pro Micro](#arduino-pro-micro-6)
  * [Arduino Leonardo](#arduino-leonardo-6)
  * [Arduino Mega2560 / Meduino Mega2560](#arduino-mega2560--meduino-mega2560-7)
  * [Teensy++ 2.0](#teensy---20-7)
  * [STM32F4DISCOVERY](#stm32f4discovery-7)

## Buttons

Button is a very simple device which has only two states: on or off. Two of the most common types of switches are momentary and sliding. Momentary is in "on" state while button is pressed. Upon release, state becomes "off". Sliding or "latching" will stay in same state until it's pressed or moved again. Note that momentary buttons [can be configured](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#type) to act as latching ones in software.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/tactile_switch.png)

Momentary switches usually have two or four pins. In four-pin configuration, two pins close to each other are actually duplicates, so there are really only two pins. When connecting, use any two pins from opposite sides. Note that button pins are interchangeable and can be connected in any order.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/slide_switch.jpg)

Slide switches usually have 3 pins. Only two pins should be connected: middle and any pin from edge. Depending on which border pin is connected, button will have different state when in left or right position.

### Official OpenDeck board

Buttons are connected to pin headers marked IH1-IH8 on board. Table below displays pins on which buttons should be connected on OpenDeck board. 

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

Additional buttons can be connected to analog inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Analog inputs are marked AH1-AH8 on board. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable). Button pin not connected to positive voltage should be connected to GND via 10k resistor to avoid jumping of values.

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

### Arduino Uno

Table below displays pins on which buttons should be connected.

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | 2     | GND   | 
| 1        | 3     | GND   | 
| 2        | 4     | GND   | 
| 3        | 5     | GND   | 
| 4        | 6     | GND   | 
| 5        | 7     | GND   | 

Additional buttons can be connected to analog inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable). Button pin not connected to positive voltage should be connected to GND via 10k resistor to avoid jumping of values.

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 6        | A0    | GND with 10k resistor | 5V    | 
| 7        | A1    | GND with 10k resistor | 5V    | 
| 8        | A2    | GND with 10k resistor | 5V    | 
| 9        | A3    | GND with 10k resistor | 5V    | 
| 10       | A4    | GND with 10k resistor | 5V    | 
| 11       | A5    | GND with 10k resistor | 5V    | 

### Arduino Pro Micro

Table below displays pins on which buttons should be connected.

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | 2     | GND   | 
| 1        | 3     | GND   | 
| 2        | 4     | GND   | 
| 3        | 5     | GND   | 
| 4        | 6     | GND   | 
| 5        | 7     | GND   | 

Additional buttons can be connected to analog inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable). Button pin not connected to positive voltage should be connected to GND via 10k resistor to avoid jumping of values.

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 6        | A0    | GND with 10k resistor | 5V    | 
| 7        | A1    | GND with 10k resistor | 5V    | 
| 8        | A2    | GND with 10k resistor | 5V    | 
| 9        | A3    | GND with 10k resistor | 5V    | 

### Arduino Leonardo

Table below displays pins on which buttons should be connected.

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | 2     | GND   | 
| 1        | 3     | GND   | 
| 2        | 4     | GND   | 
| 3        | 5     | GND   | 
| 4        | 6     | GND   | 
| 5        | 7     | GND   | 
| 6        | SCK   | GND   | 
| 7        | MISO  | GND   | 

Additional buttons can be connected to analog inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable). Button pin not connected to positive voltage should be connected to GND via 10k resistor to avoid jumping of values.

| Button # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 8        | A0    | GND with 10k resistor | 5V    | 
| 9        | A1    | GND with 10k resistor | 5V    | 
| 10       | A2    | GND with 10k resistor | 5V    | 
| 11       | A3    | GND with 10k resistor | 5V    | 
| 12       | A4    | GND with 10k resistor | 5V    | 
| 13       | A5    | GND with 10k resistor | 5V    | 

### Arduino Mega2560 / Meduino Mega2560

Table below displays pins on which buttons should be connected.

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

Additional buttons can be connected to analog inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable). Button pin not connected to positive voltage should be connected to GND via 10k resistor to avoid jumping of values.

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

Table below displays pins on which buttons should be connected.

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

Additional buttons can be connected to analog inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable). Button pin not connected to positive voltage should be connected to GND via 10k resistor to avoid jumping of values.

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

Table below displays pins on which buttons should be connected.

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

Additional buttons can be connected to analog inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable). Button pin not connected to positive voltage should be connected to GND via 10k resistor to avoid jumping of values.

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

## Rotary encoders

Rotary encoder is a device which converts motion into a certain code (usually [Gray code](https://en.wikipedia.org/wiki/Gray_code)). Rotary encoder outputs two signals, called A and B. Those signals are 90 degree out of phase. This is called [quadrature signal](http://www.robotoid.com/appnotes/images/quad-encoding-waveform.png). Basically, encoder acts like two buttons with rapid state-switching, so in order to connect encoders on OpenDeck boards, digital inputs are used. Note that encoders, unlike buttons, cannot be connected to analog inputs. Encoder also must be [enabled using software](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#enable-or-disable). Two inputs are needed to connect single encoder. Rotary encoder has three pins: A and B (left and right or 1 and 3) and ground connection in the middle (pin 2). Note that pins 1 and 3 can be reversed - the only thing that changes in that case is the direction of the encoder. 

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/rotary_encoder.jpg)

### Official OpenDeck board

Table below shows pins on which encoders should be connected. Encoders are connected to same pin headers as buttons (IH1-IH8).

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

### Arduino Uno

Table below shows pins on which encoders should be connected. 

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | 2     | GND   | 3     | 
| 1         | 4     | GND   | 5     | 
| 2         | 6     | GND   | 7     | 

### Arduino Pro Micro

Table below shows pins on which encoders should be connected. 

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | 2     | GND   | 3     | 
| 1         | 4     | GND   | 5     | 
| 2         | 6     | GND   | 7     | 

### Arduino Leonardo

Table below shows pins on which encoders should be connected. 

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | 2     | GND   | 3     | 
| 1         | 4     | GND   | 5     | 
| 2         | 6     | GND   | 7     | 

### Arduino Mega2560 / Meduino Mega2560

Table below shows pins on which encoders should be connected. 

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

Table below shows pins on which encoders should be connected. 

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

Table below shows pins on which encoders should be connected. 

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

## Potentiometers

Potentiometer is a variable resistor. Depending on its position, resistance across potentiometer terminals changes which forms voltage divider. Two of the most common potentiometer types are rotary and sliding potentiometer.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/rotary_potentiometer.jpg)

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/slide_potentiometer.jpg)

Potentiometer has three pins. On rotary potentiometers, left and right pin need to be connected to positive voltage source and ground. Those connections can be reversed, but potentiometer will change direction in that case. Middle pin is the signal. On sliding and other kinds of potentiometers, refer to datasheet to find the pinout. Recommended resistance for potentiometers on OpenDeck boards is 10k.

### Official OpenDeck board

Table below shows pins on which potentiometers should be connected.

Note: Official OpenDeck board supports 32 analog connections, however, only 16 3v3/GND connections are available on the analog section on the board. This is on purpose - daisy-chained 3v3/GND connections should be used on two or more (above 8 isn't recommended) analog components to reduce the length of wires in analog wiring. More wires/longer wires can easily result in increased signal noise level which is manifested as erratic analog readouts.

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

### Arduino Uno

Table below shows pins on which potentiometers should be connected.

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 5V    | A0    | GND   | 
| 1               | 5V    | A1    | GND   | 
| 2               | 5V    | A2    | GND   | 
| 3               | 5V    | A3    | GND   | 
| 4               | 5V    | A4    | GND   | 
| 5               | 5V    | A5    | GND   | 

### Arduino Pro Micro

Table below shows pins on which potentiometers should be connected.

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 5V    | A0    | GND   | 
| 1               | 5V    | A1    | GND   | 
| 2               | 5V    | A2    | GND   | 
| 3               | 5V    | A3    | GND   | 

### Arduino Leonardo

Table below shows pins on which potentiometers should be connected.

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 5V    | A0    | GND   | 
| 1               | 5V    | A1    | GND   | 
| 2               | 5V    | A2    | GND   | 
| 3               | 5V    | A3    | GND   | 
| 4               | 5V    | A4    | GND   | 
| 5               | 5V    | A5    | GND   | 

### Arduino Mega2560 / Meduino Mega2560

Table below shows pins on which potentiometers should be connected.
 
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

Table below shows pins on which potentiometers should be connected.
 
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

Table below shows pins on which potentiometers should be connected.
 
| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | PA1   | GND   | 
| 1               | 3V    | PA2   | GND   | 
| 2               | 3V    | PA3   | GND   | 
| 3               | 3V    | PB0   | GND   | 
| 4               | 3V    | PB1   | GND   | 
| 5               | 3V    | PC1   | GND   | 
| 6               | 3V    | PC2   | GND   | 
| 7               | 3V    | PC4   | GND   | 

## FSRs

FSR stands for Force Sensitive Resistor. It is a special kind of resistor which changes resistance when force or pressure is applied to it.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/fsr.jpg)

While FSR can be used as standard potentiometer, it is recommended to set analog input on which FSR is connected to [FSR type](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#fsr). In that case, FSR will act as a button, with velocity being initial pressure on FSR.
FSR requires 1k resistor connected between ground and signal pin. While not necessary, it is also recommended to connect external 10nF capacitor between FSR signal and ground for increased stability.

### Official OpenDeck board

Table below shows pins on which FSRs should be connected.

| FSR # | Pin 1       | Pin 2  | Pin 2                        | 
|-------|-------------|--------|------------------------------| 
| 1     | AH2/AH4 3v3 | AH1-1  | AH2/AH4 GND with 1k resistor | 
| 2     | AH2/AH4 3v3 | AH1-2  | AH2/AH4 GND with 1k resistor | 
| 3     | AH2/AH4 3v3 | AH1-3  | AH2/AH4 GND with 1k resistor | 
| 4     | AH2/AH4 3v3 | AH1-4  | AH2/AH4 GND with 1k resistor | 
| 5     | AH2/AH4 3v3 | AH1-5  | AH2/AH4 GND with 1k resistor | 
| 6     | AH2/AH4 3v3 | AH1-6  | AH2/AH4 GND with 1k resistor | 
| 7     | AH2/AH4 3v3 | AH1-7  | AH2/AH4 GND with 1k resistor | 
| 8     | AH2/AH4 3v3 | AH1-8  | AH2/AH4 GND with 1k resistor | 
| 9     | AH2/AH4 3v3 | AH1-9  | AH2/AH4 GND with 1k resistor | 
| 10    | AH2/AH4 3v3 | AH1-10 | AH2/AH4 GND with 1k resistor | 
| 11    | AH2/AH4 3v3 | AH1-11 | AH2/AH4 GND with 1k resistor | 
| 12    | AH2/AH4 3v3 | AH1-12 | AH2/AH4 GND with 1k resistor | 
| 13    | AH2/AH4 3v3 | AH1-13 | AH2/AH4 GND with 1k resistor | 
| 14    | AH2/AH4 3v3 | AH1-14 | AH2/AH4 GND with 1k resistor | 
| 15    | AH2/AH4 3v3 | AH1-15 | AH2/AH4 GND with 1k resistor | 
| 16    | AH2/AH4 3v3 | AH1-16 | AH2/AH4 GND with 1k resistor | 
| 17    | AH2/AH4 3v3 | AH3-17 | AH2/AH4 GND with 1k resistor | 
| 18    | AH2/AH4 3v3 | AH3-18 | AH2/AH4 GND with 1k resistor | 
| 19    | AH2/AH4 3v3 | AH3-19 | AH2/AH4 GND with 1k resistor | 
| 20    | AH2/AH4 3v3 | AH3-20 | AH2/AH4 GND with 1k resistor | 
| 21    | AH2/AH4 3v3 | AH3-21 | AH2/AH4 GND with 1k resistor | 
| 22    | AH2/AH4 3v3 | AH3-22 | AH2/AH4 GND with 1k resistor | 
| 23    | AH2/AH4 3v3 | AH3-23 | AH2/AH4 GND with 1k resistor | 
| 24    | AH2/AH4 3v3 | AH3-24 | AH2/AH4 GND with 1k resistor | 
| 25    | AH2/AH4 3v3 | AH3-25 | AH2/AH4 GND with 1k resistor | 
| 26    | AH2/AH4 3v3 | AH3-26 | AH2/AH4 GND with 1k resistor | 
| 27    | AH2/AH4 3v3 | AH3-27 | AH2/AH4 GND with 1k resistor | 
| 28    | AH2/AH4 3v3 | AH3-28 | AH2/AH4 GND with 1k resistor | 
| 29    | AH2/AH4 3v3 | AH3-29 | AH2/AH4 GND with 1k resistor | 
| 30    | AH2/AH4 3v3 | AH3-30 | AH2/AH4 GND with 1k resistor | 
| 31    | AH2/AH4 3v3 | AH3-31 | AH2/AH4 GND with 1k resistor | 
| 32    | AH2/AH4 3v3 | AH3-32 | AH2/AH4 GND with 1k resistor | 

### Arduino Uno

Table below shows pins on which FSRs should be connected.

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 1     | 5V    | A0   | GND with 1k resistor | 
| 2     | 5V    | A1   | GND with 1k resistor | 
| 3     | 5V    | A2   | GND with 1k resistor | 
| 4     | 5V    | A3   | GND with 1k resistor |
| 5     | 5V    | A4   | GND with 1k resistor | 
| 6     | 5V    | A5   | GND with 1k resistor |

### Arduino Pro Micro

Table below shows pins on which FSRs should be connected.

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 1     | 5V    | A0   | GND with 1k resistor | 
| 2     | 5V    | A1   | GND with 1k resistor | 
| 3     | 5V    | A2   | GND with 1k resistor | 
| 4     | 5V    | A3   | GND with 1k resistor |

### Arduino Leonardo

Table below shows pins on which FSRs should be connected.

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 1     | 5V    | A0   | GND with 1k resistor | 
| 2     | 5V    | A1   | GND with 1k resistor | 
| 3     | 5V    | A2   | GND with 1k resistor | 
| 4     | 5V    | A3   | GND with 1k resistor |
| 5     | 5V    | A4   | GND with 1k resistor | 
| 6     | 5V    | A5   | GND with 1k resistor |

### Arduino Mega2560 / Meduino Mega2560

Table below shows pins on which FSRs should be connected.

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 1     | 5V    | A0   | GND with 1k resistor | 
| 2     | 5V    | A1   | GND with 1k resistor | 
| 3     | 5V    | A2   | GND with 1k resistor | 
| 4     | 5V    | A3   | GND with 1k resistor | 
| 5     | 5V    | A4   | GND with 1k resistor | 
| 6     | 5V    | A5   | GND with 1k resistor | 
| 7     | 5V    | A6   | GND with 1k resistor | 
| 8     | 5V    | A7   | GND with 1k resistor | 
| 9     | 5V    | A8   | GND with 1k resistor | 
| 10    | 5V    | A9   | GND with 1k resistor | 
| 11    | 5V    | A10  | GND with 1k resistor | 
| 12    | 5V    | A11  | GND with 1k resistor | 
| 13    | 5V    | A12  | GND with 1k resistor | 
| 14    | 5V    | A13  | GND with 1k resistor | 
| 15    | 5V    | A14  | GND with 1k resistor | 
| 16    | 5V    | A15  | GND with 1k resistor | 

### Teensy++ 2.0

Table below shows pins on which FSRs should be connected.

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 1     | 5V    | F0   | GND with 1k resistor | 
| 2     | 5V    | F1   | GND with 1k resistor | 
| 3     | 5V    | F2   | GND with 1k resistor | 
| 4     | 5V    | F3   | GND with 1k resistor | 
| 5     | 5V    | F4   | GND with 1k resistor | 
| 6     | 5V    | F5   | GND with 1k resistor | 
| 7     | 5V    | F6   | GND with 1k resistor | 
| 8     | 5V    | F7   | GND with 1k resistor | 

### STM32F4DISCOVERY

Table below shows pins on which FSRs should be connected.

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 1     | 3V    | PA1  | GND with 1k resistor | 
| 2     | 3V    | PA2  | GND with 1k resistor | 
| 3     | 3V    | PA3  | GND with 1k resistor | 
| 4     | 3V    | PB0  | GND with 1k resistor | 
| 5     | 3V    | PB1  | GND with 1k resistor | 
| 6     | 3V    | PC1  | GND with 1k resistor | 
| 7     | 3V    | PC2  | GND with 1k resistor | 
| 8     | 3V    | PC4  | GND with 1k resistor | 

## Single-color LEDs

Single-color LED is a simple component which emits light when voltage is applied through anode and cathode.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/led.jpg)

Anode is usually longer of the two LED pins and cathode is shorter leg. All LED colors are supported.

### Official OpenDeck board

Table below shows pins on which LEDs should be connected.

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

### Arduino Uno

Table below shows pins on which LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | 8     | GND     | 
| 1     | 9     | GND     | 
| 2     | 10    | GND     | 
| 3     | 11    | GND     | 
| 4     | 12    | GND     | 
| 5     | 13    | GND     | 

### Arduino Pro Micro

Table below shows pins on which LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | 8     | GND     | 
| 1     | 9     | GND     | 
| 2     | 10    | GND     | 
| 3     | 16    | GND     | 
| 4     | 14    | GND     | 
| 5     | 15    | GND     | 

### Arduino Leonardo

Table below shows pins on which LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | 8     | GND     | 
| 1     | 9     | GND     | 
| 2     | 10    | GND     | 
| 3     | 11    | GND     | 
| 4     | 12    | GND     | 
| 5     | 13    | GND     | 

### Arduino Mega2560 / Meduino Mega2560

Table below shows pins on which LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | 17    | GND     | 
| 1     | 16    | GND     | 
| 2     | 15    | GND     | 
| 3     | 14    | GND     | 
| 4     | 2     | GND     | 
| 5     | 3     | GND     | 
| 6     | 4     | GND     | 
| 7     | 5     | GND     | 
| 8     | 6     | GND     | 
| 9     | 7     | GND     | 
| 10    | 8     | GND     | 
| 11    | 9     | GND     | 
| 12    | 10    | GND     | 
| 13    | 11    | GND     | 
| 14    | 12    | GND     | 
| 15    | 13    | GND     | 

### Teensy++ 2.0

Table below shows pins on which LEDs should be connected.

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

Table below shows pins on which LEDs should be connected.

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

## RGB LEDs

RGB LED is a combination of three LEDs. Different combinations of three colors are used to produce a new color. In order to use RGB LED, it must first be [enabled using software](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#rgb-enable-or-disable). Note that RGB LEDs come in two configurations: one is common cathode and other is common anode. OpenDeck board supports only common cathode LEDs. In common cathode configuration, the longest LED pin connects to ground, while other three connect to positive voltage source. 

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/rgb_led.jpg)

RGB LEDs have four pins.

### Official OpenDeck board

Table below shows pins on which RGB LEDs should be connected.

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

### Arduino Uno

Table below shows pins on which RGB LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | 8           | 9             | 10           | GND     | 
| 1          | 11          | 12            | 13           | GND     |

### Arduino Pro Micro

Table below shows pins on which RGB LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | 8           | 9             | 10           | GND     | 
| 1          | 16          | 14            | 15           | GND     |  


### Arduino Leonardo

Table below shows pins on which RGB LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | 8           | 9             | 10           | GND     | 
| 1          | 11          | 12            | 13           | GND     |

### Arduino Mega2560 / Meduino Mega2560

Table below shows pins on which RGB LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | 17          | 16            | 15           | GND     | 
| 1          | 14          | 2             | 3            | GND     | 
| 2          | 4           | 5             | 6            | GND     | 
| 3          | 7           | 8             | 9            | GND     | 
| 4          | 10          | 11            | 12           | GND     | 

### Teensy++ 2.0

Table below shows pins on which RGB LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | B7          | D4            | D5           | GND     | 
| 1          | D6          | D7            | E0           | GND     | 
| 2          | E1          | C0            | C1           | GND     | 
| 3          | C2          | C3            | C1           | GND     | 
| 4          | C5          | C6            | C7           | GND     | 

### STM32F4DISCOVERY

Table below shows pins on which RGB LEDs should be connected.

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | PE6         | PE4           | PE2          | GND     | 
| 1          | PE0         | PB8           | PB4          | GND     | 
| 2          | PD7         | PD3           | PD1          | GND     | 
| 3          | PC13        | PE5           | PB7          | GND     | 
| 4          | PB5         | PD6           | PD2          | GND     | 

## Displays

OpenDeck firmware currently supports the following OLED displays via I2C interface (SPI isn't supported):

* SSD1306, 128x64px

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/display_ssd1306_128x64.jpg)

* SSD1306, 128x32px

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/display_ssd1306_128x32.jpg)

This support is limited to the following boards:

* Arduino Mega 2560
* Teensy++ 2.0 only
* STM32F4DISCOVERY

Note that only one display can be connected at the time.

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

## DIN MIDI

### Official OpenDeck board

Board contains two DIN MIDI connectors labeled input and output. 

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