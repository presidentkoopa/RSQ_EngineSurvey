# QuestZDoom 17.3 — what you can build on it

A teardown of emawind84's QuestZDoom (tag `qzd17.3`) answering one question per topic:
**what can we build as a mod on this exact engine, and how?**

Thirty-one reports plus a melee deep dive, every capability claim cited to `path:line` in the engine
source or, for the Quest native VR layer, in the wrapper repo `github.com/emawind84/QuestZDoom` at tag
`qzd17.3` (cited with the prefix `QuestZDoom:`). Nothing here
is a feature request — it is what the shipped engine already does, and exactly where it stops.

**This is an index, not a wiki.** Find your mechanic in the tables below, go to that section,
and the design is there: what the player physically does, how script detects it, how it
resolves, the tuning knobs, and the real function names.

---

> **QuestZDoom has no netplay** (the owner, 2026-12-21: "qzd has no netplay"). The old Doom network code is still in the
> source, but the app never starts it. A mod for QuestZDoom is a single-player mod: skip every
> "netgame", "desync" and "net-safe" remark in these reports.

## Read these first, whatever you are building

| File | Why |
|---|---|
| **[COVERAGE.md](COVERAGE.md)** | The map of what this folder covers and what it does not, area by area. Read it before trusting the folder on a topic. |
| **[surveys/00_CAPABILITIES.md](surveys/00_CAPABILITIES.md)** | The shared foundation. **§0 is a go/no-go** — read it before writing code. §7 is the thirteen gotchas that silently eat prototypes. |
| **[surveys/11_HUD_MODELS.md](surveys/11_HUD_MODELS.md)** | Who owns a psprite layer decides which hand it rides, whether it survives a weapon switch, and whether it can be a model at all. Read before building any wrist panel, gauge or held instrument. |
| **[surveys/12_MODEL_LOOKS.md](surveys/12_MODEL_LOOKS.md)** | How a model can look: skin and model swaps, recolouring with translations, render styles, custom material and post-process shaders, brightmaps, lights on models, IQM animation, and the arcade tricks they allow. Read before any recolour, glow, aura or shader work. |
| **[surveys/13_ACTORS.md](surveys/13_ACTORS.md)** | What an actor is and everything a mod can set on one, ask of one, or use to find others: all flags, properties, fields and methods, the lifecycle order, states, thinkers, iterators with their exact semantics, tracing flags and VR trace behaviour, and the hard limits. Checked: [verification/13_corrections.log](verification/13_corrections.log). |
| **[surveys/14_ZSCRIPT_LANGUAGE.md](surveys/14_ZSCRIPT_LANGUAGE.md)** | What ZScript itself can do here: which `version` to declare, what the compiler rejects (struct assignment, `Array<Vector3>`), the `extend class` and mixin rules, scopes, and the VM limits. There is no runaway-loop guard and no JIT on Quest. Checked: [verification/14_corrections.log](verification/14_corrections.log). |
| **[surveys/15_EVENTS.md](surveys/15_EVENTS.md)** | Every event hook a mod can use, when it runs in the tic or frame, in what order, and what a Quest controller sends to `InputProcess`. Read before writing any `EventHandler`. Checked: [verification/15_corrections.log](verification/15_corrections.log). |
| **[surveys/16_RENDERING_WORLD.md](surveys/16_RENDERING_WORLD.md)** | Everything about the world look that is not a model: the Quest backend (desktop GL code on GLES 3), sprites, TEXTURES, ANIMDEFS, GLDEFS lights and glow, fog, skies and portals. Distance culls are on by default, lights are off, and sprites never write depth. Checked: [verification/16_corrections.log](verification/16_corrections.log). |
| **[surveys/17_PARTICLES_FX.md](surveys/17_PARTICLES_FX.md)** | Particles, VisualThinkers, decals, trails and screen effects, and which of them show in the headset. Quakes do not move the camera, pain and pickup tints are off, zoom and crosshair do nothing, and every particle is its own draw call per eye. Checked: [verification/17_corrections.log](verification/17_corrections.log). |
| **[surveys/18_SOUND_MUSIC.md](surveys/18_SOUND_MUSIC.md)** | SNDINFO and every script sound call, channels and attenuation, where the listener is in VR, the channel limit, and what the Quest build can play: no HRTF, reverb behind `snd_efx`, MIDI through FluidSynth, which music formats are compiled in. Checked: [verification/18_corrections.log](verification/18_corrections.log). |
| **[surveys/19_HUD_UI.md](surveys/19_HUD_UI.md)** | How a mod shows information and takes menu input, and what each route looks like in the headset: one head-locked HUD quad about 28 by 33 degrees, `Screen.Dim` across the whole eye, menus on a flat screen layer, no 2D crosshair, menus driven by B, A, X and the sticks. Includes a ranked table of ways to show something in VR. Checked: [verification/19_corrections.log](verification/19_corrections.log). |
| **[surveys/20_MAPS_LEVELS.md](surveys/20_MAPS_LEVELS.md)** | What a map and a script acting on a map can do: every line special and ACS function by number, the full `Sector`/`Line`/`Level` script API, what can change at runtime and what is fixed after load, MAPINFO and TERRAIN keys, and how scripted turns interact with the headset yaw. Checked: [verification/20_corrections.log](verification/20_corrections.log). |
| **[surveys/21_INPUT.md](surveys/21_INPUT.md)** | How a mod receives input: the ticcmd, KEYCONF, binds, and the Quest controller mapped control by control. Which controller keys are free in every default state (three), why analogue trigger and grip are a wall, and the ranked ways to give the player a new action. Checked: [verification/21_corrections.log](verification/21_corrections.log). |
| **[surveys/22_NETPLAY_SYNC.md](surveys/22_NETPLAY_SYNC.md)** | **Not needed for QuestZDoom, which has no netplay.** It describes the unused network code left in the source: the sync rules, with the code behind each. VR hand and head data is local-only and stock VR multiplayer is not sync-safe; single player is unaffected.  Checked: [verification/22_corrections.log](verification/22_corrections.log). |
| **[surveys/23_SAVEGAMES.md](surveys/23_SAVEGAMES.md)** | What survives a save and load, what does not, which hooks fire on load, and a table of what each kind of mod change does to old saves. Also where saves live on the headset and why the config is lost on a system close. Checked: [verification/23_corrections.log](verification/23_corrections.log). |
| **[surveys/24_CVARS.md](surveys/24_CVARS.md)** | CVARINFO, how script reads and writes settings and what the engine refuses, every `vr_` cvar with its default and who reads it on Quest, where the config lives on the headset, and how to add a mod option to the VR menu. Checked: [verification/24_corrections.log](verification/24_corrections.log). |
| **[surveys/25_QUEST_COST.md](surveys/25_QUEST_COST.md)** | What each thing a mod does costs on a Quest, from the code: one tic plus one frame must fit in each display period, the CPU waits for the GPU every frame, everything runs on one thread, and there is no frame skip. Includes a cost table per primitive and how to measure on the headset. Checked: [verification/25_corrections.log](verification/25_corrections.log). |
| **[surveys/26_PHYSICS.md](surveys/26_PHYSICS.md)** | How the playsim moves things: the tic order, speed caps (30 per tic only in some cases, 5000 always), friction, gravity, collision flags, forces and knockback, and the VR player: room-scale moves the pawn from the renderer, and the momentum kill wipes outside pushes on a grounded player. Checked: [verification/26_corrections.log](verification/26_corrections.log). |
| **[surveys/27_VR_LAYER.md](surveys/27_VR_LAYER.md)** | The VR layer end to end, Quest first: what `AttackPos`, `OffhandPos`, the angles and `HmdPosition` hold and in which coordinates, every place the game branches on VR, two-hand stabilisation, the four haptic routes a mod can trigger, and what script can do to the camera. Its last section lists the corrections to the October reports. Checked: [verification/27_corrections.log](verification/27_corrections.log). |
| **[surveys/28_GAMEPLAY_CLASSES.md](surveys/28_GAMEPLAY_CLASSES.md)** | The stock object model and how the VR fork changed it: inventory and items, weapons and the two-hand system (what both hands share, where every attack starts, why `NOAUTOFIRE` does not stop refire), the player, and every step of `DamageMobj` in order. Checked: [verification/28_corrections.log](verification/28_corrections.log). |
| **[surveys/29_LUMPS.md](surveys/29_LUMPS.md)** | How to package a mod: every lump and folder name the engine reads and whether copies merge, archive formats, `filter/` folders, load order, LANGUAGE, DECORATE and DEHACKED, and how mods load on Quest. A missing `-file` is dropped silently there, and GAMEINFO `LOAD` needs the `mods/` folder in the path. Checked: [verification/29_corrections.log](verification/29_corrections.log). |
| **[surveys/30_GAME_FLOW.md](surveys/30_GAME_FLOW.md)** | How a game starts, moves between maps, shows its between-map screens and ends, what a mod can script there, and how each screen looks in the headset: only a running level with no menu open is a stereo world. Also services for mod-to-mod calls without a hard dependency. Checked: [verification/30_corrections.log](verification/30_corrections.log). |
| **[surveys/99_OVERLOOKED.md](surveys/99_OVERLOOKED.md)** | Mechanics nobody asked for, found while reading the source. **§1a is the best single find in the survey.** |
| **[surveys/VR_MELEE_ON_QUESTZDOOM_2026-10-24.md](surveys/VR_MELEE_ON_QUESTZDOOM_2026-10-24.md)** | **Melee in depth.** Part One: every hand, hit, swept-test, feedback and netplay primitive ZScript can reach on stock QZD 17.3, cited to `file:line`. Part Two: UltraBadassQuestSaber, RS_ShieldSawQ and the BD22 Quest weapons compared technique by technique, with the trap table and what a fourth implementation should be. Read with [01_MELEE](surveys/01_MELEE.md). **One claim is wrong** (`A_QuakeEx` intensity is not an int): [its corrections](surveys/VR_MELEE_ON_QUESTZDOOM_2026-10-24_CORRECTIONS.md). |

