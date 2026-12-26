# Rockbox for the Samsung YP-R0 without Linux: install notes

## EXPERIMENTAL. Read this first.

- This is **experimental** software.
- It was **tested on one single player**. That is all.
- You use it **at your own risk**. There is no warranty.
- It changes the part of the flash that holds the Linux kernel.
  A failed flash can leave a player that does not start.
  **Nobody here has tested how to recover such a player.**
  If that happens, the player may be lost.
- Do not use it on a player you cannot afford to lose.

Tested on one YP-R0 with LightROM 4.6 Final X: installing from safe mode, the start menu and its
buttons, starting Rockbox without Linux from the SD card and saving to the card. Much of the rest
was tested only in an emulator. See "What is tested" below.

## What this is

- A small start menu that runs before LightROM's Linux.
- It can start Rockbox without Linux, from a file on the SD card.
- It can start LightROM as usual.
- You build the flash file yourself from **your own** LightROM 4.6 `R0.ROM`.
  This package does not contain any file from Samsung or from LightROM.

## What you need

- A YP-R0 with **LightROM 4.6 already installed** and working.
  The "safe mode" of LightROM must work on your player.
  Test this first. If safe mode does not work, stop here.
- Your own LightROM 4.6 `R0.ROM` file (the full one, about 12 MB).
  Its Linux part must be the known one. The script checks this and refuses anything else.
- An SD card formatted as **FAT32** (Rockbox does not save to other formats). Copy of your music made first (see the warnings below).
- A battery that is **well charged**. Charge it before you start.
- A PC with Python 3 (Windows, Linux or macOS). No other packages.

## Step 1: build the flash files

