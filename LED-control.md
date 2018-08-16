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
| 16-17                  | Red      | 0/disabled  |
| 18-19                  | Red      | 250ms       |
| 20-21                  | Red      | 375ms       |
| 22-23                  | Red      | 500ms       |
| 24-25                  | Red      | 625ms       |
| 26-27                  | Red      | 750ms       |
| 28-29                  | Red      | 875ms       |
| 30-31                  | Red      | 1000ms      |
| 32-33                  | Green    | 0/disabled  |
| 34-35                  | Green    | 250ms       |
| 36-37                  | Green    | 375ms       |
| 38-39                  | Green    | 500ms       |
| 40-41                  | Green    | 625ms       |
| 42-43                  | Green    | 750ms       |
| 44-45                  | Green    | 875ms       |
| 46-47                  | Green    | 1000ms      |
| 48-49                  | Yellow   | 0/disabled  |
| 50-51                  | Yellow   | 250ms       |
| 52-53                  | Yellow   | 375ms       |
| 54-55                  | Yellow   | 500ms       |
| 56-57                  | Yellow   | 625ms       |
| 58-59                  | Yellow   | 750ms       |
| 60-61                  | Yellow   | 875ms       |
| 62-63                  | Yellow   | 1000ms      |
| 64-65                  | Blue     | 0/disabled  |
| 66-67                  | Blue     | 250ms       |
| 68-69                  | Blue     | 375ms       |
| 70-71                  | Blue     | 500ms       |
| 72-73                  | Blue     | 625ms       |
| 74-75                  | Blue     | 750ms       |
| 76-77                  | Blue     | 875ms       |
| 78-79                  | Blue     | 1000ms      |
| 80-81                  | Magenta  | 0/disabled  |
| 82-83                  | Magenta  | 250ms       |
| 84-85                  | Magenta  | 375ms       |
| 86-87                  | Magenta  | 500ms       |
| 88-89                  | Magenta  | 625ms       |
| 90-91                  | Magenta  | 750ms       |
| 92-93                  | Magenta  | 875ms       |
| 94-95                  | Magenta  | 1000ms      |
| 96-97                  | Cyan     | 0/disabled  |
| 98-99                  | Cyan     | 250ms       |
| 100-101                | Cyan     | 375ms       |
| 102-103                | Cyan     | 500ms       |
| 104-105                | Cyan     | 625ms       |
| 106-107                | Cyan     | 750ms       |
| 108-109                | Cyan     | 875ms       |
| 110-111                | Cyan     | 1000ms      |
| 112-113                | White    | 0/disabled  |
| 114-115                | White    | 250ms       |
| 116-117                | White    | 375ms       |
| 118-119                | White    | 500ms       |
| 120-121                | White    | 625ms       |
| 122-123                | White    | 750ms       |
| 124-125                | White    | 875ms       |
| 126-127                | White    | 1000ms      |

### Local control

There are several ways to control the LEDs locally:

* Note / state only
* CC / state only
* Note - State + Blinking
* CC - State + Blinking
* Program change / state only

When local LED control is enabled, LEDs are controlled with buttons and FSR sensors connected to the board instead of received MIDI events. When using FSR sensors, RGB LED color depends on pressure applied to FSR sensor. Refer to the tables above for control values.

In Program change mode, LED activation value is ignored.