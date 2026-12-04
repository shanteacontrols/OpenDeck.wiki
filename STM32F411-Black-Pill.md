![](img/boards/blackpill411.webp)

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

* OpenDeck target name: `blackpill411`
* Power: USB C
* MCU: STM32F411CE
* MIDI: USB, DIN
* OSC: No
* Traffic indicators: 2
* Digital inputs: 8
* Outputs: 8 (PWM / level control)
* Analog inputs: 4
* Board docs: [STM32F411 Black Pill](https://cdn-shop.adafruit.com/product-files/4877/4877_schematic-STM32F411CEU6_WeAct_Black_Pill_V2.0.pdf)
* Buy links:
  * [Adafruit](https://www.adafruit.com/product/4877)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/blackpill411.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | PA0   | GND   |
| 1        | PB0   | GND   |
| 2        | PB15  | GND   |
| 3        | PB14  | GND   |
| 4        | PB13  | GND   |
| 5        | PB12  | GND   |
| 6        | PC14  | GND   |
| 7        | PC15  | GND   |

#### Analog inputs

| Switch # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 8        | PA1   | GND with 10k resistor | 3V    |
| 9        | PA2   | GND with 10k resistor | 3V    |
| 10       | PA3   | GND with 10k resistor | 3V    |
| 11       | PB1   | GND with 10k resistor | 3V    |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | PA0   | GND   | PB0   |
| 1         | PB15  | GND   | PB14  |
| 2         | PB13  | GND   | PB12  |
| 3         | PC14  | GND   | PC15  |

### Potentiometers

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 |
|-----------------|-------|-------|-------|
| 0               | 3V    | PA1   | GND   |
| 1               | 3V    | PA2   | GND   |
| 2               | 3V    | PA3   | GND   |
| 3               | 3V    | PB1   | GND   |

### FSRs

| FSR # | Pin 1 | Pin 2 | Pin 2               |
|-------|-------|-------|---------------------|
| 0     | 3V    | PA1   | GND with 1k resistor |
| 1     | 3V    | PA2   | GND with 1k resistor |
| 2     | 3V    | PA3   | GND with 1k resistor |
| 3     | 3V    | PB1   | GND with 1k resistor |

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | PA8   | GND     |
| 1        | PA15  | GND     |
| 2        | PB7   | GND     |
| 3        | PB4   | GND     |
| 4        | PB10  | GND     |
| 5        | PB6   | GND     |

### LED strip

LED strip on this target is not supported due to lack of RAM.

### Traffic indicators

| Indicator | LED |
|-----------|-----|
| USB input | PC13 |
| USB output | PC13 |
| DIN input | PC13 |
| DIN output | PC13 |

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | +3V |
| GND    | GND |
| SDA    | PB9 |
| SCL    | PB8 |

### DIN MIDI

This board doesn't have DIN MIDI connectors, so they have to be added to the
board with the corresponding circuitry. Use this schematic:

![](img/sch_midi_3v.png)

| MIDI In | MIDI out |
|---------|----------|
| PA10    | PA9      |

### Touchscreen

| Screen | Pin  |
|--------|------|
| Vcc    | 5V   |
| GND    | GND  |
| Rx     | PA9  |
| Tx     | PA10 |

### Bootloader switch

Hold OpenDeck switch 0 / `PA0` low while resetting or powering the board to
enter the OpenDeck bootloader. This is the on-board user button.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/blackpill411) and follow the instructions.

## Notes

OpenDeck supports only V3 and newer WeAct Black Pill variants where the
external SPI flash footprint is populated. Older variants are not supported by
the `blackpill411` target.

DIN MIDI and touchscreen use the same UART pins on this board, so only one of
them can be enabled at a time.
