# Dungeon Travelers 2 (PSP): English Patch

![Platform: PSP](https://img.shields.io/badge/platform-PSP-555555)
![Translation: Japanese to English](https://img.shields.io/badge/translation-Japanese%20%E2%86%92%20English-blue)
![Status: fully playable](https://img.shields.io/badge/status-fully%20playable-brightgreen)
![Font: VWF](https://img.shields.io/badge/font-variable--width%20(VWF)-purple)
[![Release: v1.0-rc8](https://img.shields.io/badge/release-v1.0--rc8-yellow)](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/releases/tag/v1.0-rc8)
[![Total downloads](https://img.shields.io/github/downloads/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/total?label=total%20downloads&cacheSeconds=300)](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/releases/tag/v1.0-rc8)
[![Open issues](https://img.shields.io/github/issues/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch?label=issues)](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/issues)

An English fan patch for **Dungeon Travelers 2: Ouritsu Toshokan to Mamono no Fuuin** (NPJH-50744), which was only released in Japan on PSP. It is distributed as an xdelta patch for your own Japanese dump.

<p align="center">
  <img src="screenshots/cover.jpg" width="480" alt="Dungeon Travelers 2 cover art">
  <br><sub>Cover art © AQUAPLUS, shown only to identify the game.</sub>
</p>

**Download:** [v1.0-rc8](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/releases/tag/v1.0-rc8) · [all releases](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/releases)

## What is translated

- Story, events and dungeon chatter, using the **official English text of the PC release (Shiravune)** aligned to the PSP Japanese script.
- Menus, items, equipment, skills, classes, monsters, quests, trophies, save data information and system messages.
- A dedication screen in place of the second developer logo at startup (Sting developed the game; see credits).
- A variable-width Latin font, and wider text columns so English names are not cut off.
- Text drawn in graphics: title menu, chapter title cards, battle commands, world map, labels and name plates.
- The prologue video, with the English version from the PC release; Japanese audio is unchanged.

## Status

**Fully playable.** Current build: release candidate [v1.0-rc8](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/releases/tag/v1.0-rc8). Menus, guild, battles and extras have been played through by the maintainer **on the PPSSPP emulator only**.

> ⚠️ **Developed and tested on emulator only.** v1.0-rc4 skipped the prologue video on real PSPs ([#2](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/issues/2), [#3](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/issues/3)); a user confirmed on hardware that the fix introduced in v1.0-rc6 works. Reports are very welcome.

Known issues:

- The full story has not been reviewed line by line: expect occasional mismatches or wording problems.
- The in-game tutorial pictures are still in Japanese.
- The ending and opening videos are the original ones.

## Screenshots

Captured on PPSSPP.

| | |
|---|---|
| <img src="screenshots/gallery/00-dedication.png" alt="Screenshot"> | <img src="screenshots/gallery/01-title.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00003.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00004.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00005.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00006.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00007.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00008.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00009.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00010.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00011.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00012.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00013.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00014.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00015.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00016.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00017.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00018.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00019.png" alt="Screenshot"> | <img src="screenshots/gallery/NPJH50744_00020.png" alt="Screenshot"> |
| <img src="screenshots/gallery/NPJH50744_00024.png" alt="Screenshot"> |  |

## Installation

You need **your own copy** of the Japanese game. No game image or game data is distributed here, only a patch.

**1. Check your base ISO**

| File | MD5 | Size |
|---|---|---|
| Japanese ISO (NPJH-50744), required base | `c044fb8e3298959998c0f65611285799` | 920,387,584 B |
| `DungeonTravelers2_PSP_EN_v1.0-rc8.xdelta` | `39429ddf39f9715c786e8d63289666fd` | 13,527,829 B |
| Patched ISO (result), v1.0-rc8 | `3e19199e3d63e8766086f22275f7e33e` | 920,606,720 B |

**2. Download** the `.xdelta` file from the [Releases page](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/releases).

**3. Apply it**

- **Windows / macOS / Linux (GUI):** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- **Command line:**

```sh
xdelta3 -d -s "Dungeon Travelers 2 (Japan).iso" DungeonTravelers2_PSP_EN_v1.0-rc8.xdelta "Dungeon Travelers 2 (English).iso"
```

Your original ISO is never modified. The expected MD5 of the result is listed in each release (`scripts/verify_md5.sh <file> <md5>`).

**4. Play** on PPSSPP, or on hardware that loads ISOs (tested by users only, not by the maintainer).

> 💾 Existing saves load, but keep their Japanese description until you save over them. Emulator save states from the Japanese game or earlier builds will not work correctly.

## Reporting problems

Please [open an issue](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/issues) with a screenshot, where it happened, the patch version and how you ran it (PPSSPP version, or console model and firmware). Japanese left on screen, cut-off or overlapping text, wrong lines and freezes are the most useful reports. Please do not attach game files.

## Support

| Report issues | Support development |
|:---:|:---:|
| <img src="screenshots/qr_github.png" width="180" alt="QR code for the GitHub issues page"> | <img src="screenshots/qr_bmc.png" width="180" alt="QR code for Buy Me a Coffee"> |
| [GitHub Issues](https://github.com/Nrlemo/Dungeon-Travelers-2-PSP-English-Patch/issues) | [buymeacoffee.com/Srwa_en](https://buymeacoffee.com/Srwa_en) |

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;"></a>

## Dedication

Dedicated to [retrogametalk.com](https://retrogametalk.com), its maintainers and users.

## Credits and rights

- *Dungeon Travelers 2* © AQUAPLUS; developed by Sting. Official English text and prologue video: Shiravune's PC release.
- Tools: [PPSSPP](https://www.ppsspp.org/), [Ghidra](https://ghidra-sre.org/) with ghidra-allegrex, [xdelta3](https://github.com/jmacd/xdelta), FFmpeg / x264, Python. Font: [Lato](https://www.latofonts.com/) (SIL OFL).

This is an unofficial fan translation, not affiliated with or endorsed by AQUAPLUS, Sting or Shiravune. No disc image, BIOS or firmware is provided. All trademarks and copyrighted material belong to their owners; the GPL-3.0 [license](LICENSE) of this repository does not cover the game or its assets. Please support the official releases.