### The five facts that shape every design here

1. **Both hands are fully tracked**, plus the head — `AttackPos`/`AttackAngle`/`AttackPitch`/`AttackRoll`
   and `OffhandPos`/`OffhandAngle`/`OffhandPitch`/`OffhandRoll`, `actor.zs:268-275`, written every frame
   on Quest at `hw_openxrdevice.cpp:587-609`. Gate every read on `OverrideAttackPosDir` (`actor.zs:276`),
   and treat a tic where it is false as "no sample" (it is false for a tic after a load, and after a
   save with a picture, the default).
   Units and conventions: [27_VR_LAYER](surveys/27_VR_LAYER.md) §5.
2. **No velocity fields, 35 Hz sampling.** You difference positions yourself. Test the *chord*
   between samples, never the point, or fast motion passes through targets.
3. **Collision is an axis-aligned square, not a cylinder**, and it cannot be rotated
   (`p_map.cpp:1418-1420`).
4. **Haptics are real on Quest but have no ZScript binding — four back doors work today.** `LineAttack`
   with `LAF_NOINTERACT|LAF_ISOFFHAND` gives a per-hand thump (`p_map.cpp:4764-4769`; define your own
   invisible puff, one is always spawned); `SpawnPlayerMissile` gives the same pulse with a real
   projectile; `A_QuakeEx` gives a shapeable envelope with the VR camera shake off by default
   (`r_utility.cpp:1085-1091`, `:116`) — but **pass `damrad = 0`** or it shoves the player; and setting
   `player.bonuscount` gives a both-hands tick. All four, checked against the Quest path, in
   [27_VR_LAYER §8.4](surveys/27_VR_LAYER.md).
