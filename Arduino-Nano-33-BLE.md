![](img/boards/arduino_nano_33_ble.webp)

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

* OpenDeck target name: `arduino_nano_33_ble`
* Power: Micro USB
* MCU: nRF52840
* MIDI: USB, BLE, DIN
* OSC: No
* Traffic indicators: 2
* Digital inputs: 8
* Outputs: 2 (PWM / level control)
* LED strip: up to 128 pixels
* Analog inputs: 6
* Board docs: [Arduino Nano 33 BLE documentation](https://docs.arduino.cc/hardware/nano-33-ble/)
* Buy links:
  * [Arduino](https://store.arduino.cc/products/arduino-nano-33-ble)

## Connections

Pinout to use as an reference to pins in later sections:

![](img/pinouts/arduino_nano_33_ble.webp)

### Switches

| Switch # | Pin 1 | Pin 2 |
|----------|-------|-------|
| 0        | P1.11 | GND   |
| 1        | P1.12 | GND   |
| 2        | P1.15 | GND   |
| 3        | P1.13 | GND   |
| 4        | P1.14 | GND   |
| 5        | P0.23 | GND   |
| 6        | P0.21 | GND   |
| 7        | P0.27 | GND   |

#### Analog inputs

| Switch # | Pin 1 | Pin 1                 | Pin 2 |
|----------|-------|-----------------------|-------|
| 8        | P0.04 | GND with 10k resistor | 3V3   |
| 9        | P0.05 | GND with 10k resistor | 3V3   |
| 10       | P0.30 | GND with 10k resistor | 3V3   |
| 11       | P0.29 | GND with 10k resistor | 3V3   |
| 12       | P0.28 | GND with 10k resistor | 3V3   |
| 13       | P0.03 | GND with 10k resistor | 3V3   |

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 |
|-----------|-------|-------|-------|
| 0         | P1.11 | GND   | P1.12 |
| 1         | P1.15 | GND   | P1.13 |
| 2         | P1.14 | GND   | P0.23 |
| 3         | P0.21 | GND   | P0.27 |

### Potentiometers

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 |
|-----------------|-------|-------|-------|
| 0               | 3V3   | P0.04 | GND   |
| 1               | 3V3   | P0.05 | GND   |
| 2               | 3V3   | P0.30 | GND   |
| 3               | 3V3   | P0.29 | GND   |
| 4               | 3V3   | P0.28 | GND   |
| 5               | 3V3   | P0.03 | GND   |

### FSRs

| FSR # | Pin 1 | Pin 2 | Pin 2                |
|-------|-------|-------|----------------------|
| 0     | 3V3   | P0.04 | GND with 1k resistor |
| 1     | 3V3   | P0.05 | GND with 1k resistor |
| 2     | 3V3   | P0.30 | GND with 1k resistor |
| 3     | 3V3   | P0.29 | GND with 1k resistor |
| 4     | 3V3   | P0.28 | GND with 1k resistor |
| 5     | 3V3   | P0.03 | GND with 1k resistor |

### PWM outputs

__Note: current-limiting resistors for LEDs are required in order to avoid damage to the board.__

| Output # | Anode | Cathode |
|----------|-------|---------|
| 0        | P1.02 | GND     |
| 1        | P1.01 | GND     |

### LED strip

Connect DIN on the first pixel to **D12 / P1.08**. Connect the strip ground to the board ground.

### Traffic indicators

| Indicator | Pin |
|-----------|-----|
| USB input | P0.16 |
| USB output | P0.06 |
| DIN input | P0.16 |
| DIN output | P0.06 |
| BLE input | P0.16 |
| BLE output | P0.06 |

### I2C

| Signal | Pin |
|--------|-----|
| Vcc    | 3V3 |
| GND    | GND |
| SDA    | P0.31 |
| SCL    | P0.02 |

### DIN MIDI

This board doesn't have DIN MIDI connectors, so they have to be added to the
board with the corresponding circuitry. Use this schematic:

![](img/sch_midi_3v.png)

| MIDI In | MIDI out |
|---------|----------|
| P1.10   | P1.03    |

### Touchscreen

| Screen | Pin  |
|--------|------|
| Vcc    | 5V   |
| GND    | GND  |
| Rx     | P1.03 |
| Tx     | P1.10 |

### Bootloader switch

Hold OpenDeck switch 0 / `P1.11` low while resetting or powering the board to
enter the OpenDeck bootloader.

## Flashing

To flash this board with the OpenDeck firmware, go to the [OpenDeck configurator](https://config.shanteacontrols.com/#/flash/arduino_nano_33_ble) and follow the instructions.

## Notes

DIN MIDI and touchscreen use the same UART pins on this board, so only one of
them can be enabled at a time.
