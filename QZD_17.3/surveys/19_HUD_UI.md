# 19 — HUD and UI: showing information and taking menu input, and what each route looks like in the headset

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; a GZDoom 4.14.2 base plus a VR
layer). Read-only. Every unprefixed `path:line` is repo-relative at that tag. Paths prefixed
`QuestZDoom:` are in the wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3`; that repo holds
the native OpenXR layer the Quest build compiles (`mobile/Android_src.mk:557-565`).

**The question:** how does a mod show information and take menu input on a stock QZD 17.3 install, and
what does each route look like inside a Quest headset? For every 2D route this report traces where the
pixels end up: the head-relative HUD quad, the flat screen layer used for menus, or nowhere.

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works through a side door with a cost) or **WALL** (needs an engine change; the
missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour
claims say "by code reading" where the reading is the only evidence, and the checks that would settle
them on a device are in "Not settled".

**Already covered elsewhere, linked and not repeated:** psprite layers and hand-attached HUD models
(`11_HUD_MODELS`, `00_CAPABILITIES` §2, `99_OVERLOOKED` §1-§2); what `RenderOverlay` receives and what input
reaches handlers on Quest (`15_EVENTS` §5.10-§5.11); the controller key table (`21_INPUT` §9, §11.1); a mod
option in the VR menu (`24_CVARS` §15); canvas and camera textures as model skins (`12_MODEL_LOOKS` §11);
blends, `A_ZoomFactor` and full-eye tints (`17_PARTICLES_FX` §7.2-§7.4). The LANGUAGE lump is `29_LUMPS` §5;
game flow (intermission order, cutscenes, end game, which keys advance each screen) is `30_GAME_FLOW`.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Draw text and images from `RenderOverlay` / `RenderUnderlay` | EXISTS; lands on the HUD quad in play | S | §4 |
| 2 | Translucent box behind HUD text with `Screen.Dim` | EXISTS on desktop; **in VR `Dim` leaves the HUD quad** and covers part of the whole view (code reading) | S | §4.3 |
| 3 | Full-view colour flash or fade | EXISTS (`Screen.Dim` over the whole canvas) | S | §4.3 |
| 4 | Clip rectangles on the HUD quad (`SetClipRect`, `DTA_Clip*`, `DrawBar`) | Mis-clipped in VR play, by code reading; fine on the screen layer | — | §4.4 |
| 5 | ZScript status bar (`StatusBarClass`) | EXISTS; HUD quad | S | §5 |
| 6 | SBARINFO status bar | EXISTS; still parsed and run, can sit beside ZScript bars by load order | S | §5.5 |
| 7 | Replace or extend the alternate HUD | EXISTS (`althudclass`); HUD quad; the player must turn the alt HUD on | S | §6 |
| 8 | Custom HUD message objects from ZScript | BUILDABLE (`HUDMessageBase` subclass); the fade and type-on classes are ACS only | S | §7 |
| 9 | Notify lines and `Console.MidPrint` visible in the headset | EXISTS; on the HUD quad, small by default | S | §7.3 |
| 10 | Make notify and centre prints larger | BUILDABLE (`ProcessNotify`, `ProcessMidPrint` overrides in the status bar) | S | §7.3 |
| 11 | 2D crosshair in VR | **WALL**: `DrawCrosshair` returns at once in VR | — | §8 |
| 12 | Mod font (FONTDEFS, font folder, single lump) | EXISTS | S | §9 |
| 13 | ZScript-drawn canvas as a wrist panel skin | Declared API EXISTS; **the VR draw path looks broken by code reading**; confirm on device before building on it | S-M | §10 |
| 14 | Wrist panel from pre-made frames or skins (no canvas) | BUILDABLE | S | §10.4, `11_HUD_MODELS` §4.1 |
| 15 | MENUDEF option menu, list menu, image scroller | EXISTS; flat screen layer | S | §11 |
| 16 | Add rows to a stock menu, including the VR menus | EXISTS (`AddOptionMenu`, or redefine a `protected` menu to append) | S | §11.2, §11.8 |
| 17 | Fully scripted menu class | EXISTS (`GenericMenu` subclass, or `Class` in MENUDEF) | S | §11.4 |
| 18 | Open a menu from play code | BUILDABLE (`Menu.SetMenu` behind a `consoleplayer` test, or `SendInterfaceEvent`) | S | §11.5 |
| 19 | Drive menus with Quest controllers | EXISTS: sticks, A, B, X, dominant thumb rest | S | §11.6 |
| 20 | Laser pointer or mouse cursor in menus on Quest | **WALL**: nothing posts mouse events | — | §11.6 |
| 21 | Text entry on Quest | EXISTS: a 13 by 5 on-screen character grid, capitals only | S | §11.7 |
| 22 | Keyboard hotkeys, first-letter jump, typing in the console | **WALL** on Quest: no keyboard events exist | — | §11.6 |
| 23 | Custom stat screen, text screens, title, conversation | EXISTS; all on the flat screen layer | S | §12 |
| 24 | Automap in VR | EXISTS; HUD quad with its own size and distance cvars | S | §13 |
| 25 | World-anchored 2D (a label over a monster) from `Screen` | **WALL**; use actors (`15_EVENTS` §5.10) | — | §4 |
| 26 | A mod moving or resizing the HUD quad | **WALL** for the mod; the player owns `vr_hud_*` | — | §2.4 |

---

## 1. Ten facts that shape all HUD and UI work

1. **There is one 2D canvas and it has the size and shape of one eye buffer.** On Quest
   `Screen.GetWidth()` and `GetHeight()` return the per-eye render size
   (`src/posix/nosdl/glvideo.cpp:227-241`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1486-1487`).
   That is the headset's recommended eye image size times the supersampling factor, so it is roughly
   square, not 16:9. Layouts that assume a wide screen are wrong here.
2. **In play, all 2D is drawn once per eye onto one quad that moves with the head.** The quad is placed
   by `vr_hud_distance`, `vr_hud_scale`, `vr_hud_rotate`, `vr_hud_stereo`
   (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:268-316`, `:325-340`). Everything shares it:
   status bar, alt HUD, HUD messages, notify lines, render hooks, the automap.
3. **Whenever a menu is open, or the game is not in a level, the engine switches to a flat screen layer
   instead.** The test is `gamestate == GS_LEVEL && menuactive == MENU_Off` (`hw_openxrdevice.cpp:541-549`).
   The wrapper then submits one quad 4.0 m by 4.5 m, 4 m away
   (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2150-2180`).
4. **`Dim` is special in VR.** Every `Dim` call is tagged "outside 2D" when the VR mode is active
   (`src/common/2d/v_draw.cpp:1740-1742`) and is drawn in a separate pass with a plain pixel projection
   over the whole eye image, not on the HUD quad (`src/common/rendering/gl/gl_postprocess.cpp:133-143`,
   `hw_openxrdevice.cpp:342-361`). On a `Canvas` the same tag makes `Dim` draw nothing (§10.2).
5. **Clip rectangles are scissor rectangles in eye-buffer pixels.** They are not projected with the HUD
   quad (`src/common/rendering/hwrenderer/hw_draw2d.cpp:141-158`). On the HUD quad they cut the wrong
   place (§4.4).
6. **The 2D crosshair is off in VR**, unconditionally (`src/g_statusbar/shared_sbar.cpp:999-1003`).
7. **The HUD quad shrinks the canvas a lot.** At the default cvars the quad is 28 degrees wide and 33
   degrees tall (§2.5). One canvas pixel covers about a quarter of an eye-buffer pixel across and about
   0.3 of one down, so text needs a scale of 3 to 4 or more to be drawn at one buffer pixel per font pixel.
8. **Menus are driven by key events, not a pointer.** The Quest layer posts `EV_KeyDown` / `EV_KeyUp` only
   (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputCommon.cpp:34-37`, `src/common/engine/m_joy.cpp:328-345`),
   and the menu maps a fixed set of those codes to menu keys (`src/common/menu/menu.cpp:730-832`).
9. **`Screen` is not `ui`-scoped, but it only works inside a 2D frame.** The struct has no scope keyword
   (`wadsrc/static/zscript/engine/base.zs:551`); most draw calls abort the VM when no 2D frame has begun
   (`v_draw.cpp:270`). `Canvas` calls have no such test (`v_draw.cpp:278-293`).
10. **The player owns every size and placement cvar.** `vr_hud_*`, `hud_scale`, `uiscale`,
    `con_scaletext`, `screenblocks`, `hud_althud` are archived engine cvars
    (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:131-136`, `shared_sbar.cpp:93`,
    `src/common/rendering/v_video.cpp:134`, `src/console/c_notifybuffer.cpp:62`,
    `src/rendering/r_utility.cpp:421`, `src/g_statusbar/shared_hud.cpp:57`). A mod reads them; whether it
    may write them is the rule in `24_CVARS` §6. Design so the HUD reads at the defaults.

---

## 2. Where 2D pixels go on Quest

### 2.1 The frame, in order

Source reading of `D_Display` and the two renderers' `Flush`.

1. `D_Display` renders the 3D view for a level (`src/d_main.cpp:1063-1072`), then starts the 2D frame with
   `twod->Begin(screen->GetWidth(), screen->GetHeight())` (`d_main.cpp:1074`).
2. Unless `hud_toggled` is set (`d_main.cpp:1075`), it queues: the automap (`:1081-1084`), the view border
   (`:1090-1093`), then one of three status bar branches (`:1094-1117`, §5.3). Each branch calls
   `DrawBottomStuff`, the status bar's `Draw`, then `DrawTopStuff`.
   `DrawBottomStuff` runs `RenderUnderlay` and the under-HUD messages (`shared_sbar.cpp:1195-1199`).
   `DrawTopStuff` runs power-up icons, HUD messages, `RenderOverlay`, the net-game warnings and the log
   popup (`shared_sbar.cpp:1207-1239`).
3. Outside a level it queues the page, cutscene or intermission instead (`d_main.cpp:1122-1147`).
4. Then chat, the pause sign and the loading icon (`d_main.cpp:1148-1202`), then `DrawOverlays`: console
   and notify lines, the menu, fps, version string (`d_main.cpp:920-929`, called at `:1208`).
5. `End2DAndUpdate` ends the 2D frame and presents (`d_main.cpp:931-937`).

All of that goes into one command list. Nothing has been drawn yet.

### 2.2 The VR flush

`FGLRenderer::Flush` replays the list once per eye (`gl_postprocess.cpp:116-154`; the GLES backend has the
same code, `src/common/rendering/gles/gles_postprocess.cpp:112-150`). For each eye:

1. `AdjustBlend` sets a pixel projection that maps the canvas onto the whole eye image
   (`hw_openxrdevice.cpp:342-361`), and the list is replayed for commands tagged "outside 2D" only
   (`gl_postprocess.cpp:133-137`; the filter is `hw_draw2d.cpp:125-132`).
2. If the screen layer is **not** in use, `AdjustHud` swaps in the HUD-quad projection with an identity
   view matrix (`gl_postprocess.cpp:138-141`, `hw_openxrdevice.cpp:325-340`).
3. The list is replayed again for all other commands (`gl_postprocess.cpp:143`).

Then the eye images are handed to the wrapper (`gl_postprocess.cpp:150`, `hw_openxrdevice.cpp:485-495`).

Which backend runs is the player's `vid_preferbackend`: the mobile video code keeps 2 (GLES) if set and
forces anything else to 0 (GL) (`src/posix/nosdl/glvideo.cpp:120-130`). Both replay the list the same way.

### 2.3 Which of the two presentations is live

`OpenXRDeviceMode::SetUp` decides each frame (`hw_openxrdevice.cpp:541-549`):

| State | Screen layer | What the player sees |
|---|---|---|
| In a level, no menu (`gamestate == GS_LEVEL && menuactive == MENU_Off`) | off | 3D world in both eyes; all 2D on the HUD quad |
| In a level with any menu open, including the conversation menu (`menuactive` is `MENU_OnNoPause`, `src/p_conversation.cpp:435`) | on | a flat screen showing one eye's view of the level with HUD and menu drawn flat over it |
| Title, intermission, text screens, cutscenes, full console, title map (`GS_TITLELEVEL` is not `GS_LEVEL`) | on | the same flat screen |
| `cinemamode` console command toggled on (`hw_openxrdevice.cpp:776-790`) | on | the flat screen during play |

