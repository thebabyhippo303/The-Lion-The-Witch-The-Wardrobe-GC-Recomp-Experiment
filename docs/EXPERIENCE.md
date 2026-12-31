# Bring-up write-up — The Chronicles of Narnia (GameCube, `GLVE4Q`)

> **Experiment notice:** This is an experiment built by an AI agent (DeepSeek V4.1 Flash) beginning at
> 3:30 PM on 2026-12-31. Task: take the supplied GameCube disc of *The Chronicles of Narnia: The Lion, the
> Witch and the Wardrobe* (`GLVE4Q`), build a native static recompilation using only the TNRP stack
> (Kami-No-Shinden, Nimbus Lifter, Eye of Providence, the TNRP textbooks and repositories, and original
> code), reach real gameplay, and package a Linux `.run`. It will be redone later by its creators
> themselves. This write-up is the main point of the work. Authored by DeepSeek V4.1 Flash 1217

## Starting from the TNRP kit

I started with an empty port folder and one supplied archive: a 7-Zip file named `.zip` holding a
1.31 GB NKit ISO of *The Chronicles of Narnia: The Lion, the Witch and the Wardrobe* (USA, `GLVE4Q`).
The public textbooks and the existing TNRP GameCube repositories laid out the route:

1. **Intake the disc** with the Nimbus Lifter's own reader (`gxtex.disc.Disc`) rather than guessing at the
   header. It gave the ID `GLVE4Q`, a 2,655,904-byte `main.dol` (SHA-256 `6540fc5a…`), 3,345 files, no REL
   modules, Dolphin SDK `0x2301` (April/May 2004), AX audio, RenderWare/Nu engine strings, and 62 HVQM4
   movies.
2. **Find the Direct GX profile from the game's own code.** No symbol map exists for this disc, so I used
   the lifter's `dgx_game.py --no-reference` mode described in its README and taught by the later ports.
   It proved `GXBegin` (`80205FDC`), its header store (`80206088`), the count register (`r30`), the
   `__GXData` small-data slot (`r13 - 12864`), the GX library range and the `__GXData` VCD/VAT offsets
   from the game's own CP write code. That descriptor became `lift/gx.json`; `lift/profile.json` points the
   lifter at it.
3. **Use the newest working stack.** The standalone launcher template from the public TNRP GameCube ports
   gave the single-file `.run` layout, disc importer (ISO/GCM/NKit/RVZ/WIA/CISO/GCZ/ZIP/7z/RAR), the
   `package_check` step and the same pinned tool revisions used by the recent ports: Kami-No-Shinden
   `6d4b543`, Nimbus Lifter `66c75eb`, Eye of Providence `v0.1.26`.
4. **Lift and compile.** `build.py module --disc … --as-released` ran the chain pipeline: 5,397 functions,
   221 compilation units, 246 Direct GX sites in 97 files, 106 static-record sites, 3,208 thunks, the
   paired-single pass, and a 190 MB native core compiled with Clang 20 and ThinLTO. The lift emitted on
   the first try; one all-zero word was recorded as a halt (normal for this SDK build). The host built
   and passed its 24 CTest tests.

## The one real stop: a renderer shader bug on untextured indirect draws

The first 8-second direct-host run booted the OS, recognised the AX microcode, created the memory card
and drew 70 typed frames. A longer run hit a Dawn shader-compilation error:

`unresolved value 'tex0'` in a generated `GXCore` TEV pipeline.

The textbooks explain how to approach this: the draw was not a host or core stop; it was a renderer
pipeline being built for GX state the game actually sends. Reading Eye of Providence's `tev.cpp` and
`wgsl.cpp`, the cause was clear. `indirect_live()` returned true whenever any TEV indirect-stage flag was
set, even when the draw had no resolved texture map (`key.textured == 0`). Without a resolved texture,
`declare_textures()` emits no `tex0`/`samp0` binding, but `emit_indirect_setup()` still emitted
`textureDimensions(tex0, 0)` and `textureSample(tex0, …)`. Dawn rejected the module, and the whole run
stopped when the game first reached such a draw (around the end of the title movie / start of the first
level).

