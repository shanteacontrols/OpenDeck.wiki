![](img/boards/ws_core405r.webp)

- [Quick overview](#quick-overview)
- [Connections](#connections)
  * [Switches](#switches)
    + [Analog inputs](#analog-inputs)
  * [Rotary encoders](#rotary-encoders)
  * [Potentiometers](#potentiometers)
  * [FSRs](#fsrs)
  * [PWM outputs](#pwm-outputs)
  * [Traffic indicators](#traffic-indicators)
  * [I2C](#i2c)
  * [DIN MIDI](#din-midi)
  * [Touchscreen](#touchscreen)
  * [Bootloader switch](#bootloader-switch)
- [Flashing](#flashing)
- [Notes](#notes)

## Quick overview

* OpenDeck target name: `ws_core405r`
* Power: Mini USB
* MCU: STM32F405RG
* MIDI: USB, DIN
* OSC: No
* Traffic indicators: 0
* Digital inputs: 12
* Outputs: 12 (PWM / level control)
* Analog inputs: 16
* Board docs: [Waveshare Core405R](https://www.waveshare.com/wiki/Core405R)
* Buy links:
  * [Waveshare](https://www.waveshare.com/core405r.htm)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/ws_core405r.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | B12   | GND   |
| 1        | C15   | GND   |
| 2        | C13   | GND   |
| 3        | C10   | GND   |
| 4        | C12   | GND   |
| 5        | B3    | GND   |
| 6        | B13   | GND   |
| 7        | C14   | GND   |
| 8        | A15   | GND   |
| 9        | C11   | GND   |
| 10       | D2    | GND   |
| 11       | B4    | GND   |

#### Analog inputs

| Switch # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 12       | A0    | GND with 10k resistor | 3V    |
| 13       | A1    | GND with 10k resistor | 3V    |
| 14       | A2    | GND with 10k resistor | 3V    |
| 15       | A3    | GND with 10k resistor | 3V    |
| 16       | A4    | GND with 10k resistor | 3V    |
| 17       | A5    | GND with 10k resistor | 3V    |
| 18       | A6    | GND with 10k resistor | 3V    |
| 19       | A7    | GND with 10k resistor | 3V    |
| 20       | B0    | GND with 10k resistor | 3V    |
| 21       | B1    | GND with 10k resistor | 3V    |
| 22       | C0    | GND with 10k resistor | 3V    |
| 23       | C1    | GND with 10k resistor | 3V    |
| 24       | C2    | GND with 10k resistor | 3V    |
| 25       | C3    | GND with 10k resistor | 3V    |
| 26       | C4    | GND with 10k resistor | 3V    |
| 27       | C5    | GND with 10k resistor | 3V    |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | B12   | GND   | C15   |
| 1         | C13   | GND   | C10   |
| 2         | C12   | GND   | B3    |
| 3         | B13   | GND   | C14   |
| 4         | A15   | GND   | C11   |
| 5         | D2    | GND   | B4    |

### Potentiometers

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 |
|-----------------|-------|-------|-------|
| 0               | 3V    | A0    | GND   |
| 1               | 3V    | A1    | GND   |
| 2               | 3V    | A2    | GND   |
| 3               | 3V    | A3    | GND   |
| 4               | 3V    | A4    | GND   |
| 5               | 3V    | A5    | GND   |
| 6               | 3V    | A6    | GND   |
| 7               | 3V    | A7    | GND   |
| 8               | 3V    | B0    | GND   |
| 9               | 3V    | B1    | GND   |
| 10              | 3V    | C0    | GND   |
| 11              | 3V    | C1    | GND   |
| 12              | 3V    | C2    | GND   |
| 13              | 3V    | C3    | GND   |
| 14              | 3V    | C4    | GND   |
| 15              | 3V    | C5    | GND   |

### FSRs

| FSR # | Pin 1 | Pin 2 | Pin 2               |
|-------|-------|------|----------------------|
| 0     | 3V    | A0   | GND with 1k resistor |
| 1     | 3V    | A1   | GND with 1k resistor |
| 2     | 3V    | A2   | GND with 1k resistor |
| 3     | 3V    | A3   | GND with 1k resistor |
| 4     | 3V    | A4   | GND with 1k resistor |
| 5     | 3V    | A5   | GND with 1k resistor |
| 6     | 3V    | A6   | GND with 1k resistor |
| 7     | 3V    | A7   | GND with 1k resistor |
| 8     | 3V    | B0   | GND with 1k resistor |
| 9     | 3V    | B1   | GND with 1k resistor |
| 10    | 3V    | C0   | GND with 1k resistor |
| 11    | 3V    | C1   | GND with 1k resistor |
| 12    | 3V    | C2   | GND with 1k resistor |
| 13    | 3V    | C3   | GND with 1k resistor |
| 14    | 3V    | C4   | GND with 1k resistor |
| 15    | 3V    | C5   | GND with 1k resistor |

### PWM outputs

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|-------|------ |---------|
| 0     | B5    | GND     |
| 1     | B8    | GND     |
| 2     | B9    | GND     |
| 3     | B11   | GND     |
| 4     | B14   | GND     |
| 5     | B15   | GND     |
| 6     | A8    | GND     |
| 7     | C8    | GND     |
| 8     | C6    | GND     |
| 9     | B10   | GND     |
| 10    | C7    | GND     |
| 11    | C9    | GND     |


### Traffic indicators

Traffic indicators are not enabled on this target.

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | 3V  |
| GND    | GND |
| SDA    | B7  |
| SCL    | B6  |

### DIN MIDI

This board doesn't have DIN MIDI connectors, so they have to be added to the
board with the corresponding circuitry. Use this schematic:

![](img/sch_midi_3v.png)

| MIDI In | MIDI out |
|---------|----------|
| A10     | A9       |

### Touchscreen

| Screen  | Pin  |
|---------|------|
| Vcc     | 5V   |
| GND     | GND  |
| Rx      | A9   |
| Tx      | A10  |

### Bootloader switch

Hold OpenDeck switch 0 / `B12` low while resetting or powering the board to
enter the OpenDeck bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/ws_core405r) and follow the instructions.

## Notes

DIN MIDI and touchscreen use the same UART pins on this board, so only one of
them can be enabled at a time.
