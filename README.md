# Mortal Kombat 3 / Ultimate Mortal Kombat 3 for Analogue Pocket

An openFPGA core for the Analogue Pocket that runs Midway's **Wolf Unit** arcade hardware: TMS34010 CPU at 50 MHz, DMA blitter, DCS sound on an ADSP-2105.

| Game | MAME set | ROM file |
|---|---|---|
| Ultimate Mortal Kombat 3 (rev 1.2) | `umk3.zip` | `umk3.rom` |
| Mortal Kombat 3 (rev 2.1) | `mk3.zip` | `mk3.rom` |

Both appear on the Pocket under **Arcade > Mortal Kombat 3**. Tested on hardware: full speed, sound, CMOS saves, DIP switch menus.

## Supported hacks
These hacks run on the v0.1.0 core as it is, with no core update needed. Each one has been run on a Pocket.

| Hack | Version | ROM zips needed | ROM file |
|---|---|---|---|
| Ultimate Mortal Kombat 3 Plus (Beta 1) | 2019-09-21 | `umk3pb1.zip` + `umk3.zip` | `umk3pb1.rom` |
| Ultimate Mortal Kombat 3 Tournament Edition | 2.0.042 | `umk3te42.zip` + `umk3.zip` | `umk3te42.rom` |
| Ultimate Mortal Kombat 3 Ultimate Cup | 2021-04-30 | `umk3uc.zip` + `umk3.zip` | `umk3uc.rom` |

<img src="images/umk3-plus-title.png" width="32%" alt="UMK3 Plus title">
<img src="images/umk3-plus-modes.png" width="32%" alt="UMK3 Plus mode menu">
<img src="images/umk3-plus-tournament.png" width="32%" alt="UMK3 Plus, Tournament Kombat">

1. Install the core first (see below).
2. Download [UMK3.Hack.Pack.v1.zip](https://github.com/emdavfpga-code/openFPGA-MortalKombat3/raw/main/hacks/UMK3.Hack.Pack.v1.zip) and unzip it onto the root of your SD card. It has the game entries and build recipes, no ROMs.
3. Build each ROM file from your own zips: follow `Assets/wolfunit/common/README-hacks.txt`.

Tournament Edition is distributed as IPS patches. Apply them to your own `umk3` set and zip the six patched chips (u54, u63, u118 to u121) as `umk3te42.zip`.

Each hack has its own save file. Other versions may work but have not been tried. The hacks are the work of their own authors.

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

## Support

This core is free and always will be. If you'd like to support my Pocket porting work, you can [buy me a coffee](https://buymeacoffee.com/emdavfpgav).

<a href="https://buymeacoffee.com/emdavfpgav"><img src="https://raw.githubusercontent.com/emdavfpga-code/openFPGA-Battletoads/1a2ee0d9f5565688d263b91995d32ef1c2679331/docs/images/buy-me-a-coffee-qr.png" alt="Buy Me a Coffee QR code" width="180"></a>
