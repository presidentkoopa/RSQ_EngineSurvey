# 23 — Save games: what survives a save and load, and what a mod update does to old saves

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every `path:line` is repo-relative at that tag.
Paths that start with `QuestZDoom:` are in the Quest wrapper repo, `github.com/emawind84/QuestZDoom` at tag
`qzd17.3` (the Android launcher and the native OpenXR layer). Unprefixed paths are the engine repo.

**The question:** on a stock QZD 17.3 install, what survives a save and load, what does not, and what
does a mod update do to saves made with the older version of the mod?

**How to read this.** Each capability is labelled the way the rest of this survey does it:
**EXISTS** (shipped, works as is), **BUILDABLE** (works with mod code), **HACK** (works, but through a
side door with a cost) or **WALL** (the engine cannot do it; the missing piece is named). Cost is
**S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Where a
behaviour follows from several pieces of code and was not seen running, the text says "by code
reading; confirm on device".

Covered elsewhere, not repeated here: the list of event hooks (`15_EVENTS`), CVARINFO
as a whole (`24_CVARS`), netplay rules (`22_NETPLAY_SYNC`). The time
report uses the actor serializer for its rewind wall (`10_TIME` §5.1) and left one save question open
(`10_TIME`, open item 5); §6 below settles it.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Script fields of actors, thinkers and map event handlers saved with no mod code | EXISTS | S | §4 |
| 2 | Keep a field out of the save (`transient`) | EXISTS | S | §4.3 |
| 3 | Keep a whole actor out of the save (`+NOSAVEGAME`) | EXISTS | S | §4.4 |
| 4 | A "just loaded" hook on a thinker or actor (`Thinker.OnLoad`) | EXISTS | S | §5 |
| 5 | A "just loaded" hook on a handler (`WorldLoaded` with `e.IsSaveGame`) | EXISTS for `StaticEventHandler` only; a map `EventHandler` gets `OnRegister` instead | S | §5 |
| 6 | A "about to save" hook | **WALL** | — | §5.4 |
| 7 | Data in a `StaticEventHandler` saved with the game | **WALL** (static handlers are never written) | — | §6.1 |
| 8 | Trigger an autosave from play code (`Level.MakeAutoSave`) | EXISTS | M (one save) | §7.3 |
| 9 | Trigger a named save from ui code (`SavegameManager.DoSave`) | BUILDABLE (by code reading; confirm on device) | M | §7.3 |
| 10 | Block saving from a mod | **WALL** (no flag, no event) | — | §7.4 |
| 11 | Post-process shader state restored on load | **WALL** in the engine; BUILDABLE by re-sending it | S | §6.2 |
| 12 | Canvas texture pixels restored on load | **WALL** in the engine; BUILDABLE by repainting | S-M | §6.2 |
| 13 | `A_ChangeModel` overrides, runtime translations, psprite layers, attached lights, decals, VisualThinkers, running ACS, playing sounds restored on load | EXISTS | S | §6.2 |
| 14 | Particles restored on load | **WALL** (never written) | — | §6.2 |
| 15 | Offhand weapon and its psprite layer restored on load | EXISTS | S | §9 |
| 16 | Hand and head poses restored on load | Not saved; rewritten by the renderer at the first frame after the load, which comes **after** the first tic | — | §9 |
| 16a | Save or autosave when the headset is taken off or the app is closed | **WALL** (the pause and destroy messages never reach the game) | — | §10.2 |
| 17 | Old saves keep loading after fields are added or removed | EXISTS | — | §8 |
| 18 | Old saves keep loading after a class with live instances is removed or renamed | **WALL** (load is refused) | — | §8 |
| 19 | Old saves keep loading after the map itself was edited | **WALL** (load is refused) | — | §8 |
| 20 | A mod version stamp checked by the loader | **WALL** (no such check); BUILDABLE as a saved field you test in `OnLoad` | S | §8.4 |

---

## 1. Ten facts that shape everything

1. **A save is a zip of JSON.** `info.json` (header), `globals.json` (game-wide state),
   `savepic.png`, and one `<map>.map.json` per level snapshot (`src/g_game.cpp:2601-2606`, `:2613`;
   `src/g_level.cpp:1945-1958`). The extension is `.zds` (`src/version.h:84`).
2. **Only objects reachable from the level are written.** The level serializer writes its roots
   (thinker lists, players, map event handlers, HUD messages and so on, `src/p_saveg.cpp:922-1066`).
   Every object pointer it meets is added to one object list (`src/common/engine/serializer.cpp:1274-1291`)
   and that list is written at the end (`serializer.cpp:639-664`). An object nothing saved points at is
   not in the file.
3. **Script fields are saved by name, inside a block named after the class that declares them.**
   (`src/common/objects/dobjtype.cpp:94-120`; `src/common/scripting/core/symbols.cpp:389-404`.) On load,
   a name the class no longer has is skipped with a developer message, and a field the save does not have
   keeps its fresh-object value (`symbols.cpp:414-443`). This is why most mod updates keep old saves
   loading.
4. **Classes are found by name. A missing class kills the load.** An object whose class no longer exists
   makes the level loader stop with "Failed to load savegame" (`serializer.cpp:691-699`, `:743-748`;
   `p_saveg.cpp:957`).
5. **The loader checks very little about the mod.** Engine signature, save version, the IWAD file name,
   the name of the file that holds the current map, and the map's checksum and array sizes
   (`g_game.cpp:2176-2230`, `:2056-2076`; `p_saveg.cpp:936-944`). There is no list of loaded mod files and
   no mod version in the save.
6. **A load builds the map from scratch first, then replaces every thinker.** The map is loaded and its
   things are spawned as on a new game (`src/maploader/maploader.cpp:3204`), then all thinkers are destroyed
   (`p_saveg.cpp:953`) and the saved objects are created without `BeginPlay` (`serializer.cpp:703`;
   `dobjtype.cpp:425-446`).
7. **There is no "about to save" event and no way to veto a save.** The save path calls the level
   serializer directly (`g_game.cpp:2496-2521`). State has to be in a saveable form at the end of every
   tic.
8. **Native fields are not saved by the script serializer.** Every `native` field is flagged transient
   (`src/common/scripting/frontend/zcc_compile.cpp:1544-1547`; `symbols.cpp:369-371`). A native field is
   saved only if the C++ class writes it by hand.
9. **`StaticEventHandler` objects are never saved and never reset by a load.** They are flagged
   transient when registered (`src/events.cpp:335-338`), and the serializer skips transient objects
   (`serializer.cpp:649`, `:1274`). Their fields keep whatever the running session put there.
10. **The VR hand and head poses are not in the save.** They are plain C++ members of the actor
    (`src/playsim/actor.h:1652-1668`) that `AActor::Serialize` does not write (`src/playsim/p_mobj.cpp:215-417`).
    The renderer rewrites them every frame (§9).

---

## 2. The save file and the flow

### 2.1 Saving

`G_SaveGame` queues the save (`g_game.cpp:2323-2357`), the next tic runs `G_DoSaveGame`
(`g_game.cpp:1295-1311`, `:2496`). Steps, in order:

| Step | What | Where |
|---|---|---|
| 1 | Refuse silently if no level is loaded or the game state is not `GS_LEVEL` | `g_game.cpp:2505-2508` |
| 2 | Freeze the clock if `cl_waitforsave` | `g_game.cpp:2515-2516` |
| 3 | Snapshot the current level into memory. A recoverable error here prints "Save failed" and returns | `g_game.cpp:2519-2535`; `p_saveg.cpp:1075-1090` |
| 4 | Render the 216x162 save picture | `g_game.cpp:2551`, `:2481-2494`; `version.h:131` |
| 5 | Write `info.json` | `g_game.cpp:2559-2568` |
| 6 | Write `globals.json` | `g_game.cpp:2571-2595` |
| 7 | Add every level snapshot held in memory (the current map plus hub maps) | `g_game.cpp:2606`; `g_level.cpp:1945-1967` |
| 8 | Write the zip, reopen it as a test, tell the save menu | `g_game.cpp:2613-2627` |
| 9 | Drop the current level's snapshot and unfreeze the clock | `g_game.cpp:2644-2649` |

**`info.json`** (`g_game.cpp:2559-2568`, `:2448-2479`): `Software` (name plus version string), `Engine`
(`"QZDOOM"`, `version.h:94`), `Save Version` (4560, `version.h:91`), `Title`, `Current Map`, `Game WAD`
(IWAD file name), `Map WAD` (file that holds the current map), `Creation Time`, `Comment`.

**`globals.json`** (list made by reading `g_game.cpp:2571-2595` top to bottom):

| Key or call | Content | Line |
|---|---|---|
| `G_SerializeHub` | intermission stats for hubs (`hubinfo`) | `g_game.cpp:2571`; `src/g_hub.cpp:186-189` |
| `servercvars` | every cvar with `CVAR_SERVERINFO`, minus `CVAR_NOSAVE`, `CVAR_IGNORE`, `CVAR_CONFIG_ONLY` | `g_game.cpp:2572`, `:2085-2104` |
| `ticrate`, `leveltime` | level time | `g_game.cpp:2574-2579` |
| `globalfreeze`, `startpos`, `laststartpos` | | `g_game.cpp:2581-2583` |
| `STAT_Serialize` | level statistics | `g_game.cpp:2585`; `src/gamedata/statistics.cpp:537` |
| `rngseed`, `rngs` | the state of every **named** RNG, keyed by the CRC of its name | `g_game.cpp:2586`; `src/common/engine/m_random.cpp:343-367` |
| ACS deferred scripts | scripts queued for other maps | `g_game.cpp:2587`; `g_level.cpp:2085` |
| `acsworldvars`, `acsglobalvars`, `acsworldarrays`, `acsglobalarrays`, `acsglobalstrings` | ACS world and global variables | `g_game.cpp:2588`; `src/playsim/p_acs.cpp:1674-1681` |
| `visited`, `randomclasses`, `playerclasses` | visited maps, player classes | `g_game.cpp:2589`; `g_level.cpp:1974-2005` |
| `nextskill` | pending skill change | `g_game.cpp:2592-2595` |

**One level snapshot** (`FLevelLocals::Serialize`, list made by reading `p_saveg.cpp:922-1066` top to
bottom):

| Key or call | Content | Line |
|---|---|---|
| `checksum` | MD5 of the map | `p_saveg.cpp:928` |
| `saveversion` | | `p_saveg.cpp:946` |
| `translations`, `usertranslations` | ACS-made and ZScript-made translation tables | `p_saveg.cpp:949`; `src/r_data/r_translate.cpp:78-152` |
| `objects` | every reachable object: `classtype`, its script fields, then its native fields | `serializer.cpp:639-664` |
| level scalars | flags, sky textures and speeds, fog, kill/item/secret counts, gravity, air control, `maptime`, `totaltime` | `p_saveg.cpp:961-982` |
| queues and singletons | body queue, corpse queue, spot state, FraggleScript thinker, ACS thinker, scroll offsets, automap, interpolator, frozen state | `p_saveg.cpp:983-995` |
| `acsmodules` | each ACS module's name, data size, map variables and arrays | `p_saveg.cpp:1008`; `p_acs.cpp:2058-2112` |
| `linedefs`, `sidedefs`, `sectors`, `zones`, `lineportals`, `sectorportals` | map state, as differences from the freshly loaded map | `p_saveg.cpp:1011-1017` |
| health groups | | `p_saveg.cpp:1024` |
| `firstevent`, `lastevent` | the chain of map event handlers | `p_saveg.cpp:1026-1027` |
| `thinkers` | one array per stat number, 0 to `MAX_STATNUM` | `p_saveg.cpp:1029`; `src/playsim/dthinker.cpp:312-323` |
| `polyobjs`, subsectors | polyobject state, automap "seen" data | `p_saveg.cpp:1030-1031` |
| `hudmessages` | the status bar's three HUD message lists | `p_saveg.cpp:1032`; `src/g_statusbar/shared_sbar.cpp:1325-1328` |
| `canvastextures` | camera-to-texture bindings (viewpoint, fov, texture) | `p_saveg.cpp:1033`; `src/r_data/r_canvastexture.cpp:153-195` |
| `players` | every player's `player_t` | `p_saveg.cpp:1034`, `:603-636`; `src/playsim/p_user.cpp:1727-1825` |
| `sounds`, `musicname`, `musicorder`, `musicvolume` | active sound channels, current music | `p_saveg.cpp:1035`, `:571-594` |
| `sndseqlisthead` | sound sequences | `p_saveg.cpp:1036` |

