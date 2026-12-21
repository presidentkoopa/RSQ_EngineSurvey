# 09. Engine code that was only ever for one game

**Engine:** REMA `main` at `1f598f452a`. **Question:** which parts of the engine were put there for a single game, are
they switched on for everybody, and could they come out? Engine source only. Nothing was run.

---

## In plain words

Over the autumn, several of your games each needed something special, and it was built straight into the engine. Those
pieces are still in there, for everyone.

- Most of them sleep. If you are playing normal Doom, they do nothing.
- They still make the engine bigger, slower to build and harder to read.
- One of them, the boxing kit, was finished and then never plugged in to anything. It is the easiest thing here to cut.
- The Selaco pieces are the messy ones. They are not in one place. They are sprinkled through 111 engine files, and a
  few of them changed how the engine acts for every game.
- While reading this a real bug turned up, one that came along from DoomXR: three sound commands get garbage. You can hear it in
  plain Doom (the thud after a long fall is missing), and a mod that uses one of them can crash the game. It is a small fix.

**If you want a clean engine, the order I would go in: boxing kit, then the land renderer, then the car physics, then
Selaco last because it is tangled.** Nothing goes until you say so.

---

## The table

| Part | Section | Lines in the engine | On for everybody? | What it costs normal Doom | Needed by RS_Avatar, netplay or normal mods? | Verdict |
|---|---|---|---|---|---|---|
| Boxing kit | §1 | 4,726 | No. Nothing calls it | One look at eight empty slots every tic | No | **CUT?** |
| Land renderer (Two Suns) | §2 | 1,740 | No. Only if a map brings its own land file | One name check per sky | No | MOVE OUT |
| Car and bike physics | §3 | 2,270, plus a 4.8 MB library | No. Only if a script hands it something | One check per drawn thing | No | MOVE OUT |
| Eternity support (Heartland) | §4 | 3,900, plus 11,371 lines of monster and item data | No. Only if the mod is an Eternity mod | One check per mod file at load | It lets a whole family of mods run | KEEP, or MOVE OUT if you do not care about Eternity mods |
| Selaco pieces | §5 | 3,942 in their own files, plus bits in 111 files | **Partly** | See §5 | A few parts, yes | Sort it piece by piece |
| Selaco lightmaps | §6 | Spread over 22 files | No. Only if a map carries them | Not traced here; report 12 | No | MOVE OUT |

---

## 1. The boxing kit

| File | Lines | Who calls it |
|---|---|---|
| `src/playsim/p_floorregion.cpp`, `.h` | 1,455 | Only `rs_boutring.zs:223-257` |
| `src/playsim/p_beamoutline.cpp`, `.h` | 1,328 | Nobody |
| `wadsrc/static/zscript/rs_bout.zs` | 982 | Nobody |
| `wadsrc/static/zscript/rs_boutring.zs` | 614 | Only `rs_bout.zs` |
| `wadsrc/static/zscript/rs_chasebrain.zs` | 347 | Nobody |

It stages a fight inside a marked ring: find the floor, draw a glowing outline, freeze the world outside, and give a
monster a brain that dodges. The engine's own file list calls both halves "INERT" (`wadsrc/static/zscript.txt:58-77`).

**Two pieces of evidence:** no call in the engine's scripts, RS_Avatar, RS_Radiance or RS_Ballistics
(`data/functions.tsv`); and nothing registers its handler, which its own comment also says.

**Take care when cutting:** the pieces hold on to each other. `actor.zs` declares a field of the dodge brain's type, and
`rs_boutring.zs` will not compile without the floor code. They go together in one change, or the engine's own pack fails
to load. Every place outside the kit's own files that names it:

| Place | What |
|---|---|
| `src/p_tick.cpp:1080`, `src/p_setup.cpp:370` | the outline's step each tic, and its clean-up |
| `src/g_levellocals.h:51`, `:3460-3467` | the outline's eight slots, kept in every level |
| `src/scripting/vmthunks.cpp:7293-7579`, `:10902-11007`, `src/scripting/thingdef_data.cpp:864-866` | the script calls for both halves |
| `src/playsim/actor.h:1086-1090`, `:2952-2960`, `src/playsim/p_mobj.cpp:217`, `:478`, `src/scripting/vmthunks_actors.cpp:2928` | the brain's field on **every actor**. It is written into savegames |
| `src/playsim/p_enemy.cpp:2588-2706`, `:2891-2894` | the question `A_Chase` asks the brain |
| `src/CMakeLists.txt:966`, `:1066`, `wadsrc/static/zscript.txt:58-77` | the build list and the script list |
| `wadsrc/static/zscript/doombase.zs`, `constants.zs`, `actors/actor.zs:587-604` | declarations |

So it is about 5,300 lines, not 4,726. An old savegame still loads: a missing field is skipped.

