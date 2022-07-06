AVR is 8-bit architecture from Atmel (Microchip) used most famously in various Arduino boards. Due to its low resources, only few MCUs in this line are supported.

- [ATmega2560](#atmega2560)
  * [UART pinout](#uart-pinout)
  * [I2C pinout](#i2c-pinout)
- [ATmega16u2](#atmega16u2)
  * [UART pinout](#uart-pinout-1)
- [AT90USB1286](#at90usb1286)
  * [UART pinout](#uart-pinout-2)
  * [I2C pinout](#i2c-pinout-1)

## ATmega2560

* 4kB of EEPROM memory
* 256kB of Flash memory
* 8kB of RAM
* Supported interfaces:
  * 2 UART channels
  * 1 I2C channel

### UART pinout

| Channel | Rx  | Tx | 
|---------|-----|----|
| 0       | E0  | E1 |
| 1       | D2  | D3 |

### I2C pinout

| Channel | SDA  | SCL | 
|---------|------|-----|
| 0       | D1   | D0  | 

## ATmega16u2

* 0.5kB of EEPROM memory
* 16kB of Flash memory
* 0.5kB of RAM
* Supported interfaces:
  * 1 UART channel

_Note: This MCU can only be used as USB link between the MCUs which don't support USB such as ATmega2560 since regular OpenDeck firmware doesn't fit in this MCU._

### UART pinout

| Channel | Rx  | Tx | 
|---------|-----|----|
| 0       | D2  | D3 | 

## AT90USB1286

* 4kB of EEPROM memory
* 128kB of Flash memory
* 8kB of RAM
* Supported interfaces:
  * 1 UART channel
  * 1 I2C channel

### UART pinout

| Channel | Rx  | Tx | 
|---------|-----|----|
| 0       | D2  | D3 | 

### I2C pinout

| Channel | SDA  | SCL | 
|---------|------|-----|
| 0       | D1   | D0  | 