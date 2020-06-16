This section describes supported microcontrollers which are used for supported OpenDeck boards and which can be used to create custom board variants. It also lists peripherals for each MCU which can be used in OpenDeck firmware.

- [ATmega32u4](#atmega32u4)
  * [UART pinout](#uart-pinout)
  * [I2C pinout](#i2c-pinout)
- [ATmega2560](#atmega2560)
  * [UART pinout](#uart-pinout-1)
  * [I2C pinout](#i2c-pinout-1)
- [ATmega328P](#atmega328p)
  * [UART pinout](#uart-pinout-2)
  * [I2C pinout](#i2c-pinout-2)
- [ATmega8u2](#atmega8u2)
  * [UART pinout](#uart-pinout-3)
- [ATmega16u2](#atmega16u2)
  * [UART pinout](#uart-pinout-4)
- [AT90USB1286](#at90usb1286)
  * [UART pinout](#uart-pinout-5)
  * [I2C pinout](#i2c-pinout-3)
- [STM32F405RGT](#stm32f405rgt)
  * [UART pinout](#uart-pinout-6)
  * [I2C pinout](#i2c-pinout-4)
- [STM32F407VGT](#stm32f407vgt)
  * [UART pinout](#uart-pinout-7)
  * [I2C pinout](#i2c-pinout-5)

## ATmega32u4

* 8-bit architecture
* 1kB of EEPROM memory
* 32kB of Flash memory
* 2.5kB of RAM
* Requires 16MHz crystal to run OpenDeck firmware (no other values have been tested)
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

## ATmega2560

* 8-bit architecture
* 4kB of EEPROM memory
* 256kB of Flash memory
* 8kB of RAM
* Requires 16MHz crystal to run OpenDeck firmware (no other values have been tested)
* 4 UART channels
* 1 I2C channel

### UART pinout

| Channel | Rx  | Tx | 
|---------|-----|----|
| 0       | E0  | E1 |
| 1       | D2  | D3 |
| 2       | H0  | H1 |
| 3       | J0  | J1 |

### I2C pinout

| Channel | SDA  | SCL | 
|---------|------|-----|
| 0       | D1   | D0  | 

## ATmega328P

* 8-bit architecture
* 1kB of EEPROM memory
* 32kB of Flash memory
* 2kB of RAM
* Requires 16MHz crystal to run OpenDeck firmware (no other values have been tested)
* 1 UART channel
* 1 I2C channel

### UART pinout

| Channel | Rx  | Tx | 
|---------|-----|----|
| 0       | D0  | D1 | 

### I2C pinout

| Channel | SDA  | SCL | 
|---------|------|-----|
| 0       | C4   | C5  | 

## ATmega8u2

* 8-bit architecture
* 0.5kB of EEPROM memory
* 8kB of Flash memory
* 0.5kB of RAM
* Requires 16MHz crystal to run OpenDeck firmware (no other values have been tested)
* 1 UART channel

_Note: recommeded to use only as USB link between the MCUs which don't support USB such as ATmega2560 or ATmega328P since regular OpenDeck firmware doesn't fit in this MCU._

### UART pinout

| Channel | Rx  | Tx | 
|---------|-----|----|
| 0       | D2  | D3 | 

## ATmega16u2

* 8-bit architecture
* 0.5kB of EEPROM memory
* 16kB of Flash memory
* 0.5kB of RAM
* Requires 16MHz crystal to run OpenDeck firmware (no other values have been tested)
* 1 UART channel

_Note: recommeded to use only as USB link between the MCUs which don't support USB such as ATmega2560 or ATmega328P since regular OpenDeck firmware doesn't fit in this MCU._

### UART pinout

| Channel | Rx  | Tx | 
|---------|-----|----|
| 0       | D2  | D3 | 

## AT90USB1286

* 8-bit architecture
* 4kB of EEPROM memory
* 128kB of Flash memory
* 8kB of RAM
* Requires 16MHz crystal to run OpenDeck firmware (no other values have been tested)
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

## STM32F405RGT

* 32-bit architecture
* 1024kB of Flash memory (~128kB of EEPROM memory is simulated within flash space)
* 192kB of RAM
* Requires 16MHz crystal to run OpenDeck firmware (no other values have been tested)
* 6 UART channels
* 3 I2C channels

### UART pinout

| Channel | Rx  | Tx  | 
|---------|-----|-----|
| 0       | A10 | A9  | 
| 1       | A3  | A2  | 
| 2       | C11 | C10 | 
| 3       | A1  | A0  | 
| 4       | D2  | C12 | 
| 5       | C7  | C6  | 

### I2C pinout

| Channel | SDA  | SCL | 
|---------|------|-----|
| 0       | B7   | B6  | 
| 1       | B11  | B10 | 
| 2       | C9   | C8  | 

## STM32F407VGT

* 32-bit architecture
* 1024kB of Flash memory (~128kB of EEPROM memory is simulated within flash space)
* 192kB of RAM
* Requires 8MHz crystal to run OpenDeck firmware (no other values have been tested)
* 6 UART channels
* 3 I2C channels

### UART pinout

| Channel | Rx  | Tx  | 
|---------|-----|-----|
| 0       | A10 | A9  | 
| 1       | A3  | A2  | 
| 2       | D8  | D9  | 
| 3       | A1  | A0  | 
| 4       | D2  | C12 | 
| 5       | C7  | C6  | 

### I2C pinout

| Channel | SDA  | SCL | 
|---------|------|-----|
| 0       | B7   | B6  | 
| 1       | B11  | B10 | 
| 2       | C9   | C8  | 