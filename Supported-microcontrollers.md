This section covers the microcontroller families currently supported by
OpenDeck.

- [ESP32](ESP32)
- [NXP](NXP)
- [nRF](nRF)
- [Raspberry Pi](Raspberry-Pi)
- [SAMD](SAMD)
- [STM32](STM32)

OpenDeck MCU support is built on top of Zephyr board support. Each OpenDeck target combines:

* an upstream Zephyr board definition
* a Zephyr board adaptation layer under `app/boards/zephyr/`
* an OpenDeck target description under `app/boards/opendeck/`

The Zephyr board layer adapts the selected MCU board for OpenDeck use. In
practice, that mostly means cleaning up the default Zephyr board setup before
applying target-specific wiring, such as defining partitioning, disabling
unused peripherals, adjusting low-level setup, and adding firmware- or
bootloader-specific overrides where needed.

The OpenDeck target layer describes the actual OpenDeck I/O topology, such as switches,
analog inputs, outputs, I2C peripherals, touchscreen, DIN MIDI routing, network support and more.

If you want to create a new OpenDeck target, use the existing target
overlays under `app/boards/opendeck/` as the reference. For that workflow, see [Creating custom board variant](Creating-custom-board-variant).

Refer to the family-specific pages in the sidebar for supported MCUs, current
OpenDeck targets, and default peripheral mappings.
