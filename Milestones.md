# Milestones

Public milestones of the Brave Fencer Musashi (PlayStation, USA, SLUS-00726) native PC port. Public releases happen only when a milestone is met; everything in between is a private checkpoint build. Statuses here are honest: "verified" means a headless run on our test machines reached the point with no stop; "in progress" means code exists but the acceptance run has not passed; "not started" means exactly that. No game data or retail screenshots are published here.

## Milestone 1: Chapter 1 playable end to end, with saving

**Definition.** Starting a New Game and playing on the retail path, with no warps or cheats, through: the Spiral Tower (getting Lumina), Grillin' Village and its shops, the Somnolent Forest, the Twinpeak Entrance, Steamwood and the Steam Knight, up to the Chapter 2 title card. Plus saving to a memory card at the inn and resuming with Continue from the title screen.

**Acceptance run.** One scripted, unattended run of the port from New Game to the Chapter 2 title card, headless, with the device trace checked against the port's own reference mode; a save at the inn during that run; a cold start that shows Continue and loads that save. Same build, no manual intervention.

| Segment | Status (2026-09-30) | Notes |
|---|---|---|
| Boot, title, opening scene, player control | verified | Control is handed to the player by the game itself (test run 24). |
| Spiral Tower (Lumina) | in progress | Rooms reachable and stable in warp tests; the retail-path run through the tower is not yet done. |
| Grillin' Village and shops | in progress | Village and the shop interiors (toy shop, bakery and others) run; verified by warp tests in r30, not yet on the retail path. |
| Somnolent Forest | in progress | Forest rooms stable in warp tests; the 3D view can go black for a while with the HUD still drawn. |
| Twinpeak Entrance | in progress | Reachable in warp tests. |
| Steamwood and the Steam Knight | in progress | Steamwood rooms stable in warp tests; the boss fight has not been run. |
| Memory card save/load, Continue | not started | The port currently reports no memory card; a virtual 128 KiB card image is the next piece of work. |
| Chapter 2 title card | not started | |

**Next marker after Milestone 1:** the Water Crest rescued (Twinpeak).

## Changelog

- 2026-09-30: Milestone 1 defined and confirmed. Current private checkpoint: r30 (dev menu with 29 verified warps, village shops fixed, full-speed device epoch from r29). Memory card work scheduled next.
