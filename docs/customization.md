# EchoFusion customization

EchoFusion keeps EchoPod's existing theme engine and extends the available
personalization through an optional preset pack. The target remains the
320×170 Echo Mini 8 GB display and its physical controls.

## Quick customization

- **Ready-made looks:** eight additional presets are in `custom-themes/`.
- **Your own colors and layouts:** use the upstream live theme editor:
  https://basilskywalk.github.io/echopod/
- **Community themes:** browse the upstream gallery:
  https://basilskywalk.github.io/echopod/gallery.html

The editor supports much more than recoloring: wallpapers, fonts, icons,
row and box styling, spacing, Home layouts, Now Playing layouts, lyrics
screens, and custom scenes. It previews the player's actual UI code.

## Build the EchoFusion preset pack

1. Open the repository's Actions tab.
2. Select **Build custom theme pack**.
3. Choose **Run workflow** on `feature/custom-theme-expansion`.
4. When it finishes, download the `echofusion-custom-themes` artifact.
5. Extract the ZIP; each `.echotheme` is a player-ready theme package.

The source presets are TOML files in `custom-themes/`. They are compiled
using the repository's own `tools/theme_pack.py` and theme definitions.

## Install

1. Copy the desired `.echotheme` files to `Themes/` in the root of the
   player's microSD card.
2. On the player, open Settings → Display → Theme.
3. Select the theme. The player displays up to eight custom theme files at a
   time; keep only the eight you want to browse.

## Safety and compatibility

This customization pack contains theme data only. It does not write firmware,
change boot or recovery behavior, alter the storage layout, or modify audio
processing. Keep the existing stock firmware until a separately validated
EchoFusion firmware release exists.
