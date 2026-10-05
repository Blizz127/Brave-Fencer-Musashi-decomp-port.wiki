# Dev Menu — public r38

This page describes **bfm-r38-61c60516d** (2026-10-02), whose runtime source
is `61c60516d18bf6402e6dbd937d8c8d18ebd1af4b`. It follows the actual released
menu and input code. [Release download](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r38-61c60516d)
· [Setup, controls and save locations](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/docs/SETUP.md)
· [Milestones](Milestones)

This page was checked against the Linux r38 package. A Windows x64 test build
is now available in [bfm-r41-3634893fe](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/releases/tag/bfm-r41-3634893fe). Its README says the controls
and the dev menu work as in the Linux build, but this page has not been
re-checked on it, and it is Wine-validated only.

## Open and navigate

The packaged `launch.sh` enables the menu by default. Cheats and
fast-forward start **off**.

| Action | Keyboard | Controller |
|---|---|---|
| Open or close | **F8** | **Back/Select + Start**, on the same controller |
| Move selection | Up / Down arrows | D-pad or left stick up/down |
| Select | Enter or keypad Enter | A |
| Back; close from the root | Esc | B |
| Show/hide help | F1 (menu enabled) | — |

Press Back/Select and Start in either order within roughly 300 ms, or hold
both. Release both before toggling again. Individual Start/Select taps still
reach the game, with a short delay while the chord is recognized. WASD and
the gameplay face-button keys are not the keyboard menu controls.

**The menu does not pause the game.** Game input is neutral while it is
open and until held controls are released after closing. The simulation,
enemies and timers keep running. Closing the menu does not turn active
cheats or fast-forward off.

## Available pages and actions

The root contains exactly **WARP >**, **FINISH AREA >**, **CHEATS >** and
**OPTIONS >**. Each submenu includes **BACK**.

### Warp

There are **29 destinations in three folders**, listed below. Select a
folder, then a destination. The port requests the game's room transition
and waits for a safe field state: control available, player idle, room
ready and no conflicting exit. A status message explains a wait or refusal.
An ordinary request can time out; return to normal field play before trying
again.

Every listed destination uses entrance 0. Warp changes the room; it does
not complete a chapter or apply story-progress presets. These entries were
admitted after targeted room tests, not complete playthroughs of those areas.
Warping past events can leave an unsuitable story state. Back up your card
before experimenting and avoid overwriting normal-progress saves.

#### AREA 1: CASTLE & SPIRAL TOWER (10)

- ALLUCANEET CASTLE (1)
- CASTLE (2)
- CASTLE (3)
- CASTLE (4, THRONE ROOM)
- CASTLE (5, GONDOLA SIDE)
- SPIRAL TOWER ENTRANCE
- SPIRAL TOWER INTERIOR
- SPIRAL TOWER TOP
- CASTLE GATE
- STEAM KNIGHT'S ROOM

#### AREA 2: GRILLIN’ VILLAGE & FORESTS (11)

- GRILLIN' VILLAGE (1)
- GRILLIN' VILLAGE (2)
- VILLAGE RESTART POINT
- SOMNOLENT FOREST (HUB)
- SOMNOLENT FOREST (3)
- STEAMWOOD INTERIOR
- STEAMWOOD
- STEAMWOOD TOP
- ISLAND OF DRAGONS
- CEMETERY
- PLACE OF WIND

#### AREA 2: TWINPEAK & HELL’S VALLEY (8)

- HELL'S VALLEY - SKULLPION
- HELL'S VALLEY APPROACH
- TWINPEAK FOOT
- TWINPEAK PEAK B
- TWINPEAK INTERIOR
- TWINPEAK SCARY BRIDGE
- TWINPEAK PEAK A
- TWINPEAK RAPIDS

### Finish Area

This page displays **(NONE VERIFIED IN THE PORT YET)** and **BACK**.
No Finish Area action is available in r38, and the released build contains
no area-preset table. **Finish Current Step is not a menu item or usable
command in this release.** Its development notes do not make it available.

### Cheats

| Menu label | Effect | Limit |
|---|---|---|
| **GOD MODE: ON/OFF** | Refills current HP to the game's current maximum while in the field. | This is an HP refill, not a guarantee against every death condition or other damage effect. |
| **BP MAX: ON/OFF** | Refills current BP to the game's current maximum while in the field. | Does not increase maximum BP. |
| **ADD 10000 DRANS** | Adds 10,000 Drans once. | Caps at 99,999; refused outside the field. |
| **TIME +1 HOUR** | Advances the current hour once. | Refused outside the field or at 23:xx; let the game perform the midnight/day transition. |

HP/BP toggles wait while outside the field and resume when field play
returns. A **CHEATS** badge appears when either refill is active and the
menu is closed. Cheats and warps can affect subsequent saves; the log
records a notice once such an action has been used. None of these actions
creates a save automatically.

### Options

| Menu label | Effect |
|---|---|
| **FAST-FORWARD: ON/OFF** | Toggles accelerated pacing. |
| **FAST-FORWARD SPEED** | Cycles **2X → 4X → 8X → MAX → 2X**; default 2X. MAX removes the pacing limit. Actual speed depends on the host. |
| **SCREENSHOT** | Requests a PNG of the presented game frame, before the dev-menu overlay is drawn. |

PNG files go to `~/Pictures/bfm-port/bfm-YYYYMMDD-HHMMSS.png`, or
`$XDG_PICTURES_DIR/bfm-port/` when that environment variable is exported.
A toast/log message reports success or failure. Keep game captures local;
this project's public repository and wiki do not accept retail screenshots.

## Shortcuts and disabling

| Shortcut | Action |
|---|---|
| F2 | Toggle God Mode |
| F3 | Toggle BP Max |
| F6 or L3 | Toggle fast-forward |
| Hold Backspace or R3 | Fast-forward while held |
| F7 | Cycle fast-forward speed |
| F10 | Screenshot |

With the menu enabled, shortcuts work while its overlay is closed. F2/F3
still apply only during field play. In this build, screenshots require the
menu to be **enabled**, though it need not be open.

For a later launch, from the extracted package directory:

```sh
BFM_DEV_MENU=0 ./launch.sh
```

This disables the menu and its cheat/speed-selection shortcuts. F6/L3 and
the held fast-forward controls remain available at the default 2X speed.
F10 does not produce screenshots when the menu is disabled in r38.

To disable the menu, cheats, fast-forward and screenshot facilities together:

```sh
BFM_CHEATS=0 ./launch.sh
```

For a persistent menu-off default, create an empty file
`~/.config/bfm-port/dev-menu-off` (under `$XDG_CONFIG_HOME/bfm-port/` if set).
An explicit `BFM_DEV_MENU=1` or `--dev-menu` enables the menu again;
`BFM_CHEATS=0` takes precedence. Do this between sessions; no running game
needs to be restarted to read this guide.

The port remains an experimental hybrid runtime. Unsupported paths can
stop, including the known later attract-mode refusal at `800495ec`.
The dev menu is a playtest tool, not a substitute for the unfinished
[full-game acceptance run](Milestones).
