- [Flashing nRF52840 DK (PCA10056)](#flashing-nrf52840-dk-pca10056)
  - [Install nRF Connect](#install-nrf-connect)
  - [Getting the binary](#getting-the-binary)
  - [Flash](#flash)
- [Flashing Arduino Nano 33 BLE and Adafruit ItsyBitsy nRF52840 Express](#flashing-arduino-nano-33-ble-and-adafruit-itsybitsy-nrf52840-express)
  - [Prerequisites](#prerequisites)
    - [Programmer board pins](#programmer-board-pins)
      - [Arduino Nano 33 BLE](#arduino-nano-33-ble)
      - [Adafruit ItsyBitsy nRF52840 Express](#adafruit-itsybitsy-nrf52840-express)
  - [Flashing](#flashing)
    - [Getting the probe ID](#getting-the-probe-id)
    - [Arduino Nano 33 BLE](#arduino-nano-33-ble)
    - [Adafruit ItsyBitsy nRF52840 Express](#adafruit-itsybitsy-nrf52840-express)

## Flashing nRF52840 DK (PCA10056)

nRF52840 DK (Development kit) is a development board from Nordic Semiconductor with nRF52840 MCU on it.

![](img/nRF52840_dk.jpg)

Supported operating systems for flashing this board are:

* Any Linux distribution supporting AppImage format
* macOS 10.15+
* Windows 10+

### Install nRF Connect

To flash this board, nRF Connect application is needed. It is available for download on [this link](https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-desktop/Download#infotabs) for Linux, macOS and Windows.

### Getting the binary

Default binary is provided on [releases page](https://github.com/shanteacontrols/OpenDeck/releases). The file required for this board is `nrf52840dk.hex`. Make sure to either download the required binary before performing the next step or to prepare your own if you are using [custom board definition](https://github.com/shanteacontrols/OpenDeck/wiki/Creating-custom-board-variant).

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

## Flashing Arduino Nano 33 BLE and Adafruit ItsyBitsy nRF52840 Express

_Arduino Nano 33 BLE:_

![](https://store.arduino.cc/cdn/shop/products/ABX00069_02.front_1000x750.jpg?v=1669710010)

_Adafruit ItsyBitsy nRF52840 Express:_

![](https://cdn-shop.adafruit.com/970x728/4481-08.jpg)

These two boards are nearly identical so their flashing procedure is similar as well. Supported operating system for flashing these boards is Ubuntu only.

### Prerequisites

Follow [this page](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware) up to the "Building the firmware section". In order to flash these boards, an external programmer is required. DAPLink can be used. DAPLink is any board supporting CMSIS-DAP debug protocol. An example board (and the one used for this guide) is this:

![](https://cdn.tindiemedia.com/images/resize/iCh93sYVoV8wpTEYQPUnVJhRNIQ=/p/full-fit-in/2400x1600/i/143933/products/2022-05-17T01%3A33%3A12.198Z-%E4%B8%BB%E5%9B%BE1-1.jpg?1652728644)

This specific board is available on Tindie (no affiliation):
https://www.tindie.com/products/johnnywu/mini-daplink-debug-probe/

It's likely that any other DAPLink board will work, but the one above is the only one tested.

#### Programmer board pins

In order to flash the target board, two signals from DAPLink board need to be connected to the target board.

##### Arduino Nano 33 BLE

The required signals on this board are located on the bottom side of the board:

![](https://europe1.discourse-cdn.com/arduino/original/4X/1/a/f/1af50cd45ad3c44e48e6dba9ec610827df68defc.jpeg)

Note: since these signals are exposed as pads, and not as pins, soldering is required.

| DAPLink Pin | Target Pin |
|-------------|------------|
| TCK / CK    | SWCLK      |
| TMS / IO    | SWDIO      |

##### Adafruit ItsyBitsy nRF52840 Express

The required signals on this board are located on the bottom side of the board:

![](https://cdn-learn.adafruit.com/assets/assets/000/087/066/medium640/adafruit_products_ItsynRF_Pinouts_Back_SWD.png?1579287786)

Note: since these signals are exposed as pads, and not as pins, soldering is required.

| DAPLink Pin | Target Pin |
|-------------|------------|
| TCK / CK    | SWCLK      |
| TMS / IO    | SWDIO      |

### Flashing

Once the development environment is ready and the pins between DAPLink board and target board are connected, the firmware can be built and flashed. Make sure both the target and DAPLink boards are plugged into PC!

#### Getting the probe ID

Once the programmer (probe) is connected, run the following command inside the OpenDeck container to get its ID:

    pyocd list

The output can vary depending on the probe used, but usually looks similar to this:

```
(.venv) ubuntu@opendeck ~/workspace/OpenDeck master
> pyocd list
  #   Probe/Board             Unique ID                                          Target         
------------------------------------------------------------------------------------------------
  0   ARM DAPLink CMSIS-DAP   0700008138416c931431353236383648a5a5a5a597969908   ✖︎ stm32f103rb  
      NUCLEO-F103RB
```

The thing to note here is the Unique ID. Select it and copy it.

#### Arduino Nano 33 BLE

Execute the following command inside the container:

`make flash TARGET=nano33ble FLASH_TOOL=pyocd PROBE_ID=unique_id`

Replace the `unique_id` with the actual probe ID, for instance:

`make flash TARGET=nano33ble FLASH_TOOL=pyocd PROBE_ID=0700008138416c931431353236383648a5a5a5a597969908`

#### Adafruit ItsyBitsy nRF52840 Express

Execute the following command inside the container:

`make flash TARGET=af_ib_nrf52840 FLASH_TOOL=pyocd PROBE_ID=unique_id`

Replace the `unique_id` with the actual probe ID, for instance:

`make flash TARGET=TARGET=af_ib_nrf52840 FLASH_TOOL=pyocd PROBE_ID=0700008138416c931431353236383648a5a5a5a597969908`