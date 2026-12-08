# 15 — Events: every hook a mod can use, when it runs, and in what order

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every `path:line` is repo-relative at that tag.

**The question:** on a stock QZD 17.3 install, what can a mod hook, when does each hook run inside the tic
or the frame, and in what order do handlers run? What breaks in netplay and in save games?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works, but through a side door with a cost) or **WALL** (the engine cannot do it;
the missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour claims
below are source reading, not observation. Where the source did not settle something, it is in the "Not settled"
section near the end.

Short file names used after first mention: `events.zs` = `wadsrc/static/zscript/events.zs`,
`events.cpp` = `src/events.cpp`, `events.h` = `src/events.h`.

**The `QuestZDoom:` prefix.** The Quest standalone build compiles the engine together with a native
OpenXR layer that lives in the wrapper repo `github.com/emawind84/QuestZDoom`, tag `qzd17.3` (the files
`mobile/Android_src.mk:558-562` names). A citation that starts with `QuestZDoom:` is a path in that repo
at that tag. Paths with no prefix are the engine repo. After first mention, `VrInputDefault.cpp`,
`OpenXrInput.cpp`, `TBXR_Common.cpp` and `QzDoom_OpenXR.cpp` mean the files under
`QuestZDoom:Projects/Android/jni/QzDoom/`.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Run code once per tic, world-wide | EXISTS (`WorldTick`) | S + your code | §5.8 |
| 2 | Run code at level start, hub re-entry, level exit | EXISTS (`WorldLoaded`, `WorldUnloaded`) | S | §5.1 |
| 3 | See every actor spawn, death, revive, crush, destroy | EXISTS | S per call, M with many spawns | §5.2 |
| 4 | See damage after it was applied | EXISTS (`WorldThingDamaged`) | S | §5.3 |
| 5 | Change or cancel damage to an actor from a handler | **WALL** in the handler; use the actor and inventory virtuals | — | §5.3 |
| 6 | Cancel a hitscan or rail attack before the trace | EXISTS (`World*PreFired` returns true) | S | §5.4 |
| 7 | Veto a line activation | EXISTS (`WorldLinePreActivated`) | S | §5.5 |
| 8 | Change damage to a destructible line or sector | EXISTS from an `EventHandler`; ignored from a `StaticEventHandler` | S | §5.6 |
| 9 | Replace actor classes at spawn by code | EXISTS (`CheckReplacement`) | S | §5.14 |
| 10 | Draw 2D each frame | EXISTS (`RenderOverlay`, `RenderUnderlay`) | S-M | §5.10 |
| 11 | Draw per eye, or draw in world space from a render hook | **WALL** | — | §5.10 |
| 12 | A hook before the 3D scene is drawn (`RenderFrame`) | **WALL** (disabled in source) | — | §5.10 |
| 13 | Read raw key and button events, including Quest controller buttons | EXISTS (`InputProcess`); Quest buttons arrive as key events with fixed codes | S | §5.11 |
| 14 | Take over input for a custom UI with `IsUiProcessor` / `UiProcess` | EXISTS on desktop; **WALL on Quest**: no controller event ever reaches `UiProcess`. Build the UI on `InputProcess` | S | §5.11 |
| 15 | Send data from ui code to play code, netplay-safe | EXISTS (`SendNetworkEvent`: one name, three ints) | S | §5.12 |
| 16 | Send typed payloads (strings, doubles, vectors, arrays) | EXISTS (`SendNetworkCommand`, `SendNetworkBuffer`, `version "4.12"`) | S | §5.12 |
| 17 | Call ui code on one player's machine from play code | EXISTS (`SendInterfaceEvent`) | S | §5.12 |
| 18 | Console commands that reach a handler (`event`, `netevent`, `interfaceevent`) | EXISTS | S | §5.13 |
| 19 | Register a handler at runtime from script | **WALL** (MAPINFO only) | — | §3 |
| 20 | Handler state that survives a save | EXISTS for `EventHandler`; **not saved** for `StaticEventHandler` | S | §3, §6 |
| 21 | Add a handler to a mod and have it appear in old saves | **WALL** until the next level load | — | §6 |
| 22 | Player join, spawn, respawn veto, death, disconnect hooks | EXISTS | S | §5.9 |
| 23 | A "new game started" hook | EXISTS (`NewGame`) | S | §5.15 |

---

## 1. Ten facts that shape every event design

1. **Static or per-map is decided by the class you inherit, not by where you register it.** A class that
   descends from `EventHandler` is per-map; any other `StaticEventHandler` descendant is static
   (`src/events.cpp:548-553`). Both kinds can be listed in the GameInfo block. A static class in a map
   block is a fatal error (`events.cpp:617-618`).
2. **There are two handler lists.** One global `staticEventManager` (`events.cpp:45`) and one
   `localEventManager` per level (`src/g_levellocals.h:490`, created at `src/g_level.cpp:1791`). Most
   events go to the static list first and then to the level's list (`events.cpp:675-678`, `:686-689`).
3. **Per-map handlers are rebuilt on every level load and are saved with the level. Static handlers
   are built once at startup and are never saved** (`src/p_setup.cpp:475`, `src/p_saveg.cpp:1026-1028`,
   `src/gamedata/info.cpp:415`, `events.cpp:335-338`).
4. **The class is `play`; only eight virtuals are `ui`.** `StaticEventHandler` is declared `play`
   (`wadsrc/static/zscript/events.zs:147`). `RenderOverlay`, `RenderUnderlay`, `UiProcess`,
   `InputProcess`, `UiTick`, `PostUiTick`, `ConsoleProcess` and `InterfaceProcess` are `ui`
   (`events.zs:181-182`, `:193-196`, `:199-200`). Everything else runs in play scope.
5. **`WorldTick` runs after every `PlayerThink` and before every thinker** (`src/p_tick.cpp:166-173`).
   Network events run earlier still, before `UiTick` and before the playsim (`src/g_game.cpp:1381`,
   `:1429`, `:1436`).
6. **An empty virtual costs almost nothing.** Each dispatcher checks whether the script function body is
   empty and skips the VM call and the event struct (`events.cpp:1710-1720`, e.g. `:1798-1801`).
7. **`WorldThingSpawned` does not fire at `Spawn()` time.** It fires when the new thinker is first
   ticked, right after `PostBeginPlay` and right before its first `Tick` (`src/playsim/dthinker.cpp:602-621`,
   `src/playsim/p_mobj.cpp:5148-5152`). Map-placed actors therefore get it on the first tic, after
   `WorldLoaded`.
8. **`WorldThingDamaged` is a report, not a filter.** It fires after the damage was applied and nothing
   is read back from the event (`src/playsim/p_interaction.cpp:1611-1612`, `:1630-1634`,
   `events.cpp:1942-1959`).
9. **Render hooks run once per frame, not once per eye.** They fill one shared 2D list after the 3D scene
   (`src/d_main.cpp:1069-1117`), and the VR flush replays that list into each eye on the HUD quad
   (`src/common/rendering/gl/gl_postprocess.cpp:127-146`).
10. **A handler cannot be created from script.** The native surface has `Find`, `SetOrder` and the send
    functions only (`events.cpp:1632-1706`). Handlers come from MAPINFO.

---

## 2. The full surface

### 2.1 The two classes

How this list was produced: `sed -n 147,229p wadsrc/static/zscript/events.zs`, and
`grep -n "DEFINE_ACTION_FUNCTION(D.*EventHandler" src/events.cpp` for the natives (seven hits, all listed).

| Member | Declared | Native | Notes |
|---|---|---|---|
| `class StaticEventHandler : Object native play version("2.4")` | `events.zs:147` | `src/events.h:253` | base of both kinds |
| `class EventHandler : StaticEventHandler native version("2.4")` | `events.zs:222` | `events.h:356-361` | `IsStatic()` returns false |
| `clearscope static StaticEventHandler StaticEventHandler.Find(Class<StaticEventHandler> type)` | `events.zs:151` | `events.cpp:1698-1706` | searches the static list only; exact class match |
| `clearscope static StaticEventHandler EventHandler.Find(class<StaticEventHandler> type)` | `events.zs:224` | `events.cpp:1687-1695` | searches the current level's list only; exact class match |
| `native readonly int Order` | `events.zs:214` | `events.h:272`, `events.cpp:1078` | read when the handler is linked |
| `native void SetOrder(int order)` | `events.zs:215` | `events.cpp:1632-1639` | only sets the field; see §3.3 |
| `native bool IsUiProcessor` | `events.zs:217` | `events.h:273`, `events.cpp:1079` | switches the handler from `InputProcess` to `UiProcess` |
| `native bool RequireMouse` | `events.zs:219` | `events.h:274`, `events.cpp:1080` | lets a UI processor receive mouse events |
| `clearscope static void SendNetworkEvent(String name, int arg1 = 0, int arg2 = 0, int arg3 = 0)` | `events.zs:225` | `events.cpp:1660-1670`, `:381-395` | on `EventHandler` |
| `version("4.12") clearscope static vararg bool SendNetworkCommand(Name cmd, ...)` | `events.zs:226` | `events.cpp:1641-1649`, `:397-493` | on `EventHandler` |
| `version("4.12") clearscope static bool SendNetworkBuffer(Name cmd, NetworkBuffer buffer)` | `events.zs:227` | `events.cpp:1651-1658`, `:495-539` | on `EventHandler` |
| `clearscope static void SendInterfaceEvent(int playerNum, string name, int arg1 = 0, int arg2 = 0, int arg3 = 0)` | `events.zs:228` | `events.cpp:1672-1685` | on `EventHandler` |

`Find` matches the precise class, not subclasses (`events.cpp:1692`, `:1703`). `Find` returns the base
type, so cast it: `RSCore(EventHandler.Find('RSCore'))`.

### 2.2 The 40 virtuals

How this list was produced: every non-comment line with `virtual` in `events.zs:147-220` (40 lines), then
the dispatcher in `events.cpp` and every caller from
`grep -rn "localEventManager\|staticEventManager" src`. "Order" is: **S→L** = static list first, then the
level list, each in list order; **L←S** = level list in reverse, then static; **sep** = the caller calls
the two lists itself.

| Virtual | `events.zs` | Scope | Event struct | Fired from | Order |
|---|---|---|---|---|---|
| `OnRegister()` | `:155` | play | — | `events.cpp:281` on creation; `:266-272` after a load (`p_saveg.cpp:1028`) | — |
| `OnUnregister()` | `:156` | play | — | `events.cpp:350`, reached from `OnDestroy` (`:2386-2391`) | — |
| `OnEngineInitialize()` | `:159` | play | — | `src/d_main.cpp:3717`; static handlers only (`events.cpp:645-652`) | list order |
| `WorldLoaded(WorldEvent)` | `:160` | play | `WorldEvent` | `g_level.cpp:1525` (static), `:1527` (level) | sep, static first |
| `WorldUnloaded(WorldEvent)` | `:161` | play | `WorldEvent` | `g_level.cpp:809` (level), `:812` (static), `:567` (static only) | sep, level first, each reversed (`events.cpp:667-673`) |
| `WorldThingSpawned(WorldEvent)` | `:162` | play | `WorldEvent` | `p_mobj.cpp:5151` | S→L |
| `WorldThingDied(WorldEvent)` | `:163` | play | `WorldEvent` | `p_interaction.cpp:419` | S→L |
| `WorldThingGround(WorldEvent)` | `:164` | play | `WorldEvent` | `p_mobj.cpp:1281`, `:1325` | S→L |
| `WorldThingRevived(WorldEvent)` | `:165` | play | `WorldEvent` | `p_mobj.cpp:7990` | S→L |
| `WorldThingDamaged(WorldEvent)` | `:166` | play | `WorldEvent` | `p_interaction.cpp:1612`, `:1633` | S→L |
| `WorldThingDestroyed(WorldEvent)` | `:167` | play | `WorldEvent` | `p_mobj.cpp:5281` | L←S (`events.cpp:813-816`) |
| `bool WorldHitscanPreFired(WorldEvent)` | `:168` | play | `WorldEvent` | `src/playsim/p_map.cpp:4718` | S→L, stops at first true (`events.cpp:711-717`) |
| `bool WorldRailgunPreFired(WorldEvent)` | `:169` | play | `WorldEvent` | `p_map.cpp:5623` | S→L, stops at first true (`events.cpp:732-738`) |
| `WorldRailgunFired(WorldEvent)` | `:170` | play | `WorldEvent` | `p_map.cpp:5838` | S→L |
| `WorldHitscanFired(WorldEvent)` | `:171` | play | `WorldEvent` | `p_map.cpp:5106` | S→L |
| `WorldLinePreActivated(WorldEvent)` | `:172` | play | `WorldEvent` | `src/playsim/p_spec.cpp:171` | S→L |
| `WorldLineActivated(WorldEvent)` | `:173` | play | `WorldEvent` | `p_spec.cpp:183` | S→L |
| `WorldSectorDamaged(WorldEvent)` | `:174` | play | `WorldEvent` | `src/playsim/p_destructible.cpp:163` | S→L |
| `WorldLineDamaged(WorldEvent)` | `:175` | play | `WorldEvent` | `p_destructible.cpp:127` | S→L |
| `WorldLightning(WorldEvent)` | `:176` | play | `WorldEvent` | `src/playsim/mapthinkers/a_lightning.cpp:192` | S→L (`events.cpp:1063`) |
| `WorldTick()` | `:177` | play | — | `p_tick.cpp:171` | S→L (`events.cpp:1064`) |
| `RenderOverlay(RenderEvent)` | `:181` | ui | `RenderEvent` | `src/g_statusbar/shared_sbar.cpp:1234` | S→L |
| `RenderUnderlay(RenderEvent)` | `:182` | ui | `RenderEvent` | `shared_sbar.cpp:1197` | S→L |
| `PlayerEntered(PlayerEvent)` | `:185` | play | `PlayerEvent` | `g_level.cpp:1507`, `src/playsim/bots/b_game.cpp:400` | S→L |
| `PlayerSpawned(PlayerEvent)` | `:186` | play | `PlayerEvent` | `p_mobj.cpp:5839` | S→L |
| `bool PlayerRespawning(PlayerEvent)` | `:187` | play | `PlayerEvent` | `g_game.cpp:1901` | S→L, stops at first false (`events.cpp:874-890`) |
| `PlayerRespawned(PlayerEvent)` | `:188` | play | `PlayerEvent` | `p_mobj.cpp:5862`, `src/playsim/p_user.cpp:754` | S→L |
| `PlayerDied(PlayerEvent)` | `:189` | play | `PlayerEvent` | `p_interaction.cpp:632` | S→L |
| `PlayerDisconnected(PlayerEvent)` | `:190` | play | `PlayerEvent` | `g_game.cpp:1986`, `b_game.cpp:429` | L←S (`events.cpp:908-914`) |
| `bool UiProcess(UiEvent)` | `:193` | ui | `UiEvent` | `events.cpp:948`, from `Responder` | L reversed, then S (`events.cpp:942-965`) |
| `bool InputProcess(InputEvent)` | `:194` | ui | `InputEvent` | `events.cpp:961`, from `Responder` | L reversed, then S |
| `UiTick()` | `:195` | ui | — | `g_game.cpp:1429` | S→L (`events.cpp:1065`) |
| `PostUiTick()` | `:196` | ui | — | `g_game.cpp:1470` | S→L (`events.cpp:1066`) |
| `ConsoleProcess(ConsoleEvent)` | `:199` | ui | `ConsoleEvent` | `events.cpp:2429` (CCMD `event`) | S→L (`events.cpp:978-984`) |
| `InterfaceProcess(ConsoleEvent)` | `:200` | ui | `ConsoleEvent` | `events.cpp:1682`, `:2410` | S→L |
| `NetworkProcess(ConsoleEvent)` | `:201` | play | `ConsoleEvent` | `src/d_net.cpp:2767` | S→L |
| `NetworkCommandProcess(NetworkCommand)` (`version("4.12")`) | `:202` | play | `NetworkCommand` | `d_net.cpp:2789` | S→L (`events.cpp:970-976`) |
| `CheckReplacement(ReplaceEvent)` | `:205` | play | `ReplaceEvent` | `src/gamedata/info.cpp:622` | S→L (`events.cpp:1030-1040`) |
| `CheckReplacee(ReplacedEvent)` | `:206` | play | `ReplacedEvent` | `info.cpp:682` | S→L (`events.cpp:1042-1050`) |
| `NewGame()` | `:209` | play | — | `g_level.cpp:1452` (static), `p_setup.cpp:484` (level) | sep, static first |

The static list is only called for the primary level (`events.cpp:675-678`).

`events.zs:180` has `RenderFrame` commented out, and its native body is commented out with the note
"intentionally and permanently disabled" (`events.cpp:2088-2100`). The call in the frame is commented out
too (`d_main.cpp:1065-1066`).

### 2.3 Event structs: every field

How these lists were produced: the struct bodies in `events.zs:59-145` and
`wadsrc/static/zscript/engine/inputevents.zs:1-250`, checked against the `DEFINE_FIELD_X` lines at
`events.cpp:1082-1138`. "Filled by" comes from the setter lines in each `DStaticEventHandler::*` function.

**`WorldEvent`** (`struct WorldEvent native play version("2.4")`, `events.zs:69`). Every field is
`readonly` except `ShouldActivate` and `NewDamage`. A field not filled by a hook holds its default
(`events.h:375-412`).

| Field | `events.zs` | Type | Filled by (setter lines in `events.cpp`) |
|---|---|---|---|
| `IsSaveGame` | `:72` | bool | every world event (`:1753`); true while a save is being restored |
| `IsReopen` | `:74` | bool | every world event (`:1754`); true on hub re-entry |
| `NextMap` | `:76` | String | `WorldUnloaded` (`:1790`) |
| `Thing` | `:78` | Actor | Spawned `:1803`, Died `:1816`, Ground `:1922`, Revived `:1936`, Damaged `:1949`, Destroyed `:1968`; the shooter for hitscan and rail (`:1830`, `:1858`, `:1888`, `:1905`); the activator for lines (`:1981`, `:1998`) |
| `Inflictor` | `:80` | Actor | Died `:1817`, Damaged `:1950`; **the puff** for `WorldHitscanFired` / `WorldRailgunFired` (`:1891`, `:1908`) |
| `Damage` | `:82` | int | Damaged `:1951`, HitscanPreFired `:1834`, RailgunPreFired `:1861`, SectorDamaged `:2015`, LineDamaged `:2038` |
| `DamageSource` | `:83` | Actor | Damaged `:1952`, SectorDamaged `:2013`, LineDamaged `:2036` |
| `DamageType` | `:84` | Name | Damaged `:1953`, HitscanPreFired `:1835`, RailgunPreFired `:1860`, SectorDamaged `:2016`, LineDamaged `:2039` |
| `DamageFlags` | `:85` | EDmgFlags | Damaged `:1954` |
| `DamageAngle` | `:86` | double | Damaged `:1955` |
| `ActivatedLine` | `:88` | Line | LinePreActivated `:1982`, LineActivated `:1999` |
| `ActivationType` | `:89` | int | LinePreActivated `:1983`, LineActivated `:2000` |
| `ShouldActivate` (writable) | `:90` | bool | LinePreActivated: in `:1984`, read back `:1987` |
| `DamageSectorPart` | `:92` | SectorPart | SectorDamaged `:2017` |
| `DamageLine` | `:93` | Line | LineDamaged `:2037` |
| `DamageSector` | `:94` | Sector | SectorDamaged `:2014` |
| `DamageLineSide` | `:95` | int | LineDamaged `:2040` |
| `DamagePosition` | `:96` | vector3 | SectorDamaged `:2018`, LineDamaged `:2041`; the puff position for HitscanFired `:1890` (`p_map.cpp:5106`) and the trace hit point for RailgunFired `:1907` (`p_map.cpp:5838`) |
| `DamageIsRadius` | `:97` | bool | SectorDamaged `:2019`, LineDamaged `:2042` |
| `NewDamage` (writable) | `:98` | int | SectorDamaged: in `:2015`, read back `:2023`; LineDamaged: in `:2038`, read back `:2046`. **Read back nowhere else.** |
| `CrushedState` | `:99` | State | Ground `:1923` (null on the gib path, `p_mobj.cpp:1325`) |
| `AttackLineFlags` | `:100` | int | HitscanPreFired `:1840`, HitscanFired `:1892`, RailgunFired `:1909` |
| `AttackAngle` | `:101` | double | HitscanPreFired `:1831`, RailgunPreFired `:1866` |
| `AttackPitch` | `:102` | double | HitscanPreFired `:1832`, RailgunPreFired `:1867` |
| `AttackDistance` | `:103` | double | HitscanPreFired `:1833`, RailgunPreFired `:1864` |
| `AttackPos` | `:104` | vector3 | HitscanFired `:1889`, RailgunFired `:1906`. **Not filled by the PreFired hooks.** |
| `AttackOffsetForward` | `:105` | double | HitscanPreFired `:1837`; RailgunPreFired sets 0 `:1862` |
| `AttackOffsetSide` | `:106` | double | HitscanPreFired `:1838`, RailgunPreFired `:1863` |
| `AttackZ` | `:107` | double | HitscanPreFired `:1839`, RailgunPreFired `:1865` |
| `AttackPuffType` | `:108` | class<Actor> | HitscanPreFired `:1836`, RailgunPreFired `:1859` |
| `RailParams` | `:109` | FRailParams (`wadsrc/static/zscript/doombase.zs:941-959`) | RailgunPreFired `events.cpp:1868-1869` |

**`RenderEvent`** (`struct RenderEvent native ui version("2.4")`, `events.zs:59`). All `readonly`. Filled
from the global `r_viewpoint` (`events.cpp:2075-2086`).

| Field | `events.zs` | Type | Source |
|---|---|---|---|
| `ViewPos` | `:61` | Vector3 | `vp.Pos` (`events.cpp:2079`) |
| `ViewAngle` | `:62` | double | `vp.Angles.Yaw` (`:2080`) |
| `ViewPitch` | `:63` | double | `vp.Angles.Pitch` (`:2081`) |
| `ViewRoll` | `:64` | double | `vp.Angles.Roll` (`:2082`) |
| `FracTic` | `:65` | double | `vp.TicFrac` (`:2083`) |
| `Camera` | `:66` | Actor | `vp.camera` (`:2084`) |

The native struct also has `HudState` (`events.h:372`, set at `events.cpp:2109`, `:2122`), but it has no
ZScript field and no `DEFINE_FIELD_X` line (`events.cpp:1082-1087`). A handler cannot tell which HUD mode
is active from the event.

**`PlayerEvent`** (`struct PlayerEvent native play version("2.4")`, `events.zs:112`).

| Field | `events.zs` | Type | Notes |
|---|---|---|---|
| `PlayerNumber` | `:116` | int | index into `players[]` |
| `IsReturn` | `:118` | bool | only `PlayerEntered` can set it true (`events.cpp:2134`); the other five pass false (`:2146`, `:2159`, `:2174`, `:2186`, `:2198`) |

**`ConsoleEvent`** (`struct ConsoleEvent native version("2.4")`, `events.zs:121`).

| Field | `events.zs` | Type | Notes |
|---|---|---|---|
| `Player` | `:125` | int | sender's player number in `NetworkProcess`; -1 in `ConsoleProcess` and `InterfaceProcess` (`events.cpp:2279-2341`) |
| `Name` | `:127` | String | the event name |
| `Args[3]` | `:128` | int | the three ints |
| `IsManual` | `:130` | bool | true when a console command sent it (`events.cpp:2410`, `:2429`, `:2454`); false from script (`:1669`, `:1682`) |

**`ReplaceEvent`** (`events.zs:133`): `readonly Class<Actor> Replacee` (`:135`), `Class<Actor> Replacement`
(`:136`), `bool IsFinal` (`:137`). **`ReplacedEvent`** (`version("3.7")`, `events.zs:140`):
`Class<Actor> Replacee` (`:142`), `readonly Class<Actor> Replacement` (`:143`), `bool IsFinal` (`:144`).

**`InputEvent`** (`struct InputEvent native play version("2.4")`,
`wadsrc/static/zscript/engine/inputevents.zs:85`). Filled at `src/common/engine/d_event.cpp:188-213`.

| Field | `inputevents.zs` | Type | Notes |
|---|---|---|---|
| `Type` | `:242` | EGenericEvent (`:87-95`): `Type_None`, `Type_KeyDown`, `Type_KeyUp`, `Type_Mouse`, `Type_GUI`, `Type_DeviceChange` | |
| `KeyScan` | `:244` | int | key code; the `EDoomInputKeys` enum (`:98-239`) names keys, mouse buttons, joystick buttons and axes, and pad buttons `Key_Pad_*` (`:211-236`) |
| `KeyString` | `:245` | String | one character made from the scan code (`d_event.cpp:204`) |
| `KeyChar` | `:246` | int | ASCII, if any |
| `MouseX`, `MouseY` | `:248-249` | int | for `Type_Mouse` |

**`UiEvent`** (`struct UiEvent native ui version("2.4")`, `inputevents.zs:1`). Filled at
`d_event.cpp:215-253`.

| Field | `inputevents.zs` | Type | Notes |
|---|---|---|---|
| `Type` | `:72` | EGUIEvent (`:4-31`): key down / repeat / up, char, and the mouse events between `Type_FirstMouseEvent` and `Type_LastMouseEvent` | |
| `KeyString` | `:74` | String | |
| `KeyChar` | `:75` | int | GUI key code; `ESpecialGUIKeys` (`:34-69`) names the non-printing ones |
| `MouseX`, `MouseY` | `:77-78` | int | |
| `IsShift`, `IsCtrl`, `IsAlt` | `:80-82` | bool | |

### 2.4 The network command surface (`version "4.12"`)

This version **has** the buffer API. All of it needs `version "4.12"` or later in the mod's ZScript
(`events.zs:11`, `:37`, `:202`, `:226-227`). The parser accepts versions up to 4.14.3
(`src/version.h:51-53`, `src/common/scripting/frontend/zcc_parser.cpp:469`); a higher number is not an
error, it only prints a red warning (`zcc_parser.cpp:469-473`).

How this list was produced: `sed -n 1,57p wadsrc/static/zscript/events.zs`.

| Name | `events.zs` | Notes |
|---|---|---|
| `enum ENetCmd { NET_INT8 = 1, NET_INT16, NET_INT, NET_FLOAT, NET_DOUBLE, NET_STRING }` | `:1-9` | type tags for `SendNetworkCommand` |
| `struct NetworkCommand native play` | `:11` | the reader handed to `NetworkCommandProcess` |
| `readonly int Player`, `readonly Name Command` | `:13-14` | sender and command name |
| `ReadInt8`, `ReadInt16`, `ReadInt`, `ReadFloat`, `ReadDouble`, `ReadString`, `EndOfStream` | `:16-22` | reads past the end return 0, 0.0 or an empty string (`events.h:59-177`) |
| `ReadName`, `ReadMapUnit`, `ReadAngle`, `ReadVector2`, `ReadVector3`, `ReadVector4`, `ReadQuat` | `:25-31` | wrappers; vectors are doubles (`events.cpp:1240-1295`) |
| `ReadIntArray(out Array<int>, ENetCmd intSize = NET_INT)`, `ReadDoubleArray(out Array<double>, bool doublePrecision = true)`, `ReadStringArray(out Array<string>, bool skipEmpty = false)` | `:32-34` | a 4-byte count, then the items (`events.cpp:1297-1364`) |
| `class NetworkBuffer native` | `:37` | a writable list; make one with `new("NetworkBuffer")` |
| `AddInt8`, `AddInt16`, `AddInt`, `AddFloat`, `AddDouble`, `AddString` | `:39-44` | |
| `AddName`, `AddMapUnit`, `AddAngle`, `AddVector2`, `AddVector3`, `AddVector4`, `AddQuat`, `AddIntArray`, `AddDoubleArray`, `AddStringArray` | `:47-56` | mirror the readers |

### 2.5 Console commands

How this list was produced: `grep -n "^CCMD" src/events.cpp`.

| Command | Source | Reaches |
|---|---|---|
| `event <name> [a1] [a2] [a3]` | `events.cpp:2414-2431` | `ConsoleProcess`, local, at once, `Player` -1, `IsManual` true |
| `interfaceevent <name> [a1] [a2] [a3]` | `events.cpp:2395-2412` | `InterfaceProcess`, local, at once, `IsManual` true |
| `netevent <name> [a1] [a2] [a3]` | `events.cpp:2433-2456` | `NetworkProcess` on every machine, `IsManual` true; only in `GS_LEVEL` (`:2435`) |

### 2.6 MAPINFO keywords

How this list was produced: `grep -rn -i "eventhandlers" src --include=*.cpp --include=*.h`.

| Keyword | Where | Parser | Behaviour |
|---|---|---|---|
| `AddEventHandlers = "A", "B"` | `GameInfo` block (`src/gamedata/g_mapinfo.cpp:2518`) | `src/gamedata/gi.cpp:395` | appends to the list |
| `EventHandlers = "A", "B"` | `GameInfo` block | `gi.cpp:396` | **also appends**: both keys are declared with `clear` false, and the macro only clears when it is true (`gi.cpp:135-149`) |
| `EventHandlers = "A", "B"` | `map` block | `g_mapinfo.cpp:1341-1350` | pushes each name onto that map's list; per-map classes only (`events.cpp:617-618`) |

An unknown class name, or a class that is not a `StaticEventHandler`, is a fatal error at load
(`events.cpp:555-569`).

### 2.7 Virtuals on `Thinker`, `Object`, `Actor` and `Inventory` that work as events

Listed with lines only. Their details belong to reports 13 (actors), 16-28. How this list was produced:
`grep -n virtual` on each file.

**`Object`** (`wadsrc/static/zscript/engine/base.zs:759`): `OnDestroy()` `:788`.

**`Thinker`** (`wadsrc/static/zscript/doombase.zs:149`): `Tick()` `:189`, `PostBeginPlay()` `:190`,
`OnLoad()` `:191` (called after a thinker is read from a save, `dthinker.cpp:776-784`).

**`Actor`** (`wadsrc/static/zscript/actors/actor.zs`):

| Line | Virtual | Line | Virtual |
|---|---|---|---|
| `:487` | `MarkPrecacheSounds()` | `:588` | `SpecialMissileHit(Actor victim)` |
| `:514` | `BeginPlay()` | `:594` | `SpecialBounceHit(...)` |
| `:515` | `Activate(Actor activator)` | `:602` | `Used(Actor user)` |
| `:516` | `Deactivate(Actor activator)` | `:607` | `GetBloodType(int type)` |
| `:517` | `DoSpecialDamage(Actor target, int damage, Name damagetype)` | `:634` | `GetGibHealth()` |
| `:518` | `TakeSpecialDamage(Actor inflictor, Actor source, int damage, Name damagetype)` | `:646` | `GetDeathHeight()` |
| `:519` | `Die(Actor source, Actor inflictor, int dmgflags, Name MeansOfDeath)` | `:668` | `GetObituary(...)` |
| `:520` | `Slam(Actor victim)` | `:681` | `OnDrain(Actor victim, int damage, Name dmgtype)` |
| `:521` | `Touch(Actor toucher)` | `:687` | `OnGiveSecret(bool printmsg, bool playsound)` |
| `:522` | `FallAndSink(double grav, double oldfloorz)` | `:691` | `PreTeleport(Vector3 destpos, double destangle, int flags)` |
| `:531` | `PSpriteTick(PSprite psp)` | `:692` | `PostTeleport(Vector3 destpos, double destangle, int flags)` |
| `:537` | `CanTouchItem(Inventory item)` | `:694` | `OkayToSwitchTarget(Actor other)` |
| `:545` | `CanReceive(Inventory item)` | `:723` | `Grind(bool items)` |
| `:555` | `HasReceived(Inventory item, class<Inventory> itemcls)` | `:744` | `GetMaxHealth(bool withupgrades)` |
| `:559` | `CollidedWith(Actor other, bool passive)` | `:801` | `DamageMobj(Actor inflictor, Actor source, int damage, Name mod, int flags, double angle)` |
| `:562` | `CanCollideWith(Actor other, bool passive)` | `:1149` | `ShouldSpawn()` |
| `:568` | `CanCrossLine(Line crossing, Vector3 next)` | `:1440` | `PlayerLandedMakeGruntSound(actor onmobj)` |
| `:575` | `CanResurrect(Actor other, bool passive)` | `:1469` | `PlayerSquatView(Actor onmobj)` |
| `:582` | `SpecialBlastHandling(Actor source, double strength)` | `:1480` | `PlayDiveOrSurfaceSounds(int oldlevel)` |

**`Inventory`** (`wadsrc/static/zscript/actors/inventory/inventory.zs`):

| Line | Virtual | Line | Virtual |
|---|---|---|---|
| `:269` | `ShouldShareItem(Actor giver)` | `:1176` | `ModifyBob(Vector2 Bob, double ticfrac)` |
| `:422` | `CreateCopy(Actor other)` | `:1178` | `ModifyBob3D(Vector3 Translation, Vector3 Rotation, double ticfrac)` |
| `:452` | `HandlePickup(Inventory item)` | `:1181` | `Use(bool pickup)` |
| `:503` | `TryPickup(in out Actor toucher)` (protected) | `:1182` | `GetSpeedFactor()` |
| `:614` | `CanPickup(Actor toucher)` | `:1183` | `GetNoTeleportFreeze()` |
| `:722` | `ShouldStay()` | `:1184` | `AlterWeaponSprite(VisStyle vis, in out int changed)` (ui) |
| `:733` | `TryPickupRestricted(in out Actor toucher)` | `:1185` | `OwnerDied()` |
| `:744` | `AttachToOwner(Actor other)` | `:1186` | `GetBlend()` |
| `:759` | `DetachFromOwner()` | `:1188` | `UseAll(Actor user)` |
| `:773` | `CreateTossable(int amt)` | `:1201` | `DoPickupSpecial(Actor toucher)` |
| `:814` | `PickupMessage()` | `:1215` | `PlayPickupSound(Actor toucher)` |
| `:933` | `DepleteOrDestroy()` | `:1259` | `DrawPowerup(int x, int y)` (ui) |
| `:960` | `PreTravelled()` | `:1272` | `AbsorbDamage(int damage, Name damageType, out int newdamage, ...)` |
| `:971` | `Travelled()` | `:1284` | `SpecialDropAction(Actor dropper)` |
| `:982` | `DoEffect()` | `:1342` | `OnDrop(Actor dropper)` |
| `:992` | `Hide()` | `:1351` | `ModifyDropAmount(int dropamount)` |
| `:1045` | `ShouldRespawn()` | `:1365` | `SetGiveAmount(Actor receiver, int amount, bool givecheat)` |
| `:1174` | `ModifyDamage(int damage, Name damageType, out int newdamage, bool passive, ...)` | | |

`PlayerPawn` (`wadsrc/static/zscript/actors/player/player.zs:13`), `Weapon`
(`wadsrc/static/zscript/actors/inventory/weapons.zs:1`), `Powerup`
(`wadsrc/static/zscript/actors/inventory/powerups.zs:65`) and `BaseStatusBar`
(`wadsrc/static/zscript/ui/statusbar/statusbar.zs:105`) add more virtuals. They are not listed here; see
`02_VEHICLES` §3 and `09_MOVEMENT` §2 for the `PlayerPawn` movement virtuals.

---

## 3. Registration, creation and destruction

### 3.1 Registering

```
// MAPINFO
GameInfo
{
    AddEventHandlers = "RSCore", "RSHud"     // RSCore : StaticEventHandler, RSHud : EventHandler
}

map MAP01 "Entry"
{
    EventHandlers = "RSMap01Events"          // must descend from EventHandler
}
```

- One instance per class per list. A second request for the same exact class is skipped
  (`events.cpp:571-587`; `IsA` is an exact class test, `src/common/objects/dobject.h:421-424`).
- There is no script call to create or register a handler (fact 10). `events.zs:149-150` mentions
  `EventHandler.Create` in a comment, but no such function is declared in `events.zs:222-229`. **WALL.**
  Missing piece: a script-callable `RegisterHandler`.

### 3.2 When each kind is created and destroyed

| Moment | `StaticEventHandler` classes | `EventHandler` classes |
|---|---|---|
| Engine start | created once, at the end of actor class setup (`info.cpp:415`, inside `PClassActor::StaticInit`, called at `d_main.cpp:3460`). Only static classes: `events.cpp:605-606` with `map` false | not created |
| End of engine init | `OnEngineInitialize` (`d_main.cpp:3717`) | — |
| New level (new game, level change) | kept | old ones destroyed with the level data (`p_setup.cpp:385`, reached from `P_FreeLevelData` at `:465`); new ones created at `p_setup.cpp:475`: GameInfo per-map classes first, then the map's own (`events.cpp:600-620`) |
| Hub re-entry | kept | new ones are created first (`p_setup.cpp:475`), then **replaced** by the ones stored in the level snapshot (`g_level.cpp:1479` → `p_saveg.cpp:1026-1028`) |
| Loading a save | kept; **their fields are not restored** | not created (`events.cpp:591-593`); read from the save (`p_saveg.cpp:1026-1027`), then `OnRegister` is called on each (`p_saveg.cpp:1028`) |
| Engine shutdown | destroyed (`p_setup.cpp:661`) | destroyed with the level |

- `OnRegister` runs before the handler is linked (`events.cpp:281-294`). `OnUnregister` runs when the
  handler is destroyed (`events.cpp:2386-2391` → `:343-350`).
- A static handler is flagged transient when registered (`events.cpp:335-338`) and the static list is not
  part of the level archive (`p_saveg.cpp:1026-1027` writes the level list only). Its fields live for the
  whole session: across level changes, new games and save loads.
- A per-map handler serializes as a normal object, including `Order`, `IsUiProcessor` and
  `RequireMouse` (`events.h:277-296`).
- With an autostart (a warp or a net game), the first level is loaded at `d_main.cpp:3680`, before
  `OnEngineInitialize` at `:3717`. Do not assume `OnEngineInitialize` comes before the first
  `WorldLoaded`.

**Hub trap (source reading).** On hub re-entry, map loading runs with the freshly created handlers
linked. Anything fired during map load (for example `PlayerSpawned`, `p_mobj.cpp:5839`) goes to those
objects. The snapshot read then overwrites the list head and tail (`p_saveg.cpp:1026-1027`). The fresh
objects are no longer in the list, and `WorldLoaded` goes to the restored ones (`g_level.cpp:1527`). Do not
keep state from a load-time event in a per-map handler without checking `e.IsReopen` in `WorldLoaded`.

### 3.3 `Order`

- The list is sorted by `Order`, ascending. A new handler is inserted before the first existing handler
  with a strictly greater `Order`, so equal orders keep registration order (`events.cpp:286-294`).
- The default is 0 (`events.h:262`). Set it in `OnRegister` with `SetOrder` (`events.zs:153-155`).
- `SetOrder` after registration changes the field only. Nothing re-sorts the list
  (`events.cpp:1632-1639`).
- After a save load, the list order is the saved order: `next` and `prev` are serialized
  (`events.h:291-292`), and the `OnRegister` call at `p_saveg.cpp:1028` does not relink anything
  (`events.cpp:266-272`).
- Static and per-map lists are sorted separately. A per-map handler cannot run before a static handler in
  an S→L event, whatever its `Order` (`events.cpp:686-689`).
- A stock Quest install already has one handler in the per-map list before your mod loads: the bundled
  laser sight registers `m8f_ls_EventHandler`, an `EventHandler` with the default `Order` 0 and a
  `WorldTick` that runs every tic (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:mapinfo.txt:3`;
  `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript/m8f_ls_event_handler.zs:16`, `:40`). Give your
  handler an explicit `Order` if it must run before or after it. (`QuestZDoom:` is the Quest wrapper repo
  at tag `qzd17.3`, whose stock command line loads this mod, `QuestZDoom:assets/commandline.txt:1`.)
  (Added 2026-12-08; see 29_LUMPS §9.4.)

```
class RSHud : EventHandler
{
    override void OnRegister()
    {
        SetOrder(100);            // after every Order-0 handler in the level list
    }
}
```

### 3.4 `Find`

```
// play or ui scope: Find is clearscope
let core = RSCore(StaticEventHandler.Find('RSCore'));    // static list
let hud  = RSHud(EventHandler.Find('RSHud'));            // this level's list
if (core) core.rsKills++;
```

`EventHandler.Find` never returns a static handler, and `StaticEventHandler.Find` never returns a per-map
one (`events.cpp:1691`, `:1702`).

---

## 4. Order of everything

### 4.1 One frame of the main loop (`d_main.cpp:1286-1320`)

```
TryRunTics()                         d_main.cpp:1314    zero or more tics, see 4.2
I_StartTic(); D_ProcessEvents()      d_main.cpp:1317-1318   input -> InputProcess / UiProcess   (ui)
D_Display()                          d_main.cpp:1319    render, then RenderUnderlay / RenderOverlay (ui)
```

`D_ProcessEvents` also runs from `NetUpdate` (`d_net.cpp:1003`), so input hooks can fire more than once
per frame.

### 4.2 One tic (`G_Ticker`, `g_game.cpp:1243-1471`)

| Step | Where | Hooks that can fire |
|---|---|---|
| 1. Player pop and reborn | `g_game.cpp:1249-1260` | `PlayerDisconnected` (`:1986`), `PlayerRespawning` (`:1901`), then `PlayerSpawned` or `PlayerRespawned` from `SpawnPlayer` |
| 2. Game actions: new game, load, level change | `g_game.cpp:1272-1360` | `NewGame`, `OnRegister`, `PlayerEntered`, `WorldLoaded` (all inside `DoLoadLevel`) |
| 3. Net commands, per player, in player-number order | `g_game.cpp:1372-1382` → `src/d_protocol.cpp:493-513` | `NetworkProcess` (`d_net.cpp:2767`), `NetworkCommandProcess` (`d_net.cpp:2789`) |
| 4. `UiTick` | `g_game.cpp:1429` | `UiTick` |
| 5. `P_Ticker` (level or title level) | `g_game.cpp:1436`, `:1441` | see 4.3 |
| 6. `PostUiTick` | `g_game.cpp:1470` | `PostUiTick` |

Steps 3, 4 and 6 are outside `P_Ticker`, so they also run on tics where the playsim is paused: the pause
return is inside `P_Ticker` (`p_tick.cpp:96-114`), and the comment at `p_tick.cpp:98` says netevents can
change things while paused. `UiTick` and `PostUiTick` run in every game state; per-map handlers only exist
while a level is loaded.

### 4.3 Inside `P_Ticker`, per level (`p_tick.cpp:152-185`)

| Step | Where |
|---|---|
| a. Clear interpolation on every actor | `p_tick.cpp:155-162` |
| b. Particles think | `p_tick.cpp:164` |
| c. `P_PlayerThink` for every player in game (buttons, weapons, `PlayerPawn.PlayerThink`) | `p_tick.cpp:166-168` |
| d. **`WorldTick`** (static handlers, then per-map handlers) | `p_tick.cpp:171` |
| e. `Level->Tick()` | `p_tick.cpp:172` |
| f. `RunThinkers`: every thinker's `Tick`, by stat number; then newly spawned thinkers get `PostBeginPlay`, **`WorldThingSpawned`**, and their first `Tick`, repeated until no new ones appear | `p_tick.cpp:173`; `dthinker.cpp:147-160`, `:602-621` |
| g. Sector specials, time counters | `p_tick.cpp:176-184` |
| h. Status bar tick | `p_tick.cpp:190` |

Consequences:

- `WorldTick` sees this tic's player input already applied, and can change things before any actor moves.
  It is not checked against the level freeze (`p_tick.cpp:171`, compare `:176`), but it does not run when
  the game is paused (`p_tick.cpp:96-114`).
- Damage, death, line and hitscan hooks fire wherever their cause runs: in step c for a player's weapon,
  in step f for monsters and missiles, in step 3 for cheats and net commands.
- A player pawn's own `Tick` runs in step f, after `WorldTick`. Its `PlayerThink` ran in step c.

### 4.4 Level transitions

**Leaving a level** (`FLevelLocals::ChangeLevel`, `g_level.cpp:715`): ACS UNLOADING scripts
(`g_level.cpp:804`), then `WorldUnloaded` on per-map handlers in reverse order (`:806-810`,
`events.cpp:667-673`), then on static handlers (`:812`). This is the moment the exit is triggered, inside
the tic. The level still exists. A level change requested from inside `WorldUnloaded` is refused
(`g_level.cpp:722-726`).

`WorldUnloaded` is **not** sent to per-map handlers when a save is loaded, a new game is started, or the
level is restarted after death: the only other call is `g_level.cpp:567`, which calls the static list
alone, with an empty `NextMap`. Per-map handlers just get `OnUnregister`.

**Entering a level** (`FLevelLocals::DoLoadLevel`, `g_level.cpp:1380-1540`):

| Step | Where | Hook |
|---|---|---|
| 1 | `g_level.cpp:1450-1453` | `NewGame` on static handlers (new game only) |
| 2 | `p_setup.cpp:465` | old level data freed; old per-map handlers get `OnUnregister` |
| 3 | `p_setup.cpp:475` | per-map handlers created; `OnRegister` (not when loading a save) |
| 4 | `p_setup.cpp:482-485` | `NewGame` on per-map handlers (new game only) |
| 5 | `p_setup.cpp:487-488` | map loaded; map things spawned (`src/maploader/maploader.cpp:3204`); `PlayerSpawned` (`p_mobj.cpp:5836-5839`) |
| 6 | `g_level.cpp:1479` | snapshot read on hub re-entry or save load: handlers restored, `OnRegister` again (`p_saveg.cpp:1026-1028`) |
| 7 | `g_level.cpp:1501-1507` | `PlayerEntered` per player (skipped when loading a save) |
| 8 | `g_level.cpp:1525` | `WorldLoaded` on static handlers |
| 9 | `g_level.cpp:1527` | `WorldLoaded` on per-map handlers (skipped for them when loading a save, `events.cpp:662`) |
| 10 | first tic, step f of 4.3 | `WorldThingSpawned` for every map-placed actor |

### 4.5 The frame (`D_Display`, `d_main.cpp:1063-1117`)

In a level, once `gametic` is not 0: the 3D view is rendered (`d_main.cpp:1069-1072`; both eyes inside,
`src/rendering/hwrenderer/hw_entrypoint.cpp:146-210`), then 2D begins (`d_main.cpp:1074`). Then, unless
`hud_toggled` is on (`d_main.cpp:1075`): automap, `RenderUnderlay` (`shared_sbar.cpp:1197`, called from
`d_main.cpp:1096`, `:1108` or `:1114`), the status bar draw (`d_main.cpp:1102`, `:1109`, `:1115`), HUD
messages, `RenderOverlay` (`shared_sbar.cpp:1233-1234`). Console and menus are drawn after both
(`d_main.cpp:920-924`, `:1208`).

---

## 5. Each hook: what it does, an example, gotchas

Examples use these cited APIs only: `Console.Printf` (`base.zs:680`), `Screen.DrawText` (`base.zs:564`),
`Screen.GetWidth` (`base.zs:554`), `smallfont` (`base.zs:206`), `Font.CR_GOLD` (`base.zs:598`),
`consoleplayer` (`base.zs:234`), `players[]` (`doombase.zs:22`), `playeringame[]` (`doombase.zs:23`),
`Level` (`doombase.zs:24`) with `time` and `MapName` (`doombase.zs:425`, `:435`), `PlayerInfo.mo` and
`.health` (`player.zs:3046`, `:3065`), `Actor.Health` (`actor.zs:143`), `Actor.Player` (`actor.zs:96`),
`Actor.Pos` (`actor.zs:98`), `Actor.Spawn` (`actor.zs:765`), `GiveInventoryType` (`actor.zs:938`), `String.Format` (`base.zs:914`), the
`ISMONSTER` flag (`src/scripting/thingdef_data.cpp:190`), `GetClassName` (builtin, noted at
`base.zs:794`), `ZombieMan` and `ShotgunGuy` (`wadsrc/static/zscript/actors/doom/possessed.zs:7`, `:70`),
the `~==` case-insensitive string compare (used at `wadsrc/static/zscript/actors/player/player_cheat.zs:63`)
and `new("Class")` (used at `wadsrc/static/zscript/ui/intermission.zs:58`).
Here `base.zs` is `wadsrc/static/zscript/engine/base.zs`, `doombase.zs` is
`wadsrc/static/zscript/doombase.zs`, `actor.zs` is `wadsrc/static/zscript/actors/actor.zs`, `player.zs` is
`wadsrc/static/zscript/actors/player/player.zs`.

### 5.1 `WorldLoaded`, `WorldUnloaded` — EXISTS, S

**What they do.** `WorldLoaded` runs at the end of level setup (§4.4 steps 8-9). `WorldUnloaded` runs when
an exit is triggered (§4.4).

| Case | `IsSaveGame` | `IsReopen` | Static handlers get `WorldLoaded` | Per-map handlers get `WorldLoaded` |
|---|---|---|---|---|
| New level | false | false | yes | yes |
| Hub re-entry | false | true | yes | yes (the restored objects) |
| Save load | true | false | yes | **no** (`events.cpp:662`) |

Flags from `events.cpp:1753-1754`.

```
class RSMapEvents : EventHandler
{
    int rsVisits;

    override void WorldLoaded(WorldEvent e)
    {
        rsVisits++;                                        // saved with the level
        Console.Printf("%s: visit %d, reopen %d", Level.MapName, rsVisits, e.IsReopen);
    }

    override void WorldUnloaded(WorldEvent e)
    {
        Console.Printf("leaving for '%s'", e.NextMap);
    }
}
```

**Gotchas.**
- Map-placed actors have not had `PostBeginPlay` yet in `WorldLoaded` (§4.4 step 10). They exist and can
  be iterated.
- To run code after a save load, use a `StaticEventHandler` and test `e.IsSaveGame`, or override
  `OnRegister` on the per-map handler (it is called at `p_saveg.cpp:1028`). A per-map `WorldLoaded` will
  not do it.

### 5.2 Thing lifecycle: `WorldThingSpawned`, `Died`, `Revived`, `Ground`, `Destroyed` — EXISTS, S each

| Hook | Fires | Not fired when |
|---|---|---|
| `WorldThingSpawned` | first tick of the thinker, after `PostBeginPlay` (`p_mobj.cpp:5148-5152`, `dthinker.cpp:602-611`) | the actor was destroyed during `BeginPlay`/`PostBeginPlay` (`events.cpp:682-684`); the thinker was created in a non-ticking stat number, below `STAT_FIRST_THINKING` (`dthinker.cpp:83-90`, `src/playsim/statnums.h:51`), because such thinkers never get the `PostBeginPlay` call |
| `WorldThingDied` | inside `AActor::Die`, after the killer is stored in `target` (`p_interaction.cpp:412-419`) | the dying actor is a missile: `Die` returns first (`p_interaction.cpp:407-411`) |
| `WorldThingRevived` | end of `AActor::Revive` (`p_mobj.cpp:7947`, `:7990`) | — |
| `WorldThingGround` | when a corpse is crushed: with the crush state (`p_mobj.cpp:1281`) or with a null state on the gib path (`p_mobj.cpp:1325`) | the paths in between that return without a state or gibs (`p_mobj.cpp:1304-1313`) |
| `WorldThingDestroyed` | inside `AActor::OnDestroy`, before inventory is destroyed and before the actor is unlinked (`p_mobj.cpp:5279-5296`) | the actor never had `PostBeginPlay` (`events.cpp:808-811`) |

```
class RSCounter : EventHandler
{
    int rsLive;

    override void WorldThingSpawned(WorldEvent e)
    {
        if (e.Thing.bIsMonster) rsLive++;
    }

    override void WorldThingDied(WorldEvent e)
    {
        if (e.Thing.bIsMonster) rsLive--;
        // e.Inflictor can be null
    }

    override void WorldThingRevived(WorldEvent e)
    {
        if (e.Thing.bIsMonster) rsLive++;
    }
}
```

**Gotchas.**
- `WorldThingSpawned` fires in the same tic for a spawn from `WorldTick` or `NetworkProcess`: such a
  spawn is linked into a fresh list before `RunThinkers` starts, and the fresh pass gives it
  `PostBeginPlay`, `WorldThingSpawned` and its first `Tick` in that tic, after all older thinkers
  (`p_tick.cpp:166-173`, `g_levellocals.h:431`, `dthinker.cpp:152-160`). Only spawns after `RunThinkers`,
  or while paused, wait a tic. Spawns by a thinker are same-tic too (§4.3 step f). Do setup that must
  exist at once in the spawning code, not in the hook. (Corrected 2026-12-08; see 13_ACTORS, Conflicts
  row 6.)
- It fires for every actor: puffs, blood, missiles, items. With an empty body it is free (fact 6). With a
  body, filter first.
- On save load and hub re-entry, the map's things are spawned (`maploader.cpp:3204`) and then wiped by the
  snapshot read (`p_saveg.cpp:953`) before their first tick. They get no Spawned and no Destroyed event.
- `WorldThingDestroyed` is the reverse-order event: per-map handlers last-to-first, then static
  (`events.cpp:813-816`).

### 5.3 `WorldThingDamaged` — EXISTS as a report, S. Changing damage here: **WALL**

**What it does.** Fires after damage has been worked out and applied.

- Lethal hit: fires with the real damage just before `Die` (`p_interaction.cpp:1611-1615`).
- Non-lethal hit: fires after the pain reaction, and only if the real damage is above 0
  (`p_interaction.cpp:1626-1634`).
- Fields: §2.3. `Damage` is the final amount, after all factors.

Nothing is read back from the event (`events.cpp:1956-1958`). `NewDamage` is not filled and not read for
this hook (§2.3). The comment at `events.h:498` says "called before P_DamageMobj", but the call sites are
after the damage code.

```
override void WorldThingDamaged(WorldEvent e)
{
    if (e.Thing.Player && e.DamageSource && e.DamageSource.bIsMonster)
        Console.Printf("player %d took %d %s", e.Thing.PlayerNumber(), e.Damage, e.DamageType);
}
```

(`PlayerNumber()` is `actor.zs:725`.)

**Gotchas.**
- The event is raised from the native damage routine (`p_interaction.cpp:1622-1637`), which is what the
  default `Actor.DamageMobj` virtual runs (`actor.zs:801`, `p_interaction.cpp:1639-1649`). The engine
  calls the virtual (`p_interaction.cpp:1651-1666`). A subclass that overrides `DamageMobj` and does not
  call `Super.DamageMobj` gets no `WorldThingDamaged`.
- **To change damage**, use the virtuals in §2.7: `Actor.DamageMobj` (`actor.zs:801`),
  `TakeSpecialDamage` (`actor.zs:518`), `Inventory.ModifyDamage` (`inventory.zs:1174`),
  `Inventory.AbsorbDamage` (`inventory.zs:1272`). See `07_SHIELDS_PARRY` §3. The missing piece for a
  handler-side filter is a pre-damage event with a read-back field.

### 5.4 Hitscan and rail: `WorldHitscanPreFired`, `WorldHitscanFired`, `WorldRailgunPreFired`, `WorldRailgunFired` — EXISTS, S

**What they do.**
- `WorldHitscanPreFired` is the first thing `P_LineAttack` does. Returning true makes the attack return
  null: no trace, no puff, no damage (`p_map.cpp:4714-4721`).
- `WorldRailgunPreFired` does the same for rail attacks (`p_map.cpp:5623-5626`).
- The first handler that returns true ends the chain (`events.cpp:711-717`, `:732-738`).
- `WorldHitscanFired` runs after the trace and puff (`p_map.cpp:5106`). It is **skipped** on a clean miss
  with no forced puff (`p_map.cpp:4940-4943`) and on every `LAF_NOINTERACT` path (`p_map.cpp:4935-4938`,
  `:4968-4971`, `:5041-5044`).
- `WorldRailgunFired` runs after the rail trace (`p_map.cpp:5838`). Its `AttackLineFlags` is the trace
  flag word built at `p_map.cpp:5621`, not the rail flags.

```
override bool WorldHitscanPreFired(WorldEvent e)
{
    // Cancel every monster hitscan while a mod-defined shield is up.
    if (e.Thing && e.Thing.bIsMonster && rsShieldUp)
        return true;
    return false;
}

override void WorldHitscanFired(WorldEvent e)
{
    // e.AttackPos = start of the trace, e.DamagePosition = puff position, e.Inflictor = the puff (may be null)
    Actor.Spawn("RSTracerDot", e.DamagePosition);
}
```

**Gotchas.**
- `AttackPos` is empty in the PreFired hooks (§2.3). Work out the muzzle yourself.
- In VR, the engine may replace the hitscan origin and direction with the hand pose inside
  `P_LineAttack` (`_BASELINE_FACTS` §1a lists the branches). The PreFired event carries the caller's
  angle and pitch (`events.cpp:1831-1832`), filled before that code runs.
- A veto here also stops monsters' and other mods' hitscans. Check `e.Thing` and `e.AttackPuffType`.

### 5.5 Lines: `WorldLinePreActivated`, `WorldLineActivated` — EXISTS, S

**What they do.** `P_ActivateLine` first runs its own activation test (`p_spec.cpp:162-165`), then calls
`WorldLinePreActivated` (`:171`). If `ShouldActivate` is false after the last handler, it returns false before the
key check and before the special runs (`:172-180`). `WorldLineActivated` fires only if the special reported
success (`:183`).

`ShouldActivate` is passed down the chain: each handler sees the value the previous one left, and the last
writer wins (`events.cpp:819-825`, `:1984-1987`).

```
override void WorldLinePreActivated(WorldEvent e)
{
    // Block every use-activation by a player who lacks a mod-defined token.
    if (e.Thing && e.Thing.Player && !e.Thing.FindInventory("RSPass"))
        e.ShouldActivate = false;
}
```

(`FindInventory` is `wadsrc/static/zscript/actors/actor.zs:937`; see `06_GRAB_INTERACTION` §3 for the line-use path. `ActivationType`
holds the activation bits passed to `P_ActivateLine`, `p_spec.cpp:155`.)

### 5.6 Destructible geometry: `WorldSectorDamaged`, `WorldLineDamaged` — EXISTS, S

**What they do.** Called before health is taken from a line or sector, only on the first (group-level)
call (`p_destructible.cpp:125-129`, `:161-165`). The handler may write `NewDamage`; the result replaces the
damage, and a result of 0 stops the hit (`p_destructible.cpp:128-131`, `:164-167`).

**Static handlers cannot change it.** The dispatcher calls the static list and throws its return value
away, then chains the per-map handlers (`events.cpp:837-841`, `:846-850`). Put damage changes in an
`EventHandler`.

```
class RSArmorWalls : EventHandler
{
    override void WorldLineDamaged(WorldEvent e)
    {
        if (e.DamageType != 'RSDrill') e.NewDamage = 0;      // only the drill breaks walls
    }
}
```

### 5.7 `WorldLightning` — EXISTS, S

Fires on each lightning flash, just before ACS LIGHTNING scripts (`a_lightning.cpp:192-194`). The event
carries only `IsSaveGame` and `IsReopen` (`events.cpp:2052-2062`).

```
override void WorldLightning(WorldEvent e) { rsFlashTic = Level.time; }
```

### 5.8 `WorldTick` — EXISTS, S plus your code

**What it does.** Once per tic per level, at §4.3 step d. No event struct (`events.zs:177`).

```
class RSRegen : EventHandler
{
    override void WorldTick()
    {
        if (Level.time % 35) return;
        for (int i = 0; i < MAXPLAYERS; i++)
        {
            if (!playeringame[i] || !players[i].mo) continue;
            if (players[i].mo.Health > 0 && players[i].mo.Health < 50)
                players[i].mo.GiveInventoryType("RSRegenTick");
        }
    }
}
```

(`MAXPLAYERS` is `wadsrc/static/zscript/constants.zs:3`.)

**Gotchas.**
- Runs on every machine in a net game. Never branch on `consoleplayer` here (§6).
- Not called while paused (§4.2). `UiTick` still is.
- A `StaticEventHandler.WorldTick` runs before every per-map `WorldTick` (`events.cpp:638-643`, `:1064`).
- `Thinker.Tick` on your own thinker is the alternative when you need a place inside the thinker order
  (see `06_GRAB_INTERACTION` and `10_TIME` for stat-number ordering).

### 5.9 Player hooks — EXISTS, S

| Hook | Fires | Notes |
|---|---|---|
| `PlayerEntered` | once per player at the end of level setup (`g_level.cpp:1501-1507`); also when a bot is added (`b_game.cpp:399-400`) | `IsReturn` true on same-hub re-entry (`g_level.cpp:1507`). Dropped while a save is restored unless it is a hub return (`events.cpp:855-858`) |
| `PlayerSpawned` | when a player pawn is spawned for a player in the `PST_ENTER` state, or `PST_LIVE` outside a save load, right after ACS ENTER scripts start (`p_mobj.cpp:5834-5839`) | fires during map load, before `PlayerEntered` and `WorldLoaded` (§4.4) |
| `PlayerRespawning` | when a dead player tries to respawn (`g_game.cpp:1899-1905`) | return false to refuse: the player stays dead. Not asked for forced reborns (`!force`, `:1901`) or the resurrect path |
| `PlayerRespawned` | after a reborn spawn (`p_mobj.cpp:5841-5862`) and after `player_t::Resurrect` (`p_user.cpp:718`, `:754`) | |
| `PlayerDied` | inside `AActor::Die` for a player, after the obituary and before ACS DEATH scripts (`p_interaction.cpp:626-635`) | `WorldThingDied` fired earlier in the same call (`:419`) |
| `PlayerDisconnected` | when a player leaves (`g_game.cpp:1960-1986`) or a bot is removed (`b_game.cpp:429`) | reverse order (`events.cpp:908-914`) |

```
class RSLoadout : EventHandler
{
    override void PlayerSpawned(PlayerEvent e)
    {
        let pmo = players[e.PlayerNumber].mo;
        if (pmo) pmo.GiveInventoryType("RSStarterKit");
    }

    override bool PlayerRespawning(PlayerEvent e)
    {
        return rsLivesLeft[e.PlayerNumber] > 0;             // false = stay dead
    }
}
```

**Gotcha.** In single player without respawn enabled, a dead player does not reach `PlayerRespawning`:
`DoReborn` reloads a save or restarts the map instead (`g_game.cpp:1882-1897`).

### 5.10 Render hooks: `RenderUnderlay`, `RenderOverlay` — EXISTS, S-M

**What they do.** Both are `ui`. `RenderUnderlay` draws under the status bar and HUD; `RenderOverlay` draws
over them and under the console and menus (§4.5). Both receive the same `RenderEvent` (§2.3). Draw with
the `Screen` functions (`base.zs:551-564`).

```
class RSHud : EventHandler
{
    override void RenderOverlay(RenderEvent e)
    {
        let p = players[consoleplayer];                    // ui scope: consoleplayer is correct here
        if (!p.mo) return;
        Screen.DrawText(smallfont, Font.CR_GOLD, Screen.GetWidth() / 2, 40,
                        String.Format("HP %d", p.health));
    }
}
```

**They are not called when:**
- the game state is not a level or title level, or `gametic` is 0 (`d_main.cpp:1063`);
- `hud_toggled` is on (`d_main.cpp:1075`; the cvar is at `d_main.cpp:369`).

**In VR (source reading).**
- The hooks run once per frame, after both eyes' 3D passes (§4.5). There is no per-eye call and no eye
  index in `RenderEvent`.
- Their draws go into the shared 2D list. The VR flush draws that list once per eye
  (`gl_postprocess.cpp:127-146`; the GLES backend has the same loop,
  `src/common/rendering/gles/gles_postprocess.cpp:126-141`).
- Before the list is drawn, `AdjustHud` swaps in a HUD projection with an identity view matrix
  (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:325-340`). That projection places the whole
  2D screen as one quad at `vr_hud_distance`, scaled by `vr_hud_scale`, rotated by `vr_hud_rotate`, with a
  per-eye shift from `vr_hud_stereo` (`hw_openxrdevice.cpp:268-316`).
- So everything a render hook draws lands on that HUD quad, the same image in both eyes. Screen
  coordinates do not map to directions in the world.
  **One exception: `Screen.Dim`.** In VR every `Dim` is flagged "outside 2D" (`src/common/2d/v_draw.cpp:1740-1742`)
  and drawn across the whole eye image before the HUD quad, which skips flagged commands
  (`src/common/rendering/hwrenderer/hw_draw2d.cpp:125-132`). So a `Screen.Dim` from `RenderOverlay` tints the
  full view. See `17_PARTICLES_FX` §7.3. (Corrected 2026-12-08 after the checks of reports 16 and 17.)
- On Quest the engine switches the screen layer off while a level is running with no menu open, and on
  otherwise (`hw_openxrdevice.cpp:541-549`). The Quest build's test is "virtual screen or cinema mode"
  (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:83-86`, `:107-110`).
- **Screen layer off (normal play).** The 2D list is drawn into each eye's own image on the HUD quad
  described above, and the two eye images are submitted as a projection layer
  (`gl_postprocess.cpp:138-143`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2121-2149`).
- **Screen layer on (menu open, cinema mode).** `AdjustHud` is skipped (`gl_postprocess.cpp:138-141`) and
  one image is submitted as a quad layer 4.0 by 4.5 metres, standing 4 m in front of the player along the
  stored yaw (`TBXR_Common.cpp:2150-2179`, `QzDoom_OpenXR.cpp:112-115`). The yaw is frozen while the layer
  is on (`QzDoom_OpenXR.cpp:187-195`), but the quad's position is taken from the head's position every
  frame (`TBXR_Common.cpp:2169-2173`): it does not turn with the head, yet it follows a player who walks. Render hooks still run when a menu is open over a level,
  because the frame code does not test the menu (`d_main.cpp:1063-1117`).
- **Where the HUD quad is, by the source defaults:** 1 m away, scale 0.25, tilted 10 degrees, roll held
  level, pitch following the head (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:131-136`). The
  view matrix is identity (`hw_openxrdevice.cpp:335`), so the quad is placed relative to the head and
  moves with it. All six values are archived user cvars, so a player's install can differ.
- **`hud_toggled` is off by default** (`d_main.cpp:369`). It changes through `D_ToggleHud`, which the
  `togglehud` console command calls (`d_main.cpp:371-394`), or when the cvar is set directly. A player who has toggled the HUD off gets no
  render hook calls at all.
- **`ViewPos` is the player's view point, not an eye.** The eye loop shifts a per-eye copy of the
  viewpoint (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:153`, `hw_entrypoint.cpp:161-162`, `:182`);
  `RenderEvent` reads the unshifted global (`events.cpp:2078-2079`). The per-eye shift holds half the eye
  distance and a height term, headset height minus the Doom view height (`hw_openxrdevice.cpp:212-219`).
  Neither is in `ViewPos`.
- **`ViewPos` X and Y do follow the head.** Each frame the Quest path moves the player pawn itself by the
  headset's horizontal travel (`hw_openxrdevice.cpp:665-687`; the travel is measured at
  `QzDoom_OpenXR.cpp:197-208` and turned to map axes at `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:211-215`).
  Unless the player uses a crouch button, headset height is also fed into the pawn's crouch factor
  (`hw_openxrdevice.cpp:574-578`).
