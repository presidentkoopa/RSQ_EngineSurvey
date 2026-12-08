# 30 — Game flow: start, level changes, between-map screens, game end, services, bots

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every unprefixed `path:line` is repo-relative at that tag.
Paths that start with `QuestZDoom:` are in the wrapper repo `github.com/emawind84/QuestZDoom` at its tag
`qzd17.3`, which holds the Quest build's native OpenXR layer and launcher assets.

**The question:** how does a game on stock QZD 17.3 start, move between maps, show its between-map
screens and end; what can a mod script in that flow; and what does the player see of it in a Quest
headset?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works through a side door with a cost) or **WALL** (needs an engine change; the
missing piece is named). Cost is **S / M / L** for Quest standalone.
**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour
claims are source reading unless they say otherwise.

**Linked, not repeated:** hook timing is `15_EVENTS` §4; MAPINFO key lists and `Level.ChangeLevel` are
`20_MAPS_LEVELS` §14 and §18; saves and hub snapshots are `23_SAVEGAMES` §7; sync rules are
`22_NETPLAY_SYNC`; controller keys are `21_INPUT` §9 and §11; music is `18_SOUND_MUSIC` §11-§12; time
tools are `10_TIME`; what each VR field holds frame by frame is `27_VR_LAYER` §4.4; menus and between-map
screens in the headset are `19_HUD_UI` §11-§12.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Change map from script, with position, skill, reset and no-intermission flags | EXISTS | S | §5 |
| 2 | Know a level change is about to happen, and where to | EXISTS (`WorldUnloaded`, `PreTravelled`) | S | §5.2 |
| 3 | Carry state across maps on the player or an item | EXISTS (`Travelled`, inventory) | S | §5.3 |
| 4 | Strip or keep items at a map change by MAPINFO or item flags | EXISTS | S | §5.4 |
| 5 | Hubs with remembered maps | EXISTS | S-M (snapshot per map) | §6 |
| 6 | Respawn in place of reload in single player | EXISTS (`allowrespawn`, skill `playerrespawn`) | S | §7 |
| 7 | Veto a respawn | EXISTS (`PlayerRespawning`) | S | §7 |
| 8 | A custom death sequence | EXISTS (`deathsequence`); it returns to the level with the player dead | S | §7 |
| 9 | Replace the tally screen with a ZScript class | EXISTS (`statscreen_single/coop/dm`) | S | §9 |
| 10 | Animated tally backgrounds by text lump (`in_*`) or JSON (`enteranim`/`exitanim`) | EXISTS | S | §9.3 |
| 11 | Skip the tally for one map or one exit | EXISTS | S | §9.4 |
| 12 | A scripted cutscene (ZScript `ScreenJob`) before or after a map, per cluster, per episode, at engine start | EXISTS | S-M | §10 |
| 13 | A cutscene in the middle of a level, returning to play | HACK: an `intermission` block with a `cutscene` action, started by `Level.StartIntermission` | S-M | §10.5 |
| 14 | Text screens, image pages, faders, scrollers, cast calls, chained with `link` | EXISTS (`intermission` blocks) | S | §11 |
| 15 | Video playback (IVF VP8/VP9, Smacker, ANM, Interplay MVE) | EXISTS in the Quest source list; the prebuilt libvpx was not opened | M-L | §12 |
| 16 | Any of 9-15 drawn in the 3D world, or with tracked hands | **WALL** on Quest: all non-level game states go to one flat quad | — | §15 |
| 17 | A world-space title map | **WALL** on Quest: `TITLEMAP` renders, but is shown flat | — | §15.2 |
| 18 | Screen wipes between states | Not in VR (`d_main.cpp:1020`) | — | §14 |
| 19 | Strife-style conversations as flow steps | EXISTS; shown on the flat quad while the world keeps running unless frozen | S | §13 |
| 20 | Mod-to-mod calls without a hard dependency | EXISTS (`Service`, `ServiceIterator`) | S | §16 |
| 21 | Detect another mod's classes, handlers, cvars, lumps | EXISTS | S | §16.3 |
| 22 | Start a new game, a load or a title return from script | **WALL** for play code. From a mod's own menu (ui): `Menu.StartGameDirect`, `SavegameManager.LoadSavegame`, `Menu.SetMenu('EndGameMenu')` (§18.1) | S | §18 |
| 23 | Run code when the VR menu opens, or pause-aware code | Partly: `menuactive` and `paused` are readable; no hook | S | §19 |
| 24 | Bots | EXISTS in code, but need a `bots.cfg` file the Quest install does not ship | S | §17 |
| 25 | Script a bot's brain | **WALL** (`Bot` exposes one field) | — | §17 |
| 26 | Demos that reproduce a VR session | **WALL**: hand poses are not in the demo stream (link: `22_NETPLAY_SYNC` §10) | — | §18.2 |

---

## 1. Twelve facts that shape the whole area

1. **Two variables drive everything.** `gamestate` says what is ticking and drawing now; `gameaction` is a
   one-shot request consumed at the top of the next `G_Ticker` (`src/g_game.cpp:1272-1360`). Both are
   readable from ZScript (`wadsrc/static/zscript/engine/base.zs:204-205`), neither is writable.
2. **`GS_INTERMISSION` is dead and `GS_FINALE` is a one-tic transient.** Nothing sets `GS_INTERMISSION`
   (search: `grep -rn "GS_INTERMISSION" src` finds only the enum, `src/common/engine/gamestate.h:9`).
   `GS_FINALE` is set when an intermission controller is created (`src/intermission/intermission.cpp:1076`)
   and replaced by `GS_CUTSCENE` when the `ga_intermission` request is consumed (`g_game.cpp:1340-1343`).
   Every between-map screen runs as a **screen job** in `GS_CUTSCENE` or `GS_INTRO`.
3. **All between-map screens are one ZScript object model.** The tally screen is a `ScreenJob` subclass
   (`wadsrc/static/zscript/ui/statscreen/statscreen.zs:43`), native intermissions are wrapped in one
   (`wadsrc/static/zscript/ui/intermission.zs:16`), and they are queued in a `ScreenJobRunner`
   (`wadsrc/static/zscript/engine/screenjob.zs:316`).
4. **A level change is two steps in two different tics.** The exit call runs unload hooks and sets
   `ga_completed` inside the tic (`src/g_level.cpp:800-852`). The next `G_Ticker` strips inventory,
   snapshots the hub map and builds the screens (`g_level.cpp:1097-1147`). The new map loads only when the
   screens finish and `ga_worlddone` is consumed (`g_level.cpp:1573-1586`).
5. **The player pawn and its inventory are the only actors that cross a map change.** They are moved to
   `STAT_TRAVELLING` (`g_level.cpp:1612-1631`) and re-linked on the far side (`g_level.cpp:1648-1775`).
   Dead players do not travel (`g_level.cpp:1611-1612`). In deathmatch nothing travels
   (`g_level.cpp:1600-1601`).
6. **Inventory stripping is script, but not a virtual.** `PlayerPawn.PlayerFinishLevel` is a plain method
   (`wadsrc/static/zscript/actors/player/player.zs:2284`) called by name from C++ (`g_game.cpp:1485-1492`).
   A mod steers it with flags and `InterHubAmount`, and reacts in `PreTravelled` / `Travelled`.
7. **Single-player death reloads; it does not respawn.** Without `allowrespawn`, `sv_singleplayerrespawn`
   or the skill's `playerrespawn`, `DoReborn` loads the last save or restarts the map with a fresh game
   state (`g_game.cpp:1882-1896`).
8. **On Quest only one game state is rendered as a 3D world: `GS_LEVEL` with no menu open.** The engine
   picks the layer per frame at `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:541-549`. Title
   pages, the title map, cutscenes, tally and text screens, the full-screen console, and anything with a
   menu open (including the conversation menu) are shown on one flat quad
   (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2153-2179`). The drop-down console over a level
   does not change `menuactive`, so the level stays stereo (`src/common/console/c_console.cpp:736-738`).
9. **Tracked hand poses are not written outside that same state; a fallback is.** The block that writes
   the controller poses into `AttackPos`, `OffhandPos` and the angles has the same gate
   (`hw_openxrdevice.cpp:568`). But the base `VRMode::SetUp` runs first on every frame, in every state, for
   the camera's player (`hw_openxrdevice.cpp:523`; `hw_vrmodes.cpp:432-446`; 2D states call it from
   `gl_postprocess.cpp:125-126`): both positions become the pawn's body point, both yaws the view yaw minus
   90, both pitches minus the view pitch, `OverrideAttackPosDir` stays true, and `HmdPosition` keeps
   tracking. Only `AttackRoll` and `OffhandRoll` keep their last tracked value (link: `27_VR_LAYER` §4.4).
   So under a menu or a between-map screen the hand fields hold that body-centred fallback, not the hands.
   A screen job cannot read the hands.
10. **Controller buttons still arrive everywhere.** The wrapper posts key events whatever the state; only
    movement and pose handling is gated on "no menu"
    (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:121`; link: `21_INPUT` §9.2). Screen jobs
    get them as `InputEvent` key-downs (`src/common/cutscenes/screenjob.cpp:217-228`).
