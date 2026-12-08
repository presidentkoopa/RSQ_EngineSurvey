# 20 — Maps and level features: what a map, and a script acting on a map, can do

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every `path:line` is repo-relative at that tag. A citation prefixed
`QuestZDoom:` points into the Quest wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3`.

**The question:** on a stock QZD 17.3 install, with only lumps and script (UDMF, MAPINFO, ACS bytecode,
ZScript, DECORATE, TERRAIN and friends), what can a map do, and what can a script do to a map that is
already loaded? What needs an engine change?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works, but through a side door with a cost) or **WALL** (the engine cannot do it;
the missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour
claims say "by code reading" where the code path was followed but not executed.

**Scope.** This is COVERAGE row 8. Physics of movement (friction, gravity, stepping, crushing) is in
`09_MOVEMENT` §0-§3 and will be in `26_PHYSICS`; this report lists the map-side knobs and links there.
Game flow (intermissions, cutscenes) will be in `30_GAME_FLOW`; §18 here is the level-change surface only.
Sector colours as a shader input are in `12_MODEL_LOOKS` §7.5. The VR use ray is in `06_GRAB_INTERACTION` §3.

**How the lists were made.** Every table says how it was produced. The short version: line specials are a
join of `src/playsim/actionspecials.h` (`DEFINE_SPECIAL` lines), the `LineSpecials[]` table and the `FUNC(`
bodies in `src/playsim/p_lnspec.cpp`; UDMF keys are every `case NAME_x:` inside each `Parse*` function of
`src/maploader/udmf.cpp`; ZScript tables are every declaration at brace depth 1 of each struct; MAPINFO keys
are every `DEFINE_MAP_OPTION`, table string or `sc.Compare("...")` in the parser function named.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Load Doom-format, Hexen-format and UDMF maps; build nodes when missing | EXISTS | S (node build is a load-time cost) | §2 |
| 2 | UDMF `zdoom` namespace with per-line, per-side, per-sector user keys readable from ZScript | EXISTS | S | §3 |
| 3 | Run any of the 236 line specials that have a handler from ZScript, DECORATE or ACS (one of them, `PointPush_SetForce`, only returns false: §4.1) | EXISTS | S | §4 |
| 4 | Call a load-time special (`Sector_Set3DFloor`, `Plane_Align`, `Line_SetPortal`, ...) at runtime | **WALL** (table entry is a no-op) | — | §4.3 |
| 5 | Move a floor or ceiling from script, with or without a native mover | EXISTS | S | §8.1 |
| 6 | Change textures, offsets, scale, light, colour, fog, glow, alpha of planes and walls at runtime | EXISTS | S | §8.2 |
| 7 | Change line flags, blocking, activation, special and args at runtime | EXISTS | S | §8.3 |
| 8 | Change sector friction, gravity, damage, secret flag, terrain at runtime | EXISTS | S | §8.4 |
| 9 | Create or delete a line, side, sector or vertex at runtime | **WALL** | — | §8.6 |
| 10 | Move a vertex or re-wire a line at runtime | **WALL** at runtime; EXISTS at load through `LevelPostProcessor` | — | §8.6, §16 |
| 11 | Change tags and line ids at runtime | **WALL** through the supported API; EXISTS at load. Unsupported side door (clear only), not run: §8.7 | — | §8.6, §8.7, §16 |
| 12 | 3D floors in a map | EXISTS | M (extra planes and sides per sector) | §9 |
| 13 | Add, remove or re-flag a 3D floor at runtime | **WALL**; moving its control sector works | — | §9 |
| 14 | Slopes: seven ways to author them in the map, one more from a mod at load | EXISTS | S | §10 |
| 15 | Change a slope at runtime | **WALL** through the supported API (only parallel movement). **HACK** side door by code reading, not run: the plane equation changes, but the drawn flat, actor heights, 3D floors and portals are not refreshed (§8.7) | — | §10, §8.7 |
| 16 | Polyobjects driven by 16 specials | EXISTS | S-M | §11 |
| 17 | Read or move a polyobject from ZScript directly | **WALL** (no script type; specials only) | — | §11 |
| 18 | Line portals, sector portals, stacked sectors, skyboxes, mirrors, horizons | EXISTS | L (each visible portal is another scene pass, per eye) | §12 |
| 19 | Retarget a non-linked line portal, or switch a sector portal off, at runtime | EXISTS | S | §12 |
| 20 | Run compiled ACS (old, `ACSE`, `ACSe`), libraries via `LOADACS` | EXISTS | S-M | §13 |
| 21 | Compile ACS source on the device | **WALL** (the engine only loads bytecode) | — | §13.5 |
| 22 | Call ACS from ZScript and DECORATE; call static ZScript from ACS | EXISTS | S | §13.3, §13.4 |
| 23 | MAPINFO / ZMAPINFO / UMAPINFO: maps, clusters, episodes, skills, gameinfo, editor numbers | EXISTS | S | §14, §15 |
| 24 | Patch someone else's map at load (things, specials, tags, vertices, sector planes) | EXISTS (`LevelPostProcessor`) | S | §16 |
| 25 | TERRAIN: splashes, footsteps, floor damage, friction per flat | EXISTS | S | §17 |
| 26 | Change level, hub travel, secret exits from script | EXISTS | S | §18 |
| 27 | Drive the automap: line styles, reveal, markers, colours | EXISTS (limited); no script drawing on the map | S | §19 |
| 28 | Strife-style dialogue (binary, USDF, ZSDF) | EXISTS | S | §20 |
| 29 | A map script turning a VR player with `A_SetAngle` / `A_SetPitch` | **Blocked in this fork** when called on the VR player's own pawn (`A_SetRoll` is blocked on any player's own pawn); ACS `SetActorAngle` and teleports still turn the player, and so does a ZScript `angle` write followed by `player.resetDoomYaw = true` | — | §22 |

---

## 1. Twelve facts that shape the whole area

1. **Map geometry is fixed when the level finishes loading.** `Level.Sectors`, `Level.Lines`, `Level.Sides`
   and `Level.Vertexes` are native arrays of structs (`wadsrc/static/zscript/doombase.zs:418-421`). The
   compiler maps such a native array to a static array type (`src/common/scripting/frontend/zcc_compile.cpp:2043-2050`),
   which supports indexing and `Size()` only (`src/common/scripting/backend/codegen.cpp:9193-9224`). The
   C++ arrays are sized once by the loader (`src/maploader/maploader.cpp:434`, `:1074`, `:1716`, `:1889`;
   `src/maploader/udmf.cpp:2415-2416`, `:2631-2635`). There is no add or delete. (One unsupported side door reaches plane
   equations and tag removal, not topology: §8.7.)
2. **A line special is a number, and every name is also that number in ZScript.** An unknown identifier
   that matches a special name becomes an integer constant (`src/scripting/backend/codegen_doom.cpp:299-312`),
   and a call to a special name becomes a special call (`codegen_doom.cpp:450-489`).
3. **49 table slots do nothing at runtime.** 25 named specials and 24 unnamed numbers map to `LS_NOP` in
   `LineSpecials[]` (`src/playsim/p_lnspec.cpp:3590-3878`, `LS_NOP` at `:137`). The named ones are read
   once by the map loader (`src/maploader/specials.cpp:692-871`, `:1032-1038`, `:1320-1451`;
   `src/maploader/slopes.cpp:526`, `:562`). Calling them later is a silent no-op.
4. **Specials whose script-arg minimum is -1 cannot be called by name from script.** The resolver requires
   `min >= 0` (`codegen_doom.cpp:462`); DECORATE states have the same test
   (`src/scripting/decorate/thingdef_states.cpp:61-63`). All 25 load-time names and `PointPush_SetForce` are in
   this class.
5. **Sector specials are consumed at load.** `InitSectorSpecial` turns the number into damage, flags,
   lights and scrollers, then zeroes `special` unless it is a scroller type
   (`specials.cpp:470-645`). Writing `Sector.special` later does not re-run that code; use the damage and
   flag fields instead (§8.4).
6. **`readonly` in `mapdata.zs` is the wall for most "cannot change" answers.** `Line.v1/v2`, `Line.sidedef`,
   `Line.frontsector/backsector`, `Side.sector`, `Sector.lines`, `Sector.floorplane/ceilingplane`,
   `SecPlane.Normal/D`, `Vertex.p`, `F3DFloor.flags` are all `readonly`
   (`wadsrc/static/zscript/mapdata.zs:211`, `:219`, `:221`, `:115`, `:402`, `:404-405`, `:265-266`, `:75`, `:319`).
7. **`internal readonly` fields are writable by the engine's own scripts only.** The compiler allows a
   write to such a field only from file container 0, the engine pk3
   (`src/common/scripting/backend/codegen.cpp:188-191`; flag set at `zcc_compile.cpp:1521`). That is how
   the stock `SkyPicker` writes `Sector.Portals[]` (`wadsrc/static/zscript/actors/shared/skies.zs:123-132`)
   and a mod cannot (`mapdata.zs:483`).
8. **ACS needs no compiler at runtime, and there is none.** The engine loads lumps that start with `ACS`
   followed by `\0`, `E` or `e` (`src/playsim/p_acs.cpp:2255-2275`) and interprets them. See §13.5.
9. **`LevelPostProcessor` is the one place a mod can edit geometry.** Every class derived from it gets
   `Apply(checksum, mapname)` called once per level load, after the map lumps are parsed and before nodes,
   slopes, 3D floors, things and specials are set up (`src/maploader/postprocessor.cpp:67-97`;
   `maploader.cpp:3036-3037`, then `:3198-3226`).
10. **MAPINFO lump choice is per archive.** In one archive, `ZMAPINFO` hides `MAPINFO`, and either hides
    `UMAPINFO` (`src/gamedata/g_mapinfo.cpp:2718-2736`).
11. **A changed map breaks old saves of that map.** A save stores the level checksum and the line, side,
    sector and polyobject counts; any mismatch is a hard error (`src/p_saveg.cpp:931-944`).
12. **VR touches map interaction in a few places only (full list in §22).** The use ray can come from each hand
    (`src/playsim/p_map.cpp:6154-6190`), teleports flag a headset yaw reset
    (`src/playsim/p_teleport.cpp:198`, `:447`, `:642`), and `A_SetAngle` / `A_SetPitch` called on a VR player's own
    pawn return without doing anything (`src/playsim/p_actionfunctions.cpp:2907-2910`, `:2938-2941`);
    `A_SetRoll` does the same for any player's own pawn, VR or not (`:2967-2971`). §22.

---

## 2. Map formats and the load order

**Formats the loader accepts.**

| Format | How it is recognised | Loader | Citations |
|---|---|---|---|
| Doom binary | marker lump followed by `THINGS LINEDEFS SIDEDEFS VERTEXES [SEGS SSECTORS NODES] SECTORS [REJECT BLOCKMAP]`, no `BEHAVIOR` | `LoadLineDefs`, `LoadThings`; specials go through a translator (xlat) | `src/p_openmap.cpp:70-86`; `maploader.cpp:2948-2971`, `:3017-3018`, `:3026-3027` |
| Hexen binary | same lumps plus `BEHAVIOR` | `LoadLineDefs2`, `LoadThings2`; `maptype = MAPTYPE_HEXEN` | `p_openmap.cpp:83`, `:196`; `maploader.cpp:2948-2952`, `:3019-3020`, `:3028-3029` |
| UDMF | the lump after the marker is `TEXTMAP`; reads on to `ENDMAP`, picking up `ZNODES`, `BLOCKMAP`, `REJECT`, `DIALOGUE`, `BEHAVIOR` | `ParseTextMap`; `maptype = MAPTYPE_UDMF` | `p_openmap.cpp:175`, `:207-243`; `maploader.cpp:2976-2979`, `:3033` |
| Map as a file inside an archive | `maps/<name>.wad` (and `maps/<name>.map`, which is dead: see below) | same loaders on the embedded WAD | `p_openmap.cpp:142-145`, `:290-324` |
| Build `.map` | never: `P_IsBuildMap` returns false | — | `p_openmap.cpp:49-52` |

**Nodes.** Compressed nodes are tried first (`ZNOD`/`XNOD` in `ZNODES`; `ZGLN ZGL2 ZGL3 XGLN XGL2 XGL3` in the
GL node lump), then classic nodes (also the DeePBSP V4 form), then GL nodes, then the internal node builder
(`maploader.cpp:3050-3143`; `:785-796`). UDMF maps cannot use classic nodes (`maploader.cpp:3074`). A map
with no node lumps is fine: the engine builds them at load.

**Order of the load, as it matters to a modder** (`MapLoader::LoadLevel`, `maploader.cpp:2940` on):

1. `BEHAVIOR` is loaded if present (`maploader.cpp:2948-2952`, `:2854-2865`), else a line-special
   translator is picked: the map's MAPINFO `translator`, else `-xlat`, else the game default
   (`maploader.cpp:2955-2973`).
2. Compatibility flags for this map checksum are looked up (`maploader.cpp:2980`; §16.3).
3. FraggleScript in the map header is loaded (`maploader.cpp:2985`).
4. `LOADACS` libraries, then the MAPINFO `loadacs` lump, are loaded (`maploader.cpp:3002-3003`; §13).
5. Dialogue lumps are loaded (`maploader.cpp:3006`; §20).
6. Geometry and things are parsed (`maploader.cpp:3010-3034`).
7. **`PostProcessLevel`** runs every `LevelPostProcessor` (`maploader.cpp:3037`; §16).
8. Nodes are loaded or built (`maploader.cpp:3043-3171`).
9. Lines are grouped into sectors and `Plane_Align` slopes are set (`maploader.cpp:3179`, `:2780`); then
   slope things and `Plane_Copy` (`maploader.cpp:3198-3199`), 3D floors (`:3202`), things (`:3204`),
   `SpawnSpecials` (`:3226`) and polyobjects (`:3259`).

**Other map-side inputs** (brief, with lines):

- **Translators** for Doom-format specials are text files chosen as in step 1; UDMF namespaces `Doom`,
  `Heretic`, `Strife` load `xlat/doom_base.txt` and friends (`udmf.cpp:2521-2538`). A mod can ship its own
  and name it with MAPINFO `translator` (`g_mapinfo.cpp:1415`) or gameinfo `translator`
  (`src/gamedata/gi.cpp:407`).
- **EDATA** (Eternity ExtraData) is read when MAPINFO names a lump with `edata`
  (`g_mapinfo.cpp:1711-1716`; parser `src/maploader/edata.cpp:517-545`). Keys the parser accepts:
  `recordnum` (65), `tag` (71), `id` (77), `special` (83), `args` (99), `alpha` (113), `extflags` (119), `recordnum` (183), `flags` (189), `add` (195), `remove` (199), `damage` (228), `damagemod` (234), `damagemask` (240), `damageflags` (246), `add` (253), `remove` (258), `floorterrain` (289), `floorangle` (295), `flooroffsetx` (301), `flooroffsety` (307), `ceilingterrain` (313), `ceilingangle` (319), `ceilingoffsetx` (325), `ceilingoffsety` (331), `colormaptop` (337), `colormapbottom` (337), `colormapmid` (343), `overlayalpha` (356), `floor` (360), `ceiling` (367), `portalflags` (375), `floor` (380), `ceiling` (381), `recordnum` (420), `tid` (426), `type` (432), `args` (470), `height` (482), `options` (488), `linedef` (530), `mapthing` (534), `sector` (538).
- **FraggleScript** is loaded by `T_LoadScripts` (`src/playsim/fragglescript/t_load.cpp:288`) and runs
  through special 158 `FS_Execute` (`src/playsim/p_lnspec.cpp:2033-2039`).

---

## 3. UDMF in full

**Namespaces** (`udmf.cpp:2498-2562`):

| `namespace` value | Effect | Line |
|---|---|---|
| `zdoom`, `dsda`, `eternity` | full key set (`Zd`), specials used as written | 2503-2507 |
| `zdoomtranslated` | full key set (`Zdt`), specials run through the translator; dummy switches on | 2509-2511 |
| `vavoom` | `Va` subset, not translated | 2513-2515 |
| `hexen` | `Hx` subset, not translated | 2517-2519 |
| `doom` | `Dm`, translated with `xlat/doom_base.txt`; floor-drop on | 2521-2525 |
| `heretic` | `Ht`, translated with `xlat/heretic_base.txt` | 2527-2531 |
| `strife` | `St`, translated with `xlat/strife_base.txt` | 2533-2537 |
| anything else | a console message, then the defaults for the running game | 2539-2561 |

Each key is gated per namespace by `CHECK_N(...)` on the line after its `case` (`udmf.cpp:150`). A key the
namespace does not allow is skipped without error. The top-level block names are `thing`, `linedef`,
`sidedef`, `sector`, `vertex`; any other block is skipped (`udmf.cpp:2570-2621`). A map with no vertices,
sectors, linedefs or sidedefs is a fatal error (`udmf.cpp:2624-2627`).

**List method:** every `case NAME_x:` between the first and last line of each `Parse*` function. The number
in brackets is the parser line in `src/maploader/udmf.cpp`. Names are shown lower-case; UDMF keys are
case-insensitive names.

### 3.1 `vertex` (`ParseVertex`, `udmf.cpp:2336-2371`)

`x` (2348), `y` (2352), `zceiling` (2356), `zfloor` (2361).

`zfloor` and `zceiling` make vertex-height slopes on triangular sectors (§10).

### 3.2 `linedef` (`ParseLinedef`, `udmf.cpp:864-1254`): 70 keys

`v1` (890), `v2` (894), `special` (898), `id` (908), `sidefront` (913), `sideback` (917), `arg0` (921), `arg1` (922), `arg2` (923), `arg3` (924), `arg4` (925), `arg0str` (929), `arg1str` (934), `blocking` (939), `blockmonsters` (943), `twosided` (947), `dontpegtop` (951), `dontpegbottom` (955), `secret` (959), `blocksound` (963), `dontdraw` (967), `mapped` (971), `jumpover` (975), `blockfloaters` (980), `blocklandmonsters` (985), `translucent` (991), `transparent` (996), `passuse` (1001), `walking` (1015), `playercross` (1019), `playeruse` (1023), `playeruseback` (1027), `monstercross` (1031), `impact` (1035), `playerpush` (1039), `missilecross` (1043), `monsteruse` (1047), `monsterpush` (1051), `repeatspecial` (1055), `alpha` (1066), `renderstyle` (1070), `anycross` (1079), `monsteractivate` (1083), `blockplayers` (1087), `blockeverything` (1091), `zoneboundary` (1095), `clipmidtex` (1099), `wrapmidtex` (1103), `midtex3d` (1107), `checkswitchrange` (1111), `firstsideonly` (1115), `blockprojectiles` (1119), `blockuse` (1123), `blocksight` (1127), `blockhitscan` (1131), `locknumber` (1136), `midtex3dimpassible` (1141), `revealed` (1145), `automapstyle` (1149), `noskywalls` (1153), `drawfullheight` (1157), `moreids` (1161), `health` (1167), `damagespecial` (1171), `deathspecial` (1175), `healthgroup` (1179), `lm_sampledist` (1183), `lm_sampledist_top` (1184), `lm_sampledist_mid` (1185), `lm_sampledist_bot` (1186).

Groups: geometry and wiring (`v1 v2 sidefront sideback`), special and args (`special arg0..arg4 arg0str
arg1str id moreids locknumber`), activation (`playercross playeruse playeruseback monstercross monsteruse
impact playerpush monsterpush missilecross anycross monsteractivate repeatspecial firstsideonly
checkswitchrange passuse walking`), blocking (`blocking blockmonsters blockplayers blockeverything
blockfloaters blocklandmonsters blockprojectiles blockhitscan blockuse blocksight blocksound jumpover
midtex3d midtex3dimpassible`), look (`alpha renderstyle translucent transparent clipmidtex wrapmidtex
dontpegtop dontpegbottom noskywalls drawfullheight`), automap (`secret dontdraw mapped revealed
automapstyle`), destructible geometry (`health healthgroup damagespecial deathspecial`), lightmap sampling
(`lm_sampledist*`). `arg0str` becomes a named-script argument only for ACS specials, `arg1str` only for
thing specials (`udmf.cpp:1242-1249`).

### 3.3 `sidedef` (`ParseSidedef`, `udmf.cpp:1262-1629`): 77 keys

`offsetx` (1282), `offsety` (1286), `texturetop` (1290), `texturebottom` (1294), `texturemiddle` (1298), `sector` (1302), `offsetx_top` (1314), `offsety_top` (1318), `offsetx_mid` (1322), `offsety_mid` (1326), `offsetx_bottom` (1330), `offsety_bottom` (1334), `scalex_top` (1338), `scaley_top` (1342), `scalex_mid` (1346), `scaley_mid` (1350), `scalex_bottom` (1354), `scaley_bottom` (1358), `light` (1362), `lightabsolute` (1366), `light_top` (1370), `lightabsolute_top` (1374), `light_mid` (1378), `lightabsolute_mid` (1382), `light_bottom` (1386), `lightabsolute_bottom` (1390), `lightfog` (1394), `nofakecontrast` (1398), `smoothlighting` (1402), `wrapmidtex` (1406), `clipmidtex` (1410), `nodecals` (1414), `colorization_top` (1418), `colorization_mid` (1422), `colorization_bottom` (1426), `nogradient_top` (1430), `flipgradient_top` (1434), `clampgradient_top` (1438), `useowncolors_top` (1442), `uppercolor_top` (1447), `lowercolor_top` (1451), `nogradient_mid` (1455), `flipgradient_mid` (1459), `clampgradient_mid` (1463), `useowncolors_mid` (1467), `uppercolor_mid` (1473), `lowercolor_mid` (1477), `nogradient_bottom` (1481), `flipgradient_bottom` (1485), `clampgradient_bottom` (1489), `useowncolors_bottom` (1493), `uppercolor_bottom` (1498), `lowercolor_bottom` (1502), `coloradd_top` (1506), `coloradd_mid` (1510), `coloradd_bottom` (1514), `useowncoloradd_top` (1518), `useowncoloradd_mid` (1523), `useowncoloradd_bottom` (1528), `lm_sampledist` (1533), `lm_sampledist_top` (1534), `lm_sampledist_mid` (1535), `lm_sampledist_bot` (1536), `skew_top_type` (1541), `skew_middle_type` (1546), `skew_bottom_type` (1551), `skew_top` (1557), `skew_middle` (1562), `skew_bottom` (1567), `xscroll` (1572), `yscroll` (1575), `xscrolltop` (1578), `yscrolltop` (1581), `xscrollmid` (1584), `yscrollmid` (1587), `xscrollbottom` (1590), `yscrollbottom` (1593).

Groups: textures and base offsets, per-tier offsets and scales, light (`light*`, `lightabsolute*`,
`lightfog`, `nofakecontrast`, `smoothlighting`), per-tier gradient colours and additive colours,
`colorization_*`, texture skew (`skew_*`), and built-in wall scrollers (`xscroll*`, `yscroll*`), which become
scroller thinkers after load (`udmf.cpp:2659-2665`).

### 3.4 `sector` (`ParseSector`, `udmf.cpp:1637-2328`): 119 keys

`heightfloor` (1703), `heightceiling` (1707), `texturefloor` (1711), `textureceiling` (1715), `lightlevel` (1719), `special` (1723), `id` (1733), `xpanningfloor` (1745), `ypanningfloor` (1749), `xpanningceiling` (1753), `ypanningceiling` (1757), `xscalefloor` (1761), `yscalefloor` (1765), `xscaleceiling` (1769), `yscaleceiling` (1773), `rotationfloor` (1777), `rotationceiling` (1781), `lightfloor` (1785), `lightceiling` (1789), `alphafloor` (1793), `alphaceiling` (1797), `renderstylefloor` (1801), `renderstyleceiling` (1810), `lightfloorabsolute` (1819), `lightceilingabsolute` (1824), `gravity` (1829), `lightcolor` (1833), `fadecolor` (1837), `color_floor` (1841), `color_ceiling` (1845), `color_walltop` (1849), `color_wallbottom` (1853), `color_sprites` (1857), `coloradd_floor` (1861), `coloradd_ceiling` (1865), `coloradd_walls` (1869), `coloradd_sprites` (1873), `noskywalls` (1877), `colorization_floor` (1881), `colorization_ceiling` (1885), `desaturation` (1889), `fogdensity` (1893), `silent` (1897), `norespawn` (1901), `nofallingdamage` (1905), `dropactors` (1909), `soundsequence` (1913), `hidden` (1918), `waterzone` (1922), `floorplane_a` (1926), `floorplane_b` (1931), `floorplane_c` (1936), `floorplane_d` (1941), `ceilingplane_a` (1946), `ceilingplane_b` (1951), `ceilingplane_c` (1956), `ceilingplane_d` (1961), `damageamount` (1966), `damagetype` (1970), `damageinterval` (1974), `leakiness` (1979), `damageterraineffect` (1983), `damagehazard` (1987), `hurtmonsters` (1991), `harminair` (1995), `floorterrain` (1999), `ceilingterrain` (2003), `floor_reflect` (2007), `ceiling_reflect` (2011), `floorglowcolor` (2015), `floorglowheight` (2019), `ceilingglowcolor` (2023), `ceilingglowheight` (2027), `noattack` (2031), `moreids` (2035), `portal_ceil_blocksound` (2041), `portal_ceil_disabled` (2045), `portal_ceil_nopass` (2049), `portal_ceil_norender` (2053), `portal_ceil_overlaytype` (2057), `portal_floor_blocksound` (2062), `portal_floor_disabled` (2066), `portal_floor_nopass` (2070), `portal_floor_norender` (2074), `portal_floor_overlaytype` (2078), `scroll_ceil_x` (2083), `xscrollceiling` (2087), `scroll_ceil_y` (2091), `yscrollceiling` (2095), `scrollceilingmode` (2099), `scroll_ceil_type` (2103), `scroll_floor_x` (2113), `xscrollfloor` (2117), `scroll_floor_y` (2121), `yscrollfloor` (2125), `scrollfloormode` (2129), `scroll_floor_type` (2133), `colormap` (2143), `frictionfactor` (2147), `movefactor` (2151), `skyfloor` (2155), `skyfloor2` (2159), `skyceiling` (2163), `skyceiling2` (2167), `xthrust` (2171), `ythrust` (2175), `thrustgroup` (2179), `thrustlocation` (2183), `portal_ceil_useglobaltex` (2188), `portal_floor_useglobaltex` (2189), `healthfloor` (2191), `healthceiling` (2195), `health3d` (2199), `healthfloorgroup` (2203), `healthceilinggroup` (2207), `health3dgroup` (2211), `lm_sampledist_floor` (2215), `lm_sampledist_ceiling` (2216), `lm_dynamic` (2217).

Groups: heights, textures, light, special, tags (`id`, `moreids`); plane texture transform (`x/ypanning*`,
`x/yscale*`, `rotation*`); plane light, alpha, render style, glow, reflection; colour and fog (`lightcolor
fadecolor desaturation fogdensity color_* coloradd_* colorization_* colormap`); **plane equations**
(`floorplane_a..d`, `ceilingplane_a..d`, `udmf.cpp:1926-1965`); damage (`damageamount damagetype
damageinterval leakiness damageterraineffect damagehazard hurtmonsters harminair`); physics (`gravity
frictionfactor movefactor xthrust ythrust thrustgroup thrustlocation`); flags (`silent norespawn
nofallingdamage dropactors hidden waterzone noattack noskywalls`); terrain overrides (`floorterrain
ceilingterrain`); sector portal switches (`portal_*`); scrollers (`scroll_*`, `x/yscroll*`,
`scroll*mode`); skies (`skyfloor skyceiling skyfloor2 skyceiling2`); health (`health*`); lightmaps (`lm_*`).
If `damageamount` is left 0 the other damage keys are cleared (`udmf.cpp:2243-2251`).

### 3.5 `thing` (`ParseThing`, `udmf.cpp:511-856`): 84 keys

`id` (527), `x` (531), `y` (535), `height` (539), `angle` (543), `type` (547), `conversation` (552), `special` (557), `gravity` (562), `arg0` (567), `arg1` (568), `arg2` (569), `arg3` (570), `arg4` (571), `arg0str` (576), `arg1str` (582), `skill1` (587), `skill2` (588), `skill3` (589), `skill4` (590), `skill5` (591), `skill6` (592), `skill7` (593), `skill8` (594), `skill9` (595), `skill10` (596), `skill11` (597), `skill12` (598), `skill13` (599), `skill14` (600), `skill15` (601), `skill16` (602), `class1` (607), `class2` (608), `class3` (609), `class4` (610), `class5` (611), `class6` (612), `class7` (613), `class8` (614), `class9` (615), `class10` (616), `class11` (617), `class12` (618), `class13` (619), `class14` (620), `class15` (621), `class16` (622), `ambush` (628), `dormant` (632), `single` (637), `coop` (641), `dm` (645), `translucent` (649), `invisible` (654), `friend` (659), `strifeally` (664), `standing` (669), `countsecret` (674), `nocount` (679), `floatbobphase` (684), `renderstyle` (689), `alpha` (753), `fillcolor` (757), `health` (761), `score` (765), `pitch` (769), `roll` (773), `scalex` (777), `scaley` (781), `scale` (785), `friendlyseeblocks` (789), `light_softshadowradius` (794), `light_linearity` (795), `light_noshadowmap` (796), `light_dontlightactors` (797), `light_dontlightmap` (798), `light_shadowminquality` (799), `lm_suncolor` (800), `lm_sunintensity` (801), `lm_sampledist` (802), `lm_bounce` (803), `lm_ao` (804), `lm_dynamic` (805).

`renderstyle` takes one of these strings (`udmf.cpp:689-750`): `none` (694), `normal` (697), `fuzzy` (700), `soultrans` (703), `optfuzzy` (706), `stencil` (709), `addstencil` (712), `translucent` (715), `add` (718), `additive` (719), `shaded` (722), `addshaded` (725), `translucentstencil` (728), `shadow` (731), `subtract` (734), `subtractive` (735), `colorblend` (738), `coloradd` (741), `multiply` (744).

Groups: placement (`x y height angle pitch roll`), identity (`type id conversation`), special
(`special arg0..arg4 arg0str arg1str`), filters (`skill1..16 class1..16 single coop dm`), flags (`ambush
dormant friend strifeally standing countsecret nocount invisible translucent`), look (`renderstyle alpha
fillcolor scale scalex scaley floatbobphase`), stats (`health score gravity friendlyseeblocks`), dynamic
light and lightmap keys (`light_*`, `lm_*`).

### 3.6 User keys (`user_*`)

| Block | Where the value goes | How a mod reads it | Citations |
|---|---|---|---|
| `thing` | written straight into the spawned actor's same-named, non-native, non-private scalar field | declare the field on the actor class | `udmf.cpp:810-817`; `maploader.cpp:1247-1281` |
| `linedef` | per-line key store (namespaces `zdoom`, `zdoomtranslated`) | `Line.GetUDMFInt/Float/String('user_x')` | `udmf.cpp:1197-1200`; `mapdata.zs:243-254` |
| `sidedef` | per-side key store | `Side.GetUDMF*` | `udmf.cpp:1602-1605`; `mapdata.zs:150-161` |
| `sector` | per-sector key store | `Sector.GetUDMF*` | `udmf.cpp:2226-2229`; `mapdata.zs:619-630` |

The level-wide getters are `Level.GetUDMFInt/Float/String(type, index, key)` (`doombase.zs:486-488`;
natives `udmf.cpp:374-423`). The enum has no thing entry (`doombase.zs:407-413`). A missing key returns 0
or an empty string (`udmf.cpp:388`, `:405`, `:422`).

```
// TEXTMAP (namespace = "zdoom";)
sector { heightfloor = 0; heightceiling = 128; texturefloor = "FLAT1"; textureceiling = "FLAT1";
         user_rszone = 3; }

// ZScript
class RSZoneWatcher : EventHandler
{
    override void WorldLoaded(WorldEvent e)
    {
        for (int i = 0; i < Level.Sectors.Size(); i++)
        {
            if (Level.Sectors[i].GetUDMFInt('user_rszone') == 3)
                Level.Sectors[i].SetLightLevel(96);
        }
    }
}
```

(`WorldLoaded` is declared at `wadsrc/static/zscript/events.zs:160`.)

**Gotcha.** User keys exist only in UDMF maps in the two ZDoom namespaces. In a Doom- or Hexen-format map
every getter returns 0.

---

## 4. Line specials

### 4.1 The table

**List method.** `grep -n 'FUNC(' src/playsim/p_lnspec.cpp` gives 238 hits: the macro at `p_lnspec.cpp:75` and 237
handler bodies (`LS_NOP` plus 236 others). `LineSpecials[]` (`p_lnspec.cpp:3590-3878`) has 285 slots,
numbers 0 to 284. `src/playsim/actionspecials.h` has 262 `DEFINE_SPECIAL` lines; one of them, 301
`Line_QuickPortal`, is past the end of the table. The tables below join the three. "Script args" is the
min-max pair from `actionspecials.h`; it is what the ZScript and DECORATE compilers enforce.
`P_ExecuteSpecial` ignores any number outside the table (`p_lnspec.cpp:3991-4005`).

**Doors** (10)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 10 | `Door_Close` | 2-3 | 252 | 3602 |
| 11 | `Door_Open` | 2-3 | 258 | 3603 |
| 12 | `Door_Raise` | 3-4 | 264 | 3604 |
| 13 | `Door_LockedRaise` | 4-5 | 270 | 3605 |
| 14 | `Door_Animated` | 4 | 301 | 3606 |
| 105 | `Door_WaitRaise` | 4-5 | 289 | 3697 |
| 106 | `Door_WaitClose` | 4-5 | 295 | 3698 |
| 202 | `Generic_Door` | 5 | 316 | 3794 |
| 249 | `Door_CloseWaitOpen` | 3-4 | 283 | 3841 |
| 274 | `Door_AnimatedClose` | 4 | 310 | 3867 |

**Floors, stairs, pillars, elevators, platforms** (65)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 20 | `Floor_LowerByValue` | 3-4 | 347 | 3612 |
| 21 | `Floor_LowerToLowest` | 2-3 | 353 | 3613 |
| 22 | `Floor_LowerToNearest` | 2-3 | 371 | 3614 |
| 23 | `Floor_RaiseByValue` | 3-5 | 377 | 3615 |
| 24 | `Floor_RaiseToHighest` | 2-5 | 383 | 3616 |
| 25 | `Floor_RaiseToNearest` | 2-4 | 389 | 3617 |
| 26 | `Stairs_BuildDown` | 5 | 587 | 3618 |
| 27 | `Stairs_BuildUp` | 5 | 594 | 3619 |
| 28 | `Floor_RaiseAndCrush` | 3-4 | 402 | 3620 |
| 29 | `Pillar_Build` | 3 | 665 | 3621 |
| 30 | `Pillar_Open` | 4 | 677 | 3622 |
| 31 | `Stairs_BuildDownSync` | 4 | 601 | 3623 |
| 32 | `Stairs_BuildUpSync` | 4 | 608 | 3624 |
| 35 | `Floor_RaiseByValueTimes8` | 3-5 | 414 | 3627 |
| 36 | `Floor_LowerByValueTimes8` | 3-4 | 420 | 3628 |
| 37 | `Floor_MoveToValue` | 3-4 | 457 | 3629 |
| 46 | `Floor_CrushStop` | 1 | 426 | 3638 |
| 60 | `Plat_PerpetualRaise` | 3 | 951 | 3652 |
| 61 | `Plat_Stop` | 1-2 | 963 | 3653 |
| 62 | `Plat_DownWaitUpStay` | 3 | 983 | 3654 |
| 63 | `Plat_DownByValue` | 4 | 997 | 3655 |
| 64 | `Plat_UpWaitDownStay` | 3 | 1009 | 3656 |
| 65 | `Plat_UpByValue` | 4 | 1003 | 3657 |
| 66 | `Floor_LowerInstant` | 3-4 | 432 | 3658 |
| 67 | `Floor_RaiseInstant` | 3-5 | 438 | 3659 |
| 68 | `Floor_MoveToValueTimes8` | 4-5 | 450 | 3660 |
| 94 | `Pillar_BuildAndCrush` | 4-5 | 671 | 3686 |
| 95 | `FloorAndCeiling_LowerByValue` | 3 | 2043 | 3687 |
| 96 | `FloorAndCeiling_RaiseByValue` | 3 | 2049 | 3688 |
| 99 | `Floor_RaiseAndCrushDoom` | 3-4 | 408 | 3691 |
| 138 | `Floor_Waggle` | 5 | 513 | 3730 |
| 172 | `Plat_UpNearestWaitDownStay` | 3 | 1015 | 3764 |
| 200 | `Generic_Floor` | 5 | 543 | 3792 |
| 203 | `Generic_Lift` | 5 | 1055 | 3795 |
| 204 | `Generic_Stairs` | 5 | 651 | 3796 |
| 206 | `Plat_DownWaitUpStayLip` | 4-5 | 989 | 3798 |
| 207 | `Plat_PerpetualRaiseLip` | 4 | 957 | 3799 |
| 217 | `Stairs_BuildUpDoom` | 5 | 615 | 3809 |
| 228 | `Plat_RaiseAndStayTx0` | 2-3 | 1021 | 3820 |
| 230 | `Plat_UpByValueStayTx` | 3 | 1043 | 3822 |
| 231 | `Plat_ToggleCeiling` | 1 | 1049 | 3823 |
| 235 | `Floor_TransferTrigger` | 1 | 525 | 3827 |
| 236 | `Floor_TransferNumeric` | 1 | 531 | 3828 |
| 238 | `Floor_RaiseToLowestCeiling` | 2-4 | 471 | 3830 |
| 239 | `Floor_RaiseByValueTxTy` | 3 | 501 | 3831 |
| 240 | `Floor_RaiseByTexture` | 2-4 | 483 | 3832 |
| 241 | `Floor_LowerToLowestTxTy` | 2 | 507 | 3833 |
| 242 | `Floor_LowerToHighest` | 3-4 | 359 | 3834 |
| 245 | `Elevator_RaiseToNearest` | 2 | 2076 | 3837 |
| 246 | `Elevator_MoveToFloor` | 2 | 2070 | 3838 |
| 247 | `Elevator_LowerToNearest` | 2 | 2082 | 3839 |
| 250 | `Floor_Donut` | 3 | 537 | 3842 |
| 251 | `FloorAndCeiling_LowerRaise` | 3-4 | 2055 | 3843 |
| 256 | `Floor_LowerToHighestEE` | 2-3 | 365 | 3849 |
| 257 | `Floor_RaiseToLowest` | 1-3 | 395 | 3850 |
| 258 | `Floor_LowerToLowestCeiling` | 2-3 | 477 | 3851 |
| 259 | `Floor_RaiseToCeiling` | 2-4 | 495 | 3852 |
| 260 | `Floor_ToCeilingInstant` | 1-3 | 444 | 3853 |
| 261 | `Floor_LowerByTexture` | 2-3 | 489 | 3854 |
| 270 | `Stairs_BuildDownDoom` | 5 | 629 | 3863 |
| 271 | `Stairs_BuildUpDoomSync` | 4 | 643 | 3864 |
| 272 | `Stairs_BuildDownDoomSync` | 4 | 636 | 3865 |
| 273 | `Stairs_BuildUpDoomCrush` | 5 | 622 | 3866 |
| 275 | `Floor_Stop` | 1 | 580 | 3868 |
| 279 | `Floor_MoveToValueAndCrush` | 4-5 | 464 | 3872 |

**Ceilings and crushers** (38)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 38 | `Ceiling_Waggle` | 5 | 519 | 3630 |
| 40 | `Ceiling_LowerByValue` | 3-5 | 683 | 3632 |
| 41 | `Ceiling_RaiseByValue` | 3-4 | 689 | 3633 |
| 42 | `Ceiling_CrushAndRaise` | 3-4 | 707 | 3634 |
| 43 | `Ceiling_LowerAndCrush` | 3-4 | 713 | 3635 |
| 44 | `Ceiling_CrushStop` | 1-2 | 725 | 3636 |
| 45 | `Ceiling_CrushRaiseAndStay` | 3-4 | 744 | 3637 |
| 47 | `Ceiling_MoveToValue` | 3-5 | 757 | 3639 |
| 69 | `Ceiling_MoveToValueTimes8` | 4-5 | 750 | 3661 |
| 97 | `Ceiling_LowerAndCrushDist` | 3-5 | 719 | 3689 |
| 104 | `Ceiling_CrushAndRaiseSilentDist` | 3-5 | 819 | 3696 |
| 168 | `Ceiling_CrushAndRaiseDist` | 3-5 | 807 | 3760 |
| 169 | `Generic_Crusher2` | 5 | 936 | 3761 |
| 192 | `Ceiling_LowerToHighestFloor` | 2-4 | 771 | 3784 |
| 193 | `Ceiling_LowerInstant` | 3-5 | 777 | 3785 |
| 194 | `Ceiling_RaiseInstant` | 3-4 | 783 | 3786 |
| 195 | `Ceiling_CrushRaiseAndStayA` | 4-5 | 789 | 3787 |
| 196 | `Ceiling_CrushAndRaiseA` | 4-5 | 801 | 3788 |
| 197 | `Ceiling_CrushAndRaiseSilentA` | 4-5 | 813 | 3789 |
| 198 | `Ceiling_RaiseByValueTimes8` | 3-4 | 701 | 3790 |
| 199 | `Ceiling_LowerByValueTimes8` | 3-5 | 695 | 3791 |
| 201 | `Generic_Ceiling` | 5 | 898 | 3793 |
| 205 | `Generic_Crusher` | 5 | 929 | 3797 |
| 252 | `Ceiling_RaiseToNearest` | 2-3 | 825 | 3844 |
| 253 | `Ceiling_LowerToLowest` | 2-4 | 855 | 3845 |
| 254 | `Ceiling_LowerToFloor` | 2-4 | 879 | 3846 |
| 255 | `Ceiling_CrushRaiseAndStaySilA` | 4-5 | 795 | 3847 |
| 262 | `Ceiling_RaiseToHighest` | 2-3 | 831 | 3855 |
| 263 | `Ceiling_ToHighestInstant` | 1-3 | 867 | 3856 |
| 264 | `Ceiling_LowerToNearest` | 2-4 | 861 | 3857 |
| 265 | `Ceiling_RaiseToLowest` | 2-3 | 837 | 3858 |
| 266 | `Ceiling_RaiseToHighestFloor` | 2-3 | 843 | 3859 |
| 267 | `Ceiling_ToFloorInstant` | 1-3 | 873 | 3860 |
| 268 | `Ceiling_RaiseByTexture` | 2-3 | 849 | 3861 |
| 269 | `Ceiling_LowerByTexture` | 2-4 | 885 | 3862 |
| 276 | `Ceiling_Stop` | 1 | 891 | 3869 |
| 280 | `Ceiling_MoveToValueAndCrush` | 4-5 | 764 | 3873 |
| 284 | `Generic_CrusherDist` | 5 | 944 | 3877 |

**Sector lighting** (12)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 109 | `Light_ForceLightning` | 1 | 2088 | 3701 |
| 110 | `Light_RaiseByValue` | 2 | 2095 | 3702 |
| 111 | `Light_LowerByValue` | 2 | 2102 | 3703 |
| 112 | `Light_ChangeToValue` | 2 | 2109 | 3704 |
| 113 | `Light_Fade` | 3 | 2116 | 3705 |
| 114 | `Light_Glow` | 4 | 2123 | 3706 |
| 115 | `Light_Flicker` | 3 | 2130 | 3707 |
| 116 | `Light_Strobe` | 5 | 2137 | 3708 |
| 117 | `Light_Stop` | 1 | 2165 | 3709 |
| 232 | `Light_StrobeDoom` | 3 | 2144 | 3824 |
| 233 | `Light_MinNeighbor` | 1 | 2151 | 3825 |
| 234 | `Light_MaxNeighbor` | 1 | 2158 | 3826 |

**Polyobjects** (16)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 2 | `Polyobj_RotateLeft` | 3 | 142 | 3594 |
| 3 | `Polyobj_RotateRight` | 3 | 148 | 3595 |
| 4 | `Polyobj_Move` | 4 | 154 | 3596 |
| 6 | `Polyobj_MoveTimes8` | 4 | 160 | 3598 |
| 7 | `Polyobj_DoorSwing` | 4 | 181 | 3599 |
| 8 | `Polyobj_DoorSlide` | 5 | 187 | 3600 |
| 59 | `Polyobj_OR_MoveToSpot` | 3 | 223 | 3651 |
| 86 | `Polyobj_MoveToSpot` | 3 | 172 | 3678 |
| 87 | `Polyobj_Stop` | 1 | 232 | 3679 |
| 88 | `Polyobj_MoveTo` | 4 | 166 | 3680 |
| 89 | `Polyobj_OR_MoveTo` | 4 | 217 | 3681 |
| 90 | `Polyobj_OR_RotateLeft` | 3 | 193 | 3682 |
| 91 | `Polyobj_OR_RotateRight` | 3 | 199 | 3683 |
| 92 | `Polyobj_OR_Move` | 4 | 205 | 3684 |
| 93 | `Polyobj_OR_MoveTimes8` | 4 | 211 | 3685 |
| 283 | `Polyobj_StopSound` | 1 | 238 | 3876 |

**Teleports (within the map)** (8)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 39 | `Teleport_ZombieChanger` | 2 | 1172 | 3631 |
| 70 | `Teleport` | 1-3 | 1120 | 3662 |
| 71 | `Teleport_NoFog` | 1-4 | 1142 | 3663 |
| 76 | `TeleportOther` | 3 | 1185 | 3668 |
| 77 | `TeleportGroup` | 5 | 1191 | 3669 |
| 78 | `TeleportInSector` | 4-5 | 1197 | 3670 |
| 154 | `Teleport_NoStop` | 2-3 | 1131 | 3746 |
| 215 | `Teleport_Line` | 2-3 | 1214 | 3807 |

**Level flow** (6)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 15 | `Autosave` | 0 | 3182 | 3607 |
| 74 | `Teleport_NewMap` | 2-3 | 1104 | 3666 |
| 75 | `Teleport_EndGame` | 0 | 1203 | 3667 |
| 179 | `ChangeSkill` | 1 | 3192 | 3771 |
| 243 | `Exit_Normal` | 1 | 1082 | 3835 |
| 244 | `Exit_Secret` | 1 | 1093 | 3836 |

**ACS and FraggleScript** (8)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 80 | `ACS_Execute` | 1-5 | 1925 | 3672 |
| 81 | `ACS_Suspend` | 2 | 2001 | 3673 |
| 82 | `ACS_Terminate` | 2 | 2014 | 3674 |
| 83 | `ACS_LockedExecute` | 5 | 1971 | 3675 |
| 84 | `ACS_ExecuteWithResult` | 1-5 | 1989 | 3676 |
| 85 | `ACS_LockedExecuteDoor` | 5 | 1980 | 3677 |
| 158 | `FS_Execute` | 1-4 | 2033 | 3750 |
| 226 | `ACS_ExecuteAlways` | 1-5 | 1948 | 3818 |

**Things, players, damage, camera, misc** (33)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 17 | `Thing_Raise` | 1-2 | 1778 | 3609 |
| 18 | `StartConversation` | 1-2 | 3389 | 3610 |
| 19 | `Thing_Stop` | 1 | 1800 | 3611 |
| 49 | `GlassBreak` | 0-1 | 3304 | 3641 |
| 72 | `ThrustThing` | 2-4 | 1234 | 3664 |
| 73 | `DamageThing` | 1-2 | 1350 | 3665 |
| 79 | `Thing_SetConversation` | 2 | 3428 | 3671 |
| 119 | `Thing_Damage` | 2-3 | 1563 | 3711 |
| 120 | `Radius_Quake` | 5 | 2172 | 3712 |
| 125 | `Thing_Move` | 2-3 | 1869 | 3717 |
| 127 | `Thing_SetSpecial` | 5 | 1292 | 3719 |
| 128 | `ThrustThingZ` | 4 | 1258 | 3720 |
| 129 | `UsePuzzleItem` | 2-5 | 2178 | 3721 |
| 130 | `Thing_Activate` | 1 | 1440 | 3722 |
| 131 | `Thing_Deactivate` | 1 | 1470 | 3723 |
| 132 | `Thing_Remove` | 1 | 1500 | 3724 |
| 133 | `Thing_Destroy` | 1-3 | 1525 | 3725 |
| 134 | `Thing_Projectile` | 5 | 1570 | 3726 |
| 135 | `Thing_Spawn` | 3-4 | 1760 | 3727 |
| 136 | `Thing_ProjectileGravity` | 5 | 1577 | 3728 |
| 137 | `Thing_SpawnNoFog` | 3-4 | 1766 | 3729 |
| 139 | `Thing_SpawnFacing` | 2-4 | 1772 | 3731 |
| 173 | `NoiseAlert` | 2 | 3205 | 3765 |
| 174 | `SendToCommunicator` | 4 | 3238 | 3766 |
| 175 | `Thing_ProjectileIntercept` | 5 | 1753 | 3767 |
| 176 | `Thing_ChangeTID` | 2 | 1323 | 3768 |
| 177 | `Thing_Hate` | 2-3 | 1584 | 3769 |
| 178 | `Thing_ProjectileAimed` | 4-5 | 1747 | 3770 |
| 180 | `Thing_SetTranslation` | 2 | 1880 | 3772 |
| 191 | `SetPlayerProperty` | 3 | 2938 | 3783 |
| 229 | `Thing_SetGoal` | 3-4 | 1830 | 3821 |
| 237 | `ChangeCamera` | 3 | 2844 | 3829 |
| 248 | `HealThing` | 1-2 | 1381 | 3840 |

**Scrollers, pushers, friction, gravity, damage** (10)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 52 | `Scroll_Wall` | 5 | 2337 | 3644 |
| 214 | `Sector_SetDamage` | 3-5 | 2392 | 3806 |
| 216 | `Sector_SetGravity` | 3 | 2430 | 3808 |
| 218 | `Sector_SetWind` | 4 | 2250 | 3810 |
| 219 | `Sector_SetFriction` | 2 | 2270 | 3811 |
| 220 | `Sector_SetCurrent` | 4 | 2260 | 3812 |
| 221 | `Scroll_Texture_Both` | 5 | 2312 | 3813 |
| 223 | `Scroll_Floor` | 4 | 2351 | 3815 |
| 224 | `Scroll_Ceiling` | 4 | 2376 | 3816 |
| 227 | `PointPush_SetForce` | not callable (-1) | 2386 | 3819 |

**Sector properties and looks** (18)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 51 | `Sector_SetLink` | 4 | 2294 | 3643 |
| 54 | `Sector_ChangeFlags` | 3 | 2225 | 3646 |
| 98 | `Sector_SetTranslucent` | 3-4 | 2277 | 3690 |
| 140 | `Sector_ChangeSound` | 2 | 2206 | 3732 |
| 151 | `Sector_SetHealth` | 3 | 3556 | 3743 |
| 157 | `SetGlobalFogParameter` | 2 | 3481 | 3749 |
| 159 | `Sector_SetPlaneReflection` | 3 | 3464 | 3751 |
| 170 | `Sector_SetCeilingScale2` | 3 | 2572 | 3762 |
| 171 | `Sector_SetFloorScale2` | 3 | 2550 | 3763 |
| 185 | `Sector_SetRotation` | 3 | 2594 | 3777 |
| 186 | `Sector_SetCeilingPanning` | 5 | 2472 | 3778 |
| 187 | `Sector_SetFloorPanning` | 5 | 2488 | 3779 |
| 188 | `Sector_SetCeilingScale` | 5 | 2527 | 3780 |
| 189 | `Sector_SetFloorScale` | 5 | 2504 | 3781 |
| 212 | `Sector_SetColor` | 4-5 | 2447 | 3804 |
| 213 | `Sector_SetFade` | 4 | 2460 | 3805 |
| 277 | `Sector_SetFloorGlow` | 5 | 3503 | 3870 |
| 278 | `Sector_SetCeilingGlow` | 5 | 3520 | 3871 |

**Line properties** (12)

| # | Name | Script args min-max | `FUNC` line | Table line |
|---|---|---|---|---|
| 33 | `ForceField` | 0 | 3276 | 3625 |
| 34 | `ClearForceField` | 1 | 3287 | 3626 |
| 53 | `Line_SetTextureOffset` | 5 | 2638 | 3645 |
| 55 | `Line_SetBlocking` | 3 | 2747 | 3647 |
| 56 | `Line_SetTextureScale` | 5 | 2693 | 3648 |
| 107 | `Line_SetPortalTarget` | 2 | 3458 | 3699 |
| 150 | `Line_SetHealth` | 2 | 3537 | 3742 |
| 183 | `Line_AlignCeiling` | 2 | 2610 | 3775 |
| 184 | `Line_AlignFloor` | 2 | 2624 | 3776 |
| 208 | `TranslucentLine` | 2-3 | 3157 | 3800 |
| 281 | `Line_SetAutomapFlags` | 3 | 2793 | 3874 |
| 282 | `Line_SetAutomapStyle` | 2 | 2826 | 3875 |

**Load-time only (table entry is `LS_NOP`; the map loader reads the line)** (26)

| # | Name | `actionspecials.h` line | Table line |
|---|---|---|---|
| 1 | `Polyobj_StartLine` | 2 | 3593 |
| 5 | `Polyobj_ExplicitLine` | 6 | 3597 |
| 9 | `Line_Horizon` | 10 | 3601 |
| 16 | `Transfer_WallLight` | 17 | 3608 |
| 48 | `Sector_Attach3dMidtex` | 49 | 3640 |
| 50 | `ExtraFloor_LightOnly` | 51 | 3642 |
| 57 | `Sector_SetPortal` | 58 | 3649 |
| 58 | `Sector_CopyScroller` | 59 | 3650 |
| 100 | `Scroll_Texture_Left` | 101 | 3692 |
| 101 | `Scroll_Texture_Right` | 102 | 3693 |
| 102 | `Scroll_Texture_Up` | 103 | 3694 |
| 103 | `Scroll_Texture_Down` | 104 | 3695 |
| 118 | `Plane_Copy` | 119 | 3710 |
| 121 | `Line_SetIdentification` | 122 | 3713 |
| 156 | `Line_SetPortal` | 146 | 3748 |
| 160 | `Sector_Set3DFloor` | 154 | 3752 |
| 161 | `Sector_SetContents` | 155 | 3753 |
| 181 | `Plane_Align` | 171 | 3773 |
| 182 | `Line_Mirror` | 172 | 3774 |
| 190 | `Static_Init` | 180 | 3782 |
| 209 | `Transfer_Heights` | 199 | 3801 |
| 210 | `Transfer_FloorLight` | 200 | 3802 |
| 211 | `Transfer_CeilingLight` | 201 | 3803 |
| 222 | `Scroll_Texture_Model` | 212 | 3814 |
| 225 | `Scroll_Texture_Offsets` | 215 | 3817 |
| 301 | `Line_QuickPortal` | 277 | none (past the table end) |

**Unnamed or reserved numbers** (24): 0 (3592), 108 (3700), 122 (3714), 123 (3715), 124 (3716), 126 (3718), 141 (3733), 142 (3734), 143 (3735), 144 (3736), 145 (3737), 146 (3738), 147 (3739), 148 (3740), 149 (3741), 152 (3744), 153 (3745), 155 (3747), 162 (3754), 163 (3755), 164 (3756), 165 (3757), 166 (3758), 167 (3759). All are `LS_NOP` (table line in brackets).

Notes on the table:

- `PointPush_SetForce` (227) has a handler that returns false and a minimum of -1 (`p_lnspec.cpp:2386-2390`);
  its real work is done at load (`specials.cpp:1192`).
- `Line_QuickPortal` (301) has no slot. The loader handles it with `Line_SetPortal`
  (`specials.cpp:786-789`).
- `Teleport` is reachable in ZScript as `TeleportSpecial`, because `Actor` has its own `Teleport` method
  (`p_lnspec.cpp:3974-3980`; `codegen_doom.cpp:458-459`).

### 4.2 How script runs a special

| Way | Declared | Activator | Line passed | Notes |
|---|---|---|---|---|
| `Level.ExecuteSpecial(special, activator, linedef, lineside, a1..a5)` | `doombase.zs:489`; native `p_lnspec.cpp:4013-4027` | any actor or null | any `Line` or null | the full form; `play` scope |
| `Door_Open(tag, speed)` and every other name, as a function | `codegen_doom.cpp:450-489` | `self` inside an actor method, else null (`:485`) | always null (`codegen_doom.cpp:600-603`) | argument count checked against min-max at compile time (`:471-483`) |
| `A_CallSpecial(special, a1..a5)` | `wadsrc/static/zscript/actors/actor.zs:1184-1187` | `self` | null | thin wrapper over `Level.ExecuteSpecial` |
| A special name as a DECORATE state action | `thingdef_states.cpp:55-92` | the state's actor | null | DECORATE only |
| `Line.Activate(activator, side, type)` | `mapdata.zs:239`; native `src/playsim/p_spec.cpp:219-226` | given | the line itself | runs the line's own special through the normal activation tests (`p_spec.cpp:162-197`): fires `WorldLinePreActivated`, honours `ML_REPEAT_SPECIAL`, flips the switch texture |
| `Line.RemoteActivate(activator, side, type, pos)` | `mapdata.zs:240`; `p_spec.cpp:228-239` | given | the line | same, with an explicit position for range tests |
| `Actor.A_SetSpecial(spec, a0..a4)` then the actor's own trigger | `actor.zs:1051-1058`; `ActivateSpecial` at `actor.zs:703` | — | — | sets the special an actor fires on death, pickup or use |
| MAPINFO `specialaction = "Class", "Special", args` | `g_mapinfo.cpp:1297-1320` | — | — | runs when the last monster of that class dies; rejects min -1 specials (`:1309`) |
| ACS `SpecialName(args)` | bytecode | script activator | activation line | §13 |

`SPAC_*` activation bits for `Line.activation` and `Line.Activate` are in
`wadsrc/static/zscript/constants.zs:1267-1282`.

```
// ZScript, inside an actor: open every door tagged 12, then lower floor 13 by 64 at speed 16.
Door_Open(12, 32);
Floor_LowerByValue(13, 16, 64);

// ZScript, from an EventHandler (no self): pass the activator yourself.
Level.ExecuteSpecial(Door_Open, players[consoleplayer].mo, null, false, 12, 32);

// Press a switch line the way a player would, front side.
Level.Lines[40].Activate(players[0].mo, Line.front, SPAC_Use);
```

**Gotchas.**
- A special called by name gets a null line. Specials that use the line when the tag is 0 (doors on the
  line's back sector, for one) need `Level.ExecuteSpecial` with a real `Line`.
- `consoleplayer` in play code desyncs a netgame; see `22_NETPLAY_SYNC` when it exists. The example uses it
  only to show the call shape.
- A successful non-repeatable activation through `Line.Activate` clears the line's special
  (`p_spec.cpp:186-188`). `Level.ExecuteSpecial` does not touch the line.

### 4.3 Load-time specials: WALL at runtime

The 25 named `LS_NOP` specials (last table above) are read by the loader only. The handlers that do the
real work: `Transfer_Heights` `specials.cpp:692`, `Transfer_FloorLight` `:734`, `Transfer_CeilingLight`
`:740`, `Transfer_WallLight` `:746`, `Sector_Attach3dMidtex` `:750`, `Sector_SetPortal` `:761`,
`Line_SetPortal` and `Line_QuickPortal` `:786-787`, `Static_Init` `:814`, `Sector_SetContents` `:941`,
`ExtraFloor_LightOnly` `:1032`, `Sector_Set3DFloor` `:1038`, `Sector_CopyScroller` `:1241`,
`Scroll_Texture_Model` `:1379`, `Scroll_Texture_Offsets` `:1397`, `Scroll_Texture_Left/Right/Up/Down`
`:1427-1449`, `Plane_Align` `slopes.cpp:526`, `Plane_Copy` `slopes.cpp:562`, `Line_Mirror` and
`Line_Horizon` in the renderer (`src/rendering/hwrenderer/scene/hw_walls.cpp:1346`, `:2211`). Polyobject
start lines and `Line_SetIdentification` are also load-only. `Line_Mirror` and `Line_Horizon` are the two
whose number is read live from `Line.special` rather than consumed at load: the playsim also tests
`Line_Horizon` when a missile or bouncer hits the line (`src/playsim/p_mobj.cpp:1620`,
`src/playsim/p_map.cpp:3626`) and when a hitscan puff or decal would land on it (`p_map.cpp:4951-4975`).
Nothing under `src/maploader` names either special, so the loader never clears the number. Calling them is
still a no-op; assigning the number to `Line.special` is what these readers see. The mirror test also needs
a one-sided wall drawn with its middle texture and `gl_mirrors` on (`hw_walls.cpp:1346`).

**Workaround.** A `LevelPostProcessor` can write such a special onto a line before the loader reads it
(`SetLineSpecial`, §16). After load there is no stock path.

---

## 5. Sector specials, sector flags

**Sector special numbers** are the enum at `src/playsim/p_lnspec.h:67-179`: light effects 1-4 and 65-81,
stairs markers 26-27, winds 40-51, Doom damage types 69-85, Strife types 104-118, `Sector_Hidden` 195,
`Sector_Heal` 196, lightning lights 197-199, `Sky2` 200, Hexen scrollers 201-224, Heretic carriers 225-244.
The Boom generalised bits are at `p_lnspec.h:183-194` (damage, secret, friction, push, plus MBF21 death
and kill-monsters bits).

**What happens to the number** (`specials.cpp:470-645`): secret and friction bits become `SECF_SECRET`
and `SECF_FRICTION` (`:473-481`); damage types call `SetupSectorDamage`, which only fills the damage
fields if UDMF has not already set them (`:448-459`); light types spawn light thinkers (`:530`,
`:1076-1136`); scroll types spawn scrollers; then `special` is cleared unless it is a scroller type
(`:645`).

**So at runtime a sector's behaviour lives in fields, not in `special`:**

| Behaviour | Field or flag | Line in `mapdata.zs` |
|---|---|---|
| Damage amount, type, interval, leak chance | `damageamount`, `damagetype`, `damageinterval`, `leakydamage` | 415-418 |
| Damage side effects | `SECF_DMGTERRAINFX`, `SECF_ENDGODMODE`, `SECF_ENDLEVEL`, `SECF_HAZARD` in `Flags` | 455-458, 479 |
| Hurts monsters, hurts in mid-air | `SECMF_HURTMONSTERS`, `SECMF_HARMINAIR` in `MoreFlags` | 441-442, 444 |
| Secret | `SECF_SECRET`, `SECF_WASSECRET`; helpers `isSecret`, `wasSecret`, `ClearSecret` | 464-465, 604-617 |
| Friction on | `SECF_FRICTION` plus `friction`, `movefactor` | 452, 370 |
| Pushers on | `SECF_PUSH` | 453 |
| Silent, no falling damage, no respawn, no monster attacks, kill monsters, exit on entry | `SECF_SILENT`, `SECF_NOFALLINGDAMAGE`, `SECF_NORESPAWN`, `SECF_NOATTACK`, `SECF_KILLMONSTERS`, `SECF_EXIT1/2` | 448-462 |
| Underwater, hidden on automap, no sky walls | `SECMF_UNDERWATER`, `SECMF_FORCEDUNDERWATER`, `SECMF_HIDDEN`, `SECMF_NOSKYWALLS` | 433-439 |
| The whole set at once | `GetSpecial(out SecSpecial)`, `SetSpecial(SecSpecial)`, `TransferSpecial(Sector)` | 508-510; natives `src/playsim/p_sectors.cpp:913-951` |

`SecSpecial` (`mapdata.zs:331-339`) is a plain script struct: `damagetype`, `damageamount`, `special`,
`damageinterval`, `leakydamage`, `Flags`. `SetSpecial` copies only the flags in `SECF_SPECIALFLAGS`
(`p_sectors.cpp:935`).

**Sector actions** are actors placed in a sector that fire their special on an event
(`wadsrc/static/zscript/actors/shared/sectoraction.zs:2-23`): enter, exit, hit floor, hit ceiling, use,
use wall, eyes dive, eyes surface, eyes below or above a fake ceiling, hit fake floor, floor or ceiling or
3D-floor damaged or destroyed. Editor numbers 9600-9605 are in `wadsrc/static/mapinfo/common.txt:93-98`;
the rest are in the same file. A script can fire them with `Sector.TriggerSectorActions(thing, activation)`
(`mapdata.zs:638-658`).

---

## 6. The ZScript map data API (`wadsrc/static/zscript/mapdata.zs`)

**List method:** every declaration at brace depth 1 of each struct, in file order, with its line. `play`
on the struct means its non-`clearscope` methods cannot be called from `ui` code. A field without
`readonly` is writable from play code.

#### `SectorPortal` (`mapdata.zs:2-29`)

- Enum `EType` (4-12): `TYPE_SKYVIEWPOINT`, `TYPE_STACKEDSECTORTHING`, `TYPE_PORTAL`, `TYPE_LINKEDPORTAL`, `TYPE_PLANE`, `TYPE_HORIZON`.
- Enum `EFlags` (14-18): `FLAG_SKYFLATONLY`, `FLAG_INSKYBOX`.

Fields (9 declarations):

| Line | Declaration |
|---|---|
| 20 | `native readonly int mType` |
| 21 | `native internal readonly int mFlags` |
| 22 | `native readonly uint mPartner` |
| 23 | `native readonly int mPlane` |
| 24 | `native readonly Sector mOrigin` |
| 25 | `native internal readonly Sector mDestination` |
| 26 | `native readonly Vector2 mDisplacement` |
| 27 | `native readonly double mPlaneZ` |
| 28 | `native internal readonly Actor mSkybox` |

#### `LinePortal` (`mapdata.zs:31-71`)

- Enum `EType` (33-40): `PORTT_VISUAL`, `PORTT_TELEPORT`, `PORTT_INTERACTIVE`, `PORTT_LINKED`, `PORTT_LINKEDEE`.
- Enum `EFlags` (42-52): `PORTF_VISIBLE`, `PORTF_PASSABLE`, `PORTF_SOUNDTRAVERSE`, `PORTF_INTERACTIVE`, `PORTF_POLYOBJ`, `PORTF_TYPETELEPORT`, `PORTF_TYPEINTERACTIVE`.
- Enum `EAlignment` (54-59): `PORG_ABSOLUTE`, `PORG_FLOOR`, `PORG_CEILING`.

Fields (10 declarations):

| Line | Declaration |
|---|---|
| 61 | `native readonly Line mOrigin` |
| 62 | `native readonly Line mDestination` |
| 63 | `native readonly Vector2 mDisplacement` |
| 64 | `native readonly uint8 mType` |
| 65 | `native readonly uint8 mFlags` |
| 66 | `native readonly uint8 mDefFlags` |
| 67 | `native readonly uint8 mAlign` |
| 68 | `native readonly double mAngleDiff` |
| 69 | `native readonly double mSinRot` |
| 70 | `native readonly double mCosRot` |

#### `Vertex` (`mapdata.zs:73-77`)


Fields (1 declarations):

| Line | Declaration |
|---|---|
| 75 | `native readonly Vector2 p` |

Methods (1):

| Line | Signature |
|---|---|
| 76 | `native clearscope int Index() const` |

#### `Side` (`mapdata.zs:79-163`)

- Enum `ETexpart` (81-86): `top`, `mid`, `bottom`.
- Enum `EColorPos` (88-92): `walltop`, `wallbottom`.
- Enum `EWallFlags` (94-104): `WALLF_ABSLIGHTING`, `WALLF_NOAUTODECALS`, `WALLF_NOFAKECONTRAST`, `WALLF_SMOOTHLIGHTING`, `WALLF_CLIP_MIDTEX`, `WALLF_WRAP_MIDTEX`, `WALLF_POLYOBJ`, `WALLF_LIGHT_FOG`.
- Enum `EPartFlags` (106-113): `NoGradient`, `FlipGradient`, `ClampGradient`, `UseOwnSpecialColors`, `UseOwnAdditiveColor`.

Fields (4 declarations):

| Line | Declaration |
|---|---|
| 115 | `native readonly Sector sector` |
| 117 | `native readonly Line linedef` |
| 118 | `native int16 Light` |
| 119 | `native uint16 Flags` |

Methods (27):

| Line | Signature |
|---|---|
| 121 | `native clearscope TextureID GetTexture(int which) const` |
| 122 | `native void SetTexture(int which, TextureID tex)` |
| 123 | `native void SetTextureXOffset(int which, double offset)` |
| 124 | `native clearscope double GetTextureXOffset(int which) const` |
| 125 | `native void AddTextureXOffset(int which, double delta)` |
| 126 | `native void SetTextureYOffset(int which, double offset)` |
| 127 | `native clearscope double GetTextureYOffset(int which) const` |
| 128 | `native void AddTextureYOffset(int which, double delta)` |
| 129 | `native void SetTextureXScale(int which, double scale)` |
| 130 | `native clearscope double GetTextureXScale(int which) const` |
| 131 | `native void MultiplyTextureXScale(int which, double delta)` |
| 132 | `native void SetTextureYScale(int which, double scale)` |
| 133 | `native clearscope double GetTextureYScale(int which) const` |
| 134 | `native void MultiplyTextureYScale(int which, double delta)` |
| 135 | `native clearscope int GetTextureFlags(int tier) const` |
| 136 | `native void ChangeTextureFlags(int tier, int And, int Or)` |
| 137 | `native void SetSpecialColor(int tier, int position, Color scolor, bool useowncolor = true)` |
| 138 | `native clearscope Color GetAdditiveColor(int tier) const` |
| 139 | `native void SetAdditiveColor(int tier, Color color)` |
| 140 | `native void EnableAdditiveColor(int tier, bool enable)` |
| 141 | `native void SetColorization(int tier, Name cname)` |
| 145 | `native clearscope Vertex V1() const` |
| 146 | `native clearscope Vertex V2() const` |
| 148 | `native clearscope int Index() const` |
| 150 | `clearscope int GetUDMFInt(Name nm) const` |
| 154 | `clearscope double GetUDMFFloat(Name nm) const` |
| 158 | `clearscope String GetUDMFString(Name nm) const` |

#### `Line` (`mapdata.zs:165-261`)

- Enum `ESide` (167-171): `front`, `back`.
- Enum `ELineFlags` (173-204): `ML_BLOCKING`, `ML_BLOCKMONSTERS`, `ML_TWOSIDED`, `ML_DONTPEGTOP`, `ML_DONTPEGBOTTOM`, `ML_SECRET`, `ML_SOUNDBLOCK`, `ML_DONTDRAW`, `ML_MAPPED`, `ML_REPEAT_SPECIAL`, `ML_ADDTRANS`, `ML_MONSTERSCANACTIVATE`, `ML_BLOCK_PLAYERS`, `ML_BLOCKEVERYTHING`, `ML_ZONEBOUNDARY`, `ML_RAILING`, `ML_BLOCK_FLOATERS`, `ML_CLIP_MIDTEX`, `ML_WRAP_MIDTEX`, `ML_3DMIDTEX`, `ML_CHECKSWITCHRANGE`, `ML_FIRSTSIDEONLY`, `ML_BLOCKPROJECTILE`, `ML_BLOCKUSE`, `ML_BLOCKSIGHT`, `ML_BLOCKHITSCAN`, `ML_3DMIDTEX_IMPASS`.
- Enum `ELineFlags2` (206-209): `ML2_BLOCKLANDMONSTERS`.

Fields (17 declarations):

| Line | Declaration |
|---|---|
| 211 | `native readonly vertex v1, v2` |
| 212 | `native readonly Vector2 delta` |
| 213 | `native uint flags` |
| 214 | `native uint flags2` |
| 215 | `native uint activation` |
| 216 | `native int special` |
| 217 | `native int args[5]` |
| 218 | `native double alpha` |
| 219 | `native readonly Side sidedef[2]` |
| 220 | `native readonly double bbox[4]` |
| 221 | `native readonly Sector frontsector, backsector` |
| 222 | `native int validcount` |
| 223 | `native int locknumber` |
| 224 | `native readonly uint portalindex` |
| 225 | `native readonly uint portaltransferred` |
| 227 | `native readonly int health` |
| 228 | `native readonly int healthgroup` |

Methods (19):

| Line | Signature |
|---|---|
| 230 | `native clearscope bool isLinePortal() const` |
| 231 | `native clearscope bool isVisualPortal() const` |
| 232 | `native clearscope Line getPortalDestination() const` |
| 233 | `native clearscope int getPortalFlags() const` |
| 234 | `native clearscope int getPortalAlignment() const` |
| 235 | `native clearscope int getPortalType() const` |
| 236 | `native clearscope Vector2 getPortalDisplacement() const` |
| 237 | `native clearscope double getPortalAngleDiff() const` |
| 238 | `native clearscope int Index() const` |
| 239 | `native bool Activate(Actor activator, int side, int type)` |
| 240 | `native bool RemoteActivate(Actor activator, int side, int type, Vector3 pos)` |
| 241 | `native bool, double, double GetMidTexturePosition (int side) const` |
| 243 | `clearscope int GetUDMFInt(Name nm) const` |
| 247 | `clearscope double GetUDMFFloat(Name nm) const` |
| 251 | `clearscope String GetUDMFString(Name nm) const` |
| 256 | `native clearscope int GetHealth() const` |
| 257 | `native void SetHealth(int newhealth)` |
| 259 | `native int CountIDs() const` |
| 260 | `native int GetID(int index) const` |

#### `SecPlane` (`mapdata.zs:263-278`)


Fields (3 declarations):

| Line | Declaration |
|---|---|
| 265 | `native readonly Vector3 Normal` |
| 266 | `native readonly double D` |
| 267 | `native readonly double negiC` |

Methods (8):

| Line | Signature |
|---|---|
| 269 | `native clearscope bool isSlope() const` |
| 270 | `native clearscope int PointOnSide(Vector3 pos) const` |
| 271 | `native clearscope double ZatPoint (Vector2 v) const` |
| 272 | `native clearscope double ZatPointDist(Vector2 v, double dist) const` |
| 273 | `native clearscope bool isEqual(readonly<Secplane> other) const` |
| 275 | `native clearscope double GetChangedHeight(double hdiff) const` |
| 276 | `native clearscope double HeightDiff(double oldd, double newd = 1e37) const` |
| 277 | `native clearscope double PointToDist(Vector2 xy, double z) const` |

#### `F3DFloor` (`mapdata.zs:280-328`)

- Enum `EF3DFloorFlags` (282-314): `FF_EXISTS`, `FF_SOLID`, `FF_RENDERSIDES`, `FF_RENDERPLANES`, `FF_RENDERALL`, `FF_SWIMMABLE`, `FF_NOSHADE`, `FF_BOTHPLANES`, `FF_TRANSLUCENT`, `FF_FOG`, `FF_INVERTPLANES`, `FF_ALLSIDES`, `FF_INVERTSIDES`, `FF_DOUBLESHADOW`, `FF_UPPERTEXTURE`, `FF_LOWERTEXTURE`, `FF_THINFLOOR`, `FF_SCROLLY`, `FF_NODAMAGE`, `FF_FIX`, `FF_INVERTSECTOR`, `FF_DYNAMIC`, `FF_CLIPPED`, `FF_SEETHROUGH`, `FF_SHOOTTHROUGH`, `FF_FADEWALLS`, `FF_ADDITIVETRANS`, `FF_FLOOD`, `FF_THISINSIDE`, `FF_RESET`.

Fields (7 declarations):

| Line | Declaration |
|---|---|
| 316 | `native readonly secplane bottom` |
| 317 | `native readonly secplane top` |
| 319 | `native readonly uint flags` |
| 320 | `native readonly Line master` |
| 322 | `native readonly Sector model` |
| 323 | `native readonly Sector target` |
| 325 | `native readonly int alpha` |

Methods (1):

| Line | Signature |
|---|---|
| 327 | `native clearscope TextureID GetTexture(int pos) const` |

#### `SecSpecial` (`mapdata.zs:331-339`)


Fields (6 declarations):

| Line | Declaration |
|---|---|
| 333 | `Name damagetype` |
| 334 | `int damageamount` |
| 335 | `int special` |
| 336 | `short damageinterval` |
| 337 | `short leakydamage` |
| 338 | `int Flags` |

#### `FColormap` (`mapdata.zs:341-348`)


Fields (5 declarations):

| Line | Declaration |
|---|---|
| 343 | `readonly Color LightColor` |
| 344 | `readonly Color FadeColor` |
| 345 | `readonly uint8 Desaturation` |
| 346 | `readonly uint8 BlendFactor` |
| 347 | `readonly uint16 FogDensity` |

#### `Sector` (`mapdata.zs:350-666`)

- Enum `EPlane` (378-386): `floor`, `ceiling`, `walltop`, `wallbottom`, `sprites`.
- Enum `EInterpolationType` (388-394): `CeilingMove`, `FloorMove`, `CeilingScroll`, `FloorScroll`.
- Enum `ESectorMoreFlags` (427-443): `SECMF_FAKEFLOORONLY`, `SECMF_CLIPFAKEPLANES`, `SECMF_NOFAKELIGHT`, `SECMF_IGNOREHEIGHTSEC`, `SECMF_UNDERWATER`, `SECMF_FORCEDUNDERWATER`, `SECMF_UNDERWATERMASK`, `SECMF_DRAWN`, `SECMF_HIDDEN`, `SECMF_OVERLAPPING`, `SECMF_NOSKYWALLS`, `SECMF_LIFT`, `SECMF_HURTMONSTERS`, `SECMF_HARMINAIR`.
- Enum `ESectorFlags` (446-470): `SECF_SILENT`, `SECF_NOFALLINGDAMAGE`, `SECF_FLOORDROP`, `SECF_NORESPAWN`, `SECF_FRICTION`, `SECF_PUSH`, `SECF_SILENTMOVE`, `SECF_DMGTERRAINFX`, `SECF_ENDGODMODE`, `SECF_ENDLEVEL`, `SECF_HAZARD`, `SECF_NOATTACK`, `SECF_EXIT1`, `SECF_EXIT2`, `SECF_KILLMONSTERS`, `SECF_WASSECRET`, `SECF_SECRET`, `SECF_DAMAGEFLAGS`, `SECF_NOMODIFY`, `SECF_SPECIALFLAGS`.
- Enum `EMoveResult` (472-477): `MOVE_OK`, `MOVE_CRUSHED`, `MOVE_PASTDEST`.

Fields (42 declarations):

| Line | Declaration |
|---|---|
| 353 | `native readonly FColormap ColorMap` |
| 354 | `native readonly Color SpecialColors[5]` |
| 355 | `native readonly Color AdditiveColors[5]` |
| 357 | `native Actor SoundTarget` |
| 359 | `native int special` |
| 360 | `native int16 lightlevel` |
| 361 | `native int16 seqType` |
| 363 | `native int sky` |
| 364 | `native Name SeqName` |
| 366 | `native readonly Vector2 centerspot` |
| 367 | `native int validcount` |
| 368 | `native Actor thinglist` |
| 370 | `native double friction, movefactor` |
| 371 | `native int terrainnum[2]` |
| 374 | `native SectorEffect floordata` |
| 375 | `native SectorEffect ceilingdata` |
| 376 | `native SectorEffect lightingdata` |
| 397 | `native uint8 soundtraversed` |
| 398 | `native int8 stairlock` |
| 399 | `native int prevsec` |
| 400 | `native int nextsec` |
| 402 | `native readonly Array<Line> lines` |
| 404 | `native readonly @secplane floorplane` |
| 405 | `native readonly @secplane ceilingplane` |
| 407 | `native readonly Sector heightsec` |
| 409 | `native uint bottommap, midmap, topmap` |
| 414 | `native double gravity` |
| 415 | `native Name damagetype` |
| 416 | `native int damageamount` |
| 417 | `native int16 damageinterval` |
| 418 | `native int16 leakydamage` |
| 420 | `native readonly uint16 ZoneNumber` |
| 422 | `native readonly int healthceiling` |
| 423 | `native readonly int healthfloor` |
| 424 | `native readonly int healthceilinggroup` |
| 425 | `native readonly int healthfloorgroup` |
| 444 | `native uint16 MoreFlags` |
| 479 | `native uint Flags` |
| 481 | `native SectorAction SecActTarget` |
| 483 | `native internal readonly uint Portals[2]` |
| 484 | `native readonly int PortalGroup` |
| 486 | `native readonly int sectornum` |

Methods (111):

| Line | Signature |
|---|---|
| 488 | `native clearscope int Index() const` |
| 490 | `native clearscope double, Sector, F3DFloor NextHighestCeilingAt(double x, double y, double bottomz, double topz, int flags = 0) const` |
| 491 | `native clearscope double, Sector, F3DFloor NextLowestFloorAt(double x, double y, double z, int flags = 0, double steph = 0) const` |
| 493 | `native clearscope F3DFloor Get3DFloor(int index) const` |
| 494 | `native clearscope int Get3DFloorCount() const` |
| 495 | `native clearscope Sector GetAttached(int index) const` |
| 496 | `native clearscope int GetAttachedCount() const` |
| 498 | `native void RemoveForceField()` |
| 499 | `deprecated("3.8", "Use Level.PointInSector instead") static clearscope Sector PointInSector(Vector2 pt)` |
| 504 | `native clearscope bool PlaneMoving(int pos) const` |
| 505 | `native clearscope int GetFloorLight() const` |
| 506 | `native clearscope int GetCeilingLight() const` |
| 507 | `native clearscope Sector GetHeightSec() const` |
| 508 | `native void TransferSpecial(Sector model)` |
| 509 | `native clearscope void GetSpecial(out SecSpecial spec) const` |
| 510 | `native void SetSpecial( SecSpecial spec)` |
| 511 | `native clearscope int GetTerrain(int pos) const` |
| 512 | `native clearscope TerrainDef GetFloorTerrain(int pos) const` |
| 513 | `native void CheckPortalPlane(int plane)` |
| 514 | `native clearscope double, Sector HighestCeilingAt(Vector2 a) const` |
| 515 | `native clearscope double, Sector LowestFloorAt(Vector2 a) const` |
| 516 | `native clearscope double, double GetFriction(int plane) const` |
| 518 | `native void SetXOffset(int pos, double o)` |
| 519 | `native void AddXOffset(int pos, double o)` |
| 520 | `native clearscope double GetXOffset(int pos) const` |
| 521 | `native void SetYOffset(int pos, double o)` |
| 522 | `native void AddYOffset(int pos, double o)` |
| 523 | `native clearscope double GetYOffset(int pos, bool addbase = true) const` |
| 524 | `native void SetXScale(int pos, double o)` |
| 525 | `native clearscope double GetXScale(int pos) const` |
| 526 | `native void SetYScale(int pos, double o)` |
| 527 | `native clearscope double GetYScale(int pos) const` |
| 528 | `native void SetAngle(int pos, double o)` |
| 529 | `native clearscope double GetAngle(int pos, bool addbase = true) const` |
| 530 | `native void SetBase(int pos, double y, double o)` |
| 531 | `native void SetAlpha(int pos, double o)` |
| 532 | `native clearscope double GetAlpha(int pos) const` |
| 533 | `native clearscope int GetFlags(int pos) const` |
| 534 | `native clearscope int GetVisFlags(int pos) const` |
| 535 | `native void ChangeFlags(int pos, int And, int Or)` |
| 536 | `native clearscope int GetPlaneLight(int pos) const` |
| 537 | `native void SetPlaneLight(int pos, int level)` |
| 538 | `native void SetColor(color c, int desat = 0)` |
| 539 | `native void SetFade(color c)` |
| 540 | `native void SetFogDensity(int dens)` |
| 541 | `native clearscope double GetGlowHeight(int pos) const` |
| 542 | `native clearscope color GetGlowColor(int pos) const` |
| 543 | `native void SetGlowHeight(int pos, double height)` |
| 544 | `native void SetGlowColor(int pos, color color)` |
| 545 | `native void SetSpecialColor(int pos, color color)` |
| 546 | `native void SetAdditiveColor(int pos, Color color)` |
| 547 | `native void SetColorization(int tier, Name cname)` |
| 549 | `native clearscope TextureID GetTexture(int pos) const` |
| 550 | `native void SetTexture(int pos, TextureID tex, bool floorclip = true)` |
| 551 | `native clearscope double GetPlaneTexZ(int pos) const` |
| 552 | `native void SetPlaneTexZ(int pos, double val, bool dirtify = false)` |
| 553 | `native void ChangeLightLevel(int newval)` |
| 554 | `native void SetLightLevel(int newval)` |
| 555 | `native clearscope int GetLightLevel() const` |
| 556 | `native void SetPlaneReflectivity(int pos, double val)` |
| 557 | `native clearscope double GetPlaneReflectivity(int pos)` |
| 558 | `native void AdjustFloorClip()` |
| 559 | `native clearscope bool IsLinked(Sector other, bool ceiling) const` |
| 561 | `native clearscope bool PortalBlocksView(int plane) const` |
| 562 | `native clearscope bool PortalBlocksSight(int plane) const` |
| 563 | `native clearscope bool PortalBlocksMovement(int plane) const` |
| 564 | `native clearscope bool PortalBlocksSound(int plane) const` |
| 565 | `native clearscope bool PortalIsLinked(int plane) const` |
| 566 | `native void ClearPortal(int plane)` |
| 567 | `native clearscope double GetPortalPlaneZ(int plane) const` |
| 568 | `native clearscope Vector2 GetPortalDisplacement(int plane) const` |
| 569 | `native clearscope int GetPortalType(int plane) const` |
| 570 | `native clearscope int GetOppositePortalGroup(int plane) const` |
| 571 | `native clearscope double CenterFloor() const` |
| 572 | `native clearscope double CenterCeiling() const` |
| 574 | `native int MoveFloor(double speed, double dest, int crush, int direction, bool hexencrush, bool instant = false)` |
| 575 | `native int MoveCeiling(double speed, double dest, int crush, int direction, bool hexencrush)` |
| 577 | `native clearscope Sector NextSpecialSector(int type, Sector prev) const` |
| 578 | `native clearscope double, Vertex FindLowestFloorSurrounding() const` |
| 579 | `native clearscope double, Vertex FindHighestFloorSurrounding() const` |
| 580 | `native clearscope double, Vertex FindNextHighestFloor() const` |
| 581 | `native clearscope double, Vertex FindNextLowestFloor() const` |
| 582 | `native clearscope double, Vertex FindLowestCeilingSurrounding() const` |
| 583 | `native clearscope double, Vertex FindHighestCeilingSurrounding() const` |
| 584 | `native clearscope double, Vertex FindNextLowestCeiling() const` |
| 585 | `native clearscope double, Vertex FindNextHighestCeiling() const` |
| 587 | `native clearscope double FindShortestTextureAround() const` |
| 588 | `native clearscope double FindShortestUpperAround() const` |
| 589 | `native clearscope Sector FindModelFloorSector(double floordestheight) const` |
| 590 | `native clearscope Sector FindModelCeilingSector(double floordestheight) const` |
| 591 | `native clearscope int FindMinSurroundingLight(int max) const` |
| 592 | `native clearscope double, Vertex FindLowestCeilingPoint() const` |
| 593 | `native clearscope double, Vertex FindHighestFloorPoint() const` |
| 595 | `native void SetEnvironment(String env)` |
| 596 | `native void SetEnvironmentID(int envnum)` |
| 598 | `native SeqNode StartSoundSequenceID (int chan, int sequence, int type, int modenum, bool nostop = false)` |
| 599 | `native SeqNode StartSoundSequence (int chan, Name seqname, int modenum)` |
| 600 | `native clearscope SeqNode CheckSoundSequence (int chan) const` |
| 601 | `native void StopSoundSequence(int chan)` |
| 602 | `native clearscope bool IsMakingLoopingSound () const` |
| 604 | `clearscope bool isSecret() const` |
| 609 | `clearscope bool wasSecret() const` |
| 614 | `void ClearSecret()` |
| 619 | `clearscope int GetUDMFInt(Name nm) const` |
| 623 | `clearscope double GetUDMFFloat(Name nm) const` |
| 627 | `clearscope String GetUDMFString(Name nm) const` |
| 638 | `bool TriggerSectorActions(Actor thing, int activation)` |
| 661 | `native clearscope int GetHealth(SectorPart part) const` |
| 662 | `native void SetHealth(SectorPart part, int newhealth)` |
| 664 | `native int CountTags() const` |
| 665 | `native int GetTag(int index) const` |

#### `SectorTagIterator` (`mapdata.zs:668-676`)


Methods (3):

| Line | Signature |
|---|---|
| 670 | `deprecated("3.8", "Use Level.CreateSectorTagIterator() instead") static SectorTagIterator Create(int tag, line defline = null)` |
| 674 | `native int Next()` |
| 675 | `native int NextCompat(bool compat, int secnum)` |

#### `LineIdIterator` (`mapdata.zs:678-685`)


Methods (2):

| Line | Signature |
|---|---|
| 680 | `deprecated("3.8", "Use Level.CreateLineIdIterator() instead") static LineIdIterator Create(int tag)` |
| 684 | `native int Next()` |

**Notes that the declarations do not show.**

- `Side.GetTexture/SetTexture` take `Side.top`, `Side.mid`, `Side.bottom` (`mapdata.zs:81-86`).
- `Sector` methods that take `pos` or `plane` use `Sector.floor` or `Sector.ceiling` (`mapdata.zs:378-386`);
  `SetSpecialColor` and `SetAdditiveColor` also take `walltop`, `wallbottom`, `sprites`.
- `Sector.MoveFloor` and `MoveCeiling` move the plane one step toward `dest` and return an `EMoveResult`
  (`mapdata.zs:472-477`, `:574-575`; native `src/playsim/mapthinkers/dsectoreffect.cpp:154`, `:289`).
- `SectorTagIterator.Next()` and `LineIdIterator.Next()` return an index, or a negative number at the end
  (used that way at `p_lnspec.cpp:2283-2284`).
- `Line.health`, `Line.healthgroup` and the sector `health*` fields are read-only; `SetHealth` is the
  writer (`mapdata.zs:227-228`, `:257`, `:422-425`, `:662`).
- The commented-out lines at `mapdata.zs:142-143`, `:274` and `:395` show what was left out on purpose:
  side interpolation control, `SecPlane.ChangeHeight`, and the sector interpolation array.

---

## 7. `LevelLocals`, `LevelInfo` and the mover classes (`wadsrc/static/zscript/doombase.zs`)

**List method:** as §6. The global `Level` is declared at `doombase.zs:24`.

#### `LevelInfo` (`doombase.zs:333-380`)


Fields (35 declarations):

| Line | Declaration |
|---|---|
| 335 | `native readonly int levelnum` |
| 336 | `native readonly String MapName` |
| 337 | `native readonly String NextMap` |
| 338 | `native readonly String NextSecretMap` |
| 339 | `native readonly String SkyPic1` |
| 340 | `native readonly String SkyPic2` |
| 341 | `native readonly String F1Pic` |
| 342 | `native readonly int cluster` |
| 343 | `native readonly int partime` |
| 344 | `native readonly int sucktime` |
| 345 | `native readonly int flags` |
| 346 | `native readonly int flags2` |
| 347 | `native readonly int flags3` |
| 348 | `native readonly String LightningSound` |
| 349 | `native readonly String Music` |
| 350 | `native readonly String LevelName` |
| 351 | `native readonly String MapLabel` |
| 352 | `native readonly String AuthorName` |
| 353 | `native readonly int musicorder` |
| 354 | `native readonly float skyspeed1` |
| 355 | `native readonly float skyspeed2` |
| 356 | `native readonly int cdtrack` |
| 357 | `native readonly double gravity` |
| 358 | `native readonly double aircontrol` |
| 359 | `native readonly int airsupply` |
| 360 | `native readonly int compatflags` |
| 361 | `native readonly int compatflags2` |
| 362 | `native readonly name deathsequence` |
| 363 | `native readonly int fogdensity` |
| 364 | `native readonly int outsidefogdensity` |
| 365 | `native readonly int skyfog` |
| 366 | `native readonly float pixelstretch` |
| 367 | `native readonly name RedirectType` |
| 368 | `native readonly String RedirectMapName` |
| 369 | `native readonly double teamdamage` |

Methods (8):

| Line | Signature |
|---|---|
| 371 | `native bool isValid() const` |
| 372 | `native String LookupLevelName() const` |
| 374 | `native static int GetLevelInfoCount()` |
| 375 | `native static LevelInfo GetLevelInfo(int index)` |
| 376 | `native static LevelInfo FindLevelInfo(String mapname)` |
| 377 | `native static LevelInfo FindLevelByNum(int num)` |
| 378 | `native static bool MapExists(String mapname)` |
| 379 | `native static String MapChecksum(String mapname)` |

#### `LevelLocals` (`doombase.zs:405-562`)

- Enum `EUDMF` (407-413): `UDMF_Line`, `UDMF_Side`, `UDMF_Sector`.
- Constants: `const CLUSTER_HUB = 0x00000001` (415).

Fields (66 declarations):

| Line | Declaration |
|---|---|
| 418 | `native Array<@Sector> Sectors` |
| 419 | `native Array<@Line> Lines` |
| 420 | `native Array<@Side> Sides` |
| 421 | `native readonly Array<@Vertex> Vertexes` |
| 422 | `native readonly Array<@LinePortal> LinePortals` |
| 423 | `native internal readonly Array<@SectorPortal> SectorPortals` |
| 425 | `native readonly int time` |
| 426 | `native readonly int maptime` |
| 427 | `native readonly int totaltime` |
| 428 | `native readonly int starttime` |
| 429 | `native readonly int partime` |
| 430 | `native readonly int sucktime` |
| 431 | `native readonly int cluster` |
| 432 | `native readonly int clusterflags` |
| 433 | `native readonly int levelnum` |
| 434 | `native readonly String LevelName` |
| 435 | `native readonly String MapName` |
| 436 | `native String NextMap` |
| 437 | `native String NextSecretMap` |
| 438 | `native readonly String F1Pic` |
| 439 | `native readonly int maptype` |
| 440 | `native readonly String AuthorName` |
| 441 | `native String LightningSound` |
| 442 | `native readonly String Music` |
| 443 | `native readonly int musicorder` |
| 444 | `native readonly TextureID skytexture1` |
| 445 | `native readonly TextureID skytexture2` |
| 446 | `native float skyspeed1` |
| 447 | `native float skyspeed2` |
| 448 | `native int total_secrets` |
| 449 | `native int found_secrets` |
| 450 | `native int total_items` |
| 451 | `native int found_items` |
| 452 | `native int total_monsters` |
| 453 | `native int killed_monsters` |
| 454 | `native play double gravity` |
| 455 | `native play double aircontrol` |
| 456 | `native play double airfriction` |
| 457 | `native play int airsupply` |
| 458 | `native readonly double teamdamage` |
| 459 | `native readonly bool noinventorybar` |
| 460 | `native readonly bool monsterstelefrag` |
| 461 | `native readonly bool actownspecial` |
| 462 | `native readonly bool sndseqtotalctrl` |
| 463 | `native bool allmap` |
| 464 | `native readonly bool missilesactivateimpact` |
| 465 | `native readonly bool monsterfallingdamage` |
| 466 | `native readonly bool checkswitchrange` |
| 467 | `native readonly bool polygrind` |
| 468 | `native readonly bool nomonsters` |
| 469 | `native readonly bool allowrespawn` |
| 470 | `deprecated("3.8", "Use Level.isFrozen() instead") native bool frozen` |
| 471 | `native readonly bool infinite_flight` |
| 472 | `native readonly bool no_dlg_freeze` |
| 473 | `native readonly bool keepfullinventory` |
| 474 | `native readonly bool removeitems` |
| 475 | `native readonly bool useplayerstartz` |
| 476 | `native readonly int fogdensity` |
| 477 | `native readonly int outsidefogdensity` |
| 478 | `native readonly int skyfog` |
| 479 | `native readonly float pixelstretch` |
| 480 | `native readonly float MusicVolume` |
| 481 | `native name deathsequence` |
| 482 | `native readonly int compatflags` |
| 483 | `native readonly int compatflags2` |
| 484 | `native readonly LevelInfo info` |

Methods (57):

| Line | Signature |
|---|---|
| 486 | `native String GetUDMFString(int type, int index, Name key)` |
| 487 | `native int GetUDMFInt(int type, int index, Name key)` |
| 488 | `native double GetUDMFFloat(int type, int index, Name key)` |
| 489 | `native play int ExecuteSpecial(int special, Actor activator, line linedef, bool lineside, int arg1 = 0, int arg2 = 0, int arg3 = 0, int arg4 = 0, int arg5 = 0)` |
| 490 | `native void GiveSecret(Actor activator, bool printmsg = true, bool playsound = true)` |
| 491 | `native void StartSlideshow(Name whichone = 'none')` |
| 492 | `native static void MakeScreenShot()` |
| 493 | `native static void MakeAutoSave()` |
| 494 | `native void WorldDone()` |
| 495 | `deprecated("3.8", "This function does nothing") static void RemoveAllBots(bool fromlist)` |
| 496 | `native ui Vector2 GetAutomapPosition()` |
| 497 | `native void SetInterMusic(String nextmap)` |
| 498 | `native String FormatMapName(int mapnamecolor)` |
| 499 | `native bool IsJumpingAllowed() const` |
| 500 | `native bool IsCrouchingAllowed() const` |
| 501 | `native bool IsFreelookAllowed() const` |
| 502 | `native void StartIntermission(Name type, int state) const` |
| 503 | `native play SpotState GetSpotState(bool create = true)` |
| 504 | `native int FindUniqueTid(int start = 0, int limit = 0)` |
| 505 | `native uint GetSkyboxPortal(Actor actor)` |
| 506 | `native void ReplaceTextures(String from, String to, int flags)` |
| 507 | `clearscope native HealthGroup FindHealthGroup(int id)` |
| 508 | `native vector3, int PickDeathmatchStart()` |
| 509 | `native vector3, int PickPlayerStart(int pnum, int flags = 0)` |
| 510 | `native int isFrozen() const` |
| 511 | `native void setFrozen(bool on)` |
| 512 | `native string LookupString(uint index)` |
| 514 | `native clearscope Sector PointInSector(Vector2 pt) const` |
| 516 | `native clearscope bool IsPointInLevel(vector3 p) const` |
| 517 | `deprecated("3.8", "Use Level.IsPointInLevel() instead") clearscope static bool IsPointInMap(vector3 p)` |
| 522 | `native clearscope vector2 Vec2Diff(vector2 v1, vector2 v2) const` |
| 523 | `native clearscope vector3 Vec3Diff(vector3 v1, vector3 v2) const` |
| 524 | `native clearscope vector3 SphericalCoords(vector3 viewpoint, vector3 targetPos, vector2 viewAngles = (0, 0), bool absolute = false) const` |
| 526 | `native clearscope vector2 Vec2Offset(vector2 pos, vector2 dir, bool absolute = false) const` |
| 527 | `native clearscope vector3 Vec2OffsetZ(vector2 pos, vector2 dir, double atz, bool absolute = false) const` |
| 528 | `native clearscope vector3 Vec3Offset(vector3 pos, vector3 dir, bool absolute = false) const` |
| 529 | `native clearscope Vector2 GetDisplacement(int pg1, int pg2) const` |
| 530 | `native clearscope int GetPortalGroupCount() const` |
| 531 | `native clearscope int PointOnLineSide(Vector2 pos, Line l, bool precise = false) const` |
| 532 | `native clearscope int ActorOnLineSide(Actor mo, Line l) const` |
| 533 | `native clearscope int BoxOnLineSide(Vector2 pos, double radius, Line l) const` |
| 535 | `native String GetChecksum() const` |
| 537 | `native void ChangeSky(TextureID sky1, TextureID sky2 )` |
| 538 | `native void ForceLightning(int mode = 0, sound tempSound = "")` |
| 540 | `native SectorTagIterator CreateSectorTagIterator(int tag, line defline = null)` |
| 541 | `native LineIdIterator CreateLineIdIterator(int tag)` |
| 542 | `native ActorIterator CreateActorIterator(int tid, class<Actor> type = "Actor")` |
| 544 | `String TimeFormatted(bool totals = false)` |
| 550 | `native play bool CreateCeiling(sector sec, int type, line ln, double speed, double speed2, double height = 0, int crush = -1, int silent = 0, int change = 0, int crushmode = 0 /*Floor.crushDoom*/)` |
| 551 | `native play bool CreateFloor(sector sec, int floortype, line ln, double speed, double height = 0, int crush = -1, int change = 0, bool crushmode = false, bool hereticlower = false)` |
| 553 | `native void ExitLevel(int position, bool keepFacing)` |
| 554 | `native void SecretExitLevel(int position)` |
| 555 | `native void ChangeLevel(string levelname, int position = 0, int flags = 0, int skill = -1)` |
| 557 | `native String GetClusterName()` |
| 558 | `native String GetEpisodeName()` |
| 560 | `native void SpawnParticle(FSpawnParticleParams p)` |
| 561 | `native VisualThinker SpawnVisualThinker(Class<VisualThinker> type)` |

#### `TerrainDef` (`doombase.zs:601-622`)


Fields (19 declarations):

| Line | Declaration |
|---|---|
| 603 | `native Name TerrainName` |
| 604 | `native int Splash` |
| 605 | `native int DamageAmount` |
| 606 | `native Name DamageMOD` |
| 607 | `native int DamageTimeMask` |
| 608 | `native double FootClip` |
| 609 | `native float StepVolume` |
| 610 | `native int WalkStepTics` |
| 611 | `native int RunStepTics` |
| 612 | `native Sound LeftStepSound` |
| 613 | `native Sound RightStepSound` |
| 614 | `native bool IsLiquid` |
| 615 | `native bool AllowProtection` |
| 616 | `native bool DamageOnLand` |
| 617 | `native double Friction` |
| 618 | `native double MoveFactor` |
| 619 | `native Sound StepSound` |
| 620 | `native double StepDistance` |
| 621 | `native double StepDistanceMinVel` |

#### `SectorEffect` (`doombase.zs:638-643`)


Fields (1 declarations):

| Line | Declaration |
|---|---|
| 640 | `native protected Sector m_Sector` |

Methods (1):

| Line | Signature |
|---|---|
| 642 | `native Sector GetSector()` |

#### `Mover` (`doombase.zs:645-646`)


#### `Elevator` (`doombase.zs:648-665`)

- Enum `EElevator` (650-658): `elevateUp`, `elevateDown`, `elevateCurrent`, `elevateRaise`, `elevateLower`.

Fields (5 declarations):

| Line | Declaration |
|---|---|
| 660 | `native readonly EElevator m_Type` |
| 661 | `native readonly int m_Direction` |
| 662 | `native readonly double m_FloorDestDist` |
| 663 | `native readonly double m_CeilingDestDist` |
| 664 | `native readonly double m_Speed` |

#### `MovingFloor` (`doombase.zs:667-668`)


#### `Plat` (`doombase.zs:670-709`)

- Enum `EPlatState` (672-678): `up`, `down`, `waiting`, `in_stasis`.
- Enum `EPlatType` (680-695): `platPerpetualRaise`, `platDownWaitUpStay`, `platDownWaitUpStayStone`, `platUpWaitDownStay`, `platUpNearestWaitDownStay`, `platDownByValue`, `platUpByValue`, `platUpByValueStay`, `platRaiseAndStay`, `platToggle`, `platDownToNearestFloor`, `platDownToLowestCeiling`, `platRaiseAndStayLockout`.

Fields (10 declarations):

| Line | Declaration |
|---|---|
| 699 | `native readonly double m_Speed` |
| 700 | `native readonly double m_Low` |
| 701 | `native readonly double m_High` |
| 702 | `native readonly int m_Wait` |
| 703 | `native readonly int m_Count` |
| 704 | `native readonly EPlatState m_Status` |
| 705 | `native readonly EPlatState m_OldStatus` |
| 706 | `native readonly int m_Crush` |
| 707 | `native readonly int m_Tag` |
| 708 | `native readonly EPlatType m_Type` |

Methods (1):

| Line | Signature |
|---|---|
| 697 | `bool IsLift() const` |

#### `MovingCeiling` (`doombase.zs:711-712`)


#### `Door` (`doombase.zs:714-748`)

- Enum `EVlDoor` (716-724): `doorClose`, `doorOpen`, `doorRaise`, `doorWaitRaise`, `doorCloseWaitOpen`, `doorWaitClose`.
- Enum `EDirection` (733-738): `dirDown`, `dirWait`, `dirUp`.

Fields (9 declarations):

| Line | Declaration |
|---|---|
| 726 | `native readonly EVlDoor m_Type` |
| 727 | `native readonly double m_TopDist` |
| 728 | `native readonly double m_BotDist, m_OldFloorDist` |
| 729 | `native readonly Vertex m_BotSpot` |
| 730 | `native readonly double m_Speed` |
| 739 | `native readonly int m_Direction` |
| 742 | `native readonly int m_TopWait` |
| 745 | `native readonly int m_TopCountdown` |
| 747 | `native readonly int m_LightTag` |

#### `Floor` (`doombase.zs:750-827`)

- Enum `EFloor` (753-790): `floorLowerToLowest`, `floorLowerToNearest`, `floorLowerToHighest`, `floorLowerByValue`, `floorRaiseByValue`, `floorRaiseToHighest`, `floorRaiseToNearest`, `floorRaiseAndCrush`, `floorRaiseAndCrushDoom`, `floorCrushStop`, `floorLowerInstant`, `floorRaiseInstant`, `floorMoveToValue`, `floorRaiseToLowestCeiling`, `floorRaiseByTexture`, `floorLowerAndChange`, `floorRaiseAndChange`, `floorRaiseToLowest`, `floorRaiseToCeiling`, `floorLowerToLowestCeiling`, `floorLowerByTexture`, `floorLowerToCeiling`, `donutRaise`, `buildStair`, `waitStair`, `resetStair`, `genFloorChg0`, `genFloorChgT`, `genFloorChg`.
- Enum `EStair` (792-796): `buildUp`, `buildDown`.
- Enum `EStairType` (798-803): `stairUseSpecials`, `stairSync`, `stairCrush`.

Fields (15 declarations):

| Line | Declaration |
|---|---|
| 805 | `native readonly EFloor m_Type` |
| 806 | `native readonly int m_Crush` |
| 807 | `native readonly bool m_Hexencrush` |
| 808 | `native readonly bool m_Instant` |
| 809 | `native readonly int m_Direction` |
| 810 | `native readonly SecSpecial m_NewSpecial` |
| 811 | `native readonly TextureID m_Texture` |
| 812 | `native readonly double m_FloorDestDist` |
| 813 | `native readonly double m_Speed` |
| 816 | `native readonly double m_OrgDist` |
| 817 | `native readonly int m_ResetCount` |
| 818 | `native readonly int m_Delay` |
| 819 | `native readonly int m_PauseTime` |
| 820 | `native readonly int m_StepTime` |
| 821 | `native readonly int m_PerStepTime` |

Methods (1):

| Line | Signature |
|---|---|
| 823 | `deprecated("3.8", "Use Level.CreateFloor() instead") static bool CreateFloor(sector sec, int floortype, line ln, double speed, double height = 0, int crush = -1, int change = 0, bool crushmode = false, bool hereticlower = false)` |

#### `Ceiling` (`doombase.zs:829-896`)

- Enum `ECeiling` (831-860): `ceilLowerByValue`, `ceilRaiseByValue`, `ceilMoveToValue`, `ceilLowerToHighestFloor`, `ceilLowerInstant`, `ceilRaiseInstant`, `ceilCrushAndRaise`, `ceilLowerAndCrush`, `ceil_placeholder`, `ceilCrushRaiseAndStay`, `ceilRaiseToNearest`, `ceilLowerToLowest`, `ceilLowerToFloor`, `ceilRaiseToHighest`, `ceilLowerToHighest`, `ceilRaiseToLowest`, `ceilLowerToNearest`, `ceilRaiseToHighestFloor`, `ceilRaiseToFloor`, `ceilRaiseByTexture`, `ceilLowerByTexture`, `genCeilingChg0`, `genCeilingChgT`, `genCeilingChg`.
- Enum `ECrushMode` (862-867): `crushDoom`, `crushHexen`, `crushSlowdown`.
- Enum `EDirection` (870-875): `dirDown`, `dirWait`, `dirUp`.

Fields (8 declarations):

| Line | Declaration |
|---|---|
| 877 | `native readonly ECeiling m_Type` |
| 878 | `native readonly double m_BottomHeight` |
| 879 | `native readonly double m_TopHeight` |
| 880 | `native readonly double m_Speed` |
| 881 | `native readonly double m_Speed1` |
| 882 | `native readonly double m_Speed2` |
| 883 | `native readonly ECrushMode m_CrushMode` |
| 884 | `native readonly int m_Silent` |

Methods (5):

| Line | Signature |
|---|---|
| 886 | `bool IsCrusher() const` |
| 887 | `native int getCrush() const` |
| 888 | `native int getDirection() const` |
| 889 | `native int getOldDirection() const` |
| 891 | `deprecated("3.8", "Use Level.CreateCeiling() instead") static bool CreateCeiling(sector sec, int type, line ln, double speed, double speed2, double height = 0, int crush = -1, int silent = 0, int change = 0, int crushmode = crushDoom)` |

#### `Lighting` (`doombase.zs:908-910`)

**Notes.**

- `Level.CreateFloor` and `Level.CreateCeiling` start the same native movers the specials use
  (`src/playsim/mapthinkers/a_floor.cpp:523`, `src/playsim/mapthinkers/a_ceiling.cpp:490`). Type constants
  are `Floor.EFloor` and `Ceiling.ECeiling` in the tables above.
- The mover classes expose their state read-only. A script can find a running mover through
  `Sector.floordata` / `ceilingdata` (`mapdata.zs:374-375`) and inspect it, but cannot retarget it.
- `Level.NextMap` and `Level.NextSecretMap` are writable (`doombase.zs:436-437`), so a script can redirect
  the next normal exit.
- `Level.total_*`, `found_*`, `killed_monsters` are writable (`doombase.zs:448-453`).
- `LevelInfo` (`doombase.zs:333-380`) is the read-only MAPINFO record of any map:
  `LevelInfo.FindLevelInfo("MAP02")`, `MapExists`, `MapChecksum`.

---

## 8. What script can change at runtime, and what it cannot

### 8.1 Floor and ceiling heights: EXISTS, cost S

| Way | Call | Interpolated between tics | Citations |
|---|---|---|---|
| Native mover by special | `Floor_RaiseByValue(tag, speed, height)` and the 100-odd floor, ceiling, door, plat specials (§4.1) | yes: the mover sets up interpolation | `dsectoreffect.cpp:119`, `:129` |
| Native mover by sector, no tag needed | `Level.CreateFloor(sec, Floor.floorMoveToValue, null, speed, height)`, `Level.CreateCeiling(...)` | yes | `doombase.zs:550-551` |
| Direct step | `sec.MoveFloor(speed, dest, crush, direction, hexencrush, instant)` each tic from your own thinker | **no.** `sector_t::MoveFloor` and `MoveCeiling` create no interpolation (`dsectoreffect.cpp:154-274`, `:289-401`); the only plane interpolations are made by the native mover constructors, scrollers, linked sectors and 3D midtextures, and the frame code only moves planes that have one (`src/d_main.cpp:416`; `src/r_data/r_interpolate.cpp:248-265`). Script has no call to make one (`mapdata.zs:395` is commented out). So the plane is drawn in 35 Hz steps; how visible that is in a headset was not run. | `mapdata.zs:574-575` |
| Raw | `sec.SetPlaneTexZ(pos, z)` | no | `mapdata.zs:552` (texture reference height only; the plane itself is `readonly`) |

```
class RSLift : Thinker
{
    Sector sec; double top, bottom; int dir;
    override void Tick()
    {
        if (sec == null || dir == 0) return;
        double dest = dir > 0 ? top : bottom;
        if (sec.MoveFloor(2.0, dest, -1, dir, false) == Sector.MOVE_PASTDEST) dir = 0;
    }
}
```

`crush` is damage per crush step, -1 for none (default at `doombase.zs:551`). A sector with a running
native floor mover has `floordata` set (`mapdata.zs:374`); check `PlaneMoving(Sector.floor)`
(`mapdata.zs:504`) before starting your own.

### 8.2 Looks: EXISTS, cost S

- **Plane textures and transform:** `SetTexture`, `SetXOffset/AddXOffset`, `SetYOffset/AddYOffset`,
  `SetXScale`, `SetYScale`, `SetAngle`, `SetBase`, `SetAlpha`, `ChangeFlags` (`mapdata.zs:518-535`, `:550`).
- **Wall textures and transform:** `Side.SetTexture`, `SetTextureXOffset/YOffset`, `AddTexture*Offset`,
  `SetTextureXScale/YScale`, `MultiplyTexture*Scale`, `ChangeTextureFlags` (`mapdata.zs:122-136`).
- **Whole-level texture swap:** `Level.ReplaceTextures(from, to, flags)` (`doombase.zs:506`).
- **Light:** `Sector.SetLightLevel`, `ChangeLightLevel`, `SetPlaneLight` (`mapdata.zs:537`, `:553-554`);
  `Side.Light` and `Side.Flags` (`WALLF_ABSLIGHTING` etc.) are writable fields (`mapdata.zs:118-119`,
  `:94-104`). Light specials 109-117, 232-234 (§4.1) start the native light thinkers.
- **Colour and fog:** `Sector.SetColor(c, desat)`, `SetFade(c)`, `SetFogDensity`, `SetSpecialColor(pos, c)`,
  `SetAdditiveColor(pos, c)`, `SetColorization(tier, name)`, `SetGlowColor`, `SetGlowHeight`
  (`mapdata.zs:538-547`); per wall tier `Side.SetSpecialColor`, `SetAdditiveColor`, `EnableAdditiveColor`,
  `SetColorization` (`mapdata.zs:137-141`). Level-wide fog numbers: special 157 `SetGlobalFogParameter`
  (`p_lnspec.cpp:3481`).
- **Reflection:** `SetPlaneReflectivity` (`mapdata.zs:556`).
- **Line translucency:** `Line.alpha` is a writable field (`mapdata.zs:218`); special 208
  `TranslucentLine` also sets the additive flag.
- **Sky:** `Level.ChangeSky(tex1, tex2)`, `Level.skyspeed1/2` (`doombase.zs:537`, `:446-447`).
  `Sector.sky` is writable (`mapdata.zs:363`).
- **Lightning:** `Level.ForceLightning(mode, sound)` (`doombase.zs:538`).
- **Sound:** `Sector.SetEnvironment`, `SetEnvironmentID`, sound-sequence calls, `SeqName`
  (`mapdata.zs:595-602`, `:364`). Details belong to `18_SOUND_MUSIC`.

Sector colour changes also reach every sprite and model in the sector; see `12_MODEL_LOOKS` §7.5.

### 8.3 Lines: EXISTS, cost S

`Line.flags`, `flags2`, `activation`, `special`, `args[5]`, `alpha`, `locknumber` are writable
(`mapdata.zs:213-218`, `:223`). The flag constants are at `mapdata.zs:173-209`.

```
// Close a doorway to players and monsters, keep bullets passing.
let l = Level.Lines[idx];
l.flags |= Line.ML_BLOCK_PLAYERS | Line.ML_BLOCKMONSTERS;

// Turn any wall into a repeatable use switch that runs script 5.
l.special = ACS_Execute; l.args[0] = 5;
l.activation = SPAC_Use; l.flags |= Line.ML_REPEAT_SPECIAL;
```

Specials that do the same by line id: 55 `Line_SetBlocking` (`p_lnspec.cpp:2747`), 53
`Line_SetTextureOffset`, 56 `Line_SetTextureScale`, 281 `Line_SetAutomapFlags`, 282
`Line_SetAutomapStyle`, 150 `Line_SetHealth` (§4.1). Force fields: `Sector.RemoveForceField()`
(`mapdata.zs:498`), specials 33 and 34.

**Gotcha.** `ML_TWOSIDED` only tells the engine a back side exists. Setting it on a one-sided line does not
create one (`Line.sidedef` and `backsector` are read-only, `mapdata.zs:219`, `:221`).

### 8.4 Sector physics and damage knobs: EXISTS, cost S

`friction`, `movefactor`, `gravity`, `damagetype`, `damageamount`, `damageinterval`, `leakydamage`,
`Flags`, `MoreFlags`, `terrainnum[2]` are writable fields (`mapdata.zs:370-371`, `:414-418`, `:444`,
`:479`). Specials: 219 `Sector_SetFriction` (`p_lnspec.cpp:2270`), 216 `Sector_SetGravity` (`:2430`), 214
`Sector_SetDamage` (`:2392`), 218 `Sector_SetWind` (`:2250`), 220 `Sector_SetCurrent` (`:2260`). Wind,
current and point pushers placed in the map are also set up at load (`specials.cpp:1174-1220`); 227
`PointPush_SetForce` is load-only (§4.1). Level-wide: `Level.gravity`, `aircontrol`, `airfriction`, `airsupply` are
writable `play` fields (`doombase.zs:454-457`). How the playsim uses these numbers is in `09_MOVEMENT`
§0-§3; do not re-derive it here.

### 8.5 Portals, tags, things

- Sector portals: `Sector.ClearPortal(plane)` switches one off (`mapdata.zs:566`); nothing switches one on
  (§12).
- Line portals: special 107 `Line_SetPortalTarget(thisid, destid)` (`p_lnspec.cpp:3458-3462`).
- Tags and ids: read with `CountTags/GetTag`, `CountIDs/GetID` (`mapdata.zs:664-665`, `:259-260`) and the
  two iterators (`doombase.zs:540-541`). No supported writer exists at runtime (§8.6; side door in §8.7).
- Things: `Level.CreateActorIterator(tid, type)` (`doombase.zs:542`); thing ids change with special 176
  `Thing_ChangeTID`. The actor surface is `13_ACTORS`.

### 8.6 The walls

| Cannot do at runtime | Why (missing piece) |
|---|---|
| Add or delete a sector, line, side or vertex | The four arrays are fixed-size native arrays to script (fact 1). No native creates one after load: the only `Alloc`/`Resize` calls are in the loaders (`maploader.cpp:434`, `:1074`, `:1716`, `:1889`; `udmf.cpp:2415-2416`, `:2478`, `:2631-2635`). |
| Move a vertex | `Vertex.p` is `readonly` (`mapdata.zs:75`). The only writer, `LevelPostProcessor.SetVertex`, forces a node rebuild through the loader object, which exists only during load (`postprocessor.cpp:459-472`). Called on a runtime-made instance it dereferences a null loader pointer (§8.7). |
| Re-wire a line to other vertices or sectors | `Line.v1/v2`, `sidedef`, `frontsector/backsector`, `Side.sector` are `readonly` (`mapdata.zs:211`, `:219`, `:221`, `:115`). Load-time writers: `SetLineVertexes`, `FlipLineSideRefs`, `SetLineSectorRef` (`postprocessor.cpp:543`, `:565`, `:590`). |
| Change a tag or line id | `mapdata.zs` has only `CountTags/GetTag/CountIDs/GetID`. The writers `AddSectorTag`, `ClearSectorTags`, `AddLineID`, `ClearLineIDs` are `protected` members of `LevelPostProcessor` and use the `Level` pointer the loader sets on the instance it creates itself (`level_postprocessor.zs:10-13`; `postprocessor.cpp:87-89`, `:147-186`). The tag hash is built once at load (`maploader.cpp:2776`). Side door: §8.7. |
| Tilt a plane | `Sector.floorplane/ceilingplane` and `SecPlane.Normal/D` are `readonly` (`mapdata.zs:404-405`, `:265-266`); `ChangeHeight` is commented out (`mapdata.zs:274`). Side door: §8.7. |
| Add, remove or re-flag a 3D floor | §9. |
| Create a line or sector portal | §12. |
| Change a sector's colormap triple or height-transfer sector | `bottommap/midmap/topmap` are writable fields (`mapdata.zs:409`) but are not saved (`src/p_saveg.cpp:304-307`); `heightsec` is `readonly` (`mapdata.zs:407`). |

**Stock workarounds for "new geometry".** Pre-build it in the map and hide it (lowered floors, raised
ceilings, 3D-floor control sectors parked out of sight, polyobjects parked in a closet), then move it in.
Or do it with actors: solid actors, `+ACTLIKEBRIDGE` platforms and models are in `13_ACTORS` and
`02_VEHICLES`.

### 8.7 Side door: a `LevelPostProcessor` object made at runtime (HACK, by code reading, not run)

The walls in §8.6 are walls of the supported API. One unsupported path exists by code reading.

- `LevelPostProcessor` is not abstract (`level_postprocessor.zs:2`; native class registered at
  `postprocessor.cpp:65`) and its scope is `play`, so play-scope code can `new` a subclass; `new` refuses
  only abstract classes and a scope mismatch (`src/common/scripting/backend/codegen.cpp:5839-5857`,
  `:5870-5891`). A new object starts zero-filled (`src/common/objects/dobjtype.cpp:426-433`) and the native
  class has no constructor (`postprocessor.cpp:57-63`), so both `loader` and `Level` are null on it.
- Its `level` field is `protected native` and not `readonly` (`level_postprocessor.zs:4`; export
  `postprocessor.cpp:618`), so a method of the subclass can store a `LevelLocals` reference in it. A field
  of a native struct type is a pointer (`src/common/scripting/frontend/zcc_compile.cpp:2229-2233`). Two
  sources of that pointer by code reading: a `LevelLocals` parameter (stock code passes one that way,
  `wadsrc/static/zscript/scriptutil/scriptutil.zs:154`) or any thinker's own `Level` field
  (`doombase.zs:187`). Left unset it is null and every native below crashes.
- The four natives that use only that pointer then act on the live level. `OffsetSectorPlane` and
  `SetSectorPlane` read `Level->sectors` behind a bounds test and write the plane equation directly
  (`postprocessor.cpp:99-145`; tests at `:106`, `:126`). `ClearSectorTags` and `ClearLineIDs` call the tag
  manager (`:151`, `:172`), which tests the index itself (`src/playsim/p_tags.cpp:85`, `:107`). None of the
  four reads `loader`, so with a valid `level` none of them crashes, whatever numbers are passed. With a
  null `level` all four are a null dereference in native code.
- `AddSectorTag` and `AddLineID` use the same pointer (`postprocessor.cpp:155-166`, `:176-187`) and do not crash at
  once, but they corrupt the tag tables at runtime: see the table.
- Natives that touch the loader (`SetVertex`, `SetLineVertexes`, `FlipLineSideRefs`, `SetLineSectorRef`,
  the vertex-height calls and every `*Thing*` call) dereference a null `loader` pointer on such an object
  (`postprocessor.cpp:61`, `:188-192`, `:470`, `:561`, `:586`, `:607`): a native crash, not a script error.
  Moving vertices and re-wiring lines stay walls.

What it gives, by code reading:

| Use | What the code does | What goes wrong |
|---|---|---|
| Re-slope or tilt a plane at runtime (`SetSectorPlane`) | the normal and `D` are stored exactly as given, with no normalising and no sign test (`postprocessor.cpp:127-141`). Everything that asks the plane for a height on the spot follows at once: physics queries, and wall tops and bottoms in the renderer (`src/rendering/hwrenderer/scene/hw_walls.cpp:2206-2209`) | the stale state listed below; a normal that is not unit length or points the wrong way is taken as is |
| Shift a plane along its normal (`OffsetSectorPlane`) | changes `D` and the texture reference height (`postprocessor.cpp:109-112`) | the same stale state except items 1, 2 and 7 below. `Sector.MoveFloor` / `MoveCeiling` do the same job with the collision pass (§8.1); there is no reason to use this one at runtime |
| Remove all tags of a sector or ids of a line (`ClearSectorTags`, `ClearLineIDs`) | the entries are blanked in place (`src/playsim/p_tags.cpp:83-119`), so tag searches stop matching | the sector's start index still points at the blanked entries, so `GetFirstSectorTag` returns -1 for it, not 0 (`p_tags.cpp:213-222`). The change is not in the save (tags are rebuilt from the map on load) |
| Add a tag or id (`AddSectorTag`, `AddLineID`) | **does not work**: the entry is appended after the end marker and never hashed, because `HashTags` runs once at load (`p_tags.cpp:48-75`, `:161-193`; `maploader.cpp:2776`) | for a sector with no tags the per-sector scan then runs past the end of the array (`p_tags.cpp:231-243`): an out-of-bounds read. Do not call these at runtime |

**Stale state after a plane equation is rewritten at runtime.** A normal mover does all of this on every
step (`src/playsim/mapthinkers/dsectoreffect.cpp:154-274`); the side door does none of it.

1. **The drawn floor or ceiling polygon.** The renderer re-makes a plane's flat vertices only when the
   plane's texture reference height differs from the value cached at the last build
   (`src/rendering/hwrenderer/hw_vertexbuilder.cpp:454-466`, rebuild at `:419-434`). `SetSectorPlane` does
   not touch that height. So after `SetSectorPlane` alone the flat is drawn where it was, while walls and
   physics use the new plane. By code reading a following `Sector.SetPlaneTexZ(pos, z, true)` with a
   changed `z` triggers the rebuild (`mapdata.zs:552`; `src/gamedata/r_defs.h:995-1000`).
2. **Per-vertex height lists**, used when walls are split at slope heights: re-made only for vertices
   marked dirty (`hw_walls.cpp:2161-2162`; `src/playsim/p_sectors.cpp:1632-1661`), and only the texture
   height setters mark them (`r_defs.h:1002-1007`, `:1126-1136`).
3. **Actor heights.** `floorz` and `ceilingz` of actors already in the sector are refreshed by
   `P_ChangeSector`, which every mover step calls (`dsectoreffect.cpp:175`;
   `src/playsim/p_map.cpp:7308-7464`). Without it nobody is re-seated or crushed: an actor standing still
   keeps its old `floorz` until something re-checks its position. `Actor.FindFloorCeiling()` exists for
   one actor (`actor.zs:816`).
4. **3D floors and light lists** of the sector and of sectors it controls: `P_Recalculate3DFloors` is
   called from `P_ChangeSector` (`p_map.cpp:7344`, `:7369`).
5. **Sector portals.** The check that switches a portal off when a plane passes it is called from
   `P_ChangeSector` (`p_map.cpp:7366`, `:7430`). Script can call `Sector.CheckPortalPlane(plane)` itself
   (`mapdata.zs:513`).
6. **Attached 3D midtextures and linked sectors** move only through the movers' `MoveAttached`
   (`dsectoreffect.cpp:132-146`).
7. **The overlap flag** `SECMF_OVERLAPPING` is re-tested only by the texture height setters
   (`r_defs.h:995-1007`; `p_sectors.cpp:1341-1351`).
8. **Interpolation:** none; the change shows in one step.

The plane equations are saved fields (`src/p_saveg.cpp:290-291`), so a rewritten plane is written to a
save. What a load then shows was not traced.

The subclass also needs its own `Apply(Name, String)` or the loader prints a message on every map load
(`postprocessor.cpp:73-78`); with one, the loader also runs it on every map load like any other
post-processor (§16.1). Treat this as unsupported: nothing was run, a wrong call is a hard crash on the
headset, and it is listed in "Not settled".

---

## 9. 3D floors

**What they are.** A control sector's floor and ceiling become a slab inside every sector with the target
tag. Authored with special 160 `Sector_Set3DFloor(tag, type, flags, alpha, hi-tag)` or 50
`ExtraFloor_LightOnly` on a line of the control sector. Both are load-only: the loader walks every line in
`Spawn3DFloors` (`specials.cpp:1024-1056`) and builds each slab with `P_Add3DFloor`
(`specials.cpp:923-1011`; `src/playsim/p_3dfloors.cpp:108`). `P_Add3DFloor` has no other caller outside
`p_3dfloors.cpp` (searched: `grep -rn 'P_Add3DFloor\|Set3DFloor(' src`).

**Type and flag arguments** are decoded at `specials.cpp:935-1009` into the `FF_*` bits listed in
`F3DFloor.EF3DFloorFlags` (`mapdata.zs:282-314`): solid, swimmable, non-solid; render inside; translucent
(alpha below 255), additive, fog volume, fade walls, flood, thin floor, upper or lower texture from the
target wall, no light shadow, no damage transfer.

**Script access** (`mapdata.zs:280-328`, `:493-494`, `:490-491`):

```
for (int i = 0; i < sec.Get3DFloorCount(); i++)
{
    F3DFloor ff = sec.Get3DFloor(i);
    if (!(ff.flags & F3DFloor.FF_EXISTS)) continue;
    double topz = ff.top.ZatPoint(pos.xy);      // top plane of the slab here
    Sector ctl = ff.model;                      // the control sector
}
```

`NextLowestFloorAt` and `NextHighestCeilingAt` return the 3D floor they found as a third value.

**Runtime changes.**

| Change | Verdict | How |
|---|---|---|
| Move a slab | EXISTS | move the control sector: `ff.model.MoveFloor/MoveCeiling`, or a floor or ceiling special on the control sector's tag |
| Retexture a slab | EXISTS | `ff.model.SetTexture(...)` for planes; the master line's side textures for the sides (`F3DFloor.master`, `mapdata.zs:320`) |
| Light or colour inside or under it | EXISTS | the control sector's light and colour setters |
| Change solidity, swimmability, alpha, or remove it | **WALL** | `F3DFloor.flags` and `alpha` are `readonly` (`mapdata.zs:319`, `:325`); no setter is declared |
| Add one | **WALL** | no runtime caller of `P_Add3DFloor` |

**Workaround for "remove":** move the control sector's planes together so the slab has no thickness, or
move it out of the target sector's height range.

**Quest cost: M.** Each slab adds planes and side quads to every target sector, drawn per eye.

---

## 10. Slopes

**Ways to make one, all at load.**

| Way | Where | Citations |
|---|---|---|
| `Plane_Align` (181) on a line: slope the front or back sector's floor or ceiling to meet the neighbour | line special, load-only | `slopes.cpp:450-550` (`SetSlopes` at `:520`) |
| `Plane_Copy` (118): copy a tagged sector's plane | line special, load-only | `slopes.cpp:558-599` |
| Slope things 9500-9503: line-to-point (`$SlopeFloorPointLine`, `$SlopeCeilingPointLine`) and angle-set (`$SetFloorSlope`, `$SetCeilingSlope`) | map things | `common.txt:87-90`; `slopes.cpp:52-113`, `:156-197`, `:378-420` |
| Copy-plane things 9510, 9511 | map things | `common.txt:91-92`; `slopes.cpp:121-148`, `:422-429` |
| Vavoom slope things 1500, 1501 | map things | `common.txt:32-33`; `slopes.cpp:206-244` |
| Vertex heights: things 1504, 1505, or UDMF `zfloor` / `zceiling` on the three vertices of a triangular sector | things or UDMF vertex keys | `common.txt:36-37`; `slopes.cpp:252-370`; `udmf.cpp:2356-2364` |
| Plane equation in UDMF: `floorplane_a..d`, `ceilingplane_a..d` | UDMF sector keys | `udmf.cpp:1926-1965` |
| From a mod, on someone else's map: `LevelPostProcessor.SetSectorPlane(sector, plane, normal, d)` | ZScript at load | `level_postprocessor.zs:15`; `postprocessor.cpp:116-145` |

**Reading a slope from script** (`mapdata.zs:263-278`): `sec.floorplane.isSlope()`,
`ZatPoint(xy)`, `Normal`, `D`, `PointOnSide(pos)`, `PointToDist(xy, z)`. `Sector.CenterFloor()`,
`LowestFloorAt`, `HighestCeilingAt` (`mapdata.zs:514-515`, `:571-572`) save the plane math.

**Runtime changes.** A sloped plane can be moved along its normal by every mover in §8.1. Its tilt cannot
change through the supported API: the plane fields are read-only and no native of `Sector` or `SecPlane`
rewrites the normal after load (§8.6). **WALL**, with one unsupported side door that was not run (§8.7).
Workaround: several pre-sloped sectors or 3D floors swapped by height, or a model.

**Gotcha.** `SetSectorPlane` with a zero Z normal falls back to a flat plane
(`postprocessor.cpp:136-141`).

---

## 11. Polyobjects

**Authoring.** A polyobject is a set of lines started by special 1 `Polyobj_StartLine` or built from
lines with special 5 `Polyobj_ExplicitLine`, plus an anchor thing (9300) and a spawn-spot thing (9301
normal, 9302 crushing, 9303 hurting) (`actionspecials.h:2`, `:6`; `common.txt:83-86`; spot collection at
`maploader.cpp:2873-2896`; `PO_Init` at `maploader.cpp:3259`). The thing's angle is the polyobject number
(`maploader.cpp:2885`).

**The specials** are the "Polyobjects" table in §4.1: rotate left/right, move, move-times-8, move-to,
move-to-spot, door swing, door slide, the `OR_` override variants, `Polyobj_Stop`, `Polyobj_StopSound`.
The movers live in `src/playsim/po_man.cpp:293-706`.

```
// ZScript: slide polyobject 3 east 128 units at speed 16.
Polyobj_Move(3, 16, 0, 128);
// Or with an explicit activator:
Level.ExecuteSpecial(Polyobj_MoveTo, null, null, false, 3, 32, 1024, -512);
```

**Script access: WALL beyond the specials.** No ZScript type for a polyobject exists. Search run:
`grep -rni polyobj wadsrc/static/zscript` finds only two level flags, a portal flag and a wall flag
(`constants.zs:1419`, `:1487`; `mapdata.zs:48`, `:102`), and `po_man.cpp` has no `DEFINE_ACTION_FUNCTION`.
A script cannot read a polyobject's position, angle or busy state. ACS can: `PolyWait`, and
`GetPolyobjX/Y` (ACSF 33, 34, §13.2). HACK: an ACS script that returns `GetPolyobjX` through
`ACS_NamedExecuteWithResult`.

**What a script can see:** sides of a polyobject carry `WALLF_POLYOBJ` (`mapdata.zs:102`), and MAPINFO
`grinding_polyobj` shows as `Level.polygrind` (`doombase.zs:467`; `g_mapinfo.cpp:1836`).

**Quest cost: S-M.** A moving polyobject unlinks and re-links itself on every move
(`po_man.cpp:861-891`).

---

## 12. Portals, stacked sectors, skyboxes, mirrors, horizons

### 12.1 Line portals

Authored with special 156 `Line_SetPortal` or 301 `Line_QuickPortal`; both are spawned at load
(`specials.cpp:786-789`, `:118`). Types and flags are in `LinePortal` (`mapdata.zs:31-71`): visual only,
teleporter, interactive, linked (static, part of the portal-group displacement table).

Script side: `Line.isLinePortal()`, `isVisualPortal()`, `getPortalDestination()`, `getPortalFlags()`,
`getPortalAlignment()`, `getPortalType()`, `getPortalDisplacement()`, `getPortalAngleDiff()`
(`mapdata.zs:230-237`); the array `Level.LinePortals` (`doombase.zs:422`); and the portal-aware math
helpers `Level.Vec2Offset`, `Vec3Offset`, `Vec2Diff`, `Vec3Diff`, `GetDisplacement`,
`GetPortalGroupCount` (`doombase.zs:522-530`).

**Runtime:** special 107 `Line_SetPortalTarget(thisid, destid)` retargets a portal, or disables it with a
destination that does not resolve. Linked portals refuse the change (`src/playsim/portal.cpp:341-374`).
Creating a portal on a line that was not one at load: **WALL** (`Line.portalindex` is `readonly`,
`mapdata.zs:224`; the spawner is loader code).

### 12.2 Sector portals and stacked sectors

Special 57 `Sector_SetPortal(tag, type, plane, misc, alpha)`, load-only. Types
(`specials.cpp:761-784`): 0 normal stacked portal, 1 copy to tagged sectors, 2 Eternity-style skybox, 3
flat plane portal, 4 horizon portal, 5 copy to a line, 6 linked (walk-through) portal. The older "thing
method" uses `StackPoint` things, editor numbers 9077 and 9078 (`common.txt:75-76`; `skies.zs:148-163`).
UDMF sector keys `portal_ceil_*` and `portal_floor_*` set blocking and overlay behaviour (§3.4).

Script side (`mapdata.zs:561-570`): `PortalBlocksView/Sight/Movement/Sound(plane)`, `PortalIsLinked`,
`GetPortalPlaneZ`, `GetPortalDisplacement`, `GetPortalType`, `GetOppositePortalGroup`, `ClearPortal`;
`Sector.PortalGroup` (`mapdata.zs:484`). `SectorPortal` types are at `mapdata.zs:4-12`.

**Runtime:** `ClearPortal` only. `Sector.Portals[2]` and `Level.SectorPortals` are `internal`
(`mapdata.zs:483`; `doombase.zs:423`), so a mod cannot assign a portal to a sector (fact 7). **WALL** for
"open a new sector portal". Workaround: author the portal, and hide it behind geometry you move away.

### 12.3 Skyboxes (sky viewpoints)

- A `SkyViewpoint` thing (9080) with tid 0 becomes the default skybox for the whole map
  (`skies.zs:50-59`; `common.txt:77`).
- A `SkyPicker` thing (9081) in a sector assigns the `SkyViewpoint` with the tid in `args[0]` to that
  sector's ceiling, floor or both (`skies.zs:101-136`; `common.txt:78`).
- `SkyCamCompat` (9083, 5006) is the Eternity-style viewpoint (`skies.zs:140-146`; `common.txt:41`, `:80`).
- MAPINFO `skybox = "texture"` is a different thing: a cube-map sky texture name (`g_mapinfo.cpp:1103`).
- `Level.GetSkyboxPortal(actor)` returns the portal index for a viewpoint actor (`doombase.zs:505`;
  native `portal.cpp:561-566`). A mod cannot then store it in a sector (the field is `internal`), so it is
  only useful to engine scripts. **A mod switches skyboxes by spawning a `SkyPicker` in the sector**, which
  does the write from engine code and destroys itself (`skies.zs:135`). BUILDABLE, cost S to switch.
- Destroying a viewpoint clears every portal that used it (`skies.zs:61-78`).

A moving skybox viewpoint gives a parallax sky for free. Rendering details belong to `16_RENDERING_WORLD`.

### 12.4 Mirrors and horizons

Special 182 `Line_Mirror` on a one-sided line makes a mirror; the hardware renderer checks the special and
the `gl_mirrors` cvar (`hw_walls.cpp:1346`). Special 9 `Line_Horizon` draws the wall as a horizon
(`hw_walls.cpp:2211`), and a missile that explodes against it is handled like a sky hit
(`src/playsim/p_mobj.cpp:1620`). Both are read from
`Line.special`, which is writable, so by code reading a script could turn a one-sided wall into a mirror
by assigning the number. Not run; see "Not settled".

**Quest cost: L** for anything in this section that is on screen. A portal, skybox or mirror is another
scene traversal, and the scene is drawn once per eye (`12_MODEL_LOOKS` fact 5).

---

## 13. ACS

### 13.1 What the VM supports

- **Formats:** old Hexen (`ACS\0`), enhanced (`ACSE`) and little-enhanced (`ACSe`) object files
  (`src/playsim/p_acs.cpp:2255-2275`; enum `src/playsim/p_acs.h:346`).
- **Opcodes:** 381 p-codes (`p_acs.cpp:473`). An unknown p-code prints a message and ends the script
  (`p_acs.cpp:7021-7024`).
- **Where modules come from:** the map's own `BEHAVIOR` (`src/maploader/maploader.cpp:2854-2859`); every
  library named in any `LOADACS` lump, looked up in the ACS library namespace (`p_acs.cpp:1923-1944`), which
  is the `acs/` folder of an archive or `A_START`..`A_END` in a WAD
  (`src/common/filesystem/source/filesystem.cpp:141`, `src/common/filesystem/source/file_wad.cpp:174`); and
  the lump named by MAPINFO `loadacs` (`src/gamedata/g_mapinfo.cpp:1718-1723`;
  `src/maploader/edata.cpp:658-665`). If any module fails its checks, all are unloaded for that map
  (`maploader.cpp:2860-2864`).
- **Script types** (`p_acs.h:319-337`): closed, open, respawn, death, enter, pickup, the three flag-return
  types, lightning, unloading, disconnect, return, event, kill, reopen. Kill scripts run for non-player
  deaths when the actor asks or gameinfo `forcekillscripts` is set (`src/playsim/p_interaction.cpp:422-424`).
- **Limits:** 20 local variables by default, 128 map variables per module, 256 world and 64 global
  variables and arrays (`p_acs.h:43-54`); a 4096-slot stack (`p_acs.cpp:547`); a script that runs 2,000,000
  instructions without waiting is killed unless it is flagged busy (`p_acs.cpp:6999-7004`).
- **Line specials from ACS** go through the same `P_ExecuteSpecial` table as everything else (§4), so the
  25 load-time names are no-ops there too.
- **Polyobjects:** `PolyWait` is a p-code (`p_acs.cpp:8340`).

### 13.2 Every extension function (`ACSF_`)

**List method:** the enum `EACSFunctions` (`p_acs.cpp:4683-4824`), ids computed from the explicit values in
the enum; "Handler line" is the first `case ACSF_x:` after the enum, inside `DLevelScript::CallFunction`
(`p_acs.cpp:5336-6841`). An id with no handler falls to the `default:` branch and returns 0
(`p_acs.cpp:6837-6840`). These are the functions a compiler reaches through `CallFunc`
(`p_acs.cpp:7252-7262`).

| Id | Name | Enum line | Handler line |
|---|---|---|---|
| 1 | `ACSF_GetLineUDMFInt` | 4685 | 5341 |
| 2 | `ACSF_GetLineUDMFFixed` | 4686 | 5345 |
| 3 | `ACSF_GetThingUDMFInt` | 4687 | 5349 |
| 4 | `ACSF_GetThingUDMFFixed` | 4688 | 5350 |
| 5 | `ACSF_GetSectorUDMFInt` | 4689 | 5354 |
| 6 | `ACSF_GetSectorUDMFFixed` | 4690 | 5358 |
| 7 | `ACSF_GetSideUDMFInt` | 4691 | 5362 |
| 8 | `ACSF_GetSideUDMFFixed` | 4692 | 5366 |
| 9 | `ACSF_GetActorVelX` | 4693 | 5370 |
| 10 | `ACSF_GetActorVelY` | 4694 | 5375 |
| 11 | `ACSF_GetActorVelZ` | 4695 | 5380 |
| 12 | `ACSF_SetActivator` | 4696 | 5407 |
| 13 | `ACSF_SetActivatorToTarget` | 4697 | 5419 |
| 14 | `ACSF_GetActorViewHeight` | 4698 | 5455 |
| 15 | `ACSF_GetChar` | 4699 | 5471 |
| 16 | `ACSF_GetAirSupply` | 4700 | 5485 |
| 17 | `ACSF_SetAirSupply` | 4701 | 5498 |
| 18 | `ACSF_SetSkyScrollSpeed` | 4702 | 5512 |
| 19 | `ACSF_GetArmorType` | 4703 | 5520 |
| 20 | `ACSF_SpawnSpotForced` | 4704 | 5572 |
| 21 | `ACSF_SpawnSpotFacingForced` | 4705 | 5576 |
| 22 | `ACSF_CheckActorProperty` | 4706 | 5580 |
| 23 | `ACSF_SetActorVelocity` | 4707 | 5584 |
| 24 | `ACSF_SetUserVariable` | 4708 | 5604 |
| 25 | `ACSF_GetUserVariable` | 4709 | 5633 |
| 26 | `ACSF_Radius_Quake2` | 4710 | 5686 |
| 27 | `ACSF_CheckActorClass` | 4711 | 5691 |
| 28 | `ACSF_SetUserArray` | 4712 | 5645 |
| 29 | `ACSF_GetUserArray` | 4713 | 5674 |
| 30 | `ACSF_SoundSequenceOnActor` | 4714 | 5705 |
| 31 | `ACSF_SoundSequenceOnSector` | 4715 | 5732 |
| 32 | `ACSF_SoundSequenceOnPolyobj` | 4716 | 5749 |
| 33 | `ACSF_GetPolyobjX` | 4717 | 5764 |
| 34 | `ACSF_GetPolyobjY` | 4718 | 5775 |
| 35 | `ACSF_CheckSight` | 4719 | 5786 |
| 36 | `ACSF_SpawnForced` | 4720 | 5832 |
| 37 | `ACSF_AnnouncerSound` | 4721 | **none** |
| 38 | `ACSF_SetPointer` | 4722 | 5392 |
| 39 | `ACSF_ACS_NamedExecute` | 4723 | 5836 |
| 40 | `ACSF_ACS_NamedSuspend` | 4724 | 5837 |
| 41 | `ACSF_ACS_NamedTerminate` | 4725 | 5838 |
| 42 | `ACSF_ACS_NamedLockedExecute` | 4726 | 5839 |
| 43 | `ACSF_ACS_NamedLockedExecuteDoor` | 4727 | 5840 |
| 44 | `ACSF_ACS_NamedExecuteWithResult` | 4728 | 5841 |
| 45 | `ACSF_ACS_NamedExecuteAlways` | 4729 | 5842 |
| 46 | `ACSF_UniqueTID` | 4730 | 5856 |
| 47 | `ACSF_IsTIDUsed` | 4731 | 5859 |
| 48 | `ACSF_Sqrt` | 4732 | 5863 |
| 49 | `ACSF_FixedSqrt` | 4733 | 5867 |
| 50 | `ACSF_VectorLength` | 4734 | 5871 |
| 51 | `ACSF_SetHUDClipRect` | 4735 | 5875 |
| 52 | `ACSF_SetHUDWrapWidth` | 4736 | 5884 |
| 53 | `ACSF_SetCVar` | 4737 | 5892 |
| 54 | `ACSF_GetUserCVar` | 4738 | 5900 |
| 55 | `ACSF_SetUserCVar` | 4739 | 5908 |
| 56 | `ACSF_GetCVarString` | 4740 | 5888 |
| 57 | `ACSF_SetCVarString` | 4741 | 5896 |
| 58 | `ACSF_GetUserCVarString` | 4742 | 5904 |
| 59 | `ACSF_SetUserCVarString` | 4743 | 5912 |
| 60 | `ACSF_LineAttack` | 4744 | 5917 |
| 61 | `ACSF_PlaySound` | 4745 | 5958 |
| 62 | `ACSF_StopSound` | 4746 | 6007 |
| 63 | `ACSF_strcmp` | 4747 | 6053 |
| 64 | `ACSF_stricmp` | 4748 | 6054 |
| 65 | `ACSF_StrLeft` | 4749 | 6082 |
| 66 | `ACSF_StrRight` | 4750 | 6083 |
| 67 | `ACSF_StrMid` | 4751 | 6103 |
| 68 | `ACSF_GetActorClass` | 4752 | 5698 |
| 69 | `ACSF_GetWeapon` | 4753 | 6127 |
| 70 | `ACSF_SoundVolume` | 4754 | 6029 |
| 71 | `ACSF_PlayActorSound` | 4755 | 5959 |
| 72 | `ACSF_SpawnDecal` | 4756 | 6142 |
| 73 | `ACSF_CheckFont` | 4757 | 6178 |
| 74 | `ACSF_DropItem` | 4758 | 6183 |
| 75 | `ACSF_CheckFlag` | 4759 | 6254 |
| 76 | `ACSF_SetLineActivation` | 4760 | 6282 |
| 77 | `ACSF_GetLineActivation` | 4761 | 6297 |
| 78 | `ACSF_GetActorPowerupTics` | 4762 | 6305 |
| 79 | `ACSF_ChangeActorAngle` | 4763 | 6326 |
| 80 | `ACSF_ChangeActorPitch` | 4764 | 6331 |
| 81 | `ACSF_GetArmorInfo` | 4765 | 5536 |
| 82 | `ACSF_DropInventory` | 4766 | 6217 |
| 83 | `ACSF_PickActor` | 4767 | 6345 |
| 84 | `ACSF_IsPointerEqual` | 4768 | 6390 |
| 85 | `ACSF_CanRaiseActor` | 4769 | 6407 |
| 86 | `ACSF_SetActorTeleFog` | 4770 | 6336 |
| 87 | `ACSF_SwapActorTeleFog` | 4771 | 6341 |
| 88 | `ACSF_SetActorRoll` | 4772 | 6429 |
| 89 | `ACSF_ChangeActorRoll` | 4773 | 6434 |
| 90 | `ACSF_GetActorRoll` | 4774 | 6439 |
| 91 | `ACSF_QuakeEx` | 4775 | 6265 |
| 92 | `ACSF_Warp` | 4776 | 6445 |
| 93 | `ACSF_GetMaxInventory` | 4777 | 6497 |
| 94 | `ACSF_SetSectorDamage` | 4778 | 6506 |
| 95 | `ACSF_SetSectorTerrain` | 4779 | 6523 |
| 96 | `ACSF_SpawnParticle` | 4780 | 6539 |
| 97 | `ACSF_SetMusicVolume` | 4781 | 6572 |
| 98 | `ACSF_CheckProximity` | 4782 | 6577 |
| 99 | `ACSF_CheckActorState` | 4783 | 6590 |
| 200 | `ACSF_CheckClass` | 4794 | 6603 |
| 201 | `ACSF_DamageActor` | 4795 | 6610 |
| 202 | `ACSF_SetActorFlag` | 4796 | 6620 |
| 203 | `ACSF_SetTranslation` | 4797 | 6649 |
| 204 | `ACSF_GetActorFloorTexture` | 4798 | 6702 |
| 205 | `ACSF_GetActorFloorTerrain` | 4799 | 6717 |
| 206 | `ACSF_StrArg` | 4800 | 6732 |
| 207 | `ACSF_Floor` | 4801 | 6736 |
| 208 | `ACSF_Round` | 4802 | 6744 |
| 209 | `ACSF_Ceil` | 4803 | 6740 |
| 210 | `ACSF_ScriptCall` | 4804 | 6748 |
| 211 | `ACSF_StartSlideshow` | 4805 | 6752 |
| 212 | `ACSF_GetSectorHealth` | 4806 | 6757 |
| 213 | `ACSF_GetLineHealth` | 4807 | 6785 |
| 214 | `ACSF_SetSubtitleNumber` | 4808 | 6819 |
| 215 | `ACSF_GetNetID` | 4809 | 5385 |
| 216 | `ACSF_SetActivatorByNetID` | 4810 | 5443 |
| 300 | `ACSF_GetLineX` | 4813 | 6802 |
| 301 | `ACSF_GetLineY` | 4814 | 6803 |
| 400 | `ACSF_SetSectorGlow` | 4818 | 6671 |
| 401 | `ACSF_SetFogDensity` | 4819 | 6689 |
| 19620 | `ACSF_GetTeamScore` | 4822 | **none** |
| 19621 | `ACSF_SetTeamScore` | 4823 | **none** |

Three ids have no handler: 37 `AnnouncerSound`, 19620 `GetTeamScore`, 19621 `SetTeamScore`. Ids 100-106
are reserved for another port and skipped (`p_acs.cpp:4784-4792`). The classic built-in ACS functions
(`Print`, `HudMessage`, `Spawn`, `SetActorProperty`, `ChangeFloor`, `GetCVar`, and the rest) are p-codes,
not `ACSF_` ids, and are not listed here; the p-code enum is `p_acs.cpp:85-473`.

Map-related groups in the table: UDMF user-key readers (1-8), line activation (76, 77),
sector damage, terrain, glow and fog (94, 95, 400, 401), polyobject position and sound (32-34), sector and
line health (212, 213), line geometry (300, 301), named-script control (39-45), `ScriptCall` (210).

### 13.3 Calling ACS from ZScript and DECORATE

| Call | Where | What it compiles to |
|---|---|---|
| `ACS_Execute(n, map, a1, a2, a3)` and the other numbered ACS specials (80-85, 226) | any ZScript or DECORATE code | special call (§4.2) |
| `ACS_NamedExecute('name', map, a1, a2, a3)`, `ACS_NamedSuspend`, `ACS_NamedTerminate`, `ACS_NamedLockedExecute`, `ACS_NamedLockedExecuteDoor`, `ACS_NamedExecuteAlways` | methods of `Actor` | each passes `-int(name)` to the numbered special (`wadsrc/static/zscript/actors/actor.zs:1380-1407`) |
| `ACS_NamedExecuteWithResult('name', a1..a4)`, `ACS_ScriptCall('name', a1..a4)` | methods of `Actor` | `ACS_ExecuteWithResult(-int(name), ...)` (`actor.zs:1400-1411`) |
| `CallACS("name", a1..a4)` or `ACS_NamedExecuteWithResult("name", ...)` as a bare global call | ZScript and DECORATE expressions | compiler built-in: special 84 with the first argument turned into a negative name index (`src/scripting/backend/codegen_doom.cpp:450-455`, `:638-642`); the first argument must be a constant |
| `Level.ExecuteSpecial(ACS_ExecuteWithResult, activator, line, false, -int('name'), a1..a4)` | any play-scope ZScript | the full form, with an activation line |

A negative script number means "named script" everywhere in the engine
(`src/serializer_doom.cpp:102`). `ACS_ExecuteWithResult` runs the script at once on the current map and
returns what it set with `SetResultValue`, up to the script's first wait (`src/playsim/p_lnspec.cpp:1989-1999`;
`p_acs.cpp:10574-10577`). The other forms return true or false and the script runs with the ACS thinker.
A call naming another map is deferred until that map loads (`p_acs.cpp:10590-10596`).

```
// ZScript, inside an actor
int phase = ACS_NamedExecuteWithResult('RSGetPhase');
ACS_NamedExecuteAlways('RSOpenArena', 0, phase);

// DECORATE state
POSS A 0 A_JumpIf(CallACS("RSGetPhase") >= 2, "Enraged")
```

### 13.4 Calling ZScript from ACS

`ScriptCall("ClassName", "FunctionName", args...)` is ACSF 210 (`p_acs.cpp:5203-5325`, dispatch at
`:6748-6750`). Rules from the code:

- The function must be static (`p_acs.cpp:5222-5225`). An unknown class or function, a non-static
  function, a bad argument type, too many or too few arguments are all **fatal errors**
  (`p_acs.cpp:5212-5225`, `:5238-5241`, `:5269-5272`, `:5274-5280`).
- If the function's first parameter is an `Actor`, the script's activator is passed there automatically
  (`p_acs.cpp:5231-5235`).
- Parameter types allowed: `int`, `Color`, `bool`, `double` (from ACS fixed point), `Name`, `String`,
  `Sound` (`p_acs.cpp:5244-5268`). Return types: the same set or void (`p_acs.cpp:5283-5322`).

```
// ZScript
class RSBridge
{
    static int ArenaState(Actor activator, int which)
    {
        return (activator && activator.player) ? which + 1 : 0;
    }
}

// ACS source (compiled off-device)
script "RSAsk" (void) { SetResultValue(ScriptCall("RSBridge", "ArenaState", 4)); }
```

ACS can also read and write actor script variables with `SetUserVariable` / `GetUserVariable` (ACSF 24,
25), and user arrays (28, 29).

### 13.5 No ACS compiler on the device: what is and is not lost

Nothing is lost at runtime. The engine never compiles ACS: it loads object code only (the header check at
`p_acs.cpp:2255-2275`), and the source-lump name `SCRIPTS` is commented out of the map-lump table
(`src/p_openmap.cpp:85`). A mod ships compiled `BEHAVIOR` lumps and compiled libraries. What is lost is
only the ability to change ACS on the headset: every ACS edit needs a PC compile. **WALL:** "compile ACS
at load"; missing piece: any ACS front end in `src/playsim/p_acs.cpp`.

If a mod must carry logic that can be edited as text on the device, put it in ZScript (compiled at
startup from text) and keep ACS for maps that already have it.

**Gotchas.**
- `ScriptCall` errors are fatal, not console warnings. A typo in a class name aborts to the console.
- MAPINFO `loadacs` loads one extra lump per map by short name (`edata.cpp:660-664`).
- Typed scripts run from every loaded module, so a `LOADACS` library's ENTER script runs on every map
  (`p_acs.cpp:3267-3295`).

---

## 14. MAPINFO in full

### 14.1 Lumps and order

1. The base file for the game, from the engine pk3 only; a mod file overriding it is a fatal error
   (`g_mapinfo.cpp:2694-2705`).
2. Every `MAPINFO`, `ZMAPINFO` and `UMAPINFO` lump in load order (`g_mapinfo.cpp:2712-2716`), with these
   skips inside one archive: `MAPINFO` is skipped if the archive has `ZMAPINFO`; `UMAPINFO` is skipped if
   the archive has `ZMAPINFO` or `MAPINFO` (`g_mapinfo.cpp:2718-2736`).
3. `ZMAPINFO` is parsed in the new (brace) format only; `MAPINFO` may be old or new format and the parser
   decides as it goes (`g_mapinfo.cpp:2740`). Blocks that need the new format say so at
   `g_mapinfo.cpp:2518-2600`.
4. UMAPINFO entries are collected and committed against the defaults before the next regular MAPINFO
   (`g_mapinfo.cpp:2739`, `:2746`, `:2749`).
5. A `COMPLVL` lump with `vanilla`, `boom`, `mbf` or `mbf21` sets default compatibility flags for Doom
   (`g_mapinfo.cpp:2647-2691`).
6. An `include "file"` line pulls in another lump (`g_mapinfo.cpp:2443-2464`).

After parsing, zero episodes or zero skills is a fatal error (`g_mapinfo.cpp:2751-2758`), and every map
named as a `secretnext` target is marked secret (`g_mapinfo.cpp:2760-2776`).

### 14.2 Top-level blocks (`ParseMapInfo`, `g_mapinfo.cpp:2425-2608`)

`include` (2443), `gamedefaults` (2466), `defaultmap` (2472), `adddefaultmap` (2477), `map` (2482),
`clusterdef` / `cluster` (2497), `episode` (2501), `clearepisodes` (2505), `skill` (2509), `clearskills`
(2513), `gameinfo` (2518), `intermission` (2530), `doomednums` (2542), `damagetype` (2554), `spawnnums`
(2566), `conversationids` (2578), `automap` / `automap_overlay` (2590). Anything else is a parse error
(`:2604`).

### 14.3 `map` block

Header: `map <lump> ["title" | lookup "KEY"]` (`g_mapinfo.cpp:2134-2248`, `lookup` at `:2195`).

**Options with a value** (`DEFINE_MAP_OPTION`, `g_mapinfo.cpp:1005-1733`; list method: every
`DEFINE_MAP_OPTION(` line). No other file defines one (searched `grep -rn DEFINE_MAP_OPTION src`):

`levelnum` (1005), `next` (1012), `lightningsound` (1018), `author` (1025), `label` (1032), `secretnext` (1039), `secret` (1045), `cluster` (1051), `sky1` (1074), `sky2` (1088), `skybox` (1103), `fade` (1110), `outsidefog` (1117), `titlepatch` (1124), `partime` (1139), `par` (1146), `sucktime` (1153), `music` (1160), `intermusic` (1166), `mapintermusic` (1172), `fadetable` (1184), `colormap` (1190), `evenlighting` (1196), `cdtrack` (1201), `cdid` (1208), `warptrans` (1215), `vertwallshade` (1222), `horizwallshade` (1229), `gravity` (1236), `nogravity` (1243), `aircontrol` (1248), `airsupply` (1255), `interpic` (1262), `exitpic` (1269), `enterpic` (1276), `exitanim` (1283), `enteranim` (1290), `specialaction` (1297), `PrecacheSounds` (1322), `EventHandlers` (1341), `PrecacheTextures` (1352), `PrecacheClasses` (1364), `redirect` (1376), `cvar_redirect` (1385), `sndseq` (1394), `sndinfo` (1401), `soundinfo` (1408), `translator` (1415), `deathsequence` (1422), `slideshow` (1429), `bordertexture` (1436), `f1` (1442), `teamdamage` (1448), `mapbackground` (1455), `exittext` (1461), `textmusic` (1470), `textflat` (1479), `textpic` (1488), `defaultenvironment` (1497), `hazardcolor` (1527), `hazardflash` (1534), `fogdensity` (1541), `outsidefogdensity` (1548), `skyfog` (1555), `pixelratio` (1562), `brightfog` (1570), `lightmode` (1577), `lightblendmode` (1593), `notexturefill` (1644), `lightadditivesurfaces` (1657), `skyrotate` (1670), `skyrotate2` (1684), `fs_nocheckposition` (1698), `edata` (1711), `loadacs` (1718), `intro` (1725), `outro` (1730).

**Flags and compatibility switches** (`MapFlagHandlers[]`, `g_mapinfo.cpp:1765-1916`; list method: every
string in the table). How each kind is applied is at `g_mapinfo.cpp:1934-2059`:

`nointermission` (1767), `intermission` (1768), `doublesky` (1769), `nosoundclipping` (1770), `allowmonstertelefrags` (1771), `map07special` (1772), `baronspecial` (1773), `cyberdemonspecial` (1774), `spidermastermindspecial` (1775), `minotaurspecial` (1776), `dsparilspecial` (1777), `ironlichspecial` (1778), `e1m8special` (1779), `e2m8special` (1780), `e3m8special` (1781), `e4m8special` (1782), `e4m6special` (1783), `specialaction_exitlevel` (1784), `specialaction_opendoor` (1785), `specialaction_lowerfloor` (1786), `specialaction_lowerfloortohighest` (1787), `specialaction_killmonsters` (1788), `lightning` (1789), `smoothlighting` (1790), `noautosequences` (1791), `autosequences` (1792), `forcenoskystretch` (1793), `skystretch` (1794), `allowfreelook` (1795), `nofreelook` (1796), `allowjump` (1797), `nojump` (1798), `fallingdamage` (1799), `oldfallingdamage` (1800), `forcefallingdamage` (1801), `strifefallingdamage` (1802), `nofallingdamage` (1803), `noallies` (1804), `filterstarts` (1805), `useplayerstartz` (1806), `randomplayerstarts` (1807), `activateowndeathspecials` (1808), `killeractivatesdeathspecials` (1809), `missilesactivateimpactlines` (1810), `missileshootersactivateimpactlines` (1811), `noinventorybar` (1812), `deathslideshow` (1813), `strictmonsteractivation` (1814), `laxmonsteractivation` (1815), `additive_scrollers` (1816), `keepfullinventory` (1817), `resetitems` (1818), `monsterfallingdamage` (1819), `nomonsterfallingdamage` (1820), `clipmidtextures` (1821), `wrapmidtextures` (1822), `allowcrouch` (1823), `nocrouch` (1824), `pausemusicinmenus` (1825), `noinfighting` (1826), `normalinfighting` (1827), `totalinfighting` (1828), `infiniteflightpowerup` (1829), `noinfiniteflightpowerup` (1830), `allowrespawn` (1831), `teamplayon` (1832), `teamplayoff` (1833), `checkswitchrange` (1834), `nocheckswitchrange` (1835), `grinding_polyobj` (1836), `no_grinding_polyobj` (1837), `resetinventory` (1838), `resethealth` (1839), `endofgame` (1840), `nostatistics` (1841), `noautosavehint` (1842), `forgetstate` (1843), `rememberstate` (1844), `unfreezesingleplayerconversations` (1845), `spawnwithweaponraised` (1846), `needclustertext` (1847), `noclustertext` (1848), `forcefakecontrast` (1849), `nolightfade` (1850), `nocoloredspritelighting` (1851), `forceworldpanning` (1852), `propermonsterfallingdamage` (1853), `disableshadowmap` (1854), `enableshadowmap` (1855), `enableskyboxao` (1856), `disableskyboxao` (1857), `avoidmelee` (1858), `attenuatelights` (1859), `nofogofwar` (1860), `nobotnodes` (1861), `nopassover` (1862), `passover` (1863), `compat_shorttex` (1864), `compat_stairs` (1865), `compat_limitpain` (1866), `compat_nopassover` (1867), `compat_notossdrops` (1868), `compat_useblocking` (1869), `compat_nodoorlight` (1870), `compat_ravenscroll` (1871), `compat_soundtarget` (1872), `compat_dehhealth` (1873), `compat_trace` (1874), `compat_dropoff` (1875), `compat_boomscroll` (1876), `compat_invisibility` (1877), `compat_silent_instant_floors` (1878), `compat_sectorsounds` (1879), `compat_missileclip` (1880), `compat_crossdropoff` (1881), `compat_anybossdeath` (1882), `compat_minotaur` (1883), `compat_mushroom` (1884), `compat_mbfmonstermove` (1885), `compat_corpsegibs` (1886), `compat_vileghosts` (1887), `compat_noblockfriends` (1888), `compat_spritesort` (1889), `compat_light` (1890), `compat_polyobj` (1891), `compat_maskedmidtex` (1892), `compat_badangles` (1893), `compat_floormove` (1894), `compat_soundcutoff` (1895), `compat_pointonline` (1896), `compat_multiexit` (1897), `compat_teleport` (1898), `compat_pushwindow` (1899), `compat_checkswitchrange` (1900), `compat_explode1` (1901), `compat_explode2` (1902), `compat_railing` (1903), `compat_scriptwait` (1904), `compat_avoidhazards` (1905), `compat_stayonlift` (1906), `compat_nombf21` (1907), `compat_voodoozombies` (1908), `compat_noacsargcheck` (1909), `cd_start_track` (1910), `cd_end1_track` (1911), `cd_end2_track` (1912), `cd_end3_track` (1913), `cd_intermission_track` (1914), `cd_title_track` (1915).

An unknown key in a map block prints a message and is skipped (`g_mapinfo.cpp:2082-2087`).

Groups worth knowing for a mod:

- **Flow:** `next`, `secretnext`, `cluster`, `redirect`, `cvar_redirect`, `endofgame`, `nointermission`,
  `intro`, `outro`, `exitpic`, `enterpic`, `exitanim`, `enteranim`, `interpic`, `intermusic`. A `next`
  value may be an end sequence instead of a map (`g_mapinfo.cpp:974-996`;
  `src/intermission/intermission_parse.cpp:807-881`): `EndGame1`-style letter codes (`:821-834`), an
  `endgame { ... }` block with keys `pic` (671), `hscroll` (678), `vscroll` (690), `cast` (700), `music` (705), or one of `endpic` (835), `endbunny` (841), `endcast` (845), `enddemon` (849), `endchess` (853), `endunderwater` (857), `endbuystrife` (861), `endtitle` (865), `endsequence` (869).
- **Sky and fog:** `sky1`, `sky2`, `skybox`, `doublesky`, `skyrotate`, `skyrotate2`, `fade`, `outsidefog`,
  `fogdensity`, `outsidefogdensity`, `skyfog`, `lightning`, `lightmode`, `brightfog`, `pixelratio`.
- **Physics:** `gravity`, `aircontrol`, `airsupply`, `nojump`/`allowjump`, `nocrouch`/`allowcrouch`,
  `nofreelook`/`allowfreelook`, falling-damage switches. (Use is in `09_MOVEMENT`.)
- **Mod hooks:** `EventHandlers` adds event handler classes for this map only (`g_mapinfo.cpp:1341`),
  `specialaction` (§4.2), `loadacs`, `edata`, `translator`, `PrecacheSounds/Textures/Classes`.
- **Inventory on entry:** `resetinventory`, `resethealth`, `resetitems`, `keepfullinventory`,
  `spawnwithweaponraised`.

Cutscene sub-block keys for `intro` / `outro` (`ParseCutscene`, `g_mapinfo.cpp:796-812`): `video` (803), `function` (804), `sound` (805), `soundid` (806), `fps` (807), `transitiononly` (808), `delete` (809), `clear` (810).

### 14.4 `cluster` / `clusterdef` (`ParseCluster`, `g_mapinfo.cpp:821-964`)

`name` (838), `entertext` (844), `exittext` (859), `music` (874), `flat` (879), `pic` (884), `hub` (890), `allowintermission` (894), `cdtrack` (898), `cdid` (904), `entertextislump` (910), `exittextislump` (914), `intro` (918), `outro` (922), `gameover` (926).

`hub` makes the cluster a hub: maps in it keep their state when you leave and return (§18).

### 14.5 `episode` (`ParseEpisodeInfo`, `g_mapinfo.cpp:2264-2397`)

Header `episode <map> [teaser <map>]`, then: `teaser` (2281), `optional` (2294), `extended` (2299), `name` (2304), `picname` (2310), `remove` (2318), `key` (2322), `noskillmenu` (2328), `intro` (2332).

### 14.6 `skill` (`ParseSkill`, `src/gamedata/g_skill.cpp:55-357`)

`ammofactor` (101), `doubleammofactor` (107), `dropammofactor` (113), `damagefactor` (119), `kickbackfactor` (125), `fastmonsters` (131), `slowmonsters` (135), `disablecheats` (139), `easybossbrain` (143), `easykey` (147), `autousehealth` (151), `nomenu` (155), `playerrespawn` (159), `respawntime` (163), `respawnlimit` (169), `Aggressiveness` (175), `SpawnFilter` (181), `baby` (191), `easy` (192), `normal` (193), `hard` (194), `nightmare` (195), `spawnmulti` (198), `spawnmulticooponly` (202), `InstantReaction` (206), `ACSReturn` (210), `ReplaceActor` (217), `Name` (228), `PlayerClassName` (234), `PicName` (243), `MustConfirm` (249), `Key` (268), `TextColor` (274), `MonsterHealth` (280), `FriendlyHealth` (286), `NoPain` (292), `ArmorFactor` (296), `HealthFactor` (302), `NoInfighting` (308), `TotalInfighting` (312), `DefaultSkill` (316).

(`baby easy normal hard nightmare` are the values of `SpawnFilter`.) A script reads the current skill's
numbers with `G_SkillPropertyInt/Float` and `G_SkillName` (`wadsrc/static/zscript/doombase.zs:121-123`).

### 14.7 `gameinfo` (`ParseGameInfo`, `src/gamedata/gi.cpp:271-478`)

List method: the `intro` sub-block, every `nextKey.CompareNoCase("...")` and the first string of every
`GAMEINFOKEY_*` line. Unknown keys are ignored with a developer message (`gi.cpp:468-475`).

`intro` (279), `weaponslot` (288), `border` (307), `armoricons` (343), `maparrow` (356), `dialogue` (367), `cheatKey` (375), `easyKey` (376), `titlePage` (377), `addcreditPage` (378), `CreditPage` (379), `addplayerclasses` (380), `playerclasses` (381), `titleMusic` (382), `titleTime` (383), `advisoryTime` (384), `pageTime` (385), `chatSound` (386), `finaleMusic` (387), `finaleFlat` (388), `finalePage` (389), `addinfoPage` (390), `infoPage` (391), `precacheclasses` (392), `precachetextures` (393), `precachesounds` (394), `addeventhandlers` (395), `eventhandlers` (396), `BasicArmorClass` (397), `HexenArmorClass` (398), `pausesign` (399), `quitSound` (400), `borderFlat` (401), `telefogheight` (402), `gibfactor` (403), `defKickback` (404), `fullscreenautoaspect` (405), `SkyFlatName` (406), `translator` (407), `pickupcolor` (408), `defaultbloodcolor` (409), `defaultbloodparticlecolor` (410), `backpacktype` (411), `statusbar` (412), `statusbarclass` (413), `althudclass` (414), `intermissionMusic` (415), `CursorPic` (416), `MessageBoxClass` (417), `HelpMenuClass` (418), `MenuDelegateClass` (419), `noloopfinalemusic` (420), `drawreadthis` (421), `swapmenu` (422), `dontcrunchcorpses` (423), `correctprintbold` (424), `forcetextinmenus` (425), `forcenogfxsubstitution` (426), `intermissioncounter` (427), `nightmarefast` (428), `dimcolor` (429), `dimamount` (430), `bluramount` (431), `menuslidercolor` (432), `menusliderbackcolor` (433), `definventorymaxamount` (434), `defaultrespawntime` (435), `defaultdropstyle` (436), `endoom` (437), `addquitmessages` (438), `quitmessages` (439), `menufontcolor_title` (440), `menufontcolor_label` (441), `menufontcolor_value` (442), `menufontcolor_action` (443), `menufontcolor_header` (444), `menufontcolor_highlight` (445), `menufontcolor_selection` (446), `menubackbutton` (447), `textscreenx` (448), `textscreeny` (449), `defaultendsequence` (450), `defaultconversationmenuclass` (451), `statscreen_mapnamefont` (452), `statscreen_finishedfont` (453), `statscreen_enteringfont` (454), `statscreen_contentfont` (455), `statscreen_authorfont` (456), `norandomplayerclass` (457), `forcekillscripts` (458), `adddialogues` (459), `statscreen_single` (460), `statscreen_coop` (461), `statscreen_dm` (462), `normforwardmove` (463), `normsidemove` (464), `nomergepickupmsg` (465), `hidepartimes` (466).

Keys a gameplay mod most often needs: `addeventhandlers` / `eventhandlers` (register `StaticEventHandler`
and `EventHandler` classes), `playerclasses` / `addplayerclasses`, `weaponslot`, `statusbarclass`,
`precacheclasses/textures/sounds`, `adddialogues`, `forcekillscripts`, `defaultconversationmenuclass`,
`dimcolor/dimamount`, `normforwardmove/normsidemove`.

### 14.8 `doomednums`, `spawnnums`, `conversationids`

- `doomednums { <num> = <Class or $Special> [, noskillflags] [, <special>, args...] }` maps an editor
  number to an actor class, optionally with a default special and args
  (`src/gamedata/g_doomedmap.cpp:148-260`). The `$` names are the built-in special things
  (`g_doomedmap.cpp:44-69`): player starts, polyobject anchors and spawns, slope things, vertex heights,
  sound-sequence override, `$EDThing`.
- `spawnnums { <num> = <Class> }` gives a class a number for `Thing_Spawn`-style specials
  (`g_doomedmap.cpp:418-422`; shared parser `:372-416`).
- `conversationids { <num> = <Class> }` gives a class a Strife dialogue id (`g_doomedmap.cpp:424-428`).

```
// ZMAPINFO
doomednums { 21001 = RSArenaGate   21002 = RSSwitchProp, ACS_Execute, 5 }
spawnnums  { 201 = RSDrone }
```

The special after the class is a number or a special name with a non-negative argument minimum
(`g_doomedmap.cpp:202-213`), and its arguments are numbers only (`g_doomedmap.cpp:225-239`), so a named
script cannot be given here; set a named script on the map thing or in the actor instead.

### 14.9 `damagetype` (`ParseDamageDefinition`, `src/gamedata/info.cpp:941-979`)

`damagetype <Name> { ... }` with: `FACTOR` (951), `OBITUARY` (958), `REPLACEFACTOR` (964), `NOARMOR` (968). Script side: `DamageTypeDefinition.IgnoreArmor(type)`
(`doombase.zs:75-78`). The damage model itself is `28_GAMEPLAY_CLASSES`.

### 14.10 `automap` / `automap_overlay` (`ParseAMColors`, `src/am_map.cpp:761-832`)

Keys: `base` = `"doom"`, `"raven"` or `"strife"` (must come first, `am_map.cpp:778-797`), `showlocks`
(`:799`), and one colour per name in `ColorNames[]` (`am_map.cpp:368-395`): `Background` (369), `YourColor` (370), `WallColor` (371), `TwoSidedWallColor` (372), `FloorDiffWallColor` (373), `CeilingDiffWallColor` (374), `ExtraFloorWallColor` (375), `ThingColor` (376), `ThingColor_Item` (377), `ThingColor_CountItem` (378), `ThingColor_Monster` (379), `ThingColor_NocountMonster` (380), `ThingColor_Friend` (381), `SpecialWallColor` (382), `SecretWallColor` (383), `GridColor` (384), `XHairColor` (385), `NotSeenColor` (386), `LockedColor` (387), `IntraTeleportColor` (388), `InterTeleportColor` (389), `SecretSectorColor` (390), `UnexploredSecretColor` (391), `PortalColor` (392), `AlmostBackgroundColor` (393).

### 14.11 `intermission` (`ParseIntermission`, `src/intermission/intermission_parse.cpp:622-634`)

`intermission <Name> { <action> { keys } ... }`. Action types (`intermission_parse.cpp:553-614`) and the
keys of every action class (`:75-545`): `music` (89), `cdmusic` (102), `Time` (115), `Background` (130), `Sound` (148), `Subtitle` (155), `Draw` (162), `DrawConditional` (177), `FadeType` (263), `WipeType` (302), `Position` (332), `TextLump` (342), `Text` (374), `TextColor` (391), `TextDelay` (398), `textspeed` (413), `CastName` (437), `CastClass` (444), `AttackSound` (451), `ScrollDirection` (499), `InitialDelay` (507), `ScrollTime` (522), `Background2` (537), `image` (558), `scroller` (562), `cast` (566), `cutscene` (570), `Fader` (574), `Wiper` (578), `TextScreen` (582), `GotoTitle` (586), `Link` (591). How these play is `30_GAME_FLOW`.

---

## 15. UMAPINFO (`src/gamedata/umapinfo.cpp`)

Supported. `ParseUMapInfo` is at `umapinfo.cpp:372-420`; entries are merged into the level table by
`CommitUMapinfo` (`umapinfo.cpp:424`). Keys the parser reads (`umapinfo.cpp:135-299`; list method: every
`pname.CompareNoCase("...")`): `levelname` (138), `author` (143), `label` (148), `next` (167), `nextsecret` (171), `levelpic` (175), `skytexture` (179), `music` (183), `endpic` (187), `endcast` (191), `endbunny` (197), `endgame` (203), `exitpic` (209), `enterpic` (213), `exitanim` (217), `enteranim` (221), `nointermission` (225), `partime` (230), `intertext` (235), `intertextsecret` (240), `interbackdrop` (245), `intermusic` (249), `episode` (253), `bossaction` (299).

An unknown key is skipped (`umapinfo.cpp:328-343`). `bossaction` ties a monster class's death to a
Doom-format line type number and a tag (`umapinfo.cpp:299-327`). UMAPINFO cannot express ZDoom-only options (no `EventHandlers`, no `loadacs`:
neither name appears in the file). A mod that targets this engine should use `ZMAPINFO`; remember it then
hides any `UMAPINFO` in the same archive (§14.1).

---

## 16. `LevelPostProcessor`: patching a map at load

### 16.1 How it runs

`MapLoader::PostProcessLevel` walks every class, and for each one derived from `LevelPostProcessor` it
looks up a function named `Apply` **declared on that class**, checks it takes `(Name, String)`, creates
one object, calls `Apply(checksum, mapname)` and destroys the object
(`src/maploader/postprocessor.cpp:67-97`). A subclass with no `Apply` of its own, or the wrong signature,
is skipped with a console message (`postprocessor.cpp:74-85`).

It runs after the map lumps are parsed and before nodes, sector grouping and `Plane_Align`
(`maploader.cpp:3179`, `:2780`), slope things, 3D floors, thing spawning, `SpawnSpecials` and polyobjects
(`maploader.cpp:3037` versus `:3198-3259`). So anything it writes, including load-time specials, is seen
by the loader as if the map author had put it there.

The stock compatibility fixes are one such class, `LevelCompatibility`, a single `switch` on the map
checksum with 197 `case` labels (`wadsrc/static/zscript/level_compatibility.zs:1-6`; count by
`grep -c "case '"`). A mod's class runs as well as it, not instead of it. The order between classes is the
class table order (`postprocessor.cpp:69`); see "Not settled".

### 16.2 The API (`wadsrc/static/zscript/level_postprocessor.zs`)

All members are `protected`: they are callable only from inside a subclass. The class can also be
instantiated by a mod at runtime; what that does is in §8.7.

#### `LevelPostProcessor` (`level_postprocessor.zs:2-131`)

- Constants: `const SKILLS_ALL = 31` (17), `const MODES_ALL = MTF_SINGLE | MTF_COOPERATIVE | MTF_DEATHMATCH` (18).

Fields (1 declarations):

| Line | Declaration |
|---|---|
| 4 | `protected native LevelLocals level` |

Methods (49):

| Line | Signature |
|---|---|
| 6 | `protected void Apply(Name checksum, String mapname)` |
| 10 | `protected native void ClearSectorTags(int sector)` |
| 11 | `protected native void AddSectorTag(int sector, int tag)` |
| 12 | `protected native void ClearLineIDs(int line)` |
| 13 | `protected native void AddLineID(int line, int tag)` |
| 14 | `protected native void OffsetSectorPlane(int sector, int plane, double offset)` |
| 15 | `protected native void SetSectorPlane(int sector, int plane, vector3 normal, double d)` |
| 20 | `protected native uint GetThingCount()` |
| 21 | `protected native uint AddThing(int ednum, Vector3 pos, int angle = 0, uint skills = SKILLS_ALL, uint flags = MODES_ALL)` |
| 23 | `protected native int GetThingEdNum(uint thing)` |
| 24 | `protected native void SetThingEdNum(uint thing, int ednum)` |
| 26 | `protected native vector3 GetThingPos(uint thing)` |
| 27 | `protected native void SetThingXY(uint thing, double x, double y)` |
| 28 | `protected native void SetThingZ(uint thing, double z)` |
| 30 | `protected native int GetThingAngle(uint thing)` |
| 31 | `protected native void SetThingAngle(uint thing, int angle)` |
| 33 | `protected native uint GetThingSkills(uint thing)` |
| 34 | `protected native void SetThingSkills(uint thing, uint skills)` |
| 36 | `protected native uint GetThingFlags(uint thing)` |
| 37 | `protected native void SetThingFlags(uint thing, uint flags)` |
| 39 | `protected native int GetThingID(uint thing)` |
| 40 | `protected native void SetThingID(uint thing, int id)` |
| 42 | `protected native int GetThingSpecial(uint thing)` |
| 43 | `protected native void SetThingSpecial(uint thing, int special)` |
| 45 | `protected native int GetThingArgument(uint thing, uint index)` |
| 46 | `protected native Name GetThingStringArgument(uint thing)` |
| 47 | `protected native void SetThingArgument(uint thing, uint index, int value)` |
| 48 | `protected native void SetThingStringArgument(uint thing, Name value)` |
| 50 | `protected native void SetVertex(uint vertex, double x, double y)` |
| 51 | `protected native double, bool GetVertexZ(uint vertex, int plane)` |
| 52 | `protected native void SetVertexZ(uint vertex, int plane, double z)` |
| 53 | `protected native void RemoveVertexZ(uint vertex, int plane)` |
| 54 | `protected native void SetLineVertexes(uint Line, uint v1, uint v2)` |
| 55 | `protected native void FlipLineSideRefs(uint Line)` |
| 56 | `protected native void SetLineSectorRef(uint line, uint side, uint sector)` |
| 57 | `protected native Actor GetDefaultActor(Name actorclass)` |
| 59 | `protected void FlipLineVertexes(uint Line)` |
| 66 | `protected void FlipLineCompletely(uint Line)` |
| 72 | `protected void SetWallTexture(int line, int side, int texpart, String texture)` |
| 77 | `protected void SetWallTextureID(int line, int side, int texpart, TextureID texture)` |
| 82 | `protected void SetLineFlags(int line, int setflags, int clearflags = 0)` |
| 87 | `protected void SetLineActivation(int line, int acttype)` |
| 92 | `protected void ClearLineSpecial(int line)` |
| 97 | `protected void SetLineSpecial(int line, int special, int arg1 = 0, int arg2 = 0, int arg3 = 0, int arg4 = 0, int arg5 = 0)` |
| 107 | `protected void SetSectorSpecial(int sectornum, int special)` |
| 112 | `protected void SetSectorTextureID(int sectornum, int plane, TextureID texture)` |
| 117 | `protected void SetSectorTexture(int sectornum, int plane, String texture)` |
| 122 | `protected void SetSectorLight(int sectornum, int newval)` |
| 127 | `protected void SetWallYScale(int line, int side, int texpart, double scale)` |

Natives are in `postprocessor.cpp:99-619`. Points the declarations do not show:

- `SetVertex`, `SetLineVertexes`, `FlipLineSideRefs` and `SetLineSectorRef` force a node rebuild for the
  map (`postprocessor.cpp:470`, `:561`, `:586`, `:607`). That costs load time on Quest, once per load of
  that map.
- `AddThing` appends to the list of map things before they are spawned; `ednum` is resolved through the
  editor-number table (`postprocessor.cpp:195-229`). There is no "remove thing"; set its editor number to 0
  with `SetThingEdNum`, as the stock fixes do (search `SetThingEdNum(` in `level_compatibility.zs`).
- `OffsetSectorPlane` and `SetSectorPlane` edit the plane equation directly (`postprocessor.cpp:99-145`):
  the only script-side writer of a slope.
- `SetVertexZ` / `RemoveVertexZ` set the per-vertex heights used for vertex slopes
  (`postprocessor.cpp:474-541`).
- The script helpers at `level_postprocessor.zs:59-130` are plain ZScript over the normal `Level` arrays,
  so everything in §8 is also available here.
- New lines, sides, sectors and vertices cannot be added here either: the arrays are already allocated
  (fact 1) and the class has no such member.

```
class RSMapPatch : LevelPostProcessor
{
    protected void Apply(Name checksum, String mapname)
    {
        if (!(mapname ~== "MAP01")) return;
        // Turn line 12 into a 3D-floor control line for sector tag 40 (load-time special, works here).
        SetLineSpecial(12, Sector_Set3DFloor, 40, 1, 0, 255);
        AddSectorTag(7, 40);
        // Add a start-of-arena marker thing and retag a door.
        AddThing(21001, (512, -128, 0), 90);
        ClearLineIDs(33); AddLineID(33, 900);
        SetLineFlags(33, Line.ML_BLOCK_PLAYERS);
    }
}
```

Key the patch on `checksum` when it depends on exact line numbers; the same string is available at runtime
from `Level.GetChecksum()` (`doombase.zs:535`) and for any map from `LevelInfo.MapChecksum(name)`
(`doombase.zs:379`).

### 16.3 Compatibility flags by checksum

`compatibility.txt` in the engine pk3 maps map checksums to compatibility options
(`src/maploader/compatibility.cpp:204-278`). It is read by full name as a single file and the code says it
is not cumulative (`compatibility.cpp:214-216`). Option names it accepts (`compatibility.cpp:120-177`):
`setslopeoverflow` (120), `resetplayerspeed` (121), `vileghosts` (122), `ignoreteleporttags` (123), `rebuildnodes` (124), `linkfrozenprops` (125), `floatbob` (126), `noslopeid` (127), `clipmidtex` (128), `nosectionmerge` (129), `nomirrors` (130), `shorttex` (134), `stairs` (135), `limitpain` (136), `nopassover` (137), `notossdrops` (138), `useblocking` (139), `nodoorlight` (140), `ravenscroll` (141), `soundtarget` (142), `dehhealth` (143), `trace` (144), `dropoff` (145), `boomscroll` (146), `invisibility` (147), `silentinstantfloors` (148), `sectorsounds` (149), `missileclip` (150), `crossdropoff` (151), `wallrun` (152), `anybossdeath` (153), `mushroom` (154), `mbfmonstermove` (155), `noblockfriends` (156), `spritesort` (157), `hitscan` (158), `lightlevel` (159), `polyobj` (160), `maskedmidtex` (161), `badangles` (162), `floormove` (163), `soundcutoff` (164), `pointonline` (165), `multiexit` (166), `teleport` (167), `disablepushwindowcheck` (168), `checkswitchrange` (169), `explode1` (170), `explode2` (171), `railing` (172), `scriptwait` (173), `nombf21` (174), `voodoozombies` (175), `fdteleport` (176), `noacsargcheck` (177).

A mod should set compatibility for its own maps with the MAPINFO `compat_*` flags (§14.3), not by
replacing this file: a replacement would drop every stock entry (by code reading; HACK).

---

## 17. TERRAIN (`src/gamedata/p_terrain.cpp`)

Every `TERRAIN` lump is parsed, in load order (`p_terrain.cpp:259-263`). One terrain named `Solid` always
exists as index 0 (`p_terrain.cpp:274-283`).

**List method:** the three keyword tables.

- **Outer keywords** (`p_terrain.cpp:142-154`): `splash` (144), `terrain` (145), `floor` (146), `ifdoom` (147), `ifheretic` (148), `ifhexen` (149), `ifstrife` (150), `endif` (151), `defaultterrain` (152).
- **`splash <name> [modify] { ... }`** (`p_terrain.cpp:156-171`; `modify` at `:402`): `smallsound` (159), `smallclip` (160), `sound` (161), `smallclass` (162), `baseclass` (163), `chunkclass` (164), `chunkxvelshift` (165), `chunkyvelshift` (166), `chunkzvelshift` (167), `chunkbasezvel` (168), `noalert` (169).
- **`terrain <name> [modify] { ... }`** (`p_terrain.cpp:173-194`; `modify` at `:449`): `splash` (176), `damageamount` (177), `damagetype` (178), `damagetimemask` (179), `footclip` (180), `stepvolume` (181), `walksteptics` (182), `runsteptics` (183), `leftstepsounds` (184), `rightstepsounds` (185), `liquid` (186), `friction` (187), `allowprotection` (188), `damageonland` (189), `stepsounds` (190), `stepdistance` (191), `stepdistanceminvel` (192).
- **`floor [optional] <flat> <terrain>`** binds a flat texture to a terrain; `Null` or `None` unbinds
  (`p_terrain.cpp:628-660`). **`defaultterrain <terrain>`** sets the terrain of every unbound flat
  (`p_terrain.cpp:668-680`). `ifdoom` / `ifheretic` / `ifhexen` / `ifstrife` ... `endif` gate by game.

Script side: `TerrainDef` (fields in §7), the global `Terrains` array (`doombase.zs:8`),
`Sector.GetFloorTerrain(pos)`, `Sector.GetTerrain(pos)`, writable `Sector.terrainnum[2]`
(`mapdata.zs:511-512`, `:371`), UDMF `floorterrain` / `ceilingterrain`. The stock player footstep code
reads `StepSound`, `LeftStepSound`, `RightStepSound` from the floor terrain when the player class flag
`MakeFootsteps` is set (`wadsrc/static/zscript/actors/player/player.zs:91`, `:1788`, `:1828-1862`).

```
// TERRAIN
splash RSSludge { smallclass RSSludgeSmall  smallclip 12  smallsound "rs/sludge/small"
                  baseclass RSSludgeBase  chunkclass RSSludgeChunk  sound "rs/sludge/big" }
terrain RSSludge { splash RSSludge  footclip 10  liquid  friction 0.9
                   damageamount 4  damagetype Slime  damagetimemask 31 }
floor RSSLUDG1 RSSludge
```

**Gotchas.** A splash must be defined before the terrain that names it (`p_terrain.cpp:585-592`). Terrain
is bound to the **flat**, so every sector using that flat gets it, unless the sector overrides its terrain.
Friction and damage semantics are in `09_MOVEMENT` and `26_PHYSICS`.

---

## 18. Level changes, hubs, secret exits (brief)

| Call | What it does | Citations |
|---|---|---|
| `Level.ExitLevel(position, keepFacing)` | go to `Level.NextMap` | `doombase.zs:553`; `src/g_level.cpp:891-895` |
| `Level.SecretExitLevel(position)` | go to the secret map if it exists, else the normal one | `doombase.zs:554`; `g_level.cpp:871-883`, `:911-915` |
| `Level.ChangeLevel(name, position, flags, skill)` | go to any map; empty name ends the game with the default end sequence | `doombase.zs:555`; `g_level.cpp:715-853` |
| Specials 243 `Exit_Normal`, 244 `Exit_Secret`, 74 `Teleport_NewMap`, 75 `Teleport_EndGame` | the same from a line or ACS | `src/playsim/p_lnspec.cpp:1082`, `:1093`, `:1104`, `:1203` |
| `Level.WorldDone()`, `Level.StartIntermission(type, state)`, `Level.StartSlideshow(name)`, `Level.SetInterMusic(map)` | intermission linkage; `WorldDone()` is a no-op kept for old status screens (`src/g_level.cpp:1562-1566`) (corrected 2026-12-08; see 30_GAME_FLOW, Conflicts) | `doombase.zs:491`, `:494`, `:497`, `:502` |

`ChangeLevel` flags (`wadsrc/static/zscript/constants.zs:1326-1332`): `CHANGELEVEL_KEEPFACING`,
`RESETINVENTORY`, `NOMONSTERS`, `CHANGESKILL`, `NOINTERMISSION`, `RESETHEALTH`, `PRERAISEWEAPON`.
`CHANGESKILL` is read nowhere (only declared, `src/g_level.h:28`); the skill changes on the `skill`
argument alone. (Corrected 2026-12-08; see 30_GAME_FLOW, Conflicts.)

From the code (`g_level.cpp:715-853`): only the primary level can exit (`:717`); a second exit in the same
tic is ignored unless the `multiexit` compatibility flag is on (`:727-730`); `redirect` in MAPINFO is
applied (`:751-756`); unloading ACS scripts and `WorldUnloaded` handlers run before the change
(`:802-812`); inventory and health reset flags are added automatically when leaving a non-hub cluster for
a map that asks for it (`:783-796`). **Hubs:** a cluster with `hub` set (`g_mapinfo.cpp:890`) is tested at
`g_level.cpp:706`, `:785`, `:817`; maps in a hub are snapshotted and restored. `position` selects the
player start with that argument. Everything after the exit decision is `30_GAME_FLOW`.

---

## 19. The automap, as far as a mod can drive it

| Lever | How | Citations |
|---|---|---|
| Hide, reveal, mark secret per line | `Line.flags`: `ML_DONTDRAW`, `ML_MAPPED`, `ML_SECRET`; special 281 `Line_SetAutomapFlags(id, set, clear)` | `mapdata.zs:180-183`; `p_lnspec.cpp:2793-2824` |
| Force a line's colour class | special 282 `Line_SetAutomapStyle(id, style)`, UDMF `automapstyle`; 13 styles | `p_lnspec.cpp:2826-2841`; `src/gamedata/r_defs.h:1482-1500`; draw at `src/am_map.cpp:2620-2623` |
| Hide a sector on the textured map | `SECMF_HIDDEN` in `Sector.MoreFlags`, sector special 195, UDMF `hidden` | `mapdata.zs:437`; `specials.cpp:602-604` |
| Reveal the whole map | `Level.allmap = true` | `doombase.zs:463` |
| A sprite on the map | a `MapMarker` actor (editor number 9040). The automap skips a dormant marker, and by code reading the class's `Activate` sets dormant (hides it) and `Deactivate` clears it (shows it): the reverse of what the names suggest. Not run | `wadsrc/static/zscript/actors/shared/mapmarker.zs:20-52` (`Activate` / `Deactivate` at `:42-50`); `am_map.cpp:3188-3201`; `common.txt:60` |
| Keep an actor off the map; shift its icon | `+NOTONAUTOMAP`; `Actor.AutomapOffsets` | `actor.zs:266`, `:383` |
| Colours | MAPINFO `automap` / `automap_overlay` (§14.10) | `am_map.cpp:761-832` |
| Arrow shapes, cheat and key icons | gameinfo `maparrow`, `cheatKey`, `easyKey` | `gi.cpp:356`, `:375-376` |
| Know if it is open; where the cursor is | `automapactive`, `viewactive` (ui), `Level.GetAutomapPosition()` (ui) | `doombase.zs:11-12`, `:496` |
| Text and stats over the map | override the status bar's automap HUD drawer | `wadsrc/static/zscript/ui/statusbar/statusbar.zs:704-717` |

**WALL:** drawing your own lines or shapes in automap space from script. `am_map.cpp` exports no draw call
(its only script-facing pieces are the console commands at `am_map.cpp:215-275`). Workaround: `MapMarker`
sprites, or draw your own minimap in the HUD (`19_HUD_UI`).

**In the headset.** With the level running and no menu open, the frame goes to the stereo projection layer
and the automap is drawn on the in-world HUD quad, with its own scale, distance, stereo, rotation and
pitch/roll cvars `vr_automap_*` unless `vr_automap_use_hud` is on
(`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:262-266`;
`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:139-145`). Whenever a menu is active, which includes
the conversation menu (`src/p_conversation.cpp:409`, `:434-435`), the engine asks the wrapper for the flat
virtual-screen layer instead (`hw_openxrdevice.cpp:540-549`;
`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:83-86`, `:107-110`;
`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:2121`). By code reading; not run.

---

## 20. Dialogue and Strife-style scripts (brief)

- **Where dialogue comes from** (`src/maploader/strifedialogue.cpp:100-147`): a `DIALOGUE` lump inside a
  UDMF map (`p_openmap.cpp:230`); else gameinfo `adddialogues` lumps, then `DIALOGxx` or `SCRIPTxx` for
  `MAPxx`, then the gameinfo `dialogue` lump, then `SCRIPT00`.
- **Formats:** Strife binary, and text USDF/ZSDF parsed by `src/maploader/usdf.cpp`. Namespaces `Strife`,
  `ZDoom`, `GZDoom` (`usdf.cpp:568-593`); top-level blocks `conversation` and `include` (`usdf.cpp:598-603`).
  Keys the text parser reads (`usdf.cpp:95-470`; list method: every `case NAME_x:`): `Item` (103), `Amount` (107), `Cost` (115), `Require` (116), `Exclude` (117), `Text` (152), `Displaycost` (156), `Yesmessage` (160), `Nomessage` (165), `Log` (169), `Giveitem` (188), `Nextpage` (192), `Closedialog` (199), `Special` (203), `SpecialName` (209), `Arg0` (214), `Arg1` (215), `Arg2` (216), `Arg3` (217), `Arg4` (218), `Cost` (229), `Require` (230), `Exclude` (231), `Item` (293), `Amount` (297), `Pagename` (333), `Name` (340), `Panel` (344), `Userstring` (348), `Voice` (355), `Dialog` (371), `Drop` (375), `Link` (379), `Goodbye` (386), `Ifitem` (399), `Choice` (403), `Actor` (441), `Id` (449), `Class` (456), `Page` (468).
- A reply can run a line special: `special` (number) or `specialname`, with `arg0..arg4`
  (`usdf.cpp:203-220`).
- **Starting one:** use an actor that has a conversation (map thing key `conversation`, `udmf.cpp:552`, or
  MAPINFO `conversationids`); special 18 `StartConversation(tid, facetalker)`
  (`p_lnspec.cpp:3389-3426`); or ZScript `Actor.StartConversation(player, faceTalker, saveAngle)` and
  `HasConversation()` (`actor.zs:712-714`).
- **The menu** is a ZScript class, `ConversationMenu`
  (`wadsrc/static/zscript/ui/menu/conversationmenu.zs:73`); a mod can name its own with gameinfo
  `defaultconversationmenuclass` (`gi.cpp:451`; used at `src/p_conversation.cpp:413`). How a menu is shown
  in VR is `19_HUD_UI`.

---

## 21. Destructible geometry (pointer)

Lines and sector planes can have health: UDMF `health`, `healthgroup`, `damagespecial`, `deathspecial`
on lines and `healthfloor`, `healthceiling`, `health3d` and their groups on sectors (§3.2, §3.4). Script:
`Line.GetHealth/SetHealth`, `Sector.GetHealth/SetHealth(part, ...)`, `Level.FindHealthGroup(id)`
(`mapdata.zs:256-257`, `:661-662`; `doombase.zs:507`), specials 150 and 151, line activation types
`SPAC_Damage` and `SPAC_Death` (`constants.zs:1279-1280`), events `WorldLineDamaged` and
`WorldSectorDamaged` (`wadsrc/static/zscript/events.zs:174-175`). `06_GRAB_INTERACTION` uses this; the
event rules belong to `15_EVENTS`.

---

## 22. VR-specific notes in map code

Searches run: `grep -n 'vr_\|OverrideAttackPosDir\|PlayInVR'` over `src/playsim` and `src/maploader`, and
`resetDoomYaw` over `src`. **`src/maploader` has no VR code at all.** In the playsim, the hits that
concern maps are:

| Where | What | Effect on a map |
|---|---|---|
| `src/playsim/p_map.cpp:6154-6190` | `P_UseLines`: with cvar `use_mode` 0 or 2 the body-facing use ray runs; with `use_mode > 0` and `OverrideAttackPosDir`, a second ray from the weapon hand and a third from the offhand | switches and doors can be pressed by pointing a hand. Range is the held weapon's `UseRange`, else 48 units (`:6176`, `:6186`). `use_mode` defaults to 0 (`p_map.cpp:105`) |
| `p_map.cpp:6284-6310` | the same three rays for puzzle items (`UsePuzzleItem`, special 129) | Hexen-style puzzle switches work from the hands |
| `src/playsim/p_teleport.cpp:198`, `:447`, `:642` | a teleport that sets the player's yaw (`P_Teleport`), a Boom line teleport that rotates the thing (`EV_Teleport`), and a silent line-to-line teleport of a player (`EV_SilentLineTeleport`) set `resetDoomYaw` | the headset yaw is re-based after a teleport special (how: below). `AActor::SetAngle` sets the flag for a player (`src/playsim/p_mobj.cpp:3717-3720`), and so does a line-portal crossing in the movement code (`p_map.cpp:2694`) |
| `p_teleport.cpp:43` | `telezoom` defaults to false, comment "Default to off for VR" | no FOV kick on teleport |
| `src/playsim/p_actionfunctions.cpp:2896-2912`, `:2926-2941` | `A_SetAngle` and `A_SetPitch` return at once when the caller is a VR player's pawn (`PlayInVR`) and the pointer resolves to that same pawn. `A_SetRoll` has the same early return without the `PlayInVR` test, so it applies to every player (`:2958-2978`) | a call made on the player pawn itself (a weapon or item state, `players[n].mo.A_SetAngle(...)`) does nothing in VR. The test reads `self->player`, so by code reading a call made by another actor with a pointer to the player (`AAPTR_TARGET` from a monster) is not stopped; it reaches `AActor::SetAngle`, which also raises the yaw reset for a player (`p_mobj.cpp:3717-3720`), so the view follows |
| `p_map.cpp:4597-5694`, `p_mobj.cpp:7331-7552` | hitscan, rail and missile origins from the hand | affects which `SPAC_Impact` line a shot hits; covered by `_BASELINE_FACTS` §1a and `01_MELEE` |

`resetDoomYaw` is also a script-visible field on `PlayerInfo`: declared `native bool`, not `readonly`
(`player.zs:3060`), exported from `player_t` (`src/playsim/p_user.cpp:1867`; member at
`src/playsim/d_player.h:362`). A mod can write it. The stock player code sets and clears it
(`player.zs:1344`, `:1353`), and stock weapons set it after turning the player toward a melee target
(`wadsrc/static/zscript/actors/doom/weaponfist.zs:85`).

**What the headset does with a scripted yaw change** (by code reading; the file below is part of the Quest
build, `mobile/Android_src.mk:281`). The view yaw in VR is not the pawn's angle. It is a separate number,
`doomYaw`, that the VR device code advances by the headset's own yaw change each frame and writes into the
viewpoint (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:739`, `:745-750`); the same headset
delta, which includes snap turns, is also fed to the pawn as turn input (`:702-716`). `doomYaw` is re-read
from the camera actor's angle only on a frame where the global `resetDoomYaw` is set (`:554-557`); the
global is raised when the level is not running, a menu or the console is up, the game is paused, or
`PlayerInfo.resetDoomYaw` is true (`:559-566`), at level set-up (`src/p_setup.cpp:590`), and by the
wrapper on a snap turn and at start-up
(`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:277-288`;
`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:229`). The wrapper owns the global
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:44`) and hands the engine one yaw number, the
headset yaw plus the running snap-turn total (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:218`);
it never reads the pawn's angle. So:

| Script action | Flag | Result in the headset |
|---|---|---|
| Teleport special, ACS `SetActorAngle` / `ChangeActorAngle`, line-portal crossing | global set (`p_teleport.cpp:198`; `p_mobj.cpp:3717-3720`; `p_map.cpp:2694`) | on the next frame the view yaw is re-based to the pawn's new angle: the world turns |
| Plain ZScript write to the pawn's `angle` | none | the pawn's angle changes but the view yaw does not follow until something else raises the flag (a menu, a pause, a snap turn, a teleport); until then view and pawn facing disagree |
| `angle` write, then `player.resetDoomYaw = true` | per-player field, seen at `hw_openxrdevice.cpp:561` | re-based within two frames. The stock 180-degree turn does exactly this (`player.zs:1347-1353`). `MovePlayer` clears the field at the start of each tic (`player.zs:1344`), so set it from code that runs after the pawn's own tick |

View pitch and roll in a level come straight from the headset (`hw_openxrdevice.cpp:740-741`), so no
script angle call tilts the view.

**Consequences for a map author.**
- A puzzle that needs the player to face a direction after a script call cannot use `A_SetAngle`. Two
  paths are not guarded, by code reading: a teleport (the `Teleport` specials), and ACS `SetActorAngle`,
  which calls `AActor::SetAngle` directly (`p_acs.cpp:5077-5085`); that function sets the yaw and flags a
  headset yaw reset for a player (`src/playsim/p_mobj.cpp:3695-3721`). `A_SetRoll` on a player's own pawn is blocked for every player, VR or not: its guard has no `PlayInVR`
  test (`p_actionfunctions.cpp:2967-2971`). Forcing a turn on someone
  wearing a headset is a comfort decision, not only a technical one.
- Use-activated lines work at hand range only if the player has `use_mode` set to 1 or 2. The source
  default is 0, "Head" (`p_map.cpp:105`; menu values `wadsrc/static/menudef.txt:3662-3667`, option at
  `:3690`), the cvar is archived, and nothing in the wrapper repo sets it: no file there names `use_mode`,
  and the shipped command lines only add two mod files and a log file
  (`QuestZDoom:assets/commandline.txt:1`; `QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:268-294`).
  The two mods those command lines load do not name it either (read from the extracted archives:
  `laser-sight-0.5.5-vr.pk3` holds a gameinfo `AddEventHandlers` line, key aliases, its own cvars and a
  menu; `Ultimate-Cheat-Menu.zip` is one `Menudef.txt`). So a fresh install uses the body-facing ray until
  the player changes the menu option. A mod cannot assume hand use; cross- and impact-activated lines do not depend on it.

---

## 23. Netplay and save games

- **Everything in §8 is play-scope state** and must be changed from play code only (`Sector`, `Line`,
  `Side` are `play` structs, `mapdata.zs:79`, `:165`, `:350`). Never gate a map change on `consoleplayer`.
  The general rules belong to `22_NETPLAY_SYNC`.
- **What a save stores per map.** Line: flags, activation, special, args, alpha, portal index, lock number,
  health (`src/p_saveg.cpp:79-90`). Side: per-tier texture, offsets, scale, flags, colours; light; flags;
  attached decals (`p_saveg.cpp:137-148`, `:164-171`). Sector: both plane equations, light, special,
  sound sequence, friction, per-plane texture, transform, light, alpha and glow, damage fields, sky
  transfer, both flag words, portal indices, the three mover pointers, linked-sector lists, colormap,
  special and additive colours, gravity, health, reflectivity, terrain (`p_saveg.cpp:290-341`). Also the
  line and sector portal tables, polyobjects and all ACS state (`p_saveg.cpp:991`, `:1008`, `:1016-1017`,
  `:1030`). Only fields that differ from the freshly loaded map are written; the comparison copy is taken
  after load (`src/p_setup.cpp:610-618`).
- **Not stored:** `bottommap/midmap/topmap` and `heightsec` are commented out of the sector serializer
  (`p_saveg.cpp:303-307`). A script that changes the colormap triple must re-apply it after a load.
- **A `LevelPostProcessor` runs again on every load of the map**, including when a save is loaded, because
  the map is rebuilt from its lumps first. Keep `Apply` deterministic: same checksum, same edits.
- **Changing a map breaks its saves.** Different line, side, sector or polyobject counts, or a different
  checksum, is the fatal error "Savegame is from a different level" (`p_saveg.cpp:931-944`). A
  post-processor does not change the counts or the lump checksum, so adding one to a mod does not trip this
  test; what it does to the saved deltas of an older save was not traced.
- **ACS world and global variables** persist across maps and in saves (`p_acs.cpp:1661-1679`).
- **`ScriptCall` and `ACS_NamedExecuteWithResult` run inside the playsim tic**, so they are as
  deterministic as the code they call.

---

## 24. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| A line special call | a table lookup and the handler | S |
| A native floor, ceiling, door or plat mover | one thinker per moving sector; interpolated | S each |
| A script-stepped plane (`MoveFloor` per tic) | VM call per tic per sector, plus the collision pass the native mover also does | S each |
| Texture, light, colour, fog writes | field writes; a first-time texture may load on first draw | S |
| 3D floors | extra planes and sides per target sector, per eye | M |
| Polyobject in motion | unlink and re-link per move (`src/playsim/po_man.cpp:861-891`) | S-M |
| Visible line or sector portal, skybox, mirror | another scene traversal per visible portal, per eye | L |
| ACS | interpreted; 2,000,000-instruction runaway cap per run | S-M |
| `LevelPostProcessor` | runs once per level load; vertex or line re-wiring forces a node rebuild | S, or M-L at load for big maps |
| Node build for a map with no nodes | done at load | M-L at load, zero at runtime |
| Iterating `Level.Sectors` / `Level.Lines` every tic | linear in map size, in the VM | S for small maps, M for thousands of lines per tic |

No device timing was taken. `25_QUEST_COST` should measure the portal and 3D-floor rows first.

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| Create or delete sectors, lines, sides, vertices at runtime | level arrays are fixed-size to script (`zcc_compile.cpp:2043-2050`; `codegen.cpp:9193-9224`) and only the loaders size them (`maploader.cpp:434`, `:1074`, `:1716`, `:1889`) | pre-build and hide; actors and models as geometry |
| Move a vertex or re-wire a line at runtime | `readonly` fields (`mapdata.zs:75`, `:211`, `:219`, `:221`); the only writers force a node rebuild at load (`postprocessor.cpp:459-472`, `:543-563`) | polyobjects; `LevelPostProcessor` at load |
| Change tags and line ids at runtime | no setter in `mapdata.zs`; the writers belong to `LevelPostProcessor` (`postprocessor.cpp:147-186`) and the tag hash is built once at load (`maploader.cpp:2776`). Unsupported side door, clear only, not run: §8.7 | tag everything you may need at load with `AddSectorTag` / `AddLineID`; address sectors by index from script instead of by tag |
| Tilt or re-slope a plane at runtime | `floorplane`, `Normal`, `D` are `readonly` (`mapdata.zs:404-405`, `:265-266`); `ChangeHeight` commented out (`:274`). Not a hard wall: a runtime-made `LevelPostProcessor` can reach `SetSectorPlane` (HACK, by code reading, not run; the drawn flat, actor heights, 3D floors and portals are not refreshed: §8.7) | parallel moves; pre-sloped alternates; models |
| Add, remove or re-flag a 3D floor at runtime | `F3DFloor.flags/alpha` `readonly` (`mapdata.zs:319`, `:325`); `P_Add3DFloor` is called only by the loader (`specials.cpp:1010`) | move the control sector; collapse the slab to zero thickness |
| Use a load-time special at runtime (25 names) | `LS_NOP` table entries (`p_lnspec.cpp:3590-3878`). Two exceptions by code reading, not run: `Line_Mirror` and `Line_Horizon` are read live from `Line.special`, so assigning the number takes effect (§4.3, §12.4) | plant it from a `LevelPostProcessor` |
| Open a new sector portal or line portal at runtime | `Sector.Portals` is `internal` (`mapdata.zs:483`; `codegen.cpp:188-191`); `Line.portalindex` is `readonly` (`mapdata.zs:224`) | author it and hide it; `SkyPicker` for skyboxes; `Line_SetPortalTarget` for non-linked line portals |
| Read or drive a polyobject from ZScript as an object | no script type; no native export in `po_man.cpp` | the 16 specials; ACS `GetPolyobjX/Y` through a result script |
| Retarget or edit a running native mover | mover fields are `readonly` (`doombase.zs:648-896`) | stop it with the matching stop special and start another, or drive the plane yourself |
| Compile ACS on the device | the engine loads bytecode only (`p_acs.cpp:2255-2275`) | compile on a PC; put editable logic in ZScript |
| Draw custom vector shapes on the automap | no script draw export in `am_map.cpp` | `MapMarker` sprites; a HUD minimap |
| UDMF user keys on things from the level API | `EUDMF` has no thing entry (`doombase.zs:407-413`) | declare a same-named field on the actor class (`maploader.cpp:1247-1281`) |
| Turn the VR player's view from ZScript or DECORATE with `A_SetAngle` / `A_SetPitch` called on the player's pawn | early return for a VR player's pawn (`p_actionfunctions.cpp:2907-2910`, `:2938-2941`) | teleport specials (`p_teleport.cpp:198`); ACS `SetActorAngle` (`p_acs.cpp:5077-5085`); a ZScript `angle` write followed by `player.resetDoomYaw = true` (§22) |

---

## Not settled

1. **How visible the stepping of a script-moved plane is in the headset.** The code settles that
   `Sector.MoveFloor` / `MoveCeiling` each tic are not interpolated (§8.1). Only the look was not run.
   Settle: a `Thinker` lift next to a `Floor_RaiseByValue` lift, watched in the headset at 72 Hz or more.
2. **Does assigning `Line.special = Line_Mirror` at runtime make a working mirror, and do mirrors render
   correctly per eye?** The renderer reads the special each frame (`hw_walls.cpp:1346`), but nothing was
   run. Settle: a test map with one authored mirror and one script-made mirror, both eyes checked.
3. **Order of several `LevelPostProcessor` classes.** The loop is over `PClass::AllClasses`
   (`postprocessor.cpp:69`); whether a mod's class runs before or after `LevelCompatibility` was not
   traced. Settle: two classes that print from `Apply`.
4. **Old saves after adding a `LevelPostProcessor` to a mod.** The count and checksum test still passes
   (§23), but saved per-field deltas were written against a different baseline. Settle: save on a map,
   add a patch that changes a line special, load the save.
5. **The runtime `LevelPostProcessor` side door (§8.7).** By code reading a mod can create one at
   runtime, point its `level` field at the live level and call `SetSectorPlane`, `OffsetSectorPlane`,
   `ClearSectorTags` or `ClearLineIDs`. Nothing was run. The code settles that the drawn flat, actor
   heights, 3D floors and portals are not refreshed by these calls (§8.7). Open: whether it compiles and
   runs as read, how the stale state looks in play, and what a load of a save shows afterwards.
   Settle: a test map with one flat sector, tilt it from `WorldTick`, walk on it, save and load.
6. **`gl_mirrors` and portal rendering defaults on the device, and the frame cost of one visible portal
   per eye.** Not read (renderer scope) and not measured.
7. **How the automap HUD quad and the flat menu layer look and read in the headset.** Which layer each
   uses is settled by the code (§19); legibility and comfort were not run.
8. **Whether replacing `compatibility.txt` from a mod is accepted.** The read is by full name
   (`compatibility.cpp:216`); which copy wins when two archives have the file was not traced.
9. **The exact per-namespace gate of each UDMF key.** The lists in §3 give the parser line; the
   `CHECK_N` on the following line says which namespaces accept it. The gates were not tabulated.

---

## Conflicts with other reports

| Where | What it says | What the source says |
|---|---|---|
| `09_MOVEMENT.md:832` | cites `Line.isLinePortal()` at `mapdata.zs:229` | the declaration is `wadsrc/static/zscript/mapdata.zs:230` (line 229 is blank) |
| `07_SHIELDS_PARRY.md:345-346` and lines 808-809 of the same file | `Polyobj_MoveTo` is "reachable only via `Level.ExecuteSpecial`" | any special with a non-negative argument minimum is also callable by name as a function (`src/scripting/backend/codegen_doom.cpp:450-489`) and through `A_CallSpecial` (`actor.zs:1184-1187`). The report's conclusion (no ZScript polyobject object) stands |
| `02_VEHICLES.md:208` | lists `A_SetAngle/A_SetPitch/A_SetRoll(x, flags, ptr)` as tools, with no VR caveat | in this fork `A_SetAngle` and `A_SetPitch` return without effect when the target is a VR player's own pawn (`src/playsim/p_actionfunctions.cpp:2907-2910`, `:2938-2941`). `A_SetRoll` returns the same way for any player's own pawn, with no `PlayInVR` test (`:2967-2971`) |

Nothing found contradicts `_BASELINE_FACTS.md`. `06_GRAB_INTERACTION` §3 on `use_mode` and
`Sector.MoveFloor` agrees with §8.1 and §22 here.
