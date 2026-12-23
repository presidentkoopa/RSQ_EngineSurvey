# 13 — GLOWSPOTS: what DXR's `wg_type`s were, and what of them stock QuestZDoom 17.3 can do

**Asked by the owner, 2026-12-23 03:58:** his old engine repo `presidentkoopa/DXR` (abandoned) "has a custom shader in
main.fp, i want to know anything about as many wg_types you can tell me, i think htye stopped at 21 or os. I want to
know what they ere and if they can be made to work in QZD". Why: "we had something called GlowSpots, and I had tried
this before to make an autnonbmous pool of light on the floor in a room of darkness which moved on its own toweards
the exit and healed you if you were in it."

**Sources.** `DXR` at `75e2811` (2026-08-14): `wadsrc/static/shaders/glsl/main.fp` (2066 lines), the engine files
named below, and `Documentation/GITD_MAIN_FP_SHADER_FEATURE_MAP.md` (the repo's own inventory, used as a lead; every
type's branch was found in the shader at the line given). Engine facts about QZD are from this survey, cited by
report. **Nothing was run.**

---

## 0. The answer

- **They went past 21.** The shader has shapes **0 to 23 and 26** (24 and 25 do not exist), plus **six wall patterns**
  chosen by a second number.
- **GlowSpots were an engine feature, not a shader trick.** Script called `Level.AddGlowSpot(...)`; the engine kept
  the spots for one tic and the floor and wall renderers handed up to 16 of them to the shader for every surface.
- **None of that runs on stock QZD as it was built:** a mod cannot feed numbers into a world shader there (§2).
- **The look can still be had on QZD**, by drawing each spot as its own flat, glowing actor that wears the pattern as
  a material shader, with a real dynamic light for the pool (§3). Thirteen of the shapes already worked that way in
  DXR.
- **The light that walks to the exit and heals you is buildable on QZD.** It is the companion's "lead" stage wearing
  a light instead of a marine (§4).

---

## 1. What was in DXR

### 1.1 How a spot reached the screen

| Step | Where |
|---|---|
| Script adds a spot each tic: `Level.AddGlowSpot(col, radius, x, y, planeFlags)`, or `AddGlowSpotWiped(...)` with a wipe | `wadsrc/static/zscript/doombase.zs:423`, `:426` |
| One spot fixed to a sector: `Sector.SetGlowSpot(color, radius, x, y)` | `wadsrc/static/zscript/mapdata.zs:545` |
| The spot record: centre, radius, colour, wipe type and progress, floor or ceiling, and for panels a height, a billboard bit and a counter | `src/g_levellocals.h:111-123` |
| The list is emptied every tic, so a spot lives only while something keeps adding it | `src/p_tick.cpp:168` |
| For each floor or ceiling drawn, the renderer picks up to 16 spots, nearest the camera first | `src/rendering/hwrenderer/scene/hw_flats.cpp:387-420` |
| Walls get the same list | `src/rendering/hwrenderer/scene/hw_walls.cpp:334-360` |
| The shader loops over them: `uWallGlowSpots[i]` is centre x, centre y, packed colour, radius; `uWallGlowMask[i].x` is the type | `main.fp:878-896` |

The type number is `pattern * 100 + shape`: the hundreds pick a wall pattern, the rest picks the shape
(`main.fp:894-896`). The comment in the engine says it plainly: "ZERO lights". It is paint added in the shader, so it
costs no dynamic light.

### 1.2 Shapes 0 to 12: painted on floors and ceilings (`main.fp:1364-1614`)

| # | What it drew |
|---|---|
| 0 | a plain round pool, brightest in the middle. No animation. **This is the GlowSpot** |
| 1 | a glowing bar, turned to a direction |
| 2 | a jagged scratch along a direction, with a red bleed |
| 3 | a ring that pulses outward |
| 4 | a honeycomb whose cells flip as a wave passes |
| 5 | a turning hexagon ring burst |
| 6 | a spiral burst |
| 7 | a square ring burst, banded |
| 8 | a five-lobed pulsing ring |
| 9 | a twelve-point turning starburst |
| 10 | a checkerboard wave |
| 11 | a strobe: a photo-negative flash with a rim |
| 12 | a label box: a turned rectangle with a border and a fill |

### 1.3 Wall patterns 0 to 5: how the same spot looked where it fell on a wall (`main.fp:1300-1362`)

0 a breathing pool · 1 a band that scans up and down · 2 turning checker blocks · 3 a comet trail with a red bleed ·
4 the same trail reversed, orange · 5 seven wedges that pulse and die away separately.

### 1.4 Shapes 13 to 26: "air panels", drawn on a quad that faces you (`main.fp:905-1298`)

These were not paint on the map. A separate pass (`src/rendering/hwrenderer/scene/hw_glowbillboards.cpp`) drew a
camera-facing quad and the shader drew the shape **in the quad's own corners**, as a white-hot core with a coloured
halo and a neon flicker.

| # | What it drew |
|---|---|
| 13 | a number panel: glass backplate and one to five digits from a font atlas |
| 14 | a shockwave ring that thins as it grows |
| 15 | a filled disc flash |
| 16 | a shell casing with the damage number stamped on it |
| 17 | a "clink" shard: crossed slivers and a hot dot |
| 18 | four corner brackets and an aiming pip |
| 19 | an oscilloscope trace |
| 20 | a smoke puff: soft, never white-hot |
| 21 | a twelve-segment gauge bar |
| 22 | a fourteen-bar spectrum strip |
| 23 | a skull that goes from wireframe to solid |
| 24, 25 | not in the shader |
| 26 | a jagged gold lightning bolt |

The repo's own notes flag two dead pieces: a second "shape above 12" branch inside the floor code that can never be
reached, and four unused "ghost stone" shape functions.

---

## 2. Why it does not run on stock QZD 17.3 as built

| What DXR needed | QZD 17.3 | Survey |
|---|---|---|
| Arrays of numbers handed to the world shader every frame | **WALL.** "Material shaders are fragment-only, per texture, and take no uniforms"; "there is no ZScript call that sets a material uniform" | `12 §1` fact 3, `§7.5` |
| `Level.AddGlowSpot` and the per-tic list | Engine code that QZD does not have | DXR only |
| Changes inside the engine's own `main.fp` | A mod's shader is spliced into the engine's program; it does not replace it. Whether a mod could ship its own `main.fp` is **not settled** in the survey, and would not matter: nothing would fill the arrays | `12 §1` fact 3 |

A post-process shader *can* take numbers from script every frame (`PPShader.SetUniform`, `12 §12`), but it sees a
flat picture, not the floor, and its `screen` stage is skipped in VR. It is not a route to paint on the map.

**On REMA** (the owner's own engine) none of this is a wall: the DXR files above are the patch to port.

---

## 3. What stock QZD can do instead

| Route | What you get | What you lose | Survey |
|---|---|---|---|
| **A. A dynamic light** carried by an actor just above the floor | A real pool of light on a dark floor, lighting walls, monsters and you. Moves when the actor moves | Costs a light. `gl_lights` is **off by default** and is the player's setting; with it off there is nothing | `16 §0` row 17, `§7-8` |
| **B. A flat actor wearing the pattern**: `+FLATSPRITE` (or a flat quad model), additive, `+BRIGHT`, its texture given a material shader | Any of shapes 0 to 12, animated by the shader's own `timer`, drawn about the quad's centre. Always visible, lights setting or not | It glows; it does not light the room. It does not wrap from floor onto wall. Sprites do not write depth | `16 §0` rows 2 and 24, `§4.2`; `12 §7` |
| **C. The same, upright and facing you** | Shapes 13 to 26, almost unchanged: they were already drawn in the quad's own corners | A number on the panel needs frames or skins, one per digit, because no number reaches the shader | `12 §7.5` |
| **D. The sector's own glow** (`SetGlowColor`, GLDEFS `glow`) | The stock wash up the walls of a sector. Scriptable | A whole sector, not a spot. Dropped when the player picks the lite shader | `16 §0` row 21, `§9.3` |

What reaches a material shader per actor, since numbers cannot: which skin or frame it wears, its alpha, a fill
colour (with a fixed-colour render style), its scale and angles, and its light level (`12 §7.5`). That is enough for
**colour, brightness, size and a handful of states**. It is not enough for a free-running counter.

**A and B together are the GlowSpot:** B is the shape you see whatever the settings, A makes it real light when
lights are on.

---

## 4. The light that walks to the exit and heals you, on QZD

Nothing in it needs the old engine.

| Part | How | Status |
|---|---|---|
| The pool | route B with shape 0 or 3 as a material shader, plus route A | BUILDABLE. The shader has to be written for the quad's own corners; the maths can come straight from `main.fp:1567-1572` and `:1611-1614` |
| Knowing where the exit is | read the map's lines for the exit specials at load, as VUOS does | EXISTS in the survey's API (`20 §6`); measured on doom2 (`11 §7a`) |
| Getting there on its own | **this is the companion's problem exactly.** A light has no trail of yours to follow, so it needs the line graph of `11 §3.2` (Stage 2) | not built yet |
| Not leaving you behind | the companion's "lead" rules: go ahead, stop, wait while you are far | Stage 4, not built |
| Healing | each tic, if the player is inside the radius, give a little health | BUILDABLE, a few lines |

So the GlowSpot guide and the marine are one brain with two bodies. Once the companion can lead (Stage 4), "lead as a
light" is a body swap, and it is the cheaper body: a light cannot look stupid in a doorway.

---

## 5. Not settled

| # | Question | Test |
|---|---|---|
| G1 | Does a `+FLATSPRITE` with a material shader draw correctly in the headset on the PC build, and does it sort over a dark floor? | One actor on the rig's arena map, then in the headset |
| G2 | Is `gl_customshader` on in the owner's setup? It is a player setting that gates custom shaders | Read it in his console |
| G3 | How does a flat sprite behave on a sloped floor or a step edge? | Rig map with a step |
| G4 | Cost of one moving dynamic light on his PC with `gl_lights` on | His headset |
