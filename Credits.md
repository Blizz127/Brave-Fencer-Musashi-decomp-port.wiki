# Credits

Copied from [CREDITS.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/CREDITS.md) and [NOTICE.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/NOTICE.md) at main 3aff002; relative links point to the repository.


## The Brave Fencer Musashi decompilation

This port builds on the matching decompilation of *Brave Fencer Musashi*
(SLUS-00726) by **Druthulu (Drew T)**:
[Druthulu/BFM-decomp](https://github.com/Druthulu/BFM-decomp). That project
matched the main executable, the resident engine, every location overlay and
every streamed code module byte for byte, and its sources, symbol layout and
splat configuration were the reference this project's function boundaries,
overlay maps and recovered C were checked against. All commits in the
upstream history are by Druthulu; the upstream README also thanks the
sotn-decomp project, the Xenogears, Vagrant Story and Tomba! decompilations,
redump, TCRF, gamehacking.org and the Brave Fencer Musashi Archipelago world
(AegeusEvander).

Upstream licensing: its `tools/` and `docs/` are **AGPL-3.0**. Its
reimplemented game code (`src/`) asserts **no license** (see its
`src/NOTICE.md`), so it is not licensed for redistribution. **None of the
upstream code, and no file derived from it, is included here** (see
[EXCLUDED.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/EXCLUDED.md)). Config comments that name an upstream path, for
example `vendor/bfm-decomp/src/ov_SC01_000`, are attributions and not copies.
**Names:** the symbol and type names and the function boundaries in
`config/`, where they come from the upstream symbol files and splat layout,
are Druthulu's research. They are used here with thanks and credit.
The upstream work remains its author's. This project is re-deriving the game
code independently, from the game's own instructions checked against the
retail bytes. The release binary's native lane is built with
`MUSASHI_LANE_OWN_CODE_ONLY`, so it compiles only code written for this
project.

## Port, tools and documentation

Written by [Blizz127](https://github.com/Blizz127), with AI coding assistants
(Claude and Codex) under the owner's direction. The port follows the same
architecture as the owner's sibling ports
([xenogears-decomp-port](https://github.com/Blizz127/xenogears-decomp-port)
and a Parasite Eve port); no code from those projects' upstream
decompilations is included here.

## Libraries used by the port

None of these is included in this repository. Each one is fetched or
installed by the user. The release bundle ships SDL2, OpenAL Soft (dynamically
linked), libcrypto and zlib in `lib/`, with their license texts in
`licenses/`, and links PsyCross statically.

| Component | Use | License |
|---|---|---|
| [PsyCross](https://github.com/OpenDriver2/PsyCross) (REDRIVER2 Project) | Psy-Q API reimplementation on SDL2/OpenAL/OpenGL; fetched at the pinned commit `e56e4cd` by `tools/fetch_toolchains.sh` and patched with `tools/patches/psycross-local.patch` (the port's local edits, MIT like PsyCross). `pc_port/spu_voice_core.h` adapts its ADSR step machine and carries its MIT notice. | MIT |
| [SDL2](https://github.com/libsdl-org/SDL) | Window, input, audio device | zlib |
| [OpenAL Soft](https://github.com/kcat/openal-soft) | Audio (PsyCross and the OpenAL backend) | LGPL-2.1-or-later (dynamic link) |
| OpenGL / Khronos headers (`GL/glcorearb.h`) | GL renderer backend | MIT-style (Khronos) |
| [zlib](https://zlib.net/) | PNG texture replacements (optional) | zlib |
| [OpenSSL](https://www.openssl.org/) (libcrypto) | SHA-256 verification of the user's files | Apache-2.0 |
| [Lua](https://www.lua.org/) 5.4 | Optional mod script runtime; fetched and hash-checked by `tools/fetch_lua.sh` | MIT |

## Tools

None of these is redistributed in this repository.

| Tool | Use | License |
|---|---|---|
| [splat](https://github.com/ethteck/splat) / [spimdisasm](https://github.com/Decompollaborate/spimdisasm) | Splitting and disassembling the user's own executable and overlays (`config/*.yaml`) | MIT |
| [maspsx](https://github.com/mkst/maspsx) (mkst) | ASPSX-compatible assembler wrapper for the matching build | MIT |
| [m2c](https://github.com/matt-kempster/m2c) (Matt Kempster and contributors) | Initial C drafts | GPL-3.0 |
| [old-gcc](https://github.com/decompals/old-gcc) (decompals) | GCC 2.6/2.7/2.8 PSX cross compilers used as matching candidates, fetched by `tools/fetch_toolchains.sh` | GPL (GCC) |
| [mkpsxiso](https://github.com/Lameguy64/mkpsxiso) (Lameguy64) | `dumpsxiso`, extracting the user's disc | GPL-2.0 |
| [MAME](https://github.com/mamedev/mame) `chdman` | Converting the user's CHD to BIN/CUE | BSD-3-Clause / GPL-2.0 |
| GNU binutils (`mips-linux-gnu-*`) | Assembling and linking the matching build | GPL-3.0 |
| [PCSX-Redux](https://github.com/grumpycoders/pcsx-redux) | Runtime reference emulator driven by the `tools/retail_*_observe.lua` scripts | GPL-2.0 |

## References

- [PSX-SPX](https://psx-spx.consoledev.net/) (Martin Korth's nocash PSX
  specifications and their maintainers): hardware behaviour. The SPU Gaussian
  interpolation table and reverb FIR taps in `pc_port/spu_voice_core.h` and
  `pc_port/spu_reverb_core.h` are the hardware constants documented there.
- [DuckStation](https://github.com/stenzek/duckstation) (Stenzek): consulted
  for the ordering of some hardware behaviours, cited in comments. No
  DuckStation code is copied.
- The Xenogears and Parasite Eve decompilations: some Sony-library functions
  in this project's unpublished matching tree were identified against their
  Psy-Q sources. None of that code is included here. The Sony library ranges
  in `config/psyq_ranges.txt` (addresses and segment names only) were derived
  from the upstream BFM-decomp splat layout.

---

# Notice

## Ownership

*Brave Fencer Musashi* (PlayStation, 1998; USA release SLUS-00726) and all of
its code, data, artwork, music, sound, text and trademarks are the property of
Square Enix Co., Ltd. (originally developed and published by Square Co., Ltd.).
This project is not affiliated with, endorsed by or sponsored by Square Enix or
Sony Interactive Entertainment. The PlayStation hardware, BIOS and Psy-Q SDK
are the property of Sony Interactive Entertainment (formerly Sony Computer
Entertainment). "PlayStation" is a trademark of Sony Interactive
Entertainment.

## What this repository contains

Only the owner's original work: the native PC port and its host/platform
layer, analysis and build tools, scripts, tests, split/symbol configuration
(addresses, sizes, names and hashes only), provenance metadata and
documentation. The MIT license in [LICENSE](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/LICENSE) applies to that original
work only.

This repository does **not** contain:

- any game content: no disc image, no executable, no file extracted from the
  disc, no disassembly, no audio, textures, movies, models, text or other
  assets, and no tables of retail bytes or words;
- any BIOS image or bytes from one;
- any Sony Psy-Q SDK code, headers, libraries or tools, and no decompiled Sony
  library code;
- the decompiled game code (`src/`), or any file derived from the upstream
  decompilation [Druthulu/BFM-decomp](https://github.com/Druthulu/BFM-decomp).
  Its tools and documentation are AGPL-3.0, and its decompiled game code
  (`src/`) asserts no license, so it is not licensed for redistribution.
  None of it is included. It is credited in [CREDITS.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/CREDITS.md) as the
  reference this work was checked against. The symbol and type names that
  its research established, and which appear in `config/` and in comments,
  are used with credit to Druthulu/BFM-decomp. The owner is re-deriving the
  game code independently, from the game's own instructions checked against
  the retail bytes;
- prebuilt third-party binaries or third-party source trees.

Every excluded path and the reason for it is listed in
[EXCLUDED.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/EXCLUDED.md). Before publishing, every file was checked against
the retail executable, every file on the disc, every locally decoded overlay,
and the BIOS image; against Sony/Psy-Q markers; and for secrets and personal
data. The commands and results are in [SCANS.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/SCANS.md). The only matches
of retail content are the documented address/metadata class (addresses,
sizes, offsets and digests: the same facts a symbol map records), not game
data.

## Your own disc

To run anything built from this code you need your own legally obtained copy
of *Brave Fencer Musashi* (USA, SLUS-00726). The port reads all game code and
data at runtime from files you extract from that disc; its tools verify your
files by SHA-256 and never write retail bytes into the source tree. Nothing
here lets you play the game without it. Do not share disc images, extracted
files, BIOS images, save files or screenshots of game content through this
repository.

## Purpose

The port and its tooling are made for preservation, research and
interoperability: keeping the game playable on current hardware for people who
own it.

## Third-party components

Third-party components keep their own licenses and are fetched by the user,
not redistributed here; see [CREDITS.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/CREDITS.md).
