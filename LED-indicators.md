OpenDeck firmware supports usage of LED indicators integrated on board. There are several types of indicators:

* USB input traffic indicator
  * Incoming MIDI data
  * Incoming CDC data
* USB output traffic indicator
  * Outgoing MIDI data
  * Outgoing CDC data
* UART input traffic indicator
  * Incoming DIN MIDI data
  * Incoming data from touchscreen (in passthrough mode only)
* UART output traffic indicator
  * Outgoing DIN MIDI data
  * Outgoing data for touchscreen (in passthrough mode only)
* BLE input traffic indicator
  * Incoming BLE MIDI data
* BLE output traffic indicator
  * Outgoing BLE MIDI data

If the indicators are present on board and defined via [YAML descriptor](https://github.com/shanteacontrols/OpenDeck/wiki/Creating-custom-board-variant), they have the following behavior once the board has been powered on:

* All LED indicators switch on and off at the same time 3 times: OpenDeck firmware about to be loaded
* All LED indicators are constantly on: OpenDeck bootloader is running. See [firmware update page](https://github.com/shanteacontrols/OpenDeck/wiki/Firmware-update-via-bootloader) for more information.
* All LED indicators are blinking: Firmware update is in progress (since firmware v7.2.0)