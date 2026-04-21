Boards that already have OpenDeck installed can update firmware through the built-in bootloader, without using a separate flashing tool for normal upgrades on targets that enable bootloader firmware upload. MCUboot runs first after reset and validates the application image before starting it. The OpenDeck bootloader is the recovery/update image and has two jobs:

* It applies staged firmware updates uploaded by the running application.
* On targets with bootloader DFU enabled, it accepts a firmware update stream over WebUSB or network WebSockets and writes the new application image to flash.

- [Bootloader entry](#bootloader-entry)
  * [Software-based entry](#software-based-entry)
    + [Web UI](#web-ui)
    + [SysEx](#sysex)
  * [Hardware-based entry](#hardware-based-entry)
- [Firmware upload](#firmware-upload)
  * [Staged network update](#staged-network-update)
  * [Bootloader DFU update](#bootloader-dfu-update)

## Bootloader entry

The board stays in bootloader mode for one of these reasons:

* software request from the running application
* hardware trigger on boards that expose one
* invalid or missing application image

If the board stays in bootloader mode, all supported integrated indicators are turned on continuously. Once a firmware update session starts, those indicators blink together until the bootloader reboots into the application.

### Software-based entry

To reboot the board into bootloader mode through software, either use the Web configurator or send the dedicated SysEx custom request directly.

#### Web UI

In the `Hardware settings` section of the Web configurator, open the `Firmware update` section.

![](img/btldr_webui_1.png)

Click `Bootloader mode` to schedule a reboot into the bootloader. The running firmware acknowledges the request first, then reboots into the bootloader `1000 ms` later.

`Check for updates` can be used to look for newer firmware releases. Current firmware-update packages for the OpenDeck bootloader are `dfu.bin` files.

![](img/btldr_webui_2.png)

For USB bootloader entry, the configurator returns to the home page after the
reboot request. Open USB firmware update from the home page and connect the DFU
device when it appears.

For network bootloader entry, the configurator also returns to the home page.
Connect again using the board IP address or the default mDNS name. Do not use a
custom application mDNS hostname, because the bootloader does not read the
application database.

If the board is already connected in bootloader mode, the configurator shows the
firmware-upload interface:

![](img/btldr_webui_3.png)

If the board is connected over USB and the browser has not paired with the
bootloader device yet, click `Connect DFU device` first. On network targets,
enter the board hostname or IP address.

![](img/btldr_webui_4.png)

After a successful connection, the `Update Firmware` button is shown.

![](img/btldr_webui_5.png)

After that, select the generated `dfu.bin` firmware file. The configurator
uploads the DFU stream over the active bootloader transport. When the update
finishes, the configurator shows a completion dialog and returns to the home
page.

Before and during the update the bootloader can report status messages such as:

* `Software bootloader request`
* `Hardware bootloader request`
* `Application image invalid`
* `WebUSB connected`
* `Bootloader WebSockets DFU endpoint started`
* `Firmware update started`
* `Firmware update complete, rebooting`

On successful completion, the bootloader reboots back into the application about
`1000 ms` after finalization.

#### SysEx

See the [bootloader mode section](https://github.com/shanteacontrols/OpenDeck/wiki/SysEx-Configuration#bootloader-mode) in the SysEx page.

### Hardware-based entry

Hardware-based bootloader entry can still be used when the application is
missing or invalid. Exact wiring depends on the board. Official OpenDeck boards
expose the bootloader-entry trigger on the documented `BTLDR` header or button
for that revision. Other targets document their recovery input on the target
wiki page.

Use the following general procedure:

1. Disconnect power from the board.
2. Assert the hardware bootloader trigger for that target.
3. Reconnect power or reset the board while keeping the trigger asserted.
4. Verify that the board is in bootloader mode. Supported integrated indicators will be on continuously.
5. Release or disconnect the hardware trigger after the board has entered bootloader mode.

The hardware trigger is configured in the target's `bootloader.overlay`.

## Firmware upload

OpenDeck firmware update packages are generated as `dfu.bin` files. They contain
the signed application payload wrapped with OpenDeck DFU metadata so the running
application or bootloader can reject malformed packages or packages for the
wrong target.

### Staged network update

Some network targets support staged update from the running application. On
those targets, when the configurator is connected over the normal network
configuration endpoint, the `Firmware update` section shows `Update Firmware`
directly.

Selecting a `dfu.bin` file uploads it into the target's staged update flash
area. After the upload completes, the application reboots into the OpenDeck
bootloader. The bootloader consumes the staged image, writes it to the
application slot, and reboots back into the application.

After the configurator reports completion, it returns to the home page. Connect
to the device again after it has booted the updated application.

### Bootloader DFU update

Targets that do not support staged update, or targets that are already in
bootloader mode, use bootloader DFU directly. In this mode the bootloader writes
the incoming `dfu.bin` stream to the application slot over WebUSB or network
WebSockets.

For USB DFU, connect the browser to the `OpenDeck DFU` WebUSB device before
selecting the file. For network DFU, connect to the bootloader using the board
IP address or default mDNS name.