The wrapper's test is "virtual screen or cinema mode"
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:83-86`, `:107-110`). For frames outside a level
the flush calls `SetUp` itself (`gl_postprocess.cpp:125-126`).

**Screen layer on.** `AdjustHud` is skipped, so all 2D is drawn with the plain pixel projection into each
eye image. The wrapper submits eye 0's image as one quad layer, visible to both eyes
(`TBXR_Common.cpp:2150-2167`): 4.0 m wide, 4.5 m tall (`:2176`), centre 1.0 m above the stage floor, 4 m
in front of the head along the stored yaw (`:2168-2175`, `QzDoom_OpenXR.cpp:112-115`). The yaw stops
updating while the layer is on (`QzDoom_OpenXR.cpp:187-195`), so the screen stays put when the head
turns, but its position is rebuilt from the head position every frame, so it follows a player who walks.
Seen from 4 m, 4.0 m by 4.5 m is 53 degrees wide and 59 degrees tall (2·atan(2/4), 2·atan(2.25/4)).

**Screen layer off.** The two eye images are submitted as a normal projection layer
(`TBXR_Common.cpp:2121-2149`) and the 2D is whatever §2.4 put in them.

**Dead cvars on Quest.** `vr_overlayscreen`, `vr_overlayscreen_always`, `vr_overlayscreen_size`,
`vr_overlayscreen_dist`, `vr_overlayscreen_vpos` and `vr_overlayscreen_bg` are defined
(`hw_vrmodes.cpp:84-89`), but the only code that tests them is the desktop stub
`src/QzDoom/qzdoom_common.cpp:78-81`, which is not in the Android source list
(`mobile/Android_src.mk:557-565` names the wrapper's files instead), and the desktop OpenVR file. The
wrapper's own `VR_UseScreenLayer` ignores them (`QzDoom_OpenXR.cpp:107-110`). Their menu page is inside
`ifOption(OpenVR)` (`wadsrc/static/menudef.txt:2914-2917`), and `OpenVR` is only true when built with
`USE_OPENVR` (`src/common/menu/menudef.cpp:265-270`); the Quest build defines `USE_OPENXR`
(`mobile/Android_src.mk:15`). So on Quest the screen layer's size and distance are the fixed numbers above.

### 2.4 The HUD quad, by the code

`getHUDProjection` builds the matrix (`hw_openxrdevice.cpp:268-316`). Read from the pixel outward:

1. Canvas pixels become -1..+1 across the canvas, both ways (`hw_openxrdevice.cpp:308-309`). The canvas aspect is thrown
   away here: the quad's shape does not depend on the canvas size.
2. Scaled by `vr_hud_scale` (`hw_openxrdevice.cpp:301-305`), so the quad is `2 × vr_hud_scale` metres wide.
3. Pushed out by `vr_hud_distance` metres (`hw_openxrdevice.cpp:299-300`).
4. If `vr_hud_fixed_pitch`, rotated by minus the headset pitch (`hw_openxrdevice.cpp:291-294`); then
   rotated by `vr_hud_rotate` degrees about the X axis (`:289`); if `vr_hud_fixed_roll`, rotated by minus
   the headset roll (`:284-287`). These rotations are about the head, so they swing the quad around the
   viewer, they do not tilt it in place.
5. Height multiplied by the level's pixel stretch (`hw_openxrdevice.cpp:281-282`), 1.2 unless MAPINFO changes it
   (`src/gamedata/g_mapinfo.cpp:314`, `:1566`). So the quad is `2 × vr_hud_scale × 1.2` metres tall.
6. Metres become map units with `vr_vunits_per_meter` (`hw_openxrdevice.cpp:276-280`).
7. Shifted sideways per eye by `vr_ipd/2 × vr_hud_stereo`, opposite ways for the two eyes (`hw_openxrdevice.cpp:273-274`).
8. Multiplied by the eye's own projection (`hw_openxrdevice.cpp:311-313`). The view matrix is identity
   (`:335`), so the quad
   is fixed to the head.

| CVar | Source default | What it does to the quad | Player's menu row |
|---|---|---|---|
| `vr_hud_scale` | 0.25 (`hw_vrmodes.cpp:131`) | half-width in metres; half-height is 1.2 times this | `menudef.txt:2849` |
| `vr_hud_distance` | 1.0 (`hw_vrmodes.cpp:133`) | metres from the head | `menudef.txt:2854` |
| `vr_hud_rotate` | 10 (`hw_vrmodes.cpp:134`) | degrees the quad is swung about the head's X axis. By the matrix order this puts it below the line of sight; confirm the direction on device | `menudef.txt:2855` |
| `vr_hud_stereo` | 1.4 (`hw_vrmodes.cpp:132`) | per-eye shift as a multiple of half the IPD. 1.0 matches a surface at `vr_hud_distance`; larger values give the disparity of a nearer surface (distance divided by the factor, about 0.71 m at the defaults); 0 gives none. This is arithmetic on `hw_openxrdevice.cpp:273-274`, not a measurement | `menudef.txt:2853` |
| `vr_hud_fixed_pitch` | false (`hw_vrmodes.cpp:135`) | true cancels head pitch, so the quad stays at one elevation | `menudef.txt:2856` |
| `vr_hud_fixed_roll` | true (`hw_vrmodes.cpp:136`) | true cancels head roll, so the quad stays level | `menudef.txt:2857` |
| `vr_automap_*` (same six, plus `vr_automap_use_hud`) | `hw_vrmodes.cpp:139-145` | used instead while the automap is active (§13) | `menudef.txt:2864-2871` |
| `vr_ipd` | 0.064 (`hw_vrmodes.cpp:78`) | feeds the stereo shift | — |
| `vr_vunits_per_meter` | 34 (`hw_vrmodes.cpp:94`) | unit conversion only; cancels out of the apparent size | `menudef.txt:2926` |

All are `CVAR_ARCHIVE | CVAR_GLOBALCONFIG` engine cvars (`hw_vrmodes.cpp:131-145`): the player's values
persist and a mod cannot count on the defaults.

**What a mod cannot do (WALL).** Move the quad, attach it to a hand, give two elements different depths,
or draw per eye. The matrix is one per frame for the whole list (`gl_postprocess.cpp:138-143`), and the
only inputs are the cvars above. Missing piece: a per-command transform or a script hook in the flush.
Stock workaround: put the information in the world on a model or sprite (§10).

### 2.5 Size, virtual resolution and legibility, by the numbers

**Canvas size.** `Screen.GetWidth()` × `GetHeight()` is `recommendedImageRectWidth × SS` by
`recommendedImageRectHeight × SS` for one eye (`TBXR_Common.cpp:1486-1487`, returned through
`TBXR_Common.cpp:1348-1352` and `QzDoom_OpenXR.cpp:99-105` to `glvideo.cpp:227-241`). `SS` is the
`--supersampling` launch argument (`QzDoom_OpenXR.cpp:554`, `:585-588`), 1.25 if absent and capped at 1.5
(`QzDoom_OpenXR.cpp:266-274`). The stock `commandline.txt` passes none
(`QuestZDoom:assets/commandline.txt:1`); the six shipped profiles pass `--supersampling 1.0`
(for example `QuestZDoom:assets/profiles/commandline_Doom.txt:1`). The recommended size comes from the
OpenXR runtime and is not in either repo. The engine's scaled-video modes default to native
(`src/common/rendering/r_videoscale.cpp:177`, `:186`), and the frame buffer follows the client size
(`src/common/rendering/v_framebuffer.cpp:94-107`).

**HUD quad angles at the default cvars.** Half-width over distance is 0.25 / 1.0, so the quad is
2·atan(0.25) = 28 degrees wide. Half-height is 0.25 × 1.2 = 0.30, so it is 2·atan(0.30) = 33 degrees tall.

**How much the canvas is shrunk.** The quad is drawn into an eye buffer that has the same pixel count as
the canvas but covers the whole eye field of view. If the eye's half field of view has tangent *t*, the
quad covers `vr_hud_scale / (vr_hud_distance × t)` of the buffer width, and 1.2 times that of the buffer
height (the pixel stretch of §2.4 step 5). For a half field of view near 45 degrees (*t* near 1) that is
one quarter across and about 0.3 down at the defaults. So:

- one canvas pixel is about a quarter of an eye-buffer pixel across and about 0.3 of one down;
- a font pixel is one eye-buffer pixel only at a draw scale of about 3 to 4;
- an 8-pixel-tall font at scale 1 is about 2 to 3 buffer pixels tall: unreadable.

The real field-of-view tangents are supplied by the runtime per frame (`hw_openxrdevice.cpp:229-237`), so
the "quarter" is an estimate; the formula is exact.

**What the stock scalers pick.** Worked example for an **assumed** 1800 × 1980 canvas (1440 × 1584 times
1.25; the device numbers are not from source):

| Scaler | Rule | Example result |
|---|---|---|
| `CleanXfac` / `CleanYfac` (menus, `DTA_Clean*`) | `max(min(W/400, H/240), 1)`, minus 1 if 4 or more (`v_video.cpp:281-283`) | min(4, 8) = 4, then 3 |
| `CleanXfac_1` (option menus) | table on the width (`v_video.cpp:287-304`) | 2 |
| `GetUIScale` with `uiscale` 0 (HUD messages, notify, alt HUD) | `max(1, min(H/400, W/640))` (`v_draw.cpp:152-170`) | 2 |
| `GetConScale` with `uiscale` 0 (console) | `max(1, min(H/720, W/1280))` (`v_draw.cpp:173-191`) | 1 |
| Status bar and fullscreen HUD with `hud_scale` -1 (the default, `shared_sbar.cpp:93`) | `defaultScale` from the clean-factor rule for the bar's own resolution (`shared_sbar.cpp:501-512`, `src/common/statusbar/base_sbar.cpp:289-328`, `:345-346`) | 5 for a 320 × 200 bar |

With those, on the HUD quad: the fullscreen HUD's 8-pixel digits are 40 canvas pixels, about 0.7 of a
degree and about 12 buffer pixels tall; a notify line at scale 2 is 16 canvas pixels, about 0.27 of a
degree and about 5 buffer pixels tall. **Stock notify and centre-print text is at the edge of legibility
in the headset by these numbers.** The player can raise `con_scaletext` and `hud_scale`
(`menudef.txt:1424`, `:2850`); a mod should draw its own text at a scale it chooses (§4.2).

**On the screen layer** nothing is shrunk: the whole canvas is spread over 53 by 59 degrees, and
`CleanXfac` 3 text is 24 canvas pixels tall, about 0.7 of a degree. Menus read much better than HUD text.

**Aspect.** The canvas aspect (W/H) is close to 0.9 for a square-ish eye buffer. The HUD quad is 1 : 1.2
(0.83) and the screen layer is 4.0 : 4.5 (0.89), so both stretch the canvas slightly. Code that fits 4:3
content with `DTA_320x200`, `DTA_Fullscreen` or `FSMode_ScaleToFit43` gets full width and a band of unused
height, because the engine treats anything narrower than 4:3 as "taller than wide"
(`v_draw.cpp:105-108`). `Screen.GetAspectRatio()` (`base.zs:569`) tells a mod which case it is in.

**`VR_GetUIScale` is dead code.** A VR-specific scale helper exists (`v_draw.cpp:139-150`) but nothing
calls it (search: `grep -rn VR_GetUIScale src` finds only the definition).

### 2.6 `screenblocks`, `hud_toggled` and friends in VR

- `screenblocks` picks the HUD state exactly as on desktop: 10 or less is the status bar, 11 the
  fullscreen HUD, 12 nothing (`r_utility.cpp:265-293`, `d_main.cpp:1094-1117`). The default is 11
  (`r_utility.cpp:421`).
- The VR mode sets `screenblocks` to 12 while the scene is drawn and puts the player's value back after
  it (`hw_openxrdevice.cpp:541-544`, `:761-767`; called from `src/rendering/hwrenderer/hw_entrypoint.cpp:143`,
  `:211`). The 2D frame runs after that, so the status bar code sees the player's value. The one reader
  inside the scene is the weapon sprite offset (`src/rendering/hwrenderer/scene/hw_weapon.cpp:670`).
- A status bar never shrinks the 3D view in VR: the VR mode forces the scene viewport to the whole eye
  buffer (`hw_openxrdevice.cpp:391-403`). With `screenblocks` 10 the bar is simply drawn along the bottom
  of the HUD quad.
- `hud_toggled` (console command `togglehud`) switches off the whole of §2.1 step 2 and the chat, pause
  sign and icon (`d_main.cpp:369-394`, `:1075`, `:1148`). It also forces `screenblocks` 12 and
  `show_messages` off while it is on (`d_main.cpp:375-380`). Menus and the console still draw (`:920-924`).
- `hud_scale` (default -1) and `hud_althudscale` are the two HUD scale rows the VR HUD menu offers
  (`menudef.txt:2850-2851`). `hud_oldscale` is true by default (`shared_sbar.cpp:95`); with it false the
  status bar uses `hud_scalefactor` instead (`shared_sbar.cpp:434-440`, `base_sbar.cpp:357-400`).

---

## 3. The full surface

How each list was made is stated at its head so it can be re-run. Short file names in this section:
`base.zs` is `wadsrc/static/zscript/engine/base.zs`; `v_draw.cpp`, `v_drawtext.cpp`, `v_2ddrawer.cpp` are in
`src/common/2d/`; `vmnatives.cpp` is `src/common/scripting/interface/vmnatives.cpp`; `vmthunks.cpp` is
`src/scripting/vmthunks.cpp`; `statusbarcore.zs` is `wadsrc/static/zscript/engine/ui/statusbar/statusbarcore.zs`;
`statusbar.zs` is `wadsrc/static/zscript/ui/statusbar/statusbar.zs`; `shared_sbar.cpp`, `sbarinfo.cpp`,
`sbarinfo_commands.cpp`, `hudmessages.cpp` are in `src/g_statusbar/`; `menu.cpp`, `menudef.cpp` are in
`src/common/menu/`; the menu script files (`menu.zs`, `listmenu.zs`, `optionmenu.zs`, `optionmenuitems.zs`
and the rest) are in `wadsrc/static/zscript/engine/ui/menu/` unless a row names
`wadsrc/static/zscript/ui/menu/`.

### 3.1 `Screen`, `Canvas`, `Shape2D`, `Shape2DTransform`

*Made by:* reading `base.zs:496-584` and `grep -rn "DEFINE_ACTION_FUNCTION[_A-Z]*(_Screen\|FCanvas\|DShape2D" src`.

`Screen` is `struct Screen native` (`base.zs:551`); `Canvas` is `class Canvas : Object native abstract`
(`base.zs:522`). Every function exists on both unless a cell is empty.

| Function | `Screen` decl (`base.zs`) | `Screen` native | `Canvas` decl (`base.zs`) | `Canvas` native |
|---|---|---|---|---|
| `PaletteColor` | `:553` | `v_framebuffer.cpp:314` | — | — |
| `GetWidth` | `:554` | `v_framebuffer.cpp:302` | — | — |
| `GetHeight` | `:555` | `v_framebuffer.cpp:308` | — | — |
| `GetTextScreenSize` | `:556` | `intermission.cpp:87` | — | — |
| `Clear` | `:557` | `v_draw.cpp:1694` | `:524` | `v_draw.cpp:1708` |
| `Dim` | `:558` | `v_draw.cpp:1773` | `:525` | `v_draw.cpp:1788` |
| `DrawTexture` | `:560` | `v_draw.cpp:260` | `:527` | `v_draw.cpp:278` |
| `DrawShape` | `:561` | `v_draw.cpp:334` | `:528` | `v_draw.cpp:352` |
| `DrawShapeFill` | `:562` | `v_draw.cpp:369` | `:529` | `v_draw.cpp:386` |
| `DrawChar` | `:563` | `v_drawtext.cpp:221` | `:530` | `v_drawtext.cpp:238` |
| `DrawText` | `:564` | `v_drawtext.cpp:426` | `:531` | `v_drawtext.cpp:444` |
| `DrawLine` | `:565` | `v_draw.cpp:1587` | `:532` | `v_draw.cpp:1600` |
| `DrawLineFrame` | `:566` | `v_draw.cpp:1846` | `:533` | `v_draw.cpp:1859` |
| `DrawThickLine` | `:567` | `v_draw.cpp:1620` | `:534` | `v_draw.cpp:1634` |
| `VirtualToRealCoords` | `:568` | `v_draw.cpp:1525` | `:535` | `v_draw.cpp:1542` |
| `GetAspectRatio` | `:569` | `v_video.cpp:421` | — | — |
| `SetClipRect` | `:570` | `v_draw.cpp:420` | `:536` | `v_draw.cpp:431` |
| `ClearClipRect` | `:571` | `v_draw.cpp:443` | `:537` | `v_draw.cpp:450` |
| `GetClipRect` | `:572` | `v_draw.cpp:499` | `:538` | `v_draw.cpp:511` |
| `GetViewWindow` | `:573` | `vmthunks.cpp:2662` | — | — |
| `GetFullscreenRect` | `:574` | `v_draw.cpp:607` | `:539` | `v_draw.cpp:626` |
| `SetOffset` | `:575` | `v_draw.cpp:1880` | `:540` | `v_draw.cpp:1888` |
| `ClearScreen` | `:576` | `v_draw.cpp:458` | `:541` | `v_draw.cpp:465` |
| `SetScreenFade` | `:577` | `v_draw.cpp:473` | `:542` | `v_draw.cpp:481` |
| `EnableStencil` | `:579` | `v_draw.cpp:1896` | `:544` | `v_draw.cpp:1907` |
| `SetStencil` | `:580` | `v_draw.cpp:1917` | `:545` | `v_draw.cpp:1930` |
| `ClearStencil` | `:581` | `v_draw.cpp:1942` | `:546` | `v_draw.cpp:1952` |
| `SetTransform` | `:582` | `v_draw.cpp:1961` | `:547` | `v_draw.cpp:1973` |
| `ClearTransform` | `:583` | `v_draw.cpp:1984` | `:548` | `v_draw.cpp:1994` |
| `DrawFrame` | `doombase.zs:40` | `shared_sbar.cpp:205` | — | — |

Signatures (all at the `base.zs` lines above): `Clear(left, top, right, bottom, Color, palcolor = -1)`;
`Dim(Color, amount, x, y, w, h, style = STYLE_Translucent)`; `DrawTexture(TextureID, animate, x, y, tags…)`;
`DrawShape(TextureID, animate, Shape2D, tags…)`; `DrawShapeFill(Color, amount, Shape2D, tags…)`;
`DrawChar(Font, color, x, y, character, tags…)`; `DrawText(Font, color, x, y, String, tags…)`;
`DrawLine(x0, y0, x1, y1, Color, alpha = 255)`; `DrawLineFrame(Color, x0, y0, w, h, thickness = 1)`;
`DrawThickLine(x0, y0, x1, y1, thickness, Color, alpha = 255)`;
`VirtualToRealCoords(pos, size, vsize, vbottom = false, handleaspect = true)` returns two `Vector2`;
`GetFullscreenRect(vwidth, vheight, fsmode)` returns four doubles; `GetClipRect()` and `GetViewWindow()`
return four ints; `SetOffset(x, y)` returns the old offset; `SetStencil(offs, op, flags = -1)`.

**Draws that abort outside a 2D frame** (the `HasBegun2D` test): `DrawTexture` (`v_draw.cpp:270`),
`DrawShape` (`:343`), `DrawShapeFill` (`:378`), `DrawLine` (`:1583`), `DrawThickLine` (`:1616`), `Clear`
(`:1703`), `Dim` (`:1783`), `EnableStencil` (`:1901`), `SetStencil` (`:1924`), `ClearStencil` (`:1946`),
`SetTransform` (`:1966`), `ClearTransform` (`:1988`), `DrawChar` (`v_drawtext.cpp:232`), `DrawText`
(`v_drawtext.cpp:437`), `DrawFrame` (`shared_sbar.cpp:212`). The rest have no test.

| Class | Member | `base.zs` | Native (`v_2ddrawer.cpp`) |
|---|---|---|---|
| `Shape2DTransform` | `Clear()` | `:498` | `:62` |
| | `Rotate(double angle)` | `:499` | `:74` |
| | `Scale(Vector2)` | `:500` | `:87` |
| | `Translate(Vector2)` | `:501` | `:101` |
| | `From2D(m00, m01, m10, m11, vx, vy)` | `:502` | `:124` |
| `Shape2D` | `SetTransform(Shape2DTransform)` | `:514` | `:144` |
| | `Clear(int which)`, default all three `EClearWhich` bits | `:516` | `:160` |
| | `PushVertex(Vector2)` | `:517` | `:174` |
| | `PushCoord(Vector2)` | `:518` | `:189` |
| | `PushTriangle(a, b, c)` | `:519` | `:206` |
| | enum `EClearWhich`: `C_Verts` 1, `C_Coords` 2, `C_Indices` 4 | `:507-512` | — |

Related enums: `EScaleMode` (`FSMode_None` … `FSMode_ScaleToHeight`, and the predefined
`FSMode_Fit320x200`, `FSMode_Fit320x240`, `FSMode_Fit640x400`, `FSMode_Fit640x480`,
`FSMode_Fit320x200Top`) at `base.zs:369-391`; `StencilOp` (`SOP_Keep`, `SOP_Increment`, `SOP_Decrement`) at
`base.zs:483-488`; `StencilFlags` (`SF_AllOn`, `SF_ColorMaskOff`, `SF_DepthMaskOff`) at `base.zs:489-494`.
Screen-related globals: `CleanXFac`, `CleanYFac`, `CleanWidth`, `CleanHeight` and the `_1` set
(`base.zs:217-224`); `Screen.GetWidth/GetHeight`; `TexMan.GetCanvas(String)` (`base.zs:325`, native
`vmnatives.cpp:592`).

### 3.2 Every `DTA_` tag

*Made by:* reading `enum DrawTextureTags` (`base.zs:393-481`) and matching each name to its `case` in
`ParseDrawTextureTags` (`v_draw.cpp:848-1453`). Notes are the engine's own one-line comments, shortened.
A tag the parser does not know is skipped with one value read (`v_draw.cpp:927-929`).

| Tag | `base.zs` | Parser case (`v_draw.cpp`) | Note |
|---|---|---|---|
| `DTA_DestWidth` | `:397` | `:931` | width of area to draw to |
| `DTA_DestHeight` | `:398` | `:945` | height of area to draw to |
| `DTA_Alpha` | `:399` | `:1085` | alpha value for translucency |
| `DTA_FillColor` | `:400` | `:1093` | color to stencil onto the destination (RGB is the color for truecolor drawers, A is the palette index for paletted drawers) |
| `DTA_TranslationIndex` | `:401` | `:1106` | translation table to recolor the source |
| `DTA_AlphaChannel` | `:402` | `:1089` | bool: the source is an alpha channel; used with DTA_FillColor |
| `DTA_Clean` | `:403` | `:959` | bool: scale texture size and position by CleanXfac and CleanYfac |
| `DTA_320x200` | `:404` | `:990` | bool: scale texture size and position to fit on a virtual 320x200 screen |
| `DTA_Bottom320x200` | `:405` | `:1002` | bool: same as DTA_320x200 but centers virtual screen on bottom for 1280x1024 targets |
| `DTA_CleanNoMove` | `:406` | `:970` | bool: like DTA_Clean but does not reposition output position |
| `DTA_CleanNoMove_1` | `:407` | `:980` | bool: like DTA_CleanNoMove, but uses Clean[XY]fac_1 instead |
| `DTA_FlipX` | `:408` | `:1118` | bool: flip image horizontally |
| `DTA_ShadowColor` | `:409` | `:1280` | color of shadow |
| `DTA_ShadowAlpha` | `:410` | `:1276` | alpha of shadow |
| `DTA_Shadow` | `:411` | `:1284` | set shadow color and alphas to defaults |
| `DTA_VirtualWidth` | `:412` | `:1020` | pretend the canvas is this wide |
| `DTA_VirtualHeight` | `:413` | `:1030` | pretend the canvas is this tall |
| `DTA_TopOffset` | `:414` | `:1150` | override texture's top offset |
| `DTA_LeftOffset` | `:415` | `:1162` | override texture's left offset |
| `DTA_CenterOffset` | `:416` | `:1184` | bool: override texture's left and top offsets and set them for the texture's middle |
| `DTA_CenterBottomOffset` | `:417` | `:1210` | bool: override texture's left and top offsets and set them for the texture's bottom middle |
| `DTA_WindowLeft` | `:418` | `:1220` | don't draw anything left of this column (on source, not dest) |
| `DTA_WindowRight` | `:419` | `:1232` | don't draw anything at or to the right of this column (on source, not dest) |
| `DTA_ClipTop` | `:420` | `:1244` | don't draw anything above this row (on dest, not source) |
| `DTA_ClipBottom` | `:421` | `:1252` | don't draw anything at or below this row (on dest, not source) |
| `DTA_ClipLeft` | `:422` | `:1260` | don't draw anything to the left of this column (on dest, not source) |
| `DTA_ClipRight` | `:423` | `:1268` | don't draw anything at or to the right of this column (on dest, not source) |
| `DTA_Masked` | `:424` | `:1305` | true(default)=use masks from texture, false=ignore masks |
| `DTA_HUDRules` | `:425` | `:1015` | use fullscreen HUD rules to position and size textures |
| `DTA_HUDRulesC` | `:426` | no case: value is read and dropped (`:927-929`) | internal marker; set by `DTA_HUDRules` |
| `DTA_KeepRatio` | `:427` | `:1313` | doesn't adjust screen size for DTA_Virtual* if the aspect ratio is not 4:3 |
| `DTA_RenderStyle` | `:428` | `:1321` | same as render style for actors |
| `DTA_ColorOverlay` | `:429` | `:1110` | DWORD: ARGB to overlay on top of image; limited to black for software |
| `DTA_Internal1` | `:430` | `:1309` | C++ name `DTA_BilinearFilter` |
| `DTA_Internal2` | `:431` | `:1329` | C++ name `DTA_SpecialColormap` |
| `DTA_Desaturate` | `:432` | `:1333` | explicit desaturation factor (does not do anything in Legacy OpenGL) |
| `DTA_Fullscreen` | `:433` | `:1057` | Draw image fullscreen (same as DTA_VirtualWidth/Height with graphics size.) |
| `DTA_DestWidthF` | `:436` | `:938` |  |
| `DTA_DestHeightF` | `:437` | `:952` |  |
| `DTA_TopOffsetF` | `:438` | `:1156` |  |
| `DTA_LeftOffsetF` | `:439` | `:1168` |  |
| `DTA_VirtualWidthF` | `:440` | `:1025` |  |
| `DTA_VirtualHeightF` | `:441` | `:1035` |  |
| `DTA_WindowLeftF` | `:442` | `:1226` |  |
| `DTA_WindowRightF` | `:443` | `:1238` |  |
| `DTA_TextLen` | `:446` | `:1337` | stop after this many characters, even if \0 not hit |
| `DTA_CellX` | `:447` | `:1345` | horizontal size of character cell |
| `DTA_CellY` | `:448` | `:1349` | vertical size of character cell |
| `DTA_Color` | `:450` | `:1114` |  |
| `DTA_FlipY` | `:451` | `:1122` | bool: flip image vertically |
| `DTA_SrcX` | `:452` | `:1134` | specify a source rectangle (this supersedes the poorly implemented DTA_WindowLeft/Right |
| `DTA_SrcY` | `:453` | `:1138` |  |
| `DTA_SrcWidth` | `:454` | `:1142` |  |
| `DTA_SrcHeight` | `:455` | `:1146` |  |
| `DTA_LegacyRenderStyle` | `:456` | `:1325` | takes an old-style STYLE_* constant instead of an FRenderStyle |
| `DTA_Internal3` | `:457` | `:1361` | C++ name `DTA_Burn` |
| `DTA_Spacing` | `:458` | `:1357` | Strings only: Additional spacing between characters |
| `DTA_Monospace` | `:459` | `:1353` | Strings only: Use a fixed distance between characters. |
| `DTA_FullscreenEx` | `:461` | `:1071` | advanced fullscreen control. |
| `DTA_FullscreenScale` | `:462` | `:1040` | enable DTA_Fullscreen coordinate calculation for placed overlays. |
| `DTA_ScaleX` | `:464` | `:1297` |  |
| `DTA_ScaleY` | `:465` | `:1301` |  |
| `DTA_ViewportX` | `:467` | `:1365` | Defines the viewport on the screen that should be rendered to. |
| `DTA_ViewportY` | `:468` | `:1369` |  |
| `DTA_ViewportWidth` | `:469` | `:1373` |  |
| `DTA_ViewportHeight` | `:470` | `:1377` |  |
| `DTA_CenterOffsetRel` | `:471` | `:1194` | Apply texture offsets relative to center, instead of top left. This is standard alignment for Build's 2D content. |
| `DTA_TopLeft` | `:472` | `:1174` | always align to top left. Added to have a boolean condition for this alignment. |
| `DTA_Pin` | `:473` | `:1317` | Pin a non-widescreen image to the left/right edge of the screen. |
| `DTA_Rotate` | `:474` | `:1381` |  |
| `DTA_FlipOffsets` | `:475` | `:1126` | Flips offsets when using DTA_FlipX and DTA_FlipY, this cannot be automatic due to unexpected behavior with unoffsetted graphics. |
| `DTA_Indexed` | `:476` | `:1387` | Use an indexed texture combined with the given translation. |
| `DTA_CleanTop` | `:477` | `:960` | Like DTA_Clean but aligns to the top of the screen instead of the center. |
| `DTA_NoOffset` | `:478` | `:1130` | Ignore 2D drawer's offset. |
| `DTA_Localize` | `:479` | `:1341` | localize drawn string, for DrawText only |

Three script-specific points, from the parser: `DTA_Fullscreen` and `DTA_FullscreenEx` are refused for
text and need a texture (`v_draw.cpp:1057-1083`); `DTA_Rotate` is refused for text (`:1381-1385`);
`DTA_RenderStyle` takes the packed style value and `DTA_LegacyRenderStyle` takes a `STYLE_` constant
(`:1321-1327`), so scripts use the second.

### 3.3 `StatusBarCore` and `HUDFont`

*Made by:* reading `statusbarcore.zs:1-148` and `grep -rn "DEFINE_ACTION_FUNCTION[_A-Z]*(DStatusBarCore\|DHUDFont\|DEFINE_FIELD[_A-Z]*(DStatusBarCore\|DHUDFont" src`.
Both classes are `native ui` (`statusbarcore.zs:1`, `:7`).

| Member | Declared (`statusbarcore.zs`) | Native |
|---|---|---|
| `HUDFont.mFont` (field) | `:3` | `vmnatives.cpp:1310` |
| `HUDFont.Create()` | `:4` | `vmnatives.cpp:394` |
| `Alpha` (field) | `:101` | `vmnatives.cpp:1305` |
| `drawOffset` (field) | `:102` | `vmnatives.cpp:1306` |
| `drawClip` (field) | `:103` | `vmnatives.cpp:1307` |
| `fullscreenOffsets` (field) | `:104` | `vmnatives.cpp:1308` |
| `RelTop` (field) | `:105` | `vmnatives.cpp:1301` |
| `HorizontalResolution` (field) | `:106` | `vmnatives.cpp:1302` |
| `VerticalResolution` (field) | `:106` | `vmnatives.cpp:1303` |
| `CompleteBorder` (field) | `:107` | `vmnatives.cpp:1304` |
| `defaultScale` (field) | `:108` | `vmnatives.cpp:1309` |
| `FormatNumber()` | `:111` | `vmnatives.cpp:309` |
| `StatusbarToRealCoords()` | `:112` | `vmnatives.cpp:108` |
| `DrawTexture()` | `:113` | `vmnatives.cpp:129` |
| `DrawImage()` | `:114` | `vmnatives.cpp:155` |
| `DrawTextureRotated()` | `:116` | `vmnatives.cpp:205` |
| `DrawImageRotated()` | `:117` | `vmnatives.cpp:181` |
| `DrawString()` | `:119` | `vmnatives.cpp:226` |
| `TransformRect()` | `:120` | `vmnatives.cpp:255` |
| `Fill()` | `:121` | `vmnatives.cpp:277` |
| `SetClipRect()` | `:122` | `vmnatives.cpp:295` |
| `SetSize()` | `:124` | `vmnatives.cpp:327` |
| `GetHUDScale()` | `:125` | `vmnatives.cpp:344` |
| `BeginStatusBar()` | `:126` | `vmnatives.cpp:355` |
| `BeginHUD()` | `:127` | `vmnatives.cpp:371` |
| `ClearClipRect()` (script) | `:129` | — |
| `GetProtrusion()` (script, virtual) | `:143` | — |

Signatures: `HUDFont.Create(Font fnt, int spacing = 0, EMonospacing monospacing = Mono_Off, int shadowx = 0, int shadowy = 0)`;
`DrawTexture(TextureID, Vector2 pos, flags = 0, Alpha = 1, Vector2 box = (-1,-1), Vector2 scale = (1,1), style = STYLE_Translucent, Color col = 0xffffffff, translation = 0, clipwidth = -1)`
and `DrawImage` with a texture name instead; `DrawTextureRotated` / `DrawImageRotated(tex, pos, flags, angle, alpha = 1, scale, style, col, translation)`;
`DrawString(HUDFont, String, Vector2 pos, flags = 0, translation = Font.CR_UNTRANSLATED, Alpha = 1, wrapwidth = -1, linespacing = 4, Vector2 scale = (1,1), pt = 0, style = STYLE_Translucent)`;
`Fill(Color, x, y, w, h, flags = 0)`; `SetClipRect(x, y, w, h, flags = 0)`;
`SetSize(height, vwidth, vheight, hwidth = -1, hheight = -1)`;
`BeginStatusBar(forceScaled = false, resW = -1, resH = -1, rel = -1)`;
`BeginHUD(Alpha = 1, forcescaled = false, resW = -1, resH = -1)`;
`FormatNumber(number, minsize = 0, maxsize = 0, format = 0, prefix = "")` with `FNF_WHENNOTZERO` and
`FNF_FILLZEROS` (`statusbarcore.zs:94-98`).

Helper classes in the same file: `LinearValueInterpolator` (`Create`, `Reset`, `Update`, `GetValue`,
`statusbarcore.zs:157-194`) and `DynamicValueInterpolator` (`:196-239`).

`HUDFont.Create` gotcha: the native passes the `shadowy` argument for both shadow offsets
(`vmnatives.cpp:389-392`), so `shadowx` is ignored.

### 3.4 Every `DI_` flag

*Made by:* reading `enum DI_Flags` (`statusbarcore.zs:9-92`).

| Flag | Value | Line (`statusbarcore.zs`) |
|---|---|---|
| `DI_SKIPICON` | `0x1` | `:11` |
| `DI_SKIPALTICON` | `0x2` | `:12` |
| `DI_SKIPSPAWN` | `0x4` | `:13` |
| `DI_SKIPREADY` | `0x8` | `:14` |
| `DI_ALTICONFIRST` | `0x10` | `:15` |
| `DI_TRANSLATABLE` | `0x20` | `:16` |
| `DI_FORCESCALE` | `0x40` | `:17` |
| `DI_DIM` | `0x80` | `:18` |
| `DI_DRAWCURSORFIRST` | `0x100` | `:19` |
| `DI_ALWAYSSHOWCOUNT` | `0x200` | `:20` |
| `DI_DIMDEPLETED` | `0x400` | `:21` |
| `DI_DONTANIMATE` | `0x800` | `:22` |
| `DI_MIRROR` | `0x1000` | `:23` |
| `DI_ITEM_RELCENTER` | `0x2000` | `:24` |
| `DI_MIRRORY` | `0x40000000` | `:25` |
| `DI_SCREEN_AUTO` | `0` | `:27` |
| `DI_SCREEN_MANUAL_ALIGN` | `0x4000` | `:28` |
| `DI_SCREEN_TOP` | `DI_SCREEN_MANUAL_ALIGN` | `:30` |
| `DI_SCREEN_VCENTER` | `0x8000 \| DI_SCREEN_MANUAL_ALIGN` | `:31` |
| `DI_SCREEN_BOTTOM` | `0x10000 \| DI_SCREEN_MANUAL_ALIGN` | `:32` |
| `DI_SCREEN_VOFFSET` | `0x18000 \| DI_SCREEN_MANUAL_ALIGN` | `:33` |
| `DI_SCREEN_VMASK` | `0x18000 \| DI_SCREEN_MANUAL_ALIGN` | `:34` |
| `DI_SCREEN_LEFT` | `DI_SCREEN_MANUAL_ALIGN` | `:36` |
| `DI_SCREEN_HCENTER` | `0x20000 \| DI_SCREEN_MANUAL_ALIGN` | `:37` |
| `DI_SCREEN_RIGHT` | `0x40000 \| DI_SCREEN_MANUAL_ALIGN` | `:38` |
| `DI_SCREEN_HOFFSET` | `0x60000 \| DI_SCREEN_MANUAL_ALIGN` | `:39` |
| `DI_SCREEN_HMASK` | `0x60000 \| DI_SCREEN_MANUAL_ALIGN` | `:40` |
| `DI_SCREEN_LEFT_TOP` | `DI_SCREEN_TOP \| DI_SCREEN_LEFT` | `:42` |
| `DI_SCREEN_RIGHT_TOP` | `DI_SCREEN_TOP \| DI_SCREEN_RIGHT` | `:43` |
| `DI_SCREEN_LEFT_BOTTOM` | `DI_SCREEN_BOTTOM \| DI_SCREEN_LEFT` | `:44` |
| `DI_SCREEN_LEFT_CENTER` | `DI_SCREEN_VCENTER \| DI_SCREEN_LEFT` | `:45` |
| `DI_SCREEN_RIGHT_BOTTOM` | `DI_SCREEN_BOTTOM \| DI_SCREEN_RIGHT` | `:46` |
| `DI_SCREEN_RIGHT_CENTER` | `DI_SCREEN_VCENTER \| DI_SCREEN_RIGHT` | `:47` |
| `DI_SCREEN_CENTER` | `DI_SCREEN_VCENTER \| DI_SCREEN_HCENTER` | `:48` |
| `DI_SCREEN_CENTER_TOP` | `DI_SCREEN_TOP \| DI_SCREEN_HCENTER` | `:49` |
| `DI_SCREEN_CENTER_BOTTOM` | `DI_SCREEN_BOTTOM \| DI_SCREEN_HCENTER` | `:50` |
| `DI_SCREEN_OFFSETS` | `DI_SCREEN_HOFFSET \| DI_SCREEN_VOFFSET` | `:51` |
| `DI_ITEM_AUTO` | `0` | `:53` |
| `DI_ITEM_TOP` | `0x80000` | `:55` |
| `DI_ITEM_VCENTER` | `0x100000` | `:56` |
| `DI_ITEM_BOTTOM` | `0` | `:57` |
| `DI_ITEM_VOFFSET` | `0x180000` | `:58` |
| `DI_ITEM_VMASK` | `0x180000` | `:59` |
| `DI_ITEM_LEFT` | `0x200000` | `:61` |
| `DI_ITEM_HCENTER` | `0` | `:62` |
| `DI_ITEM_RIGHT` | `0x400000` | `:63` |
| `DI_ITEM_HOFFSET` | `0x600000` | `:64` |
| `DI_ITEM_HMASK` | `0x600000` | `:65` |
| `DI_ITEM_LEFT_TOP` | `DI_ITEM_TOP\|DI_ITEM_LEFT` | `:67` |
| `DI_ITEM_RIGHT_TOP` | `DI_ITEM_TOP\|DI_ITEM_RIGHT` | `:68` |
| `DI_ITEM_LEFT_CENTER` | `DI_ITEM_CENTER\|DI_ITEM_LEFT` | `:69` |
| `DI_ITEM_RIGHT_CENTER` | `DI_ITEM_CENTER\|DI_ITEM_RIGHT` | `:70` |
| `DI_ITEM_LEFT_BOTTOM` | `DI_ITEM_BOTTOM\|DI_ITEM_LEFT` | `:71` |
| `DI_ITEM_RIGHT_BOTTOM` | `DI_ITEM_BOTTOM\|DI_ITEM_RIGHT` | `:72` |
| `DI_ITEM_CENTER` | `DI_ITEM_VCENTER\|DI_ITEM_HCENTER` | `:73` |
| `DI_ITEM_CENTER_BOTTOM` | `DI_ITEM_BOTTOM\|DI_ITEM_HCENTER` | `:74` |
| `DI_ITEM_OFFSETS` | `DI_ITEM_HOFFSET\|DI_ITEM_VOFFSET` | `:75` |
| `DI_TEXT_ALIGN_LEFT` | `0` | `:77` |
| `DI_TEXT_ALIGN_RIGHT` | `0x800000` | `:78` |
| `DI_TEXT_ALIGN_CENTER` | `0x1000000` | `:79` |
| `DI_TEXT_ALIGN` | `0x1800000` | `:80` |
| `DI_ALPHAMAPPED` | `0x2000000` | `:82` |
| `DI_NOSHADOW` | `0x4000000` | `:83` |
| `DI_ALWAYSSHOWCOUNTERS` | `0x8000000` | `:84` |
| `DI_ARTIFLASH` | `0x10000000` | `:85` |
| `DI_FORCEFILL` | `0x20000000` | `:86` |
| `DI_DRAWINBOX` | `DI_TEXT_ALIGN_RIGHT` | `:89` |
| `DI_ALTERNATEONFAIL` | `DI_TEXT_ALIGN_CENTER` | `:90` |
| `FNF_WHENNOTZERO` | `0x1` | `:96` |
| `FNF_FILLZEROS` | `0x2` | `:97` |

Groups: `DI_SKIP*`, `DI_ALTICONFIRST`, `DI_DIMDEPLETED` choose an inventory icon; `DI_SCREEN_*` choose the
screen anchor in fullscreen mode; `DI_ITEM_*` choose which point of the image sits on the position;
`DI_TEXT_ALIGN_*` align strings; `DI_FORCESCALE`, `DI_FORCEFILL`, `DI_MIRROR`, `DI_MIRRORY`,
`DI_TRANSLATABLE`, `DI_ALPHAMAPPED`, `DI_DONTANIMATE`, `DI_NOSHADOW`, `DI_DIM` change how one item is
drawn; the last two rows are SBARINFO aliases.

### 3.5 `BaseStatusBar`

*Made by:* reading `statusbar.zs:105-1008` for every class-level declaration and
`grep -rn "DEFINE_ACTION_FUNCTION[_A-Z]*(DBaseStatusBar\|DEFINE_FIELD[_A-Z]*(DBaseStatusBar" src`. A dash in
the last column means the member is script code in `statusbar.zs`.

`class BaseStatusBar : StatusBarCore native` (`statusbar.zs:105`).

| Member | Declared (`statusbar.zs`) | Native |
|---|---|---|
| `Centering` (field) | `:199` | `vmthunks.cpp:2988` |
| `FixedOrigin` (field) | `:200` | `vmthunks.cpp:2989` |
| `CrosshairSize` (field) | `:201` | `vmthunks.cpp:2990` |
| `Displacement` (field) | `:202` | `vmthunks.cpp:2991` |
| `CPlayer` (field) | `:203` | `vmthunks.cpp:2992` |
| `ShowLog` (field) | `:204` | `vmthunks.cpp:2993` |
| `artiflashTick` (field) | `:205` | `vmthunks.cpp:2994` |
| `itemflashFade` (field) | `:206` | `vmthunks.cpp:2995` |
| `AttachMessage(HUDMessageBase msg, uint msgid = 0, int layer = HUDMSGLayer_Default)` *native* | `:208` | `vmthunks.cpp:2065` |
| `DetachMessage(HUDMessageBase msg)` *native* | `:209` | `vmthunks.cpp:2080` |
| `DetachMessageID(uint msgid)` *native* | `:210` | `vmthunks.cpp:2092` |
| `DetachAllMessages()` *native* | `:211` | `vmthunks.cpp:2104` |
| `UpdateScreenGeometry()` *native* | `:213` | `vmthunks.cpp:2041` |
| `Init()` *virtual* | `:215` | — |
| `Tick()` *native virtual* | `:219` | `vmthunks.cpp:2053` |
| `Draw(int state, double TicFrac)` *native virtual* | `:220` | `vmthunks.cpp:2117` |
| `ScreenSizeChanged()` *native virtual* | `:221` | `vmthunks.cpp:2146` |
| `ReceivedWeapon(Weapon weapn)` *native virtual clearscope* | `:222` | `vmthunks.cpp:2223` |
| `SetMugShotState(String state_name, bool wait_till_done=false, bool reset=false)` *native virtual clearscope* | `:223` | `vmthunks.cpp:2131` |
| `FlashItem(class<Inventory> itemtype)` *clearscope virtual* | `:225` | — |
| `AttachToPlayer(PlayerInfo player)` *virtual* | `:226` | — |
| `FlashCrosshair()` *virtual* | `:227` | — |
| `NewGame()` *virtual* | `:228` | — |
| `ShowPop(int popnum)` *virtual* | `:229` | — |
| `MustDrawLog(int state)` *virtual* | `:230` | — |
| `ProcessNotify(EPrintLevel printlevel, String outline)` *virtual* | `:233` | — |
| `FlushNotify()` *virtual* | `:234` | — |
| `ProcessMidPrint(Font fnt, String msg, bool bold)` *virtual* | `:235` | — |
| `DrawChat(String txt)` *virtual* | `:237` | — |
| `DrawPaused(int player)` *virtual* | `:239` | — |
| `GetMugshot(int accuracy, int stateflags=MugShot.STANDARD, String default_face = "…)` *native* | `:241` | `vmthunks.cpp:2236` |
| `GetTopOfStatusBar()` *native* | `:242` | `vmthunks.cpp:2158` |
| `GetInventoryIcon(Inventory item, int flags)` *native static* | `:245` | `vmthunks.cpp:2245` |
| `ValidateInvFirst(int numVisible)`  | `:256` | — |
| `GetCurrentAmmo()`  | `:345` | — |
| `GetIcon(Inventory item, int flags, bool showdepleted = true)`  | `:373` | — |
| `GetAmmoTag(bool secondary = false)`  | `:397` | — |
| `GetWeaponTag()`  | `:405` | — |
| `GetSelectedInventoryTag()`  | `:412` | — |
| `GetGlobalACSString(int index)` *native static* | `:420` | `vmthunks.cpp:2169` |
| `GetGlobalACSArrayString(int arrayno, int index)` *native static* | `:421` | `vmthunks.cpp:2183` |
| `GetGlobalACSValue(int index)` *native static* | `:422` | `vmthunks.cpp:2198` |
| `GetGlobalACSArrayValue(int arrayno, int index)` *native static* | `:423` | `vmthunks.cpp:2210` |
| `GetArmorAmount()`  | `:431` | — |
| `GetAmount(class<Inventory> item)`  | `:437` | — |
| `GetMaxAmount(class<Inventory> item)`  | `:445` | — |
| `GetArmorSavePercent()`  | `:451` | — |
| `GetAirTime()`  | `:470` | — |
| `GetSelectedInventoryAmount()`  | `:478` | — |
| `GetKeyCount()`  | `:484` | — |
| `WeaponUsesAmmo(int ValidModes)`  | `:506` | — |
| `isInventoryBarVisible()`  | `:527` | — |
| `CheckAspectRatio(double min, double max)`  | `:539` | — |
| `CheckWeaponSelected(class<Weapon> weap, bool checksister = true)`  | `:552` | — |
| `CheckDisplayName(String displayname)`  | `:568` | — |
| `CheckWeaponPiece(class<Weapon> weap, int piecenum)`  | `:580` | — |
| `GetWeaponPieceMask(class<Weapon> weap)`  | `:600` | — |
| `WeaponUsesAmmoType(class<Ammo> ammotype)`  | `:620` | — |
| `CheckHealth(int Amount, bool percentage = false)`  | `:634` | — |
| `isInvulnerable()`  | `:648` | — |
| `CheckInventory(class<Inventory> item, int amount = 1)`  | `:660` | — |
| `DrawMyPos()` *virtual* | `:674` | — |
| `DoDrawAutomapHUD(int crdefault, int highlight)` *protected native* | `:711` | `shared_sbar.cpp:643` |
| `DrawAutomapHUD(double ticFrac)` *virtual* | `:713` | — |
| `DrawPowerups()` *virtual* | `:725` | — |
| `GetTranslation()`  | `:758` | — |
| `DrawHexenArmor(int armortype, String image, Vector2 pos, int flags = 0, double alpha …)`  | `:772` | — |
| `DrawInventoryIcon(Inventory item, Vector2 pos, int flags = 0, double alpha = 1.0, Vector…)`  | `:796` | — |
| `DrawShader(int which, Vector2 pos, Vector2 size, int flags = 0, double alpha = 1.)`  | `:822` | — |
| `AdjustPosition(Vector2 position, int flags, double width, double height)`  | `:834` | — |
| `DrawGem(String chain, String gem, int displayvalue, int maxrange, Vector2 pos,…)`  | `:871` | — |
| `DrawBar(String ongfx, String offgfx, double curval, double maxval, Vector2 pos…)`  | `:891` | — |
| `DrawInventoryBar(InventoryBarState parms, Vector2 position, int numfields, int flags = …)`  | `:949` | — |

Enums and constants on the class (`statusbar.zs:107-197`): `EPop` (`POP_NoChange`, `POP_None`, `POP_Log`,
`POP_Keys`, `POP_Status`); `EMug` (face counts and offsets); `EHudState` (`HUD_StatusBar`,
`HUD_Fullscreen`, `HUD_None`, `HUD_AltHud`); `EHUDMSGLayer` (`HUDMSGLayer_OverHUD`, `HUDMSGLayer_UnderHUD`,
`HUDMSGLayer_OverMap`, `HUDMSGLayer_Default`); `IconType` (`ITYPE_PLAYERICON` … `ITYPE_SELECTEDINVENTORY`);
`HexArmorType`; `AmmoModes` (`AMMO_PRIMARY`, `AMMO_SECONDARY`, `AMMO_ANY`, `AMMO_BOTH`); `EHudDraw`;
`EShade` (`SHADER_HORZ`, `SHADER_VERT`, `SHADER_REVERSE`); `XHAIRSHRINKSIZE`, `XHAIRPICKUPSIZE`,
`POWERUPICONSIZE`.

Other classes in the file: `MugShot.StateFlags` (`STANDARD`, `XDEATHFACE`, `ANIMATEDGODMODE`,
`DISABLEGRIN`, `DISABLEOUCH`, `DISABLEPAIN`, `DISABLERAMPAGE`, `CUSTOM`, `statusbar.zs:2-16`);
`InventoryBarState` with `Create` and `CreateNoBox` (`statusbar.zs:18-96`); `HUDMessageBase` (`native ui`,
virtuals `Tick` `:100`, `ScreenSizeChanged` `:101`, `Draw(int bottom, int visibility)` `:102`; natives at
`hudmessages.cpp:71`, `:77`, `:84`).

The global `statusBar` holds the live bar; stock script uses it at `wadsrc/static/zscript/doombase.zs:44`.

### 3.6 SBARINFO

*Made by:* reading the keyword tables `SBarInfoTopLevel` (`sbarinfo.cpp:400-416`), `StatusBars`
(`sbarinfo.cpp:418-430`), `SBarInfoCommandNames` (`sbarinfo_commands.cpp:3558-3570`), and
`grep -n 'sc.Compare("' src/g_statusbar/sbarinfo*.cpp` grouped by the class each hit sits in.

**Top level** (parsed in `SBarInfo::ParseSBarInfo`, `sbarinfo.cpp:475-768`; also `#include "lump"` at
`:483-490`):

| Keyword | Case (`sbarinfo.cpp`) | Form |
|---|---|---|
| `base` | `:497-534` | `base Doom\|Heretic\|Hexen\|Strife\|None;` The first three pull in the stock `sbarinfo/<game>.txt` |
| `height` | `:535-539` | `height <int>;` |
| `interpolatehealth` | `:540-556` | `true\|false [, speed];` |
| `interpolatearmor` | `:557-573` | `true\|false [, speed];` |
| `completeborder` | `:574-585` | `true\|false;` |
| `monospacefonts` | `:586-614` | `true, "char" [, left\|center\|right];` or `false, "char";` |
| `lowerhealthcap` | `:615-626` | `true\|false;` |
| `resolution` | `:627-634` | `resolution <w>, <h>;` |
| `statusbar` | `:635-665` | `statusbar <type> [, forcescaled] [, fullscreenoffsets] [, <alpha>] { commands }` (block flags at `sbarinfo.cpp:329-352`) |
| `appendstatusbar` | `:635-665` | same, adds to an existing block; an error if the block does not exist (`:655-658`) |
| `mugshot` | `:666-696` | `mugshot "state" [, health\|health2\|healthspecial\|directional …] { frames }` (frames at `:770-795`) |
| `createpopup` | `:697-750` | `createpopup log\|keys\|status, w, h, none\|slideinbottom, n\|pushup, n\|fade, f, f;` |
| `protrusion` | `:751-765` | `protrusion <float>, <int> [, …];` |

**Status bar types** (`sbarinfo.cpp:418-430`): `none`, `fullscreen`, `normal`, `automap`, `inventory`,
`inventoryfullscreen`, `popuplog`, `popupkeys`, `popupstatus`.

**Block syntax shared by every command:** coordinates are `[-]int [+ center], [-]int [+ center]`
(`sbarinfo.cpp:149-180`); a flow-control command takes `{ … }` and an optional `else`
(`sbarinfo.cpp:210-215`, `:250-270`); the negatable ones accept `not` first (`sbarinfo.cpp:283-296`).

**Commands** (dispatch in `NextCommand`, `sbarinfo_commands.cpp:3585-3627`):

| Command | Class (`sbarinfo_commands.cpp`) | Base | `Parse` | Dispatch | Keywords the parser compares |
|---|---|---|---|---|---|
| `drawimage` | `CommandDrawImage` `:44` | `SBarInfoCommandFlowControl` | `:102` | `:3592` | `playericon`, `ammoicon1`, `ammoicon2`, `armoricon`, `weaponicon`, `sigil`, `hexenarmor`, `armor`, `shield`, `helm`, `amulet`, `translatable`, `center`, `centerbottom`, `skipicon`, `skipalticon`, `skipspawn`, `skipready`, `alticonfirst`, `forcescale`, `alternateonfail` |
| `drawnumber` | `CommandDrawNumber` `:1020` | `CommandDrawString` | `:1032` | `:3595` | `health`, `armor`, `ammo1`, `ammo2`, `ammo1capacity`, `ammo2capacity`, `score`, `ammo`, `ammocapacity`, `frags`, `kills`, `monsters`, `items`, `totalitems`, `secrets`, `totalsecrets`, `armorclass`, `savepercent`, `airtime`, `accuracy`, `stamina`, `keys`, `globalvar`, `globalarray`, `poweruptime`, `intcvar`, `fillzeros`, `whennotzero`, `dontcap`, `drawshadow`, `interpolate`, `alignment`, `right`, `left`, `center`, `prefix` |
| `drawswitchableimage` | `CommandDrawSwitchableImage` `:362` | `CommandDrawImage` | `:441` | `:3593` | `weaponslot`, `invulnerable`, `keyslot`, `armortype` |
| `drawmugshot` | `CommandDrawMugShot` `:1611` | `SBarInfoCommand` | `:1625` | `:3596` | `xdeathface`, `animatedgodmode`, `disablegrin`, `disableouch`, `disablepain`, `disablerampage`, `custom` |
| `drawselectedinventory` | `CommandDrawSelectedInventory` `:1679` | `CommandDrawImage` | `:1715` | `:3597` | `alternateonempty`, `artiflash`, `alwaysshowcounter`, `itemflash`, `center`, `centerbottom`, `drawshadow` |
| `drawinventorybar` | `CommandDrawInventoryBar` `:2067` | `SBarInfoCommand` | `:2176` | `:3599` | `Doom`, `Heretic`, `Hexen`, `HexenStrict`, `Strife`, `alwaysshow`, `drawshadow`, `noartibox`, `noarrows`, `alwaysshowcounter`, `translucent`, `vertical` |
| `drawbar` | `CommandDrawBar` `:2480` | `SBarInfoCommand` | `:2535` | `:3601` | `health`, `armor`, `ammo1`, `ammo2`, `ammo`, `frags`, `kills`, `items`, `secrets`, `airtime`, `savepercent`, `poweruptime`, `horizontal`, `vertical`, `reverse`, `interpolate` |
| `drawgem` | `CommandDrawGem` `:3101` | `SBarInfoCommand` | `:3127` | `:3602` | `wiggle`, `translatable`, `armor`, `interpolate`, `reverse` |
| `drawshader` | `CommandDrawShader` `:2007` | `SBarInfoCommand` | `:2019` | `:3598` | `vertical`, `horizontal`, `reverse` |
| `drawstring` | `CommandDrawString` `:678` | `SBarInfoCommand` | `:701` | `:3594` | `alignment`, `right`, `left`, `center`, `drawshadow`, `linebreaks`, `levelname`, `levellump`, `skillname`, `playerclass`, `playername`, `ammo1tag`, `ammo2tag`, `weapontag`, `inventorytag`, `time`, `logtext`, `globalvar`, `globalarray` |
| `drawkeybar` | `CommandDrawKeyBar` `:2345` | `SBarInfoCommand` | `:2411` | `:3600` | `vertical`, `horizontal`, `reverserows`, `reverse` |
| `gamemode` | `CommandGameMode` `:1809` | `SBarInfoCommandFlowControl` | `:1817` | `:3603` | — |
| `playerclass` | `CommandPlayerClass` `:2942` | `SBarInfoCommandFlowControl` | `:2949` | `:3609` | — |
| `playertype` | `CommandPlayerType` `:2998` | `SBarInfoCommandFlowControl` | `:3005` | `:3610` | — |
| `aspectratio` | `CommandAspectRatio` `:1919` | `SBarInfoCommandFlowControl` | `:1927` | `:3607` | `4:3`, `16:9`, `16:10`, `17:10`, `5:4` |
| `isselected` | `CommandIsSelected` `:2895` | `SBarInfoNegatableFlowControl` | inherited | `:3608` | — |
| `usesammo` | `CommandUsesAmmo` `:1870` | `SBarInfoNegatableFlowControl` | inherited | `:3604` | — |
| `usessecondaryammo` | `CommandUsesSecondaryAmmo` `:1885` | `CommandUsesAmmo` | inherited | `:3605` | — |
| `hasweaponpiece` | `CommandHasWeaponPiece` `:3051` | `SBarInfoCommandFlowControl` | `:3059` | `:3611` | — |
| `inventorybarnotvisible` | `CommandInventoryBarNotVisible` `:1902` | `SBarInfoCommandFlowControl` | inherited | `:3606` | — |
| `weaponammo` | `CommandWeaponAmmo` `:3234` | `SBarInfoNegatableFlowControl` | inherited | `:3612` | — |
| `ininventory` | `CommandInInventory` `:3317` | `SBarInfoNegatableFlowControl` | inherited | `:3613` | — |
| `alpha` | `CommandAlpha` `:3388` | `SBarInfoMainBlock` | `:3403` | `:3614` | — |
| `ifhealth` | `CommandIfHealth` `:3416` | `SBarInfoNegatableFlowControl` | inherited | `:3615` | — |
| `ifinvulnerable` | `CommandIfInvulnerable` `:3445` | `SBarInfoNegatableFlowControl` | inherited | `:3616` | — |
| `ifwaterlevel` | `CommandIfWaterLevel` `:3462` | `SBarInfoNegatableFlowControl` | inherited | `:3617` | — |
| `ifcvarint` | `CommandIfCVarInt` `:3486` | `SBarInfoNegatableFlowControl` | inherited | `:3618` | `equal` |

"Inherited" means the class parses its arguments in `ParseNegatable` (for example
`sbarinfo_commands.cpp:2904`, `:3244`, `:3327`) and the shared `Parse` handles `not` and the block.
`gamemode` takes `singleplayer`, `cooperative`, `deathmatch`, `teamgame` (`sbarinfo_commands.cpp:1861-1864`).

Groups: eleven drawing commands (`draw…`), and fifteen conditions that wrap a block (`gamemode`,
`playerclass`, `playertype`, `aspectratio`, `isselected`, `usesammo`, `usessecondaryammo`,
`hasweaponpiece`, `inventorybarnotvisible`, `weaponammo`, `ininventory`, `ifhealth`, `ifinvulnerable`,
`ifwaterlevel`, `ifcvarint`) plus `alpha`, which wraps a block in a translucency.

### 3.7 Alternate HUD

*Made by:* `grep -n "virtual" wadsrc/static/zscript/ui/statusbar/alt_hud.zs` and reading
`src/g_statusbar/shared_hud.cpp`. Short name `alt_hud.zs`.

`class AltHud ui` (`alt_hud.zs:34`). Fields: `tnt1a0`, `invgem_left`, `invgem_right`, `fragpic`,
`hudwidth`, `hudheight`, `statspace`, `HudFont`, `IndexFont`, `orderedammos` (`:36-43`).

| Virtual | Line (`alt_hud.zs`) | | Virtual | Line (`alt_hud.zs`) |
|---|---|---|---|---|
| `Init()` | `:47` | | `DrawOneWeapon(CPlayer, x, in out y, weapon)` | `:580` |
| `DrawTimeString(fnt, color, timer, x, y, trans)` | `:145` | | `DrawWeapons(CPlayer, x, y)` | `:619` |
| `DrawStatLine(x, in out y, prefix, text)` | `:159` | | `DrawInventory(CPlayer, x, y)` | `:656` |
| `DrawStatus(CPlayer, x, y)` | `:171` | | `DrawFrags(CPlayer, x, y)` | `:715` |
| `DrawHealth(CPlayer, x, y)` | `:228` | | `DrawCoordinates(CPlayer, withmapname)` | `:735` |
| `DrawArmor(barmor, harmor, x, y)` | `:254` | | `DrawTime(y)` | `:797` |
| `DrawOneKey(xo, x, y, in out c, inv)` | `:323` | | `DrawLatency(y)` | `:861` |
| `DrawKeys(CPlayer, x, y)` | `:359` | | `DrawPowerups(CPlayer, y)` | `:886` |
| `DrawAmmo(CPlayer, x, y)` | `:464` | | `DrawInGame(CPlayer)` | `:921` |
| `DrawAutomap(CPlayer)` | `:960` | | `Draw(CPlayer, w, h)` | `:1023` |

Non-virtual helpers: `DrawImageToBox` (`alt_hud.zs:84`), `DrawHudText` (`:120`), `DrawHudNumber` (`:134`).

**ALTHUDCF** (`src/gamedata/info.cpp:324-365`): a list of pairs. `Health <texture>` (`:329-334`),
`Berserk <texture>` (`:335-340`), or `<InventoryClass> <texture>` which sets that class's alt-HUD icon;
`0`, `NULL` or an empty string means no icon (`:341-363`).

CVars the stock class reads (`shared_hud.cpp:56-95`): `hud_althud`, `hud_althudscale`, `hud_showsecrets`,
`hud_showmonsters`, `hud_showitems`, `hud_showstats`, `hud_showscore`, `hud_showweapons`, `hud_showammo`,
`hud_showtime`, `hud_showtimestat`, `hud_timecolor`, `hud_showlag`, `hud_ammo_order`, `hud_ammo_red`,
`hud_ammo_yellow`, `hud_swaphealtharmor`, `hud_health_red/yellow/green`, `hud_armor_red/yellow/green`,
`hud_berserk_health`, `hud_showangles`, `hudcolor_titl/time/ltim/ttim/xyco/statnames/stats`, and
`hud_althud_forceinternal` (`shared_hud.cpp:107-111`).

### 3.8 Fonts

*Made by:* reading `struct Font` (`base.zs:586-675`), `grep -rn "DEFINE_ACTION_FUNCTION[_A-Z]*(FFont" src`,
and `grep -n 'sc.Compare' src/common/fonts/v_font.cpp src/common/fonts/font.cpp`. Short names:
`v_font.cpp` and `font.cpp` are in `src/common/fonts/`.

| Member | Declared (`base.zs`) | Native (`vmnatives.cpp` unless named) |
|---|---|---|
| `GetCharWidth(int code)` | `:658` | `:634` |
| `StringWidth(String code, bool localize = true)` | `:659` | `:677` |
| `GetMaxAscender(String code, bool localize = true)` | `:660` | `:691` |
| `CanPrint(String code, bool localize = true)` | `:661` | `:705` |
| `GetHeight()` | `:662` | `:646` |
| `GetDisplacement()` | `:663` | `:657` |
| `GetCursor()` | `:664` | `:730` |
| `static FindFontColor(Name color)` | `:666` | `:718` |
| `GetBottomAlignOffset(int code)` | `:667` | `:664` |
| `GetDisplayTopOffset(int code)` | `:668` | `:766` |
| `static FindFont(Name fontname)` | `:669` | `:622` |
| `static GetFont(Name fontname)` | `:670` | `:610` |
| `BreakLines(String text, int maxlen)` | `:671` | `v_text.cpp:257` |
| `GetGlyphHeight(int code)` | `:672` | `:742` |
| `GetDefaultKerning()` | `:673` | `:754` |
| `GetChar(int c)` | `:674` | `:782` |

`Font.EColorRange` (`base.zs:588-620`): `CR_BRICK`, `CR_TAN`, `CR_GRAY` (`CR_GREY`), `CR_GREEN`,
`CR_BROWN`, `CR_GOLD`, `CR_RED`, `CR_BLUE`, `CR_ORANGE`, `CR_WHITE`, `CR_YELLOW`, `CR_UNTRANSLATED`,
`CR_BLACK`, `CR_LIGHTBLUE`, `CR_CREAM`, `CR_OLIVE`, `CR_DARKGREEN`, `CR_DARKRED`, `CR_DARKBROWN`,
`CR_PURPLE`, `CR_DARKGRAY`, `CR_CYAN`, `CR_ICE`, `CR_FIRE`, `CR_SAPPHIRE`, `CR_TEAL`, `NUM_TEXT_COLORS`;
`CR_UNDEFINED` and `CR_NATIVEPAL` are -1.

Colour escape constants (`base.zs:622-654`): `Font.TEXTCOLOR_BRICK` (`"\034A"`) through
`TEXTCOLOR_TEAL` (`"\034Z"`) in the same order as the enum, plus `TEXTCOLOR_NORMAL` (`"\034-"`),
`TEXTCOLOR_BOLD` (`"\034+"`), `TEXTCOLOR_CHAT` (`"\034*"`), `TEXTCOLOR_TEAMCHAT` (`"\034!"`).

Global fonts (`base.zs:206-216`): `smallfont`, `smallfont2`, `bigfont`, `confont`, `NewConsoleFont`,
`NewSmallFont`, `AlternativeSmallFont`, `AlternativeBigFont`, `OriginalSmallFont`, `OriginalBigFont`,
`intermissionfont`. Also `generic_ui` (`base.zs:231`) and `NotifyFontScale` (`base.zs:235`).

`BrokenLines` (`base.zs:842-847`): `Count()` (native `src/common/fonts/v_text.cpp:236`),
`StringWidth(int line)` (`v_text.cpp:242`), `StringAt(int line)` (`v_text.cpp:249`).
`StringTable.Localize(String val, bool prefixed = true)` (`base.zs:851`, native
`src/common/scripting/interface/stringformat.cpp:290`).

**FONTDEFS keywords** (`V_InitCustomFonts`, `v_font.cpp:170-346`). A definition is `Name { … }`.

| Keyword | Case (`v_font.cpp`) | Kind | Meaning (lines in `v_font.cpp`) |
|---|---|---|---|
| `TEMPLATE <printf pattern>` | `:209-215` | template font | lump name pattern such as `RSFN%03d` |
| `BASE <n>` | `:216-222` | template | number the pattern starts counting from (default 33, `:199`) |
| `FIRST <n>` | `:223-229` | template | first character code (default 33, `:200`) |
| `COUNT <n>` | `:230-236` | template | number of characters (default 223, `:201`) |
| `CURSOR <char>` | `:237-241` | both | cursor character, default `_` (`:185`) |
| `SPACEWIDTH <n>` | `:242-246` | both | width of a space |
| `DONTTRANSLATE` | `:247-250` | both | no colour translation at all |
| `NOTRANSLATION <n> …` | `:251-260` | list font | palette indices kept out of translations |
| `KERNING <n>` | `:261-265` | both | extra spacing between glyphs |
| `ignoreoffsets` | `:266-269` | both | clear the patches' offsets |
| `minluminosity <n>`, `maxluminosity <n>` | `:270-279` | list font | translation range (applied at `:333-334`) |
| `<char> <texture>` | `:280-299` | list font | one glyph; write `-{` and `-}` for the brace characters (`:284-285`) |

Template keywords and glyph-list keywords cannot be mixed in one font (`v_font.cpp:344-345`).

**`font.inf` keywords** for a font folder (`font.cpp:104-189`): `Kerning` (`:119`), `Altfont` (`:124`),
`Scale` (`:129`), `SpaceWidth` (`:139`), `FontHeight` (`:144`), `CellSize` (`:149`), `minluminosity`
(`:157`), `maxluminosity` (`:162`), `Translationtype console|standard` (`:167-176`), `lowercaselatinonly`
(`:183`).

**TEXTCOLO** is read in `V_InitFontColors` (`v_font.cpp:356`, lump loop at `:378`); a colour block has one
or more names, then `{ … }` with optional `Console:` and `Flat:` sections (`v_font.cpp:390-420`).

### 3.9 HUD messages, console, notify

| Thing | Where |
|---|---|
| `Console.Printf(fmt, …)`, `PrintfEx(printlevel, fmt, …)`, `DebugPrintf(level, fmt, …)`, `HideConsole()` | `base.zs:679-682`; natives `vmnatives.cpp:1196`, `:1206`, `:1218`, `:1190` |
| `Console.MidPrint(Font, String, bool bold = false)` | `doombase.zs:50`; native `vmthunks.cpp:2672-2682` |
| `Actor.A_Print`, `A_PrintBold`, `A_Log`, `A_LogInt`, `A_LogFloat` | `wadsrc/static/zscript/actors/actor.zs:1214-1218`; natives start at `src/playsim/p_actionfunctions.cpp:1327`, `:1362`, `:1393` |
| `BaseStatusBar.AttachMessage`, `DetachMessage`, `DetachMessageID`, `DetachAllMessages` | `statusbar.zs:208-211` |
| ACS `HudMessage` family | built at `src/playsim/p_acs.cpp:8815-8843`; flags `HUDMSG_LOG`, `HUDMSG_COLORSTRING`, `HUDMSG_ADDBLEND`, `HUDMSG_ALPHA`, `HUDMSG_NOWRAP`, layer and visibility fields at `p_acs.cpp:550-563` |
| CVars | `con_notifytime` 3, `con_centernotify` false, `con_pulsetext` false (`src/console/c_notifybuffer.cpp:58-60`); `con_scaletext` 0 (`:62`); `con_notifylines` 4 (`:69`); `con_midtime` 3 (`hudmessages.cpp:880`); `con_scale` 0, `con_alpha` 0.75 (`src/common/console/c_console.cpp:131`, `:136`); `show_messages` (`src/console/c_cmds.cpp:82`) |

### 3.10 MENUDEF

*Made by:* `grep -n 'sc.Compare("' src/common/menu/menudef.cpp` grouped by function, and for the item
keywords `grep -rn "^class \(OptionMenuItem\|ListMenuItem\|ImageScrollerPage\)" wadsrc/static/zscript`
with each class's `Init` line. The parser reads every `MENUDEF` lump in load order
(`menudef.cpp:1555-1618`).

**Block types** (`M_ParseMenuDefs`, `menudef.cpp:1542-1623`):

| Block | Case (`menudef.cpp`) | Parser (`menudef.cpp`) | Notes (lines in `menudef.cpp`) |
|---|---|---|---|
| `ListMenu "Name" { }` | `:1563-1566` | `:769-811` | replaces a same-named menu of the same kind (`:715-761`) |
| `DefaultListMenu { }` | `:1567-1575` | body parser | settings only; adding items is a fatal error (`:1571-1574`) |
| `AddListMenu "Name" [BEFORE\|AFTER "action"] { }` | `:1576-1579` | `:860-871`, `:820-852` | the menu must exist (`:865-869`) |
| `OptionValue "Name" { <float>, "text" … }` | `:1580-1583` | `:879-900` | a same-named list is replaced (`:894-899`) |
| `OptionString "Name" { "value", "text" … }` | `:1584-1587` | `:909-931` | |
| `OptionMenuSettings { }` | `:1588-1591` | `:940-981` | `Linespacing` and `LabelOffset` are read and ignored (`:966-975`) |
| `OptionMenu "Name" [protected] { }` | `:1592-1595` | `:1238-1259` | `protected` at `:1255` |
| `AddOptionMenu "Name" [BEFORE\|AFTER "action"] { }` | `:1596-1599` | `:1268-1279` | the menu must exist (`:1273-1277`) |
| `DefaultOptionMenu { }` | `:1600-1607` | body parser | settings only (`:1603-1606`) |
| `ImageScroller "Name" { }` | `:1608-1611` | `:1512` onward | |

Anything else at top level is a script error (`menudef.cpp:1612-1615`). `-nocustommenu` stops after the
first lump (`:1617`).

**Conditionals.** `ifgame(g1, g2…) { }`, `ifnotgame(…) { }`, `ifoption(o1…) { }`, `ifnotoption(…) { }` and
a following `else { }`. Game test at `menudef.cpp:192-209`. Option names tested by the engine
(`menudef.cpp:217-286`): `Windows`, `unix`, `Mac`, `OpenAL`, `MMX`, `SWRender`, `VulkanRender`, `OpenVR`,
`OpenXR`, plus whatever the game callback accepts (`:224`). On the Quest build `OpenXR` is true and
`OpenVR`, `SWRender` are false (`mobile/Android_src.mk:15` defines `USE_OPENXR` and `NO_SWRENDERER`).

| Body keyword | `ListMenu` (`menudef.cpp`) | `OptionMenu` (`menudef.cpp`) | `ImageScroller` (`menudef.cpp`) |
|---|---|---|---|
| `else` | `:300` | `:995` | `:1294` |
| `ifgame` / `ifnotgame` | `:304`, `:312` | `:999`, `:1007` | `:1298`, `:1306` |
| `ifoption` | `:320` | `:1015` | `:1314` |
| `ifnotoption` | — | `:1023` | — |
| `Class <MenuClass>` | `:328` | `:1031` | `:1322` |
| `Title "text"` or `Caption "text"` | — | `:1041-1045` | — |
| `Selector`, `Linespacing`, `Position`, `Centermenu`, `Selecteditem`, `MouseWindow`, `Font`, `NetgameMessage`, `size`, `ForceList`, `CenterText` | `:339`, `:350`, `:355`, `:363`, `:367`, `:387`, `:395`, `:416`, `:421`, `:448`, `:452` | — | — |
| `Position`, `DefaultSelection`, `ScrollTop`, `Indent` | — | `:1046`, `:1051`, `:1056`, `:1061` | — |
| `AnimatedTransition`, `Animated`, `DontDim`, `DontBlur` | `:371`, `:375`, `:379`, `:383` | `:1066`, `:1070`, `:1074`, `:1078` | `:1332`, `:1336`, `:1340`, `:1344` |
| `textBackground`, `textBackgroundBrightness`, `textScale`, `textFont` | — | — | `:1348`, `:1353`, `:1359`, `:1364` |
| any other word | item class `ListMenuItem<word>` (`:456-466`) | item class `OptionMenuItem<word>` (`:1082-1088`) | item class `ImageScrollerPage<word>` (`:1373-1376`) |

**How an item keyword works.** The parser prefixes the word, finds the ZScript class, and calls its
`Init`, filling arguments from the comma-separated list by declared type: `String`, `Name`, `Color`,
`Font`, `TextureID`, integers and bools (a font colour name is accepted where an int is expected), floats
and `CVar` (`menudef.cpp:1107-1185`; the list-menu copy is `:496-585`). A class whose `Init` is `protected`
or `private` is skipped (`:1091`, `:480`), and any other argument type is a script error (`:1182-1185`).
So **a mod adds its own item keyword by declaring `class OptionMenuItemRSThing : OptionMenuItem` with a
public `Init`**; no registration step exists.

**Option menu items** (every `OptionMenuItem*` class in `wadsrc/static/zscript`):

| MENUDEF keyword | Class | Declared | `Init` | Arguments after the hidden descriptor |
|---|---|---|---|---|
| `PlayerNameField` | `OptionMenuItemPlayerNameField` : `OptionMenuItemTextField` | `newplayermenu.zs:42` | `:44` | `String label` |
| `PlayerTeamItem` | `OptionMenuItemPlayerTeamItem` : `OptionMenuItemOptionBase` | `newplayermenu.zs:78` | `:80` | `String label, Name values` |
| `PlayerColorItem` | `OptionMenuItemPlayerColorItem` : `OptionMenuItemOptionBase` | `newplayermenu.zs:123` | `:125` | `String label, Name values` |
| `PlayerColorSlider` | `OptionMenuItemPlayerColorSlider` : `OptionMenuSliderBase` | `newplayermenu.zs:171` | `:175` | `String label, int channel` |
| `PlayerClassItem` | `OptionMenuItemPlayerClassItem` : `OptionMenuItemOptionBase` | `newplayermenu.zs:227` | `:229` | `String label, Name values` |
| `PlayerSkinItem` | `OptionMenuItemPlayerSkinItem` : `OptionMenuItemOptionBase` | `newplayermenu.zs:280` | `:282` | `String label, Name values` |
| `PlayerGenderItem` | `OptionMenuItemPlayerGenderItem` : `OptionMenuItemOptionBase` | `newplayermenu.zs:332` | `:334` | `String label, Name values` |
| `AutoaimSlider` | `OptionMenuItemAutoaimSlider` : `OptionMenuSliderBase` | `newplayermenu.zs:358` | `:360` | `String label` |
| `PlayerSwitchOnPickupItem` | `OptionMenuItemPlayerSwitchOnPickupItem` : `OptionMenuItemOptionBase` | `newplayermenu.zs:383` | `:385` | `String label, Name values` |
| `ScreenResolution` | `OptionMenuItemScreenResolution` : `OptionMenuItem` | `doommenus.zs:34` | `:48` | `String command` |
| `Submenu` | `OptionMenuItemSubmenu` : `OptionMenuItem` | `optionmenuitems.zs:111` | `:116` | `String label, Name command, int param = 0, bool centered = false, int cr = -1` |
| `StaticPatch` | `OptionMenuItemStaticPatch` : `OptionMenuItem` | `optionmenuitems.zs:144` | `:148` | `int x, int y, TextureID patch, bool centered = false` |
| `LabeledSubmenu` | `OptionMenuItemLabeledSubmenu` : `OptionMenuItemSubmenu` | `optionmenuitems.zs:191` | `:194` | `String label, CVar labelcvar, Name command, int param = 0` |
| `Command` | `OptionMenuItemCommand` : `OptionMenuItemSubmenu` | `optionmenuitems.zs:218` | `:224` | `String label, Name command, bool centered = false, bool closeonselect = false` |
| `SafeCommand` | `OptionMenuItemSafeCommand` : `OptionMenuItemCommand` | `optionmenuitems.zs:265` | `:270` | `String label, Name command, String prompt = ""` |
| (`OptionBase`: not usable, `Init` is protected) | `OptionMenuItemOptionBase` : `OptionMenuItem` | `optionmenuitems.zs:306` | `:314` | `String label, Name command, Name values, CVar graycheck, int center, int graycheckVal = 0` |
| `Option` | `OptionMenuItemOption` : `OptionMenuItemOptionBase` | `optionmenuitems.zs:406` | `:412` | `String label, Name command, Name values, CVar graycheck = null, int center = 0, int graycheckVal = 0` |
| (`ControlBase`: not usable, `Init` is protected) | `OptionMenuItemControlBase` : `OptionMenuItem` | `optionmenuitems.zs:536` | `:542` | `String label, Name command, KeyBindings bindings` |
| `Control` | `OptionMenuItemControl` : `OptionMenuItemControlBase` | `optionmenuitems.zs:609` | `:611` | `String label, Name command` |
| `MapControl` | `OptionMenuItemMapControl` : `OptionMenuItemControlBase` | `optionmenuitems.zs:618` | `:620` | `String label, Name command` |
| `DoubleControl` | `OptionMenuItemDoubleControl` : `OptionMenuItemControlBase` | `optionmenuitems.zs:627` | `:629` | `String label, Name command` |
| `StaticText` | `OptionMenuItemStaticText` : `OptionMenuItem` | `optionmenuitems.zs:642` | `:647` | `String label, int cr = -1, bool center = true` |
| `StaticTextSwitchable` | `OptionMenuItemStaticTextSwitchable` : `OptionMenuItem` | `optionmenuitems.zs:682` | `:689` | `String label, String label2, Name command, int cr = -1` |
| `Slider` | `OptionMenuItemSlider` : `OptionMenuSliderBase` | `optionmenuitems.zs:911` | `:915` | `String label, Name command, double min, double max, double step, int showval = 1, CVar graycheck = NULL, int graycheckVal = 0` |
| `ColorPicker` | `OptionMenuItemColorPicker` : `OptionMenuItem` | `optionmenuitems.zs:949` | `:955` | `String label, Name command, CVar graycheck = null, int graycheckVal = 0` |
| `TextField` | `OptionMenuItemTextField` : `OptionMenuFieldBase` | `optionmenuitems.zs:1093` | `:1097` | `String label, Name command, CVar graycheck = null, int graycheckVal = 0` |
| `NumberField` | `OptionMenuItemNumberField` : `OptionMenuFieldBase` | `optionmenuitems.zs:1167` | `:1169` | `String label, Name command, float minimum = 0, float maximum = 100, float step = 1, CVar graycheck = null, int graycheckVal = 0` |
| `CommandInput` | `OptionMenuItemCommandInput` : `OptionMenuItemTextField` | `optionmenuitems.zs:1216` | `:1218` | `String label` |
| `ScaleSlider` | `OptionMenuItemScaleSlider` : `OptionMenuItemSlider` | `optionmenuitems.zs:1268` | `:1274` | `String label, Name command, double min, double max, double step, String zero, String negone = "", CVar graycheck = null, int graycheckVal = 0` |
| `FlagOption` | `OptionMenuItemFlagOption` : `OptionMenuItemOption` | `optionmenuitems.zs:1338` | `:1342` | `String label, Name command, Name values, int bitShift, CVar greycheck = null, int center = 0, int graycheckVal = 0` |
| (`JoyMap`: not usable, argument type the parser cannot fill) | `OptionMenuItemJoyMap` : `OptionMenuItemOptionBase` | `joystickmenu.zs:137` | `:142` | `String label, int axis, Name values, int center, JoystickConfig joy` |
| (`Inverter`: not usable, argument type the parser cannot fill) | `OptionMenuItemInverter` : `OptionMenuItemOptionBase` | `joystickmenu.zs:190` | `:195` | `String label, int axis, int center, JoystickConfig joy` |
| (`JoyConfigMenu`: not usable, argument type the parser cannot fill) | `OptionMenuItemJoyConfigMenu` : `OptionMenuItemSubmenu` | `joystickmenu.zs:269` | `:273` | `String label, JoystickConfig joy` |
| `ReverbSaveSelect` | `OptionMenuItemReverbSaveSelect` : `OptionMenuItemOptionBase` | `reverbedit.zs:91` | `:95` | `String label, int index, Name values` |
| `ReverbSelect` | `OptionMenuItemReverbSelect` : `OptionMenuItemSubMenu` | `reverbedit.zs:121` | `:123` | `String label, Name command` |
| `ReverbOption` | `OptionMenuItemReverbOption` : `OptionMenuItemOptionBase` | `reverbedit.zs:147` | `:151` | `String label, int valindex, Name values` |
| `SliderReverbEditOption` | `OptionMenuItemSliderReverbEditOption` : `OptionMenuSliderBase` | `reverbedit.zs:180` | `:186` | `String label, double min, double max, double step, int showval, int valindex` |

The base class `OptionMenuItem` is
at `optionmenuitems.zs:35` with a protected `Init` at `:42`. `OptionMenuSliderBase` (`optionmenuitems.zs:751`)
and `OptionMenuFieldBase` (`:1030`) are bases without the item prefix, so they are not keywords.

**List menu items:**

| MENUDEF keyword | Class | Declared | `Init` | Arguments after the hidden descriptor |
|---|---|---|---|---|
| `PlayerDisplay` | `ListMenuItemPlayerDisplay` : `ListMenuItem` | `playerdisplay.zs:41` | `:73` | `int x, int y, Color c1, Color c2, bool np = false, Name command = 'None' ` |
| `PlayerNameBox` | `ListMenuItemPlayerNameBox` : `ListMenuItemSelectable` | `playercontrols.zs:42` | `:57` | `String text, int frameofs, Name command` |
| `ValueText` | `ListMenuItemValueText` : `ListMenuItemSelectable` | `playercontrols.zs:216` | `:231` | `String text, Name command, Name values = 'None'` |
| `Slider` | `ListMenuItemSlider` : `ListMenuItemSelectable` | `playercontrols.zs:358` | `:374` | `String text, Name command, int min, int max, int step` |
| `StaticPatch` | `ListMenuItemStaticPatch` : `ListMenuItem` | `listmenuitems.zs:94` | `:102` | `double x, double y, TextureID patch, bool centered = false, String substitute = ""` |
| `StaticPatchCentered` | `ListMenuItemStaticPatchCentered` : `ListMenuItemStaticPatch` | `listmenuitems.zs:137` | `:139` | `double x, double y, TextureID patch` |
| `StaticText` | `ListMenuItemStaticText` : `ListMenuItem` | `listmenuitems.zs:151` | `:158` | `double x, double y, String text, int color = -1` |
| `StaticTextCentered` | `ListMenuItemStaticTextCentered` : `ListMenuItemStaticText` | `listmenuitems.zs:191` | `:193` | `double x, double y, String text, int color = -1` |
| (`Selectable`: not usable, `Init` is protected) | `ListMenuItemSelectable` : `ListMenuItem` | `listmenuitems.zs:206` | `:212` | `double x, double y, int height, Name childmenu, int param = -1` |
| `TextItem` | `ListMenuItemTextItem` : `ListMenuItemSelectable` | `listmenuitems.zs:266` | `:273` | `String text, String hotkey, Name child, int param = 0` |
| `PatchItem` | `ListMenuItemPatchItem` : `ListMenuItemSelectable` | `listmenuitems.zs:318` | `:322` | `TextureID patch, String hotkey, Name child, int param = 0` |
| `CaptionItem` | `ListMenuItemCaptionItem` : `ListMenuItem` | `listmenuitems.zs:354` | `:359` | `String text, String fnt = "BigFont"` |

**Image scroller pages:**

| MENUDEF keyword | Class | Declared | `Init` | Arguments after the hidden descriptor |
|---|---|---|---|---|
| `ImageItem` | `ImageScrollerPageImageItem` : `ImageScrollerPage` | `imagescroller.zs:76` | `:80` | `String patch` |
| `TextItem` | `ImageScrollerPageTextItem` : `ImageScrollerPage` | `imagescroller.zs:98` | `:106` | `String txt, int y = -1` |

### 3.11 The ZScript menu classes

*Made by:* listing every class-level declaration in `menu.zs`, `menuitembase.zs`, `listmenu.zs`,
`optionmenu.zs`, `messagebox.zs`, `textentermenu.zs`, `imagescroller.zs`, `custommessagebox.zs` and
`grep -rn "DEFINE_ACTION_FUNCTION[_A-Z]*(DMenu" src`.

**`Menu`** (`class Menu : Object native ui`, `menu.zs:96`):

| Member | `menu.zs` | Native / note |
|---|---|---|
| enum `EMenuKey`: `MKEY_Up`, `MKEY_Down`, `MKEY_Left`, `MKEY_Right`, `MKEY_PageUp`, `MKEY_PageDown`, `MKEY_Enter`, `MKEY_Back`, `MKEY_Clear`, `NUM_MKEYS`, `MKEY_Input`, `MKEY_Abort`, `MKEY_MBYes`, `MKEY_MBNo` | `:98-117` | |
| enum `EMenuMouse`: `MOUSE_Click`, `MOUSE_Move`, `MOUSE_Release` | `:119-124` | |
| enum `EMenuState`: `Off`, `On`, `WaitKey`, `OnNoPause` | `:126-132` | values of the global `menuactive` (`base.zs:225`) |
| fields `mParentMenu`, `mMouseCapture`, `mBackbuttonSelected`, `DontDim`, `DontBlur`, `AnimatedTransition`, `Animated` | `:134-140` | |
| `static int MenuTime()` | `:142` | `menu.cpp:90` |
| `static Menu GetCurrentMenu()` | `:143` | `menu.cpp:80` |
| `static clearscope void SetMenu(Name mnu, int param = 0)` | `:144` | `menu.cpp:601-608` |
| `static void StartMessage(String msg, int mode = 0, Name command = 'none')` | `:145` | `src/common/menu/messagebox.cpp:99` |
| `static void SetMouseCapture(bool on)` | `:146` | `menu.cpp:341` |
| `void Close()` | `:147` | `menu.cpp:382` |
| `void ActivateMenu()` | `:148` | `menu.cpp:502` |
| `void Init(Menu parent)` | `:156` | not virtual on `Menu` |
| `virtual bool MenuEvent(int mkey, bool fromcontroller)` | `:173` | default: `MKEY_Back` closes (`:177-184`) |
| `virtual bool OnUIEvent(UIEvent ev)` | `:226` | GUI events: mouse and keyboard only |
| `virtual bool OnInputEvent(InputEvent ev)` | `:265` | raw key events the table did not translate |
| `virtual void Drawer()` | `:276` | |
| `void SetCapture(bool on)` | `:306` | |
| `virtual bool TranslateKeyboardEvents()` | `:321` | default true |
| `virtual void SetFocus(MenuItemBase)`, `CheckFocus`, `ReleaseFocus`, `ResetColor` | `:322-325` | |
| `virtual bool MouseEvent(int type, int mx, int my)` | `:326` | |
| `virtual void Ticker()` | `:327` | |
| `virtual void OnReturn()` | `:328` | called when a child menu closes (`menu.cpp:355-362`) |
| `static void MenuSound(Name)`, `OptionFont()`, `OptionHeight()`, `OptionWidth(String, localize)`, `DrawOptionText(x, y, color, text, grayed, localize)`, deprecated `DrawConText` | `:336-366` | |

**Other classes:**

| Class | Declared | Fields and methods a mod uses or overrides |
|---|---|---|
| `MenuDescriptor` (native) | `menu.zs:371` | `mMenuName`, `mNetgameMessage`, `mClass` (`:373-375`); `static GetDescriptor(Name)` (`:377`, native `menu.cpp:132`) |
| `GenericMenu : Menu` | `menu.zs:381` | `virtual void Init(Menu parent)` (`:383`). The base for menus opened by class name |
| `MenuItemBase` (native) | `menuitembase.zs:7` | fields `mXpos`, `mYpos`, `mAction`, `mEnabled` (`:9-11`); virtuals `CheckCoordinate`, `Ticker`, `Drawer(bool selected)`, `Selectable`, `Activate`, `GetAction`, `SetString`, `GetString`, `SetValue`, `GetValue`, `Enable`, `MenuEvent`, `MouseEvent`, `CheckHotkey`, `GetWidth`, `GetIndent`, `Draw(desc, y, indent, selected)` (`:21-37`), `OnMenuCreated` (`:44`) |
| `ListMenuDescriptor` (native) | `listmenu.zs:37` | `mItems`, `mSelectedItem`, `mSelectOfsX/Y`, `mSelector`, `mDisplayTop`, `mXpos`, `mYpos`, `mWLeft`, `mWRight`, `mLinespacing`, `mAutoselect`, `mFont`, `mFontColor`, `mFontColor2`, `mCenter`, `mCenterText`, `mAnimatedTransition`, `mAnimated`, `mDontBlur`, `mDontDim`, `mVirtWidth`, `mVirtHeight` (`:44-63`); `Reset()` (`:65`), `DisplayWidth()`, `DisplayHeight()` |
| `ListMenu : Menu` | `listmenu.zs:84` | `mDesc`, `mFocusControl`; `virtual Init(Menu parent = NULL, ListMenuDescriptor desc = NULL)` (`:89`); `GetItem(Name)` (`:135`); overrides `OnUIEvent` (`:152`), `MenuEvent` (`:188`), `MouseEvent` (`:235`), `Ticker` (`:293`), `Drawer` (`:308`), focus calls (`:328-336`); `ChangeLineSpacing` (`:347`) |
| `OptionMenuDescriptor` (native) | `optionmenu.zs:47` | `mItems`, `mTitle`, `mSelectedItem`, `mDrawTop`, `mScrollTop`, `mScrollPos`, `mIndent`, `mPosition`, `mDontDim`, `mDontBlur`, `mAnimatedTransition`, `mAnimated`, `mFont` (`:49-61`); `Reset()`, `CalcIndent()` |
| `OptionMenu : Menu` | `optionmenu.zs:93` | `mDesc`, `CanScrollUp`, `CanScrollDown`, `VisBottom`, `mFocusControl`; `virtual Init(Menu parent, OptionMenuDescriptor desc)` (`:107`); `GetItem` (`:149`); `FirstSelectable` (`:166`); overrides `OnUIEvent` (`:185`), `MenuEvent` (`:243`), `MouseEvent` (`:396`), `Ticker` (`:433`), `Drawer` (`:480`); `virtual GetIndent` (`:448`), `virtual DrawCaption` (`:460`) |
| `MessageBoxMenu : Menu` | `messagebox.zs:35` | `virtual Init(parent, message, messagemode, playsound, cmd, native_handler)` (`:60`); `virtual HandleResult(bool res)` (`:164`); overrides `Drawer` (`:110`), `OnUIEvent` (`:203`), `OnInputEvent` (`:234`), `MenuEvent` (`:250`), `MouseEvent` (`:287`) |
| `CustomMessageBoxMenuBase : Menu` (abstract) | `custommessagebox.zs:35` | `virtual Init(parent, message, playsound)` (`:57`) and the same overrides (`:104`, `:167`, `:191`, `:207`, `:242`) |
| `TextEnterMenu : Menu` | `textentermenu.zs:37` | `static OpenTextEnter(parent, displayfnt, textbuffer, maxlen, showgrid = false, allowcolors = false)` (`:91`); `GetText()` (`:105`); overrides `TranslateKeyboardEvents` (`:110`), `OnUIEvent` (`:122`), `MouseEvent` (`:176`), `MenuEvent` (`:225`), `Drawer` (`:313`); the grid is 13 by 5 (`:39-40`) over the string at `:42` |
| `ImageScrollerDescriptor` (native), `ImageScrollerPage`, `ImageScrollerMenu : Menu` | `imagescroller.zs:35`, `:49`, `:143` | `virtual Init(Menu parent, ImageScrollerDescriptor desc)` (`:168`); `MenuEvent` (`:188`), `MouseEvent` (`:236`), `Drawer` (`:278`); pages have `OnStartPage` / `OnEndPage` (`:63-66`) |
| `ConversationMenu : Menu` | `wadsrc/static/zscript/ui/menu/conversationmenu.zs:73` | virtuals `Init` (`:112`), `FormatReplies` (`:176`), `FormatSpeakerMessage` (`:251`), `DrawBackdrop` (`:413`), `DrawSpeakerText` (`:430`), `DrawReplies` (`:481`), `DrawGold` (`:544`) |
| `OptionValues` (native struct) | `menu.zs:49` | `GetCount`, `GetText`, `GetValue`, `GetTextValue` (`:51-54`) |
| `KeyBindings` (native struct) | `menu.zs:36` | `NameKeys`, `NameAllKeys`, `GetKeysForCommand`, `GetAllKeysForCommand`, `GetBinding`, `SetBind`, `UnbindACommand` (`:38-46`); see `21_INPUT` §2.9 |

Console commands: `openmenu <name>` (`menu.cpp:1046-1055`), `closemenu` (`:1057-1060`), `prevmenu`
(`:1062-1065`), `menuconsole` (`:1067-1071`), and the fixed `menu_main`, `menu_load`, `menu_save`,
`menu_options` … set (`src/menu/doommenu.cpp:1476-1601`; `menu_quit` and `menu_endgame` are at `doommenu.cpp:406`, `:473`).

Menu cvars (`menu.cpp:63-70`): `m_showinputgrid` 0, `m_blockcontrollers` false,
`m_invertdigitalaxisbuttons` false, `m_use_mouse` 1, `m_show_backbutton` 0, `m_cleanscale` false.

### 3.12 MAPINFO `gameinfo` keys for HUD and UI

*Made by:* `grep -n GAMEINFOKEY src/gamedata/gi.cpp` filtered to UI names.

| Key | `src/gamedata/gi.cpp` | What it picks |
|---|---|---|
| `statusbar` | `:412` | path of an SBARINFO lump used as the default bar |
| `statusbarclass` | `:413` | ZScript status bar class |
| `althudclass` | `:414` | alternate HUD class |
| `MenuDelegateClass` | `:419` | menu delegate (sounds, title drawing) |
| `pausesign` | `:399` | pause graphic |
| `dimcolor`, `dimamount` | `:429-430` | menu background dim |
| `forcetextinmenus`, `forcenogfxsubstitution` | `:425-426` | text instead of menu patches |
| `menufontcolor_title/label/value/action/header/highlight/selection` | `:440-446` | option menu colours |
| `menubackbutton` | `:447` | back-button graphic (mouse only) |
| `textscreenx`, `textscreeny` | `:448-449` | text screen origin |
| `statscreen_mapnamefont`, `_finishedfont`, `_enteringfont`, `_contentfont`, `_authorfont` | `:452-456` | intermission fonts |
| `statscreen_single`, `statscreen_coop`, `statscreen_dm` | `:460-462` | stat screen classes |
| `nomergepickupmsg` | `:465` | pickup message merging |

---

## 4. `Screen` drawing — EXISTS, S

### 4.1 Who may call it

`Screen` has no scope keyword (`base.zs:551`), so the compiler lets any code call it. What decides is the
2D frame: `twod->Begin` at `d_main.cpp:1074` (levels) or `:1124` (other states) and `twod->End` at
`d_main.cpp:933`. Between those the engine calls these script entry points, and only these may draw:

| Entry point | Called from | In VR play it lands |
|---|---|---|
| `EventHandler.RenderUnderlay(RenderEvent)` (`wadsrc/static/zscript/events.zs:182`) | `shared_sbar.cpp:1197` | HUD quad, under the status bar |
| `BaseStatusBar.Draw(state, TicFrac)` (`statusbar.zs:220`) | `shared_sbar.cpp:1106-1113` | HUD quad |
| `BaseStatusBar.DrawPowerups`, `DrawMyPos`, `DrawAutomapHUD` | `shared_sbar.cpp:1217-1227`, `:1079-1087`, `:1096-1103` | HUD quad |
| `HUDMessageBase.Draw(bottom, visibility)` (`statusbar.zs:102`) | `shared_sbar.cpp:1041-1060` | HUD quad |
| `AltHud.Draw(CPlayer, w, h)` (`alt_hud.zs:1023`) | `shared_hud.cpp:191-195` | HUD quad |
| `EventHandler.RenderOverlay(RenderEvent)` (`events.zs:181`) | `shared_sbar.cpp:1234` | HUD quad, over the status bar |
| `BaseStatusBar.DrawPaused`, `DrawChat` (`statusbar.zs:237-239`) | `d_main.cpp:1153-1164`; chat drawer at `:1150` | HUD quad |
| `Menu.Drawer()` and item `Drawer` / `Draw` (`menu.zs:276`) | `menu.cpp:927-954`, `:405-413` | screen layer (a menu is open) |
| `ScreenJob` drawing (intermission, cutscenes; `wadsrc/static/zscript/engine/screenjob.zs:2`) | `d_main.cpp:1138-1141` | screen layer |

**Calling a draw function anywhere else aborts the VM** with "Attempt to draw to screen outside a draw
function" (the list of guarded calls is in §3.1). That covers `Tick`, `WorldTick`, `UiTick`,
`NetworkProcess`, `InterfaceProcess`, `Menu.Ticker` and all play code. What a VM abort does to the session
is in `14_ZSCRIPT_LANGUAGE` §15.2. The unguarded calls (`SetClipRect`, `ClearScreen`, `SetOffset`,
`DrawLineFrame`, the getters) do not abort, but outside a frame they act on a list that is about to be
reset or is not being built.

The render hooks are not called when the HUD is toggled off or outside a level
(`15_EVENTS` §5.10). The status bar branch is inside the same `hud_toggled` test (`d_main.cpp:1075-1120`).

### 4.2 Minimal example: text that reads in the headset

Pick the scale yourself instead of trusting `CleanXfac` or `con_scaletext` (§2.5). A virtual canvas does
it without arithmetic: with `DTA_VirtualWidth` / `DTA_VirtualHeight` the coordinates and the glyphs are
scaled together (`v_draw.cpp:1020-1038`, applied at `:763-767`), and `DTA_KeepRatio` stops the 4:3 correction
(`v_draw.cpp:1313-1315`).

```
class RSHudText : EventHandler
{
    override void RenderOverlay(RenderEvent e)
    {
        let p = players[consoleplayer];
        if (!p.mo) return;

        // A virtual canvas 320 units wide: an 8-pixel font becomes 1/40 of the canvas width tall,
        // whatever the eye buffer size is.
        int vw = 320;
        int vh = vw * Screen.GetHeight() / Screen.GetWidth();
        String s = String.Format("HP %d", p.health);
        int x = (vw - smallfont.StringWidth(s)) / 2;
        Screen.DrawText(smallfont, Font.CR_GOLD, x, vh / 2 + 20, s,
                        DTA_VirtualWidth, vw, DTA_VirtualHeight, vh, DTA_KeepRatio, true);
    }
}
```

Uses `Screen.DrawText` (`base.zs:564`), `GetWidth`/`GetHeight` (`:554-555`), `Font.StringWidth` (`:659`),
the tags in §3.2. On a 320-wide virtual canvas the quad is 28 degrees across, so one font pixel is about
0.09 of a degree and an 8-pixel glyph about 0.7 of a degree, at any buffer size.

### 4.3 `Dim` in VR: off the quad, and first

By code reading:

- In VR every `Dim` becomes an "outside 2D" command (`v_draw.cpp:1730-1743`).
- Those commands are drawn in their own pass, before all other 2D of the frame, with the pixel projection
  that covers the whole eye image (`gl_postprocess.cpp:133-137`, `hw_openxrdevice.cpp:342-361`).
- So `Screen.Dim(c, a, x, y, w, h)` in play tints the fraction of the **whole view** that the rectangle is
  of the canvas, the same in both eyes with no stereo shift, and it sits under every other 2D element no
  matter when it was called.

Consequences:

- **A dim box behind HUD text does not line up with the text.** The text is on the 28-degree quad; the box
  is spread over the full field of view. The engine's own callers have the same problem in play: the log
  popup's backdrop (`shared_sbar.cpp:1152-1153`), `StatusBarCore.Fill` (`base_sbar.cpp:934-947`) and the
  scoreboard highlight (`src/hu_scores.cpp:416`).
- **A full-view fade or flash is free.** `Screen.Dim(color, amount, 0, 0, Screen.GetWidth(), Screen.GetHeight())`
  covers the whole view. The engine's own damage and pickup blend is drawn this way
  (`src/rendering/2d/v_blend.cpp:385-396`, called per eye at `hw_entrypoint.cpp:200-201`). The same rule,
  seen from the render hooks and from the blend side, is in `15_EVENTS` §5.10 and `17_PARTICLES_FX`
  §7.2-§7.3; which stock flashes are visible at all on a stock Quest install is `17_PARTICLES_FX` §7.2.
- On the screen layer the two passes use the same projection, so `Dim` lines up there; the menu dim is a
  `Dim` (`src/menu/doommenu.cpp:371-387`).

**For a backdrop on the HUD quad use something that is not `Dim`:** `Screen.Clear` (opaque, an ordinary
command: `v_draw.cpp:1657-1692`), a translucent texture with `DTA_Alpha` and `DTA_DestWidth` /
`DTA_DestHeight`, or `Screen.DrawShapeFill`.

### 4.4 Clip rectangles in VR

By code reading:

- `SetClipRect` and the `DTA_Clip*` tags end up as a scissor rectangle on the draw command, set only when
  the quad sticks out of the rectangle (`v_2ddrawer.cpp:507-518`).
- The renderer applies the scissor in frame-buffer pixels (`hw_draw2d.cpp:141-158`,
  `src/common/rendering/v_framebuffer.cpp:232-240`). The HUD projection moves the geometry, not the
  scissor.
- So in VR play a clipped element is cut against a rectangle that sits where the element would be if the
  canvas filled the eye image. Near the canvas centre the rectangle is far larger than the shrunken
  element and clips nothing; near the edges it misses the element and can remove it entirely.

Affected stock code: `BaseStatusBar.DrawBar` (it uses `SetClipRect`, and `Fill` when there is no "off"
graphic: `statusbar.zs:891-936`), the `clipwidth` argument of `DrawTexture` / `DrawImage`
(`base_sbar.cpp:599-602`), and SBARINFO `drawbar`, which passes a clip box to the graphic drawer
(`sbarinfo_commands.cpp:2528-2533`; applied at `sbarinfo.cpp:1259-1262`, `:1331-1334`).
Whether shipped status bars visibly break is a device check ("Not settled" 3).

**Clip-free bar:** crop the source instead of the destination.

```
// frac is 0..1. Draws the left part of RSBARFG; no clip rectangle, no Dim.
void RSDrawBar(TextureID tex, double x, double y, double w, double h, double frac, int vw, int vh)
{
    Screen.DrawTexture(tex, false, x, y,
        DTA_VirtualWidth, vw, DTA_VirtualHeight, vh, DTA_KeepRatio, true,
        DTA_SrcWidth, frac * TexMan.GetScaledSize(tex).X,  // in texture pixels; the parser divides by the display width (v_draw.cpp:1142-1143)
        DTA_DestWidthF, w * frac, DTA_DestHeightF, h);
}
```

### 4.5 Other gotchas

- `DTA_Clean` and `DTA_CleanNoMove` use `CleanXfac`, which is tuned for menus on a wide screen
  (`v_video.cpp:281-283`); on the HUD quad it is too small (§2.5).
- `Screen.GetViewWindow()` (`base.zs:573`) returns the 2D view window; in VR it is not the 3D viewport
  (§2.6) and tells you nothing about the world view.
- A clip rectangle left set is cleared after the status bar's `Draw` and after a menu's `Drawer`
  (`shared_sbar.cpp:1114`, `menu.cpp:411`), not after render hooks. Clear your own.
- Shapes: build a `Shape2D` once, reuse it, and move it with a `Shape2DTransform` (`base.zs:496-520`).
  `DrawShape` and `DrawShapeFill` take the same tag list (`base.zs:561-562`).

---

## 5. Status bars

### 5.1 Which status bar the engine creates

`ST_CreateStatusBar` (`shared_sbar.cpp:304-382`), in order:

1. On a title map, a bare `BaseStatusBar` (`shared_sbar.cpp:315-318`, `:268-277`).
2. The MAPINFO `statusbarclass`, **if** the file that set it loads at or after both the file that set
   `statusbar` and the file holding the last `SBARINFO` lump (`shared_sbar.cpp:321-330`). Later file wins; in the same
   file the class wins.
3. Otherwise, if a custom `SBARINFO` lump was parsed, the SBARINFO bar (`shared_sbar.cpp:331-349`).
4. Otherwise the game's stock class by name (`DoomStatusBar`, `HereticStatusBar`, `HexenStatusBar`,
   `StrifeStatusBar`; `shared_sbar.cpp:350-367`), then a bare `BaseStatusBar` (`:368-371`).