5. **Script cannot pitch or roll the VR view.** Pitch and roll are overwritten from the HMD every frame
   (`hw_openxrdevice.cpp:740-741`, via `hw_entrypoint.cpp:143`). Screen shake and camera kick are walls,
   not choices. Yaw can be snapped (`Angle = x; player.resetDoomYaw = true`) and the view position can
   be moved: [27_VR_LAYER §9](surveys/27_VR_LAYER.md).

---

## "I want to make…" → where to look

| If you are building | Start here | Then |
|---|---|---|
| **Super Punch-Out, Streets of Rage, Condemned** | [01_MELEE](surveys/01_MELEE.md) §4.1-4.8 | §0.2(4) the trap that kills fist mechanics; [VR_MELEE_ON_QUESTZDOOM](surveys/VR_MELEE_ON_QUESTZDOOM_2026-10-24.md) for every primitive in depth |
| **Swordplay, lightsabers, Zelda** | [01_MELEE](surveys/01_MELEE.md) §4.9+ | §2 swept-chord tracing — this is how fast swings hit |
| **Castlevania / Indiana Jones whip** | [05_GRAPPLE_ROPES](surveys/05_GRAPPLE_ROPES.md) §4.3 | [01_MELEE](surveys/01_MELEE.md) for the crack attack |
| **Rocket Jockey** | [05_GRAPPLE_ROPES](surveys/05_GRAPPLE_ROPES.md) **§4.6** | its own full design; the hardest case in the survey |
| **Zelda hookshot, Thief rope arrows** | [05_GRAPPLE_ROPES](surveys/05_GRAPPLE_ROPES.md) §4.1, §4.4 | §3.1 for the wall-normal function |
| **Interstate 76, Matrix highway chase** | [02_VEHICLES](surveys/02_VEHICLES.md) §4.1, §4.9 | **§4.3a — a steering wheel is inside the trap** |
| **Motocross, ExciteBike** | [02_VEHICLES](surveys/02_VEHICLES.md) §4.5, §4.6 | bike bars are safe by construction; see §4.3a |
| **Lucky & Wild** | [02_VEHICLES](surveys/02_VEHICLES.md) §4.10 | uses the shipped two-weapon system |
| **Mechs, cockpits** | [03_MECHS](surveys/03_MECHS.md) §4 | §0 the view-height hinge — one launch settles it |
| **Bullet time, the Matrix lobby** | [10_TIME](surveys/10_TIME.md) §4.1 | buildable today in pure ZScript |
| **Gravity gloves, throwing, human shields** | [06_GRAB_INTERACTION](surveys/06_GRAB_INTERACTION.md) | §2 interpolation decides whether it feels solid |
| **Bows, crossbows, grenades, reload verbs** | [08_BOWS_OFFHAND](surveys/08_BOWS_OFFHAND.md) | draw power = \|AttackPos − OffhandPos\| |
| **Shields, parry, Captain America** | [07_SHIELDS_PARRY](surveys/07_SHIELDS_PARRY.md) | the Hexen Centaur already ships a timed parry |
| **Dashes, slides, wall running** | [09_MOVEMENT](surveys/09_MOVEMENT.md) | §0 two traps that kill every momentum mechanic |
| **Flight, jetpacks, Iron Man** | [04_FLIGHT_6DOF](surveys/04_FLIGHT_6DOF.md) | translation is cheap; rotation is a hard wall |

