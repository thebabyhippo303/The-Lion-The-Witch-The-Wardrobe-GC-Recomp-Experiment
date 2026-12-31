<div align="center">

<img src="launcher/icon.png" alt="The Chronicles of Narnia: The Lion, the Witch and the Wardrobe lantern icon" width="128">

# The Chronicles of Narnia: The Lion, the Witch and the Wardrobe

> **Experiment notice — task and status**
>
> This repository is an **experiment**. It was built by an AI agent (DeepSeek V4.1 Flash) beginning at
> **3:30 PM on 2026-12-31**. The task was: take the supplied GameCube disc of *The Chronicles of Narnia: The
> Lion, the Witch and the Wardrobe* (`GLVE4Q`), build a native static recompilation using only the TNRP stack
> (Kami-No-Shinden host, Nimbus Lifter, Eye of Providence renderer, TNRP textbooks and repositories, plus
> original code), get into real gameplay, and package a Linux `.run`.
>
> It is an experiment and will be redone later by its creators themselves. **The main point of this work is
> the experience write-up: [`docs/EXPERIENCE.md`](docs/EXPERIENCE.md).**

## Native static recompilation of *The Chronicles of Narnia: The Lion, the Witch and the Wardrobe* (GameCube, USA · `GLVE4Q`) for Linux x86-64

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)
[![Host: Kami-No-Shinden](https://img.shields.io/badge/host-Kami--No--Shinden%206d4b543-8957e5.svg)](https://github.com/thebabyhippo303/Kami-No-Shinden)
[![Lifter: Nimbus Lifter](https://img.shields.io/badge/lifter-Nimbus%20Lifter%2066c75eb-d29922.svg)](https://github.com/thebabyhippo303/Nimbus-Lifter)
[![Renderer: Eye of Providence](https://img.shields.io/badge/renderer-Eye%20of%20Providence%20v0.1.26%2Bpatch-0e8a16.svg)](https://github.com/thebabyhippo303/eye-of-providence)

</div>

---

> **Playability Status:** Boots through the startup movies and title screen into real gameplay in the first level
> (*Bombing Run*) on Linux x86-64. The pause menu, HUD, camera, movement and rendering work. A complete playthrough
> has not been attempted yet. Windows and Android packages were not built.

This is a native static-recompilation port of **The Chronicles of Narnia: The Lion, the Witch and the Wardrobe**
(GameCube, USA, `GLVE4Q`) built with the TNRP method: the game's PowerPC `main.dol` is translated ahead of time to C
by **[Nimbus Lifter](https://github.com/thebabyhippo303/Nimbus-Lifter)**, compiled natively for x86-64, and run on
the clean GPL-3.0 host **[Kami-No-Shinden](https://github.com/thebabyhippo303/Kami-No-Shinden)** with graphics
drawn directly over Vulkan by **[Eye of Providence](https://github.com/thebabyhippo303/eye-of-providence)**. There is
no emulator, no interpreter and no fallback path.

> **No game code or assets are in this repository or in any release.** You must supply your own legally dumped disc
> of the USA release (`GLVE4Q`). The launcher checks the game ID and `main.dol` SHA-256
> (`6540fc5afcf754d93c9ae4892b1b705cf7478cdeae981ea9877646474186acd8`) before launching.

[Quick Start](#quick-start) · [What Was Verified](#what-was-verified) · [Controls](#controls) · [Building from Source](#building-from-source) · [Renderer Patch](#renderer-patch) · [License & Provenance](#license--provenance)

---

## Quick Start

The standalone Linux x86-64 package is `dist/chronicles-of-narnia-glve4q-linux-x86_64.run`.

```sh
chmod +x chronicles-of-narnia-glve4q-linux-x86_64.run
./chronicles-of-narnia-glve4q-linux-x86_64.run
```

In the launcher, choose your own `GLVE4Q` disc (`.iso`, `.gcm`, `.nkit.iso`, `.rvz`, `.wia`, `.ciso`, `.gcz`,
`.zip`, `.7z` or `.rar` are accepted by the bundled importer), then press **PLAY**. The disc is validated by game ID
and `main.dol` hash before anything runs.

The package bundles:

- `kami-gc` built from Kami-No-Shinden `6d4b5437bf5b5f779dc0931b54af9e8170af176b`
- the `GLVE4Q` native core lifted with Nimbus Lifter `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0`
- Eye of Providence `v0.1.26` with the one-file patch described below

## What Was Verified

- **Disc intake:** `GLVE4Q` ("Narnia GameCube"), `main.dol` 2,655,904 bytes, SHA-256
  `6540fc5afcf754d93c9ae4892b1b705cf7478cdeae981ea9877646474186acd8`; 3,345 disc files, no REL modules.
  SDK: Dolphin SDK 0x2301 (GX/DVD/AX/DSP/etc. Apr 5 2004; OS May 21 2004). 407 `.txt` files, 733 MB of HVQM4
  `.h4m` movies, AX audio, 56 `.cpk` archives.
- **Lift:** 5,397 guest functions, 221 compilation units, one 190 MB core (`GLVE4Q.so`). No REL images and no
  known stops were needed.
- **Direct GX profile:** found from the DOL alone by `dgx_game.py --no-reference`: `GXBegin` `80205FDC`, header
  store `80206088`, count in `r30`, `__GXData` at `r13 - 12864`, GX library `802028B4..8020A448`.
- **Boot:** Dolphin OS banner, AX microcode (`fnv 7708bdfa41638a48`), 24 MB RAM arena, memory card A created.
- **Movies / title:** `disney.h4m` startup movie (Buena Vista Games, Narnia title card) plays through CPU-written
  XFB frames; title screen (`levels/e3titles`) shows "PLEASE PRESS START TO BEGIN" over its 3D attract scene.
- **Gameplay:** pressing START on the title screen loads the first level (`levels/BombingRun`), plays
  `legal.h4m`, then enters the 3D bedroom scene with HUD, character portraits, objective timer and item counters.
  The pause menu (RESUME / INVENTORY / OPTIONS / EXIT) opens and closes; movement with the left stick moves the
  character and the camera follows. Real gameplay was checked through the packaged Linux launcher's window.
- **Audio:** AX microcode is recognised and the game opens music/cutscene `.gcm` streams. Sound output was not
  auditioned by ear.
- **Saves:** the memory card is created and the game opens it at boot; writing and reloading a save was not
  exercised in this pass.
- **Not verified:** completing *Bombing Run*, later levels, cutscene/movie completion of the whole story,
  Windows/Android packages, performance numbers (no clean benchmark was run).

See [`docs/STATUS.md`](docs/STATUS.md) for the dated bring-up record and logs, and
[`docs/EXPERIENCE.md`](docs/EXPERIENCE.md) for the build write-up.

### Screenshots from the packaged `.run`

| | |
| :---: | :---: |
| ![Launcher](docs/screenshots/launcher.png) | ![Title screen](docs/screenshots/title-press-start.png) |
| Launcher with the disc checked and PLAY ready | Title screen, "PLEASE PRESS START TO BEGIN" |
| ![Title menu](docs/screenshots/title-menu.png) | ![Gameplay objective](docs/screenshots/gameplay-objective.png) |
| Main menu opened with START | *Bombing Run* objective and HUD |
| ![Gameplay movement](docs/screenshots/gameplay-move.png) | ![Pause menu](docs/screenshots/gamemenu-pause.png) |
| Movement and camera follow in the bedroom | In-game pause menu |

## Controls

GameCube controllers and standard gamepads work. Eye of Providence also maps keyboard input by default:

| Action | Keyboard |
| :--- | :--- |
| Move (left stick) | Arrow keys |
| A / B / X / Y | `X` / `Z` / `C` / `S` |
| Start | `Return` |
| L / R / Z | `Q` / `W` / `D` |
| D-pad | `T` (up), `G` (down), `F` (left), `H` (right) |
| C-stick | `I` (up), `K` (down), `J` (left), `L` (right) |

Renderer hotkeys: `F1` menu, `F3` performance overlay, `F5` save state, `F7` load newest state, `F11` fullscreen,
`Tab` fast-forward, `P` pause. Keys can be rebound in `F1` → Controls.

## Building from Source

You need Linux x86-64, Python 3, CMake, Ninja, `clang-20`, `ld.lld-20`, `zstd`, and the usual SDL/X11/Wayland
development packages listed in [`docs/BUILDING.md`](docs/BUILDING.md). About 5 GB free space is recommended.

```sh
python3 build.py module  --disc GAME.nkit.iso --as-released --jobs 20
python3 build.py package --disc GAME.nkit.iso --as-released --jobs 20
```

By default the package uses the official Eye of Providence `v0.1.26` release tarball pinned in `versions.json`.
To include the renderer patch used for the shipped Linux package, build Eye of Providence `v0.1.26` with
[`renderer-patch/indirect-untextured.patch`](renderer-patch/indirect-untextured.patch), put the resulting
`libsagas_live_graphics.so` over the library in an unpacked official `v0.1.26` Linux tree, and run:

```sh
EOP_LOCAL_TREE=/absolute/path/to/patched-renderer-tree \
  python3 build.py package --disc GAME.nkit.iso --as-released --jobs 20
```

`python3 build.py check` runs the license, secret and game-data audit. Never publish `work/`: it holds code
generated from your disc.

### Repository Layout

| Path | What it is |
| :--- | :--- |
| `build.py` | Lifts, compiles, stages and packages the port from your own disc |
| `game.json` | Game ID, `main.dol` digest, lift options |
| `versions.json` | Pinned host, renderer, lifter and SDL3 revisions |
| `lift/` | Lift profile (`profile.json`) and Direct GX descriptor (`gx.json`) |
| `renderer-patch/` | Original one-file patch for Eye of Providence and rebuild note |
| `launcher/`, `android/`, `packaging/`, `tools/` | Standalone launcher, importer, packer and checks from the TNRP template |
| `docs/` | Build notes, dated status, and the bring-up write-up |

## Renderer Patch

Eye of Providence `v0.1.26` crashed planning a pipeline for draws that carry leftover TEV indirect-stage flags but
no resolved texture map: the WGSL generator emitted `textureDimensions(tex0, 0)` although no `tex0` binding was
declared, and Dawn rejected the shader (`unresolved value 'tex0'`). The patch makes `indirect_live()` return false
when `key.textured == 0` or `key.num_tex_gens == 0`. See [`renderer-patch/README.md`](renderer-patch/README.md).
The patch is GPL-3.0-only, like Eye of Providence.

## License & Provenance

This repository is licensed under **GPL-3.0-only** ([`LICENSE`](LICENSE)). Third-party components and their
licenses are listed in [`PROVENANCE.md`](PROVENANCE.md) and [`LICENSES/`](LICENSES/).

No game code, assets, or copyrighted materials from *The Chronicles of Narnia* are included. *The Chronicles of
Narnia* belongs to its respective rights holders, who are not affiliated with this project.