1. Download `rockbox-ypr0-start-menu-...zip` from
   [Releases](https://github.com/Draita/rockbox-ypr0-native/releases) and unpack it into a folder.
   No release there yet? Then build the parts yourself, see `README.md` in the repository.
2. Open a terminal in that folder.
3. Run:

        python3 make-rom.py path/to/your/R0.ROM

   On Windows use `py -3 make-rom.py C:\path\to\R0.ROM`.
4. The script checks every checksum in your file.
   It refuses damaged, cut-off or wrong files.
5. It writes two files into the `output` folder:
   - `R0.ROM`: guard + LightROM's Linux + the start menu.
   - `R0-original.ROM`: LightROM's own Linux part. This is the way back.
6. Only the Linux part differs from LightROM's file.
   MBoot, RootFS and Sysdata stay empty, so the bootloader is never written.
7. The script decodes both files again and compares them.
8. The script never writes to a drive. You copy the files yourself.
9. Keep `R0-original.ROM` somewhere safe. Keep your own original `R0.ROM` too.

## Step 2: prepare the SD card

1. Copy the folder `sdcard/.rocknative` to the **root** of the SD card.
   The result must be `/.rocknative/rockbox.r0n` on the card.
2. The folder starts with a dot. It may be hidden on your PC.
3. No music, WADs, ROMs or map data are included. Add your own music as usual.
4. Writing to the card by Rockbox is **off**. It stays off unless you add an empty file
   `/.rocknative/allow-writes`. Without it, settings, playlists, bookmarks and the music
   database are not saved.
   If you turn it on, make a copy of your music first.
   If the power goes while the card is written, files can be damaged.
5. Eject the card from your PC the safe way.
   **Never let Windows "scan and fix" or repair the drive.**

## Step 3: flash

1. Charge the battery well. Connect the charger or cable if you like.
2. Start the player in LightROM's safe mode (as you tested before).
3. The player shows up as a drive on your PC.
4. Copy **only** `output/R0.ROM` to the root of that drive.
5. Eject the drive the safe way.
   **If Windows asks to scan and fix the drive, say no. Never let Windows repair it.**
6. Unplug and restart as LightROM tells you. The update installs by itself.
   **Do not switch off, do not remove the battery, do not press buttons while it flashes.**

The player shows its own "Upgrading" and "Upgrade complete" screens, then starts by itself.

## What the screens show

- **Start menu** ("START MENU"): a list. Choose with Up/Down, then the middle button or Power.
  The choices are for Rockbox (no Linux), for LightROM, and to switch off.
- **Loading...**: Rockbox is read from the card.
- **Messages that the start was refused**, for example:
  - No SD card in the player.
  - Not on the SD card: `rockbox.r0n` (copy it to `/.rocknative/`).
  - `rockbox.r0n` can't be read, is damaged, or has a wrong size.
  - The battery is too low. Charge it.
  - "Not started."
- After a failed start of Rockbox the start menu opens by itself at the next start.
- The menu switches the player off after about a minute.

## How to start what

| What you do | What starts |
|---|---|
| Press Power briefly | Rockbox |
| Hold the **middle button** from the start | The start menu |
| Hold Power for about 4 seconds, or plug in the cable | LightROM |

Notes:
- The "about 4 seconds" is counted from when the guard starts.
  It is about 3.7 seconds after the press. The power chip cuts the power at 5 seconds.
- If you miss the moment for the menu, you end up in LightROM or Rockbox. Try again at the next start.

## The way back

1. Start the player in LightROM's safe mode.
2. Copy `output/R0-original.ROM` to the drive and **name it `R0.ROM`**.
3. Eject the drive the safe way. Never let Windows repair it.
4. Restart. LightROM's own Linux part is written back.
5. You can also keep your own original `R0.ROM` from LightROM. It does the same, but writes more.

Important:
- This way back needs a player that still starts far enough for safe mode.
- If the player does not start at all, this is **not** a tested recovery.
- In the emulator the way back worked. On a real player it is not proven.

Copying `R0-original.ROM` by hand was **not** done on the real player. An earlier test version did
write LightROM's Linux part back by itself on that player, and LightROM started again.

## What is tested

| | Real player | Emulator |
|---|---|---|
| Installing, start menu and its buttons, starting Rockbox from the menu | yes | yes |
| Starting Rockbox directly, without the menu | yes | yes |
| Playing music (an earlier build) | yes | yes |
| This exact build of Rockbox | started and used briefly | yes |
| Writing to the SD card | the test write at the start, yes | yes |
| Building the music database | **no** | yes |
| Doom with your own WAD | **no** | yes, an earlier build |
| Random use for hours, card and headphones pulled out | **no** | yes |
| Radio, other plugins and emulators | **no** | partly |
| Copying the way-back file by hand | **no** | yes |
| Recovering a player that doesn't start at all | **no** | no |

## Known limits

- Only LightROM 4.6 Final X is supported. `make-rom.py` refuses other versions.
- Charging is slow (about 50 mA) while Rockbox without Linux runs. The battery can go down
  while you use it. Charge in LightROM.
- Deep sleep and a lower processor voltage are not in this release.
- If the power goes just as a new playlist is created, that playlist can be empty.
- The first database build can take minutes. A button press sends it to the background.
- Doom needs your own WAD in `/.rocknative/doom`. The Game Boy, GBA and other emulators need your own games.
- After a crash the next start writes the reason to `/.rocknative/crash.txt`, if `allow-writes` is there.
  Please add that file when you report a crash.
- `make-rom.py` was only run on Windows and in Linux containers, not on macOS.

## Licence and source

- GPL v2 or later, like Rockbox. See `COPYING`.
- Each file and its licence: see `LICENSES.md`.
- Source: https://github.com/Draita/rockbox-ypr0-native
  Tag `v0.1-experimental`. The source of this exact `menu.bin` is the branch
  `start-menu-0.1`, built with `utils/ypr0tools/startmenu/build.sh`. The guard and `make-rom.py`
  are in `utils/ypr0tools/startmenu/`.
- "Samsung", "YP-R0" and "LightROM" belong to their owners.
  This project is not connected to Samsung.
