# Status — 2026-12-31 (bring-up, live)

## Input and intake

- Provided archive was a 7-Zip archive named `.zip` (979,167,221 bytes) holding one member:
  `Chronicles of Narnia, The - The Lion, the Witch and the Wardrobe (USA).nkit.iso` (1,309,476,864 bytes).
- Header: ID `GLVE4Q`, title `Narnia GameCube`, GameCube magic at `0x1C`. No REL modules on the disc.
- `main.dol`: 2,655,904 bytes, SHA-256 `6540fc5afcf754d93c9ae4892b1b705cf7478cdeae981ea9877646474186acd8`.
- Disc: 3,345 files. Largest groups: 733 MB `movies/ntsc/*.h4m` (HVQM4, 62 files), 149 `.gcm` audio
  streams, 56 `.cpk` archives, 56 `.ats` animation tables, 407 `.txt` files, 30 `.ini` files.
- SDK strings in the DOL: Dolphin SDK `0x2301`, GX/AR/ARQ/AX/CARD/DSP/DVD/EXI/PAD/SI built Apr 5 2004,
  VI Apr 7 2004, OS May 21 2004. Middleware strings show RenderWare/Nu engine and `hvqm4dec 1.2`.
- This port was built from the TNRP standalone launcher template (GPL-3.0-only single-file `.run` layout,
  disc importer, packer) with host Kami-No-Shinden `6d4b543`, lifter Nimbus Lifter `66c75eb`, renderer
  Eye of Providence `v0.1.26`.

## Lift and core

- Direct GX descriptor from the DOL alone, `dgx_game.py --no-reference`:
  `GXBegin 80205FDC`, `GXBegin_sth 80206088`, `GXBegin_count_reg 30`, `gxdata r13 -12864`,
  `gx_lib 802028B4..8020A448`. Layout proof: VCD/VAT writes at `8020486C` and `80205114` match offsets
  20/24/28/60/92.
- Lift profile: `id GLVE4Q`, `gx_profile gx.json`, chain pipeline, `--opt O2`, 20 jobs.
- Lift result (`work/lift/GLVE4Q/result.json`): status `emitted`, 5,397 functions, 221 compilation units,
  78.98 s. One non-instruction word noted as a halt: `801E0270:00000000`. No known stops and no REL images.
- Direct GX pass: 246 sites in 97 files (97 scopes, 124 gather batches, 24 continuations, 1 GXBegin lift).
  Static records: 106 sites in 43 files. Thunks: 3,193 funcs rewritten, 3,208 thunks generated.
  Paired-single fast pass: 23 files, 23 functions, 488 statements.
- Linux core with Clang 20 / ThinLTO, `-O2`: `GLVE4Q.so` 189,698,368 bytes, SHA-256
  `23c7e4bbbdb4355fa8978697034dad0a96c4702851036bca8787439f2104c4f5`. Launcher reports core `23c7e4bbdb4`.

## First boot and renderer stop

- Quick direct-host boot with the official Eye of Providence `v0.1.26` release passed the OS banner, AX
  microcode (`fnv 7708bdfa41638a48`), 24 MB RAM arena, CPU speed test, and rendered 70 typed draws in 8 s.
- A longer run stopped in Eye of Providence while creating a mid-game pipeline:
  `WebGPU error 2: Error while parsing WGSL ... unresolved value 'tex0'` in the generated TEV shader.
  Cause: draws carried TEV indirect-stage flags with no resolved texture map (`key.textured == 0`); the
  shader had no `tex0` binding but `emit_indirect_setup()` still emitted `textureDimensions(tex0, 0)`.
- Fix (original, GPL-3.0-only, [`renderer-patch/indirect-untextured.patch`](../renderer-patch/indirect-untextured.patch)):
  `indirect_live()` returns false when `key.textured == 0u || key.num_tex_gens == 0u`.
- Rebuilt Eye of Providence `v0.1.26` from source (Clang 20, Release, Ninja, dependencies from the local
  EoP dependency install); patched `libsagas_live_graphics.so` SHA-256
  `e07da81cf9d54ada21f3d82266c9bd5e91d2d453d58ef1ebcbc00868ca7a56a5`.
- 30 s direct-host run with the patched library: 1,797 fields, no fatal error. 600 s uncapped route run:
  36,319 fields, past the title into *Bombing Run*, drawing 73,376 pieces / 24.3 M vertices per 2 s sample.

## Title and gameplay route

- Pad script route: `START` at field 3000, then A at 3400/3700/4000/4300/4600 with fresh
  save dir loads `levels/BombingRun` (log shows `levels\BombingRun\BombingRun.txt`, `legal.h4m`,
  `Audio\_Music\Track1.gcm`), reaching the bedroom scene with HUD, objective timer, portraits, coins and
  the "GET ALL OF THE CHILDREN OUT OF THE HOUSE BEFORE THE TIMER RUNS OUT." prompt.
- Audio: AX microcode recognised; music/cutscene `.gcm` streams opened (`Track1`, `Track31`, `Track32`,
  `n1m1`, `n1m2`). Not auditioned by ear.
- Keyboard (Eye of Providence defaults used in `init_input`): arrows = left stick, `X` = A, `Z` = B,
  `C` = X, `S` = Y, `Return` = START, `Q`/`W`/`D` = L/R/Z, `T/G/F/H` = D-pad. A held key is needed because
  host polling samples every 8 ms.

## Launcher proof (final `.run`)

- Package: `dist/chronicles-of-narnia-glve4q-linux-x86_64.run`, 54.7 MiB (57,405,081 bytes), SHA-256
  `1b3bdc8073f5f405175afde26c0c43c606463e5716d4537150bd15095353b0d3`. `package_check.py` and
  `.run --check` passed. Packed renderer library hash equals the patched `e07da81c…` library.
- Started the `.run` with `--disc` pointing at the supplied NKit ISO; attached to the launcher window with
  `linux-computer-use`: launcher showed `Disc checked · GLVE4Q (USA)`, core `23c7e4bbdb4`, renderer
  `Eye of Providence v0.1.26+indirect-untextured-fix`; clicked **PLAY** (capture-relative click on the
  launcher window).
- Game window (`kami-gc` child of the launcher) played the Buena Vista Games startup movie, reached the
  title screen with `PLEASE PRESS START TO BEGIN`, opened the main menu on `Return` (`NEW GAME / LOAD GAME /
  OPTIONS / CREDITS / VIEW CONTROLS`), selected `NEW GAME` with `X`, showed `legal.h4m`, then entered
  *Bombing Run*.
- In the packaged build: the objective prompt appeared, timer counted down from 3:57, holding `Right`
  moved the character across the bedroom and the camera followed (timer 3:41), `Return` opened the in-game
  pause menu (`RESUME / INVENTORY / OPTIONS / EXIT`), and `Return` resumed. No fatal renderer or core
  error appeared in the launcher log.
- Screenshots from that run: [`screenshots/launcher.png`](screenshots/launcher.png),
  [`screenshots/title-press-start.png`](screenshots/title-press-start.png),
  [`screenshots/title-menu.png`](screenshots/title-menu.png),
  [`screenshots/gameplay-objective.png`](screenshots/gameplay-objective.png),
  [`screenshots/gameplay-move.png`](screenshots/gameplay-move.png),
  [`screenshots/gamemenu-pause.png`](screenshots/gamemenu-pause.png).

## Open items

- Complete *Bombing Run* and later levels / full playthrough: not done.
- Memory card save write and reload: not exercised (card file is created and mounted).
- Audio listening check: not done.
- Windows x64 and Android arm64 packages: not built.
- Clean performance measurement: not run (no benchmark claimed).
