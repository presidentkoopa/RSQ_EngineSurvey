# 11 — THE COMPANION: a second marine on stock QuestZDoom 17.3

**What this is.** The survey applied to one question the owner asked on 2026-12-23: can a companion be
built on stock QZD 17.3 out of three existing things (an objective system, a nav mesh library, and RSQ
Avatar), and what would make it "someone i expect to be reliable across any map"?

**Status.** Research, then eight of its open questions run on the rig the same night (§7a). No pack exists. The
text below is as first written, **nothing compiled, nothing run**, except where a line says "measured". No file in
any existing mod was changed. The build plan for a lane is in RSQ_UBQSeries [`Companion/docs/BUILD_BRIEF.md`](https://github.com/presidentkoopa/RSQ_UBQSeries/blob/main/Companion/docs/BUILD_BRIEF.md).

**Target (owner, 2026-12-23).** "QZD for now." "target pcvr i9 9900kf 3080ti." So: stock QuestZDoom 17.3,
the PC build on SteamVR, ZScript and lumps only.

**Sources, exactly.**

| What | Read at | How it is cited |
|---|---|---|
| This survey | `RSQ_EngineSurvey` `78f04fb`, `QZD_17.3/surveys/` | report number and section, e.g. `20 §4.2` |
| The engine | **not re-opened for this note.** Every engine `path:line` below is copied from the survey report named beside it | `path:line` (via `NN §x`) |
| zdoom-pathfinding ("ZNav") | `github.com/disasteroftheuniverse/zdoom-pathfinding` `951884b` (2026-01-15) | paths inside `dist/ZSCRIPT/` |
| Vortex's Universal Objective System ("VUOS") v0.4.0 | the pk3 the owner supplied 2026-12-23 | paths inside the pk3 |
| RSQ Avatar | `RSQ_UBQSeries` `e885f121d` (2026-12-23 02:47), `Avatar/` | paths inside `Avatar/` |
| zdoom-navmesh-generator | its GitHub README only (a stored copy dated 2026-12-12); its code was not read | named as "generator README" |

Anything not in one of those rows is marked **ASSUMED** or **not settled**, with the test that settles it (§7).

---

## 0. THE ANSWER

### 0.1 In one paragraph

Yes. The three parts are the three layers of an agent: VUOS says **what to want**, a route finder says
**how to get there**, and the Avatar's limb solver is **a body to do it with**. No wall in the survey stands
on the path. But the nav mesh library cannot be the base of "any map": its meshes are made offline, one map
at a time, and it has no doors, lifts or teleporters. Reliability has to come from somewhere that needs no
per-map data. The design in §3 gets it from three things the engine does give every map: **the player's own
trail**, **a graph of the map's lines built at load**, and **a catch-up teleport that cannot fail**. The
mesh becomes an optional upgrade, not a dependency.

### 0.2 Go / no-go

| # | Capability | Verdict | Where |
|---|---|---|---|
| 1 | Companion as a scripted engine bot (a real player slot) | **WALL**: no script hook into bot thinking; needs a loose `bots.cfg` | §2.1 |
| 2 | Companion as a friendly actor with its own script brain | BUILDABLE | §2.1 |
| 3 | Walk it like a player: steps, drop-offs, slides along walls, no tunnelling | EXISTS (velocity movement, three flags) | §2.2 |
| 4 | Open doors, call lifts, use teleporters, test locks | EXISTS | §2.3 |
| 5 | Know which line the **player** just used | EXISTS (`WorldLineActivated`) | §2.3 |
| 6 | Read the map's sectors and lines to build a graph at load | EXISTS | §2.4 |
| 7 | Read subsectors (a true convex mesh from the map itself) | not in the script API the survey lists | §2.4 |
| 8 | Never block the player | EXISTS (`CanCollideWith`) | §2.5 |
| 9 | Shots that start at its own gun | EXISTS (script picks the origin) | §2.6 |
| 10 | Follow the player to the next map | BUILDABLE (state on an inventory item, respawn on entry) | §2.7 |
| 11 | Survive save and load with a rebuilt graph | BUILDABLE, with one trap (map handlers get no `WorldLoaded` on a load) | §2.8 |
| 12 | Show objectives on the world in the headset from `Screen` | **WALL**; the companion itself is the answer | §2.10 |
| 13 | Use a ZNav mesh where one exists | BUILDABLE after four fixes | §4 |
| 14 | A mesh for every map on QZD | **not available**: offline generator, UDMF only by its README | §1.2 |
| 15 | Wear the Avatar's 3D body | BUILDABLE after the Avatar's solve is lifted off `consoleplayer`; not part of the first build | §5 |

---

## 1. The three parts, as read

### 1.1 VUOS: the goals

- **Every objective can carry world positions.** `VUOS_ObjectiveData` has `waypointPos`
  (`UniversalObjectiveDataAndContainer.zs:27`), parallel position arrays (`:35`) and `trackedActors` for
  things that move (`:38`), plus `isPrimary` and `requiredToComplete` (`:21-22`).
- **It fills them on any map with no authoring.** `VUOS_AutoObjectives` scans for keys
  (`AutoObjectives.zs:338`), puzzle items (`:438`), bosses (`:523`), exit lines (`:655`) and secret exits
  (`:703`). Exits are found by reading `level.Lines` for the exit specials (`:1344-1352`).
- **Its state is reachable.** Objectives live in an array on an event handler
  (`UniversalObjectiveHandler.zs:18`), found through `GetSetupHandler()` (`:101`), with virtual callbacks
  for completion (`:38`).
- **It has no order.** It lists "red key" and "exit" side by side. Which comes first is not in its data.
- **Version.** `version "4.2.0"` (`ZSCRIPT.txt:1`); no `Map<>`, `foreach` or function pointers anywhere in
  it (search of the pk3). MIT licence.

### 1.2 ZNav: the routes

- **What it does.** A* over polygons with a binary heap, then a funnel pass for a smooth route.
  `ZNavMesh.FindPath(GroupID, startPos, endPos, route)` takes plain positions (`ZNAV/ZNavMesh.zs:302`), so a
  caller does not have to inherit `ZNavAgent`.
- **The mesh is a file.** It is read from `MODELS/NAV/<map>.json` (`ZNAV/ZNavParser.zs:32-33`, `:44-45`).
  A map with no file gets no navigator, and the agent falls back to chase-like movement
  (`ZNAV/ZNavAgent.zs:375-380`).
- **The file is made offline.** The generator README describes a Node.js app driven from a browser, one
  level at a time, and names UDMF only. Off-mesh connections are on its to-do list. How it treats a closed
  door sector is **not settled** (its code was not read).
- **Groups are islands.** "Agents cannot pathfind across groups" (`ZNAV/ZNavMesh.zs:551`). An agent's group
  is set once when it subscribes (`ZNAV/ZNavAgent.zs:527`). `NavTeleport`, `NavPlatform` and
  `NavAction` are empty classes (`ZNAV/ZNavHelper.zs:257`, `:222`, `:207`).
- **Version.** `version "4.0"` (`ZSCRIPT.ZS:8`). MIT licence. The README's own badges say "WIP" and
  "concept".

### 1.3 RSQ Avatar: the body

- **The limb solver is pure maths.** `RSQAV_Limb.Solve(root, target, hint, s, twist)`
  (`zscript/rsqav/math.zs:193`) turns a shoulder, a wrist and an elbow hint into two bone orientations.
  Nothing in it reads a headset.
- **The legs are already synthetic.** The gait runs off how far the pawn moved since last tic
  (`zscript/rsqav/handler.zs:1097-1105`).
- **So the tracked inputs are few:** where the eyes are, head yaw and pitch, body yaw, two wrist poses.
- **The wiring is one player's.** The tic reads `players[consoleplayer]` (`handler.zs:594`, `:634`), keeps
  one `parts[P_COUNT]` array (`:67`), and culls by the wearer's own view (`:765`).
- **Fifteen rigid MD3 actors**, about 20,000 triangles, 70 to 110 microseconds of script a tic on the test
  machine (`Avatar/README.md:123-125`).

---

## 2. What the engine gives a companion

### 2.1 An actor, not a bot

Bots are compiled in and are real player slots: a thinker writes the slot's ticcmd each tic
(`src/playsim/bots/b_think.cpp:59-63`, via `30 §17`). Two things rule them out. Bot definitions come from a
loose `bots.cfg` that a mod archive cannot supply (`b_bot.h:32`, `b_game.cpp:514-531`, via `30 §17`). And
"there is no script hook into bot thinking: **scripting a bot's brain is a WALL**"; the script-side `Bot`
class has one field (`botstuff.zs:27-30`, via `30 §17`). The survey's own advice: "make AI companions as
ordinary friendly monsters."

`+FRIENDLY` (`thingdef_data.cpp:143`) changes which damage factor applies and whether a hit monster fights
back at a friend (`p_interaction.cpp:1187-1191`, `:971-972`, via `28 §12`). The survey **did not trace** the
monster AI bodies (`28 §12`), so how `A_Chase` treats a friendly is unknown. The design does not use
`A_Chase`.

### 2.2 Moving like a player

| Need | Engine | Citation |
|---|---|---|
| Move with collision, steps and portals | `TryMove(newpos, dropoff, ...)`; a real move, or `CheckMove` for the tests alone | `actor.zs:831-832` (via `13 §12`) |
| Move by velocity instead | `P_XYMovement` splits the move into steps no longer than `radius - 1`, each a full `P_TryMove` | `p_mobj.cpp:2166-2227` (via `26 §6`) |
| Fall off ledges as a player does | velocity movement passes `dropoff = true`; `PlayerPawn` has `+DROPOFF` | `p_mobj.cpp:2227`, `player.zs:108` (via `26 §10.1`) |
| Slide along walls | a non-missile with `+SLIDESONWALLS` slides; anything else stops dead | `p_mobj.cpp:2254-2334`, `:2398-2402` (via `26 §7`) |
| Cross monster-blocking lines | `ML_BLOCKMONSTERS` stops non-missiles without `+NOBLOCKMONST`; the player has that flag | `actorinlines.h:226-233`, `player.zs:118` (via `26 §12.3`) |
| Step and drop limits | `MaxStepHeight`, `MaxDropoffHeight` are writable; defaults 24 | `actor.zs:233-235`, `:422-424` (via `26 §4.1`) |
| Match the player's box | `A_SetSize(radius, height)` | `actor.zs:1314` (via `13 §6.2`) |
| What stopped it | `BlockingLine`, `MovementBlockingLine` (kept from the tic's velocity move), `BlockingMobj` | `actor.zs:205-210`, `p_mobj.cpp:2231` (via `26 §11.4`) |
| Smooth at headset refresh | position is interpolated for every actor; angles only with `+INTERPOLATEANGLES` | `actor.h:1488-1492`, `hw_sprites.cpp:917-920` (via `26 §1` fact 9) |
| Place it outright | `TeleportMove`, `Teleport(pos, angle, flags)`, `SpawnTeleportFog` | `actor.zs:872`, `:794`, `:773` (via `13 §12`, `§6.2`) |

**Consequence.** A companion with `+DROPOFF +NOBLOCKMONST +SLIDESONWALLS`, the player's own radius, height
and step, moved by setting its velocity, goes where the player goes by the player's own rules. That is the
whole basis of trail following (§3.2).

A successful move also fires the line specials it crosses (`p_map.cpp:2732-2773`), and a failed one fires
push specials if the actor has `+CANPUSHWALLS` (`p_map.cpp:2833-2859`, both via `26 §10.1`). `Monster` is a
flag bundle (`thingdef_properties.cpp:1056`, via `13 §4`); the survey does not list what is in it.
**Measured (§7a, N4):** it sets `SOLID`, `SHOOTABLE`, `COUNTKILL`, `ISMONSTER`, `CANPUSHWALLS`, `CANUSEWALLS`,
`ACTIVATEMCROSS` and `CANPASS`. The companion should not take the bundle; it should set its flags one by one (§3.5).

### 2.3 Lines: doors, lifts, switches, teleporters, locks

| Need | Engine | Citation |
|---|---|---|
| Run a line's own special as a player would | `Line.Activate(activator, side, type)`: the normal activation tests, the events, the switch texture | `mapdata.zs:239`, `p_spec.cpp:162-197`, `:219-226` (via `20 §4.2`) |
| ...and its cost | a successful non-repeatable activation **clears the line's special** | `p_spec.cpp:186-188` (via `20 §4.2`) |
| Run any special directly | `Level.ExecuteSpecial(special, activator, linedef, lineside, a1..a5)`; any actor; "does not touch the line" | `doombase.zs:489`, `p_lnspec.cpp:4013-4027` (via `20 §4.2`) |
| Read what a line does | `special`, `args[5]`, `activation`, `flags`, `locknumber`, `frontsector`, `backsector` | `mapdata.zs:213-223` (via `20 §6`) |
| Name specials without numbers | every special name is an integer constant in ZScript | `codegen_doom.cpp:299-312` (via `20 §1` fact 2) |
| Sectors a tag points at | `Level.CreateSectorTagIterator(tag, line)`; `Next()` returns an index, negative at the end | `doombase.zs:540`, `mapdata.zs:674` (via `20 §6-7`) |
| Test a lock | `Actor.CheckKeys(locknum, remote, quiet)`; lock 0 or less always opens | `actor.zs:710`, `a_keys.cpp:478` (via `13 §6.2`, `28 §4.4`) |
| Is a door or lift moving, and which way | `Sector.floordata` / `ceilingdata`, `PlaneMoving`; `Door.m_Direction`, `m_TopCountdown` | `mapdata.zs:374-375`, `:504`; `doombase.zs:739`, `:745` (via `20 §6-7`) |
| **Know what the player just used** | `WorldLineActivated` fires when a special reported success, with `ActivatedLine`, `ActivationType` and `Thing` | `p_spec.cpp:183` (via `15 §5.5`); the fields and where each is filled are the table in `15 §2.3` |

The special families that matter are all in the survey's table (`20 §4.1`): `Door_Open`, `Door_Raise`,
`Door_LockedRaise`, `Generic_Door`; `Plat_DownWaitUpStay` and its `Lip` form; `Teleport`, `Teleport_NoFog`,
`Teleport_Line`; `Exit_Normal`, `Exit_Secret`, `Teleport_NewMap`, `Teleport_EndGame`.

**Doom-format maps need no second code path.** Their specials go through a translator at load
(`maploader.cpp:2955-2973`, via `20 §2`). **Measured (§7a, N3):** at run time a Doom-format line carries the
same special numbers a UDMF line would, with its args.

A special called by name gets a null line; "doors on the line's back sector, for one" need the real `Line`
passed through `Level.ExecuteSpecial` (`20 §4.2`, gotchas).

### 2.4 The map as data

`Level.Sectors`, `Level.Lines`, `Level.Sides` and `Level.Vertexes` are native arrays, fixed once the level
has loaded; indexing and `Size()` only (`doombase.zs:418-421`, via `20 §1` fact 1). A sector knows its lines
(`Sector.lines`, `mapdata.zs:402`), its centre (`centerspot`, `:366`), its index (`sectornum`, `:486`), and
its planes' height at a point (`SecPlane.ZatPoint`, `mapdata.zs:271`). `Level.PointInSector`
(`doombase.zs:514`) gives the sector at a position, and `Level.GetChecksum()` (`:535`) names the map.

**Subsectors do not appear in the script API the survey lists** (`20 §6-7`; the word occurs only in the
rendering, effects, save and cost reports). So a mesh cannot be lifted out of the map's own BSP from script.
What can be built is a graph of **sectors joined by two-sided lines**. Sectors are not convex, so that graph
says which doorway comes next, not how to cross the room. §3.3 deals with that.

### 2.5 Never in the way

`CanCollideWith(other, passive)` (`actor.zs:562`) is asked on the mover and then on the other actor, and the
move passes "if either says no" (`p_map.cpp:1511-1515`, via `26 §12.1` row 12). A companion that answers no
for player pawns never plugs a doorway, in either direction. Collision is an axis-aligned square that cannot
be rotated (`p_map.cpp:1418-1420`, via the folder README).

### 2.6 Shooting

The engine replaces an attack's origin with a hand only "when `OverrideAttackPosDir` is true"
(`28 §6.1`), and that flag is written by the renderer for the camera's player only
(`hw_vrmodes.cpp:432-446`, via `30 §17`); it is read-only to script (`actor.zs:276`, via `27 §4.1`). A
companion's shots therefore start exactly where its own code puts them. `LookForEnemies`, `CheckSight` and
`HitFriend` are script-callable (`actor.zs:869`, `:806`, `:809`, via `28 §2.12`). `DamageMobj` is
`native virtual`, so "one override sees every hit on the class" (`actor.zs:801`, via `13 §6.1`).

### 2.7 Changing maps

Only living pawns and their inventory travel (`g_level.cpp:1598-1634`, via `30 §5.2` step 20). The map's
`EventHandler` and every other actor are destroyed with the map or frozen into its hub snapshot
(`30 §5.3`). So the companion's lasting state (health, what it carries, its mode) belongs on an inventory
item the player holds, with `Inventory.InterHubAmount` set so the between-maps strip leaves it
(`player.zs:2347-2360`, via `30 §5.4`), and the actor is spawned again on entry.

A hub re-entry restores the old map's snapshot, companion actor included (`30 §5.2` step 23). The spawn code
must find one that already exists before making another.

### 2.8 Saves and loads

- Every non-`transient` script field of a saved object is written, by name (`symbols.cpp:389-405`, via
  `14 §1` fact 10). Arrays cost one JSON value per element (`types.cpp:2292-2301`, via `23 §12`).
- Only objects reachable from the level are written (`serializer.cpp:1274-1291`, via `23 §1` fact 2). A plain
  data object is saved if, and only if, a saved object points at it (`23 §6.1`).
- **A map `EventHandler` gets no `WorldLoaded` on a game load.** A static handler does, with `IsSaveGame`
  (`g_level.cpp:1525-1527`, `events.cpp:662`, `:1753-1754`, via `23 §5.2`). `PlayerEntered` does not fire on
  a load either.
- A map is autosaved on entry (`g_level.cpp:1531-1535`, via `30 §5.2` step 26), so save cost is paid on
  every map, not only when the player asks.

**Consequence.** Anything rebuilt from the map (the line graph, a parsed mesh) should be `transient` and
built **lazily**: "if it is null, build it". That one rule covers a new map, a hub return and a load, and
needs no hook at all.

### 2.9 Two ways to lose the session

- "A runtime error does not skip one call. It ends the game session": a null access, a bad array index or a
  division by zero drops the player to the console (`d_main.cpp:1338-1343`, via `14 §1` fact 9).
- There is no instruction limit and no call-depth counter: "an endless loop hangs the game" (`14 §15.1`).

Every search loop needs its own cap, and every pointer that came from the map or another mod needs a null
test before use.

### 2.10 What the headset shows

Draws from `RenderOverlay` land on the head-locked HUD quad (`shared_sbar.cpp:1234`, via `19 §4.1`). "World-
anchored 2D (a label over a monster) from `Screen`" is a **WALL** (`19 §0` row 25). `Screen.Dim` leaves the
quad and covers part of the whole view (`19 §4.3`). VUOS's list and compass would show on the quad; its
on-screen waypoint diamonds cannot sit on the world, and its two `Screen.Dim` calls
(`ObjectiveCompass.zs:141`, `ObjectiveAutomapOverlay.zs:212`) would spill. The diegetic waypoint, a marine
who walks ahead and waits, is not a nicety here; it is the only route that works.

### 2.11 Cost on the owner's PC

The survey's cost report is Quest-first. What carries over to PC: tics and the frame share one loop on one
thread (`d_main.cpp:1314`, `:1317-1320`, via `25 §1` fact 1), and actors past 2000 units, models included,
are not drawn by default (`gl_sprite_distance_cull`, `hw_sprites.cpp:763-776`, via `16 §2.6`). What does not:
the Quest build has no JIT; on x86-64 the JIT is a build option (`CMakeLists.txt:223-225`, via `14 §15.4`).
Whether the owner's PC binary has it is **not settled**; `vm_jit` in the console answers it. Either way one
companion is small beside a 9900KF: a route search a second, one body's limb solves, a few traces a tic.

---

## 3. "RELIABLE ACROSS ANY MAP": the design that follows

### 3.1 What reliable has to mean

Not "always finds the best path". On an arbitrary map that cannot be promised by anything, mesh included.
It has to mean four things that can each be tested:

1. **Never lost.** After any separation it is back beside the player within a bounded time.
2. **Never in the way.** It cannot block the player or stand in the player's face.
3. **Never changes the map's outcome.** It cannot press what can only be pressed once, cannot exit the
   level, is not a kill, an item or a secret.
4. **Never ends the session.** No script abort, no hang, on any map, any mod order.

### 3.2 Three sources of route, weakest assumption first

| Source | Needs from the map | Good for | Fails when |
|---|---|---|---|
| **A. The player's trail** | nothing | following, anywhere the player has been | the player went somewhere one-way, or the companion strayed far from the trail |
| **B. The line graph** | sectors and lines (every map has them) | moving on its own: rejoining the trail, flanking, leading to a goal | 3D floors, polyobjects, portals, cluttered non-convex rooms |
| **C. A baked ZNav mesh** | a JSON file for that map | smooth, exact routes on the maps that have one | no file; doors and lifts between groups |

**A is the floor.** The player walked it with the same box and the same movement rules (§2.2), so the
companion fits. Crumbs are dropped as the player moves; a jump too far for one tic is a teleport and is
recorded as one (the Avatar already uses that test: "a teleport is not a stride",
`zscript/rsqav/handler.zs:1098`). With `WorldLineActivated` (§2.3) each crumb can also carry **the line the
player used there**, so the companion can do at that spot what the player did: no knowledge of the map's
logic needed.

**B makes it more than a follower.** Built once per map on first use: one node per two-sided line, joined
when two lines bound the same sector. Whether a crossing is passable is asked **at search time** from the
planes as they are now (opening tall enough, step within `MaxStepHeight`, no blocking flag), so an open door
is simply open. A closed door or a lowered lift is passable-with-an-action when the link table (§3.3) knows
a line that works it.

**C is an upgrade.** Where a mesh exists it replaces B inside its groups. Nothing may depend on it.

Vectors cannot go in a dynamic array (`14 §0` row 6), so trail and graph are parallel arrays of numbers, as
VUOS already does (`UniversalObjectiveDataAndContainer.zs:33-38`).

### 3.3 The link layer

One pass over `Level.Lines` at build time, the same shape as VUOS's exit scan
(`AutoObjectives.zs:655-680`), sorts every line with a special into a family: door, lift, teleport, exit,
other. For doors and lifts it records which sectors the line works (its tag through the tag iterator, or its
own back sector when the tag is 0), whether it repeats, how it is triggered, and its lock.

Crossing a room is not the graph's job. The companion steers at the next crossing with velocity and wall
sliding (§2.2) and **measures its own progress**. A crossing that makes no progress for a second or two is
struck off for a while and the route is searched again. The graph corrects itself from failure instead of
trying to be right in advance; that is what lets it work on maps nobody has looked at.

### 3.4 The recovery ladder

Each rung is tried when the one above makes no progress. The last rung cannot fail.

1. **Steer** at the current target; slide.
2. **Work the blocking line**, if the link table says it is a door or lift the companion may use (§3.5).
3. **Search again** on the graph with the failed crossing struck off.
4. **Go back to the trail** and walk the player's own path.
5. **Catch up.** Teleport to a free spot near the player, behind them when there is one, with the fog and
   the sound. Free spots are found with `CheckPosition` (`actor.zs:763`, via `13 §12`).

Rung 5 is also taken at once when the player teleports, changes floor by more than a drop the companion can
follow, or gets farther ahead than a set distance. It is the co-op convention the owner named ("faux local
Co-Op"): a partner who falls behind arrives in a flash. How often rung 5 fires is **the** number to
measure: per map, per minute. Zero is the goal; the guarantee is that the game still works when it is not.

### 3.5 Rules that protect the map and the session

| Rule | How |
|---|---|
| Never trip a line by walking | set flags one by one: no `ACTIVATEMCROSS`, no `CANPUSHWALLS`, no `CANUSEWALLS`, no `Monster` bundle (§2.2). **Flags are not enough (measured, N9): the engine lets any walker use a teleport line.** So also veto in `WorldLinePreActivated` (`15 §5.5`): when the `Thing` is the companion and the family is not allowed, set `ShouldActivate` false. Walking through a teleporter stays allowed |
| Never press what works once | use `Level.ExecuteSpecial`, which "does not touch the line", and only for repeatable door and lift families. For anything else, wait for the player |
| Never leave the level | exit and new-map families are never run by the companion |
| Never run a map's scripts | ACS families are never run by the companion, even to copy the player |
| Locks follow the player's keys | test with the player's `CheckKeys` (§2.3), then run the door **with the player's pawn as activator**: the special asks the activator's keys (measured, N7) |
| Not a kill, not a target for other mods' monster scans | no `COUNTKILL`; and see §7 on `ISMONSTER` |
| No friendly fire either way | the companion's `DamageMobj` ignores a player source; its own shots check `HitFriend` and line of fire first (§2.6) |
| Exactly one | on entry, look for an existing companion before spawning (§2.7) |
| Nothing unbounded | every loop capped; every map or cross-mod pointer null-tested (§2.9) |
| Saves stay small | graph and mesh `transient`, built lazily (§2.8); trail capped |

---

## 4. What ZNav needs before it can be used

These are changes to a vendored copy under the series' own names, not requests to its author.

1. **Names.** It defines global classes `Math`, `Triangle`, `Plane` (`ZNAV/ZNavMath.zs:5`, `:602`, `:706`)
   and `JSON` (`ZJSON/JsonParser.zs:1`). A universal mod cannot ship those names.
2. **Saves.** The mesh hangs off a `Thinker` (`ZNAV/ZNavAgent.zs:507`), so every node, vertex and portal is
   written into every save, the entry autosave included (§2.8).
3. **Loads.** Its handler is a `StaticEventHandler` (`ZNAV/ZNavHandler.zs:5`) that builds only when the
   event is neither a save game nor a re-open (`:37`). After a load it depends on the saved copy from point
   2. Make the mesh `transient`, build lazily, and both points go.
4. **Unchecked parse.** `JSONInt(obj.get("length"))` is used without a null test
   (`ZNAV/ZNavParser.zs:70-71`), and so is every field after it. A mesh file with a missing key ends the
   session (§2.9).
5. **Groups.** Give the route caller the group of the start point each time, and let the link layer of §3.3
   join groups, instead of one group fixed at subscribe time.

VUOS needs no change. It should not be a hard dependency: a small bridge pack compiled against it can
answer a `Service` (`service.zs:129-135`, via `30 §16`), and the companion asks by name and gets nothing
when VUOS is not loaded.

---

## 5. The body

**First build: the marine every Doom IWAD already has.** The player sprite, recoloured with a translation
(`Translation`, `actor.zs:223`; `A_SetTranslation`, `actor.zs:1313`, via `12 §3`, `13 §6.2`). It needs no
assets, it is the classic co-op partner, and it keeps the first build about reliability.

**The seam for the Avatar.** The brain should publish intent, not sprites: position, body yaw, head yaw and
pitch, an aim point, a gesture (idle, aim, point, wave), and optionally two wrist targets. A sprite body
reads three of those; the Avatar reads all of them.

**What the Avatar needs, when its own work allows.**

- The solve lifted out of `RSQAV_Handler` into an object that takes a pose source, so the wearer is one
  instance and a companion another (`handler.zs:594`, `:634`, `:67`). `Avatar/README.md:168` lists net-game
  bodies as a gap; it is the same change.
- The first-person concessions switched off for a body seen from outside: the head and collar are
  `+ONLYVISIBLEINMIRRORS` (`zscript/rsqav/parts.zs:68`), the torso fades, pieces are culled by the wearer's
  view (`handler.zs:765`).
- A held gun as a world actor. The mirror code already makes one (`RSQTR_HeldShow`,
  `zscript/rsqtr/mirrorbody.zs:219`).
- A truecolor skin recoloured by a translation is snapped to the game palette (`12 §3`); an indexed skin
  recolours exactly. A second marine's colour is cheapest as a second skin.

---

## 6. What this is not

- Not a claim that any of it runs. Nothing was compiled.
- Not a request to change VUOS, ZNav's repository, or any series mod.
- Not a design for Quest standalone. The cost notes in §2.11 are for the owner's PC. On a Quest the same
  script is interpreted, and the graph build and the route search would need budgets this note does not set.

---

## 7. Not settled, and the test for each

| # | Question | Test |
|---|---|---|
| N1 | Do VUOS and ZNav compile on QZD 17.3? Every engine call VUOS makes is in the survey's API record, and both declare versions under the 4.14.3 ceiling (`version.h:51-53`, via `14 §1` fact 2), but neither was loaded | Boot each alone to MAP01 on the rig; any script error names its line |
| N2 | Does the owner's PC binary have the JIT? | `vm_jit` in the console |
| N3 | Do Doom-format lines carry translated special numbers at run time (§2.3)? | Print `special` and `args` of MAP01's first door line |
| N4 | What is in the `Monster` bundle (§2.2)? | Read `thingdef_properties.cpp:1056` at the tag |
| N5 | Does a hostile monster notice and attack a `+FRIENDLY` actor that has not hurt it? | One imp, one companion, the player out of sight; log the imp's `target` |
| N6 | Does `ISMONSTER` matter for that, and what else reads it? Other series mods scan for monsters to tier, recolour and score them | Same room with and without the flag; then load RSQ Monsters and RSQ Score and look for the companion in their scans |
| N7 | Does `Level.ExecuteSpecial` with the companion as activator open a locked door, or must the player's pawn be the activator? | A red-key door, the player holding the key |
| N8 | Does a `Door` or `Plat` already moving accept a second activation cleanly? | Activate twice two tics apart; watch `m_Direction` |
| N9 | Does `WorldLineActivated` fire for walk-over teleport lines with the player as `Thing`? | Cross MAP01's or any map's teleporter with a logging handler |
| N10 | How does the nav mesh generator treat a closed door sector? | Read its code, or build one map and look at the groups |
| N11 | Does `ML_BLOCK_PLAYERS` do anything outside MBF21 maps? (Open in `26`, N9.) The companion should obey it wherever the player must | The test `26` gives |

---

## 7a. Answered on the rig, 2026-12-23

The series' Linux rig (the 17.3 engine, headless), the owner's `doom2.wad`. The probes are in `RSQ_UBQSeries`,
branch `companion-not-tested`, `Companion/tools/stage0a` and `stage0b`.

| # | Answer |
|---|---|
| N1 | Both load, alone and together, and reach MAP01. VUOS generated 3 objectives there. ZNav prints 5 script warnings |
| N2 | `vm_jit` is off on the rig's build. The owner's PC binary is still not settled |
| N3 | Yes. MAP01's lines read `Door_Open` 11, `Door_Raise` 12, `Plat_DownWaitUpStayLip` 206, `Exit_Normal` 243, with args. Across doom2's 32 maps the common families are `Teleport` (439 lines, 432 repeat), `Plat_DownWaitUpStayLip` (423, all repeat), `Door_Raise` (377, 376 repeat), `Door_Open` (310, 56 repeat), `Door_LockedRaise` (158, 45 repeat) |
| N4 | `Monster` sets SOLID, SHOOTABLE, COUNTKILL, ISMONSTER, CANPUSHWALLS, CANUSEWALLS, ACTIVATEMCROSS, CANPASS. The stock player has DROPOFF, NOBLOCKMONST, SLIDESONWALLS, CANPUSHWALLS and FRIENDLY |
| N5 | No. An imp with a clear view of a `+FRIENDLY` actor, the player on notarget, kept no target for 8 seconds |
| N6 | `ISMONSTER` made no difference to N5. What other series mods' scans do with it was not run |
| N7 | The activator's keys are what a locked door asks for. Run by a keyless actor it is refused even when the player holds the key; run with the player's pawn as activator it opens. The lock was in `args[3]`; `locknumber` was 0 |
| N8 | A second run while the door moves, and a third while it waits open, return 0 and change nothing. `m_Direction` reads 1 opening and 0 waiting; `m_TopCountdown` counts down |
| N9 | Yes, for the player (activation type 1). It **also** fires, and teleports, for an actor with no `ACTIVATEMCROSS` that walks across (type 4). Running the `Teleport` special with the actor as activator teleports it too |

N10 and N11 were not run.

---

## 8. Order of work

In RSQ_UBQSeries [`Companion/docs/BUILD_BRIEF.md`](https://github.com/presidentkoopa/RSQ_UBQSeries/blob/main/Companion/docs/BUILD_BRIEF.md): follow first (trail, ladder, rules), measured on every
map to hand; then the line graph and links; then fighting; then leading to VUOS goals; then the Avatar body.
