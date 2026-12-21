# S1. TextureLights and GlowInTheDark: how they would live on REMA

**A side report, asked for by the owner on 2026-12-21.** The UBQ Series is coming to REMA; this looks at two of its mods.

**Read:** `RSQ_UBQSeries` at `54be3489f` (paths marked `UBQ:`), REMA `main` at `1f598f452a`, RS_Radiance and RS_Ballistics
as they are today. **Nothing was loaded or run.** "Should work" means the code says so and nobody has looked.

The copy of GlowInTheDark that ships is `UBQ:lab/fx_lab/experimental/gitd_experimental` (written `GITD:` below). The
`GlowInTheDark/` folder at the top of that repo is an older build; its own README says so.

---

## In plain words

You told me how this happened (2026-12-21): "REMA was started because GITD had hard limits, and much later after doing a ton of REMA
work i unlocked the secret of lighting without dynamic lights, and GITD took off into what it is now." And: "Radiance was 'what can we make GITD do on our engine'".

**So REMA is carrying a glow system that was built to do what GlowInTheDark now does by itself.** That is the most useful thing in this
report. The engine sends a note with every single thing it draws. In normal Doom the note is small. In REMA it is five times
bigger, for every mod, all the time. **Almost all of that extra (96%) is the engine's own floor glow, fancy wall glow and sweeps.** GlowInTheDark
uses none of it. It only needs the plain wall glow that every ZDoom has.

**My advice: make GlowInTheDark the glow on REMA, and let the engine put that weight down.** The engine gets lighter and cleaner, which is
what a netplay engine wants. Radiance keeps darkness, fog, bloom and the flashlight. Its Glow retires, and its sweeps shrink or go.

**The trade is real.** GlowInTheDark does not have Radiance's soft glow lying on the floor itself, or colors blending up a wall. If you
love those in the headset, say so, and the engine parts stay in a lighter form. Look at both before anything is cut.

**TextureLights is worth bringing.** Your painted light costs the same however many lamps are in the room, casts shadows, and is safe
in co-op. On a PC you can also turn its real lights up, so lamps light the monsters, your gun and your hands. Use both together.

**Three things to fix on the way:**

1. TextureLights' real lights never come on when you play alone. REMA tells every mod that lights are off when they are on. That is a
   REMA mistake and a one-word fix.
2. In co-op, every player's GlowInTheDark settings are his own. For colors that is fine, and even nice. But two of its settings
   can put a co-op game out of step if players set them differently. Both are off unless someone turns them on.
3. TextureLights and Ballistics both break lamps, and neither knows about the other.

---

## The short table

| | TextureLights | GlowInTheDark |
|---|---|---|
| Does REMA already have it? | Half: Ballistics already shoots lamps out | Twice over: the engine's glow, and Radiance's Glow and Darkness on top of it |
| Port as it is? | It should run, minus the real lights | It should run alone. Not beside Radiance's Glow |
| Best way | Keep painted and real light together | **This becomes the glow.** Radiance's Glow retires |
| Size of the work | Small | Small |
| Safe in co-op? | Yes, as written | With default settings, yes. Two settings are not (§3.2) |
| What the engine needs | One word (§2.1) | Nothing. It lets the engine shed weight (§3.3) |

---

## 1. What each one is made of

### TextureLights (2,774 lines of script)

| Part | What it does | On REMA |
|---|---|---|
| The lamp table `UBQ:TextureLights/RSTLDEFS.txt` | 112 Doom II textures, 178 lamps, made from the pictures themselves | **Keep** |
| The lamp finder `core.zs` | Finds every lamp on the map by arithmetic, a slice at a time | **Keep.** It is quick and clean |
| Glowing lamp pixels (112 brightmaps, `GLDEFS.rstl`) | The lamp itself shines in the dark | **Keep.** REMA's own pack does not have these textures |
| Real lights `show.zs:64-127` | Up to 16 real lights on the nearest lamps, 64 at most | **Keep and raise.** They light what painted light cannot: monsters, guns, hands |
| Painted light `sheets.zs`, `paint.zs`, 40 canvases, 40 models, one shader | Lights floors and walls, with shadows, without a single real light | **Keep.** One quad to draw however many lamps reach it |
| Window light `windows.zs` | Daylight through windows | Depends on RSQ Environment. Decide when that is ported |
| Shooting lamps out `show.zs` | A shot kills the lamp | **One owner needed**, see §2.3 |

### GlowInTheDark

| Part | What it does | On REMA |
|---|---|---|
| Room colors `handler.zs`, 34 named looks `profiles.zs` | A color for every room's walls | **Keep.** It uses only the plain wall glow every ZDoom has |
| Things that matter `things.zs` | Switches, exits, locked doors, teleporters, keys | **Keep.** Nothing on REMA does this |
| Living liquids, hurt floors, secrets | Each breathes in its own way | **Keep** |
| Reactions `react.zs` | Answers Miniboss, SlowMo, Score, Gun Bonsai, Tactical Rig | **Keep**, with those mods |
| DarkDoomZ `ddz.zs` | Darkens the map by rewriting every room's light level | **Drop.** The engine does the same curves without touching the map |
| Neon line, blasts, DOWN red (`rsqne/`) | A shader attached to every wall and floor texture by name | Works by a trick. See §3.4 |

