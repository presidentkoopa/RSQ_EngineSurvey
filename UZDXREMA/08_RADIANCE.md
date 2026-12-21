# 08. RS_Radiance explained, and what it costs the engine

**Engine:** UZDXREMA, code commit `1f598f452a`. **Mod:** RS_Radiance as cloned 2026-12-21 (9,879 lines of script).
**Questions answered:** what does each part of Radiance do, what does it need from the engine, and did we add too much?

**Checked:** all of the mod's script, settings and menu were read. Each effect was followed from the mod, through the
engine, into the drawing code on the graphics card. **Not checked:** nothing was run and nothing was timed. Costs below
are read from the code: what the card has to work out, not how long it takes. A headset run would turn them into numbers.

**Engine only.** The games were not weighed. If a game also uses one of these parts, that is not counted here.

**Short names used below:** `main.fp` is `wadsrc/static/shaders/glsl/main.fp`. `hw_drawinfo.cpp` and `hw_flats.cpp` are in
`src/rendering/hwrenderer/scene/`. `hw_renderstate.h` is in `src/common/rendering/hwrenderer/data/`. `hw_postprocess*.cpp`
are in `src/common/rendering/hwrenderer/postprocessing/`. `vk_renderstate.cpp` is in `src/common/rendering/vulkan/renderer/`,
`vk_renderdevice.cpp` in `src/common/rendering/vulkan/system/`, `vmthunks.cpp` in `src/scripting/`. Files starting `rs`, `gitd`
and the names `cvarinfo` and `menudef` are in the mod.

---

## In plain words

### First, what it is

Radiance changes how the light looks. It does not change the monsters, guns or maps, apart from two sweep extras that are
off. It is six effects, each with its own on/off switch, plus fifteen ready-made mixes called Looks. It works by asking a
question about every dot on the screen: "how far is this dot from the floor?", "how much mist is between you and it?".

### The six effects

**Darkness.** Rooms get darker than the map made them. Put it on and the far end of a hall fades to black while the wall
beside you stays readable. Stock Doom can only dim a whole room at once. This fades by distance, and by height too, so a
pit can be black at the bottom. *Main slider, Amount:* how much light is taken away. Monsters keep some of theirs so you
can still see them. On by default.

**Glow.** The edges where walls meet floors and ceilings light up in colour, and the floor and ceiling glow inwards from
their edges. As shipped it is blue-green with slow glowing veins, like something growing on the walls. Each room gets its
own shade. Dark rooms glow more. It can ripple, crawl or pulse. *Main slider, Brightness.* On by default.

**Fog.** Mist lies on the floor and has a top, like water in a pool. As shipped it is thin and about head high. Lower it and
you look down on it. It can also hang from the ceiling so you duck under it. It parts when you or a monster walks through,
ripples when something dies, and flares when something explodes. Your flashlight lights it. *Main slider, Thickness.* On by default.

**Sweeps.** Bands of light travel across the room, over walls, floor and ceiling in one unbroken line, like a radar ring.
They can brighten, darken or recolour what they pass, or stand in the air as a wall of lasers. *Main slider,
Brightness.* On by default, as two wide, slow, soft blue rings.

**Bloom.** Bright things get a soft halo, like a lamp seen through a misty window. This is what makes glow look like light
and not like paint. *Main slider, Size:* how wide the halo is. The engine has it on even without Radiance.

**Flashlight.** Press F. A cone of light leaves your hand (or your head, or your gun) with dust floating in it, and a spot
lands on the wall. It stays glued to your real hand every frame. *Main slider, Brightness.* Off until you press F.

### The Looks

A Look picks one setting for each effect and then tunes them to fit together. "Drowned" is teal murk that closes over
your head. "Blackout" is near black until something explodes. "Thermal" outlines the monsters in orange.
Two things to know. **Picking "None" does not put things back.** The last Look mostly stays on. And loading a saved game
brings back that save's darkness, glow, fog and sweeps, but not its Look, so the menu can name the wrong one.

### In co-op

The host's settings decide darkness, glow, fog and sweeps for everybody. Your flashlight and bloom are your own. A flat
player and a VR player can look different and still stay in step. **One thing can break that: "Random Look", and its two
"New Look" switches.** In plain Doom it is mostly harmless. With some mods it can split the game. The switches are off by
default. Leave all three alone in co-op until it is fixed.

### Did we add too much?

**The effects are good. The pile of knobs is too big, and the engine pays a small price all the time, even with Radiance
off.**

- **Keep:** darkness, fog, glow, bloom and the flashlight. Each is worth having, and when switched off each costs next
  to nothing.
- **Too much:** sweeps. One effect out of six, but more than a third of all the settings, and a menu that lists thirteen
  names twice.
