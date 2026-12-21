# 10. Effects: smoke, sparks, debris, scars, fire and knock-back

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 (`292cf42`).
**Question answered:** what does each effect do, which of the particle systems should win, what do you pay when nothing is happening,
is any of it a danger online, and what could go?

**Checked:** the source of all 18 systems below, from the script call to the draw, their settings, their data lumps, and what happens on a map
change, a savegame and a repair of an online game. **Not checked:** the game was not started. No effect was looked at and nothing was timed.
The maths inside the smoke and collision programs on the card was read for shape, not proved.

**Short names:** `hw_smokevolume.*`, `hw_debrispool.*`, `hw_debrislanding.*`, `hw_surfacedamage.*`, `hw_effectlights.*`, `hw_emissivevolumes.*`,
`hw_exposureimpulse.*`, `hw_levelfield.*` and `hw_levelsolidity.h` are in `src/rendering/hwrenderer/`. `hw_cvars.cpp`, `hw_framecompute.h`,
`hw_debrisframe.h`, `hw_surfacedamageframe.h` and `hw_gpuparticlebuffer.h` are in `src/common/rendering/hwrenderer/data/`. `hw_postprocess_cvars.cpp` is in
`src/common/rendering/hwrenderer/postprocessing/`. `vk_*.cpp` are in `src/common/rendering/vulkan/renderer/`. `particledefs.*`, `volumedefs.*`,
`damagedefs.*`, `surfacedefs.*` and `defblocks.h` are in `src/gamedata/`. `p_affect.*`, `p_pooledparticles.*`, `p_effect.cpp`, `p_mobj.cpp`, `p_map.cpp` and
`a_lightgroup.cpp` are in `src/playsim/`. `s_hearingimpulse.cpp` is in `src/sound/`. `vmthunks.cpp` is in `src/scripting/`. `g_levellocals.h` and `p_saveg.cpp`
are in `src/`. `doombase.zs` is `wadsrc/static/zscript/doombase.zs`.

---

## In plain words

1. This is the best-built part of REMA. Smoke that walls stop, sparks that light the room, chips that bounce and stay, bullet holes that
   last the map, fireballs with real depth.
2. **When no mod asks, all of it is asleep.** No memory, no work on the card. A plain Doom map pays next to nothing.
3. **None of it can put a co-op game out of step.** Every effect is a one-way message: the game shouts, the picture listens.
4. There is one exception, and it is not an effect: knock-back and stun. That is real game rules, and it is built for playing together.
5. **Two particle systems are one too many.** REMA's own runs on the graphics card and is far ahead. The other came with Selaco and only
   Selaco needs it. It goes when Selaco goes.
6. **Your first shot may hitch.** The first bullet hole of a session loads its pictures and asks the card for about 320 MB. The first puff of
   smoke asks for about 190 MB more. Nothing gets them ready beforehand.
7. **With everything going, effects hold about 550 MB of card memory**, plus their pictures. Fine on a big card, a lot on an 8 GB one in VR.
8. Flash blindness and ringing ears are finished and off. Everything else your mods use is on.
9. **Mirrors show no sparks, chips or tracers.** They are drawn for your own view only.
10. If the picture runs slower than about 17 frames a second, some smoke and holes are never drawn. By design.
11. One small fault in the knock-back code. It does not bite in RS_Avatar, Radiance or Ballistics.

---

## The table

