# 25 — What a mod costs on Quest standalone, and what scales with what

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Unprefixed `path:line` is repo-relative in that repo at that tag.

**The Quest native layer:** paths with the prefix `QuestZDoom:` are in the wrapper repo
`github.com/emawind84/QuestZDoom` at its tag `qzd17.3`, whose engine submodule is pinned to engine tag
`qzd17.3`. `QuestZDoom:Projects/Android/jni/QzDoom/<file>:<line>` is written in full the first time in a
paragraph. `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:<lump>:<line>` is a lump inside the bundled laser
sight mod that the stock command line loads.

**The question:** on a Quest standalone running stock QZD 17.3, what does each thing a mod does cost, per
tic, per frame and per eye, what scales with what, and what caps it? This is the budget sheet. It draws on
reports 12 to 30; every line reused from them was opened again for this report.

**How to read this.** Labels as in the rest of the folder: **EXISTS** (shipped, works as is), **BUILDABLE**
(works with mod code), **HACK** (works through a side door with a cost), **WALL** (needs an engine change; the
missing piece is named). Cost is **S / M / L** for Quest standalone: S = a few native calls or one draw per eye;
M = work that grows with a count you control, or a full-screen pass per eye; L = another scene, or work that
grows with the whole level.

**Nothing in this report was run. Every claim comes from reading the source at the tag. Every cost figure is
"from the code, not measured".** No millisecond number below is a measurement; the only numbers are counts,
caps and defaults read from the source, and arithmetic on them. §10 says how to measure each row on a headset.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | See the frame time in the headset | EXISTS (`vid_fps`, in the stock "Quick Menu"); it shows the frame interval, not the work time | S | §9.2 |
| 2 | See tic (thinker) time, per-class tick time, VM time, render CPU time and counts | EXISTS (`stat think`, `profilethinkers`, `stat vm`, `stat rendertimes`, `stat renderstats`, `stat lightstats`, `bench`) | S | §9 |
| 3 | GPU time per pass | EXISTS in code (`stat gpu`); whether the timer query works on the headset is not settled | S | §9.1 |
| 4 | Run profiling commands with no keyboard | BUILDABLE (`+` commands in `commandline.txt`, or a mod menu with `Command` rows); `vid_fps` is in a stock menu | S | §9.3 |
| 5 | Pick the headset refresh rate | EXISTS for the player (`vid_refreshrate`, default 72, stock menus); by code reading the launcher's `--refresh` is overridden by it | — | §3.1 |
| 6 | Raise the CPU or GPU clock level | **WALL**: `--cpu` and `--gpu` are parsed and never read; both levels are always requested as BOOST | — | §6 |
| 7 | Draw both eyes in one pass | **WALL**: two sequential eye passes, one swapchain per eye | — | §7 |
| 8 | Game logic on another core than rendering | **WALL**: one loop on one thread runs tics, then the frame | — | §1, §2.1 |
| 9 | Compiled (JIT) script | **WALL** on Quest: every script runs in the interpreter | — | §1 |
| 10 | Foveated rendering, space warp, dynamic resolution | **WALL**: the wrapper requests none of them | — | §6 |
| 11 | Force culls, lights, particle or decal caps from a mod | **WALL** (all player cvars); BUILDABLE as your own caps in script | — | §5, §8 |
| 12 | Keep a crowd cheap: park, `+NOINTERACTION`, `tics -1`, no script `Tick` | EXISTS | S | §4.1 |
| 13 | Many skeletal models | EXISTS; bones recomputed per draw per eye; 80000 bone matrices per frame in total | M-L | §4.4 |
| 14 | Many dynamic lights | EXISTS only if the player turned `gl_lights` on (default off) | M-L | §4.5 |
| 15 | Portals, mirrors, 3D skyboxes, camera textures | EXISTS; each visible one is another scene | L | §4.6 |

---

## 1. Ten facts that shape every budget

1. **One thread runs the game and the frame, one after the other.** The wrapper starts one native thread
   (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1184`) that runs `AppThreadFunction`
   (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:252`), which calls the engine's main
   (`QzDoom_OpenXR.cpp:296`). The engine loop runs `TryRunTics`, then `D_Display`, in the same iteration
   (`src/d_main.cpp:1314`, `:1317-1320`). Three helper threads exist and none of them runs script (§2.1).
2. **Tics run at 35 a second whatever the display does** (`src/doomdef.h:61`). At 72 Hz that is about 2.06
   frames per tic, at 90 Hz 2.57, at 120 Hz 3.43 (arithmetic). Per-tic costs do not grow with the refresh
   rate; per-frame and per-eye costs do.
3. **A frame that runs a tic must fit the tic and the render in one display period** (13.9 ms at 72 Hz,
   11.1 ms at 90, 8.3 ms at 120; arithmetic). And by default the frames that run no tic spin for as long as
   the last tic took (`r_ticstability`, `src/d_net.cpp:1840`, `:1845-1860`, `:1949-1951`), so every frame
   costs about the same. §3.3.