11. **No wipes in VR.** `D_Display` only captures a wipe start screen when `vr_mode == 0` or
    `vid_rendermode != 4` (`src/d_main.cpp:1020-1023`), and the Quest build forces `vr_mode` to 15
    (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:56-60`).
12. **Services are singletons made at startup, one per `Service` subclass.** `InitServices` creates one
    object of every class derived from `Service` and stores it under the class name
    (`src/common/scripting/interface/vmnatives.cpp:71-84`). Lookup is by substring of the class name
    (`wadsrc/static/zscript/engine/service.zs:142-151`).

---

## 2. The full surface

### 2.1 `gamestate` values

List method: the enum at `src/common/engine/gamestate.h:6-25`, its ZScript mirror at
`wadsrc/static/zscript/engine/base.zs:77-90`, then `grep -rn "gamestate = " src --include=*.cpp` for
every writer. ZScript reads it as the global `gamestate` (`base.zs:205`).

| Value | Set at | What ticks (`G_Ticker`, `g_game.cpp:1432-1467`) | What draws (`D_Display`) | In ZScript |
|---|---|---|---|---|
| `GS_LEVEL` | `g_level.cpp:659`, `:1356`, `:1575`; `g_game.cpp:3271` | `P_Ticker`, automap (`g_game.cpp:1435-1438`) | 3D view and HUD (`d_main.cpp:1063-1120`) | yes |
| `GS_INTERMISSION` | never | — | — | constant only (`base.zs:80`) |
| `GS_FINALE` | `intermission.cpp:1076` | nothing (falls to `default`, `g_game.cpp:1465-1466`) | nothing | yes |
| `GS_DEMOSCREEN` (= `GS_MENUSCREEN`, `gamestate.h:19`) | `d_main.cpp:1420`, `:1604`, `:1616`; `src/common/startscreen/endoom.cpp:154`; `src/menu/doommenu.cpp:1478` | `D_PageTicker` (`g_game.cpp:1444-1446`) | `D_PageDrawer` (`d_main.cpp:1134-1136`) | yes |
| `GS_FULLCONSOLE` | `d_main.cpp:3592`; `g_game.cpp:1451`; `src/common/console/c_console.cpp:720` | nothing | title page, console, menu (`d_main.cpp:1127-1132`) | yes |
| `GS_HIDECONSOLE` | `doommenu.cpp:146`, `:266`; `g_game.cpp:2238` | nothing | nothing | yes |
| `GS_STARTUP` | initial value `src/common/engine/i_interface.cpp:26`; `d_main.cpp:2107`, `:3595`, `:3939` | becomes `GS_FULLCONSOLE` if no action is pending (`g_game.cpp:1448-1454`) | nothing | yes |
| `GS_TITLELEVEL` | `g_level.cpp:655` | `P_Ticker` only (`g_game.cpp:1440-1442`) | 3D view (`d_main.cpp:1063`) | yes |
| `GS_INTRO` | `g_game.cpp:1348` | `ScreenJobTick` (`g_game.cpp:1456-1463`) | `ScreenJobDraw` (`d_main.cpp:1138-1141`) | yes |
| `GS_CUTSCENE` | `g_game.cpp:1341` | same | same | yes |
| `GS_FORCEWIPE`, `GS_FORCEWIPEFADE`, `GS_FORCEWIPEBURN`, `GS_FORCEWIPEMELT` | values of `wipegamestate` only (`gamestate.h:21-24`; `d_main.cpp:3144`) | — | select the wipe (`d_main.cpp:1031-1041`) | not exported |

`GS_INTRO` differs from `GS_CUTSCENE` in one thing: the console and menu responders are skipped
(`src/common/engine/d_event.cpp:93-99`), so the player cannot open the menu.

### 2.2 `gameaction` values

List method: the enum at `src/d_event.h:83-109`, the switch at `g_game.cpp:1279-1358`, then
`grep -rn "gameaction = " src --include=*.cpp` for every setter. ZScript has the constants
(`wadsrc/static/zscript/constants.zs:1143-1166`) and reads the global (`base.zs:204`).

| Action | Consumed at (`g_game.cpp`) | Set by |
|---|---|---|
| `ga_nothing` | `:1356` | — |
| `ga_loadlevel` | not in the switch; comment "not used" (`d_event.h:86`) | nothing |
| `ga_newgame` | `:1287-1289` → `G_DoNewGame` | new-game menu when the console is full screen (`doommenu.cpp:147`, `:267`) |
| `ga_newgame2` | `:1274-1278`: turned into `ga_newgame` and the loop is left, so the new game starts one tic later | `G_DeferedInitNew` (`g_level.cpp:274`, `:283`), the episode-intro completion (`g_level.cpp:296`), `open` (`g_level.cpp:443`) |
| `ga_recordgame` | `:1281-1285`, falls into new game | `recordmap` (`g_level.cpp:394`) |
| `ga_loadgame`, `ga_loadgamehidecon` | `:1290-1294` | `G_LoadGame` (`g_game.cpp:2026`) |
| `ga_autoloadgame` | `:1292-1294` | death in single player with a save to reload (`g_game.cpp:1888`) |
| `ga_savegame` | `:1295-1300` | net command (`src/d_net.cpp:2522`) |
| `ga_quicksave` | `:1301-1306` | `g_game.cpp:2348` |
| `ga_autosave` | `:1307-1310` | `G_MakeAutoSave` (`g_game.cpp:3299`), net command (`d_net.cpp:2541`) |
| `ga_loadgameplaydemo`, `ga_playdemo` | `:1311-1316` | `G_DeferedPlayDemo` (`g_game.cpp:2859`), `G_TimeDemo` (`g_game.cpp:3138`) |
| `ga_completed` | `:1317-1319` → `G_DoCompleted` | `FLevelLocals::ChangeLevel` (`g_level.cpp:851`) |
| `ga_slideshow` | not in the switch | nothing (search: `grep -rn "ga_slideshow" src` finds only `d_event.h:98`) |
| `ga_worlddone` | `:1320-1322` → `G_DoWorldDone` | `FLevelLocals::WorldDone` (`g_level.cpp:1551`) |
| `ga_screenshot` | `:1323-1327` | `g_game.cpp:2011` |
| `ga_togglemap` | `:1332-1335` | `src/am_map.cpp:265` |
| `ga_fullconsole` | `:1328-1331` | `endgame` (`d_main.cpp:1659`), error cleanup (`d_main.cpp:1240`), `g_game.cpp:1452`, `:2725`, `:3199`, `d_main.cpp:3134` |
| `ga_resumeconversation` | `:1336-1339` | end of a slideshow (`g_game.cpp:3273`) |
| `ga_intro` | `:1347-1351` → `GS_INTRO` | `StartCutscene` with `SJ_BLOCKUI` (`d_main.cpp:3137-3140`) |
| `ga_intermission` | `:1340-1343` → `GS_CUTSCENE` | `RunIntermission` (`g_level.cpp:1094`), episode intro (`g_level.cpp:303`), `StartCutscene` without `SJ_BLOCKUI` (`d_main.cpp:3139`) |
| `ga_titleloop` | `:1344-1346` → `D_StartTitle` | end of the startup intro (`d_main.cpp:3697`) |
| `ga_mapwarp` | not in the switch | nothing found (search: `grep -rn "ga_mapwarp" src` finds only `d_event.h:107`) |

`ga_playerreborn` does not exist in this source (search: `grep -rn "ga_playerreborn" src wadsrc`, no
hits). Player rebirth is driven by `PlayerInfo.playerstate` (§7).

### 2.3 Flow natives on `Level` (`struct LevelLocals`, `wadsrc/static/zscript/doombase.zs`)

List method: read `doombase.zs:405-562` and kept every member that starts, steers or reports game flow.
The whole struct is listed in `20_MAPS_LEVELS` §7.

| Member | Line (`doombase.zs`) | Native | Notes |
|---|---|---|---|
| `void ChangeLevel(string levelname, int position = 0, int flags = 0, int skill = -1)` | `:555` | `g_level.cpp:855-864`, body `:715-853` | §5 |
| `void ExitLevel(int position, bool keepFacing)` | `:553` | `g_level.cpp:891-895`, thunk `:902-909` | goes to `NextMap` |
| `void SecretExitLevel(int position)` | `:554` | `g_level.cpp:911-915`, thunk `:922-928` | goes to `NextSecretMap` if that map exists, else `NextMap` (`g_level.cpp:871-883`) |
| `String NextMap`, `String NextSecretMap` (writable) | `:436-437` | — | a script may redirect the exits by writing these |
| `void StartSlideshow(Name whichone = 'none')` | `:491` | `g_game.cpp:3278-3284` | §10.5 |
| `void StartIntermission(Name type, int state) const` | `:502` | `src/scripting/vmthunks.cpp:1741-1748` | the same function with an explicit state |
| `void WorldDone()` | `:494` | `g_level.cpp:1562-1566` | **does nothing**: a dummy kept for old status screens |
| `void SetInterMusic(String nextmap)` | `:497` | `g_level.cpp:2330-2339`, thunk `:2341` | link: `18_SOUND_MUSIC` §12 |
| `static void MakeAutoSave()` | `:493` | `g_game.cpp:3303` | link: `23_SAVEGAMES` §7.3 |
| `static void MakeScreenShot()` | `:492` | `g_game.cpp:3286-3293` | only if the player set `enablescriptscreenshot` (`g_game.cpp:130`) |
| `vector3, int PickPlayerStart(int pnum, int flags = 0)` | `:509` | `g_game.cpp:1818-1832` | §5.5 |
| `vector3, int PickDeathmatchStart()` | `:508` | `g_game.cpp:1699-1726` | |
| `String GetClusterName()`, `String GetEpisodeName()` | `:557-558` | `g_level.cpp:2474`, `:2490` | |
| `String FormatMapName(int mapnamecolor)` | `:498` | — | |
| `String TimeFormatted(bool totals = false)` | `:544-548` | script | hh:mm:ss of `time` or `totaltime` |
| `int time`, `maptime`, `totaltime`, `starttime` (readonly) | `:425-428` | — | §20 |
| `int partime`, `sucktime`, `cluster`, `clusterflags`, `levelnum` (readonly) | `:429-433` | — | `clusterflags & CLUSTER_HUB` (`:415`) tells a hub |
| `String LevelName`, `MapName` (readonly) | `:434-435` | — | |
| `int total_secrets`, `found_secrets`, `total_items`, `found_items`, `total_monsters`, `killed_monsters` (writable) | `:448-453` | — | the tally reads these at exit (`g_level.cpp:1222-1225`) |
| `bool nomonsters`, `allowrespawn`, `keepfullinventory`, `removeitems` (readonly) | `:468-469`, `:473-474` | — | |
| `name deathsequence` (writable) | `:481` | — | §7 |
| `int isFrozen() const`, `void setFrozen(bool on)`, `bool frozen` (deprecated) | `:510-511`, `:470` | `vmthunks.cpp:2601-2623`, `:2877` | link: `10_TIME` §2.1 |
| `LevelInfo info` (readonly) | `:484` | — | §2.4 |
| `play int ExecuteSpecial(...)` | `:489` | — | the route to `Exit_Normal`, `Teleport_NewMap` and the rest (link: `20_MAPS_LEVELS` §4.2) |

### 2.4 `LevelInfo` (`doombase.zs:333-380`)

Fields, all readonly (`doombase.zs:335-369`): `levelnum`, `MapName`, `NextMap`, `NextSecretMap`, `SkyPic1`,
`SkyPic2`, `F1Pic`, `cluster`, `partime`, `sucktime`, `flags`, `flags2`, `flags3`, `LightningSound`,
`Music`, `LevelName`, `MapLabel`, `AuthorName`, `musicorder`, `skyspeed1`, `skyspeed2`, `cdtrack`,
`gravity`, `aircontrol`, `airsupply`, `compatflags`, `compatflags2`, `deathsequence`, `fogdensity`,
`outsidefogdensity`, `skyfog`, `pixelstretch`, `RedirectType`, `RedirectMapName`, `teamdamage`.

| Method | Line (`doombase.zs`) |
|---|---|
| `bool isValid() const` | `:371` |
| `String LookupLevelName() const` | `:372` |
| `static int GetLevelInfoCount()` | `:374` |
| `static LevelInfo GetLevelInfo(int index)` | `:375` |
| `static LevelInfo FindLevelInfo(String mapname)` | `:376` |
| `static LevelInfo FindLevelByNum(int num)` | `:377` |
| `static bool MapExists(String mapname)` | `:378` |
| `static String MapChecksum(String mapname)` | `:379` |

Not exposed: enter and exit pictures, intermission music, the cutscene definitions, the exit texts, and
any cluster record (there is no `ClusterInfo` struct in `doombase.zs`; a script gets the cluster number,
`Level.clusterflags` and `Level.GetClusterName()` only).

### 2.5 Globals and `gameinfo` fields for flow

List method: `struct _` at `base.zs:194-238` and its extension at `doombase.zs:2-26`;
`struct GameInfoStruct` at `base.zs:745-751` and its extension at `doombase.zs:85-112`.

| Global | Line | Scope |
|---|---|---|
| `gameaction` (uint, readonly) | `base.zs:204` | any |
| `gamestate` (int, readonly) | `base.zs:205` | any |
| `multiplayer` (readonly) | `base.zs:198` | any |
| `netgame` (readonly) | `base.zs:203` | ui |
| `menuactive` (writable) | `base.zs:225` | ui |
| `demoplayback` (readonly) | `base.zs:227` | any |
| `musplaying` (readonly) | `base.zs:230` | any |
| `GameTicRate` (readonly) | `base.zs:232` | any |
| `consoleplayer` (readonly) | `base.zs:234` | any; link `22_NETPLAY_SYNC` §3.6 before using it in play code |
| `paused` (readonly) | `base.zs:236` | any |
| `ConsoleState` (readonly) | `base.zs:237` | ui |
| `gametic` (readonly) | `doombase.zs:14` | any |
| `Net_Arbitrator` (readonly) | `doombase.zs:15` | any |
| `playeringame[]` (readonly) | `doombase.zs:23` | any |
| `Level` | `doombase.zs:24` | play |
| `gameinfo` (readonly struct) | `base.zs:202` | any |

`gameinfo` fields a script can read: `gametype`, `mBackButton`, `mSliderColor`, `mSliderBackColor`
(`base.zs:747-750`); `backpacktype`, `Armor2Percent`, `ArmorIcon1`, `ArmorIcon2`, `BasicArmorClass`,
`HexenArmorClass`, `norandomplayerclass`, `infoPages`, `mStatscreenMapNameFont`,
`mStatscreenEnteringFont`, `mStatscreenFinishedFont`, `mStatscreenContentFont`, `mStatscreenAuthorFont`,
`gibfactor`, `intermissioncounter`, `defaultbloodcolor`, `telefogheight`, `defKickback`,
`defaultdropstyle`, `healthpic`, `berserkpic`, `normforwardmove`, `normsidemove`, `mHideParTimes`
(`doombase.zs:88-111`). The title page, title music, credit pages, finale settings, the default end
sequence and the status-screen class names are **not** in the script struct.

There is no script-callable function whose name starts with `G_` other than the three skill functions
(§2.6) and two deprecated wrappers for the start pickers (`doombase.zs:124-133`). Search:
`grep -n "G_[A-Z]" wadsrc/static/zscript/doombase.zs wadsrc/static/zscript/engine/base.zs`.

### 2.6 Skill

| API | Line | Native |
|---|---|---|
| `static String G_SkillName()` | `doombase.zs:121` | `src/gamedata/g_skill.cpp:515-519` |
| `static int G_SkillPropertyInt(int p)` | `doombase.zs:122` | `g_skill.cpp:428-433` |
| `static double G_SkillPropertyFloat(int p)` | `doombase.zs:123` | `g_skill.cpp:483-488` |
| `SKILLP_` int keys: `FastMonsters`, `Respawn`, `RespawnLimit`, `DisableCheats`, `AutoUseHealth`, `SpawnFilter`, `EasyBossBrain`, `ACSReturn`, `NoPain`, `EasyKey`, `SlowMonsters`, `Infight`, `PlayerRespawn`, `SpawnMulti`, `InstantReaction`, `SpawnMultiCoopOnly` | `constants.zs:1031-1046` | |
| `SKILLP_` float keys: `AmmoFactor`, `DropAmmoFactor`, `ArmorFactor`, `HealthFactor`, `DamageFactor`, `Aggressiveness`, `MonsterHealth`, `FriendlyHealth`, `KickbackFactor` | `constants.zs:1050-1058` | |
| cvar `skill` (C++ name `gameskill`): server, latched | `g_game.cpp:123` | read it as the bare name `skill` (link: `24_CVARS` §5.1) |

The skill number is latched: a write takes effect at the next new game, when `G_InitNew` unlatches cvars
(`g_level.cpp:569`, `:588`). A mid-game change goes through `ChangeLevel`'s `skill` argument or the
`changeskill` command, both of which store `NextSkill` (`g_level.cpp:769-770`; `d_net.cpp:2793-2795`); it
is applied at the top of the next level load (`g_level.cpp:1385-1391`). MAPINFO `skill` keys are listed in
`20_MAPS_LEVELS` §14.6.

### 2.7 `ChangeLevel` flags and finish modes

| Constant | Value | Line (`constants.zs`) | What the engine does with it |
|---|---|---|---|
| `CHANGELEVEL_KEEPFACING` | 1 | `:1326` | the travelling pawn keeps its angles instead of taking the start's (`g_level.cpp:1692-1695`) |
| `CHANGELEVEL_RESETINVENTORY` | 2 | `:1327` | `ClearInventory` then `GiveDefaultInventory`, unless the player is dead (`player.zs:2394-2398`) |
| `CHANGELEVEL_NOMONSTERS` | 4 | `:1328` | the next map loads with its no-monsters flag set (`g_level.cpp:1435-1442`) |
| `CHANGELEVEL_CHANGESKILL` | 8 | `:1329` | **read nowhere.** Search: `grep -rn "CHANGELEVEL_CHANGESKILL" src` finds only the enum (`src/g_level.h:28`). The skill changes whenever the `skill` argument is not -1 (`g_level.cpp:769-770`) |
| `CHANGELEVEL_NOINTERMISSION` | 16 | `:1330` | sets the leaving map's no-intermission flag (`g_level.cpp:772-775`) |
| `CHANGELEVEL_RESETHEALTH` | 32 | `:1331` | health back to `SpawnHealth()`, unless dead (`player.zs:2388-2391`) |
| `CHANGELEVEL_PRERAISEWEAPON` | 64 | `:1332` | players spawn with the weapon already raised (`g_level.cpp:1443-1446`; `src/p_setup.cpp:512`) |
| `FINISH_SameHub`, `FINISH_NextHub`, `FINISH_NoHub` | 0-2 | `:1319-1321` | the `mode` chosen at `g_level.cpp:1251-1266` and passed to `PlayerFinishLevel` |
| `FSTATE_EndingGame`, `FSTATE_ChangingLevel`, `FSTATE_InLevel`, `FSTATE_InLevelNoWipe` | 0-3 | `:1301-1304` | the `state` of `StartIntermission`; only `FSTATE_InLevelNoWipe` is tested (`intermission.cpp:1077`) |

### 2.8 Player and inventory hooks in the flow

| Hook | Line | Called from | When |
|---|---|---|---|
| `PlayerPawn.PlayerFinishLevel(int mode, int flags)` (not virtual) | `player.zs:2284` | `g_game.cpp:1485-1492`, from `g_level.cpp:1277` | first tic after the exit call, before the snapshot |
| `virtual void PlayerPawn.PreTravelled()` | `player.zs:2837` | `player.zs:2403` | end of `PlayerFinishLevel` |
| `virtual void Inventory.PreTravelled()` | `wadsrc/static/zscript/actors/inventory/inventory.zs:960` | `player.zs:2404-2407` | same, per item |
| `virtual void Inventory.Travelled()` | `inventory.zs:971` | `g_level.cpp:1749-1753` | on the new map, after the item is re-linked |
| `virtual void PlayerPawn.Travelled()` | `player.zs:2849` | `g_level.cpp:1760-1764` | on the new map, after all its items |
| `virtual void PlayerPawn.GiveDefaultInventory()` | `player.zs:2135` | `g_game.cpp:1563-1567`; `player.zs:2397` | new game, respawn, inventory reset |
| `virtual void PlayerPawn.GiveDeathmatchInventory()` | `player.zs:2227` | `src/playsim/p_mobj.cpp:5786-5791` | every deathmatch spawn |
| `PlayerPawn.FilterCoopRespawnInventory(oldplayer, curHeldWeapon)` (not virtual) | `player.zs:919` | `p_mobj.cpp:5792-5800` | respawn when respawning is allowed |
| `virtual void PlayerPawn.OnRespawn()` | `player.zs:272` | `p_mobj.cpp:5807-5814` | spawn with state `PST_REBORN` or `PST_ENTER` |
| `virtual void PlayerPawn.DeathThink()` | `player.zs:731` | — | each tic while dead; decides the reborn (§7) |
| `Inventory.InterHubAmount` (property) | `inventory.zs:21`, `:40`; default 1 at `:83` | read at `player.zs:2354`, `:2368` | §5.4 |
| flags `+INVENTORY.HUBPOWER`, `+INVENTORY.PERSISTENTPOWER`, `+INVENTORY.INTERHUBSTRIP`, `+INVENTORY.UNDROPPABLE`, `+INVENTORY.UNCLEARABLE`, `+INVENTORY.INVBAR` | tested at `player.zs:2316`, `:2368`, `:2371`; `INTERHUBSTRIP` is an alias that writes `InterHubAmount` (`src/scripting/thingdef_properties.cpp:324-326`) | | §5.4 |
| `PlayerInfo.playerstate`, `PST_LIVE` and the other states | `player.zs:3047`, `:3025` | | §7 |

Event-handler hooks on both sides of a transition are in `15_EVENTS` §4.4.

### 2.9 Screen job classes (`wadsrc/static/zscript/engine/screenjob.zs`, `ui/intermission.zs`)

List method: read both files in full; every class, field group, method and constant is below.

**`class ScreenJob : Object UI`** (`screenjob.zs:2-70`)

| Member | Line (`screenjob.zs`) | Meaning |
|---|---|---|
| fields `flags`, `fadetime` (ms), `fadestate`, `ticks`, `jobstate`, `skipover`, `nowipe` | `:4-12` | `ticks` counts game tics the job has run |
| `enum EJobState { running, skipped, finished, stopping, stopped }` | `:14-21` | set `jobstate` to `finished` or `skipped` to end |
| `enum EJobFlags { visible=0, fadein=1, fadeout=2, stopmusic=4, stopsound=8, transition_shift=4, transition_mask=48, transition_melt=16, transition_burn=32, transition_crossfade=48 }` | `:22-34` | |
| `void Init(int fflags = 0, float fadet = 250.f)` | `:36-41` | |
| `virtual bool ProcessInput()` | `:43-46` | called once per drawn frame (`:425`); default false |
| `virtual void Start()` | `:48` | when the job becomes current (`:403`) |
| `virtual bool OnEvent(InputEvent evt)` | `:49` | every input event while running (`:463-468`) |
| `virtual void OnTick()` | `:50` | once per game tic while running (`:489-493`) |
| `virtual void Draw(double smoothratio)` | `:51` | once per frame |
| `virtual void OnSkip()` | `:52` | called by `SkippableScreenJob` |
| `int DrawFrame(double smoothratio)` | `:54-61` | returns -1 skipped, 0 finished, 1 running |
| `int GetFadeState()` | `:63` | |
| `override void OnDestroy()` | `:64-68` | honours `stopmusic` and `stopsound` |

**`class SkippableScreenJob : ScreenJob`** (`screenjob.zs:78-94`): `Init` (`:80-83`); `OnEvent` ends the job on any
key-down that `System.specialKeyEvent` does not exclude (`:85-93`).

**`class BlackScreen : ScreenJob`** (`screenjob.zs:102-133`): `Init(int w, int flags = 0)` (`:107`),
`static Create(int w, int flags = 0)` (`:115`); black for `w` milliseconds; not skippable.

**`class ImageScreen : SkippableScreenJob`** (`screenjob.zs:141-193`): `Init(TextureID tile, int fade, int wait = 3000,
TranslationID translation = 0)` (`:149`), `InitNamed(String tex, ...)` (`:159`), `static Create` (`:169`),
`static CreateNamed` (`:174`); draws with `FSMode_ScaleToFit43` (`:190`).

**`struct MoviePlayer native`** (`screenjob.zs:201-215`): `enum EMovieFlags { NOSOUNDCUTOFF=1, FIXEDVIEWPORT=2,
NOMUSICCUTOFF=4 }` (`:203-208`); `static MoviePlayer Create(String filename, Array<int> soundinfo, int
flags, int frametime, int firstframetime, int lastframetime)` (`:210`); `void Start()` (`:211`);
`bool Frame(double clock)` (`:212`); `void Destroy()` (`:213`); `TextureID GetTexture()` (`:214`).
The natives are at `src/common/cutscenes/movieplayer.cpp:934-984`.

**`class MoviePlayerJob : SkippableScreenJob`** (`screenjob.zs:223-307`): fields `player`, `started`, `flag`
(`:225-227`); `Init(MoviePlayer mp, int flags)` sets `nowipe` (`:229-236`); `Start` stops the music unless
`NOMUSICCUTOFF` (`:238-241`); `static CreateWithSoundInfo(...)` (`:244-249`); `static Create(String
filename, int flags, int frametime = -1)` (`:250-254`); `static CreateWithSound(String filename, Sound
soundname, int flags, int frametime = -1)` (`:255-261`); `virtual void DrawFrame()` (`:263-277`);
`Draw` (`:279-297`); `OnDestroy` (`:299-306`).

**`class ScreenJobRunner : Object UI`** (`screenjob.zs:316-563`)

| Member | Line (`screenjob.zs`) | Meaning |
|---|---|---|
| `enum ERunState { State_Clear, State_Run, State_Fadeout }` | `:318-323` | |
| fields `jobs`, `index`, `screenfade`, `clearbefore`, `skipall`, `advance`, `actionState`, `terminateState`, `fadeticks`, `last_paused_tic` | `:324-334` | |
| `native static void setTransition(int type)` | `:336` | requests a wipe (`screenjob.cpp:351-358`; ignored in VR, §14) |
| `void Init(bool clearbefore_, bool skipall_)` | `:338-345` | called by the engine (`screenjob.cpp:126-133`) |
| `void Append(ScreenJob job)` | `:362-365` | null is ignored |
| `virtual bool Validate()` | `:367-370` | false (no jobs) cancels the whole sequence |
| `bool CanWipe()` | `:372-376` | |
| `protected void AdvanceJob(bool skip)` | `:384-409` | |
| `virtual int DisplayFrame(double smoothratio)` | `:417-437` | |
| `virtual int FadeoutFrame(double smoothratio)` | `:445-455` | |
| `virtual bool OnEvent(InputEvent ev)` | `:463-468` | |
| `virtual bool OnTick()` | `:476-499` | returns true when all jobs are done |
| `virtual bool RunFrame(double smoothratio)` | `:507-555` | |
| `void AddGenericVideo(String fn, int snd, int framerate)` | `:557-562` | what a MAPINFO `video =` key calls (`screenjob.cpp:141-146`) |
| `protected void DeleteJobs()`, `OnDestroy` | `:347-360` | |

A mod cannot substitute its own runner class: the engine always creates `ScreenJobRunner` itself
(`screenjob.cpp:74`, `:126-128`).

**`class IntermissionController native ui`** (`intermission.zs:3-13`): `Start()` (`:8`),
`bool Responder(InputEvent ev)` (`:9`), `bool Ticker()` (`:10`), `Drawer()` (`:11`), `bool NextPage()`
(`:12`). Natives at `intermission.cpp:1120-1151`. A script cannot create one (no constructor or factory is
exported).

**`class IntermissionScreenJob : ScreenJob`** (`intermission.zs:16-39`): `Init(IntermissionController ctrl,
bool allowwipe)` (`:20-26`), and overrides `Start`, `OnEvent`, `OnTick`, `Draw`, `OnDestroy` that forward
to the controller (`:28-38`).

**`class DoomCutscenes ui`** (`intermission.zs:42-61`): `static void BuildMapTransition(ScreenJobRunner
runner, IntermissionController inter, StatusScreen status)` (`:50-60`). The engine looks this function up
by name for every map transition (`g_level.cpp:1071-1077`).

### 2.10 Status screen classes (`wadsrc/static/zscript/ui/statscreen/`)

List method: `grep -n "class\|virtual\|override\|native" wadsrc/static/zscript/ui/statscreen/*.zs`, then
read `statscreen.zs` in full.

| Class | Line | Role |
|---|---|---|
| `struct WBPlayerStruct` | `types.zs:6-15` | per-player counts: `skills`, `sitems`, `ssecret`, `stime`, `frags[]`, `fragcount` |
| `struct WBStartStruct` | `types.zs:17-48` | `finished_ep`, `next_ep`, `plyr[]`, `current`, `next`, `nextname`, `thisname`, `nextauthor`, `thisauthor`, `LName0`, `LName1`, `totalkills`, `maxkills`, `maxitems`, `maxsecret`, `maxfrags`, `partime` (tics), `sucktime` (minutes), `totaltime`, `pnum` |
| `class InterBackground native ui` | `statscreen.zs:3-10` | `static Create(wbstartstruct)` (`:5`); `virtual bool LoadBackground(bool isenterpic)` (`:6`); `virtual void updateAnimatedBack()` (`:7`); `virtual void drawBackground(int CurState, bool drawsplat, bool snl_pointeron)` (`:8`); `virtual bool IsUsingMusic()` (`:9`) |
| `struct PatchInfo ui` | `statscreen.zs:13-40` | a font and colour from a `GIFont`; `Init(GIFont)` (`:19`) |
| `class StatusScreen : ScreenJob abstract` | `statscreen.zs:43` | the base a mod derives from |
| `class DoomStatusScreen : StatusScreen` | `statscreen_sp.zs:2` | overrides `initStats` (`statscreen_sp.zs:6`), `updateStats` (`statscreen_sp.zs:19`), `drawStats` (`statscreen_sp.zs:134`) |
| `class RavenStatusScreen : DoomStatusScreen` | `statscreen_sp.zs:227` | overrides `drawStats` (`statscreen_sp.zs:229`) |
| `class CoopStatusScreen : StatusScreen` | `statscreen_coop.zs:2` | overrides `initStats` (`statscreen_coop.zs:15`), `updateStats` (`statscreen_coop.zs:50`), `drawStats` (`statscreen_coop.zs:242`) |
| `class DeathmatchStatusScreen : StatusScreen` | `statscreen_dm.zs:2` | overrides `initStats` (`statscreen_dm.zs:15`), `updateStats` (`statscreen_dm.zs:53`), `drawStats` (`statscreen_dm.zs:144`) |

**`StatusScreen` virtuals** (all in `statscreen.zs`):

| Virtual | Line (`statscreen.zs`) | Default |
|---|---|---|
| `virtual void Start(wbstartstruct wbstartstruct)` | `:914-964` | copies the stats, loads fonts and patches, creates the background, calls `initStats`. Called from C++ (`src/wi_stuff.cpp:1187-1191`) |
| `protected virtual void initStats()`, `updateStats()`, `drawStats()` | `:966-968` | empty; the three a subclass must fill |
| `virtual int drawLF()` | `:308` | "<level> finished" header; returns the y below it |
| `virtual void drawEL()` | `:370` | "entering <level>" header |
| `virtual void End()` | `:624-627` | sets `CurState = LeavingIntermission` |
| `protected virtual void initNoState()`, `updateNoState()` | `:646`, `:659` | the short wait before leaving; honours `noautostartmap` and `wi_autoadvance` |
| `protected virtual void initShowNextLoc()`, `updateShowNextLoc()`, `drawShowNextLoc()` | `:694`, `:715`, `:729` | the "entering" page; ends the job at once when there is no next map (`:696-701`) |
| `protected virtual void drawNoState()` | `:744` | |
| `virtual void StartMusic()` | `:827-831` | `Level.SetInterMusic(wbs.next)` unless the background brings music |
| `protected virtual void Ticker()` | `:839-868` | |
| `protected virtual void Drawer()` | `:882-901` | |
| `override bool OnEvent(InputEvent evt)` | `:798-806` | **any** key-down sets `acceleratestage` |
| `override void OnTick()`, `override void Draw(double)` | `:870-874`, `:903-906` | call `Ticker` / `Drawer`; finish the job on `LeavingIntermission` |

**Helpers** (`statscreen.zs`): `SetSize(width, height, wrapw, scalemode)` (`statscreen.zs:145`), `DrawCharPatch` (`:161`), `DrawTexture`
(`:175`), `DrawText` (`:187`), `DrawName` (`:202`), `DrawAuthor` (`:240`), `DrawPatchOrText` (`:281`),
`drawNum` (`:423`), `drawPercent` (`:474`), `drawTimeFont` (`:515`), `drawTime` (`:543`),
`drawTextScaled` (`:554`), `drawNumScaled` (`:564`), `drawPercentScaled` (`:576`), `drawTimeScaled`
(`:602`), `autoSkip()` (`:635`), `fragSum(playernum)` (`:756`), `static PlaySound(Sound)` (`:782`),
`nextStage()` (`:808`), and natives `GetPlayerWidths()`, `GetRowColor(player, highlight)`,
`GetSortedPlayers(sorted, teamplay)` (`:970-972`; `wi_stuff.cpp:1222-1277`).
**State:** `enum EState { NoState=-1, StatCount, ShowNextLoc, LeavingIntermission }` (`statscreen.zs:61-67`),
`enum ESPState` (`:70-77`), `SHOWNEXTLOCDELAY = 4` seconds (`:79`), and the fields at `:81-136`.

### 2.11 MAPINFO keys that steer the flow

Key lists for whole blocks are in `20_MAPS_LEVELS` §14. These are the flow keys, each opened here.

**Cutscene sub-block** (`ParseCutscene`, `src/gamedata/g_mapinfo.cpp:796-812`), used by every `intro`,
`outro` and `gameover` block and by the intermission `cutscene` action:

| Key | Line (`g_mapinfo.cpp`) | Effect |
|---|---|---|
| `video = "<file>"` | `:803` | play a video; clears `function` |
| `function = <Class.Func>` | `:804` | call a static ZScript function that fills the runner; clears `video`. Refused inside an intermission `cutscene` action (`allow_function` false, `src/intermission/intermission_parse.cpp:233`) |
| `sound = "<name>"` | `:805` | sound to start with the video |
| `soundid = <n>` | `:806` | the same by resource id |
| `fps = <n>` | `:807` | frame rate, "only relevant for ANM" (`src/common/cutscenes/screenjob.h:28`) |
| `delete` | `:809` | "play nothing", which also blocks the cluster fallback (`g_level.cpp:243-244`) |
| `clear` | `:810` | back to undefined |
| `transitiononly` | `:808` | **commented out** in the parser; not available |

**Where a cutscene block may appear:**

| Place | Parser line | Played |
|---|---|---|
| `map { intro { } }` | `g_mapinfo.cpp:1725-1728` | entering that map from another map, after the tally (`g_level.cpp:1079-1085`). **Not** at a new game, not after `nointermission`, not on a warp (§10.3) |
| `map { outro { } }` | `g_mapinfo.cpp:1730-1733` | leaving that map, before the tally (`g_level.cpp:1063-1069`) |
| `cluster { intro { } }`, `cluster { outro { } }` | `g_mapinfo.cpp:918-925` | fallback when the map has none and the cluster changes (`g_level.cpp:1057-1061`, `:1067`, `:1083`) |
| `cluster { gameover { } }` | `g_mapinfo.cpp:926-929` | **never.** The field is declared (`src/gamedata/g_mapinfo.h:460`) and parsed; nothing reads it (search: `grep -rn "gameover" src --include=*.cpp --include=*.h`) |
| `episode { intro { } }` | `g_mapinfo.cpp:2332-2335` | when that episode is started from the menu (`g_level.cpp:286-304`) |
| `gameinfo { intro { } }` | `src/gamedata/gi.cpp:279-283` | once at engine start, before the title loop (`d_main.cpp:3696-3698`) |
| `intermission X { cutscene { } }` | `intermission_parse.cpp:570-573`, `:231-235` | as one action of an intermission; `video` only |

**Map keys:**

| Key | Line | Effect |
|---|---|---|
| `next`, `secretnext` (alias `secret`) | `g_mapinfo.cpp:1012`, `:1039`; `ParseNextMap` `:974-997` | a map name, a number, or an end sequence (§8) |
| `enterpic`, `exitpic` (alias `interpic`) | `g_mapinfo.cpp:1276-1281`, `:1269-1274`, `:1262-1267` | tally backgrounds; a name starting with `$` is an `in_` script (`wi_stuff.cpp:753-760`) |
| `enteranim`, `exitanim` | `g_mapinfo.cpp:1290-1295`, `:1283-1288` | JSON "interlevel" animated backgrounds (`wi_stuff.cpp:516-752`) |
| `intermusic` | `g_mapinfo.cpp:1166-1170` | tally music (link: `18_SOUND_MUSIC` §12) |
| `nointermission` / `intermission` | `g_mapinfo.cpp:1767-1768` | skip or allow the tally after this map |
| `exittext`, `textmusic`, `textflat`, `textpic` | `g_mapinfo.cpp:1461-1495` | a text screen keyed by next-map name, `Normal` or `Secret` (`g_level.cpp:993-995`) |
| `noclustertext` | `g_mapinfo.cpp:1848` | no cluster text when leaving this map |
| `deathsequence`, `slideshow` | `g_mapinfo.cpp:1422-1427`, `:1429-1434` | intermission names (§7, §10.5) |
| `allowrespawn` | `g_mapinfo.cpp:1831` | §7 |
| `resetinventory`, `resethealth` | `g_mapinfo.cpp:1838-1839` | applied when **entering** this map from a non-hub or another cluster (`g_level.cpp:783-796`) |
| `keepfullinventory`, `resetitems` | `g_mapinfo.cpp:1817-1818` | §5.4 |
| `forgetstate` / `rememberstate` | `g_mapinfo.cpp:1843-1844` | hub snapshot off or on for this map (`g_level.cpp:1284-1295`) |
| `spawnwithweaponraised` | `g_mapinfo.cpp:1846` | |
| `randomplayerstarts`, `useplayerstartz` | `g_mapinfo.cpp:1807`, `:1806` | §5.5 |
| `unfreezesingleplayerconversations` | `g_mapinfo.cpp:1845` | §13 |
| `redirect` | `g_mapinfo.cpp:1376` | applied in `ChangeLevel` and `G_InitNew` (`g_level.cpp:752-756`, `:580-582`) |

**Cluster keys** (`g_mapinfo.cpp:838-929`): `name` (`:838`), `entertext` (`:844`), `exittext` (`:859`),
`music` (`:874`), `flat` (`:879`), `pic` (`:884`), `hub` (`:890`), `allowintermission` (`:894`),
`cdtrack` (`:898`), `cdid` (`:904`), `entertextislump` (`:910`), `exittextislump` (`:914`), `intro`
(`:918`), `outro` (`:922`), `gameover` (`:926`).

**`gameinfo` keys for flow** (`gi.cpp`): `intro` block (`:279`), `titlePage` (`:377`), `addcreditPage` /
`CreditPage` (`:378-379`), `addplayerclasses` / `playerclasses` (`:380-381`), `titleMusic` (`:382`),
`titleTime` (`:383`), `advisoryTime` (`:384`), `pageTime` (`:385`), `finaleMusic` (`:387`), `finaleFlat`
(`:388`), `finalePage` (`:389`), `addinfoPage` / `infoPage` (`:390-391`), `pausesign` (`:399`),
`intermissionMusic` (`:415`), `intermissioncounter` (`:427`), `textscreenx`, `textscreeny`
(`:448-449`), `defaultendsequence` (`:450`), `defaultconversationmenuclass` (`:451`),
`statscreen_mapnamefont`, `statscreen_finishedfont`, `statscreen_enteringfont`, `statscreen_contentfont`,
`statscreen_authorfont` (`:452-456`), `norandomplayerclass` (`:457`), `statscreen_single`,
`statscreen_coop`, `statscreen_dm` (`:460-462`), `hidepartimes` (`:466`).

### 2.12 The `intermission` block

List method: every `sc.Compare` in `src/intermission/intermission_parse.cpp:87-614`.
Syntax: `intermission <Name> { <action> { key = value ... } ... }` (`ParseIntermission`,
`intermission_parse.cpp:622-634`). A later block with the same name replaces the earlier one (`:628`).

**Action types** (`ParseIntermissionAction`, `intermission_parse.cpp:553-614`):

| Action | Line (`intermission_parse.cpp`) | Class it runs |
|---|---|---|
| `image` | `:558-561` | plain page (`DIntermissionScreen`) |
| `scroller` | `:562-565` | two pictures scrolled |
| `cast` | `:566-569` | cast-call actor |
| `cutscene` | `:570-573` | a nested screen-job runner with one video (`intermission.cpp:285-291`) |
| `Fader` | `:574-577` | fade a picture in or out |
| `Wiper` | `:578-581` | sets the wipe for the next page (`intermission.cpp:952-955`); nothing drawn |
| `TextScreen` | `:582-585` | typed-out text |
| `GotoTitle` | `:586-590` | ends the sequence and makes `NextPage` return false (`intermission.cpp:956-959`) |
| `Link = <Name>` | `:591-597` | not an action: chains to another intermission when this one runs out (`intermission.cpp:970-981`) |

**Keys on every action** (`FIntermissionAction::ParseKey`, `intermission_parse.cpp:87-195`):

| Key | Line (`intermission_parse.cpp`) | Form |
|---|---|---|
| `music` | `:89-101` | `"name" [, order]` |
| `cdmusic` | `:102-114` | `track [, id]` |
| `Time` | `:115-129` | seconds as a float; a negative integer means tics (`-70` is 70 tics). 0 means "until a key" (`intermission.cpp:228-232`) |
| `Background` | `:130-147` | `"pic" [, tile(0/1) [, "palette"]]`; the palette is ignored (`:143`). `"@n"` picks `gameinfo` finale page n, `"$NAME"` a LANGUAGE string (`intermission.cpp:159-180`) |
| `Sound` | `:148-154` | played on the UI voice channel when the page starts (`intermission.cpp:186`) |
| `Subtitle` | `:155-161` | drawn if the player's `inter_subtitles` is on (`intermission.cpp:103`, `:270`) |
| `Draw` | `:162-176` | `"pic", x, y` in 320x200 space |
| `DrawConditional` | `:177-193` | `"Condition", "pic", x, y`; a player class name draws only in single player when the player is that class. A `Multiplayer` condition never draws, by code reading: the first test fails in single player and the second returns false whenever `multiplayer` is set (`intermission.cpp:234-245`) |

**Extra keys by action:**

| Action | Key | Line (`intermission_parse.cpp`) | Form |
|---|---|---|---|
| `Fader` | `FadeType` | `:263-270` | `FadeIn` or `FadeOut` |
| `Wiper` | `WipeType` | `:302-309` | `Crossfade`, `Melt`, `Burn`, `Default` |
| `TextScreen` | `Position` | `:332-341` | `x, y`; default is `gameinfo` `textscreenx/y` |
| | `TextLump` | `:342-373` | a lump's full name |
| | `Text` | `:374-390` | one or more strings, comma separated; a single `"$NAME"` is a LANGUAGE lookup |
| | `TextColor` | `:391-397` | a font colour name |
| | `TextDelay` | `:398-412` | time before typing starts (same seconds / negative tics form); default 10 tics (`intermission_parse.cpp:327`) |
| | `textspeed` | `:413-419` | tics per character; default 2 (`intermission_parse.cpp:323`) |
| `cast` | `CastName` | `:437-443` | label, `"$NAME"` allowed |
| | `CastClass` | `:444-450` | actor class name |
| | `AttackSound` | `:451-465` | `"Missile"` or `"Melee"`, state index, `"sound"` |
| `scroller` | `ScrollDirection` | `:499-506` | `Left`, `Right`, `Up`, `Down` |
| | `InitialDelay` | `:507-521` | default 0 |
| | `ScrollTime` | `:522-536` | default 640 tics (`intermission_parse.cpp:480`) |
| | `Background2` | `:537-543` | the second picture |

**Old-style end keywords** (`CheckEndSequence`, `intermission_parse.cpp:807-881`) usable wherever a next map is named:
`endgame { ... }` (`:811-820`), `EndGame1`, `EndGame2`, `EndGame3`, `EndGameC`, `EndGameW`, `EndGameS` and
any other `EndGame*` (`:821-834`), `endpic, "<pic>"` (`:835-840`), `endbunny` (`:841`), `endcast`
(`:845`), `enddemon` (`:849`), `endchess` (`:853`), `endunderwater` (`:857`), `endbuystrife` (`:861`),
`endtitle` (`:865`), `endsequence, "<IntermissionName>"` (`:869-874`).
**`endgame { }` keys** (`ParseEndGame`, `intermission_parse.cpp:660-787`): `pic` (`:671`), `hscroll` (`:678`), `vscroll`
(`:690`), `cast` (`:700`), `music` (`:705`).

**Stock intermissions a mod can link to or replace** (`wadsrc/static/mapinfo/common.txt`):
`Inter_Titlescreen` (`common.txt:317`), `Inter_Pic1` (`:325`), `Inter_Pic2` (`:333`), `Inter_Pic3` (`:341`),
`Inter_Bunny` (`:349`), `TheEnd` (`:364`), `Inter_Underwater` (`:409`), `Inter_Demonscroll` (`:417`),
`Inter_BuyStrife` (`:429`), `Inter_Cast` (`:441`), `Doom2Cast` (`:453`), `Inter_Chess` (`:569`).

### 2.13 `in_*` intermission script commands

List method: the keyword table `WI_Cmd` at `src/wi_stuff.cpp:79-102` and the switch at
`wi_stuff.cpp:767-918`. The stock lumps are `wadsrc/static/in_epi1.txt` to `in_epi3.txt` and
`in_htc1.txt` to `in_htc3.txt`.

| Command | Line (`wi_stuff.cpp`) | Arguments |
|---|---|---|
| `Background` | `:770-773` | texture |
| `Splat` | `:775-778` | texture drawn on visited maps |
| `Pointer` | `:780-787` | one or more "you are here" textures, to end of line |
| `Spots` | `:789-801` | `{ <map> <x> <y> ... }` |
| `IfEntering`, `IfNotEntering`, `IfVisited`, `IfNotVisited`, `IfLeaving`, `IfNotLeaving` | `:803-825` | `<map>`, then `Animation` or `Pic` |
| `IfTravelling`, `IfNotTravelling` | `:827-837` | `<from-map> <to-map>`, then `Animation` or `Pic` |
| `Animation` | `:864-901` | `<x> <y> <period> [ONCE] <texture>` or `{ <textures> }` |
| `Pic` | `:903-913` | `<x> <y> <texture>` |
| `NoAutostartMap` | `:839-841` | the tally waits for a key before leaving |
| `Screensize` | `:843-848` | `<width> <height>` of the coordinate space |
| `TileBackground` | `:850-852` | |

**Bug to know:** `IfNotTravelling` stores the same type as `IfTravelling` (`wi_stuff.cpp:833-834`), so by
code reading it behaves as `IfTravelling`.

### 2.14 `Service` and `ServiceIterator` (`wadsrc/static/zscript/engine/service.zs`)

List method: the file, 155 lines, read in full.

| Method | Line (`service.zs`) | Scope |
|---|---|---|
| `virtual play String Get(String request)` (deprecated 4.6.1) | `:6-9` | play |
| `virtual ui String UiGet(String request)` (deprecated 4.6.1) | `:11-14` | ui |
| `virtual play String GetString(String request, string stringArg = "", int intArg = 0, double doubleArg = 0, Object objectArg = null, Name nameArg = '')` | `:17` | play |
| `virtual play int GetInt(...)` | `:22` | play |
| `virtual play double GetDouble(...)` | `:27` | play |
| `virtual play Object GetObject(...)` | `:32` | play |
| `virtual play Name GetName(...)` | `:37` | play |
| `virtual ui String GetStringUI(...)` | `:44` | ui |
| `virtual ui int GetIntUI(...)` | `:49` | ui |
| `virtual ui double GetDoubleUI(...)` | `:54` | ui |
| `virtual ui Object GetObjectUI(...)` | `:59` | ui |
| `virtual ui Name GetNameUI(...)` | `:64` | ui |
| `virtual clearscope String GetStringData(...)` | `:70` | data |
| `virtual clearscope int GetIntData(...)` | `:75` | data |
| `virtual clearscope double GetDoubleData(...)` | `:80` | data |
| `virtual clearscope Object GetObjectData(...)` | `:85` | data |
| `virtual clearscope Name GetNameData(...)` | `:90` | data |
| `static Service Find(class<Service> serviceName)` | `:95-97` | exact class; needs the class to exist at compile time |
| `static ServiceIterator ServiceIterator.Find(String serviceName)` | `:129-135` | by name, no compile-time dependency |
| `Service ServiceIterator.Next()` | `:142-151` | next service whose lower-cased class name **contains** the lower-cased search string |

All fifteen non-deprecated getters take the same six parameters. The store is the global
`AllServices` (`base.zs:197`; `vmnatives.cpp:59`, `:1294`), marked `internal`, so mod code cannot touch
the map directly.

### 2.15 `Wads` (`base.zs:854-902`)

Namespaces: `enum WadNamespace` (`base.zs:856-880`), `enum FindLumpNamespace { GlobalNamespace, AnyNamespace }`
(`base.zs:882-886`). Natives are at `vmnatives.cpp:799-897`.

| Function | Line (`base.zs`) |
|---|---|
| `static int CheckNumForName(string name, int ns, int wadnum = -1, bool exact = false)` | `:888` |
| `static int CheckNumForFullName(string name)` | `:889` |
| `static int FindLump(string name, int startlump = 0, FindLumpNamespace ns = GlobalNamespace)` | `:890` |
| `static int FindLumpFullName(string name, int startlump = 0, bool noext = false)` | `:891` |
| `static string ReadLump(int lump)` | `:892` |
| `static int GetLumpLength(int lump)` | `:893` |
| `static int GetNumLumps()` | `:895` |
| `static string GetLumpName(int lump)` | `:896` |
| `static string GetLumpFullName(int lump)` | `:897` |
| `static int GetLumpNamespace(int lump)` | `:898` |
| `static int GetLumpContainer(int lump)` | `:899` |
| `static string GetContainerName(int lump)` | `:900` |
| `static string GetLumpFullPath(int lump)` | `:901` |

### 2.16 Console commands and player cvars that change flow

List method: `grep -n "^CCMD\|^UNSAFE_CCMD\|^CVAR\|^CUSTOM_CVAR"` over `g_game.cpp`, `g_level.cpp`,
`d_main.cpp`, `wi_stuff.cpp`, `src/intermission/*.cpp`, `src/console/c_cmds.cpp`, `src/menu/doommenu.cpp`,
`src/common/cutscenes/screenjob.cpp`, `src/playsim/bots/b_bot.cpp`. How a mod may run a command is
`24_CVARS` §8.

| Command | Line | Effect |
|---|---|---|
| `map <name> [coop\|dm]` | `g_level.cpp:312-356` | new game on that map; refused in a netgame |
| `changemap <name\|*\|+\|+$> [position]` | `src/console/c_cmds.cpp:349-409` | level change through the net stream; sets the "changemap cheat" flag, which suppresses text screens and the visited mark (`d_net.cpp:2318-2325`; `g_level.cpp:942-943`, `:1161-1162`) |
| `changeskill <n>` | `c_cmds.cpp:411-443` | skill for the next map |
| `nextmap`, `nextsecret` | `c_cmds.cpp:964-980`, `:988-1004` | **new game** on the next map (`G_DeferedInitNew`), single player only |
| `idclev <nn>` | `c_cmds.cpp:284-347` | new game on a numbered map |
| `open <file>` | `g_level.cpp:416-451` | unsafe |
| `recordmap <file> <map>` | `g_level.cpp:363-409` | unsafe |
| `endgame` | `d_main.cpp:1655-1663` | to the full-screen console; not in a netgame |
| `menu_endgame`, `menu_main`, `menu_game`, `menu_load`, `menu_save` | `doommenu.cpp:473-485`, `:1476-1481`, `:1501-1505`, `:1483-1487`, `:1489-1493` | open the menus |
| `pause` | `g_game.cpp:404-407` | §19 |
| `testcutscene <Class.Func>` | `screenjob.cpp:386-404` | runs a build function now |
| `testfinale <label> [lang]` | `intermission_parse.cpp:963-996` | shows a text screen |
| `stop`, `playdemo`, `timedemo` | `g_game.cpp:2708`, `:2862`, `:2881` | demos (§18.2) |
| `addbot [name]`, `removebots`, `listbots`, `freeze` | `src/playsim/bots/b_bot.cpp:157-181`, `:209-218`, `:235-247`, `:220-233` | §17 |

| Cvar | Line | Effect |
|---|---|---|
| `cl_nointros` | `d_main.cpp:320` | skip the `gameinfo` intro at start (`d_main.cpp:3689`) |
| `wipetype` | `d_main.cpp:283` | default wipe; unused in VR (§14) |
| `cl_restartondeath` | `g_game.cpp:131` | restart the map on death, not reload the save |
| `sv_singleplayerrespawn` | `src/playsim/p_user.cpp:103` | server, cheat |
| `sv_alwaystally` | `g_level.cpp:180` | 0 honour `nointermission`, 1 show the tally anyway, 2 also inside hubs (`g_level.cpp:699-703`) |
| `sv_pistolstart` | `d_main.cpp:594` | forces both reset flags on every non-hub change (`g_level.cpp:787-795`) |
| `wi_percents`, `wi_showtotaltime`, `wi_noautostartmap` (userinfo), `wi_autoadvance` (server), `wi_cleantextscale` | `wi_stuff.cpp:63-67` | tally options |
| `inter_subtitles` | `screenjob.cpp:55` | |
| `nointerscrollabort`, `inter_classic_scaling` | `intermission.cpp:83`, `:85` | |
| `disableautosave` | `g_game.cpp:2368` | link: `23_SAVEGAMES` §7.2 |

### 2.17 Bots

| Item | Line |
|---|---|
| `class Bot native { native Actor dest; }` | `wadsrc/static/zscript/actors/shared/botstuff.zs:27-30` |
| `PlayerInfo.bot` | `player.zs:3118` |
| helper actors `CajunBodyNode`, `CajunTrace` | `botstuff.zs:2-25` |
| lump `BOTSUPP`: `<WeaponClass>, <distance> [, BOT_REACTION_SKILL_THING] [, BOT_EXPLOSIVE] [, BOT_BFG] [, <ProjectileClass>]` | parser `b_bot.cpp:254-303`; stock lump `wadsrc/static/botsupp.txt:2-37` |
| file `bots.cfg` blocks with keys `name`, `aiming`, `perfection`, `reaction`, `isp`, `team` | `src/playsim/bots/b_game.cpp:106-115`, `:514-559`; name at `src/playsim/bots/b_bot.h:32` |
| commands | §2.16 |
| cvars `bot_next_color`, `bot_allowspy` | `b_bot.cpp:155`; `g_game.cpp:998` |

---

## 3. The state machine and the loop

**One loop iteration** (`D_DoomLoop`, `d_main.cpp:1258-1345`): run tics (`:1314`), then read input and
dispatch events (`:1317-1318`), then draw (`:1319`), then update music (`:1320`). The per-tic order and
every hook in it are `15_EVENTS` §4.1-§4.5; the VR frame setup inside the draw is described in §15 here.

**One tic** (`G_Ticker`, `g_game.cpp:1243-1471`), in order:

1. Players that left are removed and players in state `PST_REBORN` or `PST_ENTER` are reborn
   (`:1249-1262`). This runs in **every** game state.
2. The `gameaction` loop (`:1272-1360`). An action may set another, and the loop goes on until it reads
   `ga_nothing`. So "level completed → build screens → `ga_intermission` → `GS_CUTSCENE`" all happen in
   one call.
3. Bots (`:1370`), then each player's ticcmd and net commands (`:1372-1426`).
4. `UiTick` (`:1429`).
5. The per-state work in §2.1's "what ticks" column (`:1432-1467`).
6. `PostUiTick` (`:1470`).

**Input routing** (`D_ProcessEvents`, `d_event.cpp:68-109`; `G_Responder`, `g_game.cpp:1088-1190`):

| State | Who sees a key-down, in order |
|---|---|
| any except `GS_INTRO` | console, then menu (`d_event.cpp:93-99`). With no menu open, `Escape` opens the main menu (`src/common/menu/menu.cpp:857-863`) |
| all | event handlers' `InputProcess` (`g_game.cpp:1091`) |
| `GS_INTRO`, `GS_CUTSCENE` | the screen job only (`g_game.cpp:1094-1097`). Binds are **not** run, except `toggleconsole` and `screenshot` (`screenjob.cpp:202-216`) |
| `GS_DEMOSCREEN`, `GS_TITLELEVEL`, demo playback | any key not bound to a short list of commands opens the main menu (`g_game.cpp:1101-1127`) |
| `GS_LEVEL` | chat, status bar, automap, then binds (`g_game.cpp:1139-1157`) |

---

## 4. From launch to the first map

### 4.1 Startup

After the engine has loaded everything, `D_DoomMain_Internal` chooses one of four paths
(`d_main.cpp:3642-3708`):

| Condition | Result | Line |
|---|---|---|
| `-loadgame <name>` | load that save | `:3642-3651` |
| `-playdemo`, `-timedemo` | play a demo | `:3653-3665` |
| `autostart` or a netgame | `G_InitNew(startmap)` straight into the map, wipes off for one second | `:3670-3686` |
| otherwise | the `gameinfo` intro cutscene if one is defined and `cl_nointros` / `-nointro` are off, then the title loop | `:3687-3699` |

`autostart` becomes true for `-skill` (`d_main.cpp:2233-2238`), `-warp` (`:2240-2263`), `+map <name>`
(`:2268-2280`) and `-record` (`:3604-3610`). `-warp` takes one number for `MAPxx` games and
`episode map` otherwise (`:2245-2259`). `-nomonsters`, `-respawn`, `-fast` set dmflags (`:2203-2205`).

**On Quest** the command line is a text file. The stock one is `qzdoom -file
mods/laser-sight-0.5.5-vr.pk3 -file mods/Ultimate-Cheat-Menu.zip +logfile questzdoom.log`
(`QuestZDoom:assets/commandline.txt:1`), and the profiles add `-iwad`, supersampling and MSAA
(`QuestZDoom:assets/profiles/commandline_Doom.txt:1`). None passes `-warp`, `+map` or `-skill`, so **a
stock Quest launch always goes to the title loop.** A player who edits the file can add them; a mod
cannot (link: `24_CVARS` §4.2).

No stock `gameinfo` defines an `intro` block (search: `grep -rn "^\s*intro" wadsrc/static/mapinfo`, no
hits), so on a stock IWAD `StartCutscene` returns false and `D_StartTitle` runs (`d_main.cpp:3696-3698`;
`screenjob.cpp:311-336`).

`StaticEventHandler.OnEngineInitialize` fires last (`d_main.cpp:3717`), after the first map of an
autostart has already loaded.

### 4.2 The title loop

`D_StartTitle` resets the sequence and requests an advance (`d_main.cpp:1639-1645`). `D_DoAdvanceDemo`
(`d_main.cpp:1534-1630`) then:

1. **If a map named `TITLEMAP` exists, loads it as the title** (`:1555-1559`) with `G_InitNew(...,
   true)`, which sets `GS_TITLELEVEL` (`g_level.cpp:653-656`) and `usergame = false`
   (`g_level.cpp:641`). The map runs its playsim (`g_game.cpp:1440-1442`), never pauses for a menu
   (`src/p_tick.cpp:60`), gives the player no default inventory (`g_game.cpp:1559-1569`), and a level
   exit inside it just loads the next map as another title level (`g_level.cpp:1108-1113`).
2. Else, for Strife, runs the hard-coded Strife page sequence (`d_main.cpp:1561-1565`, `:1391-1525`).
3. Else cycles: title page with title music for `titleTime` seconds (`d_main.cpp:1602-1611`), an optional advisory
   (`:1570-1577`), then demo lumps `DEMO1`, `DEMO2`... if present (`:1582-1597`), then credit pages for
   `pageTime` seconds (`:1614-1623`).

The pictures come from `gameinfo` `titlePage` and `creditPage`, the music from `titleMusic`
(§2.11). A mod sets them in MAPINFO; script cannot read them (§2.5).

**Minimal example (MAPINFO):**

```
gameinfo
{
    titlePage = "RSTITLE"
    titleMusic = "RSMENU"
    titleTime = 20
    creditPage = "RSCRED1", "RSCRED2"
    pageTime = 8
}
```

### 4.3 Menu, episode, skill, class

`menu_game` opens the player-class menu, the first of the chain (`doommenu.cpp:1501-1505`); the episode
and skill menus are built from the MAPINFO `episode` and `skill` blocks (`doommenu.cpp:666-781`,
`:1217-1364`; keys in `20_MAPS_LEVELS` §14.5-§14.6). A skill with `MustConfirm` goes through a
confirmation box (`doommenu.cpp:1320-1321`, `:243-252`). The final step calls `G_DeferedInitNew` with the
episode, skill and class (`doommenu.cpp:255-268`), which:

- stores the class name in the `playerclass` cvar (`g_level.cpp:279`),
- takes the episode's start map (`g_level.cpp:280`),
- plays the episode's `intro` cutscene first if it has one (`g_level.cpp:286-304`),
- requests `ga_newgame2` (`g_level.cpp:283`).

In menus on Quest: A selects, B backs out, the sticks navigate (link: `21_INPUT` §11.1). The whole chain
is ordinary list menus, so it is controller-usable.

### 4.4 `G_InitNew`: what a new game resets

`G_DoNewGame` (`g_level.cpp:516-526`) calls `G_NewInit` then `G_InitNew`:

| Step | Line |
|---|---|
| leftover travelling pawns destroyed; hub snapshots cleared; every `PlayerInfo` rebuilt from scratch, keeping only userinfo, the chasecam cheat and `settings_controller` | `g_level.cpp:459-509` |
| `WorldUnloaded` on **static** handlers only, with an empty next map, if a level was loaded | `g_level.cpp:565-567` |
| hub info, snapshots and deferred scripts cleared; all maps marked not visited | `g_level.cpp:570-578` |
| skill verified; latched cvars applied | `g_level.cpp:587-588` |
| every `STAT_STATIC` thinker destroyed | `g_level.cpp:590-593` |
| random seed stepped (single player), RNGs reset, ACS world and global variables cleared | `g_level.cpp:613-623` |
| `Level.time`, `maptime`, `totaltime` set to 0 | `g_level.cpp:624-626` |
| player classes chosen (`playerclass` cvar or random) | `g_level.cpp:629-632`, `:538-553` |
| all players set to `PST_ENTER` | `g_level.cpp:635-636` |
| the map loads with `newGame` true | `g_level.cpp:664` |

Inside the load: `NewGame` fires on static handlers before the map is set up (`g_level.cpp:1450-1453`;
order in `15_EVENTS` §4.4), and each player's first spawn runs `PlayerReborn`, which rebuilds the
`PlayerInfo` and calls `GiveDefaultInventory` (`p_mobj.cpp:5695-5698`; `g_game.cpp:1500-1567`).
`GiveDefaultInventory` gives the armor holders and then the class's `Player.StartItem` list
(`player.zs:2135-2210`).

**What a mod scripts here:** `NewGame` (static handler) for one-time setup; `PlayerPawn.GiveDefaultInventory`
override for the start loadout; `PlayerSpawned` for per-spawn setup (link: `15_EVENTS` §5.9, §5.15).
A map's own `intro` cutscene does **not** play at a new game (§10.3); use the episode's.

**Start map.** There is no `StartMap` key in this parser (search: `grep -rni "startmap" src/gamedata`, no
hits): the start map is the header of the `episode`
block (`episode <map>`; link `20_MAPS_LEVELS` §14.5), or `MAP01` / `E1M1` for an autostart
(`d_main.cpp:2223-2230`).

---

## 5. Level transitions

### 5.1 Every way to leave a map

| Trigger | Where | Becomes |
|---|---|---|
| Line special 243 `Exit_Normal(position)` | `src/playsim/p_lnspec.cpp:1082-1091` | `ExitLevel(position, false)` |
| Line special 244 `Exit_Secret(position)` | `p_lnspec.cpp:1093-1102` | `SecretExitLevel(position)` |
| Line special 74 `Teleport_NewMap(levelnum, position, keepFacing)` | `p_lnspec.cpp:1104-1118` | `ChangeLevel(map, position, KEEPFACING?)`; front side only, except in Strife |
| Line special 75 `Teleport_EndGame()` | `p_lnspec.cpp:1203-1212` | `ChangeLevel(NULL, 0, 0)`: ends the game |
| ZScript `Level.ExitLevel`, `SecretExitLevel`, `ChangeLevel` | §2.3 | |
| ACS `ChangeLevel(map, position, flags, skill)` | `src/playsim/p_acs.cpp:10067-10072` | the same function |
| `changemap` | §2.16 | `ChangeLevel` on every machine |
| `map`, `nextmap`, `idclev`, `open` | §2.16 | a **new game**, not a transition: nothing travels |
| deathmatch `timelimit` / `fraglimit` | cvars at `d_main.cpp:264-282` | not traced here |

The four line specials first ask `CheckIfExitIsGood` (`src/playsim/p_spec.cpp:109-142`): it refuses when
`sv_killallmonsters` is on and monsters remain (`:117-119`), kills the activator under `sv_noexit` in
deathmatch (`:121-126`), and refuses a dead single player moving inside a hub (`:127-136`). **The ZScript
and ACS calls skip that check.** A script that wants it must run the special through
`Level.ExecuteSpecial` (§2.3).

`ChangeLevel` itself (`g_level.cpp:715-853`): only the primary level may exit (`:717`); a second call in
the same tic is ignored unless the multi-exit compat flag is set (`:727-730`); a call from inside an
unloading script or `WorldUnloaded` is refused with a console message (`:722-726`); an empty name means
"end the game" (`:732-744`); MAPINFO `redirect` is applied (`:752-756`).

**Minimal example (ZScript):**

```
// Leave for MAP05, arrive at player starts with argument 2, no tally, fresh loadout.
Level.ChangeLevel("MAP05", 2, CHANGELEVEL_NOINTERMISSION | CHANGELEVEL_RESETINVENTORY);
```

### 5.2 What happens, in order

**Tic N, inside the exit call** (`g_level.cpp:769-852`):

| # | Step | Line |
|---|---|---|
| 1 | `NextSkill` stored if a skill was given | `:769-770` |
| 2 | reset flags added from the **next** map's MAPINFO or `sv_pistolstart`, unless staying inside a hub | `:783-796` |
| 3 | bots told the level ends | `:800` |
| 4 | ACS `UNLOADING` scripts run now | `:803-804` |
| 5 | `WorldUnloaded` on per-map handlers, then static ones, with `NextMap` filled | `:806-812` |
| 6 | every player un-crouched; dead players reborn at once if respawn is allowed, so they travel with an inventory | `:824-848` |
| 7 | `gameaction = ga_completed` | `:851` |

The level still exists and the rest of tic N runs normally.

**Tic N+1, `G_DoCompleted`** (`g_level.cpp:1097-1147`, `DoCompleted` `:1156-1312`):

| # | Step | Line |
|---|---|---|
| 8 | automap closed, conversation menu closed | `:1115-1119` |
| 9 | the map is marked visited (not for `changemap`) | `:1161-1162` |
| 10 | the tally record is filled from `Level` counters and each player's `killcount`, `itemcount`, `secretcount` | `:1164-1240` |
| 11 | finish mode chosen: same hub, next hub, or no hub | `:1247-1266` |
| 12 | `PlayerFinishLevel(mode, flags)` on every player's pawn (§5.4), which ends with `PreTravelled` on the pawn and each item | `:1272-1279`; `player.zs:2284-2408` |
| 13 | same hub: the map is snapshotted (unless `forgetstate`). Otherwise all snapshots are dropped and `Level.time` and `maptime` are zeroed | `:1282-1306` |
| 14 | all sounds and sound sequences stopped | `:1122-1126` |
| 15 | the tally screen object is created if `ShouldDoIntermission` said yes | `:1131-1138` |
| 16 | the text screen or end sequence controller is created | `:1140` |
| 17 | `RunIntermission` builds the job list: map `outro`, tally, text screen, next map's `intro` | `:1142-1146`, `:1051-1095` |
| 18 | with jobs: `ga_intermission` → `GS_CUTSCENE`. With none: the completion runs at once | `:1087-1094` |

**While the screens run** the old level is still in memory but nothing in it ticks (§2.1). Event handlers
still get `UiTick`, `PostUiTick` and input (link: `15_EVENTS` §4.2).

**When the last job ends:** `ScreenJobTick` returns true, a `DEM_ENDSCREENJOB` net command is written
(`g_game.cpp:1458-1462`), and its handler calls the completion on every machine (`d_net.cpp:2771-2773`;
`screenjob.cpp:186-191`). For a normal transition that is `WorldDone`, which sets `ga_worlddone`
(`g_level.cpp:1142-1146`, `:1549-1560`).

**Next tic, `G_DoWorldDone`** (`g_level.cpp:1573-1586`):

| # | Step | Line |
|---|---|---|
| 19 | `GS_LEVEL` | `:1575` |
| 20 | living pawns and their items moved to `STAT_TRAVELLING`, unlinked, lights dropped | `:1582`, `:1598-1634` |
| 21 | pending skill applied; `maptime = 0` | `:1385-1391`, `:1448` |
| 22 | the new map is set up; placeholder pawns spawn at the starts | `:1455` |
| 23 | hub snapshot restored if there is one | `:1479` |
| 24 | `FinishTravel`: each travelling pawn takes the placeholder's position (and angles unless `KEEPFACING`), is re-linked, set to its spawn state; each item gets `Travelled()`; then the pawn gets `Travelled()` | `:1480`, `:1648-1776` |
| 25 | `PlayerEntered`, ACS `RETURN` / `REOPEN` on hub re-entry, `WorldLoaded` | `:1494-1527` (link: `15_EVENTS` §4.4) |
| 26 | an autosave thinker is queued | `:1531-1535` |

The first `P_Ticker` of the new map runs in the same `G_Ticker` call, before any frame is drawn. On that
tic the VR pose fields on the pawn (the pawn object travelled) hold old-map values: with no screen in
between, the completion and the load run in one `G_Ticker` (`g_level.cpp:1087-1093`) and the fields hold
the last in-level frame's tracked pose; after a tally or cutscene they hold the body-centred fallback the
2D frames wrote, in old-map coordinates (§1 fact 9). The map-entry autosave can add a fallback tic with
`OverrideAttackPosDir` false (link: `27_VR_LAYER` §4.4). Mod code that differences hand positions should
reset its "previous" sample in `Travelled()`.

### 5.3 Carrying state across maps

- **On an inventory item.** Fields of an item the player holds survive, because the item object itself
  travels (`g_level.cpp:1621-1630`). Use `Travelled()` to re-establish anything tied to the old map
  (pointers to map actors are dangling in intent: those actors are gone).
- **On the pawn.** The same, for a custom `PlayerPawn` class.
- **In a `StaticEventHandler`.** It lives for the whole session (link: `15_EVENTS` §3.2).
- **Not on the map's `EventHandler`** and not on any other actor or thinker: they are destroyed with the
  map, or frozen into its hub snapshot.
- Travel only happens for living players (`g_level.cpp:1611-1612`). A player who exits dead gets a new
  pawn with default inventory on the next map (`g_level.cpp:1428-1429`).

```
class RSCarry : Inventory
{
    int rsScore;                       // survives the trip: the object travels
    Actor rsLastSeen;                  // an actor of the old map: clear it
    Default { +INVENTORY.UNDROPPABLE; Inventory.InterHubAmount 1; }
    override void PreTravelled() { rsLastSeen = null; }
    override void Travelled()    { /* new map: re-acquire anything map-bound here */ }
}
```

### 5.4 What is taken away, and how to steer it

`PlayerPawn.PlayerFinishLevel` (`player.zs:2284-2408`), in order:

| Step | Rule | Line |
|---|---|---|
| morph undone | always | `:2302-2305` |
| powerups | destroyed, except: `+INVENTORY.PERSISTENTPOWER` always stays (outside deathmatch), and `+INVENTORY.HUBPOWER` stays when moving inside a hub | `:2309-2322` |
| powered-up weapons | swapped back if the unpowered sister is pending, for both hands | `:2323-2336` |
| screen effects | render style restored, `extralight`, colormap, damage and bonus flashes cleared | `:2337-2345` |
| items with `InterHubAmount < 1` | removed whenever the move is **not** inside one hub. This is how keys and flight are lost. `+INVENTORY.INTERHUBSTRIP` sets the amount to 0 | `:2347-2360` |
| inventory-bar items over their `InterHubAmount` | cut down to it, only when no hub is involved and the map lacks `keepfullinventory`. With `resetitems` the cut items are removed entirely unless undroppable or unclearable | `:2362-2385` |
| health | to `SpawnHealth()` if `CHANGELEVEL_RESETHEALTH` and alive | `:2387-2391` |
| whole inventory | cleared and defaults re-given if `CHANGELEVEL_RESETINVENTORY` and alive | `:2393-2398` |
| `PreTravelled` | pawn, then every item | `:2400-2407` |

So the levers are: item flags and `InterHubAmount` on your own classes; MAPINFO `keepfullinventory`,
`resetitems`, `resetinventory`, `resethealth` (§2.11); the `ChangeLevel` flags (§2.7). The function is
not virtual, so a mod cannot replace the rules, only feed them. To keep an item the rules would take,
give it `Inventory.InterHubAmount` equal to its `MaxAmount` and leave `INVBAR` off.

"Pistol start" exists as the player's `sv_pistolstart` (`g_level.cpp:787-795`); a mod gets the same
result per map with `resetinventory` and `resethealth`.

### 5.5 Player start selection

`position` is passed into the map setup (`g_level.cpp:1455`) and selects the set of player starts whose
argument matches (link: `20_MAPS_LEVELS` §18). `-1` means "the same as last time" (`g_level.cpp:1393-1396`).
`PickPlayerStart` (`g_game.cpp:1784-1816`) returns the player's own start, or a random unblocked one when
the map has `randomplayerstarts`, the caller passes `PPS_FORCERANDOM`, or that player has no start
(`:1791-1814`). A travelling player with no start at all is an error that aborts the load
(`g_level.cpp:1536-1539`). Script can ask for the same answer with `Level.PickPlayerStart(pnum, flags)`
(§2.3).

### 5.6 The tally numbers

`Level.total_monsters`, `killed_monsters`, `total_items`, `found_items`, `total_secrets`, `found_secrets`
are plain writable fields (§2.3) and are copied into the tally record at exit
(`g_level.cpp:1222-1225`). A mod that spawns its own monsters or scores can adjust them before the exit.
Per-player counts come from `PlayerInfo.killcount`, `itemcount`, `secretcount` (`player.zs:3083-3085`;
`g_level.cpp:1232-1236`).

---

## 6. Hubs and clusters

A cluster with the `hub` key (`g_mapinfo.cpp:890`) changes four things:

1. Moving between two of its maps is `FINISH_SameHub` (`g_level.cpp:1251-1266`): the map is snapshotted
   and restored on return (`g_level.cpp:1282-1287`, `:1479`), keys and `HUBPOWER` powerups are kept
   (§5.4), and `Level.time` keeps counting (`g_level.cpp:1296-1306` only resets it in the other branch).
2. The tally is skipped inside the hub unless the cluster has `allowintermission`
   (`g_level.cpp:705-710`), and the transition shows a small icon with wipes off
   (`g_level.cpp:817-822`).
3. The reset flags from MAPINFO are not applied inside it (`g_level.cpp:785`).
4. On leaving the hub for another, ACS world variables are cleared (`g_level.cpp:1300-1303`), and the hub's
   combined statistics are gathered for the tally (`g_level.cpp:1269`).

Cluster `entertext` and `exittext` become a text screen when the cluster number changes
(`g_level.cpp:1014-1041`): the next cluster's enter text wins, else this cluster's exit text. A map-level
`exittext` wins over both (`g_level.cpp:991-1012`).

What a snapshot contains and how it differs from a save is `23_SAVEGAMES` §7.1. For script the rule is:
on a hub map, `WorldLoaded` and `PlayerEntered` carry a re-entry flag (link: `15_EVENTS` §5.1, §5.9), and
everything on the map, including your per-map handler's fields, comes back as it was left.

---

## 7. Death and restart

`PlayerPawn.DeathThink` runs each tic for a dead player. When the player presses use (or the server
forces respawn) it sets `playerstate` to `PST_REBORN` if respawning is allowed and `PST_ENTER` if not
(`player.zs:811-822`). "Allowed" means multiplayer, MAPINFO `allowrespawn`, `sv_singleplayerrespawn`, or
the skill's `playerrespawn` (`player.zs:817`). The top of the next tic calls `DoReborn`
(`g_game.cpp:1257-1260`), which branches on the same four conditions (`g_game.cpp:1882-1883`):

| Case | What happens | Line |
|---|---|---|
| Respawn not allowed, a save exists for this session, `cl_restartondeath` off | **the last save is reloaded** (`ga_autoloadgame`) | `g_game.cpp:1885-1889` |
| Respawn not allowed, otherwise | **the map restarts through `G_InitNew`**: a full new-game reset on the current map (§4.4). Hub progress, inventory, `totaltime` and ACS globals are gone | `g_game.cpp:1890-1896` |
| Respawn allowed | handlers may veto with `PlayerRespawning` (the player stays dead); else the corpse is queued and a new pawn spawns at the player's start, or a random one if blocked | `g_game.cpp:1898-1955` |

In the respawn case the new pawn goes through `PlayerReborn` (`g_game.cpp:1500-1578`): the `PlayerInfo` is
rebuilt keeping frags, kill/item/secret counts, class, userinfo, log text and the bot pointer; default
inventory is given; then `FilterCoopRespawnInventory` moves what the dmflags allow from the corpse
(`p_mobj.cpp:5792-5800`), and `OnRespawn` and `PlayerRespawned` fire (`p_mobj.cpp:5807-5814`,
`:5862`).

**The restart case gives no hook to per-map handlers** beyond `OnUnregister`; static handlers get
`WorldUnloaded` with an empty next map and then `NewGame` (link: `15_EVENTS` §4.4).

**Death sequence.** If the map has `deathsequence` (or script wrote `Level.deathsequence`), then in single
player the death code calls `Level.StartIntermission(level.deathsequence, FSTATE_EndingGame)`
(`player.zs:900-903`). By code reading that plays the intermission and then returns to the level with the
player still dead: a named intermission is always started with `ending` false (`intermission.cpp:1115`),
so its last page does not block (`intermission.cpp:936-940`), and every `StartIntermission` shares one
completion that sets `GS_LEVEL` (`g_game.cpp:3264-3276`). The `state` argument only decides the wipe
(`intermission.cpp:1077`). Strife's `Inter_Strife_Lose` is the stock user
(`wadsrc/static/mapinfo/strife.txt:453`).

**Minimal example: respawn in single player on one map (MAPINFO):**

```
map RSMAP01 "Arena"
{
    allowrespawn
    next = "RSMAP02"
}
```

---

## 8. Ending the game

A game ends when the next map name is an end sequence. `ChangeLevel` with an empty name uses the map's
own `next` if that is already an end sequence, else `gameinfo` `defaultendsequence`
(`g_level.cpp:732-744`). MAPINFO `next = endgame { ... }`, `next = EndGameC`, `next = endsequence,
"RSEnding"` and the other keywords in §2.12 all store an encoded name (`g_mapinfo.cpp:991-995`).

At completion (`CreateIntermission`, `g_level.cpp:936-1043`): a map `exittext` or the cluster's exit text
is shown first, as a text screen that links to the end sequence (`g_level.cpp:965-988`;
`intermission_parse.cpp:943-950`); with no text the sequence starts directly
(`intermission_parse.cpp:952-959`). Strife picks its good or sad ending by quest items
(`g_level.cpp:952-963`). `changemap` suppresses all of it (`g_level.cpp:942-943`). After the last page the completion calls `D_StartTitle`
(`g_level.cpp:1142-1146`).

**An end sequence blocks on its last page.** `NextPage` returns true at the end of an ending sequence
(`intermission.cpp:936-940`), so the final page stays until the player opens the menu. That is the classic
"THE END" behaviour. To return to the title automatically, end the block with `GotoTitle` (§2.12).

`endgame { }` builds one of four shapes (`intermission_parse.cpp:730-787`): `pic` a still page; `hscroll`
the bunny scroller, with an optional link to `TheEnd`; `vscroll` the Heretic demon scroll; `cast` a
one-tic page linking to `Doom2Cast`.

**Minimal example (MAPINFO):**

```
intermission RSEnding
{
    Fader      { Background = "RSEND1"  FadeType = FadeIn  Time = 2 }
    TextScreen { Background = "RSEND1"  Music = "RSFINAL"  Text = "$RS_ENDTEXT"  TextSpeed = 2  Time = 4 }
    Image      { Background = "RSCRED"  Time = 10 }
    GotoTitle  { }
}