| Feature | What it does | Who uses it | On by default | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1.1 REMA's particles | Up to 65,536 sparks, embers and flipbooks on the card | RS_Ballistics | Yes, when asked | LOCAL | Card work only | 1.2, 1.3 | **CORE** |
| 1.2 Selaco's particles | Script-driven particles, one by one | Selaco | Only if a mod defines some | **RISK** if its script changes the game, §1.2 | Script per particle per tic | 1.1 | **MOVE OUT** (**AD**) |
| 1.3 Doom's own particles | Stock | Everybody | Yes | LOCAL | Small | - | **KEEP**, stock |
| 1.4 Debris that stays | Chips and casings that bounce, rest and get kicked | RS_Ballistics | Yes, when asked | LOCAL | One card step a tic | - | **KEEP** |
| 1.5 Collision for particles | A map of what is solid around you | 1.1, 1.4 | Yes, when asked | LOCAL | Up to 1 ms a frame while it fills, 35 MB | - | **KEEP** |
| 2 Smoke | A real cloud: drifts, rises, walls stop it, bullets cut it, lamps light it | RS_Ballistics | Yes, when asked | LOCAL | The dearest effect. About 190 MB | Radiance's fog | **KEEP** |
| 3 Wall damage | Holes, soot, heat and wet that last the map | RS_Ballistics | Yes, when asked | LOCAL | About 320 MB, a look-up on each dot of a hit wall | Stock decals, stamps (`11`) | **KEEP**, smaller by default |
| 4.1 Effect lights | Sparks and tracers light the room | RS_Ballistics, the light kit | Yes, when asked | LOCAL | §4 | Stock lights | **KEEP** |
| 4.2 Fire volumes | Muzzle flames and fireballs with depth | RS_Ballistics | Yes, when asked | LOCAL | One pass | 1.1's `look = fire` | **KEEP** |
| 4.3 Light kit | Searchlights and held lights for scripts | Highway 95 | No. Nothing creates it | SYNCED if the game drives it | Nothing | 4.1 | **KEEP**, small |
| 5.1 Heat shimmer, blast ripples | Bend the picture | RS_Ballistics | Yes, when asked | LOCAL | One pass | - | **KEEP** |
| 5.2 Flash blindness | A close flash washes you out | RS_Ballistics asks | **No** | LOCAL | One pass while it lasts | - | **KEEP** |
| 5.3 Ringing ears | A close blast muffles the world | RS_Ballistics asks | **No** | LOCAL | Tiny | - | **KEEP** |
| 6 Knock-back, stagger, stun | One way to push and stun anything | No caller found in the engine or the three mods. Its notes name RS_WorldHands | Only when asked | **SYNCED** | A few counters | - | **KEEP**, one fix |
| 7.1 Surface names | "This texture is metal" | Wall damage, mods | Yes | SYNCED | At load | - | **CORE** |
| 7.2 One lump reader | Reads all the new lumps | 1.1, 3, 4.2, 7.1 | Yes | - | At load | - | **CORE** |
| 7.3 Live lightmaps | Selaco's lamps switch their baked light | Selaco | Only on such a map | LOCAL | Only when one changes | - | **MOVE OUT** (with **O**) |
| 7.4 Sound effect chains | Named echo and distortion chains | Selaco's lump | Only with that lump | LOCAL | None without it | - | **KEEP** or **O**, §7 |

---

## 1. Particles: which one wins

| | Lines | Where it runs | Lights the room | Hits walls | Safe online |
|---|---|---|---|---|---|
| **REMA's** (`particledefs.cpp`, `hw_gpuparticlebuffer.cpp`, `hw_meshparticles.cpp`) | 8,394, and 4,140 for debris | The card | Yes | Yes | Yes |
| **Selaco's** (`p_pooledparticles.cpp`) | 2,553 | One processor core, with script | No | Floors | Only if its script behaves |
| Doom's own | Stock | One core | No | Partly | Yes |

**REMA's wins, and it is not close.** Write new effects for it only.

### 1.1 REMA's particles

`Level.SpawnParticles` writes a particle's start: where, which way, how long (`g_levellocals.h:3029`). The card works out the rest. Nothing is moved by the
processor (`hw_gpuparticlebuffer.h:20-22`). The ring holds 65,536 (`hw_cvars.cpp:318`). When it is full the oldest go.

- How a particle looks is a data lump, `PARTICLEDEFS`: size, colour, glow and light over its life, a flipbook, or a small 3D model.
- The number of particles is trimmed when frames run late, so the picture thins out before it stutters (`g_levellocals.h:3097-3113`).
- Its dice are its own. It never touches the game's (`doombase.zs:2263-2264`).

`SpawnGpuParticles` is the first version of the same call, with no lump. **RS_Ballistics still uses it in four places** (found by report `15`; this report first said only that the engine does not).
Its old record format is still kept for one test switch, `r_gpuparticles_legacy` (`hw_cvars.cpp:340`). **That switch has done its job.**

### 1.2 Selaco's particles

