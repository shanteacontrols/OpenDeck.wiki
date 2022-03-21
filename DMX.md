DMX512 (just DMX in further text) is a standard for digital communication networks that are commonly used to control lighting and effects. Since DMX is a protocol based on asynchronous serial communication, it is supported by the OpenDeck firmware via UART peripheral on most boards. If unsure, check the [target](https://github.com/shanteacontrols/OpenDeck/tree/master/config/target) directory and see if `dmx` sub-key is specified under `uart` key in YAML configuration. If it is, it is supported by the target board.

- [Hardware](#hardware)
- [Controlling the DMX](#controlling-the-dmx)
  * [On-board components](#on-board-components)
  * [Raw SysEx](#raw-sysex)
  * [OLA](#ola)
    + [Ubuntu](#ubuntu)

## Hardware

None of the currently supported OpenDeck boards feature the required DMX circuitry on-board, so it needs to be added manually. Required parts and schematics are available under [here](https://github.com/shanteacontrols/OpenDeck/wiki/Connecting-components-to-OpenDeck#5). Pinouts for each supported board can be found [here](https://github.com/shanteacontrols/OpenDeck/wiki/Connecting-components-to-OpenDeck#dmx).

## Controlling the DMX

OpenDeck currently supports three methods of controlling the DMX output:

* Via components connected to the board
* Via raw SysEx sent to the board
* Via OLA software on macOS and Linux

In order to use DMX, it must be enabled in the OpenDeck interface first:

![](img/dmx_enable.png)

If the toggle isn't available, DMX isn't supported. Enabling the DMX toggle will start sending DMX data on serial port immediately. Initially, all sent values will be zero.


### On-board components

The following components can be used to control the DMX output:

* Buttons - Can only sent a single DMX value for specified channel on press only.
* Analog inputs - Can send any DMX value for specified channel with configurable minimum and maximum range, just like for normal MIDI values.
* Encoders - Can send any DMX value for specified channel with configurable acceleration just like for normal MIDI values.

The screenshots below show the components when configured with DMX message type.

![](img/dmx_button.png)

![](img/dmx_analog.png)

![](img/dmx_encoder.png)

### Raw SysEx

DMX channels can be controlled via SysEx protocol used for the OpenDeck configuration. The protocol is documented in detail on [this page](https://github.com/shanteacontrols/OpenDeck/wiki/SysEx-Configuration), and DMX section specifically can be found [here](https://github.com/shanteacontrols/OpenDeck/wiki/SysEx-Configuration#dmx-channels).

As an example, to set DMX channel 10 to value 100, the following SysEx command shall be used:

`F0 00 53 43 00 00 01 00 00 04 00 0A 00 64 F7`

* `MESSAGE_STATUS`: `0` (Request)
* `MESSAGE_PART`: `0`
* `WISH`: `SET` (`1`)
* `AMOUNT`: `SINGLE` (`0`)
* `BLOCK`: `0` (Global)
* `SECTION`: `4` (DMX channels)
* `INDEX MSB`: `0`
* `INDEX LSB`: `0A`
* `NEW_VALUE MSB`: `0`
* `NEW_VALUE LSB`: `64`

* Request: `F0 00 53 43 00 00 01 00 04 00 00 00 00 01 F7`

Dealing with values greater than 127 in SysEx is explained [here](https://github.com/shanteacontrols/OpenDeck/wiki/SysEx-Configuration#value-size-request).

### OLA

OLA (Open Lighting Architecture) is a framework used to control various lightning equipment. OLA implements interface which various lighting software can use (such as QLC+), so each software which supports OLA doesn't need to have its own drivers for various devices, but can rely on OLA instead. OpenDeck plugin has been written for OLA and it's currently [pending merging](https://github.com/OpenLightingProject/ola/pull/1746). Since the support is not merged yet, OLA needs to be compiled manually in order to use OpenDeck with it. Note: OLA runs on macOS and Linux, but not on Windows.

#### Ubuntu

In order to compile OLA on Ubuntu 20.04 (the only tested version), several packages are required. Run the following commands from terminal to download the necessary packages (select the entire block and paste in into terminal):

```
sudo apt install -y \
git \
bison \
flex \
libcppunit-dev \
protobuf-compiler \
libprotoc-dev \
make \
g++ \
autoconf \
libtool \
ccache \
uuid-dev \
libprotobuf-dev \
libftdi-dev \
libftdi1 \
libusb-1.0-0-dev \
liblo-dev \
libavahi-glib1 \
libncurses5-dev \
libmicrohttpd-dev \
pkg-config
```

Run the following commands from terminal to clone the OLA repository and compile it (select the entire block and paste in into terminal):

```
git clone https://github.com/paradajz/ola.git && \
cd ola && \
mkdir -p $HOME/lock && \
autoreconf -i && \
./configure --with-uucp-lock=$HOME/lock && \
make && \
sudo make install && \
sudo ldconfig
```

Finally, edit the following file so that the OpenDeck boards are discoverable under OLA (this needs to be done only once):

`~/.ola/ola-usbserial.conf`

Make sure the lines starting with `device_prefix` look like this:

```
device_prefix = ttyACM
device_prefix = cu.usbserial-
```

Other lines are not important and should be left as-is.

Finally, to start OLA daemon, run the following command in terminal:

```
olad -l3
```

This will start the OLA daemon. If DMX is enabled, OLA should find it. This is an example line in OLA log if the board has been detected:

```
olad/plugin_api/DeviceManager.cpp:105: Installed device: Shantea Controls - rooibos:5-004D0035
```

Once the OLA has been started, a graphical control panel is available via web browser on the following address: [http://localhost:9090/ola.html](http://localhost:9090/ola.html). Here, OpenDeck, or any other connected device can be added so specific DMX "universe". Please refer to the official OLA documentation for more info. To add OpenDeck board to universe 1 as an example, first click on "Add Universe" button in the control panel.

![](img/dmx_ola_add_universe.png)

If the OpenDeck device has been detected, it will be listed.

![](img/dmx_ola_add_universe_list.png)

Select the device, assign it to universe (1 in this case) and name it (name is arbitrary). After that, click on Add Universe.

![](img/dmx_ola_universe_added.png)

Once the device is assigned to an universe, it will be available in any application which supports OLA. As an example, screenshot below shows QLC+ with OLA plugin. Universe 1 is selected as an output, so any data QLC+ sends will be routed to OLA, and then OLA will route it to the device.

![](img/dmx_qlc+.png)
