OpenDeck supports optional on-board LED indicators for transport traffic and
boot state. There are several indicator types:

* USB
  * Input:
    * Incoming MIDI data
  * Output:
    * Outgoing MIDI data
* DIN
  * Input:
    * Incoming DIN MIDI data
  * Output
    * Outgoing DIN MIDI data
* BLE
  * Input:
    * Incoming BLE MIDI data
  * Output:
    * Outgoing BLE MIDI data
* Network
  * Input:
    * Incoming network data
  * Output:
    * Outgoing network data
  * Network up (when fitted):
    * On while the board has an IPv4 address

If the indicators are present on the target and enabled in the board configuration, they behave as follows:

* Normal application boot:
  * After the application finishes initialization, the traffic indicators flash on and off 3 times.
  * After that startup animation, traffic indicators stay off until traffic is detected.
* Application runtime:
  * USB input/output, DIN input/output, BLE input/output, and network input/output indicators light briefly on matching traffic.
* Active configuration session:
  * While the Web configurator or SysEx configuration session is open, indicator behavior is inverted: traffic briefly turns the relevant indicator off instead of on.
  * After the configuration session closes, traffic indicators return to their normal idle-off state. The network-up indicator follows the board’s IPv4 status.
* Bootloader mode:
  * When the board is in the bootloader mode, all indicators are turned on continuously.
  * This happens for software bootloader requests, hardware bootloader requests, or when the application image is invalid.
  * See [firmware update page](https://github.com/shanteacontrols/OpenDeck/wiki/Firmware-update-via-bootloader) for more information.
* Firmware update in bootloader:
  * Once a firmware update starts, all indicators blink together until the bootloader reboots into the application.