Native serializers exist for 75 classes and structs. The list was made with
`grep -rn "::Serialize *(FSerializer" src` plus `grep -rn "void Serialize *(FSerializer" src --include=*.h`
for inline ones (that second search is how `DStaticEventHandler::Serialize`, `src/events.h:277-295`, is
found). The ones a mod meets: `AActor` (`p_mobj.cpp:215`), `DActorModelData` (`p_mobj.cpp:1549`),
`DViewPosition` (`p_mobj.cpp:1573`), `DPSprite` (`src/playsim/p_pspr.cpp:1369`), `player_t`
(`p_user.cpp:1727`), `DThinker` (`dthinker.cpp:701`), `DVisualThinker` (`src/playsim/p_effect.cpp:1350`),
`DBaseDecal` (`src/playsim/a_decals.cpp:175`), `DLevelScript` (`p_acs.cpp:3461`), `DACSThinker`
(`p_acs.cpp:3371`), `Dictionary` (`src/common/scripting/core/dictionary.cpp:28`), `DHUDMessageBase`
(`src/g_statusbar/hudmessages.cpp:64`), `DNetworkBuffer` (`events.cpp:137`).

### 2.2 Loading

`G_DoLoadGame` (`g_game.cpp:2137-2315`):

| Step | What | Where |
|---|---|---|
| 1 | Open the zip, read `info.json`, run the checks in §8.1 | `g_game.cpp:2149-2232` |
| 2 | Read `globals.json`: hub info, then set `savegamerestore = true` | `g_game.cpp:2259-2263` |
| 3 | Restore server cvars | `g_game.cpp:2265-2275`, `:2106-2124` |
| 4 | Level time, freeze state, start positions | `g_game.cpp:2277-2285` |
| 5 | Put every `*.map.json` into its level's snapshot slot | `g_game.cpp:2287`; `g_level.cpp:2014-2046` |
| 6 | `G_InitNew(map)`: destroys `STAT_STATIC` thinkers, makes a new status bar, loads the map, then restores the snapshot | `g_game.cpp:2293`; `g_level.cpp:590-601`, `:664`, `:1479` |
| 7 | `savegamerestore = false` | `g_game.cpp:2296` |
| 8 | Statistics, RNG state, ACS deferred scripts, ACS world and global variables | `g_game.cpp:2298-2301` |

Inside step 6 the level restore is `UnSnapshotLevel` → `FLevelLocals::Serialize` (`p_saveg.cpp:1099-1151`).
If any reader counted an error, closing the archive raises "N errors parsing JSON"
(`p_saveg.cpp:1141`; `serializer.cpp:199-204`).

**What a failed load looks like.** Checks in step 1 print a message and return; the current game keeps
running (`g_game.cpp:2079-2083`, `:2196-2231`). An error after step 5 is an `I_Error`. That is a
recoverable error: the engine cleans up and drops to the full-screen console
(`src/d_main.cpp:1227-1238`, `:1328`). The level that was running is gone. This report calls that
"refused".

---

## 3. The full surface a mod can touch

Made by: `grep -rni "save\|transient\|OnLoad" wadsrc/static/zscript`, the flag table
(`grep -n NOSAVEGAME src/scripting/thingdef_data.cpp`), the CVARINFO parser (`src/d_main.cpp:1690-1730`),
the MAPINFO flag table (`src/gamedata/g_mapinfo.cpp:1820-1850`), the `CVAR` lines of `g_game.cpp` and
`src/common/menu/savegamemanager.cpp`, and `grep -n "CCMD" src/menu/doommenu.cpp src/console/c_cmds.cpp`.

### 3.1 ZScript

| Name | What it is | Declared | Native side |
|---|---|---|---|
| `transient` (field qualifier) | field is not saved | parser `src/common/scripting/frontend/zcc-parse.lemon:1362` | `zcc_compile.cpp:1522` |
| `virtual void OnLoad()` on `Thinker` | called for each thinker as a load links it | `wadsrc/static/zscript/doombase.zs:191` | `dthinker.cpp:776-784` |
| `WorldEvent.IsSaveGame` | true in `WorldLoaded`/`WorldUnloaded` during a game load | `wadsrc/static/zscript/events.zs:72` | `events.cpp:1753` |
| `WorldEvent.IsReopen` | true when a hub map is re-entered | `events.zs:74` | `events.cpp:1754` |
| `PlayerEvent.IsReturn` | true in `PlayerEntered` on hub re-entry | `events.zs:118` | `g_level.cpp:1507` |
| `StaticEventHandler.OnRegister`, `OnUnregister` | called when a handler is linked or unlinked, and again for map handlers after a load | `events.zs:155-156` | `events.cpp:266-272`, `:281`, `:350`; `p_saveg.cpp:1028` |
| `StaticEventHandler.NewGame` | called on a new game, not on a load | `events.zs:209` | `g_level.cpp:1450-1453`, `:664` |
| `LevelLocals.MakeAutoSave()` (static) | request an autosave | `doombase.zs:493` | `g_game.cpp:3295-3307` |
| `gameaction` (readonly global) and `ga_loadgame`, `ga_savegame`, `ga_autosave`, `ga_quicksave`... | read the pending game action | `wadsrc/static/zscript/engine/base.zs:204`; `wadsrc/static/zscript/constants.zs:1148-1153`, `:1166` | `g_game.cpp:3318` |
| `struct SaveGameNode`: `SaveTitle`, `Filename`, `bOldVersion`, `bMissingWads`, `bNoDelete` | one row of the save list | `wadsrc/static/zscript/engine/ui/menu/loadsavemenu.zs:37-44` | — |
| `struct SavegameManager` (ui): `WindowSize`, `quickSaveSlot`, `SaveCommentString`, `GetManager`, `ReadSaveStrings`, `UnloadSaveData`, `RemoveSaveSlot`, `LoadSavegame`, `DoSave`, `ExtractSaveData`, `ClearSaveStuff`, `DrawSavePic`, `SetFileInfo`, `SavegameCount`, `GetSavegame`, `InsertNewSaveNode`, `RemoveNewSaveNode` | the save list and its actions | `loadsavemenu.zs:46-70` | `savegamemanager.cpp:83-535`; `src/menu/loadsavemenu.cpp:138-283` |
| `LoadSaveMenu`, `SaveMenu`, `LoadMenu` | the stock menus, as ZScript classes | `loadsavemenu.zs:76`, `:474`, `:617` | — |
| `CHANF_UI`, `CHAN_UI`, `CHANF_TRANSIENT` | sound flags that keep a channel out of the save | `base.zs:18`, `:29`, `:35` | `src/common/audio/sound/s_sound.cpp:284-299` |
| `LEVEL2_NOAUTOSAVEHINT` | level flag bit | `constants.zs:1425` | `g_game.cpp:2404-2412` |

### 3.2 Flags and lump keywords

| Where | Keyword | Effect | Line |
|---|---|---|---|
| Actor flag (ZScript and DECORATE) | `+NOSAVEGAME` | sets the object's transient flag: the actor is not written | `src/scripting/thingdef_data.cpp:416`; `src/common/objects/dobjgc.h:26` |
| CVARINFO | `server` | cvar is `CVAR_SERVERINFO`: written to and restored from saves | `d_main.cpp:1694-1697`; `g_game.cpp:2099` |
| CVARINFO | `user` | cvar is `CVAR_USERINFO`: written with the player, but a human player keeps the live value on load (§6.3) | `d_main.cpp:1698-1701`; `p_saveg.cpp:859` |
| CVARINFO | `nosave` | cvar is `CVAR_CONFIG_ONLY`, and `server`/`user` are stripped: never in a save | `d_main.cpp:1714-1717`, `:1735-1739`; `src/common/console/c_cvars.h:75` |
| MAPINFO map | `noautosavehint` | the next autosave on this map reuses the slot instead of rotating | `g_mapinfo.cpp:1842`; `g_game.cpp:2404-2412` |
| MAPINFO map | `forgetstate` / `rememberstate` | hub: do not keep / keep this map's snapshot when leaving | `g_mapinfo.cpp:1843-1844`; `g_level.cpp:1282-1295` |
| MAPINFO cluster | `hub` | maps in the cluster keep snapshots of each other | `g_mapinfo.cpp:890-892`; `g_level.cpp:1252-1265` |
| MAPINFO map | `allowrespawn` | single-player death respawns instead of reloading | `g_mapinfo.cpp:1831`; `g_game.cpp:1882-1883` |
| Line special 15 | `Autosave` | asks for an autosave (same checks as the level-entry autosave) | `src/playsim/p_lnspec.cpp:3182-3190`, `:3607` |

### 3.3 Player-side cvars and commands (a mod cannot rely on their values)

| Name | Default | Effect | Line |
|---|---|---|---|
| `save_formatted` | false | pretty-printed JSON | `g_game.cpp:124` |
| `storesavepic` | true | render the save picture | `g_game.cpp:127`, `:2483` |
| `longsavemessages` | false | print the file name | `g_game.cpp:128` |
| `cl_waitforsave` | true | freeze time during a save | `g_game.cpp:129` |
| `cl_restartondeath` | false | when false, pressing use after a single-player death reloads the last save of this session | `g_game.cpp:131`, `:1885-1889` |
| `disableautosave` | 0 | 1: no autosave on level entry. 2: no autosaves at all through the checked path | `g_game.cpp:2368`; `g_level.cpp:1532`; `src/d_net.cpp:2532` |
| `autosavecount`, `autosavenum` | 4, 0 | autosave rotation | `g_game.cpp:2366-2370` |
| `quicksaverotation`, `quicksaverotationcount`, `quicksavenum` | false, 4, -1 | quicksave rotation | `g_game.cpp:2375-2378` |
| `saveloadconfirmation` | true | confirm quicksave and quickload | `g_game.cpp:2369` |
| `save_dir` | "" | save folder override (system-only cvar) | `savegamemanager.cpp:52` |
| `quicksave`, `quickload`, `menu_save`, `menu_load` | commands | | `doommenu.cpp:493`, `:547`, `:1483`, `:1489` |
| `save`, `load` | commands, flagged unsafe | | `src/console/c_cmds.cpp:658`, `:702` |
| `opensaves` | command | opens the save folder | `g_game.cpp:2359-2362` |

---

## 4. How script-defined fields serialize

### 4.1 The rule

On save, for each class in the object's hierarchy that has at least one saveable field, the engine
writes a block `class:<ClassName>` holding that class's own fields by name (`dobjtype.cpp:94-120`). A
field is skipped if it is `transient`, `meta` or static (`symbols.cpp:398`). Scope is not looked at: a
`ui` field is saved like a `play` field.