- **Too many knobs:** 364 settings and about 410 menu rows over 38 pages, for six effects.
- **The hidden price:** for every single thing drawn, the engine now sends the graphics card a note five times longer than
  before. Two thirds of the extra is there for the floor glow and a quarter for sweeps. It is sent for everything, always,
  in every mod. This is the part worth fixing.
- **Not Radiance at all:** smoke, sparks, flying debris, bullet scars and hot barrels. Those belong to RS_Ballistics. If
  the engine feels heavy, those are the bigger systems. They get their own report.

---

## The table

"Cost when on" and "when off" are per dot on the screen unless it says otherwise. In VR everything is done for both eyes.

| Feature | What it does | Who uses it | On by default? | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1. Darkness | Dims by room light, distance and height | Radiance | In the engine no, in Radiance yes | LOCAL, set from the host | Light: one short sum, no pictures read | Doom's own light fade | **KEEP** |
| 2.1 Wall glow, two colours | Neon at floor and ceiling edges | Radiance, stock glow textures | Engine no, Radiance yes | LOCAL | Light | - | **KEEP** |
| 2.2 Floor and ceiling glow | Glows inwards from the room's edges | Radiance | Engine no, Radiance yes | LOCAL | **Heavy for floors: up to 64 edges tested per dot** | - | **KEEP**, but see 12.1 |
| 2.3 Glow wave, grain, flow, veins, pulse | Movement inside the glow | Radiance | Used by some presets | LOCAL | Medium, and worked out where nothing glows (12.3) | Each other | **KEEP** |
| 3.1 Fog layer | Mist with a top and a bottom | Radiance | Engine no, Radiance yes | LOCAL | Medium: about 100 sums, no pictures, no marching | Doom's distance fog | **KEEP** |
| 3.2 Fog that reacts | Ripples, wakes, flares | Radiance | Yes with fog | LOCAL | Grows with live ripples, 32 at most | - | **KEEP** |
| 3.3 Fog lit by lamps and shots | Rockets light the mist | Radiance, one Look | No | LOCAL | 8 lights at most per dot | - | **KEEP** |
| 3.4 Wisps | Threads rising off the mist | Radiance | No | LOCAL | Light | - | **KEEP** |
| 3.5 Second fog and second fog colour | A temporary mist over the standing one | Nobody | No | LOCAL | None | 3.1 | **CUT?** (13.2) |
| 4.1 Sweep bands | Travelling lines of light | Radiance | Engine no, Radiance yes | LOCAL look, some effects SYNCED | Medium: up to 8 bands, tested twice | - | **KEEP**, trim the mod |
| 4.2 Lasers in the air (lattice) | A wall of beams in a corridor | Radiance | No | LOCAL | Heavy: a third pass over the bands | Engine beams (report 11) | **KEEP** |
| 4.3 "Behind the line" look | Tints what a band has passed | Radiance | No | LOCAL | Light | Darkness, colour drain | **KEEP** |
| 4.4 Room box for the lattice | Keeps lasers in one room | Nobody | No | LOCAL | None | - | **CUT?** (13.2) |
| 5.1 Bloom look and override | Lets a mod change bloom for a moment | Radiance | No | LOCAL | None extra | The bloom settings | **KEEP** |
| 5.2 Bloom | Halos | Every mod | **Yes, in every mod** | LOCAL | About 22 small full-screen passes | - | **KEEP** |
| 6.1 Light cone in the air | The visible flashlight beam | Radiance, RS_Ballistics | No | LOCAL | Heavy inside the cone: 24 steps with dust | Smoke lighting (report 10) | **KEEP** |
| 6.2 Light glued to a hand | The spot follows the real hand | Radiance | No | LOCAL | One more moving light, with shadows | - | **KEEP** |
| 6.3 Weight and sway | The torch lags and swings | Radiance | No | LOCAL | None | - | **KEEP** |
| 7.1 Colour drain | Greys the whole picture | Radiance, one Look and one sweep effect | No | LOCAL | Light | Doom's per-room version | **KEEP** |
| 7.2 Colour drain that spares red | Grey world, red blood | Nobody | No | LOCAL | Light | 7.1 | **CUT?** (13.2) |
| 7.3 Monster outlines | Traces a sprite in neon | Radiance, one Look and one sweep effect | No | LOCAL | 9 picture reads per dot of an outlined sprite | - | **KEEP** |

---

## 1. Darkness

**The path.** The mod calls four functions twice a tic, once for the game and once for the screen, so sliders move while a
menu is open (`rs_radiance/zscript/rsd_handler.zs:61`, `:73`, `:126-211`). Each function only stores numbers in the level
(`src/scripting/vmthunks.cpp:5108`, `:5141`, `:5162`, `:8130`). Once per eye the engine copies them to the graphics card
(`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:2440-2456`). The card then works out the darkness for every dot in
`DarknessAt` (`wadsrc/static/shaders/glsl/main.fp:2201-2269`).