map RSMAP09 "The Core"
{
    next = endsequence, "RSEnding"
}
```

(Keys: `Fader`, `FadeType`, `TextScreen`, `Text`, `textspeed`, `Time`, `Background`, `Music`, `Image`,
`GotoTitle`, `endsequence`, all in §2.12.)

---

## 9. The tally (stat / intermission) screen

### 9.1 How it is chosen and run

`WI_Start` (`src/wi_stuff.cpp:1166-1214`) picks a class name from `gameinfo`: `statscreen_dm` in
deathmatch, `statscreen_coop` in multiplayer, else `statscreen_single` (`:1168`). If the class is missing
or not a `StatusScreen`, it prints a message and falls back to the stock classes (`:1171-1181`). It
creates the object and calls the virtual `Start(wbstartstruct)` (`:1183-1191`). For exactly
`DoomStatusScreen` and `RavenStatusScreen`, and only when the player's `wi_cleantextscale` is off, it then
forces a 320x200 canvas (`:1193-1211`); **a subclass keeps whatever `Start` set up**, which by default is
the full screen with clean scaling (`statscreen.zs:959-963`).

The object is then the first job in the transition's runner (`intermission.zs:52-55`). It is a normal
`ScreenJob`: `OnTick` once per tic, `Draw` once per frame, `OnEvent` for input (§2.10).

Whether it appears at all is `ShouldDoIntermission` (`g_level.cpp:695-713`): always in deathmatch or with
`sv_alwaystally 2`; never when the map has `nointermission` (or the exit passed
`CHANGELEVEL_NOINTERMISSION`) and `sv_alwaystally` is 0; never inside a hub without `allowintermission`.

### 9.2 A custom tally class: EXISTS, cost S

```
// ZScript
class RSStatScreen : DoomStatusScreen
{
    override void drawStats()
    {
        Super.drawStats();
        // wbs is the WBStartStruct; Plrs[me] is this player's WBPlayerStruct.
        DrawText(content.mFont, Font.CR_GOLD, 40, 170,
                 String.Format("Kills %d / %d", Plrs[me].skills, wbs.maxkills));
    }