---

## Every mechanic, by label

**EXISTS** — already in the engine · **BUILDABLE** — script, with named APIs ·
**HACK** — works but abuses something · **WALL** — needs an engine change
Cost: **S** an afternoon · **M** a few days · **L** a week or more

### Fighting and blades — [01_MELEE](surveys/01_MELEE.md)

| Mechanic | Label | Cost |
|---|---|---|
| Two-hand tracking, per-hand weapons and buttons, hand-origin traces | EXISTS | — |
| `freezetics` hit-stop, forced pain, physical duck and lean | EXISTS | — |
| Punch detection and classification (jab/cross/hook/uppercut, body vs head) | BUILDABLE | M |
| Orthodox vs southpaw stance | BUILDABLE | S |
| Guard, slips, weaving | BUILDABLE | S |
| Combos, timing windows, counter-punches | BUILDABLE | M |
| Stagger, knockdown, wall bounce | BUILDABLE | M |
| Grabs, throws, knees, stomps | BUILDABLE | M |
| Blades: edge vs flat, thrust vs slash, clash, parry, deflection | BUILDABLE | M |
| Punch-Out opponents as their own classes | BUILDABLE | M |
| Per-hand rumble via `A_QuakeEx` | HACK | S |
| Slip *direction* | HACK | S |
| Knockdown retrofitted onto third-party monsters | HACK | L |
| Sub-tic hand history (curved gestures only) | WALL | — |
| `weaponStabilised` cannot be suppressed | WALL | — |
| Play-space yaw · prone model · finger tracking · analogue trigger | WALL | — |