- **`ViewAngle` follows the headset yaw.** The Quest path writes it into `vp.Angles.Yaw`
  (`hw_openxrdevice.cpp:744-751`).
- **`ViewPitch` follows the headset only through the player's own pitch.** The headset pitch change is
  added to the local view pitch each frame (`hw_openxrdevice.cpp:727-731`, `g_game.cpp:942-964`), which
  goes out in the next ticcmd (`g_game.cpp:849`). The exact per-frame headset pitch and roll are written
  to `vp.HWAngles` (`hw_openxrdevice.cpp:740-741`), which `RenderEvent` does not carry.
- **`ViewRoll` is not the headset roll.** It reads `vp.Angles.Roll` (`events.cpp:2082`); the headset roll
  goes to `HWAngles` only.

**Cannot do (WALL).**
- Draw into the 3D scene, or per eye. Missing piece: a hook inside the eye loop
  (`hw_entrypoint.cpp:146-210`) with the eye's matrices.
- Run before the scene is drawn: `RenderFrame` is disabled (§2.2).
- World-anchored markers from 2D: there is no projection in `RenderEvent`, and in VR the 2D layer is a
  floating quad. Use actors, particles or VisualThinkers from play code instead (`12_MODEL_LOOKS` §13).

**What still works well.** Feeding a post-process uniform each frame from `RenderOverlay`
(`12_MODEL_LOOKS` §12), and any HUD-quad text or gauges.

