![](img/boards/discovery_f407g.webp)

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

* OpenDeck target name: `discovery_f407g`
* Power: Mini USB
* MCU: STM32F407VG
* MIDI: USB, DIN
* OSC: No
* Traffic indicators: 4
* Digital inputs: 21
* Outputs: 16 (PWM / level control)
* Analog inputs: 7
* Board docs: [ST STM32F4 Discovery](https://www.st.com/en/evaluation-tools/stm32f4discovery.html)
* Buy links:
  * [Mouser](https://hr.mouser.com/ProductDetail/STMicroelectronics/STM32F407G-DISC1?qs=mKNKSX85ZJejxc9JOGT45A%3D%3D)
  * [TME](https://www.tme.eu/hr/details/stm32f407g-disc1/startni-setovi-za-sust-stm/stmicroelectronics/)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/discovery_f407g.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | PC5   | GND   |
| 1        | PE7   | GND   |
| 2        | PE15  | GND   |
| 3        | PC6   | GND   |
| 4        | PD11  | GND   |
| 5        | PE8   | GND   |
| 6        | PE10  | GND   |
| 7        | PE12  | GND   |
| 8        | PB12  | GND   |
| 9        | PD10  | GND   |
| 10       | PC11  | GND   |
| 11       | PE4   | GND   |
| 12       | PE2   | GND   |
| 13       | PB13  | GND   |
| 14       | PD7   | GND   |
| 15       | PD3   | GND   |
| 16       | PC13  | GND   |
| 17       | PD6   | GND   |
| 18       | PD2   | GND   |
| 19       | PD0   | GND   |
| 20       | PD1   | GND   |

#### Analog inputs

| Switch # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 21       | PA2   | GND with 10k resistor | 3V    |
| 22       | PA3   | GND with 10k resistor | 3V    |
| 23       | PB0   | GND with 10k resistor | 3V    |
| 24       | PB1   | GND with 10k resistor | 3V    |
| 25       | PC1   | GND with 10k resistor | 3V    |
| 26       | PC2   | GND with 10k resistor | 3V    |
| 27       | PC4   | GND with 10k resistor | 3V    |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | PC5   | GND   | PE7   |
| 1         | PE15  | GND   | PC6   |
| 2         | PD11  | GND   | PE8   |
| 3         | PE10  | GND   | PE12  |
| 4         | PB12  | GND   | PD10  |
| 5         | PC11  | GND   | PE4   |
| 6         | PE2   | GND   | PB13  |
| 7         | PD7   | GND   | PD3   |
| 8         | PC13  | GND   | PD6   |
| 9         | PD2   | GND   | PD0   |

### Potentiometers

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 |
|-----------------|-------|-------|-------|
| 0               | 3V    | PA2   | GND   |
| 1               | 3V    | PA3   | GND   |
| 2               | 3V    | PB0   | GND   |
| 3               | 3V    | PB1   | GND   |
| 4               | 3V    | PC1   | GND   |
| 5               | 3V    | PC2   | GND   |
| 6               | 3V    | PC4   | GND   |

### FSRs

| FSR # | Pin 1 | Pin 2 | Pin 2                |
|-------|-------|-------|----------------------|
| 0     | 3V    | PA2   | GND with 1k resistor |
| 1     | 3V    | PA3   | GND with 1k resistor |
| 2     | 3V    | PB0   | GND with 1k resistor |
| 3     | 3V    | PB1   | GND with 1k resistor |
| 4     | 3V    | PC1   | GND with 1k resistor |
| 5     | 3V    | PC2   | GND with 1k resistor |
| 6     | 3V    | PC4   | GND with 1k resistor |

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | PE9   | GND     |
| 1        | PE11  | GND     |
| 2        | PE13  | GND     |
| 3        | PE14  | GND     |
| 4        | PA15  | GND     |
| 5        | PA1   | GND     |
| 6        | PB4   | GND     |
| 7        | PB5   | GND     |
| 8        | PB7   | GND     |
| 9        | PB8   | GND     |
| 10       | PC8   | GND     |
| 11       | PE5   | GND     |
| 12       | PE6   | GND     |
| 13       | PB14  | GND     |
| 14       | PB15  | GND     |
| 15       | PB11  | GND     |

### LED strip

LED strip on this target is not supported due to lack of RAM.

### Traffic indicators

| Indicator | LED |
|-----------|-----|
| USB input | LD5 red / PD14 |
| USB output | LD4 green / PD12 |
| DIN input | LD6 blue / PD15 |
| DIN output | LD3 orange / PD13 |

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | 5V  |
| GND    | GND |
| SDA    | PC9 |
| SCL    | PA8 |

### DIN MIDI

This board doesn't have DIN MIDI connectors, so they have to be added to the
board with the corresponding circuitry. Use this schematic:

![](img/sch_midi_3v.png)

| MIDI In | MIDI out |
|---------|----------|
| PD9     | PD8      |

### Touchscreen

| Screen | Pin |
|--------|-----|
| Vcc    | 5V  |
| GND    | GND |
| Rx     | PD8 |
| Tx     | PD9 |

### Bootloader switch

Hold OpenDeck switch 0 / `PC5` low while resetting or powering the board to
enter the OpenDeck bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/discovery_f407g) and follow the instructions.

## Notes

DIN MIDI and touchscreen use the same UART pins on this board, so only one of
them can be enabled at a time.
