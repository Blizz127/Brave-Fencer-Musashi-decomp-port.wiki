# Milestones

Milestones of the Brave Fencer Musashi (PlayStation, USA, SLUS-00726) PC port.
Public releases mark selected improvements; they do not by themselves mean
an entire milestone is complete. The current **r38 / bfm-r38-61c60516d**
Linux preview improves forest visuals and includes tested inn save/Continue.
A Windows x64 test build (Wine-validated only) is in the
[bfm-r41-3634893fe](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r41-3634893fe) prerelease. The runtime remains hybrid; fully
native execution is not yet demonstrated. No game data or retail screenshots are published here.

**Milestone 1 remains in progress.** Component tests and warp tests below
are separate from its uninterrupted, no-cheat acceptance run.

## Milestone 1: Chapter 1 playable end to end, with saving

**Definition.** Starting a New Game and playing on the retail path, with no warps or cheats, through: the Spiral Tower (getting Lumina), Grillin' Village and its shops, the Somnolent Forest, the Twinpeak Entrance, Steamwood and the Steam Knight, up to the Chapter 2 title card. Plus saving to a memory card at the inn and resuming with Continue from the title screen.

**Acceptance run.** One scripted, unattended run of the port from New Game to the Chapter 2 title card, headless, with the device trace checked against the port's own reference mode; a save at the inn during that run; a cold start that shows Continue and loads that save. Same build, no manual intervention.

| Segment | Status (2026-10-02, r38) | Notes |
|---|---|---|
| Boot, title, opening scene, player control | verified | Control is handed to the player by the game itself (test run 24). |
| Spiral Tower (Lumina) | in progress | Rooms reachable and stable in warp tests; the retail-path run through the tower is not yet done. |
| Grillin' Village and shops | in progress | r38 village checks passed. Earlier r30 shop warp tests are historical evidence; the full retail-path run is still pending. |
| Somnolent Forest | in progress | r38 fixes the reproduced dark-frame issue: all three tested 647-present forest windows had zero dark frames. Broader progression remains unverified. |
| Twinpeak Entrance | in progress | Reachable in warp tests. |
| Steamwood and the Steam Knight | in progress | Steamwood rooms stable in warp tests; the boss fight has not been run. |
| Memory card save/load, Continue | component checks passed; full route pending | A 128 KiB virtual card, isolated inn save and cold Continue passed for the r38 runtime; the card hash stayed unchanged after Continue. This does not complete the end-to-end acceptance run. |
| Chapter 2 title card | not started | |

**Next marker after Milestone 1:** the Water Crest rescued (Twinpeak).

## Release and native-execution limits

r38 retains the known later attract stop at `800495ec`. Headless checks
used null audio; full graphics/audio fidelity and every room remain
unverified. A useful playable slice with the CPU interpreter disabled and
zero fallback is still required for the native-conversion milestone.

See [Dev Menu](Dev-Menu) for the actual r38 warp/cheat/options list and
[setup](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/docs/SETUP.md)
for platform status and save locations.

## Changelog

- 2026-10-05: Release [bfm-r41-3634893fe](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r41-3634893fe) published as a test prerelease with a Windows x64 build (`bfm-r44-c427ee546-windows-x64.zip`, own-code native lane equal to Linux r41, validated under Wine only, not on real Windows) and the Linux r41 test build. Both are hybrid: 585/623 functions admitted to the native lane, the rest on the CPU interpreter.

- 2026-10-02: Public r38 published for Linux. Forest matrix and packed-coordinate fixes qualified; inn save/cold Continue completed. Dev-menu documentation corrected to F8/Select+Start, 29 destinations, and no available area-finish actions. Windows remains outstanding; no Windows game build or runtime qualification yet.

- 2026-09-30: Milestone 1 defined and confirmed. Current private checkpoint: r30 (dev menu with 29 verified warps, village shops fixed, full-speed device epoch from r29). Memory card work scheduled next.