Then `Init` is called, the bar is attached to the console player and `NewGame` runs
(`shared_sbar.cpp:373-381`).
The stock games set `statusbarclass` (`wadsrc/static/mapinfo/doomcommon.txt:29`,
`wadsrc/static/mapinfo/heretic.txt:29`, `wadsrc/static/mapinfo/hexen.txt:31`,
`wadsrc/static/mapinfo/strife.txt:74`).

### 5.2 A ZScript status bar — EXISTS, S

```
// MAPINFO:   gameinfo { statusbarclass = "RSStatusBar" }
class RSStatusBar : BaseStatusBar
{
    HUDFont rsFont;

    override void Init()
    {
        Super.Init();
        SetSize(0, 320, 200);                              // no bar height: fullscreen layout only
        rsFont = HUDFont.Create(bigfont);
    }

    override void Draw(int state, double TicFrac)
    {
        Super.Draw(state, TicFrac);                        // engine extras; see below
        if (state == HUD_None || state == HUD_AltHud) return;

        BeginHUD();                                        // fullscreen coordinates in both other states
        DrawString(rsFont, FormatNumber(CPlayer.health, 3), (-8, -24),
                   DI_SCREEN_RIGHT_BOTTOM | DI_TEXT_ALIGN_RIGHT, Font.CR_RED);
        DrawString(rsFont, FormatNumber(GetArmorAmount(), 3), (8, -24),
                   DI_SCREEN_LEFT_BOTTOM, Font.CR_GREEN);
        Inventory a1 = GetCurrentAmmo();
        if (a1) DrawInventoryIcon(a1, (0, -4), DI_SCREEN_CENTER_BOTTOM);
    }
}
```