---

## 2. TextureLights on REMA

### 2.1 The real lights would never turn on (a REMA bug)

Alone, the mod asks the engine whether dynamic lights are on before it makes any (`UBQ:TextureLights/zscript/rstl/show.zs:72-77`). It
asks for `gl_lights`. That is the old name, kept so old mods can still ask.

- Stock UZDoom 5 answers **on** (`src/g_cvars.cpp:63` in UZDoom: `DEPR_CVAR (Bool, gl_lights, true, ...)`).
- REMA answers **off** (`src/g_cvars.cpp:63`: `false`), while the setting that really controls lights is on
  (`src/g_cvars.cpp:66`, `r_dynlights`, `true`).

So the mod believes lights are off and makes none. Any other mod that asks the old question gets the same wrong answer. The
fix is that one word, or better, make the old name follow the new one.

In a netgame the mod skips the question (`show.zs:73`), so there the lights do appear.

### 2.2 Painted and real light, together

They cover each other's gaps, and the mod already runs both.

| | Painted light | Real lights |
|---|---|---|
| Cost | One quad per lit stretch, 24 at most, however many lamps | Grows with every light |
| Shadows | Yes, traced once | Only with the engine's light shadows on |
| Lights floors and walls | Floors, and a lamp's own wall | Everything |
| Lights monsters, guns, hands, your body | **No** (its own README says so) | **Yes** |
| Fills a big room | Over some seconds | At once |

On REMA, leave the painting as it is and raise the real lights from 16 toward 64, which the slider already allows. The README's five
test maps have 32 to 104 lamps, so that covers most of what is near you.

**Not the engine's effect lights.** REMA can also draw up to 1,024 short-lived sparks of light
(`src/rendering/hwrenderer/hw_effectlights.cpp:44`). They are fire and forget, and nothing can put one out early
(`wadsrc/static/zscript/doombase.zs`, the note above `SpawnEffectLight`). A lamp must go out when you shoot it, so ordinary
lights are the right tool.

### 2.3 Ballistics already breaks lamps

RS_Ballistics finds the lamp a shot hit and darkens the room it lit (`rs_ballistics/zscript/rsb/materials.zs:28-32`,
`lights.zs:297-363`). TextureLights also listens for the shot and kills its lamp (`show.zs`, `WorldHitscanFired`). With both
loaded, one shot gets two reactions that know nothing of each other: two breaks, two sounds, and a room dimmed by one while the
other removes its light.

**Pick one owner.** I would let Ballistics own the break, because it already knows the surface, the glass and the room, and have it
tell TextureLights "lamp gone". TextureLights already has a service other mods can talk to (`service.zs`).

### 2.4 Things that are fine

| Looked risky | Why it is fine |
|---|---|
| Painting into a canvas in VR needs a trick on Quest (`paint.zs:3-7`) | REMA gives a canvas its own setup in VR (`src/common/rendering/hwrenderer/hw_draw2d.cpp:59-88`). The trick should do no harm here, and is no longer needed |
| Co-op | Every setting that decides what exists is the host's (`UBQ:TextureLights/CVARINFO.txt`). The one private setting only paces painting |
| Its shader | It reads one texture and blends. Nothing special |

---

## 3. GlowInTheDark on REMA

### 3.1 It cannot sit beside Radiance's Glow

Both write the same two things for every room: the wall glow color and its height
(`GITD:zscript/rsqgd/handler.zs:657-660`; `rs_radiance/zscript/gitd_handler.zs`). The last one to write wins, so rooms
would flicker between two palettes. Radiance's own note says what it came from: "Replaces the 1.1 ACS script entirely".

Darkness is worse. It would exist three times: DarkDoomZ inside this mod, Darkness inside Radiance, and the engine's own. DarkDoomZ
rewrites the light level of every room (`GITD:zscript/rsqgd/ddz.zs:119-155`). Radiance's settings file says its four curves are
"transcribed from DarkDoomZ" and that it "writes nothing to the map". Same look, nothing to undo.

### 3.2 Co-op: what is private, and what that can break

Every setting in this mod is marked `nosave`. The mod's notes call that "the same on every machine" (`GITD:CVARINFO.txt`). On this
engine it means the opposite: "do not send it across network" (`src/common/console/c_cvars.h:66`). QuestZDoom is the same (QZD
survey, `24_CVARS.md`, §3). So in co-op each player runs his own choices.

| What differs between players | Does it matter? |
|---|---|
| Room colors, looks, strength, neon | **No.** Nothing in the game reads them. Each player sees his own colors |
| The dice behind the colors | **No.** The mod uses its own named dice (`random[RSQGDSeed]`, `handler.zs:317`, `:337`), which nothing else throws |
| How dark the rooms are (DarkDoomZ) | Not for the game itself. But each player is fighting in a different light |
| **Lights Over Pools** (`rsqgd_liq_lights`, 0 by default) | **Yes.** It puts real objects in the map (`things.zs:300`), on one PC and not the other |
| **Sector Light Effects: Remove** (`ddz_lighting`, keep by default) | **Yes.** It deletes the map's light flickers on one PC only (`ddz.zs:49-52`) |

