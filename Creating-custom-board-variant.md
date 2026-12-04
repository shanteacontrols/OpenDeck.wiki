OpenDeck is built on top of Zephyr. Zephyr is an embedded operating system
and build framework that provides board support, device configuration, drivers,
and build tooling for many MCUs and development boards.

OpenDeck targets (boards) sit on top of a Zephyr board.
OpenDeck adds its own target-specific hardware description through overlays and
bindings, while Zephyr provides the lower-level board and peripheral support.

This page focuses on the parts you normally edit: the OpenDeck target overlays
under `app/boards/opendeck/`. The Zephyr board layer is mentioned only where it
is required for the target to build.

- [Overview](#overview)
- [What A Binding Is](#what-a-binding-is)
- [Terminology](#terminology)
- [Files You Need](#files-you-need)
- [File And Merge Layout](#file-and-merge-layout)
- [Minimal Target](#minimal-target)
- [GPIO Note](#gpio-note)
- [UART Note](#uart-note)
- [Pinctrl Note](#pinctrl-note)
- [I2C Note](#i2c-note)
- [Mandatory Nodes](#mandatory-nodes)
  - [Metadata](#metadata)
- [Component Nodes](#component-nodes)
  - [Switches](#switches)
  - [Basic outputs](#basic-outputs)
  - [LED strips](#led-strips)
  - [Analog Inputs](#analog-inputs)
  - [Transports](#transports)
  - [I2C Bus](#i2c-bus)
  - [Touchscreen](#touchscreen)
  - [Traffic Indicators](#traffic-indicators)
  - [Bootloader](#bootloader)
- [Additional Nodes](#additional-nodes)
  - [Helper Metadata](#helper-metadata)
- [Index Remapping](#index-remapping)
- [Building](#building)

## Overview

An OpenDeck target is built with:

```sh
make TARGET=<target>
```

For that to work, the repository needs:

* an OpenDeck firmware overlay:
  * `app/boards/opendeck/<target>/firmware.overlay`
* an OpenDeck bootloader overlay:
  * `app/boards/opendeck/<target>/bootloader.overlay`
* a matching board layer selected by metadata inside that overlay
  * `app/boards/zephyr/<board>/`

The target name is simply the directory name under `app/boards/opendeck/`.
For example, `app/boards/opendeck/my_custom_target/` is built with
`make TARGET=my_custom_target`.
By default, that same target name is also used during runtime:

* USB MIDI and BLE MIDI use `OpenDeck | <target>`
* DFU / bootloader USB uses `OpenDeck DFU | <target>`

The OpenDeck firmware overlay describes the controller itself:

* switches
* analog inputs
* outputs
* DIN MIDI
* display
* touchscreen
* optional traffic indicators
* helper metadata used by build and test tooling

The matching board layer handles the low-level MCU/board setup needed to host that target:

* flash partitions
* retained boot-mode memory
* shared SRAM layout
* pinctrl groups and low-level peripheral setup
* board-level Kconfig shared by all targets using that Zephyr board

For the full board-layer layout, see [app/boards/README.md](https://github.com/shanteacontrols/OpenDeck/blob/master/app/boards/README.md).

So in practice, you mostly describe parts of the target inside `firmware.overlay`
using blocks such as `opendeck-switches { ... }` or `opendeck-outputs { ... }`.
Each such block must follow the rules defined by its binding.

## What A Binding Is

A binding in Zephyr is a file that defines which properties a devicetree block
may contain and what those properties mean.

In OpenDeck, each block such as `opendeck-switches { ... }`,
`opendeck-outputs { ... }`, or `opendeck-analog { ... }` has its own binding.

In other words, the overlay is the file you edit, and the binding is the
rulebook that tells you what is valid inside each block in that file.

For each such block, the binding tells you:

* what the block is called
* which keys it accepts
* which keys are required
* what each key means

In Zephyr documentation, these blocks are usually called nodes. This page uses
`block` first because it is a bit easier to read, but `block` and `node` refer
to the same thing here.

Example:

* `opendeck,switches` is the binding for the switch block or node
* `mode`, `native-gpios`, `rows`, `columns`, and similar properties are keys defined by that binding

The actual binding files live under:

```text
app/dts/bindings/opendeck/
```

The bindings tell you which keys are valid in those overlays. They are fixed and do not require editing. Custom targets need only overlay modifications.

## Terminology

Only a few devicetree terms show up repeatedly in these examples:

* `compatible`
  * tells the system which binding a node uses
  * example: `compatible = "opendeck,switches";`
* node label
  * the name before the `:`
  * example: `opendeck_switches:` in `opendeck_switches: opendeck-switches { ... }`
  * this is how code and other devicetree nodes refer to that node later
* phandle
  * a reference to another devicetree node
  * example: `uart = <&uart0>;` or `i2c = <&i2c1>;`
* GPIO phandle
  * a GPIO reference that includes controller, pin number, and flags
  * example: `<&gpio0 2 GPIO_ACTIVE_LOW>`
* flags
  * extra GPIO settings such as polarity or pull-up
  * examples: `GPIO_ACTIVE_LOW`, `GPIO_ACTIVE_HIGH`, `GPIO_PULL_UP`

For more detail, see the Zephyr devicetree guide:
https://docs.zephyrproject.org/latest/build/dts/index.html

## Files You Need

At minimum, add:

```text
app/boards/opendeck/<target>/firmware.overlay
app/boards/opendeck/<target>/bootloader.overlay
```

If the selected Zephyr board does not already have an OpenDeck board layer,
add one too:

```text
app/boards/zephyr/<board>/firmware.overlay
app/boards/zephyr/<board>/firmware.conf
app/boards/zephyr/<board>/bootloader.overlay
app/boards/zephyr/<board>/bootloader.conf
```

The board layer can also provide shared or image-specific extras:

```text
app/boards/zephyr/<board>/common.overlay
app/boards/zephyr/<board>/common.conf
app/boards/zephyr/<board>/mcuboot.conf
app/boards/zephyr/<board>/network.conf
app/boards/zephyr/<board>/usb.conf
app/boards/zephyr/<board>/sysbuild.cmake
```

The target can also have a shared target overlay:

```text
app/boards/opendeck/<target>/common.overlay
```

Use it only for OpenDeck target hardware that must be visible in firmware,
MCUboot, and the OpenDeck bootloader. Do not put `opendeck_transports` there;
transport declarations stay image-specific in `firmware.overlay` and
`bootloader.overlay`.

The firmware overlay contains the runtime OpenDeck target description:

* target metadata
* switches, analog inputs, outputs, transports, displays, touchscreens, and indicators
* target-specific runtime routing such as DIN MIDI UART, touchscreen UART, or I2C bus phandles

The bootloader overlay contains the smaller set of nodes needed by the OpenDeck
bootloader:

* `opendeck,bootloader`
* hardware bootloader-entry GPIO
* optional traffic indicators used while the bootloader is active
* transport declarations needed by the bootloader image, such as USB or network recovery support

Optional target-specific Kconfig fragments can also exist when a target needs
configuration beyond the common defaults:

```text
app/boards/opendeck/<target>/network.conf
app/boards/opendeck/<target>/firmware.conf
app/boards/opendeck/<target>/bootloader.conf
app/boards/opendeck/<target>/mcuboot.conf
```

Use target-level `network.conf` only for network tuning tied to this OpenDeck
target's hardware. It is merged into firmware and bootloader images only when
that image enables network transport.

Native host tests do not use target DTS overlays; they import resolved target
metadata from the already-built firmware image.

## File And Merge Layout

OpenDeck builds three images with sysbuild:

* firmware application
* OpenDeck bootloader
* MCUboot

The OpenDeck target layer and the Zephyr board layer are merged into those
images in a fixed order.

Firmware overlay order:

1. upstream Zephyr board DTS
2. `app/boards/zephyr/<board>/common.overlay`, if it exists
3. `app/boards/zephyr/<board>/firmware.overlay`
4. `app/boards/opendeck/<target>/common.overlay`, if it exists
5. `app/boards/opendeck/<target>/firmware.overlay`
6. generated firmware USB MIDI label overlay, when USB MIDI is enabled

OpenDeck bootloader overlay order:

1. upstream Zephyr board DTS
2. `app/boards/zephyr/<board>/common.overlay`, if it exists
3. `app/boards/zephyr/<board>/bootloader.overlay`
4. `app/bootloader/firmware_loader.overlay`
5. `app/boards/opendeck/<target>/common.overlay`, if it exists
6. `app/boards/opendeck/<target>/bootloader.overlay`

MCUboot overlay order:

1. upstream Zephyr board DTS
2. `app/boards/zephyr/<board>/common.overlay`, if it exists
3. `app/boards/opendeck/<target>/common.overlay`, if it exists
4. `app/boards/opendeck/<target>/bootloader.overlay`
5. `app/sysbuild/mcuboot.overlay`

Put flash partitions in `app/boards/zephyr/<board>/common.overlay`, not in a
separate `partitions.overlay`. Partitions must be identical for firmware,
MCUboot, and the OpenDeck bootloader.

Config fragments follow the same split:

* board-layer `common.conf` applies before image-specific firmware,
  bootloader, or MCUboot config
* board-layer `firmware.conf`, `bootloader.conf`, and `mcuboot.conf` hold
  low-level image-specific board setup
* board-layer `network.conf` holds reusable network-driver tuning for every
  OpenDeck target using that Zephyr board layer
* target-layer `network.conf` holds network-driver tuning for target hardware
  that is not shared by every target using the same Zephyr board layer
* target-layer `firmware.conf` and `bootloader.conf` are optional and should
  contain OpenDeck target decisions, such as disabling a transport on one target
  without changing every target that uses the same Zephyr board

## Minimal Target

A very small firmware overlay can look like this:

```dts
/ {
    opendeck_metadata: opendeck-metadata {
        compatible = "opendeck,metadata";
        zephyr-board = "rpi_pico/rp2040";
    };

    opendeck_switches: opendeck-switches {
        compatible = "opendeck,switches";
        mode = "native";
        native-gpios =
            <&gpio0 2 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>,
            <&gpio0 3 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
    };

    opendeck_outputs: opendeck-outputs {
        compatible = "opendeck,outputs";
        mode = "native";
        native-gpios =
            <&gpio0 14 GPIO_ACTIVE_HIGH>,
            <&gpio0 15 GPIO_ACTIVE_HIGH>;
    };
};
```

That is enough to describe:

* two native switches
* two native outputs

The matching bootloader overlay must at least provide the OpenDeck bootloader
node used for hardware recovery entry. Use a dedicated button if the target has
one; otherwise reuse the first OpenDeck switch.

```dts
/ {
    opendeck_bootloader: opendeck-bootloader {
        compatible = "opendeck,bootloader";
        gpios = <&gpio0 2 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
        label = "OpenDeck recovery";
    };
};
```

## GPIO Note

GPIO controller names are not universal. Different base boards expose them
through different devicetree labels, so the phandles you use in the target
overlay depend on the selected board layer.

Examples from this repository:

* RP2040-based targets such as `pico` and `opendeck31` use `&gpio0`:

```dts
native-gpios =
    <&gpio0 2 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>,
    <&gpio0 3 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
```

* STM32-based targets such as `opendeck21` and `blackpill411` use ports like
  `&gpioa`, `&gpiob`, and `&gpioc`:

```dts
native-gpios =
    <&gpioa 4 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>,
    <&gpioc 4 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
```

So when copying examples, keep the OpenDeck node structure the same but adjust
the GPIO phandles to match the base board used by your target.

## UART Note

UART references work the same way as GPIO references: the UART controller names
come from the selected board layer.

For example, a target may use:

```dts
uart = <&uart0>;
```

or:

```dts
uart = <&uart1>;
```

depending on how that base board exposes its UART peripherals.

These UART phandles are usually defined in the target's `firmware.overlay`
because they describe how this specific OpenDeck target uses the board's
available UART peripherals at runtime. This is why DIN MIDI and touchscreen
UART assignments are normally added there.

Example from the RP2040 targets in this repository:

Board-layer `app/boards/zephyr/rpi_pico_rp2040/firmware.overlay`:

```dts
&uart1 {
    current-speed = <115200>;
    status = "okay";
    pinctrl-0 = <&uart1_touchscreen_default>;
    pinctrl-names = "default";
};
```

Target-layer `app/boards/opendeck/opendeck31/firmware.overlay`:

```dts
&opendeck_touchscreen {
    uart = <&uart1>;
};

&opendeck_transports {
    uart = <&uart0>;
};
```

## Pinctrl Note

`pinctrl` is the part that tells the MCU which physical pins should be used for
peripherals such as UART and I2C, and which alternate-function/electrical
settings should be applied to those pins.

This is a lower-level detail and also the reason why UART, I2C, PWM, and ADC
setup can appear in two layers:

* the board layer defines pinctrl groups, ADC channel nodes, and board-level
  cleanup or defaults
* the OpenDeck target layer connects OpenDeck nodes to those peripherals and
  enables the runtime peripherals used by that target

Keep shared board routes in the board layer. Keep target-specific pinctrl in the
OpenDeck layer when the route only makes sense for that one target, for example
product-specific ADC mux pins or PWM output allocations.

Example from `app/boards/zephyr/rpi_pico_rp2040/firmware.overlay`:

```dts
&pinctrl {
    uart1_touchscreen_default: uart1_touchscreen_default {
        group1 {
            pinmux = <UART1_TX_P4>;
        };

        group2 {
            pinmux = <UART1_RX_P5>;
            input-enable;
        };
    };
};

&uart1 {
    current-speed = <115200>;
    status = "disabled";
    pinctrl-0 = <&uart1_touchscreen_default>;
    pinctrl-names = "default";
};
```

Then the OpenDeck target layer enables the UART it actually uses and points the
touchscreen at it:

```dts
&uart1 {
    status = "okay";
};
```

```dts
&opendeck_touchscreen {
    uart = <&uart1>;
};
```

## I2C Note

I2C references follow the same pattern. The controller name depends on the
selected board layer, for example:

```dts
i2c = <&i2c0>;
```

or:

```dts
i2c = <&i2c1>;
```

The matching board layer usually carries the low-level pinctrl setup needed for
that controller.

The OpenDeck I2C node receives its `bus` phandle in the target's
`firmware.overlay`, because that is where the target-specific runtime
connection to the board's I2C peripheral is described. I2C is a generic
OpenDeck bus now; displays are one user of it, but sensors and other I2C
peripherals can use the same target bus.

Example from the RP2040 targets in this repository:

Target-layer `app/boards/opendeck/opendeck31/common.overlay`:

```dts
opendeck_i2c_bus: &i2c1 {};
```

Target-layer `app/boards/opendeck/opendeck31/firmware.overlay`:

```dts
&pinctrl {
    i2c1_display_2_3: i2c1_display_2_3 {
        group1 {
            pinmux = <I2C1_SDA_P2>, <I2C1_SCL_P3>;
            input-enable;
            input-schmitt-enable;
        };
    };
};

&i2c1 {
    status = "okay";
    pinctrl-0 = <&i2c1_display_2_3>;
    pinctrl-names = "default";
};

opendeck_i2c: opendeck-i2c {
    compatible = "opendeck,i2c";
    bus = <&opendeck_i2c_bus>;
};
```

# Mandatory Nodes

Every target must define `opendeck,metadata`.

## Metadata

This node points the target at the matching board layer:

```dts
opendeck_metadata: opendeck-metadata {
    compatible = "opendeck,metadata";
    zephyr-board = "<upstream-board>";
};
```

Possible keys for `opendeck,metadata`:

* `zephyr-board`
  * required
  * base upstream Zephyr board target used by this OpenDeck target
* `board-name`
  * optional
  * override for the runtime-facing OpenDeck board name used for USB, BLE, and DFU device naming

When `board-name` is defined, those runtime-facing names use it instead of
`<target>`.

Example:

```dts
opendeck_metadata: opendeck-metadata {
    compatible = "opendeck,metadata";
    zephyr-board = "rpi_pico/rp2040";
    board-name = "My Custom Board";
};
```

That `zephyr-board` value must map to a board-layer directory under:

```text
app/boards/zephyr/
```

with `/` replaced by `_`.

Example:

* `rpi_pico/rp2040` -> `app/boards/zephyr/rpi_pico_rp2040/`

# Component Nodes

These nodes describe the actual controller hardware and runtime features used by
the target.

All OpenDeck component nodes follow Zephyr's standard `status` convention.
Nodes are enabled by default. To disable a node, set:

```dts
status = "disabled";
```

Use this instead of deleting the node when the topology is normally present but
a specific target variant should not use it.

## Switches

Switches are described with `opendeck,switches`.

Supported modes are:

* `native`
* `shift-register`
* `matrix`

Possible keys for `opendeck,switches`:

* `mode`
  * required
  * one of `native`, `matrix`, `shift-register`
* `native-gpios`
  * direct GPIO inputs for native switch topology
* `rows`
  * row count for matrix topology
* `columns`
  * column count for matrix topology
* `shift-registers`
  * number of cascaded 8-bit input shift registers for shift-register topology
* `row-mode`
  * one of `native` or `shift-register`
  * row driver topology for matrix switches
* `row-gpios`
  * direct GPIO row signals for native matrix rows
* `data-gpios`
  * serial data input from cascaded switch shift registers or matrix row shift registers
* `clock-gpios`
  * shift clock for cascaded switch shift registers or matrix row shift registers
* `latch-gpios`
  * latch/load control for cascaded switch shift registers or matrix row shift registers
* `column-mode`
  * one of `direct` or `decoder`
  * column driver topology for matrix switches
* `column-gpios`
  * direct GPIO column signals for non-decoded matrix columns
* `decoder-a0-gpios`
  * decoder address bit 0
* `decoder-a1-gpios`
  * decoder address bit 1
* `decoder-a2-gpios`
  * decoder address bit 2
* `encoders`
  * enable encoder support derived from the switch topology
  * each encoder uses two switch inputs
* `index-remap`
  * optional logical-to-physical switch remap table

### Native switches

Use direct GPIOs:

```dts
opendeck_switches: opendeck-switches {
    compatible = "opendeck,switches";
    mode = "native";
    native-gpios =
        <&gpio0 2 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>,
        <&gpio0 3 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>,
        <&gpio0 4 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
};
```

Optional properties:

GPIO pull configuration now lives on the GPIO phandle itself:

```dts
native-gpios =
    <&gpio0 2 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>,
    <&gpio0 3 (GPIO_PULL_UP | GPIO_ACTIVE_LOW)>;
```

If the hardware already has external pull-ups, simply omit `GPIO_PULL_UP`.

Example targets:

* `arduino_nano_33_ble`
* `bergamot` ([sch/bergamot](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/bergamot))
* `blackpill411`
* `discovery_f407g`
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `nucleo_f767zi`
* `nucleo_h753zi`
* `pico`
* `pico2`
* `rooibos` ([sch/rooibos](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/rooibos))
* `teensy4`
* `teensy41`
* `ws_core405r`

### Shift-register switches

Use cascaded input shift registers:

```dts
opendeck_switches: opendeck-switches {
    compatible = "opendeck,switches";
    mode = "shift-register";
    shift-registers = <2>;
    data-gpios = <&gpio0 8 GPIO_ACTIVE_HIGH>;
    clock-gpios = <&gpio0 7 GPIO_ACTIVE_HIGH>;
    latch-gpios = <&gpio0 6 GPIO_ACTIVE_HIGH>;
};
```

Example targets:

* `dubfocus16t` ([sch/dubfocus](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/dubfocus))

### Matrix switches

Matrix switches use row and column scanning. Current switch-matrix support can mix:

* row mode:
  * `native`
  * `shift-register`
* column mode:
  * `direct`
  * `decoder`

Example with shift-register rows and decoded columns:

```dts
opendeck_switches: opendeck-switches {
    compatible = "opendeck,switches";
    mode = "matrix";
    rows = <16>;
    columns = <8>;
    row-mode = "shift-register";
    data-gpios = <&gpio0 8 GPIO_ACTIVE_HIGH>;
    clock-gpios = <&gpio0 7 GPIO_ACTIVE_HIGH>;
    latch-gpios = <&gpio0 6 GPIO_ACTIVE_HIGH>;
    column-mode = "decoder";
    decoder-a0-gpios = <&gpio0 11 GPIO_ACTIVE_HIGH>;
    decoder-a1-gpios = <&gpio0 10 GPIO_ACTIVE_HIGH>;
    decoder-a2-gpios = <&gpio0 9 GPIO_ACTIVE_HIGH>;
};
```

If the same switch topology should also expose encoders, add:

```dts
encoders;
```

Targets using matrix switches with native rows:

* `opendeck2` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))

Targets using matrix switches with shift-register rows:

* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))

## Basic outputs

Basic outputs are described with `opendeck,outputs`.

Supported modes are:

* `native`
* `pwm`
* `shift-register`
* `matrix`
* `max7219`

Possible keys for `opendeck,outputs`:

* `mode`
  * one of `native`, `pwm`, `shift-register`, `matrix`, `max7219`
* `native-gpios`
  * direct GPIO outputs for native output topology
* `pwms`
  * direct PWM outputs for PWM output topology
* `shift-registers`
  * number of cascaded shift registers for shift-register output topology
* `data-gpios`
  * serial data output for shift-register or MAX7219 topology
* `clock-gpios`
  * shift/serial clock for shift-register or MAX7219 topology
* `latch-gpios`
  * latch or chip-select control for shift-register or MAX7219 topology
* `enable-gpios`
  * optional output-enable control for shift-register output topology
* `row-gpios`
  * matrix output row signals
* `column-gpios`
  * matrix output column signals
* `decoder-a0-gpios`, `decoder-a1-gpios`, `decoder-a2-gpios`
  * decoder address signals for matrix output columns
* `drivers`
  * number of MAX7219 drivers
* `index-remap`
  * optional logical-to-physical output remap table

### Native outputs

```dts
opendeck_outputs: opendeck-outputs {
    compatible = "opendeck,outputs";
    mode = "native";
    native-gpios =
        <&gpio0 14 GPIO_ACTIVE_HIGH>,
        <&gpio0 15 GPIO_ACTIVE_HIGH>;
};
```

GPIO polarity now lives on the GPIO phandle itself:

```dts
native-gpios =
    <&gpio0 14 GPIO_ACTIVE_LOW>,
    <&gpio0 15 GPIO_ACTIVE_LOW>;
```

Example targets:

* `teensy4`
* `teensy41`

### PWM outputs

Use direct PWM channels:

```dts
opendeck_outputs: opendeck-outputs {
    compatible = "opendeck,outputs";
    mode = "pwm";
    pwms =
        <&pwm1 1 PWM_MSEC(1) PWM_POLARITY_NORMAL>,
        <&pwm1 2 PWM_MSEC(1) PWM_POLARITY_NORMAL>;
};
```

Each `pwms` entry contains the PWM controller, channel, period, and polarity.
Current OpenDeck PWM output targets use `PWM_MSEC(1)`, which is a `1 kHz`
default PWM frequency. Output levels are percentages: `0%` is off, `50%` is
half duty, and `100%` is fully on.

The PWM controller and pin routing must exist in the final devicetree. On MCUs
with alternate-function pinmuxing, that usually means defining reusable pinctrl
groups in the board layer and enabling the specific PWM controller used by the
target in `app/boards/opendeck/<target>/firmware.overlay`.

Example targets:

* `arduino_nano_33_ble`
* `blackpill411`
* `discovery_f407g`
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `nucleo_f767zi`
* `nucleo_h753zi`
* `olimex_esp32_poe`
* `pico`
* `pico2`
* `wesp32`
* `ws_core405r`

### Shift-register outputs

```dts
opendeck_outputs: opendeck-outputs {
    compatible = "opendeck,outputs";
    mode = "shift-register";
    shift-registers = <2>;
    data-gpios = <&gpio0 2 GPIO_ACTIVE_HIGH>;
    clock-gpios = <&gpio0 0 GPIO_ACTIVE_HIGH>;
    latch-gpios = <&gpio0 1 GPIO_ACTIVE_HIGH>;
    enable-gpios = <&gpio0 7 GPIO_ACTIVE_HIGH>;
};
```

No current target in the repository uses the direct shift-register output topology
without MAX7219 or matrix scanning. The `opendeck,outputs` binding still supports
it.

### Matrix outputs

```dts
opendeck_outputs: opendeck-outputs {
    compatible = "opendeck,outputs";
    mode = "matrix";
    row-gpios =
        <&gpio0 2 GPIO_ACTIVE_HIGH>,
        <&gpio0 3 GPIO_ACTIVE_HIGH>,
        <&gpio0 4 GPIO_ACTIVE_HIGH>,
        <&gpio0 5 GPIO_ACTIVE_HIGH>,
        <&gpio0 6 GPIO_ACTIVE_HIGH>,
        <&gpio0 7 GPIO_ACTIVE_HIGH>;
    column-gpios =
        <&gpio0 8 GPIO_ACTIVE_HIGH>,
        <&gpio0 9 GPIO_ACTIVE_HIGH>,
        <&gpio0 10 GPIO_ACTIVE_HIGH>,
        <&gpio0 11 GPIO_ACTIVE_HIGH>,
        <&gpio0 12 GPIO_ACTIVE_HIGH>,
        <&gpio0 13 GPIO_ACTIVE_HIGH>,
        <&gpio0 14 GPIO_ACTIVE_HIGH>,
        <&gpio0 15 GPIO_ACTIVE_HIGH>;
};
```

Matrix output row count is derived from the number of `row-gpios`. If `column-gpios` is used, column count is derived from that list. If decoder GPIOs are used, the current native-row matrix output driver selects 8 columns from the three decoder address lines.

Decoder-based matrix outputs look like this:

```dts
opendeck_outputs: opendeck-outputs {
    compatible = "opendeck,outputs";
    mode = "matrix";
    row-gpios =
        <&gpio0 2 GPIO_ACTIVE_LOW>,
        <&gpio0 3 GPIO_ACTIVE_LOW>,
        <&gpio0 4 GPIO_ACTIVE_LOW>,
        <&gpio0 5 GPIO_ACTIVE_LOW>,
        <&gpio0 6 GPIO_ACTIVE_LOW>,
        <&gpio0 7 GPIO_ACTIVE_LOW>;
    decoder-a0-gpios = <&gpio0 8 GPIO_ACTIVE_HIGH>;
    decoder-a1-gpios = <&gpio0 9 GPIO_ACTIVE_HIGH>;
    decoder-a2-gpios = <&gpio0 10 GPIO_ACTIVE_HIGH>;
};
```

Example targets:

* `opendeck2` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))

### MAX7219 outputs

```dts
opendeck_outputs: opendeck-outputs {
    compatible = "opendeck,outputs";
    mode = "max7219";
    drivers = <1>;
    data-gpios = <&gpio0 14 GPIO_ACTIVE_HIGH>;
    clock-gpios = <&gpio0 7 GPIO_ACTIVE_HIGH>;
    latch-gpios = <&gpio0 15 GPIO_ACTIVE_HIGH>;
};
```

Example targets:

* `dubfocus16t` ([sch/dubfocus](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/dubfocus))
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))

Touchscreen-driven output components are counted from the `opendeck-touchscreen` node.

## LED strips

The OpenDeck firmware overlay selects the strip device defined in the Zephyr board layer. For example, the Pico target uses:

```dts
opendeck_strips: opendeck-strips {
    compatible = "opendeck,strips";
    strip = <&strip0>;
};
```

* `strip` selects the Zephyr LED strip device. Its `chain-length` sets the board’s maximum pixel count.
* The strip device’s `color-mapping` selects the factory pixel format. Supported orders are GRB, RGB, GRBW, RGBW and WRGB. Each preset can override this in the configurator.
* An optional `chain-length` on `opendeck_strips` sets the factory length for each preset. For example, `chain-length = <16>;` starts each preset with 16 pixels. Omitting it uses the device maximum. The configurator accepts lengths from 1 through that maximum.

## Analog Inputs

Analog inputs are described with `opendeck,analog`.

Supported modes are:

* `native`
* `4067`
* `muxonmux`

Possible keys for `opendeck,analog`:

* `mode`
  * required
  * one of `native`, `4067`, `muxonmux`
* `io-channels`
  * ADC channels used by the frontend
  * native mode: one entry per logical analog input
  * `4067` mode: one entry per mux output
  * `muxonmux` mode: one entry for the controller output
* `multiplexers`
  * number of 16-channel analog multiplexers in `4067` mode
* `selector-s0-gpios`
  * shared selector S0 for `4067` muxes
* `selector-s1-gpios`
  * shared selector S1 for `4067` muxes
* `selector-s2-gpios`
  * shared selector S2 for `4067` muxes
* `selector-s3-gpios`
  * shared selector S3 for `4067` muxes
* `controller-s0-gpios`
  * controller mux selector S0 for `muxonmux`
* `controller-s1-gpios`
  * controller mux selector S1 for `muxonmux`
* `controller-s2-gpios`
  * optional controller mux selector S2 for `muxonmux`
* `controller-s3-gpios`
  * optional controller mux selector S3 for `muxonmux`
* `node-s0-gpios`
  * node mux selector S0 for `muxonmux`
* `node-s1-gpios`
  * node mux selector S1 for `muxonmux`
* `node-s2-gpios`
  * node mux selector S2 for `muxonmux`
* `node-s3-gpios`
  * node mux selector S3 for `muxonmux`
* `index-remap`
  * optional logical-to-physical analog remap table

### Native analog

One ADC channel per logical input:

```dts
opendeck_analog: opendeck-analog {
    compatible = "opendeck,analog";
    mode = "native";
    io-channels =
        <&adc 0>,
        <&adc 1>,
        <&adc 2>;
};
```

Example targets:

* `arduino_nano_33_ble`
* `blackpill411`
* `discovery_f407g`
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `nucleo_f767zi`
* `nucleo_h753zi`
* `pico`
* `pico2`
* `teensy4`
* `teensy41`
* `ws_core405r`

### 4067 analog mux

One ADC channel per mux output:

```dts
opendeck_analog: opendeck-analog {
    compatible = "opendeck,analog";
    mode = "4067";
    multiplexers = <2>;
    io-channels =
        <&adc 0>,
        <&adc 1>;
    selector-s0-gpios = <&gpio0 2 GPIO_ACTIVE_HIGH>;
    selector-s1-gpios = <&gpio0 3 GPIO_ACTIVE_HIGH>;
    selector-s2-gpios = <&gpio0 4 GPIO_ACTIVE_HIGH>;
    selector-s3-gpios = <&gpio0 5 GPIO_ACTIVE_HIGH>;
};
```

Example targets:

* `bergamot` ([sch/bergamot](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/bergamot))
* `dubfocus16t` ([sch/dubfocus](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/dubfocus))
* `opendeck2` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `rooibos` ([sch/rooibos](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/rooibos))

### Mux-on-mux analog

Use a controller mux to select multiple node muxes:

```dts
opendeck_analog: opendeck-analog {
    compatible = "opendeck,analog";
    mode = "muxonmux";
    io-channels = <&adc 2>;
    controller-s0-gpios = <&gpio0 26 GPIO_ACTIVE_HIGH>;
    controller-s1-gpios = <&gpio0 27 GPIO_ACTIVE_HIGH>;
    node-s0-gpios = <&gpio0 24 GPIO_ACTIVE_HIGH>;
    node-s1-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    node-s2-gpios = <&gpio0 23 GPIO_ACTIVE_HIGH>;
    node-s3-gpios = <&gpio0 22 GPIO_ACTIVE_HIGH>;
};
```

Example targets:

* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))

### ADC channel note

If your target uses analog inputs, the referenced ADC channels must exist in the final devicetree.
ADC channel definitions belong in the matching board layer's:

```text
app/boards/zephyr/<board>/firmware.overlay
```

That keeps low-level ADC setup with the rest of the board-specific firmware pin/peripheral configuration.

For example:

```dts
&adc {
    #address-cells = <1>;
    #size-cells = <0>;

    channel@2 {
        reg = <2>;
        zephyr,gain = "ADC_GAIN_1";
        zephyr,reference = "ADC_REF_INTERNAL";
        zephyr,acquisition-time = <ADC_ACQ_TIME_DEFAULT>;
        zephyr,resolution = <12>;
    };
};
```

That is the main place where the underlying board/ADC layer matters.

## Transports

Possible keys for `opendeck,transports`:

* `usb`
  * controls whether USB transport is enabled, boolean property
* `network`
  * controls whether network transport is enabled, boolean property
* `ble`
  * controls whether BLE transport is enabled, boolean property
* `uart`
  * controls which UART device is used for DIN MIDI transport

```dts
opendeck_transports: opendeck-transports {
    compatible = "opendeck,transports";
    uart = <&uartX>;
    usb;
    ble;
};
```

Example targets:

* `arduino_nano_33_ble`
* `blackpill411`
* `discovery_f407g`
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `nucleo_f767zi`
* `nucleo_h563zi`
* `nucleo_h753zi`
* `opendeck2` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `pico`
* `pico2`
* `teensy4`
* `teensy41`
* `ws_core405r`

## I2C Bus

Possible keys for `opendeck,i2c`:

* `bus`
  * I2C controller used by OpenDeck I2C peripherals

```dts
opendeck_i2c: opendeck-i2c {
    compatible = "opendeck,i2c";
    bus = <&i2cX>;
};
```

`bus` is required when I2C peripherals are used. In practice, it should normally be
provided in the target's `firmware.overlay`, for example:

* `bus = <&i2cX>;`

Example targets:

* `arduino_nano_33_ble`
* `blackpill411`
* `discovery_f407g`
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `nucleo_f767zi`
* `nucleo_h753zi`
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `pico`
* `pico2`
* `teensy4`
* `teensy41`
* `ws_core405r`

## Touchscreen

Possible keys for `opendeck,touchscreen`:

* `component-count`
  * required
  * number of logical touchscreen components exposed to the firmware
* `uart`
  * UART device used to communicate with the touchscreen

```dts
opendeck_touchscreen: opendeck-touchscreen {
    compatible = "opendeck,touchscreen";
    component-count = <64>;
};
```

`uart` is required when the touchscreen is used. In practice, it should
normally be provided in the target's `firmware.overlay`, for example:

* `uart = <&uartX>;`

Example targets:

* `arduino_nano_33_ble`
* `bergamot` ([sch/bergamot](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/bergamot))
* `blackpill411`
* `discovery_f407g`
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `nucleo_f767zi`
* `nucleo_h753zi`
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `pico`
* `pico2`
* `rooibos` ([sch/rooibos](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/rooibos))
* `teensy4`
* `teensy41`
* `ws_core405r`

## Traffic Indicators

Possible keys for `opendeck,traffic-indicators`:

* `usb-in-gpios`
  * GPIO driving the USB incoming traffic indicator
* `usb-out-gpios`
  * GPIO driving the USB outgoing traffic indicator
* `ble-in-gpios`
  * GPIO driving the BLE incoming traffic indicator
* `ble-out-gpios`
  * GPIO driving the BLE outgoing traffic indicator
* `din-in-gpios`
  * GPIO driving the DIN incoming traffic indicator
* `din-out-gpios`
  * GPIO driving the DIN outgoing traffic indicator
* `network-in-gpios`
  * GPIO driving the network incoming traffic indicator
* `network-out-gpios`
  * GPIO driving the network outgoing traffic indicator
* `network-up-gpios`
  * GPIO indicating that the board has an IPv4 address

```dts
opendeck_traffic_indicators: opendeck-traffic-indicators {
    compatible = "opendeck,traffic-indicators";
    usb-in-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    usb-out-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    din-in-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    din-out-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    ble-in-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    ble-out-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    network-in-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
    network-out-gpios = <&gpio0 25 GPIO_ACTIVE_HIGH>;
};
```

Define only the indicators that actually exist.
The same GPIO can also be reused for multiple indicator functions if the target
intentionally shares one LED between them.

Example targets:

* `arduino_nano_33_ble`
* `discovery_f407g`
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `opendeck2` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `pico`
* `pico2`
* `teensy4`
* `teensy41`

## Bootloader

Possible keys for `opendeck,bootloader`:

* `gpios`
  * required hardware bootloader-entry switch or button
* `label`
  * optional human-readable name for the recovery control

The node belongs in the target's `bootloader.overlay`. If the target has no
dedicated recovery button, reuse the first OpenDeck switch.

```dts
opendeck_bootloader: opendeck-bootloader {
    compatible = "opendeck,bootloader";
    gpios = <&gpio0 18 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>;
    label = "OpenDeck recovery";
};
```

Every supported OpenDeck target should provide this node.

The bootloader overlay may also provide `opendeck,traffic-indicators` when the
target has indicators that should work while the OpenDeck bootloader is active.
Use the same binding as the firmware overlay, but define only the indicators the
bootloader can actually use.

```dts
opendeck_traffic_indicators: opendeck-traffic-indicators {
    compatible = "opendeck,traffic-indicators";
    usb-in-gpios = <&gpio0 20 GPIO_ACTIVE_HIGH>;
    usb-out-gpios = <&gpio0 19 GPIO_ACTIVE_HIGH>;
    din-in-gpios = <&gpio0 20 GPIO_ACTIVE_HIGH>;
    din-out-gpios = <&gpio0 19 GPIO_ACTIVE_HIGH>;
};
```

Example targets:

* `arduino_nano_33_ble`
* `blackpill411`
* `dubfocus16t` ([sch/dubfocus](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/dubfocus))
* `grand_central_m4`
* `nrf52840dk`
* `nrf5340dk`
* `nucleo_f767zi`
* `nucleo_h753zi`
* `opendeck2` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck21` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck22` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `opendeck31` ([sch/opendeck](https://github.com/shanteacontrols/OpenDeck/tree/master/sch/opendeck))
* `pico`

# Additional Nodes

These nodes do not describe controller hardware. They only tell helper scripts
what the target supports.

## Helper Metadata

Optional helper nodes control build/test tooling participation:

Possible keys for `opendeck,tests`:

* `host`
  * enable this target for host-based test execution
* `hardware`
  * enable this target for hardware-backed test execution

Possible keys for `opendeck,bulk-build`:

* `app`
  * include this target in bulk firmware build runs launched by helper scripts
* `host-test`
  * include this target in bulk host test runs launched by helper scripts
* `hardware-test`
  * include this target in bulk hardware test runs launched by helper scripts
* `lint`
  * include this target in bulk lint runs launched by helper scripts

```dts
opendeck_tests: opendeck-tests {
    compatible = "opendeck,tests";
    host;
    hardware;
};

opendeck_bulk_build: opendeck-bulk-build {
    compatible = "opendeck,bulk-build";
    app;
    host-test;
    hardware-test;
    lint;
};
```

## Index Remapping

Switches, analog inputs, and outputs can all define:

```dts
index-remap = <...>;
```

Use this when the physical scan order is not the same as the logical order you want exposed to the firmware.

This is especially useful on custom PCBs where the cleanest routing does not
match the order you want to present in the configurator or documentation.
For example, the first connector on the board might actually be wired to scan
index `5`, the second to `4`, the third to `0`, and so on.

If the physical layout is:

```text
5
4
0
7
1
3
2
6
```

you can expose that hardware in a cleaner logical order with:

```dts
index-remap = <5 4 0 7 1 3 2 6>;
```

With that remap:

* physical input `5` becomes logical component `0`
* physical input `4` becomes logical component `1`
* physical input `0` becomes logical component `2`

and so on.

`index-remap` lets you match the firmware's logical numbering to
the real connector layout on the board, even when the underlying scan order is
different.

It can also be used to intentionally expose fewer components than the raw
topology provides. For example, if the hardware scan path has 8 positions but
you only want 6 components visible in firmware, provide 6 remap entries. The
number of entries becomes the number of logical components exposed.

Supported on:

* `opendeck-switches`
* `opendeck-analog`
* `opendeck-outputs`

The exact property reference lives in the bindings under:

```text
app/dts/bindings/opendeck/
```

## Building

Once the target overlays and matching board layer exist, build it with:

```sh
make TARGET=<target>
```

Example:

```sh
make TARGET=my_custom_target
```

Build outputs are created under the normal target build directory. For details, see [Building the OpenDeck firmware](https://github.com/shanteacontrols/OpenDeck/wiki/Building-the-OpenDeck-firmware).
