# 13 — Actors: flags, properties, states, thinkers, iterators, tracers

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every `path:line` is repo-relative at that tag. A path that starts with
`QuestZDoom:` is in the wrapper repo `github.com/emawind84/QuestZDoom` at its tag `qzd17.3`, which holds the
Quest's native OpenXR layer and pins this engine as a submodule.

**The question:** what is an actor on stock QZD 17.3, and what is the complete set of things a mod can set
on one, ask of one, and do to find others?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works through a side door with a cost) or **WALL** (needs an engine change; the
missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Costs are read
from what the code does per call and per tic. They are not measured.

**How the lists were made.** The surface is too large to type by hand, so every table in §3 to §6, §9 and
the flag tables in §10 to §13 was printed by a script from the source files, and each table says which
pattern it came from. Rows carry the declaration line and, for natives, the line of the C++ binding. The
"fork" marks come from a second mechanical step: the files `thingdef_data.cpp`, `thingdef_properties.cpp`,
`actor.h`, `statnums.h`, `p_linetracedata.h`, `actor.zs`, `attacks.zs`, `constants.zs` and `weapons.zs` were
diffed against the same files of upstream `ZDoom/gzdoom` tag `g4.14.2`, fetched from GitHub on the day of
writing. "Fork" means "present here, absent from that upstream file". It says nothing about other upstream
versions.

**Reports this one links to instead of repeating:** `14_ZSCRIPT_LANGUAGE` (the language, `property` and
`flagdef` syntax, scopes), `15_EVENTS` (event hooks and their order), `18_SOUND_MUSIC`, `12_MODEL_LOOKS`
(rendering), `20_MAPS_LEVELS` (sectors, lines, MAPINFO number tables), `22_NETPLAY_SYNC`, `23_SAVEGAMES`,
`10_TIME` (freeze), and the mechanic reports `00_CAPABILITIES` §3, `01_MELEE` §3, `05_GRAPPLE_ROPES` §3,
`06_GRAB_INTERACTION` §3. Physics detail (step rules, z movement, friction) belongs to report 26
(`26_PHYSICS`); §12 here only lists the entry points.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Read any actor flag from ZScript as `bNAME` | EXISTS | S | §3 |
| 2 | Write any actor flag at runtime | EXISTS, except `bNOSECTOR`, `bNOBLOCKMAP`, `bISPUFF` (read-only for mods) | S | §3.3 |
| 3 | Change `NOSECTOR` / `NOBLOCKMAP` at runtime with a correct relink | EXISTS (`A_ChangeLinkFlags`, or `A_ChangeFlag` by name) | S | §3.3 |
| 4 | Set a flag by string name (flag chosen at runtime) | EXISTS (`A_ChangeFlag`, deprecated but live). Reading by name: only through the deprecated jumper `A_CheckFlag`; `CheckFlag` is private | S | §3.3 |
| 5 | Define your own flags and properties on your own classes | EXISTS (`flagdef`, `property`; report 14 §10) | S | §4 |
| 6 | Set `DoomEdNum`, `SpawnID`, `ConversationID` from a ZScript class | **WALL in the class body**; EXISTS through MAPINFO `DoomEdNums` / `SpawnNums` / `ConversationIDs` | S | §13.4 |
| 7 | Run code once when an actor is created, before anything else sees it | EXISTS (`BeginPlay` override) | S | §7 |
| 8 | Run code when an actor is removed | EXISTS (`OnDestroy` override, `WorldThingDestroyed`) | S | §7 |
| 9 | State machines with inline code, random durations, inheritance | EXISTS | S | §8 |
| 10 | A 0-tic state loop that never ends | Guarded: after 300000 steps the actor is destroyed | — | §8.6 |
| 11 | A non-actor object that ticks every tic and is saved | EXISTS (`class RSx : Thinker`, `new`) | S | §9 |
| 12 | Choose when in the tic your thinker runs | EXISTS (`ChangeStatNum`, 21 user slots `STAT_USER`..`STAT_USER_MAX`) | S | §9 |
| 13 | Park an actor so it stops ticking at no cost | HACK (`ChangeStatNum` below 32; `10_TIME` §2.7) | S | §9.4 |
| 14 | Visit every actor of a class | EXISTS (`ThinkerIterator`) | M to L: walks every thinker in the searched lists | §10.1 |
| 15 | Visit every actor with a tid | EXISTS (`Level.CreateActorIterator`) | S: one hash chain of 128 | §10.2 |
| 16 | Visit actors near a point | EXISTS (`BlockThingsIterator`); the "radius" is a square of blockmap cells, with no distance test | S to M | §10.3 |
| 17 | Visit lines near a point | EXISTS (`BlockLinesIterator`) | S to M | §10.4 |
| 18 | Walk the actors inside one sector | EXISTS (`Sector.thinglist` + `Actor.snext`) | S | §10.5 |
| 19 | Count or find actors of a class within a distance (`CheckProximity`) | EXISTS, but it scans every actor in the level | M to L | §10.6 |
| 20 | Ray trace with full hit data (`LineTrace`) | EXISTS | S per trace | §11.1 |
| 21 | Ray trace from the VR hand (`TRF_USEWEAPON`, `TRF_ISOFFHAND`) | EXISTS for zero offsets. With non-zero `offsetforward`/`offsetside` the start point is built on an unset vector (code reading) | S | §11.1 |
| 22 | Ray trace with a per-hit callback (`LineTracer`) | EXISTS | S + one VM call per hit | §11.2 |
| 23 | A trace with thickness (swept box or sphere) | **WALL** | — | §11.6, walls |
| 24 | Hitscan attack from either hand (`LineAttack`, `LAF_ISOFFHAND`) | EXISTS; for a player in VR the hand origin is always used | S | §11.4 |
| 25 | Line of sight test (`CheckSight`) | EXISTS; reject table first, then a blockmap walk | S to M | §11.5 |
| 26 | Spawn anything anywhere (`Actor.Spawn`) | EXISTS | S + the actor's own cost | §13.1 |
| 27 | Spawn from the hand that holds the weapon (`SXF_RELATIVETOWEAPON`, `SpawnPlayerMissile`) | EXISTS | S | §13.2, §13.3 |
| 28 | Replace a class everywhere (`replaces`, `CheckReplacement`) | EXISTS (report 15 for the event side) | S | §13.5 |
| 29 | Create an actor with `new` | **WALL** (aborts the VM); use `Spawn` | — | §9.3 |
| 30 | A hard cap on the number of actors | None found | cost only | §15 |

---

## 1. Twelve facts that shape the whole area

1. **An actor is a thinker with a position.** `Actor` derives from `Thinker`
   (`wadsrc/static/zscript/actors/actor.zs:77`), and `Thinker` derives from `Object` and is `play` scoped
   (`wadsrc/static/zscript/doombase.zs:149`). Everything in §9 about thinkers applies to actors.
2. **An actor sits in up to four engine lists at once**, and most "find" functions walk exactly one of
   them: the thinker list for its stat number (`src/playsim/dthinker.cpp:80-93`), its sector's thing list
   (`src/playsim/p_maputl.cpp:478-483`), the blockmap cells its box touches (`p_maputl.cpp:508-557`), and
   the tid hash if its tid is not 0 (`src/playsim/p_mobj.cpp:3159-3182`). Which list a search walks decides
   its cost and what it can miss.
3. **`NOBLOCKMAP` and `NOSECTOR` are link state, not just bits.** `UnlinkFromWorld` and `LinkToWorld` read
   them to decide which lists to touch (`p_maputl.cpp:289`, `:331`, `:472`, `:508`). Flipping the bit
   without a relink leaves the actor in a list it will never be removed from, so the engine marks those two
   fields read-only for mod code (`src/scripting/thingdef_data.cpp:121-122`, `:77`) and offers
   `A_ChangeLinkFlags` (`actor.zs:1068-1074`).
4. **Collision "radius" is half the side of an axis-aligned square.** That is covered in `00_CAPABILITIES`
   §3.2. The same holds for `BlockThingsIterator`: it has no distance test at all (§10.3).
5. **Spawning is immediate, the first tick is not.** `Spawn` returns a fully linked actor after
   `BeginPlay` has run (`p_mobj.cpp:4975-5000`, `:4943-4950`). `PostBeginPlay`, then the
   `WorldThingSpawned` event, then the first `Tick` run later, from the thinker loop
   (`dthinker.cpp:602-621`, `p_mobj.cpp:5148-5152`).
6. **The spawn state's action is skipped** unless the state has `NoDelay`. `ConstructActor` sets the state
   pointer directly (`p_mobj.cpp:4835-4840`); `CheckNoDelay` runs the action once on the first tick if the
   flag is there (`p_mobj.cpp:4545-4570`).
7. **Stat numbers below 32 never tick.** The run loop starts at `STAT_FIRST_THINKING`
   (`dthinker.cpp:147-150`; value 32 at `src/playsim/statnums.h:51`). A default `ThinkerIterator` also
   starts there (`dthinker.cpp:936-942`), so parked thinkers are invisible to it.
8. **Ticking order is stat number first, then creation order.** Lower stat numbers tick first; inside one
   list new thinkers go to the tail (`dthinker.cpp:147-150`, `:92`). Player input is processed before the
   thinker loop (`src/p_tick.cpp:166-173`), and each actor's inventory `DoEffect` runs at the start of
   that actor's own `Tick` (`p_mobj.cpp:4003-4018`).
9. **`self` is not always the object that owns the state.** In a weapon or overlay state `self` is the
   player pawn and `invoker` is the weapon (`src/playsim/p_pspr.cpp:605`, `src/scripting/thingdef.cpp:173-199`).
   Calling a weapon-state function on the wrong object aborts with a type error (`src/gamedata/info.cpp:129-160`).
10. **Hitscans, player missiles and several spawns silently move to the VR hand** when the firing pawn has
    `OverrideAttackPosDir` (`src/playsim/p_map.cpp:4784-4800`, `p_mobj.cpp:7476-7523`, `:7331-7347`). That
    flag is written by the renderer (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:438`), for the
    pawn of the rendered camera only. `22_NETPLAY_SYNC` §7 has the netgame consequences.
11. **This fork adds no actor flag and no actor property.** The flag tables and the property file are
    byte-for-byte the upstream 4.14.2 ones except for one `#include` and one native struct registration
    (diff, see "How the lists were made"). The VR additions are ten read-only fields and two functions on
    `Actor` (§5, §6), six bit constants (§11, §13), and on `Weapon` four flags and one script property,
    `UseRange` (§3.6).
12. **There is no cap on actors, only cost.** No limit constant was found (§15). Every actor that is not
    parked is ticked once per tic by `AActor::Tick` (`p_mobj.cpp:3910`), and the cheapest path through it
    is still a dozen tests (§17).

---

## 2. What an actor is

**Class chain.** `Object` → `Thinker` → `Actor`. `Thinker` gives `Tick`, `PostBeginPlay`, `OnLoad`,
`ChangeStatNum` and the `Level` pointer (`doombase.zs:187-192`). `Actor` adds position, state, flags and
about 460 functions (§6).

**Creation.** Only `Actor.Spawn` and the functions built on it create actors (`actor.zs:765`, native
`p_mobj.cpp:5002-5011`). `new` on an actor class throws "Cannot create actors with 'new'"
(`src/scripting/backend/codegen_doom.cpp:1023-1027`). An abstract class cannot be spawned: `StaticSpawn`
prints a message and returns null (`p_mobj.cpp:4981-4986`).

**Class data and instance data.** Every actor class has a default instance. A new actor starts as a copy of
it; the `Default` block (§4) fills it at load. Script reads it with `GetDefaultByType(cls)` or
`someActor.default` (report 14 §13). Fields marked `meta` live on the class, not the instance
(`actor.zs:279-297`).

**The four lists.**

| List | Joined when | Left when | Order inside | Walked by |
|---|---|---|---|---|
| Thinker list for its stat number | created (`src/g_levellocals.h:427-435`) | destroyed (`dthinker.cpp:690-699`) | creation order, new at the tail (`dthinker.cpp:92`) | the tick loop, `ThinkerIterator` |
| Sector thing list | linked, unless `NOSECTOR` (`p_maputl.cpp:472-483`) | unlinked (`p_maputl.cpp:289-304`) | newest link first (`p_maputl.cpp:478-483`) | `Sector.thinglist` / `snext` |
| Blockmap cells | linked, unless `NOBLOCKMAP`; one node per cell the box `pos ± radius` touches (`p_maputl.cpp:508-557`) | unlinked (`p_maputl.cpp:331-348`) | newest link first per cell (`p_maputl.cpp:538-547`) | `BlockThingsIterator`, collision, hitscans, radius attacks |
| Tid hash, 128 buckets | tid set to non-zero (`p_mobj.cpp:3159-3182`; bucket = `tid & 127`, `src/playsim/actor.h:1387`) | tid changed or actor destroyed (`p_mobj.cpp:3189-3202`, `:5292`) | newest first (`p_mobj.cpp:3174-3176`) | `ActorIterator` |

A blockmap cell is 128 map units square (`src/gamedata/p_blockmap.h:46`).

**Every move relinks.** `SetOrigin` unlinks, sets the position, links again and recomputes floor and
ceiling (`p_maputl.cpp:563-571`). `SetXYZ` (`actor.zs:754`) writes the position without relinking; use it
only between your own `UnlinkFromWorld` / `LinkToWorld` pair (`actor.zs:841-842`).

**The Quest build compiles all of this.** The files this report cites are in the Android source list:
`mobile/Android_src.mk:187` (`p_actionfunctions.cpp`), `:194-196` (`p_map.cpp`, `p_maputl.cpp`,
`p_mobj.cpp`), `:202` (`p_states.cpp`), `:204` (`p_tick.cpp`), `:254` (`p_sight.cpp`), `:259`
(`dthinker.cpp`), `:263` (`p_trace.cpp`), `:327` (`vmiterators.cpp`), `:329` (`vmthunks_actors.cpp`),
`:331-332` (`thingdef_data.cpp`, `thingdef_properties.cpp`). No `#ifdef __MOBILE__` was found in the cited
ranges.

---

## 3. Flags

### 3.1 How the tables work

`thingdef_data.cpp` holds three tables of `{bit, name, field offset, field size, access}` entries
(`thingdef_data.cpp:76-81`):

| Table | Lines | Usable in `Default` / DECORATE as `+NAME` | Has a script field `bNAME` |
|---|---|---|---|
| `ActorFlagDefs` | `thingdef_data.cpp:115-422` | yes | yes |
| `MoreFlagDefs` | `thingdef_data.cpp:425-470` | yes (DECORATE; ZScript too, see below) | no |
| `InternalActorFlagDefs` | `thingdef_data.cpp:84-112` | no | yes |

The "use" column of `FlagLists` encodes this: bit 1 means "search for `+NAME`", bit 2 means "make a script
field" (`thingdef_data.cpp:472-477`, `:567`, `:936`). `SynthesizeFlagFields` creates one native bit field
named `b` + name for every entry of a table with bit 2 (`thingdef_data.cpp:930-959`). That is why
`actor.zs` declares no flag: the comment at `actor.zs:92` says so.

A flag name in a ZScript `Default` block is looked up with `strict` set (`src/scripting/zscript/zcc_compile_doom.cpp:810`),
which searches the first two tables only (`thingdef_data.cpp:564`). Script-defined flags (`flagdef`) are
tried first (`thingdef_data.cpp:520-557`).

Flag words: `flags` to `flags9` are the nine gameplay words (enums at `actor.h:127`, `:174`, `:215`,
`:252`, `:291`, `:329`, `:366`, `:403`, `:439`), `renderflags` and `renderflags2` (`actor.h:453`, `:499`),
`BounceFlags` (`actor.h:528`), `effects` (`src/playsim/p_effect.h:47` for one of its bits) and the object
flag word (`src/common/objects/dobjgc.h:26`).

### 3.2 Every actor flag, by purpose

How built: `python3` over `thingdef_data.cpp`, one row per `DEFINE_FLAG`, `DEFINE_PROTECTED_FLAG` and
`DEFINE_FLAG2` line inside `ActorFlagDefs`; the "constant at" column is the first line in `actor.h`,
`p_effect.h` or `dobjgc.h` that defines the constant. 287 flags. The comment on the constant's line
in `actor.h` is the engine's own one-line description of each flag; open it there. Grouping is by this
report, by purpose; the engine has no such grouping. "Table line" is the line in `thingdef_data.cpp`.

**A. Collision and blocking**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `PICKUP` | `MF_PICKUP` | `flags` | `actor.h:144` | `:117` |
| `SPECIAL` | `MF_SPECIAL` | `flags` | `actor.h:129` | `:118` |
| `SOLID` | `MF_SOLID` | `flags` | `actor.h:130` | `:119` |
| `SHOOTABLE` | `MF_SHOOTABLE` | `flags` | `actor.h:131` | `:120` |
| `NOSECTOR` (read-only for mods) | `MF_NOSECTOR` | `flags` | `actor.h:132` | `:121` |
| `NOBLOCKMAP` (read-only for mods) | `MF_NOBLOCKMAP` | `flags` | `actor.h:134` | `:122` |
| `NOCLIP` | `MF_NOCLIP` | `flags` | `actor.h:145` | `:129` |
| `CANPASS` | `MF2_PASSMOBJ` | `flags2` | `actor.h:188` | `:158` |
| `THRUGHOST` | `MF2_THRUGHOST` | `flags2` | `actor.h:192` | `:160` |
| `THRUACTORS` | `MF2_THRUACTORS` | `flags2` | `actor.h:199` | `:166` |
| `NONSHOOTABLE` | `MF2_NONSHOOTABLE` | `flags2` | `actor.h:205` | `:172` |
| `GHOST` | `MF3_GHOST` | `flags3` | `actor.h:220` | `:181` |
| `DONTOVERLAP` | `MF3_DONTOVERLAP` | `flags3` | `actor.h:225` | `:185` |
| `NOBLOCKMONST` | `MF3_NOBLOCKMONST` | `flags3` | `actor.h:237` | `:197` |
| `ACTLIKEBRIDGE` | `MF4_ACTLIKEBRIDGE` | `flags4` | `actor.h:261` | `:211` |
| `SPECTRAL` | `MF4_SPECTRAL` | `flags4` | `actor.h:273` | `:220` |
| `NOINTERACTION` | `MF5_NOINTERACTION` | `flags5` | `actor.h:314` | `:253` |
| `THRUSPECIES` | `MF6_THRUSPECIES` | `flags6` | `actor.h:332` | `:265` |
| `MTHRUSPECIES` | `MF6_MTHRUSPECIES` | `flags6` | `actor.h:333` | `:266` |
| `TOUCHY` | `MF6_TOUCHY` | `flags6` | `actor.h:340` | `:273` |
| `VULNERABLE` | `MF6_VULNERABLE` | `flags6` | `actor.h:343` | `:276` |
| `BLOCKEDBYSOLIDACTORS` | `MF6_BLOCKEDBYSOLIDACTORS` | `flags6` | `actor.h:350` | `:280` |
| `ALLOWTHRUFLAGS` | `MF7_ALLOWTHRUFLAGS` | `flags7` | `actor.h:390` | `:310` |
| `BLOCKASPLAYER` | `MF8_BLOCKASPLAYER` | `flags8` | `actor.h:407` | `:321` |
| `ALLOWTHRUBITS` | `MF8_ALLOWTHRUBITS` | `flags8` | `actor.h:419` | `:332` |
| `CROSSLINECHECK` | `MF8_CROSSLINECHECK` | `flags8` | `actor.h:432` | `:345` |

**B. Movement and physics**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `SPAWNCEILING` | `MF_SPAWNCEILING` | `flags` | `actor.h:139` | `:126` |
| `NOGRAVITY` | `MF_NOGRAVITY` | `flags` | `actor.h:140` | `:127` |
| `DROPOFF` | `MF_DROPOFF` | `flags` | `actor.h:143` | `:128` |
| `FLOAT` | `MF_FLOAT` | `flags` | `actor.h:147` | `:130` |
| `TELEPORT` | `MF_TELEPORT` | `flags` | `actor.h:148` | `:131` |
| `INFLOAT` | `MF_INFLOAT` | `flags` | `actor.h:155` | `:137` |
| `SKULLFLY` | `MF_SKULLFLY` | `flags` | `actor.h:162` | `:140` |
| `NOLIFTDROP` | `MF_NOLIFTDROP` | `flags` | `actor.h:168` | `:144` |
| `WINDTHRUST` | `MF2_WINDTHRUST` | `flags2` | `actor.h:177` | `:149` |
| `BLASTED` | `MF2_BLASTED` | `flags2` | `actor.h:179` | `:151` |
| `FLOORCLIP` | `MF2_FLOORCLIP` | `flags2` | `actor.h:181` | `:152` |
| `SPAWNFLOAT` | `MF2_SPAWNFLOAT` | `flags2` | `actor.h:182` | `:153` |
| `NOTELEPORT` | `MF2_NOTELEPORT` | `flags2` | `actor.h:183` | `:154` |
| `PUSHABLE` | `MF2_PUSHABLE` | `flags2` | `actor.h:185` | `:156` |
| `SLIDESONWALLS` | `MF2_SLIDE` | `flags2` | `actor.h:186` | `:157` |
| `CANNOTPUSH` | `MF2_CANNOTPUSH` | `flags2` | `actor.h:191` | `:159` |
| `TELESTOMP` | `MF2_TELESTOMP` | `flags2` | `actor.h:197` | `:164` |
| `FLOATBOB` | `MF2_FLOATBOB` | `flags2` | `actor.h:198` | `:165` |
| `CANTLEAVEFLOORPIC` | `MF2_CANTLEAVEFLOORPIC` | `flags2` | `actor.h:204` | `:171` |
| `FLOORHUGGER` | `MF3_FLOORHUGGER` | `flags3` | `actor.h:217` | `:178` |
| `CEILINGHUGGER` | `MF3_CEILINGHUGGER` | `flags3` | `actor.h:218` | `:179` |
| `SPECIALFLOORCLIP` | `MF3_SPECIALFLOORCLIP` | `flags3` | `actor.h:222` | `:182` |
| `DONTSPLASH` | `MF3_DONTSPLASH` | `flags3` | `actor.h:223` | `:184` |
| `DONTBLAST` | `MF3_DONTBLAST` | `flags3` | `actor.h:233` | `:193` |
| `CANBLAST` | `MF3_CANBLAST` | `flags3` | `actor.h:234` | `:194` |
| `NOTELEOTHER` | `MF3_NOTELEOTHER` | `flags3` | `actor.h:243` | `:202` |
| `FIXMAPTHINGPOS` | `MF4_FIXMAPTHINGPOS` | `flags4` | `actor.h:260` | `:210` |
| `DONTFALL` | `MF4_DONTFALL` | `flags4` | `actor.h:268` | `:215` |
| `NODROPOFF` | `MF5_NODROPOFF` | `flags5` | `actor.h:295` | `:236` |
| `MOVEWITHSECTOR` | `MF5_MOVEWITHSECTOR` | `flags5` | `actor.h:325` | `:262` |
| `NOTELEFRAG` | `MF6_NOTELEFRAG` | `flags6` | `actor.h:339` | `:272` |
| `CANJUMP` | `MF6_CANJUMP` | `flags6` | `actor.h:341` | `:274` |
| `JUMPDOWN` | `MF6_JUMPDOWN` | `flags6` | `actor.h:342` | `:275` |
| `RELATIVETOFLOOR` | `MF6_RELATIVETOFLOOR` | `flags6` | `actor.h:362` | `:288` |
| `NOTELESTOMP` | `MF7_NOTELESTOMP` | `flags7` | `actor.h:369` | `:291` |
| `ALWAYSTELEFRAG` | `MF7_ALWAYSTELEFRAG` | `flags7` | `actor.h:370` | `:292` |
| `DONTTHRUST` | `MF7_DONTTHRUST` | `flags7` | `actor.h:376` | `:297` |
| `LAXTELEFRAGDMG` | `MF7_LAXTELEFRAGDMG` | `flags7` | `actor.h:388` | `:308` |
| `NOFRICTION` | `MF8_NOFRICTION` | `flags8` | `actor.h:410` | `:324` |
| `NOFRICTIONBOUNCE` | `MF8_NOFRICTIONBOUNCE` | `flags8` | `actor.h:411` | `:325` |
| `RETARGETAFTERSLAM` | `MF8_RETARGETAFTERSLAM` | `flags8` | `actor.h:412` | `:326` |
| `FALLDAMAGE` | `MF8_FALLDAMAGE` | `flags8` | `actor.h:416` | `:328` |
| `AVOIDHAZARDS` | `MF8_AVOIDHAZARDS` | `flags8` | `actor.h:428` | `:341` |
| `STAYONLIFT` | `MF8_STAYONLIFT` | `flags8` | `actor.h:429` | `:342` |
| `ONLYSLAMSOLID` | `MF8_ONLYSLAMSOLID` | `flags8` | `actor.h:435` | `:348` |
| `NOAUTOOFFSKULLFLY` | `MF9_NOAUTOOFFSKULLFLY` | `flags9` | `actor.h:449` | `:358` |

**C. Projectiles and reflection**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `MISSILE` | `MF_MISSILE` | `flags` | `actor.h:149` | `:132` |
| `SPAWNSOUNDSOURCE` | `MF_SPAWNSOUNDSOURCE` | `flags` | `actor.h:165` | `:142` |
| `DONTREFLECT` | `MF2_DONTREFLECT` | `flags2` | `actor.h:176` | `:148` |
| `DONTSEEKINVISIBLE` | `MF2_DONTSEEKINVISIBLE` | `flags2` | `actor.h:178` | `:150` |
| `RIPPER` | `MF2_RIP` | `flags2` | `actor.h:184` | `:155` |
| `SEEKERMISSILE` | `MF2_SEEKERMISSILE` | `flags2` | `actor.h:210` | `:175` |
| `REFLECTIVE` | `MF2_REFLECTIVE` | `flags2` | `actor.h:211` | `:176` |
| `EXPLOCOUNT` | `MF3_EXPLOCOUNT` | `flags3` | `actor.h:228` | `:188` |
| `SKYEXPLODE` | `MF3_SKYEXPLODE` | `flags3` | `actor.h:231` | `:191` |
| `SCREENSEEKER` | `MF3_SCREENSEEKER` | `flags3` | `actor.h:241` | `:200` |
| `BLOODLESSIMPACT` | `MF3_BLOODLESSIMPACT` | `flags3` | `actor.h:244` | `:203` |
| `NOEXPLODEFLOOR` | `MF3_NOEXPLODEFLOOR` | `flags3` | `actor.h:245` | `:204` |
| `RANDOMIZE` | `MF4_RANDOMIZE` | `flags4` | `actor.h:258` | `:209` |
| `STRIFEDAMAGE` | `MF4_STRIFEDAMAGE` | `flags4` | `actor.h:262` | `:212` |
| `SHIELDREFLECT` | `MF4_SHIELDREFLECT` | `flags4` | `actor.h:280` | `:225` |
| `DEFLECT` | `MF4_DEFLECT` | `flags4` | `actor.h:281` | `:226` |
| `GETOWNER` | `MF5_GETOWNER` | `flags5` | `actor.h:294` | `:235` |
| `DONTRIP` | `MF5_DONTRIP` | `flags5` | `actor.h:312` | `:251` |
| `CANTSEEK` | `MF5_CANTSEEK` | `flags5` | `actor.h:322` | `:260` |
| `NOBOSSRIP` | `MF6_NOBOSSRIP` | `flags6` | `actor.h:331` | `:264` |
| `STEPMISSILE` | `MF6_STEPMISSILE` | `flags6` | `actor.h:338` | `:271` |
| `THRUREFLECT` | `MF7_THRUREFLECT` | `flags7` | `actor.h:379` | `:300` |
| `MIRRORREFLECT` | `MF7_MIRRORREFLECT` | `flags7` | `actor.h:380` | `:301` |
| `AIMREFLECT` | `MF7_AIMREFLECT` | `flags7` | `actor.h:381` | `:302` |
| `HITTARGET` | `MF7_HITTARGET` | `flags7` | `actor.h:382` | `:303` |
| `HITMASTER` | `MF7_HITMASTER` | `flags7` | `actor.h:383` | `:304` |
| `HITTRACER` | `MF7_HITTRACER` | `flags7` | `actor.h:384` | `:305` |
| `NOSHIELDREFLECT` | `MF7_NOSHIELDREFLECT` | `flags7` | `actor.h:395` | `:315` |
| `HITOWNER` | `MF8_HITOWNER` | `flags8` | `actor.h:409` | `:323` |
| `STOPRAILS` | `MF8_STOPRAILS` | `flags8` | `actor.h:414` | `:327` |

**D. Puffs, blood and decals**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `NOBLOOD` | `MF_NOBLOOD` | `flags` | `actor.h:153` | `:135` |
| `ALWAYSPUFF` | `MF3_ALWAYSPUFF` | `flags3` | `actor.h:221` | `:183` |
| `PUFFONACTORS` | `MF3_PUFFONACTORS` | `flags3` | `actor.h:247` | `:205` |
| `ALLOWPARTICLES` | `MF4_ALLOWPARTICLES` | `flags4` | `actor.h:282` | `:227` |
| `BLOODSPLATTER` | `MF5_BLOODSPLATTER` | `flags5` | `actor.h:301` | `:240` |
| `NOBLOODDECALS` | `MF5_NOBLOODDECALS` | `flags5` | `actor.h:305` | `:244` |
| `PUFFGETSOWNER` | `MF5_PUFFGETSOWNER` | `flags5` | `actor.h:316` | `:255` |
| `NODECAL` | `MF7_NODECAL` | `flags7` | `actor.h:386` | `:306` |
| `FORCEDECAL` | `MF7_FORCEDECAL` | `flags7` | `actor.h:387` | `:307` |
| `ISPUFF` (read-only for mods) | `MF9_ISPUFF` | `flags9` | `actor.h:447` | `:356` |

**E. Damage given and taken**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `NODAMAGETHRUST` | `MF2_NODMGTHRUST` | `flags2` | `actor.h:196` | `:162` |
| `INVULNERABLE` | `MF2_INVULNERABLE` | `flags2` | `actor.h:207` | `:173` |
| `DORMANT` | `MF2_DORMANT` | `flags2` | `actor.h:208` | `:174` |
| `NORADIUSDMG` | `MF3_NORADIUSDMG` | `flags3` | `actor.h:219` | `:180` |
| `DONTMORPH` | `MF3_DONTMORPH` | `flags3` | `actor.h:226` | `:186` |
| `DONTSQUASH` | `MF3_DONTSQUASH` | `flags3` | `actor.h:227` | `:187` |
| `STAYMORPHED` | `MF3_STAYMORPHED` | `flags3` | `actor.h:232` | `:192` |
| `FOILINVUL` | `MF3_FOILINVUL` | `flags3` | `actor.h:242` | `:201` |
| `FORCERADIUSDMG` | `MF4_FORCERADIUSDMG` | `flags4` | `actor.h:267` | `:214` |
| `DONTHARMCLASS` | `MF4_DONTHARMCLASS` | `flags4` | `actor.h:279` | `:224` |
| `EXTREMEDEATH` | `MF4_EXTREMEDEATH` | `flags4` | `actor.h:284` | `:228` |
| `NOEXTREMEDEATH` | `MF4_NOEXTREMEDEATH` | `flags4` | `actor.h:283` | `:229` |
| `DONTDRAIN` | `MF5_DONTDRAIN` | `flags5` | `actor.h:293` | `:234` |
| `NOFORWARDFALL` | `MF5_NOFORWARDFALL` | `flags5` | `actor.h:296` | `:237` |
| `NODAMAGE` | `MF5_NODAMAGE` | `flags5` | `actor.h:299` | `:239` |
| `OLDRADIUSDMG` | `MF5_OLDRADIUSDMG` | `flags5` | `actor.h:302` | `:241` |
| `DEHEXPLOSION` | `MF5_DEHEXPLOSION` | `flags5` | `actor.h:303` | `:242` |
| `PIERCEARMOR` | `MF5_PIERCEARMOR` | `flags5` | `actor.h:304` | `:243` |
| `NOPAIN` | `MF5_NOPAIN` | `flags5` | `actor.h:307` | `:246` |
| `SPECIALFIREDAMAGE` | `MF5_SPECIALFIREDAMAGE` | `flags5` | `actor.h:317` | `:256` |
| `PAINLESS` | `MF5_PAINLESS` | `flags5` | `actor.h:324` | `:261` |
| `FORCEPAIN` | `MF6_FORCEPAIN` | `flags6` | `actor.h:334` | `:267` |
| `DONTHARMSPECIES` | `MF6_DONTHARMSPECIES` | `flags6` | `actor.h:337` | `:270` |
| `ADDITIVEPOISONDAMAGE` | `MF6_ADDITIVEPOISONDAMAGE` | `flags6` | `actor.h:351` | `:278` |
| `ADDITIVEPOISONDURATION` | `MF6_ADDITIVEPOISONDURATION` | `flags6` | `actor.h:352` | `:279` |
| `DOHARMSPECIES` | `MF6_DOHARMSPECIES` | `flags6` | `actor.h:358` | `:284` |
| `POISONALWAYS` | `MF6_POISONALWAYS` | `flags6` | `actor.h:357` | `:285` |
| `HARMFRIENDS` | `MF7_HARMFRIENDS` | `flags7` | `actor.h:373` | `:294` |
| `BUDDHA` | `MF7_BUDDHA` | `flags7` | `actor.h:374` | `:295` |
| `FOILBUDDHA` | `MF7_FOILBUDDHA` | `flags7` | `actor.h:375` | `:296` |
| `ALLOWPAIN` | `MF7_ALLOWPAIN` | `flags7` | `actor.h:377` | `:298` |
| `CAUSEPAIN` | `MF7_CAUSEPAIN` | `flags7` | `actor.h:378` | `:299` |
| `FORCEZERORADIUSDMG` | `MF7_FORCEZERORADIUSDMG` | `flags7` | `actor.h:396` | `:316` |
| `NOSECTORDAMAGE` | `MF9_NOSECTORDAMAGE` | `flags9` | `actor.h:446` | `:355` |
| `FORCESECTORDAMAGE` | `MF9_FORCESECTORDAMAGE` | `flags9` | `actor.h:448` | `:357` |

**F. Death, corpses and bosses**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `CORPSE` | `MF_CORPSE` | `flags` | `actor.h:154` | `:136` |
| `ICECORPSE` | `MF_ICECORPSE` | `flags` | `actor.h:170` | `:146` |
| `BOSS` | `MF2_BOSS` | `flags2` | `actor.h:193` | `:161` |
| `DONTGIB` | `MF3_DONTGIB` | `flags3` | `actor.h:236` | `:196` |
| `NOICEDEATH` | `MF4_NOICEDEATH` | `flags4` | `actor.h:256` | `:208` |
| `BOSSDEATH` | `MF4_BOSSDEATH` | `flags4` | `actor.h:257` | `:232` |
| `DONTCORPSE` | `MF6_DONTCORPSE` | `flags6` | `actor.h:356` | `:283` |
| `ICESHATTER` | `MF7_ICESHATTER` | `flags7` | `actor.h:389` | `:309` |
| `USEKILLSCRIPTS` | `MF7_USEKILLSCRIPTS` | `flags7` | `actor.h:391` | `:311` |
| `NOKILLSCRIPTS` | `MF7_NOKILLSCRIPTS` | `flags7` | `actor.h:392` | `:312` |
| `SMASHABLE` | `MF7_SMASHABLE` | `flags7` | `actor.h:394` | `:314` |
| `E1M8BOSS` | `MF8_E1M8BOSS` | `flags8` | `actor.h:421` | `:334` |
| `E2M8BOSS` | `MF8_E2M8BOSS` | `flags8` | `actor.h:422` | `:335` |
| `E3M8BOSS` | `MF8_E3M8BOSS` | `flags8` | `actor.h:423` | `:336` |
| `E4M8BOSS` | `MF8_E4M8BOSS` | `flags8` | `actor.h:424` | `:337` |
| `E4M6BOSS` | `MF8_E4M6BOSS` | `flags8` | `actor.h:425` | `:338` |
| `MAP07BOSS1` | `MF8_MAP07BOSS1` | `flags8` | `actor.h:426` | `:339` |
| `MAP07BOSS2` | `MF8_MAP07BOSS2` | `flags8` | `actor.h:427` | `:340` |

**G. Monster AI, sight and targeting**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `AMBUSH` | `MF_AMBUSH` | `flags` | `actor.h:136` | `:123` |
| `JUSTHIT` | `MF_JUSTHIT` | `flags` | `actor.h:137` | `:124` |
| `JUSTATTACKED` | `MF_JUSTATTACKED` | `flags` | `actor.h:138` | `:125` |
| `SHADOW` | `MF_SHADOW` | `flags` | `actor.h:152` | `:134` |
| `FRIENDLY` | `MF_FRIENDLY` | `flags` | `actor.h:166` | `:143` |
| `STEALTH` | `MF_STEALTH` | `flags` | `actor.h:169` | `:145` |
| `ISMONSTER` | `MF3_ISMONSTER` | `flags3` | `actor.h:230` | `:190` |
| `NOTARGET` | `MF3_NOTARGET` | `flags3` | `actor.h:235` | `:195` |
| `AVOIDMELEE` | `MF3_AVOIDMELEE` | `flags3` | `actor.h:240` | `:199` |
| `QUICKTORETALIATE` | `MF4_QUICKTORETALIATE` | `flags4` | `actor.h:255` | `:207` |
| `SEESDAGGERS` | `MF4_SEESDAGGERS` | `flags4` | `actor.h:269` | `:216` |
| `INCOMBAT` | `MF4_INCOMBAT` | `flags4` | `actor.h:270` | `:217` |
| `LOOKALLAROUND` | `MF4_LOOKALLAROUND` | `flags4` | `actor.h:271` | `:218` |
| `STANDSTILL` | `MF4_STANDSTILL` | `flags4` | `actor.h:272` | `:219` |
| `NOSPLASHALERT` | `MF4_NOSPLASHALERT` | `flags4` | `actor.h:275` | `:221` |
| `NOTARGETSWITCH` | `MF4_NOTARGETSWITCH` | `flags4` | `actor.h:277` | `:223` |
| `FRIGHTENED` | `MF4_FRIGHTENED` | `flags4` | `actor.h:285` | `:230` |
| `ALWAYSFAST` | `MF5_ALWAYSFAST` | `flags5` | `actor.h:308` | `:247` |
| `NEVERFAST` | `MF5_NEVERFAST` | `flags5` | `actor.h:309` | `:248` |
| `ALWAYSRESPAWN` | `MF5_ALWAYSRESPAWN` | `flags5` | `actor.h:310` | `:249` |
| `NEVERRESPAWN` | `MF5_NEVERRESPAWN` | `flags5` | `actor.h:311` | `:250` |
| `NOINFIGHTING` | `MF5_NOINFIGHTING` | `flags5` | `actor.h:313` | `:252` |
| `SUMMONEDMONSTER` | `MF5_SUMMONEDMONSTER` | `flags5` | `actor.h:319` | `:257` |
| `NOVERTICALMELEERANGE` | `MF5_NOVERTICALMELEERANGE` | `flags5` | `actor.h:320` | `:258` |
| `NOFEAR` | `MF6_NOFEAR` | `flags6` | `actor.h:335` | `:268` |
| `SEEINVISIBLE` | `MF6_SEEINVISIBLE` | `flags6` | `actor.h:355` | `:282` |
| `NOTAUTOAIMED` | `MF6_NOTAUTOAIMED` | `flags6` | `actor.h:360` | `:286` |
| `NEVERTARGET` | `MF7_NEVERTARGET` | `flags7` | `actor.h:368` | `:290` |
| `NOINFIGHTSPECIES` | `MF7_NOINFIGHTSPECIES` | `flags7` | `actor.h:397` | `:317` |
| `FORCEINFIGHTING` | `MF7_FORCEINFIGHTING` | `flags7` | `actor.h:398` | `:318` |
| `FRIGHTENING` | `MF8_FRIGHTENING` | `flags8` | `actor.h:405` | `:320` |
| `DONTFACETALKER` | `MF8_DONTFACETALKER` | `flags8` | `actor.h:408` | `:322` |
| `MINVISIBLE` | `MF8_MINVISIBLE` | `flags8` | `actor.h:417` | `:329` |
| `MVISBLOCKED` | `MF8_MVISBLOCKED` | `flags8` | `actor.h:418` | `:330` |
| `DONTFOLLOWPLAYERS` | `MF8_DONTFOLLOWPLAYERS` | `flags8` | `actor.h:430` | `:343` |
| `SEEFRIENDLYMONSTERS` | `MF8_SEEFRIENDLYMONSTERS` | `flags8` | `actor.h:431` | `:344` |
| `MASTERNOSEE` | `MF8_MASTERNOSEE` | `flags8` | `actor.h:433` | `:346` |
| `SHADOWAIM` | `MF9_SHADOWAIM` | `flags9` | `actor.h:441` | `:350` |
| `DOSHADOWBLOCK` | `MF9_DOSHADOWBLOCK` | `flags9` | `actor.h:442` | `:351` |
| `SHADOWBLOCK` | `MF9_SHADOWBLOCK` | `flags9` | `actor.h:443` | `:352` |
| `SHADOWAIMVERT` | `MF9_SHADOWAIMVERT` | `flags9` | `actor.h:444` | `:353` |

**H. Line and thing special activation**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `ACTIVATEIMPACT` | `MF2_IMPACT` | `flags2` | `actor.h:200` | `:167` |
| `CANPUSHWALLS` | `MF2_PUSHWALL` | `flags2` | `actor.h:201` | `:168` |
| `ACTIVATEMCROSS` | `MF2_MCROSS` | `flags2` | `actor.h:202` | `:169` |
| `ACTIVATEPCROSS` | `MF2_PCROSS` | `flags2` | `actor.h:203` | `:170` |
| `CANUSEWALLS` | `MF4_CANUSEWALLS` | `flags4` | `actor.h:264` | `:213` |
| `USESPECIAL` | `MF5_USESPECIAL` | `flags5` | `actor.h:306` | `:245` |
| `BUMPSPECIAL` | `MF6_BUMPSPECIAL` | `flags6` | `actor.h:336` | `:269` |
| `NOTRIGGER` | `MF6_NOTRIGGER` | `flags6` | `actor.h:347` | `:277` |

**I. Counting, map spawn, menus, saves**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `DROPPED` | `MF_DROPPED` | `flags` | `actor.h:151` | `:133` |
| `COUNTKILL` | `MF_COUNTKILL` | `flags` | `actor.h:159` | `:138` |
| `COUNTITEM` | `MF_COUNTITEM` | `flags` | `actor.h:160` | `:139` |
| `NOTDMATCH` | `MF_NOTDMATCH` | `flags` | `actor.h:163` | `:141` |
| `SYNCHRONIZED` | `MF4_SYNCHRONIZED` | `flags4` | `actor.h:276` | `:222` |
| `NOSKIN` | `MF4_NOSKIN` | `flags4` | `actor.h:259` | `:231` |
| `COUNTSECRET` | `MF5_COUNTSECRET` | `flags5` | `actor.h:297` | `:238` |
| `NOMENU` | `MF6_NOMENU` | `flags6` | `actor.h:353` | `:281` |
| `NOTONAUTOMAP` | `MF6_NOTONAUTOMAP` | `flags6` | `actor.h:361` | `:287` |
| `WEAPONSPAWN` | `MF7_WEAPONSPAWN` | `flags7` | `actor.h:372` | `:293` |
| `NOSAVEGAME` | `OF_Transient` | `ObjectFlags` | `dobjgc.h:26` | `:416` |

**J. Time**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `NOTIMEFREEZE` | `MF5_NOTIMEFREEZE` | `flags5` | `actor.h:315` | `:254` |

**K. Sound**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `FULLVOLACTIVE` | `MF3_FULLVOLACTIVE` | `flags3` | `actor.h:229` | `:189` |
| `FULLVOLDEATH` | `MF3_FULLVOLDEATH` | `flags3` | `actor.h:239` | `:198` |
| `FULLVOLSEE` | `MF8_FULLVOLSEE` | `flags8` | `actor.h:420` | `:333` |

**L. Rendering**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `DONTTRANSLATE` | `MF2_DONTTRANSLATE` | `flags2` | `actor.h:195` | `:163` |
| `BRIGHT` | `MF5_BRIGHT` | `flags5` | `actor.h:321` | `:259` |
| `SPRITEANGLE` | `MF7_SPRITEANGLE` | `flags7` | `actor.h:393` | `:313` |
| `ABSVIEWANGLES` | `MF8_ABSVIEWANGLES` | `flags8` | `actor.h:415` | `:331` |
| `ADDLIGHTLEVEL` | `MF8_ADDLIGHTLEVEL` | `flags8` | `actor.h:434` | `:347` |
| `DECOUPLEDANIMATIONS` | `MF9_DECOUPLEDANIMATIONS` | `flags9` | `actor.h:445` | `:354` |
| `VISIBILITYPULSE` | `FX_VISIBILITYPULSE` | `effects` | `p_effect.h:48` | `:361` |
| `ROCKETTRAIL` | `FX_ROCKET` | `effects` | `p_effect.h:45` | `:362` |
| `GRENADETRAIL` | `FX_GRENADE` | `effects` | `p_effect.h:46` | `:363` |
| `INVISIBLE` | `RF_INVISIBLE` | `renderflags` | `actor.h:479` | `:364` |
| `FORCEYBILLBOARD` | `RF_FORCEYBILLBOARD` | `renderflags` | `actor.h:480` | `:365` |
| `FORCEXYBILLBOARD` | `RF_FORCEXYBILLBOARD` | `renderflags` | `actor.h:481` | `:366` |
| `ROLLSPRITE` | `RF_ROLLSPRITE` | `renderflags` | `actor.h:482` | `:367` |
| `FLATSPRITE` | `RF_FLATSPRITE` | `renderflags` | `actor.h:477` | `:368` |
| `WALLSPRITE` | `RF_WALLSPRITE` | `renderflags` | `actor.h:476` | `:369` |
| `DONTFLIP` | `RF_DONTFLIP` | `renderflags` | `actor.h:483` | `:370` |
| `ROLLCENTER` | `RF_ROLLCENTER` | `renderflags` | `actor.h:484` | `:371` |
| `MASKROTATION` | `RF_MASKROTATION` | `renderflags` | `actor.h:485` | `:372` |
| `ABSMASKANGLE` | `RF_ABSMASKANGLE` | `renderflags` | `actor.h:486` | `:373` |
| `ABSMASKPITCH` | `RF_ABSMASKPITCH` | `renderflags` | `actor.h:487` | `:374` |
| `XFLIP` | `RF_XFLIP` | `renderflags` | `actor.h:455` | `:375` |
| `YFLIP` | `RF_YFLIP` | `renderflags` | `actor.h:456` | `:376` |
| `INTERPOLATEANGLES` | `RF_INTERPOLATEANGLES` | `renderflags` | `actor.h:488` | `:377` |
| `DONTINTERPOLATE` | `RF_DONTINTERPOLATE` | `renderflags` | `actor.h:490` | `:378` |
| `SPRITEFLIP` | `RF_SPRITEFLIP` | `renderflags` | `actor.h:492` | `:379` |
| `ZDOOMTRANS` | `RF_ZDOOMTRANS` | `renderflags` | `actor.h:493` | `:380` |
| `CASTSPRITESHADOW` | `RF_CASTSPRITESHADOW` | `renderflags` | `actor.h:494` | `:381` |
| `NOSPRITESHADOW` | `RF_NOSPRITESHADOW` | `renderflags` | `actor.h:496` | `:382` |
| `INVISIBLEINMIRRORS` | `RF2_INVISIBLEINMIRRORS` | `renderflags2` | `actor.h:501` | `:383` |
| `ONLYVISIBLEINMIRRORS` | `RF2_ONLYVISIBLEINMIRRORS` | `renderflags2` | `actor.h:502` | `:384` |
| `BILLBOARDFACECAMERA` | `RF2_BILLBOARDFACECAMERA` | `renderflags2` | `actor.h:503` | `:385` |
| `BILLBOARDNOFACECAMERA` | `RF2_BILLBOARDNOFACECAMERA` | `renderflags2` | `actor.h:504` | `:386` |
| `FLIPSPRITEOFFSETX` | `RF2_FLIPSPRITEOFFSETX` | `renderflags2` | `actor.h:505` | `:387` |
| `FLIPSPRITEOFFSETY` | `RF2_FLIPSPRITEOFFSETY` | `renderflags2` | `actor.h:506` | `:388` |
| `CAMFOLLOWSPLAYER` | `RF2_CAMFOLLOWSPLAYER` | `renderflags2` | `actor.h:507` | `:389` |
| `ISOMETRICSPRITES` | `RF2_ISOMETRICSPRITES` | `renderflags2` | `actor.h:508` | `:390` |
| `SQUAREPIXELS` | `RF2_SQUAREPIXELS` | `renderflags2` | `actor.h:509` | `:391` |
| `STRETCHPIXELS` | `RF2_STRETCHPIXELS` | `renderflags2` | `actor.h:510` | `:392` |
| `LIGHTMULTALPHA` | `RF2_LIGHTMULTALPHA` | `renderflags2` | `actor.h:511` | `:393` |

**M. Bouncing**

| Flag (`+NAME`, `bNAME`) | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `BOUNCEONWALLS` | `BOUNCE_Walls` | `BounceFlags` | `actor.h:530` | `:396` |
| `BOUNCEONFLOORS` | `BOUNCE_Floors` | `BounceFlags` | `actor.h:531` | `:397` |
| `BOUNCEONCEILINGS` | `BOUNCE_Ceilings` | `BounceFlags` | `actor.h:532` | `:398` |
| `ALLOWBOUNCEONACTORS` | `BOUNCE_Actors` | `BounceFlags` | `actor.h:533` | `:399` |
| `BOUNCEAUTOOFF` | `BOUNCE_AutoOff` | `BounceFlags` | `actor.h:535` | `:400` |
| `BOUNCELIKEHERETIC` | `BOUNCE_HereticType` | `BounceFlags` | `actor.h:536` | `:401` |
| `CANBOUNCEWATER` | `BOUNCE_CanBounceWater` | `BounceFlags` | `actor.h:543` | `:402` |
| `NOWALLBOUNCESND` | `BOUNCE_NoWallSound` | `BounceFlags` | `actor.h:540` | `:403` |
| `NOBOUNCESOUND` | `BOUNCE_Quiet` | `BounceFlags` | `actor.h:541` | `:404` |
| `BOUNCEONACTORS` | `BOUNCE_AllActors` | `BounceFlags` | `actor.h:534` | `:405` |
| `EXPLODEONWATER` | `BOUNCE_ExplodeOnWater` | `BounceFlags` | `actor.h:542` | `:406` |
| `MBFBOUNCER` | `BOUNCE_MBF` | `BounceFlags` | `actor.h:546` | `:407` |
| `BOUNCEAUTOOFFFLOORONLY` | `BOUNCE_AutoOffFloorOnly` | `BounceFlags` | `actor.h:547` | `:408` |
| `USEBOUNCESTATE` | `BOUNCE_UseBounceState` | `BounceFlags` | `actor.h:548` | `:409` |
| `DONTBOUNCEONSHOOTABLES` | `BOUNCE_NotOnShootables` | `BounceFlags` | `actor.h:549` | `:410` |
| `BOUNCEONUNRIPPABLES` | `BOUNCE_BounceOnUnrips` | `BounceFlags` | `actor.h:550` | `:411` |
| `DONTBOUNCEONSKY` | `BOUNCE_NotOnSky` | `BounceFlags` | `actor.h:551` | `:412` |
| `KEEPBOUNCEANGLE` | `BOUNCE_KeepAngle` | `BounceFlags` | `actor.h:553` | `:413` |
| `BOUNCEMODIFIESPITCH` | `BOUNCE_ModifyPitch` | `BounceFlags` | `actor.h:554` | `:414` |

**Flags by another name.** Seven table names differ from their constant: `RIPPER` is `MF2_RIP`,
`SLIDESONWALLS` is `MF2_SLIDE`, `CANPASS` is `MF2_PASSMOBJ`, `NODAMAGETHRUST` is `MF2_NODMGTHRUST`,
`ACTIVATEIMPACT` / `CANPUSHWALLS` / `ACTIVATEMCROSS` / `ACTIVATEPCROSS` are `MF2_IMPACT` / `MF2_PUSHWALL` /
`MF2_MCROSS` / `MF2_PCROSS` (`thingdef_data.cpp:155-170`), and `NOSAVEGAME` is the object flag
`OF_Transient` (`thingdef_data.cpp:416`).

### 3.3 Reading and writing flags from script

| Way | Declared | What it does | Notes |
|---|---|---|---|
| `bNAME` field | synthesized, `thingdef_data.cpp:930-959` | direct bit read and write | no side effects at all: no relink, no counter update |
| `+NAME` / `-NAME` in `Default` | `zcc_compile_doom.cpp:782-830` | sets the class default | unknown name is a compile error (`zcc_compile_doom.cpp:826-829`) |
| `A_ChangeFlag(string, bool)` | `actor.zs:1230`, native `src/playsim/p_actionfunctions.cpp:2695-2703` | name lookup, then set | deprecated since 2.3 but live; relinks and recounts (below) |
| `A_CheckFlag(string, statelabel, int ptr)` | `wadsrc/static/zscript/actors/checks.zs:171-174`; it wraps `CheckFlag` (`checks.zs:169`, native `p_actionfunctions.cpp:2711-2719`) | name lookup on the pointed actor; returns the label's state if set, else null | deprecated since 2.3 and an `action` function. `CheckFlag` itself is `private`, so a mod cannot call it. A bad name prints "Unknown flag" (`src/scripting/thingdef_properties.cpp:258-262`) |
| `A_ChangeLinkFlags(blockmap, sector)` | `actor.zs:1068-1074` | unlink, set `bNoBlockmap` / `bNoSector`, link | the supported way to change the two link flags |
| `A_ChangeCountFlags(kill, item, secret)` | `actor.zs:1231`, native `p_actionfunctions.cpp:2722-2752` | sets `COUNTKILL` / `COUNTITEM` / `COUNTSECRET` and fixes the level totals | |

**Read-only flags.** Three entries use `DEFINE_PROTECTED_FLAG`: `NOSECTOR`, `NOBLOCKMAP`
(`thingdef_data.cpp:121-122`) and `ISPUFF` (`thingdef_data.cpp:356`). The macro adds
`VARF_ReadOnly|VARF_InternalAccess` (`thingdef_data.cpp:77`). The compiler lets a read-only field be
written only when the code comes from the same archive as the engine's own scripts
(`src/common/scripting/backend/codegen.cpp:190`). So `bNoBlockmap = true` in a mod is a compile error,
while the same line inside `A_ChangeLinkFlags` in `actor.zs:1071` compiles.

**What `A_ChangeFlag` does that a bit write does not** (`thingdef_properties.cpp:148-202`):

- For `NOBLOCKMAP` and `NOSECTOR` it unlinks before and links after (`thingdef_properties.cpp:186-191`).
- It subtracts the actor from the level's monster, item and secret totals before the change and adds it
  back after, so toggling `COUNTKILL`, `COUNTITEM`, `COUNTSECRET`, `FRIENDLY` or `ISMONSTER` by name keeps
  the totals right (`thingdef_properties.cpp:173-175`, `:194-196`). A direct `bCountKill = false` does not.
- It accepts the deprecated names of §3.4 (`thingdef_properties.cpp:177-180`).
- An unknown name only prints a debug message (`thingdef_properties.cpp:198-201`).

**Flags that need more than the bit.** By code reading:

| Flag | Why a bare write is not enough | Use |
|---|---|---|
| `NOBLOCKMAP`, `NOSECTOR` | link lists (fact 3) | `A_ChangeLinkFlags` |
| `COUNTKILL`, `COUNTITEM`, `COUNTSECRET` | level totals are kept by hand (`p_mobj.cpp:4955-4969`) | `A_ChangeCountFlags` or `ClearCounters` (`actor.zs:720`) |
| `DORMANT` | going dormant also changes state and `tics` (`p_mobj.cpp:5218-5236`) | `Deactivate` / `Activate` |
| `SOLID`, `SHOOTABLE`, `THRUACTORS` and the other collision bits | none: they are tested when a move or trace happens (for example `p_map.cpp:4919`, `:5249-5250`) | plain write is fine |
| `NOINTERACTION` | the tick path forces `NOBLOCKMAP` on by itself, with a relink, the first time it runs (`p_mobj.cpp:3988-3996`) | plain write; expect the actor to leave the blockmap |
| `NOGRAVITY` | an actor whose `Gravity` is 0 gets it forced on at spawn (`p_mobj.cpp:4820-4821`) | plain write |

### 3.4 Deprecated and dummy flag names

How built: the `DEFINE_DEPRECATED_FLAG`, `DEFINE_FLAG2_DEPRECATED` and `DEFINE_DUMMY_FLAG` rows of
`ActorFlagDefs` and `MoreFlagDefs`. A deprecated flag has no bit: setting it calls `HandleDeprecatedFlags`,
which writes a property instead (`thingdef_properties.cpp:276-362`). In ZScript, using one from version
4.13 on gives a warning (`zcc_compile_doom.cpp:813-817`). They have no `bNAME` field, except the two
emulated ones. A dummy name in a ZScript `Default` block compiles: it is found by the strict search
(`thingdef_data.cpp:564-567`), has offset -1 and index `DEPF_UNUSED` (`thingdef_data.cpp:81`,
`src/scripting/thingdef.h:219`), and `HandleDeprecatedFlags` does nothing for that index
(`thingdef_properties.cpp:359-361`). The three marked deprecated (`FASTER`, `FASTMELEE`,
`EXPLODEONDEATH`) also print the deprecation warning; the rest are silent. By code reading; not compiled.

| Name | Kind | What setting it does | Table line |
|---|---|---|---|
| `MISSILEMORE` | deprecated since 4.13.0, still works | changes `MissileChanceMult` (`thingdef_properties.cpp:332-343`); `bMISSILEMORE` exists as an emulated deprecated field (`thingdef_data.cpp:944-955`) | `thingdef_data.cpp:419` |
| `MISSILEEVENMORE` | deprecated since 4.13.0, still works | changes `MissileChanceMult` (`thingdef_properties.cpp:345-355`); emulated field as above | `thingdef_data.cpp:420` |
| `FIREDAMAGE` | deprecated since 4.13.0, still works | `DamageType` = Fire (`thingdef_properties.cpp:280-282`) | `thingdef_data.cpp:430` |
| `ICEDAMAGE` | deprecated since 4.13.0, still works | `DamageType` = Ice (`thingdef_properties.cpp:283-285`) | `thingdef_data.cpp:431` |
| `LOWGRAVITY` | deprecated since 4.13.0, still works | `Gravity` = 1/8 (`thingdef_properties.cpp:286-288`) | `thingdef_data.cpp:432` |
| `SHORTMISSILERANGE` | deprecated since 4.13.0, still works | `maxtargetrange` = 896 (`thingdef_properties.cpp:289-291`) | `thingdef_data.cpp:433` |
| `LONGMELEERANGE` | deprecated since 4.13.0, still works | `meleethreshold` = 196 (`thingdef_properties.cpp:292-294`) | `thingdef_data.cpp:434` |
| `QUARTERGRAVITY` | deprecated since 4.13.0, still works | `Gravity` = 1/4 (`thingdef_properties.cpp:295-297`) | `thingdef_data.cpp:435` |
| `FIRERESIST` | deprecated since 4.13.0, still works | Fire damage factor 0.5 on the class (`thingdef_properties.cpp:298-300`) | `thingdef_data.cpp:436` |
| `HERETICBOUNCE` | deprecated since 4.13.0, still works | Heretic compat bounce type (`thingdef_properties.cpp:302-305`) | `thingdef_data.cpp:437` |
| `HEXENBOUNCE` | deprecated since 4.13.0, still works | Hexen compat bounce type (`thingdef_properties.cpp:306-309`) | `thingdef_data.cpp:438` |
| `DOOMBOUNCE` | deprecated since 4.13.0, still works | Doom compat bounce type (`thingdef_properties.cpp:310-313`) | `thingdef_data.cpp:439` |
| `HIGHERMPROB` | deprecated since 4.13.0, still works | `MinMissileChance` = 160 (`thingdef_properties.cpp:328-330`) | `thingdef_data.cpp:440` |
| `DONTHURTSPECIES` | deprecated alias | same bit as `DONTHARMCLASS` (`MF4_DONTHARMCLASS`) | `thingdef_data.cpp:447` |
| `FASTER` | dummy, flagged deprecated | nothing: accepted and ignored | `thingdef_data.cpp:443` |
| `FASTMELEE` | dummy, flagged deprecated | nothing: accepted and ignored | `thingdef_data.cpp:444` |
| `BLUETEAM` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:451` |
| `REDTEAM` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:452` |
| `USESPECIAL` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:453` |
| `BASEHEALTH` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:454` |
| `SUPERHEALTH` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:455` |
| `BASEARMOR` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:456` |
| `SUPERARMOR` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:457` |
| `SCOREPILLAR` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:458` |
| `NODE` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:459` |
| `USESTBOUNCESOUND` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:460` |
| `EXPLODEONDEATH` | dummy, flagged deprecated | nothing: accepted and ignored | `thingdef_data.cpp:461` |
| `DONTIDENTIFYTARGET` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:462` |
| `NONETID` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:466` |
| `ALLOWCLIENTSPAWN` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:467` |
| `CLIENTSIDEONLY` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:468` |
| `SERVERSIDEONLY` | dummy | nothing: accepted and ignored | `thingdef_data.cpp:469` |

### 3.5 Internal flags (script fields only)

How built: the rows of `InternalActorFlagDefs`. These have a `bNAME` field but cannot be written as
`+NAME` in a `Default` block (`thingdef_data.cpp:83`, `:476`). They are engine bookkeeping; treat them as
read-only unless you have read the code that owns them.

| Script field | C++ constant | Word | Constant at | Table line |
|---|---|---|---|---|
| `bINCHASE` | `MF7_INCHASE` | `flags7` | `actor.h:399` | `:86` |
| `bUNMORPHED` | `MF_UNMORPHED` | `flags` | `actor.h:167` | `:87` |
| `bFLY` | `MF2_FLY` | `flags2` | `actor.h:180` | `:88` |
| `bONMOBJ` | `MF2_ONMOBJ` | `flags2` | `actor.h:187` | `:89` |
| `bARGSDEFINED` | `MF2_ARGSDEFINED` | `flags2` | `actor.h:209` | `:90` |
| `bNOSIGHTCHECK` | `MF3_NOSIGHTCHECK` | `flags3` | `actor.h:224` | `:91` |
| `bCRASHED` | `MF3_CRASHED` | `flags3` | `actor.h:238` | `:92` |
| `bWARNBOT` | `MF3_WARNBOT` | `flags3` | `actor.h:246` | `:93` |
| `bHUNTPLAYERS` | `MF3_HUNTPLAYERS` | `flags3` | `actor.h:248` | `:94` |
| `bNOHATEPLAYERS` | `MF4_NOHATEPLAYERS` | `flags4` | `actor.h:254` | `:95` |
| `bSCROLLMOVE` | `MF4_SCROLLMOVE` | `flags4` | `actor.h:274` | `:96` |
| `bVFRICTION` | `MF4_VFRICTION` | `flags4` | `actor.h:278` | `:97` |
| `bBOSSSPAWNED` | `MF4_BOSSSPAWNED` | `flags4` | `actor.h:286` | `:98` |
| `bAVOIDINGDROPOFF` | `MF5_AVOIDINGDROPOFF` | `flags5` | `actor.h:298` | `:99` |
| `bCHASEGOAL` | `MF5_CHASEGOAL` | `flags5` | `actor.h:300` | `:100` |
| `bINCONVERSATION` | `MF5_INCONVERSATION` | `flags5` | `actor.h:323` | `:101` |
| `bARMED` | `MF6_ARMED` | `flags6` | `actor.h:344` | `:102` |
| `bFALLING` | `MF6_FALLING` | `flags6` | `actor.h:345` | `:103` |
| `bLINEDONE` | `MF6_LINEDONE` | `flags6` | `actor.h:346` | `:104` |
| `bSHATTERING` | `MF6_SHATTERING` | `flags6` | `actor.h:348` | `:105` |
| `bKILLED` | `MF6_KILLED` | `flags6` | `actor.h:349` | `:106` |
| `bBOSSCUBE` | `MF6_BOSSCUBE` | `flags6` | `actor.h:354` | `:107` |
| `bINTRYMOVE` | `MF6_INTRYMOVE` | `flags6` | `actor.h:359` | `:108` |
| `bHANDLENODELAY` | `MF7_HANDLENODELAY` | `flags7` | `actor.h:371` | `:109` |
| `bFLYCHEAT` | `MF7_FLYCHEAT` | `flags7` | `actor.h:385` | `:110` |
| `bRESPAWNINVUL` | `FX_RESPAWNINVUL` | `effects` | `p_effect.h:47` | `:111` |

### 3.6 VR and fork-specific flags

- **Actor flags: none.** The diff of `thingdef_data.cpp` against upstream 4.14.2 shows no flag row added,
  removed or changed. The search `grep -n -i "offhand\|twohand\|vr" src/scripting/thingdef_data.cpp`
  finds nothing in the flag tables.
- **Weapon flags: four.** `Weapon` declares them with `flagdef`, so they are `+WEAPON.NAME` in `Default`
  and `bNAME` in script: `OffhandWeapon` (`wadsrc/static/zscript/actors/inventory/weapons.zs:98`),
  `NoHandSwitch` (`weapons.zs:99`), `TwoHanded` (`weapons.zs:100`), `NoAutoReverse` (`weapons.zs:101`).
  The upstream file has none of the four. What they do is in `_BASELINE_FACTS.md` §2 and belongs to the
  gameplay-classes report.
- **Weapon property: one.** `Weapon.UseRange` (field `weapons.zs:36`, `property` `:76`, default 48 at
  `:121`) is not in the upstream file. It is read only by the hand-based use check, which runs when the
  pawn has `OverrideAttackPosDir` and the user cvar `use_mode` is above 0 (default 0, `p_map.cpp:105`):
  it traces from the main hand with the main-hand weapon's `UseRange`, then from the offhand with the
  offhand weapon's, 48 when the hand is empty (`p_map.cpp:6168-6187`). `28_GAMEPLAY_CLASSES` covers it.

---

## 4. Properties and the `Default` block

### 4.1 Rules of the `Default` block

- Only actor classes may have one (`zcc_compile_doom.cpp:846`).
- The class first receives a copy of its parent's defaults, then its own statements run in order
  (`zcc_compile_doom.cpp:871`, `:901-922`). Later statements win.
- A statement is a property or a flag (`src/common/scripting/frontend/zcc-parse.lemon:829-830`).
- **Every argument must be a compile-time constant** (`zcc_compile_doom.cpp:260-265`). There is no
  expression evaluation against the instance. The one exception is `DamageFunction`, which is compiled
  into a function (`zcc_compile_doom.cpp:714-720`).
- A property name has one or two parts (`zcc_compile_doom.cpp:738-742`). Lookup order: the native table
  first, unless the entry is an "info" property; then a script `property` of the class or an ancestor
  (`zcc_compile_doom.cpp:745-773`). An unknown name is a compile error (`zcc_compile_doom.cpp:772`).
- A native property declared for another class is refused with "requires an actor of type"
  (`zcc_compile_doom.cpp:747-757`).
- Too many or too few arguments are compile errors (`zcc_compile_doom.cpp:364-377`).
- A boolean script property may be written with no argument (`zcc_compile_doom.cpp:457-467`).

### 4.2 Native properties (`thingdef_properties.cpp`)

How built: every line matching `^DEFINE_\w*PROPERTY\w*\(` in `thingdef_properties.cpp`. 86 rows.
The file is identical to upstream 4.14.2.

**Reading the argument spec** (decoded at `zcc_compile_doom.cpp:269-347`): `I` int, `F` float, `S` string,
`T` string, `C` colour (string form in ZScript), `X` int constant (expression in DECORATE), `Z` optional
string, `L` an int or a list of strings, `M` / `N` int (DECORATE-only special forms), `G` function
constant, `0` no argument. A lower-case letter is optional and ends the required part
(`zcc_compile_doom.cpp:371-378`). `_` is a DECORATE "no comma" marker and is skipped
(`zcc_compile_doom.cpp:359-360`). A repeated lower-case letter is a list with that many slots at most, so
`VisibleToPlayerClass` takes 1 to 20 names.

| Property (as written in `Default`) | Class | Argument spec | Kind | Line |
|---|---|---|---|---|
| `game` | `Actor` | `S` | info (DECORATE only) | `:491` |
| `spawnid` | `Actor` | `I` | info (DECORATE only) | `:532` |
| `conversationid` | `Actor` | `IiI` | info (DECORATE only) | `:545` |
| `skip_super` | `Actor` | `0` | property | `:564` |
| `defaultstateusage` | `Actor` | `I` | property | `:590` |
| `tag` | `Actor` | `S` | property | `:599` |
| `painchance` | `Actor` | `ZI` | property | `:608` |
| `defthreshold` | `Actor` | `I` | property | `:628` |
| `threshold` | `Actor` | `I` | property | `:639` |
| `damage` | `Actor` | `X` | property | `:650` |
| `scale` | `Actor` | `F` | property | `:669` |
| `floatbobphase` | `Actor` | `I` | property | `:678` |
| `floatbobstrength` | `Actor` | `F` | property | `:688` |
| `floatbobfactor` | `Actor` | `F` | property | `:697` |
| `args` | `Actor` | `Iiiii` | property | `:707` |
| `dropitem` | `Actor` | `S_i_i` | property | `:720` |
| `renderstyle` | `Actor` | `S` | property | `:754` |
| `defaultalpha` | `Actor` | `0` | property | `:779` |
| `translation` | `Actor` | `L` | property | `:787` |
| `stencilcolor` | `Actor` | `C` | property | `:835` |
| `bloodcolor` | `Actor` | `C` | property | `:845` |
| `bloodtype` | `Actor` | `Sss` | property | `:857` |
| `bouncetype` | `Actor` | `S` | property | `:885` |
| `bouncefactor` | `Actor` | `F` | property | `:906` |
| `wallbouncefactor` | `Actor` | `F` | property | `:915` |
| `damagetype` | `Actor` | `S` | property | `:924` |
| `paintype` | `Actor` | `S` | property | `:934` |
| `deathtype` | `Actor` | `S` | property | `:944` |
| `damagefactor` | `Actor` | `ZF` | property | `:954` |
| `decal` | `Actor` | `S` | property | `:975` |
| `poisondamage` | `Actor` | `Iii` | property | `:984` |
| `gravity` | `Actor` | `F` | property | `:1009` |
| `spriteangle` | `Actor` | `F` | property | `:1020` |
| `friction` | `Actor` | `F` | property | `:1029` |
| `clearflags` | `Actor` | `0` | property | `:1040` |
| `monster` | `Actor` | `0` | property | `:1056` |
| `projectile` | `Actor` | `0` | property | `:1068` |
| `activation` | `Actor` | `N` | property | `:1079` |
| `designatedteam` | `Actor` | `I` | property | `:1089` |
| `infightinggroup` | `Actor` | `I` | property | `:1100` |
| `projectilegroup` | `Actor` | `I` | property | `:1113` |
| `splashgroup` | `Actor` | `I` | property | `:1126` |
| `visibletoteam` | `Actor` | `I` | property | `:1139` |
| `visibletoplayerclass` | `Actor` | `Ssssssssssssssssssss` | property | `:1148` |
| `distancecheck` | `Actor` | `S` | property | `:1162` |
| `Inventory.restrictedto` | `Inventory` | `Ssssssssssssssssssss` | property | `:1191` |
| `Inventory.forbiddento` | `Inventory` | `Ssssssssssssssssssss` | property | `:1207` |
| `Inventory.icon` | `Inventory` | `S` | property | `:1249` |
| `Inventory.althudicon` | `Inventory` | `S` | property | `:1258` |
| `Inventory.defmaxamount` | `Inventory` | `0` | property | `:1267` |
| `Inventory.pickupannouncerentry` | `Inventory` | `S` | property | `:1275` |
| `Weapon.defaultkickback` | `Weapon` | `0` | property | `:1282` |
| `Weapon.bobstyle` | `Weapon` | `S` | property | `:1290` |
| `Weapon.preferredskin` | `Weapon` | `S` | property | `:1309` |
| `powerup.color` | `Inventory` | `C_f` | property | `:1318` |
| `powerup.colormap` | `Inventory` | `FFFfff` | property | `:1373` |
| `powerup.duration` | `Inventory` | `I` | property | `:1410` |
| `powerup.type` | `PowerupGiver` | `S` | property | `:1425` |
| `player.displayname` | `PlayerPawn` | `S` | property | `:1458` |
| `player.soundclass` | `PlayerPawn` | `S` | property | `:1467` |
| `player.face` | `PlayerPawn` | `S` | property | `:1479` |
| `player.colorrange` | `PlayerPawn` | `I_I` | property | `:1506` |
| `player.colorset` | `PlayerPawn` | `ISIIIiiiiiiiiiiiiiiiiiiiiiiii` | property | `:1521` |
| `player.colorsetfile` | `PlayerPawn` | `ISSI` | property | `:1577` |
| `player.clearcolorset` | `PlayerPawn` | `I` | property | `:1603` |
| `player.spawnclass` | `PlayerPawn` | `L` | property | `:1622` |
| `player.forwardmove` | `PlayerPawn` | `F_f` | property | `:1654` |
| `player.sidemove` | `PlayerPawn` | `F_f` | property | `:1668` |
| `player.scoreicon` | `PlayerPawn` | `S` | property | `:1682` |
| `player.crouchsprite` | `PlayerPawn` | `S` | property | `:1697` |
| `player.damagescreencolor` | `PlayerPawn` | `Cfs` | property | `:1717` |
| `player.startitem` | `PlayerPawn` | `S_i` | property | `:1750` |
| `player.hexenarmor` | `PlayerPawn` | `FFFFF` | property | `:1778` |
| `player.weaponslot` | `PlayerPawn` | `ISsssssssssssssssssssssssssssssssssssssssssss` | property | `:1791` |
| `MorphProjectile.playerclass` | `MorphProjectile` | `S` | property | `:1816` |
| `MorphProjectile.monsterclass` | `MorphProjectile` | `S` | property | `:1825` |
| `MorphProjectile.duration` | `MorphProjectile` | `I` | property | `:1834` |
| `MorphProjectile.morphstyle` | `MorphProjectile` | `M` | property | `:1843` |
| `MorphProjectile.morphflash` | `MorphProjectile` | `S` | property | `:1852` |
| `MorphProjectile.unmorphflash` | `MorphProjectile` | `S` | property | `:1861` |
| `PowerMorph.playerclass` | `PowerMorph` | `S` | property | `:1870` |
| `PowerMorph.monsterclass` | `PowerMorph` | `S` | property | `:1879` |
| `PowerMorph.morphstyle` | `PowerMorph` | `M` | property | `:1888` |
| `PowerMorph.morphflash` | `PowerMorph` | `S` | property | `:1897` |
| `PowerMorph.unmorphflash` | `PowerMorph` | `S` | property | `:1906` |
| `DynamicLight.type` | `DynamicLight` | `S` | property | `:1915` |

**The three "info" properties are DECORATE only.** `Game`, `SpawnID` and `ConversationID` are category
`CAT_INFO` (`src/scripting/thingdef.h:272`), and the ZScript path skips that category
(`zcc_compile_doom.cpp:747`), so in ZScript they fall through to "unknown actor property". See §13.4.

**Properties with behaviour worth knowing** (each read at the cited handler):

- `Monster` and `Projectile` are flag bundles, and `ClearFlags` zeroes the flag words
  (`thingdef_properties.cpp:1040`, `:1056`, `:1068`).
- `Skip_Super` resets the class to plain `Actor` defaults; states then inherit only from `Actor`
  (`thingdef_properties.cpp:564`, `zcc_compile_doom.cpp:1033-1037`).
- `Args` sets the five args and a flag that stops the map's own args from overwriting them
  (`thingdef_properties.cpp:707`; honoured at `p_mobj.cpp:6193-6198`).
- `DefaultStateUsage` sets which contexts the class's state blocks are valid in when a `States` block
  names none (`thingdef_properties.cpp:590`, `zcc_compile_doom.cpp:1077-1080`).

### 4.3 Script properties declared in `actor.zs`

How built: every `property` line at member level of `class Actor` in `actor.zs`. 80 rows. A
script property is a name that assigns its arguments, in order, to the listed fields (report 14 §10). The
first row, `prefix: none`, is not a property: it makes the others usable without a class prefix.

| Property | Sets field(s) | Line |
|---|---|---|
| `prefix` | `none` | `:304` |
| `Obituary` | `Obituary` | `:305` |
| `HitObituary` | `HitObituary` | `:306` |
| `MeleeDamage` | `MeleeDamage` | `:307` |
| `MeleeSound` | `MeleeSound` | `:308` |
| `MissileHeight` | `MissileHeight` | `:309` |
| `MissileType` | `MissileName` | `:310` |
| `DontHurtShooter` | `DontHurtShooter` | `:311` |
| `ExplosionRadius` | `ExplosionRadius` | `:312` |
| `ExplosionDamage` | `ExplosionDamage` | `:313` |
| `FastSpeed` | `FastSpeed` | `:315` |
| `HowlSound` | `HowlSound` | `:316` |
| `GibHealth` | `GibHealth` | `:317` |
| `DeathHeight` | `DeathHeight` | `:318` |
| `BurnHeight` | `BurnHeight` | `:319` |
| `Health` | `health` | `:320` |
| `WoundHealth` | `WoundHealth` | `:321` |
| `ReactionTime` | `reactiontime` | `:322` |
| `PainThreshold` | `PainThreshold` | `:323` |
| `DamageMultiply` | `DamageMultiply` | `:324` |
| `ProjectileKickback` | `ProjectileKickback` | `:325` |
| `Speed` | `speed` | `:326` |
| `FloatSpeed` | `FloatSpeed` | `:327` |
| `Radius` | `radius` | `:328` |
| `RenderRadius` | `RenderRadius` | `:329` |
| `Height` | `height` | `:330` |
| `ProjectilePassHeight` | `ProjectilePassHeight` | `:331` |
| `Mass` | `mass` | `:332` |
| `XScale` | `ScaleX` | `:333` |
| `YScale` | `ScaleY` | `:334` |
| `SeeSound` | `SeeSound` | `:335` |
| `AttackSound` | `AttackSound` | `:336` |
| `BounceSound` | `BounceSound` | `:337` |
| `WallBounceSound` | `WallBounceSound` | `:338` |
| `PainSound` | `PainSound` | `:339` |
| `DeathSound` | `DeathSound` | `:340` |
| `ActiveSound` | `ActiveSound` | `:341` |
| `CrushPainSound` | `CrushPainSound` | `:342` |
| `PushSound` | `PushSound` | `:343` |
| `Alpha` | `Alpha` | `:344` |
| `MaxTargetRange` | `MaxTargetRange` | `:345` |
| `MeleeThreshold` | `MeleeThreshold` | `:346` |
| `MeleeRange` | `MeleeRange` | `:347` |
| `PushFactor` | `PushFactor` | `:348` |
| `BounceCount` | `BounceCount` | `:349` |
| `WeaveIndexXY` | `WeaveIndexXY` | `:350` |
| `WeaveIndexZ` | `WeaveIndexZ` | `:351` |
| `MinMissileChance` | `MinMissileChance` | `:352` |
| `MissileChanceMult` | `MissileChanceMult` | `:353` |
| `MaxStepHeight` | `MaxStepHeight` | `:354` |
| `MaxDropoffHeight` | `MaxDropoffHeight` | `:355` |
| `MaxSlopeSteepness` | `MaxSlopeSteepness` | `:356` |
| `PoisonDamageType` | `PoisonDamageType` | `:357` |
| `RadiusDamageFactor` | `RadiusDamageFactor` | `:358` |
| `SelfDamageFactor` | `SelfDamageFactor` | `:359` |
| `StealthAlpha` | `StealthAlpha` | `:360` |
| `CameraHeight` | `CameraHeight` | `:361` |
| `CameraFOV` | `CameraFOV` | `:362` |
| `VSpeed` | `velz` | `:363` |
| `SpriteRotation` | `SpriteRotation` | `:364` |
| `VisibleAngles` | `VisibleStartAngle, VisibleEndAngle` | `:365` |
| `VisiblePitch` | `VisibleStartPitch, VisibleEndPitch` | `:366` |
| `Species` | `Species` | `:367` |
| `Accuracy` | `accuracy` | `:368` |
| `Stamina` | `stamina` | `:369` |
| `TelefogSourceType` | `TelefogSourceType` | `:370` |
| `TelefogDestType` | `TelefogDestType` | `:371` |
| `Ripperlevel` | `RipperLevel` | `:372` |
| `RipLevelMin` | `RipLevelMin` | `:373` |
| `RipLevelMax` | `RipLevelMax` | `:374` |
| `RipSound` | `RipSound` | `:375` |
| `RenderHidden` | `RenderHidden` | `:376` |
| `RenderRequired` | `RenderRequired` | `:377` |
| `FriendlySeeBlocks` | `FriendlySeeBlocks` | `:378` |
| `ThruBits` | `ThruBits` | `:379` |
| `LightLevel` | `LightLevel` | `:380` |
| `ShadowAimFactor` | `ShadowAimFactor` | `:381` |
| `ShadowPenaltyFactor` | `ShadowPenaltyFactor` | `:382` |
| `AutomapOffsets` | `AutomapOffsets` | `:383` |
| `LandingSpeed` | `LandingSpeed` | `:384` |

Other classes add their own (`Inventory`, `Weapon`, `PlayerPawn`, and so on); those belong to the
gameplay-classes report.

### 4.4 Minimal example

```
class RSCrate : Actor
{
    int rsHits;                      // a plain field
    meta int rsMaxHits;              // per class
    property MaxHits : rsMaxHits;    // usable in Default (report 14 §10)

    Default
    {
        Radius 16;
        Height 32;
        Health 60;
        Mass 400;
        +SOLID
        +SHOOTABLE
        +NOBLOOD
        RSCrate.MaxHits 3;
    }
    States
    {
    Spawn:
        TNT1 A -1;
        Stop;
    }
}
```

**Gotchas.**

- `Radius` and `Height` set in `Default` are the collision box. `Radius` is read-only at runtime
  (`actor.zs:131`); change the box with `A_SetSize` (`actor.zs:1314`).
- `Scale` is native and sets both axes (`thingdef_properties.cpp:669`); `XScale` / `YScale` are script
  properties on the deprecated `ScaleX` / `ScaleY` fields (`actor.zs:333-334`, `:401-402`).
- `Health` in `Default` is the spawn health; `SpawnHealth()` applies skill and returns the real start value
  (`actor.zs:743`, used at `p_mobj.cpp:4818`).

---

## 5. Fields of `Actor`

How built: every member-level declaration ending in `;` that is not a function, constant or property, in
`class Actor` of `actor.zs` (`actor.zs:77-1537`). 217 names, 38 of them `readonly`.
"Native field binding" is the `DEFINE_FIELD*` line for the name in `src/scripting/vmthunks_actors.cpp`.
Groups are by this report.

**Constants of the class** (`actor.zs:79-90`; how built: the `const` lines of the class):

| Constant | Line |
|---|---|
| `const DEFAULT_HEALTH = 1000` | `:79` |
| `const ONFLOORZ = -2147483648.0` | `:80` |
| `const ONCEILINGZ = 2147483647.0` | `:81` |
| `const STEEPSLOPE = (46342./65536.)` | `:82` |
| `const FLOATRANDZ = ONCEILINGZ-1` | `:83` |
| `const TELEFRAG_DAMAGE = 1000000` | `:84` |
| `const MinVel = 1./65536` | `:85` |
| `const LARGE_MASS = 10000000` | `:86` |
| `const ORIG_FRICTION = (0xE800/65536.)` | `:87` |
| `const ORIG_FRICTION_FACTOR = (2048/65536.)` | `:88` |
| `const DEFMORPHTICS = 40 * TICRATE` | `:89` |
| `const MELEEDELTA = 20` | `:90` |

**Links, owner, pointers**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `snext` | `Actor` | readonly | `:95` | `vmthunks_actors.cpp:2002` |
| `Player` | `PlayerInfo` | - | `:96` | `vmthunks_actors.cpp:2003` |
| `ViewPos` | `ViewPosition` | readonly | `:97` | `vmthunks_actors.cpp:2185` |
| `Target` | `Actor` | - | `:148` | `vmthunks_actors.cpp:2067` |
| `Master` | `Actor` | - | `:149` | `vmthunks_actors.cpp:2068` |
| `Tracer` | `Actor` | - | `:150` | `vmthunks_actors.cpp:2069` |
| `DamageSource` | `Actor` | readonly | `:151` | `vmthunks_actors.cpp:2070` |
| `LastHeard` | `Actor` | - | `:152` | `vmthunks_actors.cpp:2071` |
| `LastEnemy` | `Actor` | - | `:153` | `vmthunks_actors.cpp:2072` |
| `LastLookActor` | `Actor` | - | `:154` | `vmthunks_actors.cpp:2073` |
| `Alternative` | `Actor` | - | `:187` | `vmthunks_actors.cpp:2106` |
| `goal` | `Actor` | - | `:188` | `vmthunks_actors.cpp:2107` |
| `LastLookPlayerNumber` | `int8` | - | `:191` | `vmthunks_actors.cpp:2110` |
| `BlockingMobj` | `Actor` | - | `:205` | `vmthunks_actors.cpp:2124` |
| `Poisoner` | `Actor` | - | `:219` | `vmthunks_actors.cpp:2139` |
| `Inv` | `Inventory` | - | `:220` | `vmthunks_actors.cpp:2140` |
| `FriendPlayer` | `uint8` | - | `:222` | `vmthunks_actors.cpp:2142` |

**VR (fork-specific)**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `AttackPos` | `vector3` | readonly | `:268` | `vmthunks_actors.cpp:2187` |
| `AttackPitch` | `double` | readonly | `:269` | `vmthunks_actors.cpp:2188` |
| `AttackRoll` | `double` | readonly | `:270` | `vmthunks_actors.cpp:2189` |
| `AttackAngle` | `double` | readonly | `:271` | `vmthunks_actors.cpp:2190` |
| `OffhandPos` | `vector3` | readonly | `:272` | `vmthunks_actors.cpp:2191` |
| `OffhandPitch` | `double` | readonly | `:273` | `vmthunks_actors.cpp:2192` |
| `OffhandRoll` | `double` | readonly | `:274` | `vmthunks_actors.cpp:2193` |
| `OffhandAngle` | `double` | readonly | `:275` | `vmthunks_actors.cpp:2194` |
| `OverrideAttackPosDir` | `bool` | readonly | `:276` | `vmthunks_actors.cpp:2186` |
| `HmdPosition` | `vector3` | readonly | `:277` | `vmthunks_actors.cpp:2195` |

**Position, movement, physics**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `Pos` | `vector3` | readonly | `:98` | `vmthunks_actors.cpp:2004` |
| `Prev` | `vector3` | - | `:99` | `vmthunks_actors.cpp:2010` |
| `ThruBits` | `uint` | - | `:100` | `vmthunks_actors.cpp:2184` |
| `Angle` | `double` | - | `:109` | `vmthunks_actors.cpp:2017` |
| `Pitch` | `double` | - | `:110` | `vmthunks_actors.cpp:2018` |
| `Roll` | `double` | - | `:111` | `vmthunks_actors.cpp:2019` |
| `Vel` | `vector3` | - | `:112` | `vmthunks_actors.cpp:2020` |
| `Speed` | `double` | - | `:113` | `vmthunks_actors.cpp:2027` |
| `FloatSpeed` | `double` | - | `:114` | `vmthunks_actors.cpp:2028` |
| `CurSector` | `Sector` | - | `:121` | `vmthunks_actors.cpp:2038` |
| `CeilingZ` | `double` | - | `:122` | `vmthunks_actors.cpp:2040` |
| `FloorZ` | `double` | - | `:123` | `vmthunks_actors.cpp:2041` |
| `DropoffZ` | `double` | - | `:124` | `vmthunks_actors.cpp:2042` |
| `floorsector` | `Sector` | - | `:125` | `vmthunks_actors.cpp:2043` |
| `floorpic` | `TextureID` | - | `:126` | `vmthunks_actors.cpp:2044` |
| `floorterrain` | `int` | - | `:127` | `vmthunks_actors.cpp:2045` |
| `ceilingsector` | `Sector` | - | `:128` | `vmthunks_actors.cpp:2046` |
| `ceilingpic` | `TextureID` | - | `:129` | `vmthunks_actors.cpp:2047` |
| `Height` | `double` | - | `:130` | `vmthunks_actors.cpp:2048` |
| `Radius` | `double` | readonly | `:131` | `vmthunks_actors.cpp:2049` |
| `projectilepassheight` | `double` | - | `:133` | `vmthunks_actors.cpp:2051` |
| `movedir` | `uint8` | - | `:144` | `vmthunks_actors.cpp:2063` |
| `movecount` | `int16` | - | `:146` | `vmthunks_actors.cpp:2065` |
| `strafecount` | `int16` | - | `:147` | `vmthunks_actors.cpp:2066` |
| `SpawnPoint` | `vector3` | - | `:158` | `vmthunks_actors.cpp:2077` |
| `SpawnAngle` | `uint16` | - | `:159` | `vmthunks_actors.cpp:2078` |
| `WeaveIndexXY` | `uint8` | - | `:161` | `vmthunks_actors.cpp:2080` |
| `WeaveIndexZ` | `uint8` | - | `:162` | `vmthunks_actors.cpp:2081` |
| `Mass` | `int` | - | `:165` | `vmthunks_actors.cpp:2084` |
| `WaterLevel` | `int` | readonly | `:169` | `vmthunks_actors.cpp:2088` |
| `WaterDepth` | `double` | readonly | `:170` | `vmthunks_actors.cpp:2089` |
| `MeleeRange` | `double` | - | `:174` | `vmthunks_actors.cpp:2093` |
| `Gravity` | `double` | - | `:176` | `vmthunks_actors.cpp:2095` |
| `FloorClip` | `double` | - | `:177` | `vmthunks_actors.cpp:2096` |
| `FloatBobPhase` | `uint8` | - | `:180` | `vmthunks_actors.cpp:2099` |
| `FloatBobStrength` | `double` | - | `:181` | `vmthunks_actors.cpp:2100` |
| `FloatBobFactor` | `double` | - | `:182` | `vmthunks_actors.cpp:2101` |
| `meleethreshold` | `double` | - | `:193` | `vmthunks_actors.cpp:2112` |
| `maxtargetrange` | `double` | - | `:194` | `vmthunks_actors.cpp:2113` |
| `bouncefactor` | `double` | - | `:195` | `vmthunks_actors.cpp:2114` |
| `wallbouncefactor` | `double` | - | `:196` | `vmthunks_actors.cpp:2115` |
| `bouncecount` | `int` | - | `:197` | `vmthunks_actors.cpp:2116` |
| `friction` | `double` | - | `:198` | `vmthunks_actors.cpp:2117` |
| `FastChaseStrafeCount` | `int` | - | `:199` | `vmthunks_actors.cpp:2118` |
| `pushfactor` | `double` | - | `:200` | `vmthunks_actors.cpp:2119` |
| `lastpush` | `int` | - | `:201` | `vmthunks_actors.cpp:2120` |
| `BlockingLine` | `Line` | - | `:206` | `vmthunks_actors.cpp:2125` |
| `MovementBlockingLine` | `Line` | - | `:207` | `vmthunks_actors.cpp:2126` |
| `Blocking3DFloor` | `Sector` | - | `:208` | `vmthunks_actors.cpp:2127` |
| `BlockingCeiling` | `Sector` | - | `:209` | `vmthunks_actors.cpp:2128` |
| `BlockingFloor` | `Sector` | - | `:210` | `vmthunks_actors.cpp:2129` |
| `BounceSound` | `sound` | - | `:230` | `vmthunks_actors.cpp:2150` |
| `MaxDropoffHeight` | `double` | - | `:233` | `vmthunks_actors.cpp:2153` |
| `MaxStepHeight` | `double` | - | `:234` | `vmthunks_actors.cpp:2154` |
| `MaxSlopeSteepness` | `double` | - | `:235` | `vmthunks_actors.cpp:2155` |
| `LandingSpeed` | `double` | - | `:267` | `vmthunks_actors.cpp:2203` |
| `X` | `double` | deprecated 2.3, readonly | `:392` | `vmthunks_actors.cpp:2005` |
| `Y` | `double` | deprecated 2.3, readonly | `:393` | `vmthunks_actors.cpp:2006` |
| `Z` | `double` | deprecated 2.3, readonly | `:394` | `vmthunks_actors.cpp:2007` |
| `VelX` | `double` | deprecated 2.3, readonly | `:395` | `vmthunks_actors.cpp:2021` |
| `VelY` | `double` | deprecated 2.3, readonly | `:396` | `vmthunks_actors.cpp:2022` |
| `VelZ` | `double` | deprecated 2.3, readonly | `:397` | `vmthunks_actors.cpp:2023` |
| `MomX` | `double` | deprecated 2.3, readonly | `:398` | `vmthunks_actors.cpp:2024` |
| `MomY` | `double` | deprecated 2.3, readonly | `:399` | `vmthunks_actors.cpp:2025` |
| `MomZ` | `double` | deprecated 2.3, readonly | `:400` | `vmthunks_actors.cpp:2026` |

**Rendering (see report 12)**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `SpriteOffset` | `vector2` | - | `:101` | `vmthunks_actors.cpp:2008` |
| `WorldOffset` | `vector3` | - | `:102` | `vmthunks_actors.cpp:2009` |
| `spriteAngle` | `double` | - | `:103` | `vmthunks_actors.cpp:2011` |
| `spriteRotation` | `double` | - | `:104` | `vmthunks_actors.cpp:2012` |
| `VisibleStartAngle` | `float` | - | `:105` | `vmthunks_actors.cpp:2013` |
| `VisibleStartPitch` | `float` | - | `:106` | `vmthunks_actors.cpp:2014` |
| `VisibleEndAngle` | `float` | - | `:107` | `vmthunks_actors.cpp:2015` |
| `VisibleEndPitch` | `float` | - | `:108` | `vmthunks_actors.cpp:2016` |
| `sprite` | `SpriteID` | - | `:115` | `vmthunks_actors.cpp:2029` |
| `frame` | `uint8` | - | `:116` | `vmthunks_actors.cpp:2030` |
| `Scale` | `vector2` | - | `:117` | `vmthunks_actors.cpp:2031` |
| `picnum` | `TextureID` | - | `:118` | `vmthunks_actors.cpp:2035` |
| `Alpha` | `double` | - | `:119` | `vmthunks_actors.cpp:2036` |
| `fillcolor` | `color` | readonly | `:120` | `vmthunks_actors.cpp:2037` |
| `RenderRadius` | `double` | readonly | `:132` | `vmthunks_actors.cpp:2050` |
| `visdir` | `int8` | - | `:145` | `vmthunks_actors.cpp:2064` |
| `smokecounter` | `uint8` | - | `:221` | `vmthunks_actors.cpp:2141` |
| `Translation` | `TranslationID` | - | `:223` | `vmthunks_actors.cpp:2143` |
| `DecalGenerator` | `DecalBase` | - | `:247` | `vmthunks_actors.cpp:2169` |
| `fountaincolor` | `uint8` | - | `:248` | `vmthunks_actors.cpp:2170` |
| `CameraHeight` | `double` | - | `:249` | `vmthunks_actors.cpp:2171` |
| `CameraFOV` | `double` | - | `:250` | `vmthunks_actors.cpp:2172` |
| `ViewAngle` | `double` | - | `:251` | `vmthunks_actors.cpp:2196` |
| `ViewPitch` | `double` | - | `:251` | `vmthunks_actors.cpp:2197` |
| `ViewRoll` | `double` | - | `:251` | `vmthunks_actors.cpp:2198` |
| `StealthAlpha` | `double` | - | `:255` | `vmthunks_actors.cpp:2175` |
| `BloodColor` | `color` | readonly | `:257` | `vmthunks_actors.cpp:2177` |
| `BloodTranslation` | `TranslationID` | readonly | `:258` | `vmthunks_actors.cpp:2178` |
| `RenderHidden` | `int` | - | `:259` | `vmthunks_actors.cpp:2179` |
| `RenderRequired` | `int` | - | `:260` | `vmthunks_actors.cpp:2180` |
| `lightlevel` | `int16` | - | `:262` | `vmthunks_actors.cpp:2199` |
| `AutomapOffsets` | `Vector2` | - | `:266` | `vmthunks_actors.cpp:2202` |
| `RenderStyle` | `int` | private | `:388` | `vmthunks_actors.cpp:2034` |
| `ScaleX` | `double` | deprecated 2.3 | `:401` | `vmthunks_actors.cpp:2032` |
| `ScaleY` | `double` | deprecated 2.3 | `:402` | `vmthunks_actors.cpp:2033` |

**States and timing**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `tics` | `int` | - | `:134` | `vmthunks_actors.cpp:2052` |
| `CurState` | `State` | readonly | `:135` | `vmthunks_actors.cpp:2053` |
| `ReactionTime` | `int` | - | `:155` | `vmthunks_actors.cpp:2074` |
| `SpawnState` | `State` | readonly | `:243` | `vmthunks_actors.cpp:2163` |
| `SeeState` | `State` | readonly | `:244` | `vmthunks_actors.cpp:2164` |
| `MeleeState` | `State` | - | `:245` | `vmthunks_actors.cpp:2165` |
| `MissileState` | `State` | - | `:246` | `vmthunks_actors.cpp:2166` |
| `SpawnTime` | `int` | readonly | `:263` | `vmthunks_actors.cpp:2182` |
| `freezetics` | `uint` | - | `:265` | `vmthunks_actors.cpp:2130` |

**Damage, health, poison**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `Damage` | `int` | readonly | `:136` | `vmthunks_actors.cpp:2054` |
| `projectilekickback` | `int` | - | `:137` | `vmthunks_actors.cpp:2055` |
| `Health` | `int` | - | `:143` | `vmthunks_actors.cpp:2062` |
| `StartHealth` | `int` | - | `:160` | `vmthunks_actors.cpp:2079` |
| `PainThreshold` | `int` | - | `:175` | `vmthunks_actors.cpp:2094` |
| `DamageType` | `name` | - | `:178` | `vmthunks_actors.cpp:2097` |
| `DamageTypeReceived` | `name` | - | `:179` | `vmthunks_actors.cpp:2098` |
| `RipperLevel` | `int` | - | `:183` | `vmthunks_actors.cpp:2102` |
| `RipLevelMin` | `int` | - | `:184` | `vmthunks_actors.cpp:2103` |
| `RipLevelMax` | `int` | - | `:185` | `vmthunks_actors.cpp:2104` |
| `PoisonDamage` | `int` | - | `:211` | `vmthunks_actors.cpp:2131` |
| `PoisonDamageType` | `name` | - | `:212` | `vmthunks_actors.cpp:2132` |
| `PoisonDuration` | `int` | - | `:213` | `vmthunks_actors.cpp:2133` |
| `PoisonPeriod` | `int` | - | `:214` | `vmthunks_actors.cpp:2134` |
| `PoisonDamageReceived` | `int` | - | `:215` | `vmthunks_actors.cpp:2135` |
| `PoisonDamageTypeReceived` | `name` | - | `:216` | `vmthunks_actors.cpp:2136` |
| `PoisonDurationReceived` | `int` | - | `:217` | `vmthunks_actors.cpp:2137` |
| `PoisonPeriodReceived` | `int` | - | `:218` | `vmthunks_actors.cpp:2138` |
| `PainChance` | `int16` | - | `:236` | `vmthunks_actors.cpp:2156` |
| `PainType` | `name` | - | `:237` | `vmthunks_actors.cpp:2157` |
| `DeathType` | `name` | - | `:238` | `vmthunks_actors.cpp:2158` |
| `DamageFactor` | `double` | - | `:239` | `vmthunks_actors.cpp:2159` |
| `DamageMultiply` | `double` | - | `:240` | `vmthunks_actors.cpp:2160` |
| `RadiusDamageFactor` | `double` | - | `:252` | `vmthunks_actors.cpp:2173` |
| `SelfDamageFactor` | `double` | - | `:253` | `vmthunks_actors.cpp:2174` |
| `ShadowAimFactor` | `double` | - | `:254` | `vmthunks_actors.cpp:2200` |
| `ShadowPenaltyFactor` | `double` | - | `:254` | `vmthunks_actors.cpp:2201` |
| `WoundHealth` | `int` | - | `:256` | `vmthunks_actors.cpp:2176` |

**Sounds (see report 18)**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `AttackSound` | `sound` | - | `:224` | `vmthunks_actors.cpp:2144` |
| `DeathSound` | `sound` | - | `:225` | `vmthunks_actors.cpp:2145` |
| `SeeSound` | `sound` | - | `:226` | `vmthunks_actors.cpp:2146` |
| `PainSound` | `sound` | - | `:227` | `vmthunks_actors.cpp:2147` |
| `ActiveSound` | `sound` | - | `:228` | `vmthunks_actors.cpp:2148` |
| `UseSound` | `sound` | - | `:229` | `vmthunks_actors.cpp:2149` |
| `WallBounceSound` | `sound` | - | `:231` | `vmthunks_actors.cpp:2151` |
| `CrushPainSound` | `sound` | - | `:232` | `vmthunks_actors.cpp:2152` |

**Specials, tid, args, scratch**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `special1` | `int` | - | `:138` | `vmthunks_actors.cpp:2057` |
| `special2` | `int` | - | `:139` | `vmthunks_actors.cpp:2058` |
| `specialf1` | `double` | - | `:140` | `vmthunks_actors.cpp:2059` |
| `specialf2` | `double` | - | `:141` | `vmthunks_actors.cpp:2060` |
| `weaponspecial` | `int` | - | `:142` | `vmthunks_actors.cpp:2061` |
| `skillrespawncount` | `uint16` | - | `:163` | `vmthunks_actors.cpp:2082` |
| `Args[5]` | `int` | - | `:164` | `vmthunks_actors.cpp:2083` |
| `Special` | `int` | - | `:166` | `vmthunks_actors.cpp:2085` |
| `TID` | `int` | readonly | `:167` | `vmthunks_actors.cpp:2086` |
| `TIDtoHate` | `int` | readonly | `:168` | `vmthunks_actors.cpp:2087` |
| `Score` | `int` | - | `:171` | `vmthunks_actors.cpp:2090` |
| `Accuracy` | `int` | - | `:172` | `vmthunks_actors.cpp:2091` |
| `Stamina` | `int` | - | `:173` | `vmthunks_actors.cpp:2092` |
| `SpawnFlags` | `uint` | - | `:192` | `vmthunks_actors.cpp:2111` |
| `activationtype` | `int` | - | `:202` | `vmthunks_actors.cpp:2121` |
| `lastbump` | `int` | - | `:203` | `vmthunks_actors.cpp:2122` |
| `InventoryID` | `int` | private | `:264` | `vmthunks_actors.cpp:2183` |

**AI and teams**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `Threshold` | `int` | - | `:156` | `vmthunks_actors.cpp:2075` |
| `DefThreshold` | `int` | readonly | `:157` | `vmthunks_actors.cpp:2076` |
| `Species` | `name` | - | `:186` | `vmthunks_actors.cpp:2105` |
| `MinMissileChance` | `uint8` | - | `:189` | `vmthunks_actors.cpp:2108` |
| `MissileChanceMult` | `double` | - | `:190` | `vmthunks_actors.cpp:2109` |
| `DesignatedTeam` | `int` | - | `:204` | `vmthunks_actors.cpp:2123` |
| `TelefogSourceType` | `Class<Actor>` | - | `:241` | `vmthunks_actors.cpp:2161` |
| `TelefogDestType` | `Class<Actor>` | - | `:242` | `vmthunks_actors.cpp:2162` |
| `FriendlySeeBlocks` | `int` | - | `:261` | `vmthunks_actors.cpp:2181` |

**Meta (per class, set in `Default`)**

| Field | Type | Qualifiers | `actor.zs` | Native field binding |
|---|---|---|---|---|
| `Obituary` | `String` | meta | `:279` | script-side |
| `HitObituary` | `String` | meta | `:280` | script-side |
| `DeathHeight` | `double` | meta | `:281` | script-side |
| `BurnHeight` | `double` | meta | `:282` | script-side |
| `GibHealth` | `int` | meta | `:283` | script-side |
| `HowlSound` | `Sound` | meta | `:284` | script-side |
| `BloodType` | `Name` | meta | `:285` | script-side |
| `BloodType2` | `Name` | meta | `:286` | script-side |
| `BloodType3` | `Name` | meta | `:287` | script-side |
| `DontHurtShooter` | `bool` | meta | `:288` | script-side |
| `ExplosionRadius` | `double` | meta | `:289` | script-side |
| `ExplosionDamage` | `int` | meta | `:290` | script-side |
| `MeleeDamage` | `int` | meta | `:291` | script-side |
| `MeleeSound` | `Sound` | meta | `:292` | script-side |
| `RipSound` | `Sound` | meta | `:293` | script-side |
| `MissileHeight` | `double` | meta | `:294` | script-side |
| `MissileName` | `Name` | meta | `:295` | script-side |
| `FastSpeed` | `double` | meta | `:296` | script-side |
| `PushSound` | `Sound` | meta | `:297` | script-side |

**Notes on fields.**

- **`readonly` means "script may not assign".** The engine still changes them. `Pos` is read-only
  (`actor.zs:98`): move with `SetOrigin`, `SetXYZ`, `AddZ`, `SetZ` (`actor.zs:753-754`, `:845-846`). `TID` is
  read-only (`actor.zs:167`): use `ChangeTid` (`actor.zs:702`). `Damage` is read-only (`actor.zs:136`): use
  `SetDamage` (`actor.zs:748`). `CurState` is read-only (`actor.zs:135`): use `SetState`.
- **The ten VR fields are the fork's whole addition to this list** (`actor.zs:268-277`; absent from
  upstream). They are written by the renderer, not by the playsim (`hw_vrmodes.cpp:438-445`), are not
  saved (`23_SAVEGAMES` §9) and are not synced (`22_NETPLAY_SYNC` §7). On any pawn that is not the rendered
  camera's player they keep whatever they last held.
- **`DecalGenerator` is typed `DecalBase` here** and `voidptr` upstream (`actor.zs:247`). The fork registers
  the struct for it (`thingdef_data.cpp:770-782`).
- **`LinkContext` fields are read-only here** and writable upstream (`actor.zs:64-68`).
- `Args` has five slots (`actor.zs:164`; `actor.h:1240`).
- `freezetics` is a per-actor skip counter: while it is above 0 the actor's `Tick` returns at once
  (`actor.zs:265`, `p_mobj.cpp:3948-3952`). `10_TIME` §2.4 builds on it.
- `SpawnTime` is the level's `totaltime` at creation (`p_mobj.cpp:4801`); `GetAge()` (`actor.zs:924`) uses it.

---

## 6. Functions of `Actor`

How built: every member-level function declaration of `class Actor` in `actor.zs`. 462 functions:
348 `native`, 38 `virtual`, 35 declared `action`, 15 `deprecated`. The
"native implementation" column is the line of the `DEFINE_ACTION_FUNCTION*(AActor, Name` binding, found by
searching all of `src/`; "ZScript body" means the function is written in `actor.zs` itself and can be read
there. Every native in the file has exactly one binding. Groups are by name pattern, by this report: a
function can fit two groups and is listed once.

**Qualifiers** (report 14 §8, §9): `clearscope` can be called from `ui` and `play` code; `ui` only from UI
code; no scope word means `play`. `const` does not modify the actor. `action` is explained in §8.5.
`static` is called as `Actor.Name(...)`.

### 6.1 Virtual functions a subclass can override

These are the engine's hooks into your class. Three more come from the parents: `Tick` and
`PostBeginPlay` (`doombase.zs:189-190`), `OnLoad` (`doombase.zs:191`) and `OnDestroy`
(`wadsrc/static/zscript/engine/base.zs:788`). Lifecycle order is §7.

| Virtual | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `MarkPrecacheSounds` |  | `void MarkPrecacheSounds()` | `:487` | ZScript body |
| `BeginPlay` | native | `void BeginPlay()` | `:514` | `p_mobj.cpp:5118` |
| `Activate` | native | `void Activate(Actor activator)` | `:515` | `p_mobj.cpp:5192` |
| `Deactivate` | native | `void Deactivate(Actor activator)` | `:516` | `p_mobj.cpp:5238` |
| `DoSpecialDamage` | native | `int DoSpecialDamage(Actor target, int damage, Name damagetype)` | `:517` | `p_mobj.cpp:7753` |
| `TakeSpecialDamage` | native | `int TakeSpecialDamage(Actor inflictor, Actor source, int damage, Name damagetype)` | `:518` | `p_mobj.cpp:7818` |
| `Die` | native | `void Die(Actor source, Actor inflictor, int dmgflags = 0, Name MeansOfDeath = 'none')` | `:519` | `p_interaction.cpp:814` |
| `Slam` | native | `bool Slam(Actor victim)` | `:520` | `p_mobj.cpp:3409` |
| `Touch` |  | `void Touch(Actor toucher)` | `:521` | ZScript body |
| `FallAndSink` | native | `void FallAndSink(double grav, double oldfloorz)` | `:522` | `p_mobj.cpp:3033` |
| `PSpriteTick` |  | `void PSpriteTick(PSprite psp)` | `:531` | ZScript body |
| `CanTouchItem` |  | `bool CanTouchItem(Inventory item)` | `:537` | ZScript body |
| `CanReceive` |  | `bool CanReceive(Inventory item)` | `:545` | ZScript body |
| `HasReceived` |  | `void HasReceived(Inventory item, class<Inventory> itemcls = null)` | `:555` | ZScript body |
| `CollidedWith` |  | `void CollidedWith(Actor other, bool passive)` | `:559` | ZScript body |
| `CanCollideWith` |  | `bool CanCollideWith(Actor other, bool passive)` | `:562` | ZScript body |
| `CanCrossLine` |  | `bool CanCrossLine(Line crossing, Vector3 next)` | `:568` | ZScript body |
| `CanResurrect` |  | `bool CanResurrect(Actor other, bool passive)` | `:575` | ZScript body |
| `SpecialBlastHandling` |  | `bool SpecialBlastHandling(Actor source, double strength)` | `:582` | ZScript body |
| `SpecialMissileHit` |  | `int SpecialMissileHit(Actor victim)` | `:588` | ZScript body |
| `SpecialBounceHit` |  | `int SpecialBounceHit(Actor bounceMobj, Line bounceLine, readonly<SecPlane> bouncePlane, bool is3DFloor = false)` | `:594` | ZScript body |
| `Used` |  | `bool Used(Actor user)` | `:602` | ZScript body |
| `GetBloodType` |  | `class<Actor> GetBloodType(int type)` | `:607` | ZScript body |
| `GetGibHealth` |  | `int GetGibHealth()` | `:634` | ZScript body |
| `GetDeathHeight` |  | `double GetDeathHeight()` | `:646` | ZScript body |
| `GetObituary` |  | `String GetObituary(Actor victim, Actor inflictor, Name mod, bool playerattack)` | `:668` | ZScript body |
| `OnDrain` |  | `int OnDrain(Actor victim, int damage, Name dmgtype)` | `:681` | ZScript body |
| `OnGiveSecret` |  | `bool OnGiveSecret(bool printmsg, bool playsound)` | `:687` | ZScript body |
| `PreTeleport` |  | `bool PreTeleport( Vector3 destpos, double destangle, int flags )` | `:691` | ZScript body |
| `PostTeleport` |  | `void PostTeleport( Vector3 destpos, double destangle, int flags )` | `:692` | ZScript body |
| `OkayToSwitchTarget` | native | `bool OkayToSwitchTarget(Actor other)` | `:694` | `p_interaction.cpp:1802` |
| `Grind` | native | `bool Grind(bool items)` | `:723` | `p_mobj.cpp:1365` |
| `GetMaxHealth` | clearscope, const | `int GetMaxHealth(bool withupgrades = false)` | `:744` | ZScript body |
| `DamageMobj` | native | `int DamageMobj(Actor inflictor, Actor source, int damage, Name mod, int flags = 0, double angle = 0)` | `:801` | `p_interaction.cpp:1639` |
| `ShouldSpawn` |  | `bool ShouldSpawn()` | `:1149` | ZScript body |
| `PlayerLandedMakeGruntSound` |  | `void PlayerLandedMakeGruntSound(actor onmobj)` | `:1440` | ZScript body |
| `PlayerSquatView` |  | `void PlayerSquatView(Actor onmobj)` | `:1469` | ZScript body |
| `PlayDiveOrSurfaceSounds` |  | `void PlayDiveOrSurfaceSounds(int oldlevel)` | `:1480` | ZScript body |

**Notes.**

- A `native virtual` has a C++ body. Call `Super.Name(...)` unless you mean to replace it. Skipping
  `Super.BeginPlay()` skips the dormant set-up (`p_mobj.cpp:5107-5116`); skipping `Super.Die(...)` skips
  everything death does, including the `WorldThingDied` event (`src/playsim/p_interaction.cpp:335`, `:419`).
- `DamageMobj` is `native virtual` (`actor.zs:801`): one override sees every hit on the class.
  `07_SHIELDS_PARRY` §3 uses it.
- `CanCollideWith` and `CollidedWith` are called from the move code through the VM
  (`p_map.cpp:153`, `:188-199`). They run for every candidate pair, so keep them short.
- `ShouldSpawn` is called on the **class default**, before a map thing is created, so `self` is the
  default instance and has no position (`p_mobj.cpp:6133-6142`).
- `Used` is called when a player presses use on the actor (`p_map.cpp:6004`).

### 6.2 Non-virtual functions in `actor.zs`, by group

**Lifecycle, replacement, class data** (17)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `isFrozen` | native, clearscope, const | `bool isFrozen()` | `:513` | `vmthunks_actors.cpp:1944` |
| `MorphInto` | native | `bool MorphInto(Actor morph)` | `:523` | `vmthunks_actors.cpp:1756` |
| `GetReplacement` | native, clearscope, static | `class<Actor> GetReplacement(class<Actor> cls)` | `:695` | `vmthunks_actors.cpp:1422` |
| `GetReplacee` | native, clearscope, static | `class<Actor> GetReplacee(class<Actor> cls)` | `:696` | `vmthunks_actors.cpp:1434` |
| `GetSpriteIndex` | native, static | `int GetSpriteIndex(name sprt)` | `:697` | `vmthunks_actors.cpp:1410` |
| `GetDefaultSpeed` | native, clearscope, static | `double GetDefaultSpeed(class<Actor> type)` | `:698` | `vmthunks_actors.cpp:997` |
| `GetSpawnableType` | native, static | `class<Actor> GetSpawnableType(int spawnnum)` | `:699` | `vmthunks_actors.cpp:1763` |
| `GetTag` | native, clearscope, const | `string GetTag(string defstr = "")` | `:716` | `vmthunks_actors.cpp:917` |
| `GetCharacterName` | native, clearscope, const | `string GetCharacterName()` | `:717` | `vmthunks_actors.cpp:931` |
| `SetTag` | native | `void SetTag(string defstr = "")` | `:718` | `vmthunks_actors.cpp:945` |
| `ClearCounters` | native | `void ClearCounters()` | `:720` | `vmthunks_actors.cpp:958` |
| `HandleSpawnFlags` | native | `void HandleSpawnFlags()` | `:740` | `p_mobj.cpp:5100` |
| `CountsAsKill` | native, clearscope, const | `bool CountsAsKill()` | `:792` | `vmthunks_actors.cpp:751` |
| `GetDropItems` | native, clearscope, const | `DropItem GetDropItems()` | `:865` | `vmthunks_actors.cpp:895` |
| `GetSpecies` | native | `name GetSpecies()` | `:874` | `vmthunks_actors.cpp:1021` |
| `GetLevelSpawnTime` | clearscope, const | `int GetLevelSpawnTime()` | `:911` | ZScript body |
| `GetAge` | clearscope, const | `int GetAge()` | `:924` | ZScript body |

**Spawning and removal** (48)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `SpawnHealth` | native, clearscope, const | `int SpawnHealth()` | `:743` | `vmthunks_actors.cpp:852` |
| `CheckMissileSpawn` | native | `bool CheckMissileSpawn(double maxdist)` | `:762` | `p_mobj.cpp:7006` |
| `Spawn` | native, static | `Actor Spawn(class<Actor> type, vector3 pos = (0,0,0), int replace = NO_REPLACE)` | `:765` | `p_mobj.cpp:5002` |
| `SpawnMissile` | native | `Actor SpawnMissile(Actor dest, class<Actor> type, Actor owner = null)` | `:766` | `p_mobj.cpp:7160` |
| `SpawnMissileXYZ` | native | `Actor SpawnMissileXYZ(Vector3 pos, Actor dest, Class<Actor> type, bool checkspawn = true, Actor owner = null)` | `:767` | `p_mobj.cpp:7138` |
| `SpawnMissileZ` | native | `Actor SpawnMissileZ(double z, Actor dest, class<Actor> type)` | `:768` | `p_mobj.cpp:7178` |
| `SpawnMissileAngleZSpeed` | native | `Actor SpawnMissileAngleZSpeed(double z, class<Actor> type, double angle, double vz, double speed, Actor owner = null, bool checkspawn = true, int aimflags = 0)` | `:769` | `p_mobj.cpp:7307` |
| `SpawnMissileZAimed` | native | `Actor SpawnMissileZAimed(double z, Actor dest, Class<Actor> type)` | `:770` | `p_mobj.cpp:7257` |
| `SpawnSubMissile` | native | `Actor SpawnSubMissile(Class<Actor> type, Actor target, int aimflags = 0, double angle = 1e37)` | `:771` | `p_mobj.cpp:7384` |
| `SpawnPlayerMissile` | native | `Actor, Actor SpawnPlayerMissile(class<Actor> type, double angle = 1e37, double x = 0, double y = 0, double z = 0, out FTranslatedLineTarget pLineTarget = null, bool nofreeaim = false, bool noautoaim = false, int aimflags = 0, double pitch = 1e37)` | `:772` | `p_mobj.cpp:7569` |
| `SpawnTeleportFog` | native | `void SpawnTeleportFog(Vector3 pos, bool beforeTele, bool setTarget)` | `:773` | `p_teleport.cpp:72` |
| `OldSpawnMissile` | native | `Actor OldSpawnMissile(Actor dest, class<Actor> type, Actor owner = null)` | `:786` | `p_mobj.cpp:7217` |
| `SpawnPuff` | native | `Actor SpawnPuff(class<Actor> pufftype, vector3 pos, double hitdir, double particledir, int updown, int flags = 0, Actor victim = null)` | `:787` | `p_mobj.cpp:6396` |
| `SpawnBlood` | native | `Actor SpawnBlood(Vector3 pos1, double dir, int damage)` | `:788` | `p_mobj.cpp:6508` |
| `PlaySpawnSound` | native | `void PlaySpawnSound(Actor missile)` | `:791` | `p_mobj.cpp:7045` |
| `SpawnMissileAngle` | - | `Actor SpawnMissileAngle(class<Actor> type, double angle, double vz)` | `:999` | ZScript body |
| `SpawnMissileAngleZ` | - | `Actor SpawnMissileAngleZ(double z, class<Actor> type, double angle, double vz, Actor owner = null)` | `:1004` | ZScript body |
| `A_Die` | - | `void A_Die(name damagetype = "none")` | `:1077` | ZScript body |
| `SpawnDirt` | - | `void SpawnDirt(double radius)` | `:1082` | ZScript body |
| `A_NoBlocking` | native | `void A_NoBlocking(bool drop = true)` | `:1176` | `vmthunks_actors.cpp:1770` |
| `A_Fall` | - | `void A_Fall()` | `:1177` | ZScript body |
| `A_BossDeath` | native | `void A_BossDeath()` | `:1183` | `vmthunks_actors.cpp:1749` |
| `A_SpawnProjectile` | native | `Actor A_SpawnProjectile(class<Actor> missiletype, double spawnheight = 32, double spawnofs_xy = 0, double angle = 0, int flags = 0, double pitch = 0, int ptr = AAPTR_TARGET)` | `:1212` | `p_actionfunctions.cpp:927` |
| `A_SpawnDebris` | native | `void A_SpawnDebris(class<Actor> spawntype, bool transfer_translation = false, double mult_h = 1, double mult_v = 1)` | `:1224` | `p_actionfunctions.cpp:1604` |
| `A_SpawnParticle` | native | `void A_SpawnParticle(color color1, int flags = 0, int lifetime = TICRATE, double size = 1, double angle = 0, double xoff = 0, double yoff = 0, double zoff = 0, double velx = 0, double vely = 0, double velz = 0, double accelx = 0, double accely = 0, double accelz = 0, double startalphaf = 1, double fadestepf = -1, double sizestep = 0)` | `:1225` | `p_actionfunctions.cpp:1651` |
| `A_SpawnParticleEx` | native | `void A_SpawnParticleEx(color color1, TextureID texture, int style = STYLE_None, int flags = 0, int lifetime = TICRATE, double size = 1, double angle = 0, double xoff = 0, double yoff = 0, double zoff = 0, double velx = 0, double vely = 0, double velz = 0, double accelx = 0, double accely = 0, double accelz = 0, double startalphaf = 1, double fadestepf = -1, double sizestep = 0, double startroll = 0, double rollvel = 0, double rollacc = 0)` | `:1226` | `p_actionfunctions.cpp:1706` |
| `A_RaiseMaster` | native | `void A_RaiseMaster(int flags = 0)` | `:1241` | `p_actionfunctions.cpp:2761` |
| `A_RaiseChildren` | native | `void A_RaiseChildren(int flags = 0)` | `:1242` | `p_actionfunctions.cpp:2778` |
| `A_RaiseSiblings` | native | `void A_RaiseSiblings(int flags = 0)` | `:1243` | `p_actionfunctions.cpp:2801` |
| `A_RaiseSelf` | native | `bool A_RaiseSelf(int flags = 0)` | `:1244` | `p_actionfunctions.cpp:2827` |
| `RaiseActor` | native | `bool RaiseActor(Actor other, int flags = 0)` | `:1245` | `p_actionfunctions.cpp:2840` |
| `CanRaise` | native | `bool CanRaise()` | `:1246` | `p_actionfunctions.cpp:2853` |
| `Revive` | native | `void Revive()` | `:1247` | `vmthunks_actors.cpp:872` |
| `A_Burst` | native | `void A_Burst(class<Actor> chunktype)` | `:1260` | `p_actionfunctions.cpp:2001` |
| `A_Respawn` | native | `void A_Respawn(int flags = 1)` | `:1265` | `p_actionfunctions.cpp:2067` |
| `A_KillTarget` | native | `void A_KillTarget(name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1292` | `p_actionfunctions.cpp:4245` |
| `A_KillMaster` | native | `void A_KillMaster(name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1293` | `p_actionfunctions.cpp:4291` |
| `A_KillTracer` | native | `void A_KillTracer(name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1294` | `p_actionfunctions.cpp:4268` |
| `A_KillChildren` | native | `void A_KillChildren(name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1295` | `p_actionfunctions.cpp:4314` |
| `A_KillSiblings` | native | `void A_KillSiblings(name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1296` | `p_actionfunctions.cpp:4345` |
| `A_RemoveTarget` | native | `void A_RemoveTarget(int flags = 0, class<Actor> filter = null, name species = "None")` | `:1297` | `p_actionfunctions.cpp:4421` |
| `A_RemoveMaster` | native | `void A_RemoveMaster(int flags = 0, class<Actor> filter = null, name species = "None")` | `:1298` | `p_actionfunctions.cpp:4459` |
| `A_RemoveTracer` | native | `void A_RemoveTracer(int flags = 0, class<Actor> filter = null, name species = "None")` | `:1299` | `p_actionfunctions.cpp:4440` |
| `A_RemoveChildren` | native | `void A_RemoveChildren(bool removeall = false, int flags = 0, class<Actor> filter = null, name species = "None")` | `:1300` | `p_actionfunctions.cpp:4478` |
| `A_RemoveSiblings` | native | `void A_RemoveSiblings(bool removeall = false, int flags = 0, class<Actor> filter = null, name species = "None")` | `:1301` | `p_actionfunctions.cpp:4504` |
| `A_Remove` | native | `void A_Remove(int removee, int flags = 0, class<Actor> filter = null, name species = "None")` | `:1302` | `p_actionfunctions.cpp:4533` |
| `A_RemoveLight` | native | `bool A_RemoveLight(Name lightid)` | `:1338` | `a_dynlight.cpp:958` |
| `A_CheckPlayerDone` | - | `void A_CheckPlayerDone()` | `:1505` | ZScript body |

**States** (11)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `CheckNoDelay` | native | `bool CheckNoDelay()` | `:731` | `p_mobj.cpp:4572` |
| `SetIdle` | native | `void SetIdle(bool nofunction = false)` | `:798` | `vmthunks_actors.cpp:839` |
| `InStateSequence` | native, clearscope, static | `bool InStateSequence(State newstate, State basestate)` | `:819` | `p_mobj.cpp:479` |
| `SetState` | native | `bool SetState(state st, bool nofunction = false)` | `:836` | `p_mobj.cpp:640` |
| `FindState` | clearscope, native, const | `state FindState(statelabel st, bool exact = false)` | `:837` | `p_states.cpp:394` |
| `FindStateByString` | clearscope, native, const | `state FindStateByString(string st, bool exact = false)` | `:838` | `p_states.cpp:411` |
| `SetStateLabel` | - | `bool SetStateLabel(statelabel st, bool nofunction = false)` | `:839` | ZScript body |
| `ResolveState` | native, action | `state ResolveState(statelabel st)` | `:840` | `p_states.cpp:403` |
| `A_Jump` | native, action | `state A_Jump(int chance, statelabel label, ...)` | `:1211` | `p_actionfunctions.cpp:827` |
| `A_CountdownArg` | native | `void A_CountdownArg(int argnum, statelabel targstate = null)` | `:1252` | `p_actionfunctions.cpp:1969` |
| `A_SetTics` | action, native | `void A_SetTics(int tics)` | `:1285` | `p_actionfunctions.cpp:3944` |

**Checks that return bool or a count** (30)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `IsPointerEqual` | - | `bool IsPointerEqual(int ptr_select1, int ptr_select2)` | `:503` | ZScript body |
| `CheckKeys` | native, clearscope | `bool CheckKeys(int locknum, bool remote, bool quiet = false)` | `:710` | `vmthunks_actors.cpp:298` |
| `CheckPortalTransition` | protected, native | `void CheckPortalTransition(bool linked = true)` | `:711` | `p_mobj.cpp:3899` |
| `HasConversation` | native, clearscope, const | `bool HasConversation()` | `:712` | `p_map.cpp:5935` |
| `CanTalk` | native, clearscope, const | `bool CanTalk()` | `:713` | `p_map.cpp:5924` |
| `isTeammate` | native, clearscope, const | `bool isTeammate(Actor other)` | `:724` | `vmthunks_actors.cpp:1009` |
| `PlayerNumber` | native, clearscope, const | `int PlayerNumber()` | `:725` | `vmthunks_actors.cpp:715` |
| `CheckLocalView` | native | `bool CheckLocalView(int consoleplayer = -1 /* parameter is not used anymore but needed for backward compatibility. */)` | `:730` | `p_mobj.cpp:1022` |
| `IsZeroDamage` | native | `bool IsZeroDamage()` | `:733` | `vmthunks_actors.cpp:762` |
| `CheckFakeFloorTriggers` | native | `void CheckFakeFloorTriggers(double oldz, bool oldz_has_viewheight = false)` | `:757` | `p_mobj.cpp:2902` |
| `CheckFor3DFloorHit` | native | `bool CheckFor3DFloorHit(double z, bool trigger)` | `:758` | `vmthunks_actors.cpp:1859` |
| `CheckFor3DCeilingHit` | native | `bool CheckFor3DCeilingHit(double z, bool trigger)` | `:759` | `vmthunks_actors.cpp:1872` |
| `CheckMonsterUseSpecials` | native | `int CheckMonsterUseSpecials(Line blocking = null)` | `:760` | `vmthunks_actors.cpp:1643` |
| `CheckPosition` | native | `bool CheckPosition(Vector2 pos, bool actorsonly = false, FCheckPosition tm = null)` | `:763` | `vmthunks_actors.cpp:1152` |
| `TestMobjLocation` | native | `bool TestMobjLocation()` | `:764` | `vmthunks_actors.cpp:1162` |
| `CheckBossDeath` | native | `bool CheckBossDeath()` | `:777` | `vmthunks_actors.cpp:1743` |
| `CheckFov` | native | `bool CheckFov(Actor target, double fov)` | `:778` | `p_maputl.cpp:1693` |
| `CheckMeleeRange` | native | `bool CheckMeleeRange(double range = -1)` | `:799` | `p_enemy.cpp:308` |
| `CheckSight` | native | `bool CheckSight(Actor target, int flags = 0)` | `:806` | `vmthunks_actors.cpp:1508` |
| `IsVisible` | native | `bool IsVisible(Actor other, bool allaround, LookExParams params = null)` | `:807` | `vmthunks_actors.cpp:1581` |
| `TestMobjZ` | native | `bool, Actor TestMobjZ(bool quick = false)` | `:818` | `vmthunks_actors.cpp:1168` |
| `CheckMove` | native | `bool CheckMove(vector2 newpos, int flags = 0, FCheckPosition tm = null)` | `:832` | `vmthunks_actors.cpp:1215` |
| `CheckMissileRange` | native | `bool CheckMissileRange()` | `:835` | `p_enemy.cpp:382` |
| `CanSeek` | native | `bool CanSeek(Actor target)` | `:843` | `p_mobj.cpp:1953` |
| `isFriend` | native, clearscope, const | `bool isFriend(Actor other)` | `:861` | `vmthunks_actors.cpp:1032` |
| `isHostile` | native, clearscope, const | `bool isHostile(Actor other)` | `:862` | `vmthunks_actors.cpp:1044` |
| `CountProximity` | native | `int CountProximity(class<Actor> classname, double distance, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:951` | `p_actionfunctions.cpp:487` |
| `A_CheckForResurrection` | native | `bool A_CheckForResurrection(State state = null, Sound snd = 0)` | `:1182` | `vmthunks_actors.cpp:1715` |
| `A_CheckTerrain` | native | `void A_CheckTerrain()` | `:1191` | `p_actionfunctions.cpp:5039` |
| `IsActorPlayingSound` | native, clearscope | `bool IsActorPlayingSound(int channel, Sound snd = -1)` | `:1209` | `vmthunks_actors.cpp:290` |

**Sight, aiming, AI, search** (44)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `SetFriendPlayer` | native | `void SetFriendPlayer(PlayerInfo player)` | `:726` | `vmthunks_actors.cpp:726` |
| `SoundAlert` | native | `void SoundAlert(Actor target, bool splash = false, double maxdist = 0)` | `:727` | `vmthunks_actors.cpp:1545` |
| `BulletSlope` | native | `double BulletSlope(out FTranslatedLineTarget pLineTarget = null, int aimflags = 0)` | `:756` | `p_pspr.cpp:1327` |
| `RoughMonsterSearch` | native | `Actor RoughMonsterSearch(int distance, bool onlyseekable = false, bool frontonly = false, double fov = 0)` | `:774` | `vmthunks_actors.cpp:1498` |
| `AimLineAttack` | native | `double AimLineAttack(double angle, double distance, out FTranslatedLineTarget pLineTarget = null, double vrange = 0., int flags = 0, Actor target = null, Actor friender = null)` | `:803` | `vmthunks_actors.cpp:1231` |
| `LineTrace` | native | `bool LineTrace(double angle, double distance, double pitch, int flags = 0, double offsetz = 0., double offsetforward = 0., double offsetside = 0., out FLineTraceData data = null)` | `:805` | `vmthunks_actors.cpp:1277` |
| `PerformShadowChecks` | native | `bool, Actor, double PerformShadowChecks(Actor other, Vector3 pos)` | `:808` | `vmthunks_actors.cpp:1291` |
| `HitFriend` | native | `bool HitFriend()` | `:809` | `vmthunks_actors.cpp:1555` |
| `MonsterMove` | native | `bool MonsterMove()` | `:810` | `vmthunks_actors.cpp:1561` |
| `TryWalk` | - | `bool TryWalk()` | `:821` | ZScript body |
| `NewChaseDir` | native | `void NewChaseDir()` | `:833` | `vmthunks_actors.cpp:1567` |
| `RandomChaseDir` | native | `void RandomChaseDir()` | `:834` | `vmthunks_actors.cpp:1574` |
| `CopyFriendliness` | native | `void CopyFriendliness(Actor other, bool changeTarget, bool resetHealth = true)` | `:866` | `p_mobj.cpp:838` |
| `LookForMonsters` | native | `bool LookForMonsters()` | `:867` | `vmthunks_actors.cpp:1590` |
| `LookForTid` | native | `bool LookForTid(bool allaround, LookExParams params = null)` | `:868` | `vmthunks_actors.cpp:1596` |
| `LookForEnemies` | native | `bool LookForEnemies(bool allaround, LookExParams params = null)` | `:869` | `vmthunks_actors.cpp:1604` |
| `LookForPlayers` | native | `bool LookForPlayers(bool allaround, LookExParams params = null)` | `:870` | `vmthunks_actors.cpp:1612` |
| `LookForEnemiesEx` | native | `int LookForEnemiesEx(out Array<Actor> targets, double range = -1, bool noPlayers = true, bool allaround = false, LookExParams params = null)` | `:871` | `p_enemy.cpp:1438` |
| `AccuracyFactor` | clearscope, const | `double AccuracyFactor()` | `:929` | ZScript body |
| `A_Turn` | - | `void A_Turn(double turn = 0)` | `:977` | ZScript body |
| `A_FaceConsolePlayer` | deprecated 2.3 | `void A_FaceConsolePlayer(double MaxTurnAngle = 0)` | `:1049` | ZScript body |
| `A_ClearTarget` | - | `void A_ClearTarget()` | `:1061` | ZScript body |
| `AimTarget` | - | `Actor AimTarget()` | `:1134` | ZScript body |
| `A_Face` | native | `void A_Face(Actor faceto, double max_turn = 0, double max_pitch = 270, double ang_offset = 0, double pitch_offset = 0, int flags = 0, double z_ofs = 0)` | `:1154` | `vmthunks_actors.cpp:1728` |
| `A_FaceTarget` | - | `void A_FaceTarget(double max_turn = 0, double max_pitch = 270, double ang_offset = 0, double pitch_offset = 0, int flags = 0, double z_ofs = 0)` | `:1156` | ZScript body |
| `A_FaceTracer` | - | `void A_FaceTracer(double max_turn = 0, double max_pitch = 270, double ang_offset = 0, double pitch_offset = 0, int flags = 0, double z_ofs = 0)` | `:1160` | ZScript body |
| `A_FaceMaster` | - | `void A_FaceMaster(double max_turn = 0, double max_pitch = 270, double ang_offset = 0, double pitch_offset = 0, int flags = 0, double z_ofs = 0)` | `:1164` | ZScript body |
| `A_Look` | native | `void A_Look()` | `:1178` | `p_enemy.cpp:1935` |
| `A_Chase` | native | `void A_Chase(statelabel melee = '_a_chase_default', statelabel missile = '_a_chase_default', int flags = 0)` | `:1179` | `p_enemy.cpp:2974` |
| `A_DoChase` | native | `void A_DoChase(State melee, State missile, int flags = 0)` | `:1180` | `p_enemy.cpp:2993` |
| `A_VileChase` | native | `void A_VileChase()` | `:1181` | `vmthunks_actors.cpp:1684` |
| `A_FastChase` | native | `void A_FastChase()` | `:1189` | `vmthunks_actors.cpp:1669` |
| `A_Wander` | native | `void A_Wander(int flags = 0)` | `:1193` | `vmthunks_actors.cpp:1651` |
| `A_Look2` | native | `void A_Look2()` | `:1194` | `p_enemy.cpp:2320` |
| `A_SeekerMissile` | native | `void A_SeekerMissile(int threshold, int turnmax, int flags = 0, int chance = 50, int distance = 10)` | `:1210` | `p_actionfunctions.cpp:770` |
| `A_ExtChase` | native | `void A_ExtChase(bool usemelee, bool usemissile, bool playactive = true, bool nightmarefast = false)` | `:1227` | `vmthunks_actors.cpp:1699` |
| `A_SetFriendly` | - | `void A_SetFriendly(bool set)` | `:1234` | ZScript body |
| `A_MonsterRefire` | native | `state A_MonsterRefire(int chance, statelabel label)` | `:1253` | `p_actionfunctions.cpp:2866` |
| `A_LookEx` | native | `void A_LookEx(int flags = 0, double minseedist = 0, double maxseedist = 0, double maxheardist = 0, double fov = 0, statelabel label = null)` | `:1254` | `p_enemy.cpp:2055` |
| `A_ClearLastHeard` | native | `void A_ClearLastHeard()` | `:1269` | `p_enemy.cpp:2247` |
| `A_SetSpecies` | native | `void A_SetSpecies(name species, int ptr = AAPTR_DEFAULT)` | `:1307` | `p_actionfunctions.cpp:4669` |
| `A_SetChaseThreshold` | native | `void A_SetChaseThreshold(int threshold, bool def = false, int ptr = AAPTR_DEFAULT)` | `:1308` | `p_actionfunctions.cpp:4693` |
| `A_FaceMovementDirection` | native | `bool A_FaceMovementDirection(double offset = 0, double anglelimit = 0, double pitchlimit = 0, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1309` | `p_actionfunctions.cpp:4852` |
| `A_CopyFriendliness` | native | `void A_CopyFriendliness(int ptr_source = AAPTR_MASTER)` | `:1321` | `p_actionfunctions.cpp:682` |

**Movement, position, geometry** (85)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `deltaangle` | native, clearscope, static | `double deltaangle(double ang1, double ang2)` | `:481` | `vmthunks_actors.cpp:312` |
| `absangle` | native, clearscope, static | `double absangle(double ang1, double ang2)` | `:482` | `vmthunks_actors.cpp:325` |
| `AngleToVector` | native, clearscope, static | `Vector2 AngleToVector(double angle, double length = 1)` | `:483` | `vmthunks_actors.cpp:526` |
| `RotateVector` | native, clearscope, static | `Vector2 RotateVector(Vector2 vec, double angle)` | `:484` | `vmthunks_actors.cpp:539` |
| `Normalize180` | native, clearscope, static | `double Normalize180(double ang)` | `:485` | `vmthunks_actors.cpp:553` |
| `BobSin` | clearscope, static | `double BobSin(double fb)` | `:508` | ZScript body |
| `GetBobOffset` | native, clearscope, const | `double GetBobOffset(double frac = 0)` | `:719` | `vmthunks_actors.cpp:827` |
| `HitFloor` | native | `bool HitFloor()` | `:722` | `p_mobj.cpp:6908` |
| `ClearBounce` | native | `void ClearBounce()` | `:728` | `vmthunks_actors.cpp:739` |
| `GetFloorTerrain` | native | `TerrainDef GetFloorTerrain()` | `:729` | `vmthunks_actors.cpp:1056` |
| `UpdateWaterLevel` | native | `bool UpdateWaterLevel(bool splash = true)` | `:732` | `p_mobj.cpp:4785` |
| `ClearInterpolation` | native | `void ClearInterpolation()` | `:734` | `vmthunks_actors.cpp:773` |
| `ClearFOVInterpolation` | native | `void ClearFOVInterpolation()` | `:735` | `vmthunks_actors.cpp:780` |
| `PosRelative` | native, clearscope, const | `Vector3 PosRelative(sector sec)` | `:736` | `vmthunks_actors.cpp:690` |
| `Distance2D` | native, clearscope, const | `double Distance2D(Actor other)` | `:749` | `vmthunks_actors.cpp:362` |
| `Distance3D` | native, clearscope, const | `double Distance3D(Actor other)` | `:750` | `vmthunks_actors.cpp:374` |
| `Distance2DSquared` | native, clearscope, const | `double Distance2DSquared(Actor other)` | `:751` | `vmthunks_actors.cpp:338` |
| `Distance3DSquared` | native, clearscope, const | `double Distance3DSquared(Actor other)` | `:752` | `vmthunks_actors.cpp:350` |
| `SetOrigin` | native | `void SetOrigin(vector3 newpos, bool moving)` | `:753` | `vmthunks_actors.cpp:1487` |
| `SetXYZ` | native | `void SetXYZ(vector3 newpos)` | `:754` | `vmthunks_actors.cpp:578` |
| `HitWater` | native | `bool HitWater(sector sec, Vector3 pos, bool checkabove = false, bool alert = true, bool force = false, int flags = 0)` | `:790` | `p_mobj.cpp:6841` |
| `Teleport` | native | `bool Teleport(Vector3 pos, double angle, int flags)` | `:794` | `p_teleport.cpp:260` |
| `FindFloorCeiling` | native | `void FindFloorCeiling(int flags = 0)` | `:816` | `vmthunks_actors.cpp:1100` |
| `GetFriction` | native | `double, double GetFriction()` | `:817` | `vmthunks_actors.cpp:1131` |
| `TryMove` | native | `bool TryMove(vector2 newpos, int dropoff, bool missilecheck = false, FCheckPosition tm = null)` | `:831` | `vmthunks_actors.cpp:1192` |
| `LinkToWorld` | native | `void LinkToWorld(LinkContext ctx = null)` | `:841` | `vmthunks_actors.cpp:1474` |
| `UnlinkFromWorld` | native | `void UnlinkFromWorld(out LinkContext ctx = null)` | `:842` | `vmthunks_actors.cpp:1461` |
| `AngleTo` | native, clearscope, const | `double AngleTo(Actor target, bool absolute = false)` | `:844` | `vmthunks_actors.cpp:513` |
| `AddZ` | native | `void AddZ(double zadd, bool moving = true)` | `:845` | `vmthunks_actors.cpp:386` |
| `SetZ` | native | `void SetZ(double z)` | `:846` | `vmthunks_actors.cpp:400` |
| `Vec2To` | native, clearscope, const | `vector2 Vec2To(Actor other)` | `:847` | `vmthunks_actors.cpp:619` |
| `Vec3To` | native, clearscope, const | `vector3 Vec3To(Actor other)` | `:848` | `vmthunks_actors.cpp:607` |
| `Vec3Offset` | native, clearscope, const | `vector3 Vec3Offset(double x, double y, double z, bool absolute = false)` | `:849` | `vmthunks_actors.cpp:675` |
| `Vec3Angle` | native, clearscope, const | `vector3 Vec3Angle(double length, double angle, double z = 0, bool absolute = false)` | `:850` | `vmthunks_actors.cpp:631` |
| `Vec2Angle` | native, clearscope, const | `vector2 Vec2Angle(double length, double angle, bool absolute = false)` | `:851` | `vmthunks_actors.cpp:593` |
| `Vec2Offset` | native, clearscope, const | `vector2 Vec2Offset(double x, double y, bool absolute = false)` | `:852` | `vmthunks_actors.cpp:661` |
| `Vec2OffsetZ` | native, clearscope, const | `vector3 Vec2OffsetZ(double x, double y, double atz, bool absolute = false)` | `:853` | `vmthunks_actors.cpp:646` |
| `PitchFromVel` | native | `double PitchFromVel()` | `:854` | `vmthunks_actors.cpp:426` |
| `VelIntercept` | native | `void VelIntercept(Actor targ, double speed = -1, bool aimpitch = true, bool oldvel = false, bool resetvel = false)` | `:855` | `p_things.cpp:248` |
| `VelFromAngle` | native | `void VelFromAngle(double speed = 1e37, double angle = 1e37)` | `:856` | `vmthunks_actors.cpp:454` |
| `Vel3DFromAngle` | native | `void Vel3DFromAngle(double speed, double angle, double pitch)` | `:857` | `vmthunks_actors.cpp:469` |
| `AttackDir` | native | `vector3 AttackDir(Actor actor, double angle, double pitch)` | `:858` | `p_actionfunctions.cpp:5694` |
| `OffhandDir` | native | `vector3 OffhandDir(Actor actor, double angle, double pitch)` | `:859` | `p_actionfunctions.cpp:5704` |
| `Thrust` | native | `void Thrust(double speed = 1e37, double angle = 1e37)` | `:860` | `vmthunks_actors.cpp:499` |
| `ShouldPassThroughPlayer` | native, clearscope, const | `bool ShouldPassThroughPlayer(Actor other)` | `:863` | `p_map.cpp:138` |
| `AdjustFloorClip` | native | `void AdjustFloorClip()` | `:864` | `p_mobj.cpp:5376` |
| `TeleportMove` | native | `bool TeleportMove(Vector3 pos, bool telefrag, bool modifyactor = true)` | `:872` | `vmthunks_actors.cpp:1113` |
| `DistanceBySpeed` | native, clearscope, const | `double DistanceBySpeed(Actor other, double speed)` | `:873` | `vmthunks_actors.cpp:565` |
| `GetCameraHeight` | native, clearscope, const | `double GetCameraHeight()` | `:879` | `vmthunks_actors.cpp:884` |
| `GetGravity` | native, clearscope, const | `double GetGravity()` | `:880` | `vmthunks_actors.cpp:906` |
| `BounceActor` | native | `bool BounceActor(Actor blocking, bool onTop)` | `:883` | `vmthunks_actors.cpp:1886` |
| `BounceWall` | native | `bool BounceWall(Line l = null)` | `:884` | `vmthunks_actors.cpp:1895` |
| `BouncePlane` | native | `bool BouncePlane(readonly<SecPlane> plane, bool is3DFloor = false)` | `:885` | `vmthunks_actors.cpp:1910` |
| `ReflectOffActor` | native | `bool ReflectOffActor(Actor blocking)` | `:887` | `vmthunks_actors.cpp:1929` |
| `PitchTo` | clearscope, const | `double PitchTo(Actor target, double zOfs = 0, double targZOfs = 0, bool absolute = false)` | `:889` | ZScript body |
| `Warp` | native | `bool Warp(Actor dest, double xofs = 0, double yofs = 0, double zofs = 0, double angle = 0, int flags = 0, double heightoffset = 0, double radiusoffset = 0, double pitch = 0)` | `:942` | `p_things.cpp:830` |
| `GetZAt` | native | `double GetZAt(double px = 0, double py = 0, double angle = 0, int flags = 0, int pick_pointer = AAPTR_DEFAULT)` | `:945` | `p_actionfunctions.cpp:276` |
| `A_SetMass` | - | `void A_SetMass(int newmass)` | `:959` | ZScript body |
| `A_NoGravity` | - | `void A_NoGravity()` | `:968` | ZScript body |
| `A_Gravity` | - | `void A_Gravity()` | `:969` | ZScript body |
| `A_LowGravity` | - | `void A_LowGravity()` | `:970` | ZScript body |
| `A_SetGravity` | - | `void A_SetGravity(double newgravity)` | `:971` | ZScript body |
| `A_SetFloorClip` | - | `void A_SetFloorClip()` | `:972` | ZScript body |
| `A_UnSetFloorClip` | - | `void A_UnSetFloorClip()` | `:973` | ZScript body |
| `A_SetSolid` | - | `void A_SetSolid()` | `:979` | ZScript body |
| `A_UnsetSolid` | - | `void A_UnsetSolid()` | `:980` | ZScript body |
| `A_SetFloat` | - | `void A_SetFloat()` | `:981` | ZScript body |
| `A_UnsetFloat` | - | `void A_UnsetFloat()` | `:982` | ZScript body |
| `A_SetFloatBobPhase` | - | `void A_SetFloatBobPhase(int bob)` | `:983` | ZScript body |
| `A_SetSpeed` | - | `void A_SetSpeed(double speed, int ptr = AAPTR_DEFAULT)` | `:1019` | ZScript body |
| `A_SetFloatSpeed` | - | `void A_SetFloatSpeed(double speed, int ptr = AAPTR_DEFAULT)` | `:1024` | ZScript body |
| `A_ChangeLinkFlags` | - | `void A_ChangeLinkFlags(int blockmap = FLAG_NO_CHANGE, int sector = FLAG_NO_CHANGE)` | `:1068` | ZScript body |
| `SinkMobj` | - | `bool SinkMobj(double speed)` | `:1100` | ZScript body |
| `RaiseMobj` | - | `bool RaiseMobj(double speed)` | `:1115` | ZScript body |
| `A_Weave` | native | `void A_Weave(int xspeed, int yspeed, double xdist, double ydist)` | `:1248` | `p_actionfunctions.cpp:3477` |
| `A_Teleport` | action, native | `state, bool A_Teleport(statelabel teleportstate = null, class<SpecialSpot> targettype = "BossSpot", class<Actor> fogtype = "TeleportFog", int flags = 0, double mindist = 128, double maxdist = 0, int ptr = AAPTR_DEFAULT)` | `:1250` | `p_actionfunctions.cpp:3205` |
| `A_Warp` | action, native | `state, bool A_Warp(int ptr_destination, double xofs = 0, double yofs = 0, double zofs = 0, double angle = 0, int flags = 0, statelabel success_state = null, double heightoffset = 0, double radiusoffset = 0, double pitch = 0)` | `:1251` | `p_actionfunctions.cpp:3639` |
| `A_Recoil` | action, native | `void A_Recoil(double xyvel)` | `:1256` | `p_actionfunctions.cpp:1285` |
| `A_RestoreSpecialPosition` | native | `void A_RestoreSpecialPosition()` | `:1266` | `vmthunks_actors.cpp:815` |
| `A_QueueCorpse` | native | `void A_QueueCorpse()` | `:1267` | `a_action.cpp:94` |
| `A_DeQueueCorpse` | native | `void A_DeQueueCorpse()` | `:1268` | `a_action.cpp:114` |
| `A_SetAngle` | native | `void A_SetAngle(double angle = 0, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1272` | `p_actionfunctions.cpp:2896` |
| `A_SetPitch` | native | `void A_SetPitch(double pitch, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1273` | `p_actionfunctions.cpp:2927` |
| `A_SetRoll` | native | `void A_SetRoll(double roll, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1274` | `p_actionfunctions.cpp:2958` |
| `A_SetSize` | native | `bool A_SetSize(double newradius = -1, double newheight = -1, bool testpos = false)` | `:1314` | `p_actionfunctions.cpp:5062` |

**Damage, health, attacks** (49)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `ApplyDamageFactors` | native, clearscope, static | `int ApplyDamageFactors(class<Inventory> itemcls, Name damagetype, int damage, int defdamage)` | `:700` | `vmthunks_actors.cpp:800` |
| `GiveBody` | native | `bool GiveBody(int num, int max=0)` | `:721` | `p_mobj.cpp:981` |
| `RailAttack` | native | `void RailAttack(FRailParams p)` | `:737` | `vmthunks_actors.cpp:1360` |
| `ExplodeMissile` | native | `void ExplodeMissile(line lin = null, Actor target = null, bool onsky = false)` | `:741` | `p_mobj.cpp:1726` |
| `RestoreDamage` | native | `void RestoreDamage()` | `:742` | `vmthunks_actors.cpp:703` |
| `SetDamage` | native | `void SetDamage(int dmg)` | `:748` | `vmthunks_actors.cpp:413` |
| `ApplyDamageFactor` | native, clearscope | `int ApplyDamageFactor(Name damagetype, int damage)` | `:775` | `vmthunks_actors.cpp:987` |
| `GetModifiedDamage` | native | `int GetModifiedDamage(Name damagetype, int damage, bool passive, Actor inflictor = null, Actor source = null, int flags = 0)` | `:776` | `vmthunks_actors.cpp:970` |
| `BloodSplatter` | native | `void BloodSplatter(Vector3 pos, double hitangle, bool axe = false)` | `:789` | `p_mobj.cpp:6600` |
| `TraceBleed` | native | `void TraceBleed(int damage, Actor missile)` | `:795` | `vmthunks_actors.cpp:1345` |
| `TraceBleedAngle` | native | `void TraceBleedAngle(int damage, double angle, double pitch)` | `:796` | `vmthunks_actors.cpp:1313` |
| `TriggerPainChance` | native | `bool TriggerPainChance(Name mod, bool forcedPain = false)` | `:800` | `p_interaction.cpp:1038` |
| `PoisonMobj` | native | `void PoisonMobj(Actor inflictor, Actor source, int damage, int duration, int period, Name type)` | `:802` | `p_interaction.cpp:1714` |
| `LineAttack` | native | `Actor, int LineAttack(double angle, double distance, double pitch, int damage, Name damageType, class<Actor> pufftype, int flags = 0, out FTranslatedLineTarget victim = null, double offsetz = 0., double offsetforward = 0., double offsetside = 0.)` | `:804` | `vmthunks_actors.cpp:1250` |
| `Howl` | native | `void Howl()` | `:876` | `p_mobj.cpp:3364` |
| `DoMissileDamage` | native | `void DoMissileDamage(Actor target)` | `:881` | `p_map.cpp:1385` |
| `GetSpawnHealth` | native, clearscope, const | `int GetSpawnHealth()` | `:946` | `vmthunks_actors.cpp:859` |
| `GetMissileDamage` | native | `int GetMissileDamage(int mask, int add, int ptr = AAPTR_DEFAULT)` | `:952` | `vmthunks_actors.cpp:1536` |
| `A_SetInvulnerable` | - | `void A_SetInvulnerable()` | `:960` | ZScript body |
| `A_UnSetInvulnerable` | - | `void A_UnSetInvulnerable()` | `:961` | ZScript body |
| `A_SetReflective` | - | `void A_SetReflective()` | `:962` | ZScript body |
| `A_UnSetReflective` | - | `void A_UnSetReflective()` | `:963` | ZScript body |
| `A_SetReflectiveInvulnerable` | - | `void A_SetReflectiveInvulnerable()` | `:964` | ZScript body |
| `A_UnSetReflectiveInvulnerable` | - | `void A_UnSetReflectiveInvulnerable()` | `:965` | ZScript body |
| `A_SetShootable` | - | `void A_SetShootable()` | `:966` | ZScript body |
| `A_UnSetShootable` | - | `void A_UnSetShootable()` | `:967` | ZScript body |
| `A_SetDamageType` | - | `void A_SetDamageType(name newdamagetype)` | `:978` | ZScript body |
| `A_SetRipperLevel` | - | `void A_SetRipperLevel(int level)` | `:984` | ZScript body |
| `A_SetRipMin` | - | `void A_SetRipMin(int minimum)` | `:985` | ZScript body |
| `A_SetRipMax` | - | `void A_SetRipMax(int maximum)` | `:986` | ZScript body |
| `A_SetPainThreshold` | - | `void A_SetPainThreshold(int threshold, int ptr = AAPTR_DEFAULT)` | `:1029` | ZScript body |
| `A_MonsterRail` | native | `void A_MonsterRail()` | `:1174` | `p_enemy.cpp:3127` |
| `A_Pain` | native | `void A_Pain()` | `:1175` | `p_enemy.cpp:3189` |
| `A_BulletAttack` | deprecated 2.3, native | `void A_BulletAttack()` | `:1196` | `p_actionfunctions.cpp:798` |
| `A_WolfAttack` | native | `void A_WolfAttack(int flags = 0, sound whattoplay = "weapons/pistol", double snipe = 1.0, int maxdamage = 64, int blocksize = 128, int pointblank = 2, int longrange = 4, double runspeed = 160.0, class<Actor> pufftype = "BulletPuff")` | `:1197` | `p_actionfunctions.cpp:3534` |
| `A_CustomRailgun` | native | `void A_CustomRailgun(int damage, int spawnofs_xy = 0, color color1 = 0, color color2 = 0, int flags = 0, int aim = 0, double maxdiff = 0, class<Actor> pufftype = "BulletPuff", double spread_xy = 0, double spread_z = 0, double range = 0, int duration = 0, double sparsity = 1.0, double driftspeed = 1.0, class<Actor> spawnclass = null, double spawnofs_z = 0, int spiraloffset = 270, int limit = 0, double veleffect = 3)` | `:1213` | `p_actionfunctions.cpp:1171` |
| `A_CustomMeleeAttack` | native | `void A_CustomMeleeAttack(int damage = 0, sound meleesound = "", sound misssound = "", name damagetype = "none", bool bleed = true)` | `:1258` | `p_actionfunctions.cpp:1076` |
| `A_CustomComboAttack` | native | `void A_CustomComboAttack(class<Actor> missiletype, double spawnheight, int damage, sound meleesound = "", name damagetype = "none", bool bleed = true)` | `:1259` | `p_actionfunctions.cpp:1113` |
| `A_RadiusDamageSelf` | native | `void A_RadiusDamageSelf(int damage = 128, double distance = 128.0, int flags = 0, class<Actor> flashtype = null)` | `:1261` | `p_actionfunctions.cpp:851` |
| `GetRadiusDamage` | native | `int GetRadiusDamage(Actor thing, int damage, double distance, double fulldmgdistance = 0.0, bool oldradiusdmg = false, bool circular = false)` | `:1262` | `vmthunks_actors.cpp:1375` |
| `RadiusAttack` | native | `int RadiusAttack(Actor bombsource, int bombdamage, double bombdistance, Name bombmod = 'none', int flags = RADF_HURTSOURCE, double fulldamagedistance = 0.0, name species = "None")` | `:1263` | `vmthunks_actors.cpp:1392` |
| `A_DamageSelf` | native | `void A_DamageSelf(int amount, name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1286` | `p_actionfunctions.cpp:4037` |
| `A_DamageTarget` | native | `void A_DamageTarget(int amount, name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1287` | `p_actionfunctions.cpp:4060` |
| `A_DamageMaster` | native | `void A_DamageMaster(int amount, name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1288` | `p_actionfunctions.cpp:4108` |
| `A_DamageTracer` | native | `void A_DamageTracer(int amount, name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1289` | `p_actionfunctions.cpp:4084` |
| `A_DamageChildren` | native | `void A_DamageChildren(int amount, name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1290` | `p_actionfunctions.cpp:4132` |
| `A_DamageSiblings` | native | `void A_DamageSiblings(int amount, name damagetype = "none", int flags = 0, class<Actor> filter = null, name species = "None", int src = AAPTR_DEFAULT, int inflict = AAPTR_DEFAULT)` | `:1291` | `p_actionfunctions.cpp:4162` |
| `A_SetHealth` | native | `void A_SetHealth(int health, int ptr = AAPTR_DEFAULT)` | `:1305` | `p_actionfunctions.cpp:4602` |
| `A_ResetHealth` | native | `void A_ResetHealth(int ptr = AAPTR_DEFAULT)` | `:1306` | `p_actionfunctions.cpp:4640` |

**Inventory access** (12)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `GiveSecret` | native | `void GiveSecret(bool printmsg = true, bool playsound = true)` | `:878` | `vmthunks_actors.cpp:1521` |
| `DestroyAllInventory` | protected, native | `void DestroyAllInventory()` | `:936` | `p_mobj.cpp:685` |
| `FindInventory` | native, clearscope, const | `Inventory FindInventory(class<Inventory> itemtype, bool subclass = false)` | `:937` | `p_mobj.cpp:774` |
| `GiveInventoryType` | native | `Inventory GiveInventoryType(class<Inventory> itemtype)` | `:938` | `p_mobj.cpp:803` |
| `UsePuzzleItem` | native | `bool UsePuzzleItem(int PuzzleItemType)` | `:939` | `vmthunks_actors.cpp:1368` |
| `A_Print` | native | `void A_Print(string whattoprint, double time = 0, name fontname = "none")` | `:1214` | `p_actionfunctions.cpp:1327` |
| `A_PrintBold` | native | `void A_PrintBold(string whattoprint, double time = 0, name fontname = "none")` | `:1215` | `p_actionfunctions.cpp:1362` |
| `A_Log` | native | `void A_Log(string whattoprint, bool local = false)` | `:1216` | `p_actionfunctions.cpp:1393` |
| `A_LogInt` | native | `void A_LogInt(int whattoprint, bool local = false)` | `:1217` | `p_actionfunctions.cpp:1413` |
| `A_LogFloat` | native | `void A_LogFloat(double whattoprint, bool local = false)` | `:1218` | `p_actionfunctions.cpp:1430` |
| `A_DropInventory` | native | `void A_DropInventory(class<Inventory> itemtype, int amount = -1)` | `:1228` | `p_actionfunctions.cpp:1917` |
| `A_RadiusGive` | native | `int A_RadiusGive(class<Inventory> itemtype, double distance, int flags, int amount = 0, class<Actor> filter = null, name species = "None", double mindist = 0, int limit = 0)` | `:1257` | `p_actionfunctions.cpp:3891` |

**Sound (see report 18)** (23)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `StartSoundSequenceID` | native | `SeqNode StartSoundSequenceID(int sequence, int type, int modenum, bool nostop = false)` | `:812` | `s_sndseq.cpp:893` |
| `StartSoundSequence` | native | `SeqNode StartSoundSequence(Name seqname, int modenum)` | `:813` | `s_sndseq.cpp:966` |
| `StopSoundSequence` | native | `void StopSoundSequence()` | `:814` | `s_sndseq.cpp:1083` |
| `PlayActiveSound` | native | `void PlayActiveSound()` | `:875` | `p_mobj.cpp:3552` |
| `PlayPushSound` | native | `void PlayPushSound()` | `:882` | `p_mobj.cpp:3568` |
| `PlayBounceSound` | native | `void PlayBounceSound(bool onFloor, double volume = 1.0)` | `:886` | `vmthunks_actors.cpp:1919` |
| `A_ScreamAndUnblock` | - | `void A_ScreamAndUnblock()` | `:987` | ZScript body |
| `A_ActiveAndUnblock` | - | `void A_ActiveAndUnblock()` | `:988` | ZScript body |
| `A_PlayerScream` | native | `void A_PlayerScream()` | `:1190` | `p_user.cpp:950` |
| `A_PlaySound` | deprecated 4.3, action, native, clearscope | `void A_PlaySound(sound whattoplay = "weapons/pistol", int slot = CHAN_BODY, double volume = 1.0, bool looping = false, double attenuation = ATTN_NORM, bool local = false, double pitch = 0.0)` | `:1198` | `vmthunks_actors.cpp:203` |
| `A_StartSound` | action, native, clearscope | `void A_StartSound(sound whattoplay, int slot = CHAN_BODY, int flags = 0, double volume = 1.0, double attenuation = ATTN_NORM, double pitch = 0.0, double startTime = 0.0)` | `:1199` | `vmthunks_actors.cpp:228` |
| `A_StartSoundIfNotSame` | action, native, clearscope | `void A_StartSoundIfNotSame(sound whattoplay, sound checkagainst, int slot = CHAN_BODY, int flags = 0, double volume = 1.0, double attenuation = ATTN_NORM, double pitch = 0.0, double startTime = 0.0)` | `:1200` | `vmthunks_actors.cpp:259` |
| `A_SoundVolume` | action, native | `void A_SoundVolume(int slot, double volume)` | `:1201` | `vmthunks_actors.cpp:184` |
| `A_SoundPitch` | action, native | `void A_SoundPitch(int slot, double pitch)` | `:1202` | `vmthunks_actors.cpp:165` |
| `A_PlayWeaponSound` | deprecated 2.3 | `void A_PlayWeaponSound(sound whattoplay, bool fullvol = false)` | `:1203` | ZScript body |
| `A_StopSound` | action, native | `void A_StopSound(int slot = CHAN_VOICE)` | `:1204` | `vmthunks_actors.cpp:138` |
| `A_StopAllSounds` | - | `void A_StopAllSounds()` | `:1205` | ZScript body |
| `A_StopSounds` | native | `void A_StopSounds(int chanmin, int chanmax)` | `:1206` | `vmthunks_actors.cpp:156` |
| `A_PlaySoundEx` | deprecated 2.3, native | `void A_PlaySoundEx(sound whattoplay, name slot, bool looping = false, int attenuation = 0)` | `:1207` | `p_actionfunctions.cpp:709` |
| `A_StopSoundEx` | deprecated 2.3, native | `void A_StopSoundEx(name slot)` | `:1208` | `p_actionfunctions.cpp:746` |
| `A_Scream` | - | `void A_Scream()` | `:1419` | ZScript body |
| `A_XScream` | - | `void A_XScream()` | `:1427` | ZScript body |
| `A_ActiveSound` | - | `void A_ActiveSound()` | `:1432` | ZScript body |

**Rendering and view (see reports 12 and 17)** (69)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `DisplayNameTag` | native, ui | `void DisplayNameTag()` | `:524` | `g_game.cpp:489` |
| `DisableLocalRendering` | native, clearscope | `void DisableLocalRendering(uint playerNum, bool disable)` | `:525` | `p_mobj.cpp:1040` |
| `ShouldRenderLocally` | native, ui | `bool ShouldRenderLocally()` | `:526` | `p_mobj.cpp:1060` |
| `SetShade` | native | `void SetShade(color col)` | `:708` | `p_mobj.cpp:3636` |
| `GetRenderStyle` | native, clearscope, const | `int GetRenderStyle()` | `:709` | `p_actionfunctions.cpp:5684` |
| `GetDecalName` | native, clearscope, const | `Name GetDecalName()` | `:738` | `a_decals.cpp:949` |
| `A_Light` | - | `void A_Light(int extralight)` | `:780` | ZScript body |
| `A_Light0` | - | `void A_Light0()` | `:781` | ZScript body |
| `A_Light1` | - | `void A_Light1()` | `:782` | ZScript body |
| `A_Light2` | - | `void A_Light2()` | `:783` | ZScript body |
| `A_LightInverse` | - | `void A_LightInverse()` | `:784` | ZScript body |
| `DrawSplash` | native | `void DrawSplash(int count, double angle, int kind)` | `:877` | `vmthunks_actors.cpp:1446` |
| `SetCamera` | action, native | `void SetCamera(Actor cam, bool revert = false)` | `:941` | `p_actionfunctions.cpp:5097` |
| `OverlayID` | action, native | `int OverlayID()` | `:953` | `p_pspr.cpp:1145` |
| `OverlayX` | action, native | `double OverlayX(int layer = 0)` | `:954` | `p_pspr.cpp:1113` |
| `OverlayY` | action, native | `double OverlayY(int layer = 0)` | `:955` | `p_pspr.cpp:1126` |
| `OverlayAlpha` | action, native | `double OverlayAlpha(int layer = 0)` | `:956` | `p_pspr.cpp:1179` |
| `A_HideThing` | - | `void A_HideThing()` | `:974` | ZScript body |
| `A_UnHideThing` | - | `void A_UnHideThing()` | `:975` | ZScript body |
| `A_SetScale` | - | `void A_SetScale(double scalex, double scaley = 0, int ptr = AAPTR_DEFAULT, bool usezero = false)` | `:1010` | ZScript body |
| `A_SetSpriteAngle` | - | `bool A_SetSpriteAngle(double angle = 0, int ptr = AAPTR_DEFAULT)` | `:1034` | ZScript body |
| `A_SetSpriteRotation` | - | `bool A_SetSpriteRotation(double angle = 0, int ptr = AAPTR_DEFAULT)` | `:1041` | ZScript body |
| `RestoreRenderStyle` | - | `void RestoreRenderStyle()` | `:1141` | ZScript body |
| `A_SetTranslucent` | native | `void A_SetTranslucent(double alpha, int style = 0)` | `:1219` | `p_actionfunctions.cpp:1448` |
| `A_SetRenderStyle` | native | `void A_SetRenderStyle(double alpha, int style)` | `:1220` | `p_actionfunctions.cpp:1467` |
| `A_FadeIn` | native | `void A_FadeIn(double reduce = 0.1, int flags = 0)` | `:1221` | `p_actionfunctions.cpp:1492` |
| `A_FadeOut` | native | `void A_FadeOut(double reduce = 0.1, int flags = 1)` | `:1222` | `p_actionfunctions.cpp:1527` |
| `A_FadeTo` | native | `void A_FadeTo(double target, double amount = 0.1, int flags = 0)` | `:1223` | `p_actionfunctions.cpp:1561` |
| `A_SetBlend` | native | `void A_SetBlend(color color1, double alpha, int tics, color color2 = 0, double alpha2 = 0.)` | `:1229` | `p_actionfunctions.cpp:1940` |
| `A_ChangeModel` | action, native | `void A_ChangeModel(name modeldef, int modelindex = 0, string modelpath = "", name model = "", int skinindex = 0, string skinpath = "", name skin = "", int flags = 0, int generatorindex = -1, int animationindex = 0, string animationpath = "", name animation = "")` | `:1232` | `p_actionfunctions.cpp:5580` |
| `A_SetViewAngle` | native | `void A_SetViewAngle(double angle = 0, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1275` | `p_actionfunctions.cpp:2997` |
| `A_SetViewPitch` | native | `void A_SetViewPitch(double pitch, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1276` | `p_actionfunctions.cpp:3026` |
| `A_SetViewRoll` | native | `void A_SetViewRoll(double roll, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1277` | `p_actionfunctions.cpp:3055` |
| `SetViewPos` | native | `void SetViewPos(Vector3 offset, int flags = -1)` | `:1278` | `vmthunks_actors.cpp:1986` |
| `A_Quake` | native | `void A_Quake(double intensity, int duration, double damrad, double tremrad, sound sfx = "world/quake")` | `:1283` | `p_actionfunctions.cpp:3381` |
| `A_QuakeEx` | native | `void A_QuakeEx(double intensityX, double intensityY, double intensityZ, int duration, double damrad, double tremrad, sound sfx = "world/quake", int flags = 0, double mulWaveX = 1, double mulWaveY = 1, double mulWaveZ = 1, double falloff = 0, int highpoint = 0, double rollIntensity = 0, double rollWave = 0, double damageMultiplier = 1, double thrustMultiplier = 0.5, int damage = 0)` | `:1284` | `p_actionfunctions.cpp:3402` |
| `A_ClearOverlays` | native | `int A_ClearOverlays(int sstart = 0, int sstop = 0, bool safety = true)` | `:1310` | `p_pspr.cpp:1246` |
| `A_CopySpriteFrame` | native | `bool A_CopySpriteFrame(int from, int to, int flags = 0)` | `:1311` | `p_actionfunctions.cpp:4946` |
| `A_SetVisibleRotation` | native | `bool A_SetVisibleRotation(double anglestart = 0, double angleend = 0, double pitchstart = 0, double pitchend = 0, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:1312` | `p_actionfunctions.cpp:4981` |
| `A_SetTranslation` | native | `void A_SetTranslation(name transname)` | `:1313` | `p_actionfunctions.cpp:5024` |
| `A_SprayDecal` | native | `void A_SprayDecal(String name, double dist = 172, vector3 offset = (0, 0, 0), vector3 direction = (0, 0, 0), bool useBloodColor = false, color decalColor = 0, TranslationID translation = 0)` | `:1315` | `p_actionfunctions.cpp:5121` |
| `A_SetMugshotState` | native | `void A_SetMugshotState(String name)` | `:1316` | `p_actionfunctions.cpp:5139` |
| `CopyBloodColor` | native | `void CopyBloodColor(readonly<Actor> other)` | `:1317` | `vmthunks_actors.cpp:1787` |
| `A_Overlay` | action, native | `bool A_Overlay(int layer, statelabel start = null, bool nooverride = false)` | `:1323` | `p_pspr.cpp:1226` |
| `A_WeaponOffset` | action, native | `void A_WeaponOffset(double wx = 0, double wy = 32, int flags = 0)` | `:1324` | `p_pspr.cpp:984` |
| `A_OverlayScale` | action, native | `void A_OverlayScale(int layer, double wx = 1, double wy = 0, int flags = 0)` | `:1325` | `p_pspr.cpp:848` |
| `A_OverlayRotate` | action, native | `void A_OverlayRotate(int layer, double degrees = 0, int flags = 0)` | `:1326` | `p_pspr.cpp:881` |
| `A_OverlayPivot` | action, native | `void A_OverlayPivot(int layer, double wx = 0.5, double wy = 0.5, int flags = 0)` | `:1327` | `p_pspr.cpp:908` |
| `A_OverlayPivotAlign` | action, native | `void A_OverlayPivotAlign(int layer, int halign, int valign)` | `:1328` | `p_pspr.cpp:1033` |
| `A_OverlayVertexOffset` | action, native | `void A_OverlayVertexOffset(int layer, int index, double x, double y, int flags = 0)` | `:1329` | `p_pspr.cpp:817` |
| `A_OverlayOffset` | action, native | `void A_OverlayOffset(int layer = PSP_WEAPON, double wx = 0, double wy = 32, int flags = 0)` | `:1330` | `p_pspr.cpp:973` |
| `A_OverlayFlags` | action, native | `void A_OverlayFlags(int layer, int flags, bool set)` | `:1331` | `p_pspr.cpp:1004` |
| `A_OverlayAlpha` | action, native | `void A_OverlayAlpha(int layer, double alph)` | `:1332` | `p_pspr.cpp:1162` |
| `A_OverlayRenderStyle` | action, native | `void A_OverlayRenderStyle(int layer, int style)` | `:1333` | `p_pspr.cpp:1202` |
| `A_OverlayTranslation` | action, native | `void A_OverlayTranslation(int layer, name trname)` | `:1334` | `p_pspr.cpp:1061` |
| `A_AttachLightDef` | native | `bool A_AttachLightDef(Name lightid, Name lightdef)` | `:1336` | `a_dynlight.cpp:875` |
| `A_AttachLight` | native | `bool A_AttachLight(Name lightid, int type, Color lightcolor, int radius1, int radius2, int flags = 0, Vector3 ofs = (0,0,0), double param = 0, double spoti = 10, double spoto = 25, double spotp = 0)` | `:1337` | `a_dynlight.cpp:918` |
| `SetAnimation` | version 4.12, native | `void SetAnimation(Name animName, double framerate = -1, int startFrame = -1, int loopFrame = -1, int endFrame = -1, int interpolateTics = -1, int flags = 0)` | `:1340` | `p_actionfunctions.cpp:5601` |
| `SetAnimationUI` | version 4.12, native, ui | `void SetAnimationUI(Name animName, double framerate = -1, int startFrame = -1, int loopFrame = -1, int endFrame = -1, int interpolateTics = -1, int flags = 0)` | `:1341` | `p_actionfunctions.cpp:5617` |
| `SetAnimationFrameRate` | version 4.12, native | `void SetAnimationFrameRate(double framerate)` | `:1343` | `p_actionfunctions.cpp:5633` |
| `SetAnimationFrameRateUI` | version 4.12, native, ui | `void SetAnimationFrameRateUI(double framerate)` | `:1344` | `p_actionfunctions.cpp:5643` |
| `SetModelFlag` | version 4.12, native | `void SetModelFlag(int flag)` | `:1346` | `p_actionfunctions.cpp:5653` |
| `ClearModelFlag` | version 4.12, native | `void ClearModelFlag(int flag)` | `:1347` | `p_actionfunctions.cpp:5663` |
| `ResetModelFlags` | version 4.12, native | `void ResetModelFlags()` | `:1348` | `p_actionfunctions.cpp:5673` |
| `A_SetAnimation` | version 4.12, action | `void A_SetAnimation(Name animName, double framerate = -1, int startFrame = -1, int loopFrame = -1, int endFrame = -1, int interpolateTics = -1, int flags = 0)` | `:1351` | ZScript body |
| `A_SetAnimationFrameRate` | version 4.12, action | `void A_SetAnimationFrameRate(double framerate)` | `:1356` | ZScript body |
| `A_SetModelFlag` | version 4.12, action | `void A_SetModelFlag(int flag)` | `:1361` | ZScript body |
| `A_ClearModelFlag` | version 4.12, action | `void A_ClearModelFlag(int flag)` | `:1366` | ZScript body |
| `A_ResetModelFlags` | version 4.12, action | `void A_ResetModelFlags()` | `:1371` | ZScript body |

**Pointers (`AAPTR_`)** (5)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `GetPointer` | native, clearscope | `Actor GetPointer(int aaptr)` | `:755` | `vmthunks_actors.cpp:119` |
| `A_SetTeleFog` | native | `void A_SetTeleFog(class<Actor> oldpos, class<Actor> newpos)` | `:1303` | `p_actionfunctions.cpp:4557` |
| `A_SwapTeleFog` | native | `void A_SwapTeleFog()` | `:1304` | `p_actionfunctions.cpp:4575` |
| `A_RearrangePointers` | native | `void A_RearrangePointers(int newtarget, int newmaster = AAPTR_DEFAULT, int newtracer = AAPTR_DEFAULT, int flags=0)` | `:1319` | `p_actionfunctions.cpp:559` |
| `A_TransferPointer` | native | `void A_TransferPointer(int ptr_source, int ptr_recipient, int sourcefield, int recipientfield=AAPTR_DEFAULT, int flags=0)` | `:1320` | `p_actionfunctions.cpp:639` |

**TIDs, specials, ACS** (16)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `RemoveFromHash` | native | `void RemoveFromHash()` | `:701` | `vmthunks_actors.cpp:1080` |
| `ChangeTid` | native | `void ChangeTid(int newtid)` | `:702` | `vmthunks_actors.cpp:1092` |
| `ActivateSpecial` | native | `bool ActivateSpecial(Actor activator, bool death = false)` | `:703` | `p_map.cpp:7582` |
| `FindUniqueTid` | deprecated 3.8, static | `int FindUniqueTid(int start = 0, int limit = 0)` | `:704` | ZScript body |
| `A_SetArg` | - | `void A_SetArg(int arg, int val)` | `:976` | ZScript body |
| `A_SetSpecial` | - | `void A_SetSpecial(int spec, int arg0 = 0, int arg1 = 0, int arg2 = 0, int arg3 = 0, int arg4 = 0)` | `:1051` | ZScript body |
| `A_LineEffect` | native | `bool A_LineEffect(int boomspecial = 0, int tag = 0)` | `:1171` | `p_actionfunctions.cpp:3499` |
| `A_CallSpecial` | - | `bool A_CallSpecial(int special, int arg1=0, int arg2=0, int arg3=0, int arg4=0, int arg5=0)` | `:1184` | ZScript body |
| `ACS_NamedExecute` | - | `int ACS_NamedExecute(name script, int mapnum=0, int arg1=0, int arg2=0, int arg3=0)` | `:1380` | ZScript body |
| `ACS_NamedSuspend` | - | `int ACS_NamedSuspend(name script, int mapnum=0)` | `:1384` | ZScript body |
| `ACS_NamedTerminate` | - | `int ACS_NamedTerminate(name script, int mapnum=0)` | `:1388` | ZScript body |
| `ACS_NamedLockedExecute` | - | `int ACS_NamedLockedExecute(name script, int mapnum=0, int arg1=0, int arg2=0, int lock=0)` | `:1392` | ZScript body |
| `ACS_NamedLockedExecuteDoor` | - | `int ACS_NamedLockedExecuteDoor(name script, int mapnum=0, int arg1=0, int arg2=0, int lock=0)` | `:1396` | ZScript body |
| `ACS_NamedExecuteWithResult` | - | `int ACS_NamedExecuteWithResult(name script, int arg1=0, int arg2=0, int arg3=0, int arg4=0)` | `:1400` | ZScript body |
| `ACS_NamedExecuteAlways` | - | `int ACS_NamedExecuteAlways(name script, int mapnum=0, int arg1=0, int arg2=0, int arg3=0)` | `:1404` | ZScript body |
| `ACS_ScriptCall` | - | `int ACS_ScriptCall(name script, int arg1=0, int arg2=0, int arg3=0, int arg4=0)` | `:1408` | ZScript body |

**User variables, cvars, input** (11)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `GetCrouchFactor` | native | `double GetCrouchFactor(int ptr = AAPTR_PLAYER1)` | `:947` | `p_actionfunctions.cpp:364` |
| `GetCVar` | native | `double GetCVar(string cvar)` | `:948` | `p_actionfunctions.cpp:394` |
| `GetCVarString` | native | `string GetCVarString(string cvar)` | `:949` | `p_actionfunctions.cpp:424` |
| `GetPlayerInput` | native | `int GetPlayerInput(int inputnum, int ptr = AAPTR_DEFAULT)` | `:950` | `p_actionfunctions.cpp:454` |
| `A_SetUserVar` | deprecated 2.3, native | `void A_SetUserVar(name varname, int value)` | `:1279` | `p_actionfunctions.cpp:3086` |
| `A_SetUserArray` | deprecated 2.3, native | `void A_SetUserArray(name varname, int index, int value)` | `:1280` | `p_actionfunctions.cpp:3142` |
| `A_SetUserVarFloat` | deprecated 2.3, native | `void A_SetUserVarFloat(name varname, double value)` | `:1281` | `p_actionfunctions.cpp:3101` |
| `A_SetUserArrayFloat` | deprecated 2.3, native | `void A_SetUserArrayFloat(name varname, int index, double value)` | `:1282` | `p_actionfunctions.cpp:3159` |
| `__decorate_internal_int__` | deprecated 2.3, private, native | `int __decorate_internal_int__(int i)` | `:1534` | `p_actionfunctions.cpp:522` |
| `__decorate_internal_bool__` | deprecated 2.3, private, native | `bool __decorate_internal_bool__(bool b)` | `:1535` | `p_actionfunctions.cpp:529` |
| `__decorate_internal_float__` | deprecated 2.3, private, native | `double __decorate_internal_float__(double f)` | `:1536` | `p_actionfunctions.cpp:536` |

**Flags and counters** (2)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `A_ChangeFlag` | deprecated 2.3, native | `void A_ChangeFlag(string flagname, bool value)` | `:1230` | `p_actionfunctions.cpp:2695` |
| `A_ChangeCountFlags` | native | `void A_ChangeCountFlags(int kill = FLAG_NO_CHANGE, int item = FLAG_NO_CHANGE, int secret = FLAG_NO_CHANGE)` | `:1231` | `p_actionfunctions.cpp:2722` |

**Conversation** (2)

| Function | Qualifiers | Signature | `actor.zs` | Native implementation |
|---|---|---|---|---|
| `StartConversation` | native | `bool StartConversation(Actor player, bool faceTalker = true, bool saveAngle = true)` | `:714` | `p_map.cpp:5951` |
| `A_ClassBossHealth` | native | `void A_ClassBossHealth()` | `:1271` | `p_enemy.cpp:3442` |

**Fork-specific entries in this file** (from the upstream diff):

| Name | Line | Difference |
|---|---|---|
| `AttackDir(Actor, angle, pitch)` | `actor.zs:858` | new. Native `p_actionfunctions.cpp:5694-5702`. Returns `(yaw, pitch, 0)` in degrees, not a direction vector |
| `OffhandDir(Actor, angle, pitch)` | `actor.zs:859` | new. Native `p_actionfunctions.cpp:5704-5712`. Same return shape |
| `SpawnMissileAngleZSpeed` | `actor.zs:769` | gains a last parameter `int aimflags = 0`. The native reads seven parameters and never reads it (`p_mobj.cpp:7307-7318`) |
| `SpawnSubMissile` | `actor.zs:771` | gains `int aimflags = 0, double angle = 1e37` |
| `SpawnPlayerMissile` | `actor.zs:772` | gains a last parameter `double pitch = 1e37` (read at `p_mobj.cpp:7581-7584`) |
| `A_PlaySound`, `A_StartSound`, `A_StartSoundIfNotSame`, `A_SoundVolume`, `A_SoundPitch`, `A_StopSound` | `actor.zs:1198-1204` | declared `action` here, plain upstream. Report 18 §5 has the consequences |
| `A_Recoil` | `actor.zs:1256` | declared `action` here |
| `A_WeaponOffset` | `actor.zs:1324` | declared `action` here |

`AttackDir` and `OffhandDir` call a C++ function pointer that only the renderer sets
(`hw_vrmodes.cpp:439-440`), with no null test in the binding. `22_NETPLAY_SYNC` §7 covers which pawns
have it set. Call them only on a pawn whose `OverrideAttackPosDir` you have just read as true.

### 6.3 Functions added to `Actor` by other files

`extend class Actor` appears in 44 more files. The eight general ones are listed in full. How
built: the same parser, run on each file.

**`wadsrc/static/zscript/actors/actions.zs`** (5 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `CheckStopped` | private | `void CheckStopped()` | `:4` | ZScript body |
| `A_Stop` | - | `void A_Stop()` | `:20` | ZScript body |
| `A_ScaleVelocity` | - | `void A_ScaleVelocity(double scale, int ptr = AAPTR_DEFAULT)` | `:35` | ZScript body |
| `A_ChangeVelocity` | action | `void A_ChangeVelocity(double x = 0, double y = 0, double z = 0, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:63` | ZScript body |
| `A_SpriteOffset` | - | `void A_SpriteOffset(double ox = 0.0, double oy = 0.0)` | `:140` | ZScript body |

**`wadsrc/static/zscript/actors/attacks.zs`** (19 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `AimBulletMissile` | static | `void AimBulletMissile(Actor proj, Actor puff, int flags, bool temp, bool cba)` | `:9` | ZScript body |
| `A_CustomBulletAttack` | - | `void A_CustomBulletAttack(double spread_xy, double spread_z, int numbullets, int damageperbullet, class<Actor> pufftype = "BulletPuff", double range = 0, int flags = 0, int ptr = AAPTR_TARGET, class<Actor> missile = null, double Spawnheight = 32, double Spawnofs_xy = 0)` | `:47` | ZScript body |
| `DaggerAlert` | - | `void DaggerAlert(Actor target)` | `:134` | ZScript body |
| `InitSpawnedItem` | - | `bool InitSpawnedItem(Actor mo, int flags)` | `:188` | ZScript body |
| `A_SpawnItem` | action | `bool, Actor A_SpawnItem(class<Actor> missile = "Unknown", double distance = 0, double zheight = 0, bool useammo = true, bool transfer_translation = false)` | `:372` | ZScript body |
| `A_SpawnItemEx` | action | `bool, Actor A_SpawnItemEx(class<Actor> missile, double xofs = 0, double yofs = 0, double zofs = 0, double xvel = 0, double yvel = 0, double zvel = 0, double angle = 0, int flags = 0, int failchance = 0, int tid=0)` | `:412` | ZScript body |
| `A_ThrowGrenade` | action | `bool, Actor A_ThrowGrenade(class<Actor> missile, double zheight = 0, double xyvel = 0, double zvel = 0, bool useammo = true)` | `:568` | ZScript body |
| `CheckSplash` | - | `void CheckSplash(double distance)` | `:679` | ZScript body |
| `A_Explode` | - | `int A_Explode(int damage = -1, double distance = -1.0, int flags = XF_HURTSOURCE, bool alert = false, double fulldamagedistance = 0.0, int nails = 0, int naildamage = 10, class<Actor> pufftype = "BulletPuff", name damagetype = "none")` | `:702` | ZScript body |
| `A_NailBomb` | - | `void A_NailBomb()` | `:754` | ZScript body |
| `A_RadiusDamage` | - | `void A_RadiusDamage(int dam, int dist)` | `:760` | ZScript body |
| `A_RadiusThrust` | - | `void A_RadiusThrust(int force = 128, double distance = -1.0, int flags = RTF_AFFECTSOURCE, double fullthrustdistance = 0.0, name species = "None")` | `:771` | ZScript body |
| `A_Detonate` | - | `void A_Detonate()` | `:798` | ZScript body |
| `DoAttack` | private | `void DoAttack(bool domelee, bool domissile, int MeleeDamage, Sound MeleeSound, Class<Actor> MissileType,double MissileHeight)` | `:811` | ZScript body |
| `A_MeleeAttack` | deprecated 2.3 | `void A_MeleeAttack()` | `:844` | ZScript body |
| `A_MissileAttack` | deprecated 2.3 | `void A_MissileAttack()` | `:849` | ZScript body |
| `A_ComboAttack` | deprecated 2.3 | `void A_ComboAttack()` | `:855` | ZScript body |
| `A_BasicAttack` | - | `void A_BasicAttack(int melee_damage, sound melee_sound, class<actor> missile_type, double missile_height)` | `:861` | ZScript body |
| `SpawnLineAttackBlood` | virtual | `void SpawnLineAttackBlood(Actor attacker, Vector3 bleedpos, double SrcAngleFromTarget, int originaldamage, int actualdamage)` | `:873` | ZScript body |

**`wadsrc/static/zscript/actors/checks.zs`** (36 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `A_JumpIf` | action | `state A_JumpIf(bool expression, statelabel label)` | `:10` | ZScript body |
| `A_JumpIfHealthLower` | action | `state A_JumpIfHealthLower(int health, statelabel label, int ptr_selector = AAPTR_DEFAULT)` | `:22` | ZScript body |
| `CheckIfCloser` | - | `bool CheckIfCloser(Actor targ, double dist, bool noz = false)` | `:34` | ZScript body |
| `A_JumpIfCloser` | action | `state A_JumpIfCloser(double distance, statelabel label, bool noz = false)` | `:45` | ZScript body |
| `A_JumpIfTracerCloser` | action | `state A_JumpIfTracerCloser(double distance, statelabel label, bool noz = false)` | `:62` | ZScript body |
| `A_JumpIfMasterCloser` | action | `state A_JumpIfMasterCloser(double distance, statelabel label, bool noz = false)` | `:67` | ZScript body |
| `A_JumpIfTargetOutsideMeleeRange` | action | `state A_JumpIfTargetOutsideMeleeRange(statelabel label)` | `:78` | ZScript body |
| `A_JumpIfTargetInsideMeleeRange` | action | `state A_JumpIfTargetInsideMeleeRange(statelabel label)` | `:83` | ZScript body |
| `A_JumpIfInventory` | action | `state A_JumpIfInventory(class<Inventory> itemtype, int itemamount, statelabel label, int owner = AAPTR_DEFAULT)` | `:94` | ZScript body |
| `A_JumpIfInTargetInventory` | action | `state A_JumpIfInTargetInventory(class<Inventory> itemtype, int amount, statelabel label, int forward_ptr = AAPTR_DEFAULT)` | `:99` | ZScript body |
| `CheckArmorType` | - | `bool CheckArmorType(name Type, int amount = 1)` | `:111` | ZScript body |
| `A_JumpIfArmorType` | action | `state A_JumpIfArmorType(name Type, statelabel label, int amount = 1)` | `:117` | ZScript body |
| `CheckIfSeen` | native | `bool CheckIfSeen()` | `:128` | `p_actionfunctions.cpp:1782` |
| `CheckSightOrRange` | native | `bool CheckSightOrRange(double distance, bool two_dimension = false)` | `:129` | `p_actionfunctions.cpp:1852` |
| `CheckRange` | native | `bool CheckRange(double distance, bool two_dimension = false)` | `:130` | `p_actionfunctions.cpp:1882` |
| `A_CheckSight` | action | `state A_CheckSight(statelabel label)` | `:132` | ZScript body |
| `A_CheckSightOrRange` | action | `state A_CheckSightOrRange(double distance, statelabel label, bool two_dimension = false)` | `:137` | ZScript body |
| `A_CheckRange` | action | `state A_CheckRange(double distance, statelabel label, bool two_dimension = false)` | `:142` | ZScript body |
| `A_CheckFloor` | action | `state A_CheckFloor(statelabel label)` | `:153` | ZScript body |
| `A_CheckCeiling` | action | `state A_CheckCeiling(statelabel label)` | `:158` | ZScript body |
| `CheckFlag` | private, native | `bool CheckFlag(string flagname, int check_pointer = AAPTR_DEFAULT)` | `:169` | `p_actionfunctions.cpp:2711` |
| `A_CheckFlag` | deprecated 2.3, action | `state A_CheckFlag(string flagname, statelabel label, int check_pointer = AAPTR_DEFAULT)` | `:171` | ZScript body |
| `PlayerSkinCheck` | native | `bool PlayerSkinCheck()` | `:182` | `p_actionfunctions.cpp:2148` |
| `A_PlayerSkinCheck` | action | `state A_PlayerSkinCheck(statelabel label)` | `:184` | ZScript body |
| `A_CheckSpecies` | action | `state A_CheckSpecies(statelabel label, name species = 'none', int ptr = AAPTR_DEFAULT)` | `:195` | ZScript body |
| `CheckLOF` | native | `bool CheckLOF(int flags = 0, double range = 0, double minrange = 0, double angle = 0, double pitch = 0, double offsetheight = 0, double offsetwidth = 0, int ptr_target = AAPTR_DEFAULT, double offsetforward = 0)` | `:207` | `p_actionfunctions.cpp:2286` |
| `CheckIfTargetInLOS` | native | `bool CheckIfTargetInLOS(double fov = 0, int flags = 0, double dist_max = 0, double dist_close = 0)` | `:208` | `p_actionfunctions.cpp:2479` |
| `CheckIfInTargetLOS` | native | `bool CheckIfInTargetLOS(double fov = 0, int flags = 0, double dist_max = 0, double dist_close = 0)` | `:209` | `p_actionfunctions.cpp:2616` |
| `CheckProximity` | native | `bool CheckProximity(class<Actor> classname, double distance, int count = 1, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:210` | `p_actionfunctions.cpp:4720` |
| `CheckBlock` | native | `bool CheckBlock(int flags = 0, int ptr = AAPTR_DEFAULT, double xofs = 0, double yofs = 0, double zofs = 0, double angle = 0)` | `:211` | `p_actionfunctions.cpp:4753` |
| `A_CheckLOF` | action | `state A_CheckLOF(statelabel label, int flags = 0, double range = 0, double minrange = 0, double angle = 0, double pitch = 0, double offsetheight = 0, double offsetwidth = 0, int ptr_target = AAPTR_DEFAULT, double offsetforward = 0)` | `:213` | ZScript body |
| `A_JumpIfTargetInLOS` | action | `state A_JumpIfTargetInLOS(statelabel label, double fov = 0, int flags = 0, double dist_max = 0, double dist_close = 0)` | `:218` | ZScript body |
| `A_JumpIfInTargetLOS` | action | `state A_JumpIfInTargetLOS(statelabel label, double fov = 0, int flags = 0, double dist_max = 0, double dist_close = 0)` | `:223` | ZScript body |
| `A_CheckProximity` | action | `state A_CheckProximity(statelabel label, class<Actor> classname, double distance, int count = 1, int flags = 0, int ptr = AAPTR_DEFAULT)` | `:228` | ZScript body |
| `A_CheckBlock` | action | `state A_CheckBlock(statelabel label, int flags = 0, int ptr = AAPTR_DEFAULT, double xofs = 0, double yofs = 0, double zofs = 0, double angle = 0)` | `:242` | ZScript body |
| `A_JumpIfHigherOrLower` | action | `state A_JumpIfHigherOrLower(statelabel high, statelabel low, double offsethigh = 0, double offsetlow = 0, bool includeHeight = true, int ptr = AAPTR_TARGET)` | `:258` | ZScript body |

**`wadsrc/static/zscript/actors/interaction.zs`** (1 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `ApplyKickback` | virtual | `void ApplyKickback(Actor inflictor, Actor source, int damage, double angle, Name mod, int flags)` | `:4` | ZScript body |

**`wadsrc/static/zscript/actors/inventory_util.zs`** (31 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `FirstInv` | clearscope | `Inventory FirstInv()` | `:12` | ZScript body |
| `AddInventory` | virtual | `void AddInventory(Inventory item)` | `:31` | ZScript body |
| `GiveInventory` | - | `bool GiveInventory(Class<Inventory> type, int amount, bool givecheat = false)` | `:62` | ZScript body |
| `RemoveInventory` | virtual | `void RemoveInventory(Inventory item)` | `:111` | ZScript body |
| `TakeInventory` | - | `bool TakeInventory(class<Inventory> itemclass, int amount, bool fromdecorate = false, bool notakeinfinite = false)` | `:139` | ZScript body |
| `SetInventory` | - | `bool SetInventory(class<Inventory> itemclass, int amount, bool beyondMax = false)` | `:188` | ZScript body |
| `UseInventory` | virtual | `bool UseInventory(Inventory item)` | `:257` | ZScript body |
| `DropInventory` | - | `Inventory DropInventory(Inventory item, int amt = 1)` | `:290` | ZScript body |
| `ClearInventory` | virtual | `void ClearInventory()` | `:316` | ZScript body |
| `GiveAmmo` | - | `bool GiveAmmo(Class<Ammo> type, int amount)` | `:368` | ZScript body |
| `DoGiveInventory` | static | `bool DoGiveInventory(Actor receiver, bool orresult, class<Inventory> mi, int amount, int setreceiver)` | `:395` | ZScript body |
| `A_GiveInventory` | - | `bool A_GiveInventory(class<Inventory> itemtype, int amount = 0, int giveto = AAPTR_DEFAULT)` | `:451` | ZScript body |
| `A_GiveToTarget` | - | `bool A_GiveToTarget(class<Inventory> itemtype, int amount = 0, int giveto = AAPTR_DEFAULT)` | `:456` | ZScript body |
| `A_GiveToChildren` | - | `int A_GiveToChildren(class<Inventory> itemtype, int amount = 0)` | `:461` | ZScript body |
| `A_GiveToSiblings` | - | `int A_GiveToSiblings(class<Inventory> itemtype, int amount = 0)` | `:477` | ZScript body |
| `DoTakeInventory` | - | `bool DoTakeInventory(Actor receiver, bool orresult, class<Inventory> itemtype, int amount, int flags, int setreceiver = AAPTR_DEFAULT)` | `:502` | ZScript body |
| `A_TakeInventory` | - | `bool A_TakeInventory(class<Inventory> itemtype, int amount = 0, int flags = 0, int giveto = AAPTR_DEFAULT)` | `:526` | ZScript body |
| `A_TakeFromTarget` | - | `bool A_TakeFromTarget(class<Inventory> itemtype, int amount = 0, int flags = 0, int giveto = AAPTR_DEFAULT)` | `:531` | ZScript body |
| `A_TakeFromChildren` | - | `int A_TakeFromChildren(class<Inventory> itemtype, int amount = 0)` | `:536` | ZScript body |
| `A_TakeFromSiblings` | - | `int A_TakeFromSiblings(class<Inventory> itemtype, int amount = 0)` | `:552` | ZScript body |
| `A_SetInventory` | - | `bool A_SetInventory(class<Inventory> itemtype, int amount, int ptr = AAPTR_DEFAULT, bool beyondMax = false)` | `:577` | ZScript body |
| `TossItem` | - | `void TossItem()` | `:608` | ZScript body |
| `A_DropItem` | - | `Actor A_DropItem(class<Actor> item, int dropamount = -1, int chance = 256)` | `:633` | ZScript body |
| `CountInv` | clearscope, const | `int CountInv(class<Inventory> itemtype, int ptr_select = AAPTR_DEFAULT)` | `:691` | ZScript body |
| `CheckInventory` | - | `bool CheckInventory(class<Inventory> itemtype, int itemamount, int owner = AAPTR_DEFAULT)` | `:711` | ZScript body |
| `ObtainInventory` | - | `void ObtainInventory(Actor other)` | `:751` | ZScript body |
| `A_SelectWeapon` | - | `bool A_SelectWeapon(class<Weapon> whichweapon, int flags = 0)` | `:786` | ZScript body |
| `GetAmmoCapacity` | - | `int GetAmmoCapacity(class<Ammo> type)` | `:822` | ZScript body |
| `SetAmmoCapacity` | - | `void SetAmmoCapacity(class<Ammo> type, int amount)` | `:839` | ZScript body |
| `GetBasicArmorClass` | clearscope, static | `class<BasicArmor> GetBasicArmorClass()` | `:860` | ZScript body |
| `GetHexenArmorClass` | clearscope, static | `class<HexenArmor> GetHexenArmorClass()` | `:869` | ZScript body |

**`wadsrc/static/zscript/actors/mbf21.zs`** (16 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `MBF21_SpawnObject` | action | `void MBF21_SpawnObject(class<Actor> type, double angle, double xofs, double yofs, double zofs, double xvel, double yvel, double zvel)` | `:21` | ZScript body |
| `MBF21_MonsterProjectile` | - | `void MBF21_MonsterProjectile(class<Actor> type, double angle, double pitch, double spawnofs_xy, double spawnofs_z)` | `:85` | ZScript body |
| `MBF21_MonsterBulletAttack` | - | `void MBF21_MonsterBulletAttack(double hspread, double vspread, int numbullets, int damagebase, int damagemod)` | `:122` | ZScript body |
| `MBF21_MonsterMeleeAttack` | - | `void MBF21_MonsterMeleeAttack(int damagebase, int damagemod, Sound hitsound, double range)` | `:151` | ZScript body |
| `A_NoiseAlert` | - | `void A_NoiseAlert()` | `:175` | ZScript body |
| `MBF21_HealChase` | - | `void MBF21_HealChase(State healstate, Sound healsound)` | `:187` | ZScript body |
| `A_FindTracer` | - | `void A_FindTracer(double fov, int dist)` | `:199` | ZScript body |
| `A_ClearTracer` | - | `void A_ClearTracer()` | `:210` | ZScript body |
| `MBF21_JumpIfHealthBelow` | action | `void MBF21_JumpIfHealthBelow(State tstate, int health)` | `:222` | ZScript body |
| `MBF21_JumpIfTargetInSight` | - | `void MBF21_JumpIfTargetInSight(State tstate, double fov)` | `:234` | ZScript body |
| `MBF21_JumpIfTargetCloser` | - | `void MBF21_JumpIfTargetCloser(State tstate, double dist)` | `:253` | ZScript body |
| `MBF21_JumpIfTracerInSight` | - | `void MBF21_JumpIfTracerInSight(State tstate, double fov)` | `:268` | ZScript body |
| `MBF21_JumpIfTracerCloser` | - | `void MBF21_JumpIfTracerCloser(State tstate, double dist)` | `:287` | ZScript body |
| `MBF21_JumpIfFlagsSet` | deprecated 2.3, native | `void MBF21_JumpIfFlagsSet(State tstate, int flags, int flags2)` | `:296` | `d_dehacked.cpp:4230` |
| `MBF21_AddFlags` | deprecated 2.3, native | `void MBF21_AddFlags(int flags, int flags2)` | `:297` | `d_dehacked.cpp:4258` |
| `MBF21_RemoveFlags` | deprecated 2.3, native | `void MBF21_RemoveFlags(int flags, int flags2)` | `:298` | `d_dehacked.cpp:4284` |

**`wadsrc/static/zscript/actors/morph.zs`** (17 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `SetMorphStyle` | - | `void SetMorphStyle(EMorphFlags flags)` | `:44` | ZScript body |
| `GetMorphStyle` | clearscope, const | `EMorphFlags GetMorphStyle()` | `:52` | ZScript body |
| `SetMorphExitFlash` | - | `void SetMorphExitFlash(class<Actor> flash)` | `:57` | ZScript body |
| `GetMorphExitFlash` | clearscope, const | `class<Actor> GetMorphExitFlash()` | `:65` | ZScript body |
| `SetMorphTics` | - | `void SetMorphTics(int dur)` | `:70` | ZScript body |
| `GetMorphTics` | clearscope, const | `int GetMorphTics()` | `:78` | ZScript body |
| `MorphedDeath` | virtual | `Actor, int, int MorphedDeath()` | `:92` | ZScript body |
| `PreMorph` | virtual | `void PreMorph(Actor mo, bool current)` | `:103` | ZScript body |
| `PostMorph` | virtual | `void PostMorph(Actor mo, bool current)` | `:104` | ZScript body |
| `PreUnmorph` | virtual | `void PreUnmorph(Actor mo, bool current)` | `:105` | ZScript body |
| `PostUnmorph` | virtual | `void PostUnmorph(Actor mo, bool current)` | `:106` | ZScript body |
| `Morph` | virtual | `bool Morph(Actor activator, class<PlayerPawn> playerClass, class<Actor> monsterClass, int duration = 0, EMorphFlags style = 0, class<Actor> morphFlash = "TeleportFog", class<Actor> unmorphFlash = "TeleportFog")` | `:114` | ZScript body |
| `A_Morph` | - | `bool A_Morph(class<Actor> type, int duration = 0, EMorphFlags style = 0, class<Actor> morphFlash = "TeleportFog", class<Actor> unmorphFlash = "TeleportFog")` | `:128` | ZScript body |
| `Unmorph` | virtual | `bool Unmorph(Actor activator, EMorphFlags flags = 0, bool force = false)` | `:139` | ZScript body |
| `CheckUnmorph` | virtual | `bool CheckUnmorph()` | `:147` | ZScript body |
| `MorphMonster` | virtual | `bool MorphMonster(class<Actor> spawnType, int duration, EMorphFlags style, class<Actor> enterFlash = "TeleportFog", class<Actor> exitFlash = "TeleportFog")` | `:160` | ZScript body |
| `UndoMonsterMorph` | virtual | `bool UndoMonsterMorph(bool force = false)` | `:262` | ZScript body |

**`wadsrc/static/zscript/compatibility.zs`** (6 functions)

| Function | Qualifiers | Signature | Line | Native implementation |
|---|---|---|---|---|
| `CheckClass` | deprecated 3.7 | `bool CheckClass(class<Actor> checkclass, int ptr_select = AAPTR_DEFAULT, bool match_superclass = false)` | `:30` | ZScript body |
| `GetDistance` | deprecated 3.7, const | `double GetDistance(bool checkz, int ptr = AAPTR_TARGET)` | `:55` | ZScript body |
| `GetAngle` | deprecated 3.7 | `double GetAngle(int flags, int ptr = AAPTR_TARGET)` | `:84` | ZScript body |
| `GetSpriteAngle` | deprecated 3.7 | `double GetSpriteAngle(int ptr = AAPTR_DEFAULT)` | `:110` | ZScript body |
| `GetSpriteRotation` | deprecated 3.7 | `double GetSpriteRotation(int ptr = AAPTR_DEFAULT)` | `:125` | ZScript body |
| `A_CustomMissile` | deprecated 2.3 | `void A_CustomMissile(class<Actor> missiletype, double spawnheight = 32, double spawnofs_xy = 0, double angle = 0, int flags = 0, double pitch = 0, int ptr = AAPTR_TARGET)` | `:131` | ZScript body |

**Game-specific files** (36 files, 91 functions). These are the stock monsters'
and weapons' own action functions (`A_VileAttack`, `A_BrainSpit`, ...). They are callable from any actor,
which is why they sit on `Actor`. Names and lines only:

| File | `extend class Actor` at | Functions added |
|---|---|---|
| `wadsrc/static/zscript/actors/doom/arachnotron.zs` | `:100` | `A_BspiAttack` `:102`, `A_BabyMetal` `:111` |
| `wadsrc/static/zscript/actors/doom/archvile.zs` | `:101` | `A_VileStart` `:104`, `A_VileTarget` `:113`, `A_VileAttack` `:130`, `A_StartFire` `:156`, `A_Fire` `:166`, `A_FireCrackle` `:177` |
| `wadsrc/static/zscript/actors/doom/bossbrain.zs` | `:142` | `A_BrainAwake` `:145`, `A_BrainPain` `:150`, `BrainishExplosion` `:155`, `A_BrainScream` `:171`, `A_BrainExplode` `:181`, `A_BrainDie` `:188`, `A_BrainSpit` `:221`, `SpawnFly` `:281`, `A_SpawnFly` `:414`, `A_SpawnSound` `:429` |
| `wadsrc/static/zscript/actors/doom/bruiser.zs` | `:151` | `A_BruisAttack` `:153` |
| `wadsrc/static/zscript/actors/doom/cacodemon.zs` | `:99` | `A_HeadAttack` `:101` |
| `wadsrc/static/zscript/actors/doom/cyberdemon.zs` | `:75` | `A_CyberAttack` `:77`, `A_Hoof` `:86` |
| `wadsrc/static/zscript/actors/doom/demon.zs` | `:86` | `A_SargAttack` `:88` |
| `wadsrc/static/zscript/actors/doom/doomimp.zs` | `:104` | `A_TroopAttack` `:106` |
| `wadsrc/static/zscript/actors/doom/doommisc.zs` | `:37` | `A_BarrelDestroy` `:39` |
| `wadsrc/static/zscript/actors/doom/fatso.zs` | `:105` | `A_FatRaise` `:109`, `A_FatAttack1` `:121`, `A_FatAttack2` `:138`, `A_FatAttack3` `:155`, `A_Mushroom` `:180` |
| `wadsrc/static/zscript/actors/doom/keen.zs` | `:53` | `A_KeenDie` `:62` |
| `wadsrc/static/zscript/actors/doom/lostsoul.zs` | `:92` | `A_SkullAttack` `:96`, `A_BetaSkullAttack` `:109` |
| `wadsrc/static/zscript/actors/doom/painelemental.zs` | `:63` | `A_PainShootSkull` `:69`, `A_PainAttack` `:198`, `A_DualPainAttack` `:207`, `A_PainDie` `:217` |
| `wadsrc/static/zscript/actors/doom/possessed.zs` | `:265` | `A_PosAttack` `:267`, `A_SPosAttackInternal` `:282`, `A_SPosAttackUseAtkSound` `:299`, `A_SPosAttack` `:309`, `A_CPosAttackInternal` `:318`, `A_CPosAttack` `:332`, `A_CPosAttackDehacked` `:337`, `A_CPosRefire` `:343` |
| `wadsrc/static/zscript/actors/doom/revenant.zs` | `:133` | `A_SkelMissile` `:135`, `A_SkelWhoosh` `:149`, `A_SkelFist` `:156`, `A_Tracer2` `:171`, `A_Tracer` `:223` |
| `wadsrc/static/zscript/actors/doom/scriptedmarine.zs` | `:645` | `A_M_Saw` `:653` |
| `wadsrc/static/zscript/actors/doom/spidermaster.zs` | `:72` | `A_SpidRefire` `:74`, `A_Metal` `:94` |
| `wadsrc/static/zscript/actors/doom/weaponbfg.zs` | `:193` | `A_BFGSpray` `:199` |
| `wadsrc/static/zscript/actors/doom/weaponfist.zs` | `:47` | `A_Punch` `:49` |
| `wadsrc/static/zscript/actors/heretic/chicken.zs` | `:334` | `A_Feathers` `:344` |
| `wadsrc/static/zscript/actors/hexen/baseweapons.zs` | `:31` | `AdjustPlayerAngle` `:41`, `A_DropWeaponPieces` `:73` |
| `wadsrc/static/zscript/actors/hexen/bishop.zs` | `:230` | `A_BishopMissileWeave` `:238` |
| `wadsrc/static/zscript/actors/hexen/blastradius.zs` | `:32` | `BlastActor` `:46`, `A_Blast` `:104` |
| `wadsrc/static/zscript/actors/hexen/centaur.zs` | `:84` | `A_CentaurDefend` `:86` |
| `wadsrc/static/zscript/actors/hexen/clericstaff.zs` | `:232` | `A_CStaffMissileSlither` `:241` |
| `wadsrc/static/zscript/actors/hexen/iceguy.zs` | `:115` | `A_IceGuyDie` `:123` |
| `wadsrc/static/zscript/actors/hexen/pig.zs` | `:225` | `A_PigPain` `:233` |
| `wadsrc/static/zscript/actors/hexen/serpent.zs` | `:293` | `CheckMeleeRange2` `:304` |
| `wadsrc/static/zscript/actors/player/player.zs` | `:2867` | `A_SkullPop` `:2876` |
| `wadsrc/static/zscript/actors/raven/minotaur.zs` | `:769` | `FaceMovementDirection` `:785` |
| `wadsrc/static/zscript/actors/shared/ice.zs` | `:75` | `A_FreezeDeath` `:84`, `A_FreezeDeathChunks` `:121`, `A_GenericFreezeDeath` `:189` |
| `wadsrc/static/zscript/actors/strife/klaxon.zs` | `:74` | `A_TurretLook` `:76`, `A_KlaxonBlare` `:100` |
| `wadsrc/static/zscript/actors/strife/reaver.zs` | `:67` | `A_ReaverRanged` `:71` |
| `wadsrc/static/zscript/actors/strife/sentinel.zs` | `:134` | `A_SentinelBob` `:137`, `A_SentinelRefire` `:164` |
| `wadsrc/static/zscript/actors/strife/strifefunctions.zs` | `:3` | `A_FLoopActiveSound` `:8`, `A_LoopActiveSound` `:16`, `A_Countdown` `:27`, `A_ClearSoundTarget` `:42`, `A_TossGib` `:57`, `A_ShootGun` `:80`, `A_SetShadow` `:95`, `A_ClearShadow` `:101`, `A_GetHurt` `:113`, `A_DropFire` `:133`, `A_RemoveForceField` `:149`, `A_AlertMonsters` `:161`, `A_RocketInFlight` `:189` |
| `wadsrc/static/zscript/actors/strife/thingstoblowup.zs` | `:1` | `A_Bang4Cloud` `:4`, `A_GiveQuestItem` `:11` |

### 6.4 DECORATE-only and deprecated functions

- **Deprecated in `actor.zs`** (15). They still work; ZScript at a version at or above the stated
  one gets a compile warning. Most are DECORATE leftovers whose job is a plain assignment in ZScript.

| Function | Deprecated since | `actor.zs` |
|---|---|---|
| `FindUniqueTid` | 3.8 | `:704` |
| `A_FaceConsolePlayer` | 2.3 | `:1049` |
| `A_BulletAttack` | 2.3 | `:1196` |
| `A_PlaySound` | 4.3 | `:1198` |
| `A_PlayWeaponSound` | 2.3 | `:1203` |
| `A_PlaySoundEx` | 2.3 | `:1207` |
| `A_StopSoundEx` | 2.3 | `:1208` |
| `A_ChangeFlag` | 2.3 | `:1230` |
| `A_SetUserVar` | 2.3 | `:1279` |
| `A_SetUserArray` | 2.3 | `:1280` |
| `A_SetUserVarFloat` | 2.3 | `:1281` |
| `A_SetUserArrayFloat` | 2.3 | `:1282` |
| `__decorate_internal_int__` | 2.3 | `:1534` |
| `__decorate_internal_bool__` | 2.3 | `:1535` |
| `__decorate_internal_float__` | 2.3 | `:1536` |

- **`A_Jump*` and `A_Check*` state jumpers** live in `checks.zs` and `compatibility.zs` (tables in §6.3).
  In ZScript they are thin wrappers: each calls a `Check...` function and returns
  `ResolveState(label)` or null (for example `checks.zs:137-145`, `:228-240`). In new code call the
  `Check...` function and use `SetStateLabel` or a `return ResolveState(...)` yourself (§8.4).
- **`__decorate_internal_int__` / `_bool__` / `_float__`** (`actor.zs:1534-1536`) are private helpers the
  DECORATE compiler calls. A mod cannot call them.
- **User variables** (`A_SetUserVar` and friends) are in §14.4.
- **What DECORATE cannot do at all** is in report 14 §16. For this report's area: DECORATE has no
  `Default` block (properties sit in the actor body), cannot declare functions, and is the only place the
  `Game`, `SpawnID` and `ConversationID` properties and the editor-number suffix work (§13.4).

---

## 7. Lifecycle

### 7.1 The order, with call sites

**A. Runtime spawn** (`Actor.Spawn`, `A_SpawnItemEx`, any missile function):

| Step | What runs | Where |
|---|---|---|
| 1 | Replacement is looked up if `ALLOW_REPLACE` was passed (§13.5) | `p_mobj.cpp:4988-4991` |
| 2 | The object is created as a thinker, flagged "just spawned", and put in the **fresh** list of `STAT_DEFAULT` | `p_mobj.cpp:4995`; `g_levellocals.h:427-435`; `dthinker.cpp:83-86` |
| 3 | `ConstructActor`: `SpawnTime`, position, health, spawn state set **without** calling its action, sprite, link into sector and blockmap, floor and ceiling, water level | `p_mobj.cpp:4798-4942` |
| 4 | **`BeginPlay()`** (virtual) | `p_mobj.cpp:4943-4950`, `:5125-5134` |
| 5 | Kill, item and secret totals are counted | `p_mobj.cpp:4955-4969` |
| 6 | `Spawn` returns to the caller. The caller sets `target`, velocity, tid and so on | `p_mobj.cpp:4998-4999` |
| 7 | Later, in the thinker loop: the actor moves from the fresh list to the normal list, then **`PostBeginPlay()`** (virtual) | `dthinker.cpp:602-611`, `:751-764` |
| 8 | **`WorldThingSpawned`** event | `p_mobj.cpp:5148-5152` |
| 9 | First **`Tick()`**; the "just spawned" mark is cleared after it | `dthinker.cpp:617-622` |
| 10 | Inside that first `Tick`: the `NoDelay` action of the spawn state, if any | `p_mobj.cpp:4477`, `:4545-4570` |

Steps 7 to 10 happen in the same tic as the spawn when the spawn happened inside the thinker loop: the
loop keeps running the fresh lists until none is left (`dthinker.cpp:152-160`). A spawn made before the
loop in the same tic (from `P_PlayerThink`, `WorldTick`, `Level.Tick`, or a net event processed before
`P_Ticker`) is also in a fresh list when the loop starts (`g_levellocals.h:431`, `dthinker.cpp:83-86`), so
it gets steps 7 to 10 in that same tic, after every older thinker has ticked (`p_tick.cpp:166-173`,
`dthinker.cpp:147-160`). Only a spawn made after `RunThinkers` (for example from level specials,
`p_tick.cpp:176-179`) or while the game is paused waits for the next tic's loop. Report 15 §5.2 has the
event side.

**B. Map-placed actor.** Same as A with three differences: `ShouldSpawn()` is asked first on the class
default (`p_mobj.cpp:6133-6142`); `BeginPlay()` is delayed until the map's angle, tid, special, args and
UDMF properties have been copied in (`p_mobj.cpp:6154-6260`, with step 4 skipped at `p_mobj.cpp:4943`);
then `LevelSpawned()` randomises the first state's tics unless `SYNCHRONIZED` and applies the map spawn
flags (`p_mobj.cpp:6261-6264`, `:5027-5040`). So in a map actor's `BeginPlay`, `Args`, `TID`, `Angle` and
`SpawnFlags` are already valid; in a runtime spawn's `BeginPlay` they are still the defaults.

**C. Every later tic**: `Tick()` (§7.2).

**D. Activation.** `Activate(activator)` / `Deactivate(activator)` are virtual and are called for map
things flagged dormant (`p_mobj.cpp:5048-5051`), from `BeginPlay` when the class has `+DORMANT`
(`p_mobj.cpp:5111-5115`), and from the thing-activation line specials (report 20 §4). The base versions
act only on living monsters: they flip `DORMANT` and go to the `Active` / `Inactive` state, or set `tics`
to 1 / -1 when that state is missing (`p_mobj.cpp:5172-5190`, `:5218-5236`). A non-monster class must
override them to react.

**E. Death.** `DamageMobj` reaching zero health calls `Die` through the VM
(`p_interaction.cpp:1615`, `:825-833`). The native `Die` sets `target` to the killer, then fires
`WorldThingDied`, then kill scripts (`p_interaction.cpp:413-424`). A missile's `Die` just explodes it and
returns before the event (`p_interaction.cpp:407-411`). Death does not destroy the actor: the corpse keeps
ticking until its state sequence ends in `Stop`.

**F. Removal.** `Destroy()` (`base.zs:785`) runs, in this order (`src/common/objects/dobject.cpp:318-334`):

1. the script `OnDestroy()` override, if the class has one (`dobject.cpp:325-329`);
2. the native `AActor::OnDestroy`: destroy a left-behind pre-morph actor, fire `WorldThingDestroyed`,
   delete lights, destroy all inventory, leave the tid hash, unlink from sector and blockmap, re-home
   playing sounds (`p_mobj.cpp:5263-5308`), then leave the thinker list (`dthinker.cpp:690-699`);
3. the object is flagged destroyed (`dobject.cpp:332`). `bDestroyed` reads that flag
   (`dobject.cpp:67`, `base.zs:762`).

So inside a script `OnDestroy` the actor is still linked, still has its inventory and its tid, and
`WorldThingDestroyed` has not fired yet. Memory is freed later by the collector; a script pointer to a
destroyed actor reads as null (report 14 §15).

An actor also destroys itself when a state sequence ends: `SetState(null)` calls `Destroy`
(`p_mobj.cpp:549-554`).

**G. Save and load.** `OnLoad()` is called for every thinker after it is read back
(`dthinker.cpp:358`, `:363`, `:776-784`). `BeginPlay` does not run again. `PostBeginPlay` runs after a load
only for a thinker that was saved before its first tick, because the "just spawned" mark is saved
(`dobject.cpp:634`). `23_SAVEGAMES` §5 has the full load order.

### 7.2 What `Tick` does, in order

Read at `p_mobj.cpp:3910-4537`. An override that does not call `Super.Tick()` skips all of it.

| # | Step | Lines in `p_mobj.cpp` | Skipped when |
|---|---|---|---|
| 1 | Morph check for non-player morphed actors | `:3931-3946` | not morphed |
| 2 | `freezetics` countdown: returns | `:3948-3952` | `freezetics` is 0 |
| 3 | No state: destroy and return | `:3957-3962` | has a state |
| 4 | `NOINTERACTION` short path: freeze test, add velocity with a relink, nothing else of steps 5 to 13 | `:3964-3998` | flag clear |
| 5 | Each inventory item's `DoEffect()`, in inventory order | `:4003-4018` | a predicting player |
| 6 | Time freeze test: returns | `:4025-4039` | not frozen (`10_TIME` §2) |
| 7 | Rocket and grenade trails, `VISIBILITYPULSE`, stealth fade | `:4041-4140` | flags clear |
| 8 | Carrying by scrolling sectors | `:4151-4285` | not in a scroller sector and not a player |
| 9 | Slide down steep slopes | `:4288-4324` | not solid, or `NOGRAVITY`, or not on the floor |
| 10 | Horizontal movement `P_XYMovement` | `:4344` | never skipped; returns early when there is nothing to move (`p_mobj.cpp:2132-2151`) |
| 11 | Vertical movement, standing on other actors, bump specials, or `Crash` when resting on the floor | `:4366-4446` | |
| 12 | Portal transition test, water level update | `:4448-4450` | |
| 13 | Poison tick | `:4459-4468` | not poisoned |
| 14 | `NoDelay` handling on the first tick | `:4477-4478` | after the first tick |
| 15 | Render sector list update | `:4480` | |
| 16 | Damaging sector, 3D floor and terrain tests | `:4482-4496` | |
| 17 | State countdown: `--tics`, and at 0 `SetState(next)` with its action | `:4498-4508` | `tics` is -1 |
| 18 | Nightmare respawn test | `:4510-4536` | `tics` is not -1 and the state has no `CanRaise` |

The physics steps 8 to 12 are report 26's subject.

### 7.3 Minimal example

```
class RSBeacon : Actor
{
    int rsBorn;

    override void BeginPlay()
    {
        Super.BeginPlay();
        rsBorn = level.maptime;      // runs before Spawn() returns
    }
    override void PostBeginPlay()
    {
        Super.PostBeginPlay();       // runs on the first tick, before WorldThingSpawned
    }
    override void Tick()
    {
        Super.Tick();                // physics, state countdown
        if (bDestroyed) return;      // Super.Tick() may have removed us
    }
    override void OnDestroy()
    {
        // still linked, inventory still present
        Super.OnDestroy();
    }
}
```

**Gotchas.**

- After `Super.Tick()` the actor may be destroyed (state ended, or killed by a sector). Test `bDestroyed`
  before touching anything else.
- `BeginPlay` of a runtime spawn cannot see what the spawner sets afterwards (`target`, `master`,
  velocity). Read those in `PostBeginPlay` or later.
- A destroyed-in-`BeginPlay` actor is handled: `ConstructActor` returns early (`p_mobj.cpp:4946-4949`) and
  `Spawn` still returns the (destroyed) object, so test the result with `bDestroyed` if your class can do
  that.

---

## 8. States

### 8.1 Syntax

Grammar: `zcc-parse.lemon:619-790`. Compiler: `zcc_compile_doom.cpp:1019-1243`.

```
States [(Actor|Overlay|Weapon|Item, ...)]
{
Label:
    SPRT FRAMES duration [Bright] [Fast] [Slow] [NoDelay] [CanRaise] [Offset(x, y)] [Light("a", "b")] [Action];
    ...
    Loop; | Stop; | Wait; | Fail; | Goto Label[+n]; | Goto Super::Label[+n]; | Goto Class::Label[+n];
}
```

| Element | Rule | Source |
|---|---|---|
| Qualifier list after `States` | Sets where the states may be used: `Actor`, `Overlay`, `Weapon`, `Item`. With no list the class's `DefaultStateUsage` applies; `Actor`'s default is actor + overlay | `zcc_compile_doom.cpp:1048-1080`; `actor.zs:458` |
| Sprite | Exactly 4 characters, or a compile error | `zcc_compile_doom.cpp:1099-1102` |
| Frames | One state per character. `A` to `Z`, then `[`, `\`, `]`: 29 frames. `^` stands for `\`. `#` keeps the current frame. Anything else is "Invalid frame character string" | `src/p_states.cpp:987-1007`; `zcc_compile_doom.cpp:1164-1169` |
| Sprite `####` / `----` | `####` keeps the current sprite (the frame letter still applies). `----` keeps sprite and frame | registered as sprites 2 and 1 at `src/gamedata/info.cpp:388-394`; constants at `src/gamedata/info.h:96-98`; used at `p_mobj.cpp:576-608` |
| Duration | Integer constant, stored as a 16-bit signed value. `-1` means "stay here for ever". `random(a, b)` picks a new value each time the state is entered; the lower bound is clamped to 0..32767 and the span `b - a` to 0..65535, so a random duration can reach 98302 | `zcc_compile_doom.cpp:1108-1125`; `info.h:106-107`, `:145-152` |
| `Bright` | Full bright while in this state | `zcc_compile_doom.cpp:1126`; `p_mobj.cpp:574` |
| `Fast` | Duration halved (rounded up) when the actor counts as fast | `zcc_compile_doom.cpp:1127`; `p_mobj.cpp:511-523` |
| `Slow` | Duration doubled under the slow-monsters skill setting | `zcc_compile_doom.cpp:1128`; `p_mobj.cpp:518-521` |
| `NoDelay` | Run this state's action on the first tick. Only meaningful on the first state after `Spawn:`; elsewhere it compiles with a warning. Not copied to the later frames of the same line | `zcc_compile_doom.cpp:1130-1137`; `p_states.cpp:1012-1013` |
| `CanRaise` | The state counts as "at rest" for the nightmare-respawn test | `zcc_compile_doom.cpp:1129`; `p_mobj.cpp:4510` |
| `Offset(x, y)` | Two integer constants stored in the state. Weapon layers use them as position | `zcc_compile_doom.cpp:1138-1142`; `p_pspr.cpp:581-592` |
| `Light("name", ...)` | Attach GLDEFS lights while in this state | `zcc_compile_doom.cpp:1144-1152` |
| Action | A function name with optional arguments, or a `{ ... }` block | `zcc-parse.lemon:762-790` |

`Fail` and `Wait` are the same thing: stay in this state (`zcc_compile_doom.cpp:1206-1211`;
`p_states.cpp:942-951`, `:1058-1060`).

**Flow keywords** (resolved at `p_states.cpp:1048-1074`):

| Keyword | Next state |
|---|---|
| (none) | the following state; from the class's last state, back to its first (`p_states.cpp:1062-1064`) |
| `Loop` | the first state after the most recent label (`p_states.cpp:961-971`) |
| `Stop` | none. The actor is destroyed when the duration runs out (`p_states.cpp:1054-1056`; `p_mobj.cpp:549-554`) |
| `Wait` / `Fail` | this same state again |
| `Goto X` | label `X`, resolved when the class is finished (`p_states.cpp:747-824`) |

A flow keyword before any state is a compile error (`zcc_compile_doom.cpp:1200-1225`). `Goto` or `Stop`
placed right after a label, with no state between, retargets or removes the label itself
(`p_states.cpp:881-932`). `Goto X+n` needs a non-negative constant (`zcc_compile_doom.cpp:1187-1199`).

### 8.2 Labels and inheritance

- A class starts with a copy of its parent's label table and then adds or replaces labels
  (`zcc_compile_doom.cpp:1038-1041`; `p_states.cpp:652-667`). States themselves are never copied: an
  inherited label points into the parent's states.
- Labels may have dotted sub-labels (`Death.Fire`, `Pain.Electric`). Four old names are rewritten:
  `Burn` is `Death.Fire`, `Ice` is `Death.Ice`, `Disintegrate` is `Death.Disintegrate`, `XDeath` is
  `Death.Extreme` (`p_states.cpp:219-240`).
- **`Goto Label` is resolved against the class being compiled.** If a child replaces `See`, a parent
  state that says `Goto See` still goes to the parent's `See`, because the parent's `Goto` was resolved to
  a state pointer when the parent was compiled (`p_states.cpp:802-809`, `:1070-1072`).
- **`Goto Super::Label`** resolves in the direct parent; `Goto ClassName::Label` in any ancestor. A class
  that is not an ancestor is a fatal error (`p_states.cpp:756-790`).
- **A "virtual" jump** is one resolved at run time by name on the actor's real class. `FindState`,
  `SetStateLabel`, `ResolveState` and every `statelabel` argument (`A_Jump`, `A_JumpIf`, ...) work this
  way: the label is stored as a name list and looked up on `self.GetClass()` when used
  (`src/scripting/backend/codegen_doom.cpp:985-989`; `p_states.cpp:379-383`). So `A_Jump(256, "See")` in a
  parent state reaches the child's `See`. That is the standard trick for overridable flow.
- A `statelabel` written as `"Super::See"` or `"Class::See"` is resolved at compile time to a fixed state
  (`codegen_doom.cpp:949-983`).
- If no `Spawn` label exists after inheritance, the class gets `Actor`'s (`p_states.cpp:599-606`), which
  is an invisible `TNT1 A -1` (`actor.zs:1514-1516`).

### 8.3 `FindState`, `ResolveState`, `SetState`, `SetStateLabel`, `InStateSequence`

| Function | Declared | Native | Semantics |
|---|---|---|---|
| `state FindState(statelabel st, bool exact = false) const` | `actor.zs:837` | `p_states.cpp:394-400` | Looks the label up on the actor's class. With a dotted label and `exact` false it returns the longest prefix that exists (`Death.Fire` falls back to `Death`); with `exact` true it returns null (`p_states.cpp:273-305`) |
| `state FindStateByString(string st, bool exact = false) const` | `actor.zs:838` | `p_states.cpp:411-417` | The same, from a run-time string |
| `action state ResolveState(statelabel st)` | `actor.zs:840` | `p_states.cpp:403-408` | Like `FindState`, but looked up on the **state owner's** class (`invoker`), not `self` (`src/common/scripting/vm/vm.h:565`). Needed in weapon and item states. Callable only from action context |
| `bool SetState(state st, bool nofunction = false)` | `actor.zs:836` | `p_mobj.cpp:640-646` | Enters the state now, runs its action unless `nofunction`, and keeps going through 0-tic states. Returns false if the actor was destroyed. `SetState(null)` destroys the actor (`p_mobj.cpp:533-638`) |
| `bool SetStateLabel(statelabel st, bool nofunction = false)` | `actor.zs:839` | ZScript body | `SetState(FindState(st), nofunction)`. A missing label is null, so it **destroys the actor** |
| `static bool InStateSequence(State newstate, State basestate)` | `actor.zs:819` | `p_mobj.cpp:479-485` | True if `newstate` is reached from `basestate` by walking "next" while next is the adjacent state (`p_mobj.cpp:464-477`). It stops at any jump, so it tests "is in the run of states that starts at this label" |
| `State.InStateSequence(State base)`, `DistanceTo`, `ValidateSpriteFrame`, `GetSpriteTexture` | `doombase.zs:595-598` | `p_mobj.cpp:487-492`; `p_states.cpp:1152-1170`, `:63-91` | Methods on the `State` struct. All its fields are read-only (`doombase.zs:579-593`) |

**`SetState` requires an actor-usable state.** A state from a block that was declared for
`States(Weapon)` only makes `SetState` print "not flagged for use as an actor sprite" and destroy the
actor (`p_mobj.cpp:565-571`).

**Example: safe label jump.**

```
// in class RSDrone : Actor
void RSGoto(statelabel lbl)
{
    let st = FindState(lbl, true);
    if (st) SetState(st);            // never pass null: SetState(null) destroys the actor
}
bool RSIsHurting() { return InStateSequence(CurState, FindState("Pain")); }
```

### 8.4 Actions and anonymous functions

- A state action with no arguments that is not virtual is called directly; anything else (arguments, a
  `{ }` block, a line special name) is wrapped in a generated function named
  `Class.StateFunction.N` (`zcc_compile_doom.cpp:967-1010`, `:1154-1161`). That is the name you see in a
  VM abort trace.
- A line special may be used as a state action by name (`zcc_compile_doom.cpp:1000-1006`).
- **Jumping from an action.** If the action returns a `state`, a non-null result becomes the next state
  at once, with `tics` forced to 0 (`info.cpp:173-182`; `p_mobj.cpp:621-626`). A null result means "carry
  on". So `return ResolveState("Label");` inside a `{ }` block is a jump, and `return null;` (or falling
  off the end of a block that returns a state) is not.
- **`A_Jump(chance, label, ...)`** (`actor.zs:1211`, native `p_actionfunctions.cpp:827-838`): jumps when
  `chance >= 256` or a random byte is below it. Several labels may be given; the compiler rewrites the
  call into a random pick (`codegen_doom.cpp:408-425`).
- **Numeric offsets** (`A_Jump(128, 2)`) are a DECORATE feature. In ZScript an integer where a label is
  expected must be positive, is resolved relative to the calling state, and must stay inside the class
  that owns that state (`codegen_doom.cpp:837-871`; `p_states.cpp:326-341`, `:355-366`). Prefer labels.
- `A_SetTics(n)` (`actor.zs:1285`) changes the current state's remaining time; from a weapon state it
  changes the layer's (`p_actionfunctions.cpp:3944-3960`).

### 8.5 `action`, `self`, `invoker`, `stateinfo`

A function declared `action` gets two hidden arguments after `self`: `invoker` and `stateinfo`
(`thingdef.cpp:173-199`).

| Called from | `self` | `invoker` | `stateinfo.mStateType` | Call site |
|---|---|---|---|---|
| An actor's own state | the actor | the actor | `STATE_Actor` | `p_mobj.cpp:613-614` |
| A weapon or overlay layer | **the player pawn** | the object that owns the layer (the weapon) | `STATE_Psprite`, `mPSPIndex` = layer id | `p_pspr.cpp:597-605` |
| A `CustomInventory` use/pickup chain | the user | the item | `STATE_StateChain` | `p_actionfunctions.cpp:153` |

Rules that follow from the code:

- **Only states marked for overlay, weapon or item use get the two extra arguments.** A function or
  anonymous block compiled for plain actor states is an ordinary method: `invoker` and `stateinfo` do not
  exist in it (`thingdef.cpp:220-221`; `zcc_compile_doom.cpp:1270-1278`).
- **In weapon and item states `self` is typed `Actor`**, not the weapon class, so the weapon's own fields
  are reached through `invoker` (`thingdef.cpp:179-183`).
- **A state used in a weapon must be flagged for weapons.** A plain `States` block in a `Weapon` class is
  fine because `Weapon` sets its own default usage (`wadsrc/static/zscript/actors/inventory/weapons.zs:123`); a state from an actor-only block used as a layer
  destroys the layer with "not flagged for use in overlays or weapons" (`p_pspr.cpp:537-553`).
- **A non-action function cannot be a state action in a weapon state**: "Cannot use non-action function
  ... here" (`zcc_compile_doom.cpp:978-992`).
- **The caller's type is checked at run time.** If `self` or `invoker` is not of the class the function
  was compiled for, the VM aborts with "Invalid class ... in function call" (`info.cpp:129-160`).
- An `action` function is final and cannot be `const` or `ui` (`zcc_compile_doom.cpp:1252-1269`).
- `OverlayID()` (`actor.zs:953`) returns `stateinfo.mPSPIndex`; it is how shared layer code learns which
  layer it is on. The offhand layer id is `PSP_OFFHANDWEAPON` (§13.2, `11_HUD_MODELS`).

### 8.6 The 0-tic loop guard and other runtime limits

- **Loop guard.** `SetState` loops while the new state has 0 tics or its action returned a jump. A
  counter starts at 300000; when it runs out the engine prints "Infinite state loop in Actor", clears the
  state and destroys the actor (`p_mobj.cpp:538-548`, `:630`). Weapon layers have the same guard and
  destroy the layer (`p_pspr.cpp:517-529`). There is no time limit, so a legal but huge 0-tic chain of
  heavy actions can still stall a tic.
- **A VM abort inside a state action** adds "Called from state ..." to the trace and is rethrown
  (`info.cpp:221-241`). Report 14 §15 says what an abort does to the game.
- **Duration** is a signed 16-bit value: at most 32767 tics, about 15.6 minutes (`info.h:106`). This caps
  the written duration only. The actor's own counter is a 32-bit `int` (`actor.h:1189`), and `SetState`
  sets it before it runs the state's action (`p_mobj.cpp:573`, `:613`), so `A_SetTics(n)` in that action
  (`actor.zs:1285`; `p_actionfunctions.cpp:3958-3962`) gives the state any positive length.
- **Frames** per sprite: 29 (`p_states.cpp:999`).
- **Run-time numeric jump offset**: clamped to 0..32767 (`codegen_doom.cpp:891-895`).
- **States per class**: no limit was found; the state array is a growable array copied once
  (`p_states.cpp:1027-1037`).

---

## 9. Thinkers

### 9.1 The `Thinker` class

| Member | Line | Native | Notes |
|---|---|---|---|
| `class Thinker : Object native play` | `doombase.zs:149` | `dthinker.h:95` | everything on it is play scope |
| `enum EStatnums` | `doombase.zs:151-184` | `statnums.h:41-73` | table below |
| `native LevelLocals Level` | `doombase.zs:187` | `dthinker.h:125` | the level the thinker lives in |
| `virtual native void Tick()` | `doombase.zs:189` | `dthinker.cpp:889-898` | called once per tic if the stat number is 32 or more |
| `virtual native void PostBeginPlay()` | `doombase.zs:190` | `dthinker.cpp:740-749` | called once, just before the first `Tick` |
| `virtual void OnLoad()` | `doombase.zs:191` | called at `dthinker.cpp:776-784` | after a save is loaded |
| `native void ChangeStatNum(int stat)` | `doombase.zs:192` | `dthinker.cpp:803-825` | moves the thinker to another list; out-of-range values become 127 |
| `static clearscope int Tics2Seconds(int tics)` | `doombase.zs:194` | ZScript body | |

### 9.2 Every stat number

How built: the enum in `statnums.h` with values computed by position, matched by name against the ZScript
enum. `statnums.h` is identical to upstream.

| Name | Value | `statnums.h` | `doombase.zs` | Ticks? |
|---|---|---|---|---|
| `STAT_INFO` | 0 | `:43` | `:154` | no |
| `STAT_DECAL` | 1 | `:44` | `:155` | no |
| `STAT_AUTODECAL` | 2 | `:45` | `:156` | no |
| `STAT_CORPSEPOINTER` | 3 | `:46` | `:157` | no |
| `STAT_TRAVELLING` | 4 | `:47` | `:158` | no |
| `STAT_STATIC` | 5 | `:48` | `:159` | no |
| `STAT_FIRST_THINKING` | 32 | `:51` | `:162` | marker: first ticking list |
| `STAT_SCROLLER` | 32 | `:52` | `:163` | yes |
| `STAT_PLAYER` | 33 | `:53` | `:164` | yes |
| `STAT_BOSSTARGET` | 34 | `:54` | `:165` | yes |
| `STAT_LIGHTNING` | 35 | `:55` | `:166` | yes |
| `STAT_DECALTHINKER` | 36 | `:56` | `:167` | yes |
| `STAT_INVENTORY` | 37 | `:57` | `:168` | yes |
| `STAT_LIGHT` | 38 | `:58` | `:169` | yes |
| `STAT_LIGHTTRANSFER` | 39 | `:59` | `:170` | yes |
| `STAT_EARTHQUAKE` | 40 | `:60` | `:171` | yes |
| `STAT_MAPMARKER` | 41 | `:61` | `:172` | yes |
| `STAT_DLIGHT` | 42 | `:62` | `:173` | yes |
| `STAT_USER` | 70 | `:64` | `:175` | yes |
| `STAT_USER_MAX` | 90 | `:65` | `:176` | yes |
| `STAT_DEFAULT` | 100 | `:67` | `:178` | yes |
| `STAT_SECTOREFFECT` | 101 | `:68` | `:179` | yes |
| `STAT_ACTORMOVER` | 102 | `:69` | `:180` | yes |
| `STAT_SCRIPTS` | 103 | `:70` | `:181` | yes |
| `STAT_BOT` | 104 | `:71` | `:182` | yes |
| `STAT_VISUALTHINKER` | 105 | `:72` | **not exported** | yes |
| `MAX_STATNUM` | 127 | `dthinker.h:51` | `:183` | yes |

**Notes.**

- The ZScript enum has no `STAT_VISUALTHINKER`. Its C++ value is 105 (`statnums.h:72`); `VisualThinker`
  objects live there (`src/playsim/p_visualthinker.h:38`). A script can still pass the number 105.
- `STAT_USER` to `STAT_USER_MAX` (70 to 90) are reserved for mods: 21 lists that tick after dynamic lights'
  list and before `STAT_DEFAULT`, where ordinary actors live.
- `STAT_STATIC` (5) survives level changes: it and `STAT_TRAVELLING` are skipped when all thinkers are
  destroyed (`dthinker.cpp:281-288`), and static thinkers are not re-read on a hub transition
  (`dthinker.cpp:333`). It never ticks.
- Player pawns move themselves to `STAT_PLAYER` (33) (`wadsrc/static/zscript/actors/player/player.zs:192`;
  `src/g_level.cpp:1666` after travel). They therefore tick before every actor in `STAT_DEFAULT`.

### 9.3 What runs in which order each tic

`P_Ticker` (`p_tick.cpp:78-191`), for a running game:

| # | Step | Lines |
|---|---|---|
| 1 | Paused or menu-paused: only pending dynamic-light rebuilds run, then return. No thinker ticks | `p_tick.cpp:96-114` |
| 2 | Weapon layer bookkeeping for the new tic | `p_tick.cpp:116` |
| 3 | The global freeze toggle is applied every fourth tic | `p_tick.cpp:120-131` |
| 4 | Every actor's render interpolation is reset. This walks all actors | `p_tick.cpp:155-162` |
| 5 | Particles think | `p_tick.cpp:164` |
| 6 | `P_PlayerThink` for each player in the game: input, weapons | `p_tick.cpp:166-168` |
| 7 | `WorldTick` event | `p_tick.cpp:171` |
| 8 | Level tick | `p_tick.cpp:172` |
| 9 | **`RunThinkers`** | `p_tick.cpp:173` |
| 10 | Level specials, unless frozen | `p_tick.cpp:176-179` |
| 11 | Time counters advance | `p_tick.cpp:182-184` |
| 12 | Status bar tick | `p_tick.cpp:190` |

`RunThinkers` (`dthinker.cpp:101-172`):

1. For stat 32 up to 127, in order, tick every thinker in the normal list (`dthinker.cpp:147-150`).
2. Then, repeatedly, for stat 32 up to 127: take each thinker in the **fresh** list, move it to the
   normal list, call `PostBeginPlay`, call `Tick`. Repeat until a full pass finds none
   (`dthinker.cpp:152-160`, `:598-624`).
3. Walk all actors once more to rebuild flagged dynamic lights and run the rocket/grenade particle
   effects (`dthinker.cpp:125-142`, `:162`).
4. Tick the dynamic lights if lights are on (`dthinker.cpp:163-171`).

A thinker destroyed during the loop is skipped safely: the loop keeps a "next" pointer that removal
updates (`dthinker.cpp:601`, `:715-718`), and a thinker already flagged destroyed is not ticked
(`dthinker.cpp:617`).

### 9.4 Script-defined thinkers

```
class RSDirector : Thinker
{
    int rsWave;

    static RSDirector Get()
    {
        let it = ThinkerIterator.Create("RSDirector", STAT_USER);
        let d = RSDirector(it.Next());
        if (!d)
        {
            d = new("RSDirector");           // linked into STAT_DEFAULT
            d.ChangeStatNum(STAT_USER);      // tick before actors; findable with a one-list search
        }
        return d;
    }
    override void Tick()
    {
        // once per tic, in play scope; saved with the level
    }
}
```

- `new` on a `Thinker` subclass registers it with the current level in `STAT_DEFAULT`
  (`codegen_doom.cpp:1041-1048`; `g_levellocals.h:427-435`). A message "Using 'new' to create thinkers is
  deprecated" is printed only when the cvar `vm_warnthinkercreation` is on (default off,
  `codegen_doom.cpp:1003`, `:1033-1037`): the compiler always passes the compatibility argument as 1
  (`src/common/scripting/backend/codegen.cpp:5924`). The object is created either way.
- `new` cannot create actors or `VisualThinker`s (`codegen_doom.cpp:1023-1032`).
- A thinker is saved with the level, list by list (`dthinker.cpp:312-322`). `23_SAVEGAMES` §4 says which
  field types survive.
- A thinker dies with the level unless it is in `STAT_STATIC` (§9.2). For data that must outlive a level,
  see report 15 (`StaticEventHandler`) and `23_SAVEGAMES` §7.
- **Parking.** `ChangeStatNum` to a value below 32 stops `Tick` being called (`dthinker.cpp:147`).
  Moving a thinker that has not ticked yet to a list below 32 clears its "just spawned" mark
  (`dthinker.cpp:83-91`), and `PostBeginPlay` is only ever called from the tick loop on thinkers that
  still carry that mark (`dthinker.cpp:602-611`). So a thinker parked before its first tick never gets
  `PostBeginPlay`, not even after it is moved back. Park only thinkers that have already ticked once. `10_TIME` §2.7 and §4.3 cover parking actors, which keeps them linked and drawable.

### 9.5 Freeze behaviour

- A plain `Thinker` is **not** frozen by the time freezer. `RunThinkers` calls `Tick` on everything
  (`dthinker.cpp:617-621`); the freeze test is inside `AActor::Tick` (`p_mobj.cpp:3972`, `:4025`) and in
  `P_Ticker` for level specials (`p_tick.cpp:176`). A script thinker that should stop must test
  `level.isFrozen()` itself (`doombase.zs:510`).
- For actors: `isFrozen()` (`actor.zs:513`) is true while `freezetics` is above 0, or when the level is
  frozen and the actor lacks `NOTIMEFREEZE`, with exceptions for players (`src/playsim/actorinlines.h:174-195`).
  Inventory `DoEffect` still runs for a frozen actor, because it is called before the test
  (`p_mobj.cpp:4003-4018`, `:4025`).
- When the game is paused nothing ticks at all (step 1 above).
- Full treatment: `10_TIME` §2.

---

## 10. Iterators and searches

All iterator classes are native objects made with a static `Create` or a `Level` function. Each `Create`
allocates one garbage-collected object (`src/scripting/vmiterators.cpp:54`, `:126`, `:201`, `:259`, `:315`,
`:357`), so make one per search, not one per candidate.

| Search | Walks | Cost scales with | Includes the caller | Portal aware |
|---|---|---|---|---|
| `ThinkerIterator` | thinker lists | all thinkers in the searched stat lists | yes | not relevant |
| `ActorIterator` (tid) | one tid hash chain | actors whose tid shares the low 7 bits | yes | not relevant |
| `BlockThingsIterator` | blockmap cells | cells in the box × actors linked in them | yes | yes |
| `BlockLinesIterator` | blockmap cells | cells in the box × lines in them | — | yes |
| `Sector.thinglist` / `snext` | one sector's list | actors whose centre is in the sector | yes | no |
| `CheckProximity` / `CountProximity` | every actor | all actors in the level | no | no |
| `RoughMonsterSearch` | blockmap rings | (2n+1)² cells for distance n | no | no |
| `LookForEnemiesEx` | blockmap cells | as `BlockThingsIterator` + one visibility test per candidate | — | yes |
| `A_RadiusGive` | blockmap cells, or every actor with `RGF_MISSILES` | see §10.8 | only with `RGF_GIVESELF` | yes |
| `RadiusAttack` / `A_Explode` | blockmap cells | as `BlockThingsIterator` | only with the hurt-source flag | yes |

### 10.1 `ThinkerIterator` — EXISTS, cost M to L

Declared `doombase.zs:201-206`; native `vmiterators.cpp:39-87`, engine class `dthinker.cpp:936-1046`.

```
native static ThinkerIterator Create(class<Object> type = "Actor", int statnum = Thinker.MAX_STATNUM+1);
native Thinker Next(bool exact = false);
native void Reinit();
```

- **Which lists.** A `statnum` from 0 to 127 searches that one list. Any other value, including the
  default 128, searches lists **32 to 127 only** (`dthinker.cpp:936-947`, `:1034-1044`). Thinkers parked
  below 32 are found only by naming their list.
- **Order.** Stat number ascending; inside a list, the normal list in creation order, then that list's
  fresh (not yet ticked) thinkers (`dthinker.cpp:1010-1033`). So actors spawned this tic are returned.
- **Type test.** Every thinker in the searched lists is visited and tested with `IsKindOf`, or exact
  class with `exact` true (`dthinker.cpp:1012-1023`). There is no per-class index. Asking for
  `"RSRareThing"` costs the same walk as asking for `"Actor"`.
- **Includes the caller**, dead bodies, items lying in the world **and items inside inventories** (an
  owned item is still a thinker; nothing in `Next` filters it). Test `Owner` on inventory classes.
- **Destroy while iterating.** `Next` reads the next pointer before returning the current thinker, and a
  removed thinker's links are cleared, so destroying the **returned** thinker is safe. Destroying the one
  the iterator is about to return ends the walk of that list early (`dthinker.cpp:1014-1026`).
- **Cost.** One pointer chase and one class test per thinker in the searched lists, plus one VM call per
  result. With 600 actors, one full search per tic is 600 tests; one search per actor per tic is 360000.
  **Never call it from every actor's `Tick`.** Cache the result, or keep your own list.
- **Cheap variant.** Put your own thinkers or actors in a `STAT_USER` list and search only that
  (`ThinkerIterator.Create("RSDirector", STAT_USER)`); the walk is then just your objects (§9.4).

```
// every live monster, once per second, from one place
let it = ThinkerIterator.Create("Actor");
Actor mo;
while (mo = Actor(it.Next()))
{
    if (!mo.bIsMonster || mo.health <= 0) continue;
    // ...
}
```

### 10.2 `ActorIterator` (tid) — EXISTS, cost S

Declared `doombase.zs:208-216`; created with `Level.CreateActorIterator(int tid, class<Actor> type = "Actor")`
(`doombase.zs:542`, native `vmiterators.cpp:355-366`). `ActorIterator.Create` is a deprecated wrapper
(`doombase.zs:210-213`).

- Walks one hash chain: bucket `tid & 127`, skipping actors with another tid (`actor.h:1682-1695`), then
  filters by class with `IsKindOf` (`actor.h:1715-1724`).
- **tid 0 returns nothing** (`actor.h:1684-1685`).
- **Order: most recently given the tid first** (`p_mobj.cpp:3174-3176`).
- Includes the caller and dead actors: a corpse keeps its tid until something clears it
  (`p_mobj.cpp:3230-3242` treats dead holders as "used").
- A destroyed actor has left the hash (`p_mobj.cpp:5292`).
- Cost: the length of one chain. With all tids spread over 128 buckets this is the cheapest way to hold a
  named group. Many actors sharing tids that differ only above bit 7 (1, 129, 257, ...) share a chain.

```
let it = Level.CreateActorIterator(4200, "RSTurret");
RSTurret t;
while (t = RSTurret(it.Next())) t.RSWake();
```

`Level.FindUniqueTid(start, limit)` (`doombase.zs:504`; `p_mobj.cpp:3255-3301`) returns an unused tid. With
`start` 0 it tries random positive tids in runs of five; it uses its own random stream, which is a sync
matter (`22_NETPLAY_SYNC` §5).

### 10.3 `BlockThingsIterator` — EXISTS, cost S to M

Declared `doombase.zs:218-227`; native `vmiterators.cpp:171-241`, fields `vmiterators.cpp:395-397`; engine
`p_maputl.cpp:891-1158`.

```
native Actor thing;  native Vector3 position;  native int portalflags;
native static BlockThingsIterator Create(Actor origin, double checkradius = -1, bool ignorerestricted = false);
native static BlockThingsIterator CreateFromPos(double checkx, double checky, double checkz, double checkh,
                                                double checkradius, bool ignorerestricted);
native bool Next();
```

**Exact semantics** (source reading):

- **The "radius" is a box of blockmap cells.** The search box is the square `centre ± checkradius`
  (`p_maputl.cpp:1142`), turned into a range of 128-unit cells (`p_maputl.cpp:913-921`). `Next` returns
  **every actor linked into any of those cells** (`p_maputl.cpp:976-1053`). There is **no distance test,
  no height test and no sight test**. An actor up to a full cell outside your radius can come back. Do
  your own `Distance2D` / `Distance3D` test on each result.
- `checkradius` -1 uses the origin's own radius (`p_maputl.cpp:1070`).
- An actor is linked into every cell its own box touches (§2), so large actors are found from far away.
  Each actor is returned once per iterator, through a small hash (`p_maputl.cpp:990-1042`).
- **`NOBLOCKMAP` actors are never returned**: they are not in the cells (`p_maputl.cpp:508`). That
  excludes most puffs, many projectiles' trails and anything with `NOINTERACTION`.
- **Includes the origin actor** if it is in the blockmap. Skip `thing == self` yourself.
- **Order:** cells row by row from the bottom-left (`p_maputl.cpp:1046-1051`); inside a cell, most
  recently linked first (`p_maputl.cpp:538-547`). Since every move relinks, this is not a stable order.
- **`ignorerestricted` does nothing.** Both constructors take it and neither uses it
  (`p_maputl.cpp:1065-1086`).
- **Portals.** The constructor collects the portal groups that the box reaches
  (`p_maputl.cpp:1069`, `:1083`) and `Next` moves on to each in turn (`p_maputl.cpp:1104-1128`). For each
  result `position` is the search centre translated into the found actor's portal group
  (`p_maputl.cpp:1100`), so measure with `(it.thing.pos.xy - it.position.xy)` rather than against your own
  position. `portalflags` says whether the group was reached through a ceiling or floor portal
  (`p_maputl.cpp:1114-1126`). `position.z` holds the radius, not a height (`p_maputl.cpp:1070`, `:1084`).
- `CreateFromPos` takes a height `checkh` only to decide which stacked portal groups to include
  (`p_maputl.cpp:1083`).
- **Cost.** Cells visited = (⌊2r/128⌋ + 1)² at least. Radius 64 is 1 to 4 cells, radius 256 is 16 to 25,
  radius 1024 is about 289. Per cell, one step per linked actor. In a crowd the per-cell lists are long;
  the hash lookup adds a small constant per actor that spans cells.

```
// actors really within r of self, any class
let it = BlockThingsIterator.Create(self, r);
while (it.Next())
{
    Actor mo = it.thing;
    if (mo == self) continue;
    Vector2 d = mo.pos.xy - it.position.xy;        // portal-safe
    if (d.Length() > r + mo.radius) continue;      // the test the iterator does not do
    // ...
}
```

### 10.4 `BlockLinesIterator` — EXISTS, cost S to M

Declared `doombase.zs:229-238`; native `vmiterators.cpp:95-163`, fields `vmiterators.cpp:391-393`; engine
`p_maputl.cpp:590-883`.

```
native Line CurLine;  native Vector3 position;  native int portalflags;
native static BlockLinesIterator Create(Actor origin, double checkradius = -1);
native static BlockLinesIterator CreateFromPos(Vector3 pos, double checkh, double checkradius, Sector sec = null);
native bool Next();
```

- Same box-of-cells rule as §10.3: every line listed in a touched cell is returned, with no distance or
  side test (`p_maputl.cpp:649-710`). Polyobject lines in those cells come first (`p_maputl.cpp:653-686`).
- Each line is returned once, using the engine-wide `validcount` stamp (`p_maputl.cpp:695-699`).
  **Starting another line search before this one is finished can make this one return lines again**:
  a new line iterator bumps `validcount` (`p_maputl.cpp:603`), and so do `CheckSight`
  (`src/playsim/p_sight.cpp:910`) and the blockmap ring search (`p_maputl.cpp:1727`). This is by code
  reading; collect the lines into an array first if you need to call those inside the loop.
- Portals: it also walks up and down through floor and ceiling portals above the start sector
  (`p_maputl.cpp:795-848`). `position.xy` is the search centre in the current group
  (`p_maputl.cpp:800-803`).
- `01_MELEE` §3 and `05_GRAPPLE_ROPES` §3 use it for wall finding.

### 10.5 Sector thing lists — EXISTS, cost S

`Sector.thinglist` (`wadsrc/static/zscript/mapdata.zs:368`) is the head; `Actor.snext`
(`actor.zs:95`, read-only) is the next link.

```
for (Actor mo = CurSector.thinglist; mo; mo = mo.snext) { /* ... */ }
```

- Contains every actor whose **centre** is in the sector and that lacks `NOSECTOR`
  (`p_maputl.cpp:456-483`). An actor overlapping the sector from next door is not in it.
- Order: most recently linked first (`p_maputl.cpp:478-483`).
- Includes the caller. Not portal aware.
- **Do not move or destroy actors while walking**: a relink rewrites `snext` (`p_maputl.cpp:296-304`).
  Read `mo.snext` into a local before acting on `mo`, or collect first.
- `thinglist` is not declared read-only in script. Assigning to it would corrupt the list; never do so.
- Cost: the number of actors in that one sector. For "what is in this room" it beats every other search.

### 10.6 `CheckProximity` and `CountProximity` — EXISTS, cost M to L

`bool CheckProximity(class<Actor> classname, double distance, int count = 1, int flags = 0, int ptr = AAPTR_DEFAULT)`
(`checks.zs:210`, native `p_actionfunctions.cpp:4720-4730`); `int CountProximity(...)` (`actor.zs:951`,
native `p_actionfunctions.cpp:487`); the DECORATE jumper `A_CheckProximity` (`checks.zs:228-240`). All
three call `P_Thing_CheckProximity` (`src/playsim/p_things.cpp:577`).

- **It scans every actor in the level** with a thinker iterator (`p_things.cpp:591-596`), whatever the
  distance. The blockmap is not used.
- The reference actor is skipped (`p_things.cpp:598-599`), as are owned inventory items
  (`p_things.cpp:615-620`) and pre-morph bodies (`p_things.cpp:602-603`).
- Class match is exact unless `CPXF_ANCESTOR` (`p_things.cpp:606-613`).
- **Distance is a cylinder-like test**: 2D distance below `distance`, and vertical gap below `distance`
  measured from feet to the other's top, unless `CPXF_NOZ` (`p_things.cpp:625-628`).
- The non-counting form stops as soon as more than `count` matches are found, unless a "set pointer" flag
  is combined with closest/farthest (`p_things.cpp:664-672`).
- Flags (how built: enum `EProximityFlags` in `constants.zs`):

| Name | Value | Line | Note |
|---|---|---|---|
| `CPXF_ANCESTOR` | `1` | `:684` | match subclasses too (`p_things.cpp:606-613`) |
| `CPXF_LESSOREQUAL` | `1 << 1` | `:685` |  |
| `CPXF_NOZ` | `1 << 2` | `:686` | 2D distance only (`p_things.cpp:625-628`) |
| `CPXF_COUNTDEAD` | `1 << 3` | `:687` | `p_things.cpp:633-637` |
| `CPXF_DEADONLY` | `1 << 4` | `:688` | `p_things.cpp:638-642` |
| `CPXF_EXACT` | `1 << 5` | `:689` |  |
| `CPXF_SETTARGET` | `1 << 6` | `:690` |  |
| `CPXF_SETMASTER` | `1 << 7` | `:691` |  |
| `CPXF_SETTRACER` | `1 << 8` | `:692` |  |
| `CPXF_FARTHEST` | `1 << 9` | `:693` |  |
| `CPXF_CLOSEST` | `1 << 10` | `:694` |  |
| `CPXF_SETONPTR` | `1 << 11` | `:695` |  |
| `CPXF_CHECKSIGHT` | `1 << 12` | `:696` | adds one sight check per candidate in range (`p_things.cpp:630-631`) |

Prefer `BlockThingsIterator` plus your own class and distance test when the radius is small.

### 10.7 Monster target searches

| Function | Declared | Native | What it walks |
|---|---|---|---|
| `bool LookForPlayers(bool allaround, LookExParams params = null)` | `actor.zs:870` | `vmthunks_actors.cpp:1612`; `src/playsim/p_enemy.cpp:1779` | at most the 8 player slots, starting after the last one looked at (`p_enemy.cpp:1857-1880`). First delegates to `LookForTid` if the actor hates a tid, or to `LookForEnemies` if friendly (`p_enemy.cpp:1786-1799`) |
| `bool LookForEnemies(bool allaround, LookExParams params = null)` | `actor.zs:869` | `vmthunks_actors.cpp:1604`; `p_enemy.cpp:1726` | blockmap rings out to `FriendlySeeBlocks` cells (`p_enemy.cpp:1730`), default 10 (`actor.zs:474`). Sets `target` on success |
| `int LookForEnemiesEx(out Array<Actor> targets, double range = -1, bool noPlayers = true, bool allaround = false, LookExParams params = null)` | `actor.zs:871` | `p_enemy.cpp:1438-1465` | a block-things search of `range` (default `FriendlySeeBlocks` × 128); pushes every valid enemy. Does not change `target` |
| `bool LookForTid(bool allaround, LookExParams params = null)` | `actor.zs:868` | `vmthunks_actors.cpp:1596`; `p_enemy.cpp:1591` | own blockmap cell first, then 7 to 38 entries of the hated tid's chain per call (`p_enemy.cpp:1597`, `:1618-1620`) |
| `bool LookForMonsters()` | `actor.zs:867` | `vmthunks_actors.cpp:1590`; `p_enemy.cpp:1476` | **every actor in the level** (`p_enemy.cpp:1480-1487`), after one sight test against player 0 |
| `Actor RoughMonsterSearch(int distance, bool onlyseekable = false, bool frontonly = false, double fov = 0)` | `actor.zs:774` | `vmthunks_actors.cpp:1498`; `p_maputl.cpp:1848-1862` | blockmap rings; `distance` is in **cells**, not units (`p_maputl.cpp:1705-1706`, `:1736`). Returns the first actor the caller may attack, skipping itself (`p_maputl.cpp:1821-1843`). Not sorted by distance inside a ring |
| `bool IsVisible(Actor other, bool allaround, LookExParams params = null)` | `actor.zs:807` | `vmthunks_actors.cpp:1581`; `p_enemy.cpp:1264` | one pair: range, field of view, then sight |

`LookExParams` is at `doombase.zs:898`. `ELookFlags` (`constants.zs:152-160`):

| Name | Value | Line | Note |
|---|---|---|---|
| `LOF_NOSIGHTCHECK` | `1` | `:154` |  |
| `LOF_NOSOUNDCHECK` | `2` | `:155` |  |
| `LOF_DONTCHASEGOAL` | `4` | `:156` |  |
| `LOF_NOSEESOUND` | `8` | `:157` |  |
| `LOF_FULLVOLSEESOUND` | `16` | `:158` |  |
| `LOF_NOJUMP` | `32` | `:159` |  |

### 10.8 Radius sweeps

- **`RadiusAttack(Actor bombsource, int bombdamage, double bombdistance, Name bombmod, int flags, double fulldamagedistance, name species)`**
  (`actor.zs:1263`, native `vmthunks_actors.cpp:1392`, engine `p_map.cpp:6505`). Candidates come from a
  block-things search of `bombdistance`, in all stacked portal groups (`p_map.cpp:6512-6513`). Each must
  be shootable or `VULNERABLE` (`p_map.cpp:6530-6531`); the source and the spot are skipped unless the
  hurt-source flag is set (`p_map.cpp:6539-6542`). The damage fall-off and the sight test per victim are
  after that (`p_map.cpp:6573` on). `A_Explode` (`attacks.zs:702`) is the usual front end. Flag enums:
  `RadiusDamageFlags` (`constants.zs:1285`) and `EExplodeFlags` (`constants.zs:264`).
- **`A_RadiusGive(class<Inventory> itemtype, double distance, int flags, ...)`** (`actor.zs:1257`;
  native `p_actionfunctions.cpp:3891-3936`). With `RGF_MISSILES` it scans every actor
  (`p_actionfunctions.cpp:3915-3922`); otherwise a block-things search of `distance`
  (`p_actionfunctions.cpp:3925-3933`). Each candidate is then tested against a **sphere** around the
  caller, or a **cube** with `RGF_CUBE`, measured to the candidate's middle height
  (`p_actionfunctions.cpp:3843-3862`), then a sight check unless `RGF_NOSIGHT`
  (`p_actionfunctions.cpp:3864`). Every accepted candidate costs one item spawn and one pickup attempt
  (`p_actionfunctions.cpp:3866-3885`). Flags (enum `ERadiusGiveFlags`):

| Name | Value | Line | Note |
|---|---|---|---|
| `RGF_GIVESELF` | `1` | `:360` | `p_actionfunctions.cpp:3762-3767` |
| `RGF_PLAYERS` | `1 << 1` | `:361` |  |
| `RGF_MONSTERS` | `1 << 2` | `:362` |  |
| `RGF_OBJECTS` | `1 << 3` | `:363` |  |
| `RGF_VOODOO` | `1 << 4` | `:364` |  |
| `RGF_CORPSES` | `1 << 5` | `:365` |  |
| `RGF_NOTARGET` | `1 << 6` | `:366` |  |
| `RGF_NOTRACER` | `1 << 7` | `:367` |  |
| `RGF_NOMASTER` | `1 << 8` | `:368` |  |
| `RGF_CUBE` | `1 << 9` | `:369` | cube test instead of sphere (`p_actionfunctions.cpp:3845-3862`) |
| `RGF_NOSIGHT` | `1 << 10` | `:370` | skip the sight check (`p_actionfunctions.cpp:3864`) |
| `RGF_MISSILES` | `1 << 11` | `:371` | switches the search to a full thinker scan (`p_actionfunctions.cpp:3915-3922`) |
| `RGF_INCLUSIVE` | `1 << 12` | `:372` |  |
| `RGF_ITEMS` | `1 << 13` | `:373` |  |
| `RGF_KILLED` | `1 << 14` | `:374` |  |
| `RGF_EXFILTER` | `1 << 15` | `:375` |  |
| `RGF_EXSPECIES` | `1 << 16` | `:376` |  |
| `RGF_EITHER` | `1 << 17` | `:377` |  |

- **`CheckBlock(int flags, int ptr, double xofs, double yofs, double zofs, double angle)`**
  (`checks.zs:211`, native `p_actionfunctions.cpp:4753`). Moves the pointed actor to the offset, runs a
  location test, and moves it back (`p_actionfunctions.cpp:4811-4813`), or uses `CheckMove` with
  `CBF_DROPOFF` (`p_actionfunctions.cpp:4795-4808`). The blocking actor can be stored in a pointer
  (`p_actionfunctions.cpp:4821-4829`). Flags (enum `ECheckBlockFlags`):

| Name | Value | Line | Note |
|---|---|---|---|
| `CBF_NOLINES` | `1 << 0` | `:703` |  |
| `CBF_SETTARGET` | `1 << 1` | `:704` |  |
| `CBF_SETMASTER` | `1 << 2` | `:705` |  |
| `CBF_SETTRACER` | `1 << 3` | `:706` |  |
| `CBF_SETONPTR` | `1 << 4` | `:707` |  |
| `CBF_DROPOFF` | `1 << 5` | `:708` |  |
| `CBF_NOACTORS` | `1 << 6` | `:709` |  |
| `CBF_ABSOLUTEPOS` | `1 << 7` | `:710` |  |
| `CBF_ABSOLUTEANGLE` | `1 << 8` | `:711` |  |

---

## 11. Tracing

`00_CAPABILITIES` §3.1 introduces `LineTrace` and `FLineTraceData`; `01_MELEE` §3.4 compares the hit-test
options for a mechanic. This section is the full surface.

**Shared engine.** `LineTrace`, `LineAttack`, `LineTracer.Trace`, `CheckLOF` and rail attacks all end in
one function, `Trace` (`p_map.cpp:5269`, `:4919`; `src/playsim/p_trace.cpp:1095`;
`p_actionfunctions.cpp:2426`). It walks the blockmap cells along the ray, collecting line and thing
intercepts (`p_maputl.cpp:1181`, `:1221`, `:1424`). **A trace has no thickness**, and an actor is hit as an
axis-aligned box (`p_trace.cpp:679-712`; `00_CAPABILITIES` §3.2). Actors with `NOBLOCKMAP` cannot be hit.

### 11.1 `LineTrace` — EXISTS, cost S

```
native bool LineTrace(double angle, double distance, double pitch, int flags = 0, double offsetz = 0.,
                      double offsetforward = 0., double offsetside = 0., out FLineTraceData data = null);
```

Declared `actor.zs:805`; native `vmthunks_actors.cpp:1277-1289`; engine `p_map.cpp:5165-5312`. No side
effects: no damage, no line activation, no sound.

- **Start point** (first match wins, `p_map.cpp:5207-5247`): `TRF_ABSPOSITION`: the three offsets are
  world x, y, z. `TRF_ABSOFFSET`: offsets on world axes from the caller. Both offsets zero: the base
  point. Otherwise: offsets rotated by `angle` from the caller.
- **Base point.** The caller's position at height `Z - FloorClip + offsetz` (`p_map.cpp:5182-5183`,
  `:5204`). **`offsetz` 0 starts at the feet**, not the eyes. For an eye-level trace pass the height
  yourself (for a player, `player.viewz - pos.z`; `wadsrc/static/zscript/actors/player/player.zs:3053`).
- **Direction** from `angle` and `pitch` (`p_map.cpp:5179-5180`); positive pitch looks down.
- **What stops it.** Shootable actors by default (`p_map.cpp:5249`); one-sided lines, floors, ceilings and
  3D floors; two-sided lines flagged block-everything or block-hitscan (`p_map.cpp:5251`). The caller
  itself is ignored (`p_map.cpp:5269`).
- **Return value** is true when something was hit. `data` is zeroed first and then filled
  (`p_map.cpp:5270-5310`).

`ELineTraceFlags` (how built: the enum in `constants.zs`; notes from the code):

| Name | Value | Line | Note |
|---|---|---|---|
| `TRF_ABSPOSITION` | `1` | `:951` | start = (`offsetforward`, `offsetside`, `offsetz`) as world coordinates (`p_map.cpp:5207-5210`) |
| `TRF_ABSOFFSET` | `2` | `:952` | offsets are world-axis offsets from the caller, not rotated by `angle` (`p_map.cpp:5211-5214`) |
| `TRF_THRUSPECIES` | `4` | `:953` | skip actors of the caller's species (`p_map.cpp:5158-5161`) |
| `TRF_THRUACTORS` | `8` | `:954` | skip every actor (`p_map.cpp:5158-5161`) |
| `TRF_THRUBLOCK` | `16` | `:955` | pass lines flagged block-everything (`p_map.cpp:5263`) |
| `TRF_THRUHITSCAN` | `32` | `:956` | pass lines flagged block-hitscan (`p_map.cpp:5264`) |
| `TRF_NOSKY` | `64` | `:957` | a sky hit returns no hit (`p_map.cpp:5266`) |
| `TRF_ALLACTORS` | `128` | `:958` | hit any actor, not only shootable ones (`p_map.cpp:5249`) |
| `TRF_SOLIDACTORS` | `256` | `:959` | also hit solid actors (`p_map.cpp:5250`) |
| `TRF_BLOCKUSE` | `512` | `:960` | lines flagged block-use stop the trace (`p_map.cpp:5252`) |
| `TRF_BLOCKSELF` | `1024` | `:961` | lines that would block the caller's own movement stop the trace (`p_map.cpp:5253-5262`) |
| `TRF_ISOFFHAND` | `2048` | `:962` | **fork.** With `TRF_USEWEAPON`: use the offhand pose (`p_map.cpp:5187-5193`). Alone it does nothing |
| `TRF_USEWEAPON` | `4096` | `:963` | **fork.** For a player whose pawn has `OverrideAttackPosDir`: start at the hand, aim along the hand (`p_map.cpp:5185-5201`) |

`FLineTraceData` (how built: the struct at `actor.zs:36-62`; native struct `src/playsim/p_linetracedata.h:9-24`,
identical to upstream):

| Field | Type | Line | Native binding |
|---|---|---|---|
| `HitActor` | `Actor` | `:49` | `vmthunks_actors.cpp:2250` |
| `HitLine` | `Line` | `:50` | `vmthunks_actors.cpp:2251` |
| `HitSector` | `Sector` | `:51` | `vmthunks_actors.cpp:2252` |
| `Hit3DFloor` | `F3DFloor` | `:52` | `vmthunks_actors.cpp:2253` |
| `HitTexture` | `TextureID` | `:53` | `vmthunks_actors.cpp:2254` |
| `HitLocation` | `Vector3` | `:54` | `vmthunks_actors.cpp:2255` |
| `HitDir` | `Vector3` | `:55` | `vmthunks_actors.cpp:2256` |
| `Distance` | `double` | `:56` | `vmthunks_actors.cpp:2257` |
| `NumPortals` | `int` | `:57` | `vmthunks_actors.cpp:2258` |
| `LineSide` | `int` | `:58` | `vmthunks_actors.cpp:2259` |
| `LinePart` | `int` | `:59` | `vmthunks_actors.cpp:2260` |
| `SectorPlane` | `int` | `:60` | `vmthunks_actors.cpp:2261` |
| `HitType` | `int` | `:61` | `vmthunks_actors.cpp:2262` |

Field meanings, from the fill code: `HitType` is one of the `ETraceResult` values declared inside the
struct (`actor.zs:38-47`). `LineSide` and `LinePart` are set only for wall hits; `LinePart` is 0 upper,
1 middle, 2 lower, and 1 for a 3D floor side (`p_map.cpp:5278-5301`). `SectorPlane` is 1 for a ceiling,
else 0 (`p_map.cpp:5277`). `HitTexture` for a wall is the texture of the tier that was hit
(`p_map.cpp:5284-5300`). `NumPortals` counts crossed portals (`p_map.cpp:5307-5308`). `HitLocation` and
`HitDir` are in the coordinates of the portal group where the trace ended.

**The VR flags.** `TRF_USEWEAPON` (`constants.zs:963`) and `TRF_ISOFFHAND` (`constants.zs:962`) are fork
additions. When the caller is a player pawn whose `OverrideAttackPosDir` is true, `TRF_USEWEAPON` replaces
the base point by `AttackPos` (or `OffhandPos` with `TRF_ISOFFHAND`) and the direction by the hand's
direction for the given `angle` and `pitch` (`p_map.cpp:5185-5201`). `angle` and `pitch` still matter:
they are taken relative to the pawn's own facing and mapped onto the controller
(`hw_vrmodes.cpp:401-412`), so pass `self.angle, self.pitch`-style values, or 0-relative ones as the
weapon code does. Three things to know, all by code reading:

1. Without `TRF_USEWEAPON`, or for a non-player, or when `OverrideAttackPosDir` is false, the trace is an
   ordinary body trace (`p_map.cpp:5202-5205`). Unlike `LineAttack`, `LineTrace` never moves to the hand
   on its own.
2. **With non-zero `offsetforward` or `offsetside` the start point is wrong.** That branch adds the
   offsets to `startpos`, which has not been given a value at that point (`p_map.cpp:5181`,
   `:5219-5241`); the hand position `fromPos` is never added. Only the zero-offset case uses `fromPos`
   (`p_map.cpp:5215-5218`). Keep both offsets at 0 with `TRF_USEWEAPON`, or compute the start yourself
   and use `TRF_ABSPOSITION`.
3. In that same branch the side and height offsets are zeroed unless the user cvar
   `use_action_spawn_yzoffset` is on (`p_map.cpp:5227-5228`; cvar at `hw_vrmodes.cpp:123`, default off).

`OverrideAttackPosDir` and the hand fields are frame data written by the renderer: on the first tic after
a load, and for any pawn other than the local camera's, they are stale or unset (`22_NETPLAY_SYNC` §7,
`23_SAVEGAMES` §9).

```
// aim ray from the main hand, falls back to the body when not in VR
FLineTraceData d;
int f = TRF_THRUSPECIES;
double oz = player ? player.viewz - pos.z : height * 0.5;
if (OverrideAttackPosDir) { f |= TRF_USEWEAPON; oz = 0; }
if (LineTrace(angle, 2048, pitch, f, oz, 0, 0, d) && d.HitType == TRACE_HitActor)
{
    Actor victim = d.HitActor;
}
```

### 11.2 `LineTracer` — EXISTS, cost S plus one VM call per hit

Declared `doombase.zs:307-324`; native `p_trace.cpp:1043-1143`.

```
class LineTracer : Object native
{
    native @TraceResults Results;
    native bool Trace(vector3 start, Sector sec, vector3 direction, double maxDist, ETraceFlags traceFlags,
                      uint wallMask = 0xFFFFFFFF, bool ignoreAllActors = false, Actor ignore = null);
    virtual ETraceStatus TraceCallback();
}
```

- Subclass it, override `TraceCallback`, read `Results`, return an `ETraceStatus`. The base callback
  returns `TRACE_Stop`: first hit wins (`doombase.zs:312-323`).
- `start` is a world position and `sec` must be the sector that contains it (not null:
  `p_trace.cpp:1076`). Get it with `Level.PointInSector`.
- `direction` need not be an angle pair, so this is the tool for arbitrary 3D rays (hand to hand, last
  position to this position).
- **Actors:** every actor in the blockmap is a candidate, whatever its flags, unless `ignoreAllActors`
  (`p_trace.cpp:1096`, `:866`). One actor can be excluded with `ignore`. Filter the rest in the callback.
- **Lines:** with the default `wallMask`, **every two-sided line the ray crosses is reported as a wall
  hit**, even an open doorway, because any flag bit counts (`p_trace.cpp:475-477`). The callback must
  return `TRACE_Skip` for lines that should not block. Pass a narrower mask (line flag bits) to have the
  engine skip the rest.
- Two internal flags are forced: line activation bits are cleared and the 3D-floor callback bit is set
  (`p_trace.cpp:1089-1092`). A script trace never triggers a line.
- For a wall hit `Results.HitTexture` is patched to the tier's texture before the callback
  (`p_trace.cpp:1107-1126`).

`ETraceStatus` (`doombase.zs:240-246`):

| Name | Value | Line | Note |
|---|---|---|---|
| `TRACE_Stop` | `` | `:242` | return this hit |
| `TRACE_Continue` | `` | `:243` | keep going; this hit is returned if nothing later is |
| `TRACE_Skip` | `` | `:244` | keep going; forget this hit |
| `TRACE_Abort` | `` | `:245` | stop and report no hit |

How they act in the line path: `p_trace.cpp:635-658`; in the actor path: `p_trace.cpp:739-749`. The C++
enum has a fifth value that the ZScript enum does not export (`src/playsim/p_trace.h:112`).

`ETraceFlags` (`doombase.zs:248-257`; three more are commented out there and are engine-internal):

| Name | Value | Line | Note |
|---|---|---|---|
| `TRACE_NoSky` | `0x0001` | `:250` | `p_trace.cpp:1014-1034` |
| `TRACE_PortalRestrict` | `0x0008` | `:253` |  |
| `TRACE_ReportPortals` | `0x0010` | `:254` | the callback also sees `TRACE_CrossingPortal` |
| `TRACE_HitSky` | `0x0040` | `:256` | sky becomes `TRACE_HasHitSky` (`p_trace.cpp:1003-1012`) |

`ETraceResult` (`doombase.zs:260-269`) and `ELineTier` (`doombase.zs:271-277`):

| Name | Value | Line | Note |
|---|---|---|---|
| `TRACE_HitNone` | `` | `:262` |  |
| `TRACE_HitFloor` | `` | `:263` |  |
| `TRACE_HitCeiling` | `` | `:264` |  |
| `TRACE_HitWall` | `` | `:265` |  |
| `TRACE_HitActor` | `` | `:266` |  |
| `TRACE_CrossingPortal` | `` | `:267` |  |
| `TRACE_HasHitSky` | `` | `:268` |  |

| Name | Value | Line | Note |
|---|---|---|---|
| `TIER_Middle` | `` | `:273` |  |
| `TIER_Upper` | `` | `:274` |  |
| `TIER_Lower` | `` | `:275` |  |
| `TIER_FFloor` | `` | `:276` |  |

`TraceResults` (how built: the struct at `doombase.zs:279-305`):

| Field | Type | Line | Native binding |
|---|---|---|---|
| `HitSector` | `Sector` | `:281` | `p_trace.cpp:1047` |
| `HitTexture` | `TextureID` | `:282` | `p_trace.cpp:1048` |
| `HitPos` | `vector3` | `:283` | `p_trace.cpp:1049` |
| `HitVector` | `vector3` | `:284` | `p_trace.cpp:1050` |
| `SrcFromTarget` | `vector3` | `:285` | `p_trace.cpp:1051` |
| `SrcAngleFromTarget` | `double` | `:286` | `p_trace.cpp:1052` |
| `Distance` | `double` | `:288` | `p_trace.cpp:1053` |
| `Fraction` | `double` | `:289` | `p_trace.cpp:1054` |
| `HitActor` | `Actor` | `:291` | `p_trace.cpp:1055` |
| `HitLine` | `Line` | `:293` | `p_trace.cpp:1056` |
| `Side` | `uint8` | `:294` | `p_trace.cpp:1057` |
| `Tier` | `uint8` | `:295` | `p_trace.cpp:1058` |
| `unlinked` | `bool` | `:296` | `p_trace.cpp:1059` |
| `HitType` | `ETraceResult` | `:298` | `p_trace.cpp:1060` |
| `ffloor` | `F3DFloor` | `:299` | `p_trace.cpp:1061` |
| `CrossedWater` | `Sector` | `:301` | `p_trace.cpp:1062` |
| `CrossedWaterPos` | `vector3` | `:302` | `p_trace.cpp:1063` |
| `Crossed3DWater` | `F3DFloor` | `:303` | `p_trace.cpp:1064` |
| `Crossed3DWaterPos` | `vector3` | `:304` | `p_trace.cpp:1065` |

```
class RSFirstSolid : LineTracer
{
    Actor rsSkip;
    override ETraceStatus TraceCallback()
    {
        if (Results.HitType == TRACE_HitActor)
            return (Results.HitActor == rsSkip || !Results.HitActor.bSolid) ? TRACE_Skip : TRACE_Stop;
        if (Results.HitType == TRACE_HitWall && Results.Tier == TIER_Middle
            && Results.HitLine.sidedef[1] != null && !(Results.HitLine.flags & Line.ML_BLOCKEVERYTHING))
            return TRACE_Skip;                  // open two-sided line
        return TRACE_Stop;
    }
}
// usage, from play code:
//   let t = new("RSFirstSolid"); t.rsSkip = self;
//   Vector3 dir = (b - a); double len = dir.Length();
//   if (len > 0 && t.Trace(a, Level.PointInSector(a.xy), dir / len, len, TRACE_NoSky)) { ... t.Results ... }
```

(`Line.flags`, `sidedef` and `ML_BLOCKEVERYTHING`: `wadsrc/static/zscript/mapdata.zs:213`, `:219`, `:190`; report 20 §6.
`Level.PointInSector`: `doombase.zs:514`.) Keep one tracer object and reuse
it; `new` every tic makes garbage.

### 11.3 `AimLineAttack` — EXISTS, cost S to M

```
native double AimLineAttack(double angle, double distance, out FTranslatedLineTarget pLineTarget = null,
                            double vrange = 0., int flags = 0, Actor target = null, Actor friender = null);
```

Declared `actor.zs:803`; native `vmthunks_actors.cpp:1231-1242`; engine `p_map.cpp:4563-4652`. It is the
autoaim search: it looks along `angle` within a vertical window and returns the pitch to the best target,
filling `pLineTarget` (`constants.zs:913-919`: `linetarget`, `angleFromSource`, `attackAngleFromSource`,
`unlinked`).

- `vrange` 0 means 35 degrees for monsters and for players without freelook; for a player with freelook
  it is the player's own autoaim setting clamped to 0.5..35, or 0.5 when the weapon forbids autoaim
  (`p_map.cpp:4569-4592`).
- **VR:** for a player pawn with `OverrideAttackPosDir` the search starts at the hand and along the hand
  direction (`p_map.cpp:4597-4613`), and the **returned pitch is the pawn's own pitch, not the pitch to
  the target** (`p_map.cpp:4646-4651`). So in VR `AimLineAttack` still tells you who is in line
  (`pLineTarget.linetarget`) but does not bend the shot.
- `BulletSlope` (`actor.zs:756`) and `AimTarget` (`actor.zs:1134`) are wrappers.

`EAimFlags` (`constants.zs:923-934`):

| Name | Value | Line | Note |
|---|---|---|---|
| `ALF_FORCENOSMART` | `1` | `:925` |  |
| `ALF_CHECK3D` | `2` | `:926` |  |
| `ALF_CHECKNONSHOOTABLE` | `4` | `:927` |  |
| `ALF_CHECKCONVERSATION` | `8` | `:928` | also turns the VR hand override off for this call (`p_map.cpp:4597`) |
| `ALF_NOFRIENDS` | `16` | `:929` |  |
| `ALF_PORTALRESTRICT` | `32` | `:930` |  |
| `ALF_NOWEAPONCHECK` | `64` | `:931` | ignore the weapon's no-autoaim flag (`p_map.cpp:4579`) |
| `ALF_IGNORENOAUTOAIM` | `128` | `:932` | **fork** only as a ZScript name: the C++ flag and the clearing are upstream. Cleared by the script thunk helper (`vmthunks_actors.cpp:1227`), so it has no effect from script |
| `ALF_ISOFFHAND` | `256` | `:933` | **fork.** Aim from the offhand pose and test the offhand weapon's no-autoaim flag (`p_map.cpp:4578`, `:4599-4605`) |

### 11.4 `LineAttack` — EXISTS, cost S plus the puff and damage

```
native Actor, int LineAttack(double angle, double distance, double pitch, int damage, Name damageType,
                             class<Actor> pufftype, int flags = 0, out FTranslatedLineTarget victim = null,
                             double offsetz = 0., double offsetforward = 0., double offsetside = 0.);
```

Declared `actor.zs:804`; native `vmthunks_actors.cpp:1244-1270`; engine `p_map.cpp:4714` on. Returns the
puff and the damage actually dealt.

- A null `pufftype` becomes `BulletPuff` (`vmthunks_actors.cpp:1246`).
- The `WorldHitscanPreFired` event can cancel it (`p_map.cpp:4718-4721`; report 15).
- Hits the first shootable actor that the puff's flags do not let it pass (`p_map.cpp:4919-4920`,
  `:4673-4703`). `01_MELEE` §3.4 discusses the lack of a target filter.
- Height starts at mid-body plus the attack offset, not at the feet as `LineTrace` does
  (`p_map.cpp:4754`); `LAF_OVERRIDEZ` starts from the feet (`p_map.cpp:4780-4782`).
- **VR is automatic here.** For any player pawn with `OverrideAttackPosDir` the origin and direction are
  the main hand's, or the offhand's with `LAF_ISOFFHAND` (`p_map.cpp:4784-4800`). There is no flag to turn
  that off; use `LAF_ABSPOSITION` for the origin if you need a body shot, and note the direction is still
  the hand's.
- **Haptics.** Any player `LineAttack` with `damage > 0` pulses the firing hand's controller
  (`p_map.cpp:4758-4776`). `99_OVERLOOKED` §1a lists this as a back door to haptics.
- **The same unset-vector problem as §11.1 point 2** exists for a VR player with non-zero
  `offsetforward` or `offsetside`: the start point is accumulated on `tempos` before it has a value
  (`p_map.cpp:4872`, `:4888-4910`).
- Each call with a puff that has `ALLOWTHRUFLAGS` spawns and destroys a temporary puff to read its
  species (`p_map.cpp:4826-4845`).

`ELineAttackFlags` (`constants.zs:936-947`):

| Name | Value | Line | Note |
|---|---|---|---|
| `LAF_ISMELEEATTACK` | `1` | `:938` | puff spawns with the melee-range puff flag (`p_map.cpp:4736`) |
| `LAF_NORANDOMPUFFZ` | `1 << 1` | `:939` | no random puff height (`p_map.cpp:4738-4739`) |
| `LAF_NOIMPACTDECAL` | `1 << 2` | `:940` |  |
| `LAF_NOINTERACT` | `1 << 3` | `:941` | no damage, no sounds, no line activation; the puff is always spawned and returned (`p_map.cpp:4724`, `:4861`, `:4930-4938`) |
| `LAF_TARGETISSOURCE` | `1 << 4` | `:942` |  |
| `LAF_OVERRIDEZ` | `1 << 5` | `:943` | height starts from the caller's feet (`p_map.cpp:4780-4782`) |
| `LAF_ABSOFFSET` | `1 << 6` | `:944` | offsets are world-axis offsets (`p_map.cpp:4879-4882`) |
| `LAF_ABSPOSITION` | `1 << 7` | `:945` | offsets are world coordinates (`p_map.cpp:4875-4878`) |
| `LAF_ISOFFHAND` | `1 << 8` | `:946` | **fork.** Offhand pose, offhand weapon and the other controller's haptic (`p_map.cpp:4767`, `:4786-4792`, `:4811`) |

### 11.5 `CheckSight` — EXISTS, cost S to M

`native bool CheckSight(Actor target, int flags = 0)` (`actor.zs:806`; native
`vmthunks_actors.cpp:1508-1514`; engine `p_sight.cpp:841-944`). A null `target` aborts the VM (the binding
requires non-null, `vmthunks_actors.cpp:1511`).

Order of tests: the target's "blocked from monsters' view" flag (`p_sight.cpp:852-855`); the map's reject
table, one bit lookup (`p_sight.cpp:862-867`; `g_levellocals.h:417-425`); an invisible target fails about
four times in five, **using the play random stream** (`p_sight.cpp:874-884`); the fake-floor water test
(`p_sight.cpp:888-905`); then the real line walk from 3/4 of the looker's height to the target's full
height range (`p_sight.cpp:914-924`), retried through each portal found (`p_sight.cpp:925-938`).

- It tests lines only. Other actors never block sight.
- It is not symmetric in height: `a.CheckSight(b)` looks from a's eyes at all of b.
- Because of the random draw, calling it on an invisible target from code that not all machines run
  breaks sync (`22_NETPLAY_SYNC` §5). `SF_IGNOREVISIBILITY` avoids the draw.
- Cost: nothing if the reject table says no (many maps built with modern node builders have an empty
  table, and then every call does the line walk); otherwise the blockmap cells between the two actors.

`ESightFlags` (`constants.zs:971-977`):

| Name | Value | Line | Note |
|---|---|---|---|
| `SF_IGNOREVISIBILITY` | `1` | `:973` | skip the invisible-target tests (`p_sight.cpp:852`, `:874-884`) |
| `SF_SEEPASTSHOOTABLELINES` | `2` | `:974` |  |
| `SF_SEEPASTBLOCKEVERYTHING` | `4` | `:975` |  |
| `SF_IGNOREWATERBOUNDARY` | `8` | `:976` | skip the fake-floor water test (`p_sight.cpp:888-905`) |

### 11.6 `CheckLOF`, `A_CheckLOF`, and the other sight jumpers

- `native bool CheckLOF(int flags = 0, double range = 0, double minrange = 0, double angle = 0, double pitch = 0, double offsetheight = 0, double offsetwidth = 0, int ptr_target = AAPTR_DEFAULT, double offsetforward = 0)`
  (`checks.zs:207`; native `p_actionfunctions.cpp:2286`). "Is my line of fire clear": one trace toward the
  pointed actor or along the given angles, against all actors (`p_actionfunctions.cpp:2426`), with flags
  that say which kinds of obstacle count. `A_CheckLOF` (`checks.zs:213`) is the jumping wrapper. Flags
  (enum `ELOFFlags`, `constants.zs:560-600`):

| Name | Value | Line | Note |
|---|---|---|---|
| `CLOFF_NOAIM_VERT` | `0x1` | `:562` |  |
| `CLOFF_NOAIM_HORZ` | `0x2` | `:563` |  |
| `CLOFF_JUMPENEMY` | `0x4` | `:565` |  |
| `CLOFF_JUMPFRIEND` | `0x8` | `:566` |  |
| `CLOFF_JUMPOBJECT` | `0x10` | `:567` |  |
| `CLOFF_JUMPNONHOSTILE` | `0x20` | `:568` |  |
| `CLOFF_SKIPENEMY` | `0x40` | `:570` |  |
| `CLOFF_SKIPFRIEND` | `0x80` | `:571` |  |
| `CLOFF_SKIPOBJECT` | `0x100` | `:572` |  |
| `CLOFF_SKIPNONHOSTILE` | `0x200` | `:573` |  |
| `CLOFF_MUSTBESHOOTABLE` | `0x400` | `:575` |  |
| `CLOFF_SKIPTARGET` | `0x800` | `:577` |  |
| `CLOFF_ALLOWNULL` | `0x1000` | `:578` |  |
| `CLOFF_CHECKPARTIAL` | `0x2000` | `:579` |  |
| `CLOFF_MUSTBEGHOST` | `0x4000` | `:581` |  |
| `CLOFF_IGNOREGHOST` | `0x8000` | `:582` |  |
| `CLOFF_MUSTBESOLID` | `0x10000` | `:584` |  |
| `CLOFF_BEYONDTARGET` | `0x20000` | `:585` |  |
| `CLOFF_FROMBASE` | `0x40000` | `:587` |  |
| `CLOFF_MUL_HEIGHT` | `0x80000` | `:588` |  |
| `CLOFF_MUL_WIDTH` | `0x100000` | `:589` |  |
| `CLOFF_JUMP_ON_MISS` | `0x200000` | `:591` |  |
| `CLOFF_AIM_VERT_NOOFFSET` | `0x400000` | `:592` |  |
| `CLOFF_SETTARGET` | `0x800000` | `:594` |  |
| `CLOFF_SETMASTER` | `0x1000000` | `:595` |  |
| `CLOFF_SETTRACER` | `0x2000000` | `:596` |  |
| `CLOFF_SKIPOBSTACLES` | `CLOFF_SKIPENEMY\|CLOFF_SKIPFRIEND\|CLOFF_SKIPOBJECT\|CLOFF_SKIPNONHOSTILE` | `:598` |  |
| `CLOFF_NOAIM` | `CLOFF_NOAIM_VERT\|CLOFF_NOAIM_HORZ` | `:599` |  |

- `CheckIfTargetInLOS(fov, flags, dist_max, dist_close)` (`checks.zs:208`; native
  `p_actionfunctions.cpp:2479`) and `CheckIfInTargetLOS` (`checks.zs:209`; native
  `p_actionfunctions.cpp:2616`): field-of-view plus `CheckSight` tests. Flags are `EJumpFlags`
  (`constants.zs:171-186`):

| Name | Value | Line | Note |
|---|---|---|---|
| `JLOSF_PROJECTILE` | `1` | `:173` |  |
| `JLOSF_NOSIGHT` | `1 << 1` | `:174` |  |
| `JLOSF_CLOSENOFOV` | `1 << 2` | `:175` |  |
| `JLOSF_CLOSENOSIGHT` | `1 << 3` | `:176` |  |
| `JLOSF_CLOSENOJUMP` | `1 << 4` | `:177` |  |
| `JLOSF_DEADNOJUMP` | `1 << 5` | `:178` |  |
| `JLOSF_CHECKMASTER` | `1 << 6` | `:179` |  |
| `JLOSF_TARGETLOS` | `1 << 7` | `:180` |  |
| `JLOSF_FLIPFOV` | `1 << 8` | `:181` |  |
| `JLOSF_ALLYNOJUMP` | `1 << 9` | `:182` |  |
| `JLOSF_COMBATANTONLY` | `1 << 10` | `:183` |  |
| `JLOSF_NOAUTOAIM` | `1 << 11` | `:184` |  |
| `JLOSF_CHECKTRACER` | `1 << 12` | `:185` |  |

- `CheckIfSeen()`, `CheckSightOrRange(distance, two_dimension)`, `CheckRange(distance, two_dimension)`
  (`checks.zs:128-130`; natives `p_actionfunctions.cpp:1782`, `:1852`, `:1882`): "can any player's camera
  see me". They loop over the players and call the sight test for each (`p_actionfunctions.cpp:1793-1799`).
  Useful for despawning out of view; note the answer depends on cameras, see `22_NETPLAY_SYNC`.
- `CheckFov(Actor target, double fov)` (`actor.zs:778`; `p_maputl.cpp:1688-1693`): angle test only.

**No thick trace exists.** There is no swept box, capsule or sphere query in the script surface
(searches: `grep -n -i "sweep\|capsule\|sphere" wadsrc/static/zscript/actors/actor.zs wadsrc/static/zscript/doombase.zs`
finds nothing). Workarounds are in the walls table.

---

## 12. Position helpers and move tests (physics detail: report 26)

**Portal-aware offset helpers.** All are `clearscope` and `const`; with `absolute` false they go through
the level's portal offset function, so a point on the far side of a line portal comes back in the right
coordinates (`src/playsim/actorinlines.h:143-154`, `:161-172`).

| Function | Line | Native |
|---|---|---|
| `Vec3Offset(x, y, z, absolute = false)` | `actor.zs:849` | `vmthunks_actors.cpp:675` |
| `Vec3Angle(length, angle, z = 0, absolute = false)` | `actor.zs:850` | §6.2 table |
| `Vec2Angle(length, angle, absolute = false)` | `actor.zs:851` | `vmthunks_actors.cpp:593` |
| `Vec2Offset(x, y, absolute = false)` | `actor.zs:852` | §6.2 table |
| `Vec2OffsetZ(x, y, atz, absolute = false)` | `actor.zs:853` | §6.2 table |
| `Vec2To(other)`, `Vec3To(other)` | `actor.zs:847-848` | §6.2 table |
| `Distance2D`, `Distance3D`, `Distance2DSquared`, `Distance3DSquared` | `actor.zs:749-752` | §6.2 table |
| `AngleTo(target, absolute = false)` | `actor.zs:844` | §6.2 table |
| `PosRelative(sector)` | `actor.zs:736` | §6.2 table |

`Level.Vec3Offset` and friends do the same from a bare position (native `src/scripting/vmthunks.cpp:2456`;
report 20 §7).

**`GetZAt(px, py, angle, flags, pick_pointer)`** (`actor.zs:945`; native `p_actionfunctions.cpp:276`):
floor (or ceiling) height at an offset from the pointed actor. Offsets are rotated by the actor's angle
plus `angle` unless flagged absolute (`p_actionfunctions.cpp:303-313`). Without the 3D-floor flag it takes
3D floors and portals into account relative to the actor's own height span
(`p_actionfunctions.cpp:318-331`). Flags (enum `EZFlags`, `constants.zs:745-753`):

| Name | Value | Line | Note |
|---|---|---|---|
| `GZF_ABSOLUTEPOS` | `1` | `:747` |  |
| `GZF_ABSOLUTEANG` | `1 << 1` | `:748` |  |
| `GZF_CEILING` | `1 << 2` | `:749` |  |
| `GZF_3DRESTRICT` | `1 << 3` | `:750` |  |
| `GZF_NOPORTALS` | `1 << 4` | `:751` |  |
| `GZF_NO3DFLOOR` | `1 << 5` | `:752` |  |

**Move tests.**

| Function | Line | Native | In one line |
|---|---|---|---|
| `bool CheckPosition(Vector2 pos, bool actorsonly = false, FCheckPosition tm = null)` | `actor.zs:763` | `vmthunks_actors.cpp:1140-1160`; `p_map.cpp:1793` | would the actor fit at `pos`; fills `tm` and `BlockingMobj` / `BlockingLine` |
| `bool TryMove(vector2 newpos, int dropoff, bool missilecheck = false, FCheckPosition tm = null)` | `actor.zs:831` | `vmthunks_actors.cpp:1180-1201`; `p_map.cpp:2343` | really move there, with step, drop-off, line-crossing and portal handling |
| `bool CheckMove(vector2 newpos, int flags = 0, FCheckPosition tm = null)` | `actor.zs:832` | `vmthunks_actors.cpp:1203-1223`; `p_map.cpp:2879` | `TryMove`'s tests without moving. Flags `ECheckMoveFlags` (`constants.zs:543-548`) |
| `bool TestMobjLocation()` | `actor.zs:764` | `vmthunks_actors.cpp:1162`; `p_map.cpp:2029` | is the actor's current spot free |
| `bool, Actor TestMobjZ(bool quick = false)` | `actor.zs:818` | `vmthunks_actors.cpp:1168-1178`; `p_map.cpp:2082` | is it overlapping another actor vertically; returns that actor |
| `void FindFloorCeiling(int flags = 0)` | `actor.zs:816` | `vmthunks_actors.cpp:1100`; `p_map.cpp:387` | recompute `FloorZ` / `CeilingZ`. Flags `EFindFloorCeiling` (`constants.zs:1082-1093`) |
| `bool TeleportMove(Vector3 pos, bool telefrag, bool modifyactor = true)` | `actor.zs:872` | `vmthunks_actors.cpp:1113`; `p_map.cpp:480` | place the actor, optionally telefragging |
| `void SetOrigin(vector3 newpos, bool moving)` | `actor.zs:753` | `vmthunks_actors.cpp:1487-1496` | place with relink, no collision test; `moving` false also resets interpolation (`p_maputl.cpp:563-571`) |

`ECheckMoveFlags`:

| Name | Value | Line | Note |
|---|---|---|---|
| `PCM_DROPOFF` | `1` | `:545` |  |
| `PCM_NOACTORS` | `1 << 1` | `:546` |  |
| `PCM_NOLINES` | `1 << 2` | `:547` |  |

`EFindFloorCeiling`:

| Name | Value | Line | Note |
|---|---|---|---|
| `FFCF_ONLYSPAWNPOS` | `1` | `:1084` |  |
| `FFCF_SAMESECTOR` | `2` | `:1085` |  |
| `FFCF_ONLY3DFLOORS` | `4` | `:1086` |  |
| `FFCF_3DRESTRICT` | `8` | `:1087` |  |
| `FFCF_NOPORTALS` | `16` | `:1088` |  |
| `FFCF_NOFLOOR` | `32` | `:1089` |  |
| `FFCF_NOCEILING` | `64` | `:1090` |  |
| `FFCF_RESTRICTEDPORTAL` | `128` | `:1091` |  |
| `FFCF_NODROPOFF` | `256` | `:1092` |  |

`FCheckPosition` (how built: the struct at `actor.zs:1-34`). `thing` and `pos` are inputs; the rest are
results. `ClearLastRipped()` is its one method (`actor.zs:33`).

| Field | Type | Line | Native binding |
|---|---|---|---|
| `thing` | `Actor` | `:4` | `vmthunks_actors.cpp:2209` |
| `pos` | `Vector3` | `:5` | `vmthunks_actors.cpp:2210` |
| `cursector` | `Sector` | `:8` | `vmthunks_actors.cpp:2211` |
| `floorz` | `double` | `:9` | `vmthunks_actors.cpp:2212` |
| `ceilingz` | `double` | `:10` | `vmthunks_actors.cpp:2213` |
| `dropoffz` | `double` | `:11` | `vmthunks_actors.cpp:2214` |
| `floorpic` | `TextureID` | `:12` | `vmthunks_actors.cpp:2215` |
| `floorterrain` | `int` | `:13` | `vmthunks_actors.cpp:2216` |
| `floorsector` | `Sector` | `:14` | `vmthunks_actors.cpp:2217` |
| `ceilingpic` | `TextureID` | `:15` | `vmthunks_actors.cpp:2218` |
| `ceilingsector` | `Sector` | `:16` | `vmthunks_actors.cpp:2219` |
| `touchmidtex` | `bool` | `:17` | `vmthunks_actors.cpp:2220` |
| `abovemidtex` | `bool` | `:18` | `vmthunks_actors.cpp:2221` |
| `floatok` | `bool` | `:19` | `vmthunks_actors.cpp:2222` |
| `FromPMove` | `bool` | `:20` | `vmthunks_actors.cpp:2223` |
| `ceilingline` | `line` | `:21` | `vmthunks_actors.cpp:2224` |
| `stepthing` | `Actor` | `:22` | `vmthunks_actors.cpp:2225` |
| `DoRipping` | `bool` | `:23` | `vmthunks_actors.cpp:2226` |
| `portalstep` | `bool` | `:24` | `vmthunks_actors.cpp:2227` |
| `portalgroup` | `int` | `:25` | `vmthunks_actors.cpp:2228` |
| `PushTime` | `int` | `:27` | `vmthunks_actors.cpp:2229` |

Collision shape, step height, drop-offs, `CanCollideWith` order and the `MAXMOVE` rules are report 26's.
Until it exists: `00_CAPABILITIES` §3.2, `09_MOVEMENT` §0-§3, `01_MELEE` §3.4.

---

## 13. Spawning and replacement

### 13.1 `Actor.Spawn` — EXISTS

`native static Actor Spawn(class<Actor> type, vector3 pos = (0,0,0), int replace = NO_REPLACE)`
(`actor.zs:765`; native `p_mobj.cpp:5002-5011`).

- `type` must not be null (VM abort, `p_mobj.cpp:5005`). An abstract class returns null
  (`p_mobj.cpp:4981-4986`).
- **`replace` defaults to `NO_REPLACE`** (`constants.zs:996-1000`). Pass `ALLOW_REPLACE` if other mods'
  replacements should apply.
- Special z values: `ONFLOORZ`, `ONCEILINGZ`, `FLOATRANDZ` (`actor.zs:80-83`; handled at
  `p_mobj.cpp:4863-4927`).
- No position test is made. A solid actor spawned inside another just overlaps it. Test with
  `TestMobjLocation` and destroy on failure, as `A_SpawnItemEx` does for monsters (`attacks.zs:234-242`).
- The lifecycle after the call is §7.1.

### 13.2 `A_SpawnItemEx` — EXISTS

```
action bool, Actor A_SpawnItemEx(class<Actor> missile, double xofs = 0, double yofs = 0, double zofs = 0,
        double xvel = 0, double yvel = 0, double zvel = 0, double angle = 0, int flags = 0,
        int failchance = 0, int tid = 0)
```

ZScript body at `attacks.zs:412-558`, shared set-up in `InitSpawnedItem` (`attacks.zs:188-361`). In this
fork it is declared `action` (upstream: a plain method), so it has `invoker`.

- Returns `(false, null)` for a null class; `(true, null)` when `failchance` hits or when a massacred
  actor would spawn a monster (`attacks.zs:414-426`).
- Spawns with `ALLOW_REPLACE` (`attacks.zs:534`).
- A monster that does not fit is destroyed again and the call returns false, unless
  `SXF_NOCHECKPOSITION` (`attacks.zs:234-242`).
- By default the new actor's `target` is the "originator": the caller, or for a missile caller the actor
  at the end of its `target` chain (`attacks.zs:220-226`, `:269-273`). A spawned monster copies the
  originator's friendliness (`attacks.zs:243-267`).
- In relative mode a positive `yofs` is to the **right**; in absolute mode it is world +Y
  (`attacks.zs:442-453`).

`ESpawnItemFlags` (how built: the enum at `constants.zs:98-131`; notes are the lines of `attacks.zs` that
read each flag):

| Name | Value | Line | Note |
|---|---|---|---|
| `SXF_TRANSFERTRANSLATION` | `1 << 0` | `:100` | `attacks.zs:198-201` |
| `SXF_ABSOLUTEPOSITION` | `1 << 1` | `:101` | offsets on world axes (`attacks.zs:442-447`) |
| `SXF_ABSOLUTEANGLE` | `1 << 2` | `:102` | `angle` is absolute (`attacks.zs:435-438`) |
| `SXF_ABSOLUTEMOMENTUM` | `1 << 3` | `:103` | same bit as `SXF_ABSOLUTEVELOCITY` |
| `SXF_ABSOLUTEVELOCITY` | `1 << 3` | `:104` | velocity on world axes (`attacks.zs:456-461`) |
| `SXF_SETMASTER` | `1 << 4` | `:105` | `attacks.zs:282-285` |
| `SXF_NOCHECKPOSITION` | `1 << 5` | `:106` | monsters spawn even when blocked (`attacks.zs:236-242`) |
| `SXF_TELEFRAG` | `1 << 6` | `:107` | `attacks.zs:227-233` |
| `SXF_CLIENTSIDE` | `1 << 7` | `:108` | not read by `A_SpawnItemEx` (search: `grep -rn SXF_CLIENTSIDE wadsrc src` finds only this line) |
| `SXF_TRANSFERAMBUSHFLAG` | `1 << 8` | `:109` | `attacks.zs:298-301` |
| `SXF_TRANSFERPITCH` | `1 << 9` | `:110` | `attacks.zs:216-219`, `:548-551` |
| `SXF_TRANSFERPOINTERS` | `1 << 10` | `:111` | `attacks.zs:208-213` |
| `SXF_USEBLOODCOLOR` | `1 << 11` | `:112` | `attacks.zs:202-206` |
| `SXF_CLEARCALLERTID` | `1 << 12` | `:113` | `attacks.zs:302` |
| `SXF_MULTIPLYSPEED` | `1 << 13` | `:114` | `attacks.zs:543-546` |
| `SXF_TRANSFERSCALE` | `1 << 14` | `:115` | `attacks.zs:294-297` |
| `SXF_TRANSFERSPECIAL` | `1 << 15` | `:116` | `attacks.zs:306` |
| `SXF_CLEARCALLERSPECIAL` | `1 << 16` | `:117` | `attacks.zs:315` |
| `SXF_TRANSFERSTENCILCOL` | `1 << 17` | `:118` | `attacks.zs:324` |
| `SXF_TRANSFERALPHA` | `1 << 18` | `:119` | `attacks.zs:328` |
| `SXF_TRANSFERRENDERSTYLE` | `1 << 19` | `:120` | `attacks.zs:332` |
| `SXF_SETTARGET` | `1 << 20` | `:121` | `attacks.zs:286-289` |
| `SXF_SETTRACER` | `1 << 21` | `:122` | `attacks.zs:290-293` |
| `SXF_NOPOINTERS` | `1 << 22` | `:123` | `attacks.zs:274-281` |
| `SXF_ORIGINATOR` | `1 << 23` | `:124` | do not walk up a missile's `target` chain to find the originator (`attacks.zs:220-226`) |
| `SXF_TRANSFERSPRITEFRAME` | `1 << 24` | `:125` | `attacks.zs:337` |
| `SXF_TRANSFERROLL` | `1 << 25` | `:126` | `attacks.zs:343`, `:552-555` |
| `SXF_ISTARGET` | `1 << 26` | `:127` | `attacks.zs:348` |
| `SXF_ISMASTER` | `1 << 27` | `:128` | `attacks.zs:352` |
| `SXF_ISTRACER` | `1 << 28` | `:129` | `attacks.zs:356` |
| `SXF_RELATIVETOWEAPON` | `1 << 29` | `:130` | **fork.** Spawn from the hand that holds the calling weapon (`attacks.zs:463-532`) |

**`SXF_RELATIVETOWEAPON` (fork).** Requires all of: the caller is a player pawn; the calling state belongs
to that player's ready weapon or offhand weapon (`invoker`); the pawn has `OverrideAttackPosDir`
(`attacks.zs:463-467`). Then the spawn point becomes the hand position (offhand if the weapon has
`bOffhandWeapon`), `xofs` goes along the hand's forward direction, the velocity is rebuilt along the hand
axes plus half the player's own XY velocity, and with `SXF_TRANSFERPITCH` / `SXF_TRANSFERROLL` the new
actor takes the hand's pitch and roll (`attacks.zs:468-532`, `:547-555`). `yofs` and `zofs` are zeroed
unless the user cvar `use_action_spawn_yzoffset` is on (`attacks.zs:492-493`). When any condition fails the
flag is ignored and the body-relative result is used. `08_BOWS_OFFHAND` and `99_OVERLOOKED` §1 cover use.

### 13.3 Missile spawners

How built: the `Spawn*` rows of the §6.2 table and the listed files.

| Function | Declared | Native | Notes |
|---|---|---|---|
| `SpawnMissile(Actor dest, class<Actor> type, Actor owner = null)` | `actor.zs:766` | `p_mobj.cpp:7160` | aimed at `dest`, from the caller's missile height |
| `SpawnMissileXYZ(Vector3 pos, Actor dest, Class<Actor> type, bool checkspawn = true, Actor owner = null)` | `actor.zs:767` | `p_mobj.cpp:7138` | from an explicit position |
| `SpawnMissileZ(double z, Actor dest, class<Actor> type)` | `actor.zs:768` | `p_mobj.cpp:7178` | |
| `SpawnMissileAngleZSpeed(double z, class<Actor> type, double angle, double vz, double speed, Actor owner = null, bool checkspawn = true, int aimflags = 0)` | `actor.zs:769` | `p_mobj.cpp:7307-7318` | `aimflags` is declared but never read by the native |
| `SpawnMissileZAimed(double z, Actor dest, Class<Actor> type)` | `actor.zs:770` | `p_mobj.cpp:7257` | |
| `SpawnMissileAngle`, `SpawnMissileAngleZ` | `actor.zs:999`, `:1004` | ZScript bodies | wrappers |
| `OldSpawnMissile(Actor dest, class<Actor> type, Actor owner = null)` | `actor.zs:786` | `p_mobj.cpp:7217` | |
| `SpawnSubMissile(Class<Actor> type, Actor target, int aimflags = 0, double angle = 1e37)` | `actor.zs:771` | `p_mobj.cpp:7384`; engine `p_mobj.cpp:7321` | **VR:** for a player with `OverrideAttackPosDir` it spawns at the hand, offhand with `ALF_ISOFFHAND` (`p_mobj.cpp:7331-7347`) |
| `SpawnPlayerMissile(class<Actor> type, double angle = 1e37, double x = 0, double y = 0, double z = 0, out FTranslatedLineTarget pLineTarget = null, bool nofreeaim = false, bool noautoaim = false, int aimflags = 0, double pitch = 1e37)` | `actor.zs:772` | `p_mobj.cpp:7569-7589` | returns (missile that passed the spawn check or null, missile actor). See below |
| `A_SpawnProjectile(...)` | §6.2 table | `p_actionfunctions.cpp:927` | the monster-side general spawner; flags `ECustomMissileFlags` |
| `A_FireProjectile(...)` | on `StateProvider`, not `Actor` (`wadsrc/static/zscript/actors/inventory/stateprovider.zs:239`) | ZScript body | the weapon-side spawner; flags `EFireCustomMissileFlags`. Gameplay-classes report |

`ECustomMissileFlags` (`constants.zs:51-62`):

| Name | Value | Line | Note |
|---|---|---|---|
| `CMF_AIMOFFSET` | `1` | `:53` |  |
| `CMF_AIMDIRECTION` | `2` | `:54` |  |
| `CMF_TRACKOWNER` | `4` | `:55` |  |
| `CMF_CHECKTARGETDEAD` | `8` | `:56` |  |
| `CMF_ABSOLUTEPITCH` | `16` | `:57` |  |
| `CMF_OFFSETPITCH` | `32` | `:58` |  |
| `CMF_SAVEPITCH` | `64` | `:59` |  |
| `CMF_ABSOLUTEANGLE` | `128` | `:60` |  |
| `CMF_BADPITCH` | `256` | `:61` |  |

`EFireCustomMissileFlags` (`constants.zs:322-328`):

| Name | Value | Line | Note |
|---|---|---|---|
| `FPF_AIMATANGLE` | `1` | `:324` |  |
| `FPF_TRANSFERTRANSLATION` | `2` | `:325` |  |
| `FPF_NOAUTOAIM` | `4` | `:326` |  |
| `FPF_ISOFFHAND` | `8` | `:327` | **fork.** Declared and never read: `grep -rn FPF_ISOFFHAND src wadsrc` finds only this line. `A_FireProjectile` picks the hand from the calling weapon's `bOffhandWeapon` instead (`stateprovider.zs:245-247`) |

**`SpawnPlayerMissile` in VR** (`p_mobj.cpp:7425-7567`):

- Autoaim runs first as on flat screen (`p_mobj.cpp:7438-7463`).
- For a player with `OverrideAttackPosDir` the spawn position is then **replaced** by `AttackPos`, or
  `OffhandPos` with `ALF_ISOFFHAND` in `aimflags`, and the yaw and pitch by the hand's
  (`p_mobj.cpp:7476-7501`). The `x`, `y`, `z` offsets are re-applied along the hand's axes; `y` and `z`
  are zeroed unless `use_action_spawn_yzoffset` is on (`p_mobj.cpp:7503-7522`).
- The missile's velocity is set from that pitch and its `Speed` (`p_mobj.cpp:7532-7539`).
- The spawn sound plays on the offhand weapon channel for the offhand (`p_mobj.cpp:7528`; report 18 §6).
- A haptic pulse is sent when the missile does damage, has a damage type or has a see sound
  (`p_mobj.cpp:7545-7562`).
- `angle` and `pitch` default to the pawn's own (`p_mobj.cpp:7583-7584`).
- Autoaim cannot bend a VR shot: `AimLineAttack` returns the pawn's own pitch for such a pawn (§11.3),
  and the hand mapping then uses the original `angle`, not the autoaim angle (`p_mobj.cpp:7495`). One edge
  case, by code reading: with `nofreeaim` true, or on a map without freelook, and no autoaim target, the
  pitch passed to the hand mapping is 0 (`p_mobj.cpp:7458-7461`), and the mapping subtracts the pawn's
  pitch (`hw_vrmodes.cpp:402`), so the missile leaves the hand tilted by minus the head's pitch.

### 13.4 Editor numbers, spawn ids, conversation ids

| Number | DECORATE | ZScript class | MAPINFO | Range |
|---|---|---|---|---|
| `DoomEdNum` (map thing type) | number after the class header (`src/scripting/decorate/thingdef_parse.cpp:1105-1114`, `:1125`) | **not possible** | `DoomEdNums { }` (`src/gamedata/g_mapinfo.cpp:2542-2547`) | DECORATE: 1 to 32767 are kept; -1 and 0 mean none (`thingdef_parse.cpp:1107`, `:1125`); stored as 16-bit signed (`info.h:251`) |
| `SpawnID` (ACS `Thing_Spawn` number) | `SpawnID n` (`thingdef_properties.cpp:532-540`) | **not possible** (§4.2) | `SpawnNums { }` (`g_mapinfo.cpp:2566-2571`) | 0 to 65535 (`thingdef_properties.cpp:535-539`) |
| `ConversationID` | `ConversationID n` (`thingdef_properties.cpp:545-553`) | **not possible** | `ConversationIDs { }` (`g_mapinfo.cpp:2578-2583`) | 1 to 65535; other values are ignored without a message (`thingdef_properties.cpp:551`) |

The MAPINFO tables are in report 20 §14.8. They are the stock way for a ZScript mod, so this is a wall
only for the class body. Two classes claiming one editor number prints "defined twice"
(`info.cpp:573-579`). `Actor.GetSpawnableType(int spawnnum)` (`actor.zs:699`) maps a spawn id back to a
class.

### 13.5 Replacement

- **Declaring.** `class RSImp : DoomImp replaces DoomImp` (grammar `zcc-parse.lemon:264`; applied at
  `zcc_compile_doom.cpp:874-877`). DECORATE: `actor RSImp : DoomImp replaces DoomImp`
  (`thingdef_parse.cpp:1089-1100`, `:1128-1131`). A missing replaced class is a warning, not an error. Both
  call `SetReplacement`, which stores the link both ways (`info.cpp:442-461`). **One class has one
  replacement slot: the last class loaded that replaces X wins** (`info.cpp:456`).
- **Resolving** (`info.cpp:599-649`), in order: the `CheckReplacement` event; if a handler marks its
  answer final, that is used and nothing else is looked at (`info.cpp:618-626`; report 15). Otherwise a
  skill-level replacement from MAPINFO, then the class-level chain, followed recursively
  (`info.cpp:636-648`). Chains are followed: A replaced by B replaced by C gives C.
- **Where it applies.** Only where the engine asks: `Spawn` with `ALLOW_REPLACE` (`p_mobj.cpp:4988-4991`),
  map things, and engine spawners that pass it (puffs at `p_map.cpp:4807`, missiles at `p_mobj.cpp:7524`).
  A class named in a type test (`mo is "DoomImp"`), in `ThinkerIterator.Create` or in `FindInventory` is
  not translated.
- **Script queries.** `Actor.GetReplacement(cls)` and `Actor.GetReplacee(cls)` are static and
  `clearscope` (`actor.zs:695-696`; natives `vmthunks_actors.cpp:1417-1439`). They run the full resolution,
  events included, against the current level. `GetReplacee` is the reverse lookup, with its own event
  `CheckReplacee` (`info.cpp:657-702`).

---

## 14. Pointers, tids, specials, user variables

### 14.1 Pointer fields and `AAPTR_`

`Target`, `Master`, `Tracer` are plain writable `Actor` fields (`actor.zs:148-150`). The engine gives them
meaning by convention: a missile's `target` is its shooter, a monster's `target` is its enemy, `tracer` is
a seeker's prey, `master` links a minion to its summoner. Other pointer fields: `LastHeard`, `LastEnemy`,
`LastLookActor`, `goal`, `Alternative` (morph partner), `Poisoner`, `BlockingMobj`, `DamageSource`
(read-only) (`actor.zs:151-154`, `:187-188`, `:205`, `:219`).

`GetPointer(int aaptr)` (`actor.zs:755`; native `vmthunks_actors.cpp:119-124`) and every function with a
`ptr` parameter resolve a selector through `COPY_AAPTR` (`src/playsim/actorptrselect.cpp:65` on):
`AAPTR_DEFAULT` is the caller (`actorptrselect.cpp:67`); target, master, tracer and friend-player come
from the caller (`actorptrselect.cpp:93-97`); `AAPTR_PLAYER1`..`8` are absolute (`actorptrselect.cpp:105-110`).
`AAPTR_PLAYER_GETTARGET` and `AAPTR_LINETARGET` run an aim search each time they are resolved
(`actorptrselect.cpp:82-84`, `:99-101`), so they cost a trace.

`EPointerFlags` (`constants.zs:486-507`):

| Name | Value | Line | Note |
|---|---|---|---|
| `AAPTR_DEFAULT` | `0` | `:488` |  |
| `AAPTR_NULL` | `0x1` | `:489` |  |
| `AAPTR_TARGET` | `0x2` | `:490` |  |
| `AAPTR_MASTER` | `0x4` | `:491` |  |
| `AAPTR_TRACER` | `0x8` | `:492` |  |
| `AAPTR_PLAYER_GETTARGET` | `0x10` | `:494` |  |
| `AAPTR_PLAYER_GETCONVERSATION` | `0x20` | `:495` |  |
| `AAPTR_PLAYER1` | `0x40` | `:497` |  |
| `AAPTR_PLAYER2` | `0x80` | `:498` |  |
| `AAPTR_PLAYER3` | `0x100` | `:499` |  |
| `AAPTR_PLAYER4` | `0x200` | `:500` |  |
| `AAPTR_PLAYER5` | `0x400` | `:501` |  |
| `AAPTR_PLAYER6` | `0x800` | `:502` |  |
| `AAPTR_PLAYER7` | `0x1000` | `:503` |  |
| `AAPTR_PLAYER8` | `0x2000` | `:504` |  |
| `AAPTR_FRIENDPLAYER` | `0x4000` | `:505` |  |
| `AAPTR_LINETARGET` | `0x8000` | `:506` |  |

`EPointerOperations`, for `A_RearrangePointers` and `A_TransferPointer` (`constants.zs:511-516`):

| Name | Value | Line | Note |
|---|---|---|---|
| `PTROP_UNSAFETARGET` | `1` | `:513` |  |
| `PTROP_UNSAFEMASTER` | `2` | `:514` |  |
| `PTROP_NOSAFEGUARDS` | `PTROP_UNSAFETARGET\|PTROP_UNSAFEMASTER` | `:515` |  |

In ZScript, prefer the fields: `tracer = target;` is clearer than `A_RearrangePointers`. Script pointers to
destroyed actors read as null (report 14 §15), so `if (target)` is a valid liveness test for "still
exists"; test `health > 0` for "still alive".

### 14.2 Tids

- `TID` is a read-only int (`actor.zs:167`; C++ `int tid`, `actor.h:1238`). Set it with `ChangeTid(int)`
  (`actor.zs:702`; `vmthunks_actors.cpp:1087-1098`; `p_mobj.cpp:3204-3218`). No range check is made on
  that path: any 32-bit int is accepted, negative included.
- `ChangeTid(0)` or `RemoveFromHash()` (`actor.zs:701`) takes the actor out of the hash.
- A destroyed actor cannot be given a tid (`p_mobj.cpp:3208-3213`).
- `TIDtoHate` (`actor.zs:168`) is the Hexen "hate this tid" target used by `LookForTid`.

### 14.3 Specials and args

- `Special` (int) and `Args[5]` are writable (`actor.zs:164`, `:166`). `A_SetSpecial` and `A_SetArg` are
  small ZScript wrappers (`actor.zs:1051`, `:976`).
- A map thing's special and args are copied in at spawn unless the class set `Args` in its defaults
  (`p_mobj.cpp:6193-6198`).
- `ActivateSpecial(Actor activator, bool death = false)` (`actor.zs:703`; `p_map.cpp:7525-7582`) runs the
  actor's special as the engine does on death or use. `activationtype` (`actor.zs:202`) and the
  `USESPECIAL` / `BUMPSPECIAL` flags decide when the engine does it by itself; values are
  `EActivationFlags` (`constants.zs:397`).
- `A_CallSpecial(special, arg1..arg5)` (`actor.zs:1184`) and `Level.ExecuteSpecial` (`doombase.zs:489`)
  run any line special from script (report 20 §4). The `ACS_Named*` helpers are at `actor.zs:1380-1408`.

### 14.4 User variables

In ZScript a "user variable" is just a field. Declare it in the class and use it. The `user_` machinery
exists for DECORATE and ACS:

- DECORATE: `var int user_name;` or `var float user_name[n];`. Only `int` and `float`; the name must
  start with `user_`; the array size must be a positive constant
  (`thingdef_parse.cpp:374-390`, `:403-430`).
- `A_SetUserVar`, `A_SetUserArray`, `A_SetUserVarFloat`, `A_SetUserArrayFloat` (`actor.zs:1279-1282`,
  deprecated since 2.3; natives `p_actionfunctions.cpp:3086-3174`) set a field **by run-time name**. The
  lookup accepts any non-native, non-private, non-protected, non-static scalar field of the actor's
  class, whatever its name (`p_actionfunctions.cpp:3073-3084`), so they also work on ZScript fields. A
  bad name or an index out of range prints a message and does nothing
  (`p_actionfunctions.cpp:3079-3081`, `:3133-3138`).
- A weapon state whose action touches user variables in an unsafe way has the action removed at run time
  with a console message (`p_pspr.cpp:598-604`).
- `GetCVar(string)` / `GetCVarString(string)` on `Actor` (`actor.zs:948-949`) are the DECORATE-era cvar
  readers; `24_CVARS` has the modern API.

---

## 15. Hard limits

| Limit | Value | Citation |
|---|---|---|
| Actors per level | **no cap found.** Searches: `grep -rniE "MAX_?(ACTORS\|MOBJS\|THINGS\|THINKERS)\b" src` finds nothing. The spawn counter is a 32-bit unsigned (`g_levellocals.h:535`, `actor.h:1369`) | — |
| Stat numbers | 0 to 127; values outside are forced to 127 | `src/playsim/dthinker.h:51`; `dthinker.cpp:803-808` |
| Ticking stat numbers | 32 to 127 | `statnums.h:51`; `dthinker.cpp:147` |
| Mod stat slots | 70 to 90 | `statnums.h:64-65` |
| Tid | any int; 0 means none; hash of 128 buckets | `actor.h:1238`, `:1387`; `g_levellocals.h:513` |
| Args | 5 | `actor.h:1240` |
| Players | 8 | `constants.zs:3` |
| `SpawnID` | 0 to 65535 | `thingdef_properties.cpp:535-539` |
| `DoomEdNum` in DECORATE | up to 32767 | `thingdef_parse.cpp:1107` |
| State duration | -1, or 0 to 32767 tics as written; `A_SetTics` in the state's action sets any `int` | `info.h:106`; `zcc_compile_doom.cpp:1118`, `:1123`; `actor.h:1189`; `p_actionfunctions.cpp:3958-3962` |
| Random duration range | 0 to 65535 above the minimum (field size); the ZScript compiler clamps the minimum to 0..32767 and the span to 0..65535 | `info.h:107`, `:151`; `zcc_compile_doom.cpp:1115-1119` |
| Frames per sprite in a state | 29 (`A` to `]`) | `p_states.cpp:999` |
| Sprite name | exactly 4 characters | `zcc_compile_doom.cpp:1099-1102` |
| 0-tic state chain | 300000 steps, then the actor is destroyed | `p_mobj.cpp:538-548` |
| Numeric state jump offset | 0 to 32767 | `codegen_doom.cpp:891-895` |
| Flag words | nine 32-bit gameplay words, two render words, one bounce word | `actor.h:127-439`, `:453`, `:499`, `:528` |
| `ThruBits` | 32 bits | `actor.zs:100` |
| DECORATE user array size | any positive constant; no upper bound in the parser | `thingdef_parse.cpp:403-430` |
| `Default` property list arguments | 20 names for `VisibleToPlayerClass`; 1 to 5 ints for `Args` | `thingdef_properties.cpp:1148`, `:707` |
| Speed per tic | 5000 units on the length of the full 3D velocity, clamped at the top of horizontal movement (report 26) | `p_mobj.cpp:2107-2111` |
| `FriendlySeeBlocks` default | 10 cells = 1280 units | `actor.zs:474` |
| `RoughMonsterSearch` / `LookForEnemies` range | in cells of 128 units | `p_maputl.cpp:1705-1706`; `p_blockmap.h:46` |

---

## 16. Netplay and save games

- **Everything in this report is play-scope state** and must change identically on every machine. The
  rules are in `22_NETPLAY_SYNC` §12. The traps specific to this area:
  - The VR fields and `AttackDir` / `OffhandDir` are local frame data (`hw_vrmodes.cpp:438-445`). In a
    netgame the owner's pawn is also re-simulated by prediction. Do not let them decide play-scope
    results without the patterns of `22_NETPLAY_SYNC` §7. `LineAttack`, `SpawnPlayerMissile`,
    `SpawnSubMissile`, `AimLineAttack` and `SXF_RELATIVETOWEAPON` read them inside the engine (§11, §13).
  - `CheckSight` on an invisible target and `FindUniqueTid(0)` draw random numbers (§11.5, §10.2).
  - `CheckIfSeen` / `CheckSightOrRange` depend on each player's camera (§11.6).
  - Iteration **order** is deterministic (it follows link and creation order, which are play state), so
    "first match" logic is sync-safe as long as it runs on every machine.
  - A predicting player's `Tick` skips inventory `DoEffect`, sector actions and the state countdown
    (`p_mobj.cpp:4003`, `:4350-4353`, `:4452-4456`).
- **Saves.** Thinkers and actors are written list by list (`dthinker.cpp:312-322`); stat number, state,
  flags, tid and pointers come back. `BeginPlay` and `PostBeginPlay` do not run on load; `OnLoad` does
  (`dthinker.cpp:776-784`). An actor flagged `NOSAVEGAME` is not written and pointers to it load as null
  (`thingdef_data.cpp:416`; `dobjgc.h:26`). Iterator objects and `LineTracer` objects held in fields are
  ordinary objects; whether their native state survives is in `23_SAVEGAMES` §4. The VR fields are not
  saved (`23_SAVEGAMES` §9): on the first tic after a load no frame has been rendered yet, so they do
  not hold a pose; that report says what they hold instead.
- **Replacement after a mod update**: a save stores class names, so removing a replacing class changes
  what loads (`23_SAVEGAMES` §8).

---

## 17. Quest standalone cost (from the code, not measured)

The playsim runs on one thread at 35 tics per second; the renderer then draws two eyes. Everything below
is CPU work per tic on that thread. Nothing here was timed on a device.

**Per-tic cost of one idle actor** (standing still on a floor, state with `tics -1`, no inventory), read
from `p_mobj.cpp:3910-4537`:

| Work | Lines (`p_mobj.cpp` unless named) | Scales with |
|---|---|---|
| One VM virtual call if the class (or a parent) overrides `Tick` in script; a direct C++ call otherwise | `dthinker.cpp:900-909` | — |
| Interpolation reset, once per actor, before the loop | `p_tick.cpp:155-162` | all actors |
| Flag tests for trails, pulse, stealth, bots | `:4041-4146` | constant |
| Scroller test: only when the actor is flagged as inside a scroller sector | `:4151` | sectors the actor touches |
| Slope test: a floor-plane lookup when solid and on the floor | `:4288-4296` | constant |
| `P_XYMovement`: runs its wind and clamp tests, then returns because nothing moves | `p_mobj.cpp:2051-2151` | constant |
| On the floor with no vertical speed: `Crash()`, a few flag tests | `:4441-4446`; `p_mobj.cpp:7844-7851` | constant |
| Portal transition test | `:4448`; `p_mobj.cpp:3860-3878` | constant without portals |
| Water level update | `:4450` | 3D floors in the sector |
| Render sector list update | `:4480` | constant when not moved |
| Special sector, 3D floor and terrain damage tests | `:4482-4496` | 3D floors in the sector |
| State countdown: skipped at `tics -1`; then the respawn test, which returns at once for non-monsters | `:4498-4517` | constant |
| A second walk over all actors after the loop, for light rebuilds and trail particles | `dthinker.cpp:125-142`, `:162` | all actors |

So an idle actor is not free: roughly a dozen branches, two or three function calls and two extra
list visits per tic. **What scales with actor count:** the tick loop itself, the two extra all-actor
walks, every `ThinkerIterator` and `CheckProximity`, and the length of sector and blockmap lists that
movement and traces walk.

**Ways to make an actor cheaper, in order of effect:**

| Technique | What it removes | Cost of using it | Citation |
|---|---|---|---|
| Park it in a stat number below 32 | all of `Tick` | it stops animating and moving; still drawn, still hit by traces if in the blockmap | `dthinker.cpp:147`; `10_TIME` §2.7 |
| `+NOINTERACTION` | steps 5 to 13 of §7.2 (physics, inventory effects, sector tests before the state countdown) | no collision, no gravity; leaves the blockmap, so block searches and traces miss it | `p_mobj.cpp:3964-3998` |
| `+NOBLOCKMAP` | blockmap relink on every move; presence in every block search and trace | cannot be hit or found by block searches | `p_maputl.cpp:508`, `:331` |
| State `tics -1` | the per-tic state step | no animation | `p_mobj.cpp:4498` |
| No script `Tick` override | one VM entry per actor per tic | — | `dthinker.cpp:900-909` |
| Use a `VisualThinker` or particles for pure effects | the whole actor | no collision, no states | `12_MODEL_LOOKS` §13 |

**Cost of each search, per call:**

| Call | Work | Rule of thumb |
|---|---|---|
| `ThinkerIterator` (default lists) | every thinker in lists 32 to 127 | once per tic from one place is fine; never per actor |
| `ThinkerIterator` (one `STAT_USER` list) | only that list | S |
| `ActorIterator` | one of 128 tid chains | S |
| `BlockThingsIterator` | cells in the box × actors per cell | S below radius ~256; M in crowds or at radius 1024 |
| `BlockLinesIterator` | cells in the box × lines per cell | S to M; dense geometry costs |
| Sector list walk | actors centred in one sector | S |
| `CheckProximity` / `CountProximity` | every actor, plus a sight check each with `CPXF_CHECKSIGHT` | M alone, L per actor per tic |
| `LookForMonsters` | every actor | M |
| `LookForEnemies` | up to 21 × 21 cells at the default range | M |
| `LineTrace` / `LineTracer` / `LineAttack` | cells along the ray × (lines + actors) per cell; plus one VM call per reported hit for `LineTracer` | S each; a 4096-unit ray crosses about 32 cells |
| `CheckSight` | one bit test when the reject table rules it out; else a line walk between the two | S to M |
| `AimLineAttack` | like a trace, but it examines every actor in the vertical window | S to M |
| `Spawn` + destroy | allocation, link into sector and blockmap, floor search, later a collector pass | S each; hundreds per second add GC work (report 14 §18) |

**Scaling example, by arithmetic only.** 300 monsters each calling `CheckProximity` once per tic is
300 × 300 = 90000 candidate tests per tic. The same question asked with a `BlockThingsIterator` of radius
256 is 300 × (16 to 25 cells × the few actors in each). One `ThinkerIterator` pass that builds an array,
shared by all 300, is 300 steps.

**Quest-specific code in this area:** none that changes the costs. The haptic calls inside `LineAttack`
and `SpawnPlayerMissile` (`p_map.cpp:4764-4775`, `p_mobj.cpp:7551-7561`) go to the VR mode object; on the
Quest build its `Vibrate` calls the wrapper's `QzDoom_Vibrate`
(`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:755-758`;
`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:392`). Report 21 traces the rest of that path.
They are a few calls per shot.

---

## The walls (what needs an engine change)

| Wall | Missing piece | Best stock workaround |
|---|---|---|
| A new actor flag in the engine's own flag words | the tables are static C++ arrays (`thingdef_data.cpp:115-422`) | `flagdef` on your own class backed by your own int field (report 14 §10) |
| Setting `DoomEdNum` / `SpawnID` / `ConversationID` in a ZScript class | info properties are skipped in ZScript (`zcc_compile_doom.cpp:747`; `thingdef.h:272`) | MAPINFO `DoomEdNums` / `SpawnNums` / `ConversationIDs` (§13.4) |
| Writing `bNOBLOCKMAP` / `bNOSECTOR` directly | read-only for non-engine code (`thingdef_data.cpp:77`, `:121-122`; `codegen.cpp:190`) | `A_ChangeLinkFlags` (`actor.zs:1068-1074`) |
| Creating an actor with `new`, or an actor that is not a thinker | `codegen_doom.cpp:1023-1027` | `Actor.Spawn`; for data-only objects use a plain `Object` or `Thinker` subclass |
| A per-class index for `ThinkerIterator` | `Next` tests every thinker (`dthinker.cpp:1012-1023`) | your own array, a tid, or a private `STAT_USER` list (§9.4, §10.1) |
| A true distance-limited actor query | `BlockThingsIterator` returns whole cells (`p_maputl.cpp:976-1053`) | filter by distance yourself (§10.3) |
| Finding `NOBLOCKMAP` actors by area | they are not in any cell (`p_maputl.cpp:508`) | sector list if they are not also `NOSECTOR`; else `ThinkerIterator` or your own list |
| A thick trace (swept box, sphere, capsule) | `Trace` is a ray against boxes (`p_trace.cpp:679-712`); no other query is exported | several parallel `LineTrace`s; or a ray plus a `BlockThingsIterator` around the hit; or a real projectile actor moved with `TryMove` (`01_MELEE` §3.4, §3.5) |
| Rotated or non-square collision | the box test reads no angle (`00_CAPABILITIES` §3.2) | `CanCollideWith` to carve a shape out of the box (`07_SHIELDS_PARRY` §4) |
| `LineTrace` from the hand with side or forward offsets | start accumulates on an unset vector (`p_map.cpp:5181`, `:5219-5241`) | compute the start point in script from `AttackPos` and use `TRF_ABSPOSITION`, with angles from `AttackDir` |
| A VR `LineAttack` that fires from the body | the hand override has no off switch (`p_map.cpp:4784-4800`) | `LineTrace` (body) to find the victim, then `DamageMobj` |
| An aim pitch from `AimLineAttack` in VR | the result is replaced by the pawn's pitch (`p_map.cpp:4646-4651`) | read `pLineTarget.linetarget` and compute the pitch with `PitchTo` (`actor.zs:889`) |
| More than 128 ticking order slots, or ticking a thinker twice per tic | `MAX_STATNUM` 127 (`dthinker.h:51`); one `Tick` per pass (`dthinker.cpp:598-624`) | call your own update from `Tick` as often as needed |
| An unlimited 0-tic state loop | 300000-step guard (`p_mobj.cpp:538-548`) | put long loops in a function, not in states |
| Making `ignorerestricted` do something | parameter unused (`p_maputl.cpp:1065-1086`) | none needed; filter results |

---

## Not settled

| # | Question | Why the source did not settle it | What would settle it |
|---|---|---|---|
| 1 | What does `LineTrace` with `TRF_USEWEAPON` and a non-zero `offsetforward` actually start from on the Quest build? | `startpos` is a default-constructed vector there (`p_map.cpp:5181`; `src/common/utility/vectors.h:359` is a defaulted constructor), so its content is whatever is on the stack | In headset: trace with `offsetforward` 16 and draw a marker at `data.HitLocation`; compare with offset 0 |
| 2 | The same for `LineAttack` with non-zero offsets from a VR player (`p_map.cpp:4872`, `:4888-4910`) | same reason | fire `A_FireBullets`-style attacks that pass a spawn offset and watch the puffs |
| 4 | Does a nested line search really make an outer `BlockLinesIterator` repeat lines? | inferred from the shared `validcount` (`p_maputl.cpp:603`, `:695-699`); not run | count results of one iterator with and without a `CheckSight` call inside the loop |
| 5 | How expensive is one idle actor's `Tick` on Quest 2 / Quest 3 in microseconds, and how many idle actors fit in a 1 ms budget? | cost table is from code reading | spawn 500, 1000, 2000 idle `RSCrate`s and read the `think` stat (`dthinker.cpp:1054-1059`) or `profilethinkers` (`dthinker.cpp:833-881`) on device |
| 6 | Cost of one `ThinkerIterator` pass per 1000 actors on device | same | the same test with a pass per tic |
| 7 | Is the reject table empty on typical modern maps, making every `CheckSight` a full walk? | depends on the map's lumps (`g_levellocals.h:417-425`) | `stat sight` on the target maps (`p_sight.cpp:946-953`) |
| 8 | In `A_SpawnItemEx` with `SXF_RELATIVETOWEAPON`, is the sign of the roll and of `yofs` what a right-handed player expects? | the math is at `attacks.zs:468-532` but the controller matrix convention is not derivable without the device | spawn a marker with `yofs` 8 from each hand |
| 9 | Does a script `OnDestroy` run for actors destroyed at level exit, and in what order relative to event handlers' own teardown? | `DestroyAllThinkers` destroys list by list (`dthinker.cpp:276-297`); the level-exit sequence around it is report 15 / 30 territory and was not traced here | log from `OnDestroy` and from `WorldUnloaded` |

Rows 3 and 10 of the first draft were settled from the source in verification: §9.4 (the `new` message) and
§3.4 (dummy flag names in ZScript).

---

## Conflicts with other reports

| # | Other report says | This report found | Citations |
|---|---|---|---|
| 1 | `_BASELINE_FACTS.md` §1: "This is the whole list. There is nothing else", with `Actor.OffhandDir` at `actor.zs:859` and no row for a script `AttackDir` (it cites only the C++ pointer `actor.h:1659`) | `AttackDir` is declared in script too, one line above | `actor.zs:858`; native `p_actionfunctions.cpp:5694-5702` |
| 2 | `_BASELINE_FACTS.md` §1 and `00_CAPABILITIES` §1 describe `OffhandDir` as a direction ("vector3") | The script binding returns `(yaw degrees, pitch degrees, 0)`, not a unit vector | `p_actionfunctions.cpp:5701`, `:5711`; used that way at `attacks.zs:489-490` |
| 3 | `_BASELINE_FACTS.md` §1 lists the VR surface as fields and one function | The fork also adds script-visible constants: `TRF_ISOFFHAND`, `TRF_USEWEAPON`, `LAF_ISOFFHAND`, `ALF_ISOFFHAND`, `SXF_RELATIVETOWEAPON` change engine behaviour; `FPF_ISOFFHAND` is declared but never read (and more outside this report's area: `RGF_ISOFFHAND`, `CVF_RELATIVETOWEAPON`, `PSP_OFFHANDWEAPON`, the `BT_OFFHAND*` buttons and `WF_OFFHAND*` weapon states) | `constants.zs:962-963`, `:946`, `:933`, `:130`, `:327`; diff against upstream 4.14.2 |
| 4 | `01_MELEE` §3.4 table: `LineTrace` with `TRF_USEWEAPON \| TRF_ISOFFHAND` gives "auto hand origin + direction" (`p_map.cpp:5185-5200`) | True only with both offsets zero. With a non-zero offset the hand origin is not applied at all | `p_map.cpp:5215-5241` |
| 5 | `01_MELEE` §3.4 table row "Hits: first only" for `LineTrace` | Agrees. Added detail: by default it is the first **shootable** actor; non-shootable solids are passed unless `TRF_SOLIDACTORS` / `TRF_ALLACTORS` | `p_map.cpp:5249-5250` |
| 6 | `15_EVENTS` §5.2 gotcha: "`WorldThingSpawned` is one tic late for anything spawned outside the thinker loop (for example from `WorldTick` or `NetworkProcess`)" | Same tic. Such a spawn is linked into a fresh list before `RunThinkers` starts, and the fresh pass gives it `PostBeginPlay`, `WorldThingSpawned` and its first `Tick` in that tic, after all older thinkers (§7.1). Only spawns after `RunThinkers`, or while paused, wait a tic | `p_tick.cpp:166-173`; `g_levellocals.h:427-435`; `dthinker.cpp:83-86`, `:152-160`; `p_mobj.cpp:5148-5152` |
| 7 | `28_GAMEPLAY_CLASSES` §2.3 and §7.6 `Weapon.UseRange`: "the native reads the **offhand** weapon's value, else 48"; the main hand's read is listed as not settled | Both hands are read: main hand at `p_map.cpp:6176` and `:6297`, offhand at `:6185` and `:6306`, and only when `use_mode` is above 0 (default 0) | `p_map.cpp:105`, `:6168-6187`, `:6289-6308` |


Apart from row 6, no conflict was found with `14`, `15`, `22` or `23` on the points this report shares with
them (spawn event order, `new` on thinkers, the null `AttackDir` pointer, VR fields in saves). `26_PHYSICS`
agrees on the `Tick` order, the 5000 clamp and the `NOINTERACTION` path. Those were re-read
against the source lines cited here.
