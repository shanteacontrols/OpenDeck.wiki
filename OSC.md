OpenDeck can expose supported physical I/O over [OSC](https://opensoundcontrol.stanford.edu/) on network-enabled targets. OSC support is intentionally small: OpenDeck sends the current state of configured inputs and accepts simple incoming messages for output levels, strip pixel colors and state refresh. Higher-level behavior such as scenes, macros, routing, and automation is expected to live in the receiving AV, lighting, industrial, or show-control software.

- [Configuration](#configuration)
- [Discovery](#discovery)
- [Outgoing messages](#outgoing-messages)
  * [I/O messages](#io-messages)
  * [Encoder messages](#encoder-messages)
  * [Sensor messages](#sensor-messages)
- [Incoming messages](#incoming-messages)
- [Forced refresh](#forced-refresh)
- [Notes and limitations](#notes-and-limitations)

## Configuration

OSC settings are in the Global configuration block. They can be changed in the Web configurator or through SysEx configuration.
Sensor-specific OSC outputs are configured in the I2C configuration block.

| Setting | Description |
|---------|-------------|
| Destination 1-4 IPv4 address | Remote IPv4 addresses used for outgoing OSC packets. A destination set to `0.0.0.0` is disabled. |
| Destination 1-4 port | Remote UDP ports used for outgoing OSC packets. Default is `9000`. Configurable range is `1`–`16383`. |
| Listen port | Local UDP port used for incoming OSC packets. Default is `9001`. Configurable range is `1`–`16383`. Changing this setting restarts the OSC listen socket. |
| Restrict incoming to destination IP | When enabled, incoming OSC packets are accepted only from configured destination IPv4 addresses. |

Outgoing OSC packets are sent to every configured destination. If all
destination IPv4 addresses are `0.0.0.0`, outgoing OSC packets are disabled.

Once DHCP assigns IP address to the OpenDeck board, a discovery announcement is sent and forced refresh will be performed so the remote side can receive current states for enabled components after boot
or network reconnect.

## Discovery

OpenDeck supports a simple discovery request:

```text
/opendeck/discover
```

The message has no arguments. OpenDeck responds with device information on:

```text
/opendeck/device
```

The device information packet has these arguments:

| Argument | Type | Description |
|----------|------|-------------|
| `0` | `string` | Product name. Currently `opendeck`. |
| `1` | `string` | OpenDeck target name. |
| `2` | `string` | Firmware version. |
| `3` | `int32` | OSC listen port. |
| `4` | `string` | mDNS host name. |
| `5` | `string` | IPv4 address. |

Discovery announcements are sent to every configured OSC destination. Discovery
responses are sent back to the sender IP address, but use each configured
destination port. For example, if destination ports `9000` and `9100` are
configured, a `/opendeck/discover` request from `192.168.1.50` receives one
response on `192.168.1.50:9000` and one response on `192.168.1.50:9100`.

OpenDeck also advertises OSC with mDNS/DNS-SD:

| Field | Value |
|-------|-------|
| Service | `_opendeck-osc._udp` |
| TXT | `type=osc` |
| Port | Configured OSC listen port, default `9001` |

To find the board’s IP address and OSC listen port from Linux on the same local network, run:

```sh
avahi-browse -rt _opendeck-osc._udp
```

## Outgoing messages

OpenDeck publishes I/O state using zero-based component indexes.

### I/O messages

| Address | Argument | Description |
|---------|----------|-------------|
| `/opendeck/switch/<index>` | `int32` | Basic input state, `0` or `1`. |
| `/opendeck/encoder/<index>` | `int32` | Value produced by the configured encoder mode. |
| `/opendeck/analog/<index>` | `float32` | Normalized analog value, `0.0` to `1.0`. |
| `/opendeck/output/<index>` | `int32` | Output level feedback, `0` to `100` percent. |
| `/opendeck/strip/<index>` | 4 × `int32` (`,iiii`) | On refresh, each pixel in the active chain reports red, green, blue (0–255 each) and brightness (0–100 percent). During the dark phase of a pulse, brightness is zero and the RGB values are preserved. |

Touchscreen buttons are published through the same `/opendeck/switch/<index>`
path as physical switches.

### Encoder messages

Encoder OSC output uses the same mapped logical value as MIDI output. Direction, inversion, acceleration, lower and upper limits, and the configured encoder mode are applied once before the resulting value is published to both transports. OSC does not perform a separate encoder calculation.

The value sent on `/opendeck/encoder/<index>` depends on the encoder mode:

| Encoder mode | OSC `int32` value |
|--------------|-------------------|
| CC 7-bit, NRPN 7-bit, Single Note with variable value | Current `0`-`127` value. |
| CC 14-bit, NRPN 14-bit, Pitch Bend | Current `0`-`16383` value. |
| CC 7Fh01h | `1` or `127`, depending on direction. |
| CC 3Fh41h | `63` or `65`, depending on direction. |
| CC 41h01h | `1` or `65`, depending on direction. |
| Program Change | Current program value. |
| Single Note with repeated value, both directions | Configured repeated value. |
| Single Note with repeated value in one direction and zero in the other | Configured repeated value or `0`, depending on direction. |
| Two Note with repeated value, both directions | Configured repeated value in either direction. MIDI ID 1 and MIDI ID 2 are not included in the OSC message, so the two directions are not distinguishable through OSC when they use the same repeated value. |
| Preset Change, BPM Change | No encoder OSC message. |

Acceleration changes the shared continuous value before it is published, so accelerated MIDI and OSC values remain synchronized. The OSC value is not normalized: 7-bit modes use their `0`-`127` domain and 14-bit modes use their `0`-`16383` domain.

Forced refresh republishes encoder OSC state only for modes that keep a current value: Program Change, CC 7-bit, CC 14-bit, NRPN 7-bit, NRPN 14-bit, Pitch Bend, and Single Note with variable value. Relative and fixed-value modes publish on movement but do not have a stored value to refresh.

### Sensor messages

Sensor OSC output is sent only when the corresponding sensor and OSC output
settings are enabled.

| Address | Argument | Description |
|---------|----------|-------------|
| `/opendeck/sensors/apds9960/proximity` | `int32` | APDS9960 proximity value. |
| `/opendeck/sensors/apds9960/ambient_light` | `float32` | APDS9960 ambient light value normalized to the `0.0`-`1.0` range. |
| `/opendeck/sensors/apds9960/rgb` | `float32`, `float32`, `float32` | APDS9960 red, green, and blue ratios normalized to the `0.0`-`1.0` range. |
| `/opendeck/sensors/apds9960/gesture` | `string` | APDS9960 gesture value: `up`, `down`, `left`, or `right`. |
| `/opendeck/sensors/bno085/quaternion` | `float32`, `float32`, `float32`, `float32` | BNO085 quaternion as real, i, j, k. |
| `/opendeck/sensors/bno085/euler` | `float32`, `float32`, `float32` | BNO085 Euler angles as yaw, pitch, roll. |
| `/opendeck/sensors/bno085/gyro` | `float32`, `float32`, `float32` | BNO085 gyroscope x, y, z. |
| `/opendeck/sensors/bno085/linear_accel` | `float32`, `float32`, `float32` | BNO085 linear acceleration x, y, z. |
| `/opendeck/sensors/bno085/gravity` | `float32`, `float32`, `float32` | BNO085 gravity x, y, z. |
| `/opendeck/sensors/cap1188/touch/<index>` | `int32` | CAP1188 capacitive touch state, `0` or `1`. |
| `/opendeck/sensors/vl53l4cx/distance` | `int32` | Raw VL53L4CX distance in millimeters. |
| `/opendeck/sensors/vl53l4cx/distance_norm` | `float32` | Calibrated VL53L4CX distance normalized to the `0.0`-`1.0` range. |
| `/opendeck/sensors/vl53l5cx/row/<row>` | `int32`... | VL53L5CX distance row in millimeters. 4x4 mode sends 4 values per row; 8x8 mode sends 8 values per row. Invalid or filtered zones are sent as `0`. |
| `/opendeck/sensors/vl53l5cx/nearest` | `int32`, `int32`, `int32`, `int32` | Nearest valid VL53L5CX zone as distance in millimeters, zone index, x index, and y index. |
| `/opendeck/sensors/vl53l5cx/centroid` | `float32`, `float32`, `float32`, `int32` | Centroid of valid VL53L5CX zones as x position, y position, average distance in millimeters, and active zone count. |
| `/opendeck/sensors/vl53l5cx/presence` | `int32`, `int32`, `int32`, `float32` | Compact VL53L5CX presence state as present flag, active zone count, nearest distance in millimeters, and normalized energy. |

VL53L5CX coordinates are zero-based after the configured rotation and axis
inversion are applied. Presence mode reports whether any valid zone exists
inside the configured distance window. With a wide maximum distance, fixed
surfaces such as ceilings or walls can count as presence, so set the distance
input maximum to exclude background surfaces for installation-style use.

## Incoming messages

OpenDeck accepts the following messages as well as the [discovery request](#discovery).

| Address | Argument | Description |
|---------|----------|-------------|
| `/opendeck/output/<index>` | `int32` | Sets output level, `0` to `100` percent. Values below `0` are clamped to `0`; values above `100` are clamped to `100`. |
| `/opendeck/strip/<index>` | 4 × `int32` (`,iiii`) | Sets red, green, blue (0–255 each) and brightness (0–100 percent) on one active pixel. Pixel 0 is the first LED. |
| `/opendeck/refresh` | none | Requests a forced refresh of current component state. |

For example, `/opendeck/strip/0 0 0 255 25` sets the first pixel to blue at 25% brightness. This command replaces any MIDI pulse on that pixel with the requested steady color and brightness. The receiver clamps each argument to its range. Use pixel indices from zero through the preset’s chain length minus one. See [LED strips](LED-strips).

Encoder OSC is currently outbound-only. Incoming `/opendeck/encoder/<index>` messages are not accepted and cannot be used to synchronize an encoder's cached value.

Incoming packets with malformed OSC data, unsupported addresses, missing
arguments, or wrong argument types are ignored. When `Restrict incoming to
destination IP` is enabled, incoming packets are accepted only when the sender
IPv4 address matches any configured destination IPv4 address.

## Forced refresh

Forced refresh republishes current component state. It is useful after a controller application starts, reconnects, reloads a show file, or loses state.

OpenDeck performs forced refresh automatically:

* when USB MIDI becomes ready
* when the board becomes available on the network
* after preset changes, unless disabled in system settings

It can also be requested explicitly with:

```text
/opendeck/refresh
```

## Notes and limitations

OSC support is not a full configuration or preset-management API. Configuration remains available through the Web configurator and SysEx.
