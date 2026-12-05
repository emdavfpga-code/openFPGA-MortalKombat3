# Mortal Kombat 3 / Ultimate Mortal Kombat 3 for Analogue Pocket

An openFPGA core for the Analogue Pocket that runs Midway's **Wolf Unit** arcade hardware: TMS34010 CPU at 50 MHz, DMA blitter, DCS sound on an ADSP-2105.

| Game | MAME set | ROM file |
|---|---|---|
| Ultimate Mortal Kombat 3 (rev 1.2) | `umk3.zip` | `umk3.rom` |
| Mortal Kombat 3 (rev 2.1) | `mk3.zip` | `mk3.rom` |

Both appear on the Pocket under **Arcade > Mortal Kombat 3**. Tested on hardware: full speed, sound, CMOS saves, DIP switch menus.

## Install
1. Download the latest zip from **Releases** and unzip it onto the root of your SD card.
2. Build the ROM files from your own MAME zips: follow `Assets/wolfunit/common/README.txt` (a small Python 3 tool is included in `rom_builder`).

**No game ROMs are included or provided.**

## Controls
Y High Punch, B Low Punch, X High Kick, A Low Kick, R Block, L Run, Select Coin, Start Start. Core Settings has the DIP switches, Service Menu and Service Credit.

## Credits
- **Gm0rk**: the [Midway Wolf Unit MiSTer core](https://github.com/Gm0rk/Arcade-Midway-Wolf-Unit_MiSTer) this port is built on (CPU, blitter, video, DCS sound, DSP).
- **EmDav**: Analogue Pocket port (APF integration, memory system, area reduction to fit the Pocket's FPGA, timing closure, saves, per-game settings).
- Analogue: openFPGA core template. MAME: hardware reference used for verification.

## Source and license
GPL-3.0 (see `LICENSE`). The complete source (Quartus project, tools, simulation) is attached to each release as the `source` zip. Mortal Kombat is a trademark of its owners; this project contains no game code or data.
