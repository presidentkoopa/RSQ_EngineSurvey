# Check of 09_ONE_GAME_CODE.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `9109`, 20 of 28 citations. "Line" is the line in the report before these edits.
**Result: 19 OK, 1 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 73 | `JoltPhysics/CMakeLists.txt:17` | Built to give the same answer everywhere | OK |
| 2 | 95 | `p_tick.cpp:1110` | Pooled particles step every tic | OK |
| 3 | 133 | `actor.zs:2549` | Declared as an `action` call | OK |
| 4 | 62 | `hw_skyportal.cpp:213` | Land renderer hook | OK |
| 5 | 99 | `rs_perf.cpp:47` | Readout is off | OK |
| 6 | 98 | `rs_vrsound.cpp:49` | VR sound is on for everyone in VR | OK |
| 7 | 70 | `rslw_physics.cpp:364-372` | Wrecks step when a frame is drawn | OK |
| 8 | 74 | `p_setup.cpp:654` | A load empties the bike world | OK |
| 9 | 108 | `d_gui.h:76-103` | Shift, Ctrl, Alt reach menus | OK |
| 10 | 49 | `zscript.txt:58-77` | Both halves called "INERT" | OK |
| 11 | 56 | `p_tick.cpp:1080` | The outline steps each tic | OK |
| 12 | 115 | `d_main.cpp:4626-4646` | Speed-up off for Selaco by name | OK |
| 13 | 109 | `p_map.cpp:4653` | Bumping a wall goes through a script | OK |
| 14 | 135 | `vmthunks_actors.cpp:264-270` | Routine takes no hidden values | OK |
| 15 | 42 | `rs_boutring.zs:223-257` | The only caller of the floor code | OK |
| 16 | 137 | `p_actionfunctions.cpp:7703-7706` | `A_ChangeModel` takes the hidden values | OK |
| 17 | 132 | `UZDoom actor.zs:1308-1310` | Stock declares the three as plain calls | **OFF**: 1307-1309 |
| 18 | 83 | `udmf.cpp:1185` | A map can say it is Eternity | OK |
| 19 | 62 | `hw_skyportal.cpp:54-101` | Land renderer hook | OK |
| 20 | 135 | `vmthunks_actors.cpp:181` | Routine takes no hidden values | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words, sound bug | A bug REMA made | It came along from **DoomXR** (its `actor.zs:1195-1197`) |
| Sound bug | They read the wrong sound channel, so the change goes nowhere or to the wrong sound | A table of what each really reads. The third can **crash**. The engine's own landing thud is missing too; RS_Ballistics is hit in two places |
| Sound bug | A fix for two of them was written on 2026-12-03, with measurements | Not found in the engine repo. Moved to Not settled |
| Sound bug | Stock lines 1308-1310 | 1307-1309 |
| Boxing kit | One empty check each tic; 4,726 lines | One look at eight empty slots; about 5,300 lines with its hooks |
| Boxing kit | Names two couplings and one hook | Full table of every outside place, and what would be left with no user (`StrikeIntent`, `SetTimeScale`) |
| Eternity | 3,900 lines | Plus 11,371 lines of data |
| Land renderer, physics | Some hooks | Added: a drawing program built for everybody at start, its clean-up, and the physics hooks in the drawing code |
| New section | - | Six stock bone-moving calls, and stock's `RumbleDirect`, get one value too few. Not REMA's fault. No caller in the three mods |

## What I tried to break and could not

- **"Nothing calls the boxing kit."** Searched the engine and the three mods. Only the kit's own files call it.
- **Every line count.** Counted again. All right.
- **"The Selaco pieces are in 111 files."** Counted again. Right.
- **The land renderer sleeps without a land file.** It stops at the name check, once per sky.
- **The physics sleeps until a script hands it something.** The wreck world returns at once when nothing is handed to it (`rslw_physics.cpp:366-372`).
- **The sound bug.** Read the maker of the call, the speed-up's hand-over and the three routines. The hidden values are passed and not expected.
  A matching script compared 989 calls by the number and kind of values: no other harmful case that stock does not have.
- **The VR sound is on for everyone in VR.** Default is on, and nothing asks for Selaco.

## Not settled

Why the script speed-up crashes in Selaco. Whether the Eternity marks change a normal map (report 16). The size of the lightmap cost (report 12).
