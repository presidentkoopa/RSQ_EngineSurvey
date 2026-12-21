# 11. World drawing: beams, panels, marks and the finishing touches

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 (`292cf42`).
**Question answered:** what can REMA paint into the world, who uses it, what does each part add to the program that colours every dot,
and what could go?

**Checked:** the source of beams, drawn lines, light cones, in-world panels, painted shapes, stamps, the tornado, the heatmap, the scope
camera, mirrors and portals, and the order of the finishing passes. One thing was **run**, away from the game: the main drawing program
was rebuilt with each effect taken out, using the engine's own shader compiler. **Not checked:** the game was not started and nothing was
timed in a headset. **Added later the same day:** three of the faults below were then tried on a test engine (REMA built from `85cf93fd`, one
flat screen, no headset). Where it says **seen**, that is where. Smoke, fire volumes, heat shimmer, flash blindness and particles are in `10`. Bloom and Radiance's use of all this are in
`08`. The laser sight is in `03`.

**Short names:** `hw_drawinfo.cpp`, `hw_sprites.cpp`, `hw_portal.*`, `hw_skyportal.cpp`, `hw_sdffont.cpp` and `rs_handcam.cpp` are in
`src/rendering/hwrenderer/scene/`, `hw_entrypoint.cpp` in `src/rendering/hwrenderer/`. `hw_postprocess.*` and `hw_postprocess_cvars.cpp` are in
`src/common/rendering/hwrenderer/postprocessing/`. `hw_cvars.cpp`, `hw_viewpointuniforms.h`, `hw_renderstate.h`, `hw_shaderpatcher.cpp`,
`hw_drawnlinebuffer.*` and `hw_effectsgovernor.*` are in `src/common/rendering/hwrenderer/data/`. `vmthunks.cpp` is in `src/scripting/`,
`g_levellocals.h`, `p_setup.cpp`, `p_tick.cpp` and `p_saveg.cpp` in `src/`. `main.fp` is `wadsrc/static/shaders/glsl/main.fp`, `doombase.zs` is
`wadsrc/static/zscript/doombase.zs`.

---

## In plain words

1. This is REMA's paint box: glowing beams, tracers, flashlight cones, floating panels you can touch, marks on walls, a scope you can look
   through. Most of it is good, and most of it is off until a mod asks.
2. **The game crashes when it saves while a floating panel is up**, unless that panel is stuck to something. The autosave on a new map
   does it too. **Seen**, every time. One-line fix, and the first thing to fix in this report.
   **Your flashlight beam also goes wrong when a mirror, a portal or a skybox is on screen.** The cone in the air is drawn from the mirror's
   point of view, not yours. **Seen**: with a mirror in the room, the cone was gone. Small fix.
3. **Drawing both eyes in one go has the same hole.** Both eyes would get the left eye's cone. That must be fixed before you turn it on.
4. **Floating panels follow you to the next map** and hang there. Nothing clears them. **Seen.**
5. **The heatmap wipes itself** if it is told to fade. The fade uses the time since the game started, not since the last frame.
6. **The extra size of the main drawing program is now counted.** The biggest parts are the fog, the sweeps, the wall stamps and the beams.
7. **The extra glow and the sweeps (cut line W) are a fifth of that program**, and nearly all of the five-times-bigger note from report 12.
8. The painted shapes, the tornado and the heatmap have no user in anything I read. Together the first two are a tenth of the program.
9. There is a cheaper way to draw beams, already built. It is switched off, waiting for you to compare the two in the headset.
10. Playing together is safe here, with one rule: a mod must not decide anything from where a panel is touched. Menus are fine.

---

## The table

