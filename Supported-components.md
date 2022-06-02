This page lists all possible components which are currently supported by the OpenDeck firmware. Depending on the board variant, some of the listed components may or may not be supported.

- [Buttons](#buttons)
  * [Using buttons on analog inputs](#using-buttons-on-analog-inputs)
- [Rotary encoders](#rotary-encoders)
- [Potentiometers](#potentiometers)
- [FSRs](#fsrs)
- [Single-color LEDs](#single-color-leds)
- [RGB LEDs](#rgb-leds)
- [Displays](#displays)
- [DIN MIDI](#din-midi)
- [Touchscreen](#touchscreen)
- [DMX](#dmx)

## Buttons

Button is a very simple device which has only two states: on or off. Two of the most common types of switches are momentary and sliding. Momentary is in "on" state while button is pressed. Upon release, state becomes "off". Sliding or "latching" will stay in same state until it's pressed or moved again. Note that momentary buttons can be configured to act as latching ones using Web interface (or raw SysEx).

![](img/tactile_switch.png)

Momentary switches usually have two or four pins. In four-pin configuration, two pins close to each other are actually duplicates, so there are really only two pins. When connecting, use any two pins from opposite sides. Note that button pins are interchangeable and can be connected in any order.

![](img/slide_switch.jpg)

Slide switches usually have 3 pins. Only two pins should be connected: middle and any pin from edge. Depending on which border pin is connected, button will have different state when in left or right position.

### Using buttons on analog inputs

Additional buttons on all boards with OpenDeck firmware can be connected to analog inputs. Note that analog input has to be configured as digital input in Web interface (or via raw SysEx) in order to connect button to it. Button pin connected to signal pin should be also connected to GND via 10k resistor to avoid jumping of values. See the schematic below (note: depending on the board, one of the pins will be connected either to +3V or +5V).

![](img/button_to_analog_input.png)

## Rotary encoders

Rotary encoder is a device which converts motion into a certain code (usually [Gray code](https://en.wikipedia.org/wiki/Gray_code)). Rotary encoder outputs two signals, called A and B. Those signals are 90 degree out of phase. This is called [quadrature signal](http://www.robotoid.com/appnotes/images/quad-encoding-waveform.png). Basically, encoder acts like two buttons with rapid state-switching, so in order to connect encoders on OpenDeck boards, digital inputs are used. Note that encoders, unlike buttons, cannot be connected to analog inputs. Encoder also must be enabled using Web interface (or via raw SysEx). Two inputs are needed to connect single encoder. Rotary encoder has three pins: A and B (left and right or 1 and 3) and ground connection in the middle (pin 2). Note that pins 1 and 3 can be reversed - the only thing that changes in that case is the direction of the encoder. 

![](img/rotary_encoder.jpg)

## Potentiometers

Potentiometer is a variable resistor. Depending on its position, resistance across potentiometer terminals changes which forms voltage divider. Two of the most common potentiometer types are rotary and sliding potentiometer.

![](img/rotary_potentiometer.jpg)

![](img/slide_potentiometer.jpg)

Potentiometer has three pins. On rotary potentiometers, left and right pin need to be connected to positive voltage source and ground. Those connections can be reversed, but potentiometer will change direction in that case. Middle pin is the signal. On sliding and other kinds of potentiometers, refer to datasheet to find the pinout. Recommended resistance for potentiometers on OpenDeck boards is 10k. Note that any analog input must first be enabled via Web interface (or via raw SysEx) because they are all disabled by default. Make sure that all analog inputs which don't have anything connected to them are disabled in order to avoid the board sending lots of junk values due to the floating state of unconnected input.

## FSRs

FSR stands for Force Sensitive Resistor. It is a special kind of resistor which changes resistance when force or pressure is applied to it.

![](img/fsr.jpg)

While FSR can be used as standard potentiometer, it is recommended to set analog input on which FSR is connected to FSR type in Web interface (or via raw SysEx). In that case, FSR will act as a button, with velocity being initial pressure on FSR.
FSR requires 1k resistor connected between ground and signal pin, the same way as [button connected to analog input](img/button_to_analog_input.png). While not necessary, it is also recommended to connect external 10nF capacitor between FSR signal and ground for increased stability.

## Single-color LEDs

Single-color LED is a simple component which emits light when voltage is applied through anode and cathode.

![](img/led.jpg)

Anode is usually longer of the two LED pins and cathode is shorter leg. All LED colors are supported.

## RGB LEDs

RGB LED is a combination of three LEDs. Different combinations of three colors are used to produce a new color. In order to use RGB LED, it must first be [enabled using software](https://github.com/shanteacontrols/OpenDeck/wiki/SysEx-Configuration#rgb-enable-or-disable). Note that RGB LEDs come in two configurations: one is common cathode and other is common anode. OpenDeck board supports only common cathode LEDs. In common cathode configuration, the longest LED pin connects to ground, while other three connect to positive voltage source. 

![](img/rgb_led.jpg)

RGB LEDs have four pins.

## Displays

OpenDeck firmware currently supports the following OLED displays via I2C interface (SPI isn't supported):

* SSD1306, 128x64px

![](img/display_ssd1306_128x64.jpg)

* SSD1306, 128x32px

![](img/display_ssd1306_128x32.jpg)

Note that only one display can be connected at the time.

## DIN MIDI

DIN MIDI uses a classic 5-pin round DIN connector. Many musical instruments feature the connector.

![](img/din_midi.jpg)


## Touchscreen

OpenDeck supports all [Nextion](https://nextion.tech/datasheets/) touchscreens and all [Viewtech SDW](http://viewtech.cn/products/show.php?lang=cn&id=404) displays. [Stone HMI](http://stone-hmi.com/filedownload/172795) displays are supported as well, however they are just global variant of Viewtech displays - they both have the same instruction set and work the same way even though they use different model naming.

![Nextion touchscreen display](img/nextion_touchscreen.jpg)

*Nextion touchscreen display*

Common feature for all supported touchscreens is that they interface with the microcontroller using UART, so only 2 data lines are required: Rx and Tx.

__IMPORTANT: For screens larger than 5", regardless of manufacturer, use external power supply. Larger screens draw larger amounts of current which OpenDeck boards cannot provide by themselves. Smaller screens can usually be powered directly from the board if the board provides +5V pin. Always check the screen datasheet for power requirements. Most screens are operated from +5V, however some require larger voltage.__

## DMX

DMX is mostly used to conrol stage lighting. OpenDeck firmware can work with OLA software through `usb-serial` plugin in which case DMX signal control depends on the application used (such as QLC+) - provided that the application supports OLA. Alternatively, buttons, potentiometers, encoders and FSRs can be used to manipulate values on DMX channels directly. Usually, for smaller devices a 3-pin XLR connector is used, although the standard mandates 5-pin XLR.

![](img/xlr_3pin.jpg)

![](img/xlr_5pin.jpg)