### 5.11 Input: `InputProcess`, `UiProcess` — EXISTS; on Quest only `InputProcess` gets controller input

**How an event travels.** `D_ProcessEvents` gives each event to the console, then the menu, then
`G_Responder` (`d_event.cpp:93-102`). `G_Responder` calls the handlers first, before chat, the status bar,
the automap and key bindings (`g_game.cpp:1091`, `:1139-1158`). Returning true eats the event.

**Inside `Responder`** (`events.cpp:916-968`):
- A handler with `IsUiProcessor` false gets non-GUI events through `InputProcess` (`:953-963`).
- A handler with `IsUiProcessor` true gets GUI events through `UiProcess` and never gets `InputProcess`
  (`:939-952`, `:959-960`). It only gets mouse GUI events if `RequireMouse` is also true (`:946-947`).
- Handlers are asked in reverse list order (highest `Order` first), per-map list first, then the static
  list (`:942`, `:956`, `:965`).
- If any handler in the list has `IsUiProcessor` set, input-type mouse events (movement and mouse
  buttons) are swallowed before any handler sees them (`:920-937`).
- A UI processor also makes the engine ask for GUI capture (`d_main.cpp:2791-2809`) and, with
  `RequireMouse`, a native mouse cursor (`d_main.cpp:2847-2850`).