| Feature | What it does | Who uses it | On by default | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1.1 Beams | 128 glowing lines that light walls and fog | The engine's grab lasers and laser kit | Only when asked | LOCAL | Every dot asks every live beam | 1.2, 08 §4.2 | **KEEP**, move to 1.2's drawing |
| 1.2 Drawn lines | 8,192 cheap glowing lines | RS_Ballistics tracers | Only when asked | LOCAL | Only near the line | 1.1 | **KEEP** |
| 1.3 Light cones | 32 beams of dusty light | Radiance torch, RS_Ballistics flashes | Only when asked | LOCAL | One full-screen pass per cone | Smoke light (`10`) | **KEEP**, fix §1.3 |
| 1.4 Beam outlines | A ring of beams that rises | No caller found in the engine or the three mods | No | LOCAL | - | 1.1 | **CUT?** (part of **E**) |
| 2 In-world panels | Text, numbers, plates and shapes that hang in the world | Other mods | Only when asked | **RISK**, §2 | One draw per part | - | **KEEP** |
| 3.1 Painted shapes | Discs, rings, crosses on floors and walls, or standing in the air | No caller found in the engine or the three mods | Only when asked | LOCAL | Every dot asks every live shape | 3.2 | **CUT?** (**AB**) |
| 3.2 Surface stamps | 64 hit marks that bloom and fade | RS_Ballistics | Only when asked | LOCAL | Every dot asks every live stamp | 3.1, wall damage (`10`) | **KEEP** |
| 3.3 Tornado | A funnel of mist | Other mods; no caller found in the engine or the three mods | Only when asked | LOCAL | A walk along every sight line | Fog, smoke | **CUT?** (**AA**) |
| 3.4 Heatmap | Paints the floor where the fighting was | No caller found in the engine or the three mods | Only when asked | **RISK**, §3.4 | One pass | - | **CUT?** (**AC**), or fix |
| 4 Floor glow, extra wall glow, sweeps | Radiance's glow | RS_Radiance | Only when asked | LOCAL | §4 | GlowInTheDark (S1) | Cut line **W**, counted |
| 5 Scope camera | A live picture inside a gun's scope | Selaco's rifle | Yes, but draws only when you look in | LOCAL | One more view of the world | Camera textures | **KEEP** |
| 6 Mirrors and portals | Glow in front of mirrors, a cap, deeper portals for Eternity maps | Everybody; Eternity maps | Yes | SYNCED | Small | - | **KEEP** |
| 7.1 Mod screen shaders | More things a mod's screen effect can read | Selaco, other mods | Only when asked | LOCAL | The mod's own | - | **KEEP** |
| 7.2 Softer whites | Bright spots roll off instead of clipping | A menu choice | No | LOCAL | One pass | Five older curves | **KEEP** |
| 7.3 Effects governor | Trims effects when frames run late | Everybody on Vulkan | **Yes** | LOCAL | None | - | **CORE** |
| 7.4 Sprite outline | A coloured edge round a thing | Not followed (§12) | Only when asked | LOCAL | Extra reads on that thing | - | **KEEP** |

---

## 1. Light in the air

### 1.1 Beams

A script takes a slot with `Level.ClaimBeam`, then sets the two ends (`doombase.zs:2387`, `:2343`). There are 128 slots
(`g_levellocals.h:3203`). A beam can ride a hand, or two points of a moving model, at frame speed (`hw_drawinfo.cpp:280-292`).

Every dot on the screen then runs two loops over the live beams: one for light on the surface (`main.fp:2297`), one for the glow in the air
(`main.fp:2386`). With no beam both stop at their first line (`main.fp:2300-2301`). With a few beams this is fine. With a hundred, every dot
in both eyes pays a hundred times.

**The cheaper way is built.** `r_beams_drawn` sends the glow down the drawn-line path, "the same maths, run only near each line", and keeps
the light on walls as it is (`hw_cvars.cpp:457-478`). It is off and forgets itself when you quit, on purpose, so that you can compare the
two (`hw_cvars.cpp:466-468`). **Worth ten minutes in the headset.** If they look the same, make it the normal way.

### 1.2 Drawn lines

8,192 lines (`hw_cvars.cpp:500-503`), each a thin box, so only the dots inside it cost anything. RS_Ballistics' tracers use them. The number is
fixed on purpose, so two players cannot have different limits (`hw_cvars.cpp:494-499`).

**They do not show in mirrors or through portals.** The draw is for the main view only (`hw_drawinfo.cpp:4111-4117`). Beams do show there.

### 1.3 Light cones

