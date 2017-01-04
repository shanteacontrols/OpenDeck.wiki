This section will explain how to connect various components to OpenDeck board.

* [Buttons](#buttons)
* [Rotary encoders](#rotary-encoders)
* [Potentiometers](#potentiometers)
* [FSRs](#fsrs)
* [Single-color LEDs](#single-color-leds)
* [RGB LEDs](#rgb-leds)

## Buttons

Button is a very simple device which has only two states: on or off. Two of the most common types of switches are momentary and sliding. Momentary is in "on" state while button is pressed. Upon release, state becomes "off". Sliding or "latching" will stay in same state until it's pressed or moved again. Note that momentary buttons [can be configured](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#type) to act as latching ones in software.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/tactile_switch.png)

Momentary switches usually have two or four pins. In four-pin configuration, two pins close to each other are actually duplicates, so there are really only two pins. When connecting, use any two pins from opposite sides.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/slide_switch.jpg)

Slide switches usually have 3 pins. Only two pins should be connected: middle and any pin from edge. Depending on which border pin is connected, button will have different state when in left or right position.

Buttons are connected to pin headers marked IH1-IH8 on board. A total of 64 buttons can be connected to those inputs. Table below displays pins on which buttons should be connected on OpenDeck board. Note that button pins are interchangeable and can be connected in any order.

| Button ID | Pin 1 | Pin 2 | 
|-----------|-------|-------| 
| 0         | R1    | C1    | 
| 1         | R1    | C2    | 
| 2         | R1    | C3    | 
| 3         | R1    | C4    | 
| 4         | R1    | C5    | 
| 5         | R1    | C6    | 
| 6         | R1    | C7    | 
| 7         | R1    | C8    | 
| 8         | R2    | C1    | 
| 9         | R2    | C2    | 
| 10        | R2    | C3    | 
| 11        | R2    | C4    | 
| 12        | R2    | C5    | 
| 13        | R2    | C6    | 
| 14        | R2    | C7    | 
| 15        | R2    | C8    | 
| 16        | R3    | C1    | 
| 17        | R3    | C2    | 
| 18        | R3    | C3    | 
| 19        | R3    | C4    | 
| 20        | R3    | C5    | 
| 21        | R3    | C6    | 
| 22        | R3    | C7    | 
| 23        | R3    | C8    | 
| 24        | R4    | C1    | 
| 25        | R4    | C2    | 
| 26        | R4    | C3    | 
| 27        | R4    | C4    | 
| 28        | R4    | C5    | 
| 29        | R4    | C6    | 
| 30        | R4    | C7    | 
| 31        | R4    | C8    | 
| 32        | R5    | C1    | 
| 33        | R5    | C2    | 
| 34        | R5    | C3    | 
| 35        | R5    | C4    | 
| 36        | R5    | C5    | 
| 37        | R5    | C6    | 
| 38        | R5    | C7    | 
| 39        | R5    | C8    | 
| 40        | R6    | C1    | 
| 41        | R6    | C2    | 
| 42        | R6    | C3    | 
| 43        | R6    | C4    | 
| 44        | R6    | C5    | 
| 45        | R6    | C6    | 
| 46        | R6    | C7    | 
| 47        | R6    | C8    | 
| 48        | R7    | C1    | 
| 49        | R7    | C2    | 
| 50        | R7    | C3    | 
| 51        | R7    | C4    | 
| 52        | R7    | C5    | 
| 53        | R7    | C6    | 
| 54        | R7    | C7    | 
| 55        | R7    | C8    | 
| 56        | R8    | C1    | 
| 57        | R8    | C2    | 
| 58        | R8    | C3    | 
| 59        | R8    | C4    | 
| 60        | R8    | C5    | 
| 61        | R8    | C6    | 
| 62        | R8    | C7    | 
| 63        | R8    | C8    | 

Additional buttons can be connected to analog inputs. In that case, button connected to first analog input has ID 64, since 63 is last ID when using regular digital inputs. Note that analog input has to be [converted to digital input](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#button) in software in order to connect button to it. Analog inputs are marked AH1-AH8 on board. Table below shows button IDs and pins on which to connect buttons on analog inputs (button pins are interchangeable).

| Button ID | Pin 1 | Pin 2 | 
|-----------|-------|-------| 
| 64        | AS1   | A+    | 
| 65        | AS2   | A+    | 
| 66        | AS3   | A+    | 
| 67        | AS4   | A+    | 
| 68        | AS5   | A+    | 
| 69        | AS6   | A+    | 
| 70        | AS7   | A+    | 
| 71        | AS8   | A+    | 
| 72        | AS9   | A+    | 
| 73        | AS10  | A+    | 
| 74        | AS11  | A+    | 
| 75        | AS12  | A+    | 
| 76        | AS13  | A+    | 
| 77        | AS14  | A+    | 
| 78        | AS15  | A+    | 
| 79        | AS16  | A+    | 
| 80        | AS17  | A+    | 
| 81        | AS18  | A+    | 
| 82        | AS19  | A+    | 
| 83        | AS20  | A+    | 
| 84        | AS21  | A+    | 
| 85        | AS22  | A+    | 
| 86        | AS23  | A+    | 
| 87        | AS24  | A+    | 
| 88        | AS25  | A+    | 
| 89        | AS26  | A+    | 
| 90        | AS27  | A+    | 
| 91        | AS28  | A+    | 
| 92        | AS29  | A+    | 
| 93        | AS30  | A+    | 
| 94        | AS31  | A+    | 
| 95        | AS32  | A+    | 


## Rotary encoders

Rotary encoder is a device which converts motion into a certain code (usually [Gray code](https://en.wikipedia.org/wiki/Gray_code)). Rotary encoder outputs two signals, called A and B. Those signals are 90 degree out of phase. This is called [quadrature signal](http://www.robotoid.com/appnotes/images/quad-encoding-waveform.png). Basically, encoder acts like two buttons with rapid state-switching, so in order to connect encoders on OpenDeck boards, digital inputs are used. Encoder also must be [enabled using software](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#enable-or-disable). Two inputs are needed to connect single encoder. Since OpenDeck supports 64 digital inputs, 32 is the maximum number of encoders which can be used. Note that encoders, unlike buttons, cannot be connected to analog inputs.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/rotary_encoder.jpg)

Rotary encoder has three pins: A and B (left and right or 1 and 3) and ground connection in the middle (pin 2). Table below shows pins used to connect encoder on OpenDeck board. Note that pins 1 and 3 can be reversed - the only thing that changes in that case is the direction of the encoder. Encoders are connected to same pin headers are buttons (IH1-IH8).

| Encoder ID | Pin 1 | Pin 2 | Pin 3 | 
|------------|-------|-------|-------| 
| 0          | R1    | C1    | R2    | 
| 1          | R3    | C1    | R4    | 
| 2          | R5    | C1    | R6    | 
| 3          | R7    | C1    | R8    | 
| 4          | R1    | C2    | R2    | 
| 5          | R3    | C2    | R4    | 
| 6          | R5    | C2    | R6    | 
| 7          | R7    | C2    | R8    | 
| 8          | R1    | C3    | R2    | 
| 9          | R3    | C3    | R4    | 
| 10         | R5    | C3    | R6    | 
| 11         | R7    | C3    | R8    | 
| 12         | R1    | C4    | R2    | 
| 13         | R3    | C4    | R4    | 
| 14         | R5    | C4    | R6    | 
| 15         | R7    | C4    | R8    | 
| 16         | R1    | C5    | R2    | 
| 17         | R3    | C5    | R4    | 
| 18         | R5    | C5    | R6    | 
| 19         | R7    | C5    | R8    | 
| 20         | R1    | C6    | R2    | 
| 21         | R3    | C6    | R4    | 
| 22         | R5    | C6    | R6    | 
| 23         | R7    | C6    | R8    | 
| 24         | R1    | C7    | R2    | 
| 25         | R3    | C7    | R4    | 
| 26         | R5    | C7    | R6    | 
| 27         | R7    | C7    | R8    | 
| 28         | R1    | C8    | R2    | 
| 29         | R3    | C8    | R4    | 
| 30         | R5    | C8    | R6    | 
| 31         | R7    | C8    | R8    | 


## Potentiometers

Potentiometer is a variable resistor. Depending on its position, resistance across potentiometer terminals changes which forms voltage divider. Two of the most common potentiometer types are rotary and sliding potentiometer. OpenDeck supports a total of 32 potentiometers.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/rotary_potentiometer.jpg)

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/slide_potentiometer.jpg)

Potentiometer has three pins. On rotary potentiometers, left and right pin need to be connected to positive voltage source and ground. Those connections can be reversed, but potentiometer will change direction in that case. Middle pin is the signal. On sliding and other kinds of potentiometers, refer to datasheet to find the pinout. When using potentiometers, it is recommended to use external 10nF capacitor between A- and signal of potentiometer in order to increase its stability. Pin headers for analog inputs are marked AH1-AH8 on board. Table below shows correct way of connecting potentiometers to OpenDeck board.

| Potentiometer ID | Pin 1 | Pin 2 | Pin 3 | 
|------------------|-------|-------|-------| 
| 0                | A-    | AS1   | A+    | 
| 1                | A-    | AS2   | A+    | 
| 2                | A-    | AS3   | A+    | 
| 3                | A-    | AS4   | A+    | 
| 4                | A-    | AS5   | A+    | 
| 5                | A-    | AS6   | A+    | 
| 6                | A-    | AS7   | A+    | 
| 7                | A-    | AS8   | A+    | 
| 8                | A-    | AS9   | A+    | 
| 9                | A-    | AS10  | A+    | 
| 10               | A-    | AS11  | A+    | 
| 11               | A-    | AS12  | A+    | 
| 12               | A-    | AS13  | A+    | 
| 13               | A-    | AS14  | A+    | 
| 14               | A-    | AS15  | A+    | 
| 15               | A-    | AS16  | A+    | 
| 16               | A-    | AS17  | A+    | 
| 17               | A-    | AS18  | A+    | 
| 18               | A-    | AS19  | A+    | 
| 19               | A-    | AS20  | A+    | 
| 20               | A-    | AS21  | A+    | 
| 21               | A-    | AS22  | A+    | 
| 22               | A-    | AS23  | A+    | 
| 23               | A-    | AS24  | A+    | 
| 24               | A-    | AS25  | A+    | 
| 25               | A-    | AS26  | A+    | 
| 26               | A-    | AS27  | A+    | 
| 27               | A-    | AS28  | A+    | 
| 28               | A-    | AS29  | A+    | 
| 29               | A-    | AS30  | A+    | 
| 30               | A-    | AS31  | A+    | 
| 31               | A-    | AS32  | A+    | 


## FSRs

FSR stands for Force Sensitive Resistor. It is a special kind of resistor which changes resistance when force or pressure is applied to it. FSR is the only component which requires external component when connecting it to OpenDeck board. OpenDeck supports a total of 32 FSRs.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/fsr.jpg)

FSR has two pins. One pin should be connected to positive voltage on analog inputs (marked + on board). Second pin should be connected to analog input. FSR also requires 1k resistor connected between ground (A-) and signal pin. While not necessary, it is also recommended to connect external 10nF capactitor between FSR signal and ground (A-) for increased stability. While FSR can be used as standard potentiometer, it is recommended to set analog input on which FSR is connected to [FSR type](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#fsr). In that case, FSR will act as a button, with velocity being initial pressure on FSR. Table below shows correct way of connecting FSRs to OpenDeck board.

| FSR ID | Pin 1 | Pin 2 | Pin 2                | 
|--------|-------|-------|----------------------| 
| 0      | A+    | AS1   | A- with 1k resistor | 
| 1      | A+    | AS2   | A- with 1k resistor | 
| 2      | A+    | AS3   | A- with 1k resistor | 
| 3      | A+    | AS4   | A- with 1k resistor | 
| 4      | A+    | AS5   | A- with 1k resistor | 
| 5      | A+    | AS6   | A- with 1k resistor | 
| 6      | A+    | AS7   | A- with 1k resistor | 
| 7      | A+    | AS8   | A- with 1k resistor | 
| 8      | A+    | AS9   | A- with 1k resistor | 
| 9      | A+    | AS10  | A- with 1k resistor | 
| 10     | A+    | AS11  | A- with 1k resistor | 
| 11     | A+    | AS12  | A- with 1k resistor | 
| 12     | A+    | AS13  | A- with 1k resistor | 
| 13     | A+    | AS14  | A- with 1k resistor | 
| 14     | A+    | AS15  | A- with 1k resistor | 
| 15     | A+    | AS16  | A- with 1k resistor | 
| 16     | A+    | AS17  | A- with 1k resistor | 
| 17     | A+    | AS18  | A- with 1k resistor | 
| 18     | A+    | AS19  | A- with 1k resistor | 
| 19     | A+    | AS20  | A- with 1k resistor | 
| 20     | A+    | AS21  | A- with 1k resistor | 
| 21     | A+    | AS22  | A- with 1k resistor | 
| 22     | A+    | AS23  | A- with 1k resistor | 
| 23     | A+    | AS24  | A- with 1k resistor | 
| 24     | A+    | AS25  | A- with 1k resistor | 
| 25     | A+    | AS26  | A- with 1k resistor | 
| 26     | A+    | AS27  | A- with 1k resistor | 
| 27     | A+    | AS28  | A- with 1k resistor | 
| 28     | A+    | AS29  | A- with 1k resistor | 
| 29     | A+    | AS30  | A- with 1k resistor | 
| 30     | A+    | AS31  | A- with 1k resistor | 
| 31     | A+    | AS32  | A- with 1k resistor | 

## Single-color LEDs

Single-color LED is a simple component which emits light when voltage is applied through anode and cathode. OpenDeck supports a total of 48 single-color LEDs.

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/led.jpg)

Anode is usually longer of the two LED pins on which positive voltage should be applied. Cathode is shorter leg which is connected to ground. OpenDeck boards already contains resistors for LEDs, so external ones aren't required. All LED colors are supported. LEDs are connected to pin headers marked OH1-OH8 on board. Table below shows correct way of connecting LEDs to OpenDeck board.

| LED ID | Anode | Cathode | 
|--------|-------|---------| 
| 0      | R1    | C1      | 
| 1      | R1    | C2      | 
| 2      | R1    | C3      | 
| 3      | R1    | C4      | 
| 4      | R1    | C5      | 
| 5      | R1    | C6      | 
| 6      | R1    | C7      | 
| 7      | R1    | C8      | 
| 8      | R2    | C1      | 
| 9      | R2    | C2      | 
| 10     | R2    | C3      | 
| 11     | R2    | C4      | 
| 12     | R2    | C5      | 
| 13     | R2    | C6      | 
| 14     | R2    | C7      | 
| 15     | R2    | C8      | 
| 16     | R3    | C1      | 
| 17     | R3    | C2      | 
| 18     | R3    | C3      | 
| 19     | R3    | C4      | 
| 20     | R3    | C5      | 
| 21     | R3    | C6      | 
| 22     | R3    | C7      | 
| 23     | R3    | C8      | 
| 24     | R4    | C1      | 
| 25     | R4    | C2      | 
| 26     | R4    | C3      | 
| 27     | R4    | C4      | 
| 28     | R4    | C5      | 
| 29     | R4    | C6      | 
| 30     | R4    | C7      | 
| 31     | R4    | C8      | 
| 32     | R5    | C1      | 
| 33     | R5    | C2      | 
| 34     | R5    | C3      | 
| 35     | R5    | C4      | 
| 36     | R5    | C5      | 
| 37     | R5    | C6      | 
| 38     | R5    | C7      | 
| 39     | R5    | C8      | 
| 40     | R6    | C1      | 
| 41     | R6    | C2      | 
| 42     | R6    | C3      | 
| 43     | R6    | C4      | 
| 44     | R6    | C5      | 
| 45     | R6    | C6      | 
| 46     | R6    | C7      | 
| 47     | R6    | C8      | 


## RGB LEDs

RGB LED is a LED composed of three LEDs. Different combinations of three colors are used to produce a new color. Since RGB LED requires three standard LED pins, only 16 RGB LEDs can be connected to OpenDeck board. In order to use RGB LED, it must first be [enabled using software](https://github.com/paradajz/OpenDeck/wiki/SysEx-Configuration#rgb-enable-or-disable).

![](https://github.com/paradajz/OpenDeck/blob/master/bin/img/rgb_led.jpg)

RGB LEDs have four pins. Note that RGB LEDs come in two configurations: one is common cathode and other is common anode. OpenDeck supports only common cathode LEDs. In common cathode configuration, the longest LED pin connects to ground, while other three connect to positive voltage source. RGB LEDs are connected to pin headers marked OH1-OH8 on board. Table below shows correct way of connecting RGB LEDs to OpenDeck board.

| RGB LED ID | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | R1          | R2            | R3           | C1      | 
| 1          | R1          | R2            | R3           | C2      | 
| 2          | R1          | R2            | R3           | C3      | 
| 3          | R1          | R2            | R3           | C4      | 
| 4          | R1          | R2            | R3           | C5      | 
| 5          | R1          | R2            | R3           | C6      | 
| 6          | R1          | R2            | R3           | C7      | 
| 7          | R1          | R2            | R3           | C8      | 
| 8          | R4          | R5            | R6           | C1      | 
| 9          | R4          | R5            | R6           | C2      | 
| 10         | R4          | R5            | R6           | C3      | 
| 11         | R4          | R5            | R6           | C4      | 
| 12         | R4          | R5            | R6           | C5      | 
| 13         | R4          | R5            | R6           | C6      | 
| 14         | R4          | R5            | R6           | C7      | 
| 15         | R4          | R5            | R6           | C8      | 