**The order is the good part.** Darkness is applied after Doom's own lighting and before glow, sweeps and beams
(`main.fp:4056-4064`). So the room goes black and the glow does not.

**Four curves:** subtract, compress, cap, deepen (`main.fp:2221-2238`). Then distance (`:2247-2251`) and height
(`:2259-2266`).

**Cost.** On: one curve, one distance, one height. No loop and no texture. Off: one compare (`main.fp:4056`).

**Things in the dark.** Sprites and held weapons keep a share of their light. The mod sets 0.4 (`rsd_handler.zs:176`). The engine applies it per sprite (`src/rendering/hwrenderer/scene/hw_sprites.cpp:250`,
`src/rendering/hwrenderer/scene/hw_weapon.cpp:183`).

## 2. Glow

Two systems share the name.

**Wall and floor glow** is stored in each sector. The mod paints sectors, up to 2,000 a tic, whenever a setting or a
room's light changes (`rs_radiance/zscript/gitd_handler.zs:763-875`, `:1373-1415`). The calls are `Sector.SetGlow...` and
`Sector.SetFlatGlow...` (`wadsrc/static/zscript/mapdata.zs:696-735`). Walls pick it up at
`src/rendering/hwrenderer/scene/hw_walls.cpp:340-358`, floors and ceilings at
`src/rendering/hwrenderer/scene/hw_flats.cpp:452-496`. The card adds it at `main.fp:4172-4227` (walls) and `:4234-4337`
(floors).

**The movement inside it** is one set of numbers for the whole scene: the wave (`GlowWaveRaw`, `main.fp:1323`), and grain,
flow, veins, ripples and a pulse (`GlowTextureAt`, `:2007-2167`).

**Cost.**

| Part | On | Off |
|---|---|---|
| Wall glow | A few sums per dot of a glowing wall | Two compares |
| Floor glow | Every dot of a glowing floor is tested against up to 64 of the room's edges (`main.fp:4262-4279`). Most are rejected with four compares | One compare |
| Grain and veins | 16 small random sums for grain, or a 9-cell search for veins, worked out two or three times per dot. **Veins are on in the preset you start with** (`rs_radiance/zscript/gitd_presets.zs:249-251`) | Five compares, twice |

**Limit.** Only the first 64 lines of a room are sent (`hw_flats.cpp:478-485`). In a big room with more lines than that,
some edges do not glow.

## 3. Fog

**The path.** The mod pushes about 16 calls twice a tic (`rs_radiance/zscript/rsf_handler.zs:146-257`). The engine uploads
them at `hw_drawinfo.cpp:2482-2545`. The card works out the mist in `FogSlabAt` (`main.fp:3238-3814`), as the last thing
drawn over a surface (`main.fp:4964`).

**It is not a cloud simulation.** It works out how much of the line from your eye to the wall lies inside the layer, in one
sum. That is why it is cheap for what it shows. It follows stairs because it knows the floor height of each surface
(`main.fp:3331-3340`).

**Reactions** are 32 numbered slots (`hw_drawinfo.cpp:2584-2634`). A wake, a ripple, a flare and a push all use the same
slots. The mod scans every actor in the map every 6 tics to find one moving monster
(`rsf_handler.zs:289-320`).

**Lights in the mist** (`SetFogDynLights`, `src/scripting/vmthunks.cpp:8094`): the engine picks the nearest few, 8 at most
(`hw_drawinfo.cpp:1868-1927`). Only the Blackout Look asks for them, 6 (`rs_radiance/zscript/rsr_looks.zs:327-341`).

**Cost.** On: two swell sums, one noise sample, then loops that stop at the live count. No texture reads. Off: four
compares (`main.fp:3252-3269`).

## 4. Sweeps

**The path.** Up to eight bands. The mod works out where each one is and pushes them twice a tic
(`rs_radiance/zscript/rss_handler.zs:306`, `:336`, `:1162-1373`). Unlike everything else here, the band list is copied into
**every draw** (`hw_drawinfo.cpp:3854-3900`, `src/common/rendering/hwrenderer/data/hw_renderstate.h:273-283`). See 12.1.

**On the card** the bands are looped twice: once to recolour the glow (`main.fp:4119-4130`) and once to add, lift or crush
light (`:4347-4455`). If lasers in the air are on, a third time (`:2531-2777`).

**Cost.** On: one distance and one power per band, per loop. Off: one compare per loop.

**Sweeps can change the game.** Ten optional effects run when a band's front crosses a room or a monster
(`rs_radiance/zscript/rss_effects.zs`). The master switch `rss_fx` is off by default. Two of them change play:

| Effect | What it changes | Line |
|---|---|---|
| Rouse | Wakes monsters and gives them a target | `rss_effects.zs:223-236` |
| Light | Changes the room's real light level | `rss_effects.zs:473-498` |

The other eight only change the look.

## 5. Bloom

