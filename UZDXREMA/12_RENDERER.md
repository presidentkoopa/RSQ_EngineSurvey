# 12. The renderer: how the picture gets made, and what REMA added to it

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 (`292cf42`), and DoomXR where it matters what was
inherited.
**Question answered:** which drawing path is REMA's, how does it draw two eyes, what does every mod pay for the additions, and
what could go?

**Checked:** the source of the scene build, the Vulkan path, the main drawing program, lights, shadows and the measuring tools.
Three small things were **run**, away from the game: the engine's own shader compiler on both main programs, a copy test, and the
wall-distance rule on the engine's own vector code. **Not checked:** the game was not started and nothing was timed in a headset.
`hw_vrmodes.cpp` and `hw_weapon.cpp` are in `01` and `03`. Beams, shapes, post-processing and the governor are in `11`, particles
and smoke in `10`.

**Short names:** `hw_*.cpp` scene files are in `src/rendering/hwrenderer/scene/`. `hw_entrypoint.cpp`, `hw_dynlightdata.cpp`,
`hw_precache.cpp` and `hw_sectorplanes.cpp` are in `src/rendering/hwrenderer/`. `hw_cvars.cpp`, `hw_renderstate.h`,
`hw_viewpointuniforms.h`, `hw_viewpointbuffer.cpp`, `hw_shadowmap.cpp`, `hw_dynlightdata.h`, `hw_shaderpatcher.cpp`, `hw_perflog.cpp`
and `hw_perftrack.cpp` are in `src/common/rendering/hwrenderer/data/`. `vk_renderstate.cpp`, `vk_descriptorset.cpp` and
`vk_compute.h` are in `src/common/rendering/vulkan/renderer/`, `vk_renderdevice.cpp`, `vk_buffer.cpp` and `vk_commandbuffer.cpp` in
`src/common/rendering/vulkan/system/`, `vk_shader.cpp` in `src/common/rendering/vulkan/shaders/`. `main.fp` is
`wadsrc/static/shaders/glsl/main.fp`. `r_utility.cpp` is in `src/rendering/`.

---

## In plain words

1. REMA can draw four ways. **One of them, Vulkan, is the real engine.** Your headset, smoke, sparks and shadows only work there.
2. **A fresh install starts on the old one, OpenGL.** That should flip. Keep OpenGL as the spare tyre.
3. **Drawing both eyes in one go is built, whole, and off.** It is the best thing in this report. Its one known flaw: the right eye
   can miss a sliver at a corner.
4. **On big maps, things vanish by default.** Walls past 4,000 units turn into a flat slab. Monsters past 2,000 units are not drawn at
   all, though they can still shoot you. This came with DoomXR.
5. **A very long wall can vanish while you stand next to it.** The engine only looks at how far away its two ends are.
6. **The main drawing program is nearly seven times the size of normal Doom's**, for every mod. Measured, not guessed.
7. **The five-times-bigger note** sent with every draw costs about one thousandth of a second per 9,000 draws. That is not what slows
   the Ledge. The danger is running out of notes, which makes the engine stop and wait. A big fight drawn for two eyes can get there.
8. The waiting itself is done in one-millisecond naps. Your own recording shows about 4 ms a frame spent there.
9. **Loading in the background is good work:** two helpers, one crash found and fixed, and a safety net when they get stuck.
10. The measuring and crash-report tools cost nothing when off. Keep them.
11. Nothing in this report can put a co-op game out of step.

---

## The table

