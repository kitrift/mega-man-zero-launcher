# Mega Man Zero — Dedicated PSP Launcher

A single-game launcher for **Mega Man Zero** (GBA) on the Sony PSP. It wraps a
tuned TempGBA core with automatic ROM detection, a themed splash screen,
battery saves and native PSP save slots. There is no emulator menu in normal
play: put the ROM in `rom/`, launch the EBOOT, and the game boots.

> This project contains **no game ROM and no BIOS**. You must supply your own
> legally obtained dumps.

## Features

- **Automatic ROM detection.** Scans the launcher folder and `rom/`, accepts
  the cartridge codes `AZCE`, `AZCP`, `AZCJ` and falls back to the title
  and file size check for translations and ROM hacks.
- **SRAM 32 KB saves.**
  The supported cartridge codes are forced to SRAM 32 KB.
- **Native PSP save slots.** Five slots named `MEGAMANZERO0` … `MEGAMANZERO4`
  with the title **Mega Man Zero**, plus a live screenshot thumbnail.
- **Battery saves and save states.** Ordinary `.sav` files live in `SAVES/`;
  quick states live in `STATES/`.
- **Full-screen 480×272 output.** Nearest-neighbour scaling, with an optional
  uniform 1.7× mode via `SELECT + RIGHT`.
- **Fast forward.** `SELECT + R` toggles an uncapped run mode.
- **HOME and sleep support.** Exit to the XMB without corrupting saves.

## Requirements

- A PSP with custom firmware.
- Your own legally obtained **Mega Man Zero** ROM
  (`AZCE`, `AZCP`, `AZCJ` or a compatible translation/hack).
- Your own legally obtained **16 KB GBA BIOS** (`gba_bios.bin`).

## Installation

Copy the release folder to:

```text
ms0:/PSP/GAME/MegaManZero/
├── EBOOT.PBP
├── gba_bios.bin
├── dir.ini
├── ICON0.PNG
├── PIC1.PNG
└── rom/
    └── <your game>.gba
```

`SAVES/`, `STATES/`, `SNAPS/` and `CONFIG/` are created on first launch.

## Controls

| PSP | GBA / action |
|---|---|
| D-Pad | GBA D-Pad |
| `○` | GBA `A` |
| `✕` | GBA `B` |
| `L` / `R` | GBA `L` / `R` |
| `START` | GBA `START` |
| `SELECT` | GBA `SELECT` |
| `□` / `△` | Unbound in this build |
| `SELECT` + `L` | Native PSP **save** dialog |
| `SELECT` + `D-Pad Down` | Native PSP **load** dialog |
| `SELECT` + `R` | Toggle fast forward |
| `HOME` | Exit to the XMB |
| `✕` or `START` on the splash | Skip the intro |

## Saves

- **Battery save:** `SAVES/<rom-name>.sav`.
- **PSP save slots:** `ms0:/PSP/SAVEDATA/MEGAMANZERO0/` … `MEGAMANZERO4/`.
- **Quick state:** `STATES/_megaman_zero_native.svs`.

## Building from source

```sh
make -C vendor/TempGBA -j4
cp vendor/TempGBA/EBOOT.PBP EBOOT.PBP
```

## Credits and legal

- **TempGBA / gpSP** — emulator core, GPL.
- **Mega Man Zero** — all game assets, characters and trademarks belong to their
  respective owners.
- This launcher is an unofficial wrapper. It ships without a ROM or BIOS; use
  only dumps you are legally entitled to.
