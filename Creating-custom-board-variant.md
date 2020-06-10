OpenDeck firmware uses YAML files as descriptors of the entire board. YAML file specifies what hardware the board uses, what is supported on board (displays, DIN MIDI, bootloader etc.) and which pins on MCU are used for what. This document will describe all available options when creating new board variant.

## File location

YAML descriptor file should be placed in `targets` directory in root OpenDeck repository. The file name represents variant name and is also used in build process (`make TARGETNAME=yaml_file_name_without_extension`). YAML files must start with three dashes followed by new line, eg.:

```
---
key: value
```

## MCU

The following attributes describe the MCU used on custom board:

* `arch` - MCU architecture. Non-optional. Allowed values are:
  * `avr`
  * `stm32`
* `mcuFamily` - Line of microcontrollers used. Non-optional. Allowed values are:
  * For `avr` arch only `avr8` is allowed
  * For `stm32` arch only `f4` is allowed
* `mcu` - MCU model used. Non-optional. Allowed values are:
  * For `avr/avr8`:
    * `atmega8u2`
    * `atmega16u2`
    * `atmega32u4`
    * `atmega328p`
    * `atmega2560`
    * `at90usb1286`
  * For `stm32/f4`:
    * `stm32f405`
    * `stm32f407`