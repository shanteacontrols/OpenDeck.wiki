LEDs connected to OpenDeck boards can be controlled in two ways:

1) Using received note velocity and CC parameter (MIDI In control)

2) Local control

See [here](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#local-led-control) for info on configuring each mode.

When LEDs aren't controlled locally, the board listens to incoming MIDI note events. If received MIDI note matches specified activation note, action then depends on received velocity. Single color and RGB LEDs have different handling of received velocity. For single color LEDs, received velocity is compared to configured velocity for specific LED. If velocity and note match, LED is turned on. Otherwise, LED is turned off. RGB LEDs use velocity table to determine which color should be active. Table below shows correlation of velocity and LED state/color:

| Velocity range | Color   |
|----------------|---------|
| 0-15           | Off     |
| 16-31          | Red     |
| 32-47          | Green   |
| 48-63          | Yellow  |
| 64-79          | Blue    |
| 80-95          | Magenta |
| 96-111         | Cyan    |
| 112-127        | White   |

## LED blinking

LED blinking can only be activated when using MIDI In control. To control the blinking, a CC parameter with same number as activation note must be sent to the board. Table below shows correlation with CC value and blink state:

| CC value | Blink state |
|----------|-------------|
| 0        | Off         |
| 1-127    | On          |

## Local control

When local LED control is enabled, LEDs are controlled with buttons and FSR sensors connected to the board instead of received MIDI events. When using FSR sensors and local LED control, RGB color depends on pressure applied to FSR sensor.