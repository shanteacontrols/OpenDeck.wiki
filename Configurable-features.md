All configurable features on OpenDeck board are grouped into several blocks. Each block has one or more sections.

- [MIDI block](#midi-block)
  - [Channels](#channels)
  - [Features](#features)
- [Button block](#button-block)
- [Encoder block](#encoder-block)
- [Analog block](#analog-block)
- [LED block](#led-block)

## MIDI block

MIDI block has two sections: channels and features. This block allows configuration of various settings related to MIDI protocol itself.

### Channels

Various components on OpenDeck board have different types of MIDI messages they can send. Each message type has its own channel, which can be configured using this section. Input channel is used to receive data from PC or other MIDI device. Below is a list of all possible configurable channels. Each MIDI channel can be set to any value between 1-16.

* Note
* Program change
* Control change
* Pitch bend
* MIDI input

### Features

This section allows configuration of several features related to sending and receiving of MIDI messages.

* Enable/disable standard note off
* Enable/disable running status (DIN MIDI only)
* Enable/disable DIN MIDI in to USB MIDI out converter

## Button block

Button block is used to configure buttons connected to OpenDeck board. This block has following sections:

* Button type (momentary/latching)
* Message type (note/program change)
* MIDI note

## Encoder block

This block is used to configure encoders connected to digital inputs on OpenDeck board. This block has the following sections:

* Enable/disable encoder
* Invert encoder value
* Encoding type (7Fh01h/3Fh41h)
* CC number

## Analog block

Analog block is used to configure components connected to analog section of OpenDeck board. This block has the following sections:

* Enable/disable analog input
* Invert analog value
* Analog input type (potentiometer/FSR/button)
* CC number
* Lower CC limit
* Upper CC limit

## LED block

This block is used to configure LEDs connected to OpenDeck board. This block has following sections:

* Hardware parameters:
  - total LED number
  - blink time
  - start-up LED switch time
  - start-up animation routine
  - fade speed
* LED activation note
* LED start-up number
* Enable/disable RGB LED
* Local LED control
* Test LED state (off/on/blink)