A mod writes a class per particle type. The engine keeps a pool and can call script for each particle, each tic. With no such class it stops at its first line
(`p_pooledparticles.cpp:1588-1591`).

**Online:** each PC has different particles, because the number depends on each player's settings and distance (`p_pooledparticles.h:10-12`). The engine blocks the two obvious
accidents, spawning things and touching the player (`p_pooledparticles.cpp:102-106`, `:1805-1806`). It cannot block a script that changes the game some other way from inside a particle.
`Level.PooledParticleDensity` answers for this PC only, and says so (`p_pooledparticles.cpp:2190-2193`). They are also written into savegames (`p_saveg.cpp:1140`).

### 1.4 Debris that stays

A particle with a bounce goes to its own pool: 16,384 pieces (`hw_debrisframe.h:42`), 60 seconds on the floor (`hw_debrispool.cpp:59`). Pieces bounce, slide, come to rest, and a blast or a
moving lift throws them again. A handful of chips makes one landing sound, once. The least time left goes first when it is full.

### 1.5 The collision map

Particles know the walls through a small 3D map of what is solid, built around you as you move, at most 1 ms of processor time a frame (`hw_levelfield.h:64`), 34.6 MB (`hw_framecompute.h:490`).
An opening door is redone at once. It exists only while something that needs it was spawned in the last minute (`hw_levelfield.h:19-22`).

---

## 2. Smoke

A box of 256 by 256 by 96 cells around you (`hw_framecompute.h:63`). Each cell holds smoke, soot, heat and wind. Every game tic it drifts and thins. Walls stop it, doors let it
through, a bullet carves a tunnel, a blast blows it out, lamps and lasers light it.

- **Memory:** about 157 MB for the smoke (`hw_cvars.cpp:568-571`) and about 32 MB for the light in it (`hw_smokevolume.cpp:40-45`).
- **Asleep until asked.** It wakes on the first `EmitSmoke` or `CarveSmoke`, and lets the memory go after a minute of clear air (`hw_smokevolume.cpp:166-180`).
- **Processor cost:** 1 ms a frame at most for the walls, and up to 0.5 ms for the light (`hw_smokevolume.h:99`, `:121`, `:127`).
- **Paused is paused.** It steps on the game's clock, at most two steps a frame (`hw_smokevolume.cpp:197`).

`r_smoke_preset` is one dial over five settings (`hw_postprocess_cvars.cpp:287-306`). It starts on 3, Heavy. The engine's own menu shows the five and not the dial.
Its note says RS_Ballistics' menu has it.

**Does it double up with Radiance's fog?** They meet but do not fight. Radiance's is a flat layer worked out from a formula. This is a real cloud. The smoke takes the
room's glow and darkness from Radiance (`hw_smokevolume.cpp:47-53`).

## 3. Wall damage

`Level.PaintSurfaceDamage` presses a mark into the wall or floor it hits. The mark stays for the map, rides a moving door, and glows and cools if it is hot.

- Memory is asked for in one piece when the first mark lands: 16 pages (`hw_surfacedamageframe.h:55-59`), 320 MB with the smaller copies (`hw_surfacedamageframe.h:76`,
  `vk_surfacedamage.cpp:283-289`). That is room for 3,600 patches.
- When it is full, the patches painted longest ago go first.
- **Not painted:** fences and grates, 3D floors, moving polyobjects, sky (`hw_surfacedamage.cpp:652-670`, `:738-739`).
- **Not saved.** Load a game and the walls are clean (`hw_surfacedamage.h:33-34`).

**The first-shot hitch.** The pictures of the marks are read from the packs at the first paint of a session, not at load (`hw_surfacedamage.cpp:255-259`), and the 320 MB is asked for in the
same frame. Smoke does the same with its own memory. Nothing found that does either early. It is worth a look in the headset, and the fix is to do both while the map loads.

**256 MB is a lot for a default.** 128 would still hold 1,800 patches.

## 4. Light and fire

**Effect lights** are short lights that belong to no thing: a spark, a tracer, a flash. Up to 1,024 at once (`hw_effectlights.cpp:44`), sorted into boxes so that each dot asks only the 16 nearest its box
(`:59`). Walls block them. They cost a share of the main drawing program (`11` §4).