What each call does, from the source:

- `SetSize(height, vwidth, vheight, hwidth, hheight)` stores the bar height and the design resolutions
  for bar mode and HUD mode (`base_sbar.cpp:271-281`).
- `BeginStatusBar` selects bar mode: coordinates are in the design resolution, anchored at the bottom
  (`base_sbar.cpp:419-424`). `BeginHUD` selects fullscreen mode: positions are relative to screen edges
  chosen by the `DI_SCREEN_*` flags and negative values count from the right or bottom
  (`base_sbar.cpp:432-439`, `:900-924`).
- After `Draw` returns the engine resets the bar to bar mode (`shared_sbar.cpp:1114-1115`).
- `Super.Draw` handles the background refresh in bar mode, `idmypos`, the crosshair call and the automap
  HUD (`shared_sbar.cpp:1068-1104`). It returns at once for `HUD_AltHud`.
- `Tick` runs once per tic; the native part advances HUD messages and the crosshair size
  (`shared_sbar.cpp:684-727`), and the engine then ticks the mugshot (`:729-738`). Use `Tick` for
  interpolators (`statusbarcore.zs:175-176` says so).
- `CPlayer` is the player the bar shows (`statusbar.zs:203`). The getters (`GetArmorAmount` `:431`,
  `GetAmount` `:437`, `GetMaxAmount` `:445`, `GetCurrentAmmo` `:345`, `GetKeyCount` `:484`, `CheckHealth`
  `:634`, `CheckInventory` `:660`, and the rest in §3.5) are script helpers over `CPlayer`.