On load, the object is first created from the class defaults with no constructor script
(`dobjtype.cpp:425-446`), then each `class:` block is read (`dobjtype.cpp:134-172`):

- Block for a class that no longer exists: skipped with a developer message (`dobjtype.cpp:155`, `:173-177`).
- Block for a class that is no longer an ancestor: skipped with a developer message
  (`dobjtype.cpp:159-171`).
- Field name not found **in that exact class** (parents are not searched): skipped with a developer
  message (`symbols.cpp:423-428`).
- Field now `transient` or `meta`: skipped (`symbols.cpp:434-438`).
- Field in the class but not in the save: left at the fresh-object value.

### 4.2 By type

| ZScript type | Stored as | On load, when the stored thing no longer resolves | Citation |
|---|---|---|---|
| `int`, `uint`, `bool`, `color`, enums, 8/16-bit ints | JSON number | — . A stored float is truncated to int | `src/common/scripting/core/types.cpp:627-700` |
| `double`, `float` | JSON number | — . A stored int is converted | `types.cpp:958-993` |
| `vector2/3/4`, `quat` and their `F` forms | object with `x`, `y`, `z`, `w` (they are structs with real fields) | per-field rules | `types.cpp:352-354`, `:364-367`, `:379-383`, `:445-449`, `:3339-3364` |
| `string` | JSON string | a non-string value: field keeps its default | `types.cpp:1100-1123`; `serializer.cpp:534-560` |
| `name` | the name's text | same | `types.cpp:1192-1217` |
| `sound` | the sound's logical name | unknown name: whatever `S_FindSound` returns for it | `types.cpp:1406-1425`; `serializer.cpp:1398-1437`; `src/serializer_doom.h:29-32` |
| `SpriteID` | the 4-letter sprite name | unknown sprite: 0 | `types.cpp:1280-1298`; `src/serializer_doom.cpp:179-207` |
| `TextureID` | `[name, usetype]`; null is `0`; invalid is JSON null | looked up again by name and type | `types.cpp:1322-1341`; `serializer.cpp:1158-1238` |
| `TranslationID` | the numeric id. Ids made by `Translation.AddTranslation` are remapped on load | — (see §6.2 for TRNSLATE ids) | `types.cpp:1364-1383`; `serializer.cpp:1246-1260`; `r_translate.cpp:159-170` |
| `state` | `[owning class name, index in that class's state array]` | class gone or index past the end: null, orange warning, **no error** | `types.cpp:1240-1256`; `serializer_doom.cpp:326-417` |
| pointer to any `Object` (actors, thinkers, your own classes) | index into the snapshot's object list | destroyed or transient target: null | `types.cpp:1603-1619`; `serializer.cpp:1269-1358` |
| `class<T>` | class name | unknown class: null, **no error** | `types.cpp:1687-1702`; `serializer.cpp:1449-1489` |
| `Sector`, `Line`, `Side`, `Vertex` | index into the level arrays | (the map checksum check makes the indices valid, §8.1) | `thingdef_data.cpp:689-745`; `serializer_doom.cpp:238-270` |
| `PlayerInfo` | player reference | | `thingdef_data.cpp:788-799`; `serializer_doom.cpp:252-255` |
| `Font` | font name | | `src/common/scripting/core/imports.cpp:199-210`; `serializer.cpp:1539-1554` |
| `CVar` | cvar name (plus player number for a user cvar) | cvar no longer exists: `I_Error`, **load refused** | `thingdef_data.cpp:857-912`, `:895` |
| `DecalBase` | decal name | | `thingdef_data.cpp:773-784`; `serializer_doom.cpp:422-448` |
| fixed array `T x[N]` | JSON array | shorter in memory than on disk: extra entries dropped | `types.cpp:1860-1900` |
| `Array<T>` | JSON array, omitted when empty | a present key replaces the whole array; a missing key leaves the fresh (empty) array | `types.cpp:2285-2339` |
| `Map<K,V>` | JSON object; keys by text (string, name, sound, texture) or number | a value that fails to read stops the map there | `types.cpp:2555-2644`, `:2748-2762` |
| `MapIterator<K,V>` | empty object | reset to a fresh iterator | `types.cpp:2958-2975` |
| `Dictionary` | a JSON string holding the key/value pairs | | `serializer.cpp:1620-1634`; `dictionary.cpp:28-55` |
| `Function<...>` | owning class name and function name | class or function gone: error count raised, **load refused** | `types.cpp:3103-3168` |
| struct declared in ZScript | object, same field rules as a class | per-field rules | `types.cpp:3339-3364` |
| native struct stored by value | object with **no keys**: all its fields are native, so transient | zeroed | `symbols.cpp:369-371`, `:398` |

### 4.3 Types that do not serialize, and what they hold after load

| What | On save | After load | Citation |
|---|---|---|---|
| `transient` field, any type | not written | the fresh-object value: 0, null, empty string, empty array | `symbols.cpp:398`; `dobjtype.cpp:425-446` |
| `native` field with no hand-written C++ line | not written | the fresh-object value | `zcc_compile.cpp:1544-1547` |
| Pointer to a native struct that has no handler. Handlers exist only for `Sector`, `Line`, `Side`, `Vertex`, `DecalBase`, `PlayerInfo`, `CVar`, `Font`. No handler: `F3DFloor`, `SecPlane`, `SectorPortal`, `LinePortal`, `TerrainDef`, `LevelLocals`, `PlayerClass`, `PlayerSkin`, `Team`, `voidptr` | `I_Error("Attempt to save pointer to unhandled type")`. The error is raised whether or not the pointer is null, so **the field's mere presence makes every save fail** (by code reading; confirm with one test) | — | `types.cpp:1541-1551`; handler list from `grep -rn InstallHandlers src` (`thingdef_data.cpp:689`, `:704`, `:719`, `:734`, `:773`, `:788`, `:857`; `imports.cpp:199`); native structs become pointers in a field, `zcc_compile.cpp:2229-2233` |
| `DictionaryIterator` | `I_Error` on save | — | `dictionary.cpp:143-149`; the stock comment says to use `transient`, `wadsrc/static/zscript/engine/dictionary.zs:38-39` |
| `Canvas` (from `TexMan.GetCanvas`) | written as an object reference of class `Canvas` | `Canvas` is abstract (`base.zs:522`); creating an abstract class on load is an `I_Error` (`dobjtype.cpp:435-439`). **A non-transient `Canvas` field saves but cannot load** (by code reading; confirm with one test) | `base.zs:325`, `:522`; `serializer.cpp:703` |
| Pointer to a `StaticEventHandler`, to a `Service` object, or to a `+NOSAVEGAME` actor | nothing (null inside arrays) | null | `serializer.cpp:1274`, `:1296-1299`; `events.cpp:335-338`; `src/common/scripting/interface/vmnatives.cpp:78-79` |

A failed save inside `G_DoSaveGame` is caught and reported (`g_game.cpp:2523-2535`). The same snapshot
call when leaving a hub map is not wrapped (`g_level.cpp:1286`), so there the error aborts the game to
the console (by code reading).

**Minimal example.**

```
class RSTurret : Actor
{
    int         rsHeat;              // saved
    Actor       rsLockTarget;        // saved (object index); null if the target was destroyed
    Array<int>  rsQueue;             // saved
    Map<Name, int> rsHits;           // saved
    State       rsReturnState;       // saved as [class, index]: see §8.3
    class<Actor> rsShotType;         // saved by class name

    transient Canvas  rsScreen;      // must be transient (§4.3)
    transient CVar    rsOption;      // a removed cvar would refuse the load (§4.2)
    transient bool    rsPrimed;      // false again after every load
    transient Vector3 rsPrevHand;    // per-session sample, see §9.3
}
```

### 4.4 `+NOSAVEGAME`

The flag sets the object's transient bit in the class defaults (`thingdef_data.cpp:416`), which every
new instance and every subclass inherits (`dobjtype.cpp:442-443`; `src/gamedata/info.cpp:492`). The
thinker list writes null for it (`dthinker.cpp:568-580`; `serializer.cpp:1296-1299`), the loader skips
null entries (`dthinker.cpp:340`), and every pointer to it loads as null (`serializer.cpp:1274`). Use it
for pure effect actors that code can respawn. Do not put it on an inventory item: the owner's inventory
chain is a pointer chain (`p_mobj.cpp:295`), and it would be cut at that item (by code reading).

ZScript has no way to set the transient bit on a non-actor object: `grep -rn "OF_Transient" wadsrc`
finds nothing, and the only engine writers are the event manager, the service list and that actor flag
(`grep -rn OF_Transient src`: `events.cpp:337`, `:375`; `vmnatives.cpp:79`; `thingdef_data.cpp:416`;
`info.cpp:492`; `dobjtype.cpp:443`).

---

## 5. What runs on load

### 5.1 The order of a game load

1. If a level was running: `WorldUnloaded` goes to static handlers (`g_level.cpp:566-567`), with
   `e.IsSaveGame` already true (`g_game.cpp:2263`; `events.cpp:1753`).
2. The old level is freed: every thinker is destroyed (`src/p_setup.cpp:306`), so script `OnDestroy`
   runs on each (`src/common/objects/dobject.cpp:318-334`). Map handlers are destroyed, which calls
   their `OnUnregister` (`p_setup.cpp:385`; `events.cpp:623-636`, `:2386-2391`, `:350`).
3. `STAT_STATIC` thinkers are destroyed (`g_level.cpp:590-593`). A new status bar object is made
   (`g_level.cpp:601`; `shared_sbar.cpp:304-309`).
4. The map loads. New map handlers are **not** created on a load (`events.cpp:589-593`). Map things
   **are** spawned (`maploader.cpp:3204`) and their `BeginPlay` runs (`p_mobj.cpp:6260`; the call at `:4945` is skipped for map things, `:4943`).
5. `FLevelLocals::Serialize` destroys those fresh things again (`p_saveg.cpp:953`; `OnDestroy` runs on
   them), creates all saved objects and fills their fields (`p_saveg.cpp:955`).
6. Map handlers come back from the save and `OnRegister` is called on each (`p_saveg.cpp:1026-1028`).
7. Thinkers are linked list by list, and **`OnLoad()` is called on each as it is linked**
   (`dthinker.cpp:346-364`, `:776-784`). Players are read after that (`p_saveg.cpp:1034`), so `players[]`
   is not yet restored inside `OnLoad`.
8. Sounds and music are restored (`p_saveg.cpp:1035`).
9. Attached dynamic lights are rebuilt (`p_saveg.cpp:1054`).
10. `WorldLoaded` goes to static handlers with `e.IsSaveGame == true` (`g_level.cpp:1525`;
    `events.cpp:658-665`). Map handlers are skipped (`events.cpp:662`).

### 5.2 Hook by hook

