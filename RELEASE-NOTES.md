# Release notes: Rockbox for the YP-R0 without Linux, start menu (EXPERIMENTAL)

**This is experimental.** It was tested on **one single player**. You use it at your own risk.
A failed flash can leave a player that needs recovery. **Nobody here has tested such a recovery.**
Read `INSTALL.md` before you do anything.

## What is in this release

- A start menu and a guard that run before LightROM's Linux on the YP-R0.
- Rockbox that runs without Linux, started from `/.rocknative/rockbox.r0n` on the SD card.
- `make-rom.py`: builds the flash file from **your own** LightROM 4.6 `R0.ROM`.
  It builds `R0.ROM` (new) and `R0-original.ROM` (the way back).
- The SD card folder `.rocknative` (codecs, plugins, fonts, language files, stock themes).

## What is not in this release

- Nothing from Samsung or LightROM: no kernel, no MBoot, no `R0.ROM`. You bring your own.
- No Doom WADs, no game ROMs, no BIOS files, no music, no map data.
- No database files, no personal settings, no third-party themes.
- Not the game xrick: it has the original game data built in.

## How it starts

- Short Power: Rockbox.
- Middle button held from the start: the start menu.
- Power held for about 4 seconds, or cable in: LightROM.

## Known problems and open questions

- This exact build was used only briefly on the real player. Longer tests ran in an emulator.
- Saving is off until you create the empty file `/.rocknative/allow-writes`. Make a copy of your
  music before you do. The player's test write to the card worked.
- Radio and most plugins: not confirmed on the player.
- Charging is slow (about 50 mA) while Rockbox without Linux runs. Charge in LightROM.
- Deep sleep and a lower processor voltage are not included.
- Recovering a player that doesn't start at all: not tested.

## Licence

GPL v2 or later. See `COPYING`, `LICENSES.md`.
Source: https://github.com/Draita/rockbox-ypr0-native (tag `v0.1-experimental`).

## Checks

`SHA256SUMS` lists the hash of every file in the zip. The hash of the zip itself is in
the `.sha256` file next to it.
