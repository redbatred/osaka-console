# OSAKA

A gaming environment for macOS that finds your games and plays them through a console-style interface.

![The OSAKA library: a row of console categories across the top, and the one bundled game, Orbit, with its artwork and a Play button](docs/media/library-home.jpg)

![Browsing the shelf with the arrow keys: Handheld, Classic, PlayStation and Dreamcast, then back to the start](docs/media/browsing-the-shelf.gif)

<p>
  <img src="docs/media/handheld-shelf.jpg" width="49%" alt="The Handheld category open, with Game Boy, Game Boy Color, Game Boy Advance, Nintendo DS, Nintendo 3DS and Game Gear listed down the left and the game Orbit on the right">
  <img src="docs/media/system-picker.jpg" width="49%" alt="The Classic category open on NES, with Super Nintendo, Nintendo 64, Master System, SG-1000 and Genesis below it, and an Add a game prompt">
</p>
<p>
  <img src="docs/media/controllers.jpg" width="49%" alt="The Controllers page, with a drawing of a gamepad whose face buttons are numbered, a Test inputs button and a link to the Game Boy controls">
  <img src="docs/media/personalization.jpg" width="49%" alt="The Personalization page, with a small pixel companion above choices for companion, background, startup scenery and motion">
</p>

## About

OSAKA is for people who want to sit down and play, not manage emulators. You add your own game files, and OSAKA works out which console each one belongs to by reading the file itself, so there is no system to pick and no emulator to set up. It then takes care of the rest: the right player, the right controller layout, saves kept per game.

Everything is laid out like a console menu. Categories run across the top, systems and games run down, and the whole thing works from a controller or the arrow keys, with no mouse needed. Smaller systems are grouped under Handheld and Classic so the shelf stays short. A small pixel companion keeps you company on the start screen, and the background, startup scenery and amount of motion are yours to change.

It plays 41 systems, from the Game Boy and NES through the PlayStation, Dreamcast, GameCube and Wii families to Wii U and PS3, including a set of arcade boards. A small original game called Orbit comes bundled so the first launch has something to play.

You supply the games. OSAKA does not include or download any.

## How it's built

**The shell.** The app is a desktop application built with Tauri. The window is a React and TypeScript interface, and everything that touches the machine (the library, game launching, firmware, controllers, saves) is Rust. The interface lives in `src/`, the Tauri backend in `src-tauri/`, and the code that reads and classifies game files in `crates/`.

**The player.** Most cartridge and disc systems run through one native player of my own, built around libretro cores and kept in a separate repository. Each core is a separate open-source emulator, pinned to an exact revision with its checksum recorded, built from source, and shipped with its licence and source. The bigger systems (GameCube and Wii, PS2, PS3, Wii U, Dreamcast, 3DS and arcade, for example) each run their own native emulator as an isolated process, which OSAKA starts, watches and closes, rather than linking it in. Everything is bundled, so the built app needs no local server and no separate install.

**Game detection and artwork.** A game's system is decided from its contents, with the file extension used only where a format has no reliable signature. Imports are checked for structure before they are accepted, and a changed file gets a new identity so it can never inherit another game's saves. Artwork comes from the files themselves: embedded banners and icons where the format has them, or a frame captured locally while the game runs on a disposable save. Nothing is uploaded, and games without artwork fall back to the console's own illustration.

**Firmware.** OSAKA never distributes BIOS files. For the PS3 it downloads Sony's official system update, checks its size and SHA-256, and verifies every extracted file before installing it. For other systems it looks beside the game for a BIOS that passes content validation, or asks you to import one once. Several consoles need nothing at all, because their players use built-in replacements.

**Controllers, saves and speed.** Controllers are recognised automatically, with layouts for Xbox, PlayStation, Nintendo and generic pads drawn from a pinned mapping database, and per-console profiles such as six-button Genesis pads or the DS touch screen. A second pad joins as player two without restarting. The cartridge player has ten save-state slots per game, fast forward, and battery saves written atomically so a crash cannot corrupt them. Speed is handled by a play profile (Automatic, Quality or Battery) that scales rendering to your display, and in Automatic the shared player measures its own frame timing and adjusts audio buffering and input timing as it goes.

**Platforms.** macOS on Apple Silicon is the platform it is built and tested on. Windows packaging exists in the project but has not been verified, so I don't count it as supported yet.

**Tests and verification.** The interface has 137 automated tests, and the Rust code has 487. They cover game detection, import rules, firmware validation, controller profiles, saves and the launch path. Beyond those, the cores are exercised through the real player with original test programs, and the results are written down per system.

```mermaid
flowchart TD
    A[Add games or a folder] --> B[Read each file and identify the system]
    B --> C[Check the structure and give it its own save identity]
    C --> D[Capture artwork locally]
    D --> E[Library shelf]
    E --> F{Press Play}
    F --> G[Find or prepare any firmware needed]
    G --> H[Pick the controller layout]
    H --> I{Which player?}
    I -->|Cartridge and disc systems| J[Native OSAKA player and a pinned core]
    I -->|Larger systems such as GameCube, PS2, PS3 and Wii U| K[Isolated native emulator process]
    J --> L[Play, with saves written atomically]
    K --> L
    L --> E
```

## Credits

The player integrates open-source emulators including mGBA (MPL-2.0), Nestopia (GPL-2.0-or-later), bsnes (GPL-3.0), Gearsystem (GPL-3.0-or-later), ClownMDEmu (AGPL-3.0-or-later), the Beetle cores (GPL-2.0-or-later), Stella (GPL-2.0-or-later), PCSX ReARMed (GPL-2.0-or-later), PPSSPP (GPL-2.0-or-later), melonDS (GPL-3.0-or-later), Handy (zlib), PokeMini (GPL-3.0-or-later), ProSystem (GPL-2.0-or-later), SameDuck (MIT) and Dolphin (GPL-2.0-or-later). The console logos shown belong to their owners.

## Status

In development.

The source is private. © 2026 Redjon Mezani. All rights reserved.
