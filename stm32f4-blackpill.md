![](img/blackpill.jpg)

- [Quick overview](#quick-overview)
- [Notes](#notes)
  * [1](#1)
  * [2](#2)
- [Connections](#connections)
  * [Buttons](#buttons)
    + [Analog inputs](#analog-inputs)
  * [Rotary encoders](#rotary-encoders)
  * [Potentiometers](#potentiometers)
  * [FSRs](#fsrs)
  * [Single-color LEDs](#single-color-leds)
  * [RGB LEDs](#rgb-leds)
  * [Displays](#displays)
  * [DIN MIDI](#din-midi)
  * [Touchscreen](#touchscreen)
  * [DMX](#dmx)

## Quick overview

* Power: USB C
* MCU: STM32F401CE, STM32F401CC or STM32F411CE
* DIN MIDI: Yes [[1]](#1)
* DMX: Yes [[2]](#2)
* LED indicators: No
* Digital inputs: 8
* Digital outputs: 9
* Analog inputs: 9
* Schematic: [Link](https://stm32-base.org/assets/pdf/boards/original-schematic-STM32F401CCU6_WeAct_Black_Pill_V1.2.pdf)

## Notes

### 1

This board doesn't have DIN MIDI connectors and required additional components so those have to be added to board in order to be used. The following schematic should be used:

![](img/sch_midi_3v.png)

Pinout is listed in [DIN MIDI](#din-midi) section.

### 2

The following schematic should be used to add DMX output capability:

![](img/dmx_sch.png)

Pinout is listed in [DMX](#dmx) section.

## Connections
  
### Buttons

| Button # | Pin 1 | Pin 2 | 
|----------|-------|-------| 
| 0        | A0    | GND   | 
| 1        | B0    | GND   | 
| 2        | B10   | GND   | 
| 3        | A8    | GND   | 
| 4        | B15   | GND   | 
| 5        | B14   | GND   | 
| 6        | B13   | GND   | 
| 7        | B12   | GND   | 

#### Analog inputs

| Button # | Pin 1 | Pin 1                 | Pin 2 | 
|----------|-------|-----------------------|-------|
| 8        | A1    | GND with 10k resistor | 3V    | 
| 9        | A2    | GND with 10k resistor | 3V    | 
| 10       | A3    | GND with 10k resistor | 3V    | 
| 11       | A4    | GND with 10k resistor | 3V    | 
| 12       | A5    | GND with 10k resistor | 3V    | 
| 13       | A6    | GND with 10k resistor | 3V    | 
| 14       | A7    | GND with 10k resistor | 3V    | 
| 15       | B1    | GND with 10k resistor | 3V    | 

### Rotary encoders

| Encoder # | Pin 1 | Pin 2 | Pin 3 | 
|-----------|-------|-------|-------| 
| 0         | A0    | GND   | B0    | 
| 1         | B10   | GND   | A8    | 
| 2         | B15   | GND   | B14   | 
| 3         | B13   | GND   | B12   | 

### Potentiometers

| Potentiometer # | Pin 1 | Pin 2 | Pin 3 | 
|-----------------|-------|-------|-------| 
| 0               | 3V    | A1    | GND   | 
| 1               | 3V    | A2    | GND   | 
| 2               | 3V    | A3    | GND   | 
| 3               | 3V    | A4    | GND   | 
| 4               | 3V    | A5    | GND   | 
| 5               | 3V    | A6    | GND   | 
| 6               | 3V    | A7    | GND   | 
| 7               | 3V    | B1    | GND   | 

### FSRs

| FSR # | Pin 1 | Pin 2 | Pin 2               | 
|-------|-------|------|----------------------| 
| 0     | 3V    | A1   | GND with 1k resistor | 
| 1     | 3V    | A2   | GND with 1k resistor | 
| 2     | 3V    | A3   | GND with 1k resistor | 
| 3     | 3V    | A4   | GND with 1k resistor | 
| 4     | 3V    | A5   | GND with 1k resistor | 
| 5     | 3V    | A6   | GND with 1k resistor | 
| 6     | 3V    | A7   | GND with 1k resistor | 
| 7     | 3V    | B0   | GND with 1k resistor | 
| 8     | 3V    | B1   | GND with 1k resistor | 

### Single-color LEDs

__Note: current-limiting resistors are required in order to avoid damage to the board.__

| LED # | Anode | Cathode | 
|-------|------ |---------| 
| 0     | A15   | GND     | 
| 1     | B3    | GND     | 
| 2     | B4    | GND     | 
| 3     | B5    | GND     | 
| 4     | B8    | GND     | 
| 5     | B9    | GND     | 
| 6     | C13   | GND     | 
| 7     | C14   | GND     | 
| 8     | C15   | GND     | 

### RGB LEDs

| RGB LED #  | Anode (Red) | Anode (Green) | Anode (Blue) | Cathode | 
|------------|-------------|---------------|--------------|---------| 
| 0          | A15         | B3            | B4           | GND     | 
| 1          | B5          | B8            | B9           | GND     | 
| 2          | C13         | C14           | C15          | GND     | 

### Displays

| Signal | Display | Pin         |
|--------|---------|-------------|
| Vcc    | Vcc     | +3V         |
| GND    | GND     | GND         |
| SDA    | SDA     | B7          |
| SCL    | SCL     | B6          |

### DIN MIDI

This board doesn't have DIN MIDI connectors so they have to be added to the board with corresponding circuitry. Schematic is available [here](#1).

| MIDI In | MIDI out | 
|---------|----------|
| A10     | A9       | 

### Touchscreen

| Screen  | Pin  |
|---------|------|
| Vcc     | +5V* |
| GND     | GND  |
| Rx      | A9   |
| Tx      | A10  |

### DMX

This board doesn't have DMX connector so it needs to be added with corresponding circuitry. Schematic is available [here](#2).

| DMX     | Pin  |
|---------|------|
| +3V     | +3V  |
| GND     | GND  |
| Tx      | A10  |