    override void StartMusic()
    {
        S_ChangeMusic("RSTALLY");      // replace the intermission music
    }
}
```

```
// MAPINFO
gameinfo
{
    statscreen_single = "RSStatScreen"
}
```

(APIs: `DoomStatusScreen` `statscreen_sp.zs:2`; `drawStats` `statscreen.zs:968`; `DrawText` helper
`statscreen.zs:187`; fields `content` `:111`, `wbs` `:87`, `Plrs` `:88`, `me` `:84`; `StartMusic`
`:827`; `S_ChangeMusic` `doombase.zs:139`; key `statscreen_single` `gi.cpp:460`.)

Gotchas:

- **Class scope.** `StatusScreen` is a `ScreenJob`, which is `UI` (`screenjob.zs:2`). It cannot write
  play data. It can read `Level` and `players[]`.
- **One class per game mode, global.** There is no per-map tally class. Branch on `wbs.current` inside
  your class.
- **Any key-down skips a stage**, including stick-direction keys (§15.4).
- `End()`, or setting `jobstate = finished`, leaves the screen (`statscreen.zs:624-627`, `:870-874`).
  `Level.WorldDone()` does nothing here (§2.3).
- Fonts and colours for the stock headers come from the five `statscreen_*font` keys (§2.11) and reach the
  class through `gameinfo.mStatscreen*Font` (`statscreen.zs:934-938`).
- A mod that only wants to add a line can also leave the class alone and put a second job after it: see
  §10.4.

### 9.3 Backgrounds

`InterBackground.LoadBackground` (`wi_stuff.cpp:374-934`) resolves, for the leaving map and then for the
entering map:

1. `exitanim` / `enteranim`: a JSON lump of type `interlevel` (`:516-752`). It needs `data.music` and
   `data.backgroundimage`, then `layers[]` of `anims[]` of `frames[]`, each with optional `conditions[]`
   (`:536-733`). Missing pieces are errors that fall back to the next rule with a console message
   (`:741-751`). This is the ID24 format; it also brings its own music, which stops the stock
   `intermusic` (`statscreen.zs:827-831`).
2. `exitpic` / `enterpic`: a texture name (`wi_stuff.cpp:754-757`), or `$<lump>` for an `in_` script
   (`wi_stuff.cpp:758-927`; commands in §2.13).
3. Defaults per game (`wi_stuff.cpp:427-501`): `$IN_EPI1` to `$IN_EPI3` for Doom episodes 1-3, `INTERPIC`, Heretic's
   `$IN_HTC1` to `3` and a tiled flat, a tiled border flat for Strife.

A background smaller than 128x128 is tiled (`wi_stuff.cpp:929-932`).

**Minimal example (`in_` script lump `RSINTER`, used as `exitpic = "$RSINTER"`):**

```
Background RSMAP
Splat RSSPLAT
Pointer RSHERE1 RSHERE2
Spots
{
    RSMAP01 80 120
    RSMAP02 160 90
}
IfVisited RSMAP02 Pic 150 80 RSFLAG
Animation 200 40 11 { RSFIRE1 RSFIRE2 RSFIRE3 }
```

### 9.4 Skipping it

| Want | Use | Line |
|---|---|---|
| never after this map | MAPINFO `nointermission` | `g_mapinfo.cpp:1767` |
| not for this exit | `Level.ChangeLevel(map, pos, CHANGELEVEL_NOINTERMISSION)` | `g_level.cpp:772-775` |
| not inside a hub | default for a `hub` cluster | `g_level.cpp:705-710` |
| the player overrides | `sv_alwaystally` | `g_level.cpp:699-703` |

**Side effect:** when the tally is skipped, the next map's `intro` cutscene is skipped too, because the
next map is only passed to `RunIntermission` when the tally plays (`g_level.cpp:1141`). The leaving map's
`outro` and any text screen still play, and so can the leaving cluster's `outro` even on a move inside
that cluster (§10.3).

---

## 10. Screen jobs and cutscenes

### 10.1 The model

A **runner** holds a list of **jobs** and plays them in order. Per tic the engine calls the runner's
`OnTick` (`screenjob.cpp:239-255`), per frame `RunFrame` (`screenjob.cpp:263-279`), per input event
`OnEvent` (`screenjob.cpp:200-231`). When `OnTick` returns true (past the last job) the sequence ends and
its completion callback runs (§5.2). A job ends itself by setting `jobstate` to `finished` or `skipped`;
with the `fadeout` flag the runner fades for `fadetime` ms first (`screenjob.zs:530-543`, `:445-455`).

The engine starts a runner in five places:

| Where | What goes in | Line |
|---|---|---|
| map transition | map or cluster `outro`, tally, text or end sequence, map or cluster `intro` | `g_level.cpp:1051-1095` |
| episode start | the episode's `intro` | `g_level.cpp:286-304` |
| engine start | `gameinfo` `intro`, in `GS_INTRO` (menu blocked) | `d_main.cpp:3696-3698` |
| `Level.StartSlideshow` / `StartIntermission` | one intermission | `g_game.cpp:3264-3276` |
| `testcutscene` | a build function | `screenjob.cpp:386-404` |

### 10.2 A scripted cutscene: EXISTS, cost S-M

A MAPINFO `function = Class.Func` names a **static** function with **no return value**
(`screenjob.cpp:96-101`). For `gameinfo` it must take exactly one `ScreenJobRunner`
(`screenjob.cpp:111-118`). For map, cluster and episode blocks it may take one argument, or two
(`g_level.cpp:224-233`); the second receives the map's level-info pointer (null for an episode intro,
`g_level.cpp:291`; see "Not settled" for its declared type). A wrong signature is a fatal `I_Error` at the moment the cutscene would start, not at
load.

```
// ZScript
class RSCutscenes ui
{
    static void BuildBriefing(ScreenJobRunner runner)
    {
        runner.Append(ImageScreen.CreateNamed("RSBRIEF1", ScreenJob.fadein | ScreenJob.fadeout, 6000));
        runner.Append(new("RSCard").Setup("Sector 7. No survivors expected."));
    }
}

