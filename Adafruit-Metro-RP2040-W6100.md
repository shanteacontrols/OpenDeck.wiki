![](img/boards/metro_rp2040_w6100.webp)

- [Quick overview](#quick-overview)
- [Connections](#connections)
  * [Switches](#switches)
    + [Analog inputs](#analog-inputs)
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

* OpenDeck target name: `metro_rp2040_w6100`
* Power: USB C
* MCU: RP2040
* MIDI: USB
* OSC: Ethernet
* Traffic indicators: 0
* Digital inputs: 6
* Basic outputs: 3 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 3
* Board docs: [Adafruit Metro RP2040](https://learn.adafruit.com/adafruit-metro-rp2040)
* Buy links:
  * [Adafruit](https://www.adafruit.com/product/5786)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/metro_rp2040_w6100.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | GP3   | GND   |
| 1        | GP6   | GND   |
| 2        | GP7   | GND   |
| 3        | GP24  | GND   |
| 4        | GP25  | GND   |
| 5        | GP29  | GND   |

#### Analog inputs

| Switch # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 6        | GP26  | GND with 10k resistor | 3V    |
| 7        | GP27  | GND with 10k resistor | 3V    |
| 8        | GP28  | GND with 10k resistor | 3V    |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | GP3   | GND   | GP6   |
| 1         | GP7   | GND   | GP24  |
| 2         | GP25  | GND   | GP29  |

### Potentiometers

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 |
|-----------------|-------|-------|-------|
| 0               | 3V    | GP26  | GND   |
| 1               | 3V    | GP27  | GND   |
| 2               | 3V    | GP28  | GND   |

### FSRs

| FSR # | Pin 1 | Pin 2 | Pin 2               |
|-------|-------|-------|---------------------|
| 0     | 3V    | GP26  | GND with 1k resistor |
| 1     | 3V    | GP27  | GND with 1k resistor |
| 2     | 3V    | GP28  | GND with 1k resistor |

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | GP0   | GND     |
| 1        | GP1   | GND     |
| 2        | GP8   | GND     |

### LED strip

Connect DIN on the first pixel to **GP9**. Connect the strip ground to the board ground.

### Traffic indicators

Traffic indicators are not enabled on this target.

### I2C

Use the STEMMA QT connector for I2C.

| Signal | Pin |
|--------|-----|
| Vcc    | 3V  |
| GND    | GND |
| SDA    | SDA |
| SCL    | SCL |

### DIN MIDI

DIN MIDI is not enabled on this target.

### Touchscreen

Touchscreen support is not enabled on this target.

### Bootloader switch

Hold `GP5` low while resetting or powering the board to enter the OpenDeck
bootloader. This pin is reserved for bootloader recovery and is not used as an
OpenDeck switch input.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/metro_rp2040_w6100) and follow the instructions.

## Notes

The W6100 Ethernet Shield does not route the W6100 `INT_N` signal to an Arduino
header pin. OpenDeck uses Zephyr's W6100 Ethernet driver, which requires this
interrupt for receiving packets.

Add a wire from the `INT_N` side of `R20` to `GPIO2`.

![](img/w6100_jumper.png)