### Vehicles — [02_VEHICLES](surveys/02_VEHICLES.md)

| Mechanic | Label | Cost |
|---|---|---|
| Speed (no practical cap in normal play) · traffic as actors | EXISTS | S |
| **Vehicle as player movement override** ← the supported shape | BUILDABLE | M |
| Two-handed handlebars / wheel · throttle on per-hand triggers | BUILDABLE | S |
| Hand-mounted handlebar models | BUILDABLE | S |
| Lean from `HmdPosition` · wheelies, jumps, landing angle | BUILDABLE | M |
| Interstate 76 hardpoints · Lucky & Wild · modular damage · car-as-mech | BUILDABLE | M |
| Riding a separate vehicle actor (strictly worse than the override) | HACK | L |
| Jumping between moving vehicles | HACK | L |
| Head-locked cockpit · analogue trigger value · rider carry | WALL | — |

### Mechs — [03_MECHS](surveys/03_MECHS.md)

| Mechanic | Label | Cost |
|---|---|---|
| Weapon hardpoints per arm (shipped offhand system) | EXISTS | — |
| Player scale and view height · heat · stomps · enter/exit via `MorphPlayer` | BUILDABLE | S |
| Cockpit built from spawned actors · grabbed levers · legs-follow-torso · per-limb damage | BUILDABLE | M |
| Cockpit as a psprite · screen shake / bob / view kick · native second facing | WALL | — |
| `player.camera` on a non-player actor (kills all VR input) | WALL | — |

### Flight — [04_FLIGHT_6DOF](surveys/04_FLIGHT_6DOF.md)

| Mechanic | Label | Cost |
|---|---|---|
| Plane-style "fly where you look" · throttle/stick split | EXISTS | S |
| Jetpack · hover | BUILDABLE | S |
| Iron Man palm flight, both hands | BUILDABLE | M |
| View pitch/roll in VR · room-scale Z · Descent-style zero-g | WALL | — |

### Grapples, ropes, whips — [05_GRAPPLE_ROPES](surveys/05_GRAPPLE_ROPES.md)

| Mechanic | Label | Cost |
|---|---|---|
| Hookshot, player-pull | BUILDABLE | S |
| Hookshot including enemy-pull · whip · rope arrows · hand-over-hand | BUILDABLE | M |
| Swinging pendulum with momentum carry | BUILDABLE | M |
| **Rocket Jockey** — moving anchor, tension, snap | BUILDABLE | L |
| Corner-wrapping rope | BUILDABLE | L |
| Rope rendering (segment chain; no line primitive) | HACK | M |
| Haptics · multiplayer hand-driven ropes | WALL | — |

### Grabbing and interaction — [06_GRAB_INTERACTION](surveys/06_GRAB_INTERACTION.md)

| Mechanic | Label | Cost |
|---|---|---|
| Human shields · gravity-glove ray (`TRF_USEWEAPON`) | EXISTS | — |
| Windows through two-sided lines | BUILDABLE | S |
| Grab inert objects · grab live enemies · throwing · catching projectiles | BUILDABLE | M |
| Hand-driven door and switch activation | BUILDABLE | M |
| Physically pushing or pulling doors | HACK | M |
| Breaking through one-sided walls (no runtime geometry) | WALL | — |

### Shields and parry — [07_SHIELDS_PARRY](surveys/07_SHIELDS_PARRY.md)

