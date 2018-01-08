This section explains how the LEDs are controlled on OpenDeck boards. LEDs can be controlled using received MIDI messages or via connected components on board (local control). See [here](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#local-led-control) for info on configuring each mode.

- [State/color handling](#state-color-handling)
  * [Local control](#local-control)
  * [Using received note velocity and CC parameter (MIDI In control)](#using-received-note-velocity-and-cc-parameter--midi-in-control-)
- [LED blinking](#led-blinking)

## State/color handling

For both types of LED control, LED state depends on MIDI Note and velocity or CC number and control value. For single color LEDs, received velocity/control value is compared to configured velocity/control value for specific LED. If velocity/control value and received note/CC match, LED is turned on. Otherwise, LED is turned off. Single color and RGB LEDs have different handling of received velocity/control value. RGB LEDs use velocity/control value table below to determine which color should be active.

| Velocity/control value range | Color   |
|----------------|---------|
| 0-15           | Off     |
| 16-31          | Red     |
| 32-47          | Green   |
| 48-63          | Yellow  |
| 64-79          | Blue    |
| 80-95          | Magenta |
| 96-111         | Cyan    |
| 112-127        | White   |

### Local control

When local LED control is enabled, LEDs are controlled with buttons and FSR sensors connected to the board instead of received MIDI events. For single color LEDs their state depends on configured velocity (if notes are used) or control value (if CC messages are used) when using buttons. Using FSR it's harder to hit precise velocity needed to turn on single color LEDs. When using FSR sensors, RGB LED color depends on pressure applied to FSR sensor. 

### Using received note velocity and CC parameter (MIDI In control)

When LEDs aren't controlled locally, the board listens to incoming MIDI note events. If received MIDI note matches specified activation note, action then depends on received velocity. 

## LED blinking

LED blinking can only be activated when using MIDI In control. To control the blinking, a CC parameter with same number as activation note must be sent to the board. Table below shows correlation with CC value and blink state:

| CC value | Blink state |
|----------|-------------|
| 0        | Off         |
| 1-127    | On          |