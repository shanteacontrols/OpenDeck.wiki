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
| Adafruit Metro RP2040 | `RP2040` | `adafruit_metro_rp2040` | `metro_rp2040` | USB, DIN | No |
| Adafruit Metro RP2040 + W5500 Ethernet Shield | `RP2040` | `adafruit_metro_rp2040` | `metro_rp2040_w5500` | USB | Ethernet |
| Adafruit Metro RP2040 + W6100 Ethernet Shield | `RP2040` | `adafruit_metro_rp2040` | `metro_rp2040_w6100` | USB | Ethernet |
| Raspberry Pi Pico | `RP2040` | `rpi_pico/rp2040` | `pico` | USB, DIN | No |
| W5500-EVB-Pico | `RP2040` | `w5500_evb_pico` | `w5500_evb_pico` | USB | Ethernet |
| W6100-EVB-Pico | `RP2040` | `w6100_evb_pico` | `w6100_evb_pico` | USB, DIN | Ethernet |
| Official OpenDeck M board | `RP2040` | `rpi_pico/rp2040` | `opendeck22` | USB, DIN | No |
| Official OpenDeck L board | `RP2040` | `rpi_pico/rp2040` | `opendeck31` | USB, DIN | No |
| Raspberry Pi Pico 2 | `RP2350A` | `rpi_pico2/rp2350a/m33_0` | `pico2` | USB, DIN | No |
| W5500-EVB-Pico2 | `RP2350A` | `w5500_evb_pico2/rp2350a/m33_0` | `w5500_evb_pico2` | USB, DIN | Ethernet |
| W6100-EVB-Pico2 | `RP2350A` | `w6100_evb_pico2/rp2350a/m33_0` | `w6100_evb_pico2` | USB, DIN | Ethernet |

## Default peripheral mapping

Pin numbers below are GPIO numbers. For connector labels, see the individual [board pinouts](Supported-boards).

### `RP2040`

| Target | DIN MIDI (TX / RX) | Touchscreen (TX / RX) | I2C (SDA / SCL) | LED strip (PIO0 with DMA) |
|---|---|---|---|---|
| Pico | GP0 / GP1 | GP4 / GP5 | GP16 / GP17 | GP18 |
| Metro RP2040 | GP0 / GP1 | GP0 / GP1 | GP16 / GP17 | GP9 |
| Metro RP2040 + W5500 or W6100 | — | — | GP16 / GP17 | GP9 |
| W5500-EVB-Pico | — | — | GP4 / GP5 | GP22 |
| W6100-EVB-Pico | GP0 / GP1 | — | GP4 / GP5 | GP22 |
| OpenDeck M (`opendeck22`) | GP16 / GP17 | GP8 / GP9 | GP10 / GP11 | — |
| OpenDeck L (`opendeck31`) | GP0 / GP1 | GP4 / GP5 | GP2 / GP3 | — |

### `RP2350A`

| Target | DIN MIDI (TX / RX) | Touchscreen (TX / RX) | I2C (SDA / SCL) | LED strip (PIO0 with DMA) |
|---|---|---|---|---|
| Pico 2 | GP0 / GP1 | GP4 / GP5 | GP16 / GP17 | GP18 |
| W5500-EVB-Pico2 and W6100-EVB-Pico2 | GP0 / GP1 | — | GP4 / GP5 | GP22 |