Bloom is the engine's. REMA turned it on for everybody. Stock UZDoom ships it off
(`src/common/rendering/hwrenderer/postprocessing/hw_postprocess_cvars.cpp:37`; in stock the same line says `false`).

There are three layers, and the last one wins:

| Layer | Set by | Lives until | Line |
|---|---|---|---|
| The `gl_bloom_*` settings | Menu, or a Radiance bloom preset | Saved in your ini | `hw_postprocess_cvars.cpp:37-107` |
| The look | `SetBloomLook`, from a Look | Map change | `hw_postprocess.cpp:1554-1559` |
| The override | `SetBloomOverride`, "React to the action" | The mod clears it | `hw_postprocess.cpp:1561-1570` |

**Cost.** On: find the bright parts, then blur them sideways and up-down at four sizes, going down and back up, then add them back
(`hw_postprocess.cpp:1853-1916`). Radiance
changes the numbers, not the amount of work. Off: returns at once (`hw_postprocess.cpp:1693`).

## 6. Flashlight

Three parts that must agree:

| Part | How | Seen by |
|---|---|---|
| The cone in the air | `SetVolumetricBeam` in slot 1 (`rs_radiance/zscript/rsfl_handler.zs:62`, `:160`), a full-screen pass (`hw_postprocess.cpp:90-160`, `wadsrc/static/shaders/pp/volumetricbeam.fp`) | You only |
| The spot on the wall | A dynamic light on the pawn, glued to the hand (`rsfl_handler.zs:291-293`) | Everybody |
| The glow in the mist | The fog reads the cone (`main.fp:3691-3709`) | You only |

F sends a net message, so every machine agrees who has a torch lit (`rsfl_handler.zs:82-106`). Another player's spot
follows his own hands, not yours (`src/playsim/a_dynlight.cpp:1203-1204`, `src/rendering/r_utility.cpp:1734-1743`).

**Cost.** On: dots inside the cone take 24 steps (`vol_beam_quality`), each with a dust sum. Dots outside leave early. The
spot is one more light with a shadow. Off: the pass is skipped (`hw_postprocess.cpp:92-93`).

## 7. The Looks

`rsr_handler.zs:23-56` waits for a new choice. `Start` sets five presets and switches off glow's own shuffling
(`rsr_looks.zs:102-128`). The handler waits up to 70 tics for the presets to land. `Tune` then moves a few sliders for
that Look (`rsr_looks.zs:155-360`).

Four Looks have an extra that is not a setting: Thermal outlines (`rsr_handler.zs:103-128`), Signal Lost's grey
(`:94-101`), Low Power's flicker (`:133`), and Lantern's swinging torch.

**Colour drain.** One number for the whole picture (`SetDesatGlobal`, `src/scripting/vmthunks.cpp:5595`). The card takes the
stronger of it and the room's own (`main.fp:274`). A second version can spare strong colours, so blood stays red in a grey
world (`main.fp:219-245`). Nothing turns that one on.

**Outlines.** A sprite traced from its own picture. Set per monster, read per draw, nine picture reads for each dot of an
outlined sprite, one compare for everything else (`wadsrc/static/shaders/glsl/func_spriteoutline.fp:28-32`,
`main.fp:4884`).

---

## 8. What the engine pays when everything is off

This is the part that touches every mod, with or without Radiance.

| Cost | How much | Evidence |
|---|---|---|
| **The note sent with each draw** | 2,000 bytes. Stock is 384 | Counted from `struct StreamData`, `hw_renderstate.h:216-388`, and the same struct in UZDoom 5.0.0. Copied whole for every draw, `src/common/rendering/vulkan/renderer/vk_streambuffer.cpp:45` |
| ...of that, floor-edge glow | 1,072 bytes, 1,024 of them the 64 edges | `hw_renderstate.h:288-314` |
| ...sweep bands | 416 bytes | `hw_renderstate.h:273-283` |
| ...second colours and shapes for wall glow | 64 bytes | `hw_renderstate.h:246-268` |
| ...outlines and small extras | 64 bytes | `hw_renderstate.h:355-387` |
| **Draws per block** | 32. Stock is 170 | 65,536 divided by the size, `src/common/rendering/vulkan/shaders/vk_shader.h:49` |
| **Draws before the engine must stop and wait** | About 9,500 between one frame end and the next, both eyes together. Stock is about 50,600 | 300 blocks in both, 298 of them usable (`src/common/rendering/vulkan/system/vk_buffer.cpp:39`, `:131-140`); when they run out the engine waits for the card (`vk_renderstate.cpp:390-394`, `:514-520`); the count starts again at frame end (`vk_renderdevice.cpp:759`) |
| **Tests on every dot** | About 25 "is this off?" compares | `main.fp:2010`, `:2300`, `:2390`, `:2536`, `:3269`, `:4056`, `:4074`, `:4121`, `:4234`, `:4347`, `:4884`, `:5024` |
| **Size of the main drawing program** | 5,128 lines. Stock is 944 | `main.fp` in both trees. A bigger program is slower to build at start and harder for the card to keep on hand |