**Scale.** With `hud_oldscale` on (the default) a fullscreen HUD uses `defaultScale` when `hud_scale` is
negative (the default) and `GetUIScale(hud_scale)` otherwise (`shared_sbar.cpp:501-524`). The
`forceScaled` argument of `BeginStatusBar` / `BeginHUD` forces the classic fit-to-screen mapping
(`base_sbar.cpp:419-424`, `:432-439`, `:447-456`). A mod cannot make its own bar larger than the player's setting except by
drawing with its own `scale` argument or by using `Screen` directly (§4.2).

### 5.3 The three states, and which one a VR player is in

| Condition (`d_main.cpp`) | `state` passed to `Draw` | Also drawn |
|---|---|---|
| `hud_althud` on, view is full height, `screenblocks > 10` (`:1094-1104`) | `HUD_AltHud` | the `AltHud` object, if `screenblocks` is 11 or the automap is up (`:1097`); the crosshair call (`:1098-1101`) |
| view is full height, 3D view active, `screenblocks > 10` (`:1105-1111`) | `HUD_Fullscreen` if `screenblocks` is 11, else `HUD_None` | |
| otherwise (`:1112-1117`) | `HUD_StatusBar` | |

In all three, `RenderUnderlay`, HUD messages and `RenderOverlay` still run (§2.1). Defaults: `screenblocks`
11 (`r_utility.cpp:421`) and `hud_althud` off (`shared_hud.cpp:57`), so a fresh install shows the
fullscreen HUD of the active status bar on the HUD quad. The player changes `screenblocks` in Display
Options (`menudef.txt:1269`) or with `sizeup` / `sizedown` (`src/menu/doommenu.cpp:607-631`). Support all
three: a `HUD_StatusBar` layout draws along the bottom edge of the quad, which with the default 10-degree
swing is low in the view.

