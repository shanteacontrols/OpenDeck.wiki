OpenDeck firmware uses YAML files as descriptors of the entire board. YAML file specifies what hardware the board uses, what is supported on board (displays, DIN MIDI, bootloader etc.) and which pins on MCU are used for what. This document will describe all available options when creating new board variant.

## File location

YAML descriptor file should be placed in `targets` directory in root OpenDeck repository. The file name represents variant name and is also used in build process (`make TARGETNAME=yaml_file_name_without_extension`). YAML files must start with three dashes followed by new line, eg.:

```
---
key: value
```

In OpenDeck descriptor files, value can be string, in which case double quotation marks are needed (`"value"`), boolean (`true` or `false`) or integer values (`0`, `1` etc.)

## MCU

The following keys describe the MCU used on custom board:

* `arch` - MCU architecture. String. Non-optional. Allowed values are:
  * `"avr"`
  * `"stm32"`
* `mcuFamily` - Line of microcontrollers used. String. Non-optional. Allowed values are:
  * For `"avr"` arch only `"avr8"` is allowed
  * For `"stm32"` arch only `"f4"` is allowed
* `mcu` - MCU model used. String. Non-optional. Allowed values are:
  * For `"avr"/"avr8"`:
    * `"atmega8u2"`
    * `"atmega16u2"`
    * `"atmega32u4"`
    * `"atmega328p"`
    * `"atmega2560"`
    * `"at90usb1286"`
  * For `"stm32"/"f4"`:
    * `"stm32f405"`
    * `"stm32f407"`

Complete example to configure ATmega2560 MCU:

```
  arch: "avr"
  mcuFamily: "avr8"
  mcu: "atmega2560"
```

## Peripherals

Keys listed below can be used to define all MCU peripherals used on custom board variant. All peripheral keys are optional. If any of the keys below is omitted in the YAML file, omitted peripheral will not be initialized and used.

* `usb` - Used to define whether or not the board has USB connection. Boolean. Allowed values are:
  * `true`
  * `false`
* `dinMIDI` - Used to define whether or not the board has DIN MIDI connection. This key has the following sub-keys:
  * `use` - Boolean. Can be set to:
    * `true` - Board supports DIN MIDI.
    * `false` - Board doesn't support DIN MIDI.
  * `uartChannel` - Specifies UART channel on MCU on which DIN MIDI is connected to. Integer. Must be set if `use` sub-key is set to `true`. If `use` is `false`, value is ignored.
* `display` - Used to define whether or not the board supports I2C display connection. This key has the following sub-keys:
  * `use` - Boolean. Can be set to:
    * `true` - Board supports display.
    * `false` - Board doesn't support display.
  * `i2cChannel` - Specifies I2C channel on MCU on which display is connected to. Integer. Must be set if `use` key is set to `true`. If `use` is `false`, value is ignored.
* `touchscreen` - Used to define whether or not the board supports UART touchscreen connection. This key has the following sub-keys:
  * `use` - Boolean. Can be set to:
    * `true` - Board supports touchscreen.
    * `false` - Board doesn't support touchscreen.
  * `uartChannel` - Specifies UART channel on MCU on which touchscreen is connected to. Integer. Must be set if `use` key is set to `true`. If `use` is `false`, value is ignored.

_Note: If DIN MIDI and touchscreen share the same UART channel, only one of those peripherals can be used at any given time._

In the example below, STM32F407 MCU is used with enabled DIN MIDI on channel 2, enabled display connection on I2C channel 0 and disabled touchscreen:

```
---
  arch: "stm32"
  mcuFamily: "f4"
  mcu: "stm32f407"
  usb: true
  dinMIDI:
    use: true
    uartChannel: 2
  display:
    use: true
    i2cChannel: 0
  touchscreen:
    use: false
```

## Buttons

There are several supported ways using which buttons can be connected to the boards running OpenDeck firmware. This is described using `type` sub-key:

  * `type` - String.
    * `"none"` - No buttons are used on board variant.
    * `"native"` - Buttons are connected directly to MCU pins.
    * `"shiftRegister"` - 74HC165 shift register(s) are used to read button states.
    * `"matrix"` - Matrix setup is used with 74HC165 shift register to read rows and 74HC138 decoder to select active column.

