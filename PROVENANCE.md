# Provenance

## Game input (not in this repository)

- The Chronicles of Narnia: The Lion, the Witch and the Wardrobe, GameCube `GLVE4Q`, SHA-256 of `main.dol`:
  `6540fc5afcf754d93c9ae4892b1b705cf7478cdeae981ea9877646474186acd8`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished program

| System | File | Size | SHA-256 |
| :--- | :--- | ---: | :--- |
| Linux x86-64 | `chronicles-of-narnia-glve4q-linux-x86_64.run` | 57,405,081 bytes | `1b3bdc8073f5f405175afde26c0c43c606463e5716d4537150bd15095353b0d3` |

The package uses Eye of Providence `v0.1.26` rebuilt from source with the original
`renderer-patch/indirect-untextured.patch`; its `libsagas_live_graphics.so` SHA-256 is
`e07da81cf9d54ada21f3d82266c9bd5e91d2d453d58ef1ebcbc00868ca7a56a5`.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `6d4b5437bf5b5f779dc0931b54af9e8170af176b` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.26` + `renderer-patch/indirect-untextured.patch` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

The launcher shell, importer, packer and single-file layout come from the TNRP standalone launcher template
(GPL-3.0-only), as used by the public TNRP GameCube ports.

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a small program from the game's name and code. They contain no game art.