```
class RSInput : EventHandler
{
    override bool InputProcess(InputEvent e)
    {
        if (e.Type == InputEvent.Type_KeyDown && e.KeyScan == InputEvent.Key_Pad_A)
        {
            EventHandler.SendNetworkEvent("rs_ping");      // ui -> play, see 5.12
            return true;                                   // eat it: the key's binding will not run
        }
        return false;
    }
}

class RSPanel : EventHandler
{
    override void OnRegister() { IsUiProcessor = false; }

    override bool UiProcess(UiEvent e)                     // only while IsUiProcessor is true
    {
        if (e.Type == UiEvent.Type_KeyDown && e.KeyChar == UiEvent.Key_Escape)
        {
            EventHandler.SendNetworkEvent("rs_panel", 0);  // let play code clear IsUiProcessor
            return true;
        }
        return false;
    }

    override void NetworkProcess(ConsoleEvent e)
    {
        if (e.Name == "rs_panel" && e.Player == consoleplayer) IsUiProcessor = (e.Args[0] != 0);
    }
}
```

`IsUiProcessor` is a plain field on a `play` class, so it is set from play code; the `consoleplayer` test
above is the standard way to make that per-machine, at the cost of the handler's saved state differing
between machines (see §6).

**Gotchas.**
- `InputProcess` is `ui`. It cannot change play state. Send a network event.
- It does not see keys the console or an open menu consumed (`d_event.cpp:95-98`).
- Eating a key-down also hides it from bindings, so a `+button` never starts. Eat only what you own.
- Mouse-move events take a different road: they are offered to the handlers when posted
  (`d_main.cpp:2816-2840`, called from `d_event.cpp:162`), and `G_Responder` skips the handlers for them
  (`g_game.cpp:1091`).