### Native

If `"native"` type for buttons is used, buttons are connected directly to MCU pins. The following argument can be used for buttons if this type is specified:

  * `extPullups` - Specifies whether to use external pull-up resistors or not. Boolean. If set to `false` or not specified, internal pull-ups on MCU will be used. Used only if `type` sub-key has value `"native`", otherwise it's ignored.

The following method of specifying pins on which buttons are connected to MCU shall be used in this mode:

```
pins:
-
  port: "A"
  index: 0
-
  port: "B"
  index: 0
```

Complete example of configuration in this mode with 2 buttons:

```
 buttons:
   type: "native"
   extPullups: true
   pins:
   -
     port: "B"
     index: 15
   -
     port: "B"
     index: 14
```

### Shift register

In this mode, 74HC165 shift registers are used to read button states. The following sub-keys are needed:

`shiftRegisters` - Specifies the amount of connected registers. 74HC165 registers can be daisy-chained by connecting DS pin (pin 10) from one shift register to Q7 pin (pin 9) to another. Maximum amount of registers in this setup isn't specified, but reasonable number shall be used since time needed to process all the buttons increases with added amount of registers.

`pins` - Specifies pins on which 74HC165 registers are connected to MCU. Example configuration:

```
pins:
  data:
    port: "D"
    index: 3
  clock:
    port: "D"
    index: 4
  latch:
    port: "D"
    index: 5
```

_Note: Even if multiple shift registers are used, only 3 pins are required on MCU._

Complete configuration example of board which uses ATmega32u4 and 2 shift registers for a total of 16 buttons without any peripherals used except USB:

```
---
  arch: "avr"
  mcuFamily: "avr8"
  mcu: "atmega32u4"
  usb: true
  dinMIDI:
    use: false
  display:
    use: false
  touchscreen:
    use: false
  buttons:
    type: "shiftRegister"
    shiftRegisters: 2
    pins:
      data:
        port: "D"
        index: 3
      clock:
        port: "D"
        index: 4
      latch:
        port: "D"
        index: 5
```

### Matrix

In matrix setup, single 74HC165 register is used to read all rows (therefore maximum amount of supported rows is currently 8) and 74HCC138 decoder is used to control columns in rows (therefore maximum amount of supported columns is currently 8). 8x8 matrix gives a total of 64 buttons.

The following sub-keys are needed in this setup:

`rows`: Defines total number of rows. Integer. Maximum is 8.
`columns`: Defines total number of columns. Integer. Maximum is 8.

Following pins need to be configured in this setup:
 * Rows: 74HC165 shift register is used with the following pins:
   * `data`
   * `clock`
   * `latch`
 * Columns: 74HC138 decoder is used with the following pins
   * `A0`
   * `A1`
   * `A2`

To define pins, the following configuration is used:

```
pins:
  data:
    port: "G"
    index: 2
  clock:
    port: "G"
    index: 1
  latch:
    port: "G"
    index: 0
  decA0:
    port: "L"
    index: 2
  decA1:
    port: "L"
    index: 1
  decA2:
    port: "L"
    index: 0
```

Complete configuration example of board which uses ATmega2560 and 6 rows / 8 columns button matrix setup for a total of 48 buttons:

```
---
  arch: "avr"
  mcuFamily: "avr8"
  mcu: "atmega2560"
  usb: false
  dinMIDI:
    use: false
  display:
    use: false
  touchscreen:
    use: false
  buttons:
    type: "matrix"
    rows: 6
    columns: 8
    pins:
      data:
        port: "G"
        index: 2
      clock:
        port: "G"
        index: 1
      latch:
        port: "G"
        index: 0
      decA0:
        port: "L"
        index: 2
      decA1:
        port: "L"
        index: 1
      decA2:
        port: "L"
        index: 0
```

## LEDs

There are two groups of LEDs which can be configured on OpenDeck boards: internal and external. Internal LEDs are used to configure integrated LEDs on board which can be used to indicate MIDI traffic and bootloader mode. External LEDs are LEDs which are connected to the MCU by user. In both modes, the following key can be used:

* `invert` - Specifies whether to use inverted logic to control LEDs. Boolean. Optional. If set to `true`, high logic signal is used to turn the LED off. If set to `false` or omitted, high logic signal is used to turn the LED on.

