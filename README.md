# Rockbox for the Samsung YP-R0, without Linux (experimental)

[Rockbox](https://www.rockbox.org) running directly on the Samsung YP-R0's hardware, started before
Linux by a small start menu. LightROM stays on the player and can still be started.

**Experimental, and tested on one single player.** Installing changes the part of the flash that holds
the Linux kernel. A failed flash can leave a player that doesn't start, and nobody here has tested how
to recover such a player. Use it at your own risk.

This is an unofficial copy of Rockbox, based on `cd7a6c107f` (24 December 2026). It is not made or
supported by the Rockbox project, Samsung or the makers of LightROM.

- **[Install guide](INSTALL.md)**: what you need, installing step by step, the buttons, the way back
- **[Release notes](RELEASE-NOTES.md)**: what works and what doesn't
- **[Design and safety rules](docs/YPR0-NATIVE.md)**: for developers

**Download: [release 0.2](https://github.com/Draita/rockbox-ypr0/releases/tag/v0.2-experimental)**, in the repository rockbox-ypr0.
The code here is the source of that release.

The version for the player's own Linux is at [rockbox-ypr0](https://github.com/Draita/rockbox-ypr0).

## How it starts
| What you do | What starts |
|---|---|
| Press Power briefly | Rockbox without Linux, from the SD card |
| Hold the middle button from the start | The start menu |
| Hold Power for about 4 seconds, or plug in the cable | LightROM |

If Rockbox doesn't start properly, the start menu opens at the next start. If the menu is damaged,
LightROM starts.

## What works in release 0.2
| | On the real player | In the emulator |
|---|---|---|
| Installing, start menu, starting Rockbox | yes | yes |
| Playing music | yes | yes |
| Saving to the SD card | yes | yes |
| USB as a drive: the PC reads and writes the SD card | included, little tested | yes |
| USB as a sound card for a PC | yes | yes |
| Deep sleep, off at first | yes | yes |
| Processor pauses and variable voltage | yes | yes |
| Games list, GBA and Game Boy games, saves | not confirmed yet | yes |
| Doom | not confirmed for this build | yes, an earlier build |
| Other plugins, radio | not confirmed | partly |

Charging is slow while this version runs, and it is not confirmed that it stops when the battery is full.
Charge in LightROM, and don't leave the player on the cable unattended in Rockbox.

## Safety
- The code has no driver for the internal flash and never writes to it. Only Samsung's own updater
  does that, when you install.
- Samsung's bootloader is not changed.
- Nothing is written to the SD card unless you put an empty file `/.rocknative/allow-writes` on it.
  Then the card's file system is checked first at every start. Make a copy of your music before that.
- A hardware watchdog restarts the player if it hangs.

## Build it yourself
You need `arm-linux-gnueabi-gcc` and `-g++` (12.2, as in Debian 12), `make`, `perl` and `zip`. In an empty folder,
with the options of release 0.2:

    /path/to/this/repo/tools/configure --target=samsungypr0n --type=n --ram=64 --compiler-prefix=arm-linux-gnueabi-
    D="-DYPR0N_USB -DYPR0N_USB_AUDIO -DYPR0N_DEEPSLEEP -DPCM_YPR0N_SDMA -DYPR0N_CPUFREQ -DYPR0N_IDLE_WFI_SAFE -DYPR0N_BUILD=28"
    make EXTRA_DEFINES="$D" && make EXTRA_DEFINES="$D" zip

Without these options you get a version without USB, deep sleep and the lower speed and voltage.

The start menu: `utils/ypr0tools/startmenu/build.sh <empty folder>` makes `menu.bin`.
The menu that was tested on the player is the one on the branch `start-menu-0.1`. The one on `main` is
newer and has only been built, not flashed.
The flash file, from **your own** LightROM 4.6 file:

    python3 utils/ypr0tools/startmenu/make-rom.py path/to/R0.ROM --menu <that folder>/menu.bin

No file from Samsung or LightROM is in this repository. Music, games and Doom WADs aren't either.

## License
Rockbox is free software under the GNU GPL, version 2 or later, see `docs/COPYING`.
gpSP is under the GPL, version 2, see `apps/plugins/gpsp/core/COPYING`.
Much of this was written with Claude Code.