**On Quest (the OpenXR build).** Traced through the wrapper's input files.

*When input is read.* Once per rendered frame. The VR mode's `SetUp` calls `TBXR_FrameSetup`
(`hw_openxrdevice.cpp:521-525`), which is guarded to run once per frame
(`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1934-1939`, `:2003`) and calls `VR_HandleControllerInput`
(`TBXR_Common.cpp:1995-1999`). That reads the OpenXR actions into two button words
(`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:430-500`) and runs `HandleInput_Default` for the control scheme
(`QzDoom_OpenXR.cpp:397-417`). So events are posted while a frame is being drawn and are handed to
`InputProcess` at the next `D_ProcessEvents` (§4.1).

*What is posted.* Every button goes through the engine's `Joy_GenerateButtonEvents`
(`QuestZDoom:Projects/Android/jni/QzDoom/VrInputCommon.cpp:32-37`, `VrInputDefault.cpp:39`), which posts a plain key event,
`EV_KeyDown` on press and `EV_KeyUp` on release (`src/common/engine/m_joy.cpp:328-345`). So
`InputProcess` gets `Type_KeyDown` / `Type_KeyUp` with these `KeyScan` values. "Dominant" is the weapon
hand; `vr_control_scheme` picks it (`QzDoom_OpenXR.cpp:401-415`). The wrapper's key codes
(`QuestZDoom:Projects/Android/jni/QzDoom/doomkeys.h`) are the same numbers as `InputEvent.EDoomInputKeys`
(for example `KEY_PAD_A` 0x1C0 at `doomkeys.h:131`, `Key_Pad_A` at `inputevents.zs:233`).