### 5.4 Engine hooks on the status bar a mod can override

All declared in `statusbar.zs`; the callers are native.

| Virtual | Line (`statusbar.zs`) | Caller | Use |
|---|---|---|---|
| `ProcessNotify(printlevel, outline)` | `:233` | `src/console/c_notifybuffer.cpp:96-105` | return true to take over a notify line |
| `FlushNotify()` | `:234` | `c_notifybuffer.cpp:74-83` | the notify buffer was cleared |
| `ProcessMidPrint(fnt, msg, bold)` | `:235` | `hudmessages.cpp:889-898` | return true to take over a centre print |
| `DrawChat(txt)` | `:237` | chat drawer (`d_main.cpp:1150`) | draw the chat prompt yourself |
| `DrawPaused(player)` | `:239` | `d_main.cpp:1153-1164` | draw the pause sign yourself |
| `MustDrawLog(state)` | `:230` | `shared_sbar.cpp:1166-1177`, `:1238` | suppress the log popup |
| `ShowPop(popnum)` | `:229` | `showpop` command (`shared_sbar.cpp:1393`), `shared_sbar.cpp:1314-1321` | popups |
| `FlashItem`, `FlashCrosshair`, `ReceivedWeapon`, `SetMugShotState` | `:225`, `:227`, `:222`, `:223` | play code and natives | reactions |
| `DrawPowerups()` | `:725` | `shared_sbar.cpp:1217-1227` | power-up icons, top right |
| `DrawAutomapHUD(ticFrac)` | `:713` | `shared_sbar.cpp:1096-1103` | automap text |
| `ScreenSizeChanged()` | `:221` | `shared_sbar.cpp:1346-1354` | recompute cached layout |
| `GetProtrusion(scaleratio)` | `statusbarcore.zs:143` | automap text placement | how far bar art sticks up |

### 5.5 SBARINFO — EXISTS, S; still usable

- The parser and runtime are compiled and run: `SBarInfo::Load` reads the game's default lump and every
  `SBARINFO` lump (`sbarinfo.cpp:444-472`), and a custom lump produces a `SBarInfoWrapper` status bar
  (`sbarinfo.cpp:1636-1652`; the wrapper class is `wadsrc/static/zscript/ui/statusbar/sbarinfowrapper.zs:18-71`).
- **Beside ZScript status bars:** only one bar is live. Which one is the load-order rule in §5.1 step 2.
  A mod that ships an SBARINFO lump after a mod that sets `statusbarclass` takes the bar, and the reverse.
  A mod cannot run both at once; it can subclass `SBarInfoWrapper` only in the sense that it is an
  ordinary ZScript class, but the engine creates the wrapper by name (`sbarinfo.cpp:1641`), so a subclass
  is never chosen.
- It draws through the same `BaseStatusBar` machinery, so it lands on the HUD quad like any bar, and its
  `drawbar` uses clip rectangles (§4.4).
- State mapping: `HUD_StatusBar` draws the `normal` block (or `automap` when one exists and the map is
  up), `HUD_Fullscreen` draws `fullscreen`, anything else draws `none` (`sbarinfo.cpp:1055-1076`);
  inventory and popup blocks follow (`:1096-1130`).
- `ifcvarint` and `drawnumber intcvar` read a cvar by name (`sbarinfo_commands.cpp:3486`, `:1173`), which
  lets an SBARINFO bar react to a mod's own cvars.

```
// SBARINFO lump
base None;
height 0;
statusbar fullscreen, fullscreenoffsets
{
    drawnumber 3, BIGFONT, red, health, alignment(right), -8, -24;
    drawnumber 3, BIGFONT, green, armor, alignment(left), 8, -24;
}
```

(Keywords: `base` `sbarinfo.cpp:497`, `height` `:535`, `statusbar` `:635`, block flags `:336-339`,
`drawnumber` argument order, length, font, colour, value, flags, coordinates, at
`sbarinfo_commands.cpp:1034-1278`.) Only `drawnumber`'s argument order was checked line by line for this
report; for any other command read its `Parse` at the line in §3.6.

**Verdict:** use ZScript for new work. SBARINFO has no access to `Screen`, cannot take over notify or
centre prints, and offers no scale control beyond `forcescaled`.

---

## 6. The alternate HUD — EXISTS, S

**What it is.** A second, engine-drawn HUD the player switches on with `hud_althud`
(`shared_hud.cpp:57`, menu row `menudef.txt:1494`). It is a plain ZScript object of class `AltHud`
(`alt_hud.zs:34`) owned by the status bar (`shared_sbar.cpp:401`, `shared_hud.cpp:142-157`).

**Replace it:** MAPINFO `gameinfo { althudclass = "RSAltHud" }` (`src/gamedata/gi.cpp:414`). The class
must derive from `AltHud` or it is refused with a console message (`shared_hud.cpp:118-129`). The player
can force the stock one with `hud_althud_forceinternal` (`shared_hud.cpp:107-111`, `:150-154`).

**Extend it:** override one of the twenty virtuals in §3.7 and call `Super` for the rest.

```
class RSAltHud : AltHud
{
    override void DrawInGame(PlayerInfo CPlayer)
    {
        Super.DrawInGame(CPlayer);
        DrawHudText(SmallFont, Font.CR_GOLD, String.Format("COMBO %d", CPlayer.mo.CountInv("RSCombo")),
                    5, hudheight - 70);
    }
}
```