### External LEDs

Keys to configure external LEDs go under `external` key for LED configuration in YAML file.

There are several supported ways using which external LEDs can be connected to the boards running OpenDeck firmware. This is described using `type` sub-key:

  * `type` - String.
    * `"none"` - No LEDs are used on board variant.
    * `"native"` - LEDs are connected directly to MCU pins.
    * `"shiftRegister"` - 74HC595 shift register(s) are used to set LED states.
    * `"matrix"` - Matrix setup is used with 74HC238 decoder and ULN2803 Darlington array to control columns and mosfets are connected directly to MCU pins.

#### Native

If `"native"` type for LEDs is used, LEDs are connected directly to MCU pins.

The following method of specifying pins on which LEDs are connected to MCU shall be used in this mode:

```
pins:
-
  port: "A"
  index: 0
-
  port: "B"
  index: 0
```

Complete example of configuration in this mode with 2 LEDs:

```
 leds:
   external:
     type: "native"
     invert: false
     pins:
     -
       port: "B"
       index: 15
     -
       port: "B"
       index: 14
```

### Shift register

In this mode, 74HC595 shift registers are used to set LED states. The following sub-keys are needed:

`shiftRegisters` - Specifies the amount of connected registers. 74HC595 registers can be daisy-chained by connecting Q7S pin (pin 9) from one shift register to DS pin (pin 14) to another. Maximum amount of registers in this setup isn't specified, but reasonable number shall be used.

`pins` - Specifies pins on which 74HC595 registers are connected to MCU. Example configuration:

```
pins:
  data:
    port: "D"
    index: 3
  clock:
    port: "D"
    index: 4
  latch:
    port: "D"
    index: 5
  enable:
    port: "C"
    index: 7
```

_Note: Even if multiple shift registers are used, only 3 pins are required on MCU._

Complete configuration example of board which uses ATmega32u4 and 2 shift registers for a total of 16 LEDs without any peripherals used except USB:

```
---
  arch: "avr"
  mcuFamily: "avr8"
  mcu: "atmega32u4"
  usb: true
  dinMIDI:
    use: false
  display:
    use: false
  touchscreen:
    use: false
  leds:
    external:
      type: "shiftRegister"
      shiftRegisters: 2
      invert: false
      pins:
        data:
          port: "D"
          index: 2
        clock:
          port: "D"
          index: 0
        latch:
          port: "D"
          index: 1
        enable:
          port: "C"
          index: 7
```

### Matrix

In matrix setup, single 74HC165 register is used to read all rows (therefore maximum amount of supported rows is currently 8) and 74HCC138 decoder is used to control columns in rows (therefore maximum amount of supported columns is currently 8). 8x8 matrix gives a total of 64 buttons.

The following sub-keys are needed in this setup:

`rows`: Defines total number of rows. Integer. Maximum is 8.
`columns`: Defines total number of columns. Integer. Maximum is 8.

Following pins need to be configured in this setup:
 * Rows: 74HC165 shift register is used with the following pins:
   * `data`
   * `clock`
   * `latch`
 * Columns: 74HC138 decoder is used with the following pins
   * `A0`
   * `A1`
   * `A2`

To define pins, the following configuration is used:

```
pins:
  data:
    port: "G"
    index: 2
  clock:
    port: "G"
    index: 1
  latch:
    port: "G"
    index: 0
  decA0:
    port: "L"
    index: 2
  decA1:
    port: "L"
    index: 1
  decA2:
    port: "L"
    index: 0
```

Complete configuration example of board which uses ATmega2560 and 6 rows / 8 columns button matrix setup for a total of 48 buttons:

```
---
  arch: "avr"
  mcuFamily: "avr8"
  mcu: "atmega2560"
  usb: false
  dinMIDI:
    use: false
  display:
    use: false
  touchscreen:
    use: false
  buttons:
    type: "matrix"
    rows: 6
    columns: 8
    pins:
      data:
        port: "G"
        index: 2
      clock:
        port: "G"
        index: 1
      latch:
        port: "G"
        index: 0
      decA0:
        port: "L"
        index: 2
      decA1:
        port: "L"
        index: 1
      decA2:
        port: "L"
        index: 0
```