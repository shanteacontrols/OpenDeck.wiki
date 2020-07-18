This document will explain in depth OpenDeck System Exclusive protocol and how to configure the board using System Exclusive commands.

*Note 1: numbers written like `this` represent hex notation*

*Note 2: this documentation uses official OpenDeck board for examples of values*

*Note 3: this documentation assumes the latest available firmware*

Table of Contents
=================
- [Message structure](#message-structure)
  * [`START` byte](#-start--byte)
  * [Manufacturer bytes](#manufacturer-bytes)
  * [`MESSAGE_STATUS` byte](#-message-status--byte)
  * [`MESSAGE_PART` byte](#-message-part--byte)
  * [`SPECIAL_REQUEST_ID`](#-special-request-id-)
  * [`WISH` byte](#-wish--byte)
    + [`GET`](#-get-)
    + [`SET`](#-set-)
    + [`BACKUP`](#-backup-)
  * [`AMOUNT` byte](#-amount--byte)
    + [`SINGLE`](#-single-)
    + [`ALL`](#-all-)
  * [Parameter configuration bytes](#parameter-configuration-bytes)
  * [`END` byte](#-end--byte)
- [Message types](#message-types)
  * [Special requests](#special-requests)
    + [Predefined requests](#predefined-requests)
      - [Handshake request](#handshake-request)
      - [Value size request](#value-size-request)
      - [Values per message request](#values-per-message-request)
    + [Custom requests](#custom-requests)
      - [Firmware version](#firmware-version)
      - [Hardware UID](#hardware-uid)
      - [Firmware version and hardware UID](#firmware-version-and-hardware-uid)
      - [Number of supported components](#number-of-supported-components)
      - [Reboot](#reboot)
      - [Bootloader mode](#bootloader-mode)
      - [Factory reset](#factory-reset)
      - [Enable processing](#enable-processing)
      - [Disable processing](#disable-processing)
      - [Number of supported presets](#number-of-supported-presets)
      - [Bootloader support](#bootloader-support)
  * [Configuration messages](#configuration-messages)
    + [Global block](#global-block)
      - [MIDI features](#midi-features)
      - [MIDI merge](#midi-merge)
      - [Presets](#presets)
    + [Button configuration block](#button-configuration-block)
      - [Type](#type)
      - [MIDI message](#midi-message)
      - [MIDI ID](#midi-id)
      - [On velocity](#on-velocity)
      - [MIDI channel](#midi-channel)
    + [Encoder configuration block](#encoder-configuration-block)
      - [Enable or disable](#enable-or-disable)
      - [Invert state](#invert-state)
      - [Encoding mode](#encoding-mode)
      - [MIDI ID / LSB](#midi-id---lsb)
      - [MIDI channel](#midi-channel-1)
      - [Pulses per step](#pulses-per-step)
      - [Acceleration](#acceleration)
      - [MIDI ID / MSB](#midi-id---msb)
      - [Remote sync](#remote-sync)
    + [Analog configuration block](#analog-configuration-block)
      - [Enable or disable](#enable-or-disable-1)
      - [Invert](#invert)
      - [Type](#type-1)
      - [MIDI ID / LSB](#midi-id---lsb-1)
      - [MIDI ID / MSB](#midi-id---msb-1)
      - [Lower CC limit / LSB](#lower-cc-limit---lsb)
      - [Lower CC limit / MSB](#lower-cc-limit---msb)
      - [Upper CC limit / LSB](#upper-cc-limit---lsb)
      - [Upper CC limit / MSB](#upper-cc-limit---msb)
      - [MIDI channel](#midi-channel-2)
    + [LED configuration block](#led-configuration-block)
      - [LED color testing](#led-color-testing)
      - [LED blink testing](#led-blink-testing)
      - [Global settings](#global-settings)
      - [Activation ID](#activation-id)
      - [RGB enable or disable](#rgb-enable-or-disable)
      - [Control type](#control-type)
      - [Activation velocity](#activation-velocity)
      - [MIDI channel](#midi-channel-3)
    + [Display configuration block](#display-configuration-block)
      - [Features](#features)
      - [Settings](#settings)
  * [Component info messages](#component-info-messages)
  * [Status messages](#status-messages)
    + [Request](#request)
    + [Response (ACK)](#response--ack-)
    + [Status error](#status-error)
    + [Handshake error](#handshake-error)
    + [Wish error](#wish-error)
    + [Amount error](#amount-error)
    + [Block error](#block-error)
    + [Section error](#section-error)
    + [Part error](#part-error)
    + [Index error](#index-error)
    + [New value error](#new-value-error)
    + [Message length error](#message-length-error)
    + [Write error](#write-error)
    + [Not supported error](#not-supported-error)
    + [Read error](#read-error)
- [Configuration examples](#configuration-examples)
  * [GET command](#get-command)
    + [Example #1: MIDI ID for analog component 5](#example--1--midi-id-for-analog-component-5)
    + [Example #2: Encoding mode for all encoders](#example--2--encoding-mode-for-all-encoders)
    + [Example #3: Notes for all buttons](#example--3--notes-for-all-buttons)
  * [SET command](#set-command)
    + [Example #1: Turn LED 1 on](#example--1--turn-led-1-on)
    + [Example #2: Send program change on button 36](#example--2--send-program-change-on-button-36)
    + [Example #3: MIDI channel 5 for all available channels](#example--3--midi-channel-5-for-all-available-channels)
  * [BACKUP command](#backup-command)
    + [Example #1: All hardware parameters for LED block](#example--1--all-hardware-parameters-for-led-block)

# Message structure

System Exclusive (in further text: SysEx) is a special part of MIDI protocol. All MIDI messages except SysEx have defined length and each byte has specific meaning. In SysEx messages, the only defined bytes are `START` (`F0`) and `END` (`F7`). Any bytes in-between `START` and `END` are arbitrary and meaning of message depends purely on implementation. This is the reason most MIDI controllers which implement some kind of user-configuration use custom SysEx messages to configure the device in question. OpenDeck also implements custom protocol based on SysEx messages for its configuration. SysEx messages on OpenDeck differ from type to type, however, they all have several bytes in common. Those bytes are `START`, `M_ID_1`, `M_ID_2`, `M_ID_3`, `MESSAGE_STATUS`, `MESSAGE_PART` and `END`. This applies to both requests and response (except for few messages which don't return anything). Below is a list of all possible SysEx bytes used on OpenDeck:

* `START`
* `M_ID_0`
* `M_ID_1`
* `M_ID_2`
* `MESSAGE_STATUS`
* `MESSAGE_PART`
* `WISH`
* `SPECIAL_REQUEST_ID`
* `AMOUNT`
* `BLOCK`
* `SECTION`
* `INDEX*`
* `NEW_VALUE*`
* `STOP`

_Note: depending on protocol configuration `INDEX` and `NEW_VALUE` values can be represented either by single or two bytes._

## `START` byte

`START` byte always has value `F0` and denotes start of SysEx message.

## Manufacturer bytes

Although not strictly required, most MIDI manufacturers which implement its own SysEx protocol use up to three manufacturer bytes. Manufacturer bytes ensure that SysEx message doesn't end up on wrong MIDI controller. OpenDeck uses three bytes for manufacturer ID:

1. `M_ID_0` value: `00`
2. `M_ID_1` value: `53`
3. `M_ID_2` value: `43`

If manufacturer bytes aren't specified (or they're wrong), OpenDeck won't respond. Each message *must* contain those bytes after `START` byte. 

## `MESSAGE_STATUS` byte

When requesting data, `MESSAGE_STATUS` *always* needs to be set to `0`. When receiving response, that byte will change into `1` if request was valid, or specific error code if request was invalid. Exception is scenario when `WISH` byte is `BACKUP`. In that case, `MESSAGE_STATUS` byte is `0` in response if request was valid. See [here](#backup).

## `MESSAGE_PART` byte

SysEx buffer takes relatively large amount of space in firmware. In order to reduce buffer size, messages are limited to specified size. OpenDeck limits messages to 32 values. `START`, `M_ID_1`, `M_ID_2`, `M_ID_3`, `MESSAGE_STATUS`, `MESSAGE_PART` and `END` bytes do not count in. For instance, if a section has 64 parameters, and OpenDeck is configured to use 32 parameters per message, to access parameters 32-63 (numbering starts from 0), `MESSAGE_PART` byte needs to be set to 1 (parts start from `0`) but only for following requests:

   * `GET ALL`
   * `SET ALL`
   * `BACKUP ALL`

If this byte is set to anything other than 0 when `AMOUNT` byte is `SINGLE`, even if the section has more parts, part error will be thrown. In single mode any parameter index can be specified.
 
For example, if user wants to retrieve all values for section which has 64 parameters, `GET ALL` request will return only values for parameters 0-31 if the message part is set to 0. If the byte is set to 1, it will return values for parameters 32-63. Same logic applies for backup and set requests.

Special `MESSAGE_PART` value can be set to `7F` when `WISH` byte is `GET` or `BACKUP`. In those cases, board will return values for all message parts. If the `MESSAGE_PART` is set to `7E`, board will also return values for all parts, but one additional ACK message will be sent to indicate the end of retrieval.

## `SPECIAL_REQUEST_ID`

This byte is used on special messages to perform specific task. See [here](#special-requests).

## `WISH` byte

There are three options available:

1. `GET`
2. `SET`
3. `BACKUP`

### `GET`

`WISH` value: `0`

Used to retrieve one or all parameters from the board.

### `SET`

`WISH` value: `1`

Used to set one or all parameters to new value.

### `BACKUP`

`WISH` value: `2`

This option is used when user wants to backup selected parameters. When this request is sent to board, board doesn't send usual response, but formats it to look like `SET` command instead. Using backup command it's easy to create a backup script.

## `AMOUNT` byte

After `GET` or `SET` command, `AMOUNT` byte is needed. `AMOUNT` determines amount of parameters user wants to manipulate. There are two choices for `AMOUNT` byte:

1. `SINGLE`
2. `ALL`

### `SINGLE`

`AMOUNT` value: `0`

Used to get, set or backup single parameter within block section.

### `ALL`

`AMOUNT` value: `1`

Used to get, set or backup all parameters within block section.

## Parameter configuration bytes

`BLOCK`, `SECTION`, `INDEX` and `NEW_VALUE` bytes are used to manipulate specific parameter (or parameters).

## `END` byte

End byte denotes end of SysEx message and its value is always `F7`.

# Message types

There are four types of SysEx messages on OpenDeck:

1. Special requests
2. Configuration messages
4. Component info messages
5. Status messages

## Special requests

Special requests are split into two groups:

1. Predefined requests
2. Custom requests

Predefined requests are part of the core protocol, while custom requests are used-defined and can differ depending on implementation. Both groups have the same message structure:

* `START`
* `M_ID_1`
* `M_ID_2`
* `M_ID_3`
* `MESSAGE_STATUS`
* `MESSAGE_PART`
* `SPECIAL_REQUEST_ID`
* `END`

Values returned as a result of special requests are hardcoded and cannot be changed during runtime (no `SET` or `BACKUP` is available).

### Predefined requests

There are four predefined requests:

1. Handshake request
2. Value size request
3. Values per message request
4. Connection closure request

#### Handshake request

`SPECIAL_REQUEST_ID` value : `1`

Before attempting to use SysEx messages to configure OpenDeck board, this message must be sent to board. Handshake request enables SysEx configuration.

* Request: `F0 00 53 43 00 00 01 F7`
* Response: `F0 00 53 43 01 00 F7`

Like request, every response always has three manufacturer ID bytes after `START` byte. Fifth byte (`01`) is `MESSAGE_STATUS` byte. Since the request was valid, this byte is set to `1`. Sixth byte (`00`) refers to `MESSAGE_PART` and is always `0` on special requests. Last byte is always SysEx `STOP` byte.

After the board responds to handshake request, user can continue with board configuration. While in SysEx configuration mode, board sends additional component IDs (see [here](#component-info-messages)) which aren't necessary during the normal operation, but are needed to identify component sending MIDI input. To reduce amount of data that is being sent, it is recommended to disable SysEx configuration after configuration is finished. To close SysEx connection, following message should be used:

* Request: `F0 00 53 43 00 00 00 F7`
* Response: `F0 00 53 43 01 00 F7`

#### Value size request

`SPECIAL_REQUEST_ID` value : `2`

Depending on how the protocol is configured, values returned for custom special requests and `INDEX` and `NEW_VALUE` values in configuration messages can be composed of one or two bytes. In one-byte configuration, maximum value can be 127 due to limitations of SysEx. In two-byte configuration, maximum value is 16383 (14-bit maximum). Two-byte values are necessary when there are parameters with index larger than 127, or when certain value can be larger than 127. `2` is returned if board is configured to use two-byte protocol, otherwise, `1` is returned.

* Request: `F0 00 53 43 00 00 02 F7`
* Response: `F0 00 53 43 01 00 02 F7`

Returned data for each request starts after `MESSAGE_PART` byte. In this case, there is only one value to be returned (`1`).

In case 2-byte protocol variant is used, the following decoding technique should be used:

* Wanted value: 10000
* SysEx bytes: `4E 10`

`4E` is higher byte and `10` is lower byte. Below is C++ code example which can be used to split the 14-bit value into two 7-bit ones:

```
void split14bit(uint16_t value, uint8_t& high, uint8_t& low)
{
    uint8_t newHigh = (value >> 8) & 0xFF;
    uint8_t newLow  = value & 0xFF;
    newHigh         = (newHigh << 1) & 0x7F;

    if ((newLow >> 7) & 0x01)
        newHigh |= 0x01;
    else
        newHigh &= ~0x01;

    newLow &= 0x7F;
    high = newHigh;
    low  = newLow;
}
```

C++ code below can be used to decode two 7-bit values into single 14-bit value:

```
void mergeTo14bit(uint16_t& value, uint8_t high, uint8_t low)
{
    if (high & 0x01)
        low |= (1 << 7);
    else
        low &= ~(1 << 7);

    high >>= 1;

    uint16_t joined;

    joined = high;
    joined <<= 8;
    joined |= low;

    value = joined;
}
```

#### Values per message request

`SPECIAL_REQUEST_ID` value : `3`

Used to retrieve maximum number of parameter values per single SysEx message.

* Request: `F0 00 53 43 00 00 03 F7`
* Response: `F0 00 53 43 01 00 20 F7`

Response returns 32 (`20` in hex notation) in this case.

### Custom requests

Custom requests on OpenDeck board are:

1. Firmware version
2. Hardware UID
3. Firmware version and hardware UID
4. Number of supported components
5. Reboot
6. Bootloader mode
7. Factory reset
8. Enable processing
9. Disable processing
10. Number of supported presets

#### Firmware version

`SPECIAL_REQUEST_ID` value : `56`

This request will return firmware version currently running on board using three bytes. First byte is major version, second byte is minor version and third byte is revision.

* Request: `F0 00 53 43 00 00 56 F7`
* Response: `F0 00 53 43 01 00 05 00 00 F7`

When converted to decimal system, firmware version (as of date of this writing) reads as v5.0.0.

#### Hardware UID

`SPECIAL_REQUEST_ID` value : `42`

This request will return UID of OpenDeck board. UID is composed of four bytes and it's used to uniquely identify board variant.

* Arduino Leonardo
  * `18 3A 4C 18`
* Arduino Mega
  * `09 10 00 12`
* Arduino Pro Micro
  * `1B 6B 21 62`
* Arduino Uno
  * `69 43 0E 3F`
* Teensy++ 2.0
  * `70 0B 40 1E`
* DubFocus
  * `39 5C 6D 5D`
* Bergamot
  * `30 6A 6B 15`
* STM32F4 Discovery
  * `2B 13 44 7A`
* Jamiel
  * `7d 0C 6C 50`
* Jose
  * `03 6D 44 1E`
* Cardamom
  * `63 52 36 30`

* Request: `F0 00 53 43 00 00 42 F7`
* Response: `F0 00 53 43 09 10 00 12 F7`

Response indicates that current board variant is Arduino Mega.

#### Firmware version and hardware UID

`SPECIAL_REQUEST_ID` value : `43`

This request will return firmware version and hardware UID in one response.

* Request: `F0 00 53 43 00 00 43 F7`
* Response: `F0 00 53 43 01 04 00 08 5B 2A 55 F7`

Response indicates firmware version v4.0.8 on official OpenDeck board variant.

#### Number of supported components

`SPECIAL_REQUEST_ID` value : `4D`

This request is used to find out maximum number of supported components on OpenDeck board.

* Request: `F0 00 53 43 00 00 4D F7`
* Response: `F0 00 53 43 01 00 60 20 20 30 F7`

Returned values start after 6th byte, in following order (values for official OpenDeck board):

* Maximum number of buttons (96) - This represents maximum number of digital inputs and analog inputs combined since analog inputs can be converted to digital inputs (see [here](#button)).
* Maximum number of encoders (32)
* Maximum number of analog inputs (32)
* Maximum number of LEDs (48)

#### Reboot

`SPECIAL_REQUEST_ID` value : `7F`

This request will simply reboot the board.

* Request: `F0 00 53 43 00 00 7F F7`
* Response: No response

#### Bootloader mode

`SPECIAL_REQUEST_ID` value : `55`

This request will reboot the board into bootloader mode.

* Request: `F0 00 53 43 00 00 55 F7`
* Response: No response

More info about bootloader mode and updating firmware on board can be found [here](https://github.com/paradajz/OpenDeck/wiki/Firmware-update).

#### Factory reset

`SPECIAL_REQUEST_ID` value : `44`

When this message is sent to board, the board will restore all configurable parameters back to default value and reboot cycle will be performed.

* Request: `F0 00 53 43 00 00 44 F7`
* Response: No response

#### Enable processing

`SPECIAL_REQUEST_ID` value : `65`

When this message is sent to board, the data processing of digital inputs and outputs is enabled.

* Request: `F0 00 53 43 00 00 65 F7`
* Response: `F0 00 53 43 01 00 F7`

#### Disable processing

`SPECIAL_REQUEST_ID` value : `64`

When this message is sent to board, the data processing of digital inputs and outputs is disabled.

* Request: `F0 00 53 43 00 00 64 F7`
* Response: `F0 00 53 43 01 00 F7`

#### Number of supported presets

`SPECIAL_REQUEST_ID` value : `50`

This request is used to find out maximum number of supported presets on OpenDeck board.

* Request: `F0 00 53 43 00 00 50 F7`
* Response: `F0 00 53 43 01 01 F7`

In this example, response is 1, which means maximum number of supported presets is 1.

#### Bootloader support

`SPECIAL_REQUEST_ID` value : `51`

This request is used to find out whether the board supports bootloader.

* Request: `F0 00 53 43 00 00 51 F7`
* Response: `F0 00 53 43 01 01 F7`

In this example, response is 1, which means the board supports bootloader.

## Configuration messages

OpenDeck board hosts large amount of configurable persistent parameters. Configuration messages are used to configure those parameters and they have the following structure: 

* `START`
* `M_ID_0`
* `M_ID_1`
* `M_ID_1`
* `MESSAGE_STATUS`
* `MESSAGE_PART`
* `WISH`
* `AMOUNT`
* `BLOCK`
* `SECTION`
* `INDEX`*
* `NEW_VALUE`*
* `STOP`

_Note: Bytes marked with asterisk aren't needed in certain scenarios._

`BLOCK` byte determines which part of the board user wants to configure. This byte comes after `AMOUNT` byte. There are six options available:

1. Global
2. Buttons
3. Encoders
4. Analog
5. LEDs
6. Display

Each block has its own sections for precise determination of parameter user wants to configure. Section is determined with `SECTION` byte. Inside section, `INDEX` byte must be specified to determine parameter user wants to manipulate, unless `AMOUNT` byte is `ALL`. If `WISH` byte is `SET`, `NEW_VALUE` must be specified to set new value to selected parameter. For more detailed description of specific options, see the [Configurable features](https://github.com/paradajz/OpenDeck/wiki/Configurable-features#encoding-type-section) document.

### Global block

* `BLOCK` value: `0`
* `SECTION` range: `0` - `2`

List of sections (`SECTION` value):

* `0` - MIDI features
* `1` - MIDI merge
* `2` - Presets

#### MIDI features

* `SECTION` value: `0`
* `INDEX` range: `0` - `3`
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* `0` - Standard note off
* `1` - Running status
* `2` - MIDI merge state
* `3` - DIN MIDI state

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Enabled

#### MIDI merge

* `SECTION` value: `1`
* `INDEX` range: `0` (only one parameter)
* `NEW_VALUE` range: `0` - `3`
* Default: `0`

List of parameters (`INDEX` value):

* `0` - Merge type

Allowed values (`NEW_VALUE` value):

* `0` - DIN to USB
* `1` - DIN to DIN
* `2` - OpenDeck master
* `3` - OpenDeck slave

#### Presets

* `SECTION` value: `2`
* `INDEX` range: `0` - `1`
* `NEW_VALUE` range: Custom for each parameter
* Default: `0`

List of parameters (`INDEX` value):

* `0` - Active preset
* `1` - Preset preservation state

Allowed values (`NEW_VALUE` value):

* `0` - Active preset: `0`- `n` (depends on number of supported presets)
* `1` - Preset preservation state: `0`- `1`

### Button configuration block

* `BLOCK` value: `1`
* `SECTION` range: `0` - `4`

List of sections (`SECTION` value):

* `0` - Type
* `1` - MIDI message
* `2` - MIDI ID
* `3` - On velocity
* `4` - MIDI channel

#### Type

* `SECTION` value: `0`
* `INDEX` range: `0` - `n` (max number of supported buttons)
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the button

Allowed values (`NEW_VALUE` value):

* `0` - Momentary
* `1` - Latching

#### MIDI message

* `SECTION` value: `1`
* `INDEX` range: `0` - `n` (max number of supported buttons)
* `NEW_VALUE` range: `0` - `11`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the button

Allowed values (`NEW_VALUE` value):

* `0` - Notes
* `1` - Program change
* `2` - Control change
* `3` - Control change with reset to 0 on button release
* `4` - MMC Stop
* `5` - MMC Play
* `6` - MMC Record
* `7` - MMC Pause
* `8` - Realtime Clock
* `9` - Realtime Start
* `A` - Realtime Continue
* `B` - Realtime Stop
* `C` - Realtime Active Sensing
* `D` - Realtime System Reset
* `E` - Program Change, increment
* `F` - Program Change, decrement
* `10` - No MIDI message
* `11` - OpenDeck preset change
* `12` - Multi Value IncReset Note
* `13` - Multi Value IncDec Note
* `14` - Multi Value IncReset CC
* `15` - Multi Value IncReset CC

#### MIDI ID

* `SECTION` value: `2`
* `INDEX` range: `0` - `n` (max number of supported buttons)
* `NEW_VALUE` range: `0` - `7F`
* Default: Incrementing (value matches parameter index)

List of parameters (`INDEX` value):

* Each parameter represents the index of the button

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### On velocity

* `SECTION` value: `3`
* `INDEX` range: `0` - `n` (max number of supported buttons)
* `NEW_VALUE` range: `1` - `7F`
* Default: `7F`

List of parameters (`INDEX` value):

* Each parameter represents the index of the button

Allowed values (`NEW_VALUE` value):

`NEW_VALUE` value range: `1` - `7F`

#### MIDI channel

* `SECTION` value: `4`
* `INDEX` range: `0` - `n` (max number of supported buttons)
* `NEW_VALUE` range: `1` - `10`
* Default: `1`

List of parameters (`INDEX` value):

* Each parameter represents the index of the button

Allowed values (`NEW_VALUE` value):

* `1` - `10`

### Encoder configuration block

* `BLOCK` value: `2`
* `SECTION` range: `0` - `8`

List of sections (`SECTION` value):

* `0` - Enabled/disabled
* `1` - Invert state
* `2` - Encoding mode
* `3` - MIDI ID / LSB
* `4` - MIDI channel
* `5` - Pulses per step
* `6` - Acceleration
* `7` - MIDI ID / MSB
* `8` - Remote sync

#### Enable or disable

* `SECTION` value: `0`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Enabled

#### Invert state

* `SECTION` value: `1`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Enabled

#### Encoding mode

* `SECTION` value: `2`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `0` - `8`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - 7Fh01h encoding
* `1` - 3Fh41h encoding
* `2` - Program change
* `3` - Control change
* `4` - Preset change
* `5` - Pitch bend
* `6` - NRPN 7-bit
* `7` - NPRN 8-bit
* `8` - Control change 14-bit

#### MIDI ID / LSB

* `SECTION` value: `3`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `0` - `7F`
* Default: Incrementing (value matches parameter index)

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### MIDI channel

* `SECTION` value: `4`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `1` - `10`
* Default: `1`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - `10`

#### Pulses per step

* `SECTION` value: `5`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `2` - `4`
* Default: `4`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `2` - `4`

#### Acceleration

* `SECTION` value: `6`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `0` - `3`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Slow
* `2` - Medium
* `3` - Fast

#### MIDI ID / MSB

* `SECTION` value: `7`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `0` - `7F`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### Remote sync

* `SECTION` value: `8`
* `INDEX` range: `0` - `n` (max number of supported encoders)
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the encoder

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Enabled

### Analog configuration block

* `BLOCK` value: `3`
* `SECTION` range: `0` - `8`

List of sections (`SECTION` value):

* `0` - Enabled/disabled
* `1` - Invert state
* `2` - Type
* `3` - MIDI ID / LSB
* `4` - MIDI ID / MSB
* `5` - Lower CC limit / LSB
* `6` - Lower CC limit / MSB
* `7` - Upper CC limit / LSB
* `8` - Upper CC limit / MSB
* `9` - MIDI channel

#### Enable or disable

* `SECTION` value: `0`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Enabled

#### Invert

* `SECTION` value: `1`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Enabled

#### Type

* `SECTION` value: `2`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `7`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - Potentiometer with CC message, 7-bit
* `1` - Potentiometer with note message
* `2` - FSR
* `3` - Button
* `4` - NRPN, 7-bit
* `5` - NRPN, 14-bit
* `6` - Pitch Bend
* `7` - Potentiometer with CC message, 14-bit

#### MIDI ID / LSB

* `SECTION` value: `3`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `7F`
* Default: Incrementing (value matches parameter index)

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### MIDI ID / MSB

* `SECTION` value: `4`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `7F`
* Default: 0

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### Lower CC limit / LSB

* `SECTION` value: `5`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `7F`
* Default: 0

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### Lower CC limit / MSB

* `SECTION` value: `6`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `7F`
* Default: 0

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### Upper CC limit / LSB

* `SECTION` value: `7`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `7F`
* Default: `7F`

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### Upper CC limit / MSB

* `SECTION` value: `8`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `0` - `7F`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### MIDI channel

* `SECTION` value: `9`
* `INDEX` range: `0` - `n` (max number of supported analog components)
* `NEW_VALUE` range: `1` - `10`
* Default: `1`

List of parameters (`INDEX` value):

* Each parameter represents the index of the analog component

Allowed values (`NEW_VALUE` value):

* `1` - `10`

### LED configuration block

* `BLOCK` value: `4`
* `SECTION` range: `0` - `6`

List of sections (`SECTION` value):

* `0` - LED color testing
* `1` - LED blink testing
* `2` - Global settings
* `3` - Activation note
* `4` - RGB enabled/disabled
* `5` - Control type
* `6` - MIDI channel

#### LED color testing

*Note: this is not persistent setting*

* `SECTION` value: `0`
* `INDEX` range: `0` - `n` (max number of supported LEDs)
* `NEW_VALUE` range: `0` - `7`

List of parameters (`INDEX` value):

* Each parameter represents the index of the LED

Allowed values (`NEW_VALUE` value):

* `0` - Off (no color)
* `1` - Red
* `2` - Green
* `3` - Yellow
* `4` - Blue
* `5` - Magenta
* `6` - Cyan
* `7` - White

When testing single color LED, color setting is ignored. When using `GET` message in this section for single color LED, Red color is returned (value `1`).

#### LED blink testing

*Note: this is not persistent setting. LED must be turned on for this setting to take any effect.*

* `SECTION` value: `1`
* `INDEX` range: `0` - `n` (max number of supported LEDs)
* `NEW_VALUE` range: `0` - `1`

List of parameters (`INDEX` value):

* Each parameter represents the index of the LED

Allowed values (`NEW_VALUE` value):

* `0` - Disabled
* `1` - Enabled

#### Global settings

* `SECTION` value: `2`
* `INDEX` range: `0` - `2`
* `NEW_VALUE` range: Custom for each parameter
* Default: `0`

List of parameters (`INDEX` value):

* `0` - Blink with MIDI clock
* `1` - Fade speed
* `2` - Enable startup animation

Allowed values (`NEW_VALUE` value):

* `0` - Enable blink with MIDI clock: `0`- `1`
* `1` - Fade speed: `0`- `A`
* `2` - Enable startup animation: `0`- `1`

#### Activation ID

* `SECTION` value: `3`
* `INDEX` range: `0` - `n` (max number of supported LEDs)
* `NEW_VALUE` range: `0` - `7F`
* Default: Incrementing (value matches parameter index)

List of parameters (`INDEX` value):

* Each parameter represents the index of the LED

Allowed values (`NEW_VALUE` value):

* `0` - `7F`

#### RGB enable or disable

*Note: Even though number of supported RGB LEDs is total number of LEDs divided by 3, this command takes as an argument single-color LED index.*

* `SECTION` value: `4`
* `INDEX` range: `0` - `n` (max number of supported LEDs)
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the LED

Allowed values (`NEW_VALUE` value):

* `0` - `1`

#### Control type

* `SECTION` value: `5`
* `INDEX` range: `0` - `n` (max number of supported LEDs)
* `NEW_VALUE` range: `0` - `9`
* Default: `0`

List of parameters (`INDEX` value):

* Each parameter represents the index of the LED

Allowed values (`NEW_VALUE` value):

* `0` - MIDI in / Note for LED state, CC for LED blinking
* `1` - Local / Note for LED state, no blinking
* `2` - MIDI in / CC for LED state, Note for LED blinking
* `3` - Local / CC for LED state, no blinking
* `4` - MIDI in / Program change for LED state, no blinking
* `5` - Local / Program change for LED state, no blinking
* `6` - MIDI in / Note for LED state and LED blinking
* `7` - Local / Note for LED state and LED blinking
* `8` - MIDI in / CC for LED state and LED blinking
* `9` - Local / CC for LED state and LED blinking

#### Activation velocity

* `SECTION` value: `6`
* `INDEX` range: `0` - `n` (max number of supported LEDs)
* `NEW_VALUE` range: `1` - `7F`
* Default: `7F`

List of parameters (`INDEX` value):

* Each parameter represents the index of the LED

Allowed values (`NEW_VALUE` value):

* `1` - `7F`

#### MIDI channel

* `SECTION` value: `7`
* `INDEX` range: `0` - `n` (max number of supported LEDs)
* `NEW_VALUE` range: `1` - `10`
* Default: `1`

List of parameters (`INDEX` value):

* Each parameter represents the index of the LED

`SECTION` value: `7`

Allowed values (`NEW_VALUE` value):

* `1` - `10`

### Display configuration block

* `BLOCK` value: `5`
* `SECTION` range: `0` - `1`

List of sections (`SECTION` value):

* `0` - Features
* `1` - Settings

#### Features

* `SECTION` value: `0`
* `INDEX` range: `0` - `4`
* `NEW_VALUE` range: `0` - `1`
* Default: `0`

List of parameters (`INDEX` value):

* `0` - Enable display
* `1` - Welcome message on startup
* `2` - SW/HW version info on startup
* `3` - Alternate MIDI display

Allowed values (`NEW_VALUE` value):

* `0` - `1`

#### Settings

* `SECTION` value: `1`
* `INDEX` range: `0` - `3`
* `NEW_VALUE` range: Custom for each parameter
* Default: `0`

List of parameters (`INDEX` value):

* `0` - Display controller
* `1` - Display resolution
* `2` - MIDI event time
* `3` - Octave normalization value
* `4` - I2C address

Allowed values (`NEW_VALUE` value):

* `0` - Display controller:
  * `0` - Invalid
  * `1` - SSD1306
* `1` - Display resolution:
  * `0` - Invalid
  * `1` - 128x64
  * `2` - 128x32
* `2` - MIDI event time: `1`- `5`
* `3` - Octave normalization value: `0` - `7F`
* `4` - I2C address. Valid addresses are:
  * `0x78`
  * `0x7A`

## Component info messages

Component info messages have similar structure to special requests:

* `START`
* `M_ID_0`
* `M_ID_1`
* `M_ID_2`
* `MESSAGE_STATUS`
* `MESSAGE_PART`
* `SPECIAL_MESSAGE_ID`
* `BLOCK`
* `INDEX`
* `END`

`MESSAGE_STATUS` is always `01`(`ACK`).
`SPECIAL_MESSAGE_ID` value: `49`.

`BLOCK` is the block ID of component that is sending MIDI data - button (`1`), encoder (`2`) or analog (`3`).

`INDEX` is the component ID.

Unlike all other special messages, this message isn't sent to board - it's received from the board. This message is sent when SysEx configuration is enabled. It's used primarily for identifying component sending MIDI data.

Let's take a look at following scenario:

User has enabled analog input 1 (index 0).
* Request: `F0 00 53 43 00 00 01 00 03 00 00 01 F7`

When user moves potentiometer (default option for analog input), `BLOCK` byte in Component info message will be `3`, since that is analog block ID, and `INDEX` byte will be 0, since user has enabled analog input 1 (index 0).

* Component info message: `F0 00 53 43 01 00 49 03 00 F7`

This doesn't seem useful at first, but let's take a look at another example:

User wants to set CC number for potentiometer 1 (index 0) to 5.

* Request: `F0 00 53 43 00 00 01 00 03 03 00 05 F7`

Now, potentiometer sends CC 5. If the board was already enclosed (easy access isn't possible) and user wants to change CC for that potentiometer again, cable from potentiometer would had to be tracked to board. When SysEx is turned on, component info message sends the component ID.

The process is the same for buttons and encoders.

## Status messages

Each request sent to board receives response (except for factory reset and reboot requests). When board sends response, it sets `MESSAGE_STATUS` byte to value `1` if request was valid (or `0` if `WISH` byte is `BACKUP`), or other value if request was invalid. `MESSAGE_STATUS` has 13 possible states:

* `0` - Request
* `1` - Response/ACK (request is valid)
* `2` - Status error
* `3` - Handshake error
* `4` - Wish error
* `5` - Amount error
* `6` - Block error
* `7` - Section error
* `8` - Part error
* `9` - Index error
* `A` - New value error
* `B` - Message length error
* `C` - Write error
* `D` - Not supported error
* `E` - Read error

### Request

Code: `0`

Each request to the board *must* contain `REQUEST` (`0`) value in `MESSAGE_STATUS` byte.

### Response (ACK)

Code: `1`

Request was valid if response sets `MESSAGE_STATUS` to ACK (`1`).

### Status error

Code: `2`

This error happens when `MESSAGE_STATUS` isn't `REQUEST` (`0`) in request.

* Response: `F0 00 53 43 02 MESSAGE_PART F7`

### Handshake error

Code: `3`

This error is returned when request is correct, but handshake request hasn't been sent to board (or SysEx connection has been closed).

* Response: `F0 00 53 43 03 00 F7`

### Wish error

Code: `4`

This error is returned when `WISH` is anything other than `GET`, `SET` or `BACKUP`.

* Response: `F0 00 53 43 04 MESSAGE_PART F7`

### Amount error

Error code: `5`

This error is returned when `AMOUNT` is anything other than `SINGLE` or `ALL`.

* Response: `F0 00 53 43 05 MESSAGE_PART F7`

### Block error

Error code: `6`

This error is returned when `BLOCK` byte is incorrect.

* Response: `F0 00 53 43 06 MESSAGE_PART F7`

### Section error

Error code: `7`

This error is returned when `SECTION` byte is incorrect.

* Response: `F0 00 53 43 07 MESSAGE_PART F7`

### Part error

Code: `8`

This error is returned when message part is incorrect.

* Response: `F0 00 53 43 08 MESSAGE_PART F7`

### Index error

Error code: `9`

This error is returned when wanted parameter is incorrect.

* Response: `F0 00 53 43 09 MESSAGE_PART F7`

### New value error

Error code: `A`

This error is returned when `NEW_VALUE` is incorrect.

* Response: `F0 00 53 43 0A MESSAGE_PART F7`

### Message length error

Error code: `B`

This error is returned when request is too short.

* Response: `F0 00 53 43 0B MESSAGE_PART F7`

### Write error

* Response: `C`

This error is returned when writing new value to board has failed. This can happen if EEPROM on board is damaged (less likely) or if new value is incorrect (more likely).

Message: `F0 00 53 43 0C MESSAGE_PART F7`

### Not supported error

* Response: `D`

This error is returned when the requested block, section or index aren't supported on the board.

Message: `F0 00 53 43 0D MESSAGE_PART F7`

### Read error

* Response: `E`

This error is returned when the reading of requested index fails.

Message: `F0 00 53 43 0E MESSAGE_PART F7`

# Configuration examples

## GET command

*Note: All `GET` examples assume default board configuration.*

### Example #1: MIDI ID for analog component 5

User wants to find out MIDI ID for analog component 5.

* `MESSAGE_STATUS`: `0` ([Request](#request))
* `MESSAGE_PART`: `0`
* `WISH`: `GET` (`0`)
* `AMOUNT`: `SINGLE` (`0`)
* `BLOCK`: [Analog](#analog-configuration-block) (`3`)
* `SECTION`: [MIDI ID](#midi-id-lsb) (`3`)
* `INDEX`: `5`

* Request: `F0 00 53 43 00 00 00 00 03 03 05 F7`
* Response: `F0 00 53 43 01 00 05 F7`

When `WISH` is `GET`, wanted parameters are listed after `MESSAGE_PART` byte. In this case, MIDI ID for analog component 5 is 5, therefore, last byte is 5.

### Example #2: Encoding mode for all encoders

User wants to find out encoding mode for all encoders. OpenDeck supports total of 32 encoders, and number of parameters per SysEx message is 32, so in this case, we can set `MESSAGE_PART` byte to 0.

* `MESSAGE_STATUS`: `0` ([Request](#request))
* `MESSAGE_PART`: 0
* `WISH`: `GET` (`0`)
* `AMOUNT`: `ALL` (`1`)
* `BLOCK`: [Encoder](#encoder-configuration-block) (`2`)
* `SECTION`: [Encoding mode](#encoding-mode) (`2`)

`INDEX` byte doesn't need to be specified since `AMOUNT` is `ALL`.

* Request: `F0 00 53 43 00 00 00 01 02 02 F7`
* Response: `F0 00 53 43 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 F7`

Response returned 32 values for 32 encoders. Since all encoders have default encoding mode set to 7Fh01h (`0`), all 32  values are `0`.

### Example #3: Notes for all buttons

User wants to get notes for all buttons. Official OpenDeck board supports 96 buttons (64 on digital inputs and 32 on analog). Since there can only be 32 parameters per message, user has two options. First one is to simply send two GET ALL requests, one with `MESSAGE_PART` set to `0`, second with same byte set to `1` and third with `MESSAGE_PART` being `2`. Second option is to set `MESSAGE_PART` byte to special value, `7F`. In that case, board will keep returning messages for selected section until all parameters are sent.

* `MESSAGE_STATUS`: `0` ([Request](#request))
* `MESSAGE_PART`: `7F`
* `WISH`: `GET` (`0`)
* `AMOUNT`: `ALL` (`1`)
* `BLOCK`: [Buttons](#button-configuration-block) (`1`)
* `SECTION`: [MIDI ID](#midi-id) (`2`)

* Request: `F0 00 53 43 00 7F 00 01 01 02 F7`
* Response 1: `F0 00 53 43 01 00 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 10 11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F F7`
* Response 2: `F0 00 53 43 01 01 20 21 22 23 24 25 26 27 28 29 2A 2B 2C 2D 2E 2F 30 31 32 33 34 35 36 37 38 39 3A 3B 3C 3D 3E 3F F7`
* Response 3: `F0 00 53 43 01 02 40 41 42 43 44 45 46 47 48 49 4A 4B 4C 4D 4E 4F 50 51 52 53 54 55 56 57 58 59 5A 5B 5C 5D 5E 5F F7`

## SET command

### Example #1: Turn LED 1 on

User wants to turn LED 1 (index 0) on.

* `MESSAGE_STATUS`: `0` ([Request](#request))
* `MESSAGE_PART`: `1`
* `WISH`: `SET` (`1`)
* `AMOUNT`: `SINGLE` (`0`)
* `BLOCK`: [LEDs](#led-configuration-block) (`4`)
* `SECTION`: [LED color testing](#led-color-testing) (`5`)
* `INDEX`: `0` (LED 1)
* `NEW_VALUE`: `1`

`NEW_VALUE` represents LED color. This example assumes that we're trying to turn single-color LED on so any value between 1 and 7 will turn the LED on (see [LED color testing](#led-color-testing)). To turn LED off, value `0` needs to be specified.

* Request: `F0 00 53 43 00 00 01 00 04 05 00 71 F7`
* Response: `F0 00 53 43 01 00 F7`

### Example #2: Send program change on button 36

User wants to configure button 36 to send program change event instead of note event.

* `MESSAGE_STATUS`: `0` ([Request](#request))
* `MESSAGE_PART`: `1`
* `WISH`: `SET` (`1`)
* `AMOUNT`: `SINGLE` (`0`)
* `BLOCK`: [Button](#button-configuration-block) (`1`)
* `SECTION`: [MIDI message](#midi-message) (`1`)
* `INDEX`: `4` (index 0 in second message part is button index 32, 4 is 36)
* `NEW_VALUE`: Program change (`1`)

* Request: `F0 00 53 43 00 01 01 00 01 01 04 01 F7`
* Response: `F0 00 53 43 01 01 F7`

When `WISH` is `SET`, response contains only manufacturer ID bytes, message status and message part.

### Example #3: MIDI channel 5 for all available channels

User wants to set all MIDI channels to channel 5.

* `MESSAGE_STATUS`: `0` ([Request](#request))
* `MESSAGE_PART`: `0`
* `WISH`: `SET` (`1`)
* `AMOUNT`: `ALL` (`1`)
* `BLOCK`: [MIDI](#midi-configuration-block) (`0`)
* `SECTION`: [Channels](#channels) (`1`)
* `INDEX` byte isn't needed since `WISH` is `SET` and `AMOUNT` is `ALL`.
* `NEW_VALUE`: 05 05 05 05

* Request: `F0 00 53 43 00 00 01 01 00 01 05 05 05 05 F7`
* Response: `F0 00 53 43 41 F7`

When `WISH` byte is `SET`, and `AMOUNT` is `ALL`, all parameters within section must be specified. MIDI channel section has four channels, therefore four channels are listed after `SECTION` byte.

## BACKUP command

### Example #1: All hardware parameters for LED block

User wants to backup all parameter values for LED block, Hardware parameters section.

* `MESSAGE_STATUS`: `0` ([Request](#request))
* `MESSAGE_PART`: `7F` (All parts)
* `WISH`: `BACKUP` (`2`)
* `AMOUNT`: `ALL` (`1`)
* `BLOCK`: [LEDs](#led-configuration-block) (`4`)
* `SECTION`: [Hardware parameters](#hardware-parameters) (`0`)
* `INDEX`: No index necessary
* `NEW_VALUE` No new value necessary

* Request: `F0 00 53 43 00 7F 02 01 04 00 F7`
* Response: `F0 00 53 43 00 00 01 01 04 00 02 00 00 F7`

Response can be sent back to board since it's converted to request.