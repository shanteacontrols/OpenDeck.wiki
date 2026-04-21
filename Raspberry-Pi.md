This page covers the Raspberry Pi Pico family supported by OpenDeck.

- [Supported MCUs](#supported-mcus)
- [Supported OpenDeck targets](#supported-opendeck-targets)
- [Default peripheral mapping](#default-peripheral-mapping)
  - [RP2040](#rp2040)
  - [RP2350A](#rp2350a)

## Supported MCUs

OpenDeck currently supports the following MCUs from this family:

* `RP2040`
* `RP2350A`

## Supported OpenDeck targets

| Board | MCU | Zephyr board | OpenDeck target | MIDI | OSC |
|-------|-----|--------------|-----------------|------|-----|
| Adafruit Metro RP2040 | `RP2040` | `adafruit_metro_rp2040/rp2040` | `metro_rp2040` | USB, DIN | No |
| Adafruit Metro RP2040 + W5500 Ethernet Shield | `RP2040` | `adafruit_metro_rp2040/rp2040` | `metro_rp2040_w5500` | USB | Ethernet |
| Adafruit Metro RP2040 + W6100 Ethernet Shield | `RP2040` | `adafruit_metro_rp2040/rp2040` | `metro_rp2040_w6100` | USB | Ethernet |
| Raspberry Pi Pico | `RP2040` | `rpi_pico/rp2040` | `pico` | USB, DIN | No |
| W5500-EVB-Pico | `RP2040` | `w5500_evb_pico/rp2040` | `w5500_evb_pico` | USB | Ethernet |
| W6100-EVB-Pico | `RP2040` | `w6100_evb_pico/rp2040` | `w6100_evb_pico` | USB, DIN | Ethernet |
| Official OpenDeck M board | `RP2040` | `rpi_pico/rp2040` | `opendeck22` | USB, DIN | No |
| Official OpenDeck L board | `RP2040` | `rpi_pico/rp2040` | `opendeck31` | USB, DIN | No |
| Raspberry Pi Pico 2 | `RP2350A` | `rpi_pico2/rp2350a/m33` | `pico2` | USB, DIN | No |
| W5500-EVB-Pico2 | `RP2350A` | `w5500_evb_pico2/rp2350a/m33` | `w5500_evb_pico2` | USB, DIN | Ethernet |
| W6100-EVB-Pico2 | `RP2350A` | `w6100_evb_pico2/rp2350a/m33` | `w6100_evb_pico2` | USB, DIN | Ethernet |

## Default peripheral mapping

The `Default pins` column lists current default pin assignments for
enabled peripherals in `boards/zephyr` layer.

### `RP2040`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `uart0` | `TX=GP0`, `RX=GP1` | Limited, check datasheet |
| I2C | `i2c0` | `SDA=GP4`, `SCL=GP5` | Limited, check datasheet |
| I2C | `i2c1` | `SDA=GP6`, `SCL=GP7` | Limited, check datasheet |

### `RP2350A`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `uart0` | `TX=GP0`, `RX=GP1` | Limited, check datasheet |
| I2C | `i2c0` | `SDA=GP4`, `SCL=GP5` | Limited, check datasheet |
| I2C | `i2c1` | `SDA=GP6`, `SCL=GP7` | Limited, check datasheet |
