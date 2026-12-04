![](img/boards/pico2.webp)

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

## Quick overview

* OpenDeck target name: `pico2`
* Power: Micro USB
* MCU: RP2350A
* MIDI: USB, DIN
* OSC: No
* Traffic indicators: 1
* Digital inputs: 10
* Basic outputs: 6 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 3
* Board docs: [Raspberry Pi Pico 2](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)
* Buy links:
  * [Adafruit](https://www.adafruit.com/product/6006)
  * [Mouser](https://hr.mouser.com/ProductDetail/Raspberry-Pi/SC1632?qs=jcD%2FCkGBYeOeITPoQs%252BB3Q%3D%3D)
  * [TME](https://www.tme.eu/hr/details/sc1631/raspberry-pi-ugradeni-sustavi/raspberry-pi/raspberry-pi-pico-2/)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/pico2.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | GP2   | GND   |
| 1        | GP3   | GND   |
| 2        | GP6   | GND   |
| 3        | GP7   | GND   |
| 4        | GP8   | GND   |
| 5        | GP9   | GND   |
| 6        | GP10  | GND   |
| 7        | GP11  | GND   |
| 8        | GP12  | GND   |
| 9        | GP13  | GND   |

#### Analog inputs

| Switch # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 10       | GP26  | GND with 10k resistor | 3V    |
| 11       | GP27  | GND with 10k resistor | 3V    |
| 12       | GP28  | GND with 10k resistor | 3V    |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | GP2   | GND   | GP3   |
| 1         | GP6   | GND   | GP7   |
| 2         | GP8   | GND   | GP9   |
| 3         | GP10  | GND   | GP11  |
| 4         | GP12  | GND   | GP13  |

### Potentiometers

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 |
|-----------------|-------|-------|-------|
| 0               | 3V    | GP26  | GND   |
| 1               | 3V    | GP27  | GND   |
| 2               | 3V    | GP28  | GND   |

### FSRs

| FSR # | Pin 1 | Pin 2 | Pin 2                |
|-------|-------|-------|----------------------|
| 0     | 3V    | GP26  | GND with 1k resistor |
| 1     | 3V    | GP27  | GND with 1k resistor |
| 2     | 3V    | GP28  | GND with 1k resistor |

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | GP14  | GND     |
| 1        | GP15  | GND     |
| 2        | GP22  | GND     |
| 3        | GP21  | GND     |
| 4        | GP20  | GND     |
| 5        | GP19  | GND     |

### LED strip

Connect DIN on the first pixel to **GP18**. Connect the strip ground to the board ground.

### Traffic indicators

| Indicator | LED |
|-----------|-----|
| USB input | GP25 |
| USB output | GP25 |
| DIN input | GP25 |
| DIN output | GP25 |

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | 3V  |
| GND    | GND |
| SDA    | GP16 |
| SCL    | GP17 |

### DIN MIDI

This board doesn't have DIN MIDI connectors, so they have to be added to the
board with the corresponding circuitry. Use this schematic:

![](img/sch_midi_3v.png)

| MIDI In | MIDI out |
|---------|----------|
| GP1     | GP0      |

### Touchscreen

| Screen | Pin |
|--------|-----|
| Vcc    | 5V  |
| GND    | GND |
| Rx     | GP4 |
| Tx     | GP5 |

### Bootloader switch

Hold OpenDeck switch 0 / `GP2` low while resetting or powering the board to
enter the OpenDeck bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/pico2) and follow the instructions.