The flashlight's beam in dusty air. 32 slots (`g_levellocals.h:2074`). Each live cone is one full-screen pass that is added on top
(`hw_postprocess.cpp:128-157`), 24 steps a dot by default (`hw_drawinfo.cpp:88`).

**The fault.** The cone is worked out for one viewpoint and put in one shared list (`hw_drawinfo.cpp:3204`, `:3300`). That happens inside
`RenderScene` (`hw_drawinfo.cpp:3902`), which runs for your view **and again for every mirror, portal and skybox**: your view first
(`hw_drawinfo.cpp:4610`), then the portals (`:4672`), and each of them draws a scene of its own (`hw_portal.h:191`). Each one empties the list
and fills it for **its own** viewpoint. The cones are painted at the very end, over your eye (`hw_postprocess.cpp:3657`). So the last
mirror wins, and your cone is drawn as that mirror would see it: wrong place, or gone. A plain sky is fine. A skybox is not.

**Seen on the test engine.** One room, one fixed cone, one picture without a mirror and one with. Without: a bright cone. With one wall turned into a mirror: no
cone at all. With the mirror still there and its view switched off (`gl_max_portals 0`): the cone is back.

The newer effects do not have this. Heat, ripples, smoke and fire set themselves up once, before the scene, "so no portal view reaches them"
(`hw_drawinfo.cpp:4815-4828`). **The fix is to move two lines to the same place.** The heatmap has the same fault (`:3903`).

**The same fix must also cover both eyes in one pass.** There, the cone reads one eye's numbers (`hw_drawinfo.cpp:3197`, `:3237-3240`), which are the
left eye's (`:3489`). Both eyes would get the left eye's cone. Report `12` §2 listed the effects that are ready for that mode. This one is not.

---

## 2. In-world panels

Flat pieces in the world: a plate, a picture, a number, text, a ring, a bar, a 16-segment display, and ten neon shapes
(`g_levellocals.h:115-220`). They can hang still, follow a thing, sit in front of your face, or ride your hand. A hand can touch them
(`doombase.zs:1627`) and a laser can point at them (`:1621`). For VR menus this is the right tool.

- Placed at frame speed, so a panel on your gun does not swim (`hw_drawinfo.cpp:3716-3740`).
- Meant to be saved with the game (`p_saveg.cpp:1154-1157`), and that is where it crashes. See below.
- No limit on how many, unless you set one (`hw_drawinfo.cpp:3633-3634`).
- Eight drawing programs were added for them, built for everybody (`hw_shaderpatcher.cpp:302-327`). Each holds the whole main program (`12` §7).

**They crash the save.** Each panel has a note of the thing it is stuck to. For a panel that is stuck to nothing, that note is never written: the field has no starting
value (`g_levellocals.h:459`), and only the "attach" call fills it in (`vmthunks.cpp:3237`). The save then writes it out as if it pointed at something
(`p_saveg.cpp:108`). Tried with four kinds of panel: text, plate and short-lived all crashed the engine at the save, every time. The attached one saved fine. A game without
panels saved fine. Arriving on a new map saves by itself, so walking through an exit is enough. **Online, a late joiner and a repair both use the same save.** What an unwritten
field holds is luck, so another build may get away with it for a while.

**They outlive the map.** Beams, cones, sweeps, shapes and stamps are cleared when a map ends (`p_setup.cpp:370-424`, `:454-531`). Panels are not. The only thing in the
engine that empties the list is the console command `bb_clear` (`p_tick.cpp:654`). A panel stuck to a monster goes with the monster
(`p_tick.cpp:337-347`). One that stands in the world does not. Even one with a short life stays: its birth is on the old map's clock, the new
clock starts at zero, so its age is below zero (`p_tick.cpp:352-357`).

**Netplay.** Drawing them is safe. **Asking them is not.** Where a hand-held or face-held panel "is" comes from where this PC last drew it
(`vmthunks.cpp:3084`), and from this PC's own player (`g_levellocals.h:582-590`). The question also reads this PC's head (`vmthunks.cpp:8307`). So two PCs can
get two answers. Safe use: the player's own PC asks, then sends a net event. Report `06` §2.10 had half of this (the size settings).

---

## 3. Marks

