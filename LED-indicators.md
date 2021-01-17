OpenDeck firmware supports usage of LED indicators integrated on board. There are several types of indicators:

* USB MIDI input traffic indicator
* USB MIDI output traffic indicator
* DIN MIDI input traffic indicator
* DIN MIDI output traffic indicator

Input indicators are lighted when MIDI traffic is received via USB or DIN MIDI, and output indicators when MIDI traffic is sent from board to either USB or DIN MIDI out.

If the indicators are present on board and defined via [YAML descriptor](https://github.com/paradajz/OpenDeck/wiki/Creating-custom-board-variant), they have the following behavior once the board has been powered on:

* All LED indicators switch on and off at the same time 3 times: OpenDeck firmware running, same firmware as last power on.
* All LED indicators are constantly on: OpenDeck bootloader is running. See [firmware update page](https://github.com/paradajz/OpenDeck/wiki/Firmware-update-via-bootloader) for more information.

If the board is in bootloader mode, and the firmware update process was successful, all LED indicators switch on and off alternatively 3 times.
