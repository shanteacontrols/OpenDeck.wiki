![](img/boards/olimex_esp32_poe.webp)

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
- [Notes](#notes)

## Quick overview

* OpenDeck target name: `olimex_esp32_poe`
* Power: Ethernet PoE or external power, depending on board setup
* MCU: ESP32
* MIDI: No
* OSC: Ethernet
* Traffic indicators: 0
* Digital inputs: 3
* Basic outputs: 1 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 0
* Board docs: [Olimex ESP32-POE](https://github.com/OLIMEX/ESP32-POE/blob/master/DOCUMENTS/ESP32-POE-user-manual.pdf)
* Buy links:
  * [Olimex](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/open-source-hardware)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/olimex_esp32_poe.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | GPIO14 | GND  |
| 1        | GPIO4  | GND  |
| 2        | GPIO15 | GND  |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | GPIO14 | GND  | GPIO4 |

### Potentiometers

Analog inputs are not enabled on this target.

### FSRs

Analog inputs are not enabled on this target.

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | GPIO33 | GND     |

### LED strip

Connect DIN on the first pixel to **GPIO32** on **EXT2 pin 6**. Connect the strip ground to the board ground.

### Traffic indicators

Traffic indicators are not enabled on this target.

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | 3V3 |
| GND    | GND |
| SDA    | GPIO13 |
| SCL    | GPIO16 |

### DIN MIDI

DIN MIDI is not enabled on this target.

### Touchscreen

Touchscreen support is not enabled on this target.

### Bootloader switch

Hold OpenDeck switch 0 / `GPIO14` low while resetting or powering the board to
enter the OpenDeck bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/olimex_esp32_poe) and follow the instructions.

## Notes

This target is intended for the WROOM-based ESP32-POE-ISO variant.