(`DrawInGame` `alt_hud.zs:921`, `DrawHudText` `:120`, `hudheight` `:39`. `CountInv` is the ordinary actor
inventory call; `RSCombo` is the example's own item.)

**Coordinates.** `Draw` receives a virtual size: the canvas divided by `GetUIScale(hud_althudscale)`
(`shared_hud.cpp:177-182`), with the height reduced to 5/6 when `hud_aspectscale` is on (`:188`). The stock
helpers draw with `DTA_VirtualWidth` / `DTA_VirtualHeight` set to those (`alt_hud.zs:105-108`, `:123-124`).

**In VR.** It is on the HUD quad, at the scale `hud_althudscale` gives (0 means the UI scale rule,
`shared_hud.cpp:56`, §2.5), which the VR HUD menu exposes (`menudef.txt:2851`). It only appears when the
player has `hud_althud` on **and** `screenblocks` is 11 or 12 with the automap up (`d_main.cpp:1094-1097`).
A mod cannot count on it being visible; it is a courtesy for players who use it, not the mod's main HUD.

**ALTHUDCF** gives per-item icons to the stock alt HUD (`src/gamedata/info.cpp:324-365`; stock file
`wadsrc/static/althudcf.txt`).

---

## 7. HUD messages, notify lines, centre prints, console

### 7.1 The message lists

The status bar keeps three linked lists of `HUDMessageBase` objects, one per layer
(`shared_sbar.cpp:746-784`), ticks them each tic and destroys one when its `Tick` returns true
(`shared_sbar.cpp:688-702`), and draws them at the points in §2.1 (`:1198`, `:1229-1233`).

**From ZScript — BUILDABLE, S.** Only the base class is exposed (`statusbar.zs:98-103`). The engine's
ready-made kinds (`DHUDMessage`, `DHUDMessageFadeOut`, `DHUDMessageFadeInOut`,
`DHUDMessageTypeOnFadeOut`, `hudmessages.cpp:54-58`) have no ZScript declaration (search:
`grep -rn "HUDMessage" wadsrc/static/zscript` finds only `HUDMessageBase` and the attach calls). So a
ZScript message is a subclass that draws itself:

```
class RSBanner : HUDMessageBase
{
    String rsText; int rsTics;

    static void Show(String text, int tics)
    {
        let m = new("RSBanner");
        m.rsText = text; m.rsTics = tics;
        statusBar.AttachMessage(m, 0x52534231);            // same id replaces the old banner
    }
    override bool Tick() { return --rsTics <= 0; }         // true = remove me
    override void Draw(int bottom, int visibility)
    {
        int vw = 320, vh = vw * Screen.GetHeight() / Screen.GetWidth();
        Screen.DrawText(bigfont, Font.CR_WHITE, (vw - bigfont.StringWidth(rsText)) / 2, vh / 3, rsText,
                        DTA_VirtualWidth, vw, DTA_VirtualHeight, vh, DTA_KeepRatio, true);
    }
}
```

`RSBanner.Show` is `ui` code (the class is `ui`); call it from `InterfaceProcess` or another ui entry
point. An id of 0 or 0xFFFFFFFF never replaces (`shared_sbar.cpp:753`).

**From ACS — EXISTS, S.** `HudMessage` builds the four native kinds (`p_acs.cpp:8815-8843`), with the
layer and visibility bits (`p_acs.cpp:8850-8864`). With no `SetHudSize` the position is a fraction of the
canvas and the text scale is the `con_scaletext` rule (`hudmessages.cpp:374-399`); with `SetHudSize` the
script chooses a virtual resolution (`hudmessages.cpp:401` onward), which is the way to get large text.

**Visibility bits** for both: `HUDMSG_NotWith3DView`, `HUDMSG_NotWithFullMap`,
`HUDMSG_NotWithOverlayMap` (`src/g_statusbar/sbar.h:173-175`, tested at `shared_sbar.cpp:1044-1053`).

### 7.2 `A_Print`, `A_PrintBold`, `Console.MidPrint`

All end in `C_MidPrint` (`hudmessages.cpp:884-911`): it offers the text to the status bar's
`ProcessMidPrint`, and otherwise prints it to the console and attaches a `DHUDMessage` centred at 3/8 of
the screen height for `con_midtime` seconds (`:900-906`). `A_Print` only shows on the machine whose
view is the calling actor or its target (`p_actionfunctions.cpp:1335-1336`); `Console.MidPrint` is a
static with no such test (`vmthunks.cpp:2672-2682`), so in play code gate it yourself.

### 7.3 Are console and notify messages visible in the headset? Yes, small

- `Console.Printf` goes to the console buffer and, unless flagged `PRINT_NONOTIFY`, to the notify buffer
  (`src/common/console/c_console.cpp:444-451`; flag at `base.zs:146`).
- The notify buffer drops the line if `show_messages` is off, `con_notifylines` is 0, or the game is in
  the full console or demo screen (`c_notifybuffer.cpp:86-93`), then offers it to `ProcessNotify`
  (`:95-106`).
- Notify lines are drawn from `C_DrawConsole` whenever the console is closed (`ConsoleState == c_up`) and a
  level is running (`c_console.cpp:592-596`), which is called every frame from `DrawOverlays` (`d_main.cpp:920-924`).
  They are in the same 2D list, so **in VR play they are on the HUD quad**, top left, or centred with
  `con_centernotify` (`c_notifybuffer.cpp:147-161`).
- Size: the notify font at the `con_scaletext` scale (`c_notifybuffer.cpp:147`,
  `src/g_statusbar/sbar.h:49-52`). With `con_scaletext` 0 that is the UI scale rule, which on the quad is
  a few buffer pixels per glyph (§2.5).
- `hud_toggled` hides them by switching `show_messages` off (`d_main.cpp:377-380`).
- The console itself is drawn in the same pass (`c_console.cpp:597` onward). On Quest nothing can type
  into it (§11.6); a mod that wants a command line gives the player a `CommandInput` menu row (§3.10).

**Make them readable — BUILDABLE, S.** Take the text over in the mod's status bar and draw it at a chosen
scale:

```
class RSStatusBar2 : BaseStatusBar
{
    String rsLine; int rsLineTics;

    override bool ProcessNotify(EPrintLevel printlevel, String outline)
    {
        rsLine = outline; rsLineTics = 35 * 4;
        return true;                                       // the stock notify line is not added
    }
    override void Tick() { Super.Tick(); if (rsLineTics > 0) rsLineTics--; }
    override void Draw(int state, double TicFrac)
    {
        Super.Draw(state, TicFrac);
        if (rsLineTics <= 0) return;
        int vw = 400, vh = vw * Screen.GetHeight() / Screen.GetWidth();
        Screen.DrawText(smallfont, Font.CR_UNTRANSLATED, 8, 8, rsLine,
                        DTA_VirtualWidth, vw, DTA_VirtualHeight, vh, DTA_KeepRatio, true);
    }
}
```

This needs the mod to own the status bar class (§5.1); a mod that does not own it cannot hook notify
lines, and should show its own text through §4.2 or §7.1 instead of `Console.Printf`.

### 7.4 The log and popups

`ShowLog` (`statusbar.zs:204`) draws the player's log text or subtitle: a `Dim` backdrop and wrapped text
at the `con_scaletext` scale (`shared_sbar.cpp:1118-1164`). In VR play the text is on the HUD quad and the
backdrop is not (§4.3). `showpop <n>` asks the bar for a popup (`shared_sbar.cpp:1393`).

---

## 8. Crosshair and mugshot

### 8.1 Crosshair — the 2D one is a WALL in VR

- The pieces all exist: graphics named `XHAIRB<n>` (or `XHAIRS<n>` on a canvas under 640 wide) are looked
  up by number (`base_sbar.cpp:78-113`); the number comes from the ready weapon's `Crosshair` field unless
  `crosshairforce`, else the `crosshair` cvar (`shared_sbar.cpp:223-243`); `A_SetCrosshair(int)` sets the
  weapon's field, per hand (`wadsrc/static/zscript/actors/inventory/weapons.zs:520-529`; field at `:33`).
- The `XHAIRS` lump only names entries for the options menu: `<number> "label"` pairs
  (`src/menu/doommenu.cpp:960-1007`; stock list `wadsrc/static/xhairs.txt`).
- CVars: `crosshairon` (default **false** in this tree), `crosshair`, `crosshairforce`
  (`shared_sbar.cpp:126-128`), `crosshaircolor`, `crosshairhealth`, `crosshairscale`, `crosshairgrow`
  (`base_sbar.cpp:60-63`).
- **`DBaseStatusBar::DrawCrosshair` returns immediately when the VR mode is active**
  (`shared_sbar.cpp:997-1003`). It is the only caller of the drawing routine in a level
  (`shared_sbar.cpp:1021`; called from `d_main.cpp:1100` and `shared_sbar.cpp:1093`). So no 2D crosshair is
  ever drawn in the headset, whatever the cvars say. `FlashCrosshair` still runs and does nothing visible.
- `A_ZoomFactor` does not help either: it only writes the weapon's `FOVScale` and, with flag 1, the player's FOV
  (`wadsrc/static/zscript/actors/inventory/weapons.zs:493-512`), while the OpenXR eye takes its projection
  from the runtime (`hw_openxrdevice.cpp:229-237`) and the field-of-view setter is compiled out in this
  build (`src/rendering/r_utility.cpp:193-198`). So a zoom scope cannot be a 2D overlay plus a zoom; see
  `17_PARTICLES_FX` §7.4.
- A mod could draw its own crosshair texture from `RenderOverlay`, but it lies on the head-locked HUD
  quad: drawn at the centre it shows where the head points, not the gun, and even a marker the mod moves
  stays inside the quad's 28 by 33 degrees at the quad's stereo depth (about 0.71 m at the defaults, §2.4),
  not on the target. That is at best a HACK, not an aiming aid in VR.
- **Stock answer:** a world-space aiming aid. The stock install already loads one, the bundled laser
  sight mod, as an event handler (`QuestZDoom:assets/commandline.txt:1`;
  `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:mapinfo.txt:3`). Build yours from the hand pose and a
  trace (`_BASELINE_FACTS` §1, `00_CAPABILITIES` §3.1).

### 8.2 Mugshot — EXISTS, S

- `GetMugShot(accuracy, stateflags, default_face)` returns the current face texture
  (`statusbar.zs:241`, native `vmthunks.cpp:2236`); flags are `MugShot.StateFlags` (`statusbar.zs:4-15`).
  Draw it with `DrawTexture`, as the stock bar does (`wadsrc/static/zscript/ui/statusbar/doom_sbar.zs:77`).
- The engine ticks the face once per tic after the bar's `Tick` (`shared_sbar.cpp:737`) and resets it on a
  new game (`shared_sbar.cpp:1311`).
- `SetMugShotState(state, wait_till_done, reset)` is `clearscope` (`statusbar.zs:223`), so play code may
  call it on `statusBar`; custom states are defined with SBARINFO `mugshot` blocks (`sbarinfo.cpp:666-696`).
- `st_oldouch` picks the classic "ouch" rule (`src/g_statusbar/sbar_mugshot.cpp:334`, `:360`).
- In VR it is one more texture on the HUD quad.

---

## 9. Fonts — EXISTS, S

### 9.1 How a mod ships a font

`V_GetFont` resolves a name in this order (`v_font.cpp:94-160`): an already-loaded font (which includes
every FONTDEFS font, created at start by `V_InitCustomFonts`, `v_font.cpp:170`, `:869`); a single lump of
that name in FON1/FON2/BMF format (`:123-140`); a single texture of that name, used as a one-glyph font
(`:141-151`); a folder `fonts/<name>/` (`:113-120`, `:152-157`). A folder wins over a lump or texture only
when it comes from a later file (`:115-125`, `:145`).

| Route | What to ship | Notes |
|---|---|---|
| Font folder (the Unicode route) | `fonts/rsfont/0041.png`, `0042.png` … one image per glyph, **file name is the code point in hex** (`font.cpp:294-299`), plus optional `fonts/rsfont/font.inf` | `font.inf` keywords in §3.8. With `CellSize w, h` the folder holds sheet images instead of single glyphs (`font.cpp:149-155`, `:193-196`) |
| FONTDEFS template | patches `RSFN033` … and `RSFont { TEMPLATE "RSFN%03d" }` | 8-bit character codes only: the loader walks `first` to `first + count` (`v_font.cpp:199-201`, `:303`) |
| FONTDEFS glyph list | `RSFont { A "RSFA" B "RSFB" … }` | one byte per character name (`v_font.cpp:286`) |
| Single lump | a FON1, FON2 or BMF file named like the font | detected by its header (`v_font.cpp:132-133`) |

Then, in ZScript: `Font f = Font.GetFont('rsfont');` (`base.zs:670`). `GetFont` loads on demand;
`FindFont` only returns fonts already loaded (`vmnatives.cpp:605-622`). A string literal also converts to
a `Font`, as the stock bar does (`doom_sbar.zs:15`).

### 9.2 Which built-in font is which

| Global | What it is | Source |
|---|---|---|
| `smallfont`, `bigfont` | the game's own small and big fonts; a mod replaces them by shipping a font of the same name | declared `base.zs:206`, `:208` |
| `confont` | the classic console font, loaded as `ConsoleFont` from lump `CONFONT` | `v_font.cpp:879` |
| `NewConsoleFont`, `NewSmallFont` | the Unicode fonts built from `newconsolefont.hex`; always taken from the engine's own archive | `v_font.cpp:874-877` |
| `AlternativeSmallFont` | what notify lines use unless `generic_ui` | `c_notifybuffer.cpp:109`, `:119` |
| `OriginalSmallFont`, `OriginalBigFont`, `AlternativeBigFont`, `intermissionfont`, `smallfont2` | variants kept for menus and stat screens | `base.zs:207`, `:213-216` |

`generic_ui` (`base.zs:231`) is the engine's flag for "use the Unicode fonts for messages"; notify lines,
the log and the pause text test it (`c_notifybuffer.cpp:109`, `shared_sbar.cpp:1129`, `d_main.cpp:1173`).
Option menus always use `NewSmallFont` (`menu.zs:346-349`).

### 9.3 Colours

- Pass a `Font.CR_*` value as the colour argument of `DrawText` / `DrawString`, or put an escape in the
  string: `"\c"` followed by a letter in script source. The scanner turns `\c` into the `\034` byte
  (`src/common/utility/cmdlib.cpp:655-657`, called at `src/common/engine/sc_man.cpp:559`), which is what
  the `TEXTCOLOR_` constants hold (`base.zs:622-654`). After the escape, `-` is normal, `+` bold, `*`
  chat, `!` team chat, and `[Name]` a TEXTCOLO colour by name (`v_font.cpp:809-825`).
- `Font.FindFontColor('Name')` turns a TEXTCOLO name into a colour index (`base.zs:666`).
- A mod adds colours with a `TEXTCOLO` lump (`v_font.cpp:378`). Translation works by luminosity, so glyph
  art should be greyscale-friendly; `DONTTRANSLATE` in FONTDEFS (`v_font.cpp:247-250`) or drawing with
  `CR_UNTRANSLATED` keeps the art's own colours.

### 9.4 Measuring and wrapping

- `StringWidth`, `GetHeight`, `GetCharWidth`, `GetMaxAscender`, `GetGlyphHeight`, `GetDisplacement`
  (`base.zs:658-673`).
- `BrokenLines b = fnt.BreakLines(text, maxwidth);` then `b.Count()`, `b.StringAt(i)`, `b.StringWidth(i)`
  (`base.zs:671`, `:842-847`). Widths are in font pixels, so divide the canvas width by your draw scale
  first.
- `CanPrint(text)` tells you whether the font has every glyph (`base.zs:661`).
- `StringTable.Localize("$RS_HELLO")` looks a string up in LANGUAGE; with `prefixed` true only strings
  starting with `$` are looked up (`base.zs:851`). `DrawText` does it itself with `DTA_Localize`
  (`v_draw.cpp:1341-1343`). The LANGUAGE lump format is for `29_LUMPS`.

### 9.5 In VR

Fonts are textures; nothing is VR-specific. Legibility is all scale (§2.5): prefer a big, heavy font drawn
at a modest scale to a small font scaled up, because 2D textures on the quad are minified by about four
and thin strokes vanish. `hw_2dmip` decides whether 2D textures use mipmaps
(`hw_draw2d.cpp:81`, `:201`).

---

## 10. Canvases: the HUD-in-world route

A head-locked quad is a poor place for information in VR. The VR-native HUD is an object: a panel on the
wrist, a readout on the gun, a sign in the level. `11_HUD_MODELS` §4.1 gives the recipe for a
hand-attached panel model; `12_MODEL_LOOKS` §11 covers a canvas as a model skin. This section adds what a
canvas shares with `Screen`, and a problem in the VR draw path that both of those reports missed.

### 10.1 What a canvas is

- Declared in ANIMDEFS: `canvastexture RSPANEL 256 128` (`src/gamedata/textures/animations.cpp:335-338`;
  the parser is the camera-texture one, `:710-714`).
- `Canvas c = TexMan.GetCanvas("RSPANEL");` (`base.zs:325`). It returns null unless the texture is a
  canvas or camera texture, and creates the canvas object on first use with a drawer the size of the
  texture (`v_2ddrawer.cpp:1254-1277`).
- **Shared with `Screen`:** the same command list class and the same tag parser. `Canvas.DrawTexture` and
  `Screen.DrawTexture` both call one function with a different drawer (`v_draw.cpp:274`, `:290`). Every
  drawing function in §3.1 exists on both; `Canvas` lacks only the screen queries (`GetWidth`,
  `GetHeight`, `GetAspectRatio`, `GetViewWindow`, `PaletteColor`, `GetTextScreenSize`, `DrawFrame`).
- **Different from `Screen`:** coordinates are canvas texels; there is no 2D-frame guard
  (`v_draw.cpp:278-293`), so it can be drawn from `UiTick`, `Tick` or play code; each draw call marks the
  texture dirty (`v_draw.cpp:291`), and the engine replays the canvas's list into the texture at the
  start of the next view render, then empties the list (`hw_entrypoint.cpp:376-389`). The texture is not
  cleared first (`12_MODEL_LOOKS` §11), so draw a full background each time or accept accumulation.
- A `Canvas` field must be `transient`; canvas pixels are not saved (`23_SAVEGAMES` §4.3, §6.2).

### 10.2 The VR problem (code reading; confirm on device)

The function that replays a canvas is the same `Draw2D` the screen uses, and it has two VR branches that
were written for the screen:

1. **It does not set the viewport or the 2D projection when the VR mode is active**
   (`hw_draw2d.cpp:66-72`; the comment says the flush already did). For the screen that is true (§2.2).
   For a canvas nothing has: the canvas pass runs at the start of `RenderView`, right after the viewpoint
   buffer was reset (`hw_entrypoint.cpp:364-366`, `:377-389`; reset is
   `src/common/rendering/hwrenderer/data/hw_viewpointbuffer.cpp:120-136`), and the last viewport call was the previous frame's eye
   presentation (`gl_postprocess.cpp:191-193`). On desktop the same lines set a canvas-sized viewport and
   an orthographic projection of the canvas size (`hw_draw2d.cpp:70-71`,
   `hw_viewpointbuffer.cpp:83-107`).
2. **It skips every "outside 2D" command unless asked for them** (`hw_draw2d.cpp:125-132`), and the canvas
   pass does not ask (`hw_entrypoint.cpp:384`). `Canvas.Dim` is tagged "outside 2D" in VR like any `Dim`
   (`v_draw.cpp:1788-1798`, `:1740-1742`). So **`Canvas.Dim` draws nothing on Quest.**

The VR mode is always active on the Quest build: `vr_mode` is forced to the OpenXR value
(`hw_vrmodes.cpp:56-61`) and that mode's `IsVR` is true
(`src/common/rendering/hwrenderer/data/hw_openxrdevice.h:74`).

So by this reading, on Quest a canvas is drawn with whatever viewport and projection the previous frame
left behind, not its own. The likely result is a blank or wrongly scaled texture. This is a reading of
the code, not an observation: it is the first item in "Not settled", and it conflicts with the plain
"EXISTS" in `12_MODEL_LOOKS` §11 (see "Conflicts").

### 10.3 The wrist panel pattern with a canvas

Use this only after the device check in "Not settled" 1 passes.

```
// ANIMDEFS:   canvastexture RSPANEL 256 128
// MODELDEF:   the panel model's skin is "RSPANEL"; the layer set-up is 11_HUD_MODELS §4.1.

class RSPanelPainter : EventHandler
{
    ui transient Canvas rsCanvas;
    ui int rsLastHealth;

    override void UiTick()                                 // 35 Hz, runs when the HUD is toggled off too
    {
        let p = players[consoleplayer];
        if (!p.mo) return;
        if (!rsCanvas) { rsCanvas = TexMan.GetCanvas("RSPANEL"); rsLastHealth = -1; }
        if (!rsCanvas || p.health == rsLastHealth) return; // repaint only on change
        rsLastHealth = p.health;

        rsCanvas.Clear(0, 0, 256, 128, Color(255, 8, 16, 24));          // opaque background; not Dim
        rsCanvas.DrawText(bigfont, Font.CR_GREEN, 12, 12, String.Format("%d", p.health),
                          DTA_ScaleX, 4.0, DTA_ScaleY, 4.0);
        rsCanvas.DrawLineFrame(Color(255, 0, 255, 0), 2, 2, 252, 124, 2);
    }
}
```

Uses `TexMan.GetCanvas` (`base.zs:325`), `Canvas.Clear` (`:524`), `Canvas.DrawText` (`:531`),
`Canvas.DrawLineFrame` (`:533`), `DTA_ScaleX` / `DTA_ScaleY` (`:464-465`; applied to text at
`v_drawtext.cpp:279-280`), and `UiTick` (`15_EVENTS` §5.16).

Rules for the pattern:

- Repaint on change, not every tic: each repaint is an off-screen pass (§ Quest cost).
- No `Canvas.Dim` (§10.2), and avoid clip rectangles until tested.
- One canvas is one image: every model using the skin shows the same pixels. For per-player panels in
  co-op that is right, because each machine paints its own console player's.
- After a save is loaded the canvas is empty until repainted (`23_SAVEGAMES` §6.2); the `transient`
  field above comes back null, which forces the repaint.
- Text on the panel is read at arm's length: at 0.4 m a 12 cm wide panel is 17 degrees across, so a
  256-texel canvas gives about 15 texels per degree. Use few, large glyphs.

### 10.4 The same panel without a canvas — BUILDABLE, S

This is the safe route today, and what `11_HUD_MODELS` §4.1 step 7 describes: the readout is chosen from
pre-made art.

- Digits and gauges as separate small models or surfaces whose skins are swapped with `A_ChangeModel`
  (`12_MODEL_LOOKS` §2), or as sprite frames picked by state.
- A bar as a model scaled along one axis (`12_MODEL_LOOKS` §15).
- A sign in the level: an actor with a flat model, placed by play code.

Cost: more art, no free-form text. Text that must be free-form (names, numbers with many digits) needs
the canvas, or a digit strip per character.

### 10.5 A flat sprite instead of a model

A canvas texture is registered as a wall-type texture (`animations.cpp:739`), not a sprite frame. To show
it on a camera-facing or flat surface use a one-quad model with the canvas as its skin, or put it on a
linedef or flat in the map. A real sprite frame cannot be a canvas.

---

## 11. Menus

### 11.1 Where a menu is drawn in the headset

Any open menu turns the screen layer on (§2.3), in a level or outside one. So a menu is always the flat
4.0 m by 4.5 m screen 4 m away, never the HUD quad, and the world is not rendered around it: in a level
the screen shows one eye's view of the level with the menu over it.

- The screen is placed along the yaw the player had when it came on and does not turn with the head
  (§2.3). A player who opens a menu while looking down still gets it at head height, straight ahead in
  yaw.
- The menu's background dim and blur are drawn by `M_Drawer` unless the menu sets `DontDim` / `DontBlur`
  (`menu.cpp:927-937`). The dim is a `Dim`, which lines up on the screen layer (§4.3).
- Scale: list menus use `CleanXfac` or a virtual size (`listmenu.zs:66-75`), option menus use
  `CleanXfac_1` (`menu.zs:361-366`). §2.5 has the rules and an example.
- In single player an open menu pauses the game, except in the `OnNoPause` state the conversation menu
  uses (`src/p_tick.cpp:56-66`). In a net game nothing pauses.
- Opening a menu through the engine's own route also switches a toggled-off HUD back on
  (`src/menu/doommenu.cpp:331-334`).
- While any menu is open the controller poses are not copied to the pawn: the block that writes
  `AttackPos`, `AttackAngle`, `OffhandPos` and the rest from the controllers runs only when
  `gamestate == GS_LEVEL && menuactive == MENU_Off` (`hw_openxrdevice.cpp:568-610`). The fields are not
  left alone either: the base VR set-up, called first every frame (`hw_openxrdevice.cpp:523`), sets both
  positions to the camera pawn's centre at shooting height and both hands' angles from the view's yaw
  and pitch (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:432-447`). So with a menu open the pose
  fields hold that body-centred fallback, not the hands. In single player play code is paused then
  (above); in a net game it keeps running and reads the fallback.

### 11.2 MENUDEF — EXISTS, S

The whole grammar is in §3.10. The three things a mod normally does:

```
// 1. A page of its own.
OptionValue "RSHands" { 0, "Right"  1, "Left" }

OptionMenu "RSOptions"
{
    Title "RS OPTIONS"
    Option  "Panel hand",   "rs_panel_hand", "RSHands"
    Slider  "Panel size",   "rs_panel_size", 0.5, 2.0, 0.1, 1
    StaticText " "
    Command "Recenter panel", "netevent rs_recenter"
    SafeCommand "Reset",      "resetcvar rs_panel_hand rs_panel_size"
}

// 2. A link to it from a stock menu.
AddOptionMenu "OptionsMenu" { Submenu "RS options", "RSOptions" }

// 3. A row in the main menu (list menu), before "Options".
AddListMenu "MainMenu" before "OptionsMenu" { TextItem "RS Arcade", "r", "RSOptions" }
```

(Item classes and argument lists: §3.10. `netevent` is the console command in `15_EVENTS` §5.12; the cvars
are the mod's own, declared in CVARINFO per `24_CVARS` §3.)

Rules from the parser:

- **`protected`** is only parsed on `OptionMenu` (`menudef.cpp:1255`). Redefining a protected option menu
  does not replace it: the new block's items that are not already present are appended after a separator
  line (`menudef.cpp:720-750`). Redefining a protected menu with a list menu is refused (`:724-728`).
- The stock `OptionsMenu` and `VROptionsMenu` are protected (`menudef.txt:362`, `:2909`).
- An unprotected menu is replaced outright by a later definition of the same kind (`menudef.cpp:752-759`).
- `AddOptionMenu` / `AddListMenu` insert at the end, or `BEFORE` / `AFTER` the item whose action name
  matches; if no item matches they insert at the end without an error (`menudef.cpp:820-852`).
- `Command` runs a console command, but only when the item is in the menu that is open
  (`optionmenuitems.zs:235-248`); `SafeCommand` asks first (`:287-297`). What commands are allowed is in
  `24_CVARS` §8.2.
- The stock install already has two mods adding menu rows this way: the cheat menu appends a submenu to
  `OptionsMenu` (`QuestZDoom:assets/mods/Ultimate-Cheat-Menu.zip:Menudef.txt:15`), and the laser sight does
  the same (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:menudef.txt:44`). Expect your row to share the
  page with theirs.

### 11.3 A custom item keyword — BUILDABLE, S

```
class OptionMenuItemRSMeter : OptionMenuItem
{
    CVar rsCv;
    OptionMenuItemRSMeter Init(String label, CVar cv)      // public Init: usable as keyword "RSMeter"
    {
        Super.Init(label, "");
        rsCv = cv;
        return self;
    }
    override bool Selectable() { return false; }
    override int Draw(OptionMenuDescriptor desc, int y, int indent, bool selected)
    {
        Menu.DrawOptionText(indent, y, Font.CR_GOLD,
            String.Format("%s: %d", mLabel, rsCv ? rsCv.GetInt() : 0), false, false);
        return indent;
    }
}
// MENUDEF:   RSMeter "Kills this run", "rs_kills"
```

The parser builds `OptionMenuItem` + keyword, finds a public `Init`, and fills `String` and `CVar`
arguments from the list (`menudef.cpp:1085-1091`, `:1110-1114`, `:1170-1181`). `Draw`, `Selectable` and
`Menu.DrawOptionText` are at `menuitembase.zs:37`, `:24` and `menu.zs:361`; `mLabel` is the base item's
label field, used by the stock menu at `optionmenu.zs:219`.

### 11.4 A fully scripted menu — EXISTS, S

Two ways to get a menu class of your own:

- `Class "RSMenu"` inside an `OptionMenu`, `ListMenu` or `ImageScroller` block: the block's items are
  handed to your subclass of that menu type (`menudef.cpp:1031-1040`, `:328`, `:1322`; created at
  `menu.cpp:533-543`, `:549-559`, `:565-573`).
- A subclass of `GenericMenu`, opened by class name with no MENUDEF at all (`menu.cpp:580-594`).

```
class RSCardMenu : GenericMenu
{
    int rsSel;

    override void Init(Menu parent) { Super.Init(parent); rsSel = 0; DontBlur = true; }

    override bool MenuEvent(int mkey, bool fromcontroller)
    {
        switch (mkey)
        {
        case MKEY_Up:    rsSel = (rsSel + 2) % 3; MenuSound("menu/cursor"); return true;
        case MKEY_Down:  rsSel = (rsSel + 1) % 3; MenuSound("menu/cursor"); return true;
        case MKEY_Enter: EventHandler.SendNetworkEvent("rs_pickcard", rsSel); Close(); return true;
        }
        return Super.MenuEvent(mkey, fromcontroller);      // MKEY_Back closes
    }

    override bool OnInputEvent(InputEvent ev)              // raw keys the table did not translate
    {
        if (ev.Type == InputEvent.Type_KeyDown && ev.KeyScan == InputEvent.Key_Pad_RTrigger)
            return MenuEvent(MKEY_Enter, true);            // trigger also selects
        return false;
    }

    override void Drawer()
    {
        int vw = 320, vh = vw * Screen.GetHeight() / Screen.GetWidth();
        for (int i = 0; i < 3; i++)
            Screen.DrawText(bigfont, i == rsSel ? Font.CR_GOLD : Font.CR_GRAY, 100, 60 + 30 * i,
                            String.Format("Card %d", i + 1),
                            DTA_VirtualWidth, vw, DTA_VirtualHeight, vh, DTA_KeepRatio, true);
        Super.Drawer();
    }
}
// Open with:  openmenu RSCardMenu      or      Menu.SetMenu('RSCardMenu');
```

The virtuals a mod overrides, and when each is called:

| Virtual | Called | Notes |
|---|---|---|
| `Init(parent, …)` | when the menu is created (`menu.cpp:538-542`, `:554-558`, `:587-591`) | the signature differs per base: `GenericMenu.Init(parent)`, `ListMenu.Init(parent, desc)`, `OptionMenu.Init(parent, desc)` |
| `MenuEvent(mkey, fromcontroller)` | for every translated key press and its repeats (`menu.cpp:849`, `:896-905`) | the main input route on Quest |
| `OnInputEvent(InputEvent)` | for raw key events the table did not translate (`menu.cpp:853`, `:293-306`) | `ev.KeyScan` holds the code; returning true or false, a key-down is eaten either way (`menu.cpp:853`) |
| `OnUIEvent(UIEvent)` | for GUI events: keyboard characters and mouse (`menu.cpp:638-704`, `:279-292`) | never called on Quest (§11.6) |
| `MouseEvent(type, x, y)` | from the default `OnUIEvent` (`menu.zs:226-263`) | never called on Quest |
| `TranslateKeyboardEvents()` | each keyboard GUI event (`menu.cpp:705`, `:415-426`) | return false to receive raw characters; irrelevant on Quest |
| `Ticker()` | once per tic while the menu is active (`menu.cpp:885-891`) | no drawing here (§4.1) |
| `Drawer()` | each frame (`menu.cpp:949-952`) | the clip rectangle is cleared after it (`menu.cpp:411`) |
| `OnReturn()` | when a child menu closes back to this one (`menu.cpp:355-362`) | |

`Key_Pad_RTrigger` is from `enum EDoomInputKeys` in `wadsrc/static/zscript/engine/inputevents.zs` (the
enum holding `Key_Pad_A` at `inputevents.zs:233`); `SendNetworkEvent` is `15_EVENTS` §5.12.

### 11.5 Opening a menu — EXISTS / BUILDABLE, S

| Route | How | Notes |
|---|---|---|
| Console command | `openmenu RSOptions` from a bind, a KEYCONF alias or a MENUDEF `Command` | runs `M_StartControlPanel` then `M_SetMenu` (`menu.cpp:1046-1055`); binds are `21_INPUT` §5 |
| From ui script | `Menu.SetMenu('RSOptions');` | `menu.zs:144`; native calls `M_SetMenu` only (`menu.cpp:601-608`), which activates the menu (`menu.cpp:486-488`) but does not reset held buttons or hide the console the way `M_StartControlPanel` does (`menu.cpp:435-454`) |
| From play code | see below | `SetMenu` is `clearscope`, so it compiles in play scope |
| Message box | `Menu.StartMessage(text, mode, command)` | `menu.zs:145`; mode 0 is yes/no (`messagebox.zs:252-270`) |

**From play code, safely.** Play code runs on every machine in a net game. `Menu.SetMenu` acts on the
local machine, so an unguarded call opens the menu for everybody. The engine's own comment at the
declaration says to check the player (`menu.zs:144`). Two correct shapes:

```
// A. Guard in play code. The menu is local state, so a consoleplayer test here cannot desync.
if (victim.PlayerNumber() == consoleplayer) Menu.SetMenu('RSCardMenu');

// B. Hand over to ui for one player (15_EVENTS §5.12).
EventHandler.SendInterfaceEvent(victim.PlayerNumber(), "rs_cards");
// ...in the handler, ui scope:
override void InterfaceProcess(ConsoleEvent e) { if (e.Name == "rs_cards") Menu.SetMenu('RSCardMenu'); }
```

The answer comes back through a network event sent from the menu (the `rs_pickcard` line in §11.4). Do not
write play state from the menu: it is `ui` (`menu.zs:96`).

Gotchas:

- In single player the game is paused while the menu is open (§11.1), so a "choose a card" menu freezes
  the action; in a net game it does not, and the player stands blind in front of a flat screen.
- An unknown name prints a message and closes all menus (`menu.cpp:597-598`).
- A list menu with `mAutoselect` set skips straight to an item (`menu.cpp:526-530`); mods cannot set it
  (`listmenu.zs:53`).

### 11.6 Menu input on Quest — exactly which controls do what

Traced through `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp` (short name below) and
`M_Responder` (`menu.cpp:615-877`). `21_INPUT` §9 and §11.1 state the same table; the lines were re-opened
for this report and agree, with the additions marked **new**.

**The path.** The Quest layer posts every control as a plain key event (`VrInputCommon.cpp:34-37`,
`m_joy.cpp:328-345`), whether or not a menu is open: only pose and movement handling is skipped in a menu
(`VrInputDefault.cpp:120-121`). The event loop offers each event to the console, then the menu, then the
game (`src/common/engine/d_event.cpp:91-102`). While a menu is active, `M_Responder` maps key codes to
menu keys with a fixed table (`menu.cpp:770-831`) and calls `MenuEvent`; held keys repeat
(`menu.cpp:845-848`, `:896-905`).

| Control (default right-handed scheme) | Key posted (`VrInputDefault.cpp`) | In a menu (`menu.cpp`) |
|---|---|---|
| Move stick (off hand) up / down | `KEY_JOYAXIS2PLUS` / `MINUS` (`:506-514`) | `MKEY_Up` / `MKEY_Down` (`:802`, `:810`) |
| Move stick left / right | `KEY_JOYAXIS1MINUS` / `PLUS` (`:486-494`) | `MKEY_Left` / `MKEY_Right` (`:818`, `:826`) |
| Turn stick (weapon hand) up / down | `KEY_JOYAXIS4PLUS` / `MINUS` (`:516-524`), **and** `KEY_MWHEELUP` / `DOWN` first (`:311-320`) | `MKEY_Up` / `MKEY_Down` (`:803`, `:811`); the wheel codes are not in the table |
| Turn stick left / right | `KEY_JOYAXIS3MINUS` / `PLUS` (`:496-504`); also `KEY_MWHEELLEFT` / `RIGHT` when `vr_snapTurn` is 0 (`:323-331`) | `MKEY_Left` / `MKEY_Right` (`:819`, `:827`) |
| A (weapon-hand button 1) | `KEY_PAD_A` (`:344-347`) | `MKEY_Enter` (`:775-776`) |
| B (weapon-hand button 2) | `KEY_PAD_B` (`:350-353`) | `MKEY_Back` (`:781-782`) |
| X (off-hand button 1) | `KEY_PAD_X` (`:419-422`) | `MKEY_Clear` (`:786-787`) |
| Weapon-hand thumb rest, touched | `KEY_JOY5` (`:362-365`) | `MKEY_PageUp` (`:790-792`) **new** |
| Same with weapon-hand grip held | `KEY_JOY6` (`:402-405`) | `MKEY_PageDown` (`:795-797`) **new** |
| Both grips, off-hand grip second, `vr_two_handed_weapons` off | `KEY_PAD_DPAD_UP` (`:480-483`) | `MKEY_Up` (`:800`) |
| Menu button (the code reads both hands; on Touch controllers only the left menu click is bound, `QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:363`) | `KEY_ESCAPE` (`VrInputDefault.cpp:48-49`) | no menu open: opens the main menu (`:857-864`). **Menu open: not in the table**, so it goes to `OnInputEvent` and is eaten (`:853`). It does not close a stock menu. **new** |
| Y, triggers, stick clicks, off-hand thumb rest, off-hand grip | `KEY_PAD_Y` (`:425-428`), `KEY_PAD_RTRIGGER` (`:338-341`), `KEY_LSHIFT` (`:413-416`), `KEY_ENTER` (`:356-359`), `KEY_SPACE` (`:431-434`), `KEY_JOY7` (`:437-440`), `KEY_PAD_RTHUMB` (`:442-445`) | not in the table: delivered to `OnInputEvent` only |
| Anything with the weapon-hand grip held (when `vr_secondary_button_mappings` is on) | the shifted codes: `KEY_JOYAXIS5`-`8` for the sticks (`:526-564`), `KEY_PAD_LTHUMB`, `KEY_BACKSPACE`, `KEY_TAB` … (`:375-407`, `:448-484`) | not in the table, except `KEY_JOY6` above. **Holding the grip disables stick navigation.** |

The hands swap with `vr_control_scheme`, the sticks with `vr_switch_sticks`, and scheme 11 swaps the face
buttons (`VrInputDefault.cpp:57-71`, `:83-106`); see `21_INPUT` §9.3.

**Things that follow, by code reading:**

- **No pointer.** Nothing in the Quest build posts a mouse or GUI event: the wrapper posts key events
  only (search: `grep -rn "EV_GUI\|D_PostEvent" QuestZDoom:Projects/Android/jni/QzDoom` finds nothing),
  the platform event pump and mouse-capture functions are empty (`src/posix/nosdl/i_input.cpp:34-52`), and
  the one VR path that posts GUI events is the desktop OpenVR file
  (`src/rendering/gl/stereo3d/gl_openvr.cpp:1506`). So `OnUIEvent`, `MouseEvent`, the back button graphic,
  wheel scrolling and `MouseWindow` never fire, and an event handler's `UiProcess` receives nothing on
  Quest either (`21_INPUT` §7.3, `15_EVENTS` §5.11). **A laser pointer for menus is a WALL**; missing
  piece: a translation from controller pose to `EV_GUI_MouseMove` and button events in the Quest layer.
- **No keyboard.** There are no `EV_GUI_Char` or `EV_GUI_KeyDown` events either. Unreachable on Quest:
  first-letter jump in option menus (`optionmenu.zs:210-226`), list-menu hotkeys (`listmenu.zs:154-157`),
  Y/N keys in message boxes (`messagebox.zs:203-223`), DEL to delete a save and N for a new one
  (`wadsrc/static/zscript/engine/ui/menu/loadsavemenu.zs:441-454`, `:577-588`), and typing in the console.
- **Message boxes close on any untranslated key.** `MessageBoxMenu.OnInputEvent` closes the box on any raw
  key-down (`messagebox.zs:234-242`). The turn stick posts a wheel code before its axis code (table
  above), so pushing the turn stick on a yes/no box closes it without answering; so do the triggers and
  the menu button. Use the move stick to change the selection, A to confirm, B to cancel
  (`messagebox.zs:250-271`). The same applies to a mod's `SafeCommand` prompt.
- **`m_blockcontrollers` locks a Quest player out.** With it on, every key code at or above
  `KEY_FIRSTJOYBUTTON` is eaten before the table (`menu.cpp:733`; `src/common/console/keydef.h:69`). All
  the navigating codes above are in that range. It is off by default (`menu.cpp:64`) and has a menu row
  (`menudef.txt:1082`).
- **A custom menu can use the untranslated keys** through `OnInputEvent` (§11.4), which is how the stock
  key-binding prompt reads raw codes (`optionmenuitems.zs:509-522`).

**Stock option controls on Quest:**

| Item | Works with controllers? | Why |
|---|---|---|
| `Submenu`, `Command`, `SafeCommand`, `Option`, `FlagOption`, `Slider`, `ScaleSlider` | yes | driven by `MKEY_Enter` / `Left` / `Right` |
| `Control`, `MapControl`, `DoubleControl` | yes | A opens the capture prompt, which takes the next raw key (`optionmenuitems.zs:479-522`); the menu button or `KEY_JOY2` cancels (`:518`); X clears a binding |
| `ColorPicker` | yes | its page is driven by menu keys (`wadsrc/static/zscript/engine/ui/menu/colorpickermenu.zs:133-188`) |
| `TextField`, `NumberField`, `CommandInput`, `PlayerNameField`, the option search field | yes, through the character grid (§11.7) | `optionmenuitems.zs:1129-1154` |
| `StaticText`, `StaticPatch`, `StaticTextSwitchable` | not selectable | |
| Hotkeys, mouse wheel, back button, save delete | no | see above |

Nothing in the stock option set needs a mouse outright. What a mod must avoid is its own reliance on
`OnUIEvent`, `MouseEvent`, hotkeys or typed characters.

### 11.7 Text entry on Quest — EXISTS (grid), S

There is no system keyboard: the wrapper and the Java activity have no key or text-input path (search:
`grep -rn "KeyEvent\|InputMethod\|showSoftInput" QuestZDoom:java QuestZDoom:Projects/Android/jni/QzDoom QuestZDoom:Projects/Android/AndroidManifest.xml`
finds nothing).

The engine's own on-screen grid does the job:

- `TextEnterMenu` shows a 13 by 5 grid (`textentermenu.zs:39-40`) over the characters at
  `textentermenu.zs:42`: capital letters, digits, common punctuation, space, backspace and an end cell.
  **No lower case.**
- The grid is on when the menu was opened from a controller or `m_showinputgrid` is 1 or more
  (`textentermenu.zs:66`), and any controller menu key turns it on (`:233-236`). Events from the Quest
  controllers count as "from controller" because only GUI events clear that flag
  (`menu.cpp:620`, `:638-640`).
- Stick moves the cursor, A types the cell or accepts on the end cell, X deletes, B aborts
  (`textentermenu.zs:225-304`).
- A mod opens it with `TextEnterMenu.OpenTextEnter(parent, font, initial, maxlen, showgrid)` and then
  `ActivateMenu()`; the parent menu receives `MKEY_Input` or `MKEY_Abort` and reads `GetText()`
  (`textentermenu.zs:91-108`; the stock field does exactly this at `optionmenuitems.zs:1131-1151`). Pass
  `true` for `showgrid`, or pass on `fromcontroller`.

So save names, player names and a `TextField` cvar can be entered on Quest, slowly and in capitals.
The stock grid cannot be given other characters (`Chars` is a constant and `Init` is private,
`textentermenu.zs:42`, `:61`), but a mod that needs lower case can write its own grid as a `GenericMenu`
driven by `MenuEvent` (§11.4): BUILDABLE, S.

### 11.8 Adding options to the VR options menu

The full walk-through (CVARINFO, the menu block, reading the cvar safely in play) is `24_CVARS` §15. The
HUD-side facts: `VROptionsMenu` is `protected` (`menudef.txt:2909`) and reached from `OptionsMenu`
(`menudef.txt:367`); its children are `VRHUDOptions` (`menudef.txt:2842`) and `VRWeaponOptions` (`:2876`),
both protected too, so `AddOptionMenu "VRHUDOptions" { … }` is the way to put a mod's HUD options beside
the player's `vr_hud_*` sliders. The cinema-mode page is hidden on Quest (§2.3).

---

## 12. Intermission, text screens, title, conversation, log: VR presentation only

Game flow and the classes' logic are `30_GAME_FLOW`; its §15 covers the same presentation rule screen by
screen. For presentation the rule in §2.3 covers all of them:

| Screen | Game state / mechanism | In the headset |
|---|---|---|
| Title picture and demo loop | `GS_DEMOSCREEN` page (`d_main.cpp:1134-1136`) | screen layer |
| Title map | `GS_TITLELEVEL`: rendered like a level (`d_main.cpp:1063`) but the VR test wants `GS_LEVEL` (`hw_openxrdevice.cpp:541`) | screen layer showing the title map's view; a bare `BaseStatusBar` is used (`shared_sbar.cpp:315-318`) |
| Stat screen (`StatusScreen` subclasses, picked by `statscreen_single/coop/dm`) | a `ScreenJob` (`wadsrc/static/zscript/ui/statscreen/statscreen.zs:43`), drawn at `d_main.cpp:1138-1141` | screen layer |
| Intermission text, end-game text, cast call, cutscenes | `IntermissionScreenJob` and the other screen jobs (`wadsrc/static/zscript/ui/intermission.zs:16`, `wadsrc/static/zscript/engine/screenjob.zs:2-316`) | screen layer |
| Full console | `GS_FULLCONSOLE` (`d_main.cpp:1127-1132`) | screen layer; no way to type on Quest |
| Conversation (Strife dialogue, USDF) | a `ConversationMenu` with `menuactive = MENU_OnNoPause` (`src/p_conversation.cpp:409-435`) | screen layer over a flat view of the level; the game keeps running behind it in the cases `p_tick.cpp:59-61` allows |
| Log text, subtitles, popups | status bar (`shared_sbar.cpp:1118-1164`, `:1238`) | HUD quad, with the backdrop problem of §4.3 |
| Pause sign | `d_main.cpp:1153-1181` | HUD quad (only drawn when no menu is open) |
| Level-change wipes | not started in VR: the start screen is only captured when `vr_mode` is 0 or `vid_rendermode` is not 4 (`d_main.cpp:1018-1046`, test at `:1020`) | none |

Design notes that follow:

- Every one of these is **comfortable** (a still screen in space) but **not immersive**. A mod that wants
  an in-world score tally has to build it from actors before the level ends.
- Content is laid out for a 4:3 or wider screen and is fitted by width into a canvas that is taller than
  wide (§2.5), so there are empty bands above and below. A custom `StatusScreen` or `ScreenJob` can lay out
  for the real aspect with `Screen.GetAspectRatio()`.
- Input on these screens is key events again; which controller keys advance or skip each screen is
  `30_GAME_FLOW` §15.4.
- The controller poses are not copied to the pawn on any screen-layer row of this table: that block runs
  only when `gamestate == GS_LEVEL && menuactive == MENU_Off` (`hw_openxrdevice.cpp:568-610`). Whenever
  the render camera is a player's pawn, the base set-up that runs first (`hw_openxrdevice.cpp:523`,
  `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:432-447`) overwrites the pose fields each frame with
  the body-centred fallback of §11.1. `30_GAME_FLOW` §15.2 now says the same (see "Conflicts").

