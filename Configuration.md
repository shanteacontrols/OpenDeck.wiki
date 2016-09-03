<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Special requests](#special-requests)
  - [Predefined requests](#predefined-requests)
    - [Handshake request](#handshake-request)
    - [Value size request](#value-size-request)
    - [Values per message request](#values-per-message-request)
  - [Custom requests](#custom-requests)
    - [Firmware version](#firmware-version)
    - [Hardware version](#hardware-version)
    - [Reboot](#reboot)
    - [Factory reset](#factory-reset)
- [Configuration messages](#configuration-messages)
  - [WISH byte](#wish-byte)
    - [GET](#get)
    - [SET](#set)
    - [BACKUP](#backup)
  - [AMOUNT byte](#amount-byte)
    - [SINGLE](#single)
    - [ALL](#all)
- [Parameter configuration bytes](#parameter-configuration-bytes)
    - [MIDI block](#midi-block)
      - [Features](#features)
        - [Standard note off](#standard-note-off)
        - [Running status](#running-status)
        - [DIN MIDI in to USB MIDI out](#din-midi-in-to-usb-midi-out)
      - [Channels](#channels)
        - [Note channel](#note-channel)
        - [Program change channel](#program-change-channel)
        - [Continuous change channel](#continuous-change-channel)
        - [Input channel](#input-channel)
    - [Button configuration block](#button-configuration-block)
      - [Type](#type)
      - [MIDI message](#midi-message)
      - [MIDI ID](#midi-id)
    - [Encoder configuration block](#encoder-configuration-block)
      - [Enable or disable](#enable-or-disable)
      - [Invert state](#invert-state)
      - [Encoding mode](#encoding-mode)
        - [7Fh01h encoding](#7fh01h-encoding)
        - [3Fh41h encoding](#3fh41h-encoding)
      - [MIDI ID](#midi-id-1)
    - [Analog configuration block](#analog-configuration-block)
      - [Enabled or disabled](#enabled-or-disabled)
      - [Invert](#invert)
      - [Type](#type-1)
        - [Potentiometer](#potentiometer)
        - [FSR](#fsr)
      - [MIDI ID](#midi-id-2)
        - [Lower CC limit](#lower-cc-limit)
      - [Upper CC limit](#upper-cc-limit)
    - [LED configuration block](#led-configuration-block)
      - [Hardware parameters](#hardware-parameters)
        - [Total LED number](#total-led-number)
        - [Blink time](#blink-time)
        - [Start-up switch time](#start-up-switch-time)
        - [Start-up routine](#start-up-routine)
        - [Fade time](#fade-time)
      - [Activation note](#activation-note)
      - [Start-up number](#start-up-number)
      - [RGB enabled or disabled](#rgb-enabled-or-disabled)
      - [LED state testing](#led-state-testing)
  - [Configuration examples](#configuration-examples)
    - [GET command](#get-command)
      - [SET command](#set-command)
      - [BACKUP command](#backup-command)
  - [Component info messages](#component-info-messages)
  - [Status messages](#status-messages)
    - [Request](#request)
    - [Response (ACK)](#response-ack)
    - [Status error](#status-error)
    - [Handshake error](#handshake-error)
    - [Wish error](#wish-error)
    - [Amount error](#amount-error)
    - [Block error](#block-error)
    - [Section error](#section-error)
    - [Part error](#part-error)
    - [Index error](#index-error)
    - [New value error](#new-value-error)
    - [Message length error](#message-length-error)
    - [Write error](#write-error)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

OpenDeck board hosts large amount of configurable persistent parameters. All configuration options are grouped in five blocks. Each block has its own sections and each section has a number of parameters which are possible to edit. Depending on implementation, parameters in section can have defined range of values which are possible to assign. Within sections, settings can be applied either to single or to all parameters. All OpenDeck configuration is done using custom protocol written using MIDI SysEx messages. This document will explain in depth OpenDeck SysEx protocol and how to configure the board using SysEx commands.

*Note: each byte in this section is written in hex notation.*

Each MIDI SysEx message starts with `START` (`F0`) byte and ends with `STOP` (`F7`) byte. `START` byte is usually followed by manufacturer ID. OpenDeck uses three bytes for manufacturer ID and each message *must* contain those bytes after `START` byte. Manufacturer bytes ensure that SysEx message doesn't end up on wrong MIDI controller. OpenDeck uses following bytes for manufacturer ID:

1. `M_ID_0`: `00`
2. `M_ID_1`: `53`
3. `M_ID_2`: `43`

If manufacturer bytes aren't specified (or they're wrong), OpenDeck won't respond.

There are four types of SysEx messages on OpenDeck:

1. Special requests
2. Configuration messages
4. Component info messages
5. Status messages

SysEx messages differ from type to type, however, they all have several bytes in common. Those bytes are `START`, `M_ID_1`, `M_ID_2`, `M_ID_3`, `MESSAGE_STATUS`, `MESSAGE_PART` and `END`. This applies to both requests and response (except for few messages which don't return anything). When requesting data, `MESSAGE_STATUS` *always* needs to be set to `0`. When receiving response, that byte will change into `1` if request was valid, or specific error code if request was invalid. `MESSAGE_PART` needs to be set to `0` unless getting or setting parameter in section with larger amount of parameters. More on that later.

# Special requests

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

## Predefined requests

There are three predefined requests:

1. Handshake request
2. Value size request
3. Values per message request

### Handshake request

Handshake request has `0` as `SPECIAL_REQUEST_ID`.

Before attempting to use SysEx messages to configure OpenDeck board, this message must be sent to board. Hanshake request enables SysEx configuration.

Handshake request: `F0 00 53 43 00 00 00 F7`

After handshake request has been sent, controller will respond with following message: `F0 00 53 43 01 00 F7`

Like request, every response always has three manufacturer ID bytes after `START` byte. Fifth byte (`01`) is `MESSAGE_STATUS` byte. Since the request was valid, this byte is set to `1`. Sixth byte (`00`) refers to `MESSAGE_PART` and is always `0` on special requests. Last byte is always SysEx `STOP` byte.

After the board responds to handshake request, user can continue with board configuration for 1 minute. If no SysEx message is sent for more
than one minute, handshake message needs to be sent again. Reasoning behind this is that while in SysEx configuration mode, board sends additional component IDs which aren't necessary during the normal operation, but are needed to identify component sending MIDI input. To reduce amount of data that is being sent, SysEx config gets disabled automatically after one minute.

### Value size request

Value size request has `1` as `SPECIAL_REQUEST_ID`.

Depending on how the protocol is configured, requested and new values can have either one or two bytes. Two-byte values are necessary when there are parameters with index larger than 127, or when certain value can be larger than 127. OpenDeck board is configured for single-byte values, so this request will return `1`.

* Request: `F0 00 53 43 00 00 01 F7`
* Response: `F0 00 53 43 01 00 01 F7`

Returned data for each request starts after `MESSAGE_PART` byte. In this case, there is only one value to be returned (`1`).

### Values per message request

Values per message request has `2` as `SPECIAL_REQUEST_ID`.

SysEx buffer takes relatively large amount of space in firmware. In order to reduce buffer size, messages are limited to specified size. OpenDeck limits messages to 32 values. `START`, `M_ID_1`, `M_ID_2`, `M_ID_3`, `MESSAGE_STATUS`, `MESSAGE_PART` and `END` bytes do not count in.

* Request: `F0 00 53 43 00 00 02 F7`
* Response: `F0 00 53 43 01 00 20 F7`

Response returns 32 (`20` in hex notation).

## Custom requests

Custom requests on OpenDeck board are:

1. Firmware version
2. Hardware version
3. Reboot
4. Factory reset

### Firmware version

Firmware version has `56` as `SPECIAL_REQUEST_ID`.

This request will return firmware version currently running on board using three bytes. First byte is major version, second byte is minor version and third byte is revision.

* Request: `F0 00 53 43 00 00 56 F7`
* Response: `F0 00 53 43 01 00 00 01 41 F7`

When converted to decimal system, firmware version (as of date of this writing) reads as v0.1.65.

### Hardware version

Hardware version has `42` as `SPECIAL_REQUEST_ID`.

This request will return current version of OpenDeck board in same format as firmware version (major.minor.revision).

* Request: `F0 00 53 43 00 00 42 F7`
* Response: `F0 00 53 43 01 00 01 00 01 F7`

Hardware version for current OpenDeck board reads as v1.0.1.

### Reboot

Reboot has `7F` as `SPECIAL_REQUEST_ID`.

This request will simply reboot the board. All the LEDs that were on will slowly fade out after reboot request.

* Request: `F0 00 53 43 00 00 7F F7`
* Response: No response

### Factory reset

Factory reset has `44` as `SPECIAL_REQUEST_ID`.

When this message is sent to board, the board will restore all configurable parameters back to default value. After this process is complete, board will slowly fade out all LEDs that were on and reboot.

* Request: `F0 00 53 43 00 00 44 F7`
* Response: No response

# Configuration messages

Configuration messages have the following structure:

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

`MESSAGE_PART` determines which section part we want to configure. For instance, if a section has 64 parameters, and OpenDeck is configured to use 32 parameters per message, to access parameters 33-64, `MESSAGE_PART` byte needs to be set to 1 (parts start from `0`).
`WISH` determines what the user wants with selected parameter (get, set or backup).
`AMOUNT` determines how many parameters user wants to configure (single or all).
`BLOCK` and `SECTION` determine parameter category.
`INDEX` is the value user wants to manipulate.
`NEW_VALUE` is the new value user wants to apply to specified index.

Items marked with asterisk aren't needed in certain scenarios. For instance, if we want to get all parameters within section, index and new value bytes aren't needed and will be ignored if they're specified.

## WISH byte

There are three options available:

1. `GET`
2. `SET`
3. `BACKUP`

### GET

SysEx `WISH` ID: `0`

Used to retrieve one or more parameters from the board.

### SET

SysEx `WISH` ID: `1`

Used to set one or more parameters to new value.

### BACKUP

SysEx `WISH` ID: `2`

This option is used when user wants to backup selected parameters. When this request is sent to board, board doesn't send usual response, but formats it to look like `SET` command instead. Using backup command it's easy to create a backup script.

## AMOUNT byte
After `GET` or `SET` command, `AMOUNT` byte is needed. `AMOUNT` determines amount of parameters user wants to manipulate. There are two choices for `AMOUNT` byte:

1. `SINGLE`
2. `ALL`

### SINGLE

SysEx `AMOUNT` ID: `0`

Used to get, set or restore single parameter within block section.

### ALL

SysEx `AMOUNT` ID: `1`

Used to get, set or restore all parameters within block section.

## Parameter configuration bytes

`BLOCK`, `SECTION`, `INDEX` and `NEW_VALUE` bytes are used to manipulate specific parameter.

`BLOCK` determines which part of the board user wants to configure. `BLOCK` byte comes after `AMOUNT` byte. There are five options available:

1. MIDI
2. Button
3. Encoder
4. Analog
5. LED

Each block has its own sections for precise determination of parameter user wants to configure. Section is determined with `SECTION` byte. Inside section, `INDEX` byte must be specified to determine parameter user wants to manipulate. If `WISH` byte is `SET`, `NEW_VALUE` must be specified to set new value to selected parameter.

### MIDI block