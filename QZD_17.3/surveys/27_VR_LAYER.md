# 27 — The VR layer, end to end (Quest standalone first, PC second)

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Unprefixed `path:line` is repo-relative in that repo at that tag.

**The Quest native layer:** paths with the prefix `QuestZDoom:` are in the wrapper repo
`github.com/emawind84/QuestZDoom` at its tag `qzd17.3`, whose engine submodule is pinned to engine tag
`qzd17.3`. The first citation in a section gives the full path
(`QuestZDoom:Projects/Android/jni/QzDoom/<file>:<line>`); after that `QuestZDoom:<file>:<line>` means
the same folder. These are the files `mobile/Android_src.mk:558-562` names as `../../QzDoom/*`.

**The question:** what exactly is the VR layer on stock QZD 17.3, on Quest and on PC, end to end, and
what of it can a mod read, drive or rely on?

**How to read this.** Labels: **EXISTS** (shipped, works as is), **BUILDABLE** (works with mod code),
**HACK** (works through a side door with a cost), **WALL** (needs an engine change; the missing piece is
named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour
claims say "by code reading" where the code path is long enough that a device check is worth doing.

**This report replaces the VR parts of the October files.** `_BASELINE_FACTS.md`, `00_CAPABILITIES.md`
§0-§1, §5, §7, `01_MELEE.md` and `99_OVERLOOKED.md` §1a were written without the wrapper source. Where
they differ from this file, this file is the one traced through both trees. The last section lists
every correction.

Links instead of repeats: controller buttons and the ticcmd are in `21_INPUT` §9; the netgame analysis
is in `22_NETPLAY_SYNC` §7-§8; what a load does is in `23_SAVEGAMES` §9; the table of all 59 `vr_`
cvars is in `24_CVARS` §10; post-process and model rendering are in `12_MODEL_LOOKS` §12 and §10; hook
order is in `15_EVENTS` §4. `19_HUD_UI` is not written yet.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Read both hand poses (position, yaw, pitch, roll) in map space | EXISTS, local player only, single player only for play code | S | §4, §5 |
| 2 | Read the head position in map space | BUILDABLE (`HmdPosition` is metres in tracking space; convert, or use the pawn and view height) | S | §5.4 |
| 3 | Hand or head velocity | **WALL** as a field (the wrapper fetches controller velocity and drops it); BUILDABLE by differencing per tic | S | §5.6 |
| 4 | Know "is this player in VR" | EXISTS (`PlayInVR`), false for every remote player | S | §4.3 |
| 5 | Know "is the player two-handing the weapon right now" | EXISTS (`WeaponState & WF_TWOHANDSTABILIZED`) | S | §7 |
| 6 | Fire along the controller (hitscan, projectile, rail, melee) | EXISTS, automatic for a player pawn | S | §6 |
| 7 | A second weapon in the off hand | EXISTS (`+WEAPON.OFFHANDWEAPON`, `PSP_OFFHANDWEAPON`) | S | §7 |
| 8 | Stop the engine's two-hand latch from muting the off hand | **WALL** from script (player cvar `vr_two_handed_weapons`) | — | §7 |
| 9 | Snap the VR camera to a new yaw from script | EXISTS (`Angle = x; player.resetDoomYaw = true`) | S | §9.2 |
| 10 | Smooth-turn the VR camera from script | HACK (repeat #9 each tic; 35 steps a second) | S | §9.2 |
| 11 | Pitch or roll the VR camera from script | **WALL** on both builds outside cinema mode | — | §9.3 |
| 12 | Move the VR camera (view height, `ViewPos`, camera on another actor) | EXISTS for position; orientation stays with the headset | S | §9.4-§9.6 |
| 13 | Zoom / FOV change in the headset | **WALL** (projection comes from the runtime) | — | §9.7 |
| 14 | Camera shake from `A_Quake` | Off by default (`r_quakeintensity` 0); position shake only if the player raises it | — | §9.8 |
| 15 | Per-hand rumble from script, discrete pulse | HACK (`LineAttack` with `LAF_NOINTERACT`, or `SpawnPlayerMissile`) | S | §8.4 |
| 16 | Per-hand rumble from script, shaped | HACK (`A_QuakeEx`; noisy, per frame) | S | §8.4 |
| 17 | Both-hands rumble from script | HACK (`player.bonuscount`; no pickup flash unless the player raised `pickup_fade_scalar`, default 0) | S | §8.4 |
| 18 | A direct "vibrate(hand, ms, strength)" call | **WALL** | — | §8 |
| 19 | Named events to an external haptics app (vest) | HACK: only the engine's fixed names, through the same triggers | S | §8.3 |
| 20 | HUD / `RenderOverlay` / status bar in the headset | EXISTS: one head-locked quad; the player sets its size and distance | S | §10 |
| 21 | Full-view fade or tint in the headset | EXISTS (`Screen.Dim` and the screen blend fill the whole eye) | S | §10.3 |
| 22 | World-locked or hand-locked 2D | **WALL** for `Screen` drawing; BUILDABLE with actors or psprites | — | §10 |
| 23 | Stock crosshair in VR | Not drawn (returns early); the stock Quest install loads a laser-sight mod instead | — | §10.4 |
| 24 | Menus in VR | EXISTS: a fixed quad 4 m away, the game view is flattened onto it | S | §10.2 |
| 25 | Hand poses that stay valid across a save | No: one tic of body-centred fallback after every save with a picture (code reading) | — | §4.4 |
| 26 | Hand poses for other players in a netgame | **WALL** (never sent, never written); see `22_NETPLAY_SYNC` §7 | — | §14 |

---

## 1. Twelve facts that shape everything

1. **Two source trees make the Quest build.** The engine repo builds `libqzdoom.so` from
   `mobile/Android_src.mk`; that makefile pulls five wrapper files in by relative path
   (`mobile/Android_src.mk:557-565`). Those files own OpenXR: the session, the frame, the poses, the
   controller buttons and the haptics. They are not in the engine repo. §2.
2. **The script-visible VR fields are written by the renderer, once per rendered frame, for one pawn
   only:** the pawn of `r_viewpoint.camera`'s player
   (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:434-446`,
   `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:551`, `:570`). No play code writes them.
   The search `grep -rn "AttackDir *=\|OverrideAttackPosDir *=\|PlayInVR *=\|HmdPosition *=" src` finds
   only `hw_vrmodes.cpp:437-445` and the default at `src/playsim/d_player.h:502`.
3. **Every frame the base class first writes a non-VR fallback, then the VR class overwrites it, and
   only when a level is running with no menu.** `OpenXRDeviceMode::SetUp` calls `super::SetUp()` first
   (`hw_openxrdevice.cpp:523`), which sets both hands to the pawn's body (`hw_vrmodes.cpp:441-444`);
   the live poses are written inside `if (gamestate == GS_LEVEL && menuactive == MENU_Off)`
   (`hw_openxrdevice.cpp:568-610`). With a menu open the fields hold the fallback. §4.4.
4. **The fields are not in tracking space and not in metres** (except `HmdPosition`). `AttackPos` and
   `OffhandPos` are absolute map coordinates built from the pawn position
   (`hw_openxrdevice.cpp:593-596`, `:606-609`). Horizontal scale is `vr_vunits_per_meter` (34) per
   metre; vertical is 34 divided by `pixelstretch` (1.2 by default). §5.
5. **Angles use a shifted convention.** `AttackAngle` is the Doom yaw of the barrel **minus 90**, and
   `AttackPitch` is the Doom pitch **negated** (`hw_openxrdevice.cpp:587-590`). Stock code adds 90 and
   negates before use (`src/playsim/p_map.cpp:6175`,
   `wadsrc/static/zscript/actors/heretic/weaponmace.zs:77-78`). §5.3.
6. **The pose is the OpenXR aim pose, with a pitch offset.** The wrapper locates `aimSpace`, not the
   grip space (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:441`; bound to
   `/user/hand/*/input/aim/pose` at `:239-240`, `:326-327`), and tilts the orientation by
   `vr_weaponRotate` (default -30) before taking angles
   (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:158-160`). No smoothing or filtering is
   applied anywhere on the Quest path. §5.
7. **The headset drives the view directly and the pawn indirectly.** Each frame the HMD yaw change is
   added to the render yaw `doomYaw` (`hw_openxrdevice.cpp:739`) and also queued into the next ticcmd
   (`:715`, `src/g_game.cpp:983-991`, `:875`). Pitch and roll of the rendered view are overwritten from
   the HMD each frame (`hw_openxrdevice.cpp:740-741`). The pawn's `Angle` and `Pitch` follow one tic
   later through `cmd.yaw` and `cmd.pitch`. §3, §9.
8. **`player.resetDoomYaw` is the one script handle on the VR camera.** It is a writable field
   (`wadsrc/static/zscript/actors/player/player.zs:3060`); when set, the next frames re-read the render
   yaw from the camera actor's `Angle` (`hw_openxrdevice.cpp:554-566`). §9.2.
9. **Room-scale walking moves the pawn from the renderer.** Each frame the HMD's horizontal movement is
   pushed through `P_XYMovement` on the pawn (`hw_openxrdevice.cpp:666-687`), between tics, even while
   the game is paused (the block is gated on game state and menu only, `:568`). §3.4.
10. **Haptics have no script binding, but five engine call sites can be provoked.** `VRMode::Vibrate`
    and `VR_HapticEvent` are C++ only (`hw_vrmodes.h:94`, `:97`). On Quest both are real: the first
    drives the controllers through OpenXR, the second sends a named event over JNI to an external
    haptics service. On PC the second is an empty function (`src/QzDoom/qzdoom_common.cpp:65-67`). §8.
11. **In VR the 2D layer is one head-locked quad in front of the player during play, and a fixed
    world quad for menus and non-level screens** (`hw_openxrdevice.cpp:268-316`, `:541-549`;
    `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2121`, `:2150-2179`). §10.
12. **Nothing VR is synchronised or saved.** See `22_NETPLAY_SYNC` §7 and `23_SAVEGAMES` §9; §14 here
    gives the short version with the lines re-opened.

---

## 2. The two builds

### 2.1 What is compiled for Quest

The wrapper's top makefile includes the support libraries and then the engine's makefile
(`QuestZDoom:Projects/Android/jni/Android.mk:1-14`). The app modules are `qzdoom` and `openxr_loader`
(`QuestZDoom:Projects/Android/jni/Application.mk:16`). The engine side is `mobile/Android.mk:4-7`, which
includes `Android_src.mk`.

Defines for every engine file on Quest (`mobile/Android_src.mk:9`, `:15`): `__MOBILE__`, `USE_OPENXR`,
`NO_SWRENDERER`, `HAVE_GLES2`. `USE_OPENVR` is not defined in any makefile under `mobile/` (search:
`grep -n "OPENVR" mobile/*.mk`, no hits).

Include order matters for one header. Engine files include `<QzDoom/VrCommon.h>` (for example
`src/playsim/p_map.cpp:60`). The Quest include list puts the wrapper's `jni/` folder first
(`mobile/Android_src.mk:26`) and the engine's `src/` after it (`:29`), so on Quest that include
resolves to the wrapper's header `QuestZDoom:Projects/Android/jni/QzDoom/VrCommon.h`, not to
`src/QzDoom/VrCommon.h` (by reading the `-I` order; `TOP_DIR` is the wrapper's `jni/` folder,
`QuestZDoom:Projects/Android/jni/Application.mk:8`; both files exist). The two headers declare the same
eleven cvars (`QuestZDoom:VrCommon.h:8-18`; `src/QzDoom/VrCommon.h:15-25`); the wrapper's adds the
tracking globals and helper prototypes (`QuestZDoom:VrCommon.h:39-76`).

VR-related sources, file by file:

| File | Quest | PC | What it is |
|---|---|---|---|
| `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp` | yes (`mobile/Android_src.mk:494`) | yes (`src/CMakeLists.txt:1214`) | the engine's `vr_` cvar definitions (all but `vr_recoil`, which is at `src/playsim/p_actionfunctions.cpp:90`, and the Windows-only `vr_enable_quadbuffered`), `VRMode` base class, the fallback `SetUp`, `MapWeaponDir` |
| `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp` | yes (`Android_src.mk:281`) | listed (`src/CMakeLists.txt:992`) but the whole body is inside `#ifdef USE_OPENXR` (`hw_openxrdevice.cpp:32`, `:792`), so it compiles to nothing | the Quest `VRMode`: frame setup, field writers, HUD quad, hand matrix |
| `src/rendering/gl/stereo3d/gl_openvr.cpp` | **no** (not in `Android_src.mk`; search `grep -n "openvr" mobile/Android_src.mk`, no hits) | yes (`src/CMakeLists.txt:981`); the body needs `USE_OPENVR` (`gl_openvr.cpp:30`), set only by `option(ENABLE_OPENVR ... NO)` (`src/CMakeLists.txt:418-420`) | the PC SteamVR `VRMode`, with its own input and haptics |
| `src/QzDoom/qzdoom_common.cpp` | **no** (search `grep -n "qzdoom_common" mobile/Android_src.mk`, no hits) | yes (`src/CMakeLists.txt:991`) | PC definitions of the tracking globals and of `VR_HapticEvent`, `QzDoom_GetFOV`, `VR_UseScreenLayer`, `VR_GetMove` |
| `src/QzDoom/VrCommon.h` | shadowed by the wrapper's header (above) | yes | extern declarations |
| `src/common/rendering/gl/gl_stereo3d.cpp`, `gles/gles_stereo3d.cpp` | yes (`Android_src.mk:506`, `:520`) | yes | desktop stereo presenters (anaglyph, side by side); not used by `vr_mode` 15 |
| `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp` | yes (`Android_src.mk:558`) | no | OpenXR instance, session, swapchains, `TBXR_FrameSetup`, `TBXR_submitFrame`, recentre |
| `QuestZDoom:.../QzDoom_OpenXR.cpp` | yes (`:559`) | no | Quest definitions of the tracking globals, `VR_GetMove`, `VR_HapticEvent`, `QzDoom_Vibrate`, JNI entry points, command-line options |
| `QuestZDoom:.../OpenXrInput.cpp` | yes (`:560`) | no | action set, bindings, controller poses, button state, `TBXR_Vibrate`, `TBXR_ProcessHaptics` |
| `QuestZDoom:.../VrInputCommon.cpp` | yes (`:561`) | no | input globals, `rotateAboutOrigin` |
| `QuestZDoom:.../VrInputDefault.cpp` | yes (`:562`) | no | `HandleInput_Default`: hand offsets and angles, two-hand latch, snap turn, teleport, every key event |
| `QuestZDoom:.../mathlib.c`, `matrixlib.c`, `argtable3.c` | yes (`:563-565`) | no | maths and command-line parsing |

The PC build has no separate input file: the code that `VrInputDefault.cpp` holds on Quest is inside
`gl_openvr.cpp` on PC (for example the hand offsets at `gl_openvr.cpp:1733-1740` and the two-hand latch at
`:1717-1726`).

### 2.2 Which `VRMode` object runs

`vr_mode` is forced to 15 on Quest: its change callback resets any other value
(`hw_vrmodes.cpp:56-61`). `VRMode::GetVRMode(true)` then returns the OpenXR object
(`hw_vrmodes.cpp:264-267`). On PC, `vr_mode 10` returns the OpenVR object if it initialised, else mono
(`hw_vrmodes.cpp:257-261`).

**`GetVRMode(false)` always returns the mono mode** (`hw_vrmodes.cpp:223`, `:228-229`). The scene
renderer asks for `GetVRMode(mainview && toscreen)` (`src/rendering/hwrenderer/hw_entrypoint.cpp:142`),
so camera textures and the save-game picture render through the mono object, and its `SetUp` is the
base-class one that writes the non-VR fallback (§4.4).

### 2.3 Backend on Quest

The Quest video layer picks backend 0 (the `gl/` renderer, compiled with `__MOBILE__`) unless the
player has set `vid_preferbackend 2`, in which case it creates the `gles/` renderer
(`src/posix/nosdl/glvideo.cpp:120-133`). Both are compiled (`Android_src.mk:505-531`). Report
`12_MODEL_LOOKS` describes what differs between them for materials and post-processing.

### 2.4 What the stock launcher passes

The stock command line is `qzdoom -file mods/laser-sight-0.5.5-vr.pk3 -file mods/Ultimate-Cheat-Menu.zip
+logfile questzdoom.log` (`QuestZDoom:assets/commandline.txt:1`); each profile adds
`--supersampling 1.0 --msaa 1 -iwad <IWAD>` (for example `QuestZDoom:assets/profiles/commandline_Doom.txt:1`).
No `+set` of any `vr_` cvar is passed. The wrapper parses `--supersampling`, `--msaa`, `--refresh`,
`--cpu`, `--gpu` itself (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:554-558`); §11.

---

## 3. The frame on Quest

### 3.1 Threads and the loop

The Java activity starts one native thread, `AppThreadFunction`
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:252`). It initialises OpenXR, enters VR,
creates the renderer and the actions, waits for the session, and then calls `VR_DoomMain`
(`QuestZDoom:QzDoom_OpenXR.cpp:278-296`), which is the engine's `GameMain` (`src/d_main.cpp:3981-3985`).
From there the loop is GZDoom's own: run tics, then `D_Display` (order in `15_EVENTS` §4.1). **The
wrapper has no frame loop of its own.** The engine's renderer calls into the wrapper three times a
frame: setup, per-eye submit, end frame.

Frame pacing comes from `xrWaitFrame` inside `TBXR_FrameSetup`
(`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1983`). The engine's own tic wait is switched
off in VR (`src/d_net.cpp:1889-1893`). Tics still run at 35 a second; frames run at the display rate.
The relationship is the stock one: zero or more tics, then one frame.

### 3.2 One frame, in order (level running, no menu)

| Step | Where | What happens |
|---|---|---|
| 1 | `src/d_main.cpp:1063-1072` | `D_Display` calls `RenderView` when `gamestate` is a level and `gametic != 0` |
| 2 | `src/rendering/hwrenderer/hw_entrypoint.cpp:377-404` | canvases and camera textures render first. Each camera texture calls `RenderViewpoint(..., false, false)` (`:401`), which runs the **mono** `SetUp` (§2.2): fallback values are written |
| 3 | `hw_entrypoint.cpp:421`, `:117` | main view: `R_SetupFrame` computes the interpolated view position and angles from the camera actor, and runs the quake code that fires quake haptics (`src/rendering/r_utility.cpp:1061-1097`) |
| 4 | `hw_entrypoint.cpp:142-143` | `vrmode->SetUp()`, the Quest one |
| 4a | `hw_openxrdevice.cpp:523` → `hw_vrmodes.cpp:434-446` | base `SetUp`: writes `PlayInVR`, `OverrideAttackPosDir`, the two direction function pointers, the fallback hand values and `HmdPosition`. **`HmdPosition` here is the head position read during the previous frame**, because the new pose is read in step 4b |
| 4b | `hw_openxrdevice.cpp:525` → `QuestZDoom:TBXR_Common.cpp:1934-2006` | `TBXR_FrameSetup`: process app messages and OpenXR events (`:1943-1949`); **loop here while the session is not active** (`:1951-1954`); `xrWaitFrame`, `xrBeginFrame` (`:1983`, `:1992`); read the head pose (`:1998`, `:1906-1930`); read controllers and generate input (`:1999`); send haptics (`:2001`) |
| 4c | `QuestZDoom:TBXR_Common.cpp:1919-1929` → `QuestZDoom:QzDoom_OpenXR.cpp:187-208` | head pose at the predicted display time becomes `hmdPosition` (metres, tracking space), `hmdorientation` (degrees) and `positionDeltaThisFrame`; `playerYaw` follows the HMD yaw unless the screen layer is in use |
| 4d | `QuestZDoom:QzDoom_OpenXR.cpp:397-417` → `QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:430-501` | `xrSyncActions`; both aim poses located at the predicted display time (`:441`); button, trigger, grip and stick state read |
| 4e | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:121-305` | **only if `getMenuState() == 0`**: two-hand latch (`:131-142`), `weaponoffset`/`weaponangles` (`:147-176`), `offhandoffset`/`offhandangles` (`:183-195`), room-scale delta (`:212-215`), teleport arm/fire (`:230-237`), move stick (`:241-257`), snap or smooth turn into `snapTurn` (`:263-303`) |
| 4f | `QuestZDoom:VrInputDefault.cpp:308-564` | key events for every button and stick direction, through `Joy_GenerateButtonEvents`. See `21_INPUT` §9 |
| 4g | `hw_openxrdevice.cpp:541-549` | level and no menu: `screenblocks` forced to 12 for the scene render and the screen layer switched off; otherwise the screen layer is switched on |
| 4h | `hw_openxrdevice.cpp:554-566` | the `doomYaw` resync (§9.2) |
| 4i | `hw_openxrdevice.cpp:574-583` | real crouch: with `vr_crouch_use_button` off, `player->crouching = 10` and `crouchfactor` from head height |
| 4j | `hw_openxrdevice.cpp:587-609` | **the live writes of `AttackPitch/Angle/Roll/Pos` and `OffhandPitch/Angle/Roll/Pos`** |
| 4k | `hw_openxrdevice.cpp:612-652` | teleport locomotion (`vr_teleport`): a `P_LineTrace` from the off hand while armed, a `P_XYMovement` jump on release |
| 4l | `hw_openxrdevice.cpp:666-687` | room-scale: `P_XYMovement` of the pawn by the head's horizontal movement this frame |
| 4m | `hw_openxrdevice.cpp:689`, `:695-753` | `updateHmdPose`: HMD yaw delta (snap turn included) into `G_AddViewAngle` (`:715`) and `doomYaw` (`:739`); pitch delta into `G_AddViewPitch` (`:731`); render pitch and roll set from the HMD (`:740-741`); `vp.Angles.Yaw = doomYaw` (`:745-750`) |
| 5 | `hw_entrypoint.cpp:146-209` | the eye loop, two passes. Per eye: projection from the runtime (`hw_openxrdevice.cpp:229-237`), eye shift (`:201-226`), scene, player sprites inside the scene (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:1069-1072`), post-process, then the screen blend drawn over the whole eye (`hw_entrypoint.cpp:200-201`) |
| 6 | `hw_entrypoint.cpp:211` → `hw_openxrdevice.cpp:761-767` | `TearDown` restores `screenblocks` |
| 7 | `src/d_main.cpp:1074-1118` | the 2D commands are queued: automap, status bar, HUD. Render hooks are placed in `15_EVENTS` §4.5 |
| 8 | `src/common/rendering/gl/gl_postprocess.cpp:126-152` (backend 0) or `src/common/rendering/gles/gles_postprocess.cpp:112-148` (backend 2) | `Flush`: per eye, draw the "outside 2D" commands full-eye, set the HUD-quad projection unless the screen layer is on, draw the rest of the 2D; then `vrmode->Present()` |
| 9 | `hw_openxrdevice.cpp:485-498`, `:239-260` | `Present`: each eye's texture is drawn into that eye's OpenXR swapchain image, then `TBXR_submitFrame` |
| 10 | `QuestZDoom:TBXR_Common.cpp:2088-2197` | one projection layer with both eyes, or (screen layer) one quad layer; `xrEndFrame` (`:2195`) |

When the game state is not a level (title, intermission, finale, full console), step 1 is skipped and
`SetUp` is called from `Flush` instead (`gl_postprocess.cpp:126`, `gles_postprocess.cpp:122`).
`TBXR_FrameSetup` guards against running twice in a frame with a counter
(`QuestZDoom:TBXR_Common.cpp:1936-1939`, `:2003`, `:2197`).

### 3.3 Where each script-visible value is written in that frame

| Value | Step | Lines |
|---|---|---|
| `PlayInVR`, `OverrideAttackPosDir`, `AttackDir`/`OffhandDir` pointers | 4a (and step 2 for every camera texture) | `hw_vrmodes.cpp:437-440` |
| `HmdPosition` | 4a, from the previous frame's pose | `hw_vrmodes.cpp:445` |
| fallback hand values | 4a | `hw_vrmodes.cpp:441-444` |
| live hand values | 4j | `hw_openxrdevice.cpp:587-609` |
| `player.crouching`, `player.crouchfactor` (real crouch) | 4i | `hw_openxrdevice.cpp:574-583` |
| pawn position (room-scale, teleport) | 4k, 4l | `hw_openxrdevice.cpp:634-649`, `:672-687` |
| `cmd.yaw`, `cmd.pitch` of the next tic | 4m, then `G_BuildTiccmd` | `hw_openxrdevice.cpp:715`, `:731`; `src/g_game.cpp:849`, `:875` |
| `cmd.forwardmove`, `cmd.sidemove` | `G_BuildTiccmd` reads the stick values of step 4e | `src/g_game.cpp:834-842` |
| `WeaponState & WF_TWOHANDSTABILIZED` | at the next psprite state change, from the latch set in 4e | `src/playsim/p_pspr.cpp:512-515` |

A small lag inside step 4: the hand yaw (4j) and the hand offset rotation (4e) use `doomYaw` as it was
before this frame's HMD yaw delta is added in 4m (`hw_openxrdevice.cpp:590` runs before `:739`;
`QuestZDoom:VrInputDefault.cpp:152`). While the head is turning, hand yaw is off by one frame's head
rotation. By code reading; the size is one frame of head yaw.

### 3.4 Frames and tics

- The fields hold the **last rendered frame's** pose when a tic runs. Several frames usually render
  per tic, so the value is at most one frame old. If rendering falls under 35 frames a second, more
  than one tic reads the same pose.
- **`AttackPos.Z` and `OffhandPos.Z` contain an interpolated render value.** X and Y are built from the
  pawn's true position (`hw_openxrdevice.cpp:593-594`), Z from `r_viewpoint.CenterEyePos.Z`
  (`:595`), which is the interpolated view position of that frame (`src/rendering/r_utility.cpp:1236`).
  While the pawn is moving vertically (lift, stairs, fall) hand Z lags or leads the pawn by up to one
  tic of motion, and depends on frame timing. A demo or a second run will not reproduce it exactly.
- **The pawn can move between tics.** Room-scale (`hw_openxrdevice.cpp:672-687`) and teleport
  (`:634-649`) call `P_XYMovement` from the renderer. A mod that stores `pos` in one tic and compares it
  in the next sees that movement as if the pawn had been pushed. It is not in `cmd.forwardmove`.
- The velocity is saved and restored around those moves (`hw_openxrdevice.cpp:672`, `:687`), so `vel`
  does not show them.

### 3.5 Menu open, paused, console, app pause

| State | What still runs each frame | What the fields hold |
|---|---|---|
| Menu open over a level | `SetUp` still runs (the level still renders). The wrapper skips the whole pose block (`QuestZDoom:VrInputDefault.cpp:121`), so the C++ globals `weaponoffset`, `weaponangles` and their off-hand twins freeze (the script fields do not; see the right column). The engine skips steps 4i-4m (`hw_openxrdevice.cpp:568`). `resetDoomYaw` is raised every frame (`:559-566`). The screen layer is on (`:546-549`) | the **fallback**: both hand positions equal the pawn's body point, yaw is view yaw minus 90, pitch is minus view pitch (`hw_vrmodes.cpp:441-444`). The hand fields are **not** frozen at the last live pose: they are rewritten with the fallback every frame. The two roll fields keep their last value (the base `SetUp` does not write them). `OverrideAttackPosDir` and `PlayInVR` stay true. `HmdPosition` keeps tracking the head, one frame late: the base `SetUp` writes it with no menu test (`hw_vrmodes.cpp:445`) and the wrapper reads the head pose every frame (`QuestZDoom:TBXR_Common.cpp:1998`) |
| Paused (`paused`), no menu | everything in §3.2 including room-scale movement and the live pose writes; `resetDoomYaw` is raised every frame (`hw_openxrdevice.cpp:562`), so the render yaw is re-read from the pawn every second frame and head yaw has almost no effect on the view. Quake haptics stop (`r_utility.cpp:1061`) | live poses |
| Console down or falling | as normal play, plus `resetDoomYaw` raised (`hw_openxrdevice.cpp:560`) | live poses |
| Not in a level | `SetUp` from `Flush`; screen layer on; `resetDoomYaw` raised (`hw_openxrdevice.cpp:559`) | no player pawn is rendered; nothing is written |
| App paused / headset off | the engine thread sits in the `while` loop inside `TBXR_FrameSetup` until the session is active again (`QuestZDoom:TBXR_Common.cpp:1941-1963`); the Java pause and resume messages only set a flag (`:1377-1387`). **No tic runs** because the main loop is blocked inside the renderer | unchanged until the next frame |
| App destroyed | `TBXR_FrameSetup` leaves VR, asks Java to shut down and calls `exit(0)` (`QuestZDoom:TBXR_Common.cpp:1965-1972`). No engine shutdown code runs on that path. See `23_SAVEGAMES` §10.2 | — |

Single player pauses the playsim while a menu is open, so play code does not read the fallback there.
In a netgame the playsim keeps running with a menu open and does read it.

### 3.6 PC differences in the frame

`OpenVRMode::SetUp` (`src/rendering/gl/stereo3d/gl_openvr.cpp:2325`) has the same shape: base `SetUp`
first (`:2327`), haptics pump (`:2341`), poses from `WaitGetPoses` (`:2387-2390`), the same `doomYaw`
block (`:2492-2504`), the same real-crouch block (`:2512-2521`), field writes (`:2524-2554`). Differences
that matter:

- The PC screen-layer test adds `!paused` (`gl_openvr.cpp:2343`), and its field writes go through the
  hand matrix (`:2525-2529`, `:2541-2545`) instead of the pawn-relative formula. So on PC `AttackPos` is
  measured from the interpolated eye position in X and Y as well (`gl_openvr.cpp:1282`), on Quest only
  in Z.
- PC tilts by `vr_weaponRotate * 2` (`gl_openvr.cpp:1330`, `:1340`), Quest by `vr_weaponRotate`
  (`QuestZDoom:VrInputDefault.cpp:159`, `:194`).
- PC has an overlay screen with its own cvars (`vr_overlayscreen*`, `gl_openvr.cpp:1175-1195`); on
  Quest those cvars have no reader (§12).

---

## 4. The whole script-visible VR surface

How this list was built: `grep -rnE "OverrideAttackPosDir|PlayInVR|resetDoomYaw|AttackDir|OffhandDir|HmdPosition|(Attack|Offhand)(Pos|Angle|Pitch|Roll)" src wadsrc`,
then `grep -rn "OFFHAND\|TWOHAND" wadsrc/static/zscript/constants.zs src/playsim/d_player.h src/gamedata/a_weapons.h`,
then `grep -n "flagdef" wadsrc/static/zscript/actors/inventory/weapons.zs`, then
`grep -rn "vr_\|vanilla_melee\|use_action_spawn" wadsrc/static/zscript`. Every row was opened.

### 4.1 Actor fields and functions

| ZScript | Declared | Native | Export | Written by (Quest) | Written by (PC) |
|---|---|---|---|---|---|
| `Actor.AttackPos` (vector3, readonly) | `wadsrc/static/zscript/actors/actor.zs:268` | `src/playsim/actor.h:1654` | `src/scripting/vmthunks_actors.cpp:2187` | fallback `hw_vrmodes.cpp:442`; live `hw_openxrdevice.cpp:593-596` | fallback same; live `gl_openvr.cpp:2527-2529` |
| `Actor.AttackPitch` (double, readonly) | `actor.zs:269` | `actor.h:1655` | `vmthunks_actors.cpp:2188` | `hw_vrmodes.cpp:444`; `hw_openxrdevice.cpp:587-588` | `gl_openvr.cpp:2533-2535` |
| `Actor.AttackRoll` (double, readonly) | `actor.zs:270` | `actor.h:1657` | `vmthunks_actors.cpp:2189` | live only: `hw_openxrdevice.cpp:591` | `gl_openvr.cpp:2537` |
| `Actor.AttackAngle` (double, readonly) | `actor.zs:271` | `actor.h:1656` | `vmthunks_actors.cpp:2190` | `hw_vrmodes.cpp:443`; `hw_openxrdevice.cpp:590` | `gl_openvr.cpp:2536` |
| `Actor.OffhandPos` (vector3, readonly) | `actor.zs:272` | `actor.h:1661` | `vmthunks_actors.cpp:2191` | `hw_vrmodes.cpp:442`; `hw_openxrdevice.cpp:606-609` | `gl_openvr.cpp:2543-2545` |
| `Actor.OffhandPitch` (double, readonly) | `actor.zs:273` | `actor.h:1662` | `vmthunks_actors.cpp:2192` | `hw_vrmodes.cpp:444`; `hw_openxrdevice.cpp:600-601` | `gl_openvr.cpp:2549-2551` |
| `Actor.OffhandRoll` (double, readonly) | `actor.zs:274` | `actor.h:1664` | `vmthunks_actors.cpp:2193` | live only: `hw_openxrdevice.cpp:604` | `gl_openvr.cpp:2553` |
| `Actor.OffhandAngle` (double, readonly) | `actor.zs:275` | `actor.h:1663` | `vmthunks_actors.cpp:2194` | `hw_vrmodes.cpp:443`; `hw_openxrdevice.cpp:603` | `gl_openvr.cpp:2552` |
| `Actor.OverrideAttackPosDir` (bool, readonly) | `actor.zs:276` | `actor.h:1652` | `vmthunks_actors.cpp:2186` | `hw_vrmodes.cpp:438` only | same |
| `Actor.HmdPosition` (vector3, readonly) | `actor.zs:277` | `actor.h:1668` | `vmthunks_actors.cpp:2195` | `hw_vrmodes.cpp:445` only | same |
| `Actor.AttackDir(Actor actor, double angle, double pitch)` → vector3 | `actor.zs:858` | function pointer `actor.h:1659`; native wrapper `src/playsim/p_actionfunctions.cpp:5694-5702` | — | pointer set at `hw_vrmodes.cpp:439` | same |
| `Actor.OffhandDir(Actor actor, double angle, double pitch)` → vector3 | `actor.zs:859` | function pointer `actor.h:1666`; wrapper `p_actionfunctions.cpp:5704-5712` | — | pointer set at `hw_vrmodes.cpp:440` | same |

These are members of **every** actor, but only a player pawn that has been the rendered camera ever has
them written. On any other actor the values are zero and the two function pointers are null (objects
start as a copy of their class defaults, or zero-filled when there are none, and nothing sets these
fields in the defaults; `src/common/objects/dobjtype.cpp:430-433`).

**`AttackDir` and `OffhandDir` do not return a direction vector.** The native wrapper returns
`(yaw in degrees, pitch in degrees, 0)` (`p_actionfunctions.cpp:5700-5701`, `:5710-5711`). Stock code
reads `.x` as an angle and `.y` as a pitch (`wadsrc/static/zscript/actors/actions.zs:99-103`).
**The convention is plain Doom, not that of the angle fields:** `.x` is a yaw like `Actor.Angle`
(no 90-degree shift; range -180 to 180) and `.y` is a pitch like `Actor.Pitch`, positive looking down,
which is the opposite sign of `AttackPitch` (`DVector3::Pitch()` negates,
`src/common/utility/vectors.h:1556-1559`).

**Calling `AttackDir` or `OffhandDir` on an actor whose pointer was never set calls a null pointer.**
The wrapper calls `self->AttackDir(...)` with no check (`p_actionfunctions.cpp:5700`). That is every
monster, every remote player's pawn, and the local pawn before its first rendered frame. By code
reading this crashes the engine; no VM exception is raised first. Always test
`OverrideAttackPosDir` on the same actor before calling, as all stock callers do (for example
`wadsrc/static/zscript/actors/inventory/stateprovider.zs:130`).

### 4.2 What `AttackDir(actor, angle, pitch)` computes

`MapWeaponDir` (`hw_vrmodes.cpp:390-415`) takes the hand matrix of the **locally rendered** player
(`:393-394`), subtracts `actor`'s own yaw and pitch from the two arguments (`:401-402`), and re-applies
that difference around the controller's forward axis (`:406-412`). So `AttackDir(self, self.Angle,
self.Pitch)` is the barrel direction, and adding 5 to the angle gives a ray 5 degrees to the side of the
barrel. If no hand matrix is available (not VR, or the camera is not a player) it returns the plain
direction of the two arguments (`:394-399`).

It depends on global render state, not on the actor it is called on: the hand matrix comes from
`r_viewpoint.camera`'s player (`hw_vrmodes.cpp:457`, `hw_openxrdevice.cpp:434`). The matrix for the
left controller is mirrored unless the weapon has `+WEAPON.NOAUTOREVERSE` (`hw_vrmodes.cpp:461-469`).

### 4.3 PlayerInfo fields

| ZScript | Declared | Native | Notes |
|---|---|---|---|
| `PlayerInfo.PlayInVR` (bool, readonly) | `wadsrc/static/zscript/actors/player/player.zs:3136` | `src/playsim/d_player.h:502`; export `src/playsim/p_user.cpp:1946` | written `hw_vrmodes.cpp:437` to `IsVR()` of the mode object that rendered; default false |
| `PlayerInfo.resetDoomYaw` (bool, **writable**) | `player.zs:3060` | `d_player.h:362`; export `p_user.cpp:1867` | cleared at the top of every `MovePlayer` (`player.zs:1344`); read by the renderer (`hw_openxrdevice.cpp:561`, `gl_openvr.cpp:2499`). §9.2 |
| `PlayerInfo.OffhandWeapon` (Weapon, writable) | `player.zs:3076` | `d_player.h:384`; export `p_user.cpp:1883` | saved (`p_user.cpp:1762`) |
| `PlayerInfo.PremorphWeaponOffhand` | `player.zs:3104` | `d_player.h:410` | |
| `PlayerInfo.ohattackdown` (bool) | `player.zs:3062` | — | off-hand twin of `attackdown`; set at `player.zs:584` |
| `PlayerInfo.WeaponState` (uint) | `player.zs:3073` | — | carries the `WF_OFFHAND*` bits and `WF_TWOHANDSTABILIZED` |
| `PlayerInfo.keepmomentum` (bool) | `player.zs:3108` | `d_player.h:414` | suspends the VR momentum kill until the pawn slows (`player.zs:1374-1388`) |
| `PlayerInfo.crouching`, `crouchfactor` | `player.zs:3116`, `:3126` | `d_player.h:428` | value 10 in `crouching` marks "real crouch from head height" (`hw_openxrdevice.cpp:577`; `player.zs:1209-1212`) |

### 4.4 What each field holds, case by case

`OverrideAttackPosDir` is `!puristmode && (IsVR() || vr_override_weap_pos)` (`hw_vrmodes.cpp:438`).

| Case | Hand fields | `OverrideAttackPosDir` / `PlayInVR` | Why |
|---|---|---|---|
| Single player, level, no menu, at least one frame rendered | live pose of the last rendered frame | true / true (false / true with `puristmode` on) | §3.2 step 4j |
| First tic after a load or a level start, before any frame | zero vectors, zero angles, null direction pointers | false / not saved, see `23_SAVEGAMES` §9.1 | the fields are not serialised; a new pawn starts zero-filled. Detail and the order of load hooks: `23_SAVEGAMES` §9.2 |
| Menu open over a level | fallback: both positions equal `PosAtZ(Center - Floorclip + AttackOffset)`, both yaws equal view yaw minus 90, both pitches equal minus view pitch; rolls stale; `HmdPosition` still live (one frame late) | true / true | `hw_vrmodes.cpp:441-444`; Quest block skipped at `hw_openxrdevice.cpp:568` |
| The tic that follows a save with a picture | fallback, and **`OverrideAttackPosDir` false, `PlayInVR` false** | false / false | below |
| A frame in which a camera texture rendered | correct again by the time a tic runs | true / true | the camera texture's mono `SetUp` writes false and the fallback (`hw_entrypoint.cpp:401`, `:142-143`), then the main view rewrites everything in the same `RenderView` (`:421`) |
| Camera on a non-player actor (`player.camera` moved) | **frozen** at the last value | frozen | both `SetUp`s act on `r_viewpoint.camera->player`, which is null (`hw_vrmodes.cpp:434-435`; `hw_openxrdevice.cpp:551`, `:570`) |
| Camera on another player's pawn (coop spy) | the **local** controllers' pose is written into the **watched** player's pawn, and the local room-scale move and real crouch are applied to that pawn | true / true on the watched player | same lines: the player is taken from the camera, not from `consoleplayer` |
| A remote player's pawn, never watched | zero, null pointers | false / false | nothing writes them; `22_NETPLAY_SYNC` §7.2 |
| Local pawn in a netgame, under prediction | whatever was in the pawn when prediction last backed it up | usually stale | `P_PredictPlayer` copies the actor's memory (`src/playsim/p_user.cpp:1512-1513`) and `P_UnPredictPlayer` copies it back (`:1670`), which undoes renderer writes made in between; prediction is skipped outside netgames (`:1486-1493`). Full analysis: `22_NETPLAY_SYNC` §7.4 and §8 |
| Player dead | live poses continue (the writes are not gated on health) | true / true | `hw_openxrdevice.cpp:570`; only teleport checks health (`:612`) |
| Not VR (flat PC, or `vr_mode 0`) | fallback every frame | false / false, or true / false with `vr_override_weap_pos` | `hw_vrmodes.cpp:437-444`; `IsVR()` is false in the base class (`hw_vrmodes.h:77`) |

**The save-picture case, by code reading.** A save runs inside `G_Ticker`, before that tic's playsim
(`src/g_game.cpp:1295-1308` before `:1436`). With `storesavepic` on (the default,
`src/g_game.cpp:127`), `PutSavePic` renders the picture (`src/g_game.cpp:2483-2492`) through
`RenderViewpoint(savevp, ..., true, false)` (`hw_entrypoint.cpp:304`). `mainview && toscreen` is false,
so the mode object is mono (`hw_entrypoint.cpp:142`, `hw_vrmodes.cpp:223`) and its `SetUp` is the base
one. It acts on the global `r_viewpoint.camera`, still the player from the last frame, and writes
`PlayInVR = false`, `OverrideAttackPosDir = false` (unless `vr_override_weap_pos`) and the fallback pose
(`hw_vrmodes.cpp:437-444`). No VR `SetUp` runs before the playsim of that tic. So for one tic after
every manual save, quicksave and autosave:

- stock weapons fire from the body along the pawn's facing, not from the hand;
- stock melee takes the non-VR branch (it turns the player toward the target, §6.3);
- a mod that differences `AttackPos` per tic sees the hand jump to the body and back, which reads as a
  very fast swing.

Confirm on a device by printing `OverrideAttackPosDir` each tic across an autosave. Defence in mod
code: treat a tic where `OverrideAttackPosDir` is false as "no sample" and reset any gesture history.

### 4.5 Weapon flags, layers and constants

| Name | Declared | Meaning |
|---|---|---|
| `+WEAPON.OFFHANDWEAPON` (`bOffhandWeapon`) | `wadsrc/static/zscript/actors/inventory/weapons.zs:98`; `src/gamedata/a_weapons.h:162` | the weapon goes to the off hand |
| `+WEAPON.NOHANDSWITCH` (`bNoHandSwitch`) | `weapons.zs:99` | cannot be moved to the other hand |
| `+WEAPON.TWOHANDED` (`bTwoHanded`) | `weapons.zs:100`; `a_weapons.h:164` | selecting it empties the other hand (`player.zs:1979-1992`) |
| `+WEAPON.NOAUTOREVERSE` (`bNoAutoReverse`) | `weapons.zs:101`; `a_weapons.h:165` | stops the mirror of sprite and model in the left hand (`hw_vrmodes.cpp:462`, `:468-469`) |
| `PSP_OFFHANDWEAPON = 1000000` | `wadsrc/static/zscript/constants.zs:800`; `src/playsim/p_pspr.h:58` | the off-hand weapon layer |
| `WF_OFFHANDREADY` … `WF_OFFHANDUSER4OK` | `constants.zs:1230-1241`; `d_player.h:151-162` | off-hand twins of the weapon-state bits |
| `WF_TWOHANDSTABILIZED = 1 << 24` | `constants.zs:1242`; `d_player.h:164` | set while the two-hand latch is on (§7) |
| `BT_OFFHANDATTACK`, `BT_OFFHANDALTATTACK`, `BT_OFFHANDRELOAD` | `constants.zs:866-868` | off-hand buttons; `21_INPUT` §2.2 |
| `LAF_ISOFFHAND` | `constants.zs:946`; `src/playsim/p_local.h:330` | `LineAttack` from the off hand |
| `ALF_ISOFFHAND` | `constants.zs:933`; `p_local.h:317` | `AimLineAttack` and `SpawnPlayerMissile` from the off hand |
| `TRF_ISOFFHAND`, `TRF_USEWEAPON` | `constants.zs:962-963`; `p_local.h:349-350` | `LineTrace` from a hand: `TRF_USEWEAPON` selects the hand origin, `TRF_ISOFFHAND` picks the off hand |
| `RGF_ISOFFHAND` | `constants.zs:252`; C++ `RAF_ISOFFHAND` `p_local.h:394` | rail attack from the off hand |
| `FPF_ISOFFHAND` | `constants.zs:327` | `A_FireProjectile` from the off hand |
| `CVF_RELATIVETOWEAPON` | `constants.zs:193` | `A_ChangeVelocity` relative to the hand (`actions.zs:80`) |
| `PlayerPawn.CheckWeaponButtons(int hand = 0)` | `player.zs:2861` | native per-hand button dispatch; `21_INPUT` §4 |
| `PlayerPawn.FireWeapon(State, int hand = 0)`, `FireWeaponAlt` | `player.zs:389`, `:424` | per-hand fire; both return at once for hand 1 while stabilised (`:393-396`, `:426-429`) |

VR-specific ZScript in the stock player and weapon code, all found by the fourth search above:
`player.zs:1344-1354` (yaw reset, instant 180), `:1374-1388` (momentum kill), `:1753` (no forced
forward step after a saw hit in VR), `weapons.zs:415-418` (off hand not readied while stabilised),
`actions.zs:77` (`vr_recoil` gate), `wadsrc/static/zscript/actors/attacks.zs:492`
(`use_action_spawn_yzoffset`), and the melee sites in §6.3.

Menus: the VR options are plain MENUDEF `OptionMenu` blocks (`wadsrc/static/menudef.txt:2842`, `:2876`,
`:2909`), reached from the options menu (`menudef.txt:367`). There is no VR-specific menu class in
ZScript (search: `grep -rln "vr_" wadsrc/static/zscript/ui`, no hits).

---

## 5. Coordinates, units and exact meaning (Quest)

### 5.1 Tracking space

The wrapper works in an OpenXR stage space when the runtime supports one, otherwise in a local space
dropped 1.675 m (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1866-1877`). Y is up, in
metres, with zero at the floor. `hmdPosition[1]` is the head's height above the real floor.

### 5.2 Positions

**`AttackPos` and `OffhandPos` are world positions: absolute map coordinates in map units, in the
same frame as `pos`. They are not offsets from the pawn, not in tracking space, and not in metres.**
For the hand relative to the pawn, subtract: `AttackPos.xy - pos.xy` is the horizontal offset from the
pawn's origin in map axes. Vertically there is no pawn-relative term: Z is built from the
interpolated eye (below), so compare it with `pos.z` only knowing that. `HmdPosition` is the one VR
field in tracking metres (§5.4).

Axes and signs, derived from the wrapper and engine maths (by code reading): the wrapper rotates the
hand-minus-head offset with `rotateAboutOrigin` (`QuestZDoom:VrInputCommon.cpp:48-63`), a plain yaw
matrix (`QuestZDoom:matrixlib.c:452-464`), by `-(doomYaw - HMD yaw)`, swaps the two results
(`QuestZDoom:VrInputDefault.cpp:153-155`), and the engine subtracts them from the pawn position
(`hw_openxrdevice.cpp:593-594`). Working that through: a controller held `d` metres in front of the
head puts `AttackPos.xy` at `pos.xy + vr_vunits_per_meter * d * (cos doomYaw, sin doomYaw)`, that is, along the
rendered view's facing; a controller held to the right of the head moves it clockwise of that facing
(map angle `doomYaw - 90`); a controller raised raises `AttackPos.z`. X and Y use the pawn's
current position, not the interpolated one.

The wrapper computes hand-minus-head in metres (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:147-149`,
`:183-185`), rotates the horizontal part by `-(doomYaw - HMD yaw)` so it is aligned with the map
(`:152-155`, `:188-191`), and stores it as `weaponoffset` / `offhandoffset`. The engine then writes
(`hw_openxrdevice.cpp:593-596`, `:606-609`):

```
AttackPos.X = pawn.X - weaponoffset[0] * vr_vunits_per_meter
AttackPos.Y = pawn.Y - weaponoffset[2] * vr_vunits_per_meter
AttackPos.Z = eyeZ + (controllerHeight + vr_height_adjust) * vr_vunits_per_meter / pixelstretch - H
```

- `controllerHeight` is `hmdPosition[1] + weaponoffset[1]`, the controller's real height above the real
  floor in metres.
- `eyeZ` is `r_viewpoint.CenterEyePos.Z`, the interpolated view Z of that frame.
- `H` is `getDoomPlayerHeightWithoutCrouch` (`hw_openxrdevice.cpp:158-171`): with
  `vr_crouch_use_button` on (the default, `hw_vrmodes.cpp:122`) it is the pawn class's `ViewHeight`;
  with it off it is the head height in map units (`hw_openxrdevice.cpp:151-155`).

Reading that:

- **X and Y assume the head is exactly over the pawn's origin.** The hand is placed at pawn XY plus the
  real hand-to-head offset. Room-scale movement keeps the pawn under the head (§3.2 step 4l), so this
  holds unless the pawn is blocked by a wall while the player keeps walking; then the hands keep
  following the pawn, not the head.
- **Z with the crouch button on:** the pawn's view Z minus `ViewHeight` is about the pawn's feet, so
  hand Z is "feet plus real controller height". A controller held 1.0 m above the real floor is
  `34 / 1.2 = 28.3` units above the pawn's feet. Real crouching lowers the hands in the map; the crouch
  button lowers the view and the hands with it (through `eyeZ`).
- **Z with the crouch button off:** hand Z is view Z plus the real hand-minus-head height.
- **Scale:** 34 units per metre horizontally (`vr_vunits_per_meter`, `hw_vrmodes.cpp:94`), 34 /
  `pixelstretch` vertically. `pixelstretch` is the map's value, 1.2 when no level info exists
  (`hw_openxrdevice.cpp:572`). A player can change `vr_vunits_per_meter`; read it, do not assume 34.
- `vr_height_adjust` (metres, `hw_vrmodes.cpp:95`) raises hands and view together.
- **`vr_weaponScale` does not enter any of this.** Its only readers are the weapon sprite scale
  (`hw_openxrdevice.cpp:410`; PC `gl_openvr.cpp:1243`) and the weapon model scale
  (`src/r_data/models.cpp:277`).
- **`H` is cached in a function-local static on first use** (`hw_openxrdevice.cpp:164-168`). By code
  reading, a second player class with a different `Player.ViewHeight`, used later in the same app run,
  gets the first class's value and its hands sit too high or too low by the difference.

The point being located is the origin of the OpenXR **aim** pose (§1 fact 6), not the grip and not the
muzzle of the drawn weapon. The drawn sprite or model is offset from it by the renderer
(`hw_openxrdevice.cpp:410-415`, `models.cpp:226-227`) and by the player's `vr_2dweaponOffset*` /
`vr_3dweaponOffset*` cvars; none of those offsets are in `AttackPos`.

### 5.3 Angles

```
AttackPitch = -weaponangles[PITCH]                              (cinema mode: minus view pitch as well)
AttackAngle = -90 + doomYaw + (weaponangles[YAW] - playerYaw)
AttackRoll  =  weaponangles[ROLL]
```

(`hw_openxrdevice.cpp:587-591`; off hand `:600-604`). `weaponangles` come from the aim-pose
quaternion after a pitch rotation of `vr_weaponRotate` degrees (`QuestZDoom:VrInputDefault.cpp:158-160`;
`QuestZDoom:TBXR_Common.cpp:951-978`). `playerYaw` is the HMD yaw of the same frame
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:191-194`).

To get ordinary Doom angles:

```
double yaw   = AttackAngle + 90;   // same convention as Actor.Angle
double pitch = -AttackPitch;       // same convention as Actor.Pitch (positive looks down)
```

Evidence for both conversions in stock code: `src/playsim/p_map.cpp:6175`,
`src/playsim/p_actionfunctions.cpp:1310`, `wadsrc/static/zscript/actors/heretic/weaponmace.zs:77-78`.
Roll is used negated by stock code (`wadsrc/static/zscript/actors/attacks.zs:483`).

Signs, derived (by code reading): `QuatToYawPitchRoll` maps the OpenXR axes to Doom-style ones
(forward = -Z, left = -X, up = +Y; `QuestZDoom:TBXR_Common.cpp:969`) and takes Quake-style angles
from them (`QuestZDoom:TBXR_Common.cpp:905`, `:912`, `:941-943`): yaw grows as the controller turns
left (counter-clockwise, as Doom yaw) and pitch grows as it points down (as Doom pitch). So
`AttackPitch` is **positive when the barrel points up**, and `AttackAngle + 90` grows as the hand turns
left. `vr_weaponRotate` is a rotation about the controller's own X axis applied before the angles are
taken (`QuestZDoom:TBXR_Common.cpp:955-958`, matrix at `:845-860`); with the default -30 the computed
barrel points 30 degrees below the aim pose's forward axis.

The pitch here is a plain angle of the controller. The engine's own shots do not use
`AttackAngle`/`AttackPitch`; they use `AttackDir`, which goes through the hand matrix and so includes
the vertical `pixelstretch` squeeze (`hw_openxrdevice.cpp:446-448`). For a ray that must match where a
stock weapon shoots, use `AttackDir` (§5.5), not the two angle fields.

**While the two-hand latch is on, the main hand's yaw and pitch are not the controller's.** They are
replaced by the direction from the main controller to the off controller; roll is kept
(`QuestZDoom:VrInputDefault.cpp:163-176`). §7.

### 5.4 The head

`HmdPosition` is `(hmdPosition[0], hmdPosition[1], hmdPosition[2])` copied raw
(`hw_vrmodes.cpp:445`): metres, tracking space, not rotated into the map, one frame behind the hands
(§3.2 step 4a). Only `.Y` (real head height) is directly useful. It is not recentred to the pawn.

For the head in map space use the pawn: `(pos.xy, player.viewz)` is the playsim's eye, and the rendered
eye is that plus `(HmdPosition.Y + vr_height_adjust) * vr_vunits_per_meter / pixelstretch - ViewHeight`
vertically when the crouch button is on (`hw_openxrdevice.cpp:219`). The hand relative to the head, in
map units and map axes, is `AttackPos.xy - pos.xy` horizontally.

### 5.5 Minimal example: one sampler, safe to call every tic

```
class RSHandSampler : Inventory
{
    Vector3 rsPrev; bool rsPrimed;
    Vector3 rsVel;                      // map units per tic

    override void DoEffect()
    {
        let pmo = PlayerPawn(Owner);
        if (!pmo || !pmo.player) return;
        // No sample: not VR, first tic after a load, the tic after a save (see 4.4).
        if (!pmo.OverrideAttackPosDir || !pmo.player.PlayInVR) { rsPrimed = false; return; }

        Vector3 p = pmo.AttackPos;
        rsVel = rsPrimed ? p - rsPrev : (0, 0, 0);
        rsPrev = p; rsPrimed = true;

        double yaw   = pmo.AttackAngle + 90;
        double pitch = -pmo.AttackPitch;
        // Barrel direction exactly as stock weapons use it:
        Vector3 ap = pmo.AttackDir(pmo, pmo.Angle, pmo.Pitch);   // (yaw, pitch, 0) in degrees
    }
}
```

Fields: `actor.zs:268-277`; `AttackDir`: `actor.zs:858`; `PlayInVR`: `player.zs:3136`; `DoEffect` as a per-tic hook: `23_SAVEGAMES` §9.3. This is local
presentation data; do not let it change the playsim in a netgame (`22_NETPLAY_SYNC` §7.5 shows how to
replicate a pose with network events).

### 5.6 No velocity

There is no velocity field. The wrapper asks OpenXR for controller velocity and stores it
(`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:436-448`), but nothing reads
`TrackedController[i].Velocity` afterwards (search: `grep -rn "Velocity" Projects/Android/jni/QzDoom/*.cpp
*.h` finds only that write and the struct member at `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.h:73`).
Exposing it is an engine change. Difference positions per tic, and subtract the pawn's own movement
(`pos - prevPos`) first, or walking reads as a swing.

---

## 6. Every place the playsim branches on VR state

How built: `grep -rnE "OverrideAttackPosDir|PlayInVR|resetDoomYaw|weaponStabilised|vr_[a-z_A-Z0-9]+" src/playsim src/g_game.cpp src/p_setup.cpp wadsrc/static/zscript`
plus the `vrmode->IsVR()` sites from `grep -rn "IsVR()" src`.

### 6.1 Aim origin and direction (`OverrideAttackPosDir`)

When the shooter is a player whose pawn has `OverrideAttackPosDir`, these functions replace the origin
with `AttackPos` (or `OffhandPos` with the off-hand flag) and pass the direction through `AttackDir`
(or `OffhandDir`):

| Function | Lines | Notes |
|---|---|---|
| `P_AimLineAttack` (autoaim) | `src/playsim/p_map.cpp:4597-4613` | skipped for conversation checks (`ALF_CHECKCONVERSATION`). The returned pitch is the pawn's own pitch, not the target's: **vertical autoaim is off for a VR player** (`:4646-4651`) |
| `P_LineAttack` (hitscan, melee traces) | `p_map.cpp:4784-4800` | forward offsets follow the hand direction (`:4888-4894`); side and Z offsets are zeroed unless `use_action_spawn_yzoffset` is on (`:4896-4897`) |
| `P_LineTrace` (`Actor.LineTrace`) | `p_map.cpp:5185-5201`, `:5219` | **only with `TRF_USEWEAPON`**; a plain `LineTrace` is unchanged in VR |
| `P_RailAttack` | `p_map.cpp:5649-5669` | offsets zeroed unless `use_action_spawn_yzoffset` |
| `P_UseLines` (the use key) | `p_map.cpp:6163-6189` | controlled by the player cvar `use_mode` (`p_map.cpp:105`): 0 body only, 1 hands only, 2 body then hands. Hand use traces go from `AttackPos.XY` along `AttackAngle + 90` for the weapon's `UseRange`, or 48 with no weapon (`:6174-6177`), then the same from the off hand |
| `P_UsePuzzleItem` caller | `p_map.cpp:6289-6310` | same pattern |
| `P_SpawnSubMissile` | `src/playsim/p_mobj.cpp:7331-7346`, `:7374` | |
| `P_SpawnPlayerMissile` (`A_FireProjectile`, `SpawnPlayerMissile`) | `p_mobj.cpp:7476-7499` | |
| `A_Recoil` | `src/playsim/p_actionfunctions.cpp:1299-1313` | thrust direction is the firing hand's yaw when called from a weapon layer |
| `A_FireBullets`, `A_FireProjectile` (script side) | `wadsrc/static/zscript/actors/inventory/stateprovider.zs:101`, `:130-140`, `:262`, `:286-296` | |
| `A_SpawnItemEx`, `A_ThrowGrenade` from a weapon | `wadsrc/static/zscript/actors/attacks.zs:467-492`, `:591-604`, `:645` | spawn at the hand, oriented by the hand |
| `A_ChangeVelocity` with `CVF_RELATIVETOWEAPON` | `wadsrc/static/zscript/actors/actions.zs:80-103` | |
| Heretic mace and phoenix rod, Strife grenade launcher | `wadsrc/static/zscript/actors/heretic/weaponmace.zs:66-79`, `:163-172`; `heretic/weaponphoenix.zs:177-194`; `strife/weapongrenade.zs:91-107` | |

Consequences for a mod:

- A player pawn's `LineAttack`, `AimLineAttack`, `SpawnPlayerMissile` and `RailAttack` come from the
  hand **whoever calls them and for whatever reason**. A "kick" or "head-butt" written as a
  `LineAttack` from the pawn leaves from the weapon hand. Use `LineTrace` without `TRF_USEWEAPON`, or
  call the attack from a helper actor, to get a body-origin trace.
- The `angle` and `pitch` you pass are taken relative to the pawn's own `Angle` and `Pitch` and
  re-applied around the controller (§4.2). Passing `self.Angle, self.Pitch` means "straight down the
  barrel".
- `puristmode` (a player cvar, `src/g_game.cpp:132`) turns all of this off while leaving VR on.

### 6.2 Script turns (`PlayInVR`)

| What | Lines | Effect in VR |
|---|---|---|
| `A_SetAngle` | `src/playsim/p_actionfunctions.cpp:2905-2910` | ignored when the **caller** is a player in VR and the target is that player's own pawn |
| `A_SetPitch` | `p_actionfunctions.cpp:2936-2941` | same |
| `A_SetRoll` | `p_actionfunctions.cpp:2966-2971` | ignored for the caller's own pawn **on every build, VR or not** |
| `AActor::SetAngle` on any player pawn | `src/playsim/p_mobj.cpp:3695-3721` | when the yaw actually changes, raises the global `resetDoomYaw` (`:3717-3720`), so the render yaw follows |
| 180 turn (`turn180`) | `wadsrc/static/zscript/actors/player/player.zs:1347-1354` | instant in VR, with a yaw reset |
| `A_Recoil` on a player | `p_actionfunctions.cpp:1291-1296` | does nothing unless the player cvar `vr_recoil` is on (default off, `p_actionfunctions.cpp:90`). **Not a VR test: it applies on flat screens too** |
| `A_ChangeVelocity` on the player's own pawn | `wadsrc/static/zscript/actors/actions.zs:75-78` | same gate, same scope. Writing `vel` directly is not gated |

The guard on `A_SetAngle` tests `self->player`, the caller. A direct field write (`Angle = x`) is not
guarded at all. §9.2 uses that.

### 6.3 Melee

Stock melee turns the player to face the target on flat screens. In VR it does not, unless the player
sets `vanilla_melee_attack`: `stateprovider.zs:402-406` (`A_CustomPunch`),
`wadsrc/static/zscript/actors/doom/weaponfist.zs:58`, `:81-85`, `doom/weaponchainsaw.zs:149-167`,
`heretic/weaponstaff.zs:63-68`, `heretic/weapongauntlets.zs:132-152`, `heretic/chicken.zs:93-96`,
`hexen/baseweapons.zs:60-63`, `hexen/clericstaff.zs:90-93`, `strife/weapondagger.zs:79-85`. Each
non-VR branch ends with `player.resetDoomYaw = true`. The forced forward step after a saw or gauntlet
hit is also skipped in VR (`player.zs:1753`).

### 6.4 Movement, crouch, view height, bob

| What | Lines | Effect |
|---|---|---|
| Momentum kill | `player.zs:1374-1383` | with `vr_momentum` off (default, `hw_vrmodes.cpp:120`), a player on the ground with normal friction has `vel.XY` multiplied by 0.0001 every tic and `Speed` raised to 8 times default. **Not a VR test: it applies on any build.** `keepmomentum` (set by `A_Recoil` and `A_ChangeVelocity`) suspends it until speed drops under `vr_momentum_threshold` (`player.zs:1385-1388`) |
| Move speed | `src/g_game.cpp:280-293` | `vr_move_speed`, `vr_walk_multiplier`, `vr_run_multiplier` scale the ticcmd move values |
| Keyboard turn, look and move keys | `src/g_game.cpp:722-763` | ignored when the mode is VR |
| Stick movement | `src/g_game.cpp:834-842` | Quest only (`USE_OPENXR`); zeroed in teleport mode (`:844-847`) |
| Real crouch | `hw_openxrdevice.cpp:574-583`; `player.zs:1209-1212` | with `vr_crouch_use_button` off, crouch factor follows head height each frame; the crouch button path is skipped |
| Room-scale and teleport | `hw_openxrdevice.cpp:612-687` | §3.4 |
| Teleports and portals | `src/playsim/p_teleport.cpp:198`, `:447`, `:642`; `src/playsim/p_map.cpp:2694` | raise the global `resetDoomYaw` so the view takes the new facing |
| Level start, respawn | `src/p_setup.cpp:590-591`; `src/g_game.cpp:1556` | same |
| Weapon bob | `src/playsim/p_pspr.cpp:693-698`, `:726` | `BobWeapon` and `ModifyBob` still run, but the result is thrown away in VR: no bob |
| Player FOV at spawn | `src/playsim/p_mobj.cpp:5732` | `FOV` and `DesiredFOV` start at the headset's vertical FOV on Quest (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2083-2086`, `:2113-2114`) |

### 6.5 Two-hand state read by the playsim

`DPSprite::SetState` sets `WF_TWOHANDSTABILIZED` from the machine-local global `weaponStabilised`
(`src/playsim/p_pspr.cpp:512-515`). §7.

### 6.6 HUD-side branches

Mugshot: no VR branch in its logic; it only fires a pickup buzz (§8.2). Crosshair: not drawn in VR
(`src/g_statusbar/shared_sbar.cpp:999-1003`). Screen wipes: skipped when `vr_mode` is not 0
(`src/d_main.cpp:1020`).

---

## 7. Two-handed weapons, stabilisation and the off hand

### 7.1 The latch, as the Quest code implements it

All of it is in `HandleInput_Default`
(`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:123-142`), and it runs only while no menu
is open (`:121`):

- Each frame it measures the straight-line distance between the two aim poses, in metres (`QuestZDoom:VrInputDefault.cpp:123-128`).
- On the frame the **off-hand grip** changes state, with `vr_two_handed_weapons` on: if the grip was
  just pressed and the distance is under 0.50 m, `weaponStabilised = true`; if the grip was just
  released, `weaponStabilised = false` (`QuestZDoom:VrInputDefault.cpp:131-142`).
- So the latch is set only at the moment of the press. Moving the hands apart afterwards does not
  release it; only letting go of the grip does. Pressing the grip with the hands more than 0.5 m apart
  does nothing, and bringing them together afterwards does nothing either.
- `vr_two_handed_weapons` defaults to on (`hw_vrmodes.cpp:119`). Turning it off while latched leaves
  the latch set, because the block that could clear it no longer runs.
- The same happens if the grip is released while a menu is open: the block is skipped
  (`QuestZDoom:VrInputDefault.cpp:121`) but the previous button state is still saved every frame
  (`QuestZDoom:VrInputDefault.cpp:567-568`), so the release is never seen and the latch stays set
  until the grip is pressed and released again with no menu open.

The grip threshold is 0.5 of the analogue grip (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:463-464`).

### 7.2 What the latch changes

| Effect | Lines |
|---|---|
| Main-hand yaw and pitch become the direction from the main controller to the off controller; roll stays the controller's | `QuestZDoom:VrInputDefault.cpp:163-176` |
| So `AttackAngle`, `AttackPitch`, the hand matrix and every shot follow the line between the hands | `hw_openxrdevice.cpp:587-590`, `:455-456` |
| `AttackPos` and all `Offhand*` fields are unchanged | `QuestZDoom:VrInputDefault.cpp:147-155`, `:183-195` |
| `WF_TWOHANDSTABILIZED` is ORed into `player.WeaponState` at every psprite state change | `src/playsim/p_pspr.cpp:512-515` (cleared with the other ready bits at `:500-510`) |
| The off-hand weapon is not readied and cannot fire | `wadsrc/static/zscript/actors/inventory/weapons.zs:415-418`; `wadsrc/static/zscript/actors/player/player.zs:393-396`, `:426-429` |
| The off-hand weapon's layers are not drawn | `src/rendering/hwrenderer/scene/hw_weapon.cpp:832-835`, `:917` |
| A second, weaker pulse goes to the off hand on every shot | `src/playsim/p_map.cpp:4771-4774`, `:5700-5703`; `src/playsim/p_mobj.cpp:7557-7561` |
| The off-hand grip stops sending its "grip + grip" key | `QuestZDoom:VrInputDefault.cpp:480-483` (sent only with `vr_two_handed_weapons` off) |

There is no position smoothing, no recoil compensation and no angle filtering in the latch or anywhere
else in the wrapper: the angles are computed fresh from the two poses each frame
(`QuestZDoom:VrInputDefault.cpp:163-176`). "Stabilisation" here means only that two points define the
aim line.

**The latch does not care what the player holds.** No weapon flag is consulted in
`QuestZDoom:VrInputDefault.cpp:131-142`. It fires for a pistol, for an empty main hand, and for a mod's
gesture that brings the hands together with the off-hand grip pressed. `+WEAPON.TWOHANDED` is a
different thing: it only decides which weapons can be held together (§4.5).

### 7.3 Reading it from script

```
bool RSIsTwoHanding(PlayerInfo p)
{
    return (p.WeaponState & WF_TWOHANDSTABILIZED) != 0;
}
```

`WeaponState`: `player.zs:3073`; the bit: `wadsrc/static/zscript/constants.zs:1242`. Limits:

- The bit is refreshed only when a weapon layer changes state (`p_pspr.cpp:499-515`), so it can lag
  the real latch by the length of the current weapon state. With no weapon at all it never updates.
- A mod cannot clear the latch. Clearing the bit in `WeaponState` lasts until the next state change.
- It comes from a machine-local global, read inside the playsim. In a netgame it differs between
  machines (`22_NETPLAY_SYNC` §7.3).
- The off-hand **grip is not a ticcmd bit** and is readable only through a bind. With the main-hand
  grip not held, the off grip sends `KEY_PAD_RTHUMB` (`QuestZDoom:VrInputDefault.cpp:442-445`, no
  latch or cvar test), which a bind can turn into a button, even on the press that trips the latch.
  With the main-hand grip held it sends its "grip + grip" key only when `vr_two_handed_weapons` is off
  (`:480-483`). See `21_INPUT` §9.2.

### 7.4 Designing around it

- A mechanic that wants the hands close with the off grip held (bow, pump, two-hand sword, steering
  wheel under 0.5 m across) will trip the latch for every player who has the default setting. The mod
  cannot switch `vr_two_handed_weapons` off from play code (`24_CVARS` §6.1); it can only show the
  option. While tripped, an off-hand weapon is dead and the main-hand angles point at the off hand.
- Positions stay honest. A mechanic driven only by `AttackPos` and `OffhandPos`, with no off-hand
  weapon, is unaffected except that `AttackAngle`/`AttackPitch` change meaning. Use `AttackRoll` and
  the two positions while `WF_TWOHANDSTABILIZED` is set.
- Use the off-hand **trigger** (`BT_OFFHANDATTACK` when bound) rather than the grip for "hold" inputs.

### 7.5 Off-hand weapons

The system is stock: `+WEAPON.OFFHANDWEAPON` routes a weapon to `player.OffhandWeapon` and to layer
`PSP_OFFHANDWEAPON` (`player.zs:1977-1998`); each hand has its own ready, fire and button checks
(`player.zs:466-476`, `:2861`); attack functions pick the hand from the calling weapon
(`stateprovider.zs:130-140`). The surface is in §4.5; input is in `21_INPUT` §4; layer ownership and
models are in `11_HUD_MODELS`. What this report adds is the latch above and the mirror rule: the left
controller's sprite and model are mirrored unless the weapon sets `+WEAPON.NOAUTOREVERSE`
(`hw_vrmodes.cpp:461-469`).

---

## 8. Haptics

### 8.1 The two channels

**Controller vibration.** `VRMode::Vibrate(duration, channel, intensity)` is a virtual with an empty
default (`src/common/rendering/hwrenderer/data/hw_vrmodes.h:94`). Channel 0 is the left controller, 1
the right.

- Quest: `OpenXRDeviceMode::Vibrate` (`hw_openxrdevice.cpp:755-758`) → `QzDoom_Vibrate`
  (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:392-395`) → `TBXR_Vibrate`
  (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:508-525`), which stores a duration in
  milliseconds and an amplitude per hand. `QzDoom_Vibrate` passes `channel + 1` as a bit mask, so
  engine channel 0 reaches the left controller and 1 the right (`QuestZDoom:QzDoom_OpenXR.cpp:394`;
  `QuestZDoom:OpenXrInput.cpp:510-513`); the duration is truncated to whole milliseconds (`TBXR_Vibrate`
  takes an `int`, `:508`) and the amplitude is stored unclamped (`:522`). `TBXR_ProcessHaptics` runs once a frame from
  `TBXR_FrameSetup` (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2001`) and calls
  `xrApplyHapticFeedback` with that amplitude, the remaining time and a fixed frequency value of 3000
  (`QuestZDoom:OpenXrInput.cpp:533-549`), counting the time down by frame time (`:551-557`) and calling
  `xrStopHapticFeedback` when nothing is left (`:559-566`).
- PC: `OpenVRMode::Vibrate` (`src/rendering/gl/stereo3d/gl_openvr.h:121-124`) →
  `OpenVRHaptics::Vibrate` (`gl_openvr.cpp:517-527`), pumped by `ProcessHaptics` (`:530`).

Rules that follow from the code, both builds:

- **A new pulse on a busy hand is dropped, not queued.** (`QuestZDoom:OpenXrInput.cpp:515-516`;
  `gl_openvr.cpp:519-520`.) A 150 ms shot pulse blocks every other pulse on that hand for 150 ms.
- Resolution is one frame. A 10 ms pulse lasts one frame.
- **`vr_enable_haptics` does nothing on Quest.** Its only reader is the PC pump (`gl_openvr.cpp:532`);
  the search `grep -rn vr_enable_haptics` over the wrapper's `QzDoom/` folder and over
  `hw_openxrdevice.cpp` finds nothing. On Quest a player cannot switch controller vibration off with
  it. `vr_missile_haptic_level` (`hw_vrmodes.cpp:128`) has no reader in either tree.

**Named events for an external haptics app.** `VR_HapticEvent(event, position, intensity, angle,
yHeight)` (`hw_vrmodes.h:97`).

- Quest: lower-cases the name and calls `jni_haptic_event`
  (`QuestZDoom:QzDoom_OpenXR.cpp:379-390`, `:476-488`), which calls the Java method `haptic_event`;
  that forwards to an external haptics service **if one is bound**, otherwise does nothing
  (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:126-139`). The service is a separate
  app; without it these calls have no effect. On the first frame the engine enables the service and
  sends one test event `fire_pistol` (`hw_openxrdevice.cpp:527-532`;
  `QuestZDoom:QzDoom_OpenXR.cpp:364-372`).
- PC: an empty function (`src/QzDoom/qzdoom_common.cpp:65-67`).

The intensity passed is `100 * C_GetExternalHapticLevelValue(name)`, which multiplies the cvar
`ext_haptic_level_<name>` (if such a cvar exists) by `ext_haptic_level_global_intensity`
(`src/common/console/c_cvars.cpp:1442-1453`). The nine cvars are at
`src/playsim/p_actionfunctions.cpp:93-101`.

### 8.2 Every caller in the engine

How built: `grep -rnE "Vibrate\(|VR_HapticEvent\(" src`. All sites were opened.

| # | Site | Trigger | Controller pulse | Named event |
|---|---|---|---|---|
| 1 | `src/playsim/p_map.cpp:4758-4776`, in `P_LineAttack` | the attacker is **any** player pawn and `damage > 0`. Runs before the trace | 150 ms, 0.8, firing hand (`vr_control_scheme < 10` means right-handed; `LAF_ISOFFHAND` flips it). If the latch is on: also 150 ms, 0.6, other hand | `fire_weapon`, position 2 (right) or 1 (left) |
| 2 | `p_map.cpp:5690-5704`, in `P_RailAttack` | source is any player and the rail damage is above 0 | same as 1 (`RAF_ISOFFHAND` flips) | `fire_weapon` |
| 3 | `src/playsim/p_mobj.cpp:7545-7562`, in `P_SpawnPlayerMissile` | the missile passed its spawn check and has a damage function, a damage type or a see sound. **No test that the source is a player** | same as 1 (`ALF_ISOFFHAND` flips) | `fire_weapon` |
| 4 | `src/playsim/p_interaction.cpp:1438-1444`, in the player branch of `P_DamageMobj` | the console player took damage | 200 ms both hands, `0.4 + 0.6 * min(damage,100)/100` | Quest only (`:1445`): `slime`, `fire`, `poison`, `melee`, `fireball`, `shotgun`, `bullet`, chosen by matching the damage type name and the attacker (`:1447-1502`) |
| 5 | `p_interaction.cpp:1924-1933`, in `P_PoisonDamage` | the console player took poison damage | 500 ms both hands, same level formula | the player's `poisontype` name |
| 6 | `src/playsim/p_mobj.cpp:939-947`, in `P_GiveBody` | the console player was healed | 100 ms both hands, `0.4 + 0.6 * amount/100` | `healstation` |
| 7 | `src/rendering/2d/v_blend.cpp:131-142`, in `V_AddPlayerBlend` | `bonuscount` is non-zero **and** `vr_pickup_haptic_level > 0`. Runs for each eye of each frame (`hw_entrypoint.cpp:201`) | 50 ms both hands at `vr_pickup_haptic_level` (default 0.2) | `pickup` |
| 8 | `src/g_statusbar/sbar_mugshot.cpp:343-352` | the mugshot is in its grin state and `bonuscount` is non-zero | 80 ms both hands at `vr_pickup_haptic_level` | `pickup` |
| 9 | `src/rendering/r_utility.cpp:1061-1097`, in `R_SetupFrame` | not paused, a quake affects the camera, `vr_quake_haptic_level > 0` (default 0.8). Per rendered viewpoint | 10 ms, left = `QuakePower(level, intensity X, offset X)`, right = the same for Y | `rumble_front`, `rumble_back` |
| 10 | `src/playsim/p_user.cpp:1291-1304`, `:1362`, top of `P_PlayerThink` | health rose since the last call: `healstation`. Health steady at 1 to 25: `heartbeat` each tic. One static shared by all players | none | as named |
| 11 | `src/gamedata/a_weapons.cpp:104-107`, in `FWeaponSlot::AddWeapon` | a weapon class is added to a slot | none | `pickup_weapon` |
| 12 | `src/playsim/fragglescript/t_func.cpp:2049-2050` | FraggleScript closes a door | none | `doorclose` |

Rows 1 to 3 have no "is this the local player" test. In a netgame a remote player's shot buzzes the
local controllers (`22_NETPLAY_SYNC` §7.3 says the same for row 1).

### 8.3 What a mod can and cannot do

There is no ZScript, DECORATE or ACS function that reaches either channel. Search:
`grep -rni "haptic\|vibrat\|rumble" wadsrc/static/zscript` returns nothing, and neither entry point has
a `DEFINE_ACTION_FUNCTION` (`grep -rn "Vibrate\|HapticEvent" src/scripting src/playsim/p_actionfunctions.cpp`
finds nothing). Console commands do not reach it either (no
`CCMD` in the caller list). So a direct call is a **WALL**; everything below provokes a row of §8.2.

A mod cannot choose the external event name: every name in §8.2 is a literal, or the damage type and
poison type names in rows 4 and 5. A mod can create a cvar named `ext_haptic_level_<name>` in CVARINFO
for a name the engine looks up but does not define (`doorclose`), and the lookup will find it
(`c_cvars.cpp:1445-1450`); that only scales an event the mod cannot fire.

### 8.4 The back doors, checked against the Quest path

**A. `LineAttack` with `LAF_NOINTERACT` (row 1).** HACK, cost S. Re-verified:

- The call order in `P_LineAttack` is: the `WorldHitscanPreFired` event (`p_map.cpp:4718-4721`), then
  the haptic block (`:4758-4776`), then the trace. `LAF_NOINTERACT` is read into a local at `:4724` and
  not tested before the haptic block, so the pulse fires.
- On Quest the pulse goes through `OpenXRDeviceMode::Vibrate` (§8.1). It is real there.
- The caller must be a player pawn (`:4758`) and `damage` must be above 0 (`:4764`).
- With `LAF_NOINTERACT` the function spawns the puff and returns it without damage, sound or blood
  (`:4927-4937`). **A puff actor is always spawned**; give the call a puff class of your own that is
  invisible and removes itself.
- `NullPuff`, the class name used in `99_OVERLOOKED` §1a and `00_CAPABILITIES` §1.6a, is not a stock
  class (search: `grep -rn NullPuff wadsrc src`, no hits). Define one.
- Side effects: every event handler's `WorldHitscanPreFired` and, later, `WorldHitscanFired` sees the
  call (`p_map.cpp:4718`, `:5106`); a handler that returns true from the first cancels it before the
  pulse. The external event `fire_weapon` is sent too. With the latch on the other hand gets 0.6.
- Fixed at 150 ms and 0.8. While it runs, that hand accepts no other pulse.

```
class RSHapticPuff : Actor      // invisible, gone after one tic
{
    States { Spawn: TNT1 A 1; Stop; }
}

// In a PlayerPawn subclass, or called on the pawn from an item:
void RSPulse(PlayerPawn pmo, bool offhand)
{
    int f = LAF_NOINTERACT | (offhand ? LAF_ISOFFHAND : 0);
    pmo.LineAttack(pmo.Angle, 1, pmo.Pitch, 1, 'None', "RSHapticPuff", f);
}
```

(`LineAttack`: `wadsrc/static/zscript/actors/actor.zs:804`; flags: `constants.zs:946` and the
`LAF_` list around it.) "Off hand" follows the player's handedness setting, so `offhand = false` is the
weapon hand, not "right".

**B. `SpawnPlayerMissile` (row 3).** HACK, cost S. Same pulse as A. It needs a missile that passes its
spawn check and has a `SeeSound`, a damage type or a damage function (`p_mobj.cpp:7545-7549`). It works
from any actor, not only a pawn, because the block has no player test; the hand is chosen by
`vr_control_scheme` and `ALF_ISOFFHAND` (`:7552-7553`). It spawns a real projectile, so A is cleaner.
Listed because the October files do not have it.

**C. `A_QuakeEx` (row 9).** HACK, cost S. Re-verified:

- The haptic code is in `R_SetupFrame`, which runs for the main view every frame on Quest
  (`hw_entrypoint.cpp:117`), so the pulses are per frame, not per tic. It also runs for each camera
  texture and for the save picture.
- Intensity X drives the left controller, Y the right (`r_utility.cpp:1086-1091`). Only the
  world-axis intensities are read: a `QF_RELATIVE` quake fills the relative fields instead
  (`src/playsim/mapthinkers/a_quake.cpp:377-387`), and Z and roll are never read, so such quakes do
  not vibrate. The camera must be inside the quake's `tremrad` (`a_quake.cpp:361`). This agrees with
  `17_PARTICLES_FX`. The value is
  `vr_quake_haptic_level * (offset + random in [-intensity, +intensity])`
  (`r_utility.cpp:911-922`). **About half the values are negative** when no wave offset is used, and
  values above 1 are normal (intensity 4 at the default level gives up to 3.2). On
  Quest the number is passed straight to OpenXR as the amplitude, unclamped (`QuestZDoom:OpenXrInput.cpp:541`).
  What the runtime does with a negative amplitude or one above 1 is not in either repo: not settled.
- Each pulse is 10 ms (`r_utility.cpp:1090-1091`) and is dropped if that hand is busy (§8.1), so a
  150 ms pulse from A silences the quake rumble for its length.
- It stops while the game is paused (`r_utility.cpp:1061`) and needs `vr_quake_haptic_level > 0`.
- The view shake is scaled by `r_quakeintensity`, which defaults to 0 (`r_utility.cpp:116`, `:1066`),
  so by default the quake is felt and not seen. A player who raised it gets the shake too.
- The quake's own rules still apply: pass `damrad = 0` to avoid thrust and damage, do not use
  `QF_GROUNDONLY`. Those two points are from `99_OVERLOOKED` §1a and were not re-opened here beyond
  the signature (`actor.zs:1284`).

**D. `player.bonuscount` (row 7).** HACK, cost S. New in this report. `bonuscount` is a writable
`PlayerInfo` field (`wadsrc/static/zscript/actors/player/player.zs:3087`). While it is non-zero the
blend code buzzes both controllers for 50 ms at `vr_pickup_haptic_level` on every eye of every frame
(`v_blend.cpp:131-141`). Setting `player.bonuscount = 1` gives a short both-hands tick. Costs: it is
the pickup flash counter, so the screen flashes the pickup colour unless the player's
`pickup_fade_scalar` is 0, which is its default (`v_blend.cpp:60`, `:144-148`), so by default there is
no flash; strength is the player's setting (0.2 by default, and 0 disables it). The counter drops by
one per tic in `PlayerThink` (`wadsrc/static/zscript/actors/player/player.zs:1801`), so a value of N
lasts N tics; because a busy hand drops new pulses (§8.1), that is a chain of 50 ms pulses lasting
about N/35 seconds, never less than 50 ms. It only works for the player being rendered.

**E. Damage the player (row 4).** HACK, cost M: a both-hands pulse whose strength follows the damage
amount, but it is real damage with pain state, red flash and armour loss. Named only for completeness.

Pick by need: A for a crisp, correctly handed tap; C for a rumble with an envelope; D for a both-hands
tick with no actor spawned.

---

## 9. The view: what script can and cannot do to the VR camera

### 9.1 How the rendered view is built on Quest

Per frame, for the main view (§3.2): `R_SetupFrame` takes position and angles from the camera actor;
then `updateHmdPose` overwrites yaw with `doomYaw`, and pitch and roll with the HMD's, when a level is
running with no menu and cinema mode is off (`hw_openxrdevice.cpp:735-751`); then each eye adds its
shift: half of `vr_ipd` along the view's right vector, and a height term (`:201-226`). The view matrix
is rebuilt per eye from those angles (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:439-443`,
`src/rendering/r_utility.cpp:734`). The projection comes from the runtime's per-eye FOV
(`hw_openxrdevice.cpp:229-237`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:315-342`).

`doomYaw` is a C++ global with no script access. It changes in exactly two ways: the HMD yaw delta,
snap turn included, is added every frame (`hw_openxrdevice.cpp:739`), and it is re-read from
`r_viewpoint.camera->Angles.Yaw` when the global `resetDoomYaw` is set (`:554-558`).

### 9.2 Yaw: snap the camera from script (EXISTS, cost S)

The resync block (`hw_openxrdevice.cpp:554-566`; PC `gl_openvr.cpp:2492-2504`):

- if the global flag is set (and a level is running), take the camera actor's yaw and clear the flag;
- otherwise, if no level is running, or a menu is open, or the console is down, or the game is paused,
  or **`player->resetDoomYaw` is true**, set the global flag for the next frame.

`player.resetDoomYaw` is writable from ZScript (`player.zs:3060`) and is cleared at the top of each
`MovePlayer` (`player.zs:1344`). Stock code uses exactly this for the 180 turn (`player.zs:1351-1353`).

```
// From an item or handler, in play scope. Turn the VR player to face 'a'.
void RSFace(PlayerPawn pmo, double a)
{
    pmo.Angle = a;                    // direct write: not blocked by the A_SetAngle guard
    pmo.player.resetDoomYaw = true;   // the next frames re-read the render yaw from the pawn
}
```

Gotchas:

- Two frames are involved: one sees the player flag and raises the global, the next applies it. The
  player flag lives until the next tic's `MovePlayer`; the global, once raised, stays raised until a
  frame applies it. So one rendered frame between your write and the next `MovePlayer` is enough. The
  request is missed only when two tics run with no frame between them, that is, when rendering drops
  under 35 frames a second (by code reading). Setting it on two consecutive tics is a cheap safeguard.
- Which tic phase you set it in matters: set it after the pawn's own tick has run (from an item's
  `DoEffect`, or a `WorldTick`), or `MovePlayer` clears it in the same tic before any frame sees it.
- While the flag is true the render yaw is re-read every second frame, so head yaw is partly ignored.
  Keep it to single tics.
- `A_SetAngle` called **by the pawn itself** is ignored in VR (§6.2). Called by another actor with a
  pointer to the pawn it is not, and `AActor::SetAngle` raises the global flag directly
  (`src/playsim/p_mobj.cpp:3717-3720`). The direct field write above is simpler.
- Smooth script turning is this, repeated: 35 small snaps a second, not interpolated. HACK. Expect it
  to feel worse than the stick's own smooth turn, which adds to `snapTurn` every frame
  (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:269-274`).
- **`Weapon.LookScale` and `FOVScale` break the link between head and pawn yaw.** The HMD yaw delta
  goes to the pawn through `G_AddViewAngle`, which scales it by the ready weapon's `FOVScale` and
  `LookScale` when they are positive (`src/g_game.cpp:922-940`, `:983-991`). The render yaw gets the
  unscaled delta (`hw_openxrdevice.cpp:739`). `A_ZoomFactor` sets `FOVScale`
  (`wadsrc/static/zscript/actors/inventory/weapons.zs:510`). So with a zoomed weapon, or one with
  `LookScale` other than 1, turning the head turns the pawn by a different amount than the view, and
  `Angle` drifts away from where the player looks until the next resync. By code reading; confirm on
  a device. For VR weapons call `A_ZoomFactor` with flag 2, which stores the factor negated
  (`weapons.zs:506-510`) and so skips the scaling, and leave `LookScale` alone.

The player's own turning: snap when `vr_snapTurn` is above 10, smooth when it is 10 or less
(`QuestZDoom:VrInputDefault.cpp:269-295`); each snap also raises `resetDoomYaw` (`:278`, `:288`).
With `vr_snapTurn` 0 the stick's left and right become bindable keys instead (`:322-331`).

### 9.3 Pitch and roll: WALL

On Quest the rendered pitch and roll are overwritten from the HMD every frame
(`hw_openxrdevice.cpp:740-741`); on PC the same assignment is in `OpenVRMode::updateHmdPose`
(`gl_openvr.cpp:1414`). Nothing script-side feeds them. `A_SetPitch` on the VR player is ignored
(§6.2), and writing `Pitch` directly changes the pawn's aim pitch for non-hand code but not the view.
`A_SetRoll` on the player's own pawn is ignored on every build (`src/playsim/p_actionfunctions.cpp:2966-2971`).

The pawn's `Pitch` follows the HMD through `cmd.pitch` (`hw_openxrdevice.cpp:731`), but
`G_AddViewPitch` zeroes it on maps that disallow freelook (`src/g_game.cpp:942-951`). On such a map
the pawn's `Pitch` stays 0 while the player looks up and down. Do not use `Pitch` as "where the head
points" without checking; nothing else exposes head pitch to script.

### 9.4 Position: view height and `ViewPos` (EXISTS)

The view position is the stock one (camera actor, `player.viewz`, bob, `ViewPos`) plus the eye shift.
The vertical part of the shift is `head height in map units - H` with `H` from §5.2
(`hw_openxrdevice.cpp:219`). With the crouch button on that is "real head height minus the class's
`ViewHeight`", so a tall player sees from a little above `viewz` and a seated one from below it;
`vr_height_adjust` is the player's correction.

So anything a mod does to `player.viewheight` or `viewz` moves the VR camera by the same amount, and
the hands with it (§5.2). A `ViewPos` offset moves the position as on a flat screen, since it is
applied in `R_SetupFrame` before the VR code runs; its angle options and `VPSF_ORTHOGRAPHIC` have no
effect on the Quest main view, because yaw, pitch, roll and the projection are all replaced afterwards
(`hw_openxrdevice.cpp:740-750`, `:229-237`). The `ViewPos` position claim is by code reading of the
order in `hw_entrypoint.cpp:117`, `:143`, `:182`; the `ViewPos` code itself was not walked for this
report.

### 9.5 Camera on another actor (EXISTS, with limits)

With `player.camera` (or `SetCamera`) on a non-player actor, on Quest:

- position follows that actor (stock `R_SetupFrame`);
- pitch and roll still come from the HMD, and yaw is still `doomYaw`: the camera actor's own `Angle`
  is **not** used until something raises the global `resetDoomYaw` (a menu opening and closing, a
  pause, a teleport of any player, `SetAngle` on a player pawn; §6.4). After that resync the yaw base
  is the camera actor's angle (`hw_openxrdevice.cpp:556`), and head turns add to it;
- `player.resetDoomYaw` no longer works as the trigger, because the flag is read from the camera's
  player, which is null (`hw_openxrdevice.cpp:551`, `:561`). To force the resync from script, change a
  player pawn's yaw from another actor with `A_SetAngle(newAngle, 0, AAPTR_PLAYER1)`: that reaches
  `AActor::SetAngle`, which raises the global when the yaw changes (`p_mobj.cpp:3699-3720`). HACK;
- the hand fields freeze, no weapons are drawn in the hands (`GetHandTransform` returns false,
  `hw_openxrdevice.cpp:434-435`, `:481`), room-scale movement and real crouch stop (`:570`);
- the head still turns the pawn through the ticcmd (`:715`, called outside the player test at `:689`);
- the eye-height shift is still applied, taken from the console player (`:218-219`).

A fixed "cutscene camera" therefore works as a position, with the player free to look around from it.
A camera that points where the mod wants is the WALL of §9.3.

### 9.6 Cinema mode

`cinemamode` is a console command on both builds (`hw_openxrdevice.cpp:776-790`;
`gl_openvr.cpp:2744`), offered as a control row (`wadsrc/static/menudef.txt:908`). On Quest it turns
the screen layer on (`QuestZDoom:QzDoom_OpenXR.cpp:107-110`): the game is shown flat on the quad of
§10.2, view angles come from the pawn instead of the HMD (`hw_openxrdevice.cpp:735`, `:173-181`), and
the main stick adjusts yaw and pitch (`QuestZDoom:VrInputDefault.cpp:108-118`;
`QuestZDoom:QzDoom_OpenXR.cpp:218-220`). In this mode script pitch and yaw do reach the picture, as on
a flat screen. A mod cannot switch it on from play code: it is a console command, and only the player
runs those (`24_CVARS` §8). Leaving cinema mode raises `resetDoomYaw` (`hw_openxrdevice.cpp:785-789`).

### 9.7 FOV and zoom: WALL

The Quest eye projection ignores the `fov` argument and uses the runtime's per-eye FOV
(`hw_openxrdevice.cpp:229-237`); the PC one returns the SDK's matrix (`gl_openvr.cpp:817-822`).
`FRenderViewpoint::SetFieldOfView` is compiled to a no-op and `GetFieldOfView` returns the headset
value in both VR builds (`src/rendering/r_utility.cpp:185-198`). `player.FOV`, `DesiredFOV`,
`SetFOV` and `A_ZoomFactor` change nothing the player sees in the headset. `A_ZoomFactor` still has
the side effect in §9.2. A scope has to be built another way (a camera texture on a model is the usual
one; `12_MODEL_LOOKS` §11).

### 9.8 Quake

`A_Quake` and `A_QuakeEx` compute offsets and roll scaled by `r_quakeintensity`
(`r_utility.cpp:1066-1082`), default 0 (`:116`). With the default nothing moves. If the player raises
it, the **position** offsets apply in VR; the roll is overwritten by the HMD roll afterwards on Quest
(`hw_openxrdevice.cpp:740`). A mod cannot set that cvar from play code. Treat screen shake as
unavailable and use the haptic side (§8.4 C).

---

## 10. HUD, menus and 2D in VR

Everything drawn with `Screen`, the status bar, `RenderOverlay`, `RenderUnderlay`, the automap and the
console goes into one 2D command list per frame. In VR that list is drawn once per eye by `Flush`
(`src/common/rendering/gl/gl_postprocess.cpp:126-152`; `src/common/rendering/gles/gles_postprocess.cpp:122-148`).
Where it lands depends on whether the screen layer is on.

### 10.1 During play: the HUD quad

Level running, no menu, not cinema mode: `Flush` calls `AdjustHud` (`gles_postprocess.cpp:134-137`),
which replaces the 2D projection with `getHUDProjection` and an identity view matrix
(`hw_openxrdevice.cpp:325-340`). The matrix (`:268-316`) places the 2D pixel rectangle on a quad:

| Step in the matrix | Cvar (default) | Lines |
|---|---|---|
| per-eye horizontal shift, half `vr_ipd` times a factor | `vr_hud_stereo` (1.4) | `hw_openxrdevice.cpp:273-274`; `hw_vrmodes.cpp:132` |
| optional counter-roll so the quad stays level | `vr_hud_fixed_roll` (true) | `hw_openxrdevice.cpp:284-287`; `hw_vrmodes.cpp:136` |
| tilt about the horizontal axis | `vr_hud_rotate` (10 degrees) | `hw_openxrdevice.cpp:289`; `hw_vrmodes.cpp:134` |
| optional counter-pitch so the quad stays at the horizon | `vr_hud_fixed_pitch` (false) | `hw_openxrdevice.cpp:291-294`; `hw_vrmodes.cpp:135` |
| distance from the eyes | `vr_hud_distance` (1.0 m) | `hw_openxrdevice.cpp:299-300`; `hw_vrmodes.cpp:133` |
| size | `vr_hud_scale` (0.25) | `hw_openxrdevice.cpp:301-305`; `hw_vrmodes.cpp:131` |
| pixel coordinates to the quad | `SCREENWIDTH`, `SCREENHEIGHT` | `hw_openxrdevice.cpp:308-309` |

Facts a mod needs:

- **It is head-locked.** The view matrix is identity (`hw_openxrdevice.cpp:335`), so the quad moves
  with the head. With the defaults it is level in roll and tilted 10 degrees.
- **All 2D shares it.** A `RenderOverlay` drawing, an SBARINFO bar and a ZScript status bar all land
  on the same quad, in the same pixel space as on a flat screen. There is no way to put one mod's
  drawing on a different quad, in the world, or on a hand: that is a WALL for `Screen` drawing. Use an
  actor, or a psprite layer (hand-locked; `11_HUD_MODELS`).
- **The player owns its size and distance.** At the defaults it is a small panel a metre away. Design
  2D so it reads small, and do not rely on screen edges being in peripheral vision.
- The automap uses a second set of the same six cvars, `vr_automap_*`, unless `vr_automap_use_hud` is
  on (`hw_openxrdevice.cpp:262-266`; `hw_vrmodes.cpp:139-145`). Defaults differ: scale 0.4, tilt 13,
  fixed pitch on.
- During the scene render `screenblocks` is forced to 12 and restored before the status bar is queued
  (`hw_openxrdevice.cpp:541-544`, `:761-765`; `hw_entrypoint.cpp:211`), so the 3D view always fills
  the eye; which HUD variant `D_Display` then picks follows the player's real `screenblocks`
  (`src/d_main.cpp:1094-1117`).
- What `SCREENWIDTH` and `SCREENHEIGHT` are on a Quest (the size of the 2D pixel space) was not traced
  here. It belongs to `19_HUD_UI`; listed under Not settled.

Hook timing for `RenderOverlay` and `RenderUnderlay` is in `15_EVENTS` §5.10.

### 10.2 Menus and every non-level screen: the screen layer

The screen layer is on when the game is not in a level, or a menu is open, or cinema mode is on
(`hw_openxrdevice.cpp:541-549`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:107-110`).
Then:

- `Flush` skips `AdjustHud` (`gles_postprocess.cpp:134`), so the 2D is drawn 1:1 over the eye buffer,
  on top of the scene if there is one.
- `TBXR_submitFrame` sends one **quad layer** instead of the stereo projection layer
  (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2121`, `:2150-2179`): the left eye's image
  (`:2162`), 4.0 m wide and 4.5 m high (`:2176`), centred 1.0 m above the floor (`:2171`), 4 m from
  the head (`QuestZDoom:QzDoom_OpenXR.cpp:112-115`), facing the direction the head had when the layer
  came on (`playerYaw` stops following the HMD while the layer is on,
  `QuestZDoom:QzDoom_OpenXR.cpp:187-195`; `QuestZDoom:TBXR_Common.cpp:2170-2174`).

So a menu over a level shows the game as a flat picture on a big screen with the menu on it. Title
screens, intermissions, finales, cutscenes and the full console are always on that screen. A mod's
ZScript menu, intermission or `ScreenJob` is a flat-screen design shown at that size; nothing VR-specific
is needed, and nothing VR-specific is available.

While a menu is open the hand fields hold the body-centred fallback, not the hands, and
`HmdPosition` keeps tracking (§3.5); menu input is in `21_INPUT` §11.1.

On PC the equivalent is the SteamVR overlay with the `vr_overlayscreen*` cvars
(`gl_openvr.cpp:1175-1195`; `src/QzDoom/qzdoom_common.cpp:78-81`). **Those cvars have no reader on
Quest**: the Quest test is the two-term one above, and the quad's size and place are literals.

### 10.3 Things that cover the whole eye, not the quad

- **The screen blend** (damage red, pickup flash, powerup tints, `player.fixedcolormap` effects,
  sector colours under water): drawn per eye straight after the scene with a pixel-space projection
  over the whole eye buffer (`hw_entrypoint.cpp:200-201`; `hw_openxrdevice.cpp:342-361`).
- **`Screen.Dim`** (`wadsrc/static/zscript/engine/base.zs:558`): in VR its quad is tagged "outside 2D"
  (`src/common/2d/v_draw.cpp:1740-1742`) and drawn in the first of the two 2D passes, before the HUD
  projection is set (`gles_postprocess.cpp:129-133`;
  `src/common/rendering/hwrenderer/hw_draw2d.cpp:125-132`). It covers the eye in eye-buffer pixels.
  This is the one `Screen` call that gives a full-view fade in the headset. EXISTS, cost S. Its
  `x, y, w, h` are then eye-buffer pixels, not HUD pixels; passing the full `Screen.GetWidth()` by
  `GetHeight()` is the safe use. Whether that rectangle covers the whole eye buffer depends on the
  unsettled 2D size above.

### 10.4 Crosshair

`DBaseStatusBar::DrawCrosshair` returns at once in VR (`src/g_statusbar/shared_sbar.cpp:999-1003`).
The stock Quest install loads a laser-sight mod instead (`QuestZDoom:assets/commandline.txt:1`), which
registers its own event handler; a mod that wants an aim aid should expect that one to be present and
should draw its own in the world along `AttackDir` if it needs something different.

### 10.5 Teleport marker

In teleport mode the engine draws the player's own sprite at the target point
(`src/rendering/hwrenderer/scene/hw_sprites.cpp:855-858`; target from `hw_openxrdevice.cpp:506-518`).
A custom player class's sprite appears there.

---

## 11. Rendering in VR that affects a mod

| Topic | Fact | Lines |
|---|---|---|
| Eye loop | The whole scene is rendered twice, once per eye, in sequence. No multiview: each eye has its own swapchain with array size 1 | `src/rendering/hwrenderer/hw_entrypoint.cpp:146-209`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:584`, `:747-755` |
| Eye separation | half of `vr_ipd` (default 0.064 m) times `vr_vunits_per_meter`, along the view's right vector | `hw_openxrdevice.cpp:212-214`; `hw_vrmodes.cpp:78` |
| World scale | `vr_vunits_per_meter` changes eye separation, hand reach and HUD distance together; it is the player's "how big is the world" setting | `hw_openxrdevice.cpp:212`, `:442`, `:278-280` |
| Projection | per eye, from the runtime's FOV; engine FOV ignored | `hw_openxrdevice.cpp:229-237` |
| Resolution | eye buffer = the runtime's recommended size times `--supersampling`. Unset means 1.25; values above 1.5 are cut to 1.5; the stock profiles pass 1.0 | `QuestZDoom:TBXR_Common.cpp:1486-1487`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:266-274`, `:587`; `QuestZDoom:assets/profiles/commandline_Doom.txt:1` |
| `--msaa` | sets the sample count of the **swapchain framebuffer** (default 2; profiles pass 1). The scene is not rendered into that framebuffer: each finished eye texture is drawn into it as one textured quad. So this option antialiases a full-screen quad, not the scene's edges (by code reading) | `QuestZDoom:QzDoom_OpenXR.cpp:557`, `:590-592`; `QuestZDoom:TBXR_Common.cpp:56`, `:754`; `hw_openxrdevice.cpp:239-260` |
| Scene MSAA | backend 0: the `gl_multisample` cvar. Backend 2 (GLES): none, by its own comment | `src/common/rendering/gl/gl_renderbuffers.cpp:37`, `:143`; `src/common/rendering/gles/gles_renderbuffers.cpp:567-568` |
| Refresh rate | `--refresh` asks the runtime for a rate on Meta headsets | `QuestZDoom:QzDoom_OpenXR.cpp:88-97`, `:288-291`, `:597` |
| Post-process | runs per eye inside the eye loop | `hw_entrypoint.cpp:198`; which targets run is in `12_MODEL_LOOKS` §12 |
| Weapon sprites | drawn **inside the 3D scene** on Quest, each sprite quad placed by the hand matrix; scale `0.000625 * vr_weaponScale * vr_2dweaponScale`; `psp.x`/`psp.y` act inside that plane | `hw_openxrdevice.h:81`; `src/rendering/hwrenderer/scene/hw_drawinfo.cpp:1069-1072`; `hw_openxrdevice.cpp:406-418`; `src/rendering/hwrenderer/scene/hw_weapon.cpp:256` |
| Weapon sprites as thick slabs | weapon-layer sprites can be extruded into 3D in VR, by the player cvar `r_PlayerSprites3DMode` | `hw_weapon.cpp:139-144`; `src/rendering/r_utility.cpp:112` |
| Weapon models | hand matrix, then scale 0.01 and a fixed offset, MODELDEF scale and offsets, the player's `vr_3dweaponOffset*`, then `vr_weaponScale` | `src/r_data/models.cpp:220-227`, `:244-251`, `:277`; details in `12_MODEL_LOOKS` §10 and `11_HUD_MODELS` |
| Which hand a layer draws in | by the layer's caller: the off-hand weapon's layers go to the off hand, everything else to the main hand | `hw_weapon.cpp:256`; `models.cpp:221` |
| Hand matrix frame | built from the interpolated eye position, minus `H`, plus the hand offset; so drawn hands and `AttackPos` can differ by the pawn's interpolation in X and Y on Quest | `hw_openxrdevice.cpp:440-448` against `:593-594` |
| Weapon bob | none in VR (§6.4) | `src/playsim/p_pspr.cpp:693-698` |
| Camera textures and save picture | rendered mono, and their `SetUp` rewrites the VR fields with the fallback (§4.4) | `hw_entrypoint.cpp:401`, `:304`, `:142-143` |
| Wipes | none in VR | `src/d_main.cpp:1020` |
| Portals and mirrors | no VR-specific code in the portal, wall, flat or sky renderers (search `grep -c "vrmode\|IsVR\|VRMode\|vr_"` on `hw_portal.cpp`, `hw_walls.cpp`, `hw_flats.cpp`, `hw_sky.cpp`: 0 each). They render per eye like everything else. The one VR hook is that crossing a line portal raises `resetDoomYaw` | `src/playsim/p_map.cpp:2694` |
| Cost | everything doubles; see fact 5 of `12_MODEL_LOOKS` §1 | |

---

## 12. `vr_` cvars: behaviour that matters for mod design

The full table of all 59, with type, default and Quest readers, is `24_CVARS` §10. Not repeated. The
points below were re-derived here because a design depends on them.

| Cvar (default) | What a mod must know | Lines |
|---|---|---|
| `vr_mode` | forced to 15 on Quest; a mod cannot test "VR off" there. Use `PlayInVR` | `hw_vrmodes.cpp:56-61` |
| `vr_two_handed_weapons` (true) | the latch of §7 is on for everyone by default | `hw_vrmodes.cpp:119` |
| `vr_crouch_use_button` (true) | decides the meaning of hand Z and of the eye height (§5.2), and whether real crouching changes `crouchfactor` | `hw_vrmodes.cpp:122`; `hw_openxrdevice.cpp:158-171`, `:574-583` |
| `vr_momentum` (false), `vr_momentum_threshold` (1) | ground velocity is wiped each tic; any knockback, dash or conveyor design must set `player.keepmomentum` or work with direct position changes | `hw_vrmodes.cpp:120-121`; `player.zs:1374-1388` |
| `vr_recoil` (false) | `A_Recoil` and `A_ChangeVelocity` on the player do nothing by default, on every build | `src/playsim/p_actionfunctions.cpp:90`, `:1294`; `actions.zs:77` |
| `vr_vunits_per_meter` (34), `vr_height_adjust` (0) | the scale and offset inside every hand position; player-set | `hw_vrmodes.cpp:94-95` |
| `vr_weaponRotate` (-30) | tilts the hand **angles** (and so every shot); doubled on PC | `hw_vrmodes.cpp:106`; `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:159`; `gl_openvr.cpp:1330` |
| `vr_weaponScale` (1.02), `vr_2dweapon*`, `vr_3dweapon*` | drawing only; not in `AttackPos` | `hw_openxrdevice.cpp:410-415`; `src/r_data/models.cpp:251`, `:277` |
| `vr_control_scheme` (0) | under 10 is right-handed, 10 and up left-handed; decides which controller is "main", the haptic hand, and sprite mirroring | `hw_vrmodes.cpp:96`, `:464-465`; `src/playsim/p_map.cpp:4766` |
| `vr_teleport` (false) | stick movement is zeroed and the pawn jumps from the renderer | `src/g_game.cpp:844-847`; `hw_openxrdevice.cpp:612-652` |
| `vr_snapTurn` (45) | above 10 snap, 10 or below smooth, 0 frees the stick for binds | `hw_vrmodes.cpp:115`; `QuestZDoom:VrInputDefault.cpp:269-295`, `:322-331` |
| `vr_move_use_offhand` (false) | on Quest the move stick is rotated by the off controller's yaw before it reaches the ticcmd; `ThrustAngleOffset` is **not** written on Quest (the block is inside `#if 0`) | `QuestZDoom:VrInputDefault.cpp:197-201`, `:254`; `hw_openxrdevice.cpp:653-664` |
| `vr_pickup_haptic_level` (0.2), `vr_quake_haptic_level` (0.8) | the strength of back doors D and C; 0 disables each | `hw_vrmodes.cpp:126-127` |
| `vr_enable_haptics` (true) | PC only. No effect on Quest | `gl_openvr.cpp:532` |
| `vr_hud_*`, `vr_automap_*` | the HUD quad (§10.1) | `hw_vrmodes.cpp:131-145` |
| `vr_overlayscreen*`, `vr_desktop_view`, `vr_joy_mode`, `vr_use_alternate_mapping` | PC only; no reader in the Quest files | `gl_openvr.cpp:1175-1195`, `:1355`, `:1870` |
| `vr_kill_momentum` | no live reader: its one use is inside `#if 0` | `gl_openvr.cpp:2469-2482` |
| `vr_override_weap_pos`, `vr_render_weap_in_scene` | PC test switches for flat-screen debugging; the first turns `OverrideAttackPosDir` on without VR, with the fallback pose | `hw_vrmodes.cpp:147-148`, `:429`, `:438` |
| not `vr_` but in the same family: `puristmode`, `use_mode`, `use_action_spawn_yzoffset`, `vanilla_melee_attack`, `r_quakeintensity`, `r_PlayerSprites3DMode`, `ext_haptic_level_*` | each changes a VR branch listed in §6, §8 or §9 | `src/g_game.cpp:132`; `src/playsim/p_map.cpp:105`; `hw_vrmodes.cpp:123`; `src/rendering/r_utility.cpp:116`, `:112`; `src/playsim/p_actionfunctions.cpp:93-101` |

All are player settings. A mod can read them by bare name in ZScript and can offer them in a menu; it
cannot write them from play code (`24_CVARS` §6).

---

## 13. Quest against PC

| Topic | Quest standalone | PC |
|---|---|---|
| VR at all | always (`vr_mode` forced, `hw_vrmodes.cpp:58-60`) | only in a build made with `ENABLE_OPENVR` (`src/CMakeLists.txt:418-420`), then `vr_mode 10` |
| Runtime | OpenXR, in the wrapper | OpenVR / SteamVR, in `gl_openvr.cpp` |
| Hand position formula | pawn XY plus offset; Z from the interpolated eye (`hw_openxrdevice.cpp:593-596`) | translation of the hand matrix, which starts at the interpolated eye in all three axes (`gl_openvr.cpp:2527-2529`, `:1282`) |
| `vr_weaponRotate` | as set | doubled (`gl_openvr.cpp:1330`) |
| Pose writes while paused | yes | the screen-layer test includes `!paused` (`gl_openvr.cpp:2343`); the write block's own test is the same as Quest's (`:2506`) |
| Controller vibration | yes; cannot be disabled by cvar | yes; `vr_enable_haptics` gates it (`gl_openvr.cpp:532`) |
| External haptic events | yes, if the service app is installed (§8.1) | no: empty function (`src/QzDoom/qzdoom_common.cpp:65-67`) |
| Damage-type-specific external events | yes (`src/playsim/p_interaction.cpp:1445`) | compiled out |
| Menus | fixed quad layer, literals for size and place (§10.2) | overlay with `vr_overlayscreen*` cvars |
| Desktop mirror | none | `vr_desktop_view` (`gl_openvr.cpp:1355-1386`) |
| `ThrustAngleOffset` (move follows off hand inside `Thrust`) | never written; the stick is rotated instead | written each frame (`gl_openvr.cpp:2605-2609`) |
| Stick movement into the ticcmd | `VR_GetMove` in `G_BuildTiccmd` (`src/g_game.cpp:834-842`, `USE_OPENXR` only) | PC path differs; see `21_INPUT` §9.6 |
| Resolution, MSAA, refresh | launcher command line (§11) | SteamVR settings; not traced |
| Software renderer, Vulkan | not built (`mobile/Android_src.mk:15`; `src/posix/nosdl/glvideo.cpp:120-133`) | built |
| App pause | engine thread blocks in the renderer (§3.5) | not applicable |
| Cinema mode command | yes (`hw_openxrdevice.cpp:776`) | yes (`gl_openvr.cpp:2744`) |

What is the same on both: the script surface (§4), every playsim branch (§6), the HUD quad maths
(`gl_openvr.cpp:986-1046` mirrors `hw_openxrdevice.cpp:268-316`), the latch rule
(`gl_openvr.cpp:1717-1726`), the haptic call sites (§8.2), the `doomYaw` resync.

---

## 14. Netplay and save games

Short version; the analysis is in `22_NETPLAY_SYNC` §7-§8 and `23_SAVEGAMES` §9, and the lines below
were re-opened for this report.

- **Nothing VR is transmitted.** The fields are written by each machine's renderer for its own camera
  player only (§1 fact 2). A remote player's pawn has zero poses, null direction pointers and
  `PlayInVR` false on your machine (`src/playsim/d_player.h:502`).
- **The stock playsim reads them anyway** (§6), so a VR player in a netgame fires from the hand on
  their own machine and from the body on everyone else's. Stock weapons are not sync-safe with a VR
  player. A mod cannot fix that.
- **On the owner's own machine the values are usually rolled back.** Prediction copies the pawn's
  memory and restores it before real tics run (`src/playsim/p_user.cpp:1512-1513`, `:1670`), which
  undoes what the renderer wrote in between. Prediction is skipped in single player
  (`p_user.cpp:1486-1493`).
- **`OverrideAttackPosDir` is only meaningful for the local player in single player.** Elsewhere it
  can be false while the player is in VR, or true while the pose is stale.
- `weaponStabilised` is a per-machine global read in the playsim (`src/playsim/p_pspr.cpp:512`); with
  two VR players it is the local player's latch applied to whoever's weapon changes state.
- Haptic rows 1 to 3 fire for any player's attack (§8.2). Presentation only.
- **Saves:** none of the VR fields are serialised; `OffhandWeapon` is (`p_user.cpp:1762`). After a
  load the pose is zero until the first frame. After a **save** the pose is the fallback for one tic
  (§4.4). `doomYaw` is resynced at level setup (`src/p_setup.cpp:590`).
- Play-scope code that reads a hand must tolerate: zero, the fallback, a stale value, and a one-tic
  jump. The sampler in §5.5 handles the first two by gating on `OverrideAttackPosDir`.

---

## 15. Quest standalone cost (from the code, not measured)

| Thing | Cost | Why |
|---|---|---|
| Reading the fields | S | plain memory reads |
| `AttackDir` / `OffhandDir` | S | builds one 4x4 matrix per call (`hw_vrmodes.cpp:390-415`, `hw_openxrdevice.cpp:431-482`) |
| The VR layer itself per frame | S on the CPU | two `xrLocateSpace` calls for hands, one for the head, one action sync (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:426`, `:441`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1919`) |
| Room-scale movement | S | one `P_XYMovement` per frame (`hw_openxrdevice.cpp:676`); two more calls in teleport mode |
| Stereo | the whole scene twice | `src/rendering/hwrenderer/hw_entrypoint.cpp:146-209`; no multiview |
| Haptic back door A | S | one hitscan trace and one puff actor per pulse |
| Haptic back door C | S | a quake thinker; the haptic work is per frame |
| A camera texture | L, and it rewrites the VR fields mid-frame (§4.4) | `hw_entrypoint.cpp:401` |

---

## The walls (what needs an engine change)

| Wall | Missing piece | Best stock workaround |
|---|---|---|
| A direct vibrate call | no script export of `VRMode::Vibrate` (`hw_vrmodes.h:94`); search in §8.3 | back doors A, C, D (§8.4) |
| Choosing pulse length and strength | the provokable sites pass literals (`src/playsim/p_map.cpp:4768`) or player cvars (`src/rendering/2d/v_blend.cpp:138`) | C gives a noisy envelope through quake intensity |
| Custom external haptic events | every event name is a literal in C++ (§8.2) | none |
| Hand or head velocity | the wrapper drops it (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:448`); no field | difference positions per tic |
| Sub-tic hand history | only the last frame's pose is kept (§3.4) | none; test the chord between two samples |
| Head orientation in script | `hmdorientation` has no export; the pawn's `Angle`/`Pitch` are a one-tic-late copy, and `Pitch` is zeroed on no-freelook maps (`src/g_game.cpp:942-951`) | use `Angle` for yaw; none for roll |
| Head position in map space as a field | `HmdPosition` is raw tracking metres (`hw_vrmodes.cpp:445`) | pawn position and `viewz` (§5.4) |
| Raw grip or trigger analogue values | read in the wrapper only (`QuestZDoom:OpenXrInput.cpp:463`, `:469`); thresholded at 0.5 | bindable keys, `21_INPUT` §9 |
| Reading or clearing the two-hand latch directly | `weaponStabilised` is a C++ global with no export; no per-weapon opt-out in the wrapper (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:131-142`) | read `WF_TWOHANDSTABILIZED`; avoid the off-hand grip; offer the cvar in a menu |
| Pitch or roll of the VR camera | overwritten from the HMD (`hw_openxrdevice.cpp:740-741`) | none outside cinema mode; move the world, not the camera |
| Zoom / FOV | projection from the runtime (`hw_openxrdevice.cpp:229-237`) | camera texture on a model |
| World-locked or hand-locked `Screen` drawing; a second HUD quad | one HUD projection for all 2D (`hw_openxrdevice.cpp:325-340`) | actors, models, psprite layers |
| Placing or sizing the HUD quad or the menu screen | player cvars and literals (`hw_openxrdevice.cpp:299-305`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2176`) | none |
| Switching cinema mode from play code | console command only (`hw_openxrdevice.cpp:776`) | a control row the player presses |
| Hand poses of other players; sync-safe VR aiming | nothing is sent (§14) | replicate your own pose with network events, `22_NETPLAY_SYNC` §7.5 |
| Stopping the renderer's fallback write on save and on camera textures | base `SetUp` runs for every non-main view (`hw_vrmodes.cpp:223`, `:437-444`) | gate on `OverrideAttackPosDir`; avoid camera textures if you cannot tolerate it, although within a frame the main view repairs them |
| Recentre from script | `TBXR_Recenter` is called only at renderer start-up and on OpenXR events (`QuestZDoom:TBXR_Common.cpp:1660-1662`, `:1900-1902`, `:1946-1949`) | none |

Side doors searched before writing these: `DEFINE_ACTION_FUNCTION`/`DEFINE_FIELD` for every VR global
(`grep -rn "hmdorientation\|weaponStabilised\|doomYaw\|playerYaw\|snapTurn" src/scripting src/playsim/p_user.cpp src/playsim/p_actionfunctions.cpp`,
no exports), console commands in the two VR device files (`grep -n "CCMD" hw_openxrdevice.cpp gl_openvr.cpp`:
only `cinemamode`), and line specials (none of the haptic or view call sites is reached through one,
by the caller list in §8.2).

---

## Not settled

1. **Null `AttackDir` call.** §4.1 says calling it on an actor that was never the camera player calls
   a null pointer. Read from the code; not run. Test: call `AttackDir` on a monster in a throwaway
   build of a mod and see whether the app dies.
2. **One tic of fallback after a save.** §4.4, by code reading. Test: log `OverrideAttackPosDir`,
   `PlayInVR` and `AttackPos` each tic across an autosave and a quicksave, with `storesavepic` on and
   off.
3. **Negative or above-1 amplitude from the quake route.** What the Quest runtime does with a
   negative `amplitude`, or one above 1, in `xrApplyHapticFeedback` is not in either repo. Test: `A_QuakeEx` with only X set and
   feel whether the left controller buzzes steadily or about half the time. Using `QF_WAVE` so the
   offset keeps the value positive may avoid the question; not checked.
4. **`player.resetDoomYaw` at low frame rates** (§9.2): by code reading it is missed only under 35
   frames a second. Test: script turns under heavy load.
5. **`LookScale` / `FOVScale` drift** (§9.2). Test: a weapon with `Weapon.LookScale 0.5`; turn the head
   90 degrees and compare `Angle` with where the view points.
6. **`H` cached in a static** (§5.2). Test: two player classes with different `Player.ViewHeight` in
   one session; compare hand height.
7. **The size of the 2D pixel space on Quest** (`SCREENWIDTH` by `SCREENHEIGHT`), and so how
   `Screen.Dim` rectangles map to the eye buffer (§10.3). Needs `19_HUD_UI` to trace
   `screen->GetWidth()` on the Quest framebuffer.
8. *(Settled in verification: `bonuscount` drops by one per tic, `player.zs:1801`; see §8.4 D.)*
9. **Wrapper `--msaa`** (§11): read as having no effect on scene edges. A device comparison of
   `--msaa 1` and `--msaa 4` would confirm.
10. **`ViewPos` in VR** (§9.4): position effect inferred from call order; the `ViewPos` code was not
    walked.
11. **PC-side details** not traced: how the OpenVR path fills stick movement, and SteamVR resolution.
    `21_INPUT` §9.6 has the input part.
12. **`ToXrTime`** (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:542`): its definition is
    not in the checked-out wrapper sources (search `grep -rn "ToXrTime"` over every `.c`, `.cpp` and
    `.h` in the wrapper checkout finds only the call), so the exact unit conversion of the pulse
    length was not read.
13. **The Java side of the external haptics service** beyond the forwarding call: which apps
    implement it, and which event names they know, are outside both repos.

---

## Conflicts with other reports

Against the December reports, found while linking (they were not re-audited line by line):

- `23_SAVEGAMES` §9 describes the VR state after a **load**. It does not mention that a **save**
  rewrites the fields with the fallback for one tic (§4.4 here; `hw_entrypoint.cpp:304`,
  `hw_vrmodes.cpp:223`, `:437-444`). An addition, not a contradiction.
- `21_INPUT` §9.7 ends "The routes a mod can provoke are in `00_CAPABILITIES.md` §1.6-§1.6a". §8.4
  here supersedes that pointer: it adds two routes and corrects the puff class name.
- `22_NETPLAY_SYNC` §7.3 cites the `P_LineAttack` haptic at `p_map.cpp:4758-4772`; this report cites
  the full block as `:4758-4776`. Same code.
- No contradiction found with `24_CVARS` §10 on `vr_enable_haptics`, `vr_overlayscreen`,
  `vr_weaponScale` and `vr_missile_haptic_level`. One contradiction (added in verification):
  `24_CVARS.md:775` gives `vr_kill_momentum` "PC only (`ovr:2470`)", but that line is inside `#if 0`
  (`gl_openvr.cpp:2469-2482`) and it is the cvar's only use, so it has no live reader on either build,
  as §12 here says.
- `23_SAVEGAMES.md:819-820` says poses "freeze" while a menu is open (added in verification). The hand
  fields do not freeze: the base `SetUp` still runs every rendered frame and writes the body-centred
  fallback (`hw_vrmodes.cpp:441-444`); only the rolls keep their last values, and `HmdPosition` keeps
  tracking (§3.5). `30_GAME_FLOW` §19 agrees with this report as of 2026-12-08 01:01; two of its table
  rows (`30_GAME_FLOW.md:2065`, `:2084`) still say the hand fields freeze.

Against the October reports: see the next section.

---

## Corrections this report requires in the older files

Each row: where the old text is, what is wrong, and the corrected statement with citations. Line
numbers are those of the files as they stood on 2026-12-08. Nothing here has been applied.

### `_BASELINE_FACTS.md`

| Old text at | What is wrong | Corrected statement |
|---|---|---|
| `:3` "emawind84 QuestZDoom PC edition" and `:4` "All citations ... are repo-relative" | The Quest build has a second source tree | Add: the Quest native layer is in `github.com/emawind84/QuestZDoom` at tag `qzd17.3`, pulled in by `mobile/Android_src.mk:557-565`; cite it with the `QuestZDoom:` prefix |
| `:13` "This is the whole list. There is nothing else." | Incomplete | Add rows: `Actor.AttackDir` (`actor.zs:858`, wrapper `p_actionfunctions.cpp:5694-5702`); `PlayerInfo.resetDoomYaw`, **writable** (`player.zs:3060`); `WF_TWOHANDSTABILIZED` in `PlayerInfo.WeaponState` (`constants.zs:1242`, `player.zs:3073`); weapon flags `NoHandSwitch`, `NoAutoReverse` (`weapons.zs:99`, `:101`); the off-hand flag constants in §4.5 here |
| `:22` `OffhandDir` row, thunk "—"; `:28` `PlayInVR` row, thunk "—" | There is a native wrapper; there is an export | `src/playsim/p_actionfunctions.cpp:5704-5712`. Add: it returns `(yaw, pitch, 0)` in degrees, Doom convention (pitch positive down), not a direction vector (`:5710-5711`), and calls a null pointer on an actor that was never the rendered player (§4.1). `PlayInVR` is exported at `src/playsim/p_user.cpp:1946` |
| `:41-43` three writer citations | `gl_openvr.cpp:2525-2537` covers the main hand only | Quest: main hand `hw_openxrdevice.cpp:587-596`, off hand `:600-609`. PC: main hand `gl_openvr.cpp:2527-2537`, off hand `:2543-2553`. Fallback on both: `hw_vrmodes.cpp:441-444` |
| `:48-50` "Full 6DOF" list | Units and frames are missing | Add: positions are map coordinates built from the pawn (§5.2); `AttackAngle` is Doom yaw minus 90 and `AttackPitch` is Doom pitch negated (`hw_openxrdevice.cpp:587-590`; `p_map.cpp:6175`); `HmdPosition` is raw tracking metres, one frame late (`hw_vrmodes.cpp:445`) |
| `:57-61` "`OverrideAttackPosDir` ... when it is false you are not in VR" | Too simple | It is also false on the first tic after a load, on the tic after a save with a picture, with `puristmode` on, and for every remote player; and it stays true, with fallback poses, while a menu is open (§4.4). It is only meaningful for the local player. The list (which already has `:5219`) should add `p_map.cpp:6168`, `p_map.cpp:6289`, and `p_mobj.cpp:7331`, `:7374`, `:7476` |
| `:63-67` §1b | Complete it | Add: the Quest wrapper fetches controller velocity and never uses it (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:436-448`) |
| `:92-94` §3 writer sites | Each range is a fragment: `hw_vrmodes.cpp:442-445` is the fallback plus `HmdPosition`; `hw_openxrdevice.cpp:600-603` is the off hand's pitch and yaw only; `gl_openvr.cpp:2549-2552` is the PC off hand's pitch and yaw only | Fallback: `hw_vrmodes.cpp:437-445`. Quest live: `hw_openxrdevice.cpp:587-609`. PC live: `gl_openvr.cpp:2524-2554` |
| `:98-99` "The value script reads is fresh" | True only in single player with no menu | Add the cases of §4.4: fallback with a menu open, fallback for one tic after a save, stale under netgame prediction, zero before the first frame |
| `:107-116` §4 "not reachable from ZScript" / "unproven" | Out of date | Controller vibration is real on Quest (`hw_openxrdevice.cpp:755-758` → `QuestZDoom:.../QzDoom_OpenXR.cpp:392-395` → `QuestZDoom:.../OpenXrInput.cpp:508-569`). `VR_HapticEvent` is an empty stub only on PC (`src/QzDoom/qzdoom_common.cpp:65-67`); on Quest it sends a named event to an external service (`QuestZDoom:.../QzDoom_OpenXR.cpp:379-390`). There is still no script binding, but four call sites can be provoked: `LineAttack`, `SpawnPlayerMissile`, `A_QuakeEx`, `player.bonuscount` (§8.4) |
| `:122` "From `src/QzDoom/VrCommon.h:16-27`" | The lines are `15-25`, and on Quest the header that is actually included is the wrapper's (`QuestZDoom:.../VrCommon.h:8-18`) | Fix the range and add the wrapper header |
| `:123-125` eleven cvars | 11 of 59 | Point to `24_CVARS` §10 and to §12 here |

### `00_CAPABILITIES.md`

| Old text at | What is wrong | Corrected statement |
|---|---|---|
| `:3` "PC edition", `:10-12` "exactly one extra hand pose exposed to script" | Stale | Two tracked hands and a head; and the Quest tree exists |
| `:18-27` the four globals "written in exactly one file" | True of the engine repo only | On Quest they are written in `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:147-176` (main hand) and `:183-195` (off hand) |
| `:35-38` item 2 "There is no OpenXR input code in this tree ... not in this repository" | The code is in the wrapper repo | `xrSyncActions` at `QuestZDoom:.../OpenXrInput.cpp:426`, `xrLocateSpace` at `:441` and `QuestZDoom:.../TBXR_Common.cpp:1919` |
| `:41-43` item 4, `:231`, `:570-571` "`VR_HapticEvent` is an empty function body / stub" | Only on PC. (`:571` also cites `:64`; the function is `:65-67`) | As in the baseline row above |
| `:50` table row "Quest ... absent from this repo ... unverifiable here" | Verifiable now | Hand poses filled by `QuestZDoom:.../VrInputDefault.cpp:147-195`, written to the pawn at `hw_openxrdevice.cpp:587-609` |
| `:52-57` "on a PC build the `gl_openvr.cpp` citations are the operative ones" | The main target is Quest | On Quest the `hw_openxrdevice.cpp` and `QuestZDoom:` citations are the operative ones; the two paths differ in the points of §13 here |
| `:59-65` "what a team must confirm" | Item 1 is settled for the Quest build; item 2 cites the fallback as `hw_vrmodes.cpp:440-444` | `USE_OPENXR` (`mobile/Android_src.mk:15`); item 2's test is still a good first run; the fallback is `hw_vrmodes.cpp:441-444` |
| `:106-108` | same range problem as the baseline `:41-43` | same correction |
| `:126-130` gate statement | same as the baseline `:57-61` | same correction |
| `:136-141` units | Correct, but cited to the PC path | Quest lines: `hw_openxrdevice.cpp:593-596`, `:606-609`, `:572`. Add that on Quest X and Y are measured from the pawn origin and Z from the interpolated eye (§5.2) |
| `:156` "`vr_enable_haptics` ... rumble is available" | The cvar has no Quest reader | PC only (`gl_openvr.cpp:532`); on Quest vibration cannot be turned off by it |
| `:175-177` | same range problem as the baseline `:92-94` | same correction |
| `:216-241` §1.6 | PC-only picture | Replace with §8.1-§8.3 here |
| `:243-273` §1.6a | Correct as far as it goes | Add the Quest facts of §8.4 C: per frame, dropped while the hand is busy, amplitude can be negative or above 1, only non-`QF_RELATIVE` X and Y vibrate (`src/playsim/mapthinkers/a_quake.cpp:377-387`) |
| `:275-297` the `LineAttack` route; `:288` "`NullPuff`" | `NullPuff` is not a stock class; the call always spawns a puff; it also fires `WorldHitscanPreFired`/`WorldHitscanFired` and the external `fire_weapon` event | §8.4 A, with a puff class defined by the mod |
| `:301` "From `src/QzDoom/VrCommon.h:16-27`" | `15-25` | as the baseline row |
| `:506-508` §5 "How much of a script-driven view change actually survives ... is the question" | Settled | Yaw: yes, through `player.resetDoomYaw` (§9.2). Pitch, roll, FOV: no (§9.3, §9.7). Position: yes (§9.4-§9.5) |
| `:599-601` "The 0.50 m is ... (`gl_openvr.cpp:1709-1714`)" | PC citation only | Quest: `QuestZDoom:.../VrInputDefault.cpp:123-128`, `:136` |
| `:604-608` "**It is OpenVR-only in this tree** ... on a Quest/OpenXR build it does not fire today" | **Wrong for Quest** | The Quest wrapper sets `weaponStabilised` at `QuestZDoom:.../VrInputDefault.cpp:131-142`. The latch fires on Quest with the default settings |
| `:609-612` "drive the mechanic from `AttackPos` / `OffhandPos`, which ... `weaponStabilised` never touches" | Half right | Positions are untouched; `AttackAngle` and `AttackPitch` are replaced by the hand-to-hand direction while latched (`QuestZDoom:.../VrInputDefault.cpp:163-176`) |

### `01_MELEE.md`

| Old text at | What is wrong | Corrected statement |
|---|---|---|
| `:16-21` native lines `actor.h:1655`, `:1656`, `:1658`, `:1657`, `:1651`, `:1660` | Each is one line high | `AttackPos` `actor.h:1654`, `AttackPitch` `:1655`, `AttackRoll` `:1657`, `AttackAngle` `:1656`, `OverrideAttackPosDir` `:1652`, `AttackDir` pointer `:1659` |
| `:34` haptics paragraph | PC only; "gated on `vr_enable_haptics`" is PC only | Add the Quest path (§8.1) and that the cvar has no Quest reader |
| `:42` "`VR_GetMove` ... (`src/QzDoom/qzdoom_common.cpp:119-121`)" | That file is not compiled on Quest | Quest: `QuestZDoom:.../QzDoom_OpenXR.cpp:218-220`. The statement itself stands |
| `:67` "**`USE_OPENXR` is not defined anywhere in this tree**" | It is | `mobile/Android_src.mk:15`. The PC conclusion stands; the Quest build is OpenXR |
| `:93` "`HmdPosition` ... from `VR_SetHMDPosition` at `src/QzDoom/qzdoom_common.cpp:93-95`" | PC file | Quest: `QuestZDoom:.../QzDoom_OpenXR.cpp:197-208`, fed from `QuestZDoom:.../TBXR_Common.cpp:1919-1928`. Add: the field is one frame behind the hands (`hw_openxrdevice.cpp:523` before `:525`) |
| `:139` physical lean, `gl_openvr.cpp:1779-1785`, "only the OpenVR path writes these" | PC citation only, and wrong for Quest | Quest: `QuestZDoom:.../VrInputDefault.cpp:212-215`, applied at `hw_openxrdevice.cpp:666-687` |
| `:142`, `:148` early return on a busy channel, `gl_openvr.cpp:519-523` | PC citation only | Quest: `QuestZDoom:.../OpenXrInput.cpp:515-516` |
| `:150-151` quake rumble notes | Add | On Quest the pulses are per frame and the amplitude can be negative (§8.4 C) |

### `99_OVERLOOKED.md` §1a

| Old text at | What is wrong | Corrected statement |
|---|---|---|
| `:116-120` "this is the OpenVR path (`OpenVRHaptics::Vibrate`, `gl_openvr.cpp:517-528`), so it inherits the backend question" | The Quest path is real | `hw_openxrdevice.cpp:755-758` → `QuestZDoom:.../OpenXrInput.cpp:508-569`. Add the per-frame and negative-amplitude notes |
| `:124-129` `LineAttack` route: "`NullPuff`", "no world effect" | `NullPuff` does not exist in stock; a puff is always spawned; hitscan events fire | §8.4 A |
| `:131-132` "Pick by what you need" | Two routes are missing | Add `SpawnPlayerMissile` and `player.bonuscount` (§8.4 B, D) |

### Other October reports (same errors repeated)

| Old text at | Correction |
|---|---|
| `02_VEHICLES.md:57-67` "written by exactly one place ... not in this checkout ... unverified" | Quest writers: `QuestZDoom:.../VrInputDefault.cpp:147-195`, `QuestZDoom:.../QzDoom_OpenXR.cpp:197-208` |
| `03_MECHS.md:44-47`, `07_SHIELDS_PARRY.md:170-175`, `08_BOWS_OFFHAND.md:447` "`weaponStabilised` is written only on the OpenVR path" | Wrong for Quest: `QuestZDoom:.../VrInputDefault.cpp:131-142` |
| `03_MECHS.md:69-71`, `:230-232`, `:667-668`, `07_SHIELDS_PARRY.md:434-438`, `:822-823`, `:902-904` "`QzDoom_Vibrate` ... has no definition in this repo ... unproven" | Defined at `QuestZDoom:.../QzDoom_OpenXR.cpp:392-395` |
| `07_SHIELDS_PARRY.md:439`, `:822`, `08_BOWS_OFFHAND.md:155`, `09_MOVEMENT.md:709`, `10_TIME.md:754`, `04_FLIGHT_6DOF.md:328-329`, `:422`, `:475` "`VR_HapticEvent` is an empty stub" | PC only; real on Quest (§8.1) |
| `08_BOWS_OFFHAND.md:450` W6 "OpenXR path does not populate hand poses in this tree ... launcher glue outside this repo", and `:485` | Not a wall: populated by the wrapper (lines above) |
| `08_BOWS_OFFHAND.md:449` W5 "The offhand grip is consumed entirely in C++ (`gl_openvr.cpp:1718-1726`) and never reaches `cmd.buttons`" | PC citation; on Quest, with the main-hand grip not held, the off grip sends `KEY_PAD_RTHUMB`, which a bind can turn into a button (`QuestZDoom:.../VrInputDefault.cpp:442-445`; §7.3 here), whether or not the press also trips the latch |
| `04_FLIGHT_6DOF.md:105-106` "`ThrustAngleOffset` ... (`gl_openvr.cpp:2601-2610`; `hw_openxrdevice.cpp:655-663`)" | The second citation is inside `#if 0` (`hw_openxrdevice.cpp:653-664`). On Quest `ThrustAngleOffset` is never written; move-by-off-hand rotates the stick in the wrapper (`QuestZDoom:.../VrInputDefault.cpp:197-201`, `:254`). `09_MOVEMENT.md:176` and W4 at `:721` cite only the PC lines and are right for PC; add that `Thrust` has no such bias on Quest |

Any other report that cites `hw_openxrdevice.cpp:655-663` as live code needs the same fix. The search
`grep -n "655-66" surveys/*.md`, over every report, finds it as live code only in
`04_FLIGHT_6DOF.md:106`; `21_INPUT.md:1428` and `26_PHYSICS` (row C6, at `26_PHYSICS.md:1675` on 2026-12-08 01:01) cite it
only to say it is dead code.
