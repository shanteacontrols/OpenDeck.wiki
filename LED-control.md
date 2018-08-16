This section explains how the LEDs are controlled on OpenDeck boards. LEDs can be controlled using received MIDI messages or via connected components on board (local control).

- [MIDI In control](#midi-in-control)
- [Local control](#local-control)


### MIDI In control

There are several modes which can be used to control the LEDs via MIDI IN:

* Note + CC - In this mode, notes are used to control LED state/color and CC messages to control blink state.
* CC + note - In this mode, CC messages are used to control LED state/color and notes to control blink state.
* Program change - In this mode, Program change messages are used to control LED state/color. On RGB LEDs, color depends on MIDI program value. In this mode, LED activation value is ignored. Blink state setting isn't possible in this mode. 
* Note / S+B - In this mode, notes are used to control both LED state and blinking.
* CC / S+B - In this mode, CC messages are used to control both LED state and blinking.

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
| 0-15              | 0/disabled  |
| 16-31             | 250ms       |
| 32-47             | 375ms       |
| 48-63             | 500ms       |
| 64-79             | 625ms       |
| 80-95             | 750ms       |
| 96-111            | 875ms       |
| 112-127           | 1000ms      |

When notes or CC messages are used to control both LED state and blinking, the control values differ:

| Velocity/control value | Color   | Blink speed |
|------------------------|---------|-------------|
| 0-15                   | Off     | 0/disabled  |
| 16-17                  | Red     | 0/disabled  |
| 18-19                  | Red     | 250ms       |
| 20-21                  | Red     | 375ms       |
| 22-23                  | Red     | 500ms       |
| 24-25                  | Red     | 625ms       |
| 26-27                  | Red     | 750ms       |
| 28-29                  | Red     | 1000ms      |
| 30-31                  | Red     | 375ms       |
| 32-33                  | Red     | 250ms       |
| 34-35                  | Red     | 375ms       |
| 36-37                  | Red     | 375ms       |
| 38-39                  | Red     | 375ms       |
| 40-41                  | Red     | 250ms       |
| 42-43                  | Red     | 375ms       |
| 44-45                  | Red     | 375ms       |
| 46-47                  | Red     | 375ms       |
| 48-49                  | Red     | 250ms       |
| 50-51                  | Red     | 375ms       |
| 52-53                  | Red     | 375ms       |
| 54-55                  | Red     | 375ms       |
| 56-57                  | Red     | 375ms       |
| 58-59                  | Red     | 375ms       |
| 60-61                  | Red     | 375ms       |
| 62-63                  | Red     | 375ms       |
| 64-65                  | Red     | 375ms       |
| 66-67                  | Red     | 375ms       |
| 68-69                  | Red     | 375ms       |
| 70-71                  | Red     | 375ms       |
| 72-73                  | Red     | 375ms       |
| 74-75                  | Red     | 375ms       |
| 76-77                  | Red     | 375ms       |
| 78-79                  | Red     | 375ms       |
| 80-81                  | Red     | 375ms       |
| 82-83                  | Red     | 375ms       |
| 84-85                  | Red     | 375ms       |
| 86-87                  | Red     | 375ms       |
| 88-89                  | Red     | 375ms       |
| 90-91                  | Red     | 375ms       |
| 92-93                  | Red     | 375ms       |
| 94-95                  | Red     | 375ms       |
| 96-97                  | Red     | 375ms       |
| 98-99                  | Red     | 375ms       |
| 100-101                | Red     | 375ms       |
| 102-103                | Red     | 375ms       |
| 104-105                | Red     | 375ms       |
| 106-107                | Red     | 375ms       |
| 108-109                | Red     | 375ms       |
| 110-111                | Red     | 375ms       |
| 112-113                | Red     | 375ms       |
| 114-115                | Red     | 375ms       |
| 116-117                | Red     | 375ms       |
| 118-119                | Red     | 375ms       |
| 120-121                | Red     | 375ms       |
| 122-123                | Red     | 375ms       |
| 124-125                | Red     | 375ms       |
| 126-127                | Red     | 375ms       |

### Local control

There are several ways to control the LEDs locally:

* MIDI note
* CC
* Program change

When local LED control is enabled, LEDs are controlled with buttons and FSR sensors connected to the board instead of received MIDI events. When using FSR sensors, RGB LED color depends on pressure applied to FSR sensor.

Setting blink state isn't possible in any of listed modes. In Program change mode, LED activation value is ignored.