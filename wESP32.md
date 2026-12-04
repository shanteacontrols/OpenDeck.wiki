![](img/boards/wesp32.webp)

- [Quick overview](#quick-overview)
- [Connections](#connections)
  * [Switches](#switches)
  * [Rotary encoders](#rotary-encoders)
  * [Potentiometers](#potentiometers)
  * [FSRs](#fsrs)
  * [PWM outputs](#pwm-outputs)
  * [LED strip](#led-strip)
  * [Traffic indicators](#traffic-indicators)
  * [I2C](#i2c)
  * [DIN MIDI](#din-midi)
  * [Touchscreen](#touchscreen)
  * [Bootloader switch](#bootloader-switch)
- [Flashing](#flashing)

## Quick overview

* OpenDeck target name: `wesp32`
* Power: Ethernet PoE or external power, depending on board setup
* MCU: ESP32
* MIDI: No
* OSC: Ethernet
* Traffic indicators: 0
* Digital inputs: 4
* Basic outputs: 1 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 0
* Board docs: [wESP32](https://wesp32.com/)
* Buy links:
  * [Mouser](https://hr.mouser.com/ProductDetail/Silicognition/CS-WESP-07?qs=jcD%2FCkGBYeNyMRlrT1KjZA%3D%3D)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/wesp32.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | GPIO23 | GND  |
| 1        | GPIO18 | GND  |
| 2        | GPIO13 | GND  |
| 3        | GPIO14 | GND  |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | GPIO23 | GND  | GPIO18 |
| 1         | GPIO13 | GND  | GPIO14 |

### Potentiometers

Analog inputs are not enabled on this target.

### FSRs

Analog inputs are not enabled on this target.

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | GPIO5  | GND     |

### LED strip

Connect DIN on the first pixel to **GPIO32** on **JP1 pin 7**. Connect the strip ground to the board ground.

### Traffic indicators

Traffic indicators are not enabled on this target.

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | 3V3 |
| GND    | GND |
| SDA    | GPIO15 |
| SCL    | GPIO4 |

### DIN MIDI

DIN MIDI is not enabled on this target.

### Touchscreen

Touchscreen support is not enabled on this target.

### Bootloader switch

Hold `GPIO33` low while resetting or powering the board to enter the OpenDeck
bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/wesp32) and follow the instructions.