**Fire volumes** are little clouds of glowing gas: 32 drawn (`src/common/rendering/hwrenderer/data/hw_emissivevolumeframe.h:45`), 128 alive
(`hw_emissivevolumes.cpp:69`). They follow the gun, light the smoke and look right from the side, which a flat picture never does in VR.

**The light kit** (`wadsrc/static/zscript/rs_lights.zs`) is script for searchlights and held lights. Written for Highway 95, but nothing in it is only for that game. "Nothing creates it until a game calls" (`rs_lights.zs:7-9`).

## 5. Your eyes and ears

| | Default | What it does |
|---|---|---|
| Heat shimmer | on | Air bends over a hot barrel (`hw_cvars.cpp:517`) |
| Blast ripples | on | A ring of bent air races out of a blast (`hw_cvars.cpp:537`) |
| Flash blindness | **off** | At most 60% white (`hw_exposureimpulse.cpp:43`, `:64`), with a comfort mode |
| Ringing ears | **off** | Muffles the world for about 2 seconds, more in a small room. Never the menu or music (`s_hearingimpulse.cpp:34-35`) |

All four judge by where **your** head is, on your PC only. Their notes say the two that are off are off by your choice.

## 6. Knock-back, stagger, stun

`Actor.AffectHit` takes a push and works out what it does: flinch, stagger, knock back, knock down, stun. It uses the monster's own weight, so it works on any mod's monster
(`p_affect.cpp:226-270`). A thrown imp hurts what it lands on. A struck fireball goes back.

**In step online?** Yes. All 14 dials belong to the host (`p_affect.cpp:47-76`), the state is saved and repaired (`p_mobj.cpp:533-544`), and swatting a rocket is refused online unless the
caller says it is safe (`p_affect.cpp:344-350`). The caller must still push on every PC, as `06` says for all game rules.

**One fault. A monster with its own "knocked down" animation is tipped over anyway.** The code means to leave it alone (`p_affect.cpp:297-314`). But the next tic tilts anything that is down
   (`p_affect.cpp:873`), and then forces it back to walking (`p_affect.cpp:847-851`). Only with an `AFFECTDEF` lump that names such animations.

The console command `affect_test` is not blocked online. It would put the game out of step.

## 7. The rest

- **Surface names** (`surfacedefs.h:18-41`): a lump says which textures are metal, wood, glass. Marks, footsteps and debris can all ask the same question. **The right idea.**
- **One lump reader** (`defblocks.h:4-8`): a bad block is skipped with one line in the console. It never stops the game.
- **Live lightmaps** (`a_lightgroup.cpp:1-14`): Selaco only.
- **Sound chains** (`src/common/audio/sound/s_audiofx.cpp`): a mod can name a chain of echo, reverb and distortion. The format is Selaco's. The feature is useful to anyone.
- **Two stock changes:** rocket trails are now sprites by default (`p_effect.cpp:51`), and a railgun in the off hand plays its own sound. Decals wait for their picture to load instead of
  freezing the frame.

## 8. Settings

About 95. All but the ones marked are in the engine's menus.

| Group | Starts | Worth knowing |
|---|---|---|
| `r_smoke`, `r_smoke_quality` | on, 2 | Quality 1 is 59 MB, 2 is 157, 3 is 328, 4 is 472 |
| `r_smoke_preset` | 3 | Not in the engine's own menu |
| `r_damage`, `r_damage_memory` | on, 256 | 64, 128, 256 or 512 |
| `r_debris`, `r_debris_life`, `r_debris_pool` | on, 60, 16384 | Seconds on the floor |
| `r_effectlights`, `_max`, `_perbin`, `_distance` | on, 1024, 16, 1536 | |
| `r_emissivevolumes` | 3 | 0 off, 1 explosions, 2 big guns, 3 all |
| `r_particlecollision`, `r_meshparticles` | on, on | |
| `r_gpuparticles` | on | Not in a menu. The master switch |
| `r_exposureimpulse`, `snd_hearingimpulse` | off, off | §5 |
| `r_effects_governor` | on | `11` §7.3 |
| `affect_*` | 14 dials | Host's. Not in a menu |
| `*_test`, `*_debug`, `r_gpuparticles_legacy`, `_window`, `_cull`, `r_smoke_light_cull` | - | For measuring. Not for players |

