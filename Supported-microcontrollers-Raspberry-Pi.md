Raspberry Pi Foundation currently offers RP2040 as their MCU offering which is supported in OpenDeck firmware. This MCU is used on Raspberry Pi Pico development board and many others.

* External flash memory (2/4/8/16MB)
* 264kB of RAM
* Supported interfaces:
  * 2 UART channels
  * 2 I2C channels

### UART pinout

RP2040 uses semi-flexible pin mapping for peripherals. The table below lists all possible pin combinations for two supported UART channels.

| Channel | Rx   | Tx   | 
|---------|------|------|
| 0       | GP1  | GP0  |
| 0       | GP13 | GP12 |
| 0       | GP17 | GP16 |
| 1       | GP5  | GP4  |
| 1       | GP9  | GP8  |

### I2C pinout

RP2040 uses semi-flexible pin mapping for peripherals. The table below lists all possible pin combinations for two supported I2C channels.

| Channel | SDA  | SCL  | 
|---------|------|------|
| 0       | GP0  | GP1  | 
| 0       | GP8  | GP9  | 
| 0       | GP12 | GP13 | 
| 0       | GP20 | GP21 | 
| 0       | GP16 | GP17 | 
| 1       | GP2  | GP3  | 
| 1       | GP6  | GP7  | 
| 1       | GP10 | GP11 | 
| 1       | GP14 | GP15 | 
| 1       | GP26 | GP27 | 
| 1       | GP18 | GP19 | 