### 3.1 Painted shapes

128 slots (`g_levellocals.h:2598`), seven kinds, on floors, walls or standing in open air (`doombase.zs:2040`). They can spin, grow, split down the
middle and hang from each other. Clever, whole, and **no caller found in the engine's scripts, RS_Avatar, RS_Radiance or RS_Ballistics**.

Off, they cost one test each (`main.fp:1574`, `:1855`). They also hold 10,240 bytes of the per-view block (`hw_viewpointuniforms.h:375-392`), which report `12` §6
found nearly full.

### 3.2 Surface stamps

64 marks that spread over whatever they land on (`g_levellocals.h:2690`). RS_Ballistics uses them for hits. When all 64 are busy the most
finished one is reused (`g_levellocals.h:2726-2733`). They age with the game clock, so slow motion slows them (`p_tick.cpp:1002-1014`).

**This is a big piece of the main program for 64 small marks**: 13% (§4). They could be drawn as small patches, the way drawn lines are.

### 3.3 The tornado

One funnel of mist (`doombase.zs:1973`), worked out along every sight line (`main.fp:3167`). The hand-off says other mods use it. No caller found in the engine
or the three mods. The newer smoke could make a funnel without touching the main program.

### 3.4 The heatmap

A 256 by 256 grid laid over the map (`g_levellocals.h:4145`). Scripts add heat where something died, and the floor glows there.

**The fade is broken.** Each frame it takes away `HeatDecay * screen->FrameTime * 0.001` (`hw_drawinfo.cpp:3339`). `FrameTime` is not the
length of a frame. It is the time since the game started (`src/d_main.cpp:1812`). Five minutes in, a fade of 0.01 a second takes away 3 whole units a
frame, and again for the second eye. A mark is gone in a frame or two. With the fade at 0 it works.

Two more. **The old map's heat shows on the next map**: the grid is not among the things cleared (`p_setup.cpp:454-531`). And a script can read
the grid back (`vmthunks.cpp:5625-5637`) after the drawing code has changed it, so a mod that spawns by heat would split a co-op game.

---

## 4. What each part adds to the main program

Report `12` §7 found the main program 6.7 times stock's size. Here is what is in it. Each row is the program rebuilt without that part.
**Size is not time.** It says how much every mod's shaders must build, and how much a card has to hold. Off, most of it is skipped.

| Taken out | Instructions saved | Share |
|---|---|---|
| Fog, with the tornado in it | 3,436 | 16% |
| Sweeps | 2,877 | 13% |
| Surface stamps | 2,776 | 13% |
| Beams | 2,326 | 11% |
| Painted shapes | 1,745 | 8% |
| Wall damage (`10`) | 941 | 4% |
| The tornado alone | 641 | 3% |
| Effect lights (`10`) | 586 | 3% |
| Floor glow | 422 | 2% |
| Sprite outline | 412 | 2% |
| Darkness | 221 | 1% |
| Global fade (cut line **Y**) | 142 | under 1% |
| **All of these** | **17,232 of 21,564** | **80%** |

Stock's program is 3,229. With all of it out, REMA's is 4,332. Rows do not add up exactly, because parts share helpers.

**So it is not one culprit.** It is five good-sized effects that all chose to live in the same place. The way out is not to delete them. It is
to build two programs: a plain one for when nothing is on, and the full one. The engine already keeps several versions of this program and
picks one per draw.

### Cut line W, counted

"The engine's floor glow, wall glow extras and sweeps."

| | How much |
|---|---|
| Share of the main program | **4,235 instructions, 20%**. That is more than the two rows above, because the moving glow and its texture can only leave with the sweeps |
| Shader code | About 600 lines, and as many again in comments |
| Engine code | About 690 lines in 26 files |
| Script functions | 41: 14 for sweeps, 27 for glow. 33 of them are used by RS_Radiance |
| The note sent with every draw | **1,552 of the 1,616 bytes REMA added** (`hw_renderstate.h:246-314`) |

**What W really buys is the note.** It would go from 2,000 bytes back to about 450, and the danger of running out (`12` §5) with it.

