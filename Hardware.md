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

Only one column is active at the time, which means matrix uses row-scanning during that time. It takes 500μs to scan entire matrix, so switching frequency is 16kHz. Fast scanning is used to read encoders connected to button matrix correctly and without skipping pulses.