| Control | `KeyScan` sent | With dominant grip held (only if `vr_secondary_button_mappings`) | `VrInputDefault.cpp` |
|---|---|---|---|
| Menu button, either hand | `KEY_ESCAPE`; the key-down opens the menu before any handler sees it (`src/common/menu/menu.cpp:860-865`, `d_event.cpp:95-98`) | same | `:48-49` |
| Dominant trigger | `KEY_PAD_RTRIGGER` | `KEY_PAD_LTRIGGER` | `:338-341`, `:378-381` |
| Dominant button 1 (A, or X when left-handed) | `KEY_PAD_A` | `KEY_PAD_LTHUMB` | `:344-347`, `:384-387` |
| Dominant button 2 (B, or Y) | `KEY_PAD_B` | `KEY_BACKSPACE` | `:350-353`, `:390-393` |
| Dominant stick click | `KEY_ENTER` | `KEY_TAB` | `:356-359`, `:396-399` |
| Dominant thumb rest (touch) | `KEY_JOY5` | `KEY_JOY6` | `:362-365`, `:402-405` |
| Dominant grip | `KEY_PAD_LTRIGGER` (when it is not acting as the shift) | — | `:369-372`, `:52-55` |
| Off-hand trigger | `KEY_LSHIFT` | `KEY_LALT` | `:413-416`, `:451-454` |
| Off-hand button 1 (X, or A) | `KEY_PAD_X` | `KEY_PGDN` | `:419-422`, `:457-460` |
| Off-hand button 2 (Y, or B) | `KEY_PAD_Y` | `KEY_PGUP` | `:425-428`, `:463-466` |
| Off-hand stick click | `KEY_SPACE` | `KEY_HOME` | `:431-434`, `:469-472` |
| Off-hand thumb rest (touch) | `KEY_JOY7` | `KEY_JOY8` | `:437-440`, `:475-478` |
| Off-hand grip | `KEY_PAD_RTHUMB` | `KEY_PAD_DPAD_UP` (only without `vr_two_handed_weapons`) | `:442-445`, `:480-483` |
| Primary (turn) stick past 0.7, up / down | `KEY_MWHEELUP` / `KEY_MWHEELDOWN`, and `KEY_JOYAXIS4PLUS` / `MINUS` | `KEY_JOYAXIS8PLUS` / `MINUS` | `:308-320`, `:516-524`, `:556-564` |
| Primary stick past 0.7, right / left | `KEY_JOYAXIS3PLUS` / `MINUS`; also `KEY_MWHEELLEFT` / `RIGHT` when `vr_snapTurn` is 0 | `KEY_JOYAXIS7PLUS` / `MINUS` | `:323-331`, `:496-504`, `:536-544` |
| Secondary (move) stick past 0.7 | `KEY_JOYAXIS1PLUS` / `MINUS` (x), `KEY_JOYAXIS2PLUS` / `MINUS` (y) | `KEY_JOYAXIS5` / `KEY_JOYAXIS6` pairs | `:486-494`, `:506-514`, `:526-534`, `:546-554` |