The compares are cheap and the effects do switch off properly. **The note is the real cost.** Whether 9,500 draws is ever
reached was not measured. A large map with thousands of monsters, drawn for two eyes, is where it would happen. The
engine's `Apply` count or a frame capture would tell.

The older GLES drawing path has none of this. It takes the short path (`main.fp:4895-4898`), and `docs/FEATURES.md:255`
says so.

---

## 9. Netplay

| Part | Class | Why |
|---|---|---|
| All light state in the level | LOCAL | A search of the game logic (`src/playsim`, `src/d_net.cpp`, `src/g_game.cpp`) finds nothing that reads fog, darkness, sweep or floor-glow values |
| 315 `server` settings | COMMAND | Only the host may change them. A guest's change is refused with a console line (`src/d_netinfo.cpp:744-755`) |
| 21 torch settings | COMMAND | Each player's own, sent to all |
| 28 local settings | LOCAL | Bloom, the Look, the latches |
| Sweep effects that change play | SYNCED | In a netgame they run only for bands that are the same everywhere (`rss_handler.zs:35-45`, `:575`, `:702`, `:963`, `:977`) |
| Glow's new colours on death | SYNCED | Dice are thrown on every machine and used on one (`gitd_handler.zs:561-577`). This is the right way to do it |
| **Random Look** | **RISK** | See 12.2 |

**Does a VR player and a flat player with different settings stay in step?** Yes, as long as Random Look and "New Look" are
not used. The Look itself is local: if the host picks one, guests get his darkness, glow, fog and sweeps, but not his
bloom, outlines, grey or flicker.

---

## 10. Settings

364 in all: 315 `server`, 21 `user`, 28 `nosave` (`rs_radiance/cvarinfo`). All of them are kept in your ini. `nosave` ones
are left out of savegames (12.4). Naming each one here would be a copy of that file. These are the groups.

| Group | Lines | Count | In savegames? | In a netgame | In a menu |
|---|---|---|---|---|---|
| Darkness `rsd_` | 16-114 | 18 | 16 yes, 2 no | Host's | Main page and 4 pages |
| Glow `gitd_` | 134-403, 1065-1067 | 108 | 105 yes, 3 no | Host's | Main page and 9 pages |
| Fog `rsf_` | 417-573 | 66 | 60 yes, 6 no | Host's | Main page and 6 pages |
| Sweeps `rss_` | 588-901 | 134 | 133 yes, 1 no | Host's | Main page and 7 pages |
| Flashlight `rsfl_` | 969-1052 | 22 | yes | On/off is the host's, the rest your own | Main page and 3 pages |
| Bloom `rsb_` | 931-956 | 9 | no | Local | 3 pages |
| Looks `rsr_` | 1057-1063 | 7 | no | Local | Main page |

### 10.1 Settings that do nothing

| Setting | Line | Why |
|---|---|---|
| `rss_fx_tier`, `rss_fx_tier_step`, `rss_fx_tier_bycolour` | `cvarinfo:785`, `:786`, `:803`. Menu rows `menudef:865-867` | No script in Radiance reads them. Its own note says another mod, RS_Main, does (`rss_util.zs:108`) |
| `rss_ev_tier_min` | `cvarinfo:894`, `menudef:754` | Above 0 it needs an item from that same mod. Without it no kill ever sends a band (`rss_handler.zs:1508-1520`) |
| `rss_fx_crossed`, `rss_fx_crossed_always` | `cvarinfo:810-811`, no menu | They call an engine hook that is empty (`wadsrc/static/zscript/actors/actor.zs:966`) and that no script read here fills in |

### 10.2 Settings that overlap

| These | Do nearly the same |
|---|---|
| `rss_fx_glow` flats and `rss_fx_recolour` | Same colour, same place, same reach. The first gives way when both are on (`rss_effects.zs:344-357`) |
| `rss_fx_dark`, `rss_after_darken`, sweep mode "crush" | Three ways for a sweep to darken |
| `rss_fx_desat`, `rss_after_desat` | Two ways for a sweep to drain colour |
| Bloom presets and the Look's bloom | The same numbers written in two places (`rsr_looks.zs:425-471` and `:476`) |

### 10.3 Engine settings in this area

