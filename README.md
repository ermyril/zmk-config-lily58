To edit use:

https://nickcoutsos.github.io/keymap-editor/

## ZMK Studio

The left half (the central) is built with ZMK Studio. Plug it in over USB and open https://zmk.studio to change the
keymap without rebuilding. Unlocking is disabled (`CONFIG_ZMK_STUDIO_LOCKING=n` in `config/lily58.conf`).
`extra1`–`extra3` are empty layers Studio can fill.

Studio changes are saved on the keyboard and override the keymap in this repo. Flash `settings_reset` on both
halves, then the firmware again, to clear them (this also clears Bluetooth pairings).

## Power

- Deep sleep after 15 minutes idle; any key wakes it.
- Switch off: hold top-left + bottom-left keys of the left half (base layer) for 2 seconds. The top-left key wakes it.
- Lower layer: `USB`/`BLE` keys pick the output.

`config/power.dtsi` and several settings in `config/lily58.conf` are adapted from
[TheKeebLab/lily58-wireless](https://github.com/TheKeebLab/lily58-wireless) (MIT).
