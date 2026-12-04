This page lists all possible components which are currently supported by the OpenDeck firmware. Depending on the board variant, some of the listed components may or may not be supported.

- [Switches](#switches)
  * [Using switches on analog inputs](#using-switches-on-analog-inputs)
- [Rotary encoders](#rotary-encoders)
- [Potentiometers](#potentiometers)
- [FSRs](#fsrs)
- [Digital outputs](#digital-outputs)
- [LED strips](#led-strips)
- [Displays](#displays)
- [Sensors](#sensors)
- [DIN MIDI](#din-midi)
- [Touchscreen](#touchscreen)

## Switches

A switch is a very simple device which has only two states: on or off. Two of the most common types are momentary push buttons and sliding/toggle switches. A momentary switch is in the "on" state while it is pressed. Upon release, the state becomes "off". A sliding or "latching" switch stays in the same state until it is pressed or moved again. Note that momentary switches can be configured to act as latching ones using the Web interface (or raw SysEx).

![](img/tactile_switch.png)

Momentary switches usually have two or four pins. In four-pin configuration, two pins close to each other are actually duplicates, so there are really only two pins. When connecting, use any two pins from opposite sides. Note that switch pins are interchangeable and can be connected in any order.

![](img/slide_switch.jpg)

Slide switches usually have 3 pins. Only two pins should be connected: middle and any pin from edge. Depending on which border pin is connected, the switch will have different state when in left or right position.

### Using switches on analog inputs

Additional switches on all boards with OpenDeck firmware can be connected to analog inputs. In the configurator, enable the analog input and set its type to **Switch**, then configure its action in [Basic inputs](https://github.com/shanteacontrols/OpenDeck/wiki/Configurable-features#basic-inputs). The same settings are available through SysEx. The switch pin connected to the signal pin should also be connected to GND through a 10k resistor to avoid jumping values. See the schematic below (note: depending on the board, one of the pins will be connected either to +3V or +5V).

![](img/button_to_analog_input.png)

## Rotary encoders

A rotary encoder is a device which converts motion into a certain code, usually [Gray code](https://en.wikipedia.org/wiki/Gray_code). A rotary encoder outputs two signals, called A and B. Those signals are 90 degrees out of phase. This is called a [quadrature signal](http://www.robotoid.com/appnotes/images/quad-encoding-waveform.png). Basically, an encoder acts like two switches with rapid state switching, so digital inputs are used to connect encoders on OpenDeck boards. Note that encoders, unlike switches, cannot be connected to analog inputs. The encoder must also be enabled using the Web interface (or via raw SysEx). Two inputs are needed to connect a single encoder. A rotary encoder has three pins: A and B (left and right or 1 and 3) and a ground connection in the middle (pin 2). Note that pins 1 and 3 can be reversed; the only thing that changes in that case is the direction of the encoder.

![](img/rotary_encoder.jpg)

## Potentiometers

A potentiometer is a variable resistor. Depending on its position, the resistance across the potentiometer terminals changes, which forms a voltage divider. Two of the most common potentiometer types are rotary and sliding potentiometers.

![](img/rotary_potentiometer.jpg)

![](img/slide_potentiometer.jpg)

A potentiometer has three pins. On rotary potentiometers, the left and right pins need to be connected to a positive voltage source and ground. Those connections can be reversed, but the potentiometer direction changes in that case. The middle pin is the signal. On sliding and other kinds of potentiometers, refer to the datasheet to find the pinout. The recommended resistance for potentiometers on OpenDeck boards is 10k. Note that any analog input must first be enabled via the Web interface (or via raw SysEx) because they are all disabled by default. Make sure that all analog inputs which do not have anything connected to them are disabled in order to avoid the board sending lots of junk values due to the floating state of an unconnected input.

## FSRs

FSR stands for Force Sensitive Resistor. It is a special kind of resistor which changes resistance when force or pressure is applied to it.

![](img/fsr.jpg)

While FSR can be used as standard potentiometer, it is recommended to set analog input on which FSR is connected to FSR type in Web interface (or via raw SysEx). In that case, FSR will act as a pressure-sensitive note source, with velocity being initial pressure on FSR.
FSR requires 1k resistor connected between ground and signal pin, the same way as [switch connected to analog input](img/button_to_analog_input.png). While not necessary, it is also recommended to connect external 10nF capacitor between FSR signal and ground for increased stability.

## Digital outputs

Digital outputs are outputs controlled by OpenDeck. They are commonly used with single-color LEDs, but can also drive other output hardware if the board electronics are suitable for the connected load. On the hardware not supporting PWM, any level above `0%` is treated as on.

A single-color LED is a simple component which emits light when voltage is applied through anode and cathode.

![](img/led.jpg)

Anode is usually longer of the two LED pins and cathode is shorter leg. All LED colors are supported.

## LED strips

WS2812-compatible RGB and RGBW strips chain individually addressable pixels on a single data pin. See [LED strips](LED-strips) for wiring and configuration.

## Displays

OpenDeck firmware currently supports the following OLED displays via I2C interface (SPI isn't supported):

* SSD1306, 128x64px

![](img/display_ssd1306_128x64.jpg)

* SSD1306, 128x32px

![](img/display_ssd1306_128x32.jpg)

Note that only one display can be connected at the time.

## Sensors

OpenDeck firmware supports various I2C sensors for OSC output. Sensor
support is intended for network-enabled boards where OSC is available.
Each sensor connects to the I2C pins. For pinouts refer to the specific
board in this wiki.

### APDS-9960

APDS-9960 is a proximity, ambient light, RGB color, and gesture sensor.

Supported OSC outputs:

* Proximity
* Ambient light
* RGB
* Gesture

### BNO085

BNO085 is a 9-DOF IMU with on-chip sensor fusion.

Supported OSC outputs:

* Quaternion
* Euler angles
* Gyroscope
* Linear acceleration
* Gravity

### CAP1188

CAP1188 is an 8-channel capacitive touch sensor. OpenDeck publishes each touch
input as an OSC on/off state.

### VL53L4CX

VL53L4CX is a single-zone time-of-flight distance sensor.

Supported OSC outputs:

* Raw distance in millimeters
* Calibrated normalized distance

### VL53L5CX

VL53L5CX is a multi-zone time-of-flight distance sensor. OpenDeck supports both
4x4 and 8x8 ranging modes.

Supported OSC outputs:

* Distance grid rows
* Nearest zone
* Centroid
* Presence

## DIN MIDI

DIN MIDI uses a classic 5-pin round DIN connector. Many musical instruments feature the connector.

![](img/din_midi.jpg)

## Touchscreen

OpenDeck supports all [Nextion](https://nextion.tech/datasheets/) touchscreen displays.

![Nextion touchscreen display](img/nextion_touchscreen.jpg)

*Nextion touchscreen display*

Common feature for all supported touchscreens is that they interface with the microcontroller using UART, so only 2 data lines are required: Rx and Tx.

__IMPORTANT: For screens larger than 5", regardless of manufacturer, use external power supply. Larger screens draw larger amounts of current which OpenDeck boards cannot provide by themselves. Smaller screens can usually be powered directly from the board if the board provides +5V pin. Always check the screen datasheet for power requirements. Most screens are operated from +5V, however some require larger voltage.__
