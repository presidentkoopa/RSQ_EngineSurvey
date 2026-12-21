# Check of 11_WORLD_DRAWING.md

Checked 2026-12-21 on engine `1f598f452a`, by the same session that wrote it (no second reader: one session is doing the survey).
The game was not started.

**Every citation was opened first**, all 77, by a small script that prints the text each one points at. The script was at first opening old copies in
`_backups/` for four files. That was fixed, and report `12` was run through it again: nothing changed there. The pass moved seven citations.

**Sample:** seed `11211`, 20 of 77. "Line" is the line in the report.
**Result: 19 OK, 1 OFF, 0 WRONG.** The one that was off is corrected.

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 67 | `g_levellocals.h:3203` | 128 beams | OK |
| 2 | 74 | `hw_cvars.cpp:457-478` | The cheaper beam path | OK |
| 3 | 80 | `hw_cvars.cpp:494-499` | The line count is fixed on purpose | OK |
| 4 | 87 | `hw_drawinfo.cpp:88` | 24 steps in a cone | OK |
| 5 | 91 | `hw_drawinfo.cpp:4672` | Portals are drawn after your view | OK |
| 6 | 96 | `hw_drawinfo.cpp:3903` | The heatmap is set up in the same place | OK |
| 7 | 111 | `hw_drawinfo.cpp:3633-3634` | No panel limit by default | OK |
| 8 | 112 | `hw_shaderpatcher.cpp:303-326` | Eight programs for panels | OFF by one line at each end, now `302-327` |
| 9 | 114 | `p_setup.cpp:454-531` | What a map change clears | OK |
| 10 | 116 | `p_tick.cpp:337-347` | A panel goes with its monster | OK |
| 11 | 120 | `g_levellocals.h:582-590` | Hand panels read this PC's player | OK |
| 12 | 120 | `vmthunks.cpp:3084` | A question uses where the panel was drawn | OK |
| 13 | 120 | `vmthunks.cpp:8307` | It reads this PC's head | OK |
| 14 | 132 | `main.fp:1855` | One test when off | OK |
| 15 | 144 | `main.fp:3167` | The tornado walks each sight line | OK |
| 16 | 152 | `d_main.cpp:1812` | FrameTime is time since the start | OK |
| 17 | 209 | `rs_handcam.cpp:1-31` | What the scope does | OK |
| 18 | 213 | `rs_handcam.zs:14-21` | Its script calls | OK |
| 19 | 219 | `hw_portal.cpp:386` | Beams in front of a mirror | OK |
| 20 | 286 | `FEATURES.md:204-213` | Modders are told about these | OK |

## What was run

The main drawing program (default surface, normal pass, one eye) was joined and built as in the check of `12`, then again with each effect's
calls taken out, so that the compiler drops everything only they used. Sizes are the compiler's instruction counts. Build times on this machine were too
noisy to print.

## What I tried to break

- **The light cone in a mirror.** Looked for anything that puts your own view back after the portals, or that skips the setup inside one. The list is touched in three
  places, all in `SetupVolumetricBeam` (`hw_drawinfo.cpp:3189`, `:3204`, `:3300`), which has one caller (`:3902`) with no condition on it. Could not break it.
  Today's `main` is the same. Seen on a screen later: below.
- **"Panels outlive the map."** Searched all of `src/` for every use of the list. Only the timer, the script calls, the savegame and `bb_clear` touch it. Stands.
- **"The heatmap wipes itself."** Read where `FrameTime` is set. It is the running clock. Stands. It needs a fade above 0, which a mod has to ask for.
- **"Everything is cleared on a map change except panels."** Wrong: the heatmap is not cleared either. Reworded.
- **"No caller found."** Searched again in the engine's scripts and `games/`. The first name list came from the engine and three mods only, and the report says so.

## Tried afterwards on a test engine (2026-12-21)

REMA's own test build (`tools/rema_rig`, source `85cf93fd`), one flat screen, software graphics. The first runs used Freedoom. The save test was made on the real `doom2.wad`.

| Test | Result |
|---|---|
| A fixed cone in a one-room map, no mirror | Drawn. Mean brightness where it stands: 16.6 |
| The same map, one wall a mirror | Gone: 0.2 |
| The same mirror map with `gl_max_portals 0` | Back: 16.3 |
| A panel put up on MAP01, then a change to MAP02 | The engine's own touch test finds it on MAP02, and `bb_clear` removes one |
| Save with no panel | Saved |
| Save with a panel stuck to the player | Saved |
| Save with a free-standing text panel, a plain plate, a 60-second one, and `bb_text` | Crash (signal 11), all four |
| `bb_text`, then an exit to the next map | Crash on arrival, at the autosave. Without the panel it arrives |

## Not settled

Whether the program's size slows a card with every effect off. That needs a headset run.