| Feature | What it does | Who uses it | On by default | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1.1 Vulkan path | Draws everything | VR, every effect | **No.** OpenGL is | LOCAL | - | 1.2, 1.3 | **CORE** |
| 1.2 OpenGL path | Older drawing | SteamVR; the fallback when Vulkan will not start | **Yes** | LOCAL | - | 1.1 | **KEEP** as the fallback, not the start |
| 1.3 OpenGL ES path | A third path for weak hardware | Whoever picks it | No | LOCAL | None | 1.1, 1.2 | **CUT?** (stock code; your choice) |
| 2 Both eyes in one pass | Builds the scene once, draws it twice | Nobody yet | No | LOCAL | Saves work | - | **KEEP** (charter step 1) |
| 3.1 Scene helper thread | Walls, floors and things on a second core | Flat players | Flat yes, VR no | LOCAL | One busy core | - | **KEEP** |
| 3.2 Extra wall helpers | Up to 8 more cores | Nobody yet | No | LOCAL | Busy cores | 3.1 | **KEEP** (work order job 3) |
| 4 Distance limits | Far walls, things and lights are not drawn | Everybody | **Yes** | LOCAL | Saves work | - | **KEEP**, change the numbers |
| 5 The per-draw note | Data sent with every draw | Glow, sweeps | Always | LOCAL | §5 | - | Shrink it (cut line **W**) |
| 6 The per-view block | Data sent once per view | Beams, shapes, stamps, fog | Always | LOCAL | §6 | - | **KEEP**, near its limit |
| 7 The main drawing program | Colours every dot | Everybody | Always | LOCAL | §7 | - | Shrink with **W** and report 11 |
| 8.1 Light limits | 8 lights a wall, 16 a floor, 2,000 units | Everybody | Yes | LOCAL | Saves work | - | **KEEP** |
| 8.2 Four light shortcuts | Remember sums within a frame | Nobody | No | LOCAL | Little | Each other | **CUT?** (**X**) |
| 8.3 Shadows for flashes | A muzzle flash throws shadows | RS_Ballistics | No | LOCAL | One pass a frame | Light shadows | **KEEP** |
| 9 Background loading | Textures and models load on helpers | Everybody on Vulkan | Yes | LOCAL | 2 threads | - | **KEEP** |
| 10 Mirrors, cameras, portals | Caps and throttles | Everybody | Yes | LOCAL | Saves work | Two camera throttles | **KEEP**, fold one in |
| 11 DoomXR's global fade | A second distance fog | A menu row | No | LOCAL | Light | Doom's fog, Radiance's fog | **CUT?** (**Y**) |
| 12 Selaco lightmaps | Baked light in Selaco's maps | Selaco | Only on such a map | LOCAL | None on other maps | - | **MOVE OUT** (goes with **O**) |
| 13 GPU compute, sector watch | Machinery under smoke, debris, scars | Report 10 | Only when used | LOCAL | Nothing when idle | - | **KEEP** |
| 14 Measuring tools | Where the time goes | You and the sessions | No | LOCAL | One test when off | Four of them | **KEEP** two |
| 15 Crash and hang reports | Say why it died | Everybody | Yes | LOCAL | Tiny | - | **KEEP** |

---

## 1. The drawing paths

| Path | Lines in its folder | Can show VR | REMA's effects |
|---|---|---|---|
| Vulkan `src/common/rendering/vulkan` | 28,086 | OpenXR, yours | All |
| OpenGL `src/common/rendering/gl` | 7,780, and 8,236 in `gl_load` | OpenVR only (`01`) | Glow, fog, darkness, beams, stamps |
| OpenGL ES `src/common/rendering/gles` | 8,264 | None | None. It has its own short program |
| Software `src/rendering/swrenderer` | 25,997 | None | None |

**The start is OpenGL** (`src/common/rendering/v_video.cpp:92`). Stock starts on Vulkan where it can. The comment gives the reason: the
SteamVR path needs OpenGL (`v_video.cpp:89-91`). `README.md:190` tells people the engine is Vulkan-only.

**What a flat friend on OpenGL misses:** smoke, sparks, debris, bullet scars, effect lights, heat shimmer, blast ripples, fire volumes,
drawn lines and beams in front of mirrors. Each asks "is this Vulkan?" and does nothing (`hw_drawinfo.cpp:959`, `:1194`, `:1443`,
`:1608`, `:4000`, `:4117`, `src/rendering/hwrenderer/hw_debrispool.cpp:317`, `src/rendering/hwrenderer/hw_effectlights.cpp:171`,
`src/rendering/hwrenderer/hw_surfacedamage.cpp:187`). The game underneath is the same, so he stays in step.

