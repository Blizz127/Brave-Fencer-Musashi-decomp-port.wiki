# Known Issues

From the [README](https://github.com/Blizz127/brave-fencer-musashi-decomp-port#status), [docs/SETUP.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/docs/SETUP.md), [docs/KNOWN-DIVERGENCES.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/docs/KNOWN-DIVERGENCES.md) and the release notes.

## All builds

- **Hybrid runtime.** Code not admitted to the native lane runs on a built-in MIPS CPU interpreter. This is an interim runtime, not a full native port. In the r41/r44 test builds 585 of 623 candidate functions are native (474 of 500 main-program, 111 of 123 scene); the share of code that actually executes natively has not been measured.
- The attract/demo sequence stops at a known refusal at `800495ec`; later unsupported code paths may also stop.
- 48 admitted native functions use approximate fixed cycle charges.
- **IRQ-GAP-D011 / D-043:** an interrupt can arrive late (one slot) at native-to-interpreted call edges. A fix is designed and awaiting review.
- A null/low-memory pointer gap remains.
- Not verified: whole-game completion, every room, full graphics accuracy and audio fidelity (automated checks used null audio).
- No Finish Area action is available; that menu page lists none.
- `config.ini` is not reliably loaded by r38.

## Windows x64 test build

- Never run on real Windows hardware; validated under **Wine only** (boots, plays the intro, enters areas 3005 then the forest 3008).
- Audio, visual, controller and save behaviour on Windows are untested.
- No full parity with the Linux build is claimed.

## Source availability

The released binaries were built from unpublished port commits. GitHub's automatic "Source code" archives for the release tags are **not** the source of the binaries, and the historical build instructions in the README do not reproduce them.

See [Milestones](Milestones) for progress.
