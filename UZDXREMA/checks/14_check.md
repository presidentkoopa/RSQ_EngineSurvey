# Check of 14_CONTENT.md

Checked 2026-12-21 on engine `1f598f452a`, by the same session that wrote it. The game was run, on the rig's engine (source `85cf93fd`), on the owner's `doom2.wad`, no headset, no sound.

**Every citation was opened first**, all 40. That pass moved six that were off by a few lines, and one that named a different file called `image.cpp`.

**Sample:** seed `11414`, 20 of 40, drawn after it. **Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Citation | Claim | Verdict |
|---|---|---|---|
| 1 | `model.cpp:166-182` | FBX mesh picked by name | OK |
| 2 | `model.cpp:78-81` | The error that stops the game | OK |
| 3 | `vk_renderdevice.cpp:929` | A model with no file number is left alone | OK |
| 4 | `model.h:457` | The number starts at "none" | OK |
| 5 | `model_studio.h:190` | A second box of the same name | OK |
| 6 | `models_md3.cpp:156-161` | Parts keep their names | OK |
| 7 | `doombase.zs:1609` | The size question | OK |
| 8 | `models_md3.cpp:275-281` | Answers what was measured, or "no" | OK |
| 9 | `doombase.zs:1599-1609` | Its notes do not say so | OK |
| 10 | `actor.zs:3159` | The place question | OK |
| 11 | `models.cpp:981` | Taken between two tics | OK |
| 12 | `models.cpp:955-959` | The example that moves the gun | OK |
| 13 | `ddstexture.cpp:317-331` | Which DDS files go up as they are | OK |
| 14 | `vtftexture.cpp:66-87` | Which VTF kinds are read | OK |
| 15 | `engine/base.zs:1063-1071` | `IsPlaying` and its warning | OK |
| 16 | `s_sound.cpp:1765` | Every 8 tics | OK |
| 17 | `s_sound.cpp:1769` | 64 a tic | OK |
| 18 | `s_advsound.cpp:1893-1901` | All players looked at | OK |
| 19 | `filesystem.cpp:449-451` | Size and date in the log | OK |
| 20 | `src/CMakeLists.txt:635-637` | The build makes its own copy | OK |

## What was run

| Run | Result |
|---|---|
| One glTF model, normal settings | Stopped: `LoadGeometry(FileData) is not implemented for: models/cube.glb` |
| The same, `gl_texture_thread_models 0` | Drawn correctly, seen in a screenshot |
| One DDS (BC1) and one VTF picture put on every wall | Both drawn, right colours |
| `GetModelBoundsHint` for an MD3 and a glTF, at tic 10 and tic 50, drawn from tic 12 | MD3: no, then 27.71. glTF: 27.71 both times |

## What I tried to break

- **"glTF always crashes."** The step is missing for glTF alone among the formats that tell the helper their file. MD2, MD3, IQM, FBX and Quake 1 have it. Looked at `main` too: unchanged. It needs the Vulkan path, which is the only one REMA uses in a headset.
- **"The size answer differs between PCs."** One PC was used: the same call was shown to change when the model is first drawn. Two PCs that look at different things follow from that. It was not run as a netgame.
- **"Nothing here changes a normal map."** Read every change in `maploader.cpp`, `udmf.cpp` and `specials.cpp`. Each new step asks first for an Eternity map, Selaco's mark, or a key that ordinary maps do not have. Background sounds are the one thing that behaves differently, and that is in the report.
- **"The committed copy is the one that gets built."** Asked the compiler to list what `parse_xlat.cpp` includes, with a fresh copy on the search path. It listed the committed one.
- **"80 documents missing."** Counted by asking git for each of the 83 paths that the comments in `src` and `wadsrc/static` name.
- **"No caller found."** Two looks: the name list in `data/functions.tsv` (engine, RS_Avatar, RS_Radiance, RS_Ballistics) and a search of the engine's own scripts. Other mods were not read.
