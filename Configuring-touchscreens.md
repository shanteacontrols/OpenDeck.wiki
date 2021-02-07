OpenDeck firmware currently supports touchscreens from the following manufacturers:

* Nextion
* Stone HMI / Viewtech

Both these manufacturers offer similar solutions. They have in common the fact that their displays already come with graphics MCU so there is no need to perform heavy graphical processing in the firmware. The way these displays are controlled is via simple serial commands. They also come with easy to use graphical user interface used to create touchscreen layout.

_Note: My own experience has shown that for at least DJ purposes, resistive screens are better than capacitive ones. For this kind of need, quite often fast-paced movements towards screen are required to quickly toggle something on or off. Normally when this action is performed, finger is also quickly lifted from the screen. Sadly, capactive screens have issues registering that - often this kind of movement is done without finger being fully on the screen so that it can be registered on capacitive screen, however, on resistive screen the only thing that matters is the pressing force, therefore, they have no issues with registering those kinds of movements._

Currently supported features on these touchscreens are:

* Buttons - touch areas can be defined on touchscreen which then represent buttons in OpenDeck firmware. The firmware makes no distinction between regular, physical buttons and touchscreen buttons - [every single feature](https://github.com/paradajz/OpenDeck/wiki/Configurable-features#button-block) which is available for normal buttons is also available for touchscreen buttons. For official OpenDeck board, total supported amount of touchscreen buttons is [hardcoded to 64](https://github.com/paradajz/OpenDeck/blob/master/targets/opendeck2.yml#L15). Web interface will simply append total number of supported touchscreen buttons to the total number of supported physical buttons, so configuration is exactly the same as for physical buttons.

* Indicators - Images on touchscreen can be designed in a way so that there's an "off" screen and "on" screen. Off screen contains elements in "off" state and "on" screen contains elements in "on" state. This scheme can be used to simulate LED behavior. It's important that the elements on both screens are in equal X/Y coordinates in order for this feature to work correctly. See [images for Cardamom controller](https://github.com/paradajz/OpenDeck/tree/master/src/application/io/touchscreen/images/cardamom) as an example of this. As with buttons, firmware makes no distinction between physical LEDs and indicators on touchscreen, so [all available LED options](https://github.com/paradajz/OpenDeck/wiki/Configurable-features#led-block) (except for fading and RGB) are also available for touchscreen indicators. As with buttons, Web interface will simply append total number of supported touchscreen indicators to the total number of available LEDs, so configuration is exactly the same as for physical LEDs.

## Nextion

Each Nextion display has the same instruction set and as far the way they are controlled is concerned, they are all the same. For this reason OpenDeck firmware supports the [entire Nextion line](https://nextion.tech/datasheets/). They come in various sizes and most of them are available as both resistive and capacitive models.

To start creating the interface for these screens, first download the [Nextion editor](https://nextion.tech/nextion-editor/#section1). Sadly the editor is available for Windows only. All my attempts to make it run through [WINE](https://www.winehq.org/) have failed, so Windows is a hard requirement for this.

Once the editor is installed, create a new project from the File menu.

![](img/nextion_01.png)

On the next screen, choose your Nextion model and screen orientation.

![](img/nextion_02.png)

![](img/nextion_03.png)

After these steps are done, blank project is created. To add images to the project, click on "+" sign in the "Picture" section below the Toolbox. Make sure the added images have the same resolution as the touchscreen which is being used.

![](img/nextion_04.png)

After the images have been added, they will be shown in the same section.

![](img/nextion_05.png)

Nextion editor has the concept of "pages". Each page is actually a screen on the touchscreen. By default, a single, blank page is created automatically for each new project called "page0". OpenDeck firmware actually ignores the first screen on touchscreen and jumps to second screen once the firmware is loaded. This way it's very easy to tell whether the communication with the display is working or not. First page can be just a static image, like a logo, or it can be left blank. In case image is used, configure the "sta" page attribute to "image" value. Once this is selected, a list of images added previously will appear. Only one can be selected.

![](img/nextion_06.png)

Next, click on "+" sign on the "Page" section to add new page.

For all other pages, make sure to set "sta" atribute to "no background". Otherwise, screen will first load background and then user image which will slow down its response.

![](img/nextion_13.png)

To add a picture to a page, click on "Picture" element in the toolbox.

![](img/nextion_07.png)

Picture element called "pic0" will be selected by default. Click on "pic" attribute to select the picture this element will contain and select one of the previously added pictures. Once that is done, full-screen image will appear.

![](img/nextion_08.png)

To add a button to a page, click on "Hotspot" element in the toolbox.

![](img/nextion_09.png)

New element will appear on the page called "m0" which can be dragged around and resized. Place it in a location where your button is located and size it properly.

![](img/nextion_10.png)

Make sure that "Send component ID" option is turned off for both "Touch press event" and "Touch release event".

In order to make this element act like a button in OpenDeck firmware, a custom command is used which must be typed in both "Touch press event" and "Touch release event" text boxes.

For touch press event, the following command shall be used:
`printh 65 01 <button_index> ff ff ff`

For touch release event, the following command shall be used:
`printh 65 00 <button_index> ff ff ff`

Make sure button index is unique for each added "Hotspot" element.

To make indicator/LED simulation work, a new page should be added with picture element. The image must have exact same layout as the original image, just with elements in either on or off state, depending in which state they are in the first image.

![](img/nextion_12.png)

There is nothing else to configure in the editor for this feature to work.

Once the layout is done, click on upload button in the toolbar.

![](img/nextion_14.png)

A new dialog will appear. COM port on which the screen is connected should be selected. Ignore the baud rate setting here - Nextion GUI will set it to the value configured on the display automatically.

![](img/nextion_15.png)

A USB to serial device is needed in order to connect the screen to the PC. STM32-based OpenDeck boards support CDC mode in which the board acts as serial bridge. This mode can be used to achieve communication with Nextion GUI and screen. For other boards, recommended way of connecting the screen to a serial port is using the CP2102 USB module, but any other TTL UART module will work as well.

Finally, set the correct baud rate on the touchscreen. In order to do so, click on Debug icon located on toolbar:

![](img/nextion_16.png)

After that, perform the following steps

* Send command to: Nextion Device
* Com Port: Auto search (or the COM port on which the touchscreen is connected)
* Click connect (status bar will display connection info on successful connection)
* Type the following into Instruction Input Area:
  * bauds=115200
  * baud=115200
* Click on Run all commands
* Click on disconnect

![](img/nextion_17.png)