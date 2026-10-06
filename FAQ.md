# FAQ

**Is there a Windows build?** Yes, a test build: `bfm-r44-c427ee546-windows-x64.zip`, in the [bfm-r41-3634893fe](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r41-3634893fe) prerelease. It has been validated under Wine only, not on real Windows. See [Installation and Setup](Installation-and-Setup).

**Does it include the game?** No. You need your own USA SLUS-00726 disc (`.cue`/`.bin`). No game data or BIOS is included or needed.

**Is it a native port?** Not yet. It is hybrid: compiled host code plus a CPU interpreter. The native lane compiles only project-authored code. Fully native execution is the goal.

**Can I finish the game?** Unknown. Whole-game completion is unverified; see [Milestones](Milestones) and [Known Issues](Known-Issues).

**Which release should I use?** Public r38 is the Linux release. The r41 prerelease holds a newer Linux test build and the Windows test build.

**Where are saves?** Linux: `~/.local/state/bfm-port/bfm_card0.mcd`. Windows: `%APPDATA%\bfm-port\bfm_card0.mcd`.

**Can I build it from source?** The public source is a sanitized snapshot that does not reproduce the release binaries; see the README's build section.

**Is it affiliated with Square Enix or Sony?** No. See [Credits](Credits).