**Why an extra object matters on REMA.** REMA numbers every live thing in the order it appears and builds its dice from that number
(`src/playsim/dthinker.cpp:61-62`, on by default). One extra or missing thing on one PC moves the numbers of everything that appears
after it, and those things then roll differently. A second reader confirmed it: report 06, R5. It applies to any mod, not only this
one.

**The fix is small:** make those two settings the host's (`server`), or drop them. DarkDoomZ goes anyway if the engine's darkness takes
over (§3.1), and real lights over pools are what TextureLights is for.

### 3.3 What the engine could put down

Counted from `struct StreamData` in both trees (`src/common/rendering/hwrenderer/data/hw_renderstate.h:216-388`): the note sent with
every draw.

| Part of the note | Bytes | Does GlowInTheDark use it? |
|---|---|---|
| Stock Doom's note, plain wall glow included | 384 | **Yes** |
| Floor and ceiling glow, with its 64 edges | 1,068 | No |
| Sweeps | 416 | No |
| Wall glow extras: second color, shape, strength, inset | 64 | No |
| Other REMA additions | 68 | No |
| **Total** | **2,000** | |

With GlowInTheDark as the glow, the three middle rows can go: 1,548 of the 1,616 added bytes. The note drops to about 450, close to stock,
and each block of draws holds about 145 instead of 32. Report 08 §8 explains why that matters on big maps with two eyes to draw.

What else would go with it: the floor-glow, glow-detail and sweep calls in the script surface, and their part of a main drawing program
that has grown from 944 lines to 5,128.

**If you want to keep sweeps or floor glow,** they do not have to cost this. Sweeps are the same for the whole picture, so they can
be sent once a frame instead of once a draw. The floor edges only matter to floors that glow. Moving them is engine work, but it
gets back nearly the same weight.

**What you would lose by switching:**

| Only Radiance's Glow has | Only GlowInTheDark has |
|---|---|
| A soft glow lying on the floor and ceiling themselves | Switches, exits, locked doors and teleporters lit to be found |
| Two colors blending up a wall | Hurt floors, secret rooms, flares when something dies in a pool |
| Waves, grain and cells drawn into the glow | The neon line, blasts and DOWN red |
| | Rooms colored by their textures or their own lamps |
| | Answers to bosses, slow motion, kill chains, level ups |
| | 34 named looks |

### 3.4 The neon line

A mod cannot hand a number to a wall's shader, so this one hides a code inside the room's "added color", and the shader reads it
back out and removes it (`GITD:shaders/rsqne/wall.fp`, "THE CODE"). To reach every wall it names every texture: 22,435 lines for map
packs alone (`GITD:rsqne/gldefs_packs.txt`), more per game.

- **It should still work.** The parts of the engine's shader it leans on are the same in REMA: the texture note card
  (`struct Material`) is identical to stock, and the added color is still added first and multiplied after
  (`wadsrc/static/shaders/glsl/main.fp:411-413`).
- **It has one weak spot.** A wall texture not on the list gets no neon, and another mod that gives a texture its own shader or color
  collides with it.

Leave it as it is. If the list ever becomes a nuisance, the engine could draw a thin bright edge on the plain glow for every texture,
set once for the whole map, for a few bytes a frame. That is an idea for later, not part of the clean-up.

---

## 4. The order I would do it in

| Step | What | Where | Size |
|---|---|---|---|
| 1 | Make `gl_lights` tell the truth | Engine, one word | Minutes |
| 2 | Boot both mods on REMA without Radiance. Fix whatever does not load | Mods | Small |
| 3 | **You look:** the same rooms with GlowInTheDark, then with Radiance's Glow. Pick one | Headset | One sitting |
| 4 | Close the co-op gaps in the winner (§3.2, or report 08 for Radiance) | Mod | Small |
| 5 | Let one mod own breaking lamps (§2.3) | TextureLights, Ballistics | Small |
| 6 | If GlowInTheDark won: retire Radiance's Glow, and swap DarkDoomZ for the engine's darkness. Its settings names (`ddz_*`) are read by other UBQ mods, so keep small stand-ins | Mods | Small |
| 7 | Take the unused glow and sweep parts out of the engine, one at a time, with the netplay tests after each | Engine | Medium |

Nothing is removed before step 3, and step 3 is yours.

## 5. Not settled

| Question | What would settle it |
|---|---|
| Whether either mod loads cleanly on REMA | One boot on the Linux rig with each pack |
| What 64 real lights cost on the heaviest maps | The headset test, with and without |
| Whether the neon shader looks right on Vulkan | The same boot, one screenshot |
| Whether the lighter note makes a difference you can feel | The headset test on a heavy map, before and after |
| Which other UBQ mods read `ddz_*` or ask GlowInTheDark for fake lights | A search over the series, when the port starts |
| Whether rooms' glow should tint avatars and guns. "Monsters Take the Glow" colors sprites (`GITD:zscript/rsqne/roomglow.zs:86`); models were not traced | Reading the model lighting path |