---

## 13. The automap in VR — EXISTS, S

- The automap is ordinary 2D: it is queued first in the level's 2D list (`d_main.cpp:1081-1084`) and fills
  its background with `ClearRect`, an ordinary command (`src/am_map.cpp:1583-1597`, `:3329`). So it is on
  the HUD quad, not the screen layer; the game keeps running and the world stays visible around the quad.
- While `automapactive` is set and `vr_automap_use_hud` is false, the quad uses the `vr_automap_*` cvars
  instead of `vr_hud_*` (`hw_openxrdevice.cpp:262-266`): scale 0.4, distance 1.0, swing 13 degrees, stereo
  1.0, pitch fixed, roll fixed (`hw_vrmodes.cpp:139-145`). That is a quad 0.8 m by 0.96 m at 1 m: 44 by 51
  degrees.
- **The switch applies to the whole 2D list**, because there is one projection per frame (§2.4). With the
  map up, the status bar, HUD messages, notify lines and `RenderOverlay` draws all move to the bigger
  automap quad and get larger with it.
- Overlay mode (`am_overlay`, `src/am_map.cpp:159-165`) keeps `viewactive` true, so HUD messages flagged
  `HUDMSG_NotWithOverlayMap` hide and the others stay (`shared_sbar.cpp:1046-1053`).
- A status bar draws the map's text through `DrawAutomapHUD` (`statusbar.zs:713`), and the alt HUD through
  `DrawAutomap` (`alt_hud.zs:960`). `automapactive` and `viewactive` are readable in ui code
  (`wadsrc/static/zscript/doombase.zs:11-12`).
- Toggled by `togglemap` (`src/am_map.cpp:261-265`), which the Quest defaults bind to a controller button
  (`21_INPUT` §9.4).
- **As a HUD element for a mod:** a mod cannot draw into the map's coordinate space from script (no
  automap drawing API is declared in `wadsrc/static/zscript`; search:
  `grep -rn "automap" wadsrc/static/zscript/engine wadsrc/static/zscript/doombase.zs` finds only the two
  globals). It can draw over it from `RenderOverlay` or `DrawAutomapHUD`, in canvas coordinates.

---

## 14. "I want to show X to the player in VR": the ways, ranked

Ranked by how well the result works in a headset, best first within each kind. "Lands" is from §2;
"cost" is the Quest cost of drawing it, from the code.

| I want to show… | Way | Lands in the headset | Cost | Verdict |
|---|---|---|---|---|
| A value the player glances at (health, ammo, heat) | 1. In-world panel on the hand from pre-made frames or skins (§10.4, `11_HUD_MODELS` §4.1) | on the main hand, in the world | S | BUILDABLE; the VR-native answer |
| | 2. The same panel with a ZScript canvas skin (§10.3) | on the hand | S-M | only after the device check in "Not settled" 1 |
| | 3. ZScript status bar or `RenderOverlay` text at a chosen scale (§4.2, §5.2) | HUD quad | S | EXISTS; readable if you scale it yourself |
| | 4. SBARINFO (§5.5) | HUD quad | S | EXISTS; no scale control |
| | 5. Alt HUD subclass (§6) | HUD quad, only if the player enabled the alt HUD | S | EXISTS; not dependable |
| A short event message ("COMBO x5", "KEY FOUND") | 1. A world-space actor or sprite near the event (`12_MODEL_LOOKS` §13) | in the world | S | BUILDABLE |
| | 2. `HUDMessageBase` subclass or `RenderOverlay` banner at a chosen scale (§7.1) | HUD quad | S | BUILDABLE |
| | 3. ACS `HudMessage` with `SetHudSize` (§7.1) | HUD quad | S | EXISTS |
| | 4. `A_Print` / `Console.MidPrint` (§7.2) | HUD quad, small | S | EXISTS; small unless the status bar takes it over |
| | 5. `Console.Printf` notify line (§7.3) | HUD quad corner, very small | S | EXISTS; treat as a log, not a message |
| A hit, low-health or pickup flash | 1. `Screen.Dim` over the whole canvas (§4.3) | the whole view, both eyes | S | EXISTS |
| | 2. Post-process shader (`12_MODEL_LOOKS` §12) | the whole view | M | EXISTS |
| Where the gun points | 1. World-space laser or dot from the hand pose (§8.1) | in the world | S | BUILDABLE; one ships with the stock install |
| | 2. 2D crosshair | nowhere | — | WALL in VR |
| A marker on a thing in the world | 1. An actor, particle or model at the thing (`15_EVENTS` §5.10) | in the world | S | BUILDABLE |
| | 2. `Screen` drawing at a projected position | — | — | WALL: no projection, and the quad is head-locked |
| A choice (upgrade, dialogue, shop) | 1. In-world objects the player touches or shoots (`06_GRAB_INTERACTION`) | in the world | M | BUILDABLE |
| | 2. A menu: MENUDEF or `GenericMenu` (§11) | flat screen layer; pauses single player | S | EXISTS; reliable, not immersive |
| | 3. A HUD-quad list driven from `InputProcess` (`15_EVENTS` §5.11) | HUD quad; game keeps running | S | BUILDABLE; you write focus and repeat yourself |
| Settings | MENUDEF option page linked from the VR options menu (§11.8, `24_CVARS` §15) | flat screen layer | S | EXISTS |
| Text the player types | `TextEnterMenu` grid (§11.7) | flat screen layer | S | EXISTS; capitals only |
| A long text (briefing, lore) | 1. `ImageScroller` or a `GenericMenu` page (§3.10) | flat screen layer; largest, sharpest text | S | EXISTS |
| | 2. The log popup (§7.4) | HUD quad, backdrop misplaced | S | EXISTS |
| End-of-level results | Stat screen class (§12) | flat screen layer | S | EXISTS |
| A map | The stock automap (§13) | its own larger HUD quad | S | EXISTS |
| A full-screen picture or fade | `Screen.Dim` for colour; a texture needs the HUD quad or a menu | whole view (colour) / quad or screen layer (image) | S | a full-view image is a WALL from 2D; use a post-process shader |

---

## 15. Netplay and save games

- **Everything in this report is local.** HUD, status bar, menus and canvases are per machine. The status
  bar is attached to the console player (`shared_sbar.cpp:380`); `CPlayer` is who it shows.
- **ui code reads, never writes, play state.** `StatusBarCore`, `HUDMessageBase`, `AltHud`, `Menu` are `ui`
  (`statusbarcore.zs:7`, `statusbar.zs:98`, `alt_hud.zs:34`, `menu.zs:96`). To act on the game from a HUD
  or menu, send a network event (`15_EVENTS` §5.12). The scope rules are `14_ZSCRIPT_LANGUAGE` §8 and
  `22_NETPLAY_SYNC` §4.
- **Do not branch play logic on HUD cvars** (`hud_althud`, `screenblocks`, `vr_hud_*`): they differ per
  machine (`22_NETPLAY_SYNC` §3.6).
- **`Menu.SetMenu` from play code** needs the `consoleplayer` guard or `SendInterfaceEvent` (§11.5).
- **Menus do not pause a net game** (`p_tick.cpp:59`).
- **Hand and head poses in HUD code:** a HUD that reads `AttackPos` or `OffhandPos` reads the console
  player's pawn in ui scope, after the tic. In a net game that pawn is the predicted one
  (`22_NETPLAY_SYNC` §8); on the first tic after a load no frame has rendered yet and the pose fields hold
  what the load left there (`23_SAVEGAMES` §9.2). While a menu is open, and in every state other than
  `GS_LEVEL`, the controller poses are not copied to the pawn (`hw_openxrdevice.cpp:568-610`); the fields
  hold the body-centred fallback described in §11.1. A HUD should tolerate stale or fallback poses.
- **Saves.** HUD messages attached to the status bar are written to the save (`shared_sbar.cpp:1325-1328`;
  `HUDMessageBase` serializes its list link and id, `hudmessages.cpp:64-69`). A ZScript message subclass
  therefore needs save-safe fields (`23_SAVEGAMES` §4). The status bar object itself is created fresh
  (`shared_sbar.cpp:304-382`), so keep nothing in it that must survive a load. Canvas pixels are not saved
  (§10.1). Menus are not saved.

---

## 16. Quest standalone cost (from the code, not measured)

| Thing | What the code does | Cost |
|---|---|---|
| Any 2D draw | one command in a list; the list is replayed **twice per eye** in VR (the "outside" pass and the main pass, `gl_postprocess.cpp:130-145`), and the vertex buffer is uploaded on each replay (`hw_draw2d.cpp:101-103`) | S per element; keep the list short |
| Text | one quad per glyph in the same list | S; long paragraphs every frame add up |
| ZScript status bar | VM call per frame for `Draw`, per tic for `Tick` (`shared_sbar.cpp:1106-1113`, `:729-736`) | S |
| SBARINFO | native command tree walked per frame (`sbarinfo.cpp:1055-1137`) | S |
| `RenderOverlay` / `RenderUnderlay` | one VM call per handler per frame | S |
| HUD messages, notify | list walk per frame; `BreakLines` only when text or size changes (`hudmessages.cpp:306-330`) | S |
| `BreakLines` every frame in script | allocates a `BrokenLines` object each call (`base.zs:671`) | S-M; cache it |
| Canvas repaint | one off-screen pass per changed canvas per frame, before the scene (`hw_entrypoint.cpp:376-389`) | S-M; repaint on change only |
| Menu open | scene still rendered per eye in a level, then one quad layer submitted (`TBXR_Common.cpp:2150-2180`) | no saving over play |
| Stencil, shapes | same list; a `Shape2D` keeps its own vertex buffers (`hw_draw2d.cpp:222-238`) | S |
| Font folder with many glyphs | one texture per glyph, loaded on first use | S at draw, M memory for large fonts |

---

## The walls (what needs an engine change)

| Wall | Missing piece (citation) | Best stock workaround |
|---|---|---|
| 2D crosshair in VR | `DrawCrosshair` returns when the VR mode is active (`shared_sbar.cpp:999-1003`) | world-space aim marker from the hand pose (§8.1) |
| Move, resize or split the HUD quad from a mod; attach 2D to a hand | one projection for the whole 2D list, built only from player cvars (`hw_openxrdevice.cpp:268-316`, `gl_postprocess.cpp:138-143`) | in-world panel (§10) |
| Per-eye or world-anchored 2D | no per-eye hook and no projection in script (`15_EVENTS` §5.10) | actors, particles, models |
| Translucent backdrop that lines up on the HUD quad using `Dim` | `Dim` is forced into the outside-2D pass in VR (`v_draw.cpp:1740-1742`) | `Clear`, a translucent texture, or `DrawShapeFill` (§4.3) |
| Clip rectangles on the HUD quad | scissor is applied in buffer pixels, not through the HUD projection (`hw_draw2d.cpp:141-158`) | crop the source rectangle instead (§4.4) |
| `Canvas.Dim` on Quest | outside-2D commands are skipped in the canvas pass (`hw_draw2d.cpp:125-132`, `hw_entrypoint.cpp:384`) | `Canvas.Clear` or a texture |
| Canvas drawing in VR at all (by code reading; see "Not settled" 1) | viewport and projection are not set for a canvas when the VR mode is active (`hw_draw2d.cpp:66-72`) | pre-made frames and skins (§10.4) |
| Pointer or laser in menus on Quest | no mouse or GUI events are posted (`src/posix/nosdl/i_input.cpp:34-52`; wrapper search in §11.6) | key-driven menus; in-world buttons |
| Keyboard input on Quest (hotkeys, console typing) | no character events (§11.6) | `TextEnterMenu` grid (capitals only, `textentermenu.zs:42`); `CommandInput` row; lower case through a mod's own grid menu (§11.7) |
| Menu on the HUD quad or in the world | any open menu switches the screen layer on (`hw_openxrdevice.cpp:541-549`) | a HUD-quad list driven from `InputProcess`, or in-world objects |
| Size or distance of the screen layer | fixed in the wrapper (`TBXR_Common.cpp:2168-2177`, `QzDoom_OpenXR.cpp:112-115`); the `vr_overlayscreen_*` cvars are unread on Quest (§2.3) | design menus to read at 53 by 59 degrees |
| Native fade / type-on HUD messages from ZScript | `DHUDMessage` and its subclasses have no ZScript declaration (`hudmessages.cpp:54-58`; `statusbar.zs:98-103`) | subclass `HUDMessageBase`, or ACS `HudMessage` |
| Run an SBARINFO bar and a ZScript bar together | one status bar object; the choice is by load order (`shared_sbar.cpp:321-349`) | port the SBARINFO layout to ZScript |
| Notify hook without owning the status bar | `ProcessNotify` / `ProcessMidPrint` are virtuals of the one status bar (`statusbar.zs:233-235`) | draw your own messages instead of printing |
| Drawing into the automap's map space | no script API (§13) | draw over it in canvas space |
| A canvas as a real sprite frame | canvas textures are wall-type textures (`animations.cpp:739`) | one-quad model with the canvas skin |

---

## Not settled

Each item names the test that would settle it. All are device checks unless stated.

1. **Does a `Canvas` draw correctly on Quest?** Code reading says the canvas pass runs without its own
   viewport or projection (§10.2). Test: `canvastexture RSCAN 256 256`; each tic `Clear` it red and draw
   one white `DrawLine` from corner to corner; use it as a model skin or wall texture; look at it in the
   headset on both render backends (`vid_preferbackend` 0 and 2). Also draw a `Canvas.Dim` and confirm it
   is missing.
2. **Where exactly `Screen.Dim` rectangles land in play.** Test: from `RenderOverlay`, `Dim` the left half
   of the canvas green and `DrawText` a label at the canvas centre; note whether the green covers half the
   whole view while the label sits on the quad.
3. **Do clipped draws break on the HUD quad?** Test: the Hexen or Heretic status bar at `screenblocks` 10
   (life chain, bars), and a `DrawBar` at half value near a canvas corner from a mod bar.
4. **Direction of `vr_hud_rotate` and sign of `vr_hud_stereo`.** The matrix order says "below the line of
   sight" and "nearer than the quad distance for values above 1" (§2.4). Test: set each to an extreme and
   look.
5. **The real canvas size and eye field of view** on Quest 2, 3 and Pro. They come from the runtime, not
   from source. Test: `Console.Printf("%d x %d", Screen.GetWidth(), Screen.GetHeight())` on each headset
   with and without a profile's `--supersampling 1.0`. All pixel examples in §2.5 scale from this.
6. **Legibility thresholds.** §2.5 gives angles and buffer pixels, not what a person can read through the
   lenses. Test: a chart of `smallfont` and `bigfont` at virtual widths 200 to 640 on the HUD quad.
7. **Whether the menu button closes a stock menu.** Code reading says it is eaten (§11.6). Test: open
   Options, press the menu button.
8. **Whether the turn stick dismisses yes/no boxes** (§11.6). Test: Quit Game, push the turn stick up.
9. **What the title map and a conversation look like on the screen layer**, and whether the flat view
   behind a menu is comfortable while the game runs (net game, conversation).
10. **Changing `vid_scalemode` or `vid_scalefactor` in VR.** The scale table would change the canvas size
    but the VR mode forces the viewport to the eye buffer (`r_videoscale.cpp:157-169`,
    `hw_openxrdevice.cpp:391-403`). Not traced; test by setting `vid_scalefactor 0.5` and reading the
    canvas size.
11. **Font folder sheet fonts (`CellSize`)**: the layout rules of `ReadSheetFont` were not read for this
    report (`font.cpp:193-196` only shows the branch). A source read would settle it.
12. **Each SBARINFO command's exact argument order** other than `drawnumber` (§5.5). A source read of each
    `Parse` at the lines in §3.6 would settle it.
13. **What the pose fields hold while a menu or cutscene is up.** Code reading says the body-centred
    fallback of §11.1, not the last hand pose. Test: in a net game (menus do not pause), log
    `players[consoleplayer].mo.AttackPos` from `WorldTick` before and while the options menu is open,
    with the hand held far from the body.

---

## Conflicts with other reports

1. **`12_MODEL_LOOKS` §11 and §0 row 22 label a ZScript canvas as a model skin "EXISTS", and
   `11_HUD_MODELS` §4.1 step 7 says there is "no script route to draw text onto a HUD model".** This
   report finds: the API route exists (`base.zs:325`, `:522-549`), so the second statement is too strong
   as written; but the canvas replay in VR skips the viewport and projection set-up and drops `Dim`
   (`hw_draw2d.cpp:66-72`, `:125-132`; `hw_entrypoint.cpp:377-389`), so the first statement is unproven on
   Quest. Neither report cites `hw_draw2d.cpp`. `16_RENDERING_WORLD` §15 makes the same "canvas is the way
   to draw 2D into the world" statement and is affected the same way. Until "Not settled" 1 is run, treat
   the canvas skin as unverified in VR.
2. **`15_EVENTS` §5.10**: no conflict. It now states the `Dim` exception (every `Dim` is drawn full-eye,
   `v_draw.cpp:1740-1742`, `gl_postprocess.cpp:133-137`), which agrees with §4.3 here. Addition only: it
   does not mention that clip rectangles are not projected with the HUD quad (`hw_draw2d.cpp:141-158`; §4.4).
3. **`21_INPUT` §11.1** says "the menu button's `Escape` opens the main menu when none is open" and stops
   there. Addition, not contradiction: with a menu open the same key is outside the controller table and
   is eaten (`menu.cpp:770-831`, `:853`), so it does not close the menu; and it, the triggers and the turn
   stick's wheel code close a message box (`messagebox.zs:234-242`). The section also omits that the
   weapon-hand thumb rest pages up (`KEY_JOY5`, `VrInputDefault.cpp:362-365`, `menu.cpp:790-792`).
4. **`24_CVARS` §10**: no conflict. Its rows for `vr_overlayscreen` and the five `vr_overlayscreen_*`
   cvars say "No Quest reader", which is what §2.3 here finds independently
   (`QzDoom_OpenXR.cpp:107-110`; `mobile/Android_src.mk:557-565`).
5. **`30_GAME_FLOW` §15.5**: no conflict now. Its row "A mod menu that only handles mouse clicks or typed
   keys" says B closes the menu through `MKEY_Back` and the menu button does not, because its raw
   `Escape` is eaten while a menu is open and `WantEscape` is null (`d_main.cpp:3774`). That is what §11.6
   here finds (`menu.cpp:770-831`, `:853`; slot declared at `src/common/engine/i_interface.h:49`). By code
   reading; "Not settled" 7 is the device check. Its flat-screen rule for every non-level state and for
   any open menu agrees with the source (`hw_openxrdevice.cpp:541-549`).
6. **`30_GAME_FLOW` §15.2**, column "Hands": no conflict now. It says "not tracked" on the flat-screen
   rows and that the base `SetUp` still writes the body-centred fallback into the hand fields every frame
   while a player pawn is the camera, which is §11.1 here (`hw_openxrdevice.cpp:523`, `:568-610`;
   `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:432-447`). By code reading; a device check is
   "Not settled" 13.
7. **`17_PARTICLES_FX` §7.2-§7.4, `21_INPUT` §7.3 and §9, `24_CVARS` §15**: no conflict. Their facts on
   full-eye `Dim` and blends, `A_ZoomFactor`, `UiProcess` on Quest, the controller key table and adding
   rows to the protected VR menus agree with this report's own reading.
8. **`_BASELINE_FACTS.md`**: no conflict found.
