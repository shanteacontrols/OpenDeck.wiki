OpenDeck firmware uses YAML files as descriptors of the entire board. YAML file specifies what hardware the board uses, what is supported on board (displays, DIN MIDI, bootloader etc.) and which pins on MCU are used for what. This document will describe all available options when creating new board variant.

## File location

YAML descriptor file should be placed in `targets` directory in root OpenDeck repository. The file name represents variant name and is also used in build process (`make TARGETNAME=yaml_file_name_without_extension`). YAML files must start with three dashes followed by new line, eg.:

```
---
key: value
```

## MCU

The following attributes describe the MCU used on custom board:

* `arch`
* `mcuFamily`
* `mcu`