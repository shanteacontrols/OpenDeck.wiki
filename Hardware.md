OpenDeck PCB has the following hardware:

* USB MIDI
* DIN MIDI (in/out)
* 64 inputs for buttons / 32 inputs for encoders
* 32 analogue inputs
* 48 outputs for single color LEDs / 16 RGB LEDs (RGB LED is actually three LEDs)

Board has only one connector for power: USB-B connector. Board can be used either via PC or as standalone MIDI board.

## Digital inputs

In total, board has 64 digital inputs which can be used to connect buttons or encoders. Those inputs use matrix circuit which utilities 8 rows and 8 columns.

![Input matrix schematic](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_input_matrix.png)

Only one column is active at the time, which means matrix uses row-scanning. It takes 500μs to scan entire matrix, so switching frequency is 2kHz. Fast scanning is used to read encoders connected to button matrix correctly and without skipping pulses. To avoid [ghosting problem](https://www.microsoft.com/appliedsciences/antighostingexplained.mspx) preset in input matrices, board has soldered diode across each input. All digital inputs on board use 2x8 pin headers labeled IH1-IH8. 

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_input_matrix_headers.png)

Note that row and column labels on PCB do not match the actual schematic, instead, they're labeled differently in order to simplify connections to the board. Difference is taken care of in software using [map](https://github.com/paradajz/OpenDeck/blob/master/src/Firmware/board/variant/v1.0.1/Map.h#L42).

## Digital outputs

Digital output section on board has total of 48 outputs. Those outputs can be used to connect single color or RGB LEDs. Note that RGB LED actually acts as 3 single color LEDs, so only 16 RGB LEDs can be connected at once. These outputs, like inputs, use matrix which utilities 8 rows and 8 columns. Just like in input matrix, only one column is active at the time so row-scanning is used. Column is switched every 1.5ms, which translates to about 83Hz switching frequency. Although only 8 LEDs can actually be on at the time, due to the phenomenon called peristence of vision, human eye cannot detect such rapid switching. Each row has connected resistor, so external resistors aren't required.

![Output matrix schematic](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_output_matrix.png)

Additional voltage regulator is used to power the output matrix. Regulator has rated voltage output of 4.5V and 250mA maximum current.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_leds_vr.png)

All digital outputs on board use 2x6 pin headers labeled OH1-OH8.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_output_matrix_headers.png)

Like in input matrix, columns and rows labeled on PCB don't match with actual schematic. Instead, they're labeled to simplify connections. Difference is also taken care of in software using [map](https://github.com/paradajz/OpenDeck/blob/master/src/Firmware/board/variant/v1.0.1/Map.h#L42).

## Analog inputs

In total, board supports maximum of 32 analog inputs. Most common use of those inputs is to connect potentiometers, however, FSR sensors are also supported. Each analog input can also be converted to digital input, so that button can be connected, increasing total number of possible button connections. Analog inputs are handled by two 16-input multiplexors.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog.png)

In order to stabilise analog values, voltage regulator is used to power multiplexors. Regulator has rated voltage output of 3.3V and 500mA current output.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog_vr.png)

All analog inputs on board use 2x8 and 1x8 pin headers labeled AH1-AH8.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/sch_analog_headers.png)

Note that actual schematic and labels on board don't match. Instead, like in input and output matrices, names are simply given to simplify connections. Difference is taken care of in software using [map](https://github.com/paradajz/OpenDeck/blob/master/src/Firmware/board/variant/v1.0.1/Map.h#L5).