class RSCard : SkippableScreenJob
{
    String rsText;
    RSCard Setup(String t) { Init(ScreenJob.fadein | ScreenJob.fadeout); rsText = t; return self; }

    override void OnTick()
    {
        if (ticks > 8 * GameTicRate) jobstate = finished;      // 8 seconds
    }

    override void Draw(double smoothratio)
    {
        Screen.DrawText(bigfont, Font.CR_WHITE, 20, 90, rsText, DTA_320x200, true);
    }
}
```

```
// MAPINFO
map RSMAP01 "Landing"
{
    outro { function = RSCutscenes.BuildBriefing }
}
```

(APIs: `ScreenJobRunner.Append` `screenjob.zs:362`; `ImageScreen.CreateNamed` `:174`; `ScreenJob` flags
`:22-34`; `SkippableScreenJob.Init` `:80`; `ticks`, `jobstate` `:8-9`; `OnTick`, `Draw` `:50-51`;
`GameTicRate` `base.zs:232`; `Screen.DrawText` `base.zs:564`; `bigfont` `base.zs:208`; `DTA_320x200` `base.zs:404`; `function` key
`g_mapinfo.cpp:804`; `outro` `g_mapinfo.cpp:1730`. Not compiled.)

Gotchas:

- **Write the function name with spaces around `=`.** The parser reads the name with C-mode scanning off
  (`g_mapinfo.cpp:804`), so it takes everything up to the next white space.
- **The class or the function must be `ui`.** The runner and all jobs are `UI` objects
  (`screenjob.zs:2`, `:316`). The stock builder class is declared `ui` (`intermission.zs:42`).
- **An empty runner cancels the sequence.** If your function appends nothing, `Validate` fails
  (`screenjob.zs:367-370`) and the engine goes on as if there were no cutscene (`g_level.cpp:1087-1093`).
- **Jobs see `ticks`, not `Level.time`.** The level does not tick during a job.
- **The menu does not pause a job.** The runner only checks the global `paused`
  (`screenjob.zs:465`, `:478`), which is the pause command's flag and is only set in `GS_LEVEL`
  (`d_net.cpp:2493-2507`). `G_Ticker` runs `ScreenJobTick` whether or not a menu is open
  (`g_game.cpp:1456-1463`). A timed job keeps running under the Quest menu (by code reading; confirm on
  device).
- **A job has no play access.** To change the game from a cutscene (grant an item, set a flag), send a
  network event from `OnTick` or `OnDestroy` and handle it in an event handler (link: `22_NETPLAY_SYNC`
  §6.1). During `GS_CUTSCENE` net commands still run (`g_game.cpp:1372-1382`), so a `StaticEventHandler`
  receives it at once; the old level's per-map handler is still registered until the new map loads.

### 10.3 When each cutscene slot does and does not play

| Slot | Plays | Does not play |
|---|---|---|
| map `outro` | every completed exit from that map, including to an end sequence (`g_level.cpp:1063-1069`) | `map`, `nextmap`, `idclev`, death restart, loading a save (none of them calls `G_DoCompleted`) |
| cluster `outro` | only as a fallback when the map has no `outro` **and** the next map is in another cluster, the game ends, or the tally is skipped (`g_level.cpp:1057-1061`, `:1065-1068`; note below) | moves inside one cluster **with** a tally |
| map `intro` | arriving by a completed exit **with** a tally (`g_level.cpp:1141`, `:1079-1085`) | new game, warp, any transition without a tally (which includes travel inside a hub, §9.4) |
| cluster `intro` | fallback for the above when the cluster changes | same |
| episode `intro` | starting that episode from the menu (`g_level.cpp:286`) | `map` command, autostart |
| `gameinfo` `intro` | engine start without autostart (`d_main.cpp:3689-3698`) | netgames, `cl_nointros`, `-nointro` |

Note on the cluster `outro` at game end: `RunIntermission` gets a null `toMap` when the next "map" is an
end sequence (`g_level.cpp:1141`), so `tocluster` stays null, differs from `fromcluster`, and the cluster
`outro` fallback is eligible (`g_level.cpp:1057-1068`). The same happens whenever the tally is skipped
(`nointermission`, `CHANGELEVEL_NOINTERMISSION`, or travel inside a hub without `allowintermission`),
because `toMap` is then null too (`g_level.cpp:1141`): a cluster with an `outro` plays it on every such
exit from a map without its own `outro`, including hub moves. Give those maps `outro { delete }` to stop
it.

`delete` in a map's block means "play nothing and do not fall back to the cluster"
(`g_mapinfo.cpp:809`; `g_level.cpp:243-244`).

### 10.4 Adding to every transition: BUILDABLE, cost S

Every transition calls `DoomCutscenes.BuildMapTransition` by name (`g_level.cpp:1071-1077`). A mod cannot
replace that class without replacing the engine's script file. What a mod can do:

- put its own job in the leaving map's `outro` (before the tally) or the entering map's `intro` (after);
- or take over the tally class (§9.2) and draw more;
- or, from a `StatusScreen` subclass, stay in the screen longer before calling `End()`.

There is no hook that receives the runner for transitions the mod did not define a block for. A
"universal" mod that wants a screen after every map of an unknown map set has only the tally-class route,
and that route replaces any other mod's tally class (last `gameinfo` wins).

### 10.5 A cutscene in the middle of a level: HACK, cost S-M

No native starts a script-built runner from play code (search: `grep -rn "StartCutscene" src` finds the
C++ callers in §10.1 only; there is no `DEFINE_ACTION_FUNCTION` for it). The side door is an
`intermission` block:

```
// MAPINFO
intermission RSMidScene
{
    Image      { Background = "RSCOMM1"  Sound = "rs/radio"  Subtitle = "$RS_SUB1"  Time = 5 }
    Cutscene   { video = "movies/rsdrop.ivf"  sound = "rs/dropmix" }
    TextScreen { Background = "RSCOMM2"  Text = "$RS_ORDERS"  Time = -70 }
}
```

```
// ZScript, play scope
Level.StartIntermission('RSMidScene', FSTATE_InLevel);
```

`G_StartSlideshow` (`g_game.cpp:3264-3276`) creates the controller, which stops all sounds and sets
`GS_FINALE` at once (`intermission.cpp:1073-1076`), then queues it as the only job. When it ends, the
completion restores the map's music, sets `GS_LEVEL`, and resumes any conversation that was open
(`g_game.cpp:3268-3275`). The level is not unloaded; it simply does not tick meanwhile.
`Level.StartSlideshow()` with no argument plays the map's MAPINFO `slideshow` (`g_game.cpp:3266`); ACS
has the same call (`p_acs.cpp:6752-6754`).

Costs of the side door:

- Only what an intermission block can express: pages, text, casts, scrollers, **videos**. The `cutscene`
  action refuses `function` (§2.11), so no script-built jobs.
- The call happens in the middle of a tic. The rest of that tic's thinkers still run with
  `gamestate == GS_FINALE`.
- All playing sounds are cut (`intermission.cpp:1074`).
- If the name does not exist or is empty, nothing plays and the completion still runs, which sends
  `ga_resumeconversation` (`g_game.cpp:3267-3275`; `intermission.cpp:1100-1104`; `g_level.cpp:1087-1093`).
- In a netgame the call must come from play code on every machine (it is a level function); the end is
  synchronised by the net command in §5.2.

A fully scripted mid-level scene with the world visible is an in-level job instead: freeze what must
freeze (`10_TIME` §4.2), move a camera, draw text from `RenderOverlay` (`15_EVENTS` §5.10). That keeps
the 3D view in the headset, which no screen job can (§15).

---

## 11. `intermission` blocks at run time

Every action list becomes a `DIntermissionController` that shows one page at a time
(`intermission.cpp:931-983`). Rules that matter when writing one:

- **Advance.** A page ends when its `Time` runs out, or on a key-down if the page class allows it
  (`intermission.cpp:219-232`, `:1015-1021`). `Time = 0` waits for a key for ever. Key-downs in the first
  two tics of a page are ignored (`:1015`).
- **Text screens** finish typing on the first key and advance on the second (`:451-462`). Their `Time`
  starts counting after the text is complete (`:447-448`). Text is not word-wrapped; lines that run off
  the right edge are cut (`:474-475`, `:541-542`).
- **Cast pages** play the actor's `See` states, switch to `Missile` or `Melee` after 12 frames, and on a
  key play `Death` and then advance (`:601-631`, `:652-718`).
- **Scrollers** jump to the end on a key unless the player set `nointerscrollabort` (`:799-808`).
- **Faders** need a non-tiled background, else they end at once (`:368-372`).
- **Music.** The first page starts its music (or `gameinfo` `finaleMusic` if it names none) when the
  job starts; later pages change it when they open (`:153-156`, `:204-217`).
- **Backgrounds persist.** A page with no `Background` shows the previous page's (`:943-947`, `:964`).
- **Menu keys.** A key bound to `menu_main` or `pause` opens the main menu from any page (`:1004-1011`).
- **`link`** chains to another named intermission after the last action (`:970-981`); `GotoTitle` stops
  (`:956-959`).
- **Overlay conditions** work only as a player class name, in single player; `Multiplayer` never draws
  (`:234-245`; §2.12).

---

## 12. Movies

**What the code can open** (`OpenMovie`, `src/common/cutscenes/movieplayer.cpp:841-926`), by file
signature, not extension:

| Signature | Format | Audio | Line |
|---|---|---|---|
| `LPF ` | Build-engine ANM | sounds listed per frame by the caller | `:873-883` |
| `SMK2` | Smacker | in the file | `:884-895` |
| `Interplay MVE File` | Interplay MVE | in the file | `:896-905` |
| `DKIF...VP80` / `VP90` | IVF container with VP8 or VP9 | **none in the file**: the player looks for a lump with the same name and extension `OGG`, `FLAC`, `MP3`, `OPUS` or `WAV` and plays it through ZMusic | `:906-918`, `:496-512`; codec choice `:390-398` |
| anything else | "Unknown video format" | | `:920-924` |

There is no MP4, WebM, Ogg Theora or MKV reader in this file.

**Is it in the Quest build?** The source list compiles `movieplayer.cpp`, `playmve.cpp`, `screenjob.cpp`
and the Smacker decoder (`mobile/Android_src.mk:431-433`, `:452-456`), adds the libvpx include path
(`:97`) and links a static library `vpx_player` (`:634`). The wrapper defines that module as a
**prebuilt** `libvpx.a` per ABI (`QuestZDoom:Projects/Android/jni/SupportLibs/libvpx/Android.mk:5-8`);
that `Android.mk` is the folder's only build file, so the wrapper has no source build of libvpx, and the
top makefile includes it (`QuestZDoom:Projects/Android/jni/Android.mk:10`). The binary is not in the checkout, so which decoders it contains (VP8, VP9 or both) is not settled here.
The engine references both (`movieplayer.cpp:393`, `:395`), so a build without one would fail to link;
that makes "both present" likely, by inference only.

**Script API.** `MoviePlayerJob.Create(filename, flags, frametime)` and its two siblings (§2.9) return a
job, or null if the file cannot be opened (`screenjob.zs:244-249`); `runner.Append(null)` is harmless
(`screenjob.zs:362-365`). From MAPINFO, `video = "<file>"` does the same through `AddGenericVideo`
(`screenjob.zs:557-562`). `MoviePlayer.GetTexture()` gives the current frame as a texture
(`screenjob.zs:214`), which the stock job draws scaled to fit 4:3 (`:263-277`). A subclass can override
`DrawFrame` (`:263`) to draw it elsewhere on the 2D screen.

```
class RSCutscenes2 ui
{
    static void BuildDrop(ScreenJobRunner runner)
    {
        // rsdrop.ivf with a same-named rsdrop.ogg beside it
        runner.Append(MoviePlayerJob.Create("movies/rsdrop.ivf", 0));
    }
}
```

Gotchas:

- Movies are skippable by any non-excluded key (§15.4) and turn wipes off (`screenjob.zs:234`).
- The stock job stops the music when it starts unless `NOMUSICCUTOFF` is set (`screenjob.zs:238-241`).
- The player is driven by `ticks` (`screenjob.zs:291`), so frames advance at the 35 Hz tic clock
  interpolated per drawn frame.
- **Playing a movie on a world surface is a WALL by this route**: `MoviePlayer` is only usable while a
  job owns it, and jobs do not run in `GS_LEVEL`. (Whether a `MoviePlayer` created outside a job and
  pumped from `RenderOverlay` works was not traced; see "Not settled".)
- Cost on Quest: software VP8/VP9 decode on one core plus a texture upload per frame. Not measured.

---

## 13. Conversations and popups as flow steps

Dialogue data and keys are in `20_MAPS_LEVELS` §20. The flow:

1. A conversation starts from using an NPC, special 18 `StartConversation(tid, facetalker)`
   (`p_lnspec.cpp:3389`), or `Actor.StartConversation(player, faceTalker, saveAngle)`
   (`wadsrc/static/zscript/actors/actor.zs:714`); `HasConversation()` tests first (`actor.zs:712`).
2. `P_StartConversation` (`src/p_conversation.cpp:322-437`) stops the player, records the pair on the
   `PlayerInfo` (`ConversationNPC`, `player.zs:3129`), skips ahead through item-check pages
   (`p_conversation.cpp:377-397`), plays the page's voice from the NPC (`p_conversation.cpp:400`),
   and, for the console player only, opens a menu of class `MenuClassName` from the page, else
   `gameinfo` `defaultconversationmenuclass`, else `ConversationMenu` (`p_conversation.cpp:403-435`).
3. The menu is opened with `menuactive = MENU_OnNoPause` (`p_conversation.cpp:435`): **the game keeps running.** One tic
   later the menu's ticker turns that into a normal pausing menu, unless the game is multiplayer or the
   map has `unfreezesingleplayerconversations` (`wadsrc/static/zscript/ui/menu/conversationmenu.zs:586-593`).
4. A reply is sent as a net command (`conversationmenu.zs:101`; `p_conversation.cpp:273-296`) and handled
   on every machine: items given and taken, the reply's line special run, log text set, next page opened
   (`p_conversation.cpp:471-660`).
5. A reply that gives a `SlideshowStarter` item starts the map's `slideshow` intermission
   (`p_conversation.cpp:554-555`), and the conversation resumes afterwards (`g_game.cpp:3273`;
   `p_conversation.cpp:447-461`).
6. Any level exit closes the conversation (`g_level.cpp:1118-1119`).

**Script hooks:** a custom menu class derived from `ConversationMenu` with virtuals `Init`
(`conversationmenu.zs:112`), `FormatReplies` (`:176`), `FormatSpeakerMessage` (`:251`), `DrawBackdrop`
(`:413`), `DrawSpeakerText` (`:430`), `DrawReplies` (`:481`), `DrawGold` (`:544`); the reply's `special`
with five arguments (keys in `20_MAPS_LEVELS` §20), which may call ACS and through it ZScript; and
`Level.no_dlg_freeze` (`doombase.zs:472`). There is no event-handler hook for "conversation started" or
"reply chosen" (search: `grep -n "Conversation" wadsrc/static/zscript/events.zs`, no hits).

In the headset the conversation is a menu, so it is on the flat quad (§15).

---

## 14. Wipes and screen transitions

`D_Display` compares `gamestate` with `wipegamestate` each frame. On a change it captures the old frame
and runs a wipe of type `wipetype` (the player's cvar, `d_main.cpp:283`) or a forced type
(`d_main.cpp:1017-1056`, `:1204-1215`). Requests come from: `ScreenJob` transition flags through
`ScreenJobRunner.setTransition` (`screenjob.zs:404-407`; `d_main.cpp:3142-3145`), the intermission
`Wiper` action (`intermission.cpp:952-955`), and the tally job when a text screen follows it
(`intermission.zs:23`). Wipes are suppressed while `NoWipe` counts down (autostart, hub travel:
`d_main.cpp:3675`; `g_level.cpp:820`) and for jobs with `nowipe` (`screenjob.zs:372-376`;
`screenjob.cpp:366-378`).

**In VR none of this draws.** The capture is skipped unless `vr_mode == 0 || vid_rendermode != 4`
(`d_main.cpp:1020-1023`). The Quest build pins `vr_mode` at 15 (`hw_vrmodes.cpp:56-60`) and
`vid_rendermode` is 4: the Quest build defines `NO_SWRENDERER` (`mobile/Android_src.mk:15`), so the
live definition is the plain, unarchived `CVAR(Int, vid_rendermode, 4, 0)` (`d_main.cpp:261`). With no start screen the frame is presented
directly (`d_main.cpp:1204-1210`). So `Wiper`, `transition_melt/burn/crossfade` and `wipetype` are no-ops
in the headset: state changes cut.

What does work in VR is a fade drawn by the job itself: the runner's `fadein` / `fadeout` flags use
`Screen.SetScreenFade` (`screenjob.zs:427-436`, `:445-455`; `base.zs:577`), which is ordinary 2D drawing,
and the intermission `Fader` action draws a colour overlay (`intermission.cpp:374-389`). (By code reading:
both go through the 2D drawer that feeds the quad; confirm on device.)

---

## 15. How each of these looks on Quest

### 15.1 The rule

Once per rendered frame `OpenXRDeviceMode::SetUp` decides the presentation
(`hw_openxrdevice.cpp:521-549`):

```
gamestate == GS_LEVEL  and  menuactive == MENU_Off   ->  stereo world, HUD on its in-world quad
anything else                                        ->  the flat screen layer
```

The call reaches the wrapper as `QzDoom_setUseScreenLayer` (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:83-86`),
and `VR_UseScreenLayer()` returns that flag or the `cinemamode` toggle (`QzDoom_OpenXR.cpp:107-110`).
Those are its only two inputs. `gamestate` reaches the wrapper only through this engine-side test; the
wrapper also has `getGameState()` (`g_game.cpp:163-166`) declared (`VrInputDefault.cpp:37`), and uses
`getMenuState()` to gate movement (`VrInputDefault.cpp:121`; `src/common/menu/menu.cpp:465-468`).