| Hook | New game / new map | Hub re-entry (snapshot) | Game load | Call site |
|---|---|---|---|---|
| `Actor.BeginPlay` | yes | on the throwaway fresh things only | on the throwaway fresh things only | `p_mobj.cpp:6260` (map things), `:4945` (other spawns); `p_saveg.cpp:953` |
| `Thinker.PostBeginPlay` | first tick | not again. Only for an object saved before its first tick (`justspawned` is saved) | same | `dthinker.cpp:602-611`, `:751-763`; `dobject.cpp:634` |
| `WorldThingSpawned` | first tick | no | no | `p_mobj.cpp:5148-5152` |
| `Object.OnDestroy` | — | yes, on the fresh things | yes, on the old level's thinkers and on the fresh things | `dobject.cpp:318-334`; `p_setup.cpp:306`; `p_saveg.cpp:953` |
| `WorldThingDestroyed` | — | no for the fresh things (they never got the `spawned` flag) | yes for the old level's actors that had ticked; no for the fresh things | `events.cpp:803-817`; `dthinker.cpp:753` |
| `Thinker.OnLoad` | no | yes | yes | `dthinker.cpp:356-364`, `:776-784` |
| `OnRegister` (map handler) | yes, on creation | yes: once on a throwaway new instance, then on the restored one | yes, on the restored one | `events.cpp:281`; `p_setup.cpp:475`; `p_saveg.cpp:1028` |
| `OnRegister` (static handler) | once at startup | no | no | `info.cpp:415`; `events.cpp:281` |
| `NewGame` | yes | no | no | `g_level.cpp:1450-1453`, `:664` |
| `WorldLoaded` (static handler) | yes | yes, `IsReopen` | yes, `IsSaveGame` | `g_level.cpp:1525`; `events.cpp:1753-1754` |
| `WorldLoaded` (map handler) | yes | yes, `IsReopen` | **no** | `g_level.cpp:1527`; `events.cpp:662` |
| `PlayerEntered` | yes | yes, `IsReturn` | **no** | `g_level.cpp:1501-1507`; `events.cpp:853-864` |
| `PlayerSpawned` | yes | — | not when the player state is "live" at load time (`p_mobj.cpp:5836-5840`). A load made while dead is not settled (see "Not settled") | `p_mobj.cpp:5836-5840` |
| ACS `ENTER` / `RETURN` / `REOPEN` | ENTER | RETURN, REOPEN | none | `p_mobj.cpp:5838`; `g_level.cpp:1509-1521` |

`AActor::PostSerialize` (relink into the world, `p_mobj.cpp:428-450`) is native only. The only script
hook on an object is `OnLoad`. The stock library uses it once, in `Inventory`
(`wadsrc/static/zscript/actors/inventory/inventory.zs:89-92`), so an inventory subclass that overrides
`OnLoad` must call `Super.OnLoad()`.

### 5.3 Minimal examples

```
// A thinker or actor that rebuilds what the save does not hold.
class RSDroneBrain : Thinker
{
    int rsCharge;                         // saved
    transient bool rsCacheReady;          // false after load

    override void OnLoad()
    {
        // Own fields are already restored. players[] is not (§5.1 step 7).
        rsCacheReady = false;
    }
}
```

```
// The only handler that hears about a game load.
class RSLoadWatcher : StaticEventHandler
{
    override void WorldLoaded(WorldEvent e)
    {
        if (e.IsSaveGame)
        {
            // Session-wide things: re-send shader state, clear caches (§6).
            PPShader.SetEnabled("RSHitVignette", false);
        }
    }
}
```

(`PPShader.SetEnabled`: `wadsrc/static/zscript/engine/ppshader.zs:3`.)

### 5.4 No pre-save hook: WALL

`G_DoSaveGame` goes straight to `SnapshotLevel` (`g_game.cpp:2519-2521`). No event manager call sits
between the request and the write; `grep -n -i "save" src/events.h` finds only the `IsSaveGame` field
(`events.h:378`) and one comment (`events.h:461`). `WorldUnloaded` is not fired by a save. Missing piece:
an event before `SnapshotLevel`.

**Gotchas.**
- A map `EventHandler` learns about a load only through `OnRegister`. `OnRegister` also runs on normal
  creation, so it cannot tell the two apart by itself. Pair it with a `StaticEventHandler` that records
  `e.IsSaveGame`, or keep a saved field such as `bool rsSeenFirstTick` (false on a new handler, true in
  a restored one).
- `BeginPlay` and `OnDestroy` run on a full set of throwaway map things during every load and every hub
  re-entry (§5.1 steps 4-5). Code there must not count, award, spawn permanent things or write to a
  static handler.

---

## 6. What survives, by subsystem

### 6.1 Script objects

| Thing | Saved? | Why | Citation |
|---|---|---|---|
| Fields of actors and of any `Thinker` subclass | yes | they are in the thinker lists | `dthinker.cpp:312-323` |
| Fields of a map `EventHandler` (including `ui` fields), plus `Order`, `IsUiProcessor`, `RequireMouse` | yes | the handler chain is a root | `p_saveg.cpp:1026-1027`; `events.h:277-295` |
| Fields of a `StaticEventHandler` | **no**, and not reset either | transient object; created once at startup | `events.cpp:335-338`; `info.cpp:415` |
| A plain `Object` (your own data class) | only if a saved object points at it | reachability | `serializer.cpp:1274-1291` |
| `Service` objects | no | created at startup, flagged transient | `vmnatives.cpp:71-83` |
| Thinkers by stat number | yes, all lists 0 to `MAX_STATNUM`, each back into the same list | | `dthinker.cpp:312-323`, `:330-366` |
| `STAT_STATIC` thinkers | written into the current map's snapshot. Restored by a game load. Skipped when a hub snapshot is restored, because the live ones are still in memory | | `dthinker.cpp:333`; `dthinker.cpp:283`; `g_level.cpp:590-593` |
| `ui` objects held only by a menu or the status bar | no | menus are not roots; the status bar object is rebuilt | `p_saveg.cpp:1032`; `g_level.cpp:601` |
| Open menus | no. Loading from the save menu closes all menus | | `savegamemanager.cpp:229-238` |
| Status bar object (ZScript `BaseStatusBar` subclass) | no: destroyed and re-created on every load, so its fields restart and `Init` runs again | | `shared_sbar.cpp:304-309`, `:364`; `g_level.cpp:601` |
| HUD messages attached to the status bar | yes | | `shared_sbar.cpp:1325-1328` |

Two more facts about objects that outlive a level (static handlers, `STAT_STATIC` thinkers):

- When a level is freed the engine walks every live object and nulls script fields that point into map
  data (`SectorPortal`, `LinePortal`, `Vertex`, `Side`, `Line`, `SecPlane`, `F3DFloor`, `Sector`)
  (`p_setup.cpp:296-303`; `dobject.cpp:420-445`). Actor pointers in such objects are not nulled by that
  sweep; they point at destroyed actors and read as null through the normal destroyed-object rule.
- A saved actor's pointer to a `STAT_STATIC` thinker does not survive a hub re-entry: the snapshot's
  copy of that thinker is created, never linked, and destroyed when the reader closes
  (`dthinker.cpp:333`; `serializer_doom.cpp:66-79`) (by code reading; confirm on device).

This settles `10_TIME` open item 5: an actor moved to a stat number below 32 with `ChangeStatNum` is
written in that list and linked back into the same list (`dthinker.cpp:312-323`, `:346-364`).

### 6.2 Engine features a mod drives

| Feature | Survives a load? | Detail | Citation |
|---|---|---|---|
| `VisualThinker` | yes | position, velocity, scale, roll, alpha, texture, style, translation, light level, flags, animation data. They are thinkers | `p_effect.cpp:1350-1381` |
| Particles (`A_SpawnParticle`, `Level.SpawnParticle`) | **no** | the particle pool is cleared at level setup and never written (`grep -n -i particle src/p_saveg.cpp` finds nothing) | `p_setup.cpp:575` |
| Dynamic lights from `A_AttachLight` | yes | the actor's `userlights` list is saved; lights are rebuilt after load | `p_mobj.cpp:402`; `p_saveg.cpp:1054` |
| Dynamic lights from GLDEFS and from light actors | yes, rebuilt | same rebuild; light actors are actors | `p_saveg.cpp:1054` |
| Decals | yes | decals are thinkers with their own serializer; the impact-decal count is recounted | `a_decals.cpp:175`; `p_saveg.cpp:1057-1059` |
| Sound channels | yes, except `CHANF_UI`, `CHANF_TRANSIENT` and forgettable ones. Restored paused, restarted two tics later at the saved sample position | | `s_sound.cpp:284-299`; `src/sound/s_doomsound.cpp:873-927` |
| Music | yes: name, order, volume | | `p_saveg.cpp:571-594` |
| Running ACS scripts | yes: state, local variables, activator, and the **byte offset** of the program counter | an ACS recompile shifts offsets (§8.3) | `p_acs.cpp:3371-3392`, `:3461-3508` |
| ACS map variables | yes, per module | | `p_acs.cpp:2058-2112` |
| ACS world and global variables | yes, in `globals.json` | | `p_acs.cpp:1674-1681` |
| `PPShader` enabled state and uniforms | **not saved, not reset** | they live in a global array that only GLDEFS parsing and an engine restart touch. After a load they hold what the running session last set; after a cold start they hold the GLDEFS defaults | `src/common/rendering/hwrenderer/postprocessing/hw_postprocessshader.cpp:26-35`, `:48-58`; `hw_postprocessshader.h:29-31`; `src/r_data/gldefs.cpp:1753-1755`, `:1763`; `d_main.cpp:4033` |
| Canvas texture contents | **not saved** | the level serializer's only canvas line is the camera binding list | `p_saveg.cpp:1033`; `r_canvastexture.cpp:153-195` |
| Camera textures (`TexMan.SetCameraToTexture`) | yes: viewpoint actor, fov, texture | the aspect ratio set by `SetCameraTextureAspectRatio` is not in the list | `r_canvastexture.cpp:159-170`; `wadsrc/static/zscript/doombase.zs:30-31` |
| `A_ChangeModel` overrides | yes | model def, models and skins **by path and file name**, surface skins, animation ids, frame generators, model flags, current and previous animation. A blend in progress toward a precalculated IQM pose is dropped | `p_mobj.cpp:404`, `:1549-1562`, `:1440-1444`, `:1538-1543` |
| `Translation.AddTranslation` tables | yes | every non-identity user table is written; on load each saved id is re-added and pointers to it are remapped | `r_translate.cpp:115-151`, `:159-170`, `:829-841` |
| ACS `CreateTranslation` tables | yes | | `r_translate.cpp:80-114` |
| TRNSLATE ids stored in a field or in `Translation` | saved as a **number** | the number is the table's place among the TRNSLATE entries, so reordering TRNSLATE changes what old saves show (by code reading) | `serializer.cpp:1246-1260`; `r_translate.cpp:812` |
| Psprite layers and overlays | yes | the whole chain: caller, state, tics, sprite, frame, id, x/y, alpha, pivot, scale, rotation, alignment, render style, translation, flags | `p_user.cpp:1807`; `p_pspr.cpp:1369-1395` |
| Psprite vertex offsets (`A_OverlayVertexOffset`) and one-tic interpolation state | **no** | `Coord[4]`, `InterpolateTic`, `Prev`, `Vert`, `firstTic` are not in the serializer | `src/playsim/p_pspr.h:126-130`; `p_pspr.cpp:1369-1395`; `wadsrc/static/zscript/actors/actor.zs:1329` |
| Named RNGs (`random[RSName]`) | yes, by name CRC | an RNG whose name is new since the save starts from the cleared state | `m_random.cpp:343-367`, `:378-414` |
| Sector, line and side changes | yes | | `p_saveg.cpp:1011-1014` |

**Re-sending what the engine drops** uses the two hooks from §5. Keep the true state in a saved play
object and push it out from there:

```
class RSFxState : Thinker                // one per map, found with a ThinkerIterator
{
    double rsVignette;                   // saved: the truth
    transient bool rsCanvasPainted;      // false after load: repaint

    override void Tick()
    {
        // Cheap and load-proof: re-send every tic instead of only on change.
        PPShader.SetEnabled("RSHitVignette", rsVignette > 0);
        PPShader.SetUniform1f("RSHitVignette", "uAmount", rsVignette);
    }
}
```

