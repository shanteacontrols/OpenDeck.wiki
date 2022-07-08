Supported operating systems for flashing nRF boards are:

* Any Linux distribution supporting AppImage format
* macOS 10.15+
* Windows 10+

- [Getting the binaries](#getting-the-binaries)
- [Flashing nRF52840 DK (PCA10056)](#flashing-nrf52840-dk--pca10056-)
  * [Install nRF Connect](#install-nrf-connect)
  * [Flash](#flash)

## Getting the binaries

Default binaries are provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases) with the following naming:

* nRF52840DK: `nrf52840dk.hex`

Make sure to either download the required binary (or binaries) before performing the next step or to prepare your own if you are using [custom board definition](https://github.com/shanteacontrols/OpenDeck/wiki/Creating-custom-board-variant).

## Flashing nRF52840 DK (PCA10056)

nRF52840 DK (Development kit) is a development board from Nordic Semiconductor with nRF52840 MCU on it.

![](img/nRF52840_dk.jpg)

### Install nRF Connect

To flash this board, nRF Connect application is needed. It is available for download on [this link](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-desktop/Download#infotabs) for Linux, macOS and Windows.

### Flash

_Make sure the board is plugged into PC via both micro USB ports before proceeding._

Open nRF Connect application.

![](img/nrfconnect_1.png)

Click `Install` for Programmer entry (if already installed the button reads as `Open` instead of `Install`)

Once the installation is done, Programmer tool can be opened.

![](img/nrfconnect_2.png)

Click on Select device in the upper left corner.

![](img/nrfconnect_3.png)

Select nRF52840 DK.

![](img/nrfconnect_4.png)

Click on Add file and select `nrf52840.hex` file (or your own custom name).

![](img/nrfconnect_5.png)

Click on Erase & write. Flashing will take a while. Once it is done, a new OpenDeck USB device will appear on your PC.