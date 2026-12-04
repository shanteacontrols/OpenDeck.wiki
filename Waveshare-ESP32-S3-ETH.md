![](img/boards/ws_esp32_s3_eth.webp)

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

* OpenDeck target name: `ws_esp32_s3_eth`
* Power: USB C or external power, depending on board setup
* MCU: ESP32-S3
* MIDI: USB
* OSC: Ethernet
* Traffic indicators: 0
* Digital inputs: 4
* Basic outputs: 4 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 0
* Board docs: [Waveshare ESP32-S3-ETH](https://www.waveshare.com/wiki/ESP32-S3-ETH)
* Buy links:
  * [Waveshare](https://www.waveshare.com/esp32-s3-eth.htm)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/ws_esp32_s3_eth.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | GPIO4 | GND   |
| 1        | GPIO5 | GND   |
| 2        | GPIO6 | GND   |
| 3        | GPIO7 | GND   |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | GPIO4 | GND   | GPIO5 |
| 1         | GPIO6 | GND   | GPIO7 |

### Potentiometers

Analog inputs are not enabled on this target.

### FSRs

Analog inputs are not enabled on this target.

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode  | Cathode |
|----------|--------|---------|
| 0        | GPIO18 | GND     |
| 1        | GPIO2  | GND     |
| 2        | GPIO15 | GND     |
| 3        | GPIO38 | GND     |

### LED strip

Connect DIN on the first pixel to **GPIO1** on **header pin 25**. Connect the strip ground to the board ground.

### Traffic indicators

Traffic indicators are not enabled on this target.

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | 3V3 |
| GND    | GND |
| SDA    | GPIO16 |
| SCL    | GPIO17 |

### DIN MIDI

DIN MIDI is not enabled on this target.

### Touchscreen

Touchscreen support is not enabled on this target.

### Bootloader switch

Hold OpenDeck switch 0 / `GPIO4` low while resetting or powering the board to
enter the OpenDeck bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/ws_esp32_s3_eth) and follow the instructions.
