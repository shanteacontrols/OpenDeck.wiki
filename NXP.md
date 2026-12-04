This page covers the NXP targets supported by OpenDeck.

- [Supported MCUs](#supported-mcus)
- [Supported OpenDeck targets](#supported-opendeck-targets)
- [Default peripheral mapping](#default-peripheral-mapping)
  - [MIMXRT1062](#mimxrt1062)

## Supported MCUs

OpenDeck currently supports the following MCUs from this family:

* `MIMXRT1062`

## Supported OpenDeck targets

| Board | MCU | Zephyr board | OpenDeck target | MIDI | OSC |
|-------|-----|--------------|-----------------|------|-----|
| Teensy 4.0 | `MIMXRT1062` | `teensy40/mimxrt1062` | `teensy4` | USB, DIN | No |
| Teensy 4.1 | `MIMXRT1062` | `teensy41/mimxrt1062` | `teensy41` | USB, DIN | No |

## Default peripheral mapping

The `Default pins` column lists current default pin assignments for
enabled peripherals in `boards/zephyr` layer.

### `MIMXRT1062`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `lpuart4` | `TX=pin 8`, `RX=pin 7` | Limited, check datasheet |
| I2C | `lpi2c4` | `SCL=pin 24`, `SDA=pin 25` | Limited, check datasheet |
| LED strip (UART with eDMA) | `lpuart7` | `TX=pin 29` | Limited, check datasheet |