For 2D-only states the 3D renderer never runs, so the frame flush calls `SetUp` itself
(`src/common/rendering/gl/gl_postprocess.cpp:125-126`; the GLES twin
`src/common/rendering/gles/gles_postprocess.cpp:121-122`). That is what keeps the controllers polled
during cutscenes: `SetUp` runs the wrapper's frame setup (`hw_openxrdevice.cpp:525`), which reads the
controllers (`TBXR_Common.cpp:1999`).

**The flat screen layer** (`TBXR_submitFrame`, `TBXR_Common.cpp:2088-2198`): when the flag is set the
frame is submitted as **one quad layer** in place of the stereo projection (`:2121`, `:2153-2179`).
It shows eye 0's image to both eyes (`:2160-2162`), is 4.0 m wide and 4.5 m high (`:2176`), sits at a
height of 1.0 m (`:2171`) and faces along `playerYaw` (`:2169-2174`), 4 m in front
(`QzDoom_OpenXR.cpp:112-115`). `playerYaw` is only updated while the screen layer is **off**
(`QzDoom_OpenXR.cpp:187-195`), so the quad stays where the player was looking when the state changed; it
follows head translation but not head rotation. It is a virtual cinema screen, not a head-locked HUD.

In the world state the 2D layer (status bar, HUD messages, `RenderOverlay`) is drawn on the in-world HUD
quad set up by `AdjustHud` (`gl_postprocess.cpp:138-141`; `hw_openxrdevice.cpp:325`); link
`20_MAPS_LEVELS` §19 for its cvars.

### 15.2 Screen by screen

| What | Game state | Where it shows | Hands | Citation |
|---|---|---|---|---|
| Startup console text | `GS_STARTUP`, `GS_FULLCONSOLE` | flat quad | not tracked | `hw_openxrdevice.cpp:541-549` |
| Title page, credit pages, Strife pages | `GS_DEMOSCREEN` | flat quad | not tracked | `d_main.cpp:1134-1136` |
| `TITLEMAP` | `GS_TITLELEVEL` | **flat quad**: the 3D scene is rendered for both eyes, then eye 0's image is shown on the quad | not tracked (`hw_openxrdevice.cpp:568`) | `d_main.cpp:1063`; `hw_openxrdevice.cpp:541-549` |
| Main menu, options, episode / skill / class menus | any, `menuactive` on | flat quad; over a level the frozen level view is behind the menu | not tracked | `hw_openxrdevice.cpp:541-549` |
| Demo playback from the title loop | `GS_LEVEL`, no menu | stereo world, driven by the demo | written from the live controllers into the demo's pawn (§18.2) | `hw_openxrdevice.cpp:551`, `:568-610` |
| Tally screen | `GS_CUTSCENE` | flat quad | not tracked | `g_game.cpp:1340-1343` |
| Text screens, end sequences, cast call, bunny scroller | `GS_CUTSCENE` | flat quad | not tracked | same |
| Scripted `ScreenJob`, movies | `GS_CUTSCENE` or `GS_INTRO` | flat quad | not tracked | same |
| Mid-level `StartIntermission` / slideshow | `GS_FINALE` then `GS_CUTSCENE` | flat quad, then back to the world | not tracked while it plays | `g_game.cpp:3264-3276` |
| Conversation | `GS_LEVEL`, menu on | flat quad with the level view behind the menu | not tracked | `p_conversation.cpp:409`, `:435` |
| HUD messages, `RenderOverlay` text, ACS `HudMessage` | `GS_LEVEL`, no menu | in-world HUD quad | live | `gl_postprocess.cpp:138-141` |
| Pause sign | `GS_LEVEL`, no menu | in-world HUD quad | live | `d_main.cpp:1153-1181` |
| Screen wipes | — | not drawn | — | §14 |

