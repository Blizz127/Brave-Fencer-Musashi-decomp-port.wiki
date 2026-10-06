# Installation and Setup

You need **your own legally obtained USA disc (SLUS-00726)**, dumped as `.cue` and `.bin` files. Keep the cue and every referenced track together. One-bin and per-track dumps work; a 2048-byte `.iso` does not. No game data, disc image or BIOS is included, and no BIOS is needed. Full details: [docs/SETUP.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/docs/SETUP.md).

Verify downloads with the release's `SHA256SUMS`.

## Linux x86_64 (public r38)

Requirements: glibc **2.38+**, a C++ runtime with **GLIBCXX_3.4.32**, OpenGL, and the desktop graphics/audio libraries listed in the setup guide. The package ships SDL2, OpenAL, libcrypto and zlib in `lib/`.

1. Download `bfm-r38-61c60516d-linux-x86_64.tar.gz` and `SHA256SUMS` from the [release](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r38-61c60516d) into one directory.
2. Run:

```sh
sha256sum -c SHA256SUMS
mkdir -p "$HOME/Games/bfm-port"
tar -xzf bfm-r38-61c60516d-linux-x86_64.tar.gz -C "$HOME/Games/bfm-port"
"$HOME/Games/bfm-port/bfm-r38-61c60516d/launch.sh"
```

3. Put your disc in `~/Games/brave-fencer-musashi/disc/` or a `disc/` folder beside `launch.sh`. A file picker is offered when available, or start with `BFM_DISC="/path/to/your/game.cue"`.

Steam Deck / Game Mode: add `launch.sh` as a non-Steam game from Desktop Mode and keep Steam Input enabled. Install new versions in separate folders and back up saves after quitting normally.

The newer Linux r41 test build (`bfm-r41-3634893fe-linux-x86_64.tar.gz`) is in the [bfm-r41-3634893fe](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r41-3634893fe) prerelease. Its README and manifest still say "owner-only private test build"; the release notes explain that wording came from the private channel.

## Windows x64 (test build, Wine-validated only)

`bfm-r44-c427ee546-windows-x64.zip` (3,980,113 bytes) is attached to the [bfm-r41-3634893fe](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r41-3634893fe) prerelease and to the [bfm-r44-c427ee546-windows-x64](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r44-c427ee546-windows-x64) prerelease (same file). It targets Windows 10/11 x64, was cross-built with Zig, and has been run **only under Wine**. Please treat it as a test build.

1. Optional: in PowerShell, `Get-FileHash bfm-r44-c427ee546-windows-x64.zip -Algorithm SHA256` and compare with the line in `SHA256SUMS`.
2. Extract the zip to a folder you control, for example `%USERPROFILE%\Games\bfm-port`.
3. Put the `.cue`/`.bin` dump of your own disc in a `disc\` folder next to `launch.cmd`, or in `%USERPROFILE%\Games\brave-fencer-musashi\disc`. If neither has a disc, a file picker asks once; the choice is remembered in `%APPDATA%\bfm-port\disc.txt`. You can also set `BFM_DISC` to the `.cue` path.
4. Run `launch.cmd`.

Saves go to `%APPDATA%\bfm-port` (memory card `bfm_card0.mcd`); the log of the last run is `%APPDATA%\bfm-port\last-run.log`. Third-party notices are in `licenses\` inside the zip.

## Saves and files on Linux

| File | Default location |
|---|---|
| Virtual memory card, port 0 | `~/.local/state/bfm-port/bfm_card0.mcd` |
| Last run log | `~/.local/state/bfm-port/last-run.log` |
| Remembered disc path | `~/.config/bfm-port/disc` |

Set `BFM_SAVE_DIR` to use a separate card directory; do not point two running games at one card. Back up `bfm_card0.mcd` before using cheats or warps.

See [Controls and Options](Controls-and-Options), [Troubleshooting](Troubleshooting) and [Known Issues](Known-Issues).