**There is a middle way.** Sweeps are set once for the whole view (`hw_drawinfo.cpp:3854-3896`), yet they are copied into every draw's note: 416 bytes. Moving them to the
per-view block costs nothing in looks. The 64 floor-glow edges (`hw_renderstate.h:314`) are 1,024 bytes, carried by walls and monsters that never use
them. They belong in a table that floors point into. **Those two moves get back nearly all of it and keep every effect.**

---

## 5. The scope camera

Selaco's rifle scope: put your eye to it and it shows a real zoomed view (`rs_handcam.cpp:1-31`). It draws the world once more, but
**only while an eye is at the glass** (`rs_handcam.cpp:13-16`). It is drawn from the gun's place this frame, so it does not lag.

It has Selaco's name on it, but nothing in it is only for Selaco. **Any VR gun with a scope wants this.** Keep it when the rest of cut line **O** goes.
Scripts reach it through `RSHandCam` (`wadsrc/static/zscript/rs_handcam.zs:14-21`). `RSHandCam.Looking()` answers for this PC only, so do not decide damage from it.

## 6. Mirrors, portals and sky

| Change | Where | Verdict |
|---|---|---|
| Beams and standing shapes show in front of a mirror instead of stopping at its edge | `hw_portal.cpp:386`, switch `hw_cvars.cpp:492` | **KEEP** |
| Skyboxes look far away in VR, not like a small room | `hw_skyportal.cpp:162`, `hw_portal.cpp:896` | **CORE** |
| A cap on portals per eye | `hw_portal.cpp:35`, no cap by default | **KEEP** |
| Your body in mirrors can be turned off | `hw_portal.cpp:680`, on by default | **KEEP** |
| Eternity maps may nest portals 8 deep | `hw_portal.cpp:781` | **KEEP** with **Q** |
| Finding nearby linked portals faster | `src/playsim/portal.cpp`, `sim_portallinks`, on | Report 13 |

The last one touches the game itself. It tests fewer portals, in the same order, and carries its own check mode. It reads nothing local. **SYNCED.**
The Eternity changes only act on Eternity maps.

## 7. The finishing passes

After the world is drawn, in order (`hw_postprocess.cpp:3648-3684`): exposure, mods' shaders, smoke, light cones, fire volumes, heatmap, heat
shimmer, bloom, flash blindness. Then the white curve, colour map, lens, edge smoothing, mods' shaders again. Smoke, volumes, cones, heatmap, shimmer and blindness are
REMA's. **Each leaves at once when it has nothing to do.**

### 7.1 Mods' own screen shaders

A mod's screen shader can now read the scene's depth, a mask of what each dot belongs to, points in the world, and which eye it is drawing
(`hw_postprocess.cpp:2872-2955`). `docs/CUSTOM_POSTPROCESS.md` explains it well. The mask is only made when a shader asks for it.

### 7.2 Softer whites

`gl_tonemap 6`: everything up to 85% bright is untouched, and above that it rolls off instead of clipping (`hw_postprocess_cvars.cpp:402-434`). Off, waiting for
you to look.

### 7.3 The effects governor

While frames run late it trims smoke, flashes, particles and effect lights, one step at a time, and gives them back when there is room
(`hw_effectsgovernor.cpp:30-38`). At most a quarter off by default. It never touches the game or your settings. **A headset engine needs this.**
It does not cover beams, cones, stamps or fog.

## 8. Settings

| Setting | Start | What it does |
|---|---|---|
| `r_beams_drawn` | off | Cheap way to draw beams (§1.1). Forgotten when you quit |
| `r_drawnlines` | on | Tracers and lines |
| `r_portalair` | on | Beams in front of mirrors |
| `vol_beam_quality` | 24 | Steps in a light cone, 8 to 64 |
| `vol_beam_axisfade` | 0.85 | Dims a cone you are looking along |
| `rs_bb_maxpanels`, `rs_bb_cullradius` | 0, 0 | Limits on panels. 0 is none |
| `bb_scale`, `bb_tiltbias`, `bb_flipu`, `bb_sdffont` | 1, 0, off, `sdfmono` | Size, tilt, mirroring and typeface of panels |
| `rs_handcam` | on | Scope camera |
| `gl_max_portals` | -1 | Portals per eye. -1 is no limit |
| `gl_tonemap` | 0 | 6 is REMA's own |
| `r_effects_governor`, `_floor`, `_target` | on, 5, 90 | §7.3 |