"Not tracked" means the controller poses are not copied in; while a player pawn is the camera, the base
`SetUp` still writes the body-centred fallback into the hand fields every frame and `HmdPosition` keeps
tracking (§1 fact 9; `hw_vrmodes.cpp:432-446`).

Consequences for design:

- **Nothing between maps can be "in the world".** A briefing room the player stands in has to be a real
  map (`GS_LEVEL`), with the briefing done by in-level means. A map with `nointermission` in a `hub`
  cluster, exited by script, gives a cut with no flat screen in between except the load itself.
- **The view snaps flat whenever any menu opens**, including the conversation menu. A dialogue system
  that must stay in VR has to be built in the world (actors, `RenderOverlay`, HUD quad) rather than with
  `StartConversation`.
- **`TITLEMAP` works but loses its point.** The scene renders twice (both eyes) and is shown once, flat.
- 2D drawn in a job uses the full virtual screen; the quad's aspect is 4.0 : 4.5, taller than wide
  (`TBXR_Common.cpp:2176`), while the render target is the eye buffer. Layouts made for 16:9 or 4:3 are
  letterboxed by the stock `FSMode_ScaleToFit43` drawing (`screenjob.zs:190`). How it looks is a device
  check ("Not settled").

### 15.3 Cinema mode

The `cinemamode` console command (`hw_openxrdevice.cpp:776-790`) forces the screen layer in every state
(`QzDoom_OpenXR.cpp:107-110`). A mod cannot rely on it being off. Link: `21_INPUT` §8.2.

### 15.4 Which controller inputs skip or advance

The keys each control emits are in `21_INPUT` §9.2. What each screen does with them:

| Screen | Advances or skips on | Does not react to | Citation |
|---|---|---|---|
| Tally | **any** key-down: triggers, A/B/X/Y, stick clicks, stick directions (they emit wheel and axis keys), grips, thumb-rest touches | — | `statscreen.zs:798-806` |
| `SkippableScreenJob` (images, movies, custom) | any key-down except: the volume keys, either Alt, a key bound to `screenshot`, and key codes strictly between `KEY_LASTJOYBUTTON` (0x187) and `KEY_PAD_LTHUMB_RIGHT` (0x1AC), which covers POV hats, the mouse-wheel keys and all `Axis` keys | stick directions; **the off-hand trigger with grip held, which emits `Alt`** (`21_INPUT` §9.2) | `screenjob.zs:85-93`; `base.zs:248-260`; `src/common/console/keydef.h:80-111` |
| Intermission pages (text, image, cast, scroller, fader) | any key-down after the page's second tic; a key bound to `menu_main` or `pause` opens the menu | — | `intermission.cpp:990-1024` |
| Plain `ScreenJob` | nothing unless the class handles `OnEvent` | everything | `screenjob.zs:49` |
| Title page | any key not bound to a short list opens the main menu | — | `g_game.cpp:1101-1127` |
| All of the above except `GS_INTRO` | the menu button (`Escape`) opens the main menu first | — | `d_event.cpp:91-99`; `menu.cpp:857-863`; `VrInputDefault.cpp:48-49` |

A **thumb resting on the controller** sends a key-down (`Joy5`-`Joy8`, `21_INPUT` §9.2). Those are below
`KEY_LASTJOYBUTTON` (`keydef.h:69-80`), so they count as skip keys. A player who lays a thumb down while
reading a text screen advances it. Custom jobs that matter should require a deliberate button: test
`evt.KeyScan` in `OnEvent` and ignore the rest.

The engine's common bind file also binds `joy7` to `pause` and `joy8` to `menu_main`
(`wadsrc/static/engine/commonbinds.txt:78-79`), and intermission pages open the main menu on a key with
either bind (`intermission.cpp:1004-1011`). Whether those two binds are live on a Quest install is the
open first-launch question in `21_INPUT` "Not settled".

### 15.5 What can leave a VR player stuck

| Risk | Why | Verdict |
|---|---|---|
| A custom `ScreenJob` that never sets `jobstate` and ignores input, in a map / cluster / episode slot | the job never ends | Recoverable: the menu button still opens the main menu in `GS_CUTSCENE` (`d_event.cpp:93-99`) |
| The same in the `gameinfo` `intro` slot | `GS_INTRO` skips the menu and console responders (`d_event.cpp:93`) | **Stuck.** Always derive startup jobs from `SkippableScreenJob` or give them a time limit |
| An intermission page with `Time = 0` | waits for a key | Fine: any button advances |
| The last page of an end sequence | blocks by design (§8) | Fine: menu button; or end with `GotoTitle` |
| A script error (VM abort) | drops to the full-screen console (`d_main.cpp:1338-1343`, `:1227-1247`) | Recoverable by code reading: controller keys are not GUI events, so the console ignores them (`c_console.cpp:1153-1161`) and `Escape` opens the main menu (`menu.cpp:857-863`). Confirm on device |
| Text entry (save description, player name) | needs characters | Fine: the text-entry menu switches to an on-screen character grid on controller input (`wadsrc/static/zscript/engine/ui/menu/textentermenu.zs:233-238`) |
| Yes / No boxes (skill confirm, end game, quit) | | Fine: up / down and select work (`wadsrc/static/zscript/engine/ui/menu/messagebox.zs:250-270`) |
| A mod menu that only handles mouse clicks or typed keys | no pointer and no keyboard in the headset | **Stuck inside that menu** except for B, which the wrapper sends as `KEY_PAD_B` and the menu turns into `MKEY_Back` (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:349-353`; `src/common/menu/menu.cpp:779-783`). The menu button does not close a menu: its raw `Escape` key-down is eaten while a menu is open (`menu.cpp:730-853`) and the `WantEscape` hook is null (`d_main.cpp:3774`). Always handle `MenuEvent`, and pass `MKEY_Back` to `Super` |
| Console commands a mod tells the player to type | no keyboard | Give a menu entry or a bind (link: `24_CVARS` §8) |
| `NoAutostartMap` or the player's `wi_noautostartmap` | tally waits for a key | Fine |

---

## 16. Services and other soft dependencies

### 16.1 How services work

At startup, after all actor classes are loaded, the engine creates **one instance of every class derived
from `Service`** and keeps it for the session (`src/gamedata/info.cpp:399-400`; `vmnatives.cpp:71-84`).
The loop tests only "is a descendant and is not `Service` itself" (`vmnatives.cpp:76-77`). The instances
are flagged transient (`vmnatives.cpp:79`), so their fields are not written to save games (link:
`23_SAVEGAMES` §4). There is no registration call and no unregistration.

**The name-matching rule.** `ServiceIterator.Find(name)` lower-cases the name and `Next()` returns each
service whose lower-cased class name **contains** it (`service.zs:129-135`, `:142-151`). So
`Find("Score")` matches `RSScoreService` and `OtherModHighScoreService`. Iteration order is the map's,
not load order. `Service.Find(class)` is an exact lookup by class name (`service.zs:95-97`), but naming
the class makes the dependency hard: the file will not compile without it.

**Scopes.** Three families of five getters: play (`GetString`, `GetInt`, `GetDouble`, `GetObject`,
`GetName`), ui (`...UI`) and data (`...Data`, `clearscope`) (§2.14). Call the family that matches the
caller's scope; a provider overrides only what it supports and the rest return empty defaults
(`service.zs:17-93`).

### 16.2 One mod calling another without a hard dependency: EXISTS, cost S

Provider (mod A):

```
class RSScoreService : Service
{
    override int GetInt(String request, string stringArg, int intArg, double doubleArg, Object objectArg, Name nameArg)
    {
        if (request ~== "AddScore")
        {
            let h = RSScoreHandler(StaticEventHandler.Find('RSScoreHandler'));
            if (h) { h.rsScore[intArg] += int(doubleArg); return h.rsScore[intArg]; }
        }
        return 0;
    }

    override int GetIntData(String request, string stringArg, int intArg, double doubleArg, Object objectArg, Name nameArg)
    {
        if (request ~== "Version") return 3;
        return 0;
    }
}

class RSScoreHandler : StaticEventHandler
{
    int rsScore[MAXPLAYERS];
}
```

Consumer (mod B, loads and compiles whether or not mod A is present):

```
class RSCoinPickup : Inventory
{
    override bool TryPickup(in out Actor toucher)
    {
        if (toucher.player)
        {
            let it = ServiceIterator.Find("RSScoreService");
            Service s = it.Next();
            if (s && s.GetIntData("Version") >= 3)
                s.GetInt("AddScore", "", toucher.PlayerNumber(), 100.0);
        }
        GoAwayAndDie();
        return true;
    }
}
```

(APIs: `Service.GetInt` `service.zs:22`; `GetIntData` `:75`; `ServiceIterator.Find` `:129`; `Next`
`:142`; `StaticEventHandler.Find` `wadsrc/static/zscript/events.zs:151`; `Inventory.TryPickup`
`inventory.zs:503`; `GoAwayAndDie` `inventory.zs:1093`; `PlayerNumber()` as stock code calls it at
`inventory.zs:279`. The example is not compiled.)

Rules:

- **Keep state out of the service object.** It is transient and one per session. Put state in a handler,
  thinker or inventory item and let the service be the door.
- **Play getters change play state, so call them from play code only**, on every machine, like any other
  play code (link: `22_NETPLAY_SYNC` §12).
- **Pick a long, prefixed class name.** Substring matching means a short name collides.
- **Never declare an `abstract` subclass of `Service`.** `InitServices` instantiates every descendant
  (`vmnatives.cpp:76-78`), and creating an abstract class is a fatal error at startup
  (`src/common/objects/dobjtype.cpp:435-439`), by code reading.
- **Version the protocol** with a `Version` request, as above. An unknown request returns the base
  default (0, "", null), which the caller cannot tell from a real zero.

### 16.3 The other soft-dependency tools

| Want to know | Tool | Citation | Notes |
|---|---|---|---|
| Does a class exist? | `Object.FindClass(Name cls, class<Object> baseType = null)`; or a name-to-class cast `(class<Actor>)("Name")` | `base.zs:777`, `:770` | null when missing. Never write the class name as an identifier (link: `14_ZSCRIPT_LANGUAGE` §13) |
| Is another mod's handler running? | `StaticEventHandler.Find(type)` / `EventHandler.Find(type)` with a class value obtained as above | `events.zs:151`, `:224`; `src/events.cpp:1687-1706` | exact class match, not subclasses (`events.cpp:1692`, `:1703`) |
| Are there actors of a class by name? | `ThinkerIterator.Create(cls)` with the class value | `doombase.zs:203-205` | pass the looked-up class; skip when null |
| Does a cvar exist? | `CVar.FindCVar(name)` (null when missing); `CVar.GetCVar(name, player)` for user cvars | `base.zs:696`; `doombase.zs:82`; `vmnatives.cpp:1070-1075` | link: `24_CVARS` §2.3 |
| Is a lump or file loaded? | `Wads.CheckNumForName`, `CheckNumForFullName`, `FindLump`, `FindLumpFullName` (negative when missing) | §2.15; `vmnatives.cpp:805-813` | |
| Read another mod's data file | `Wads.ReadLump(lump)`; loop with `FindLump(name, last + 1)` to see every copy | `base.zs:890-892` | |
| Which archive did a lump come from? | `Wads.GetLumpContainer`, `GetContainerName`, `GetLumpFullPath` | `base.zs:899-901` | |
| Does a map exist? | `LevelInfo.MapExists(name)` | `doombase.zs:378` | |
| All classes | global `AllClasses`, `AllActorClasses` | `base.zs:196`; `doombase.zs:4` | |

### 16.4 What a "universal" mod must not assume

- **The player class.** `PlayerPawn` subclasses differ per IWAD and per mod. Do not replace it; add
  inventory.
- **That it is the only event handler, or the first.** Every stock Quest install already runs the laser
  sight's handler and has its cvars, key section and menu entries
  (`QuestZDoom:assets/commandline.txt:1`; link `15_EVENTS` §3 for ordering).
- **The tally class, status bar, conversation menu or any other single-slot `gameinfo` key.** The last
  loaded definition wins. Taking one of these slots breaks the other mod that wanted it.
- **Map names, `MAPxx` versus `ExMy`, cluster numbers, that `NextMap` is a map.** `Level.NextMap` can be
  an encoded end sequence starting `enDSeQ` (`g_level.cpp:736-743`).
- **That a level change keeps inventory.** `resetinventory`, `sv_pistolstart`, death exits and deathmatch
  all break it (§5.4).
- **That there is a tally, or that `intro` blocks play** (§9.4, §10.3).
- **That the game is single player, or that `consoleplayer` is the only player** (link:
  `22_NETPLAY_SYNC` §3.6).
- **That hand poses are valid.** Gate on `OverrideAttackPosDir` (`_BASELINE_FACTS` §1a) and expect the
  body-centred fallback under any menu or cutscene, and old-map values on the first tic after a map change
  (§1 fact 9, §5.2, §15).
- **That its own cvars are at defaults,** or that the skill has four entries (`G_SkillPropertyInt` reads
  the real values, §2.6).
- **That `Level.time` is session time.** It resets on every non-hub map (§20).

---

## 17. Bots

**What exists.** The Cajun bot code is compiled into the Quest build (`mobile/Android_src.mk:159-163`).
A bot is a player slot whose ticcmd is written each tic by a thinker (`src/playsim/bots/b_think.cpp:59-63`)
(link: `22_NETPLAY_SYNC` §9). `addbot` only works in `GS_LEVEL` and only for the settings controller
(`b_bot.cpp:159-169`).

**They need a file the Quest install does not ship.** Bot definitions are read from `bots.cfg`
(`b_bot.h:32`; `b_game.cpp:514-531`). On non-Windows builds that path is the user-file folder, then
`SHARE_DIR` (`b_game.cpp:493-510`); on Android the user-file folder is `./config/` under the working
directory (`mobile/src/i_specialpaths_android.cpp:70-75`). No `bots.cfg` is in the engine tree or the
wrapper's assets (search: `find` for `bots.cfg` in both checkouts, no hits). It is a loose file, not a
lump, so **a mod archive cannot supply it**. Without it `addbot` prints that no bot is left
(`b_game.cpp:278-282`). A player can copy one into the folder by hand.

**What a mod can script.** `BOTSUPP` is a lump (`b_bot.cpp:254-303`), so a mod can tell bots how to use
its weapons: a distance figure and the three flags (§2.17). The `Bot` class exposes one field, `dest`
(`botstuff.zs:27-30`). There is no script hook into bot thinking: **scripting a bot's brain is a WALL**.
The workaround is not to use bots: make AI companions as ordinary friendly monsters.

**What a mod must tolerate** when a bot is present:

- `PlayerInfo.bot` is non-null (`player.zs:3118`). Check it before assuming a human.
- Bots are added and removed mid-level, so `playeringame[]` changes outside level start
  (`b_game.cpp:390-392`), and in deathmatch all bots are removed when the level ends
  (`g_level.cpp:1554-1558`).
- A bot never opens a menu, never sends net events (link: `22_NETPLAY_SYNC` §9) and has no cvars of its
  own beyond the userinfo from `bots.cfg`.

**Bots and the VR weapon code.** The engine's VR firing branches test
`player->mo->OverrideAttackPosDir` (for example `src/playsim/p_map.cpp:4597`). That flag and the hand
fields are written by the renderer only for the **camera's** player
(`hw_vrmodes.cpp:432-446`; `hw_openxrdevice.cpp:551`, `:568-610`). A bot's pawn is never the camera
unless someone spies on it, so its `OverrideAttackPosDir` stays at the class default (false; link
`23_SAVEGAMES` §9.2 for why the default is zero) and its `AttackPos`, `OffhandPos` and angles stay zero.
The engine therefore fires a bot's weapons the classic way, from the pawn's own position and angles: bots
are not broken by the VR branches. Mod code that reads hand fields without the gate would read
`(0,0,0)` for a bot.

One edge, by code reading: if the local player spies through a bot (`spynext`, allowed by
`bot_allowspy`, `g_game.cpp:998`), the bot becomes the camera's player and the renderer writes the
**human's** controller poses and the override flag into the bot's pawn (`hw_openxrdevice.cpp:551`,
`:568-610`). Confirm on device before relying on either behaviour.

---

## 18. Commands, cheats and demos

### 18.1 Flow from the console

§2.16 lists the commands. For a mod the points are:

- **Play code cannot start a new game, load a save, quit to the title or end the game directly.** There
  is no play native for any of them (§2.3, §2.5). `Level.ChangeLevel("")` ends the game through the end
  sequence (§8), which does return to the title.
- **A mod's own menu (ui code) can.** `Menu.StartGameDirect(hasPlayerClass, randomPlayerClass,
  playerClass, episode, skill)` (`wadsrc/static/zscript/ui/menu/playermenu.zs:38`) starts a new game, but
  only while a menu is open and not in a netgame (`src/menu/doommenu.cpp:114-160`).
  `SavegameManager.GetManager()`, `ReadSaveStrings()`, `LoadSavegame(i)` load a save
  (`wadsrc/static/zscript/engine/ui/menu/loadsavemenu.zs:52-57`). `Menu.SetMenu('EndGameMenu')` opens the
  stock end-game confirmation (`doommenu.cpp:286-290`). All by code reading; not compiled.
- A mod can offer the commands in a menu (`Command` / `SafeCommand` items) or on a bind, where the
  **player** triggers them (link: `24_CVARS` §8.2). `map`, `nextmap`, `changemap`, `changeskill`,
  `endgame`, `menu_endgame`, `testcutscene` are ordinary commands; `open` and `recordmap` are marked
  unsafe (`g_level.cpp:363`, `:416`), which blocks them from mod-controlled sources (link: `24_CVARS` §8).
- `map` and `nextmap` are **new games** (§5.1): nothing travels, no `WorldUnloaded` for per-map handlers,
  no outro, no tally. `changemap` is a real level change, but it marks the transition as a cheat: no
  cluster or exit text and the map is not marked visited (`d_net.cpp:2323`; `g_level.cpp:942-943`,
  `:1161-1162`).
- The stock Quest command line loads a cheat menu mod (`QuestZDoom:assets/commandline.txt:1`). Players
  have one-press access to cheats; a mod's progression must not assume a clean inventory.
- A skill with `disablecheats` blocks cheat commands (key in `20_MAPS_LEVELS` §14.6; readable as
  `SKILLP_DisableCheats`, `constants.zs:1034`).

### 18.2 Demos

Recording writes each player's ticcmd per tic (`g_game.cpp:1383-1386`, `:2715`); playback replaces the
ticcmd with the recorded one (`g_game.cpp:1391-1394`, `:2659`). The title loop plays `DEMO1`, `DEMO2`...
lumps if a mod ships them (`d_main.cpp:1582-1597`); `-record`, `-playdemo`, `-timedemo`, `recordmap`,
`playdemo`, `timedemo` and `stop` are the controls (§2.16; `d_main.cpp:3604`, `:3653-3665`). Demos carry a
version stamp and are refused across versions (`g_game.cpp:2937-2947`).

**Why VR makes them unreliable** (link: `22_NETPLAY_SYNC` §10): the ticcmd holds buttons, movement and
view angles, not hand poses. During playback the renderer still writes the **live** controller poses into
the camera player's pawn (`hw_openxrdevice.cpp:551`, `:568-610`), and the engine's VR firing code aims
from those (`p_map.cpp:4597`). So a recorded shot is replayed from wherever the viewer's hand is now. Any
demo with VR aiming desyncs. Treat demos as unsupported for VR mods; a demo lump in the title loop would
also show the stereo world with the viewer's own hands (§15.2).

---

## 19. Pausing

| Mechanism | What stops | What does not | Citation |
|---|---|---|---|
| A pausing menu or the console open, **single player, not a title map, not recording or playing a demo** | the whole of `P_Ticker`: players, `WorldTick`, thinkers, level time; sounds are paused | `G_Ticker` steps outside `P_Ticker`: net commands, `UiTick`, `PostUiTick`; rendering; `RenderOverlay` | `src/p_tick.cpp:56-73`, `:96-114`; `15_EVENTS` §4.2 |
| The same in a **netgame** | nothing: the first condition is `!netgame` | — | `p_tick.cpp:59` |
| The `pause` command | sets the global `paused` to player number + 1 through a net command, only in `GS_LEVEL`; `P_Ticker` returns early while it is set, in single player **and** netgames | as above | `g_game.cpp:404-407`, `:886-889`; `d_net.cpp:2493-2507`; `p_tick.cpp:96` |
| `MENU_OnNoPause` (the first tic of a conversation) | nothing | — | `p_tick.cpp:61`; `src/common/menu/menustate.h:8` |
| `Level.setFrozen(true)` / the time-freeze power | most actors, via the freeze checks | the freezer, `WorldTick`, the UI | `10_TIME` §2.1 |
| Screen jobs | the level does not tick at all | the job | §2.1 |

**On Quest, opening the menu pauses the sim in single player and stops tracked hand updates.** The menu
button sends `Escape` (`VrInputDefault.cpp:48-49`), which opens the main menu when none is open
(`menu.cpp:857-863`); `P_CheckTickerPaused` then holds the playsim (`p_tick.cpp:59-71`). One of its
conditions is `wipegamestate == gamestate` (`p_tick.cpp:66`); in VR `D_Display` forces that equality every
frame so the pause can engage (`d_main.cpp:1049-1054`). The tracked-pose block is gated on
`menuactive == MENU_Off` (`hw_openxrdevice.cpp:568`), but the base `VRMode::SetUp` runs before it every
frame with no menu test (`hw_openxrdevice.cpp:523`; `hw_vrmodes.cpp:432-446`). So while the menu is up
`AttackPos` and `OffhandPos` sit at the pawn's body point, the yaws are view yaw minus 90 and the pitches
minus view pitch; only the two roll fields keep their last tracked value; `HmdPosition` keeps tracking (the
wrapper reads the head every frame, `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1906-1930`,
one frame behind because it runs after the base write). The view goes to the flat quad (§15). This
corrects `23_SAVEGAMES` §9.2, which says the poses freeze, and agrees with `27_VR_LAYER` §4.4.

When the menu closes, the first tic can see a large jump between the fallback pose and the next tracked
one. Gesture code should drop its previous sample when `menuactive` was non-zero or `paused` was set on
the previous tic. `paused` is readable in play scope (`base.zs:236`); `menuactive` is ui-only
(`base.zs:225`), so a play-side detector has to infer the gap, for instance from `gametic` versus
`Level.maptime` advancing (§20), or be told by a ui-side `UiTick` through a net event.

**In a netgame the menu does not pause**, so the pawn keeps simulating with the fallback hand pose in
place of the tracked one (under prediction, see `27_VR_LAYER` §4.4) and no movement input from the wrapper (`VrInputDefault.cpp:121`) while its player is in a menu.

There is no hook for "menu opened", "paused" or "app backgrounded" (link: `23_SAVEGAMES` §10.2).

---

## 20. Time

| Clock | Type | Advances | Resets | Citation |
|---|---|---|---|---|
| `Level.time` | tics | each unpaused `P_Ticker` | new game; every completed level change that is not inside one hub | `p_tick.cpp:182`; `g_level.cpp:624`; `g_level.cpp:1304` |
| `Level.maptime` | tics | same | new game; every level load, including hub re-entry and death restart | `p_tick.cpp:183`; `g_level.cpp:1448` |
| `Level.totaltime` | tics | same | new game only (which includes a death restart without respawn, §7) | `p_tick.cpp:184`; `g_level.cpp:626` |
| `Level.starttime` | `gametic` at load | — | every level load | `g_level.cpp:1477` |
| `gametic` | tics | once per tic the main loop runs, in every game state, paused or not | not by any code read for this report (link `22_NETPLAY_SYNC` §3.6 before using it in play code) | `doombase.zs:14`; single-tic path `d_main.cpp:1304-1307`; network path in `15_EVENTS` §4.1 |
| `ScreenJob.ticks` | tics | each runner tick while the job runs | per job | `screenjob.zs:8`, `:491` |
| `MSTime()`, `MSTimeF()` | real ms | wall clock | — | `base.zs:779-780` |
| `System.GetTimeFrac()` | 0..1 | fraction of the current tic | — | `base.zs:246` |
| `SystemTime.Now()` (ui), `SystemTime.Format()` | epoch seconds | wall clock | — | `base.zs:755-756` |

Constants: `TICRATE = 35` on `Object` (`base.zs:761`); the global `GameTicRate` (`base.zs:232`);
`Thinker.Tics2Seconds` (`doombase.zs:194`); `Level.TimeFormatted()` (`doombase.zs:544-548`).

`Level.time` is what the tally shows as level time (`g_level.cpp:1237`); `totaltime` is the tally's total
(`g_level.cpp:1230`). All three level clocks stop while the sim is paused (§19) and while any between-map
screen runs, because only `P_Ticker` advances them.

Real-time APIs are not synchronised: never let them decide play state (link: `22_NETPLAY_SYNC` §3.6).
The global time scale `i_timescale` (`d_main.cpp:217`) and why a mod cannot use it are `10_TIME` §2.6.

---

## 21. Netplay and save-game notes

- **Level changes are play events.** `ChangeLevel`, `ExitLevel` and `StartIntermission` must be called
  from play code that runs on every machine. From ui code (a menu, a screen job) send a net event first
  (link: `22_NETPLAY_SYNC` §6.1). The compiler does not enforce this: these `LevelLocals` methods carry no
  `play` qualifier (`doombase.zs:502`, `:553-555`; compare `play int ExecuteSpecial`, `:489`), and stock ui
  code already calls their unqualified neighbour `Level.SetInterMusic` from `StatusScreen.StartMusic`
  (`statscreen.zs:827-831`). A call from ui code would run on one machine only (by code reading).
- **Screens end together.** The end of a screen-job sequence is a net command (`g_game.cpp:1458-1462`;
  `d_net.cpp:2771-2773`), so all machines leave the tally on the same tic. Inside a job, input is local:
  each player's key-downs reach only that machine's job. The stock coop and deathmatch tallies were not
  traced for how "ready" is shared.
- **Jobs are ui objects and are not saved.** A save cannot be made during a job: saving is refused
  outside `GS_LEVEL` (`g_game.cpp:2333`; link `23_SAVEGAMES` §2.1).
- **The autosave on map entry** is made by a thinker on the new map's first tic
  (`g_level.cpp:1319-1333`, `:1531-1535`), after `WorldLoaded` and `Travelled`. State a mod sets in those
  hooks is in that autosave.
- **Death in single player reloads that autosave** (§7), so mod state must round-trip through a save to
  survive a death (link: `23_SAVEGAMES` §4-§6).
- **Hub snapshots** hold everything on the map except players (link: `23_SAVEGAMES` §7.1). `PreTravelled`
  is the last moment to change the old map before it is snapshotted (`player.zs:2400-2403`).
- **Service objects are not saved** (§16.1).
- **In a netgame nothing pauses for a menu** (§19), and a player who is in a menu or conversation has
  no tracked hand pose on every machine that reads them (link: `22_NETPLAY_SYNC` §7).
- **First tic after a load or a map change:** no frame has rendered yet, so VR fields are zero after a
  load (new pawn; `23_SAVEGAMES` §9.2) and stale after a map change (same pawn; §5.2). In a netgame the
  owner's pawn is also rewound by prediction each frame (link: `22_NETPLAY_SYNC` §8); the `Travelled` and
  `PreTravelled` hooks run outside prediction, inside the level change itself.

---

## 22. Quest standalone cost (from the code, not measured)

| Item | Cost | Why |
|---|---|---|
| A level change | L, one-off | full map load plus, in a hub, writing a snapshot (`g_level.cpp:1286`) and an autosave on arrival (`g_level.cpp:1531-1535`). The flat quad shows the last frame meanwhile |
| Tally, text screens, image jobs | S | 2D only; the 3D renderer does not run in `GS_CUTSCENE` (`d_main.cpp:1063`, `:1122-1146`). Each eye still draws the 2D list (`gl_postprocess.cpp:130-144`) though only eye 0 is shown |
| A custom `ScreenJob` | S plus your drawing | `Draw` runs once per frame, `OnTick` at 35 Hz |
| A movie | M-L | software video decode and a texture upload per frame; resolution decides it |
| `TITLEMAP` | M-L, for nothing | full stereo scene render, shown as a flat picture (§15.2) |
| Conversation menu | S | but the world behind it is still rendered every frame |
| Services | S | one object per class, map lookup by name; `ServiceIterator.Find` allocates an object per call (`service.zs:131`), so cache the result |
| Bots | S each | one thinker per bot |

---

## 23. "I want to do X between maps or at game start / end"

| I want to... | The supported way | Where it shows in VR |
|---|---|---|
| Show a logo before the title | `gameinfo { intro { function = ... } }` with skippable jobs (§10.2, §15.5) | flat quad |
| Change the title picture and music | `gameinfo` `titlePage`, `titleMusic`, `creditPage` (§4.2) | flat quad |
| Have an animated 3D title | `TITLEMAP` (§4.2) | flat quad, rendered at full stereo cost |
| Run code once per new game | `StaticEventHandler.NewGame` (§4.4; `15_EVENTS` §5.15) | — |
| Set the start loadout | player class `Player.StartItem`, or override `GiveDefaultInventory` (§4.4) | — |
| Play a briefing when an episode starts | `episode { intro { ... } }` (§10.3) | flat quad |
| Play a briefing before one map | the **previous** map's `outro`, or that map's `intro` if a tally precedes it (§10.3) | flat quad |
| Have the briefing in the world | make it a real map and exit it by script with `CHANGELEVEL_NOINTERMISSION` (§15.2) | stereo world |
| Go to a chosen map | `Level.ChangeLevel(name, position, flags, skill)` (§5.1) | — |
| Redirect the normal exit | write `Level.NextMap` / `NextSecretMap` (§2.3) | — |
| Know the level is ending | `WorldUnloaded` (handler), `PreTravelled` (pawn, items) (§5.2) | — |
| Keep data across maps | an inventory item's fields, the pawn's fields, or a `StaticEventHandler` (§5.3) | — |
| Keep an item the engine strips | `Inventory.InterHubAmount`, `+INVENTORY.PERSISTENTPOWER`, MAPINFO `keepfullinventory` (§5.4) | — |
| Force a pistol start on a map | MAPINFO `resetinventory`, `resethealth`; or the `ChangeLevel` flags (§5.4) | — |
| Skip the tally | `nointermission`, or `CHANGELEVEL_NOINTERMISSION` (§9.4) | no flat screen except the load |
| Restyle the tally | `statscreen_*font` keys, `exitpic` / `enterpic`, `intermusic` (§9) | flat quad |
| Replace the tally | a `StatusScreen` subclass named in `statscreen_single/coop/dm` (§9.2) | flat quad |
| Add an animated map screen | an `in_` script via `exitpic = "$LUMP"`, or `exitanim` JSON (§9.3) | flat quad |
| Show story text between maps | map `exittext` or cluster `entertext` / `exittext` (§6, §2.11) | flat quad |
| Show a scripted sequence between maps | a `ScreenJob` built by an `outro` / `intro` function (§10.2) | flat quad |
| Play a video | `video = "file"` in a cutscene block, or `MoviePlayerJob.Create` (§12) | flat quad |
| Interrupt a level with a cutscene | `intermission` block + `Level.StartIntermission(name, FSTATE_InLevel)` (§10.5) | flat quad, then back to the world |
| Keep a mid-level scene in VR | do it in the level: freeze, camera, `RenderOverlay` (§10.5) | stereo world, HUD quad |
| Talk to an NPC | `StartConversation` and a dialogue lump (§13) | flat quad (it is a menu) |
| Talk to an NPC in VR | build it in the world; do not use the conversation menu (§15.2) | stereo world |
| Respawn in place of reload | MAPINFO `allowrespawn` or skill `playerrespawn` (§7) | — |
| Block a respawn | return false from `PlayerRespawning` (§7) | — |
| Show something on death | MAPINFO `deathsequence`; it returns to the level (§7) | flat quad |
| End the game | `next = endsequence, "Name"`, `endgame { }`, `Teleport_EndGame`, or `Level.ChangeLevel("")` (§8) | flat quad |
| Roll credits and return to the title | an `intermission` ending in `GotoTitle` (§8) | flat quad |
| Fade between screens | job `fadein` / `fadeout` flags, or a `Fader` action (§14) | flat quad |
| Wipe between screens | not available in VR (§14) | not drawn |
| Let another mod call mine | a `Service` subclass (§16.2) | — |
| Call another mod if present | `ServiceIterator.Find("Name")`; `FindClass`; `CVar.FindCVar`; `Wads` (§16.3) | — |
| Teach bots my weapon | a `BOTSUPP` lump (§17) | — |
| Know the game is paused | play: `paused`; ui: `menuactive` (§19) | — |
| Time a run | `Level.totaltime` (whole game), `Level.time` (map or hub), `Level.maptime` (this visit) (§20) | — |

---

## The walls (what needs an engine change)

| Wall | Missing piece | Best stock workaround |
|---|---|---|
| A between-map screen, title map or menu shown in the 3D world on Quest | the layer choice is hard-coded to "`GS_LEVEL` and no menu" (`hw_openxrdevice.cpp:541-549`); the quad's size and place are constants (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2169-2176`) | make the scene a real map and stay in `GS_LEVEL` (§15.2) |
| Tracked hands during a cutscene, tally or menu | tracked-pose writes share that gate (`hw_openxrdevice.cpp:568`); only the body-centred fallback is written there (§1 fact 9) | same |
| Moving or resizing the flat screen from a mod | no cvar or call reaches those constants; search of the wrapper's `QzDoom` folder for `VR_GetScreenLayerDistance` finds the definition and nothing configurable (`QzDoom_OpenXR.cpp:112-115`) | none |
| Wipes in VR | capture is skipped (`d_main.cpp:1020-1023`) | job fades (§14) |
| Starting a script-built `ScreenJobRunner` from play code | no native; `StartCutscene` is C++ only (`screenjob.cpp:311-343`) | `intermission` block with video and pages, via `Level.StartIntermission` (§10.5); or an in-level scene |
| A `function` cutscene inside an `intermission` block | `allow_function` is false there (`intermission_parse.cpp:233`) | put script jobs in `intro` / `outro`; use `video` in the block |
| Replacing the runner class or hooking every transition | the engine creates `ScreenJobRunner` by name and calls `DoomCutscenes.BuildMapTransition` by name (`screenjob.cpp:74`; `g_level.cpp:1071`) | per-map `intro` / `outro`, or the tally-class slot (§10.4) |
| A cutscene when the player dies, per cluster | cluster `gameover` is parsed and never read (`g_mapinfo.cpp:926-929`; `g_mapinfo.h:460`) | MAPINFO `deathsequence` (§7) |
| Changing the inventory-strip rules | `PlayerFinishLevel` is not virtual (`player.zs:2284`) | item flags, `InterHubAmount`, MAPINFO flags, `PreTravelled` (§5.4) |
| Reading cluster text, exit pictures, cutscene definitions, title or finale settings from script | not exported (§2.4, §2.5) | keep your own copy in a lump and read it with `Wads.ReadLump` |
| New game, load, quit-to-title from play code | no play native (§18.1) | from a mod menu: `Menu.StartGameDirect`, `SavegameManager.LoadSavegame`, `Menu.SetMenu('EndGameMenu')` (§18.1); or a menu item or bind running the console command; `Level.ChangeLevel("")` for an ending |
| A hook when the menu opens, the game pauses, or the headset is taken off | none exists (§19; `23_SAVEGAMES` §10.2) | poll `menuactive` in `UiTick`, `paused` in play |
| Pausing a screen job under the Quest menu | the runner checks only `paused` (`screenjob.zs:478`) | have the job read `menuactive` itself and hold its own clock |
| Scripting bot behaviour | `Bot` exposes one field (`botstuff.zs:27-30`) | friendly monsters |
| Shipping bot definitions in a mod | `bots.cfg` is a loose file (`b_game.cpp:514-531`) | none; the player must copy the file |
| Demos of VR play | hand poses are not in the ticcmd (§18.2) | none |
| A video on a world surface | not traced to a working route (§12) | animated textures; a camera texture (`12_MODEL_LOOKS` §11) |

