# Controls and Options

Button names use the SDL/Xbox layout; other controllers may print different symbols. Source: [docs/SETUP.md](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/blob/main/docs/SETUP.md#controls).

| PlayStation | Controller | Keyboard |
|---|---|---|
| D-pad | D-pad or left stick | Arrows or WASD |
| Cross | A | C or K |
| Circle | B | V or I |
| Square | X | X or J |
| Triangle | Y | Z or U |
| Start | Start | Enter |
| Select | Back/Select | Space |
| L1 / R1 | LB / RB | Left Shift / Right Shift |
| L2 / R2 | LT / RT | Left Ctrl / Right Ctrl |

## Dev menu

The packaged dev menu is on by default, with cheats initially off. Open it with **F8** or **Back/Select + Start** on one controller; **F1** is help. The game keeps running while it is open. `BFM_DEV_MENU=0` turns it off. It offers 29 warp destinations, HP/BP refills, Drans and time actions, fast-forward and screenshots. See [Dev Menu](Dev-Menu) for exact options.

On Windows, the package README says controls and the dev menu work as in the Linux build (F8 or Select+Start; `BFM_DEV_MENU=0` to disable). This has **not** been re-checked on real Windows.

## Settings

General `config.ini` settings are not reliably loaded by r38; use the launcher environment variables instead (`BFM_DISC`, `BFM_SAVE_DIR`, `BFM_DEV_MENU`, `BFM_CHEATS`). Original rendering is the release default. On Linux, `BFM_BASELINE=1 ./launch.sh` selects the baseline (non-x86-64-v3) executable.