(`PPShader.SetUniform1f`: `ppshader.zs:4`.)

### 6.3 CVars

- **`server` cvars** are written to `globals.json` and written back on load, overwriting the current
  values (`g_game.cpp:2572`, `:2274`, `:2085-2128`). The read loop walks the cvars that exist now, so a
  cvar the save does not know keeps its value and a saved cvar that no longer exists is ignored
  (`g_game.cpp:2106-2124`).
- **`user` cvars** are written with each player (`src/d_netinfo.cpp:944-975`) and read back
  (`d_netinfo.cpp:981-1009`), but for a human player the loader then puts the live userinfo back
  (`p_saveg.cpp:828-832`, `:859`). A human's user cvars are therefore **not** changed by a load. A bot's
  come from the save (`p_saveg.cpp:855`).
- **`nosave` cvars** are never in a save (`d_main.cpp:1714-1717`; `g_game.cpp:2099`).
- Engine cvars follow the same flags. `sv_gravity` and `sv_aircontrol`, for example, are
  `CVAR_SERVERINFO|CVAR_NOSAVE` and are not saved (`p_mobj.cpp:156`; `p_user.cpp:1072`).

---

## 7. Hub snapshots, autosaves, quicksaves, and script access

### 7.1 Hub snapshots versus full saves

A **snapshot** is the JSON of one level, held in memory in that level's info record
(`p_saveg.cpp:1075-1090`). It is the same `FLevelLocals::Serialize` output a full save uses.

- Leaving a map for another map of the same hub cluster takes a snapshot, unless the map has
  `forgetstate` (`g_level.cpp:1282-1295`). Leaving the hub clears all snapshots (`g_level.cpp:1296-1298`).
- Re-entering restores it with `hubLoad = true` (`g_level.cpp:1479`): `STAT_STATIC` thinkers are not
  loaded (`dthinker.cpp:333`), total time is kept (`p_saveg.cpp:998-1000`), and the players in the snapshot
  are only used to find and destroy the stale pawns (`p_saveg.cpp:683-717`, `:1116-1139`). The travelling
  player and inventory arrive separately (`g_level.cpp:1618-1623`, `:1480`).
- A **full save** is `info.json` + `globals.json` + the current level's snapshot + every hub snapshot in
  memory (`g_level.cpp:1945-1967`).
- Hub re-entry fires map-handler `WorldLoaded` with `IsReopen`, and `PlayerEntered` with `IsReturn`
  (§5.2). A game load fires neither on map handlers.

Outside a hub nothing but the player and inventory carries from map to map
(`g_level.cpp:1612-1623`).

### 7.2 Autosaves and quicksaves

| Kind | Trigger | Checks | File | Citation |
|---|---|---|---|---|
| Level-entry autosave | entering a map by level change | not on a load; `disableautosave < 1`; then: not multiplayer, not demo playback, player alive, `disableautosave < 2`, `autosavecount != 0` | `auto00`.. rotating over `autosavecount` | `g_level.cpp:1532-1535`, `:1329-1333`, `:1583`; `d_net.cpp:2525-2542`; `g_game.cpp:2384-2417` |
| `Autosave` line special (15) | map line or ACS | the same second set of checks | same | `p_lnspec.cpp:3182-3190` |
| `Level.MakeAutoSave()` | script | **only** that no other game action is pending | same | `g_game.cpp:3295-3307` |
| Quicksave | `quicksave` command | a user game, player alive in single player, in a level | the chosen slot, or `quick00`.. with `quicksaverotation` | `doommenu.cpp:493-535`; `g_game.cpp:2419-2445` |
| Menu or console save | save menu, `save` command | a user game, in a level, player alive in single player | `saveNN` or the chosen name | `g_game.cpp:2323-2357`; `savegamemanager.cpp:254-278`; `c_cmds.cpp:702` |
| Death reload | pressing use after dying in single player, with `cl_restartondeath` false and no respawn rule | a save was made or loaded in this session | reloads that file | `g_game.cpp:1882-1889`, `:2627`, `:2309` |

Autosaves call `G_DoSaveGame` directly (`g_game.cpp:2416`), skipping the `G_SaveGame` checks.

### 7.3 Script access (the whole list)

Found with `grep -rn -i "savegame\|autosave\|quicksave" wadsrc/static/zscript`.

**`LevelLocals.MakeAutoSave()`** (`doombase.zs:493`; `g_game.cpp:3295-3307`). EXISTS. It sets the game
action to `ga_autosave` if none is pending. It does not look at `disableautosave`, `multiplayer` or the
player's health. The save happens on the next ticker pass (`g_game.cpp:1307-1310`), so it is taken after
the current tic's thinkers have run.

```
class RSCheckpoint : Actor
{
    override void Touch(Actor toucher)
    {
        if (toucher.player && toucher.health > 0)
        {
            Level.MakeAutoSave();
            Destroy();
        }
    }
}
```

(`Actor.Touch`: `actor.zs:521`.)

Gotchas: check `health > 0` yourself, since the call does not. The autosave rotation is the player's
(`autosavecount`), so a checkpoint-heavy mod overwrites the player's level-entry autosaves. To hold one
slot per map, set `noautosavehint` in MAPINFO; the flag is spent after one use (`g_game.cpp:2404-2412`).

**`SavegameManager`** (ui scope, `loadsavemenu.zs:46-70`). BUILDABLE, by code reading; confirm on device.
`SavegameManager.GetManager().DoSave(0, "RS checkpoint")` saves to the first free `saveNN` file through
the normal `G_SaveGame` checks, and closes all menus (`savegamemanager.cpp:254-278`;
`loadsavemenu.cpp:246-249`). `LoadSavegame(i)` loads entry `i` of the list (`savegamemanager.cpp:229-238`);
the list must have been filled with `ReadSaveStrings()` first (`loadsavemenu.cpp:138-232`). The stock
`SaveMenu` and `LoadMenu` are ordinary ZScript classes built on these calls (`loadsavemenu.zs:474`,
`:617`).

**Reading that a save or load is pending:** `gameaction` is readable (`base.zs:204`). It is only set for
the short time between the request and the next ticker pass (`g_game.cpp:1272-1311`).

### 7.4 Blocking saves: WALL

The only conditions that stop a manual save are: a save already pending, not a user game, not in a level,
or dead in single player (`g_game.cpp:2325-2340`; `doommenu.cpp:272-278`, `:495`). `usergame` and `insave`
are not exported to ZScript (`grep -rn "usergame\|insave" wadsrc/static/zscript` finds nothing). No event
runs before a save (§5.4). No MAPINFO or GAMEINFO key disables saving
(`grep -rn -i "nosavegame\|cansave\|allowsave\|disablesave" src` finds only the actor flag). Missing
piece: a script-visible "saving allowed" switch or a vetoing event.

What a mod can do instead: make every moment saveable (§16), or make the dangerous objects
`+NOSAVEGAME` and rebuild them in `OnLoad`. Replacing the save menu through MENUDEF would only hide one
of the four save routes; it was not examined here.

---

## 8. Save compatibility after a mod update

### 8.1 Exactly what the loader checks

| Check | Passes when | On failure | Citation |
|---|---|---|---|
| Engine signature | `Engine` is `QZDOOM`, or it is `GZDOOM` and the `Software` string says GZDoom 4.0 through 4.14.2 | message, load not started | `g_game.cpp:2176-2203`; `version.h:94-98`; `loadsavemenu.cpp:63-128` |
| Save version | 4558 ≤ `Save Version` ≤ 4560 | message | `g_game.cpp:2205-2221`; `version.h:87`, `:91` |
| `Game WAD` | a loaded file has that base name | "needs" message | `g_game.cpp:2060-2061`, `:2030-2053`; `src/common/filesystem/source/filesystem.cpp:418-444` |
| `Map WAD` | a loaded file has the base name of the file that held the current map | "needs" message | `g_game.cpp:2062-2064` |
| `Current Map` present, and the map exists | | message; `I_Error("Could not find map")` | `g_game.cpp:2228-2232`; `g_level.cpp:604-608` |
| Map identity, per snapshot | line, side, sector and polyobject counts match and the MD5 matches | `I_Error("Savegame is from a different level")` | `p_saveg.cpp:936-944` |
| ACS modules, per snapshot | same number, same names in the same order, same data size each | `I_Error` | `p_acs.cpp:2062-2093` |
| All object classes exist | | `I_Error("Failed to load savegame")` | `serializer.cpp:691-699`, `:743-748`; `p_saveg.cpp:957` |
| No reader counted an error | | `I_Error("N errors parsing JSON")` | `p_saveg.cpp:1141`; `serializer.cpp:199-204` |

The MD5 covers `TEXTMAP` for a UDMF map, or the label, `THINGS`, `LINEDEFS`, `SIDEDEFS` and `SECTORS`
lumps for a binary map, plus `BEHAVIOR` when present (`src/p_openmap.cpp:395-416`). Moving one thing in
the editor changes it.

**Not checked:** the list of mod files, their order, their contents, any mod version. `Game WAD` and
`Map WAD` are the only file names written (`g_game.cpp:2448-2459`). The save list in the menu applies the
same engine, version and file-name tests and flags a save `bMissingWads` or `bOldVersion`
(`loadsavemenu.cpp:160-222`).

### 8.2 How the serializer treats mismatches

| Situation | What the code does | Citation |
|---|---|---|
| Object's class not found | red message, placeholder object, error flag; after the list is read the level loader raises `I_Error` | `serializer.cpp:691-699`, `:743-748`; `p_saveg.cpp:957` |
| `class:` block of a class that no longer exists | block skipped, developer message | `dobjtype.cpp:155`, `:173-177` |
| `class:` block of a class that is no longer an ancestor | skipped, developer message | `dobjtype.cpp:159-171` |
| Field name unknown in that class | skipped, developer message | `symbols.cpp:423-428` |
| Field missing from the save | untouched: stays at the fresh-object value | `symbols.cpp:414-443` |
| Number where a number is expected, int or float either way | converted | `types.cpp:669-700`, `:976-993`; `serializer.cpp:1700-1720` |
| Non-number where a number is expected; non-string where a string, name or sound is expected | field keeps its default, **no error** | `serializer.cpp:1700-1720`, `:550-558`; `types.cpp:1111-1123` |
| Scalar where a struct, vector or `Map` is expected | "Object expected", error count raised → load refused | `serializer.cpp:262-285` |
| Scalar where an array is expected | "Array expected", error count raised → load refused | `serializer.cpp:387-410` |
| Number where an object pointer is expected | **read as an object index.** The field ends up pointing at whichever object has that index, of whatever class | `serializer.cpp:1318-1340` |
| Native actor property equal to the class default at save time | not written; on load the **current** class default applies | `p_mobj.cpp:213`, `:217`; `serializer.cpp:984-1011` |
| State `[class, index]` no longer valid | null, orange warning, no error | `serializer_doom.cpp:388-401` |

The native-property rule matters for balance patches. `AActor::Serialize` passes the class default with
almost every field (`p_mobj.cpp:213`, `:223-412`), and a value equal to the default is left out
(`serializer.cpp:988`). So after you change `Health`, `Speed`, `Radius` or a flag in `Default {}`, actors
in old saves that still had the old default take the new one, and actors whose value had changed keep
their saved value.

### 8.3 "This change to my mod": the table

Verdicts: **fine** (loads, state intact), **reset** (loads, the named data falls back to a default),
**wrong** (loads, but state is silently different), **refused** (the load stops with an error and the
game drops to the console), **crash** (possible engine crash). All rows are from code reading.