| Setting | Default | Saved | Read at | In a menu |
|---|---|---|---|---|
| `gl_bloom` | **on** (stock: off) | yes | `hw_postprocess.cpp:1693` | Radiance |
| `gl_bloom_amount`, `_threshold`, `_knee`, `_tint_*`, `_anamorphic*`, `_chromatic`, `_step` | 1.4, 1, 0.5, white, off, 0, 1 | yes | `hw_postprocess.cpp:1542-1580` | Radiance |
| `gl_bloom_override_strength` | 1 | yes | `:1568` | Radiance |
| `gl_bloom_pin_*` (16) | off; "keep the old laser look" | yes | `:1593-1612` | Radiance, 3 rows |
| `fog_dynlights_max` | 8 | yes | `hw_drawinfo.cpp:1866-1873` | **No menu** |
| `vol_beam_quality` | 24 steps | yes | `hw_drawinfo.cpp:3257` | **No menu** |
| `vol_beam_axisfade`, `_reach` | 0.85, 12 | yes | same file | Radiance |
| `vol_beam_debug`, `r_visualstate_log` | off | no | **Debug.** `src/scripting/vmthunks.cpp:4802` | No |

---

## 11. For another mod

Everything here is a call on `level`. All of it is drawing only and safe to call from a menu.

```
// A dark level with distance. Mode 1 is "subtract". 0 turns it off.
level.SetDarkness(1, 32, 0, 0, 0);
level.SetDarknessActors(0.4);          // monsters keep 40% of their light
level.ClearDarkness();

// Bloom for a map, on top of the player's settings. Dropped on a map change, so set it in WorldLoaded.
level.SetBloomLook(1.2, 1.0, 0.5, 1.1, 1.0, 0.9, 1.0);

// A band of light: one shared origin, then each band.
level.SetSweepOrigin(1, pos, 1);                          // shape 1 = ring, 1 band
level.SetSweepBand(0, radius, 26, 0.55, Color(120, 200, 255), 1.3);
level.ClearSweep();

// A glowing floor.
sec.SetFlatGlowColor(Sector.floor, Color(255, 32, 96, 255));   // the first 255 matters: 0 is off
sec.SetFlatGlowHeight(Sector.floor, 96);                  // how far in from the edge
```

**There is one darkness, one fog, one sweep list and one bloom look for the whole level.** The last caller wins. Radiance
writes them twice every tic, so while it is on, nobody else can hold them.

---

## 12. What looks wrong

### 12.1 Every draw carries 1,600 extra bytes, against the engine's own rule

`docs/FEATURES.md:218-224` says scene-wide values never go in the per-draw note, because growing it "costs draw batching in
every frame of the game, forever". It goes on: "`MAX_STREAM_DATA` has not moved".

It has. It was 170 draws per block in stock and is 32 now. The sweep bands are exactly the kind of value the rule forbids:
the same for the whole scene (`hw_drawinfo.cpp:3854-3857` says so itself), yet copied into every draw. The 64 floor edges
are needed only by a glowing floor, and are carried by every wall, sprite, menu and HUD piece.

A comment still gives the old number, "stays at 34" (`src/g_levellocals.h:3870`).

**What a player would see:** nothing on a small map. On a huge one, less headroom, and past about 9,500 draws a stall in the
middle of the frame. Report 12 should measure it.

### 12.2 Random Look can put two machines out of step

- `Roll` throws the game's shared dice (`rs_radiance/zscript/rsr_handler.zs:184`).
- They are the dice **without a name**: `random(1, ...)` gives none, and every such throw in every script shares one set
  (`src/common/scripting/backend/codegen.cpp:8561`, `src/common/engine/m_random.cpp:103`).
- Whether a machine rolls depends on its own private settings: `rsr_rand_map` (`:163`) and `rsr_rand_death`, which also asks
  "was it me who died?" (`:169-170`).
- With the Random Look key everybody rolls, but each machine keeps rolling until it differs from **its own** current Look
  (`:183-184`). So one may roll once and another twice.

**How far it spreads.** Not to everything. Each named set of dice is separate, and Doom's own code and the engine's scripts name
theirs. Since `sim_txdice`, a monster or a shot throws its own dice during its turn, whatever these say
(`src/common/engine/m_random.h:71`). What is left:
- a mod's unnamed throws outside a thing's own turn: its event handlers, and guns fired by a player. Many older gun mods throw unnamed dice;
- "New Look when I die", if the death happens during a monster's or a shot's turn: the roll then uses up that one thing's dice, on one
  machine only, for the rest of that turn.

**What a player would see:** in plain Doom, usually nothing. With a gun mod, a shot that hits on one screen and not on the other, then
the desync message. The check does not watch these dice themselves (`src/d_net.cpp:1405-1412`). Off by default (`cvarinfo:1062-1063`). Glow
solves the same problem correctly a few files away (`gitd_handler.zs:561-577`).

### 12.3 Turning on glow detail costs work where nothing glows

The wave and the detail (grain, flow, veins) are worked out for every dot of the scene, before the check for whether the
surface glows at all (`main.fp:4159-4170`). The detail is worked out twice with the same input, once for the top and once
for the bottom (`:4169-4170`), and a third time on glowing floors (`:4334`). The card's compiler may merge the first two.
It may or may not move them behind the check.

