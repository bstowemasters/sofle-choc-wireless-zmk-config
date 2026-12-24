# Sofle RGB MX v1
This is a build for the PandaKB Sofle RGB MX v1 PCB including pre-built firmware for the wireless split boards using individual batteries, OLED displays and EC11 rotary encoders.

Couldn't find a single pre-build firmware for this, so I decided to share mine.

The default behaviour for the left rotary encode counter intuitively uses anti-clockwise for volume increment and clockwise for volume decrement.
This has been swapped in this build.

Other settings for this firmware remain default and mappings can be changed in zmk studio.

## Custom settings:
- EC11 Rotary encoder direction swap
- Underglow & keycap RGBs enabled with external power (Li-On Batteries)
- Start on red RGBs
- RGB auto off at idle (5 mins)

## Building your own firmware from this repo
This repo is a fork of the original PandaKB Sofle RGB branch.
There's really useful GitHub workflows built in when you fork the repo and already good docs on doing it.

Use this guide:

[ZMK GitHub Firmware Build Guide](https://zmk.dev/docs/user-setup)


## Default Keymaps
![image](https://github.com/Penguinchat/zmk-for-PandaKB.com-/blob/Description/images/Sofle_keymap.svg)
