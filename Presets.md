Presets on OpenDeck let one board hold multiple stored configurations. One preset contains the preset-scoped [configurable parameters](https://github.com/shanteacontrols/OpenDeck/wiki/Configurable-features), while common system settings such as the active preset selection and preset preservation state are stored outside per-preset data.

Current firmware supports up to 5 presets. The exact number depends on the
target and database storage layout, and can be queried through SysEx. The upper
limit is hardcoded to reduce database storage requirements and RAM usage,
especially on smaller boards.

Preset indexes inside the firmware and SysEx configuration are zero-based:

* preset `0` is the first preset
* preset `1` is the second preset
* and so on

Some user-facing surfaces present presets differently. For example, the OLED display shows presets as one-based values (`P1`, `P2`, ...), even though the stored preset index is still zero-based internally.

OpenDeck exposes four preset-related system settings:

* **Active preset** - selects the currently active preset
* **Preset preservation** - controls whether the selected preset is restored after reboot
* **Disable forced refresh after preset change** - disables the staged component refresh that normally follows a preset change
* **Enable preset change with MIDI Program Change in** - allows incoming MIDI Program Change messages to activate presets directly

Preset preservation is disabled by default, so after power-up the board starts in preset `0` unless that behavior is changed.

- [Switching Presets](#switching-presets)
  * [Basic inputs](#basic-inputs)
  * [Encoders](#encoders)
  * [Incoming MIDI Program Change](#incoming-midi-program-change)
  * [SysEx or Web Configuration](#sysex-or-web-configuration)
- [What Happens On Preset Change](#what-happens-on-preset-change)
- [Preset Indication](#preset-indication)
- [Caveats](#caveats)

## Switching Presets

Multiple paths can activate a different preset on OpenDeck.

### Basic inputs

In **Basic inputs**, set **MIDI message type** to **Preset Change** and select the target **Preset**. Pressing the input activates that preset.

If that index is outside the supported preset range for the current board, the request is ignored.

### Encoders

Presets can be changed with encoders if the encoder message type is set to **Change OpenDeck preset**. In that mode, the preset is incremented or decremented by one depending on encoder direction.

Encoder-based preset stepping does not wrap around. Trying to decrement below preset `0` or increment past the highest supported preset simply leaves the current preset unchanged.

### Incoming MIDI Program Change

If **Enable preset change with MIDI Program Change in** is enabled in the global system settings, any incoming MIDI Program Change message will activate the preset whose index matches the received program value.

The firmware applies the incoming program number directly as the preset index, so this is also zero-based. Program Change `0` selects preset `0`, Program Change `1` selects preset `1`, and so on.

Program Change values outside the supported preset range are ignored.

### SysEx Or Web Configuration

The active preset can also be changed directly through SysEx configuration or
the web configurator by writing the **Active preset** system setting.

Values outside the supported preset range are rejected with a configuration
error.

## What Happens On Preset Change

When you switch presets, OpenDeck applies the new settings immediately:

* The OLED shows the new preset number.
* If the preset enables the touchscreen, it opens the preset’s initial screen and uses its brightness setting.
* Basic outputs turn off, then any preset indicators that match the new preset turn on.
* LED strips use the new chain length, pixel format and pixel mappings. Static pixels and matching preset indicators light white. Other pixels start off.

By default, OpenDeck waits 500 ms after the switch, then sends the current control values. Turn on **Disable forced refresh after preset change** to skip this step. The preset still takes effect immediately.

During the refresh:

* Digital buttons resend their current state.
* Enabled analog inputs resend their current value.
* Enabled encoders resend their current value if their mode supports refresh.
* On OSC-enabled targets, basic outputs report their visible levels. Each active strip pixel reports its color and visible brightness.

If you switch presets again within those 500 ms, the wait starts over. OpenDeck sends values for the last preset you selected, in batches of up to 16 components.

## Preset Indication

Current preset can be indicated with outputs connected to the board. Output control type should be set to **Preset** and the activation ID should be set to the preset index which should turn on that output. Preset indication also uses zero-based indexing.

The display can also show the current preset. On the OLED display this is rendered as a one-based label such as `P1`, `P2`, and so on.

## Caveats

Preset-specific switching and indication should be configured in every preset where you expect it to work.

For example, if a button in preset `0` is configured to switch to preset `1`, but preset `1` still has factory-default settings, then after switching, that same button will no longer behave as a preset-switch button until preset `1` is configured accordingly. The same applies to encoders and preset-indicator LEDs.