In control scheme 11 (left-handed alt) the face-button rows swap hands: the "dominant button" codes come
from the off-hand controller's buttons and the reverse (`VrInputDefault.cpp:83-94`). Triggers and grips become buttons at half travel (`OpenXrInput.cpp:463-464`, `:469-470`). `vr_switch_sticks`
swaps which hand's stick is "primary" (`VrInputDefault.cpp:57-71`).

*What is not an event.*
- **Analog stick movement.** The move stick is filtered and stored as two floats
  (`VrInputDefault.cpp:241-257`) that the ticcmd builder reads directly (`g_game.cpp:834-841`). Only the
  0.7 threshold crossings in the table are events.
- **Snap and smooth turning.** Handled inside the input code (`VrInputDefault.cpp:263-303`).
- **Head and hand poses.** Written to globals here (`VrInputDefault.cpp:144-202`) and copied to the pawn by
  the engine. Read them in play code (`_BASELINE_FACTS` §1).
- **Touch states** other than the thumb rest, and trigger or grip analog values: read by the layer
  (`OpenXrInput.cpp:460-472`) but never posted.

*Menus.* The same key events are posted whether or not a menu is open: only the pose and movement block
is skipped (`VrInputDefault.cpp:120-121`). The menu reads controller key events itself
(`src/common/menu/menu.cpp:730-737`, `:772-777`) and gets them before the handlers (`d_event.cpp:95-98`).

**`UiProcess` on Quest: WALL.**
- `UiProcess` is only called for GUI-type events (`events.cpp:939-952`).
- Nothing in the Quest build makes one. The wrapper posts key events only (above); the platform event
  pump and GUI-capture functions are empty (`src/posix/nosdl/i_input.cpp:34-52`); and the only VR code that
  posts GUI events is the desktop OpenVR path (`gl_openvr.cpp:1494-1508`), which the Android build does
  not use (it is built with `USE_OPENXR`, `mobile/Android_src.mk:15`).
- So a handler with `IsUiProcessor` set receives nothing from the controllers: no `UiProcess` (no GUI
  events exist) and no `InputProcess` (UI processors are skipped, `events.cpp:959-960`).
- **Game input does not stop.** The controller key events still go to every other handler and then to
  the bindings (`events.cpp:953-967`, `g_game.cpp:1150-1158`). The only events a UI processor blocks are
  mouse movement and the keys `KEY_MOUSE1`-`KEY_MOUSE8` (`events.cpp:931-937`); the stick's
  `KEY_MWHEEL*` codes are outside that range (`inputevents.zs:161-168`, `:188-191`).
- Missing piece: a translation from controller key events to GUI events while a UI processor is active.
- **Stock workaround:** leave `IsUiProcessor` false and run the custom UI from `InputProcess`: read the
  `KeyScan` codes in the table, return true to eat them while the UI is open, and send the result with a
  network event.

**On the desktop OpenVR path (PC).** Controller buttons are also key events, with a different mapping,
for example grip → `KEY_PAD_LSHOULDER`, A → `KEY_PAD_A`, trigger → `KEY_PAD_LTRIGGER`, each offset by hand
(`src/rendering/gl/stereo3d/gl_openvr.cpp:1541-1544`, `:1585-1606`). While the menu is on, that path
posts GUI key events instead (`gl_openvr.cpp:1555-1569`, `:1494-1508`). A mod that reads raw `KeyScan`
values must handle both mappings, or use bindings.

### 5.12 Network events — EXISTS, S

**`SendNetworkEvent` → `NetworkProcess`.**
- `SendNetworkEvent` is `clearscope` and static (`events.zs:225`). It only works in a level or title level
  (`events.cpp:383-384`).
- It writes the name, three ints and a "manual" byte into this machine's outgoing command stream
  (`events.cpp:386-392`).
- Every machine runs it when it runs that player's commands for the tic
  (`g_game.cpp:1372-1382` → `d_protocol.cpp:493-513` → `d_net.cpp:2759-2768`), and it arrives in
  `NetworkProcess` with `e.Player` set to the sender (`events.cpp:2322-2340`).
- **Every handler gets every event** from every mod (`events.cpp:978-984`). Prefix your names.

```
class RSNet : EventHandler
{
    override void NetworkProcess(ConsoleEvent e)
    {
        if (e.Name != "rs_ping") return;
        if (e.IsManual) return;                            // typed in the console: ignore
        let pmo = players[e.Player].mo;
        if (pmo) Actor.Spawn("RSPingMarker", pmo.Pos);
    }
}
```

**`SendNetworkCommand` / `SendNetworkBuffer` → `NetworkCommandProcess`** (`version "4.12"`).
- `SendNetworkCommand(cmd, ...)` takes pairs of a type tag and a value
  (`events.cpp:404-440`, `:449-490`). A wrong value type aborts the VM (`events.cpp:57`, `:73`, `:86`).
- `SendNetworkBuffer(cmd, buffer)` sends what was added to a `NetworkBuffer` (`events.cpp:495-539`).
- The payload size goes out as a 16-bit number (`events.cpp:444`, `:502`; read at `d_net.cpp:2778`).
- Each handler gets the same `NetworkCommand`, rewound to the start after each one (`events.cpp:2263-2275`).

```
// ui side
EventHandler.SendNetworkCommand('rs_aim', NET_DOUBLE, 12.5, NET_INT, 3, NET_STRING, "left");

// or, with a buffer
let b = new("NetworkBuffer");
b.AddVector3((10, 20, 30));
b.AddName('left');
EventHandler.SendNetworkBuffer('rs_aim2', b);

// play side
override void NetworkCommandProcess(NetworkCommand cmd)
{
    if (cmd.Command == 'rs_aim')
    {
        double a = cmd.ReadDouble();
        int    n = cmd.ReadInt();
        string s = cmd.ReadString();
    }
    else if (cmd.Command == 'rs_aim2')
    {
        Vector3 v = cmd.ReadVector3();
        Name hand = cmd.ReadName();
    }
}
```

**`SendInterfaceEvent` → `InterfaceProcess`.** A play-to-ui call for one player. It runs
`InterfaceProcess` at once, on the calling machine, only if `playerNum == consoleplayer`
(`events.cpp:1672-1685`, `:2281-2299`). Nothing goes over the network. Call it from play code that runs on
every machine and only that player's machine reacts.

```
// play scope, runs on every machine:
EventHandler.SendInterfaceEvent(victim.PlayerNumber(), "rs_hitflash", 20);

// ui scope, runs only for that player:
override void InterfaceProcess(ConsoleEvent e)
{
    if (e.Name == "rs_hitflash") rsFlashTics = e.Args[0];   // field must be ui-writable; see report 14
}
```

**Gotchas.**
- **Send from ui code or from code that runs for one player.** `SendNetworkEvent` called from play code
  runs on every machine, and each machine writes it into its own stream (`events.cpp:386-392`). The result
  is one event per player, each with a different `e.Player`.
- `NetworkProcess` runs at §4.2 step 3: before `UiTick`, before `PlayerThink` and `WorldTick`, and also
  while paused.
- `netevent` in the console sends any name and any three ints (`events.cpp:2433-2456`). Treat
  `IsManual` events as untrusted.
- Net events are part of the command stream, so they are written to demos with it
  (`d_protocol.cpp:509-510` keeps the data when recording).

### 5.13 `ConsoleProcess` — EXISTS, S

**What it does.** The console command `event <name> [a1] [a2] [a3]` calls `ConsoleProcess` at once on the
local machine, in ui scope, with `Player` -1 and `IsManual` true (`events.cpp:2414-2431`, `:2301-2319`).
It is not networked. Use it for local debug toggles and ui-only commands. A key can be bound to it (the
command is a normal `CCMD`; binds are report 21).

```
override void ConsoleProcess(ConsoleEvent e)
{
    if (e.Name == "rs_debug") Console.Printf("debug arg %d", e.Args[0]);
}
```

The dispatcher runs on the primary level's list (`events.cpp:2429`), so with no level loaded only static
handlers hear it.

### 5.14 `CheckReplacement`, `CheckReplacee` — EXISTS, S

**What they do.** `CheckReplacement` runs every time the engine asks for a class's replacement
(`info.cpp:599-626`): map things (`p_mobj.cpp:6076`), `Spawn` with replacement allowed
(`p_mobj.cpp:4990`), puffs (`p_map.cpp:4807`, `:5615`), and the script call `GetReplacement`
(`src/scripting/vmthunks_actors.cpp:1417-1419`). It is asked before the static `replaces` chain and skill
replacements (`info.cpp:618-626`).

- `e.Replacement` starts as the class's static replacement (`info.cpp:619`) and each handler sees what the
  one before left (`events.cpp:1037-1038`, `:2350`).
- All handlers always run. `IsFinal` does not stop later handlers; it only stops the engine from following
  the static chain afterwards (`info.cpp:622-626`).
- Setting `Replacement` to the replacee itself is ignored (`events.cpp:2353-2354`).
- With `IsFinal` false and a changed `Replacement`, the engine goes on and asks for the replacement of
  the new class (`info.cpp:635-645`).

`CheckReplacee` is the reverse lookup (`info.cpp:657-686`): it lets a mod say "this class stands in for
that one", for code that asks what an actor replaced.

```
class RSReplacer : StaticEventHandler
{
    override void CheckReplacement(ReplaceEvent e)
    {
        if (e.Replacee == 'ZombieMan' && Level.MapName ~== "MAP01")
        {
            e.Replacement = 'ShotgunGuy';
            e.IsFinal = true;
        }
    }

    override void CheckReplacee(ReplacedEvent e)
    {
        if (e.Replacement == 'ShotgunGuy' && Level.MapName ~== "MAP01")
            e.Replacee = 'ZombieMan';
    }
}
```

**Gotchas.**
- It is play scope and it runs during map load, in a net game on every machine. It must give the same
  answer everywhere: no `consoleplayer`, no ui-side data, no unsynced random numbers.
- It is not cached. Keep it to a few comparisons.
- Dynamic light setup calls the lookup with no level, and handlers are skipped (`info.cpp:620-622`,
  `src/r_data/a_dynlightdata.cpp:50`).

### 5.15 `NewGame` — EXISTS, S

Fires when a level is loaded as the start of a new game, not on a save load (`g_level.cpp:664` passes
`!savegamerestore`). Static handlers get it before the level is set up (`g_level.cpp:1450-1453`); per-map
handlers get it right after they are created, before the map is loaded (`p_setup.cpp:482-485`). The level's
actors do not exist yet in either.

```
class RSCore : StaticEventHandler
{
    int rsRunSeed;
    override void NewGame() { rsRunSeed = 0; }             // reset session state: static fields persist
}
```

It also fires when the map restarts after a single-player death without a save
(`g_game.cpp:1891-1894` calls `G_InitNew`).

### 5.16 `UiTick`, `PostUiTick` — EXISTS, S

`UiTick` runs every tic before the playsim; `PostUiTick` runs every tic after it (§4.2). Both are `ui`.
They run when the game is paused and outside levels (static handlers only then). No tics run at all
while the app itself is paused from outside (`src/d_net.cpp:1916-1917`), so they stop then too. Use `UiTick` to sample
ui-side state at 35 Hz and send a network event; use `PostUiTick` to read the world after it moved.

```
override void UiTick()
{
    if (gametic % 35 == 0 && players[consoleplayer].mo)
        EventHandler.SendNetworkEvent("rs_heartbeat");
}
```

(`gametic` is `doombase.zs:14`.)

### 5.17 `OnRegister`, `OnUnregister`, `OnEngineInitialize` — EXISTS, S

- `OnRegister`: set `Order`, `IsUiProcessor`, `RequireMouse` (`events.zs:153-155`). Runs on creation and
  again after every save load and hub snapshot read (§3.2). Make it safe to run twice.
