This section explains how the LEDs are controlled on OpenDeck boards. LEDs can be controlled using received MIDI messages or via connected components on board (local control).

- [MIDI In control](#midi-in-control)
- [Local control](#local-control)


### MIDI In control

There are several modes which can be used to control the LEDs via MIDI IN:

* Note + CC - In this mode, notes are used to control LED state/color and CC messages to control blink state.
* CC + note - In this mode, CC messages are used to control LED state/color and notes to control blink state.
* Program change - In this mode, Program change messages are used to control LED state/color. On RGB LEDs, color depends on MIDI program value. In this mode, LED activation value is ignored. Blink state setting isn't possible in this mode. 
* Note / S+B - In this mode, notes are used to control both LED state/color and blinking.
* CC / S+B - In this mode, CC messages are used to control both LED state/color and blinking.

If RGB LED is being controlled, its color depends on velocity, control value or MIDI program value (depending on configuration) as shown in table below:

| Velocity/control value/program range | Color   |
|--------------------------------------|---------|
| 0-15                                 | Off     |
| 16-31                                | Red     |
| 32-47                                | Green   |
| 48-63                                | Yellow  |
| 64-79                                | Blue    |
| 80-95                                | Magenta |
| 96-111                               | Cyan    |
| 112-127                              | White   |

To control the blinking, a CC or note message (depending on configuration) with same ID as LED activation ID must be sent to the board. Table below shows correlation with CC value/velocity and blink state/speed in Note + CC and CC + Note control modes:

| CC/velocity value | Blink speed |
|-------------------|-------------|
| 0-9               | 0/disabled  |
| 10-19             | 100ms       |
| 20-29             | 200ms       |
| 30-39             | 300ms       |
| 40-49             | 400ms       |
| 50-59             | 500ms       |
| 60-69             | 600ms       |
| 70-79             | 700ms       |
| 80-89             | 800ms       |
| 90-99             | 900ms       |
| 100-127           | 1000ms      |

When notes or CC messages are used to control both LED state/color and blinking, the control values differ:

| Velocity/control value | Color    | Blink speed |
|------------------------|----------|-------------|
| 0-15                   | Off      | 0/disabled  |
| 16                     | Red      | 0/disabled  |
| 17                     | Red      | 100ms       |
| 18                     | Red      | 200ms       |
| 19                     | Red      | 300ms       |
| 20                     | Red      | 400ms       |
| 21                     | Red      | 500ms       |
| 22                     | Red      | 600ms       |
| 23                     | Red      | 700ms       |
| 24                     | Red      | 800ms       |
| 25                     | Red      | 900ms       |
| 26                     | Red      | 1000ms      |
| 27-31                  | Red      | 0/disabled  |
| 32                     | Green    | 0/disabled  |
| 33                     | Green    | 100ms       |
| 34                     | Green    | 200ms       |
| 35                     | Green    | 300ms       |
| 36                     | Green    | 400ms       |
| 37                     | Green    | 500ms       |
| 38                     | Green    | 600ms       |
| 39                     | Green    | 700ms       |
| 40                     | Green    | 800ms       |
| 41                     | Green    | 900ms       |
| 42                     | Green    | 1000ms      |
| 43-47                  | Green    | 0/disabled  |
| 48                     | Yellow   | 0/disabled  |
| 49                     | Yellow   | 100ms       |
| 50                     | Yellow   | 200ms       |
| 51                     | Yellow   | 300ms       |
| 52                     | Yellow   | 400ms       |
| 53                     | Yellow   | 500ms       |
| 54                     | Yellow   | 600ms       |
| 55                     | Yellow   | 700ms       |
| 56                     | Yellow   | 800ms       |
| 57                     | Yellow   | 900ms       |
| 58                     | Yellow   | 1000ms      |
| 59-63                  | Yellow   | 0/disabled  |
| 64                     | Blue     | 0/disabled  |
| 65                     | Blue     | 100ms       |
| 66                     | Blue     | 200ms       |
| 67                     | Blue     | 300ms       |
| 68                     | Blue     | 400ms       |
| 69                     | Blue     | 500ms       |
| 70                     | Blue     | 600ms       |
| 71                     | Blue     | 700ms       |
| 72                     | Blue     | 800ms       |
| 73                     | Blue     | 900ms       |
| 74                     | Blue     | 1000ms      |
| 75-79                  | Blue     | 0/disabled  |
| 80                     | Magenta  | 0/disabled  |
| 81                     | Magenta  | 100ms       |
| 82                     | Magenta  | 200ms       |
| 83                     | Magenta  | 300ms       |
| 84                     | Magenta  | 400ms       |
| 85                     | Magenta  | 500ms       |
| 86                     | Magenta  | 600ms       |
| 87                     | Magenta  | 700ms       |
| 88                     | Magenta  | 800ms       |
| 89                     | Magenta  | 900ms       |
| 90                     | Magenta  | 1000ms      |
| 91-95                  | Magenta  | 0/disabled  |
| 96                     | Cyan     | 0/disabled  |
| 97                     | Cyan     | 100ms       |
| 98                     | Cyan     | 200ms       |
| 99                     | Cyan     | 300ms       |
| 100                    | Cyan     | 400ms       |
| 101                    | Cyan     | 500ms       |
| 102                    | Cyan     | 600ms       |
| 103                    | Cyan     | 700ms       |
| 104                    | Cyan     | 800ms       |
| 105                    | Cyan     | 900ms       |
| 106                    | Cyan     | 1000ms      |
| 107-111                | Cyan     | 0/disabled  |
| 112                    | White    | 0/disabled  |
| 113                    | White    | 100ms       |
| 114                    | White    | 200ms       |
| 115                    | White    | 300ms       |
| 116                    | White    | 400ms       |
| 117                    | White    | 500ms       |
| 118                    | White    | 600ms       |
| 119                    | White    | 700ms       |
| 120                    | White    | 800ms       |
| 121                    | White    | 900ms       |
| 122                    | White    | 1000ms      |
| 122-127                | White    | 0/disabled  |

### Local control

There are several ways to control the LEDs locally:

* Note / state only
* CC / state only
* Note - State + Blinking
* CC - State + Blinking
* Program change / state only

When local LED control is enabled, LEDs are controlled with buttons and FSR sensors connected to the board instead of received MIDI events. When using FSR sensors, RGB LED color depends on pressure applied to FSR sensor. Refer to the tables above for control values.

In Program change mode, LED activation value is ignored.