## 9. For a mod

```
// a laser from A to B that keeps its slot
int s = Level.ClaimBeam(self);
if (s >= 0) Level.SetBeam(s, a, b, 0.4, 3.0, "ff2020", 1.0);

// a number floating in the world. Take it down yourself: it outlives the map
int id = Level.AddBillboardPersistent(pos, 16, 8, angle, 0, 0, LevelLocals.BB_DIGITS, 42, "20c0ff");
Level.RemoveBillboard(id);
```

| Lump or file | What it is |
|---|---|
| `sdffonts/<name>.txt` and its picture | A typeface for panels. Dropping the two in is enough (`hw_sdffont.cpp:246-249`) |
| GLDEFS `HardwareShader PostProcess` | A screen shader (`docs/CUSTOM_POSTPROCESS.md`) |

**The script functions with no caller found in the engine or the three mods:** every panel function, every painted-shape function, the tornado's three, the
heatmap's four, all 18 `BeamOutline` ones, and `SetBeamCount`, `SetBeamLight`, `SetBeamLook`, `SetBeamOnModel`, `SetBeamWakeFrom`, `SetDrawnLineAnchor`,
`SetDrawnLineLight`, `SetSweepRoom`. The name search only sees those four places. `docs/FEATURES.md:204-213` advertises most of them to modders.

## 10. What looks wrong, worst first

0. **Saving with a free-standing panel up crashes the engine** (§2). Seen. Not fixed on `main`.
1. **The light cone is drawn from a mirror's or skybox's viewpoint** when one is on screen (§1.3). Seen. Not fixed on `main`.
2. **With both eyes in one pass, both eyes get the left eye's cone** (§1.3). Must be fixed before that mode is turned on.
3. **Panels stay after a map change** (§2). Seen. Not fixed on `main`.
4. **A mod can split a co-op game by acting on a panel touch** on each PC (§2).
5. **The heatmap's fade wipes it at once**, its marks carry over to the next map, and its reading differs between PCs (§3.4).
6. **Tracers are missing in mirrors** (§1.2). A choice, written down in the code. Small loss.
7. **The laser kit takes beam slots and makes a helper object for one player only.** Its own note says "revisit before co-op"
   (`wadsrc/static/zscript/rs_laser.zs:15-16`). Selaco is the only user it names.

## 11. Doubles and leftovers

| What | Size | Note |
|---|---|---|
| Two ways to draw a beam | - | Pick one after the headset look (§1.1) |
| Beams and the sweeps' air lattice | - | `08` §4.2. The lattice is a sweep feature and goes with **W** |
| Shapes and stamps | 1,745 and 2,776 instructions | Both paint a mark on a surface. Stamps are used |
| Tornado (**AA**) | About 65 lines of engine, 90 of shader | |
| Painted shapes (**AB**) | About 160 lines of engine, 220 of shader, 10,240 bytes per eye | |
| Heatmap (**AC**) | About 85 lines of engine, a 113-line shader | |
| Beam outlines | 1,328 lines | Already in **E** |

Line counts are lines of code that name the feature, without comments. They are not a promise.

## 12. Not settled

| Question | What would settle it |
|---|---|
| Does the save crash show in your own Windows build? | `bb_text hello` in the console, then save. Do it in a game you can lose |
| How bad does the cone look in the headset? | Torch on, stand by a mirror, then under a skybox. Two minutes |
| Do drawn beams look the same as today's? | `r_beams_drawn 1` with the grab lasers, in the headset |
| Does the program's size slow the card when every effect is off? | The two-program idea of §4, timed on the Ledge |
| Which of your other mods use shapes, the tornado or the heatmap? | Search them for `AddShape`, `SetTornado`, `HeatmapAdd` before saying yes to **AA**, **AB** or **AC** |
| Who draws the sprite outline? | **Answered in `15` §4:** RS_Radiance turns it on, and the sprite drawing draws it |
