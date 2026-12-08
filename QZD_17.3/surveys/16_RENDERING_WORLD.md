# 16 — Rendering the world: everything a mod can drive that is not a model

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every unprefixed `path:line` is repo-relative at that tag.

**Second tree.** Paths that start with `QuestZDoom:` are in the wrapper repo `github.com/emawind84/QuestZDoom`
at tag `qzd17.3`. It holds the Quest's native OpenXR layer and the launcher files. Its engine submodule is
pinned to the engine tag, so the two match.

**The question:** beyond models, what can a mod make the world look like on a stock QZD 17.3 install, and
what does each thing cost on a Quest? Which renderer does the headset really run, and what does it drop?

**Scope.** Models, skins, translations on models, render styles on models, material shaders, post-process
shaders, lights on models, and canvas or camera textures used as skins are in
[`12_MODEL_LOOKS`](12_MODEL_LOOKS.md). They are linked here, not repeated. Map formats, line specials,
portals as map geometry and MAPINFO as a whole are in [`20_MAPS_LEVELS`](20_MAPS_LEVELS.md). HUD and menus
are for report 19. Particles and decals in detail are for report 17.

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works through a side door with a cost) or **WALL** (the engine cannot do it; the
missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Costs come from
reading what the code does per frame and per eye. Where a behaviour depends on the headset's driver, the
report says so and lists it under "Not settled".

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Sprites with 1, 8 or 16 rotations, flips, scale, offsets | EXISTS | S each | §4 |
| 2 | Flat, wall and rolled sprites (`+FLATSPRITE`, `+WALLSPRITE`, `+ROLLSPRITE`) | EXISTS | S | §4.2 |
| 3 | Billboards that turn toward the viewer's position | EXISTS, on by default (`gl_billboard_faces_camera`); computed from the head centre, same in both eyes | S | §4.3 |
| 4 | Sprite or model farther than 2000 units from the view | **Dropped by default** (`gl_sprite_distance_cull`) | — | §2.6, §4.6 |
| 5 | A view longer than 4000 units | **Closed by default** with a wall of ceiling texture or sky (`gl_line_distance_cull`) | — | §2.6 |
| 6 | Sprite shadows | EXISTS but **off by default** (`r_actorspriteshadow 0`) | S-M | §4.7 |
| 7 | Fuzz (Spectre) shaders on sprites | EXISTS (`gl_fuzztype 8`) | M | §4.8 |
| 8 | Composite textures, patch blend, rotate, flip, translation (TEXTURES) | EXISTS; built once on the CPU | S draw | §5 |
| 9 | High-resolution replacements (`hires/`, `remap`, `define`) | EXISTS | memory only | §5.4 |
| 10 | PNG, JPEG, DDS, TGA, PCX, QOI, WebP, patch and flat formats | EXISTS; all uploaded as uncompressed RGBA8 | memory | §5.5 |
| 11 | GPU-compressed textures | **WALL** (upload format is fixed) | — | §5.5 |
| 12 | Animated textures, ranges, random, oscillate, switches, animated doors | EXISTS | S | §6 |
| 13 | `warp` and `warp2` with speed | EXISTS (shader) | S-M | §6.3 |
| 14 | `warp3` in ANIMDEFS | **WALL** (keyword not parsed; the shader file is shipped but unused) | — | §6.3 |
| 15 | Fire textures (`firetexture`) | EXISTS | S-M | §6.5 |
| 16 | Camera textures on world surfaces | EXISTS; one extra mono scene render per frame each; the distance culls still measure from the player | L | §6.4, §12.5, §2.6 |
| 17 | GLDEFS point, pulse, flicker, sector lights and `object`/`frame` bindings | EXISTS, but `gl_lights` defaults **off** and the stock launcher does not turn it on | M-L | §7, §8 |
| 18 | Spotlights | EXISTS; the cone is dropped by the lite shader (the light becomes a point light) | M | §8 |
| 19 | Light shadows from level lines (shadowmap) | Code is compiled; **off by default**; never run on the GLES-2 backend | L | §8.4 |
| 20 | More than 17 lights of one kind on one surface | **Dropped** by the shader loop of normal materials (`gl_light_range_limit 64`) | — | §8.3 |
| 21 | Glowing flats and walls (GLDEFS `glow`, `SetGlowColor`) | EXISTS; dropped when the player picks the lite shader | S | §7.4, §9.3 |
| 22 | Brightmaps on world textures and sprites | EXISTS | S | §7.5 |
| 23 | GLDEFS `detail` block | **Parsed and ignored** | — | §7.7 |
| 24 | Custom material shaders on world textures | EXISTS (see `12_MODEL_LOOKS` §7) | M | §7.6 |
| 25 | Sector light, colour, fade, per-plane and per-tier colours, colorization | EXISTS, all scriptable; additive colours, gradients, desaturation and colorization are dropped by the lite shader | S | §9 |
| 26 | Fog: map fade, outside fog, densities, sector fade | EXISTS; coloured fog dropped by the lite shader | S | §9.4 |
| 27 | Screen tints from `A_SetBlend`, sector colormaps, `Screen.Dim` | EXISTS in VR, drawn over the whole eye image; by the code each tint is drawn twice per eye, so it shows stronger than asked | S | §10 |
| 28 | Pain, pickup, powerup and underwater tints | **Zeroed by default** (four `*_fade_scalar` cvars default 0) | — | §10.2 |
| 29 | Invulnerability and light-amp colormaps | EXISTS in VR (post-process pass per eye) | M | §10.3 |
| 30 | Sky textures, double sky, scrolling, `Level.ChangeSky`, per-sector sky | EXISTS | S | §11 |
| 31 | Cube skyboxes (GLDEFS `skybox`) | EXISTS | S | §11.3 |
| 32 | `SkyViewpoint` 3D skyboxes | EXISTS; rendered from one point, so no stereo depth; the distance culls still measure from the player | M-L | §11.4, §2.6 |
| 33 | Line portals, sector portals, mirrors | EXISTS; every visible portal is a nested scene, per eye | L | §12 |
| 34 | Flat (floor and ceiling) reflections | EXISTS but **off by default** (`gl_plane_reflection`) | L | §12 |
| 35 | Scrolling, scaling, rotating and swapping textures from ZScript | EXISTS | S | §13 |
| 36 | Translucent and additive walls, flats and 3D floors | EXISTS; sorted, no depth write | M | §14 |
| 37 | Changing the field of view (zoom) | **WALL in VR** (projection comes from the headset) | — | §2.7 |
| 38 | Bloom, SSAO, tonemap, FXAA, lens | Code is compiled on Quest; all **off by default**; player-only switches | L | §2.5 |
| 39 | Engine multisampling of the scene | `gl_multisample` defaults to 1 (none); the launcher's `--msaa` is a different thing | M | §2.5 |
| 40 | Decals on walls | EXISTS, cap is 20 by default (`cl_maxdecals`) | S | §16 |
| 41 | Screenshot from script | EXISTS (`Level.MakeScreenShot`) | hitch | §17 |

---

## 1. Twelve facts that shape the whole area

1. **The headset runs the desktop "OpenGL" backend on a GLES 3 context.** The makefile compiles both the
   `gl` and the `gles` backend and no Vulkan (`mobile/Android_src.mk:505-531`, define `HAVE_GLES2` at `:15`).
   The video code picks the `gl` backend unless `vid_preferbackend` is exactly 2
   (`src/posix/nosdl/glvideo.cpp:118-136`), the cvar defaults to 0 (`src/common/rendering/v_video.cpp:97`), and
   the stock command line sets no cvar (`QuestZDoom:assets/commandline.txt:1`). Shaders are compiled as
   `#version 310 es` (`src/common/rendering/gl/gl_shader.cpp:402-403`).
2. **Everything in the scene is done once per eye.** The eye loop clears and redraws the whole scene, runs
   the post-process passes and adds the screen blend for each eye
   (`src/rendering/hwrenderer/hw_entrypoint.cpp:146-210`). There is no multiview path in the engine: each eye
   has its own texture, copied to the headset by one full-screen draw
   (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:239-260`, `:485-498`).
3. **Distance culls are on by default.** Actors past 2000 units are not drawn
   (`src/rendering/hwrenderer/scene/hw_sprites.cpp:763-787`). Lines past 4000 units are replaced
   (`src/rendering/hwrenderer/scene/hw_bsp.cpp:267-280`, `:357-372`). Lights past 2000 units are skipped
   (`src/playsim/a_dynlight.cpp:73`, `src/common/rendering/hwrenderer/data/hw_dynlightdata.h:60-70`). All three
   are player cvars a mod cannot rely on. All three measure from the main view's position, also inside
   portals, 3D skyboxes and camera textures (§2.6).
4. **Dynamic lights are off in source and the launcher does not change that.** `gl_lights` defaults false
   (`src/g_cvars.cpp:76`), the level only has lights when it is on (`src/d_main.cpp:409-415`), and the stock
   command line has no `+set` (`QuestZDoom:assets/commandline.txt:1`). Whatever the player's config holds
   decides it.
5. **The player owns a "lite shader" switch that removes world looks.** `gl_lite_shader` (default false,
   `gl_shader.cpp:55`) defines `SHADER_LITE` for every material program (`gl_shader.cpp:715-716`) and forces
   the plain Doom light mode (`src/g_level.cpp:164-165`). With it on, the shader skips desaturation, the
   software light equation, light fading in fog, wall glow and coloured fog
   (`wadsrc/static/shaders/glsl/main.fp:87-88`, `:712-743`, `:885-888`). It also skips colorization, additive
   colours and wall colour gradients (`main.fp:228-252`), and spotlight cones and shadowmap tests
   (`wadsrc/static/shaders/glsl/material_normal.fp:9-34`). The full list is in §9.4.
6. **Billboards are computed from the head centre, not per eye.** The facing angle uses
   `Viewpoint.CenterEyePos` (`hw_sprites.cpp:594`, `:449-460`), which is set once before the eye loop
   (`src/rendering/r_utility.cpp:1236`). The per-eye shift is applied to `vp.Pos` only
   (`hw_entrypoint.cpp:182`). So a sprite is the same quad in both eyes and reads as a flat card with correct
   stereo depth.
7. **Full-screen tints are drawn straight over each eye image; the rest of the 2D layer goes on the HUD
   quad.** `Dim` marks its quad as "outside 2D" in VR (`src/common/2d/v_draw.cpp:1730-1743`). The VR flush
   draws those with a full-eye projection, then switches to the HUD projection for everything else
   (`src/common/rendering/gl/gl_postprocess.cpp:130-145`; `hw_openxrdevice.cpp:342-361`, `:325-340`). By the
   code each tint is queued once per eye and every queued copy is drawn in each eye, so it is applied twice
   (§10.1).
8. **Textures are uncompressed, 4 bytes per texel, on the GPU.** The upload format is fixed: `GL_RGBA8`
   (`src/common/rendering/gl/gl_hwtexture.cpp:83`), which the mobile build turns into `GL_BGRA` (`gl_hwtexture.cpp:157-158`),
   and textures bigger than the driver limit are scaled down on the CPU (`gl_hwtexture.cpp:123-133`). Memory,
   not decode format, is the texture budget.
9. **Translucent things never write depth, and every ordinary sprite is in that pass.** The translucent
   pass turns depth writes off (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:603`) and sorts walls, flats
   and sprites on the CPU (`src/rendering/hwrenderer/scene/hw_drawlist.cpp:641-707`). Face and flat sprites
   are put on that list even when they are solid (`src/rendering/hwrenderer/scene/hw_drawlistadd.cpp:141-152`).
   Sorting runs per eye. Solid models are drawn earlier with depth writes, so a sprite is still hidden
   correctly by a model in front of it (§4.9).
10. **Every portal is another scene.** A visible portal sets up a stencil and draws a nested scene
    (`hw_drawinfo.cpp:622-636`), inside the eye loop, so twice per frame. Mirror and line-portal recursion
    is capped by `r_mirror_recursions` (default 2, `src/common/rendering/hwrenderer/data/hw_cvars.cpp:62-66`).
11. **Camera textures are mono and render once per frame.** They are drawn before the eye loop with
    `toscreen` false (`hw_entrypoint.cpp:393-404`), and a view that is not "to screen" always uses the mono
    mode (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:223`).
12. **The headset sets the field of view.** `SetFieldOfView` is compiled out and `GetFieldOfView` returns the
    headset value (`r_utility.cpp:185-198`); the eye projection comes from the OpenXR layer
    (`hw_openxrdevice.cpp:229-237`). Zoom effects do nothing to the 3D view.

---

## 2. The renderer the Quest build really uses

### 2.1 What is compiled

| Item | Value | Citation |
|---|---|---|
| Defines | `__MOBILE__`, `USE_OPENXR`, `NO_SWRENDERER`, `HAVE_GLES2` | `mobile/Android_src.mk:9`, `:15` |
| `gl` backend sources (the GL 3.3+ renderer) | compiled | `Android_src.mk:505-517` |
| `gles` backend sources (the GLES 2 style renderer) | compiled | `Android_src.mk:518-531` |
| Vulkan | not compiled (no `vulkan` in any `mobile/*.mk`; search: `grep -n -i vulkan mobile/*.mk`, no hits) | — |
| Link library | `-lGLESv3`, `-lEGL` | `Android_src.mk:627`, `:629` |
| EGL config | requires the ES3 bit; the context is created as client version 3 and bound to the OpenXR session as an OpenGL ES binding | `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:420-424`, `:454-460`, `:1498-1503` |
| VR mode | `vr_mode` is forced to 15 (OpenXR mobile) | `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:56-61`, `:264-266` |

### 2.2 Which backend runs

`NoSDLGLVideo::CreateFrameBuffer` resets `vid_preferbackend` to 0 unless it is 2, and creates the GLES
backend only for 2 (`src/posix/nosdl/glvideo.cpp:123-135`). The cvar is archived in the global config and
needs a restart (`src/common/rendering/v_video.cpp:97`), and the video menu exposes it
(`wadsrc/static/menudef.txt:2692`). So:

- **Default (0): `OpenGLRenderer`, the `src/common/rendering/gl/` code, on GLES 3.** This report describes
  this path unless it says otherwise.
- **Player choice (2): `OpenGLESRenderer`, the `src/common/rendering/gles/` code.** §2.4 lists what it drops.

A mod cannot set this cvar for the player (see `24_CVARS` "Writing cvars from ZScript" and "Render switches
that can turn a mod's look off").

### 2.3 How the default backend is adapted to GLES

| Area | What the mobile build does | Citation |
|---|---|---|
| GL version | treated as 3.3, GLSL forced to 3.31 internally | `src/common/rendering/gl_load/gl_interface.cpp:141-142`, `:166-175` |
| Shader language | every material program starts with `#version 310 es` | `gl_shader.cpp:402-403` |
| Post-process and helper programs | also `#version 310 es`, whatever number the lump asks for, with `highp` precision lines | `src/common/rendering/gl/gl_shaderprogram.cpp:269-285` |
| Clip planes | flagged as missing, unless the driver lists `GL_EXT_clip_cull_distance` | `gl_interface.cpp:143`, `:164` |
| Clip-plane fallback | the vertex program passes clip distances as varyings and the fragment program discards | `gl_shader.cpp:413-414`; `wadsrc/static/shaders/glsl/main.vp:141-150`; `main.fp:854-856` |
| Light and bone storage | shader storage buffers are flagged as present | `gl_interface.cpp:144`; used when `gl_storage_buffer_type` is 1 and the vendor is not Intel, `src/common/rendering/v_video.h:184-187`; define at `gl_shader.cpp:416-420` |
| Persistent buffers | never flagged on mobile (the flag is only set for GL 4.5) | `gl_interface.cpp:176-180` |
| Texture upload | 4-byte textures go up as BGRA; 1 to 3 byte ones keep their own format | `gl_hwtexture.cpp:137-159` |
| Anisotropic filtering | the sampler call is compiled out | `src/common/rendering/gl/gl_samplers.cpp:129-131` |
| `GL_MULTISAMPLE` toggle, line smoothing | compiled out | `src/common/rendering/gl/gl_renderstate.cpp:570-582` |
| Depth clamp | not enabled at start-up; `SetDepthClamp` still calls `glEnable(GL_DEPTH_CLAMP)` | `src/common/rendering/gl/gl_framebuffer.cpp:162-164`; `gl_renderstate.cpp:615-621` |
| SSAO noise texture | 16-bit signed format replaced by 8-bit | `src/common/rendering/gl/gl_renderbuffers.cpp:314-327` |
| Screen wipes and screenshots | done by a shader blit, not a framebuffer copy | `gl_framebuffer.cpp:665-681`, `:548-562` |
| Scene buffers | a floating-point `GL_RGBA16F` pipeline texture for colour, `GL_DEPTH24_STENCIL8` for depth and stencil | `gl_framebuffer.cpp:666-669` (source comment); `gl_renderbuffers.cpp:213-228` |

No `gl_` cvar is forced under `__MOBILE__`. The search
`grep -rn "__MOBILE__\|USE_OPENXR" src --include=*.cpp --include=*.h` finds the items above, the forced
`vr_mode`, the fixed FOV (§2.7), the app restart, VR movement input and audio; none of them writes a render
cvar.

### 2.4 What the other backend (`vid_preferbackend 2`) drops

| Feature | On the GLES backend | Citation |
|---|---|---|
| Clip planes | always flagged missing | `src/common/rendering/gles/gles_system.cpp:170` |
| Lights per surface | at most `gles_max_lights_per_surface`, default 32 | `gles_system.cpp:10`, `:181` |
| Specular and PBR materials | every lit material uses the normal light program | `src/common/rendering/gles/gles_shader.cpp:262-263` |
| Shadowmaps | the backend does not override `UpdateShadowMap`, so the base no-op runs | `src/common/rendering/v_video.h:263`; search `grep -n UpdateShadowMap src/common/rendering/gles/*.cpp`, no hits |
| SSAO | the backend does not override `AmbientOccludeScene` | `v_video.h:259`; same search, no hits |
| Shader sources | taken from `shaders_gles/` instead of `shaders/`; a mod's own shader path is kept | `gles_shader.cpp:255-257` |
| Post-process passes | still run unless the GLSL level is 100 | `src/common/rendering/gles/gles_postprocess.cpp:64-75` |

A material shader written for the default backend is fed to a different base program there. Treat the GLES
backend as "the look may differ" and test it once if the mod's audience uses it.

### 2.5 Post-process and anti-aliasing features

All of these are player cvars; a mod cannot switch them (same rule as §2.2).

| Feature | Cvar and default | Where it runs | Citation |
|---|---|---|---|
| Bloom | `gl_bloom` false | pass 1, per eye | `src/common/rendering/hwrenderer/postprocessing/hw_postprocess_cvars.cpp:30`; `src/common/rendering/hwrenderer/postprocessing/hw_postprocess.cpp:1132-1137` |
| Tonemap | `gl_tonemap` 0 | pass 2, per eye | `hw_postprocess_cvars.cpp:41-45`; `hw_postprocess.cpp:1139-1146` |
| Lens distortion | `gl_lens` false | pass 2 | `hw_postprocess_cvars.cpp:47` |
| FXAA | `gl_fxaa` 0 | pass 2 | `hw_postprocess_cvars.cpp:53-59` |
| SSAO | `gl_ssao` 0 | G-buffer pass in the eye loop | `hw_postprocess_cvars.cpp:61-65`; `hw_entrypoint.cpp:153-159`; `hw_drawinfo.cpp:1075-1079` |
| Dither depth | `gl_dither_bpc` 0 | present shader | `gl_postprocess.cpp:48`, `:230-236` |
| Scene multisample | `gl_multisample` 1 | scene buffers; more than 1 creates multisample buffers | `gl_renderbuffers.cpp:37`, `:143`, `:194-208` |
| Mod post-process shaders | `gl_custompost` | `beforebloom` in pass 1, `scene` in pass 2 | `hw_postprocess.cpp:1135`, `:1145`; details in `12_MODEL_LOOKS` §12 |

**The launcher's `--msaa` is not scene anti-aliasing.** The wrapper's sample count
(`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:56`, set from `--msaa` at
`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:590-593`) is applied to the headset swapchain
buffers (`TBXR_Common.cpp:748-756`). The engine only draws one full-screen quad into those
(`hw_openxrdevice.cpp:239-260`). Edge anti-aliasing of the scene comes from `gl_multisample`, which defaults
to none. By code reading; confirm on device.

**Resolution.** The eye buffer is the headset's recommended size times the launcher's supersampling factor
(`TBXR_Common.cpp:1486-1487`; factor clamp at `QzDoom_OpenXR.cpp:266-274`). The six profile command lines
pass `--supersampling 1.0 --msaa 1` (`QuestZDoom:assets/profiles/commandline_Doom.txt:1`; the other five
files in that folder were read and carry the same two flags). The stock `commandline.txt` passes neither
flag (`QuestZDoom:assets/commandline.txt:1`), so without a profile the factor is 1.25
(`QzDoom_OpenXR.cpp:266-270`) and the swapchain sample count stays at its initial 2 (`TBXR_Common.cpp:56`).

### 2.6 Budgets and culls that only this fork has

These are all in the stock menus (`menudef.txt:3252-3269`, `:3309-3315`). A mod must look right with any
of them.

| Cvar | Default | Effect | Citation |
|---|---|---|---|
| `gl_sprite_distance_cull` | 2000 | an actor farther than this from `r_viewpoint.Pos` is not drawn; sprites **and models**; 0 disables | `hw_sprites.cpp:763-776`, `:786-787` |
| `gl_line_distance_cull` | 4000 | a seg with both ends farther than this is not drawn; in its place the engine draws the sky, or a wall textured with the sector's ceiling flat, and closes the view behind it | `hw_bsp.cpp:267-280`, `:357-372`; `src/rendering/hwrenderer/scene/hw_walls.cpp:2218-2235` |
| `gl_light_distance_cull` | 2000 | a dynamic light farther than this does not light walls, flats or models | `a_dynlight.cpp:73`; `hw_dynlightdata.h:60-70`; uses at `hw_walls.cpp:463`, `src/rendering/hwrenderer/scene/hw_flats.cpp:170`, `src/rendering/hwrenderer/scene/hw_spritelight.cpp:248` |
| `gl_light_wall_max_lights` | 1000 | light-to-wall tests per eye; past it, walls get no more lights that eye | `a_dynlight.cpp:76`; `hw_walls.cpp:461-465` |
| `gl_light_flat_max_lights` | 1000 | the same for flats | `a_dynlight.cpp:75`; `hw_flats.cpp:166-175` |
| `gl_light_range_limit` | 64 | per-surface cap inside the shader loop (§8.3) | `a_dynlight.cpp:77`; `src/common/rendering/hwrenderer/data/hw_renderstate.h:789` |
| `gl_light_max_intensity` | 1000 | clamps a light's radius | `a_dynlight.cpp:72`, `:245` |
| `gl_light_max_collected_subsectors` | 1000 | stops a light's spread through sections | `a_dynlight.cpp:74`, `:559-560` |
| `gl_max_vertices` | 0 (off) | when set, walls and flats past the per-eye vertex count are not drawn | `hw_flats.cpp:52`, `:204-207`; `hw_walls.cpp:102-104` |
| `gl_max_portals` | -1 (off) | when set, portals past the per-eye count are not drawn | `src/rendering/hwrenderer/scene/hw_portal.cpp:41`; `hw_drawinfo.cpp:624` |
| `gl_global_fade` | false | a player-side distance fade to a colour | `hw_cvars.cpp:138-151`; `hw_renderstate.h:781-790` |

The per-eye counters are reset at the top of each eye (`hw_entrypoint.cpp:148`).

**The three distance culls measure from the player, not from the view being drawn.** Each test reads the
global `r_viewpoint.Pos` (`hw_sprites.cpp:771`; `hw_bsp.cpp:275-276`; `hw_dynlightdata.h:66`; the global is
`src/rendering/r_utility.cpp:201`). A portal changes only the draw-info's own copy of the viewpoint
(`hw_portal.cpp:625`, `:712`, `:815`), and a camera texture is rendered with a local viewpoint
(`hw_entrypoint.cpp:399-401`), so the global keeps the main view's position. So with the defaults:

- an actor or model inside a 3D skybox, behind a line portal or in a camera's room is not drawn when it is
  more than 2000 units from the player's real position, however close it is to the viewpoint that shows it;
- lines there are replaced when they are more than 4000 units from the player;
- a 3D skybox room built far outside the playable map, or a security camera in a distant room, shows no
  actors and can show ceiling-textured walls in place of its geometry.

The class `DistanceCheck` test is different: it uses the viewpoint being drawn (`hw_bsp.cpp:617`). By code
reading; not run. Keep skybox rooms and camera rooms within the two distances of where the player can be,
or tell players to raise the sliders. The stock menu also has a "disable culling" command that sets both
to 0 (`menudef.txt:3311`; `src/console/c_cmds.cpp:1275-1281`).

**Design consequence.** Keep anything that must be seen within 2000 units of where the player can stand,
and keep sight lines under 4000 units, or tell players to raise the two sliders. An actor's own
`DistanceCheck` property is a second, per-class cull against a named cvar
(`src/scripting/thingdef_properties.cpp:1162-1173`; test at `hw_bsp.cpp:614-623`).

### 2.7 Field of view

`FRenderViewpoint::SetFieldOfView` is empty in this build and `GetFieldOfView` returns `QzDoom_GetFOV()`
(`src/rendering/r_utility.cpp:185-198`), which is the headset's vertical FOV
(`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2083-2086`, `:2113-2114`). The eye projection is
built by the OpenXR layer (`hw_openxrdevice.cpp:229-237`). So `fov`, weapon zoom factors and any script that
changes the player's FOV do not change the 3D view. **WALL in VR.** A scope has to be a camera texture
(§12.5) on a model or sprite.

---

## 3. The full surface

How each list was made is stated above each table so it can be re-run.

### 3.1 Actor flags and properties that shape a sprite

Flags: `sed -n 364,393p src/scripting/thingdef_data.cpp`, plus greps for `BRIGHT`, `SPRITEANGLE`,
`MASTERNOSEE`, `ADDLIGHTLEVEL`. Every row is `src/scripting/thingdef_data.cpp`.

| Flag | Line | What the renderer does with it |
|---|---|---|
| `INVISIBLE` | 364 | not drawn (`hw_sprites.cpp:809-813`) |
| `FORCEYBILLBOARD` | 365 | never tilt with view pitch (`hw_sprites.cpp:411-413`) |
| `FORCEXYBILLBOARD` | 366 | always tilt with view pitch (`hw_sprites.cpp:411-413`) |
| `ROLLSPRITE` | 367 | rotate the quad by the actor's `Roll` (`hw_sprites.cpp:421-423`, `:480-489`); also unstretches pixels (`:1082-1087`) |
| `FLATSPRITE` | 368 | lie in a plane set by yaw, pitch and roll (`hw_sprites.cpp:376-408`, `:1122-1137`) |
| `WALLSPRITE` | 369 | stand like a wall along the actor's yaw (`hw_sprites.cpp:1138-1148`) |
| `DONTFLIP` | 370 | declared; never read (search `RF_DONTFLIP` over `src`: only the definition, `src/playsim/actor.h:483`) |
| `ROLLCENTER` | 371 | roll around the quad's centre instead of the sprite offset (`hw_sprites.cpp:391-401`, `:431`) |
| `MASKROTATION` | 372 | draw only inside `VisibleAngles` / `VisiblePitch` (`hw_sprites.cpp:793`) |
| `ABSMASKANGLE`, `ABSMASKPITCH` | 373, 374 | make those limits absolute (flags only; the test is in `IsInsideVisibleAngles`, not opened) |
| `XFLIP`, `YFLIP` | 375, 376 | mirror the image (`hw_sprites.cpp:1035`, `:1043-1053`) |
| `INTERPOLATEANGLES` | 377 | interpolate angles between tics (`hw_sprites.cpp:917-920`; `src/playsim/actor.h:1515`) |
| `DONTINTERPOLATE` | 378 | the interpolated position returns the raw position (`actor.h:1490`) |
| `SPRITEFLIP` | 379 | pick the mirrored rotation set (`hw_sprites.cpp:1021`, `:1040-1041`) |
| `ZDOOMTRANS` | 380 | drawn opaque when the player uses vanilla transparency (`hw_sprites.cpp:1307-1318`) |
| `CASTSPRITESHADOW`, `NOSPRITESHADOW` | 381, 382 | sprite shadow opt in and out (`r_utility.cpp:1257-1289`) |
| `INVISIBLEINMIRRORS`, `ONLYVISIBLEINMIRRORS` | 383, 384 | mirror filtering (`hw_sprites.cpp:838-847`) |
| `BILLBOARDFACECAMERA`, `BILLBOARDNOFACECAMERA` | 385, 386 | per-actor face-camera choice (`hw_sprites.cpp:415-418`) |
| `FLIPSPRITEOFFSETX`, `FLIPSPRITEOFFSETY` | 387, 388 | flip the sign of `SpriteOffset` (`actor.h:1501-1505`) |
| `CAMFOLLOWSPLAYER` | 389 | camera flag; not a sprite flag |
| `ISOMETRICSPRITES` | 390 | isometric tilt and scale (`hw_sprites.cpp:1062-1078`, `:530-538`) |
| `SQUAREPIXELS`, `STRETCHPIXELS` | 391, 392 | pixel-aspect correction on or off (`hw_sprites.cpp:1082-1087`) |
| `LIGHTMULTALPHA` | 393 | set on `DynamicLight` (`wadsrc/static/zscript/actors/shared/dynlights.zs:76`); read where light colours are built (`src/rendering/hwrenderer/hw_dynlightdata.cpp:96`; `hw_spritelight.cpp:180`) |
| `BRIGHT` | 259 | full light (`hw_sprites.cpp:1219-1222`) |
| `SPRITEANGLE` | 313 | choose the rotation from `SpriteAngle`, not from the view (`actor.h:1506-1511`) |
| `MASTERNOSEE` | 346 | hide when the master is the hidden camera actor (`hw_sprites.cpp:832-836`) |
| `ADDLIGHTLEVEL` | 347 | see `12_MODEL_LOOKS` §15 |

Fields and properties: `grep -n` over `wadsrc/static/zscript/actors/actor.zs`. Every row is that file.

| Name | Line | Notes |
|---|---|---|
| `SpriteOffset` (vector2) | 101 | render-only offset in the quad's plane (`hw_sprites.cpp:1030-1031`, `:356-367`) |
| `WorldOffset` (vector3) | 102 | render-only world offset (`hw_sprites.cpp:936-938`) |
| `sprite`, `frame` | 115, 116 | which image |
| `Scale` (vector2) | 117 | quad scale (`hw_sprites.cpp:822`, `:1080`); properties `XScale`/`YScale` at 333-334 |
| `picnum` (TextureID) | 118 | draw this texture instead of the sprite frame (`hw_sprites.cpp:790`, `:965-999`) |
| `Alpha` | 119 | with the render style |
| `RenderRadius` | 132, 329 | how far the actor is linked for drawing |
| `FloatBobPhase`, `FloatBobStrength`, `FloatBobFactor` | 180-182 | bob is render-only (`hw_sprites.cpp:946-951`) |
| `RenderHidden`, `RenderRequired` | 259, 260 | feature filters (`hw_sprites.cpp:815-819`) |
| `SpriteRotation` property | 364 | extra yaw for the rotation choice (`actor.h:1517`) |
| `VisibleAngles`, `VisiblePitch` properties | 365, 366 | with `+MASKROTATION` |
| `LightLevel` property | 380 | see `12_MODEL_LOOKS` §15 |
| `A_SetScale` | 1010 | script setter |
| `A_SetSpriteAngle`, `A_SetSpriteRotation` | 1034, 1041 | script setters |
| `A_SetRoll` | 1274 | script setter for roll |
| `A_SetRenderStyle`, `A_SetTranslucent`, `A_FadeOut` | 1220, 1219, 1222 | styles: see `12_MODEL_LOOKS` §5 |

Sprite cvars: lines 84 to 99 and line 763 of `src/rendering/hwrenderer/scene/hw_sprites.cpp`, plus
`src/rendering/r_utility.cpp:122-143`.

| Cvar | Default | Citation |
|---|---|---|
| `gl_billboard_mode` | 0 (Y billboard) | `hw_sprites.cpp:92` |
| `gl_billboard_faces_camera` | **true** | `hw_sprites.cpp:93` |
| `hw_force_cambbpref` | false; when true the actor flags are ignored | `hw_sprites.cpp:94`, `:415` |
| `gl_billboard_particles` | true | `hw_sprites.cpp:95` |
| `gl_spriteclip` | -1 (anamorphic adjust) | `hw_sprites.cpp:86` |
| `r_spriteclipanamorphicminbias` | 0.6 | `hw_sprites.cpp:88` |
| `gl_sclipthreshold`, `gl_sclipfactor` | 10.0, 1.8 | `hw_sprites.cpp:89-90` |
| `gl_sprite_blend` | false | `hw_sprites.cpp:85` |
| `gl_usecolorblending` | true | `hw_sprites.cpp:84` |
| `gl_fuzztype` | 8 | `hw_sprites.cpp:96-99` |
| `gl_particles_style` | 0 | `hw_sprites.cpp:91` |
| `gl_sprite_distance_cull` | 2000 | `hw_sprites.cpp:763` |
| `r_actorspriteshadow` | **0** | `r_utility.cpp:122` |
| `r_actorspriteshadowdist` | 1500 | `r_utility.cpp:129` |
| `r_actorspriteshadowalpha` | 0.5 | `r_utility.cpp:136` |
| `r_actorspriteshadowfadeheight` | 0 | `r_utility.cpp:143` |
| `gl_mask_sprite_threshold` | 0.5 | `hw_drawinfo.cpp:62` |

### 3.2 TEXTURES (and HIRESTEX) keywords

Made from `grep -n "sc.Compare" src/common/textures/texturemanager.cpp` (top level) and
`src/common/textures/multipatchtexturebuilder.cpp` (blocks). Both lump names go through the same parser
(`texturemanager.cpp:1039-1040`).

Top level (`FTextureManager::ParseTextureDef`, `texturemanager.cpp:698-872`):

| Keyword | Line | Meaning |
|---|---|---|
| `remap [wall\|flat\|sprite] NAME lump` | 705-772 | replace an existing texture's image, keep its world size and scaled offsets |
| `define lump [force32bit] w h` | 773-815 | make a texture named after the lump's base name, shown at size w x h |
| `notrim NAME` | 816-831 | stop sprite trimming for one sprite |
| `texture` | 832-835 | a composite of use type Override |
| `sprite` | 836-839 | a composite sprite |
| `walltexture` | 840-843 | a composite wall texture |
| `flat` | 844-847 | a composite flat |
| `graphic` | 848-851 | a composite of use type MiscPatch |
| `#include "lump"` | 852-866 | parse another lump |
| anything else | 867-870 | script error |

Texture header and block (`ParseTexture`, `multipatchtexturebuilder.cpp:611-767`):

| Keyword | Line | Meaning |
|---|---|---|
| `optional` (before the name) | 622-633 | no warning for missing patches |
| `NAME, width, height` | 634-641 | name is upper-cased |
| `XScale f`, `YScale f` | 650-661 | texels per world unit; zero is an error |
| `WorldPanning` | 662-665 | offsets are in world units |
| `NullTexture` | 666-669 | use type Null |
| `NoDecals` | 670-673 | no decals on it |
| `NoTrim` | 674-677 | no sprite trimming |
| `Patch name, x, y` | 678-694 | add a wall patch |
| `Sprite name, x, y` | 695-711 | add a sprite as a patch |
| `Graphic name, x, y` | 712-728 | add a graphic as a patch |
| `Offset x, y` | 729-741 | sprite offset (both offset sets unless `Offset2` was given) |
| `Offset2 x, y` | 742-750 | the second offset set |
| anything else | 751-754 | script error |
| width or height <= 0 | 758-763 | becomes a 1x1 Null texture with a console message |

Patch block (`ParsePatch`, `multipatchtexturebuilder.cpp:423-602`):

| Keyword | Line | Meaning |
|---|---|---|
| `flipx`, `flipy` | 442-449 | mirror |
| `rotate n` | 450-459 | multiples of 90 only |
| `Translation gold\|red\|green\|blue\|inverse\|ice\|desaturate, n\|"range", ...` | 460-506 | special colormap, or a translation string list |
| `Colormap r,g,b[, r,g,b]` | 507-536 | a custom special colormap |
| `Blend color[, alpha]` or `Blend r,g,b[, alpha]` | 537-573 | tint; alpha 0 removes it |
| `alpha f` | 574-579 | patch opacity |
| `style copy\|translucent\|add\|subtract\|reversesubtract\|modulate\|copyalpha\|copynewalpha\|overlay` | 580-586 | how the patch is combined |
| `useoffsets` | 587-590 | apply the patch's own offsets |

### 3.3 ANIMDEFS keywords

Made from `grep -n "sc.Compare" src/gamedata/textures/animations.cpp src/gamedata/textures/anim_switches.cpp`.

Top level (`InitAnimDefs`, `animations.cpp:307-367`):

| Keyword | Line | Meaning |
|---|---|---|
| `flat NAME ...`, `texture NAME ...` | 318-325 | an animation |
| `switch ...` | 326-329 | a switch |
| `warp flat\|texture NAME [speed] [allowdecals]`, `warp2 ...` | 330-334; body 639-699 | shader warp |
| `canvastexture NAME w h` | 335-338 | a ZScript canvas (same parser as camera textures, 710-714) |
| `cameratexture NAME w h [hdr] [fit w h] [WorldPanning]` | 339-342; body 724-793 | a render target |
| `animatedDoor NAME ...` | 343-346; body 918-975 | door frames |
| `skyoffset NAME n` | 347-356 | sky texture offset |
| `firetexture NAME tics n [allowdecals] color r g b a ... \| palette i ...` | 357-360; body 795-873 | a simulated fire |
| anything else | 361-364 | script error |

Inside an animation (`ParseAnim`, `animations.cpp:378-500`):

| Keyword | Line | Meaning |
|---|---|---|
| `optional` | 389-393 | no message if the base texture is missing |
| `allowdecals` | 416-423 | animated textures refuse decals by default (408-412) |
| `Oscillate` | 424-431 | ping-pong; cannot mix with `Random` |
| `Random` | 432-439 | random frame order |
| `range NAME\|n tics f \| rand a b` | 440-457 | first to last by texture order; short names only; one per animation |
| `notrim` | 458-468 | sprite trimming off |
| `pic NAME\|n tics f \| rand a b` | 469-477 | explicit frames; needs at least 2 (487-492) |
| `tics f`, `rand a b` | 609-629 | frame time; stored in milliseconds, so fractions of a tic work |

Animated door (`animations.cpp:938-975`): `opensound`, `closesound`, `pic`, `allowdecals`.

Switch (`anim_switches.cpp:120-295`): game filter `doom`, `heretic`, `hexen`, `strife`, `any` (121-138);
`quest` (155); `on` and `off` states (159-171); per state `sound` (238), `pic NAME tics n | rand a b`
(247-283).

**Not accepted:** `warp3`. The search `grep -rni warp3 src wadsrc` has no content hits; the file
`wadsrc/static/shaders/glsl/func_warp3.fp` exists but nothing names it.

### 3.4 GLDEFS block types

Made from the keyword table `CoreKeywords` (`src/r_data/gldefs.cpp:238-260`) and the dispatcher
(`gldefs.cpp:1995-2088`). The lump names read are `GLDEFS` and one per game (`DOOMDEFS`, `HTICDEFS`,
`HEXNDEFS`, `STRFDEFS`, `CHEXDEFS`) (`gldefs.cpp:2106`, `:2131-2147`).

| Block | Dispatcher line | Parser | Status |
|---|---|---|---|
| `pointlight NAME { }` | 2024 | 465-554 | works |
| `pulselight NAME { }` | 2027 | 562 on | works |
| `flickerlight NAME { }` | 2030 | 667 on | works |
| `flickerlight2 NAME { }` | 2033 | 771 on | works |
| `sectorlight NAME { }` | 2036 | 880-966 | works |
| `object CLASS { frame SPRITE { light NAME } }` | 2039 | 1028-1068, 974-1020 | works |
| `clearlights` | 2042-2044 | — | accepted, does nothing |
| `shader` | 2045-2047 | 307-334 | skipped (old ZDoomGL syntax) |
| `clearshaders` | 2048-2049 | — | accepted, does nothing |
| `skybox NAME [fliptop] { 3 or 6 textures }` | 2050-2052 | 1077-1105 | works |
| `glow { flats { } walls { } texture ... }` | 2053-2055 | 1113-1172 | works |
| `brightmap [texture\|flat\|sprite] NAME { }` | 2056-2058 | 1181-1257 | works |
| `material ...` | 2059-2061 | 1275 on | works; see `12_MODEL_LOOKS` §6 |
| `hardwareshader ...` | 2062-2064 | 1514 on | works; see `12_MODEL_LOOKS` §7, §12 |
| `detail { }` | 2065-2067 | 355-392 | **parsed and ignored** |
| `lightsizefactor f` | 2068-2070 | — | scales sizes of lights defined after it in this lump (passed to `AddLightDefaults`, 548) |
| `disable_fullbright` | 2071-2079 | — | accepted, body commented out |
| `colorization NAME { }` | 2080-2082 | 1926-1986 | works |
| `#include "lump"` | 2011-2023 | — | works |
| anything else | 2083-2086 | — | script error |

Light block tags, from `LightTags` (`gldefs.cpp:180-204`):

| Tag | Accepted by | Meaning | Line (point light) |
|---|---|---|---|
| `color r g b` (0..1 floats) | all | light colour | 494-499 |
| `size n` (1..1024) | point, pulse, flicker, flicker2 | radius | 504-507 |
| `secondarySize n` | pulse, flicker, flicker2 | second radius | 605-608 |
| `offset x y z` | all | offset from the actor | 500-503 |
| `interval f` | pulse, flicker2 | seconds | 609-612 |
| `chance f` | flicker | 0..1 | 714-717 |
| `scale f` | sectorlight | radius from sector light | 919-922 |
| `subtractive 0\|1` | all | subtracts light | 508-510 |
| `additive 0\|1` | **pointlight only**; the pulse, flicker, flicker2 and sector parsers have no case for it, so it is an "Unknown tag" error there (search `LIGHTTAG_ADDITIVE`: one case, line 511) | adds on top, not modulated | 511-513 |
| `dontlightself 0\|1` | all | skip the owner | 520-522 |
| `attenuate 0\|1` | all | use the surface normal | 523-525 |
| `dontlightactors 0\|1` | all | walls and flats only | 526-528 |
| `dontlightothers 0\|1` | all | owner only | 529-531 |
| `dontlightmap 0\|1` | all | actors only | 532-534 |
| `noshadowmap 0\|1` | all | no shadowmap test | 517-519 |
| `spot inner outer` | all | cone angles | 535-543 |
| `halo n` | all | read and ignored | 514-516 |
| `frame`, `light` | `object` blocks only | binding | 1056-1058, 1007-1010 |

Glow block (`gldefs.cpp:1113-1172`): `flats { names }` (1119-1129) and `walls { names }` (1130-1140) mark
textures as auto-glowing; `texture NAME, color[, height][, fullbright]` (1141-1170) sets an explicit glow
colour and height.

Brightmap block (`gldefs.cpp:1181-1257`): `map "texture"` (1220-1233), `disablefullbright` (1203-1209),
`thiswad` (1210-1214), `iwad` (1215-1219).

Colorization block (`gldefs.cpp:1926-1986`): `DesaturationFactor f` (1936-1940), `AddColor c` (1941-1945),
`ModulateColor c[, n]` (1946-1956), `BlendColor c, none|alpha|screen|overlay|hardlight[, f]` (1957-1971),
`invert` (1972-1975).

A second lump, `SKYBOXES`, is read in the Vavoom format before GLDEFS (`gldefs.cpp:122-169`, `:2151`).

### 3.5 Dynamic light classes and editor numbers

Classes: `grep -n "^class" wadsrc/static/zscript/actors/shared/dynlights.zs`. Editor numbers:
`wadsrc/static/mapinfo/common.txt:99-139`.

| Family | Point | Pulse | Flicker | Sector | Random flicker |
|---|---|---|---|---|---|
| `PointLight*` | 9800 | 9801 | 9802 | 9803 | 9804 |
| `PointLight*Additive` | 9810 | 9811 | 9812 | 9813 | 9814 |
| `PointLight*Subtractive` | 9820 | 9821 | 9822 | 9823 | 9824 |
| `PointLight*Attenuated` | 9830 | 9831 | 9832 | 9833 | 9834 |
| `SpotLight*` | 9840 | 9841 | 9842 | 9843 | 9844 |
| `SpotLight*Additive` | 9850 | 9851 | 9852 | 9853 | 9854 |
| `SpotLight*Subtractive` | 9860 | 9861 | 9862 | 9863 | 9864 |
| `SpotLight*Attenuated` | 9870 | 9871 | 9872 | 9873 | 9874 |

Also `VavoomLight` 9825 (`common.txt:114`); class declarations at `dynlights.zs:121-471`. Numbers 9876,
9881 and 9890 (ZDRay lights and info) map to nothing (`common.txt:140-142`).

`DynamicLight` itself (`dynlights.zs:1-118`): args red, green, blue, intensity, secondary intensity (21-29);
flag definitions `subtractive`, `additive`, `dontlightself`, `attenuate`, `noshadowmap`, `dontlightactors`,
`spot`, `dontlightothers`, `dontlightmap` (11-19); `LF_` constants for `A_AttachLight` (32-43); light types
(45-56); `SpotInnerAngle`/`SpotOuterAngle` properties, default 10 and 25 (8-9, 69-70); native
`SetOffset(Vector3)` (58). It is dormant-aware: `Activate`/`Deactivate` switch it (106-116).

### 3.6 Sector, Side and Line: the visual members

Made from `grep -n native wadsrc/static/zscript/mapdata.zs`. Every row is that file. Full member lists are
in `20_MAPS_LEVELS` "The ZScript map data API"; this is the look subset.

| Member | Line | Use |
|---|---|---|
| `Sector.lightlevel`, `SetLightLevel`, `ChangeLightLevel`, `GetLightLevel` | 360, 554, 553, 555 | sector brightness |
| `Sector.SetPlaneLight(pos, level)`, `GetPlaneLight`, `GetFloorLight`, `GetCeilingLight` | 537, 536, 505, 506 | per-plane light |
| `Sector.SetColor(color, desat)` | 538 | light colour and desaturation |
| `Sector.SetFade(color)` | 539 | fog colour |
| `Sector.SetFogDensity(dens)` | 540 | fog density |
| `Sector.SetSpecialColor(pos, color)` | 545 | tint for floor, ceiling, wall top, wall bottom, sprites (`EPlane`, 378-385) |
| `Sector.SetAdditiveColor(pos, color)` | 546 | additive tint, same positions |
| `Sector.SetColorization(tier, name)` | 547 | apply a GLDEFS `colorization` |
| `Sector.SetGlowColor(pos, color)`, `SetGlowHeight`, getters | 544, 543, 542, 541 | plane glow |
| `Sector.SetTexture(pos, tex, floorclip)`, `GetTexture` | 550, 549 | change a flat |
| `Sector.SetXOffset/AddXOffset/SetYOffset/AddYOffset` and getters | 518-523 | pan a flat |
| `Sector.SetXScale/SetYScale` and getters | 524-527 | scale a flat |
| `Sector.SetAngle(pos, a)`, `GetAngle`, `SetBase` | 528-530 | rotate a flat |
| `Sector.SetAlpha(pos, a)`, `GetAlpha` | 531, 532 | plane opacity |
| `Sector.ChangeFlags(pos, and, or)`, `GetFlags`, `GetVisFlags` | 535, 533, 534 | plane flags |
| `Sector.SetPlaneReflectivity(pos, v)` | 556 | flat mirror strength (needs `gl_plane_reflection`) |
| `Sector.sky` | 363 | sky transfer value |
| `Sector.ColorMap`, `SpecialColors[5]`, `AdditiveColors[5]` | 353-355 | read-only state |
| `Sector.bottommap`, `midmap`, `topmap` | 409 | blend colours for height-transfer areas |
| `Side.SetTexture(which, tex)`, `GetTexture` | 122, 121 | change a wall tier (`top`, `mid`, `bottom`, 81-86) |
| `Side.SetTextureXOffset/AddTextureXOffset/SetTextureYOffset/AddTextureYOffset` and getters | 123-128 | pan a tier |
| `Side.SetTextureXScale/MultiplyTextureXScale/SetTextureYScale/MultiplyTextureYScale` and getters | 129-134 | scale a tier |
| `Side.ChangeTextureFlags(tier, and, or)`, `GetTextureFlags` | 136, 135 | gradient and own-colour flags (`EPartFlags`, 106-112) |
| `Side.SetSpecialColor(tier, position, color, useown)` | 137 | per-tier top and bottom colours |
| `Side.SetAdditiveColor`, `EnableAdditiveColor`, `GetAdditiveColor` | 139, 140, 138 | per-tier additive colour |
| `Side.SetColorization(tier, name)` | 141 | per-tier colorization |
| `Side.Light`, `Side.Flags` | 118, 119 | wall light offset; `WALLF_ABSLIGHTING`, `WALLF_NOFAKECONTRAST`, `WALLF_SMOOTHLIGHTING`, `WALLF_CLIP_MIDTEX`, `WALLF_WRAP_MIDTEX`, `WALLF_LIGHT_FOG` (94-104) |
| `Line.alpha` | 218 | mid-texture opacity |
| `Line.flags` | 213 | includes the additive and mid-texture flags |
| `Line.GetMidTexturePosition(side)` | 241 | where the mid texture sits |
| `F3DFloor.flags`, `alpha` | 319, 325 | read-only |

### 3.7 TexMan and LevelLocals: the visual members

`TexMan` in full: `sed -n 272,326p wadsrc/static/zscript/engine/base.zs` and
`sed -n 28,36p wadsrc/static/zscript/doombase.zs`.

| Method | Line | Notes |
|---|---|---|
| `TextureID CheckForTexture(String name, int usetype = Type_Any, int flags = TryAny)` | `base.zs:317` | use types 274-291, flags 293-304 |
| `String GetName(TextureID)` | `base.zs:318` | |
| `int, int GetSize(TextureID)` | `base.zs:319` | texel size |
| `Vector2 GetScaledSize(TextureID)` | `base.zs:320` | world size |
| `Vector2 GetScaledOffset(TextureID)` | `base.zs:321` | |
| `int CheckRealHeight(TextureID)` | `base.zs:322` | |
| `bool OkForLocalization(TextureID, String)` | `base.zs:323` | |
| `bool UseGamePalette(TextureID)` | `base.zs:324` | |
| `Canvas GetCanvas(String)` | `base.zs:325` | see `12_MODEL_LOOKS` §11 |
| `void SetCameraToTexture(Actor viewpoint, String texture, double fov)` | `doombase.zs:30` | native body `src/r_data/r_canvastexture.cpp:99-111` |
| `void SetCameraTextureAspectRatio(String texture, double aspectScale, bool useTextureRatio = true)` | `doombase.zs:31` | |
| `ReplaceTextures(from, to, flags)` | `doombase.zs:32-35` | deprecated wrapper for `Level.ReplaceTextures` |

`TextureID` has `IsValid`, `IsNull`, `Exists`, `SetInvalid`, `SetNull` (`base.zs:333-337`, listed inside a
comment block that documents the intrinsics).

There is no script call that makes a texture, loads an image, reads pixels, or changes a texture's
animation at runtime. The search `grep -n native wadsrc/static/zscript/engine/base.zs` between lines 272 and
326 shows only the nine methods above.

`LevelLocals` (`wadsrc/static/zscript/doombase.zs`):

| Member | Line | Notes |
|---|---|---|
| `skytexture1`, `skytexture2` (read-only) | 444, 445 | |
| `skyspeed1`, `skyspeed2` (writable) | 446, 447 | |
| `ChangeSky(TextureID sky1, TextureID sky2)` | 537 | |
| `ForceLightning(int mode, sound)` | 538 | |
| `ReplaceTextures(String from, String to, int flags)` | 506 | flags `NOT_BOTTOM` .. `NOT_FLAT`, `base.zs:306-315`; native body `src/playsim/p_sectors.cpp:1447-1484` |
| `fogdensity`, `outsidefogdensity`, `skyfog`, `pixelstretch` (read-only) | 476-479 | |
| `GetSkyboxPortal(Actor)` | 505 | |
| `MakeScreenShot()` (static) | 492 | |
| `ExecuteSpecial(...)` | 489 | the door to line specials; see `20_MAPS_LEVELS` "Line specials" |
| `skyflatnum` (global) | 13 | the sky flat's id |

Screen tint members: `Actor.A_SetBlend(color1, alpha, tics, color2, alpha2)`
(`wadsrc/static/zscript/actors/actor.zs:1229`); `PlayerInfo.BlendR/G/B/A`
(`wadsrc/static/zscript/actors/player/player.zs:3119-3122`); `PlayerInfo.fixedcolormap`, `fixedlightlevel`
(`player.zs:3097-3098`); `PlayerPawn.GetPainFlash()` (`player.zs:2796`); `Inventory.GetBlend()`
(`wadsrc/static/zscript/actors/inventory/inventory.zs:1186`); `Screen.Dim(...)` (`base.zs:558`).

### 3.8 MAPINFO keys that change the look

Made from `grep -n "^DEFINE_MAP_OPTION" src/gamedata/g_mapinfo.cpp` and the flag table at lines 1769 to 1860 of
the same file. The
whole MAPINFO surface is in `20_MAPS_LEVELS` "MAPINFO in full". Every row is `src/gamedata/g_mapinfo.cpp`.

| Key | Line | Notes |
|---|---|---|
| `sky1 = "tex"[, speed]`, `sky2` | 1074-1100 | speed is stored per millisecond |
| `skybox = "tex"` | 1103-1108 | sets sky 1 with speed 0 |
| `fade = "color"` | 1110-1115 | map fog colour |
| `outsidefog = "color"` | 1117-1122 | fog colour for sky sectors |
| `fogdensity = n`, `outsidefogdensity = n` | 1541-1553 | clamped 0..512, then halved |
| `skyfog = n` | 1555-1560 | fog amount over the sky |
| `pixelratio = f` | 1562-1567 | vertical pixel stretch |
| `brightfog = n` | 1570-1575 | |
| `lightmode = n` | 1577-1591 | 0 to 4 accepted; 8 and 16 mean "not set" |
| `lightblendmode = ...` | 1593 on | how dynamic light adds to sector light |
| `notexturefill`, `lightadditivesurfaces` | 1644, 1657 | |
| `skyrotate = x, y, z`, `skyrotate2` | 1670-1696 | cube skybox rotation axis |
| `fadetable`, `colormap` | 1184, 1190 | |
| `evenlighting`, `vertwallshade`, `horizwallshade` | 1196, 1222, 1229 | fake contrast |
| `hazardcolor`, `hazardflash` | 1527, 1534 | hazard tint colours |
| `doublesky` | 1769 | flag |
| `smoothlighting` | 1790 | flag |
| `forcenoskystretch`, `skystretch` | 1793, 1794 | flags |
| `clipmidtextures`, `wrapmidtextures` | 1821, 1822 | flags |
| `forcefakecontrast`, `nolightfade`, `nocoloredspritelighting`, `forceworldpanning` | 1849-1852 | flags |
| `attenuatelights` | 1859 | flag |

### 3.9 Render cvars named in this report

Each is cited where it is used. One list for searching: `vid_preferbackend`, `gl_lite_shader`,
`gl_customshader`, `gl_custompost`, `gl_lights`, `gl_light_shadowmap`, `gl_shadowmap_quality`,
`gl_light_sprites`, `gl_light_particles`, `gl_light_weapons`, the eleven budget cvars of §2.6, the sprite
cvars of §3.1, `gl_lightmode`, `gl_maplightmode`, `gl_fogmode`, `gl_brightfog`, `gl_distfog`,
`gl_enhanced_nightvision`, `gl_enhanced_nv_stealth`, `gl_skydome`, `r_skymode`, `gl_no_skyclear`,
`gl_portals`, `gl_mirrors`, `gl_mirror_player`, `gl_mirror_envmap`, `r_mirror_recursions`,
`gl_plane_reflection`, `gl_seamless`, `gl_sort_textures`, `gl_mask_threshold`, `gl_mask_sprite_threshold`,
`gl_texture_filter`, `gl_texture_hqresizemode`, the post-process cvars of §2.5, the four `*_fade_scalar`
cvars, `cl_maxdecals`, `r_maxparticles`. How a mod may read or change cvars is in `24_CVARS`.

---

## 4. Sprites

### 4.1 Frames and rotations

A sprite lump is named with four letters, a frame letter and a rotation character. Rotation `0` means one
image for all angles; `1` to `8` are eight angles; `9` and `A` to `G` are the eight in-between angles of a
16-rotation set (`src/r_data/sprites.cpp:110-171`). At most 29 frame letters exist (`src/r_data/sprites.h:6`).
The renderer picks the rotation from the angle between the head-centre position and the thing
(`hw_sprites.cpp:961`), minus the actor's yaw and `SpriteRotation` (`src/playsim/actor.h:1506-1518`). A set
whose first two rotations are the same texture is treated as 8-angle, otherwise as 16-angle
(`sprites.cpp:76-93`).

- `+SPRITEANGLE` with `SpriteAngle` replaces the view-based choice with a fixed one (`actor.h:1508-1511`).
- `+FLATSPRITE` without `+SPRITEANGLE` always uses rotation 0 (`hw_sprites.cpp:1004-1014`).
- `picnum` draws any texture, and still honours rotations if that texture belongs to a sprite set
  (`hw_sprites.cpp:965-999`).

Because the angle comes from `CenterEyePos`, both eyes always get the same rotation frame.

### 4.2 The three sprite types

| Type | Flag | Geometry | Citation |
|---|---|---|---|
| Face sprite | none | a quad across the view direction | `hw_sprites.cpp:1104-1121` |
| Flat sprite | `+FLATSPRITE` | a quad in the XY plane, then turned by yaw, pitch and roll | `hw_sprites.cpp:1122-1137`, `:376-408` |
| Wall sprite | `+WALLSPRITE` | a quad along the actor's yaw; roll turns it around that axis | `hw_sprites.cpp:1138-1148`, `:467-479` |

Flat and wall sprites are world geometry: they have real stereo depth and perspective in the headset, and
they are the right tool for blob shadows, ground rings, signs, bullet marks that must move, and floor
markers. A flat sprite is drawn with a depth bias so it does not fight the floor it lies on
(`hw_sprites.cpp:292-295`; the flag is the return value of the flat-sprite branch, `:376-408`, stored at `:594`).

```
class RSGroundRing : Actor
{
    Default
    {
        +FLATSPRITE +NOBLOCKMAP +NOGRAVITY +BRIGHT
        RenderStyle "Add";
        Alpha 0.8;
        Scale 0.5;
    }
    States
    {
    Spawn:
        RSRG A 1 A_SetRoll(Roll + 4);
        Loop;
    }
}
```

`A_SetRoll` is at `actor.zs:1274` and the `Roll` field at `actor.zs:111`; on a flat sprite the roll spins it in its plane (`hw_sprites.cpp:391-401`).

### 4.3 Billboards in the headset

Three independent choices are made per sprite (`hw_sprites.cpp:411-423`):

1. **Tilt with view pitch (XY billboard).** On when `gl_billboard_mode` is 1 or the actor has
   `+FORCEXYBILLBOARD`, and off with `+FORCEYBILLBOARD`. Textured particles tilt when
   `gl_billboard_particles` is on.
2. **Face the camera position.** On when `gl_billboard_faces_camera` is true (the default, and the comment
   in source says it should be true for VR, `hw_sprites.cpp:93`), or the actor has `+BILLBOARDFACECAMERA`
   without `+BILLBOARDNOFACECAMERA`. With `hw_force_cambbpref` the cvar alone decides.
3. **Roll.** `+ROLLSPRITE` on actors, `SPF_ROLL` on particles.

With "face the camera" the quad is turned around the vertical axis by the angle from the **head-centre
position** to the sprite centre (`hw_sprites.cpp:449-460`). With it off, the quad is square to the view
direction (`hw_sprites.cpp:1106-1112`), which in a headset means every sprite turns as the head turns.

**Per eye or per head?** Per head. `CalculateVertices` is given `&di->Viewpoint.CenterEyePos`
(`hw_sprites.cpp:594`); that value is copied from the view position in `R_SetupFrame`
(`r_utility.cpp:1236`) before the eye loop, and the eye shift is added to `vp.Pos` afterwards
(`hw_entrypoint.cpp:182`). The tilt uses `HWAngles.Pitch` (`hw_sprites.cpp:495`), which the OpenXR layer
sets from the headset once per frame (`hw_openxrdevice.cpp:737-742`). The vertices are still built once per
eye (`hw_sprites.cpp:576-579`), from the same inputs.

**Through portals.** Only a mirror moves `CenterEyePos` with the view (`hw_portal.cpp:571`). A line portal,
a 3D skybox and a stacked-sector portal move `vp.Pos` and leave it alone (`hw_portal.cpp:625-632`, `:712`,
`:815-818`). So for sprites seen through those, the facing angle, the rotation frame and the sort depth are
still worked out from the player's real head position. By code reading; see "Not settled".

**Head roll.** Nothing in the billboard code reads `HWAngles.Roll`, so sprites stay upright in the world
when the player tilts their head. That is the correct result for VR.

A fully opaque sprite gets the solid blend, with no alpha blending at its edges, when it faces the camera,
is flat, is a wall sprite, or `gl_sprite_blend` is off (`hw_sprites.cpp:1327-1336`); otherwise it is alpha
blended (`:1337-1341`). Either way a face or flat sprite is put on the sorted list (§4.9).

### 4.4 Offsets, scale, bob

- `Scale` multiplies the sprite rectangle (`hw_sprites.cpp:1080`). It is read raw each frame, so script
  changes step at the tic rate.
- `SpriteOffset` moves the quad sideways and up in its own plane (`hw_sprites.cpp:356-367`, `:444-446`);
  `WorldOffset` moves it in world space (`:936-938`). Neither moves the actor.
- TEXTURES `Offset` and a PNG's own offset chunk set the sprite origin (§5).
- Float bob is added in the renderer (`hw_sprites.cpp:946-951`).
- A player sprite seen in third person or a mirror goes through `P_CheckPlayerSprite`
  (`hw_sprites.cpp:823-826`).

### 4.5 Brightness

`+BRIGHT`, or a state's fullbright frame unless the texture has `disablefullbright`, sets light 255
(`hw_sprites.cpp:1219-1222`). A fullbright sprite keeps the sector's fog and desaturation but uses white
light (`:1251-1258`). Otherwise the sprite takes the sector light, the sector's sprite colour and the plane
glow at its position (`:1223-1227`, `:1250`). MAPINFO `nocoloredspritelighting` removes the colour
(`:1267-1270`).

### 4.6 Clipping and culls

- **Into the floor.** `gl_spriteclip` -1 (default) scales a face sprite toward the eye so it does not sink
  into the floor or ceiling (`hw_sprites.cpp:1163-1211`); the mix uses `vp.Pos`, which is the per-eye
  position, so the two eyes can differ by a hair. Values above 0 move the sprite up instead
  (`:1097-1100`, `:663-755`). By code reading; whether the per-eye difference is visible needs a device.
- **Too close.** A moving thing within 2 units of the head centre is skipped (`hw_sprites.cpp:889-894`).
  `RF_MAYBEINVISIBLE` hides a thing within 32 units (`:878-883`). A player's own fresh missile is skipped
  for its first frame (`:897-909`).
- **Distance.** `gl_sprite_distance_cull` (§2.6) and the class's `DistanceCheck`.
- **Portals.** Sprites are cut at sector portal planes (`hw_sprites.cpp:932-933`).

### 4.7 Sprite shadows

`r_actorspriteshadow` 0 means none; 1 means only actors with `+CASTSPRITESHADOW`; 2 adds monsters and
players that lack `+NOSPRITESHADOW` (`r_utility.cpp:1257-1276`). Flat and wall sprites never cast one
(`:1261`), models never do (`hw_sprites.cpp:953-957`). The shadow is the same sprite squashed to 15 percent
height at floor level, drawn as a black stencil (`hw_sprites.cpp:941-945`, `:1080`, `:1370-1382`), within
`r_actorspriteshadowdist` (`hw_bsp.cpp:630-638`). It doubles the sprite's draw.

The default here is **0** (`r_utility.cpp:122`), so a mod that wants shadows on every install should spawn
its own `+FLATSPRITE` blob (§4.2).

### 4.8 Fuzz

A `Fuzzy` style with `gl_fuzztype` not 0 becomes Translucent at alpha 0.99 with a fuzz shader override
(`hw_sprites.cpp:1279-1290`); eight fuzz shaders ship (`wadsrc/static/shaders/glsl/fuzz_*.fp`, eight files).
With `gl_fuzztype 0` it is the plain shadow blend (`:1291-1295`). The fuzz shaders are compiled like any
material program, so they run on the default Quest backend; this was not run.

### 4.9 Sorting and translucency

- **Every face sprite and flat sprite goes on the sorted "translucent" list, solid or not.** Particles go
  there too. Only solid models and solid wall sprites go on the model list, which is drawn in the opaque
  phase with depth writes on
  (`src/rendering/hwrenderer/scene/hw_drawlistadd.cpp:141-152`; that list is drawn at `hw_drawinfo.cpp:576`,
  depth mask on from `:538`).
- **Sprites against models.** The sorted list is still depth-tested; it only does not write depth. A solid
  model is already in the depth buffer when sprites are drawn, so sprite and model hide each other correctly
  per pixel. A model with a render style other than the default is flagged translucent
  (`hw_sprites.cpp:1343-1351`) and joins the sorted list: it writes no depth, and it is ordered against
  sprites as one whole item, so a styled model that overlaps a sprite can pop in front of or behind it.
- A sprite is flagged translucent when its style is not opaque, its texture has partial alpha, or it is a
  styled model (`hw_sprites.cpp:1343-1351`, `:1432`).
- Sprites on the sorted list are ordered back to front by depth along the view direction from the head centre
  (`hw_sprites.cpp:1159`), ties broken by spawn order (`hw_drawlist.cpp:595-603`). They are also split
  against translucent flats and walls (`hw_drawlist.cpp:335-372`, `:495-563`).
- No depth is written in that pass (`hw_drawinfo.cpp:603`), and the alpha test there uses
  `gl_mask_sprite_threshold` (`hw_drawinfo.cpp:598`). Two crossing sprites cannot be right for every pixel,
  and a sprite never hides a translucent wall drawn after it by depth.

### 4.10 Quest cost

**S** per sprite: four vertices and one draw per eye. Sprites are not batched: each is its own draw call
(`hw_sprites.cpp:297`). A crowd of a few hundred sprites is a few hundred draws per eye plus a CPU sort of
all of them per eye (§4.9). Translucent, additive and fuzz sprites add overdraw in both eyes: **M** in crowds.

---

## 5. TEXTURES, hires replacements, formats and sizes

### 5.1 What a TEXTURES definition is

A composite image built from patches, at a chosen world scale. Keywords are in §3.2. The four top-level
kinds differ only in use type (`texturemanager.cpp:832-851`).

```
// TEXTURES
walltexture RSPANEL1, 128, 128
{
    XScale 2.0
    YScale 2.0
    Patch "RSMETAL", 0, 0
    Patch "RSDECAL1", 32, 32 { rotate 90 style translucent alpha 0.6 }
    Patch "RSLIGHTS", 0, 96 { Blend "FF8020", 0.5 }
}

sprite RSORBA0, 64, 64
{
    Offset 32, 60
    Patch "RSORBSRC", 0, 0 { Translation "112:127=192:207" }
}
```

A 128x128 texture with scale 2 covers 64x64 world units: that is how a high-resolution wall is made without
changing the map.

**Gotchas.**
- Names are upper-cased (`multipatchtexturebuilder.cpp:635`). `remap` cuts names to 8 characters
  (`texturemanager.cpp:719`).
- A patch `Translation` or `Blend` marks the texture complex (`multipatchtexturebuilder.cpp:464`, `:539`).
  Translations go through the 8-bit palette path described in `12_MODEL_LOOKS` §3.
- The composite is built on the CPU when the texture is first needed. Large composites with many patches
  hitch on first sight unless precached.
- `NullTexture` makes a texture that draws nothing (`multipatchtexturebuilder.cpp:666-669`).

### 5.2 Folder namespaces

In a zip or pk3, the top folder decides what a file is (`src/common/filesystem/source/filesystem.cpp:135-144`):
`flats/`, `textures/`, `hires/`, `sprites/`, `voxels/`, `patches/`, `graphics/`. Files under `textures/` are
loaded as use type Override (`texturemanager.cpp:958`). Any file elsewhere can still be named by its full
path wherever the lookup allows full names (a name with `/` is tried as a file,
`texturemanager.cpp:248-258`).

### 5.3 Scale and alignment

`XScale`/`YScale` in TEXTURES set texels per world unit. `WorldPanning` makes offsets count in world units
instead of texels (`multipatchtexturebuilder.cpp:662-665`); MAPINFO `forceworldpanning` does it for a whole
map (`g_mapinfo.cpp:1852`). Per-tier scale and offset on a wall and per-plane scale, offset and rotation on
a flat are in §13.

### 5.4 High-resolution replacements

Three ways, all at load time:

1. **A file in `hires/` with the same short name.** Every texture of that name is replaced, and the new
   image is shown at the old one's world size with offsets rescaled (`texturemanager.cpp:617-675`). If no
   texture has that name, the file becomes a new Override texture (`:639-647`).
2. **`remap [wall|flat|sprite] NAME lump`** in TEXTURES or HIRESTEX: the same replacement, limited by type
   (`texturemanager.cpp:705-772`). The lump is looked up among patches, then graphics (`:726-727`).
3. **`define lump [force32bit] w h`**: a new texture, or a replacement for a same-named MiscPatch, shown at
   w x h (`texturemanager.cpp:773-815`).

The player-side upscalers (`gl_texture_hqresizemode`, default 0,
`src/common/textures/hires/hqresize.cpp:53`) are compiled in (`Android_src.mk:128-133`, `:410`) and are not a
mod tool.

### 5.5 Formats and size limits

Image loaders tried in order (`src/common/textures/image.cpp:348-363`): IMGZ, PNG, DDS, PCX, stb (JPEG and
others stb reads), QOI, WebP, TGA, ANM, startup pages, raw pages, flats (only for real flats), Doom patches,
empty, automap. All the format sources are in the Quest makefile (`Android_src.mk:388-409`).

- **GPU format.** Every texture is uploaded uncompressed at 4 bytes per texel, `GL_RGBA8`
  (`gl_hwtexture.cpp:83`) and on mobile `GL_BGRA` (`:157-158`), or 1 to 3 byte formats for special cases
  (`:138-146`). There is no compressed upload path: a DDS file is decoded on the CPU like
  any other. **GPU texture compression is a WALL**; the missing piece is a compressed `glCompressedTexImage2D`
  path in `FHardwareTexture::CreateTexture` (`gl_hwtexture.cpp:80-166`).
- **Memory.** Width x height x 4 bytes, plus mipmaps when the filter mode uses them. A 2048x2048 skin is
  16 MB before mipmaps. Each (texture, translation) pair is another copy (see `12_MODEL_LOOKS` §3).
- **Maximum size.** The driver's `GL_MAX_TEXTURE_SIZE` (`gl_interface.cpp:210`). A larger image is resized
  on the CPU to fit (`gl_hwtexture.cpp:106-107`, `:123-133`). The value is printed at start-up
  (`gl_interface.cpp:237-238`), and the stock command line writes a log file
  (`QuestZDoom:assets/commandline.txt:1`).
- **Texture count.** No fixed cap was found in the texture manager.

**Quest cost.** S to draw. The cost is memory and first-use decode. Keep world textures at 256 to 512 and
hero textures at 1024.

---

## 6. ANIMDEFS

### 6.1 Animations

```
// ANIMDEFS
texture RSCONV1
    pic RSCONV1 tics 2
    pic RSCONV2 tics 2
    pic RSCONV3 tics 2
    pic RSCONV4 tics 2

flat RSLAVA1 range RSLAVA8 tics 4 oscillate

texture optional RSSCRN1 random
    pic RSSCRN1 rand 3 12
    pic RSSCRN2 rand 3 12
    pic RSSCRN3 rand 3 12
```

Frame times are stored in milliseconds (`animations.cpp:612-623`) and animations advance on real time, once
per rendered frame, before the scene is drawn (`src/d_main.cpp:1058-1059`). So a 0.5-tic frame is legal and
animation is as smooth as the headset's frame rate allows. The same holds for sky scrolling
(`d_main.cpp:1060`).

**Gotchas.**
- Animated textures refuse decals unless `allowdecals` is given (`animations.cpp:408-423`).
- `range` needs short (8-character) names and uses texture order (`animations.cpp:440-457`).
- `pic` needs at least two frames (`animations.cpp:487-492`).
- Animations are global. Two walls with the same animated texture are always in step. For an animation one
  actor controls, use sprite frames or swap textures from script (§13).

### 6.2 Switches and animated doors

`switch [game] NAME on ... off ...` defines a wall switch's frames and sounds (keywords in §3.3). The line
special does the swap. `animatedDoor` gives a texture the Strife-style sliding door frames
(`animations.cpp:918-975`).

### 6.3 Warp

```
warp flat RSSLIME1 1.5
warp2 texture RSFIELD1 0.5 allowdecals
```

`warp` and `warp2` set a warp style and an optional speed on an existing texture
(`animations.cpp:639-699`). The material then uses the warp shader (`src/common/textures/hw_material.cpp:77-80`).
Short names only (`animations.cpp:665-669`). A warped texture cannot also be a specular or PBR material:
the warp test comes first (`hw_material.cpp:77-97`). Brightmap, detail and glow layers are still attached
(`hw_material.cpp:100-128`).

`warp3` is not a keyword (§3.3). **WALL** for ANIMDEFS; a mod that wants a different warp writes a material
shader (see `12_MODEL_LOOKS` §7) and animates the UV with `timer`. The shipped `func_warp3.fp` already is
such a shader (it defines `GetTexCoord` and `ProcessTexel` from `timer`), so a GLDEFS `hardwareshader` block
can name `shaders/glsl/func_warp3.fp` (shader lumps are looked up by full name, `gl_shader.cpp:439-440`).
By code reading.

**Quest cost: S-M.** The warp is a few trigonometric operations per pixel, in both eyes. A whole lake of
warped flat seen up close is the expensive case.

### 6.4 Camera and canvas textures

`cameratexture NAME w h [hdr] [fit w h] [WorldPanning]` makes a render target and, if a texture of that
name exists, replaces it and keeps its world size (`animations.cpp:724-793`). `canvastexture` uses the same
parser (`:710-714`). Using them is in §12.5 and in `12_MODEL_LOOKS` §11.

### 6.5 Fire textures

```
firetexture RSFIRE1 tics 2
    color 0 0 0 0
    color 120 20 0 255
    color 255 140 0 255
    color 255 255 200 255
```

A CPU fire simulation with up to 256 palette entries; any entry with alpha that is not 0 or 255 marks the
texture translucent (`animations.cpp:795-873`). The image is rebuilt on a timer
(`src/common/textures/firetexture.cpp:70-91`). The image is always 64 x 128 texels
(`firetexture.cpp:43-49`). The upload path was not traced; treat the cost as one small texture re-upload
per step. **S-M**, by code reading only.

### 6.6 Sky offset

`skyoffset NAME n` stores a vertical offset on a sky texture (`animations.cpp:347-356`).

---

## 7. GLDEFS outside what report 12 covers

Block and tag tables are in §3.4. This section says what each block is for in the world.

### 7.1 Defining lights

```
// GLDEFS
pointlight RSLAMP
{
    color 1.0 0.8 0.5
    size 96
    offset 0 40 0
    attenuate 1
}

pulselight RSALARM
{
    color 1.0 0.1 0.1
    size 64
    secondarySize 96
    interval 1.0
    dontlightself 1
}

flickerlight RSTORCH
{
    color 1.0 0.6 0.2
    size 56
    secondarySize 64
    chance 0.4
}

pointlight RSBEAM
{
    color 0.6 0.8 1.0
    size 256
    spot 10 30
}
```

Sizes are clamped to 1..1024 (`gldefs.cpp:504-507`). `lightsizefactor f` before a set of definitions scales
them (`gldefs.cpp:2068-2070`, `:548`).

### 7.2 Binding lights to sprite frames

```
object RSLampPost
{
    frame RSLP { light RSLAMP }
    frame RSLPB { light RSALARM }
}
```

The frame name is a sprite name with optional frame letters, at most 8 characters
(`gldefs.cpp:981-984`). A class that does not exist gives a warning only (`gldefs.cpp:1036-1037`). The
ZScript route (`A_AttachLight`, `A_AttachLightDef`, `A_RemoveLight`) is in `12_MODEL_LOOKS` §8.

### 7.3 Placing lights in maps

Use the editor numbers in §3.5. The thing's args are red, green, blue, intensity and secondary intensity
(`dynlights.zs:21-29`). A light can start dormant and be switched with `Thing_Activate` /
`Thing_Deactivate` or `Activate`/`Deactivate` from script (`dynlights.zs:95-116`).

### 7.4 Glow

```
glow
{
    flats { RSLAVA1 RSSLIME1 }
    walls { RSPANELG }
    texture RSFLOORG, "40A0FF", 96, fullbright
}
```

`flats` and `walls` make a texture glow with its own average colour; `texture` sets the colour, an optional
height and `fullbright` (`gldefs.cpp:1113-1172`). A glowing flat lights the lower or upper part of the
walls around its sector; the shader adds the colour by distance from the plane (`main.fp:735-742`), and
sprites in the sector pick it up too (`hw_sprites.cpp:1227`).

**Dropped when:** the player has the lite shader on (the glow code is inside `#ifndef SHADER_LITE`,
`main.fp:712-743`), in a fullbright scene, or on a wall whose light is already white 255
(`hw_walls.cpp:564-567`).

Script and map routes are in §9.3.

### 7.5 Brightmaps on world textures

```
brightmap texture RSPANEL1
{
    map "brightmaps/rspanel1.png"
    disablefullbright
}
brightmap sprite RSLPA0 { map "brightmaps/rslpa0.png" }
```

The parser is `gldefs.cpp:1181-1257`. The automatic folder route (`materials/brightmaps/` and friends) and
what the layers do in the shader are in `12_MODEL_LOOKS` §6; they apply to walls, flats and sprites the same
way, because the layers are attached to the texture (`hw_material.cpp:100-128`). Brightmaps are switched off
for translucent sprites that are not additive (`hw_sprites.cpp:118-122`).

### 7.6 Material shaders and materials on world textures

`hardwareshader [texture|flat|sprite] NAME { ... }` (`gldefs.cpp:1769-1771` for the type words) and
`material ...` work on any texture. The shader contract, inputs and limits are in `12_MODEL_LOOKS` §6-§7.
Two world-only notes:

- On a wall or flat, `vTexCoord` already includes the map's panning, scale and rotation, so a scrolling
  wall scrolls your shader's sampling too.
- A user shader replaces the warp shader only when its declared material type matches
  (`hw_material.cpp:130-149`).

### 7.7 Detail textures: parsed and ignored

The `detail` block is read and thrown away; the source comment says the feature is not implemented
(`gldefs.cpp:336-392`). A detail layer does exist as a material layer through the automatic
`materials/detailmaps/` folder (`hw_material.cpp:111-115`; see `12_MODEL_LOOKS` §6). Use that.

### 7.8 Colorization

```
colorization RSRUST
{
    DesaturationFactor 0.6
    ModulateColor "C08040"
    AddColor "100800"
}
```

Then `sec.SetColorization(Sector.floor, 'RSRUST')` or `side.SetColorization(Side.mid, 'RSRUST')`
(`mapdata.zs:547`, `:141`), or the UDMF keys `colorization_floor`, `colorization_ceiling`
(`src/maploader/udmf.cpp:1881-1885`) and `colorization_top/mid/bottom` (`udmf.cpp:1418-1426`). This recolours
a surface's texture without making a new texture. The parser is `gldefs.cpp:1926-1986`. The shader applies
it per texel: desaturate, optional invert, add, modulate, then the blend (`main.fp:124-177`, called at
`:238-243`). That call is inside `#ifndef SHADER_LITE` (`main.fp:228-250`), so **colorization is dropped when
the player has the lite shader on**.

---

## 8. Dynamic lights as a world tool

### 8.1 The switch

`gl_lights` defaults to false (`src/g_cvars.cpp:76`); with it off the level reports no lights for the frame
(`src/d_main.cpp:409-415`) and attached lights are deleted (`g_cvars.cpp:76-83`). The stock Quest command
line passes no cvar (`QuestZDoom:assets/commandline.txt:1`), and no default-cvar lump exists in the engine
tree (`QUEST_NATIVE_LAYER` note, checked by search). So on a fresh install lights are off until the player
turns them on in the menu (`menudef.txt:3252`). **Every lit look needs an unlit fallback.** The stock light
definitions for monsters and items are not loaded either: the launcher copies `lights.pk3` to the headset
(`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:282`), but the engine adds it only when
`autoloadlights` (default false, `src/d_main.cpp:307`) is on or the IWAD or a mod's `GAMEINFO` asks for it
(`d_main.cpp:2127-2132`; `GAMEINFO` key at `:2006-2010`; IWADINFO key at `src/d_iwad.cpp:246-250`, `:910-911`). A mod's own GLDEFS lights do not depend on that archive.

### 8.2 What a light touches

| Target | Rule | Citation |
|---|---|---|
| Walls | each wall walks the lights linked to its side | `hw_walls.cpp:444-465` |
| Flats | each flat section walks its lights; additive flats are skipped unless the map allows it | `hw_flats.cpp:156-193` |
| Models | per-pixel, see `12_MODEL_LOOKS` §8 | `hw_sprites.cpp:567-573` |
| Sprites | one averaged colour, not per pixel | `hw_sprites.cpp:177-184` (cited in report 12; re-opened here only as part of `:107-260`) |
| Additive walls | no lights unless `lightadditivesurfaces` | `hw_walls.cpp:426` |

Light types, flags and the spot cone are in §3.5. A spotlight is any light with the `spot` flag and two
angles (`dynlights.zs:283-290`). With the lite shader on, the cone test is commented out of the light
function and the shadowmap test is not called (`material_normal.fp:9-34`), so a spotlight lights like a
point light of the same radius.

### 8.3 Limits

- **Per surface.** The shader loop over modulated lights stops when the index passes the start plus
  `uLightRangeLimit`; each light is 4 entries; the default limit is 64
  (`wadsrc/static/shaders/glsl/material_normal.fp:80-84`; default at `a_dynlight.cpp:77`). That is 17 lights.
  Subtractive and additive lights have the same cap each (`material_normal.fp:87-91`, `:119-123`). Lights
  past the cap are silently not applied. A limit of 0 turns the test off (`material_normal.fp:82`). The test
  exists only in the normal-material program: the specular and PBR light loops do not have it
  (`wadsrc/static/shaders/glsl/material_specular.fp:48`; `wadsrc/static/shaders/glsl/material_pbr.fp:91`;
  search `grep -rn uLightRangeLimit wadsrc/static/shaders`, three hits, all in `material_normal.fp`).
- **Per upload.** When the shader-storage path is not used, one surface's light list is cut to fit one
  uniform block (`src/common/rendering/hwrenderer/data/hw_lightbuffer.cpp:54-59`, `:96-112`).
- **Per frame.** The light buffer holds `gl_max_lights` (80000) lights' worth of entries
  (`hw_lightbuffer.cpp:33`, `:42-45`); when it is full, further surfaces get no lights and a debug message
  is printed (`hw_lightbuffer.cpp:122-138`). The buffer is cleared once per frame
  (`hw_entrypoint.cpp:364`), and both eyes fill it.
- **Per eye.** `gl_light_wall_max_lights` and `gl_light_flat_max_lights` (§2.6).
- **By distance.** `gl_light_distance_cull` (§2.6).

### 8.4 Shadowmaps

`gl_light_shadowmap` defaults to false (`src/common/rendering/hwrenderer/data/hw_shadowmap.cpp:62`);
`gl_shadowmap_quality` defaults to 128 with a source comment "default to 128 for VR" (`:71`). When on, and
the map has lights, the shadow map is rebuilt once per frame before the eye loop
(`hw_entrypoint.cpp:119-126`; GL backend `gl_framebuffer.cpp:475-500`). It shadows by level lines only (see
`12_MODEL_LOOKS` §8). A map can opt out (`LEVEL3_NOSHADOWMAP`, `hw_entrypoint.cpp:119`), and a light can opt
out (`noshadowmap`).

On Quest: the default backend compiles this code and defines `SUPPORTS_SHADOWMAPS` for every material
program (`gl_shader.cpp:412`). Whether the shadow-map program compiles and runs under `#version 310 es` on
the headset was not established. The GLES backend never builds one (§2.4). **Do not design around shadows.**

### 8.5 Quest cost

**M-L**, from the code: each lit wall and flat does a CPU pass over its lights per eye
(`hw_walls.cpp:461-465`; `hw_flats.cpp:166-190`) and a per-pixel loop on the GPU. A light also costs CPU
when it moves, because it is re-linked through sections (`a_dynlight.cpp:549-565`). A handful of static
lights in a room is fine; a light on every projectile in a firefight is the expensive case.

---

## 9. Lighting and colour of the world

### 9.1 Sector light and colour

```
// ZScript, play scope
Sector sec = Level.Sectors[3];
sec.SetLightLevel(96);
sec.SetColor("FF6040", 64);          // warm light, a quarter desaturated
sec.SetPlaneLight(Sector.floor, 40); // floor brighter than the room
sec.SetSpecialColor(Sector.sprites, "80FF80");  // tint every thing in the sector
sec.SetAdditiveColor(Sector.walltop, "200000");
```

Declarations: `mapdata.zs:554`, `:538`, `:537`, `:545`, `:546`. The five colour slots are floor, ceiling,
wall top, wall bottom and sprites (`mapdata.zs:378-385`). The sprite slot feeds every sprite and model in
the sector (see `12_MODEL_LOOKS` §7.5).

UDMF sets the same things at load: `lightfloor`, `lightceiling`, `lightfloorabsolute`,
`lightceilingabsolute` (`udmf.cpp:1785-1824`), `lightcolor`, `fadecolor`, `desaturation`
(`udmf.cpp:1833-1837`, `:1889`), `color_floor` and its siblings (`udmf.cpp:1841` on), `coloradd_floor`,
`coloradd_ceiling`, `coloradd_walls`, `coloradd_sprites` (`udmf.cpp:1861-1873`).

### 9.2 Walls: per side and per tier

`Side.Light` is added to the sector light, or replaces it with `WALLF_ABSLIGHTING` (`mapdata.zs:118`,
`:96`). UDMF `light_top` and siblings set light per tier (`udmf.cpp:1370`). Per-tier colours:
`Side.SetSpecialColor(tier, Side.walltop or wallbottom, color)` gives a vertical gradient on one tier
(`mapdata.zs:137`, `:88-92`); `ChangeTextureFlags` with `NoGradient`, `FlipGradient`, `ClampGradient`
controls it (`mapdata.zs:106-112`, `:136`). UDMF: `useowncolors_top`, `uppercolor_top` and the mid and
bottom forms (`udmf.cpp:1442-1498`).

Fake contrast is a player cvar (`r_fakecontrast`, default 1, `src/playsim/p_sectors.cpp:81`), with map keys
`evenlighting`, `smoothlighting`, `forcefakecontrast` (§3.8) and side flags `WALLF_NOFAKECONTRAST`,
`WALLF_SMOOTHLIGHTING` (`mapdata.zs:98-99`).

### 9.3 Glow from script or map

```
sec.SetGlowColor(Sector.floor, "40A0FF");
sec.SetGlowHeight(Sector.floor, 96);
```

`mapdata.zs:544`, `:543`. UDMF: `floorglowcolor`, `floorglowheight`, `ceilingglowcolor`,
`ceilingglowheight` (`udmf.cpp:2015-2027`). The wall code asks the sector for its glow
(`hw_walls.cpp:2204`). Same drop rules as §7.4. A pulsing glow is one `SetGlowColor` per tic on the sectors
that need it: **S**.

### 9.4 Fog

Sources of fog colour: MAPINFO `fade` and `outsidefog` (`g_mapinfo.cpp:1110-1122`), a sector's fade
(`Sector.SetFade`, `mapdata.zs:539`; UDMF `fadecolor`, `udmf.cpp:1837`). Density is chosen by this order
(`src/rendering/hwrenderer/scene/hw_lighting.cpp:168-217`):

1. a sector's own density (`Sector.SetFogDensity`, `mapdata.zs:540`);
2. black fade: a light-distance table from `gl_distfog`, unless the light mode is a software one or the map
   has `nolightfade`;
3. the outside-fog density when the colour equals `outsidefog`;
4. the map's `fogdensity`;
5. otherwise 255 minus the light level, at least 30, and none at light 248 or more.

The shader turns density and distance into a factor with `exp2` (`main.fp:893-904`). Coloured fog is mixed
over the lit pixel (`main.fp:913-916`, `:784-787`). Distance is eye depth, or radial distance when the fog
mode says so (`main.fp:895-902`); `gl_fogmode` defaults to 2 (`hw_cvars.cpp:47-51`).

A line between a foggy and a clear sector can get a fog boundary surface (`hw_lighting.cpp:230-258`), which
is a translucent wall (`hw_walls.cpp:525`).

**Light mode.** A map's `lightmode` wins; else the player's `gl_lightmode` (default 1, the ZDoom software
look) decides (`src/g_level.cpp:157-178`). **The lite shader forces the plain mode for every map**
(`g_level.cpp:164-165`) and skips the fog-darkening and coloured-fog code (`main.fp:885-888`, `:712-730`).
With the lite shader on, a map that depends on coloured fog shows no fog colour. By code reading; confirm on
device.

Everything the lite shader removes, from the six `SHADER_LITE` blocks in `main.fp` and the one in
`material_normal.fp` (search `grep -rn SHADER_LITE wadsrc src`):

| Removed | Citation |
|---|---|
| Sector desaturation (`Sector.SetColor` second argument, UDMF `desaturation`) | `main.fp:85-89` |
| Colorization, `SetAdditiveColor` / `coloradd_*`, the top-to-bottom wall colour gradient, the clamp-Y texture mode | `main.fp:228-252` |
| The vanilla (mode 16) and Build light equations | `main.fp:308-309`, `:349-359` |
| The software light equation, the brightening near the player, light fading with distance, plane and wall glow | `main.fp:712-743` |
| Radial fog distance, coloured fog, the fog-boundary branch | `main.fp:885-888` against `:893-921` |
| Spotlight cones and shadowmap shadows on normal materials | `material_normal.fp:9-34` |

Brightmaps, texture glow layers, dynamic lights and sector light colour stay (`main.fp:744-775`, `:251`).

**In VR.** Fog is computed per pixel from each eye's own position (`uCameraPos` is per eye, see
`12_MODEL_LOOKS` §7.3), so it is stereo-correct.

**Quest cost: S.** It is part of the main shader either way.

### 9.5 Sector blends (water, 3D-floor fog)

A sector's colormap can also blend the whole view when the eye is inside it: height-transfer sectors use
`bottommap`, `midmap`, `topmap` (`src/rendering/2d/v_blend.cpp:265-269`; writable at `mapdata.zs:409`), and
a 3D floor's fog is used as a blend when the eye is under it (`v_blend.cpp:275-295`). A blend with alpha 255
becomes a multiply tint; a partial alpha is scaled by `underwater_fade_scalar`
(`v_blend.cpp:303-326`), which defaults to 0 (§10.2).

---

## 10. Screen tints in VR

### 10.1 The path

`V_DrawBlend` builds the tint and submits it with `Dim` (`v_blend.cpp:385-397`). In a stereo mode it is
called inside the eye loop (`hw_entrypoint.cpp:200-201`); the mono call in `D_Display` is skipped
(`src/d_main.cpp:1077-1080`). In VR `Dim` tags the quad `mOutside2D`
(`src/common/2d/v_draw.cpp:1740-1742`; `src/common/2d/v_2ddrawer.cpp:1006-1009`). At the end of the frame,
for each eye, the flush sets a plain full-eye projection and draws only the tagged quads, then sets the HUD
projection and draws the rest (`gl_postprocess.cpp:130-145`;
`src/common/rendering/hwrenderer/hw_draw2d.cpp:125-132`).

So **screen blends are drawn in VR**, over the full eye image, not on the HUD quad.

`Screen.Dim` from ZScript goes through the same `Dim` (`v_draw.cpp:1773`; declaration `base.zs:558`), so a
`RenderOverlay` or status bar that dims a rectangle also lands on the eye image, in eye-buffer pixel
coordinates, not on the HUD quad. Everything else a script draws with `Screen` lands on the HUD quad
(§15).

**The tint is applied twice per eye.** The code settles this. The eye loop calls `V_DrawBlend` once per
eye (`hw_entrypoint.cpp:200-201`), and `Dim` only queues a quad on the shared 2D list
(`v_draw.cpp:1742`; `v_2ddrawer.cpp:1006-1026`), so two sets of quads are queued per frame. Nothing draws or
clears that list before the end-of-frame flush: `Begin` does not clear it (`src/common/2d/v_2ddrawer.h:248`),
the only `Draw2D` calls for the screen are in the flush (`gl_postprocess.cpp:136`, `:143`, `:164`), and the
only clear is after both eyes (`gl_postprocess.cpp:146`). Each eye's flush then draws every tagged quad
(`hw_draw2d.cpp:125-132`). So each eye gets both copies: an alpha `a` shows as `1 - (1 - a)^2` (0.3 shows as
0.51, 0.35 as 0.58), and a multiply tint is squared. Ask for less than you want. A save-game thumbnail
queues one more copy in its frame, because it runs the same loop with `mainview` true
(`hw_entrypoint.cpp:304`, `:187-201`). Not run; the device check is under "Not settled".

### 10.2 What feeds the tint

| Source | Script handle | Default strength | Citation |
|---|---|---|---|
| `A_SetBlend` fades | `A_SetBlend(color, alpha, tics, color2, alpha2)` | full | `actor.zs:1229`; native `src/playsim/p_actionfunctions.cpp:1940-1960`; writes `BlendR..A` at `src/playsim/a_flashfader.cpp:129`; read at `v_blend.cpp:366-371` |
| Direct | `player.BlendR/G/B/A` | full | `player.zs:3119-3122`; `v_blend.cpp:370` |
| Powerup items | override `Inventory.GetBlend()` | **x0** (`powerup_fade_scalar` 0) | `inventory.zs:1186`; `v_blend.cpp:111-129`, `:61` |
| Pickup flash | `bonuscount` | **x0** (`pickup_fade_scalar` 0) | `v_blend.cpp:131-149`, `:60` |
| Pain flash | override `PlayerPawn.GetPainFlash()` | **x0** (`blood_fade_scalar` 0) | `player.zs:2796`; `v_blend.cpp:151-173`, `:59` |
| Poison, hazard, ice | engine | full | `v_blend.cpp:182-228` |
| Sector and 3D-floor blends | §9.5 | partial alpha **x0** (`underwater_fade_scalar` 0); alpha 255 multiply is full | `v_blend.cpp:303-326`, `:58` |
| Torch and light-amp tint | powerups | multiply | `v_blend.cpp:328-359` |

The four scalars are sliders in the stock menu (`menudef.txt:1409-1412`). With the defaults a hit gives no
red flash and a pickup gives no flash. **A mod that needs a hit flash must use `A_SetBlend` or `BlendR..A`,**
which no scalar touches. The whole tint is capped at 0.5 alpha for the player part (`v_blend.cpp:363`,
`:231`); the `BlendR..A` part is added after the cap (`:366-371`).

```
// A 6-tic red hit flash that survives the fade scalars.
override int DamageMobj(Actor inflictor, Actor source, int damage, Name mod, int flags, double angle)  // actor.zs:801
{
    int dealt = Super.DamageMobj(inflictor, source, damage, mod, flags, angle);
    if (dealt > 0 && player) A_SetBlend("FF0000", 0.35, 6);
    return dealt;
}
```

`DamageMobj` is the virtual at `actor.zs:801`; the `player` field is used the way `powerups.zs:221` uses it.

Comfort: a full-eye flash is strong in a headset. Keep alpha low and fades short.

### 10.3 Fullbright and special colormaps

`SetFullbrightFlags` decides per eye whether the scene is fullbright and which special colormap applies:
inverse for the engine's invulnerability sentinel, the player's `fixedcolormap`, or a fixed light level
from the torch or light amp (`hw_drawinfo.cpp:315-355`; called at `hw_entrypoint.cpp:166`). The colormap is
applied by the `colormap` post-process pass in pass 2 of each eye (`hw_postprocess.cpp:1139-1142`,
`:534-564`), so it works in VR and costs one full-screen pass per eye while active. In a fullbright scene
sector colours are cleared on sprites (`hw_sprites.cpp:1234-1247`) and wall glow is off
(`hw_walls.cpp:564-567`).

A mod can set `player.fixedcolormap` or `fixedlightlevel` (`player.zs:3097-3098`) the way the stock
powerups do (`wadsrc/static/zscript/actors/inventory/powerups.zs:221`, `:851`).

Post-process shaders (`PPShader`) are the other route to a full-view effect: see `12_MODEL_LOOKS` §12. They
run per eye in the same passes.

---

## 11. Skies

### 11.1 Sky textures

MAPINFO `sky1` and `sky2` name the textures and scroll speeds (`g_mapinfo.cpp:1074-1100`). `doublesky`
draws sky 2 behind sky 1 (flag at `g_mapinfo.cpp:1769`; draw at
`src/rendering/hwrenderer/scene/hw_skyportal.cpp:71-83`); both must be the same height or the flag is
dropped (`src/rendering/r_sky.cpp:89-94`). A sector can carry its own sky textures (UDMF `skyfloor`,
`skyceiling` and the `2` forms, `udmf.cpp:2155-2167`; lookup at
`src/rendering/hwrenderer/scene/hw_sky.cpp:51-56`). A line's top texture can be transferred as a sky
(`hw_sky.cpp:67-90`).

Scrolling uses real time in milliseconds (`r_sky.cpp:134-146`), so it is smooth at any frame rate.

### 11.2 Changing the sky from script

```
Level.ChangeSky(TexMan.CheckForTexture("RSSKY2"), TexMan.CheckForTexture("RSSKY2B"));
Level.skyspeed1 = 0.02;
```

`doombase.zs:537`, `:446`; `CheckForTexture` at `base.zs:317`. An ANIMDEFS-animated sky texture animates
like any other texture.

### 11.3 Cube skyboxes

```
// GLDEFS
skybox RSSPACE
{
    RSSP_N RSSP_E RSSP_S RSSP_W RSSP_T RSSP_B
}
// MAPINFO
map MAP01 "Orbit" { sky1 = "RSSPACE" }
```

Six faces, or three (one wrap-around side, top, bottom); `fliptop` is optional (`gldefs.cpp:1077-1105`).
The sky draw recognises the texture as a skybox and draws a box (`hw_skyportal.cpp:62-66`). MAPINFO
`skyrotate` gives it a rotation axis (`g_mapinfo.cpp:1670-1682`). `gl_skydome` off disables 3D skyboxes
(§11.4), not cube textures (`hw_sky.cpp:39-43`, `:143`).

### 11.4 SkyViewpoint, SkyPicker and stacked sectors

A `SkyViewpoint` (editor number 9080) with no TID becomes the level's default skybox
(`wadsrc/static/zscript/actors/shared/skies.zs:37-59`; `common.txt:77`). A `SkyPicker` (9081) assigns a
tagged viewpoint to its sector's floor, ceiling or both (`skies.zs:91-130`; `common.txt:78`). Stacked
sectors use `StackPoint` classes (`skies.zs:148-161`). The map-side detail is in `20_MAPS_LEVELS` "Portals,
stacked sectors, skyboxes, mirrors, horizons".

In the renderer a 3D skybox is a portal: the view is moved to the viewpoint actor and the scene there is
drawn (`hw_portal.cpp:691-729`). Nesting stops at 3 levels (`:696-699`).

### 11.5 Skies per eye

- **Texture and cube skies** are drawn with the view at the origin (`hw_skyportal.cpp:59`), once per eye.
  The eye offset is not in that transform, so the sky sits at infinity with no parallax. That is the right
  result.
- **3D skyboxes** replace the view position with the viewpoint actor's position (`hw_portal.cpp:712`).
  The per-eye shift that was in `vp.Pos` is overwritten, so both eyes see the skybox from the same point:
  it has no stereo depth. A miniature city in a skybox reads as a far backdrop, not as a model in front of
  you. By code reading.
- **3D skyboxes and the culls.** The distance culls and the billboard angle still use the player's real
  position inside a skybox (§2.6, §4.3). With the defaults, sprites and models in a skybox room more than
  2000 units from the player are not drawn.
- **Stretch.** `r_skymode` (default 2) and the `forcenoskystretch` flag decide stretching
  (`r_sky.cpp:52`, `:111-114`).
- **Sky fog.** `skyfog` draws a fade-colour layer over the sky (`hw_skyportal.cpp:85-95`).

**Quest cost.** A texture or cube sky is **S**. A 3D skybox is a whole second scene per eye: **M-L**,
depending on what is in it.

---

## 12. Portals, mirrors and camera views

### 12.1 What exists

| Tool | Renderer class | Recursion rule | Citation |
|---|---|---|---|
| Line portal (visual or interactive) | `HWLineToLinePortal` | stops past `r_mirror_recursions` | `hw_portal.cpp:612-616` |
| Mirror line (`Line_Mirror`) | `HWMirrorPortal` | stops past `r_mirror_recursions`; needs `gl_mirrors` | `hw_portal.cpp:506-512`; `hw_walls.cpp:1346` |
| Sector portal / stacked sectors | `HWSectorStackPortal` | emergency stop at depth 100 | `hw_portal.cpp:803-806` |
| 3D skybox | `HWSkyboxPortal` | 3 levels | `hw_portal.cpp:696-699` |
| Flat mirror (reflective floor or ceiling) | `HWPlaneMirrorPortal` | stops past `r_mirror_recursions`; only when `gl_plane_reflection` is on | `hw_portal.cpp:893-896`; `src/gamedata/r_defs.h:1163` |
| Horizon lines | `HWHorizonPortal` | — | `hw_portal.cpp:1039` |

Cvars: `gl_portals` true (not archived; when false no portal is drawn, `hw_cvars.cpp:56`,
`hw_portal.cpp:181-184`), `gl_mirrors` true, `gl_mirror_player` true, `gl_mirror_envmap` true
(`hw_cvars.cpp:57-59`), `r_mirror_recursions` 2, range 0..10 (`hw_cvars.cpp:62-66`), `gl_plane_reflection`
**false** (`hw_cvars.cpp:68-71`), `gl_max_portals` (§2.6).

How to build each one in a map is in `20_MAPS_LEVELS`. `gl_mirror_player` decides whether the player's body
shows in a mirror (`hw_portal.cpp:526`); `+INVISIBLEINMIRRORS` and `+ONLYVISIBLEINMIRRORS` filter actors
(`hw_sprites.cpp:838-847`).

### 12.2 What a portal costs in VR

Portals are handled after the opaque pass and before the translucent pass of the scene that contains them
(`hw_drawinfo.cpp:1081-1086`). Each one draws a stencil, starts a nested draw-info, walks the BSP from the
new viewpoint, draws that scene, and removes the stencil (`hw_drawinfo.cpp:622-636`;
`hw_portal.cpp:262-273`). All of that is inside the eye loop (`hw_entrypoint.cpp:185`). So a visible portal
costs roughly "one more scene of what is behind it" per eye: CPU for the BSP walk and draw calls, GPU for
the pixels inside the stencil. A mirror facing a mirror multiplies by the recursion depth.

Portal clipping needs clip planes; without the extension the shader discards per pixel (§2.3), which works
but shades and throws away pixels in front of the portal plane.

**Quest cost: L.** One portal or mirror in view at a time is the budget to design for. A room with two
mirrors and a skybox is five scenes per eye.

### 12.3 Reflective floors

`Sector.SetPlaneReflectivity` (`mapdata.zs:556`) and UDMF `floor_reflect` (`udmf.cpp:2007`) store a value,
but the renderer reads it as 0 unless the player has `gl_plane_reflection` on (`r_defs.h:1163`), and that
defaults to off. Treat as a bonus look.

### 12.4 Mirrors as a design tool

A mirror shows the player pawn's sprite or model (`gl_mirror_player`). What the pawn looks like in VR, and
whether hands and weapons appear, belongs to report 11 and report 19. Not traced here.

### 12.5 Camera textures on world surfaces

```
// ANIMDEFS
cameratexture RSCAM01 256 192 fit 64 48

// ZScript: point a camera actor at something and show it on any wall that uses RSCAM01
TexMan.SetCameraToTexture(camActor, "RSCAM01", 60);
```

`SetCameraToTexture` only accepts a hardware canvas texture (`r_canvastexture.cpp:99-111`). Each frame,
before the main view, every camera texture that was marked as needing an update is rendered
(`hw_entrypoint.cpp:393-404`; the test is `r_canvastexture.cpp:121-130`). That render is a full scene with
`mainview` false: no post-process, no screen blend, mono (`hw_entrypoint.cpp:153`, `:187`;
`hw_vrmodes.cpp:223`). It is done once per frame, and both eyes then sample the same image, so a camera
texture is flat like a TV screen. That is right for monitors and scopes.

**Culls.** The camera view is culled by distance from the player, not from the camera (§2.6). With the
defaults a camera more than 2000 units from the player shows its room without actors.

**FOV.** The `fov` argument reaches the projection of the mono eye
(`hw_entrypoint.cpp:178`; `hw_vrmodes.cpp:321-343`), but the per-view FOV setter is compiled out
(`hw_entrypoint.cpp:172`; `r_utility.cpp:193-198`), and the BSP clipper's view cone reads
`GetFieldOfView()`, which returns the headset's FOV (`hw_drawinfo.cpp:406`, `:492`). A camera wider than the
headset's FOV may lose geometry at its edges. By code reading; see "Not settled".

**Quest cost: L** each: one more scene per frame at the texture's resolution, including its own portals
and lights. Keep it small (256 wide), keep the camera's sector simple, and stop pointing a camera at it when
no one can see the screen (the engine only re-renders textures flagged as needing it).

---

## 13. Moving and swapping textures from script

Everything here is play-scope ZScript on map data; members are in §3.6. All of it is **S** on Quest: the
renderer reads the values each frame.

```
// Conveyor: scroll a floor and its side walls
override void Tick()
{
    Super.Tick();
    Sector s = CurSector;
    s.AddYOffset(Sector.floor, 2.0);
    for (int i = 0; i < s.lines.Size(); i++)
    {
        Side sd = s.lines[i].sidedef[0];
        if (sd) sd.AddTextureXOffset(Side.bottom, 1.0);
    }
}

// Spin and zoom a flat
s.SetAngle(Sector.ceiling, s.GetAngle(Sector.ceiling) + 1);
s.SetXScale(Sector.ceiling, 2.0);
s.SetYScale(Sector.ceiling, 2.0);

// Swap one wall tier, or every use of a texture in the level
sd.SetTexture(Side.mid, TexMan.CheckForTexture("RSDOOR2", TexMan.Type_Wall));
Level.ReplaceTextures("RSLITE1", "RSLITE0", 0);
```

`CurSector` `actor.zs:121`, `Level.Sectors` and `Level.Lines` `doombase.zs:418-419`, `AddYOffset` `mapdata.zs:522`, `lines` `:402`, `sidedef` `:219`, `AddTextureXOffset` `:125`, `SetAngle` /
`GetAngle` `:528-529`, `SetXScale` / `SetYScale` `:524`, `:526`, `Side.SetTexture` `:122`,
`Level.ReplaceTextures` `doombase.zs:506`.

**Gotchas.**
- **35 Hz steps.** A script that adds an offset once per tic moves in 35 steps per second, and the headset
  shows 72 or more frames. The stock scroller thinkers interpolate; script offsets do not unless an
  interpolation is created, and the `Side.SetInterpolation` calls are commented out of the script API
  (`mapdata.zs:142-143`). For smooth scrolling use the line specials (`Scroll_Texture_*`, `Scroll_Floor`
  and friends) through the map or `Level.ExecuteSpecial` (`doombase.zs:489`; see `20_MAPS_LEVELS` "Line
  specials"), or put the motion in a shader using `timer`.
- `ReplaceTextures` walks every side and every sector (`p_sectors.cpp:1459-1482`). Fine as an event, not
  per tic on a big map.
- `ReplaceTextures` flags exclude parts: `NOT_TOP`, `NOT_MIDDLE`, `NOT_BOTTOM`, `NOT_FLOOR`,
  `NOT_CEILING` (`base.zs:306-315`).
- A texture first shown by a script swap is decoded and uploaded at that moment. Precache by using it
  somewhere in the map, or accept a hitch.
- Per-tier scale: `SetTextureXScale`/`SetTextureYScale` (`mapdata.zs:129`, `:132`) stretch one tier of one
  side without a new texture.

---

## 14. Translucent and additive surfaces, mid textures, 3D floors

### 14.1 Walls

A two-sided line's mid texture is drawn with `Line.alpha` (`mapdata.zs:218`; `hw_walls.cpp:1604-1613`). The
additive line flag makes it additive (`hw_walls.cpp:1616-1618`). It goes to the translucent list when alpha
is below 1 or the texture has partial alpha (`hw_walls.cpp:1613`, `:539-548`); a texture with only fully
clear and fully solid texels stays in the masked opaque pass with an alpha test
(`hw_drawinfo.cpp:563-566`).

Mid-texture options: wrap vertically (`ML_WRAP_MIDTEX` or the side flag, `hw_walls.cpp:1383`), clip to the
sector (`WALLF_CLIP_MIDTEX`, `mapdata.zs:100`), and 3D mid textures that things can stand on
(`hw_walls.cpp:2240-2241`; map side in `20_MAPS_LEVELS`). `Line.GetMidTexturePosition` reports where it is
(`mapdata.zs:241`).

```
// Fade a force-field line out over time
Line ln = Level.Lines[12];
ln.alpha = max(0.0, ln.alpha - 0.05);
```

### 14.2 Flats and 3D floors

`Sector.SetAlpha(pos, a)` sets a plane's opacity (`mapdata.zs:531`); UDMF `alphafloor`, `alphaceiling`,
`renderstylefloor`, `renderstyleceiling` set it at load (`udmf.cpp:1793-1810`). A 3D floor with the
translucent, additive or fog flag is drawn with its own alpha and style (`hw_walls.cpp:1819-1823`). Script
can read a 3D floor's flags and alpha but not write them (`mapdata.zs:319`, `:325`); the map side is in
`20_MAPS_LEVELS` "3D floors".

### 14.3 Render order

1. Opaque walls and flats, depth test and write (`hw_drawinfo.cpp:552-560`).
2. Masked walls and flats with an alpha threshold (`gl_mask_threshold` 0.5) (`hw_drawinfo.cpp:563-574`;
   default at `:61`).
3. Models and solid wall sprites (`hw_drawinfo.cpp:576`; `hw_drawlistadd.cpp:141-152`).
4. Decals (`hw_drawinfo.cpp:580-582`).
5. Portals (`hw_drawinfo.cpp:1083-1085`).
6. Translucent border list, then the sorted list (translucent walls and flats, and all face and flat
   sprites) with depth writes off (`hw_drawinfo.cpp:593-613`).

### 14.4 Sorting limits

The translucent list is a tree built on the CPU: flats split walls and sprites by height, walls split walls
and sprites, and what is left is sorted by depth (`hw_drawlist.cpp:641-707`). Limits:

- Translucent walls are ordered by the distance to the line's midpoint (`hw_walls.cpp:552-555`;
  `hw_drawlist.cpp:209-241`). Two long translucent walls that cross each other's midpoint order can pop.
- When a translucent wall crosses a translucent flat it is split in two. With clip planes that is done in
  the shader; without them the wall's vertices are cut on the CPU, and the source says that case assumes
  translucent walls in sloped sectors and 3D floors do not coexist (`hw_drawlist.cpp:286-296`).
- The same split is done for sprites, and the non-clip-plane fallback "only really works for
  non-y-billboarded sprites" by the source's own comment (`hw_drawlist.cpp:351-353`).
- The sort height is the per-eye view Z (`hw_drawlist.cpp:717`), and the whole sort runs per eye.
- No depth is written, so translucent things never hide each other by depth.

`gl_sort_textures` (default false) sorts the opaque lists by texture to save state changes
(`hw_drawinfo.cpp:543-550`, `:56`).

**Quest cost: M.** Overdraw in both eyes, plus a CPU sort that grows with the number of translucent items
in view. One glass wall is cheap; a glass maze with particles in it is not.

---

## 15. The 2D layer, only as far as it reaches the world

In VR during a level, the flush draws the 2D list twice per eye (§10.1): tagged full-screen dims over the
eye image, then everything else with the HUD projection, which is a quad placed in front of the head by the
`vr_hud_*` cvars (`hw_openxrdevice.cpp:268-316`, `:325-340`). When the engine is on the "screen layer"
(menus, intermissions, cinema mode), the HUD projection step is skipped (`gl_postprocess.cpp:138-141`;
`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:107-110`; switch at `hw_openxrdevice.cpp:541-549`).
The view size is forced to full screen during play (`hw_openxrdevice.cpp:541-543`).

What this means for a world look:

- `Screen` drawing cannot place anything at a world position with correct depth. A marker on a monster is a
  sprite, a model or a particle, not a `Screen.DrawTexture` call.
- `Screen.Dim` is the one call that covers the eye image (§10.1).
- A ZScript canvas texture (`TexMan.GetCanvas`) is the way to draw 2D content into the world: draw to the
  canvas, show the canvas on a wall, flat, sprite or model (see `12_MODEL_LOOKS` §11). Changed canvases are
  rendered once per frame before the eyes (`hw_entrypoint.cpp:376-389`). But on Quest the canvas pass is
  unverified: viewport and projection are not set when the VR mode is active
  (`src/common/rendering/hwrenderer/hw_draw2d.cpp:66-72`) and `Canvas.Dim` is dropped (`hw_draw2d.cpp:125-132`);
  see `19_HUD_UI` §10.2 and test on the device. (Corrected 2026-12-08; see verification/19_corrections.log.)

HUD and menu detail is for report 19; psprite and HUD-model layers are in `11_HUD_MODELS`.

---

## 16. Decals, in brief

Wall decals are drawn after the opaque pass (`hw_drawinfo.cpp:580-582`). The impact-decal cap
`cl_maxdecals` defaults to **20** in this tree (`src/g_cvars.cpp:102`), so a decal-heavy look disappears
quickly on a stock install. TEXTURES `NoDecals` and the default no-decals rule for animated and warped
textures (`multipatchtexturebuilder.cpp:670-673`; `animations.cpp:408-412`, `:683-686`) keep decals off a
surface. Decals on models are a wall (`12_MODEL_LOOKS` §14). DECALDEF and the spray functions are for
report 17.

---

## 17. Screenshots and secondary views

- `Level.MakeScreenShot()` is a static native (`doombase.zs:492`); the `screenshot` console command is
  marked unsafe for scripts (`src/m_misc.cpp:675`). The file type and folder are player cvars
  (`m_misc.cpp:73-75`). On mobile the pixels come from a shader blit of the current pipeline texture
  (`gl_framebuffer.cpp:548-562`). Which eye that texture holds at the time was not traced.
- Save-game thumbnails render the scene once more, mono, at thumbnail size (`hw_entrypoint.cpp:272-317`),
  and apply the screen blend on the CPU (`:216-264`). Every save costs one extra small scene.
- The only other secondary views are camera textures (§12.5) and portals (§12). There is no picture-in-
  picture or split view API.

---

## 18. Netplay and save games

- **Everything in §13, §9 and §14 is play-scope map state.** Change it only from play code that runs the
  same on every machine (see `22_NETPLAY_SYNC` "Ten rules for sync-safe mod code"). A texture swap done
  from `consoleplayer`-dependent code desyncs nothing visible to the engine's checks, but the machines then
  disagree about the map.
- **Saved:** line alpha (`src/p_saveg.cpp:83`), side textures and light (`:164-165`), plane offsets, light,
  alpha, glow colour and glow height (`:233-246`), sector light level and planes (`:292`, `:301`), sector colormap,
  special colours and additive colours (`:330-332`), the level's fade, sky speeds, sky textures and fog
  densities (`:965-966`, `:979-982`). So scripted looks made through these survive a save.
- **Also saved:** the colorization of each side tier and each plane (key `texturefx`, `p_saveg.cpp:148`,
  `:247`), and the camera-to-texture assignments with their FOV (`p_saveg.cpp:1033`;
  `r_canvastexture.cpp:153-175`).
- **Canvas pixels are not game state.** A ZScript canvas is drawn from ui-side code and must be redrawn
  after a load.
- **Screen tints** from `A_SetBlend` are a thinker on the play side (`p_actionfunctions.cpp:1956-1958`); the
  tint is shown for the console player's camera only (`v_blend.cpp:366-371`).
- **Player cvars differ per machine.** Culls, lights, lite shader and backend are local. Never branch play
  logic on what you assume the player can see.
- In a netgame the hand and head poses are local and frame-rate values; none of the world rendering in
  this report reads them, apart from the head-centre billboard and rotation choice, which is render-only.
  On the first tic after a load no frame has been rendered yet; nothing here depends on that.

---

## 19. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| Opaque wall or flat | one draw per eye; CPU light pass if lights are on | S |
| Sprite | 4 vertices and one draw per eye, unbatched; always in the CPU sort | S; M in crowds |
| Translucent or additive surface | overdraw x2 eyes, CPU sort per eye | M |
| Warp, brightmap, glow | part of the material shader | S-M |
| Animated texture | texture bind changes only | S |
| Composite or hires texture | memory; first-use decode and upload | S draw, hitch once |
| Dynamic light on the world | CPU per lit surface per eye, GPU loop per pixel | M-L |
| Shadowmap | one extra pass per frame plus a lookup per light per pixel | L, unproven on device |
| Fog | part of the main shader | S |
| Screen tint | one or two full-eye quads per eye | S |
| Special colormap | one post-process pass per eye | M |
| Texture or cube sky | a dome or box per eye | S |
| 3D skybox | a nested scene per eye | M-L |
| Portal or mirror | a nested scene per eye, per recursion | L |
| Camera texture | one more scene per frame | L |
| Canvas texture | a 2D pass when changed | S-M |
| Bloom, SSAO, FXAA (player's choice) | extra full-screen passes per eye; SSAO also adds G-buffer targets | L |
| Sector or side property change from script | a field write | S |
| `ReplaceTextures` | walks all sides and sectors | S as an event |

The scene colour buffer is 16-bit float (`gl_framebuffer.cpp:666-669`, source comment), at the eye resolution times
supersampling (§2.5). Fill rate is the first limit on the headset; overdraw (translucency, portals, big
particles) is what to budget.

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| Changing FOV or zooming the 3D view | `SetFieldOfView` compiled out, projection from OpenXR (`r_utility.cpp:185-198`; `hw_openxrdevice.cpp:229-237`) | a camera texture on a scope model or sprite |
| Seeing actors past the player's sprite cull | `gl_sprite_distance_cull` is checked before anything else (`hw_sprites.cpp:786-787`); no per-actor override; measured from the player even inside skyboxes, portals and camera views (`hw_sprites.cpp:771`) | build distant scenery from walls and flats inside the line cull; ask players to raise the slider. A 3D skybox does not get round it |
| Views longer than the player's line cull | `hw_bsp.cpp:357-372` | shorter sight lines, fog, sky; ask players to raise the slider |
| More than 17 lights of one kind on one surface (normal materials) | shader loop limit (`material_normal.fp:80-84`) | fewer, larger lights; split big surfaces in the map |
| GPU-compressed textures | fixed uncompressed upload, `GL_RGBA8` or on mobile `GL_BGRA` (`gl_hwtexture.cpp:83`, `:157-158`) | smaller textures; TEXTURES scale to keep world size |
| `warp3` | not parsed (`animations.cpp:330-334`) | `warp`, `warp2`, or a material shader; a GLDEFS `hardwareshader` can name the shipped `shaders/glsl/func_warp3.fp`, which is a complete `ProcessTexel` shader (by code reading) |
| GLDEFS `detail` | parser discards it (`gldefs.cpp:355-392`) | `materials/detailmaps/` folder |
| Creating or editing a texture's pixels at runtime | `TexMan` has no such call (`base.zs:317-325`) | canvas textures; pre-made variants and swaps |
| Per-instance animated world texture | animations are global (`animations.cpp:94-190`, the add functions; no per-surface state) | swap textures from script; sprite actors |
| Smooth (per-frame) script-driven scrolling | script offsets are per tic and the interpolation calls are not exported (`mapdata.zs:142-143`) | scroller line specials; shader `timer` |
| Stereo depth inside a 3D skybox | the skybox view replaces the eye position (`hw_portal.cpp:712`) | real geometry near the player |
| Stereo camera texture | camera views use the mono mode (`hw_vrmodes.cpp:223`) | none; it is a flat screen |
| World-anchored 2D drawing | 2D goes to the eye overlay or the HUD quad only (`gl_postprocess.cpp:130-145`) | sprites, canvas textures on world surfaces |
| Translucent surfaces that sort per pixel | no depth write, CPU sort (`hw_drawinfo.cpp:603`; `hw_drawlist.cpp:641-707`) | alpha-tested textures; dither in a shader |
| Shadows cast by actors or by sprites onto walls | line-only shadowmap (see `12_MODEL_LOOKS` §8); sprite shadow is a floor decal-like quad (`hw_sprites.cpp:941-945`) | blob shadows |
| Forcing lights, backend, lite shader, culls or post effects on | all are player cvars; no MAPINFO or lump key sets them (search of `g_mapinfo.cpp` map options, §3.8) | fallbacks; an options-menu hint (`24_CVARS`) |

---

## Not settled

1. **Device check of the double screen tint.** The code settles that each tint is drawn twice per eye
   (§10.1); it was not run. Test: `A_SetBlend("FF0000", 0.3, 70)` on a white room and compare with a desktop
   mono run, or raise `blood_fade_scalar` and compare a known pain alpha.
2. **Does the Quest driver list `GL_EXT_clip_cull_distance`?** That decides whether clip planes or the
   discard fallback are used (§2.3). Read the extension list in `questzdoom.log` after a start.
3. **`gl.flags & ~RFL_NO_CLIP_PLANES` at `gl_shader.cpp:404`** is true whenever any other flag is set, so the
   extension line is emitted even when clip planes are flagged missing. Whether any driver objects to that
   line is a device question.
4. **Do shadowmaps work on the default Quest backend?** Turn `gl_lights` and `gl_light_shadowmap` on in a
   map with a pillar and a light.
5. **Do bloom, SSAO, FXAA and `gl_multisample` above 1 work on the headset?** The code is compiled with
   mobile fixes (§2.3) but nothing here proves they run.
6. **Does the launcher's `--msaa` change edge quality at all?** Code reading says no (§2.5). Compare
   `--msaa 1` and `--msaa 4` on a high-contrast edge.
7. **Depth clamp.** `glEnable(GL_DEPTH_CLAMP)` is called on a GLES context (`gl_renderstate.cpp:615-621`).
   Whether the sky dome or near geometry clips differently on the headset is a device check.
8. **Camera texture wider than the headset FOV** (§12.5): does geometry at the edges vanish? Test with
   `fov` 120.
9. **The anamorphic sprite clip per eye** (§4.6): is a foot-level shimmer between eyes visible?
10. **What the lite shader does to a foggy, glowing map.** §9.4 and §7.4 are code reading.
11. **Fire texture cost** (§6.5): whether `firetexture` uploads every step. The size is settled (64 x 128).
12. **Which eye a screenshot captures** (§17).
13. **Sprites through portals and in 3D skyboxes** (§4.3, §2.6): the code keeps the player's real position
    for the billboard angle, the rotation frame, the sort depth and the distance culls. Check on device that
    sprites in a skybox face the wrong way or vanish as the reading says.
14. **The fuzz shaders under `#version 310 es`** (§4.8): compile check on device.
15. **The player's real defaults.** This report gives source defaults. No config file ships: the launcher
    copies only the archives, the command lines and the sound banks
    (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:271-297`). A config carried over from an
    earlier install or edited by the player can still differ; `gl_lights`, `vid_preferbackend`, `gl_lite_shader`, `gl_sprite_distance_cull`,
    `gl_line_distance_cull` and `r_actorspriteshadow` are the ones to read on a fresh install.
16. **`IsInsideVisibleAngles`** (§3.1): the body (`src/playsim/p_mobj.cpp:1075` on) was not read.

---

## Conflicts with other reports

1. **`12_MODEL_LOOKS` §6** says the source default backend is "0, full GL"
   (citing `v_video.cpp:97`, `glvideo.cpp:84-94`). The default is 0, but on the Quest that backend runs on a
   GLES 3 context with `#version 310 es` shaders and the mobile adaptations in §2.3 (`gl_shader.cpp:402-403`;
   `gl_interface.cpp:141-145`). The line range `glvideo.cpp:84-94` in report 12 is the `gl_debug`/`gl_es`
   cvar block at this tag; the backend choice is `glvideo.cpp:118-136`.
2. **`12_MODEL_LOOKS` §8** says whether the launcher turns `gl_lights` on "is not in this repo". The
   wrapper's stock command line is now readable and passes no cvar
   (`QuestZDoom:assets/commandline.txt:1`). The player's config still decides.
3. **`12_MODEL_LOOKS` does not mention `gl_sprite_distance_cull`.** Models are culled by it too, because
   the test runs before the model lookup (`hw_sprites.cpp:786-787`, model lookup at `:885`). Its cost table
   and "three player switches" fact should gain this fourth switch.
4. **`12_MODEL_LOOKS` §12** says the post-process program is compiled as `#version 310 es` "on mobile
   builds". Confirmed (`gl_shaderprogram.cpp:269-270`); the same is true of material programs
   (`gl_shader.cpp:402-403`), which report 12 does not state.
5. **`24_CVARS` "Render switches that can turn a mod's look off"** lists `gl_lights`, `vid_preferbackend`,
   `r_actorspriteshadow` and `cl_maxdecals`. A search of that report for `gl_sprite_distance_cull`,
   `gl_line_distance_cull`, `gl_lite_shader` and `fade_scalar` finds nothing. Those belong in its table
   (`hw_sprites.cpp:763`; `hw_bsp.cpp:267`; `gl_shader.cpp:55`; `v_blend.cpp:58-61`). An omission, not a
   contradiction.
6. **`_BASELINE_FACTS.md`**: nothing here contradicts it.
