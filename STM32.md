This page covers the STM32 targets supported by OpenDeck.

- [Supported MCUs](#supported-mcus)
- [Supported OpenDeck targets](#supported-opendeck-targets)
- [Default peripheral mapping](#default-peripheral-mapping)
  - [STM32F411CE](#stm32f411ce)
  - [STM32F405RG](#stm32f405rg)
  - [STM32F407VG](#stm32f407vg)
  - [STM32F767ZI](#stm32f767zi)
  - [STM32H563ZI](#stm32h563zi)
  - [STM32H753ZI](#stm32h753zi)

## Supported MCUs

OpenDeck currently supports the following MCUs from this family:

* `STM32F405RG`
* `STM32F407VG`
* `STM32F411CE`
* `STM32F767ZI`
* `STM32H563ZI`
* `STM32H753ZI`

## Supported OpenDeck targets

| Board | MCU | Zephyr board | OpenDeck target | MIDI | OSC |
|-------|-----|--------------|-----------------|------|-----|
| STM32F4 Black Pill V3+ with populated external SPI flash | `STM32F411CE` | `blackpill_f411ce/stm32f411xe` | `blackpill411` | USB, DIN | No |
| STM32F4 Discovery | `STM32F407VG` | `stm32f4_disco/stm32f407xx` | `discovery_f407g` | USB, DIN | No |
| Waveshare Core405R | `STM32F405RG` | `weact_stm32f405_core/stm32f405xx` | `ws_core405r` | USB, DIN | No |
| Official OpenDeck M board | `STM32F405RG` | `weact_stm32f405_core/stm32f405xx` | `opendeck2` | USB, DIN | No |
| Official OpenDeck M board | `STM32F405RG` | `weact_stm32f405_core/stm32f405xx` | `opendeck21` | USB, DIN | No |
| Bergamot | `STM32F405RG` | `weact_stm32f405_core/stm32f405xx` | `bergamot` | USB | No |
| Rooibos | `STM32F405RG` | `weact_stm32f405_core/stm32f405xx` | `rooibos` | USB | No |
| DubFocus16T | `STM32F405RG` | `weact_stm32f405_core/stm32f405xx` | `dubfocus16t` | USB | No |
| Nucleo F767ZI | `STM32F767ZI` | `nucleo_f767zi/stm32f767xx` | `nucleo_f767zi` | DIN | Ethernet |
| Nucleo H563ZI | `STM32H563ZI` | `nucleo_h563zi/stm32h563xx` | `nucleo_h563zi` | USB, DIN | Ethernet |
| Nucleo H753ZI | `STM32H753ZI` | `nucleo_h753zi/stm32h753xx` | `nucleo_h753zi` | USB, DIN | Ethernet |

## Default peripheral mapping

The `Default pins` column lists current default pin assignments for
enabled peripherals in `boards/zephyr` layer.

### `STM32F411CE`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `usart1` | `TX=PA9`, `RX=PA10` | Limited, check datasheet |
| I2C | `i2c1` | `SCL=PB8`, `SDA=PB9` | Limited, check datasheet |

### `STM32F405RG`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `usart1` | `TX=PA9`, `RX=PA10` | Limited, check datasheet |
| UART | `uart5` | `TX=PC12`, `RX=PD2` | Limited, check datasheet |
| UART | `usart6` | `TX=PC6`, `RX=PC7` | Limited, check datasheet |
| I2C | `i2c1` | `SCL=PB6`, `SDA=PB7` | Limited, check datasheet |

### `STM32F407VG`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `usart3` | `TX=PD8`, `RX=PD9` | Limited, check datasheet |
| I2C | `i2c3` | `SCL=PA8`, `SDA=PC9` | Limited, check datasheet |

### `STM32F767ZI`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `usart6` | `TX=PC6`, `RX=PC7` | Limited, check datasheet |
| I2C | `i2c1` | `SCL=PB8`, `SDA=PB9` | Limited, check datasheet |
| LED strip | `spi3` (DMA1) | `DIN=PB2` (D27), `SCK=PB3` (D23) | Limited, check datasheet |

### `STM32H563ZI`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `usart6` | `TX=PC6`, `RX=PC7` | Limited, check datasheet |
| I2C | `i2c1` | `SCL=PB8`, `SDA=PB9` | Limited, check datasheet |
| LED strip | `spi5` (GPDMA1) | `DIN=PF9` (D63), `SCK=PF7` (D62) | Limited, check datasheet |

### `STM32H753ZI`

| Peripheral type | Zephyr peripheral name | Default pins | Remappable? |
|------------|--------------|----------|-------------|
| UART | `usart6` | `TX=PC6`, `RX=PC7` | Limited, check datasheet |
| I2C | `i2c1` | `SCL=PB8`, `SDA=PB9` | Limited, check datasheet |
| LED strip | `spi4` (DMA1) | `DIN=PE6` (D59), `SCK=PE2` | Limited, check datasheet |
