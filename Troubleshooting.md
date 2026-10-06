# Troubleshooting

| Symptom | Action |
|---|---|
| No disc found / no file picker | Keep the cue and all tracks together; set `BFM_DISC` to the cue's absolute path. |
| Wrong disc / boot executable rejected | Use an unmodified USA SLUS-00726 dump. An ISO or another region is unsupported; a 2048-byte `.iso` does not work. |
| `GLIBC_2.38` or `GLIBCXX_3.4.32` missing (Linux) | Use a system meeting the runtime requirements. |
| Missing shared library (Linux) | Keep `lib/` beside the executable and start with `launch.sh`. |
| Controller ignored in Game Mode | Enable Steam Input for the shortcut and press a button on the controller you want to use. |
| Dev menu will not open | Use F8 or Back/Select+Start on the same controller; check `BFM_DEV_MENU` and `BFM_CHEATS`. F1 is help, not the open key. |
| Save directory unavailable / unreadable card | Check the logged card directory and permissions. Back up the card; the runtime refuses to replace an unreadable existing card. |
| Game stops on unsupported code | Record the build, room/actions and refusal address. The attract-mode refusal `800495ec` is known. |
| Windows build will not start | Run `launch.cmd` from the extracted folder and check `%APPDATA%\bfm-port\last-run.log`. The build is Wine-validated only; include your Windows version in reports. |

Logs: Linux `~/.local/state/bfm-port/last-run.log`; Windows `%APPDATA%\bfm-port\last-run.log`. For bug reports on the [issue tracker](https://github.com/Blizz127/brave-fencer-musashi-decomp-port/issues), include the release tag and relevant log lines after removing personal paths. Never attach disc files, extracted data, memory cards or game screenshots.
