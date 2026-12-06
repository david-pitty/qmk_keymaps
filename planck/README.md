# Planck Layout
My Planck keyboard layout and the environment to flash it with QMK firmware.

## How to enter Boot Mode:
Press `RAISE` and `LOWER` keys + secord key from top row

## Instructions to flash keyboard:
1. [Setup windows environment](https://docs.qmk.fm/#/newbs_getting_started)
2. Copy user keymaps: `cd ~/qmk_firmware/keyboards/planck/keymaps && ln -s ~/projects/qmk_keymaps/corne/dpitty dpitty`
3. From qmk msys, run `qmk compile -kb planck/rev3 -km dpitty`
4. Copy the hex file in ~/qmk_firmware/.build to the windows machine
5. Open QMK Toolbox
6. Enter Boot Mode on keyboard with RESET key on layout (see section above)
7. Flash keyboard

## Notes:
Keycodes are available here: https://github.com/qmk/qmk_firmware/blob/master/docs/keycodes.md
