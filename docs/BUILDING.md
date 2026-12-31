# Building from source

You need Linux (or WSL on Windows), about 5 GB of free space for the lifted core and package, and your own disc of
the game as an `.iso`, `.gcm` or `.nkit.iso`, or a `.zip`/`.7z` containing one.

## Install the tools

On Ubuntu or Debian:

```sh
sudo apt install python3 git patch build-essential clang-20 lld-20 llvm-20 cmake ninja-build p7zip-full zstd \
  libx11-dev libxext-dev libxcursor-dev libxi-dev libxrandr-dev libxss-dev libxtst-dev libxkbcommon-dev \
  libwayland-dev wayland-protocols libdecor-0-dev libegl-dev libgl-dev libdrm-dev libgbm-dev
```

## Build

```sh
python3 build.py package --disc GAME.nkit.iso --as-released --jobs 20
```

The finished Linux program is written to `dist/`. The first run lifts `main.dol` with Nimbus Lifter
(`66c75eb4c045be1be1324e05ce33ac24fa9ce8c0`), compiles the core with Clang 20 and ThinLTO, builds the host and
launcher, and packs a single-file `.run`.

`--as-released` uses the exact host, renderer and lifter revisions pinned in `versions.json`. Without it, the
script asks GitHub for the newest revisions.

## Renderer patch

The official Linux `v0.1.26` renderer release is used by default. The shipped Linux package was built with one
original patch to Eye of Providence; see [`../renderer-patch/README.md`](../renderer-patch/README.md). After
building the patched `libsagas_live_graphics.so`, copy it over the library in an unpacked official `v0.1.26`
directory and point the build at that directory:

```sh
EOP_LOCAL_TREE=/absolute/path/to/patched-renderer-tree \
  python3 build.py package --disc GAME.nkit.iso --as-released --jobs 20
```

## Before publishing changes

```sh
python3 build.py check
```

This looks for files without a license, passwords and keys, personal details such as home folder paths, and
anything that came from the game. Never publish `work/`: it holds code generated from your disc.