## 9. For a mod

Four lumps. None was run here. The keys are from each reader's own notes.

```
// PARTICLEDEFS
particle my_spark
{
    size     = 2 @0, 0.5 @1
    color    = 255 220 160 @0, 255 90 20 @1
    emissive = 4 @0, 0 @1
    gravity  = 600
    collide  = level
    light    = 32, 1
}

// SURFACES
surface metal { walls = "METAL*", "DOOR*"  flats = "STEP?" }

// DAMAGEDEFS
brush my_hole { masks = "damage/hole_a.png", "damage/hole_b.png" }

// VOLUMEDEFS
emissive my_flash { shape = 0, 6, 6  life = 0.06  light = 160, 2 }
```

```
int spark = Level.ParticleDefinition("my_spark");
Level.SpawnParticles(spark, pos, dir, 20, 30, 400, 0.4, 0.8, 0.3);
Level.EmitSmoke(pos, 24, 0.5);
Level.PaintSurfaceDamage(hitPos, wallNormal, "my_hole", 4);
```

| Lump | What for | Read by |
|---|---|---|
| `PARTICLEDEFS` | Sparks, debris, flipbooks, small models | `particledefs.cpp:2161` |
| `VOLUMEDEFS` | Muzzle flames, fireballs | `volumedefs.cpp:445` |
| `DAMAGEDEFS` | Holes and how each surface breaks | `damagedefs.cpp:701` |
| `SURFACES` | What textures are made of | `surfacedefs.cpp:378` |
| `AFFECTDEF` | A monster's own knock-back numbers | `p_affect.cpp:163` |
| `AUDIOFX` | Sound chains | `s_audiofx.cpp` |

**All of these calls are safe from game code.** They return nothing, or a number made from a name that is the same on every PC (`doombase.zs:2289-2294`).
`EmissiveVolumeEnabled` is the exception: it answers for this PC, for choosing what to draw.

## 10. What looks wrong, worst first

1. **The first shot of a session may hitch** (§3). Half a gigabyte of card memory and the mark pictures, at that moment.
2. **About 550 MB of card memory with everything in use** (320 + 157 + 32 + 35). No setting adds them up, and the governor does not look at memory.
3. **No sparks, chips or mesh debris in mirrors** (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:4000`, `:4620`, `:4635`). A choice, written down.
4. **A frame longer than two tics loses effects.** Each message is kept for two tics (`g_levellocals.h:780-785`). A half-second hitch drops the holes and smoke of that time.
5. **Monsters' own knock-down animations are tipped over** (§6).

## 11. Doubles and leftovers

| What | Size | Note |
|---|---|---|
| Selaco's particles | 2,553 lines | Goes with Selaco's other parts. New line **AD** |
| `r_gpuparticles_legacy`, and later `SpawnGpuParticles` | About 120 lines together | The switch can go now. The call can go once RS_Ballistics' four uses move to `SpawnParticles`. Line **AE** |
| The same queue-reading function | 6 copies of about 20 lines | Six lanes each kept their own. Harmless |
| Fire three ways | - | `look = fire` particles, fire volumes, and flat pictures. Volumes for flashes, particles for flames is a fair split |
| Decals, stamps and wall damage | - | Three ways to mark a wall: stock, a glowing flourish, a lasting hole. Each has a job |

**Size of each system**, new lines: smoke 8,598, particles 8,394, debris 4,140, wall damage 3,156, fire volumes 3,151, collision map 2,676, Selaco's particles 2,553, effect lights 2,352, knock-back 1,239,
heat and ripples 885, blindness 814, ears 600.

## 12. Not settled

| Question | What would settle it |
|---|---|
| How long is the first-shot hitch? | `r_perflog` on, fresh start, one pistol shot at a wall |
| What does smoke cost in your headset? | The same log in a long fight, smoke preset 3 against 2 |
| Does anything in your other mods use Selaco's particle classes? | Search them for `ParticleDefinition` as a parent class |
| Does the knock-back fault show in RS_WorldHands? | That mod was not read |
