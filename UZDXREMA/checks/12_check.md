# Check of 12_RENDERER.md

Checked 2026-12-21 on engine `1f598f452a`, by the same session that wrote it (no second reader: one session is doing the survey).
The game was not started.

**Every citation was opened first**, all 146, by a small script that prints the text each one points at. That pass moved eight that were off by a few
lines. The sample below was drawn after it.

**Sample:** seed `12112`, 20 of 146. "Line" is the line in the report.
**Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 79 | `v_video.cpp:92` | The engine starts on OpenGL | OK |
| 2 | 84 | `hw_drawinfo.cpp:4000` | Particles ask "is this Vulkan?" | OK |
| 3 | 93 | `hw_viewpointuniforms.h:63-72` | Four lists that must agree | OK |
| 4 | 107 | `hw_vrmodes.cpp:673` | Both eyes in one pass is off | OK |
| 5 | 117 | `hw_drawinfo.cpp:1625` | Fire volumes publish one set per eye | OK |
| 6 | 137 | `hw_cvars.cpp:284` | The VR scene helper is off | OK |
| 7 | 155 | `hw_bsp.cpp:507-520` | The wall distance rule | OK |
| 8 | 156 | `hw_sprites.cpp:1102` | Things stop at 2,000 | OK |
| 9 | 188 | `vk_renderstate.cpp:390-394` | Out of notes: wait, then write again | OK |
| 10 | 206 | `hw_viewpointuniforms.h:570` | 128 beam looks in the view block | OK |
| 11 | 257 | `hw_dynlightdata.h:111` | Light distance from the player's eye | OK |
| 12 | 257 | `hw_dynlightdata.h:126` | The same, in the shortcut | OK |
| 13 | 265 | `hw_dynlightdata.h:117-130` | The shortcut writes the light, no lock | OK |
| 14 | 271 | `hw_dynlightdata.cpp:219-243` | Shadows rest 10 seconds after a flash | OK |
| 15 | 290 | `image.cpp:129` | The lock | OK |
| 16 | 325 | `hw_renderstate.h:325-331` | Global fade's part of the note | OK |
| 17 | 325 | `menudef.txt:3097-3100` | Its menu rows | OK |
| 18 | 346 | `vk_compute.h:26-28` | Nothing recorded when idle | OK |
| 19 | 409 | `hw_cvars.cpp:244` | Precache is on | OK |
| 20 | 415 | `r_utility.cpp:185` | A setting nothing reads | OK |

## What was run

| Test | How | Result |
|---|---|---|
| Size of the main drawing program | `libraries/ZVulkan`'s own compiler, same options as `vulkanbuilders.cpp:268-308`. The program text was joined the way `VkShaderManager::LoadFragShader` joins it: default surface, normal pass, alpha test on, one eye. Both trees | 3,229 and 21,564 instructions; 4.6 and 31.2 ms, best of 5 |
| Copying the note | 384 and 2,000 bytes per draw, in C, into ordinary memory, best of 200 | In §5. Memory shared with a graphics card is slower to write |
| The view block | The real header, compiled | 27,072 bytes; stock 260 |
| A long wall | The four lines of `IsDistanceCulled`, retyped, on the engine's own `vectors.h` | 9,000 units long, 64 away: culled |

## What I tried to break

- **"Stock has no distance limits."** Too broad. Stock's software path has them, set so far out that they never bite
  (UZDoom `src/rendering/swrenderer/scene/r_opaque_pass.cpp:72-79`). Now says "stock's Vulkan and OpenGL drawing".
- **"The five-times note slows every frame."** Could not hold it up. About a millisecond at 9,000 draws, against 32 to 38 ms of scene build on the Ledge.
  `08` calls the note "the real cost"; the real risk is running out of room.
- **"Selaco lightmaps cost every map."** They do not. The slot in the drawing program is stock's own.
- **Cut line X.** Searched the engine and its menus for the four names, and `data/settings.tsv` for the three mods. Only the developer menu, the benchmark text and the code itself.
- **Cut line Y.** Same search. Only its own menu, its console commands and the code itself.
- **"Nothing here can put co-op out of step."** Searched `src/playsim`, `src/d_net.cpp` and `src/g_game.cpp` for the distance limits, the shortcuts and the camera
  settings. No reader.

## Not settled

What the big program costs a real card, and whether the Ledge runs out of notes. Both need a headset run.
