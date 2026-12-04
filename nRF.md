This page covers the nRF targets supported by OpenDeck.

- [Supported MCUs](#supported-mcus)
- [Supported OpenDeck targets](#supported-opendeck-targets)
- [Default peripheral mapping](#default-peripheral-mapping)
  - [nRF52840](#nrf52840)
  - [nRF5340](#nrf5340)

## Supported MCUs

OpenDeck currently supports the following MCUs from this family:

* `nRF52840`
* `nRF5340`

## Supported OpenDeck targets

| Board | MCU | Zephyr board | OpenDeck target | MIDI | OSC |
|-------|-----|--------------|-----------------|------|-----|
| Arduino Nano 33 BLE | `nRF52840` | `arduino_nano_33_ble/nrf52840` | `arduino_nano_33_ble` | USB, DIN, BLE | No |
| nRF52840 DK | `nRF52840` | `nrf52840dk/nrf52840` | `nrf52840dk` | USB, DIN, BLE | No |
| nRF5340 DK | `nRF5340` | `nrf5340dk/nrf5340/cpuapp` | `nrf5340dk` | USB, DIN, BLE | No |

## Default peripheral mapping

The `Default pins` column lists current default pin assignments for
enabled peripherals in `boards/zephyr` layer.

### `nRF52840`

#### `arduino_nano_33_ble/nrf52840`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `uart0` | `TX=P1.03` (`D0`), `RX=P1.10` (`D1`) | Any pin |
| I2C | `i2c0` | `SDA=P0.31` (`A4`), `SCL=P0.02` (`A5`) | Any pin |
| LED strip (SPIM with EasyDMA) | `spi2` | `MOSI=P1.08` (D12), `SCK=P0.13` (D13) | See Nordic pin recommendations |

#### `nrf52840dk/nrf52840`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `uart1` | `TX=P1.2`, `RX=P1.1` | Any pin |
| I2C | `i2c0` | `SDA=P0.26`, `SCL=P0.27` | Any pin |
| LED strip (SPIM with EasyDMA) | `spi2` | `MOSI=P1.00` (P24 pin 16), `SCK=P0.05` | See Nordic pin recommendations |

### `nRF5340`

#### `nrf5340dk/nrf5340/cpuapp`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `uart2` | `TX=P1.01`, `RX=P1.00` | Any pin |
| I2C | `i2c1` | `SDA=P1.02`, `SCL=P1.03` | Any pin |
| LED strip (SPIM with EasyDMA) | `spi3` | `MOSI=P1.15` (D13), `SCK=P0.12` (TRACECLK) | See Nordic pin recommendations |
