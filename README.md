# 🏔️ glOSports-CelesteClassic-v1.0.1

![Target](https://img.shields.io/badge/target-ARMv7%20armhf-blue) ![OS](https://img.shields.io/badge/OS-goodluckOS-purple) ![Hardware test](https://img.shields.io/badge/GA36--MB%20test-passed-brightgreen)

## 📖 About
An unofficial adaptation of *Celeste Classic* for the **GA36-MB** handheld running **goodluckOS**.

| Layer | What it is | By |
|---|---|---|
| Original game | *Celeste Classic*, a PICO-8 game | Maddy Thorson and Noel Berry |
| C source port | [ccleste](https://github.com/lemon32767/ccleste) | lemon32767 |
| ARM64 package used as reference | PortMaster `cceleste.zip` | Bamboozler |
| This adaptation | ARMv7 rebuild and App Installer package | nataninacio460-ui, made with Claude |

## ✨ Features
- Native 32-bit ARM (armhf) executable, confirmed by the build.
- App Installer package, **Games** category, original 192×128 icon.
- Fullscreen start, keeping the game's square picture.
- Built-in SDL game controller input (no key emulator).
- Music and sound effects from upstream.

## 🧩 Compatibility
| Item | Value |
|---|---|
| Console / OS | GA36-MB / goodluckOS with App Installer |
| Architecture / ABI | ARMv7 Cortex-A7, NEON-VFPv4 / EABI5 hard-float |
| Libraries | System SDL2, SDL2_mixer, glibc 2.34 or newer |
| Memory | 512 MB console; game usage not measured |
| Graphics / audio | SDL2 / SDL2_mixer |

| Level | Status |
|---|---|
| Expected | Runs, displays, plays audio and reads the built-in pad |
| Confirmed by build | 32-bit ARM ELF, hard-float, required libraries |
| Confirmed on a GA36-MB | Opens from Games; controls and audio work |

Version 1.0.1 was tested on a GA36-MB by the porter: it opens from **Games**, and controls and audio work.

## 📦 Installation
1. Download `CelesteClassic-glOS-ARMv7-v1_0_1.zip` from the Releases page. **Do not extract it.**
2. Copy it to `HOME/apps` (`/home/player/apps`), over USB or with the SD card in a reader.
3. On the console open **System > App Installer**, select the zip and press **A**.
4. Start **Celeste Classic** from **Games** (some builds may list it under **Apps**).

The package includes the game data; no extra files are needed.

```
CelesteClassic/
├── app.puppy
├── run.sh
├── icon.png
├── README.md
├── BUILD-INFO.txt
└── game/
    ├── ccleste
    └── data/
```

## 🎮 Controls
Controls work on hardware. The table follows ccleste's defaults and the goodluckOS button profile; actions were not checked one by one.

| Console Button | In-game Action |
|---|---|
| D-pad / left stick | Move and look |
| B | Jump |
| A | Dash |
| Start | Pause |
| L1 | Load state |
| R1 | Save state |
| Start + Select | Close the game (goodluckOS) |

## 🔄 Differences from the ARM64 package
| ARM64 (PortMaster) | This adaptation |
|---|---|
| aarch64 binary | armhf, rebuilt from ccleste commit `261d96f` |
| PortMaster launch script | `app.puppy` and `run.sh` |
| `gptokeyb` maps buttons to keys | ccleste reads the controller itself |
| X: screenshake, Y: reset, L2/R2: states | Not mapped |
| PortMaster artwork | New icon |

The exact source revision of the ARM64 binary is unknown.

## 🙏 Credits
| Name | Author | Use | License |
|---|---|---|---|
| [Celeste Classic](https://www.lexaloffle.com/bbs/?tid=2145) | Maddy Thorson, Noel Berry (PortMaster metadata lists Matt Makes Games) | Original game and art | All rights belong to their owners |
| [PICO-8](https://www.lexaloffle.com/pico-8.php) | Lexaloffle | Original platform | Proprietary; not included |
| [ccleste](https://github.com/lemon32767/ccleste) | lemon32767 and contributors | Source code and data | No license file found |
| [Celeste-Classic-GBA](https://github.com/JeffRuLz/Celeste-Classic-GBA) | JeffRuLz | Sound effect files, via ccleste | Not verified |
| [Audacity](https://www.audacityteam.org), [FFmpeg](https://ffmpeg.org) | Their teams | Used by upstream to convert music | GPL / LGPL-GPL; not included |
| [PortMaster](https://github.com/PortsMaster/PortMaster-New) | PortsMaster; port packaged by Bamboozler | ARM64 reference package | Not verified for this port |
| [goodluckOS](https://github.com/CodeZombie/goodluckOS) | CodeZombie and contributors | Target system, button profile | GPL-2.0 |
| [App Installer](https://github.com/CodeZombie/goodluckOS/pull/103) | muhammedbyk | Package format | GPL-2.0 (part of goodluckOS) |
| [glosfiles](https://github.com/Walrusbane524/glosfiles) | Walrusbane524 | Documentation of format and buttons | GPL-2.0-only |
| [mediaplay-next](https://github.com/dubiduglitch/mediaplay-next) | dubiduglitch | Indicates SDL2_mixer is on the console | GPL-3.0-or-later |
| [SDL2](https://github.com/libsdl-org/SDL) | Sam Lantinga and contributors | Video and input | zlib |
| [SDL_mixer](https://github.com/libsdl-org/SDL_mixer) | SDL contributors | Audio | zlib |
| [glibc](https://sourceware.org/glibc/) | GNU Project | C and math libraries | LGPL-2.1-or-later |
| [GCC](https://gcc.gnu.org) | GNU Project | Cross compiler | GPL-3.0 with runtime exception |
| [Binutils](https://sourceware.org/binutils/) | GNU Project | Linking, strip, ELF checks | GPL-3.0-or-later |
| [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/) | freedesktop.org | Library flags | GPL-2.0-or-later |
| [Debian bookworm](https://www.debian.org) | Debian Project | Build environment | Per package |
| [Docker](https://www.docker.com) | Docker, Inc. / Moby | Build container | Apache-2.0 |
| [GitHub Actions](https://github.com/features/actions) | GitHub | CI service | Service terms |
| [checkout](https://github.com/actions/checkout), [upload-artifact](https://github.com/actions/upload-artifact) | GitHub | CI steps | MIT |
| [Git](https://git-scm.com) | Git contributors | Fetching upstream | GPL-2.0 |
| [Python](https://www.python.org) | PSF | Packaging script | PSF |
| [Pillow](https://github.com/python-pillow/Pillow) | Pillow team | Icon generation | MIT-CMU |
| [file](https://www.darwinsys.com/file/) | Ian Darwin and contributors | ELF check | BSD |
| [Info-ZIP](https://infozip.sourceforge.net) | Info-ZIP | Repacking v1.0.1 | Info-ZIP |
| [Claude](https://claude.ai) | Anthropic | Scripts, icon, documentation | n/a |

## 🖼️ Screenshots
None yet. Real GA36-MB captures will be added to `screenshots/`.

## ⚠️ Known Issues
- Exit, save and load states were not individually confirmed.
- Screenshake toggle and reset have no button.
- Save states are lost when the game closes.
- Black bars at the sides of the 640×480 screen.

## 📜 Disclaimer
This is a technical adaptation of an existing port, not an official release by the original developers. Game rights remain with their owners, and the port remains its authors' work.

## ⚖️ License
`LICENSE` (MIT) covers only this repository's scripts, metadata, documentation and icon. ccleste has no license file, so redistribution of its code, binary or data is **not confirmed**. The repository does not store them; the build downloads them. SDL2, SDL_mixer and glibc are used from the console and are not bundled.

## 💬 Support
Open an Issue with your console model, goodluckOS version, port version, steps to reproduce and `/home/player/logs/cceleste.log`. Pull requests are welcome.