**This is on as shipped.** The preset Radiance starts with, Bioluminescent, uses both the veins and the wave
(`rs_radiance/zscript/gitd_presets.zs:249-264`). So with Radiance on, every wall, floor and sprite dot pays for veins,
shown or not. By reading, this is the cheapest thing here to fix.

### 12.4 "None" does not undo a Look

Choosing "None" returns without touching anything (`rsr_handler.zs:35`). The darkness, glow, fog and sweeps of the last
Look stay as they were. Only its extras go: the outlines, the grey, the flicker and, on the next map, its bloom. A Look also
overwrites any sliders you had set by hand, and they do not come back.

The Look's name is a `nosave` setting. That word means "not in savegames". It is still kept in your ini
(`src/d_main.cpp:2599`, `src/gameconfigfile.cpp:1014`). Savegames store the host settings and skip these
(`src/g_game.cpp:2787`, `:2970`, `:3332`). So load a save made under another Look and the room changes while the menu keeps
the old name.

### 12.5 A bloom preset outlives Radiance

Bloom presets write the engine's own saved settings (`rs_radiance/zscript/rsb_menu.zs:5-16`). Take Radiance out of the load
order and its bloom stays, in every mod.

### 12.6 The sweep preset menu lists thirteen names twice

`menudef`, option list `RSS_Preset`: Tide, Patrol, Corridor, Dragnet, Cage, Hologram, Interference, Bloodrush, Carnival and
the four Walls appear at 1-16 and again at 22-34. "Sweep" appears at 17 and 18. The second set crosses the map instead of
standing (`rss_presets.zs:277-289`). Nothing in the menu says so.

### 12.7 Smaller things

| What | Evidence | What you would see |
|---|---|---|
| A guest's machine tries to write the host's settings when a fog, glow or sweep preset changes | No host check at `rsf_handler.zs:120-130`, `gitd_handler.zs:527-553`, `rss_handler.zs:365-372`. Darkness has one (`rsd_handler.zs:101`) | A page of "Only setting controllers can change..." lines |
| The map-change reset skips the colour drain and the fog wisps | Neither is in the list at `src/p_setup.cpp:470-533`, though its comment says everything that draws is reset | With Radiance loaded, nothing, because it sets them again. With another mod, last map's grey |
| Glow start distance is not saved | `src/p_saveg.cpp:317-332` saves the rest of the glow and not the inset | After loading a save, corners glow differently until the room is repainted |
| "React to the action" says its engine half is missing | `rsb_reactive.zs:3` says "PENDING". The call exists (`vmthunks.cpp:7906`) and is used | Nothing. Stale note |
| `docs/FEATURES.md` gives fog reactions "eight slots" | 32 (`src/common/rendering/hwrenderer/data/hw_viewpointuniforms.h:280`, `main.fp:3606`) | Nothing. Stale note |
| `cvarinfo` says kills and explosions send bands by default | They are switched off on the first run (`rsr_handler.zs:65-74`) | No bands on kills until "React to the action" is on |

---

## 13. Doubles and leftovers

### 13.1 Do the effects fight each other?

Mostly no. They were built to add up, and the order is fixed: darkness, then glow, then sweeps, then fog over everything
(`main.fp:4056`, `:4172`, `:4347`, `:4964`).

| Pair | What happens | Who wins |
|---|---|---|
| Glow and sweeps both paint a room | Sweeps leave a claim on the room and glow skips it (`rss_effects.zs:437`, `RSS_SectorClaim`) | Sweeps, until the band is done |
| Look "Signal Lost" and the sweep effect that drains colour | Both write one number (`rsr_handler.zs:98`, `rss_effects.zs:663-700`) | Last writer |
| Look "Thermal" and the sweep effect that outlines monsters | Both write the monster's outline fields | Last writer. Thermal only takes off its own colour |
| Fog and smoke | Separate. Smoke reads Radiance's glow, sweeps and darkness so it is lit to match (`src/rendering/hwrenderer/hw_smokevolume.cpp:1914-1957`, `:2089`) | Neither |
| RS_Ballistics' muzzle flash cones and the torch | Same 32 slots. The torch holds slot 1 | No clash seen: no shared class or setting names either |
| RS_Ballistics' broken lamps | Radiance turns the glow red in rooms whose lamps are shot out (`gitd_handler.zs:374-465`) | By design |

### 13.2 CUT? candidates in the engine

Each has two kinds of evidence: no caller in Radiance, RS_Avatar, RS_Ballistics or the engine's scripts, and a second
reason. Line counts are the parts found, not a promise.

