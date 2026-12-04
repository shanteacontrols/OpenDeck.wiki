An addressable RGB or RGBW strip uses one data pin for the whole chain. Pixel `0` is the first LED connected to the board. Each pixel has its own MIDI mapping and can also be addressed directly over OSC on network-enabled targets.

## Wiring

Connect the board's strip data pin to **DIN** on the first pixel. See the LED strip connection on the [board’s pinout page](Supported-boards). Power the strip from a supply rated for its voltage and current, and connect the supply ground to the board ground. If the strip requires 5 V logic at DIN, use a 3.3 V to 5 V level shifter on the data line.

## Configure and test a pixel

1. Open **LED strips** in the configurator and set **Chain length** to the number of pixels connected. Set **Pixel format** to the channel order specified for your strip. OpenDeck stores both settings and the pixel mappings in each preset.
2. Open pixel **0**. Under **Test**, set **Pixel color** to **Red**. The first LED should light at full brightness.
3. Select **Off** to clear it. To check the entire chain, repeat the test on the last pixel. For a chain of 16, that is pixel **15**.

For a four-channel strip, **White** lights the dedicated white emitter. Mixed colors use that emitter for the amount shared by red, green and blue. Pure red, green and blue use only their own emitters.

The test palette is Off, Red, Green, Yellow, Blue, Magenta, Cyan and White. **Custom color** appears when reading a pixel whose current RGB color is outside this palette.

## MIDI control

In a **Multi value** Note or CC mapping, the Note On velocity or CC value sets the pixel’s color, brightness and pulse rate. The same mapping applies to incoming and locally generated MIDI messages.

**Values 0–15 turn the pixel off.** For values 16–127, choose a color column and a brightness row. Send the MIDI value in that cell. With **Pulse with MIDI clock** enabled, the pixel alternates between the selected brightness and off every 48, 24 or 12 incoming MIDI Clock ticks, as shown. **Steady** holds the selected brightness. With pulsing disabled, all rows are steady.

| Clocks per toggle | Brightness | Red | Green | Yellow | Blue | Magenta | Cyan | White |
|---|---|---|---|---|---|---|---|---|
| 48 | 25% | 16 | 32 | 48 | 64 | 80 | 96 | 112 |
| 48 | 50% | 17 | 33 | 49 | 65 | 81 | 97 | 113 |
| 48 | 75% | 18 | 34 | 50 | 66 | 82 | 98 | 114 |
| 48 | 100% | 19 | 35 | 51 | 67 | 83 | 99 | 115 |
| 24 | 25% | 20 | 36 | 52 | 68 | 84 | 100 | 116 |
| 24 | 50% | 21 | 37 | 53 | 69 | 85 | 101 | 117 |
| 24 | 75% | 22 | 38 | 54 | 70 | 86 | 102 | 118 |
| 24 | 100% | 23 | 39 | 55 | 71 | 87 | 103 | 119 |
| 12 | 25% | 24 | 40 | 56 | 72 | 88 | 104 | 120 |
| 12 | 50% | 25 | 41 | 57 | 73 | 89 | 105 | 121 |
| 12 | 75% | 26 | 42 | 58 | 74 | 90 | 106 | 122 |
| 12 | 100% | 27 | 43 | 59 | 75 | 91 | 107 | 123 |
| Steady | 25% | 28 | 44 | 60 | 76 | 92 | 108 | 124 |
| Steady | 50% | 29 | 45 | 61 | 77 | 93 | 109 | 125 |
| Steady | 75% | 30 | 46 | 62 | 78 | 94 | 110 | 126 |
| Steady | 100% | 31 | 47 | 63 | 79 | 95 | 111 | 127 |

For example, configure pixel **0** for **MIDI in / Note (Multi value)**, activation ID **60**, and MIDI channel **1**, with the global channel override disabled. Send Note On for note **60** on channel **1**. Velocity **47** selects steady green at 100%. Send the same note with velocity **27** to switch to red at 100%, toggling every 12 ticks when MIDI clock pulsing is enabled.

Single-value Note and CC mappings light the pixel white when the activation value matches. Program Change and Preset mappings also use white for the active pixel. **Static / constantly on** sets the pixel to full white when the preset loads. An OSC command or a configurator test can then set a different color. The strip settings include **Use MIDI Program Change Offset** and **Start-up animation**, which cycles through red, green and blue when enabled.

## OSC control

Send `/opendeck/strip/<index>` with four OSC `int32` arguments. The first three set red, green and blue (0–255 each). The fourth sets brightness (0–100 percent). For example, `/opendeck/strip/0 255 128 0 50` sets the first pixel to orange at half brightness. A brightness of zero turns the pixel off. See the [OSC reference](OSC#incoming-messages) for network settings and message handling.
