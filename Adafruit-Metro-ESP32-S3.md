![](img/boards/metro_esp32s3.webp)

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

* OpenDeck target name: `metro_esp32s3`
* Power: USB C
* MCU: ESP32-S3
* MIDI: USB, DIN
* OSC: No
* Traffic indicators: 2
* Digital inputs: 12
* Basic outputs: 4 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 0
* Board docs: [Adafruit Metro ESP32-S3](https://learn.adafruit.com/adafruit-metro-esp32-s3)
* Buy links:
  * [Adafruit](https://www.adafruit.com/product/5500)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/metro_esp32s3.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | GPIO2  | GND  |
| 1        | GPIO3  | GND  |
| 2        | GPIO4  | GND  |
| 3        | GPIO5  | GND  |
| 4        | GPIO6  | GND  |
| 5        | GPIO7  | GND  |
| 6        | GPIO14 | GND  |
| 7        | GPIO15 | GND  |
| 8        | GPIO16 | GND  |
| 9        | GPIO17 | GND  |
| 10       | GPIO18 | GND  |
| 11       | GPIO9  | GND  |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | GPIO2  | GND  | GPIO3  |
| 1         | GPIO4  | GND  | GPIO5  |
| 2         | GPIO6  | GND  | GPIO7  |
| 3         | GPIO14 | GND  | GPIO15 |
| 4         | GPIO16 | GND  | GPIO17 |
| 5         | GPIO18 | GND  | GPIO9  |

### Potentiometers

Analog inputs are not enabled on this target.

### FSRs

Analog inputs are not enabled on this target.

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | GPIO8  | GND    |
| 1        | GPIO12 | GND    |
| 2        | GPIO10 | GND    |
| 3        | GPIO11 | GND    |

### LED strip

Connect DIN on the first pixel to **A5 / GPIO1**. Connect the strip ground to the board ground.

### Traffic indicators

| Indicator | LED |
|-----------|-----|
| USB input | GPIO13 |
| USB output | GPIO13 |
| DIN input | GPIO13 |
| DIN output | GPIO13 |

### I2C

Use the STEMMA QT connector for I2C.

| Signal | Pin |
|--------|-----|
| Vcc    | 3V  |
| GND    | GND |
| SDA    | GPIO47 |
| SCL    | GPIO48 |

### DIN MIDI

This board doesn't have DIN MIDI connectors, so they have to be added to the
board with the corresponding circuitry. Use this schematic:

![](img/sch_midi_3v.png)

| MIDI In | MIDI out |
|---------|----------|
| GPIO41  | GPIO40   |

### Touchscreen

| Screen | Pin |
|--------|-----|
| Vcc    | 5V  |
| GND    | GND |
| Rx     | GPIO40 |
| Tx     | GPIO41 |

### Bootloader switch

Hold OpenDeck switch 0 / `GPIO2` low while resetting or powering the board to
enter the OpenDeck bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/metro_esp32s3) and follow the instructions.

## Notes

DIN MIDI and touchscreen use the same UART pins on this board, so only one of
them can be enabled at a time.