### Is OpenGL worth keeping?

**Yes, as the fallback.** When Vulkan does not start, the game opens in OpenGL instead of not at all
(`src/common/platform/win32/hardware.cpp:84-97`). It is stock code, so it costs little to carry.

**What it does cost:** every number sent to the drawing program is written in four lists that must agree
(`hw_viewpointuniforms.h:63-72`), and one of the four is OpenGL's. The lists have drifted before. The notes in the file record two
slips (`hw_viewpointuniforms.h:706-709`), and OpenGL lacked the beam-scroll numbers until somebody noticed. There is a checker,
`tools/viewpoint_block_check.py`.

**So:** start on Vulkan, keep OpenGL, add no new effects to it. If SteamVR goes (cut line **R**), nothing else needs OpenGL first.

**OpenGL ES** is different. It is built and on in the Windows build (`01`), it draws none of REMA's look, and it cannot do VR. Nothing in
REMA needs it. It is stock code that REMA barely touched (four files, about 18 lines), so keeping it costs a longer build and one more
thing that can break. That is cut line **Z**, and it is a matter of taste.

---

## 2. Both eyes in one pass

`vr_openxr_multiview`, off (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:673`). Report `01` §5 has the headset side. This is how it draws.

1. The frame asks whether this is a normal game view with two eyes (`hw_entrypoint.cpp:398`).
2. Only the first eye builds and draws the scene (`:416`). Before that, both eyes' positions and lenses are worked out and sent
   together (`:498-518`).
3. The card draws each thing once and puts it in both pictures. Each eye reads its own half of the view block (`vk_shader.cpp:515-526`,
   `:686-688`).
4. The second eye then only gets its finishing touches (`hw_entrypoint.cpp:422-458`).

**Portals, mirrors and the sky are handled.** A view inside a portal carries both eyes along (`hw_drawinfo.cpp:3426-3466`, `:4158`).
Smoke, heat and fire volumes publish one set per eye (`:1050`, `:1211`, `:1482`, `:1625`).

**What it saves.** The whole scene build, once per frame. `WORK_ORDER.md` records 10.7 ms down to 6.0 ms in your headset on 2026-12-07.

**What is wrong with it:**

| Fault | Evidence | What you would see |
|---|---|---|
| The right eye borrows the left eye's view of what is hidden | The clipper and the walk through the map use `Viewpoint.Pos`, which is eye 0 (`hw_entrypoint.cpp:496-519`, `hw_drawinfo.cpp:3775-3780`, `hw_clipper.h:187-190`). Nothing widens it | A thin gap at the edge of a corner or door frame, right eye only, close up |
| The flashlight's cone in the air is worked out for the left eye only (found by report `11`, §1.3) | `hw_drawinfo.cpp:3197`, `:3489` | The cone sits in the wrong place in the right eye |
| 3D text and panels meant to differ per eye do not | `hw_sprites.cpp:2906-2917` says so in the log, once | Flat instead of deep |

`WORK_ORDER.md` job 1 already names the first one and the freeze on first use. The flashlight's cone must be fixed too (FIX_LIST 27). Nothing else here stands in the
way of turning it on.

---

## 3. The scene build, and more cores

**What stock does, and REMA keeps:** the main thread walks the map and hands walls, floors and things to one helper thread
(`hw_bsp.cpp:46`, `:1540-1547`).

**In VR the helper is switched off** unless `vr_scene_multithread` is on (`hw_bsp.cpp:1536-1537`, `hw_cvars.cpp:284`). So the headset
build, the slowest part of the Ledge, runs on one core by default.

**Extra wall helpers** (`gl_bsp_worker_threads`, 1 to 8, default 1, `hw_bsp.cpp:47`) are new in REMA. Above 1, walls go out in batches of
96 and are merged at the end (`:55`, `:1583-1620`). Walls with portals or horizons stay on the first helper (`:522-573`).

**One trap for whoever works on job 3:** a wall helper has no view of its own, so it measures wall distance from the player and not from the
portal's camera (`hw_walls.cpp:2591`, `hw_bsp.cpp:500-505`). With more than one helper, the portal fault that `gl_portal_cull_from_view`
cured comes back.

---

## 4. Things that vanish with distance

All of these except the decoration one came from DoomXR. Stock's Vulkan and OpenGL drawing has none.

| What | Past | Setting | Where |
|---|---|---|---|
| Walls | 4,000 units, about 118 m | `gl_line_distance_cull` | `hw_bsp.cpp:474`, `:507-520`, `:690-713` |
| Every thing: monsters, players, items, shots | 2,000 units, about 59 m | `gl_sprite_distance_cull` | `hw_sprites.cpp:1102`, `:1107-1128`, `:1138` |
| Decorations only | 1,200 units | `gl_sprite_decor_distance_cull` | `hw_bsp.cpp:83-95`, `hw_sprites.cpp:1103` |
| Lights | 2,000 units | `gl_light_distance_cull` | `src/playsim/a_dynlight.cpp:46`, `hw_dynlightdata.h:103-130` |

**A culled wall is not just skipped.** It is replaced by a slab wearing the room's ceiling texture (`hw_walls.cpp:2591-2616`), and
everything behind it is closed off (`hw_bsp.cpp:711`). Outdoors it becomes sky.

**A map can set its own limits** with `linedistancecull`, `spritedistancecull` and `decordistancecull` in MAPINFO
(`src/gamedata/g_mapinfo.h:388-396`). 0 means no limit.

**All three are in the renderer options menu** (`wadsrc/static/menudef.txt:3105-3109`). The headset test turns them off.

**In co-op** each player has his own limits. One may see a sniper the other cannot. The game stays in step.

---

## 5. The note sent with every draw

Report `08` §8 counted it: 2,000 bytes against stock's 384. The question passed here was what that costs.

**The copying.** Run on this cloud machine, 2026-12-21, into ordinary memory, best of 200:

| Draws in a frame | Stock's note | REMA's note |
|---|---|---|
| 1,000 | 0.01 ms | 0.06 ms |
| 5,000 | 0.06 ms | 0.57 ms |
| 9,000 | 0.16 ms | 1.08 ms |

Your PC is faster than this machine, but the memory it writes to is slower, so read it as "around a millisecond on a huge scene". On
the Ledge the scene build is 32 to 38 ms. **The copying is not the Ledge's problem.**

**Running out.** The engine has room for about 9,500 draws a frame, stock for 50,600 (`08` §8). Past that it stops, waits for the card to
finish, and starts again (`vk_renderstate.cpp:390-394`, `:514-520`). The wait is made of 1 ms naps (§9.2). `WORK_ORDER.md` says about
4,700 walls and 1,100 sprites are processed in a Ledge frame, before floors, wall pieces and mirrors. **Drawn separately for two eyes,
that is close to the line or over it.** Both eyes in one pass halves it.

**The fix** is in `08` §12.1 and `S1` §3.3: take the 64 floor edges and the sweep bands out of the note. That is what cut line **W** pays for.

---

## 6. The block sent with every view

Once per eye, and again for each mirror, portal and camera picture.

| | Stock | REMA |
|---|---|---|
| Size (compiled and measured) | 260 bytes | **27,072 bytes** |
| Two eyes, as Vulkan binds it | - | 54,272 of 65,536 allowed |

What fills it: beams 10,240 bytes, painted shapes 10,240, surface stamps 4,096, everything else about 2,500
(`hw_viewpointuniforms.h:196-198`, `:375-392`, `:463`, `:518-521`, `:570`, `:645`).

**The cost is small.** A few dozen views make a megabyte. **The limit is the point:** a build check stops the block from growing past what two
eyes can carry (`hw_viewpointuniforms.h:756`). There is room for about 5,600 more bytes per eye. The next big array will not fit. If the
painted shapes go (report 11), 10,240 bytes come back.

---

## 7. The main drawing program

One program colours nearly every dot of every wall, floor, monster and gun.

**Measured 2026-12-21** with the shader compiler that ships in the engine (`libraries/ZVulkan`), the default surface, both trees, same
settings:

| | Stock | REMA | |
|---|---|---|---|
| Lines of source, all parts joined | 1,294 | 7,150 | 5.5 times |
| Instructions | 3,229 | 21,564 | **6.7 times** |
| Branches | 65 | 517 | 8 times |
| Loops | 4 | 30 | |
| Time to build it, on this machine | 4.6 ms | 31.2 ms | 6.8 times |

**What that means:**

- **Start-up.** This program is built again for every surface type and for **every shader a mod brings**, twice each
  (`vk_shader.cpp:77-125`). REMA has 23 surface types, stock 15 (`hw_shaderpatcher.cpp:281-329`). Vulkan has no saved copy of this step;
  only OpenGL does (`src/common/rendering/gl/gl_shader.cpp:58-60`). A mod with 100 shaders adds about 6 seconds here, under 1 in stock.
- **Every frame.** Most of the extra is behind an "is this off?" test, and those are cheap. But a card reserves room for the biggest path
  whether it is taken or not, so a big program can run slower with everything off. **How much was not measured.** It needs your card.
- **Extra sets.** Pinned bloom and the scene tag each need the whole set of programs built again the first time they are used
  (`vk_shader.cpp`, `CompileSceneExtraPrograms`; `vk_renderdevice.cpp:1820`, `:1860`). That is a pause, once a session. Both are off.

**What fills it** is counted part by part in report `11`.

---

## 8. Lights

### 8.1 Limits

| Limit | Default | New in REMA? | Where |
|---|---|---|---|
| Lights on one wall | the best 8 | Yes | `src/playsim/a_dynlight.cpp:51`, `hw_walls.cpp:655-735` |
| Lights on one floor or ceiling | the best 16 | Yes | `a_dynlight.cpp:50`, `hw_flats.cpp:177-232` |
| Lights on all walls, and on all floors, per eye | 1,000 each | DoomXR | `a_dynlight.cpp:48-49` |
| Distance | 2,000 units | DoomXR | `a_dynlight.cpp:46` |

"Best" is nearest for its size. A wall touched by more than 8 lights drops the rest. **This matters for TextureLights** (`S1` §2.2): up to 64
real lamps are fine across a map, but one long wall shows eight.

**A fault:** light distance is measured from the player's eye, even inside a portal (`hw_dynlightdata.h:111`, `:126`). Walls and things were
corrected for this (`hw_bsp.cpp:500-505`), lights were not. A room seen through a far-off linked portal is drawn unlit.

### 8.2 Four shortcuts that nobody turned on

`gl_light_distance_cull_cache`, `gl_light_model_dedupe_cache`, `gl_light_spot_cache`, `gl_light_pos_relative_cache`
(`hw_dynlightdata.cpp:42-45`). All off, all REMA's, only in the developer menu. Each remembers a small sum on the light itself so the
next surface need not repeat it. With more than one scene helper on, several threads would write the same light at once with no lock
(`hw_dynlightdata.h:58-74`, `:117-130`). Off by default, a small gain at best, and unsafe with the setting job 3 will want: **CUT?**

### 8.3 Shadows

- **"Light shadows"** is stock's, off. REMA dropped its picture size from 1,024 to 128 for VR (`hw_shadowmap.cpp:127`).
- **Shadows for lights that ask**, such as a muzzle flash: `gl_light_castshadows`, off (`hw_shadowmap.cpp:87`). They get the first rows, both eyes
  share one pass, and it rests 10 seconds after the last flash (`hw_entrypoint.cpp:108-150`, `hw_dynlightdata.cpp:219-243`).
  RS_Ballistics' menu offers it. Good work.
- **Ray traced** is the top step, decided once at start (`vk_renderdevice.cpp:394-397`). Doors and lifts throw the shadow they had when the
  map began.

**A surprise:** turning on "Light shadows" also turns on shadows under some sprites, and the menu's "Sprite shadows: off" does not
stop them. `r_actorspriteshadow` 0 is read as "not set", and a Selaco setting that no menu shows takes over
(`r_utility.cpp:1515-1521`, `:178`).

---

## 9. Loading and waiting

### 9.1 Background loading

On by default on Vulkan (`hw_cvars.cpp:74-79`). Two helpers decode and upload textures, one reads model files
(`vk_renderdevice.cpp:415-463`). OpenGL loads the old way.

**It has been hard to get right, and the record is good.** The helpers once broke the memory of 1 start in 10. The cure is a lock
(`src/common/textures/image.cpp:71`, `:129`, `:182`), with the test runs written beside the setting (`hw_cvars.cpp:41-73`). A texture thrown away
while a helper still held it now waits its turn (`vk_renderdevice.cpp:1103-1132`). If a helper sticks, the engine gives up after 10 seconds and
loads the slow way (`:1276-1320`).

**One visible effect:** a model that was not loaded with the map is not drawn at all until it arrives (`hw_sprites.cpp:1336-1431`). A monster that
a mod spawns for the first time can be invisible for a moment. It can already hit you.

### 9.2 Waiting for the graphics card

Stock asks the driver to wake it when the card is done. REMA looks once a millisecond instead (`vk_commandbuffer.cpp:183-223`). Its note says why: the
driver ignored its time limit and the game froze for good. Now a stuck card costs 5 seconds and leaves a report (`gpu_stall.txt`). **The price:** each wait
ends up to a millisecond late. This is `WORK_ORDER.md` job 2.

---

## 10. Mirrors, portals and cameras

| What | Default | Where |
|---|---|---|
| Mirrors inside mirrors | 2 deep. Stock 4 | `hw_cvars.cpp:111` |
| Old name for that setting | passes it on, for Selaco | `hw_cvars.cpp:118` |
| Portals per eye | no limit | `src/rendering/hwrenderer/scene/hw_portal.cpp:35`, `hw_drawinfo.cpp:4154` |
| Camera pictures in VR | each redrawn every 3rd frame, taking turns | `hw_entrypoint.cpp:84`, `:770-783` |
| Camera pictures, everywhere | every frame | `hw_entrypoint.cpp:65`, `:768-769` |
| A game camera does not take over your eyes | on | `hw_entrypoint.cpp:76`, `:811-818` |
| Horizons at nearly the same height share one draw | on, within 16 units | `hw_walls.cpp:1280-1301` |

**Two throttles do one job.** `r_camtex_every` (2026-12-03, for one game) skips all cameras on the same frame, which gives an uneven beat.
`vr_camtex_every` (2026-11-27) spreads them out. With both set they multiply. Keep the second.

---

## 11. DoomXR's global fade

A second distance fog with its own colour and shape: `gl_global_fade`, off, in the menu (`hw_cvars.cpp:261-274`,
`wadsrc/static/menudef.txt:3097-3100`). It adds 32 bytes to every note (`hw_renderstate.h:325-331`), a test on every dot
(`main.fp:4595-4629`), six console commands (`src/common/rendering/gl/gl_renderstate.cpp:668-695`) and a branch in ambient occlusion. Doom has distance fog,
and the engine has a better one with a top and a bottom (`08` §3). No caller found in the engine's scripts or the three mods. **CUT?**

---

## 12. Selaco lightmaps: what ordinary maps pay

**Nothing you could measure.** One call a frame that returns after a single test (`hw_entrypoint.cpp:296`,
`src/playsim/a_lightgroup.cpp:55-58`). The lightmap slot in the drawing program is stock's own (`main.fp:4526`, and the same line in
UZDoom 5.0.0). Things near light probes look for the probe a little differently (`hw_sprites.cpp:538-550`), but only on maps that carry probes.

**What it is:** a loader that turns Selaco's packed light into a picture (`src/maploader/maploader.cpp:3564-4072`, 509 lines), and 275 lines for lights
that switch on and off (`src/playsim/a_lightgroup.cpp`, `.h`). It can go with the rest of Selaco's code, cut line **O**.

---

## 13. The machinery under the effects

| Part | What it is for | When idle |
|---|---|---|
| `vk_compute.h`, `vk_compute.cpp` | Lets smoke, debris and scars work things out on the card | Records nothing (`vk_compute.h:26-28`) |
| `hw_sectorplanes.cpp` | Tells an effect that a door or lift moved | Not even set up (`hw_sectorplanes.h:29-30`) |
| `hw_viewlightbuffer.cpp` | The 32 nearest lights, for lit smoke and chips | Not filled |
| `hw_screentiles.h` | Skips parts of the screen an effect cannot reach | Not run |

All four are clean, and watched over by report `10`'s effects. The bill is in what every drawing step must be able to reach: 11 shared lists for one stage
of the program, where Vulkan promises 4 (`vk_descriptorset.cpp:547-567`). Desktop cards allow far more. A phone or a stand-alone headset may not, so
**a Quest version would start by cutting here.**

---

## 14. Measuring

| Tool | What you get | Lines | Verdict |
|---|---|---|---|
| `perf_track` | One row per frame in a file, and a summary with the reason for each hitch | 1,015 | **KEEP.** The headset test uses it |
| `r_perflog` | A block of text every few seconds | 1,035 | **KEEP.** Feeds the one above |
| `rs_perf` | A panel in front of your eyes | 196 | Selaco's. At this commit only half its numbers were connected (`src/rs_perf.cpp:23-25`). `main` connected the rest on 2026-12-21 |
| `stat gpu`, `bench` | Stock's | - | Stock |

`rs_perf` also holds `RSPerf.SetQuality`, which lets Selaco's pack change seven graphics settings from a script (`src/rs_perf.cpp:141-155`). It goes with **O**.

---

## 15. Crash and hang reports

All of it only reports. None of it changes the game.

| What | On | Where |
|---|---|---|
| Names the pass the card was in when it died | yes | `vk_renderdevice.cpp:117` |
| Says what lived at the address that broke | yes | `:122` |
| Render targets get memory of their own | yes. **This one changes behaviour**: it is a cure under test | `:126` |
| Writes every thread's position when the game stops for 12 seconds | yes, Windows | `src/common/platform/win32/i_hangwatch.cpp:179`, `src/common/engine/i_hangwatch.h:41-60` |
| Out-of-range reads give zero | no, a test switch | `vk_renderdevice.cpp:127` |

---

## 16. Netplay

Everything here is **LOCAL**. The settings are saved on each PC and never sent. A search of the game logic for the distance limits, the light
shortcuts and the camera settings finds no reader. What the drawing code writes on a thing is its own memory of what it last drew
(`hw_sprites.cpp:1313-1330`, `:1434`).

One stock habit is worth knowing: with a see-through camera view, the drawing code asks the game "can he see me?" for up to 20 monsters
(`hw_bsp.cpp:1641-1651`). It throws no dice, and stock does the same.

---

## 17. Settings

**New or changed defaults a player would notice** (stock's value first):

| Setting | Stock | REMA | You see | Where |
|---|---|---|---|---|
| `vid_preferbackend` | best available | OpenGL | §1 | `v_video.cpp:92` |
| `gl_texture_filter` | 6, smooth | 0, sharp pixels, **no small versions for distance** | Far floors sparkle as your head moves | `hw_cvars.cpp:216`, `src/common/rendering/vulkan/textures/vk_samplers.cpp` |
| `gl_texture_filter_anisotropic` | 16 | 4 | Nothing: it only works with smoothing on | `hw_cvars.cpp:208` |
| `vid_contrast`, `vid_saturation`, `vid_brightness` | 1, 1, - | 1.1, 1.2, 0.05 | A punchier picture | `hw_cvars.cpp:146-161` |
| `gl_plane_reflection` | on | off | No mirror floors | `:124` |
| `r_quakeintensity` | 1 | 0 | Earthquakes do not shake the view. The controllers still rumble | `r_utility.cpp:170` |
| `r_actorspriteshadow` | 1 | 0 | No blob shadows | `r_utility.cpp:190` |
| `gl_billboard_faces_camera` | off | on | Flat monsters turn to you, not to the screen | `hw_sprites.cpp:138` |
| `gl_precache` | off | on | Longer loads, fewer hitches | `hw_cvars.cpp:244` |
| `screenblocks` | 10 | 11 | No border | `r_utility.cpp:520` |

**No menu row:** `r_camtex_every`, `vr_camtex_every`, `vr_camerapanel`, `r_horizon_merge`, `gl_portal_cull_from_view`, `r_shadowquality`,
`gl_link_playerlights`, `gl_selflighting`, `r_lateframeview`, and four `vk_` crash-report switches.

**Read by nothing:** `gl_link_playerlights` (`r_utility.cpp:185`). Its note says it is only there so Selaco's menu does not break.

The other renderer settings do what their name says. The full list belongs to report `15`.

## 18. For a mod or a map

```
// MAPINFO: a map with a long view. 0 = draw at any distance.
map MAP01 "The Long Road"
{
    linedistancecull = 0
    spritedistancecull = 6000
}
```

```
// ZScript: eight sets of four numbers that every GLDEFS surface shader can read as uSceneParams[slot]. Vulkan only,
// drawing only, this PC only. In the shader, test #ifdef uSceneParams so it still compiles elsewhere.
SceneParams.Set(0, (1.0, 0.5, 0.0, 1.0));
```

Also new: `Screen.GetDeviceList`, `Screen.GetScreenList` (Selaco's menu), `Screen.GetWindowWidth`, `GetWindowHeight`. No caller found in the engine's
scripts or the three mods.

---

## 19. What looks wrong, worst first

1. **A fresh install starts on OpenGL** (§1). No VR, and none of the effects.
2. **Things vanish on big maps by default** (§4). Monsters past 2,000 units shoot you unseen.
3. **A long wall vanishes beside you** (§4). `IsDistanceCulled` asks whether **both ends** are too far, never the middle (`hw_bsp.cpp:514-518`). Run on the
   engine's own vector code: a wall 9,000 units long, seen from 64 units away, is culled. A 7,900-unit wall is not. It takes a straight wall over 8,000 units
   that the map builder did not split. You would see a slab of ceiling texture, or sky, in its place.
4. **The note can run out in a big two-eyed scene** (§5).
5. **"Light shadows" switches sprite shadows on, and "off" does not stop them** (§8.3).
6. **Lights behind a far portal go out** (§8.1).
7. **More than one wall helper brings the portal fault back** (§3). Off by default.
8. **Two camera throttles multiply** (§10).
9. **A just-spawned model can be invisible for a moment** (§9.1).

## 20. Doubles and leftovers

| Part | Two reasons | Lines a cut would remove |
|---|---|---|
| **X** Four light shortcuts | Off, and only the developer menu names them. Not safe with extra helpers | About 90 in 7 files |
| **Y** Global fade | Off. Doom's fog and the fog layer do the job. No caller found in the engine's scripts or the three mods | About 90 in 12 files, and 32 bytes off every note |
| **Z** OpenGL ES path | No REMA effect or VR on it. OpenGL already is the fallback | 8,264, all stock |
| `r_camtex_every` | Off. Replaced by `vr_camtex_every` | 6 |
| `gl_link_playerlights` | Read by nothing | 1, with **O** |
| Selaco lightmaps | Only Selaco's maps | About 800, with **O** |

## 21. Not settled

| Question | What would settle it |
|---|---|
| Does the big program slow your card when every effect is off? | One headset run against a build with **W** and the shapes taken out |
| Does the Ledge pass 9,500 draws? | A counter for blocks used. `perf_track` records walls, floors and things but not draws |
| Do the distance limits still pay for themselves with both eyes in one pass? | The headset test with them on and off. It has only been run with them off |
| How often does the right eye miss a sliver? | You, at a door frame, with `vr_openxr_multiview 1` |
| Did `vk_dedicated_attachments` end the graphics card resets? | The date of the next one, or no next one |
