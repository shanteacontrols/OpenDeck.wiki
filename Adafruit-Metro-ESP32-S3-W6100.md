![](img/boards/metro_esp32s3_w6100.webp)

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

* OpenDeck target name: `metro_esp32s3_w6100`
* Power: USB C
* MCU: ESP32-S3
* MIDI: USB
* OSC: Ethernet
* Traffic indicators: 0
* Digital inputs: 9
* Basic outputs: 3 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 0
* Board docs: [Adafruit Metro ESP32-S3](https://learn.adafruit.com/adafruit-metro-esp32-s3)
* Buy links:
  * [Adafruit](https://www.adafruit.com/product/5500)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/metro_esp32s3_w6100.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | GPIO41 | GND  |
| 1        | GPIO40 | GND  |
| 2        | GPIO3  | GND  |
| 3        | GPIO6  | GND  |
| 4        | GPIO7  | GND  |
| 5        | GPIO14 | GND  |
| 6        | GPIO15 | GND  |
| 7        | GPIO16 | GND  |
| 8        | GPIO18 | GND  |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | GPIO41 | GND  | GPIO40 |
| 1         | GPIO3  | GND  | GPIO6  |
| 2         | GPIO7  | GND  | GPIO14 |
| 3         | GPIO15 | GND  | GPIO16 |

### Potentiometers

Analog inputs are not enabled on this target.

### FSRs

Analog inputs are not enabled on this target.

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | GPIO8  | GND    |
| 1        | GPIO9  | GND    |
| 2        | GPIO17 | GND    |

### LED strip

Connect DIN on the first pixel to **A5 / GPIO1**. Connect the strip ground to the board ground.

### Traffic indicators

Traffic indicators are not enabled on this target.

### I2C

Use the STEMMA QT connector for I2C.

| Signal | Pin |
|--------|-----|
| Vcc    | 3V  |
| GND    | GND |
| SDA    | GPIO47 |
| SCL    | GPIO48 |

### DIN MIDI

DIN MIDI is not enabled on this target.

### Touchscreen

Touchscreen support is not enabled on this target.

### Bootloader switch

Hold `GPIO5` low while resetting or powering the board to enter the OpenDeck
bootloader. This pin is reserved for bootloader recovery and is not used as an
OpenDeck switch input.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/metro_esp32s3_w6100) and follow the instructions.

## Notes

The W6100 Ethernet Shield does not route the W6100 `INT_N` signal to an Arduino
header pin. OpenDeck uses Zephyr's W6100 Ethernet driver, which requires this
interrupt for receiving packets.

Add a wire from the `INT_N` side of `R20` to `GPIO2`.

![](img/w6100_jumper.png)
