Presets on OpenDeck can be used to toggle between multiple configurations. Single preset contains all the [configurable parameters](https://github.com/paradajz/OpenDeck/wiki/Configurable-features).

In total, there are two options on OpenDeck related to presets functionality: the active preset and preset preservation.
Active preset switches the active preset. Preset preservation controls whether or not the selected preset will be remebered once the board reboots. This is disabled by default, so the board will always start in preset 1.

## Switching the presets

Multiple options can be used to switch between presets on OpenDeck.

### Buttons

If a button message is configured to be "Preset change", its MIDI ID becomes the preset which will become activated on its press.

### Encoders

Presets can be changed with encoders if the "Encoding mode" option is set to "Change preset". In this case, preset will either be incremented or decremented by 1, depending on encoder direction.

### Program change MIDI message

If a program change MIDI message is sent to the board, preset is switched to specified program in the MIDI message (counting starts from 0, so PC0 will activate first preset).

##