| Mechanic | Label | Cost |
|---|---|---|
| Projectile interception · hitscan interception · dynamic resizing | EXISTS | S |
| Parry with reflection (`P_ReflectOffActor`) | EXISTS | S |
| Shield bash (`LAF_ISOFFHAND`) · deployable shield · durability | BUILDABLE | S |
| Plate following the hand · thrown and returning shield · sword-and-board | BUILDABLE | M |
| Melee block (player-side cone) | HACK | S |
| Blocking line of sight, melee, splash, or aggro · reflecting hitscans | WALL | — |

### Bows and offhand verbs — [08_BOWS_OFFHAND](surveys/08_BOWS_OFFHAND.md)

| Mechanic | Label | Cost |
|---|---|---|
| Grenade pin-pull · lighter dwell · flare strike · shotgun pump · slide rack | BUILDABLE | S |
| Crossbow cranking | BUILDABLE | S–M |
| Bow nock / draw / release · magazine insertion | BUILDABLE | M |
| `bTwoHanded` for a bow (it deletes the hand you need) | WALL | — |

### Movement — [09_MOVEMENT](surveys/09_MOVEMENT.md)

| Mechanic | Label | Cost |
|---|---|---|
| Ground dash · air dash · backstep · double jump | BUILDABLE | S |
| Slide | BUILDABLE | M |
| Wall run | BUILDABLE | L |
| Eye-space vignette · view pitch/roll/yaw · room-scale Z | WALL | — |

### Time — [10_TIME](surveys/10_TIME.md)

| Mechanic | Label | Cost |
|---|---|---|
| Global freeze with hand-picked exceptions (`Level.SetFrozen` + `timefreezer`) | BUILDABLE | S |
| Per-actor slow via `freezetics` duty cycle | BUILDABLE | S |
| Catching a bullet · two-handed melee in slow-mo | BUILDABLE | M |
| Bounded replay of a few actors | BUILDABLE | L |
| Global time scale (`i_timescale` unreachable from script) | WALL | — |
| Rewind · smooth slowed motion (no interpolation stretch) | WALL | — |

---

## The engine asks, ranked

Every report was told to name the missing piece behind a WALL. These came up most:

1. **A ZScript binding for `VRMode::Vibrate`** (`hw_vrmodes.h:94`). Named by five reports as the
   highest-value addition. The implementation already exists and works on Quest — this is a
   thunk, not a feature. Something like `PlayerInfo.Vibrate(hand, duration, intensity)`:
   additive, default-inert, useful to every mod. Note that haptics are already reachable four ways
   without it (`LineAttack`, `SpawnPlayerMissile`, `A_QuakeEx`, `player.bonuscount`;
   [27_VR_LAYER §8.4](surveys/27_VR_LAYER.md)); the binding would replace those hacks with a chosen
   duration and strength.
2. **A script-settable view-angle offset applied after the HMD pose is read.** Unlocks screen
   shake, camera kick, vehicle and mech feel, dash roll — currently all walls.
3. **A mod-settable gate on the two-hand stabilisation condition** (Quest:
   `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:131-142`; PC: `gl_openvr.cpp:1717`).
4. **Per-actor interpolation stretch** — would make slow-motion smooth instead of strobing.
5. **Runtime geometry creation** — breaking through walls, real rope rendering.

---

## Before anyone commits a week

From `00_CAPABILITIES.md` §0, and it takes five minutes:

1. The Quest build is settled: it is OpenXR (`USE_OPENXR` is defined in `mobile/Android_src.mk:15`), and
   its hand poses are filled by the wrapper (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:147-195`).
   Only for a PC build, check whether it was built with `ENABLE_OPENVR`: on PC the OpenXR path **is not
   compiled at all**, and OpenVR is off by default (`src/CMakeLists.txt:418`).
2. Print `AttackPos` and `OffhandPos` from `DoEffect` for a few tics in the real build. They
   must move, and they must differ from each other. If they are equal you are on the non-VR
   fallback and every hand-driven design here reads the viewpoint instead of a hand. With a menu open
   they are equal by design (the fallback is written every frame).

---

*Surveyed against tag `qzd17.3` of github.com/emawind84/gzdoom, and for the Quest native layer tag
`qzd17.3` of github.com/emawind84/QuestZDoom. The engine was read, never edited. Where a report could not find something, it says so rather than guessing.*
