The table below contains basic information for all officially supported OpenDeck boards:

https://www.tindie.com/products/paradajz/opendeck-diy-midi-platform/

## Notes

Amount of IO is fixed in hardware only for official OpenDeck board - all the other boards can be modified by editing [YAML configuration](https://github.com/shanteacontrols/OpenDeck/wiki/Creating-custom-board-variant) and adding input or output shift registers or multiplexers.

### General

All OpenDeck-supported boards can run in standalone mode without PC. The boards work normally with external power supply via DC jacks (if present on board) or with standard USB chargers.

### 1

Power can be applied to any connector.

### 2

Normally, this board is powered via mini USB connector present on board, while micro USB connector is used only for USB communication. To use only single micro USB for both power and USB communication, PA9 pin should be connected to any 5V pin on board __only__ if OpenDeck firmware is loaded on the board first to avoid damaging the board.

### 3

This board doesn't have DIN MIDI connectors and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/sch_midi_atmega.png)

Check the [Connections](https://github.com/paradajz/OpenDeck/wiki/Connections#din-midi) wiki page for correct pinout.

### 4

This board doesn't have DIN MIDI connectors and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/sch_midi_stm32.png)

Check the [Connections](https://github.com/paradajz/OpenDeck/wiki/Connections#din-midi) wiki page for correct pinout.

### 5

This board doesn't have DMX connector and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/dmx_sch.png)

Check the [Connections](https://github.com/paradajz/OpenDeck/wiki/Connections#dmx) wiki page for correct pinout.