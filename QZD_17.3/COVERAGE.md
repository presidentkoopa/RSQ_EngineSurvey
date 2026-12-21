# Coverage map: what this teardown covers, and what it does not

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom`. `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`, so every GZDoom 4.14.2 mod feature is in scope, not only the VR layer.

**The Quest build has a second source tree.** The engine repo does not hold the Quest's native
OpenXR layer (controller input, hand poses, haptics, the launcher). That code is in the wrapper
repo `github.com/emawind84/QuestZDoom`. Its tag `qzd17.3` (commit `acb37cd3`) pins the engine
submodule at `9afc7509`, which is engine tag `qzd17.3`, so the two match exactly. Reports from
13 on cite it with a `QuestZDoom:` prefix. The October reports (00 to 11) were written without
it and say the Quest layer is "absent from this repository"; report 27 corrects them.

**What this file is.** One row per engine area. Each row says whether a mod author can answer
questions about that area from this folder today.

- **covered**: a report gives the full surface, cited. The row names the file and section.
- **partly**: reports use pieces of the area for a mechanic, but nobody listed the whole surface.
- **missing**: nothing useful here. The answer has to come from the engine source.

**How the status was decided (2026-12-08).** Every report's section headings were read, and the
reports were searched for each area's key names. Report 12 was read in full. The "Evidence"
column gives the search result. A name that appears in a mechanic design is not coverage: an
area is only **covered** when a report sets out to list it. The engine counts in the "Size"
column are greps at the tag. They are there to size the work, not as claims about the API.

**Read this first:** the teardown was written in October to answer twelve gameplay questions
(hands, melee, vehicles, mechs, flight, grapples, grab, shields, bows, movement, time, HUD
layers). It is reliable on those. It is not yet a full engine reference. Only one area below is
fully covered.

---

## The map

| # | Area | Status | Where it is covered now | What is missing | Report to write |
|---|---|---|---|---|---|
| 1 | Actors: flags, properties, states, thinkers, iterators, tracers | **covered** | `13_ACTORS` (every actor flag and property, every `Actor` field and method, the lifecycle, states, thinkers and stat numbers, iterators, tracing, spawning, hard limits). Checked: `verification/13_corrections.log`. | Device checks only: see its "Not settled" section. | done |
| 2 | ZScript language and VM limits | **covered** | `14_ZSCRIPT_LANGUAGE` (version ceiling and gates, types, structs, arrays and maps, function pointers, scopes, keywords, VM limits, every declaration in `base.zs`, DECORATE and ACS bridges). Checked: `verification/14_corrections.log`. | Items that need a compile or a device: see its "Not settled" section. | done |
| 3 | Events: every hook, netevents, ordering | **covered** | `15_EVENTS` (all 40 handler virtuals with call sites, registration, ordering, net events, Quest controller key events). Checked: `verification/15_corrections.log`. | Nine questions need a device; they are in its "Not settled" section. | done |
| 4 | Rendering a mod can drive | **covered** | `16_RENDERING_WORLD` (the Quest backend, sprites, TEXTURES, ANIMDEFS, GLDEFS world blocks, dynamic lights, sector colour and fog, skies, portals, script-driven texture changes) with `12_MODEL_LOOKS` for models. Checked: `verification/16_corrections.log`. | Device checks only: see its "Not settled" section. | done |
| 5 | Particles and visual effects | **covered** | `17_PARTICLES_FX` (particles, `FSpawnParticleParams`, VisualThinker, built-in effects, DECALDEF and decals, screen effects in VR, effect budgets on Quest). Checked: `verification/17_corrections.log`. | Device checks only: see its "Not settled" section. | done |
| 6 | Sound and music | **covered** | `18_SOUND_MUSIC` (SNDINFO, SNDSEQ, reverbs, every script sound function, channels and flags, the listener in VR, music, and what the Quest OpenAL and ZMusic builds contain). Checked: `verification/18_corrections.log`. | Listening checks on a device: see its "Not settled" section. Two HACK entries are code reading only. | done |
| 7 | HUD and UI | **covered** | `19_HUD_UI` (where 2D lands in the headset, `Screen`, status bars and SBARINFO, the alt HUD, messages, crosshair, fonts, canvases as in-world HUD, MENUDEF and ZScript menus, menu input on Quest, VR presentation of every screen) with `11_HUD_MODELS` for psprite layers. Checked: `verification/19_corrections.log`. | Device checks only: see its "Not settled" section. Canvas-as-wrist-panel is unverified on Quest. | done |
| 8 | Maps and level features | **covered** | `20_MAPS_LEVELS` (UDMF keys, all 262 line special names, the map data and `Level` script API, 3D floors, slopes, polyobjects, portals, ACS and its 122 function ids, MAPINFO, TERRAIN, level post-processing). Checked: `verification/20_corrections.log`. | Three code-reading-only items (the runtime post-processor side door, runtime mirrors, map markers) and headset checks: see its "Not settled" section. | done |
| 9 | Input | **covered** | `21_INPUT` (the ticcmd and every button bit, KEYCONF, binds, input events, and the Quest controller traced control by control to the key or ticcmd field it becomes). Checked: `verification/21_corrections.log`. | One device confirmation (first-launch binds) and cinema mode on device: see its "Not settled" section. | done |
| 10 | Netplay and sync rules for mods | **covered** | `22_NETPLAY_SYNC` (the lockstep model, every `DEM_` command, what is machine-local, RNG rules, net events, and the VR pose traced through both source trees and through prediction). Checked: `verification/22_corrections.log`. | A two-machine test of the VR findings, and one uncompiled example: see its "Not settled" section. | done |
| 11 | Save games | **covered** | `23_SAVEGAMES` (the save format, what serializes by type, load hooks, what a mod update does to old saves, VR state, save and config paths on Quest). Checked: `verification/23_corrections.log`. | Device checks only: see its "Not settled" section. | done |
| 12 | CVars | **covered** | `24_CVARS` (CVARINFO, flags, the script API and its write rule, netplay, all 59 `vr_` cvars with their Quest readers, config and command line on Quest). Checked: `verification/24_corrections.log`. | Device checks only: see its "Not settled" section. The two bundled mods' own lumps were not read. | done |
| 13 | Performance on Quest standalone | **covered** | `25_QUEST_COST` (the Quest frame and tic pacing, a cost table per primitive, default caps, build settings that decide cost, what doubles in VR, budgeting rules, and how to measure on the headset). Checked: `verification/25_corrections.log`. | All figures are from the code; every row needs a headset measurement, and the report gives the test for each. | done |
| 14 | Physics and movement | **covered** | `26_PHYSICS` (the per-tic order for actors and the player, horizontal and vertical movement, speed caps, friction, gravity, collision rules and flags, forces and knockback, interpolation, and how a VR player moves differently). Checked: `verification/26_corrections.log`. | Device checks only: see its "Not settled" section. | done |
| 15 | The VR layer | **covered** | `27_VR_LAYER` (both builds file by file, the Quest frame path, every script-visible VR field with its writers, coordinate conventions and meaning in each game state, every playsim VR branch, two-hand stabilisation, haptics end to end, the view, HUD and menus in VR) plus `_BASELINE_FACTS.md`. Checked: `verification/27_corrections.log`. | Device checks only: see its "Not settled" section. Its corrections list for the October reports is applied separately. | done |
| 16 | Inventory, weapons, player classes, damage, morphing | **covered** | `28_GAMEPLAY_CLASSES` (inventory, every item family, the weapon state machine and the two-hand system traced line by line, the player, the full `DamageMobj` order, morphing, monster AI surface). Checked: `verification/28_corrections.log`. | Device checks only: see its "Not settled" section. Monster AI behaviour is listed, not traced. | done |
| 17 | Text lumps and content definitions | **covered** | `29_LUMPS` (the master list of every lump and folder name the engine looks for, archive formats and namespaces, `filter/`, load order end to end, LANGUAGE, DECORATE, DEHACKED, how mods load on Quest, a packaging checklist and start-up messages). Checked: `verification/29_corrections.log`. | Device checks only: see its "Not settled" section. | done |
| 18 | Game flow: intermissions, cutscenes, services, bots | **covered** | `30_GAME_FLOW` (the game state machine, start-up to first map, level transitions, hubs, death and game end, intermissions and screen jobs, cutscenes and movies, how each screen looks on Quest, services and soft dependencies, bots, pausing). Checked: `verification/30_corrections.log`. | Device checks only: see its "Not settled" section. | done |
| 19 | Model looks | **covered** | `12_MODEL_LOOKS` (30 capabilities, §0-§19). Its five device checks in §19 are still open. | Nothing in the source reading. The citation check (step 3) has not been run on it yet. | none |

**Count:** 19 covered, 0 partly, 0 missing.

---

## Evidence for each row

Searches were run over `surveys/*.md`. "Deep dive" means `VR_MELEE_ON_QUESTZDOOM_2026-10-24.md`.

| Area | Search | Result |
|---|---|---|
| 1 | `ThinkerIterator` | `01` once, `10` nine times, deep dive seven. Used, never listed. |
| 1 | `BlockThingsIterator` | `01`, `05`, `06`, `07`, `08`, `10`, deep dive. Used in designs. |
| 1 | `ActorIterator` | Deep dive only. |
| 2 | `Map<`, `Dictionary`, `Function<` | No hits in any report. |
| 2 | `clearscope` | `12` once, deep dive four times. |
| 3 | `WorldLoaded`, `NewGame` | No hits. |
| 3 | `InputProcess`, `UiProcess` | Deep dive only. |
| 3 | `CheckReplacement` | `01` twice. |
| 4 | `skybox`, `SkyViewpoint` | No hits. |
| 4 | `fog` | `12` twice. |
| 4 | `brightmap` | `12` only. |
| 5 | `A_SprayDecal`, `DECALDEF` | `12` once, as a wall. |
| 6 | `SNDINFO` | No hits. |
| 6 | `S_ChangeMusic`, `S_StartSound` | `10` three times, deep dive three. |
| 7 | `SBARINFO`, `Screen.Draw`, `OptionMenu`, `ListMenu` | No hits. |
| 7 | `MENUDEF` | `03` twice, deep dive once. |
| 8 | `ACS`, `TERRAIN` | No hits. |
| 8 | `UDMF` | `06` once. |
| 8 | `MAPINFO` | `02`, `06`, `09`, once each. |
| 9 | `KEYCONF` | Deep dive once. |
| 10 | `SendNetworkEvent`, `NetworkProcess` | `10` three times, deep dive eight. |
| 11 | `Serialize`, `savegame` | `10` six times, deep dive four. |
| 12 | `CVARINFO` | Deep dive twice. |
| 13 | `Quest cost`, `standalone` | `12` only. |
| 17 | `LANGUAGE`, `StringTable` | No hits. |
| 18 | `Service`, `Intermission`, `ScreenJob` | No hits. |

---

## Where each report starts in the engine

Start points, not limits. Sizes are line counts or grep counts at the tag.

| Area | Start here | Size |
|---|---|---|
| 1 Actors | `wadsrc/static/zscript/actors/actor.zs` (1537 lines, 591 lines with `native`), `src/scripting/thingdef_data.cpp` (flag table), `src/scripting/thingdef_properties.cpp`, `src/playsim/` | About 345 flag entries and 86 property handlers by grep. 1332 `DEFINE_ACTION_FUNCTION` lines in `src/`. |
| 2 ZScript | `src/common/scripting/frontend/zcc_compile.cpp` (3646), `src/common/scripting/core/types.h`, `wadsrc/static/zscript/engine/base.zs`, `dynarrays.zs`, `maps.zs`, `dictionary.zs` | Version check at `src/common/scripting/frontend/zcc_parser.cpp:469`. 281 `.zs` files, 86,387 lines shipped. |
| 3 Events | `wadsrc/static/zscript/events.zs` (229; `StaticEventHandler` at `:147`, `EventHandler` at `:222`), `src/events.cpp` (2456), `src/events.h` | 41 `virtual` lines in `events.zs`. |
| 4 Rendering | `src/r_data/gldefs.cpp`, `src/rendering/hwrenderer/scene/`, `src/common/rendering/`, `wadsrc/static/shaders/` | 29 files in `shaders/glsl`. |
| 5 Effects | `wadsrc/static/zscript/visualthinker.zs` (89), `wadsrc/static/zscript/doombase.zs` (`SpawnVisualThinker` at `:561`), `src/gamedata/decallib.cpp` (1188) | VisualThinker is in this build. |
| 6 Sound | `src/sound/s_advsound.cpp` (1900), `src/sound/s_doomsound.cpp` (1439), `src/common/audio/`, `wadsrc/static/sndinfo.txt`, `sndseq.txt`, `reverbs.txt` | |
| 7 HUD and UI | `wadsrc/static/zscript/ui/` (`menu`, `statusbar`, `statscreen`), `src/g_statusbar/sbarinfo.cpp` (1653), `src/common/menu/menudef.cpp` (1718), `wadsrc/static/menudef.txt` | |
| 8 Maps | `src/maploader/udmf.cpp` (2678), `src/playsim/p_lnspec.cpp` (4027), `src/playsim/p_acs.cpp` (10937), `src/gamedata/g_mapinfo.cpp` (2778), `src/gamedata/p_terrain.cpp` (752), `wadsrc/static/zscript/mapdata.zs` (685) | 237 `FUNC(` line specials by grep. About 122 ACS function ids. |
| 9 Input | `src/gamedata/keysections.cpp`, `src/common/console/c_bind.cpp`, `src/d_event.h`, `src/d_protocol.h`, `wadsrc/static/zscript/engine/inputevents.zs` | |
| 10 Netplay | `src/d_net.cpp` (3152), `src/events.cpp`, scope rules in `src/common/scripting/` | |
| 11 Saves | `src/p_saveg.cpp` (1151), `src/serializer_doom.cpp` (663), `src/common/engine/serializer.cpp` (1819) | |
| 12 CVars | `src/common/console/c_cvars.cpp` (2166), `src/gameconfigfile.cpp` (1106) | About 953 CVAR macro lines in `src/`. |
| 13 Quest cost | Every report's cost lines, plus `mobile/` and `src/common/rendering/gles/` | Source reading only. No device was measured. |
| 14 Physics | `src/playsim/p_mobj.cpp`, `p_map.cpp`, `p_user.cpp` (1958), `wadsrc/static/zscript/actors/player/player.zs` | |
| 15 VR layer | `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp`, `hw_openxrdevice.cpp`, `src/rendering/gl/stereo3d/gl_openvr.cpp`, `src/QzDoom/VrCommon.h` (52), `src/QzDoom/qzdoom_common.cpp` | 59 distinct `vr_` names in CVAR macros (definitions and externs together). |
| 16 Gameplay classes | `wadsrc/static/zscript/actors/inventory/`, `actors/player/`, `src/playsim/p_interaction.cpp`, `wadsrc/static/lockdefs.txt` | |
| 17 Lumps | `wadsrc/static/` top-level `.txt` lumps, `src/gamedata/`, `src/common/filesystem/` | |
| 18 Game flow | `wadsrc/static/zscript/engine/screenjob.zs`, `service.zs` (155), `wadsrc/static/zscript/ui/intermission.zs`, `src/g_level.cpp` | |

---

## Rules for the reports that fill these rows

Same rules as the rest of the folder (`surveys/_BASELINE_FACTS.md` §6), plus what report 12 added:

1. A go/no-go table at the top, labelled EXISTS / BUILDABLE / HACK / WALL.
2. The full surface of the area: every native function, property and lump keyword, each with
   its `path:line` at the tag.
3. A minimal working example for each feature.
4. The Quest standalone cost, and whether it was read from code or measured.
5. A clear line where stock QZD stops, naming the missing piece ("needs REMA").
6. No guessing. If the source does not settle a question, the report says "not settled" and
   what would settle it.
7. Engine source is cited and described, never quoted at length.

A row turns **covered** when its report is committed. Each report then gets a second pass by
someone who did not write it: 20 random citations opened at the tag, with fixes logged in
`verification/<NN>_corrections.log`.

## Known issues in the existing files, found while mapping

- `_BASELINE_FACTS.md` §4 and §5 are out of date (see row 15).
- `README.md` says "Eleven reports". There are twelve, plus the melee deep dive.
- Every report has now had the 20-citation second pass. The 16 older ones (00 to 12, 99, the melee
  deep dive and the baseline facts) were checked on 2026-12-21: `verification/OLDER_corrections.log`.
  Only line numbers were wrong; they are fixed.
