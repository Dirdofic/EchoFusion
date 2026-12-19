# EchoFusion custom theme pack

This folder contains optional user-installable theme presets for Echo Mini 8 GB.
They are compiled into the player's `.echotheme` format by the
**Build custom theme pack** GitHub Actions workflow.

## Included presets

- Aurora — deep teal and mint highlights
- Synthwave — violet and hot-pink neon
- Mint — calm green
- Sunset — warm orange and coral
- Ocean — deep blue
- AMOLED — pure black with monochrome highlights
- Amber VFD — amber retro display
- Mono — grayscale

## Build

Open Actions → **Build custom theme pack** → Run workflow. Download the
`echofusion-custom-themes` artifact from the completed run. It contains the
compiled `.echotheme` files.

## Install on the player

1. Unzip the artifact on your computer.
2. On the player's microSD card, create a folder named `Themes` in the root.
3. Copy up to eight `.echotheme` files into that folder.
4. On the player, open Settings → Display → Theme. Custom themes appear after
   the built-in choices.

The player currently lists up to eight theme files at once. Rename a file to
change its displayed name (keep the name within the firmware's filename limit).
These are theme packages only; they do not replace firmware or alter playback,
bootloader, storage layout, or update behavior.