---

## Not settled

| Question | What would settle it |
|---|---|
| Which decoders the Quest's prebuilt `libvpx.a` holds (VP8, VP9) | play one IVF of each on a headset; or inspect the shipped library's symbols |
| How the flat quad looks for 320x200-style layouts: letterboxing, text size, whether the 4.0 x 4.5 m quad distorts the 4:3 fit | a headset check of the stock tally, a text screen and an `ImageScreen` |
| Whether job fades (`Screen.SetScreenFade`) and the `Fader` overlay are visible on the quad | headset check |
| Whether a timed job keeps running under the Quest menu (§10.2) | open the menu during a movie on a headset |
| Whether a VM abort leaves a VR player able to reach the main menu from the full-screen console (§15.5) | force a script error on a headset and press the menu button |
| Whether resting thumbs skip text screens in practice (§15.4) | headset check with the default binds |
| What a first-run Quest install does with the `Joy5`-`Joy8` thumb-rest keys in menus and jobs | the open first-launch bind question in `21_INPUT` "Not settled" |
| What the pawn's VR fields hold on the first tic of a new map: stale values from the old map (as read here) or something else | log `AttackPos` in `Travelled()` and on the first `Tick` on a headset |
| Spying through a bot in VR writes the human's poses into the bot (§17) | `addbot`, `spynext` on a headset with a `bots.cfg` installed |
| Whether `(class<StaticEventHandler>)(FindClass('Name'))` and the other class-value casts in §16.3 compile as written | compile a test mod; `14_ZSCRIPT_LANGUAGE` covers the cast rules |
| Whether a `MoviePlayer` created outside a screen job can be pumped from `RenderOverlay` to get video in `GS_LEVEL` | a test mod; the natives themselves do not check the game state (`movieplayer.cpp:934-984`), but timing and audio were not traced |
| How the coop and deathmatch tallies share "ready" between machines | read `statscreen_coop.zs` and `statscreen_dm.zs` in full, and the userinfo path |
| Deathmatch `timelimit` / `fraglimit` exits | trace their callers; out of scope here |
| Whether the two-argument cutscene function receives a usable `LevelInfo` (the engine checks the second parameter against a type named `MapRecord`, `g_level.cpp:215`, `:229-230`, but only errors when **both** parameters mismatch) | compile and run a two-argument build function |

---

## Conflicts with other reports

| Topic | This report | Other report | Note |
|---|---|---|---|
| `Level.WorldDone()` | a no-op dummy (`g_level.cpp:1562-1566`) | `20_MAPS_LEVELS` §18 lists it under "intermission linkage" without saying it does nothing | not a contradiction; a gap. A tally class leaves by `End()` or `jobstate` (§9.2) |
| `CHANGELEVEL_CHANGESKILL` | read nowhere in `src` (§2.7) | `20_MAPS_LEVELS` §18 lists the flag with the others | the skill changes on the `skill` argument alone |
| Which `gamestate` values exist in practice | `GS_INTERMISSION` is never set; `GS_FINALE` is transient (§1 fact 2) | none of the listed reports claims otherwise | stated here because mods written for older GZDoom test `gamestate == GS_INTERMISSION`; that test is always false at this tag |
| Menu key in intermissions | `Escape` is taken by the menu responder before any job sees it, except in `GS_INTRO` (`d_event.cpp:91-99`) | `21_INPUT` §11.1 says the menu button opens the main menu "when none is open" | consistent; this report adds the `GS_INTRO` exception |
| VR poses under menus | tracked hand writes stop (`hw_openxrdevice.cpp:568`), but the base `SetUp` writes a body-centred fallback and `HmdPosition` every frame (`hw_vrmodes.cpp:432-446`); only the rolls keep their last value (§19) | `23_SAVEGAMES` §9.2 says "poses freeze while the player is in a menu" | `23_SAVEGAMES` is wrong on this point; agrees with `_BASELINE_FACTS` §3 and `27_VR_LAYER` §4.4. Correction logged in `verification/30_corrections.log` |

No contradiction with `_BASELINE_FACTS.md` was found.
