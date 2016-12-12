# Welcome to the Droid64 wiki!

## Introduction

Droid64 is a C64 emulator running on Android devices.

Special support for TV devices such as the Amazon TV Stick has been built in, including great integration for remote controls. Additionally, support for gamepads is a key feature - as classic gaming is't great fun on touch screens. Important to note is that important C64 keyboard functionality is mapped to gamepad buttons (there's now a real "any key" ).

## Download Droid64 APK

- [Droid64 v1.0.0](https://github.com/rosc77/Droid64/releases/download/1.0.0/org.codewiz.droid64-1.0.0.apk)

## Placing C64 files

Droid64 scans the following directories for disks (D64), tapes (T64) and snapshot files:

- Download
- Download/c64
- Download/droid64
- Documents
- Documents/c64
- Documents/droid64

In addition, every directory is scanned for archive files "c64.zip" and "droid64.zip" allowing to easily deploy a whole package of disks, tapes and snapshots to a device.

In case you want to quickly start downloaded games from your device without further preparation, enable the "scan ZIP files" option. If enabled, all ZIP files (not only c64.zip and droid64.zip) will be scanned for C64 disks and tapes.

## Using touch screen

Using a touch input (on smartphones and tablets) allows a multitude of things:

- left side is used as the virtual stick
- right side is used as the virtual fire button
- upper right corner is used to trigger a fast load and run
- bottom center is used to trigger a SPACE key
- bottom right corner is used to popup the menu

## Using a gamepad

Button usage

- Button A: Fire
- Button L1: F1
- Button L2: F2
- Button R1: F3
- Button R2: F4
- Button Y: SPACE
- Button Start: Any Key (all keyboard chars pressed in sequence)
- Button Select or Button Menu: Opening the menu
- Button Thumb-Right: Toggle virtual keyboard

Special buttons (such as those on a Amazon Fire TV Stick remote control)

- Button Pause: Tobble pause
- Button Fast-Forward: Enable warp mode
- Button Rewind: Disable warp mode

## Settings

Besides the straight forward options, there are some interesting things:

- Warp mode: Run emulation as fast as possible. Shortens the "classic" waiting.
- Drive emulation: Enable true 1541 drive CPU emulation. Needed for some games, but (without warp mode) as slow as on a real C64.
- Swap joystick: swap joystick to be used for the emulated port 1 (if swapping is enabled) or port 2 (default)

## Implementation Note

Droid64 is build upon the great Frodo C64 emulator written by Christian Bauer.
Thank you for your fantastic work, Christian!

--

Have fun!

Roland

PS. Contribution is welcome!