**What would then have no user left in the engine's own scripts:** declared blows (`StrikeIntent`; only the dodge brain asks for them) and slow motion
(`Level.SetTimeScale`; only the fight calls it). They work and other mods may want them, so they are not part of this cut. Report 15.

## 2. The land renderer

Draws land out to the horizon where the sky would be. `hw_terrain.cpp`, `hw_terraincore.cpp`, their headers and
`shaders/glsl/terrain.fp`. It looks for a file called `terrain/<map>.hf` and stops at once if there is none
(`src/common/rendering/hwrenderer/data/hw_terrain.cpp:271-273`). Its hooks are in `hw_skyportal.cpp:54-101` and `:213`, plus one drawing
program that is built for everybody when the Vulkan renderer starts (`src/common/rendering/vulkan/shaders/vk_shader.cpp:296-305`), its slot in the
list of effects (`src/common/rendering/hwrenderer/data/hw_shaderpatcher.cpp:367`), and its clean-up (`vk_renderdevice.cpp:506`).

The repo also carries the demo itself: `games/twosuns` (50 MB) and `tools/twosuns` (6 MB). Those are not engine.

## 3. Car and bike physics

`src/rslw/` and `libraries/JoltPhysics`. Two separate worlds:

- **Wrecks, drawn only.** Steps when a frame is drawn and never touches the game (`src/rslw/rslw_physics.cpp:364-372`).
  LOCAL. With nothing handed to it, it returns at once.
- **Bikes, part of the game.** Script steps it once a tic and reads it back (`src/rslw/rslw_simphys.h`). SYNCED by design:
  the library is built to give the same answer on every machine (`libraries/JoltPhysics/CMakeLists.txt:17`). It is not
  saved with the game, so a load or a resync empties it and the script must rebuild it (`src/p_setup.cpp:654`).

Hooks outside its own folder: `src/p_setup.cpp:654`, `hw_entrypoint.cpp`, `hw_sprites.cpp:1215`, `models.cpp:1959`, one field in `actor.zs:414`, and two script
files, `rslw_physics.zs` and `rslw_simphys.zs`.

**Worth thinking about before cutting:** this is the only real physics library in the engine. The charter's not-now list
has "a physics engine or destructible environments", which argues for taking it out.

## 4. Eternity support

`edf_load.cpp`, `edf_translate.cpp`, `eternity.cpp`, `emapinfo.cpp` (3,401 lines) and `rs_ee_pointers.zs` (499), plus marks
in `p_map.cpp`, `portal.cpp` and `p_trace.cpp`. It only acts when a loaded mod is an Eternity mod
(`src/gamedata/edf_load.cpp:174-189`) or a map says it is one (`src/maploader/udmf.cpp:1185`).

This one is different from the others. It is not for one game's own idea; it lets REMA open a kind of Doom mod that
stock UZDoom 5 has no reader for. The marks in `p_map.cpp`, `portal.cpp` and `p_trace.cpp` touch movement and shooting, so report 16
checks whether they change anything for a normal map.

## 5. The Selaco pieces

Files of its own:

| File | Lines | What it is | On by default? |
|---|---|---|---|
| `src/playsim/p_pooledparticles.*` | 2,553 | A second particle system, driven by script | Stepped every tic (`src/p_tick.cpp:1110`), empty for most maps |
| `src/playsim/rs_twohand.*` | 416 | Two-handed guns | Report 03 |
| `src/rendering/hwrenderer/scene/rs_handcam.cpp` | 395 | A gun scope with its own camera | Only when asked |
| `src/sound/rs_vrsound.cpp` | 174 | Sound heard from your head, gun sounds from your hands | **Yes, for everyone in VR** (`:49`) |
| `src/rs_perf.cpp` | 164 | A frame-time readout | No (`:47`) |
| `src/playsim/rs_haptics.cpp` | 126 | Controller buzz patterns | Only when asked |
| `src/playsim/rs_headcrouch.cpp` | 85 | Crouch by ducking your head | Report 01 |
| `src/selaco_compat.cpp` | 29 | Two settings and two refused file calls | They exist and do nothing |

Changes inside shared files that everyone gets:

| Change | Where |
|---|---|
| Caps Lock, Shift, Ctrl and Alt now reach menus as keys | `src/common/engine/d_gui.h:76-103`, `src/common/platform/win32/i_input.cpp:219` |
| Bumping a wall goes through a script call | `src/playsim/p_map.cpp:4653` |
| Save, load-error, statistics and skill events for scripts | `src/events.cpp:1223-1300` |

**Do not cut these as one lump.** The VR sound is a real improvement for every player. The rest needs sorting one by one,
which is report 15's job.

**The script speed-up is switched off for Selaco by name** because it crashes there (`src/d_main.cpp:4626-4646`). The
comment says the cause was never found. That is a hole in the engine, not in the game: any mod could hit it.