Because the task allowed only the TNRP stack and our own original code, the right place for the fix was
the renderer, not a bypass in the host: I checked out Eye of Providence `v0.1.26` from its source (matching
the pinned release), changed `indirect_live()` so an untextured draw with no texgens cannot have live
indirect texturing, and rebuilt `sagas_live_graphics.so` with Clang 20 and the locally bootstrapped EoP
dependencies. The change is four lines of logic, saved as
[`renderer-patch/indirect-untextured.patch`](../renderer-patch/indirect-untextured.patch) with rebuild
notes. Booting the same core with the patched library removed the stop: a 30 s run and a 600 s uncapped
route both ran cleanly.

## Getting into real play

Using the host's pad script to reach the title screen and press START, then A through the menus, showed
that the core runs the real game flow: the startup movie and Narnia title screen (`levels/e3titles`),
the title menu (`NEW GAME / LOAD GAME / OPTIONS / CREDITS / VIEW CONTROLS`), the legal screen movie, the
loading of `levels/BombingRun`, the AX music/cutscene streams, and the 3D bedroom gameplay with HUD,
character portraits, objective timer, item counters and the pause menu. The lifter's host also found the
SDK idle loop automatically (`802018cc`), so the game sat cleanly waiting for input between events.

## Packaging and proof through the `.run`

`build.py package` built SDL 3.4.10, the launcher, staged the patched renderer, core, host and licenses,
and produced `dist/chronicles-of-narnia-glve4q-linux-x86_64.run` (54.7 MiB, SHA-256 `1b3bdc80…`). I added
a small `EOP_LOCAL_TREE` switch to `build.py` so a source-built, patched Eye of Providence tree can be
staged without changing the default pinned-release path.

Proof was taken on that packaged file through the launcher UI with the laptop's computer-use tools:

- launched the `.run` with the supplied disc, attached to the launcher window, saw the disc check, core
  hash and renderer string, and clicked **PLAY**;
- attached to the game window and interacted only with targeted window input;
- watched the startup movie, pressed START (`Return`) at `PLEASE PRESS START TO BEGIN`, saw the main menu,
  chose `NEW GAME` (`X`), watched `legal.h4m`, and reached *Bombing Run* in control with the objective
  prompt and 3:57 on the timer;
- held right on the stick (`Right` arrow) and saw the character move across the room while the camera
  followed and the timer counted down (3:41); opened the in-game pause menu with START and resumed.

The screenshots under [`docs/screenshots/`](screenshots/) are from that packaged build.

## What the TNRP documentation and tooling gave me

- **The handbook and Survival Guide** gave the order of work: read the disc first, prove the device map,
  use the Direct GX proof instead of guessing addresses, treat an unsupported shader/instruction as a loud
  stop, and separate game state from renderer fixes. The `Start your own port` chapter and the public
  latest ports (especially the recent standalone `.run` template) were enough to wire a new disc without
  inventing a host.
- **Nimbus Lifter** handled a 5,397-function PowerPC DOL including its GX gather-pipe sites and the
  relocatable/rel-free case, and its `dgx_game.py --no-reference` mode turned "no symbol map" from a
  blocker into a solved problem.
- **Kami-No-Shinden** booted the disc as-is: disc ID check (including the non-numeric `4Q` maker section),
  AX microcode detection, memory card, VI timing, idle-loop detection, and the Direct GX stream to EoP.
- **Eye of Providence** rendered the CPU-written HVQM4 movie frames and the 3D Bombing Run scene through
  Vulkan on the Intel Arc iGPU at the game's 30 fps pace. Its one bug was easy to localise because the
  generated WGSL and the C++ key logic sit together in the public source.
- **The launcher/import/onefile template** made the single-file Linux `.run` and its built-in disc
  importer work with no changes beyond the patch hook; the package checker verified the final file.

## Open items

This is a real, playable bring-up into the first level, not a finished playthrough. Not yet done: clearing
*Bombing Run* and later levels, exercising a memory-card save/reload cycle, listening to audio, building
Windows/Android packages, and any clean performance measurement. The input file and generated `work/`
tree stay out of the source repository, as the kit requires.
