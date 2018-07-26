This section explains how the LEDs are controlled on OpenDeck boards. LEDs can be controlled using received MIDI messages or via connected components on board (local control).

- [MIDI In control](#midi-in-control)
- [Local control](#local-control)


### MIDI In control

There are several modes which can be used to control the LEDs via MIDI IN:

* MIDI note + CC - In this mode, MIDI notes are used to control LED state and CC messages to control blink state
* CC + MIDI note - In this mode, CC messages are used to control LED state and MIDI notes to control blink state
* Program change - In this mode, Program change messages are used to control LED state. Blink state setting and RGB LED control isn't possible in this mode. In this mode, LED activation value is ignored.

To control the blinking, a CC or note message (depending on configuration) with same ID as LED activation ID must be sent to the board. Table below shows correlation with CC value/velocity and blink state:

| CC/velocity value | Blink state |
|-------------------|-------------|
| 0                 | Off         |
| 1-127             | On          |

If RGB LED is being controlled, its color depends on velocity or control value (depending on configuration) as shown in table below:

| Velocity/control value range | Color   |
|------------------------------|---------|
| 0-15                         | Off     |
| 16-31                        | Red     |
| 32-47                        | Green   |
| 48-63                        | Yellow  |
| 64-79                        | Blue    |
| 80-95                        | Magenta |
| 96-111                       | Cyan    |
| 112-127                      | White   |

RGB LED control using Program Change messages isn't possible at the moment - only single color can be set (depending on activation ID which is also used as activation velocity/control value).

### Local control

There are several ways to control the LEDs locally:

* MIDI note
* CC
* Program change

When local LED control is enabled, LEDs are controlled with buttons and FSR sensors connected to the board instead of received MIDI events. When using FSR sensors, RGB LED color depends on pressure applied to FSR sensor.

Setting blink state isn't possible in any of listed modes. RGB LED control using Program Change messages isn't possible at the moment - only single color can be set (depending on activation ID which is also used as activation velocity/control value). In Program change mode, LED activation value is ignored.