| # | Change between the save and the load | Old saves | Why |
|---|---|---|---|
| 1 | Add a field to a class | fine; the field is **reset** to the fresh-object value, and `BeginPlay`/`PostBeginPlay` do not run to fill it | `symbols.cpp:414-443`; §5.2 |
| 2 | Remove a field | fine | `symbols.cpp:423-428` |
| 3 | Rename a field | **reset** (it is a remove plus an add) | same |
| 4 | Move a field to a parent or child class | **reset** (fields are looked up only in the class named by the block) | `symbols.cpp:423`; `dobjtype.cpp:155-165` |
| 5 | Retype `int` ↔ `double` | fine (converted; float to int truncates) | `types.cpp:669-700`, `:976-993` |
| 6 | Retype number ↔ `string`/`name`/`sound` | **reset** | §8.2 |
| 7 | Retype a scalar to a struct, vector, `Array`, fixed array or `Map` | **refused**. The other way round (a saved struct or array read into a number or string field) is a **reset**: the reader finds no number or string and raises no error | `serializer.cpp:262-285`, `:387-410`; reverse: `serializer.cpp:1697-1717`, `:546-557` |
| 8 | Retype an `int` field to an object pointer under the same name | **wrong**, possible **crash**: the number is taken as an object index | `serializer.cpp:1318-1340` |
| 9 | Retype an object pointer to a different class under the same name | **wrong**: the index still resolves, to an object of the old class. Not settled whether the VM checks it later (see "Not settled") | `serializer.cpp:1318-1330` |
| 10 | Change the size of a fixed array | fine; extra saved entries dropped, new entries at default | `types.cpp:1880-1900` |
| 11 | Reorder or renumber enum constants stored in fields | **wrong** (stored as numbers) | `types.cpp:627-661` |
| 12 | Add a class | fine | — |
| 13 | Remove or rename a class that has **instances in the save** (actor on the map or in an inventory, thinker, handler, data object) | **refused** | `serializer.cpp:691-699`; `p_saveg.cpp:957` |
| 14 | Remove or rename a class that fields only **name** (`class<Actor>`, a native class property) | **reset** to null. Script must null-check | `serializer.cpp:1449-1489`; `serializer_doom.cpp:277-315` |
| 15 | Remove a class from the middle of a hierarchy (instances are of a child class) | fine; that class's fields are dropped | `dobjtype.cpp:155-157` |
| 16 | Change a class's parent | fine; fields of classes no longer in the chain are dropped | `dobjtype.cpp:159-171` |
| 17 | Add, remove or reorder **states** in an actor class | **wrong**: actors, psprites and `state` fields resume at the old index, which is now another frame. A saved index past the new end becomes null | `serializer_doom.cpp:341-347`, `:388-401` |
| 18 | ...and the null state lands on a monster or item | actor prints "left without a state" and is destroyed on its next tick | `p_mobj.cpp:3957-3962` |
| 19 | ...and the null state lands on a **player pawn** | possible **crash**: `PostSerialize` reads `state->sprite` for player pawns | `p_mobj.cpp:435-440` |
| 20 | Change actor definition order, load order of ZScript files, DoomEdNums, SpawnIDs | fine: classes, sprites, sounds, textures and decals are saved by name | `serializer.cpp:652-653`; `serializer_doom.cpp:179-207`, `:422-448`; `serializer.cpp:1398-1437`, `:1158-1238` |
| 21 | Change a native default (`Health`, `Speed`, flags, sounds, `Translation`...) in `Default {}` | **wrong or welcome**: actors that still had the old default take the new one | §8.2 |
| 22 | Rename or remove a sprite, sound or texture used by saved state | loads; the name is looked up again and resolves to "none" or the class default | `serializer_doom.cpp:190-203`; `serializer.cpp:1425`, `:1211` |
| 23 | Add, remove or reorder **TRNSLATE** entries | **wrong** colors on saved actors that use a TRNSLATE id different from their class default | `serializer.cpp:1246-1260`; `r_translate.cpp:812` |
| 24 | Rename or remove a function a saved `Function<>` field points at | **refused** | `types.cpp:3133-3168` |
| 25 | Remove a CVARINFO cvar that a saved non-transient `CVar` field points at | **refused** | `thingdef_data.cpp:893-896` |
| 26 | Add or remove a `server` cvar | fine | `g_game.cpp:2106-2124` |
| 27 | Rename a named RNG | fine; that RNG starts cleared | `m_random.cpp:378-414` |
| 28 | Edit a map (any change to `TEXTMAP`, or to the binary map lumps) | **refused** for saves on that map, and for hub saves that hold its snapshot when that map is entered | `p_saveg.cpp:936-944`; `p_openmap.cpp:395-416` |
| 29 | Recompile a map's ACS with the same map variables | checksum changes (`BEHAVIOR` is in the MD5) → **refused** | `p_openmap.cpp:411-414` |
| 30 | Recompile an ACS **library** (`LOADACS`) | **refused** if its data size, name or the module count changed; otherwise loads, and scripts that were running resume at the saved **byte offset** in the new code (**wrong**) | `p_acs.cpp:2062-2093`, `:3469-3472`, `:3496-3507` |
| 31 | Rename the mod file that holds the **map** the save is on | **refused** before loading ("needs" message) | `g_game.cpp:2062-2064`, `:2457-2458` |
| 32 | Rename a mod file that holds no maps, or change the load order | not checked. Result follows the rows above | `g_game.cpp:2056-2076` |
| 33 | Remove or rename a map that a hub snapshot belongs to | the snapshot is dropped or attached by name lookup; not settled (see "Not settled") | `g_level.cpp:2014-2046` |
| 34 | Remove the map the save is on | **refused** | `g_level.cpp:604-608` |
| 35 | Add a new event handler class in MAPINFO (`EventHandlers` / map block) | map handlers: **not created** in old saves, because handler creation is skipped on a load and the chain comes from the save. Static handlers: exist (created at startup) | `events.cpp:589-593`; `p_saveg.cpp:1026-1027`; `info.cpp:415` |
| 36 | Remove an event handler class that is in the save's chain | **refused** (row 13) | — |
| 37 | Change a MODELDEF, a model file or a skin | fine; `A_ChangeModel` overrides are stored by path and name and looked up again | `p_mobj.cpp:1440-1444` |
| 38 | Engine update to another QZD build | fine while its save version stays within 4558-4560 and the signature matches; otherwise refused with a message | `g_game.cpp:2176-2221` |

Row 35 is the one that surprises people: a feature that lives in a brand-new map `EventHandler` is
simply absent in games loaded from old saves until the player changes map.

### 8.4 A mod version stamp: BUILDABLE, cost S

The engine has none (§8.1). Keep one yourself in a saved object and compare it on load. A new field
reads as 0 in saves made before it existed (row 1), which gives "version 0" for free.

```
class RSSaveStamp : Thinker
{
    const RS_DATA_VERSION = 3;
    int rsDataVersion;                 // 0 in saves older than this field

    static RSSaveStamp Get()
    {
        let it = ThinkerIterator.Create('RSSaveStamp', STAT_DEFAULT);
        let s = RSSaveStamp(it.Next());
        if (!s)
        {
            s = new('RSSaveStamp');
            s.rsDataVersion = RS_DATA_VERSION;
        }
        return s;
    }

    override void OnLoad()
    {
        if (rsDataVersion < RS_DATA_VERSION)
        {
            // Migrate here: fill fields added since rsDataVersion, then:
            rsDataVersion = RS_DATA_VERSION;
        }
    }
}
```

`ThinkerIterator.Create` and `Next` are declared at `doombase.zs:203-204`. `new` is a language keyword
and was not traced to the compiler for this report; check it against `14_ZSCRIPT_LANGUAGE` when that
exists. `OnLoad` runs before players are restored (§5.1 step 7), so migrate only data the
thinker owns, and defer anything that touches `players[]` to its next `Tick`.

A stamp cannot rescue the "refused" rows: those fail before any script runs.

---

## 9. The VR state

### 9.1 What is written

Searches: `grep -n -i "offhand" src/playsim/p_user.cpp src/p_saveg.cpp src/playsim/p_pspr.cpp`, and
`grep -n "HmdPosition\|OffhandPos\|AttackPos\|OverrideAttackPosDir" src/playsim/p_mobj.cpp`.

| VR item | In the save? | Citation |
|---|---|---|
| `PlayerInfo.OffhandWeapon` | **yes**, key `offhandweapon` | `p_user.cpp:1762`; field `src/playsim/d_player.h:384`; ZScript `wadsrc/static/zscript/actors/player/player.zs:3076` |
| `PlayerInfo.PremorphWeaponOffhand` | **yes**, key `premorphweaponoffhand` | `p_user.cpp:1784`; `d_player.h:410`; `player.zs:3104` |
| `ReadyWeapon`, `PendingWeapon` | yes | `p_user.cpp:1761`, `:1763` |
| `WeaponState` (holds the `WF_OFFHAND*` and `WF_TWOHANDSTABILIZED` bits) | yes, key `weaponstate` | `p_user.cpp:1798`; `d_player.h:151-164` |
| The `PSP_OFFHANDWEAPON` psprite layer | yes, as part of the psprite chain | `p_user.cpp:1807`; `p_pspr.cpp:1369-1395` |
| The offhand weapon actor itself and its script fields | yes, an inventory item in the object list | `p_mobj.cpp:295` |
| `ohattackdown` (offhand fire held) | no. The loader keeps the **live** value, as it does for `attackdown` and `usedown` | `p_saveg.cpp:835-837`, `:882-885`; `d_player.h:366` |
| `PlayerInfo.PlayInVR` | no. Not copied by the loader either; the renderer rewrites it every frame | `d_player.h:502`; `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:437`; absent from `p_user.cpp:1727-1825` |
| `keepmomentum` | no | `d_player.h:414`; absent from `p_user.cpp:1727-1825` |
| `Actor.AttackPos/Angle/Pitch/Roll`, `OffhandPos/Angle/Pitch/Roll`, `HmdPosition`, `OverrideAttackPosDir`, `AttackDir`, `OffhandDir` | **no** | declared `actor.h:1652-1668`; none appears in `AActor::Serialize`, `p_mobj.cpp:215-417` |
| VR cvars | **no** | all 59 `vr_*` cvar definitions (`grep -rnE "^\s*(CUSTOM_)?CVARD?\s*\(\s*[A-Za-z]+\s*,\s*vr_" src`: 57 in `hw_vrmodes.cpp:56-161`, one in `src/playsim/p_actionfunctions.cpp:90`, one in `src/common/platform/win32/win32glvideo.cpp`) lack `CVAR_SERVERINFO`, and only server cvars are saved (`g_game.cpp:2099`) |

So the two-weapon loadout survives a load exactly: which weapon is in which hand, each hand's psprite
state and tics, and the pre-morph pair. `OffhandWeapon` is a plain pointer field written with the same
call as `ReadyWeapon` (`p_user.cpp:1761-1762`).

### 9.2 What the poses hold after a load