| Item | Second reason | About how much |
|---|---|---|
| `SetFogWake` | Replaced by `SetFogWakeShape` and `SetFogWakePos`, as its own comment explains (`src/scripting/vmthunks.cpp:5236-5243`) | 20 lines |
| `SetFogSlabOverride`, `ClearFogSlabOverride` | Written for a weapon wheel's mist (`hw_drawinfo.cpp:2474-2483`). Off unless called, and no wheel here calls it | 75 lines and the branches at `hw_drawinfo.cpp:2482-2510` |
| `SetFogGradientOverride`, `ClearFogGradientOverride` | The colour half of the same thing | 35 lines |
| `ClearFogIgniteColor` | The colour is only ever set, and an unset one is the starting state | 15 lines |
| `SetSweepCount` | `SetSweepOrigin` already sets the count (`vmthunks.cpp:4842`) | 13 lines |
| `SetSweepRoom` | Off unless called (`main.fp:1123`, `:2675`) | 30 lines, 2 shader values, 2 shader branches |
| `SetDesatKeep` (grey world, red blood) | Off unless called (`main.fp:219`) | 25 lines and 30 in the shader. It is in `docs/FEATURES.md` as a feature, and it is a nice one. Give it a menu row or cut it |
| `OnSweepCrossed` | Empty in the engine, and only fired when RS_Main is loaded (`rss_effects.zs:299-307`) | 1 line. Harmless |

About 215 lines in the engine. **Cutting all of it would not make the engine faster.** It is tidying.

### 13.3 In the mod

| Item | Evidence | Size |
|---|---|---|
| Three tier settings and one tier filter | They serve RS_Main, which is not part of this | 6 settings, 4 menu rows |
| Second set of sweep presets | Same names twice (12.6) | Rename or fold in |
| Per-band page | 24 settings: eight colours, eight widths, eight modes | Used by two Looks and a few sweep presets |

---

## 14. So, did we add too much?

| Part | Worth it? | Evidence |
|---|---|---|
| Darkness | **Yes.** Best value here | 69 shader lines, one compare when off, and Doom cannot do it |
| Fog | **Yes** | One sum, not a simulation. 577 shader lines is long, but it is all in one place |
| Wall glow | **Yes** | Small, and ordinary mods get two-colour glow from it |
| Floor glow | **Yes, but it is stored wrongly** | 1,072 of the 1,616 extra bytes on every draw |
| Glow wave, grain, veins | **Fine** | Only presets that use them pay. Fix 12.3 |
| Bloom | **Yes** | A clear gain over stock. The "keep the old laser look" half adds 16 settings for one checkbox |
| Flashlight | **Yes** | Hand-tracked, synced, and skipped when off |
| Sweeps | **Half** | 134 settings, 35 presets, 10 side effects, three loops on the card and 416 bytes on every draw. The travelling band is good. The rest is a second mod inside this one |
| Looks | **Yes** | They are what makes the rest usable. Fix "None" |

If one thing is done, move the sweep bands and the floor edges out of the per-draw note. Nothing would look different, and
every mod would gain. If a second thing is done, fix Random Look for co-op.

### 14.1 The systems that are not Radiance

So they can be told apart. No Radiance script calls any of these. RS_Ballistics does.

| System | Called from | Engine files, for size |
|---|---|---|
| Smoke | `rs_ballistics/zscript/rsb/flash.zs`, `barrel.zs`, `impact.zs`, `hotspot.zs`, `flamer.zs` | `hw_smokevolume.cpp`, 2,370 lines |
| Sparks and debris (particle definitions) | `trail.zs`, `ejecta.zs`, `impact.zs` | `particledefs.cpp` 2,631, `hw_debrispool.cpp` 1,351 |
| Bullet scars and hot metal (wall damage) | Data lump `DAMAGEDEFS`, `impact.zs` | `hw_surfacedamage.cpp`, 1,099 |
| Fire and glow volumes | `flash.zs`, `impact.zs` | `hw_emissivevolumes.cpp`, 559 |
| Line-shaped lights on tracers (effect lights) | `bullet.zs`, `trail.zs` | `hw_effectlights.cpp`, 568 |
| Heat shimmer, shock waves, flash blindness, ringing ears | `heat.zs`, `flash.zs`, `impact.zs` | Report 10 |
| Broken lamps dimming rooms | `lights.zs` | Report 10 |

Also not Radiance, and with no caller in any mod read here: painted shapes, the tornado and the fight heatmap. They sit in
the same shader (`ShapesAt` and `StandingShapesAt`, 304 lines; the tornado, 124). Report 11 should look at them first.

---

## 15. Not settled

| Question | What would settle it |
|---|---|
| Does any real map pass 9,500 draws in a frame? | Count draws on the biggest test map, both eyes |
| How much time does each effect take in the headset? | One timed run per effect, on and off |
| Does the graphics compiler merge the doubled detail work, or skip it where nothing glows (12.3)? | Look at the compiled shader, or time a grain preset |
| Are the uncalled functions in 13.2 used by a weapon wheel kept elsewhere? | Search that mod |
| Do guests really see a page of refused lines (12.7)? | Two players, host changes a fog preset |
