This section explains how the LEDs are controlled on OpenDeck boards. LEDs can be controlled using received MIDI messages or via connected components on board (local control).

- [MIDI In control](#midi-in-control)
- [Local control](#local-control)


### MIDI In control

There are several modes which can be used to control the LEDs via MIDI IN:

* MIDI note + CC - In this mode, MIDI notes are used to control LED state/color and CC messages to control blink state
* CC + MIDI note - In this mode, CC messages are used to control LED state/color and MIDI notes to control blink state
* Program change - In this mode, Program change messages are used to control LED state/color. On RGB LEDs, color depends on MIDI program value. In this mode, LED activation value is ignored. Blink state setting isn't possible in this mode. 

To control the blinking, a CC or note message (depending on configuration) with same ID as LED activation ID must be sent to the board. Table below shows correlation with CC value/velocity and blink state/speed:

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


### Local control

There are several ways to control the LEDs locally:

* MIDI note
* CC
* Program change

When local LED control is enabled, LEDs are controlled with buttons and FSR sensors connected to the board instead of received MIDI events. When using FSR sensors, RGB LED color depends on pressure applied to FSR sensor.

Setting blink state isn't possible in any of listed modes. In Program change mode, LED activation value is ignored.