The player pawn in a loaded game is a new object created from class defaults (`serializer.cpp:703`), so
the pose members start from whatever the defaults hold and are not read from the file. They are then
rewritten by the renderer: `VRMode::SetUp` writes `PlayInVR`, `OverrideAttackPosDir`, the direction
callbacks and a non-VR fallback pose for the camera's player (`hw_vrmodes.cpp:432-446`), and the OpenXR
path writes the tracked poses (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:586-611`). Level
setup also asks the VR layer to re-derive its yaw (`p_setup.cpp:590-591`; `hw_openxrdevice.cpp:554-558`).

**The first tic after a load runs before any frame is rendered.** The load is done inside the game-action
loop at the top of `G_Ticker` (`g_game.cpp:1272-1294`), and the same `G_Ticker` call goes on to run
`P_Ticker` (`g_game.cpp:1433-1436`). The main loop draws only after the tics (`d_main.cpp:1314-1319`).
The pose writers run from the renderer: `vrmode->SetUp()` is called at
`src/rendering/hwrenderer/hw_entrypoint.cpp:143`, and on Quest that is `OpenXRDeviceMode::SetUp`, which runs
the native per-frame setup and then writes the poses (`hw_openxrdevice.cpp:521-525`, `:568-611`;
`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1934-1963`). So on the first tic after a load (and on any further tics run
before the next frame) the new pawn's `AttackPos`, `OffhandPos`, `HmdPosition` and `OverrideAttackPosDir`
still hold class-default values. The tracked-pose block is also skipped whenever a menu is open or the
game state is not a level (`hw_openxrdevice.cpp:568`), but the poses do not freeze: the base
`VRMode::SetUp` still runs first every frame (`hw_openxrdevice.cpp:523`) and writes a body-centred
fallback (both positions at the pawn's body point, yaw = view yaw minus 90, pitch = minus view pitch,
`OverrideAttackPosDir` true); only `AttackRoll` and `OffhandRoll` keep their last tracked value, and
`HmdPosition` keeps tracking (`hw_vrmodes.cpp:432-446`). (Corrected 2026-12-08; see 30_GAME_FLOW §19 and
27_VR_LAYER §4.4.)
Established by source reading. The class-default values are zero: the actor defaults block is zero-filled
below the object header and copied down to each subclass (`src/gamedata/info.cpp:474-497`), the actor
constructor is defaulted (`actor.h:790`), and the pose members have no initialisers (`actor.h:1652-1668`).
So `OverrideAttackPosDir` is false, the positions are (0,0,0), the angles are 0 and the two direction
callbacks are null (by code reading; confirm on device).

### 9.3 Consequences for mod code

Every gesture design in this survey differences the hand position between tics (`_BASELINE_FACTS` §1b).
A saved "previous hand position" is a position from the old session, with the player's real arm
somewhere else. Without care, the first tic after a load sees a huge fake hand speed: a phantom swing,
throw or bow release.

```
class RSHandTracker : Inventory
{
    transient Vector3 rsPrevOffhand;
    transient bool    rsPrimed;        // false after every load

    override void DoEffect()
    {
        if (!Owner || !Owner.OverrideAttackPosDir) { rsPrimed = false; return; }
        Vector3 now = Owner.OffhandPos;
        if (rsPrimed)
        {
            Vector3 vel = now - rsPrevOffhand;   // map units per tic
            // ... gesture logic ...
        }
        rsPrevOffhand = now;
        rsPrimed = true;
    }
}
```

(`OffhandPos`, `OverrideAttackPosDir`: `actor.zs:272`, `:276`. `Inventory.DoEffect`:
`inventory.zs:982`. `OverrideAttackPosDir` is false on the first tic after a load (§9.2), so this code
skips that tic by itself; the transient flag covers any later tic run before the first frame.)

Rules that follow:
- Pose samples, smoothing filters, velocity histories: `transient`.
- Gameplay state derived from poses (a nocked arrow, a grabbed object, a climbing grip): saved, but
  re-validated on the first primed tic, because the real hand is no longer where it was.
- Do not branch gameplay on a VR cvar value remembered in a saved field; the cvar is not in the save
  and may differ after the load. Read it again.

---

## 10. Where saves live on the Quest build, and what the app lifecycle does to them

### 10.1 The folder

- The engine's rule: the save folder is `-savedir` if given, else the `save_dir` cvar if set, else
  `M_GetSavegamesPath()`, plus a subfolder named after the IWAD's autoname unless `-savedir` was used
  (`savegamemanager.cpp:559-588`; `d_main.cpp:3223`).
- The Android build compiles `mobile/src/i_specialpaths_android.cpp` (`mobile/Android_src.mk:109`), whose
  `M_GetSavegamesPath()` returns `./saves/`, relative to the working directory
  (`i_specialpaths_android.cpp:167-170`). The config file is `./config/qzdoom.ini`
  (`i_specialpaths_android.cpp:70-96`, `:141-144`; `version.h:115`).
- **The working directory is `/sdcard/QuestZDoom`.** The launcher activity holds that path
  (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:81`) and hands it to native code before start-up (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:304`), which
  changes directory to it (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:768-773`). The game thread does it again
  with the literal path (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:249`, called at `:278`).
- So, unless the command line says otherwise: saves are in **`/sdcard/QuestZDoom/saves/<iwad autoname>/`**
  and the config is **`/sdcard/QuestZDoom/config/qzdoom.ini`**. File names: `saveNN.zds`, `autoNN.zds`,
  `quickNN.zds` (`loadsavemenu.cpp:270-273`; `g_game.cpp:2401`, `:2440`; `savegamemanager.cpp:597-604`).
  The value of the autoname for each IWAD was not traced.
- **Command line.** The launcher adds no arguments of its own. It reads
  `/sdcard/QuestZDoom/commandline.txt`, drops lines that start with `#`, joins the rest and passes that
  string to native code (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:300-324`, `:338`). Native code splits it into `argv`
  (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:577-578`), reads its own five options from it (supersampling, cpu,
  gpu, msaa, refresh, `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:553-560`, `:583-598`) and passes the whole
  `argv` to the engine (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:296`; `d_main.cpp:3981-3985`). No `-savedir`
  is added anywhere in the wrapper (`grep -rn -i savedir` over the wrapper, assets included, finds
  nothing). A player or a front-end that writes `-savedir` into `commandline.txt` moves the saves and
  drops the IWAD subfolder.
- The first run copies a default `commandline.txt` and six `profiles/commandline_<game>.txt` files out of
  the APK assets (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:271`, `:288-293`). The
  shipped default is one line: `qzdoom -file mods/laser-sight-0.5.5-vr.pk3 -file mods/Ultimate-Cheat-Menu.zip
  +logfile questzdoom.log` (`QuestZDoom:assets/commandline.txt:1`). Each profile adds
  `--supersampling 1.0 --msaa 1 -iwad <IWAD>` to that (`QuestZDoom:assets/profiles/commandline_Doom.txt:1`;
  the same shape in `commandline_Doom 2.txt`, `commandline_Harmony.txt`, `commandline_Heretic.txt`,
  `commandline_Hexen.txt`, `commandline_Strife.txt`). So a stock install passes **no `-savedir` and no
  `+set`**: the folder rule above applies unchanged, and no cvar (`save_dir` included) is forced from the
  command line. A stock install also loads two bundled mods, a laser sight and a cheat menu
  (copied at `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:285-286`); their archives are not in the checkout.
- The folder is on shared storage: the app asks for all-files access for it
  (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:209-225`; `QuestZDoom:Projects/Android/AndroidManifest.xml:17-19`). It is not app-private
  data, and Android backup is off (`AndroidManifest.xml:26`).

A mod cannot read or write save files: the manager API in §3.1 lists, loads, saves and deletes them and
nothing more.

### 10.2 Pause, quit and kill

| Event | What the code does | Effect on saves and config | Citation |
|---|---|---|---|
| A save is made | the zip is written and re-opened inside `G_DoSaveGame`, in the same call | on disk at once; nothing is deferred to exit | `g_game.cpp:2613-2622` |
| Headset off, app sent to background (`onPause`, `onStop`) | Java forwards the call; native posts a message; the game thread only clears a `Resumed` flag (pause) or does nothing (stop). While the XR session is not active, the per-frame setup loops and the game thread waits there | **nothing is saved and nothing is told to the game.** No event reaches script | `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:421-439`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:644-660`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1383-1391`, `:1941-1954` |
| Activity destroyed (`onDestroy`) | Java posts the destroy message, then kills its own process. If the game thread gets there first it leaves VR and calls `exit(0)` | the engine's shutdown path is not run: **the config is not written**, no autosave | `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:441-463`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:662-673`; `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1392-1398`, `:1965-1972` |
| Clean quit from the game (the `quit` or `exit` command) | the engine unwinds to `GameMain`, runs its shutdown, which writes the config; then native leaves VR and asks Java to shut down; Java finishes the task and kills the process | config written; no autosave | `src/common/console/c_enginecmds.cpp:61-69`; `d_main.cpp:3966-3978`, `:2333-2345`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:296-302`, `:432-447`; `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:89-109` |
| Profile switch (`qzd_restart` command) | the engine runs its shutdown, which writes the config, then asks Java to copy the profile's command line over `commandline.txt` and restart the process | config written | `d_main.cpp:4102-4106`, `:2345`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:449-468`; `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:111-124`, `:514-519` |
| Config written at other times | only by `CVar.SaveConfig()`, `writeini`, `openconfig` | | `src/m_misc.cpp:303-320`, `:712-721` |

What this means for a mod:

- A finished save is safe. An unsaved session is lost on any kill, and the game gets no warning: there is
  no hook from the Android pause or destroy call into the engine (the messages stop at the flag in
  `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1383-1397`). "Autosave when the headset comes off" is a **WALL**.
  Checkpoint with `Level.MakeAutoSave()` at moments you choose (§7.3).
- Archived cvars changed during the session (mod options, the `vr_*` settings, and the `autosavenum` /
  `quicksavenum` rotation counters, `g_game.cpp:2366`, `:2375`) reach the ini only on a clean quit. After
  a kill the rotation counters are stale, so the next session's autosaves can overwrite newer files than
  intended (by code reading; confirm on device). Do not treat a particular `autoNN` slot as "the latest".
- Progress that must survive a kill belongs in a save, not in a cvar.

## 11. Netplay notes

- A menu save in a netgame is sent as a net command so every machine saves (`g_game.cpp:891-897`,
  `:2350-2355`). A quicksave is local (`g_game.cpp:2345-2349`).
- `Level.MakeAutoSave()` sets the game action on the machine that runs the call
  (`g_game.cpp:3295-3301`). Called from play code it runs on every machine. The engine's own autosave path
  refuses in multiplayer (`d_net.cpp:2529`); the script call does not.
- Loading with several players matches saved players to current players by name, then by order
  (`p_saveg.cpp:733-814`). Extra players are spawned fresh (`p_saveg.cpp:895-914`).
- Hand poses are not in the save and are written only for the local camera's player
  (`hw_vrmodes.cpp:434-446`), which the melee deep dive already notes for netgames (deep dive, line 1552).
- `quickload` is refused in a netgame (`doommenu.cpp:549-554`), and the `load` command too
  (`c_cmds.cpp:665-669`).

---

## 12. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| Any save | the whole level becomes JSON text in memory, then is deflated (`serializer.cpp:796-819`), plus one extra scene render for the picture (`g_game.cpp:2481-2494`). Time is frozen meanwhile by default (`g_game.cpp:2515-2516`) | M; a visible hitch in the headset |
| Each saved actor | about 190 native keys are tested, most skipped at default (`p_mobj.cpp:221-412`), plus its script fields | S each, M in the thousands |
| Each script field | one JSON key per field per object, written even when zero (`symbols.cpp:398-403`) | S |
| Big `Array` / `Map` in a saved object | one JSON value per element (`types.cpp:2292-2301`) | M-L for replay buffers or grids; make them `transient` or cap them |
| Hub play | one snapshot per visited map held in memory, all written on every save (`g_level.cpp:1945-1958`) | M, grows with the hub |
| `Level.MakeAutoSave()` checkpoints | a full save each time | M each; do not chain them |
| Load | full map load, all map things spawned and destroyed once, then all saved objects created (§5.1) | L, like a level change plus the parse |
| `+NOSAVEGAME` effect actors | removes them from the cost | saves S each |

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| "About to save" event | no event call before `SnapshotLevel` (`g_game.cpp:2519-2521`) | keep state saveable at the end of every tic |
| Blocking or delaying a save | no script-visible switch; checks are fixed (`g_game.cpp:2325-2340`) | design around it; `+NOSAVEGAME` plus rebuild in `OnLoad` |
| Saving data in a `StaticEventHandler` | static handlers are transient (`events.cpp:335-338`) | hold the data in a `Thinker` (per map) or in an inventory item on the player (travels between maps, `g_level.cpp:1618-1623`) |
| Game-wide data that is not tied to a map or a player and is saved | `STAT_STATIC` thinkers are saved only inside the current map's snapshot and are destroyed on load before being restored from it (`g_level.cpp:590-593`; `dthinker.cpp:333`) | that mechanism does work for full saves; ACS global variables (`p_acs.cpp:1674-1681`) and `server` cvars (`g_game.cpp:2572`) are the other two saved, map-independent stores |
| `WorldLoaded` on a map `EventHandler` after a load | skipped on purpose (`events.cpp:662`) | `OnRegister`, or a static handler |
| Mod version or mod file list check | only `Game WAD` and `Map WAD` are written (`g_game.cpp:2448-2459`) | saved stamp field (§8.4) |
| Loading a save whose class was removed | hard error (`p_saveg.cpp:957`) | never delete a class that can be alive in a save; leave a stub class with that name |
| Loading a save after a map edit | hard error (`p_saveg.cpp:936-944`) | none. Say so in release notes |
| Migrating a retyped field | no version hook per class; type mismatches are skipped or fatal (§8.2) | add a new field with a new name and convert in `OnLoad` |
| Post-process shader state in the save | state is a global array (`hw_postprocessshader.cpp:26-35`) | re-send from saved play state |
| Canvas pixels in the save | not written (`p_saveg.cpp:1033` is the camera list only) | repaint from saved data on a transient "painted" flag |
| Particles in the save | not written (`p_setup.cpp:575`) | `VisualThinker` for anything that must survive |
| Psprite vertex offsets in the save | not in `DPSprite::Serialize` (`p_pspr.cpp:1369-1395`) | re-apply `A_OverlayVertexOffset` from the weapon's state code |
| Hand and head poses in the save | not in `AActor::Serialize` (`p_mobj.cpp:215-417`) | none needed; they are live data. Make samples `transient` |
| Saving when the headset is taken off or the app is closed | the Android pause and destroy calls end at a flag in native code (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1383-1397`); nothing is passed to the engine | checkpoint with `Level.MakeAutoSave()` |
| Reading or writing save files from script | manager API only (`loadsavemenu.zs:46-70`) | none |

---

## Not settled

1. **The exact values the pose fields hold on the first tic after a load.** That tic runs before any
   frame (§9.2, settled); the fields then hold class defaults, which by reading are zero and false
   (§9.2). Not seen running. Test: print `OverrideAttackPosDir` and `OffhandPos` on the first three tics
   after loading in the headset.
2. **`PlayerSpawned` during a load made while dead.** `DoLoadLevel` turns a dead player's state into
   "enter" (`g_level.cpp:1428-1429`) and `SpawnPlayer` fires `PlayerSpawned` and ACS `ENTER` for that
   state (`p_mobj.cpp:5836-5840`). By reading, a static handler would get `PlayerSpawned` for the
   throwaway pawn. Test: die, load from the menu, log the event in a static handler.
3. **A non-transient field of an unhandled native pointer type (`F3DFloor`, `SecPlane`, `LevelLocals`
   and the rest of §4.3) breaking every save.** The code path is unconditional (`types.cpp:1541-1551`).
   Test: declare `SecPlane rsPlane;` on an actor, spawn it, save.
4. **A non-transient `Canvas` field breaking the load.** Test: store `TexMan.GetCanvas(...)` in an actor
   field, save, load.
5. **A retyped object pointer (table row 9).** The serializer hands back an object of the old class.
   Whether anything checks the class before script uses it was not traced. Test: change a field from
   `RSA` to `RSB`, load an old save, call a method.
6. **A player pawn with a null state after a state-count change (row 19).** The null read is at
   `p_mobj.cpp:435-440`. Test: remove trailing states from a player class, load a save taken in one of
   them.
7. **Pointers from saved actors to a `STAT_STATIC` thinker after a hub re-entry** (§6.1). Test: store
   the pointer, leave and re-enter a hub map, null-check it.
8. **Hub snapshots of maps that were removed or renamed (row 33).** `G_ReadSnapshots` attaches by
   `FindLevelInfo` (`g_level.cpp:2026-2033`); what that returns for an unknown name was not traced.
9. **Whether the map-pointer sweep on level free covers fields declared in parent classes.** It walks the
   object's own class symbol table (`dobject.cpp:422-426`); inherited fields were not traced.
10. **Loading a save with the mod missing or a different mod loaded.** No check stops it (§8.1); the
    result is the sum of the rows in §8.3, most likely row 13. Not run.
11. **Replacing or hiding the save menu through MENUDEF** as a partial save block. Not examined; belongs
    to `19_HUD_UI`.
12. **Each IWAD's autoname (the save subfolder name): settled from source** (2026-12-08). The engine
    takes it from the IWAD's info record (`d_main.cpp:3223`), and the IWADINFO data is
    `wadsrc_extra/static/iwadinfo.txt` (built into `game_support.pk3`): for example Doom II is
    `doom.id.doom2.commercial` (`wadsrc_extra/static/iwadinfo.txt:652`), Ultimate Doom
    `doom.id.doom1.ultimate` (`:417`), Freedoom Phase 2 `doom.freedoom.phase2` (`:291`). By source; the
    shipped archive was not opened. (The other half of this item, the shipped
    `commandline.txt` and profile files, is settled in §10.1: no `-savedir`, no `+set`.)
13. **Save time and size on a Quest** for a large map. §12 is from code only.
14. **Sound restart details** (a looping sound started with `A_StartSound` after a load): the channel is
    saved and restarted (`s_doomsound.cpp:903-923`); pitch and position accuracy were not traced.
15. **`SavegameManager.DoSave` called from a mod menu or `UiProcess`** (§7.3). The path is plain, but it
    was built for the stock menu, which inserts a new list node first (`loadsavemenu.zs:487`). Test it.

16. **Stale autosave rotation after a kill** (§10.2). By reading, `autosavenum` is only written to the
    ini on a clean quit. Test: autosave twice, kill the app from the system menu, restart, autosave, and
    see which `autoNN` file was replaced.
17. **What the player sees between pause and resume.** The game thread waits in the frame-setup loop
    while the session is inactive (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1941-1954`); whether tics
    pile up and run in a burst on resume was not traced.

---

## Conflicts with other reports

1. **`10_TIME.md` §5.1** cites `AActor::Serialize` as `src/playsim/p_mobj.cpp:251-360`. The function
   spans `p_mobj.cpp:215-418` at the tag (signature at `:215`, `#undef A` at `:420`).
   Their point (the serializer is not exposed to script) stands; `freezetics` at `p_mobj.cpp:358` is
   correct.
2. **`10_TIME.md`, open item 5** ("Whether `ChangeStatNum` to a sub-32 statnum is safe across a
   savegame... Not verified") is settled by §6.1: all lists are written and restored by index
   (`dthinker.cpp:312-323`, `:330-366`). Not a contradiction; a closed question.
3. **`_BASELINE_FACTS.md` §2** says of `PremorphWeaponOffhand` "Morph preserves it". This report adds
   that both it and `OffhandWeapon` are also written to saves (`p_user.cpp:1762`, `:1784`). No conflict.
4. **`_BASELINE_FACTS.md` §5** lists 11 VR cvars from `VrCommon.h`. This report counted 59 `vr_*`
   definitions (§9.1), the same count `COVERAGE.md` row 15 gives. No new conflict; noted because the
   "none is saved" claim rests on the 59.
5. No conflict found with `12_MODEL_LOOKS`. It does not discuss saves; §6.2 adds that `A_ChangeModel`
   overrides and `Translation.AddTranslation` tables are saved, and that `PPShader` state and canvas
   pixels are not.

---

## 16. Checklist for save-safe mod code

**Fields**
1. Everything that is a cache, a per-frame sample, a smoothing filter or a handle to an engine resource
   is `transient`: hand and head samples, `Canvas`, `CVar`, `DictionaryIterator`, anything rebuilt
   cheaply (§4.3, §9.3).
2. Never declare a non-transient field of a native pointer type other than `Sector`, `Line`, `Side`,
   `Vertex`, `PlayerInfo`, `Font`, `DecalBase` or `State` (§4.3).
3. Never retype a field under the same name. Add a new name and convert in `OnLoad` (§8.3 rows 5-9).
4. Do not store enum values you might renumber, or TRNSLATE ids you might reorder; store a `name` and
   resolve it (§8.3 rows 11, 23).
5. New fields read as zero or null in old saves, and `BeginPlay` does not run again. Make zero a valid
   "not initialised yet" state and fill it lazily (§8.3 row 1).
6. Null-check every saved pointer and every `class<>` after a load (§4.2).

**Classes, states, maps**
7. Never delete or rename a class that can exist in a save. Leave a stub (§8.3 row 13).
8. Append new states at the end of an actor's state block where you can; never reorder states in a
   released class. For player classes and weapons, treat the state list as frozen (§8.3 rows 17-19).
9. Any map edit breaks saves on that map. Batch map changes into releases that say so (§8.3 row 28).
10. Keep the file that holds your maps under the same file name across versions (§8.3 row 31).
11. A new map `EventHandler` does not exist in old saves until the next map. Put features that must
    appear at once in a `StaticEventHandler`, or in an existing handler (§8.3 row 35).

**Where state lives**
12. Play state lives in actors, thinkers, inventory or a map `EventHandler`. Never in a
    `StaticEventHandler` or a `Service`: those are not saved and not reset (§6.1).
13. A `StaticEventHandler` resets its own session data in `WorldLoaded` when `e.IsSaveGame` is true, and
    in `NewGame` (§5.2).
14. Status bar and menu objects start over on every load. Read what they show from play state (§6.1).

**Load-time code**
15. Use `Thinker.OnLoad` to rebuild transient data. Do not touch `players[]` there. Inventory subclasses
    call `Super.OnLoad()` (§5.1, §5.2).
16. `BeginPlay` and `OnDestroy` run on throwaway copies of every map thing during each load. No counting,
    rewards, spawning or static-handler writes there (§5.3).
17. Re-send `PPShader` state and repaint canvases from saved data, every tic or behind a transient flag
    (§6.2).
18. A map `EventHandler` gets `OnRegister`, not `WorldLoaded`, after a load (§5.2).

**VR**
19. First tic after a load: do not difference hand positions. Prime on a transient flag (§9.3).
20. Re-validate held, grabbed, nocked and gripped state against the live hand pose after a load (§9.3).
21. Read VR cvars fresh; they are not in the save (§9.1).

**Saving**
22. There is no pre-save hook and no veto. End every tic in a state you would accept being reloaded
    (§5.4, §7.4).
23. `Level.MakeAutoSave()` does not check that the player is alive or that the game is single player.
    Check first (§7.3).
24. Mark pure effect actors `+NOSAVEGAME`; never inventory items (§4.4).
25. Keep large arrays out of saved objects (§12).
26. Ship a saved version stamp from the first release (§8.4).