**More one-game code turned up in the other reports**, all working, all MOVE OUT there:

| Part | Lines | Made for | Report |
|---|---|---|---|
| `src/r_data/vr_handpose.*`, `vr_handpose_math.h` | 1,778 | Selaco's VR pack | 03 |
| `RSTwoHand` | 455 | Selaco's VR pack | 03 |
| `RSHaptics` | 213 | Selaco's VR pack | 04 |
| `HandClimbStep` | about 70 | ZelDOOM | 04 |
| The chair hook in the seated pose | about 45 | Lucky & Wild | 02 |

## 6. Selaco lightmaps

Marked `[LMV6]`, in 22 files, most of the code in `src/p_openmap.cpp`, `src/playsim/a_lightgroup.cpp` and
`src/maploader/maploader.cpp`. Only maps carrying that format use it. Report 12 covers what the renderer pays.

---

## What looks wrong

### An inherited bug: three sound commands get garbage

`A_SoundPitch`, `A_SoundVolume` and `A_StartSoundIfNotSame`. With the script speed-up on, which is the default
(`src/common/scripting/vm/vmframe.cpp:47`), they read the wrong values. With it off they are right.

- Stock declares them as plain native calls (UZDoom `wadsrc/static/zscript/actors/actor.zs:1307-1309`). **DoomXR** turned them
  into `action` calls (its `actor.zs:1195-1197`), and REMA has the same lines (`wadsrc/static/zscript/actors/actor.zs:2549`, `:2553`, `:2554`).
- An `action` call hands over two extra hidden values, right after the first one (`src/common/scripting/backend/codegen.cpp:10497-10511`). The speed-up
  passes every value on to the routine, hidden ones too (`src/common/scripting/jit/jit_call.cpp:411-440`). The routines behind these three
  were not changed to accept them (`src/scripting/vmthunks_actors.cpp:162`, `:181`, `:264-270`).
- `A_ChangeModel` shows the right shape: its routine takes the hidden values
  (`src/playsim/p_actionfunctions.cpp:7703-7706`). A small matching script compared 989 calls of this kind
  with their scripts, by the number and kind of values only; 13 more could not be matched up. These three were the only harmful ones found that stock
  UZDoom does not have.

| Command | What it really reads | What you would notice |
|---|---|---|
| `A_SoundVolume`, `A_SoundPitch` | A memory address as the channel. On Windows the volume or pitch is garbage too | Nothing changes. RS_Ballistics uses it twice: a hot spot's sizzle does not fade as it cools (`rs_ballistics/zscript/rsb/hotspot.zs:228`) and the flamethrower's roar does not drop when it sputters (`flamer.zs:522`) |
| `A_StartSoundIfNotSame` | A memory address as the sound's number | The sound does not play. The engine uses it itself: the thud after a hard landing, in every mod (`actor.zs:3471`) |
| Same, called straight from a monster's or a gun's state | Two memory addresses as sound numbers | It can **crash**: both are looked up and the answer is used without checking it (`src/sound/s_advsound.cpp:1640-1658`, `src/common/audio/sound/s_soundinternal.h:413-417`) |

A fix for the first two was written on 2026-12-03 and never applied here. It is in the RS_GeForce2 repo, not this one
(`gforce2/notes/ENGINE_PATCH_soundjit_action_natives.patch`), with a note that the calls were measured wrong with the speed-up on and right with it
off. Not re-run, and it does not cover `A_StartSoundIfNotSame`.

It does not explain the Selaco crash: `A_SpawnProjectile` is not declared that way (`actor.zs:2564`).

### The same kind of fault in stock: six calls that move a model's bones

`SetBoneRotation`, `SetBoneTranslation`, `SetBoneScaling` and their three "Named" twins. The routine expects one more number than the script hands
over (`src/playsim/p_actionfunctions.cpp:6194`, `:6214`, `:6268`, `:6288`, `:6340`, `:6360`; scripts at `actor.zs:3017-3018`, `:3040-3041`, `:3053-3054`). With the speed-up on
that number is whatever was lying there, and it sets the time the movement starts from. UZDoom 5.0.0 has the same lines. No script in RS_Avatar,
RS_Radiance or RS_Ballistics calls them directly. Stock's `Haptics.RumbleDirect` has a fault of the same kind, one value short
(`wadsrc/static/zscript/actors/shared/haptics.zs:19`, `src/common/engine/m_haptics.cpp:732-739`). Nothing in the engine's scripts or those three mods calls it.

## Not settled

| Question | What would settle it |
|---|---|
| Was a fix for the sound commands really written and measured? | The file it is in. A search of the engine repo did not find it |
| What the script speed-up gets wrong for Selaco | Finding the one badly compiled function, on the Linux rig |
| Whether the Eternity changes alter normal maps | Report 16 |
