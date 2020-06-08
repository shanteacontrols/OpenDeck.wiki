OpenDeck firmware uses JSON files as descriptors of the entire board. JSON file specifies what hardware the board uses, what is supported on board (displays, DIN MIDI, bootloader etc.) and which pins on MCU are used for what. This document will describe all available options when creating new board variant.

## File location

JSON descriptor file should be placed in `targets` directory in root OpenDeck repository. The file name represents variant name and is also used in build process (`make TARGETNAME=json_file_name_without_extension`). For example, create empty file called my_custom_board.json