4. **Everything in the 3D scene is done twice.** The eye loop runs the whole scene, post-process and screen
   blend per eye (`src/rendering/hwrenderer/hw_entrypoint.cpp:146-210`). Each eye has its own swapchain with
   one layer (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:584`, `:747-755`).
5. **On the default backend the CPU waits for the GPU every frame.** With `gl_pipeline_depth` at its default
   0 (`src/common/rendering/v_video.cpp:79`), `Swap` calls `glFinish` after the frame is submitted
   (`src/common/rendering/gl/gl_framebuffer.cpp:303-309`). So CPU time and the GPU time left after submission
   add up instead of overlapping. The GLES backend (`vid_preferbackend 2`) is pipelined instead
   (`src/common/rendering/gles/gles_framebuffer.cpp:125`, `:275-291`). By code reading; confirm on device.
6. **Script is interpreted.** `HAVE_VM_JIT` is not defined for the Android build, so `vm_jit` is a constant
   false cvar (`src/common/scripting/vm/vmframe.cpp:62-64`) and every function runs `VMExec`
   (`vmframe.cpp:293-309`); see `14_ZSCRIPT_LANGUAGE` §15.4 for the build search. The interpreter dispatches
   one computed `goto` per instruction (`src/common/scripting/vm/vmexec.cpp:60-66`) and allocates a VM frame
   per script call (`src/common/scripting/vm/vmexec.h:2314-2331`). **Script cost = instructions executed.**
7. **Most render cost is decided by the player, not the mod.** Distance culls, dynamic lights, post effects,
   backend, refresh rate, supersampling are player cvars or launcher options (§5, §6). A mod must look right
   and stay inside budget with any of them.
8. **The defaults are lean.** Lights off (`src/g_cvars.cpp:76`), bloom, tonemap, lens, FXAA, SSAO off
   (`src/common/rendering/hwrenderer/postprocessing/hw_postprocess_cvars.cpp:30`, `:41`, `:47`, `:53`, `:61`),
   scene MSAA off (`src/common/rendering/gl/gl_renderbuffers.cpp:37`), actors culled past 2000 units and walls
   past 4000 (`src/rendering/hwrenderer/scene/hw_sprites.cpp:763`; `src/rendering/hwrenderer/scene/hw_bsp.cpp:267`).
9. **Nothing in the 3D scene is batched.** Every sprite, particle and VisualThinker is its own draw call per
   eye (`hw_sprites.cpp:297`), and every non-model, non-wall sprite, every particle and every VisualThinker is in
   the sorted translucent list even when solid (`src/rendering/hwrenderer/scene/hw_drawlistadd.cpp:145-148`).
10. **The stock install already runs mod code.** The launcher loads a laser sight mod whose event handler has a
    `WorldTick` (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:mapinfo.txt:3`;
    `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript/m8f_ls_event_handler.zs:40-65`). With its sight
    off (cvar default 0, `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:cvarinfo.txt:1`) that is a few cvar
    lookups per tic; with it on, up to two 4000-unit `LineAttack` traces and puff spawns per tic
    (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript/m8f_ls_event_handler.zs:114-125`). Budget from
    that baseline.

---

## 2. The frame on Quest

### 2.1 Threads

| Thread | What it runs | Citation |
|---|---|---|
| App thread (the one that matters) | the OpenXR session, the whole engine loop: input, tics, script, sound bookkeeping, scene setup, GL submission, `xrWaitFrame` and `xrEndFrame` | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1174-1187`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:252-296`; `src/d_main.cpp:1258-1321`. On Meta runtimes it is marked to the runtime as the application main thread (`QzDoom_OpenXR.cpp:276`; `TBXR_Common.cpp:1060-1070`) |
| BSP worker (one) | while the main thread walks the BSP for one eye, wall, flat, sprite, particle and portal setup jobs are handed to it; the main thread then waits for it (`MTWait`) | pool of one, `src/rendering/hwrenderer/scene/hw_bsp.cpp:60`; on by `gl_multithread`, default true (`hw_bsp.cpp:53`); `hw_bsp.cpp:1060-1075`; the worker polls an empty queue in a loop (`hw_bsp.cpp:128-147`) |
| OpenAL mixer | the software mixer runs inside the OpenSL ES buffer callback, which OpenSL calls on its own thread (by code reading) | `QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/backends/opensl.c:170-176`; backend compiled in by `QuestZDoom:Projects/Android/jni/SupportLibs/openal/include/config.h:10` |
| Stream thread | created on the first streamed sound (music) | `src/common/audio/sound/oalsound.cpp:1266-1269` |

So: **all script, all thinkers, all traces and all draw submission share one core.** The BSP worker only
helps with scene setup, per eye.

### 2.2 One loop iteration, in order

| Step | Where | What happens | Rate |
|---|---|---|---|
| 1 | `src/d_main.cpp:1314` → `src/d_net.cpp:1878-2043` | `TryRunTics`: run every tic that is due (zero, one, or several), or spin (§3.3) | per frame |
| 2 | `d_net.cpp:2017-2037` | per tic: `C_Ticker`, `M_Ticker`, `G_Ticker`, `NetUpdate` | per tic |
| 3 | `src/g_game.cpp:1429`, `:1470`; `src/p_tick.cpp:78-190` | `G_Ticker`: `UiTick`, then `P_Ticker` (below), then `PostUiTick` | per tic |
| 4 | `src/p_tick.cpp:151-162`, `:164`, `:166-168`, `:171`, `:173`, `:178`, `:190` | `P_Ticker`: a walk over every actor to clear interpolation, particles think, players think, `WorldTick`, `RunThinkers`, sector specials, status bar `Tick` | per tic |
| 5 | `src/playsim/dthinker.cpp:144-171` | `RunThinkers`: every thinker in stat lists 32 to 127, fresh ones until none appear, then a second walk over every actor for light rebuilds and effects (`:125-142`, `:162`), then every dynamic light's `Tick` when lights are on (`:163-171`) | per tic |
| 6 | `d_net.cpp:2039` | positional sounds updated | after the tics of this frame |
| 7 | `src/d_main.cpp:405-418` | `D_Render`: lights on or off for this frame, actor interpolation applied, particles and VisualThinkers sorted into subsectors, polyobjects linked | per frame |
| 8 | `src/rendering/hwrenderer/hw_entrypoint.cpp:375-389`, `:391-404` | changed canvas textures redrawn; camera textures that were visible last frame rendered (mono) | per frame |
| 9 | `hw_entrypoint.cpp:117-126` | view set up; shadow map rebuilt if lights and shadowmaps are on | per frame |
| 10 | `hw_entrypoint.cpp:142-143` → `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:521-525` → `QuestZDoom:TBXR_Common.cpp:1934-2005` | VR set-up: **`xrWaitFrame` blocks here** (`TBXR_Common.cpp:1983`), then `xrBeginFrame`, head and hand poses, controller input, haptics (`:1992-2001`); room-scale movement of the pawn (`hw_openxrdevice.cpp:664-688`) | per frame |
| 11 | `hw_entrypoint.cpp:146-210` | **eye loop, twice**: BSP walk and scene (`:185`), player sprites and weapon models inside the scene, portals, translucent pass, post-process (`:198`), screen blend (`:201`), copy to the eye texture (`:209`) | per eye |
| 12 | `src/d_main.cpp:1074-1117`, `:1208` | 2D queued: automap, status bar `Draw`, `RenderUnderlay`, HUD messages, `RenderOverlay`, console, menu, fps and stats | per frame |
| 13 | `src/common/rendering/gl/gl_postprocess.cpp:130-145` | 2D replayed per eye, twice per eye (full-eye pass and HUD-quad pass), the vertex buffer uploaded on each replay (`src/common/rendering/hwrenderer/hw_draw2d.cpp:101-102`) | per eye ×2 |
| 14 | `gl_postprocess.cpp:150` → `hw_openxrdevice.cpp:485-498`, `:239-260` | each eye texture drawn into its swapchain image; `xrEndFrame` (`QuestZDoom:TBXR_Common.cpp:2195`) | per eye, then per frame |
| 15 | `src/common/rendering/gl/gl_framebuffer.cpp:303-309` | backend 0 with the default pipeline depth: `glFinish` | per frame |
| 16 | `src/d_main.cpp:1320` | music update | per frame |

### 2.3 What runs per tic, per frame, per eye

| Runs | What | Grows with |
|---|---|---|
| **Per tic (35 Hz)** | every thinker's `Tick` (actors, VisualThinkers, your `Thinker`s); state changes and their action functions; `WorldTick`, `UiTick`, `PostUiTick`; status bar `Tick`; inventory `DoEffect`; particle think; three walks over all actors (interpolation clear, think, light/effect pass); positional sound update | actors, thinkers, script instructions, particles |
| **Per frame (72 to 120 Hz)** | interpolation of every interpolated actor and sector; particle and VisualThinker subsector sort; camera textures in view; canvases that changed; VR poses and input; room-scale `P_XYMovement`; status bar `Draw`; `RenderOverlay` / `RenderUnderlay`; all 2D queuing; menu `Drawer`; the stat and fps text | refresh rate, visible camera textures, 2D element count |
| **Per eye (twice per frame)** | BSP walk and culling; wall, flat, sprite, particle, model setup; light gathering per lit surface; bone matrices per skeletal draw; translucent sort; every draw call; every portal's nested scene; every post-process pass; the screen blend; every 2D command | visible geometry, visible actors and effects, lights, pixels |

---

## 3. Tics against refresh; late frames

### 3.1 Refresh rate: what is requested, and from where

| Source | What it does | Citation |
|---|---|---|
| Launcher `--refresh N` | accepted if 1 to 120; requested right after the session starts, before the engine runs; only on a runtime whose name contains "meta" | `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:558`, `:595-598`, `:288-291`, `:88-97` |
| Runtime default | at renderer set-up, before `--refresh` is applied, the wrapper asks for the system default (rate 0) on Meta runtimes | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1598`, `:1636-1638` |
| Engine `vid_refreshrate` | archived cvar, **default 72**; on every video start the engine calls the wrapper's `QzDoom_SetRefreshRate` with it, and again whenever it changes | `src/common/rendering/v_video.cpp:191-197`, `:335`; `src/posix/nosdl/glvideo.cpp:213-219` |
| Stock menus | "Refresh Rate" with Auto (0), 60, 72, 80, 90, 120 | `wadsrc/static/menudef.txt:1267`, `:3513`, `:2790-2798` |

**Order, by code reading:** `--refresh` is applied first (`QzDoom_OpenXR.cpp:288-291`, before
`VR_DoomMain` at `:296`), then the engine's video start applies `vid_refreshrate`
(`v_video.cpp:385-401` → `:335`). So **`vid_refreshrate` wins**, and a fresh install runs at 72 Hz whatever
the launcher passes. The stock profiles pass no `--refresh` (`QuestZDoom:assets/profiles/commandline_Doom.txt:1`).
A refused rate prints "Failed to set refresh rate" to the log (`glvideo.cpp:217-218`). The stock Quick Menu's
own advice is "recommended 72Hz" (`wadsrc/static/menudef.txt:3514`).

**For a mod:** the refresh rate is the player's. Design for 72 and check at 90 and 120. Higher rates add no
tics and shrink the period that one tic plus one frame must fit in (fact 3).

### 3.2 How many tics a frame runs

In VR the engine never sleeps for the next tic: `doWait` is forced false (`src/d_net.cpp:1887-1893`). Each
loop it counts the whole tics of real time that have passed (`d_net.cpp:1910`), builds that many input
commands (`d_net.cpp:978-1009`), and runs them back to back (`d_net.cpp:1941-1946`, `:2017-2037`). In steady
state at 72 Hz roughly every second frame runs one tic and the others run none (arithmetic).

Between tics, actors and the view are drawn at an interpolated position: the tic fraction comes from the
clock (`src/rendering/hwrenderer/hw_entrypoint.cpp:361-362`) and is applied to every interpolated object
(`src/d_main.cpp:416`). `cl_capfps` forces the fraction to 1 (`hw_entrypoint.cpp:361`) but cannot make the loop
wait in VR (`d_net.cpp:1887-1893`). So in the headset `cl_capfps` (the stock menu calls it "Lock FrameRate (IF
LOW PERF.)", `wadsrc/static/menudef.txt:1619`) only removes interpolation, by code reading. It saves no frame time.

### 3.3 `r_ticstability`: frames without a tic cost a tic anyway

`r_ticstability` is an archived cvar, default true (`src/d_net.cpp:1840`), and it is in no menu (search
`grep -n ticstability wadsrc/static/menudef.txt`: no hits). Each tic's duration is recorded
(`d_net.cpp:2020`, `:2036`, `:1862-1873`; capped at one second). On a loop where no tic is due, the engine
busy-waits for that duration before drawing (`d_net.cpp:1949-1951`, `:1845-1860`).

What follows, by code reading:

- **The tic's CPU time is paid on every frame, not on every second frame.** A 6 ms tic at 72 Hz leaves
  about 7.9 ms for everything else on every frame (arithmetic).
- It does not change the worst case: a frame that runs a tic already needs tic plus render in one period.
  It makes frame times even, and keeps the core busy on frames that would otherwise idle in `xrWaitFrame`.
- A player can turn it off with `+r_ticstability 0` in `commandline.txt` (the `+` rule is `24_CVARS` §4.2).
  A mod cannot rely on either value.

### 3.4 When a frame is late

| What | Behaviour | Citation |
|---|---|---|
| Frame skipping | none: every loop iteration renders a frame | `src/d_main.cpp:1314-1319` |
| Catch-up | the next loop runs every tic that became due, back to back, before rendering. A 100 ms hitch means three or four tics in one frame (arithmetic), which makes that frame long too | `src/d_net.cpp:1941-1946`, `:2017-2037` |
| Catch-up ceiling | input commands are built at most 17 tics ahead (`BACKUPTICS/2-1`, with `BACKUPTICS` 36); real time past that is dropped, so the game runs slow instead of jumping | `d_net.cpp:1004`; `src/common/engine/i_net.h:20` |
| Pacing | `xrWaitFrame` decides when the next frame starts; a late loop simply calls it late | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1983` |
| Pose prediction | the frame is submitted for the runtime's predicted display time | `TBXR_Common.cpp:2190`, `:2195` |
| `shouldRender` | returned by the wrapper (`TBXR_Common.cpp:2005`) and ignored by the engine, which always renders | `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:525` |
| What the headset shows for a missed frame | decided by the runtime's compositor; neither repo contains it | — |
| Quality fallback | none: eye resolution is fixed at start-up (`TBXR_Common.cpp:1486-1487`); no foveation, space warp or dynamic resolution is requested (§6) | — |

**The spiral to avoid:** a tic so slow that a frame misses, which makes the next frame run two tics, which
misses again. Keep the slowest tic well under one period.

---

## 4. Cost per primitive

How to read the tables: "per tic" is CPU on the one thread, 35 times a second. "Per eye" is paid twice per
frame, at the refresh rate. "Cap" is the hard limit in code, or the default of a player cvar (marked cvar).

### 4.1 Actors, thinkers and script

| Primitive | Per tic | Per eye | Scales with | Cap | Citation |
|---|---|---|---|---|---|
| **Idle actor** (on the floor, state `tics -1`, no script `Tick`) | `Tick` through `VMCall`, which lands on the native function at once; the state countdown is skipped at `tics -1`; visited by the two extra all-actor walks | sprite or model work only if it passes the distance cull and the BSP reaches it | number of actors | none found (`13_ACTORS` §15) | `src/playsim/dthinker.cpp:900-909`; `src/common/scripting/vm/vmframe.cpp:573-576`; `src/playsim/p_mobj.cpp:4498`; `src/p_tick.cpp:151-162`; `dthinker.cpp:125-142` |
| **Ticking actor with a state change** | as above, plus `SetState`: each new state calls its action function through the VM; zero-tic states chain inside the same tic; a state or class with lights flags the actor for a light rebuild at the end of the tic | as above | state changes per tic × action-function cost | 300000 chained states, then the actor is destroyed | `p_mobj.cpp:4500-4506`, `:538-548`, `:613-629`, `:631-635`; `src/gamedata/info.cpp:164-168`; `dthinker.cpp:131-135` |
| **Actor with a script `Tick` override** | one interpreter frame per tic plus your instructions; `Super.Tick()` is the native tick | — | actors × instructions | no instruction limit (`14_ZSCRIPT_LANGUAGE` §15.1) | `dthinker.cpp:900-909`; `src/common/scripting/vm/vmexec.h:2314-2331` |
| **`+NOINTERACTION` actor** | freeze test, position add and relink only | as idle | actors | — | `p_mobj.cpp:3964-3998` |
| **A `Thinker` of your own** | its `Tick` only | none | your count | stat numbers 0 to 127; below 32 never ticks (`13_ACTORS` §9) | `dthinker.cpp:147-160` |
| **Script call in general** | VM frame allocated per call; an empty function returns before a frame is made; native calls made from script are timed outside the VM clock | — | calls × instructions | — | `vmexec.h:2314-2331`; `vmframe.cpp:580-585`; `vmexec.h:891-893` |
| **`ThinkerIterator`** (default lists) | one class test per thinker in stat lists 32 to 127, whatever class you ask for; one object allocated per `Create` | — | all thinkers in the level | — | `dthinker.cpp:936-947`, `:1012-1023`; `src/scripting/vmiterators.cpp:52-55` |
| **`ThinkerIterator`** (one named stat list) | only that list | — | that list | — | `dthinker.cpp:938-946` |
| **`ActorIterator`** (tid) | one of 128 hash chains | — | actors sharing `tid & 127` | — | `src/playsim/actor.h:1682-1695` |
| **`BlockThingsIterator`** | every actor linked into every 128-unit cell the box touches; no distance test | — | cells × actors per cell | — | `src/playsim/p_maputl.cpp:913-921`, `:1046-1054` |
| **`CheckProximity` / `CountProximity`** | a walk over every actor in the level | — | all actors | — | `src/playsim/p_things.cpp:591-597` |
| **`LineTrace`, `LineAttack`, `LineTracer`** | blockmap cells along the ray, collecting line and thing intercepts; `LineAttack` also spawns the puff and deals damage | — | ray length in cells × lines and actors per cell | — | `p_maputl.cpp:1181-1183`, `:1221-1225`, `:1424`; `src/playsim/p_trace.cpp:1095-1097` |
| **`CheckSight`** | one reject-table bit; if that passes, a line walk between the two | — | distance in cells × lines | — | `src/playsim/p_sight.cpp:862-867`, `:914-924` |
| **`Console.Printf`** | on a stock install each line is written to `questzdoom.log` and flushed | — | lines per tic | — | `src/common/console/c_console.cpp:453-455`, `:413-414`; `QuestZDoom:assets/commandline.txt:1` |

`13_ACTORS` §17 lists the work inside one idle actor's tick line by line and the ways to make actors cheaper;
`26_PHYSICS` §18 covers moving actors (one `P_TryMove` per substep).

### 4.2 Effects

| Primitive | Per tic | Per frame / per eye | Scales with | Cap | Citation |
|---|---|---|---|---|---|
| **Particle** (`SpawnParticle`, `A_SpawnParticle`) | native move, fade and one subsector lookup | per frame: grouped by subsector; per eye: one `ProcessParticle` and **one draw call**, always in the translucent list | live particles; size² for fill | `r_maxparticles` **4000** (cvar), 65535 hard; new ones dropped | `src/playsim/p_effect.cpp:284-320`, `:210-230`; `src/rendering/hwrenderer/scene/hw_sprites.cpp:1443-1446`, `:297`; `src/rendering/hwrenderer/scene/hw_drawlistadd.cpp:145-148`; `src/g_cvars.cpp:125-130` |
| **VisualThinker** | its native `Tick` plus any script override | per frame: the whole list walked, and every subsector's list cleared even with none alive; per eye: one draw call, translucent | live count | **none** | `p_effect.cpp:210-224`; `hw_sprites.cpp:1630-1640`; `hw_drawlistadd.cpp:145-148` |
| **Decal** | nothing (an animated decal is one more thinker) | per eye, when its wall is drawn: one draw with its own material bind | visible decals | `cl_maxdecals` **20** (cvar); the oldest is destroyed when the count reaches it | `src/rendering/hwrenderer/scene/hw_decal.cpp:78`, `:99`; `src/g_cvars.cpp:102`; `src/playsim/a_decals.cpp:668-681` |
| **Flat or wall sprite actor** | a full actor tick | per eye: one draw; flat sprites are in the translucent list, wall sprites are not | count | none | `hw_drawlistadd.cpp:140-152` |

`17_PARTICLES_FX` §11 has the per-effect budget table and the "count the draw calls" method for an explosion.

### 4.3 Drawing the world

| Primitive | Per eye | Scales with | Cap | Citation |
|---|---|---|---|---|
| **Sprite** | set-up during the BSP walk (on the worker thread when `gl_multithread` is on), a place in the per-eye sorted translucent list, **one draw call** | visible actors | `gl_sprite_distance_cull` **2000** units (cvar) | `src/rendering/hwrenderer/scene/hw_bsp.cpp:864-866`; `hw_drawlistadd.cpp:140-152`; `src/rendering/hwrenderer/scene/hw_drawlist.cpp:714-720`; `hw_sprites.cpp:297`, `:763-787` |
| **Render style other than Normal** (sprites, models, walls) | drawn in the translucent pass after the opaque scene, sorted, **depth writes off** | overdraw × 2 eyes | — | `src/rendering/hwrenderer/scene/hw_drawinfo.cpp:593-612`; `12_MODEL_LOOKS` §5.2 |
| **Wall, flat** | one draw each; skipped past `gl_line_distance_cull` | visible geometry | `gl_line_distance_cull` **4000** (cvar); `gl_max_vertices` 0 = off (cvar) | `hw_bsp.cpp:267-280`, `:357-372`; `src/rendering/hwrenderer/scene/hw_flats.cpp:52`, `:203-207`; `src/rendering/hwrenderer/scene/hw_walls.cpp:102-104` |
| **Sky dome** | a dome per eye | — | `gl_skydome` on by default (cvar) | `src/rendering/hwrenderer/scene/hw_sky.cpp:40`, `:199-200` |
| **Material shader** | program switch and per-pixel ALU in both eyes; compiled at start-up for every pass type, one program per distinct define set | shaded pixels | `gl_customshader` on by default (cvar) | `src/common/rendering/gl/gl_shader.cpp:864-876`; `src/common/textures/hw_material.cpp:33`; `12_MODEL_LOOKS` §7 |
| **Post-process shader** (`beforebloom`, `scene`) | one full-screen pass per eye; `screen` never runs in VR | eye pixels | `gl_custompost` on by default (cvar) | `src/common/rendering/hwrenderer/postprocessing/hw_postprocess.cpp:1132-1146`, `:902-908`; `src/rendering/hwrenderer/hw_entrypoint.cpp:198`; `src/common/rendering/gl/gl_postprocess.cpp:116-154`, `:162-167` |
| **Texture memory** | uncompressed, 4 bytes per texel on the GPU | texture area | driver maximum (`16_RENDERING_WORLD` §1 fact 8) | `src/common/rendering/gl/gl_hwtexture.cpp:83`, `:157-158` |

### 4.4 Models and voxels

| Primitive | Per eye | Scales with | Cap | Citation |
|---|---|---|---|---|
| **MD3 / OBJ model** | one draw per surface; vertex buffer built on first draw | visible models × surfaces | sprite distance cull | `src/r_data/models.cpp:585`, `:610`; `12_MODEL_LOOKS` §2 |
| **IQM model** | **every joint recomputed on the CPU in every draw** (up to three bone interpolations and a chain of matrix multiplies per joint), then uploaded; with `ModelsAreAttachments` or decoupled animation the first slot's bones are computed once per draw and reused by the other slots | joints × skeletal draws × 2 eyes | **80000 bone matrices per frame** shared by every draw in both eyes; past it the upload fails and the draw gets no bones | `models.cpp:542-576`, `:594-607`; `src/common/models/models_iqm.cpp:471-474`, `:664-746`; `src/common/rendering/hwrenderer/data/hw_bonebuffer.cpp:32`, `:89-103`; buffer cleared per frame `hw_entrypoint.cpp:365` |
| **Voxel** (VOXELDEF) | drawn as a model; never lit per pixel | voxel triangle count | `r_drawvoxels` (cvar) | `models.cpp:658-678`; `hw_sprites.cpp:567`; `12_MODEL_LOOKS` §4 |
| **`A_ChangeModel`** | per call: a file-system lookup and a linear scan of every loaded model by name for a mesh, a graphics-file search for a skin; the first use of a file reads and parses it | calls × loaded models | — | `src/playsim/p_actionfunctions.cpp:5481-5482`, `:5499`; `src/common/models/model.cpp:114-124`, `:143-175` |
| **First draw of a new translation on a skin** | the whole image is decoded and converted on the CPU and uploaded on first bind; level precache builds only untranslated model skins | (texture, translation) pairs | — | `src/common/rendering/gl/gl_hwtexture.cpp:336-338`; `src/rendering/hwrenderer/hw_precache.cpp:159-176`, `:235`; `12_MODEL_LOOKS` §3 |

### 4.5 Dynamic lights (only when the player has `gl_lights` on)

| Work | Where it runs | Scales with | Cap | Citation |
|---|---|---|---|---|
| Lights exist at all | per frame: the level reports no lights unless `gl_lights` is on; default **off** | — | — | `src/d_main.cpp:409-414`; `src/g_cvars.cpp:76` |
| Light `Tick` | per tic, every light, only when lights are on | lights | — | `src/playsim/dthinker.cpp:114-121`, `:163-171` |
| Light rebuild on state change | per tic, for every actor whose state or class has lights and changed state | animated lit actors | — | `src/playsim/p_mobj.cpp:631-635`; `dthinker.cpp:131-135` |
| Per lit wall / flat | per eye: a CPU loop over the lights touching it | lit surfaces × lights | `gl_light_wall_max_lights`, `gl_light_flat_max_lights` **1000** tests per eye (cvars) | `src/rendering/hwrenderer/scene/hw_walls.cpp:458-465`; `src/rendering/hwrenderer/scene/hw_flats.cpp:166-175`; `src/playsim/a_dynlight.cpp:75-76` |
| Per lit model | per eye: a BSP-section walk for the lights in its radius, uploaded per draw | lit models × lights | — | `src/rendering/hwrenderer/scene/hw_sprites.cpp:567-570`; `src/rendering/hwrenderer/scene/hw_spritelight.cpp:223-250` |
| Per lit sprite or particle | per eye: one averaged light colour | lit sprites | `SPF_FULLBRIGHT` and `bBRIGHT` skip it | `hw_sprites.cpp:175-184` |
| Per pixel | GPU loop over the surface's lights | lit pixels × lights | `gl_light_range_limit` 64 = **17 lights** per kind per surface (cvar) | `wadsrc/static/shaders/glsl/material_normal.fp:78-91`; `a_dynlight.cpp:77` |
| Distance | lights farther than `gl_light_distance_cull` from the player are skipped | — | **2000** units (cvar) | `a_dynlight.cpp:73` |
| Per frame total | light buffer cleared once per frame; both eyes fill it | — | 80000 lights' worth of entries | `src/common/rendering/hwrenderer/data/hw_lightbuffer.cpp:33`, `:120-138`; `hw_entrypoint.cpp:364` |

### 4.6 Extra scenes

| Primitive | Cost | Cap | Citation |
|---|---|---|---|
| **Portal or mirror in view** | a stencil plus a nested scene (BSP walk, draws) inside each eye, after the opaque pass and before the translucent pass | mirrors and line portals: `r_mirror_recursions` **2** (cvar, 0 to 10); `gl_max_portals` -1 = off (cvar) | `src/rendering/hwrenderer/scene/hw_drawinfo.cpp:620-636`, `:1081-1086`; `src/common/rendering/hwrenderer/data/hw_cvars.cpp:62-66`; `src/rendering/hwrenderer/scene/hw_portal.cpp:41`, `:509`, `:616` |
| **3D skybox (`SkyViewpoint`)** | a nested scene per eye, drawn from one point | skybox recursion 3 | `hw_portal.cpp:696-699`; `16_RENDERING_WORLD` §11.4 |
| **Camera texture** | one more full scene per frame (mono, not per eye), rendered only if the texture was bound in the last frame | none | `src/rendering/hwrenderer/hw_entrypoint.cpp:391-404`; `src/r_data/r_canvastexture.cpp:121-130`; `src/common/rendering/gl/gl_renderstate.cpp:336` |
| **Canvas texture** | one 2D pass when it was changed | none | `hw_entrypoint.cpp:375-389` |

### 4.7 Sound

| Primitive | Cost | Cap | Citation |
|---|---|---|---|
| Starting a sound | a scan of the playing channels for the `$limit` test, then OpenAL calls | `snd_channels` **128** (cvar, floor 64); the Quest OpenAL device has 256 sources (`QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/ALc.c:2481`; `18_SOUND_MUSIC` §7.5) | `src/common/audio/sound/s_sound.cpp:826-851`; `src/common/audio/sound/oalsound.cpp:55-58` |
| First play of a sound not precached in this map | file read, decode, forced to mono, upload, **on the game thread** | — | `s_sound.cpp:715-787`; `oalsound.cpp:1105-1108`, `:1175-1202`; precache `src/sound/s_doomsound.cpp:329-358`, `s_sound.cpp:138-160` |
| Each playing sound | position update once per loop that ran tics | playing sounds | `src/d_net.cpp:2039` |
| Mixing | on the OpenSL callback thread, not the game thread (by code reading) | sources | `QuestZDoom:Projects/Android/jni/SupportLibs/openal/Alc/backends/opensl.c:170-176` |

### 4.8 2D, menus, events, network, saves

| Primitive | Cost | Citation |
|---|---|---|
| **Status bar** | `Tick` once per tic, `Draw` once per frame, each a VM call when overridden in script | `src/g_statusbar/shared_sbar.cpp:729-737`, `:1106-1113`; `src/p_tick.cpp:190`; `src/d_main.cpp:1102`, `:1109`, `:1115` |
| **`Screen` drawing** (any 2D element) | queued once per frame; replayed twice per eye; vertex buffer uploaded on each replay | `src/common/rendering/gl/gl_postprocess.cpp:130-145`; `src/common/rendering/hwrenderer/hw_draw2d.cpp:101-102`, `:125-131`; `19_HUD_UI` §16 |
| **`RenderOverlay` / `RenderUnderlay`** | once per frame (not per eye), one VM call per handler that overrides them | `shared_sbar.cpp:1197`, `:1234`; `15_EVENTS` §7 |
| **`WorldTick`, `UiTick`, `PostUiTick`** | one VM call per handler per tic | `src/p_tick.cpp:171`; `src/g_game.cpp:1429`, `:1470` |
| **`WorldThingSpawned` and other per-actor hooks** | one call per handler per event; handlers with an empty body are skipped | `src/events.cpp:680-689`, `:1710-1714` |
| **Menu open** | the level is still rendered in both eyes and shown on a flat quad; in single player the playsim pauses, but one walk over every actor still runs per tic | `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:541-549`; `src/p_tick.cpp:56-73`, `:96-113` |
| **Network event** | a short command written into the tic stream; then one VM call per `NetworkProcess` handler | `src/events.cpp:380-392`; `22_NETPLAY_SYNC` §13 |
| **Save** | the whole level serialized to JSON and deflated; one extra scene render for the picture; time frozen while it runs | `src/common/engine/serializer.cpp:792-819`; `src/g_game.cpp:2481-2494`, `:2515-2516`; `23_SAVEGAMES` §12 |
| **Load, level change** | a full map load plus object re-creation; L, one-off | `23_SAVEGAMES` §12; `30_GAME_FLOW` §22 |

---

## 5. Culls and defaults that cap cost without the mod's say

How this list was built: the cvars named in `16_RENDERING_WORLD` §2.6, §2.5 and `17_PARTICLES_FX` §11, plus
`grep -n "CVAR" src/playsim/a_dynlight.cpp src/rendering/hwrenderer/scene/hw_bsp.cpp`, each definition opened.
All are player settings; none can be set from MAPINFO or script (`16_RENDERING_WORLD` walls table). Most are in
the stock "OpenGLOptions" and "GLLightOptions" menus (`wadsrc/static/menudef.txt:3248-3268`, `:3305-3315`).

| Cvar | Default | Caps | Citation |
|---|---|---|---|
| `gl_sprite_distance_cull` | 2000 | actors (sprites and models) farther from the player are not drawn | `src/rendering/hwrenderer/scene/hw_sprites.cpp:763-787` |
| `gl_line_distance_cull` | 4000 | segs with both ends farther are replaced | `src/rendering/hwrenderer/scene/hw_bsp.cpp:267-280`, `:357-372` |
| `gl_light_distance_cull` | 2000 | farther lights do not light anything | `src/playsim/a_dynlight.cpp:73` |
| `gl_light_wall_max_lights` / `gl_light_flat_max_lights` | 1000 / 1000 | light-to-surface tests per eye | `a_dynlight.cpp:75-76` |
| `gl_light_range_limit` | 64 | lights per surface in the shader (17) | `a_dynlight.cpp:77` |
| `gl_light_max_collected_subsectors` | 1000 | spread of one light through sections | `a_dynlight.cpp:74` |
| `gl_lights` | false | all dynamic lights | `src/g_cvars.cpp:76` |
| `gl_light_shadowmap` | false | shadow maps | `src/common/rendering/hwrenderer/data/hw_shadowmap.cpp:62` |
| `r_maxparticles` | 4000 (65535 max) | live particles | `src/g_cvars.cpp:125-130` |
| `cl_maxdecals` | 20 | automatic decals (19 alive) | `src/g_cvars.cpp:102`; `src/playsim/a_decals.cpp:668-681` |
| `r_mirror_recursions` | 2 | mirror and line-portal depth | `src/common/rendering/hwrenderer/data/hw_cvars.cpp:62-66` |
| `gl_max_portals` | -1 (off) | portals per eye | `src/rendering/hwrenderer/scene/hw_portal.cpp:41` |
| `gl_max_vertices` | 0 (off) | wall and flat vertices per eye | `src/rendering/hwrenderer/scene/hw_flats.cpp:52` |
| `snd_channels` | 128 | OpenAL sources | `src/common/audio/sound/oalsound.cpp:55-58` |
| `gl_bloom`, `gl_tonemap`, `gl_lens`, `gl_fxaa`, `gl_ssao` | off / 0 | full-screen passes per eye | `src/common/rendering/hwrenderer/postprocessing/hw_postprocess_cvars.cpp:30`, `:41`, `:47`, `:53`, `:61` |
| `gl_multisample` | 1 (none) | scene MSAA (backend 0) | `src/common/rendering/gl/gl_renderbuffers.cpp:37` |

The three distance culls measure from the player's view position even inside portals, 3D skyboxes and
camera views (`16_RENDERING_WORLD` §2.6).

---

## 6. The Quest build's own settings that decide cost

| Setting | Source of the value | Stock value | Effect on cost | Citation |
|---|---|---|---|---|
| Eye resolution | runtime's recommended size × `--supersampling` | no profile: **1.25**; profiles: **1.0**; values above 1.5 cut to 1.5 | GPU fill in both eyes grows with the square of the factor | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1486-1487`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:266-274`, `:585-588`; `QuestZDoom:assets/commandline.txt:1`; `QuestZDoom:assets/profiles/commandline_Doom.txt:1` |
| `--msaa` | launcher | no profile: **2**; profiles: **1** | sample count of the swapchain framebuffer, where only one full-screen quad per eye is drawn (§2.2 step 14); so it costs a resolve and does not smooth scene edges, by code reading | `TBXR_Common.cpp:56`, `:747-755`; `QzDoom_OpenXR.cpp:590-593`; `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:239-260`; `16_RENDERING_WORLD` §2.5 |
| Scene MSAA | `gl_multisample` (backend 0 only) | 1 (none) | multisample scene buffers when above 1 | `src/common/rendering/gl/gl_renderbuffers.cpp:37`; the GLES backend has none (`src/common/rendering/gles/gles_renderbuffers.cpp:565-568`) |
| Backend | `vid_preferbackend`: 0 = GL renderer (default), 2 = GLES renderer | 0 | backend 0 waits for the GPU every frame (fact 5); backend 2 pipelines but uses the normal light program for every lit material (`src/common/rendering/gles/gles_shader.cpp:262-263`) and inherits the empty shadow-map and SSAO functions (`src/common/rendering/v_video.h:259`, `:263`; `16_RENDERING_WORLD` §2.4) | `src/common/rendering/v_video.cpp:97`; `src/posix/nosdl/glvideo.cpp:118-133`; `src/common/rendering/gl/gl_framebuffer.cpp:303-309`; `src/common/rendering/gles/gles_framebuffer.cpp:125` |
| Refresh rate | `vid_refreshrate` (wins over `--refresh`) | 72 | the frame period | §3.1 |
| CPU and GPU level | **fixed in the wrapper**: both performance-settings domains are set to `XR_PERF_SETTINGS_LEVEL_BOOST_EXT` when the session begins, if the runtime offers the extension | BOOST | — | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1044-1059`, `:69`, `:179-182` |
| `--cpu`, `--gpu` | declared in the argument table | — | **never read**: the parsed values are not used anywhere (search `grep -n "cpu\|gpu" QzDoom_OpenXR.cpp TBXR_Common.cpp`: only the declarations at `QzDoom_OpenXR.cpp:30-31`, `:555-556` and the BOOST lines) | `QzDoom_OpenXR.cpp:555-556`, `:585-598` |
| Foveation, space warp, dynamic resolution | none requested (search `grep -n -i "foveat\|spacewarp\|space_warp" Projects/Android/jni/QzDoom/*`: only two Pico enum names, `TBXR_Common.cpp:95`, `:114`, never passed to a call) | — | — | — |
| `gl_` defaults | none forced on mobile (`16_RENDERING_WORLD` §2.3) | source defaults | §5 | — |
| `gl_multithread` | archived cvar | true | the BSP helper thread (§2.1) | `src/rendering/hwrenderer/scene/hw_bsp.cpp:53` |
| `gl_pipeline_depth` | archived cvar, restart needed | 0 | `glFinish` every frame on backend 0 | `v_video.cpp:79-83`; `gl_framebuffer.cpp:137-138`, `:303-309` |
| `vid_maxfps` | archived cvar | 500 | sleeps so that frames are at least `1/vid_maxfps` apart; harmless at 500, but a player who sets it below the refresh rate caps the frame rate | `v_video.cpp:85`; `src/common/rendering/v_framebuffer.cpp:253-284`; menu `wadsrc/static/menudef.txt:2712` |

The stock Quick Menu offers `gl_lights` and `gl_skydome` with the shipped advice "Greatly affects
performance, best off" (`wadsrc/static/menudef.txt:3517-3518`, `:3521-3522`). That is the menu author's
statement, not a measurement in this report.

---

## 7. What doubles in VR and what does not

| Doubles (per eye) | Does not double (per frame or per tic) |
|---|---|
| the BSP walk, culling and all wall, flat, sprite, particle and model set-up (`hw_entrypoint.cpp:185`) | every tic: thinkers, script, traces, iterators, sound starts (`src/d_net.cpp:2017-2037`) |
| every draw call, including each sprite, particle, VisualThinker and decal | camera textures: rendered once, mono (`src/rendering/hwrenderer/hw_entrypoint.cpp:391-404`; `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:223`) |
| bone matrices of every skeletal model (`src/r_data/models.cpp:596`, `:605`) | changed canvases (`hw_entrypoint.cpp:375-389`) |
| light gathering per lit surface and model; per-pixel light loops | the shadow map rebuild (`hw_entrypoint.cpp:119-126`) |
| translucent sort (`src/rendering/hwrenderer/scene/hw_drawlist.cpp:714-720`) | status bar `Draw`, `RenderOverlay`, every `Screen` call made by script (queued once, `src/d_main.cpp:1074-1117`) |
| portals and 3D skyboxes (nested scenes inside the eye loop) | interpolation, particle sorting into subsectors (`src/d_main.cpp:416-418`) |
| post-process passes, built-in and mod (`hw_entrypoint.cpp:198`) | VR pose read, input, haptics, room-scale move (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:525`, `:664-688`) |
| the screen blend (`hw_entrypoint.cpp:201`) | `xrEndFrame`, `glFinish` |
| replay of the 2D list (twice per eye, `src/common/rendering/gl/gl_postprocess.cpp:130-145`) | — |

**Single-pass stereo is a WALL.** The eye loop renders one eye after the other
(`hw_entrypoint.cpp:146-210`) into one swapchain per eye with one array layer
(`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:584`, `:747-755`). The wrapper detects the
`GL_OVR_multiview2` extension into a flag (`TBXR_Common.cpp:319-320`) that nothing reads (search
`grep -rn multi_view Projects/Android/jni/QzDoom`: the declaration and that line only), and the engine has no
multiview code (search `grep -rni multiview src`: one unrelated Windows header). Missing piece: a multiview path
that builds the scene once and draws it to both layers.

---

## 8. Budgeting: rules of thumb

Each rule follows from the cited code. None was measured.

1. **Budget one tic plus one frame per display period.** At 72 Hz that is 13.9 ms for the slowest tic plus a
   full frame, every frame (§3.3; `src/d_net.cpp:1845-1860`, `:1949-1951`). A mod that adds 3 ms to the tic
   has taken 3 ms from every frame.
2. **Per-tic script is the first thing to cut.** It is interpreted (`src/common/scripting/vm/vmframe.cpp:62-64`)
   and it is all on the one core. Move per-tic work to "every Nth tic" when its result can be stale, and
   stagger it across actors (`level.time % N == id % N`).
3. **Never iterate all thinkers from every actor.** `ThinkerIterator` visits every thinker in lists 32 to 127
   per call (`src/playsim/dthinker.cpp:1012-1023`). One pass per tic from one handler, building an array that
   everyone reads, is the pattern. Or keep your own list in a private stat number (`13_ACTORS` §10.1).
4. **Prefer the narrowest search.** Tid (`src/playsim/actor.h:1682-1695`) < sector list < `BlockThingsIterator`
   with a small radius (`src/playsim/p_maputl.cpp:913-921`) < `CheckProximity` (every actor,
   `src/playsim/p_things.cpp:591-597`).
5. **Do not override `Tick` on crowd actors** unless needed; an override adds an interpreter frame per actor
   per tic (`src/common/scripting/vm/vmexec.h:2314-2331`). Use states with `tics -1` for idle actors
   (`src/playsim/p_mobj.cpp:4498`).
6. **Count draw calls per eye, then double.** Every particle, VisualThinker, sprite and decal is one
   (`src/rendering/hwrenderer/scene/hw_sprites.cpp:297`). Fewer, larger effects beat many small
   ones; give everything a lifetime; keep your own cap on VisualThinkers (none in the engine).
7. **Use `SPF_FULLBRIGHT` and `bBRIGHT` on effects** to skip per-sprite light gathering when lights are on
   (`hw_sprites.cpp:175-184`).
8. **Skeletal models: joints × visible skeletal actors × 2 eyes is the CPU cost, and the frame total must stay
   under 80000 bone matrices** (`src/common/models/models_iqm.cpp:664-746`;
   `src/common/rendering/hwrenderer/data/hw_bonebuffer.cpp:32`, `:89-103`). Use `ModelsAreAttachments` so
   extra slots reuse slot 0's bones (`src/r_data/models.cpp:594-607`).
9. **Assume lights are off, design so they can be on.** Default off (`src/g_cvars.cpp:76`); when on, each
   light costs on every surface in reach, per eye (`src/rendering/hwrenderer/scene/hw_walls.cpp:458-465`), and
   a lit actor that changes state relinks its lights that tic (`p_mobj.cpp:631-635`).
10. **One portal, mirror or 3D skybox in view at a time.** Each is a nested scene per eye
    (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:620-636`). Camera textures only render while seen
    (`src/r_data/r_canvastexture.cpp:121-130`), so hide the screen when it is not needed.
11. **Precache everything you swap to.** Skins first named by `A_ChangeModel`, translated skins and sounds
    named only in script load on first use, on the game thread (`src/common/models/model.cpp:143-175`;
    `src/common/rendering/gl/gl_hwtexture.cpp:336-338`; `src/common/audio/sound/s_sound.cpp:715-787`). Fix:
    the hidden-state trick of `12_MODEL_LOOKS` §2 and `MarkPrecacheSounds` (`18_SOUND_MUSIC` §13).
12. **Do not print every tic.** Each line is written and flushed to `questzdoom.log` on a stock install
    (`src/common/console/c_console.cpp:413-414`, `:453-455`).
13. **Keep things the player must see within 2000 units, sight lines under 4000.** The default culls remove
    them otherwise (§5).

**Minimal example: one shared search, refreshed every 4 tics, read by every actor.** APIs used:
`ThinkerIterator.Create` / `Next` (`wadsrc/static/zscript/doombase.zs:203-204`), `WorldTick`
(`wadsrc/static/zscript/events.zs:177`), `EventHandler.Find` (`events.zs:224`), `level.time`
(`doombase.zs:425`), `bIsMonster` (`src/scripting/thingdef_data.cpp:190`). Register the handler in MAPINFO
(`15_EVENTS` §2).

```
class RSMonsterList : EventHandler
{
    Array<Actor> live;

    override void WorldTick()
    {
        if (level.time % 4) return;            // one walk per 4 tics, not per actor per tic
        live.Clear();
        let it = ThinkerIterator.Create("Actor");
        Actor mo;
        while (mo = Actor(it.Next()))
        {
            if (mo.bIsMonster && mo.health > 0) live.Push(mo);
        }
    }
}

// in an actor that needs "monsters near me": read the shared list, never iterate itself
//   let ml = RSMonsterList(EventHandler.Find("RSMonsterList"));
//   if (ml) for (int i = 0; i < ml.live.Size(); i++) { let m = ml.live[i]; if (m && Distance3D(m) < 512) ... }
```

The array holds actors that may die or be destroyed before the next refresh; test each entry for null and
`health` before use. Not compiled here.

### 8.1 Patterns known to blow up (from the code paths)

| Pattern | Why it grows | Citation | Fix |
|---|---|---|---|
| A `ThinkerIterator` (or `CheckProximity`) in every actor's `Tick` | actors × thinkers per tic: 600 actors make 360000 class tests a tic (arithmetic) | `dthinker.cpp:1012-1023`; `p_things.cpp:591-597` | one shared pass per tic; tid; private stat list |
| Many attached lights on moving or animating actors | per tic relinks, per eye per-surface loops, per-pixel loops up to 17 per kind | `p_mobj.cpp:631-635`; `hw_walls.cpp:458-465`; `wadsrc/static/shaders/glsl/material_normal.fp:78-91` | one light per group; short lifetimes; GLDEFS lights only on key frames |
| Many translucent models or sprites | sorted per eye, no depth writes, overdraw in both eyes | `hw_drawinfo.cpp:593-612`; `src/rendering/hwrenderer/scene/hw_drawlist.cpp:714-720` | Normal style; dithered discard shaders (`12_MODEL_LOOKS` §5.2) |
| IQM with many joints on many actors | per draw per eye bone math; shared 80000-matrix frame budget | `models_iqm.cpp:664-746`; `hw_bonebuffer.cpp:32` | fewer joints; LOD by swapping to a cheaper mesh with `A_ChangeModel` at distance |
| `A_ChangeModel` every tic, or to skins never precached | name lookups each call; file load on first use; upload on first draw | `p_actionfunctions.cpp:5481-5482`, `:5499`; `model.cpp:143-175`; `models.cpp:585` | call it on change only; precache |
| A new translation on a big truecolor skin at the moment of a hit | full CPU decode and upload the first time each pair is drawn | `gl_hwtexture.cpp:336-338`; `src/rendering/hwrenderer/hw_precache.cpp:159-176`, `:235` | skin swap instead; indexed skins; warm up at level start |
| A hitch of any kind | the next frame runs all missed tics back to back (up to 17) | `src/d_net.cpp:1004`, `:2017-2037` | keep the slowest tic far below the period |
| Spawning hundreds of short-lived actors per second for effects | full actor ticks, links, `WorldThingSpawned` per handler, GC work | `src/events.cpp:680-689`; `src/d_net.cpp:970` | particles or VisualThinkers |
| A camera texture always on screen | a full extra scene every frame | `hw_entrypoint.cpp:391-404` | show it only on demand |

---

## 9. How to measure on the headset

### 9.1 The full surface: every stat page and profiling command

How this list was built: `grep -rn "ADD_STAT\s*(" src | grep -v "define ADD_STAT"`, then
`grep -n "<file>" mobile/Android_src.mk` for each file to see whether the Quest build compiles it. Plus the
`stat`, `bench` and `profilethinkers` commands and the `vid_fps`, `idmypos` and `ticker` cvars.

`stat <name>` toggles a page (`src/common/engine/stats.cpp:141-152`); `stat` alone lists them
(`stats.cpp:129-139`). Active pages are drawn every frame, bottom-left, in the console font
(`stats.cpp:97-127`), unless the HUD is toggled off (`src/d_main.cpp:927-928`). Timers on the headset use the
ARM virtual counter (`src/posix/nosdl/i_system.cpp:176-185`; `src/common/engine/stats.h:82-85`), so the times
are real.

| Page | What it shows | On Quest | Citation |
|---|---|---|---|
| `fps` | frame interval in ms and frames per second | compiled (`mobile/Android_src.mk:170`) | `src/d_main.cpp:836-840` |
| `think` | time in `RunThinkers` for the last tic, thinker count, time in state action functions. **Excludes** `WorldTick`, player think, particles and the status bar (they run outside `RunThinkers`, `src/p_tick.cpp:164-190`) | compiled (`Android_src.mk:259`) | `src/playsim/dthinker.cpp:1054-1058`, `:105-111`, `:267`; `src/gamedata/info.cpp:168`, `:243` |
| `vm` | VM time and call count summed over the last 10 **drawn frames** (the slots rotate each time the page is drawn), and the peak slot. **Excludes** time inside native functions called from script, so a script that calls `LineTrace` shows only its own instructions | compiled (`Android_src.mk:541`) | `src/common/scripting/vm/vmframe.cpp:755-770`, `:594-598`; `src/common/scripting/vm/vmexec.h:891-893` |
| `rendertimes` | CPU ms for BSP, clipping, wall/flat/sprite set-up and render, 2D, post-process, `Finish`, main-thread wait for the BSP worker; refreshed once a second. `All` runs from the start of `RenderView` and so includes the `xrWaitFrame` block; `Finish` on backend 0 includes the per-frame `glFinish`, so it approximates the GPU time left after submission | compiled (`Android_src.mk:488`) | `src/common/rendering/hwrenderer/data/hw_clock.cpp:91-111`, `:132-143`, `:60-63`; `src/rendering/hwrenderer/hw_entrypoint.cpp:358`, `:423`, `:143`; `src/common/rendering/gl/gl_framebuffer.cpp:301-322` |
| `renderstats` | walls, flats, sprites, decals, portals drawn in the frame (summed over both eyes) | compiled | `hw_clock.cpp:113-119`, `:146-151` |
| `lightstats` | dynamic lights processed and rendered on walls and flats | compiled | `hw_clock.cpp:121-125`, `:153-158` |
| `bufferstats` | vertex, light and bone buffer positions | compiled | `hw_clock.cpp:127-130`, `:160-165` |
| `gpu` | GPU ms per render pass from timer queries | compiled; whether the queries work under GLES on the headset is **not settled** | `src/common/rendering/hwrenderer/postprocessing/hw_postprocess.cpp:41-45`; `src/common/rendering/gl/gl_debug.cpp:119-127`, `:60-71` |
| `gc` | garbage collector state, step time, allocation rate | compiled (`Android_src.mk:473`) | `src/common/objects/dobjgc.cpp:767-788` |
| `sight` | time in sight checks and counts | compiled (`Android_src.mk:254`) | `src/playsim/p_sight.cpp:946-952` |
| `ACS` | ACS time | compiled (`Android_src.mk:186`) | `src/playsim/p_acs.cpp:10934-10937` |
| `sound` | OpenAL statistics | compiled (`Android_src.mk:346`) | `src/common/audio/sound/s_sound.cpp:1874-1877` |
| `sounddebug` | playing channels drawn on screen | compiled (`Android_src.mk:210`) | `src/sound/s_doomsound.cpp:1332-1336` |
| `music` | the music decoder's statistics | compiled (`Android_src.mk:350`) | `src/common/audio/music/i_music.cpp:296-302` |
| `shadowmap` | shadow map upload time and light counts | compiled (`Android_src.mk:498`) | `src/common/rendering/hwrenderer/data/hw_shadowmap.cpp:64-69` |
| `interpolations` | number of active interpolations | compiled (`Android_src.mk:178`) | `src/g_dumpinfo.cpp:255-262` |
| `psprites` | weapon layers per player | compiled (`Android_src.mk:198`) | `src/playsim/p_pspr.cpp:1551-1560` |
| `vrstats` | hand poses as the playsim sees them | compiled (`Android_src.mk:494`) | `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:522-537` |
| `statistics`, `velocity` | level statistics; player speed | compiled (`Android_src.mk:228`) | `src/gamedata/statistics.cpp:613-627` |
| `bots` | bot think time | compiled (`Android_src.mk:161`) | `src/playsim/bots/b_game.cpp:644-650` |
| `swfps`, `swfps_accumulated`, `wallcycles`, `skyboxes` | software renderer | **not compiled** (`NO_SWRENDERER`, `Android_src.mk:15`; no `swrenderer` file in the list) | `src/rendering/swrenderer/scene/r_scene.cpp:391`, `:402`, `:418`; `src/rendering/swrenderer/scene/r_portal.cpp:548` |
| `remotestats` | PC OpenVR | **not compiled** (`27_VR_LAYER` §2.1) | `src/rendering/gl/stereo3d/gl_openvr.cpp:2704` |

| Command or cvar | What it does | Citation |
|---|---|---|
| `vid_fps` | frame interval and fps at the top right of the 2D canvas. It measures the time between frames (`screen->FrameTime`), which includes the `xrWaitFrame` wait: a steady 72 says the frame was on time, not how much headroom is left | `src/common/engine/i_interface.cpp:35`; `src/d_main.cpp:842-862`, `:815-833`, `:1058`; stock menus `wadsrc/static/menudef.txt:1618`, `:3541` |
| `profilethinkers <mode> [limit]` | profiles **one** tic: every thinker's `Tick` timed and summed per class, printed as a sorted table (total, average, calls, class) to the console and so to the log; dynamic lights as one row | `src/playsim/dthinker.cpp:833-875`, `:177-264`, `:633-670` |
| `bench` | turns on `vid_fps`, waits 5 s with the console up, then appends render counts and times to `benchmarks.txt` in the working directory (`/sdcard/QuestZDoom` on Quest, `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:249`) | `src/common/rendering/hwrenderer/data/hw_clock.cpp:172-215` |
| `idmypos` | player coordinates, drawn by the status bar each frame | `src/g_statusbar/shared_sbar.cpp:134`, `:1079-1087` |
| `ticker` | dots along the bottom edge, one per tic of real time since the last frame (catch-up tics show as extra dots) | `src/common/rendering/v_video.cpp:181`; `src/d_main.cpp:867-879` |
| The log | the stock command line opens `questzdoom.log` (`QuestZDoom:assets/commandline.txt:1`); every console line is flushed to it (`src/common/console/c_console.cpp:413-414`); path `/sdcard/QuestZDoom/questzdoom.log` (working directory, `24_CVARS` §4.2). It is opened for writing, so each start replaces it (`src/common/console/c_enginecmds.cpp:109-111`, `:133-135`) | as listed |

### 9.2 Where the output appears in the headset

- **During play** all of the above is 2D drawn into the canvas, which VR shows on the head-locked HUD quad
  (`19_HUD_UI` §2.2-§2.4). Stat pages sit at the bottom left of that quad, `vid_fps` at the top right.
  Neither is a full-eye ("outside 2D") command: `DrawText` and `ClearRect` are plain 2D
  (`src/common/2d/v_draw.cpp:1657-1691`; only `Dim` is flagged full-eye, `v_draw.cpp:1740-1742`).
- **With a menu open, or outside a level**, they are on the flat screen layer (`19_HUD_UI` §2.3).
- **`profilethinkers` and `bench`** print to the console: visible only as notify lines in the headset, and in
  full in `questzdoom.log` and `benchmarks.txt` on the headset's storage.
- Whether stat text is legible at the default HUD quad size is a device question (Not settled 5).

### 9.3 Running the commands with no keyboard

There is no keyboard input on Quest: the engine's Android event pump is empty (`src/posix/nosdl/i_input.cpp:50-52`)
and the controllers post only button events (`21_INPUT` §7.2). Three ways remain:

1. **Stock menu:** Options → Quick Menu → "Show FPS on HUD" (`wadsrc/static/menudef.txt:366`, `:3541`).
2. **`commandline.txt`:** append `+vid_fps 1 +stat think +stat vm +stat rendertimes` to the line in
   `/sdcard/QuestZDoom/commandline.txt`. Every `+` word runs as a console command at start-up
   (`src/common/console/c_dispatch.cpp:867-875`; run after CVARINFO, `src/d_main.cpp:3346-3354`; `24_CVARS` §4.2). By code reading the stat pages exist from start-up (they are static objects,
   `src/common/engine/stats.h:337-341`), so the toggles take.
3. **A debug mod with a menu** (BUILDABLE, S). `Command` rows run their command when chosen from the open
   menu (`wadsrc/static/zscript/engine/ui/menu/optionmenuitems.zs:235-248`). Mod menu commands run in the unsafe
   context, which refuses only the commands marked unsafe (`src/common/console/c_dispatch.cpp:493-502`;
   the list is in `24_CVARS` §8.2); `stat`, `bench`,
   `profilethinkers` and cvar sets are not among them.

```
// MENUDEF in a separate RSDebug.pk3, loaded only while testing
AddOptionMenu "OptionsMenu"
{
    Submenu "RS Profiling", "RSProfileMenu"
}

OptionMenu "RSProfileMenu"
{
    Title "RS Profiling"
    Option  "Show FPS",            "vid_fps", "OnOff"
    Command "Toggle stat think",   "stat think"
    Command "Toggle stat vm",      "stat vm"
    Command "Toggle rendertimes",  "stat rendertimes"
    Command "Toggle renderstats",  "stat renderstats"
    Command "Toggle lightstats",   "stat lightstats"
    Command "Profile one tic",     "profilethinkers t 30"
    Command "Bench to file",       "bench"
}
```

`AddOptionMenu` appends to the protected stock options menu (`19_HUD_UI` §11.2). Close the menu before reading
numbers: an open menu pauses the playsim in single player (`src/p_tick.cpp:56-73`).

---

## 10. Test plan, one row per primitive

Common set-up for every test: one test map, the player standing still at a fixed spot facing a fixed way
(teleport there with a script), lights off unless the row needs them, `stat think`, `stat vm`,
`stat rendertimes`, `stat renderstats` and `vid_fps` on, 72 Hz. Take a baseline with N = 0, then step N and
read the pages after 5 seconds; repeat at 90 Hz. Record backend (`vid_preferbackend`), supersampling and
`gl_lights`. Use `bench` to write each step to `benchmarks.txt` so readings are not copied by eye.

| Row (§4) | Vary | Read | What it settles |
|---|---|---|---|
| Idle actor | spawn N = 100, 300, 1000 `tics -1` actors out of view (inside the cull distance, behind a wall) | `stat think` ms per actor; `vid_fps` | per-actor tic cost; the actor count where a 72 Hz frame misses |
| Ticking actor | same N, each with a 1-tic state loop calling an empty action | `stat think` Action ms | per-state-change cost |
| Script `Tick` override | same N with an override that only calls `Super.Tick()`, then with 10, 100 lines of arithmetic | `stat think`, `stat vm` | interpreter cost per instruction on the headset |
| `ThinkerIterator` | one handler iterating all actors once per tic, then once per actor per tic, at N = 300 | `stat vm` cannot see the native walk; use `stat think` (for per-actor calls) and the frame interval | the blow-up in §8.1 |
| `BlockThingsIterator` | radius 64, 256, 1024 in a crowd | as above | cell cost |
| `LineTrace` / `LineAttack` / `CheckSight` | K calls per tic, ray lengths 512 and 4096 | `stat think` (if called from actors) or `stat sight` | per-trace cost |
| Particles | N = 500, 2000, 4000 live, small and screen-filling | `stat renderstats` sprite count, `stat rendertimes` sprite set-up, `Finish` | draw-call cost per eye; fill cost |
| VisualThinkers | N = 500, 2000 | as above plus `stat think` | the same with ticking |
| Decals | raise `cl_maxdecals`, shoot one wall | `renderstats` decal count | cost per visible decal |
| Sprites | N visible sprites, opaque and translucent | `rendertimes` S: Render / Setup, `Finish` | sprite set-up, sort and overdraw |
| MD3 model | N visible | `rendertimes` S: Render | per-model draw cost |
| IQM model | N visible, 20 then 100 joints | `rendertimes` S: Render; `bufferstats` bone position | bone cost per joint per draw; where 80000 is hit |
| Voxel | N visible | as MD3 | voxel triangle cost |
| Dynamic light | `gl_lights` on; 1, 10, 50 attached lights in a room | `lightstats`; `rendertimes` W/F Setup; `Finish` | per-light per-surface cost |
| Render style | the same N models in Normal, then Translucent | `Finish`; frame interval | translucent overdraw |
| Material shader | a wall and a model with a shader, close up, covering the view | `Finish`; `stat gpu` if it works | per-pixel shader cost |
| Post-process shader | one, then three `scene` shaders | `rendertimes` Postprocess; `Finish` | per-pass cost per eye |
| Camera texture | one visible, then hidden | `rendertimes` All; `renderstats` | cost of one extra scene |
| Portal / mirror / 3D skybox | one in view, then two | `renderstats` portals; `rendertimes` Portal | nested-scene cost |
| Sky dome | `gl_skydome` on and off, sky in view | `Finish` | dome cost |
| Sound | N sounds started per tic, precached and not | `stat sound`; `stat think` spike on first play | start and first-load cost |
| Status bar / `Screen` | 100, 1000 `DrawText` calls in `Draw` | `rendertimes` 2D; `stat vm` | 2D cost per element |
| Menu | open the options menu in a heavy room | `vid_fps` | that a menu saves no render time |
| Event hooks | 1, 10 handlers with a `WorldTick` body; one with `WorldThingSpawned` in a fight | `stat vm` | per-handler cost |
| Network events | `SendNetworkEvent` every tic | `stat vm` | per-event cost |
| Save | quick-save in a small and a large map | the hitch length from the log timestamps or `vid_fps` | save hitch |
| `Console.Printf` | one line per tic, then ten | `vid_fps`; log size | cost of the flushed log |
| `r_ticstability` | the idle-actor test with it on and off | `vid_fps` and `rendertimes` All | §3.3 |
| Backend | the light and translucent tests on backend 0 and 2 | `Finish`, frame interval | the cost of the per-frame `glFinish` |
| `profilethinkers t 30` | any heavy scene | the sorted table in the log | which class to fix first |

---

## 11. Netplay and save games

- **Lockstep makes the slowest machine everyone's tic rate.** Every machine waits for every other's input
  (`src/d_net.cpp:1975-2006`, `22_NETPLAY_SYNC` §13). A Quest that cannot hold 35 tics a second slows all
  players.
- **Prediction adds per-frame playsim work in netgames only.** `P_PredictPlayer` returns at once in single
  player (`src/playsim/p_user.cpp:1486-1495`); in a netgame it re-runs the local pawn after each batch of tics
  (`d_net.cpp:2038`) and on loops where a tic of time passed but none could run (`d_net.cpp:1949-1962`). A
  heavy pawn or weapon `Tick` costs more in a netgame than in single player.
- **Reading VR fields costs nothing**, but their value depends on the case: on the first tic after a load no
  frame has rendered, and in a netgame the owner's pawn is rolled back by prediction (`27_VR_LAYER` §14).
- **Saves** cost per saved object and field (`23_SAVEGAMES` §12). `+NOSAVEGAME` on effect actors removes
  them from the save and the load.
- **Player cvars differ per machine** (culls, lights, particle and decal caps). Never let a cost cap that the
  engine applies per machine decide play-scope state.

---

## The walls (what needs an engine change)

| Wall | Missing piece (citation) | Best stock workaround |
|---|---|---|
| Single-pass (multiview) stereo | two sequential eye passes (`src/rendering/hwrenderer/hw_entrypoint.cpp:146-210`); one swapchain per eye with one layer (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:584`, `:747-755`) | halve per-eye work: fewer draws, fewer portals, fewer post passes |
| Game logic on another core than rendering | one loop runs tics then the frame (`src/d_main.cpp:1314-1320`) | keep the tic short; spread per-tic work over several tics |
| Compiled script | no JIT on Android (`src/common/scripting/vm/vmframe.cpp:62-64`) | fewer instructions; natives where they exist |
| Choosing CPU or GPU level | `--cpu`/`--gpu` never read; BOOST hard-coded (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1044-1059`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:555-556`) | none needed for clocks; budget for thermals |
| Foveation, space warp, dynamic resolution | not requested by the wrapper (search in §6) | the player lowers supersampling |
| CPU/GPU overlap on the default backend | `glFinish` per frame when `gl_pipeline_depth` is 0 (`src/common/rendering/gl/gl_framebuffer.cpp:303-309`) | the player may use backend 2 (pipelined) at the cost of material features |
| Mod-set cost caps (culls, lights, particles, decals) | all are player cvars (§5) | your own counters and lifetimes in script |
| Per-class thinker index | `ThinkerIterator::Next` tests every thinker (`src/playsim/dthinker.cpp:1012-1023`) | your own arrays; private stat lists |
| Bones once per frame | computed per draw, per eye (`src/r_data/models.cpp:596`, `:605`; `src/common/models/models_iqm.cpp:471-474`) | fewer joints; `ModelsAreAttachments` |
| Batched sprites and particles | one draw per sprite (`src/rendering/hwrenderer/scene/hw_sprites.cpp:297`) | fewer, larger effects |
| A script instruction budget or watchdog | none (`14_ZSCRIPT_LANGUAGE` §15.1) | your own work-splitting across tics |
| Adaptive quality when frames are late | no frame skip, no resolution change (§3.4) | design under budget at 72 Hz |

---

## Not settled

Every row of §4 is "from the code, not measured". The milliseconds come from the test plan in §10. Beyond
that:

1. **Real numbers for every row of §4 and §8.** Settle with §10 on a Quest 2 and a Quest 3, backend 0, 72 Hz.
2. **Does `vid_refreshrate` really override `--refresh` on the headset, and which rates does each headset
   accept?** Code order says it does (§3.1). Test: launch with `--refresh 90` and `vid_refreshrate` 72, read
   the log and the system refresh overlay; then set each menu value and look for "Failed to set refresh rate".
3. **How large is the cost of the per-frame `glFinish` on backend 0?** Test: the same heavy scene on
   `vid_preferbackend` 0 and 2; compare `vid_fps` and `rendertimes` `Finish`.
4. **Does `stat gpu` return numbers under GLES on the headset?** It uses `GL_TIME_ELAPSED` queries
   (`src/common/rendering/gl/gl_debug.cpp:119-127`), and the render groups can nest. Test: `stat gpu` in a level.
5. **Is stat text legible on the default HUD quad?** Test: `stat rendertimes` with the default `vr_hud_scale`
   and with it raised.
6. **What the runtime shows for a missed frame, and what BOOST does to clocks and thermals over 30 minutes.**
   Runtime behaviour, outside both repos. Test: a scene just over budget; watch for judder and read the
   log's performance-settings events (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1112-1121`).
7. **Does the BSP worker's polling cost show up?** It loops on an empty queue with no pause instruction on
   ARM (`src/rendering/hwrenderer/scene/hw_bsp.cpp:128-147`). Test: `gl_multithread 0` against 1 in a large
   open map; compare `rendertimes` and `vid_fps`.
8. **Does `--msaa 2` (no profile) cost measurable GPU time without improving edges?** Test: the no-profile and
   the profile command lines on the same scene.
9. **Does `cl_capfps` in VR only remove interpolation?** Code says so (§3.2). Test: turn it on and watch a
   moving monster at 72 Hz; read `vid_fps`.
10. **Does `r_ticstability 0` change frame pacing in the headset?** Test: §10 row `r_ticstability`.
11. **Does `+stat think` on the command line show the page from the first frame?** By code reading yes (§9.3).

---

## Conflicts with other reports

1. **`14_ZSCRIPT_LANGUAGE` §15.3 and §18** say `stat vm` prints "the VM time over the last 10 tics" and that
   "the only measurement tool in the engine is `stat vm`". By the source, the slots rotate each time the page
   is drawn (`src/common/scripting/vm/vmframe.cpp:766-769`), which is once per frame
   (`src/d_main.cpp:927-928`), so the window is the last 10 frames, and time inside native functions is
   excluded (`src/common/scripting/vm/vmexec.h:891-893`). Other tools exist: `stat think` and
   `profilethinkers` (`src/playsim/dthinker.cpp:1054`, `:833`), `stat rendertimes`
   (`src/common/rendering/hwrenderer/data/hw_clock.cpp:132`), `bench` (`hw_clock.cpp:201`). The page's own label
   does say "tics" (`vmframe.cpp:770`); the label is what is wrong.
2. **`27_VR_LAYER` §11** ("Refresh rate: `--refresh` asks the runtime for a rate on Meta headsets") is true
   but leaves out that the engine's `vid_refreshrate` (default 72) is applied later at video start and
   whenever changed (`src/common/rendering/v_video.cpp:191-197`, `:335`; `src/posix/nosdl/glvideo.cpp:213-219`),
   so the launcher option does not decide the rate by itself (§3.1).
3. **`27_VR_LAYER` §2.4 and `24_CVARS` §4.2** say the wrapper parses or "takes" `--cpu` and `--gpu`. Both are
   parsed but never read; CPU and GPU levels are always BOOST
   (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:555-556`;
   `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1044-1059`). Not a contradiction of either text, but
   a reader would assume they work.
4. **`13_ACTORS` §17** says one actor's `Tick` is "one VM virtual call if the class overrides `Tick` in
   script; a direct C++ call otherwise". `CallTick` always goes through `VMCall`
   (`src/playsim/dthinker.cpp:900-909`); for a class with no script override `VMCall` hands straight to the
   native function (`src/common/scripting/vm/vmframe.cpp:573-576`). The cost conclusion is the same.
5. **Report 13 §17 and `27_VR_LAYER` §3.1** say tics run at 35 a second and the engine's tic wait is off in
   VR; neither mentions the `r_ticstability` spin that makes frames without a tic cost a tic
   (`src/d_net.cpp:1845-1860`, `:1949-1951`). An omission, not a contradiction.

No conflict with `_BASELINE_FACTS.md` was found in this area.