- `OnUnregister`: runs when the handler is destroyed (§3.2). The level may be half torn down.
- `OnEngineInitialize`: static handlers only, once, at the end of engine init (§3.2).

```
class RSCore : StaticEventHandler
{
    override void OnEngineInitialize() { Console.Printf("RS core ready"); }
}
```

---

## 6. Netplay and save-game rules

**Netplay.**

| Hook group | Runs on | Rule |
|---|---|---|
| All `World*`, `Player*`, `NetworkProcess`, `NetworkCommandProcess`, `CheckReplacement`, `CheckReplacee`, `NewGame`, `WorldTick` | every machine, as part of the playsim | must be deterministic; do not read `consoleplayer` or ui-only data to change play state |
| `RenderOverlay`, `RenderUnderlay`, `InputProcess`, `UiProcess`, `UiTick`, `PostUiTick`, `ConsoleProcess`, `InterfaceProcess` | the local machine only | may read play data; change play state only through `SendNetworkEvent` / `SendNetworkCommand` / `SendNetworkBuffer` |

- The declared scopes are in §2.2. How the compiler enforces `ui` and `play` belongs to report 14; the
  one-place netplay rule list belongs to report 22.
- `SendNetworkEvent` from play code multiplies by the player count (§5.12).
- Handler order is the same on every machine as long as every machine loads the same MAPINFO, because
  the lists are built from it in order (`events.cpp:600-620`).
- `PlayerDisconnected` runs inside the tic on every remaining machine (`g_game.cpp:1253-1256`).
- Per-machine writes to a per-map handler's fields (as in the `RSPanel` example) put different data in
  each machine's saves. Keep such fields `ui`-side or `transient` (report 14).

**Save games.**

| Thing | Rule | Source |
|---|---|---|
| `EventHandler` objects and their fields | saved with the level and with hub snapshots | `p_saveg.cpp:1026-1027`; `events.h:277-296` |
| `StaticEventHandler` objects | not saved; fields keep whatever the session has | `events.cpp:335-338` |
| Which handlers exist after a load | exactly the ones in the save. MAPINFO is not consulted | `events.cpp:591-593` |
| A handler class added to the mod after the save was made | **missing** in that level until a new level is loaded | same |
| A handler class removed from the mod | the save refers to a class that no longer exists; whether the load fails is not settled (see "Not settled") | `p_saveg.cpp:955-957` aborts on object errors |
| `OnRegister` | called again after a load | `p_saveg.cpp:1028` |
| `WorldLoaded` for per-map handlers | not called on a save load | `events.cpp:662` |
| `PlayerEntered` | not called on a save load | `g_level.cpp:1501-1504` |
| `PlayerSpawned` | not called on a save load for a live player | `p_mobj.cpp:5836` |
| `NewGame` | not called on a save load | `g_level.cpp:664` |
| List order after a load | the saved order | `events.h:291-292` |

Design rule that follows: **keep saved game state in an `EventHandler` (or an actor, thinker or
inventory item), keep session state in a `StaticEventHandler`, and rebuild caches in `OnRegister`.**
State kept in a `StaticEventHandler` survives a save load unchanged, which is wrong for anything that
should rewind with the save.

---

## 7. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| A handler with empty virtuals | one virtual lookup and an "is the body empty" test per event (`events.cpp:1710-1720`) | S, near zero |
| A non-empty `World*` hook | builds a `WorldEvent` (it contains a string and a rail-params struct, `events.h:375-412`) and makes one VM call, per handler, per event | S each |
| `WorldThingSpawned` / `WorldThingDestroyed` with a body | once per actor, including puffs, blood and missiles | M in heavy fights |
| `WorldTick` | one VM call per handler per tic; cost is your loop | S + yours |
| `CheckReplacement` with a body | every replacement lookup, uncached (§5.14) | S, M if slow |
| `RenderOverlay` / `RenderUnderlay` | once per frame, not per eye (§4.5); each 2D draw is then rendered once per eye (`gl_postprocess.cpp:130-145`) | S-M |
| `UiTick`, `PostUiTick` | one VM call per handler per tic | S |
| Net events | a few bytes in the tic's command stream (`events.cpp:386-392`) | S |
| Many handlers | every event walks both lists (`events.cpp:686-689`) | S per extra handler |

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| Change or cancel actor damage from a handler | `WorldThingDamaged` fires after the damage and reads nothing back (`p_interaction.cpp:1611-1634`, `events.cpp:1942-1959`) | `Actor.DamageMobj`, `TakeSpecialDamage`, `Inventory.ModifyDamage`, `AbsorbDamage` (§2.7) |
| Change destructible-geometry damage from a static handler | the static list's return value is dropped (`events.cpp:837`, `:846`) | do it in an `EventHandler` |
| A hook before the scene renders | `RenderFrame` is commented out (`events.zs:180`, `events.cpp:2088-2100`, `d_main.cpp:1066`) | `UiTick` / `WorldTick` at 35 Hz |
| Per-eye or world-space drawing from a render hook | hooks run once, after the eye loop, into the 2D list (`d_main.cpp:1069-1117`, `gl_postprocess.cpp:127-146`) | actors, particles, VisualThinkers; HUD-quad 2D |
| Know the HUD mode in a render hook | `HudState` has no script field (`events.h:372`, `events.cpp:1082-1087`) | none found |
| Register or create a handler from script | no native for it (`events.cpp:1632-1706`) | list every handler in MAPINFO and switch behaviour with fields |
| Re-sort handlers at runtime | `SetOrder` does not relink (`events.cpp:1632-1639`) | fix `Order` in `OnRegister` |
| New handler in an old save | MAPINFO handlers are not created on a save load (`events.cpp:591-593`) | put new logic in a `StaticEventHandler`, or wait for the next level |
| `WorldUnloaded` for per-map handlers on save load, quit or restart | only `ChangeLevel` calls the level list (`g_level.cpp:806-810`) | `OnUnregister`, or a static handler |
| `WorldThingDied` for missiles | `Die` returns first (`p_interaction.cpp:407-411`) | the missile's own states or `OnDestroy` |
| `WorldHitscanFired` on a clean miss | early return (`p_map.cpp:4940-4943`) | `WorldHitscanPreFired` sees every attempt |
| `WorldThingSpawned` at the moment of `Spawn()` | fired from the first-tick path (`dthinker.cpp:602-611`) | `BeginPlay` on your own classes; one-tic-late setup otherwise |
| Stop later handlers from seeing a replacement | every handler always runs (`events.cpp:1037-1038`) | agree on `Order` between mods |
| `UiProcess` / `IsUiProcessor` UI driven by Quest controllers | the Quest layer posts key events only (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputCommon.cpp:32-37`); no GUI events are made on that platform (`src/posix/nosdl/i_input.cpp:34-52`) | a UI on `InputProcess` (§5.11) |
| Analog stick, trigger or grip values as events | stored as floats and read by the ticcmd builder (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:241-257`, `g_game.cpp:834-841`) | the 0.7 threshold key events; the ticcmd move values in play code |
| Headset roll, exact headset pitch, or eye position in a render hook | written to `HWAngles` and to a per-eye copy (`hw_openxrdevice.cpp:740-741`, `hw_entrypoint.cpp:182`) | `Actor.HmdPosition` and the hand fields in play code (`_BASELINE_FACTS` §1) |

---

## Not settled

| # | Question | Why the source did not settle it | What would settle it |
|---|---|---|---|
| 1 | Do the `KeyScan` values in the §5.11 table arrive as listed on a headset, for every control scheme and with a player's own settings? | Settled by reading for the default scheme code path; `vr_control_scheme`, `vr_switch_sticks`, `vr_secondary_button_mappings`, `vr_snapTurn` and `vr_two_handed_weapons` change the mapping (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:52-106`), and none of it was run | On a headset: a handler that prints `e.Type` and `e.KeyScan` for every `InputProcess` call; press every button in each scheme |
| 2 | How many tics pass between `SendNetworkEvent` and `NetworkProcess` in single player on Quest? | It depends on the tic-building path in `d_net.cpp`, which was not traced end to end | Send from `UiTick` with `gametic` as an argument; print `gametic` on receipt |
| 3 | How far is `RenderEvent.ViewPos.Z` from the real eye height, and how many frames does `ViewPitch` lag the headset? | The source settles what each field is (§5.10): `ViewPos` lacks the per-eye height term (`hw_openxrdevice.cpp:219`) and `ViewPitch` comes through the ticcmd. The sizes depend on the player's height, `vr_height_adjust` and frame rate | Print `e.ViewPos.Z`, `e.ViewPitch` and the pawn's `HmdPosition` in `RenderOverlay` while standing, crouching and nodding |
| 4 | Is a `RenderOverlay` draw readable and comfortable on the HUD quad, and what `vr_hud_*` values does a fresh Quest install have? | Placement is settled from the source defaults (§5.10), but the six cvars are archived user settings (`hw_vrmodes.cpp:131-136`) and a launcher or config can change them; legibility cannot be read from code | Draw a grid and small text in `RenderOverlay` on a headset; print the six cvars |
| 5 | On hub re-entry, do the freshly created handler objects receive load-time events and then vanish, as §3.2 reads? | Read from two code paths (`p_setup.cpp:475`, `p_saveg.cpp:1026-1028`); not run | A per-map handler that counts `PlayerSpawned` and prints the count in `WorldLoaded` across a hub round trip |
| 6 | What happens when a save names a handler class that the mod no longer has? | Depends on the object reader's error path, not traced (`p_saveg.cpp:955-957`) | Save, remove the class, load |
| 7 | Largest safe `SendNetworkCommand` payload | The size field is 16 bits (`events.cpp:444`) and packets are capped (`MAX_MSGLEN`, `src/common/engine/i_net.h:23`); the splitting behaviour was not traced | Send growing payloads in a two-player game |
| 8 | Does a `StaticEventHandler` get `WorldThingSpawned` for the throwaway map actors on a save load? | By reading, no: they are destroyed before their first tick (§5.2). Not run | Count Spawned events across a save load |
| 9 | Is play code allowed to assign `IsUiProcessor` and is ui code refused? | Scope checking is in the compiler, not read for this report | Compile both forms; report 14 should state the rule |

---

## Conflicts with other reports

| # | Other report says | This report found | Citations |
|---|---|---|---|
| 1 | `10_TIME.md:263` and `:595-596`: `WorldThingDamaged` "has a writable `NewDamage`" that can make a graze cost less. `VR_MELEE_ON_QUESTZDOOM_2026-10-24.md:1334-1336` says the same. | `NewDamage` is only filled and read back for `WorldSectorDamaged` and `WorldLineDamaged`. `WorldThingDamaged` fires after the damage and reads nothing back. | `events.cpp:1942-1959` (no `NewDamage`), `:2015-2023`, `:2038-2046`; `p_interaction.cpp:1611-1612`, `:1630-1634` |
| 2 | `09_MOVEMENT.md:639-641`: `RenderOverlay` output is "a world-locked quad". | The HUD projection is built on the eye projection with an identity view matrix, so by reading the quad is placed relative to the head, not the world (roll held level by default). Not run. The "world-locked" description does fit the menu and cinema-mode screen layer, but only in part: that quad's yaw is frozen while it shows, and its position still follows the head (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2150-2179`). | `hw_openxrdevice.cpp:268-316`, `:333-337` |
| 3 | `05_GRAPPLE_ROPES.md:778`: "Store the anchor in a `StaticEventHandler`". | Static handler fields are not saved and are not reset by a save load. A rope anchor kept there survives a load of an older save. Use an `EventHandler`. | `events.cpp:335-338`; `p_saveg.cpp:1026-1027` |
| 4 | `05_GRAPPLE_ROPES.md:136`, `:212`, `:374` and `09_MOVEMENT.md:144` cite `p_tick.cpp:170` for the `WorldTick` call. | The call is on line 171; line 170 is the comment above it. | `p_tick.cpp:170-171` |
| 5 | `VR_MELEE_ON_QUESTZDOOM_2026-10-24.md:489` cites `d_main.cpp:1317` for `D_ProcessEvents`. | Line 1317 is `I_StartTic`; `D_ProcessEvents` is line 1318. | `d_main.cpp:1317-1318` |
| 6 | `src/events.h:498` (engine comment, repeated informally elsewhere): `WorldThingDamaged` is "called before P_DamageMobj". | The call sites are after the damage is computed. | `p_interaction.cpp:1611-1612`, `:1630-1634` |
| 7 | `_BASELINE_FACTS.md` and `COVERAGE.md` call the base "GZDoom 4.14.2" from `zscript.txt:1`. | Not a contradiction, but the engine's own version constants are 4.14.3, and that is the highest `version` a mod may declare without the parser's mismatch warning. | `src/version.h:51-53`; `zcc_parser.cpp:469-473` |
