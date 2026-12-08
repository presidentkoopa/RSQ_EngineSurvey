# 29 — Lumps, archives and load order: what a mod can contain and how the engine finds it

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every unprefixed `path:line` is repo-relative at that tag.

**Second tree.** Paths that start with `QuestZDoom:` are in the wrapper repo `github.com/emawind84/QuestZDoom`
at tag `qzd17.3` (the Quest launcher and native layer). `QuestZDoom:assets/mods/<archive>:<lump>:<line>` points
into one of the two mod archives the launcher ships.

**The question:** what files can a mod contain on stock QZD 17.3, how does the engine find, order and merge
them, and what does a Quest player have to do to load the mod?

**How to read this.** Labels are the ones the rest of the survey uses: **EXISTS** (shipped, works as is),
**BUILDABLE** (works with mod code), **HACK** (works through a side door with a cost), **WALL** (the engine
cannot do it; the missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour claims
are source reading. Where a claim depends on the headset (file system, timing) it is in "Not settled".

**What other reports own.** This report lists every lump and says how it is found and merged. The keywords
inside a lump belong to these reports, and are not repeated here:

| Lump | Report |
|---|---|
| ZSCRIPT (language, includes, version rules) | `14_ZSCRIPT_LANGUAGE` §2, §3, §16 |
| SNDINFO, SNDSEQ, REVERBS, MUSINFO, music lookup | `18_SOUND_MUSIC` §2.1, §9, §10, §11 |
| MAPINFO, ZMAPINFO, UMAPINFO, TERRAIN, UDMF, ACS, LOADACS, dialogue | `20_MAPS_LEVELS` §2, §3, §13, §14, §15, §17, §20 |
| KEYCONF, DEFBINDS | `21_INPUT` §2.4, §5 |
| CVARINFO, DEFCVARS | `24_CVARS` §2.1, §3, §8.5 |
| MODELDEF, VOXELDEF, TRNSLATE, material GLDEFS, shaders | `12_MODEL_LOOKS` §2, §3, §4, §6, §7 |
| TEXTURES, ANIMDEFS, GLDEFS world blocks | `16_RENDERING_WORLD` (being written) |
| DECALDEF | `17_PARTICLES_FX` (being written) |
| SBARINFO, MENUDEF, FONTDEFS | `19_HUD_UI` (being written) |
| LOCKDEFS | `28_GAMEPLAY_CLASSES` (being written) |

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Ship a mod as `.pk3` / `.zip` (stored, deflate, LZMA, bzip2, XZ, implode, shrink) | EXISTS | S | §3.1, §3.2 |
| 2 | Ship a mod as `.wad`, `.pk7` / `.7z`, a folder, or one loose file | EXISTS | S (7z: M) | §3.1 |
| 3 | Zip64 archives | EXISTS, but no entry over 2 GB and the archive end must sit below 4 GB | S | §3.9 |
| 4 | Encrypted or multi-part zips | **WALL** (entry skipped / archive refused) | — | §3.2 |
| 5 | Definition lumps merged across mods (ZSCRIPT, DECORATE, SNDINFO, MAPINFO, LANGUAGE, MENUDEF, GLDEFS and 30 more) | EXISTS | S | §2.1 |
| 6 | Definition lump in a sub-folder of a pk3 | **WALL**: only the archive root (and `filter/<game>/` root) is scanned | — | §3.3 |
| 7 | Per-game files with `filter/<name>/` | EXISTS | S | §3.6 |
| 8 | Filter by engine version | **WALL** (no such filter name is generated) | — | §3.6 |
| 9 | WAD inside a pk3, loaded as its own archive | EXISTS (root only, name must end `.wad`) | S | §3.7 |
| 10 | pk3 inside a pk3 | **WALL** (not treated as an archive) | — | §3.7 |
| 11 | Maps as `maps/<name>.wad` | EXISTS | S | §3.7 |
| 12 | Force the IWAD and pull in other archives from a mod (`GAMEINFO` lump) | EXISTS; `IWAD=` is ignored when the command line has `-iwad`, which every stock Quest profile has; `LOAD=` names must include their folder (`mods/…`) | S | §3.10 |
| 13 | Turn on `lights.pk3` / `brightmaps.pk3` from a mod (`GAMEINFO` `LOADLIGHTS = 1`) | EXISTS | S-M | §3.10, §4.1 |
| 14 | Localised strings, three file formats, gender forms | EXISTS | S | §5 |
| 15 | Replace an engine string or obituary from a mod | EXISTS | S | §5.6 |
| 16 | DECORATE actors next to ZScript | EXISTS, compiled as ZScript 2.0, one-way inheritance | S | §6 |
| 17 | DEHACKED / BEX lumps and `-deh` / `-bex` files | EXISTS | S | §7 |
| 18 | Replace `DEHSUPP` | **WALL** (patching is switched off if a mod ships one) | — | §7 |
| 19 | ACS libraries through `LOADACS` | EXISTS | S | §8 |
| 20 | Read your own text lump from ZScript (`Wads`) | EXISTS | S | §2.6 |
| 21 | Ship a `DEFCVARS` lump | **WALL** (refused outside base files) | — | §2.1 |
| 22 | Override a core engine file (`zscript/…` engine includes, `engine/*binds*.txt`, base MAPINFO, `newconsolefont.hex`) | **WALL** (fatal error or ignored) | — | §3.8 |
| 23 | Patch `qzdoom.pk3`, `game_support.pk3`, `lights.pk3`, `brightmaps.pk3` or the two bundled mods on the headset | **WALL** (re-copied from the APK on every start) | — | §9.3 |
| 24 | Load a mod on Quest by editing `commandline.txt` or a profile file | EXISTS | S | §9.2 |
| 25 | Pick a mod list from inside the headset | EXISTS as a profile picker (`CommandLineProfileMenu`); there is no per-file mod picker | S | §9.2 |
| 26 | Autoload sections in the ini | EXISTS | S | §4.1 |

---

## 1. Twelve facts that shape everything

1. **A lump is found either by an 8-character short name or by its full path. Which one is used decides
   everything.** Short-name lookup hashes the upper-cased first eight characters
   (`src/common/filesystem/source/filesystem.cpp:457-501`). Full-path lookup compares the whole lower-case path
   (`filesystem.cpp:564-595`). Definition lumps use the short name. Includes, models, shaders, fonts and maps
   in `maps/` use the full path.
2. **In a pk3 the short name is the file's base name without its last extension, cut to eight characters.**
   (`filesystem.cpp:168-172`, `filesystem.cpp:57-65`). So `decorate.txt`, `DECORATE.weapons` and
   `decorate_old.txt` are all lumps named `DECORATE`, and all three are parsed.
3. **Only files in the archive root are in the global namespace.** A path with a slash that is not one of
   twelve mapped folders gets namespace "hidden" and no short name (`filesystem.cpp:135-150`). `FindLump`
   only returns global-namespace lumps unless asked otherwise (`filesystem.cpp:910`). A `defs/decorate.txt`
   is never parsed as DECORATE.
4. **Two merge rules exist.** A parser either loops with `FindLump` and reads **every** copy in load order
   (`filesystem.cpp:891-921`), or calls `CheckNumForName` and gets only the **last** loaded copy, because the
   hash chains are built so later lumps come first (`filesystem.cpp:790-794`). §2 says which rule each lump
   uses.
5. **Later archive wins; inside one pk3, alphabetical order decides.** Archives are added in list order
   (`filesystem.cpp:270-278`). Entries of a zip, 7z or folder are sorted by lower-case name before anything
   else (`src/common/filesystem/source/resourcefile.cpp:379-380`, comparison at `resourcefile.cpp:301-307`).
   WAD lumps keep their directory order (`resourcefile.cpp:359-360`).
6. **Names are case-insensitive inside archives.** Every stored name is lower-cased and normalised when the
   archive is opened (`resourcefile.cpp:253-282`) and every lookup ignores case (`filesystem.cpp:478`,
   `filesystem.cpp:579`).
7. **`filter/<name>/…` files are moved to the end of their archive and the prefix is stripped; folders for
   other games are deleted.** (`resourcefile.cpp:495-539`, `resourcefile.cpp:549-562`). A filtered copy of an
   all-copies lump does not replace the root copy: both are read.
8. **The startup order is fixed and one-pass.** CVARINFO, then LANGUAGE, then SNDINFO, MAPINFO, textures,
   fonts, ZSCRIPT, DECORATE, KEYCONF, GLDEFS, DECALDEF, DEHACKED, MENUDEF, then TERRAIN, LOCKDEFS, sprites,
   VOXELDEF, MODELDEF, SBARINFO (`src/d_main.cpp:3346-3558`). A lump can only name things that an earlier
   step created, unless the name is resolved lazily (§4.3).
9. **ZScript errors stop the load. In DECORATE, hard errors stop it too; only the "optional" class of
   errors is downgraded to warnings while `strictdecorate` is off.** (`src/scripting/thingdef.cpp:434-438`,
   `thingdef.cpp:457-476`; `src/common/engine/sc_man.cpp:1292-1295`; §6.5).
10. **On the Quest the working directory is `/sdcard/QuestZDoom` and every relative path starts there.**
    (`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:81`, `GLES3JNIActivity.java:304`;
    `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:768-772`). Mods are named on the `-file` list in
    `commandline.txt` (§9).
11. **Six archives are rewritten from the APK on every start.** The four base archives and the two bundled
    mods are copied with the "force" flag (`GLES3JNIActivity.java:280-286`, `GLES3JNIActivity.java:341-351`).
    A player cannot patch them in place. `commandline.txt` and the profile files are only copied when missing
    (`GLES3JNIActivity.java:271`, `GLES3JNIActivity.java:288-293`).
12. **`lights.pk3` and `brightmaps.pk3` are on the headset but are not loaded by default.** They load only
    if the player's `autoloadlights` / `autoloadbrightmaps` cvars are on (both default false,
    `d_main.cpp:306-307`), or the IWAD or a mod's `GAMEINFO` sets the load flag to 1 (`d_main.cpp:2127-2138`).
    No IWAD record in `wadsrc_extra/static/iwadinfo.txt` sets it (search: `grep -ci loadlights` returns 0).

---

## 2. The master list: every name the engine looks for

**How the list was produced.** Run in `src/`, excluding `src/common/filesystem/`:

```
grep -rnE "(CheckNumForName|FindLump|FindLumpFullName|CheckNumForFullName|GetNumForName|FindLumpMulti|GetNumForFullName|FindFile|CheckFileName|GetFileShortName)\s*\(" src --include=*.cpp --include=*.h
grep -rnoE '"/?[a-z_0-9]+/(%s|[a-z_0-9.%]*)(/[a-z_0-9.%]*)*"' src --include=*.cpp --include=*.h      # folder and file literals
```

The first search gives 273 call sites outside `src/common/filesystem/` (323 with it), 129 of them with a
literal string in the call. Every literal that names something a mod can ship is in the tables below; the
only ones left out are the binary map lump names the texture scan skips (`texturemanager.cpp:977-990`).
Call sites with a computed name (a texture, sound, model or music name taken from another lump) are
summarised in §2.4. "Copies" says which merge rule the call site uses:

- **all** = a `FindLump` loop: every copy in every archive is read, oldest first, and the parser decides how
  a later definition treats an earlier one.
- **last** = `CheckNumForName` / `CheckNumForFullName`: only the copy loaded last is seen.

"Load order" is always archive order (§4.1), then position inside the archive (fact 5).

### 2.1 Definition lumps read at startup (short name, global namespace)

Rows are in the order the engine parses them.

| Name | What it is | Entry point | Copies | Contents covered in |
|---|---|---|---|---|
| `IWADINFO` | Game records: name, autoname (filter name), required lumps, base MAPINFO | `src/d_iwad.cpp:334` (base archives); `d_iwad.cpp:415` (a file with extension `.iwad`, `.ipk3`, `.ipk7`, see `d_iwad.cpp:540-543`) | last, and only inside the archives named | keys at `d_iwad.cpp:95-279`; §3.6 |
| `GAMEINFO` | The mod's own start-up record: IWAD wanted, extra archives to load | `src/d_main.cpp:2062` | last, among the `-file` list only | §3.10 |
| `MAP01`, `maps/map01.wad`, `maps/map01.map` | Probe that switches the game to `MAPxx` map names | `d_main.cpp:2082-2084`, called at `d_main.cpp:3321` | only the IWAD's own copy is looked at | — |
| `DEFCVARS` | New defaults for engine cvars | `src/d_defcvars.cpp:46` | all, but a lump past the last IWAD file stops the loop with "Cannot load DEFCVARS from a wadfile!" (`d_defcvars.cpp:49-54`) | `24_CVARS` §8.5 |
| `PLAYPAL` | The 256-colour game palette | `src/r_data/v_palette.cpp:58` | last; missing is fatal (`GetNumForName`, `filesystem.cpp:541-551`) | `12_MODEL_LOOKS` §3 |
| `COLORMAP` | Light-level colormap | `v_palette.cpp:63-64` (global first, then the `colormaps/` namespace) | last | — |
| `SNDCURVE` | Heretic/Hexen distance curve | `src/sound/s_doomsound.cpp:218` | last | `18_SOUND_MUSIC` §7.2 |
| `GENMIDI`, `DMXGUSC` / `DMXGUS`, `xg.wopn` | OPL instruments, GUS patch map, OPN bank | `src/common/audio/music/i_music.cpp:177`, `i_music.cpp:202-203`, `i_music.cpp:191` | last | `18_SOUND_MUSIC` §11.5 |
| `CVARINFO` | Mod cvars | `d_main.cpp:1676` | all; a name that already exists is a script error (`d_main.cpp:1776-1779`) | `24_CVARS` §2.1, §3 |
| `DEFBINDS` | Extra default binds; read with the bind presets and `engine/commonbinds.txt` when the ini key bindings are set up | `src/common/console/c_bind.cpp:766`, through `C_SetDefaultKeys` (`c_bind.cpp:737-776`), called from `src/gameconfigfile.cpp:821` at `d_main.cpp:3356` | all, only when the player's `cl_custombinds` is on; a mod's copy never overrides a bind (`c_bind.cpp:771-772`) | `21_INPUT` §5.3 |
| `LMACROS` | Gender macro table for LANGUAGE | `src/common/engine/stringtable.cpp:56` | all are read, but each lump clears the table first (`stringtable.cpp:166`), so only the last one counts | §5.4 |
| `LANGUAGE` | String table, three formats | `stringtable.cpp:63` | all | §5 |
| `TEXTCOLO` | Text colour names and ramps (`textcolors.txt`) | `src/common/fonts/v_font.cpp:378` | all | `19_HUD_UI` |
| `REVERBS` | Sound environments | `src/common/audio/sound/s_reverbedit.cpp:542` | all | `18_SOUND_MUSIC` §10 |
| `SNDINFO` | Sound definitions | `src/sound/s_advsound.cpp:599-608` (walks the whole directory) | all | `18_SOUND_MUSIC` §2.1, §3, §4 |
| `SNDSEQ` | Sound sequences | `src/sound/s_sndseq.cpp:589` | all | `18_SOUND_MUSIC` §9 |
| `COMPLVL` | Vanilla / boom / mbf / mbf21 defaults (Doom only) | `src/gamedata/g_mapinfo.cpp:2647` | last | `20_MAPS_LEVELS` §14.1 |
| `MAPINFO`, `ZMAPINFO`, `UMAPINFO` | Maps, episodes, skills, `gameinfo` block, editor numbers | `g_mapinfo.cpp:2712-2716` | all, with skips inside one archive: `MAPINFO` is skipped if the archive has `ZMAPINFO` (`g_mapinfo.cpp:2718-2727`); `UMAPINFO` is skipped if it has either (`g_mapinfo.cpp:2728-2736`) | `20_MAPS_LEVELS` §14, §15 |
| `MUSINFO` | Per-map music change list | `s_advsound.cpp:1862` | all | `18_SOUND_MUSIC` |
| `PNAMES`, `TEXTURE1`, `TEXTURE2` | Binary texture tables | `src/common/textures/texturemanager.cpp:914`, `texturemanager.cpp:926-927` | per archive: `TEXTURE1` / `TEXTURE2` only from the archive being scanned; `PNAMES` from that archive or the nearest earlier one (exact-archive flag, `filesystem.cpp:503-531`) | `16_RENDERING_WORLD` |
| `TEXTURES`, `HIRESTEX` | Text texture definitions | `texturemanager.cpp:1039-1040`; one archive at a time (`texturemanager.cpp:683-696`) | all | `16_RENDERING_WORLD` |
| `PALVERS` | Pairs "texture, paletted replacement" | `texturemanager.cpp:1273` | all | format at `texturemanager.cpp:1277-1293` |
| `SPROFS` | Sprite offset corrections for IWAD sprites | `texturemanager.cpp:1526` | all | — |
| `ANIMATED` | Boom binary animation table | `src/gamedata/textures/animations.cpp:210` | last | `16_RENDERING_WORLD` |
| `ANIMDEFS` | Animations, switches, doors, camera textures | `animations.cpp:312` | all | `16_RENDERING_WORLD` |
| `SWITCHES` | Boom binary switch table | `src/gamedata/textures/anim_switches.cpp:65` | last | `16_RENDERING_WORLD` |
| `FONTDEFS` | Fonts built from graphics | `v_font.cpp:189` | all | `19_HUD_UI` |
| `SMALLFNT`, `CONFONT`, `INDEXFON`, `DBIGFONT`, `HBIGFONT`, `SBIGFONT`, `ZBIGFONT`, `FONTA_S`, `FONTB_S` | Single-lump fonts and the probes for them; also the graphic probes `FONTA33`, `STCFN033`, `STCFN065`, `STBFN033` in `graphics/` that pick the patch-built small fonts | `src/gamedata/doomfont.h:16`, `doomfont.h:18`, `doomfont.h:77`, `doomfont.h:86`; `doomfont.h:21`, `doomfont.h:35-38`, `doomfont.h:66`; `v_font.cpp:97-99`, `v_font.cpp:879-880`; `d_main.cpp:2369` | last | `19_HUD_UI` |
| `TEAMINFO` | Team names and colours | `src/gamedata/teaminfo.cpp:140` | all | — |
| `TRNSLATE` | Named translations | `src/r_data/r_translate.cpp:745` | all | `12_MODEL_LOOKS` §3 |
| `ZSCRIPT` | Script root lump | `src/scripting/thingdef.cpp:425` | all; each lump is one compile unit | `14_ZSCRIPT_LANGUAGE` §3 |
| `DECORATE` | Old actor language | `src/scripting/decorate/thingdef_parse.cpp:1355` | all | §6 |
| `ALTHUDCF` | Alternate HUD icons: `Health <tex>`, `Berserk <tex>`, or `<InventoryClass> <tex>` | `src/gamedata/info.cpp:324` | all | format at `info.cpp:327-363` |
| `BOTSUPP` | Bot weapon data | `src/playsim/bots/b_bot.cpp:258` | all | — |
| `KEYCONF` | Console lines run at startup: key sections, aliases, weapon slots | `src/gamedata/keysections.cpp:170` | all | `21_INPUT` §2.4, §5 |
| `SKYBOXES` | Vavoom-style skybox list | `src/r_data/gldefs.cpp:124` | last | `16_RENDERING_WORLD` |
| `GLDEFS` plus one of `DOOMDEFS`, `HTICDEFS`, `HEXNDEFS`, `STRFDEFS`, `CHEXDEFS` | Lights, brightmaps, glows, materials, shaders | `gldefs.cpp:2106-2109`; the second name is picked by game at `gldefs.cpp:2131-2147` | all, both names in one pass | `12_MODEL_LOOKS` §6, §7; `16_RENDERING_WORLD` |
| `DECALDEF` | Decals | `src/gamedata/decallib.cpp:275` | all | `17_PARTICLES_FX` |
| `DEHACKED` | DeHackEd / BEX patch | `src/gamedata/d_dehacked.cpp:3176` | all, in two passes (IWAD files, then the rest) | §7 |
| `DEHSUPP` | Tables that map DeHackEd numbers to engine names | `d_dehacked.cpp:3429` | last, and it must be in archive 0 (`d_dehacked.cpp:3436-3440`) | §7 |
| `MENUDEF` | Menus | `src/common/menu/menudef.cpp:1555` | all | `19_HUD_UI`; replace rule in §10 |
| `XHAIRS` | Crosshair list: `<number> "<label>"` per line | `src/menu/doommenu.cpp:976` | all; a later line with the same number renames it (`doommenu.cpp:985-999`) | — |
| `TERRAIN` | Splashes and floor types | `src/gamedata/p_terrain.cpp:259` | all | `20_MAPS_LEVELS` §17 |
| `LOCKDEFS` | Key locks | `src/gamedata/a_keys.cpp:435` | all | `28_GAMEPLAY_CLASSES` |
| `SPALDOOM`, `SPALHTIC` | Palettes used to translate skins between games | `src/r_data/sprites.cpp:972-979` | last | — |
| `VOXELDEF` | Voxel-to-sprite bindings | `src/r_data/voxeldef.cpp:272` | all | `12_MODEL_LOOKS` §4 |
| `S_SKIN` | Player skin marker and text (WAD files; any namespace) | `sprites.cpp:587`, `sprites.cpp:984` | all | §3.5 |
| `MODELDEF` | Model bindings | `src/r_data/models.cpp:717` | all | `12_MODEL_LOOKS` §2 |
| `SBARINFO` | Status bar script | `src/g_statusbar/sbarinfo.cpp:459-470` | all are parsed into one script; which bar is used is decided by the **last** copy's archive (`src/g_statusbar/shared_sbar.cpp:324-326`) | `19_HUD_UI` |
| `X11R6RGB` | Colour names | `src/common/utility/palette.cpp:677` | last | — |

### 2.2 Lumps read later (per map, per command, or on demand)

| Name | What it is | Entry point | Copies | Covered in |
|---|---|---|---|---|
| `LOADACS` | List of ACS libraries to load with every map | `src/playsim/p_acs.cpp:1928`, called at `src/maploader/maploader.cpp:3002` | all | `20_MAPS_LEVELS` §13; §8 here |
| ACS library | A compiled object in the `acs/` folder or between `A_START`/`A_END` | `p_acs.cpp:1933`, `p_acs.cpp:2570` | last, by short name | `20_MAPS_LEVELS` §13 |
| `BEHAVIOR`, `TEXTMAP`, `ZNODES`, `DIALOGUE`, `ENDMAP` and the binary map lumps | Lumps that follow a map marker | `src/p_openmap.cpp:83`, `p_openmap.cpp:175`, `p_openmap.cpp:217-243` | the map marker is found by "last"; its lumps are the ones that follow it | `20_MAPS_LEVELS` §2 |
| `SCRIPT00`, `SCRIPTxx`, a dialogue file named in MAPINFO | Strife-style conversations | `src/maploader/strifedialogue.cpp:146`, `strifedialogue.cpp:158-162` | last | `20_MAPS_LEVELS` §20 |
| map-local SNDINFO / SNDSEQ | A lump named by the map's MAPINFO entry | `s_doomsound.cpp:299`, `s_doomsound.cpp:313` | last, by full name or short name | `18_SOUND_MUSIC` |
| `FSGLOBAL` | Global FraggleScript, used when the map header is empty | `src/playsim/fragglescript/t_load.cpp:225` | last | — |
| `GL_<map>`, `GL_LEVEL` | External GL nodes | `src/maploader/glnodes.cpp:733-746` | by archive | `20_MAPS_LEVELS` §2 |
| `TITLEMAP` | A map used as the title screen | `d_main.cpp:1555-1557` | last | `20_MAPS_LEVELS` |
| `TITLEPIC`, `CREDIT`, `INTERPIC`, `AUTOPAGE` | Page graphics, found as textures | `d_main.cpp:1428`, `d_main.cpp:1508`; `src/wi_stuff.cpp:465`; `src/am_map.cpp:1382` | last | — |
| the ENDOOM lump | 4000-byte text screen; the name comes from the MAPINFO `gameinfo` block | `src/common/startscreen/endoom.cpp:160-165` | last | — |
| `SECRETS` | Text for the `secret` console command | `src/console/c_cmds.cpp:1092` | last | — |
| `STARTUP`, `NOTCH`, `NETNOTCH`, `LOADING`, `BOOTLOGO`, `E2PAL`; raw pictures `STARTUP0`, `STRTPA1` … `STRTBOT` recognised by name | Start screens and the Heretic end palette | `src/common/startscreen/startscreen_hexen.cpp:84-91`, `src/common/startscreen/startscreen_heretic.cpp:79`, `src/common/startscreen/startscreen_generic.cpp:75`, `src/common/textures/formats/rawpagetexture.cpp:171`; names checked at `src/common/textures/formats/startuptexture.cpp:55-64`, `startuptexture.cpp:122-150` | last | — |
| `D_LOGO` | Strife title music; the demo loop checks for it before playing it | `d_main.cpp:1429-1436` | last, in `music/` (or a WAD lump) | — |

### 2.3 Files and folders found by full path

| Path | What it is | Entry point | Rule |
|---|---|---|---|
| `filter/<name>/…` | Per-game files | `resourcefile.cpp:495-539` | §3.6 |
| `<anything>.wad` in the archive root | Embedded WAD, loaded as its own archive | `resourcefile.cpp:116-124`; `filesystem.cpp:390-401` | §3.7 |
| `maps/<name>.wad` | A map as a small WAD | `p_openmap.cpp:142-143` | last; §3.7 |
| `sprites/`, `flats/`, `textures/`, `patches/`, `graphics/`, `hires/`, `sounds/`, `music/`, `voices/`, `voxels/`, `acs/`, `colormaps/` | Folders that become namespaces | `filesystem.cpp:135-146` | §3.4 |
| `models/…`, or any path a MODELDEF names | Model and skin files | `src/common/models/model.cpp:91`, `model.cpp:151` | last, full path; `12_MODEL_LOOKS` §2 |
| `materials/brightmaps/`, `materials/detailmaps/`, `materials/glowmaps/`, `materials/normalmaps/`, `materials/specular/`, `materials/metallic/`, `materials/roughness/`, `materials/ao/`; `brightmaps/auto/` | Layers attached to a texture by name, with no GLDEFS | `src/common/textures/gametexture.cpp:150-165`, `gametexture.cpp:184-185`, `gametexture.cpp:201-202` | last; for a short-name texture the file must be under `…/auto/<name>`, for a full-path texture under `…/<full path without extension>`; `12_MODEL_LOOKS` §6 |
| `fonts/<fontname>/` and `fonts/<fontname>/font.inf` | Folder fonts | `v_font.cpp:113-125`; `src/common/fonts/font.cpp:97-104` | the folder from the newest archive that has it is used whole (`filesystem.cpp:1199-1215`); `19_HUD_UI` |
| `localized/textures/<name>.<lang>…` | Per-language texture variants | `texturemanager.cpp:1110-1125` | — |
| `shaders/…`, `shaders_gles/…` | Engine shaders; a mod's own shader files are named from GLDEFS | `src/common/rendering/gl/gl_shader.cpp:385-388`, `gl_shader.cpp:439-440`; `src/common/rendering/gles/gles_shader.cpp:391-394`, `gles_shader.cpp:428`; `shaders_gles/glsl/func_defaultmat.fp`, `func_defaultmat2.fp`, `func_defaultlight.fp` at `gles_shader.cpp:438-471` | engine vertex and fragment programs, and those three default shader pieces, are read from archive 0 only; `12_MODEL_LOOKS` §7 |
| an `#include` / `include` target in ZSCRIPT, DECORATE, TEXTURES, GLDEFS, MODELDEF, MAPINFO, SBARINFO, USDF dialogue | Any path, any folder | `src/common/scripting/frontend/zcc_parser.cpp:485`; `src/common/engine/sc_man.cpp:125-133`; `texturemanager.cpp:857`; `gldefs.cpp:2015`; `models.cpp:1129`; `g_mapinfo.cpp:2446`; `sbarinfo.cpp:486`; USDF dialogue `include = "…";` at `src/maploader/usdf.cpp:603-608` (short name first, `strifedialogue.cpp:158-162`) | last, full path first, then (name of 8 or fewer characters, no dot or slash) short name (`filesystem.cpp:588-593`) |
| the base MAPINFO named by IWADINFO (`mapinfo/doom2.txt` …) | Game defaults | `g_mapinfo.cpp:2694-2705` | must come from archive 0, else fatal |
| `sbarinfo/doom.txt`, `sbarinfo/heretic.txt`, `sbarinfo/hexen.txt` | Stock bars for `base Doom` etc. | `sbarinfo.cpp:503-511` | last |
| `engine/commonbinds.txt`, `engine/vr/commonbinds.txt` | Binds every preset shares | `c_bind.cpp:739-755` | a copy in a mod is a fatal error |
| `engine/vr/defbind0.txt` … `defbind3.txt`, `engine/defbinds.txt`, `engine/origbinds.txt`, `engine/leftbinds.txt` | Bind presets | `c_bind.cpp:791-815`, `c_bind.cpp:758-763` | all copies, but only from base archives |
| `palette.dat` (any folder) with `tiles000.art`, `tiles001.art` … beside it | Build engine tiles, added as textures | `src/gamedata/textures/buildloader.cpp:258-296` | the newest `palette.dat` per path; the `.art` files must be in the same archive as it and numbered without gaps from `000` |
| `compatibility.txt` | Per-map compatibility table | `src/maploader/compatibility.cpp:216` | last |
| `newconsolefont.hex` | Console font | `v_font.cpp:874-875` | archive 0 only |
| `xlat/<name>.txt` | Line special translators | `src/gamedata/xlat/parsecontext.cpp:317` | last; `20_MAPS_LEVELS` §2 |
| `glstuff/glpart.png`, `glstuff/glpart2.png`, `glstuff/mirror.png` | Particle and mirror textures | `texturemanager.cpp:1250-1252` | last |
| root file ending `.deh` or `.bex` | Patch picked up when the player's `dehload` cvar is 1 or 2 | `d_dehacked.cpp:3160-3232` | §7 |
| `after_iwad/…` in a base archive | Base files that must sit after the IWAD | `filesystem.cpp:274`, `filesystem.cpp:855-880` | base archives only (`filesystem.cpp:869`) |

### 2.4 Names taken from another lump

These call sites look up a name that a definition lump supplied. All are "last wins".

| What is named | Lookup | Entry point |
|---|---|---|
| Sound file for a SNDINFO entry | full path, else short name in `sounds/` | `s_advsound.cpp:419` |
| Music | full path, else short name in `music/` | `s_doomsound.cpp:188-189` |
| Voxel file in VOXELDEF | full path, else short name in `voxels/` | `voxeldef.cpp:285` |
| Replacement graphic on a HIRESTEX `remap` or `define` line | full path, else short name in `patches/`, then `graphics/` | `texturemanager.cpp:726-727`, `texturemanager.cpp:782-783` |
| Texture by path from script or a lump | any file in a sub-folder, by full path | `texturemanager.cpp:244-262` |
| Font lump | full path, else short name | `v_font.cpp:123` |
| Decal picture | short name in `graphics/` when no texture matched | `decallib.cpp:402` |
| EDATA file named by MAPINFO | full path, else short name | `src/maploader/edata.cpp:523` |
| ACS module named by MAPINFO (`acsName`) | short name, global namespace | `edata.cpp:660-664` |
| Text lump of an intermission text screen (`TextLump`), cluster exit text in a lump | full path, else short name | `src/intermission/intermission_parse.cpp:342-346`, `intermission_parse.cpp:898-900`; `g_mapinfo.cpp:942-944` |
| Colour set table of a player class | short name | `src/scripting/thingdef_properties.cpp:1586` |
| Automap arrows and key shapes named in the MAPINFO `gameinfo` block (`MapArrow`, `CheatMapArrow`, `CheatKey`, `EasyKey`) | full path, else short name | `src/am_map.cpp:863`, `am_map.cpp:898-901` |
| Stock status bar file named in the `gameinfo` block (`statusbar`) | full path, else short name | `sbarinfo.cpp:446-448` |
| Intermission background script (a `$name` enter or exit picture) and the id24 animation lump | full path, else short name | `src/wi_stuff.cpp:520`, `wi_stuff.cpp:752-760` |
| Demo lumps of the title loop (`DEMO1`, `DEMO2` …) and a `-playdemo` name | short name; `-playdemo` full path, else short name | `d_main.cpp:1536`, `d_main.cpp:1585-1586`; `src/g_game.cpp:3052` |

### 2.5 Names that are **not** read at this tag

| Name | Finding | Search |
|---|---|---|
| `SKININFO` | No code looks for it. Skins are `S_SKIN` only | `grep -rn SKININFO src` : no hits |
| `SCRIPTS` (ACS source) | Listed in the map lump table as a comment only (`p_openmap.cpp:85`). There is no ACS compiler in the engine | `20_MAPS_LEVELS` §13.5 |
| `OPTIONS` (MBF/DSDA options lump) | A parser exists (`src/gamedata/options.cpp:148-155`) but nothing calls it | `grep -rn "parseOptions" src` : only the definition |
| `EMAPINFO`, `EDFROOT`, `ZSDF`, `JOYSTICKDEFS`, `VERSION` | No hits as lump names | the literal search above |
| `wadsrc/static/credits/…` | Attribution text files that ship in the base archive. No code opens the folder | the folder-literal search above has no `credits/` |
| `zscript/` as a folder | Not special. It is where the engine keeps its own includes, nothing more (§3.4) | `d_main.cpp:2046-2047` |

### 2.6 Your own lumps (EXISTS, cost S)

A mod can ship any text file and read it from ZScript. The `Wads` struct exposes both lookups and the raw
text (`wadsrc/static/zscript/engine/base.zs:888-901`; natives at
`src/common/scripting/interface/vmnatives.cpp:805-839`):

```
// Reads every lump named RSITEMS (rsitems.txt in any loaded archive root), oldest first.
static void RSReadAll(out Array<String> texts)
{
    int lump = -1;
    while ((lump = Wads.FindLump("RSITEMS", lump + 1)) != -1)
        texts.Push(Wads.ReadLump(lump));
}
```

`Wads.FindLump` takes a short name and by default only sees the global namespace, the same rule as the
engine's own loop (`vmnatives.cpp:829`; `filesystem.cpp:910`). `Wads.CheckNumForFullName("data/rs/items.json")`
finds a file in any folder (`vmnatives.cpp:819`). Pick a base name that is not in §2.1: a root file called
`terrain_notes.txt` is a `TERRAIN` lump (fact 2).

---

## 3. Archive formats and structure

### 3.1 What the engine can open

A file is identified by its **content**, not its extension. The opener tries each format in a fixed order
and the first signature that matches wins (`resourcefile.cpp:156`, `resourcefile.cpp:163-174`). A folder is
handled separately (`filesystem.cpp:339`, `filesystem.cpp:369-372`).

| Format | Recognised by | Names | Citation |
|---|---|---|---|
| WAD | first four bytes `IWAD` or `PWAD`, at least 12 bytes | 8-character short names only; namespaces from marker lumps (§3.5) | `src/common/filesystem/source/file_wad.cpp:407-425`, `file_wad.cpp:131-158` |
| Zip (`.pk3`, `.zip`, `.ipk3`, any name) | `PK\x03\x04` at offset 0 | full paths | `src/common/filesystem/source/file_zip.cpp:379-396` |
| 7-Zip (`.pk7`, `.7z`) | the 7z signature | full paths | `src/common/filesystem/source/file_7z.cpp:354-372` |
| Quake PAK | `PACK` | full paths | `src/common/filesystem/source/file_pak.cpp:102-111` |
| Build GRP | `KenSilverman` | file names | `src/common/filesystem/source/file_grp.cpp:112-121` |
| Blood RFF | `RFF\x1a` | file names | `src/common/filesystem/source/file_rff.cpp:153-162` |
| SSI, Descent HOG and MVL, Witchaven resource | their own headers | — | `resourcefile.cpp:149-152` |
| Folder | the path is a directory | relative paths, read from disk on every access | `src/common/filesystem/source/file_directory.cpp:90-152`, `file_directory.cpp:173-188` |
| Lone file | anything else ("always succeeds") | one lump whose name is the file name | `src/common/filesystem/source/file_lump.cpp:44-70` |

There is no "WAD2" or "WAD3" reader: the WAD check accepts only the two Doom signatures
(`file_wad.cpp:416`).

**Lone files** are how a bare `mymod.deh`, `DECORATE.txt` or `SNDINFO` on the `-file` list works. The lump
gets the file name as its long name and the base name as its short name, in the global namespace
(`file_lump.cpp:47-53`; `filesystem.cpp:127-148`, `filesystem.cpp:168-172`). `-file zscript.zs` is a
`ZSCRIPT` lump.

**Folders.** Sub-folders are walked. Files whose name contains `.orig`, `.bak` or `.cache` are skipped, and
so is any file over 2 GB (`file_directory.cpp:117-130`). A folder goes through the same sorting, common
folder and filter steps as a zip (`file_directory.cpp:160-165`).

**7z cost.** A 7z archive is read through one shared decoder guarded by a lock, and each lump is extracted
whole into memory (`file_7z.cpp:317-329`, `file_7z.cpp:337-345`). The first file is extracted while the
archive is opened, as a format check (`file_7z.cpp:279-290`). Prefer zip on Quest.

### 3.2 Compression in zips

Accepted methods: stored, deflate, LZMA, bzip2, implode, shrink, XZ (`file_zip.cpp:244-251`). An entry with
any other method (PPMd, Deflate64, Zstandard) is skipped with an error line and the rest of the archive
still loads (`file_zip.cpp:253-255`). An encrypted entry is skipped the same way (`file_zip.cpp:258-264`). A
multi-part zip is refused whole (`file_zip.cpp:152-157`). Directory entries are dropped
(`file_zip.cpp:236-241`). The decoders are at
`src/common/filesystem/source/files_decompress.cpp:853-957`.

WAD lumps are stored, except the console-Doom LZSS form flagged by a high bit in the name
(`file_wad.cpp:138-155`).

### 3.3 Short names and full paths

Every lump gets a record with a short name, a long name and a namespace (`filesystem.cpp:92-101`).

| Source | Short name | Long name | Namespace | Citation |
|---|---|---|---|---|
| WAD lump | the 8-character name | empty | from markers (§3.5) | `filesystem.cpp:112-119` |
| pk3 / 7z / folder file in the root | base name, last extension removed, first 8 characters, upper case | the path | global | `filesystem.cpp:127-148`, `filesystem.cpp:168-172` |
| file in a mapped folder (§3.4), **at any depth below it** | same rule, from the file's own base name | the path | that folder's namespace | `filesystem.cpp:135-146` |
| file in any other folder | none | the path | hidden | `filesystem.cpp:147-150` |
| an embedded archive, or an erased name | none | empty | hidden | `filesystem.cpp:120-126` |

**Which lookup is used when.**

- `CheckNumForName(name, namespace)`: short name. It refuses a name longer than eight characters that
  contains `/` or `.` (`filesystem.cpp:471-476`). It returns the newest lump whose short name and namespace
  match. For the four zip-only namespaces (`sounds`, `patches`, `graphics`, `music`) it also accepts a
  global-namespace lump that does not come from a full-path archive, which is how WAD lumps and loose files
  serve as sounds, graphics and music (`filesystem.cpp:484-496`; namespace order at
  `src/common/filesystem/include/resourcefile.h:66-74`).
- `CheckNumForFullName(path)`: whole path, case-insensitive, a leading `/` is ignored
  (`filesystem.cpp:572-580`). With `trynormal` it falls back to the short name when the string has eight or
  fewer characters and no `.` or `/` (`filesystem.cpp:590-593`). With `ignoreext` it matches a path given
  without its extension (`filesystem.cpp:581-585`).
- `FindLump(name, &last)`: short name, global namespace, ascending order (`filesystem.cpp:891-921`).
  `FindLumpMulti` does the same for a list of names (`filesystem.cpp:932-961`).

**Consequences for packaging.**

- Definition lumps go in the **root**. Extension is free: `sndinfo.txt`, `SNDINFO`, `sndinfo.rs`.
- Any root file whose first eight base-name characters spell a lump name is that lump. `decorate.bak.txt`
  has base name `decorate.bak` and short name `DECORATE` (the cut is at the last dot, `filesystem.cpp:170-171`).
  Keep notes and backups out of the root.
- Two files in one mapped folder that share their first eight characters collide by short name:
  `sprites/RSLASERA0.png` and `sprites/RSLASERB0.png` are both `RSLASERA`. Sprite names need exactly
  four name characters plus frame and rotation, so this bites graphics, sounds and patches most. Use the full
  path where the consumer accepts one (§2.4).
- **Root images in a pk3 are not textures.** The texture loader skips global-namespace lumps that come from
  a full-path archive (`texturemanager.cpp:971-974`), and lookup by path only considers names with a slash
  (`texturemanager.cpp:246-248`). Put images in `graphics/`, `textures/`, `sprites/`, `patches/`, `flats/`
  or a folder of your own.

### 3.4 pk3 folders and what they mean

Twelve folders become namespaces. The test is a prefix test on the lower-case path
(`filesystem.cpp:135-146`):

| Folder | Namespace | Used for | Citation of a consumer |
|---|---|---|---|
| `flats/` | flats | floor and ceiling textures | `texturemanager.cpp:955` |
| `textures/` | new textures | textures that override by name | `texturemanager.cpp:958` |
| `hires/` | hires | replacements scaled to the old texture's size | `texturemanager.cpp:629-672` |
| `sprites/` | sprites | sprite frames | `texturemanager.cpp:945` |
| `voxels/` | voxels | voxel files, also bound to sprites by name | `sprites.cpp:350-358`; `voxeldef.cpp:285` |
| `colormaps/` | colormaps | Boom colormaps | `src/r_data/colormaps.cpp:107-111` |
| `acs/` | ACS library | compiled ACS libraries | `p_acs.cpp:1933` |
| `voices/` | Strife voices | conversation voices | `s_advsound.cpp:610-611` |
| `patches/` | patches | wall patches for TEXTUREx and TEXTURES | `texturemanager.cpp:949` |
| `graphics/` | graphics | menu, HUD and other 2D images | `texturemanager.cpp:1008-1019` |
| `sounds/` | sounds | sound files | `s_advsound.cpp:419` |
| `music/` | music | music files | `s_doomsound.cpp:189` |

In `sprites/`, `voxels/` and `hires/` a `^` in the short name is turned into `\`, because a backslash is a
valid sprite frame letter but cannot be in a zip file name (`filesystem.cpp:174-185`).

**Folders that are not namespaces.** `models/`, `materials/`, `fonts/`, `maps/`, `shaders/`, `brightmaps/`,
`zscript/`, `filter/` and every folder of your own are "hidden": their files have no short name and are
found only by full path (`filesystem.cpp:147-150`). The engine knows six of them by path (§2.3). The list
at `d_main.cpp:2046-2047` ("reserved folders") only feeds the common-folder test below; it does not create
namespaces.

**`zscript/` is NOT special.** The engine's own `zscript.txt` includes files from a `zscript/` folder
(`wadsrc/static/zscript.txt:42-45`) and mods copy the habit (the bundled laser sight does:
`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript.zs:3-5`). The rule is only this: the root lump must
have base name `zscript` and sit in the archive root (`thingdef.cpp:425`); every other script file is reached
by an `#include` with its full path (`zcc_parser.cpp:483-485`). A file `zscript/zscript.zs` is not a root
lump. Because includes resolve across all archives, use a folder name of your own (`zscript/rs/…`): two mods
that both ship `zscript/weapons.zs` get one file between them (`14_ZSCRIPT_LANGUAGE` §3).

**A zip wrapped in one top folder.** If every entry shares one leading folder, and that folder holds at least
one common definition lump (the list at `d_main.cpp:2048`: mapinfo, zmapinfo, umapinfo, gameinfo, sndinfo,
sndseq, sbarinfo, menudef, gldefs, animdefs, decorate, zscript, iwadinfo, complvl, terrain, `maps/`), the
folder is stripped (`resourcefile.cpp:419-483`). The test is abandoned if any entry sits in the root or the
archive has a root `filter/` (`resourcefile.cpp:433-441`). Do not rely on it: zip the contents, not the
folder.

**Blocked names.** `*.bat`, `*.exe` and anything under `__macosx/` are erased when the archive is opened
(`d_main.cpp:2049`; `resourcefile.cpp:363-377`).

### 3.5 WAD markers

Inside a WAD the namespaces come from marker pairs (`file_wad.cpp:171-178`):
`S_START`/`S_END` sprites, `F_START`/`F_END` flats, `C_START`/`C_END` colormaps, `A_START`/`A_END` ACS
libraries, `TX_START`/`TX_END` textures, `V_START`/`V_END` voices, `HI_START`/`HI_END` hires,
`VX_START`/`VX_END` voxels. The doubled forms (`SS_START`, `FF_START`, …) are accepted for single-letter
markers (`file_wad.cpp:192-200`). Sprite lumps under 8 bytes are left out (`file_wad.cpp:319-326`). A WAD
with `F_END` but no `F_START` has its 4096-byte lumps flagged as possible flats (`file_wad.cpp:251-266`).

**Skins.** A WAD that has a lump starting `S_SKIN` has **all** its lumps moved into a private namespace
(`file_wad.cpp:349-375`). If it also holds maps, the engine prints that the maps will not be loaded
(`file_wad.cpp:393-397`). Do not put `S_SKIN` in a gameplay WAD.

### 3.6 `filter/<name>/`

**What happens when an archive with full paths is opened** (`resourcefile.cpp:357-409`):

1. Entries are sorted by name (`resourcefile.cpp:380`).
2. For each active filter name, every entry starting `filter/<name>/` has that prefix removed and is moved,
   as a block, to the end of the archive (`resourcefile.cpp:495-539`). Dotted names are applied one prefix at
   a time: for `doom.id.doom2.commercial` the engine applies `doom`, then `doom.id`, then `doom.id.doom2`,
   then the full name (`resourcefile.cpp:389-400`).
3. Every `filter/…` entry that is still there is erased (`resourcefile.cpp:402`, `resourcefile.cpp:549-562`).
4. Root `.wad` entries are marked as embedded (`resourcefile.cpp:404-407`).

The match is case-insensitive (`resourcefile.cpp:591`).

**The active names**, in the order they are applied (`d_main.cpp:3275-3295`):

| Order | Name | When |
|---|---|---|
| 1 | `game-Raven` | Heretic or Hexen |
| 2 | `game-DoomStrifeChex` | Doom, Strife or Chex |
| 3 | `game-DoomChex` | Doom or Chex |
| 4 | `game-Doom`, `game-Heretic`, `game-Hexen`, `game-Strife`, `game-Chex` | the game type (`src/gamedata/gi.cpp:83-86`; `src/gamedata/gametype.h:6-14`) |
| 5 | the IWAD's `Autoname`, prefix by prefix | always (`d_main.cpp:2122`, `d_main.cpp:3289`) |
| 6 | `doom.doom…` in place of `doom.id.doom…` | old spelling, Doom only (`d_main.cpp:3290-3295`) |

A later step lands after an earlier one in the archive, so the **most specific filter wins** a "last wins"
lookup, and a filtered file beats the unfiltered one with the same path.

**Filter names per IWAD** (`Autoname` from `wadsrc_extra/static/iwadinfo.txt`; generated from the file, one
row per `IWAD` block). Each dotted prefix is a usable folder name: for Doom 2 that is `filter/doom/`,
`filter/doom.id/`, `filter/doom.id.doom2/`, `filter/doom.id.doom2.commercial/`.

| IWAD record | `Autoname` | Game | `IWADName` | Line |
|---|---|---|---|---|
| Rise Of The Wool Ball | `woolball.rotwb` | Doom | `rotwb.wad` | `iwadinfo.txt:6` |
| Delaweare | `delaweare` | Doom | `delaweare.wad` | `iwadinfo.txt:18` |
| The Adventures of Square | `square.square` | Doom | `square.pk3` | `iwadinfo.txt:30` |
| The Adventures of Square (Square-ware) | `square.squareware` | Doom | `square1.pk3` | `iwadinfo.txt:42` |
| Harmony | `harmony` | Doom | `harm1.wad` | `iwadinfo.txt:54` |
| Hacx 2.0 | `hacx.hacx2` | Doom | `hacx2.wad` | `iwadinfo.txt:70` |
| Hacx: Twitch'n Kill | `hacx.hacx1` | Doom | `hacx.wad` | `iwadinfo.txt:82` |
| Action Doom 2: Urban Brawl | `urbanbrawl` | Doom | `action2.wad` | `iwadinfo.txt:94` |
| Chex(R) Quest 3 | `chex.chex3` | Chex | `chex3.wad` | `iwadinfo.txt:106` |
| Chex(R) Quest | `chex.chex1` | Chex | `chex.wad` | `iwadinfo.txt:120` |
| Strife: Veteran Edition | `strife.veteran` | Strife | `sve.wad` | `iwadinfo.txt:133` |
| Strife: Quest for the Sigil | `strife.strife` | Strife | `strife1.wad` | `iwadinfo.txt:148` |
| Strife: Teaser (New Version) | `strifeteaser2` | Strife | (none: found by lumps only) | `iwadinfo.txt:163` |
| Strife: Teaser (Old Version) | `strifeteaser1` | Strife | (none: found by lumps only) | `iwadinfo.txt:175` |
| Hexen: Beyond Heretic | `hexen.hexen` | Hexen | `hexen.wad` | `iwadinfo.txt:187` |
| Hexen: Deathkings of the Dark Citadel | `hexen.deathkings` | Hexen | (none: found by lumps only) | `iwadinfo.txt:199` |
| Hexen: Demo Version | `hexen.shareware` | Hexen | (none: found by lumps only) | `iwadinfo.txt:212` |
| Blasphemer | `blasphemer` | Heretic | `blasphemer.wad` | `iwadinfo.txt:225` |
| Heretic: Shadow of the Serpent Riders | `heretic.shadow` | Heretic | `heretic.wad` | `iwadinfo.txt:238` |
| Heretic | `heretic.heretic` | Heretic | `heretic.wad` | `iwadinfo.txt:255` |
| Heretic Shareware | `heretic.shareware` | Heretic | (none: found by lumps only) | `iwadinfo.txt:264` |
| FreeDM | `doom.freedoom.freedm` | Doom | `freedm.wad` | `iwadinfo.txt:278` |
| Freedoom: Phase 2 | `doom.freedoom.phase2` | Doom | `freedoom2.wad` | `iwadinfo.txt:291` |
| Freedoom: Phase 1 | `doom.freedoom.phase1` | Doom | `freedoom1.wad` | `iwadinfo.txt:304` |
| Freedoom: Demo Version | `doom.freedoom.demo` | Doom | (none: found by lumps only) | `iwadinfo.txt:317` |
| DOOM: BFG Edition | `doom.id.doom1.bfg` | Doom | `doombfg.wad`, 2 | `iwadinfo.txt:329` |
| DOOM: KEX Edition | `doom.id.doom1.kex` | Doom | `doomkex.wad`, 2 | `iwadinfo.txt:347` |
| DOOM: Unity Edition | `doom.id.doom1.unity` | Doom | `doomunity.wad`, 2 | `iwadinfo.txt:366` |
| DOOM: Complete: WadSmoosh | `doom.id.wadsmoosh` | Doom | `doom_complete.pk3` | `iwadinfo.txt:385` |
| DOOM: XBox Edition | `doom.id.doom1.ultimate.xbox` | Doom | `doomxbox.wad` | `iwadinfo.txt:400` |
| The Ultimate DOOM | `doom.id.doom1.ultimate` | Doom | `doom.wad` | `iwadinfo.txt:417` |
| DOOM Registered | `doom.id.doom1.registered` | Doom | `doom.wad`, 1 | `iwadinfo.txt:434` |
| DOOM Shareware | `doom.id.doom1.shareware` | Doom | (none: found by lumps only) | `iwadinfo.txt:451` |
| Final Doom: TNT - Evilution: Unity Edition | `doom.id.doom2.tnt.unity` | Doom | `tntunity.wad`, 2 | `iwadinfo.txt:465` |
| Final Doom: TNT - Evilution: KEX Edition | `doom.id.doom2.tnt.kex` | Doom | `tntkex.wad` | `iwadinfo.txt:480` |
| Final Doom: TNT - Evilution | `doom.id.doom2.tnt` | Doom | `tnt.wad` | `iwadinfo.txt:496` |
| Final Doom: Plutonia Experiment: Unity Edition | `doom.id.doom2.plutonia.unity` | Doom | `plutoniaunity.wad`, 2 | `iwadinfo.txt:511` |
| Final Doom: Plutonia Experiment: KEX Edition | `doom.id.doom2.plutonia.kex` | Doom | `plutoniakex.wad` | `iwadinfo.txt:526` |
| Final Doom: Plutonia Experiment | `doom.id.doom2.plutonia` | Doom | `plutonia.wad` | `iwadinfo.txt:542` |
| Sigil of Baphomet | `doom.id.doom1.sigil` | Doom | `sigil_v1_21.wad` | `iwadinfo.txt:561` |
| DOOM 2: BFG Edition | `doom.id.doom2.bfg` | Doom | `doom2bfg.wad` | `iwadinfo.txt:572` |
| DOOM 2: KEX Edition | `doom.id.doom2.kex` | Doom | `doom2kex.wad`, 2 | `iwadinfo.txt:588` |
| DOOM 2: Unity Edition | `doom.id.doom2.unity` | Doom | `doom2unity.wad`, 2 | `iwadinfo.txt:604` |
| DOOM 2: XBox Edition | `doom.id.doom2.commercial.xbox` | Doom | `doom2xbox.wad`, 1 | `iwadinfo.txt:620` |
| DOOM 2: L'Enfer sur Terre | `doom.id.doom2.commercial.french` | Doom | `doom2f.wad`, 1 | `iwadinfo.txt:637` |
| DOOM 2: Hell on Earth | `doom.id.doom2.commercial` | Doom | `doom2.wad`, 1 | `iwadinfo.txt:652` |

The IWAD is identified by the lumps it contains (`MustContain`, checked at `d_iwad.cpp:352-397`), not by its
file name, except for files with the extensions `.iwad`, `.ipk3`, `.ipk7`, which carry their own IWADINFO
(`d_iwad.cpp:405-447`).

**Traps.**

- **Wrong depth.** The folder must mirror the root. `filter/game-doom/sndinfo.txt` becomes a root
  `sndinfo.txt`. `filter/game-doom/defs/sndinfo.txt` becomes `defs/sndinfo.txt`, which is hidden (§3.3) and
  never parsed. `sprites/filter/game-doom/X.png` is not a filter at all: only a path that **starts** with
  `filter/` is treated (`resourcefile.cpp:503`).
- **Both copies of an "all" lump are read.** A root `decorate.txt` and `filter/game-heretic/decorate.txt`
  are two DECORATE lumps when Heretic runs. Put game-specific definitions only in the filter folders, or
  make the root copy the shared part.
- **Wrong name deletes the file.** A typo such as `filter/doom2/` matches no active name and step 3 erases
  everything under it, with no message.
- **`filter/doom.id/` does not match Freedoom.** Freedoom's autoname is `doom.freedoom.…`. Use `filter/doom/`
  or `filter/game-doom/` for "any Doom".
- **A filtered `.wad` is loaded as an archive.** After the prefix is stripped, `filter/game-doom/extra.wad`
  is a root `extra.wad` and is embedded by step 4.
- **GAMEINFO is read before filters exist.** The pre-scan that looks for `GAMEINFO` opens the archives with
  no filter names (`d_main.cpp:2056-2060`), so a `GAMEINFO` under `filter/` is erased in that pass and not
  seen.
- **No version filter.** The only names generated are the ones in the table (`d_main.cpp:3275-3295`).
  There is one more call that builds a path from the text `filter/%s` and an archive hash
  (`filesystem.cpp:275-277`), but the `%s` is never formatted and the call only looks at base archives
  (`filesystem.cpp:869`). A mod cannot use it.

**Minimal example.**

```
rsmod.pk3
  zscript.zs                         shared code
  sndinfo.txt                        shared sounds
  filter/game-doom/sndinfo.txt       extra sounds, Doom and Freedoom
  filter/game-heretic/sndinfo.txt    extra sounds, Heretic
  filter/doom.id.doom2/mapinfo.txt   only with a Doom 2 family IWAD
```

### 3.7 Embedded WADs, and maps in `maps/`

- An entry is an **embedded archive** when its name ends in `.wad` and it is in the root, or in a folder
  named like the archive itself (`resourcefile.cpp:104-124`). It is opened from memory as a new archive,
  right after its parent, with the name `parent:entry` (`filesystem.cpp:390-401`). It gets its own archive
  number, so it counts as loaded **after** the pk3 that holds it. The whole embedded WAD is held in memory
  (`READER_CACHED`, `filesystem.cpp:398`; `resourcefile.cpp:694-699`).
- Only `.wad` is recognised. The hook for other names (`embeddings`) is not filled in by the game
  (`resourcefile.cpp:125-131`; `d_main.cpp:2044-2050`). A `.pk3` inside a `.pk3` is an ordinary root file
  and is not opened.
- `maps/<name>.wad` has a slash, so it is not embedded. It is opened when the map is asked for
  (`p_openmap.cpp:141-145`, `p_openmap.cpp:255-268`). A map name longer than eight characters can only be
  found this way (`p_openmap.cpp:140-141`). Details: `20_MAPS_LEVELS` §2.

### 3.8 Duplicate names across archives

| Kind | Which copy wins | Citation |
|---|---|---|
| "all" lumps of §2.1 | none: every copy is parsed, oldest first. Whether a later definition replaces or adds is up to that parser (§10) | `filesystem.cpp:891-921` |
| "last" lumps of §2.1 and §2.2 | the newest archive; inside one archive the last in order | `filesystem.cpp:790-794` |
| a file found by full path | the newest archive | `filesystem.cpp:797-801`, `filesystem.cpp:577-586` |
| a graphic, sprite, flat or patch by short name | the newest. Older copies are not even made into textures (`texturemanager.cpp:577-585`, `texturemanager.cpp:992-1003`) | |
| a texture defined in TEXTURES against a same-named graphic | resolved per archive, in this order: sprites, patches, TEXTUREx, flats, `textures/`, loose graphics, then TEXTURES and HIRESTEX, then `hires/` (`texturemanager.cpp:937-1046`) | `16_RENDERING_WORLD` |
| a folder font | the newest archive that has the folder, whole | `filesystem.cpp:1199-1215` |
| an engine core file shadowed by a mod | **fatal** for: an engine ZScript include (`zcc_parser.cpp:492-497`), an engine DECORATE include (`thingdef_parse.cpp:1283-1290`), the base MAPINFO (`g_mapinfo.cpp:2699-2704`), `engine/commonbinds.txt` (`c_bind.cpp:746-752`). Silently ignored for `newconsolefont.hex` (`v_font.cpp:874`) and the main vertex and fragment shader files (`gl_shader.cpp:385-388`) | |
| the same file named twice on the command line | the second mention is dropped unless `-allowduplicates` is given | `filesystem.cpp:255-268`; `d_main.cpp:3314` |

### 3.9 Case, characters, lengths, sizes

| Rule | Detail | Citation |
|---|---|---|
| Names inside archives | lower-cased and Unicode-normalised on open; all lookups ignore case | `resourcefile.cpp:253-282`; `filesystem.cpp:478`, `filesystem.cpp:579` |
| Backslashes in entry names | turned into `/` | `resourcefile.cpp:277` |
| Names that are not valid UTF-8 | zip entries: every byte above 0x7F becomes `@` | `resourcefile.cpp:266-275`; `file_zip.cpp:296` |
| WAD names with bytes above 0x7F | a warning, name kept as is | `file_wad.cpp:143-147` |
| `.{123}` in a name | read as a Blood resource id and cut out of the name, when the file is in the root or a mapped folder | `filesystem.cpp:151-167` |
| Short name | 8 characters, upper case | `filesystem.cpp:57-65` |
| Lump size | 32-bit. A zip64 entry over 2 GB prints "is too large" and cannot be read correctly: the `continue` there only leaves the extra-field loop, so the entry is kept with its 32-bit placeholder sizes | `file_zip.cpp:274-294` |
| Zip64 | read (`file_zip.cpp:163-181`). The end-of-directory search uses a 32-bit file size, so the record must be found below 4 GB (`file_zip.cpp:61-67`). A classic zip holds at most 65535 entries (16-bit count, `file_zip.cpp:159`) |  |
| Archive count | the archive number is stored in 16 bits per lump | `filesystem.cpp:98` |
| File names on the command line | `-file` and ini autoload names must exist as typed: they go through the search folders first and only a found file reaches `D_AddFile` (`findfile.cpp:131-141`). The ignore-case retry inside `D_AddFile` (`src/common/utility/findfile.cpp:59-104`, inside `#ifdef __unix__`) therefore only helps names passed to it directly, such as `GAMEINFO` `LOAD` entries | `findfile.cpp:131-156`; `d_main.cpp:1956-1964` |
| Wildcards on `-file` | matched with `fnmatch`, case-sensitive | `findfile.cpp:144-155`; `src/common/filesystem/source/fs_findfile.cpp:107` |

Whether the headset's `/sdcard` file system itself ignores case is not in either source tree (see "Not
settled" 1). Inside archives it never matters.

The `__unix__` blocks are compiled into the Quest build: `src/playsim/bots/b_game.cpp:498` calls `GetUserFile`,
which is declared only under `__unix__` (`src/common/engine/i_specialpaths.h:5-6`), and `b_game.cpp` is part of
the Quest build (`mobile/Android_src.mk:161`). So the ignore-case block in `D_AddFile` and the unix ini search
paths (`gameconfigfile.cpp:100-149`) apply on the headset.

### 3.10 The `GAMEINFO` lump

This is the small start-up lump, not the `gameinfo { }` block of MAPINFO (that one is in
`20_MAPS_LEVELS` §14.7).

**How it is found.** Before the IWAD is chosen, the engine opens the `-file` list as a temporary file system
and takes the **last** `GAMEINFO` in it (`d_main.cpp:2052-2072`; called at `d_main.cpp:3859-3860`). Autoloaded
archives are not in that list (`d_main.cpp:1869-1881`), so a `GAMEINFO` in an autoloaded mod is ignored. Only
one `GAMEINFO` is ever parsed.

**Every key** (`ParseGameInfo`, `d_main.cpp:1918-2042`). The syntax is `KEY = value` with comma lists.
Unknown keys are skipped without a message (`d_main.cpp:2031-2039`).

| Key | Value | Effect | Line |
|---|---|---|---|
| `IWAD` | string | names the IWAD file wanted; matched against each record's `IWADName` | `d_main.cpp:1935-1939`; used at `d_iwad.cpp:691-704` |
| `LOAD` | list of strings | archives to add. The "same folder as the archive" attempt is built from the archive's name **without** its folder (`filesystem.cpp:1323-1334`), so in practice each name is tried relative to the working directory (`/sdcard/QuestZDoom` on Quest), then handed to `D_AddFile`. On this build `D_AddFile`'s ignore-case block returns before the search folders are tried, so a bare `rs_assets.pk3` is **not** found in `mods/`: write `mods/rs_assets.pk3` | `d_main.cpp:1925-1968`; `findfile.cpp:59-104` |
| `NOSPRITERENAME` | `true` / other | despite the name, `true` makes the engine apply its Heretic, Hexen and Strife sprite renames to sprites from **every** archive instead of the IWAD only (same as `-oldsprites`). For a mod that still uses the original sprite names | `d_main.cpp:1969-1973`; used at `d_main.cpp:2457-2473` |
| `STARTUPTITLE` | string | start-up banner text | `d_main.cpp:1974-1978` |
| `STARTUPCOLORS` | two colours | banner foreground and background | `d_main.cpp:1979-1986` |
| `STARTUPTYPE` | `DOOM`, `HERETIC`, `HEXEN`, `STRIFE` | start screen style | `d_main.cpp:1987-2000` |
| `STARTUPSONG` | string | start-up music | `d_main.cpp:2001-2005` |
| `LOADLIGHTS` | number | 1 forces `lights.pk3` on, 0 forces it off | `d_main.cpp:2006-2010`; used at `d_main.cpp:2127-2132` |
| `LOADBRIGHTMAPS` | number | same for `brightmaps.pk3` | `d_main.cpp:2011-2015`; used at `d_main.cpp:2133-2138` |
| `LOADWIDESCREEN` | number | same for `game_widescreen_gfx.pk3`, which the Quest launcher does not ship | `d_main.cpp:2016-2020`; `GLES3JNIActivity.java:280-283` |
| `DISCORDAPPID`, `STEAMAPPID` | digits | desktop presence ids | `d_main.cpp:2021-2030` |

**What it can force.**

- `LOAD` files are inserted at the **front** of the `-file` list, in the order written
  (`d_main.cpp:1960-1964` pass a running position; insert at `findfile.cpp:119-120`). They load before every
  archive the player named, the mod itself included. That is the right order for a dependency.
- `IWAD` only matters when the command line has no usable `-iwad`: the `-iwad` branch is tested first
  (`d_iwad.cpp:679-704`). All six stock Quest profiles pass `-iwad`
  (`QuestZDoom:assets/profiles/commandline_Doom.txt:1`), and the stock `commandline.txt` does not
  (`QuestZDoom:assets/commandline.txt:1`).
- A `GAMEINFO` cannot change the game type, the filter names or the base MAPINFO. Those come from IWADINFO.

```
// GAMEINFO for an RS mod that needs Doom 2, its own asset pack, and dynamic light definitions
// LOAD paths are relative to /sdcard/QuestZDoom on Quest (see the LOAD row above)
IWAD = "doom2.wad"
LOAD = "mods/rs_assets.pk3"
LOADLIGHTS = 1
STARTUPTITLE = "RS Arcade"
```

---

## 4. Load order, end to end

### 4.1 Which archives, in which order

The list is built in `D_DoomMain_Internal` (`d_main.cpp:3726-3943`), `FIWadManager::IdentifyVersion`
(`d_iwad.cpp:587-887`) and `D_InitGame` (`d_main.cpp:3213-3319`). Archive numbers start at 0.

| # | Archive | Rule | Citation |
|---|---|---|---|
| 0 | `qzdoom.pk3` | The base archive. On Android its name is `res/qzdoom.pk3`; it is looked for under the program folder first. Missing is fatal | `src/version.h:100-102`; `d_main.cpp:3791-3795`; `findfile.cpp:230-236`; added at `d_iwad.cpp:825` |
| 1 | `game_support.pk3` | Optional: added only if it is found. It holds `iwadinfo.txt` and per-IWAD support files | `d_main.cpp:3829`; `d_iwad.cpp:828-832`; `wadsrc_extra/CMakeLists.txt:1` |
| — | (IWADINFO is read from those two, and the ini autoload sections are created) | | `d_iwad.cpp:321-341`; `d_main.cpp:3831-3834` |
| — | (the `-file` list is collected, `GAMEINFO` is looked for, the IWAD is picked) | | `d_main.cpp:3858-3868` |
| 2 | the IWAD a pick `Required` (Hexen for Deathkings, Strife for Veteran Edition, Ultimate Doom for Sigil) | only when the record has `Required` | `d_iwad.cpp:835-839`; `iwadinfo.txt:140`, `iwadinfo.txt:206`, `iwadinfo.txt:560` |
| 2-3 | the IWAD | "base archives" end here. Everything after this number counts as a mod for DEHACKED, DEFCVARS, DEFBINDS and the bind presets | `d_iwad.cpp:840-841` |
| next | the record's `SupportWAD`, if found in an IWAD search folder, not in a netgame by default | | `d_iwad.cpp:845-857` |
| next | the record's `Load` files (`nerve.wad`, `extras.wad`, `voices.wad` …), from the IWAD's folder | missing files are skipped | `d_iwad.cpp:861-885` |
| next | `lights.pk3`, then `brightmaps.pk3`, then `game_widescreen_gfx.pk3` | each only if its flag is 1, or the flag is unset and the player's cvar is on. Never with a shareware IWAD, `-noextras`, or the matching `-nolights` / `-nobrightmaps` / `-nowidescreen` | `d_main.cpp:2125-2145`; cvar defaults `d_main.cpp:306-308`; flag default -1 at `src/common/engine/startupinfo.h:17-18` |
| next | `zvox.wad`, then every `*.wad` in a `skins` folder | autoload group | `d_main.cpp:2156-2173` |
| next | ini section `[Global.Autoload]` | `Path=` lines, in file order | `d_main.cpp:2176`; `findfile.cpp:167-187` |
| next | ini sections for each prefix of the IWAD's autoname: `[doom.Autoload]`, `[doom.id.Autoload]`, `[doom.id.doom2.Autoload]`, `[doom.id.doom2.commercial.Autoload]` | least specific first | `d_main.cpp:2178-2186`; sections created at `src/gameconfigfile.cpp:321-338` |
| next | files named by `pullin` lines in autoexec and `-exec` files | | `d_main.cpp:3266-3269`; `src/common/console/c_dispatch.cpp:1011-1017` |
| next | `GAMEINFO` `LOAD` files | in the order written | `d_main.cpp:1940-1968` |
| last | the `-file` list, left to right | | `d_main.cpp:1869-1881`; appended at `d_main.cpp:3308-3312` |

Notes.

- The whole autoload group (from `zvox.wad` down to the ini sections) is skipped for a shareware IWAD, with
  `-noautoload`, or when the `disableautoload` cvar is on (`d_main.cpp:2147`).
- A shareware IWAD with any `-file` is a fatal error (`d_main.cpp:3873-3876`).
- An embedded `.wad` is added right after the archive that contains it (§3.7), before the next archive on
  the list.
- All `-file` switches are merged into one, and loose arguments before the first switch are treated as
  files (`d_main.cpp:2105`; `src/common/utility/m_argv.cpp:491-531`).
- A `-file` name is tried as given, then in each `FileSearch.Directories` path of the ini, then (mobile
  builds) under `./res/`, then all of that again with `.wad` appended (`findfile.cpp:224-285`). The ini
  defaults for that section are `.`, `./mods`, `$DOOMWADDIR` and the data folders
  (`gameconfigfile.cpp:231-242`). So on Quest `-file rsmod.pk3` finds `/sdcard/QuestZDoom/mods/rsmod.pk3`.
  If none of that finds it, the name is used as a wildcard pattern in its folder (case-sensitive `fnmatch`);
  with no match nothing is added and nothing is printed (`findfile.cpp:131-156`).
- A folder can be named on `-file` (`filesystem.cpp:339`, `filesystem.cpp:369-372`).
- After the list is loaded the engine fixes up names once: `nerve.wad` maps, sprite renames, lumps an IWAD
  record asks to delete, and the game's big font lump (`DBIGFONT`, `HBIGFONT` or `SBIGFONT`) is renamed
  `BIGFONT` (`d_main.cpp:3301-3307`; `d_main.cpp:2515-2519`).

### 4.2 Which lump is parsed when

All in `D_InitGame`. Line numbers are the call sites in `src/d_main.cpp`.

| Step | Line | What is read |
|---|---|---|
| 1 | `d_main.cpp:3315` | every archive's directory; filters applied; hash tables built |
| 2 | `d_main.cpp:3323` | `DEFCVARS` |
| 3 | `d_main.cpp:3324` | `PLAYPAL`, `COLORMAP` |
| 4 | `d_main.cpp:3327` | sound system; `SNDCURVE` |
| 5 | `d_main.cpp:3346` | **`CVARINFO`** |
| 6 | `d_main.cpp:3349-3354` | `+commands` from the command line and exec files run now, so `+set` can reach a mod cvar |
| 7 | `d_main.cpp:3356` | default binds first (`engine/commonbinds.txt` or `engine/vr/commonbinds.txt`, the bind preset, `DEFBINDS`; `c_bind.cpp:737-776`), then key bindings from the ini |
| 8 | `d_main.cpp:3362` | **`LMACROS`, `LANGUAGE`** |
| 9 | `d_main.cpp:3364` | `TEXTCOLO` |
| 10 | `d_main.cpp:3417` | `REVERBS` |
| 11 | `d_main.cpp:3421` | **`SNDINFO`**, then `SNDSEQ` (`s_doomsound.cpp:367-372`) |
| 12 | `d_main.cpp:3425` | **base MAPINFO, then `MAPINFO` / `ZMAPINFO` / `UMAPINFO`** (with `COMPLVL`) |
| 13 | `d_main.cpp:3432` | `MUSINFO` |
| 14 | `d_main.cpp:3437-3441` | **all textures**, archive by archive: sprites, patches, `PNAMES`/`TEXTUREx`, flats, `textures/`, loose graphics, `TEXTURES`, `HIRESTEX`, `hires/` (`texturemanager.cpp:937-1046`); then `PALVERS`, `SPROFS`, auto materials (`texturemanager.cpp:1239-1248`) |
| 15 | `d_main.cpp:3443` | `ANIMATED`, `ANIMDEFS`, `SWITCHES`, in that order (`src/gamedata/textures/animations.h:129-136`) |
| 16 | `d_main.cpp:3450-3451` | `FONTDEFS` and the stock fonts (`v_font.cpp:865-881`) |
| 17 | `d_main.cpp:3457` | `TEAMINFO` |
| 18 | `d_main.cpp:3459` | `TRNSLATE` |
| 19 | `d_main.cpp:3460` | **`ZSCRIPT`**, then **`DECORATE`**, then all function bodies (`thingdef.cpp:455-464`); then `ALTHUDCF`, `BOTSUPP`, and the static event handlers named in MAPINFO (`info.cpp:399-415`) |
| 20 | `d_main.cpp:3466-3469` | player classes; **`KEYCONF`** |
| 21 | `d_main.cpp:3480` | `SKYBOXES`, **`GLDEFS`** and the per-game name |
| 22 | `d_main.cpp:3489` | `DECALDEF` |
| 23 | `d_main.cpp:3494` | `DEHACKED` lumps in the base archives |
| 24 | `d_main.cpp:3500-3514` | `-deh` / `-bex` files; if none, the ini's `[Doom.DefaultDehacked]` paths |
| 25 | `d_main.cpp:3517-3520` | **`DEHACKED`** lumps in every later archive; pickup replacements made |
| 26 | `d_main.cpp:3527-3528` | **`MENUDEF`**; then `XHAIRS`, the Controls menu sections from KEYCONF, the profile menu (`doommenu.cpp:1072-1077`) |
| 27 | `d_main.cpp:3534-3536` | editor numbers and spawn numbers from MAPINFO are bound to classes |
| 28 | `d_main.cpp:3553` | `TERRAIN`, `LOCKDEFS`, sprite frames, `VOXELDEF`, `S_SKIN`, **`MODELDEF`** (`src/p_setup.cpp:645-651`; `sprites.cpp:1001-1039`) |
| 29 | `d_main.cpp:3558` | **`SBARINFO`** |
| 30 | `d_main.cpp:3594` | delayed console commands from the command line and autoexec |
| 31 | `d_main.cpp:3717` | `OnEngineInitialize` of static event handlers |

Read at each map load, not at startup: the map's own lumps, `LOADACS` and its libraries, the map-local
SNDINFO and SNDSEQ, dialogue lumps (`maploader.cpp:3002-3006`; `s_doomsound.cpp:288-314`;
`20_MAPS_LEVELS` §2).

### 4.3 "Which lump can see which"

| Question | Answer | Why |
|---|---|---|
| Can MENUDEF, ZScript or KEYCONF name a mod cvar? | Yes | CVARINFO is step 5; everything that names cvars is later |
| Can a `+set mycvar 1` in `commandline.txt` reach a mod cvar? | Yes | step 6 runs after step 5 (`d_main.cpp:3345-3354`) |
| Can MAPINFO name a ZScript class (event handler, player class, `DoomEdNums`)? | Yes | MAPINFO stores names as text at step 12; they are bound at steps 19 and 27 |
| Can ZScript inherit from a DECORATE actor? | **No** | ZSCRIPT classes are built before DECORATE is read (step 19). `14_ZSCRIPT_LANGUAGE` §16.1 |
| Can DECORATE inherit from a ZScript class? | Yes, if the class is not version-gated above 2.0 | `thingdef_parse.cpp:74-77`; §6 |
| Can a ZSCRIPT lump use a class from a ZSCRIPT lump in a **later** archive? | No for class types and inheritance; each lump is compiled to the end before the next starts | `thingdef.cpp:425-438`; `14_ZSCRIPT_LANGUAGE` §3 |
| Can ANIMDEFS name a texture from any archive? | Yes | step 15 runs after every archive's textures are in |
| Can a TEXTURES block use a patch from a later archive? | By code reading, yes: patches are resolved once, after all archives are scanned (`texturemanager.cpp:1225-1229`). Not run | |
| Can FONTDEFS use graphics defined in TEXTURES? | Yes | step 16 is after step 14 |
| Can KEYCONF weapon-slot lines name mod weapons? | Yes | step 20 is after step 19 |
| Can GLDEFS attach lights to mod actors? | Yes | step 21 is after step 19; lights are bound to classes at the end of the pass (`gldefs.cpp:2114`) |
| Does DEHACKED see mod actors? | It patches the stock class defaults after ZSCRIPT and DECORATE have built them, and after a mod has replaced or changed them | steps 23-25; §7 |
| Can MENUDEF use a ZScript menu class? | Yes | step 26 is after step 19 |
| Does MUSINFO need MAPINFO? | Yes, and it gets it | comment and order at `d_main.cpp:3431-3432` |
| Are `$TAG` strings available everywhere? | Yes. LANGUAGE is step 8, and most users look the string up when it is shown, not when the lump is parsed (§5.5) | |
| Can a mod LANGUAGE lump override a DEHACKED string? | **No.** DEHACKED strings go into a separate override table that is looked at before every LANGUAGE table, whatever the load order | `d_dehacked.cpp:3835-3836`; `stringtable.cpp:485` |

---

## 5. LANGUAGE

### 5.1 What counts as a LANGUAGE lump, and the "three formats"

Every root file with base name `language` is a LANGUAGE lump: `language.txt`, `language.enu`,
`language.csv`, `language.def`, `LANGUAGE`. All of them are read, oldest archive first
(`stringtable.cpp:62-70`). The **extension is ignored**. The format is picked from the content:

- If the lump is at least 11 bytes and starts with `default,` or `identifier,` (any case), it is parsed as
  **CSV** (`stringtable.cpp:191-192`).
- Otherwise it is parsed as the **classic** block format (`stringtable.cpp:68-69`).

So there are two string formats, not three. The base archive ships both: `language.csv` and `language.0` are
CSV (`wadsrc/static/language.csv:1`, `wadsrc/static/language.0:1`), and `language.def` is a classic-format
file that starts with `[default]` (`wadsrc/static/language.def:1`). The third file type is the macro table
`lmacros.csv`, which is a separate lump named `LMACROS` (§5.4).

The table is loaded twice: once from the two base archives while the IWAD is being chosen
(`d_iwad.cpp:330-333`), then again from everything (`d_main.cpp:3362`). Each load starts from empty
(`stringtable.cpp:54`).

### 5.2 Classic format: every rule

Parser: `FStringTable::LoadLanguage`, `stringtable.cpp:286-392`.

| Rule | Citation |
|---|---|
| The scanner runs in C mode: `//` and `/* */` comments, quoted strings, `;` and `=` are tokens | `stringtable.cpp:293-294` |
| A header is `[` codes `]`. A code is 2 or 3 characters and is lower-cased | `stringtable.cpp:297-305`, `stringtable.cpp:333-334` |
| `default` selects the default table and drops every other code in the header, whichever side it is written on. `[enu default]` and `[default]` mean the same | `stringtable.cpp:319-324`, `stringtable.cpp:333` |
| `*` selects the "global" table, which is consulted before any language (§5.5). It also drops the other codes | `stringtable.cpp:314-318`, `stringtable.cpp:333` |
| `~` is accepted and ignored, with a "Deprecated option" message | `stringtable.cpp:307-313` |
| Any other code length is a script error: "The language code must be 2 or 3 characters long." | `stringtable.cpp:325-329` |
| A string is `NAME = "text";`. Several quoted pieces before the `;` are joined | `stringtable.cpp:367-377` |
| Escapes: `\n`, `\t`, `\r`, `\c` (colour escape), `\xHH`, and backslash-newline to continue a line. Any other escaped character stands for itself, so `\"` is a quote | `stringtable.cpp:498-542` |
| `$ifgame(Game) NAME = "text";` keeps the string only for that game. Names: `Doom`, `Heretic`, `Hexen`, `Strife`, `Chex`, and `strifeteaser` for the Strife demo. Chex is **not** treated as Doom here | `stringtable.cpp:356-365`; `d_main.cpp:2785-2789`; `gi.cpp:83-86` |
| A string before any header is a script error ("Found a string without a language specified."). An old binary `LANGUAGE` lump is skipped with a message | `stringtable.cpp:341-353` |
| The string goes into every table the header selected | `stringtable.cpp:385-388` |
| If the header selected `default`, every older entry for that label **from an earlier archive**, in every language, is deleted first | `stringtable.cpp:380-383`, `stringtable.cpp:412-426` |

```
// language.txt  (root of rsmod.pk3)
[enu default]
RS_PICKUP_BLADE = "You got the \cgRS Blade\c-!";
RS_LONG         = "First line\n"
                  "second line";
$ifgame(Heretic) RS_PICKUP_BLADE = "Thou hast the RS Blade.";

[de]
RS_PICKUP_BLADE = "Du hast die RS-Klinge!";
```

### 5.3 CSV format: every rule

Parser: `ParseLanguageCSV`, `stringtable.cpp:189-278`; tokeniser `parseCSV`, `stringtable.cpp:83-154`.

| Rule | Citation |
|---|---|
| The first cell of the file must be `default` or `identifier`, else the lump is treated as classic text | `stringtable.cpp:191-192` |
| Row 1 names the columns. `Identifier` is the label column. `Filter` is the game filter column. `default` is the default-table column | `stringtable.cpp:202-222` |
| Any other header cell is split on spaces; each piece shorter than four characters is a language code for that column. One column can feed several codes (`eng enc ena …`). A longer header such as `Remarks` is ignored | `stringtable.cpp:213-228`; `wadsrc/static/language.csv:1` |
| `Filter` cell: space-separated game names; the row is kept if one matches the running game. Empty means all games | `stringtable.cpp:235-255` |
| The label is trimmed | `stringtable.cpp:257-258` |
| If the file has a `default` column, older entries for the label from earlier archives are deleted, as in §5.2 | `stringtable.cpp:259-262` |
| A non-empty language cell is inserted. An **empty** cell **deletes** that label from that language's table | `stringtable.cpp:263-274` |
| Cells may be quoted; `""` is a quote inside a quoted cell; commas and line breaks are allowed inside quotes; carriage returns are dropped | `stringtable.cpp:100-143` |
| The same backslash escapes as the classic format apply to every cell | `stringtable.cpp:118`, `stringtable.cpp:134` |

**Gotcha.** Rows are indexed by the header's column numbers with no length check (`stringtable.cpp:257`,
`stringtable.cpp:265`). Keep every row as wide as the header. By code reading; not run.

```
default,Identifier,Remarks,Filter,de,fr
You got the RS Blade!,RS_PICKUP_BLADE,pickup text,,Du hast die RS-Klinge!,Vous avez la lame RS !
Thou hast the RS Blade.,RS_PICKUP_BLADE,,Heretic,,
```

In the second row the empty `de` and `fr` cells delete those two translations when Heretic runs; the default
column then serves every language.

### 5.4 Gender forms and `LMACROS`

- Every string is stored in four forms, indexed male 0, female 1, neutral 2, object 3
  (`stringtable.cpp:434-437`; `src/d_netinf.h:41-44`).
- A piece `@[name]` inside a string is replaced, per form, by the four cells of macro `name`. An unknown
  macro is replaced by nothing. A missing `]` prints "Bad macro" (`stringtable.cpp:439-456`).
- Macros come from `LMACROS` lumps: CSV, first row skipped, column 1 the macro name, column 2 unused,
  columns 3 to 6 the male, female, neutral and object text (`stringtable.cpp:162-181`;
  `wadsrc/static/lmacros.csv:1-2`).
- **Trap: a mod's `lmacros.csv` replaces the engine's, it does not add to it.** Each `LMACROS` lump clears
  the macro table before filling it (`stringtable.cpp:166`), and all `LMACROS` lumps are read before any
  LANGUAGE lump (`stringtable.cpp:56-63`). If you ship one, copy the engine's rows into it, or every engine
  string that uses a macro loses its ending.
- Which form is shown: the engine sets the default from the local player's `gender` setting every frame
  (`d_main.cpp:1284`; values at `src/d_netinfo.cpp:145-152`; the cvar defaults to `neutral`,
  `d_netinfo.cpp:63`). Obituaries use the **victim's** gender (`src/playsim/p_interaction.cpp:297`).
- Inside an obituary the codes `%o` (victim), `%k` (killer), `%g`, `%h`, `%p`, `%s`, `%r` (English pronouns
  by gender) are filled in after the lookup (`p_interaction.cpp:140-146`, `p_interaction.cpp:176-185`).

### 5.5 Language codes and fallback

The player's language is the `language` cvar, default `auto` (`src/common/engine/i_interface.cpp:39-44`).
`UpdateLanguage` turns it into a table id: a code that is not 2 or 3 characters long becomes `enu`
(`stringtable.cpp:466-474`). Nothing in the Android or POSIX platform code replaces `auto` with the system
language (search: `grep -rn '"auto"' src/common/platform/posix src/posix mobile/src` finds nothing), so on
Quest the default is `enu`. By code reading.

A lookup walks these tables in order and returns the first hit (`stringtable.cpp:485-489`,
`stringtable.cpp:593-610`):

1. the override table (filled by DEHACKED string patches, `d_dehacked.cpp:3835-3836`),
2. the global table (`[*]`),
3. the full code (`enu`, `de`, `ptg` …),
4. the first two letters of the code,
5. the default table.

A value that starts with `$$` is a redirect: the rest is looked up as another label
(`stringtable.cpp:606-607`). A label that is not found comes back as the label text itself from `GetString`
(`stringtable.cpp:664-668`), and as null from `CheckString`.

### 5.6 Where `$LABEL` is accepted

`$` is not a universal syntax. Each consumer tests for it. The ones found by
`grep -rnE "GStrings\.(localize|GetString|CheckString)|== '\$'" src`:

| Where | Form | Citation |
|---|---|---|
| Actor `Tag` (ZScript, DECORATE) | `"$LABEL"` | `src/playsim/p_mobj.cpp:8018-8031` |
| Pickup messages | `"$LABEL"` | `src/playsim/a_pickups.cpp:64-67` |
| `A_Print`, `A_PrintBold`, `A_Log` | `"$LABEL"` | `src/playsim/p_actionfunctions.cpp:1334`, `p_actionfunctions.cpp:1372`, `p_actionfunctions.cpp:1401` |
| Obituary and hit-obituary strings | `"$LABEL"`; also found with no property at all by label name (§5.8) | `p_interaction.cpp:272-298` |
| MAPINFO map title | `lookup "LABEL"` or `"$LABEL"` | `g_mapinfo.cpp:2187-2199` |
| MAPINFO fields read through the lookup helper (cluster and exit texts and others) | `lookup, "LABEL"` or `"$LABEL"` | `g_mapinfo.cpp:636-648` |
| Skill names, episode names | `"$LABEL"` | `src/gamedata/g_skill.cpp:511`; `doommenu.cpp:738-739` |
| LOCKDEFS messages | `"$LABEL"` | `a_keys.cpp:225-233` |
| MENUDEF labels and option value texts | `"$LABEL"` | `wadsrc/static/zscript/engine/ui/menu/optionmenuitems.zs:58`, `optionmenuitems.zs:358` |
| KEYCONF `AddKeySection` and `AddMenuKey` titles | `"$LABEL"`; they become Controls-menu rows and are localised like any menu label | used so by `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:keyconf.txt:1`; rows built at `doommenu.cpp:1030-1036` |
| SBARINFO `drawstring` | `"$LABEL"` | `src/g_statusbar/sbarinfo_commands.cpp:926` |
| Dialogue text, log text, speaker name | `"$LABEL"` | `src/p_conversation.cpp:592-594`, `p_conversation.cpp:716-718`; `p_mobj.cpp:8048-8057` |
| Intermission text screens | a single line `"$LABEL"` | `intermission_parse.cpp:384-385`; `src/intermission/intermission.cpp:401` |
| ACS | the "print localized" cast, which looks the string up as a label | `p_acs.cpp:8533-8539` |
| `Screen.DrawText` with `DTA_Localize` | `"$LABEL"` | `base.zs:479`; `src/common/2d/v_drawtext.cpp:383` |
| CVar descriptions | `"$LABEL"` | `src/common/console/c_cvars.cpp:1788` |
| Music names | `$LABEL` | `18_SOUND_MUSIC` §11.1 |

Two places where `$` means something else: in SNDINFO it starts a command (`s_advsound.cpp:676-678`), and in
a MAPINFO `DoomEdNums` block it starts a special spawn name (`src/gamedata/g_doomedmap.cpp:174-178`).

### 5.7 The ZScript API

There is one function (`base.zs:849-852`; native at
`src/common/scripting/interface/stringformat.cpp:283-298`):

```
native static String StringTable.Localize(String val, bool prefixed = true);
```

- `prefixed = true` (default): if `val` starts with `$`, the rest is looked up; otherwise `val` is returned
  unchanged.
- `prefixed = false`: `val` is the label.
- A missing label returns the label text (`stringformat.cpp:285-287`; `stringtable.cpp:664-668`).

The stock scripts write it both as `StringTable.Localize` and `Stringtable.Localize`
(`wadsrc/static/zscript/actors/strife/coin.zs:34`; `wadsrc/static/zscript/ui/statscreen/statscreen.zs:268`).
It has no scope word on it, and the stock code calls it from both play and UI code (the two lines just
cited).

```
// Returns true if the label exists (a missing label comes back as itself).
static bool RSHasString(String label)
{
    return StringTable.Localize(label, false) != label;
}
```

**Not there (WALL):** adding or changing a string at run time, reading a string in a language other than
the active one, reading a specific gender form, listing labels. The struct declares nothing else
(`base.zs:849-852`).

### 5.8 Overriding engine strings and obituaries (EXISTS, cost S)

- **Any engine string.** Ship a LANGUAGE lump with a `default` header (or a `default` column) and the engine's
  label. Your archive is later than `qzdoom.pk3`, so the engine's entries for that label are deleted in
  every language and yours is used for all of them (`stringtable.cpp:380-383`, `stringtable.cpp:412-426`).
  If you use `[enu]` alone, players on `enu` see yours (the full code is checked before the default table)
  and other languages keep the engine's translation (`stringtable.cpp:485-489`).
- **Find the label** in `wadsrc/static/language.csv` (column 2), for example `PRESSKEY`
  (`wadsrc/static/language.csv:3`) and `SECRETMESSAGE` (`wadsrc/static/language.csv:4`), or in
  `wadsrc_extra/static/language.csv` for game text.
- **An obituary for any monster, without touching the actor.** Before it reads the actor's own obituary the
  engine looks for the labels `Obituary_<ClassName>_<DamageType>` and then `Obituary_<ClassName>`
  (`p_interaction.cpp:272-277`). Only after that does it call the actor's `GetObituary`
  (`p_interaction.cpp:280-286`). Last fallbacks: `DEFHITOB_<ClassName>` for melee, `DEFOB_<ClassName>`, then
  `OB_DEFAULT` (`p_interaction.cpp:300-317`).
- **World deaths** use fixed labels: `OB_SUICIDE`, `OB_FALLING`, `OB_CRUSH`, `OB_EXIT`, `OB_WATER`,
  `OB_SLIME`, `OB_LAVA`, `OB_VOODOO`, `OB_KILLEDSELF` (`p_interaction.cpp:246-268`).
- **DEHACKED beats LANGUAGE.** A `[STRINGS]` or text patch lands in the override table, which is checked
  first (`d_dehacked.cpp:3015-3016`, `d_dehacked.cpp:3835-3836`; `stringtable.cpp:485`). A mod LANGUAGE lump
  cannot override a DEHACKED string, whatever the load order.

```
[enu default]
Obituary_Cyberdemon = "%o was flattened by the RS Cyberdemon.";
OB_FALLING          = "%o forgot about the floor.";
```

---

## 6. DECORATE next to ZScript

Who can call and inherit from whom, and the version-2.0 limit on what DECORATE may call, are set out in
`14_ZSCRIPT_LANGUAGE` §16.1. This section covers the lump itself.

### 6.1 What DECORATE can still do at this tag

**Top level of a lump** (`ParseDecorate`, `thingdef_parse.cpp:1267-1349`):

| Item | What | Citation |
|---|---|---|
| `#include "path"` | parse another lump in place | `thingdef_parse.cpp:1279-1296` |
| `const int NAME = expr;`, `const float NAME = expr;` | lump-wide numeric constant; the expression must fold to a constant | `thingdef_parse.cpp:1298-1300`, `thingdef_parse.cpp:246-296` |
| `enum { A, B = expr, C };` | integer constants | `thingdef_parse.cpp:1302-1304`, `thingdef_parse.cpp:307-353` |
| `ACTOR Name [: Parent] [replaces Other] [ednum] { … }` | an actor class | `thingdef_parse.cpp:1317-1321`, `thingdef_parse.cpp:1044-1146` |
| `DAMAGETYPE Name { Factor f  ReplaceFactor  NoArmor }` | damage type defaults | `thingdef_parse.cpp:1337-1341`, `thingdef_parse.cpp:1220-1254` |
| `PICKUP`, `BREAKABLE`, `PROJECTILE`, or a bare name | the pre-2006 decoration format | `thingdef_parse.cpp:1322-1346`; `src/scripting/decorate/olddecorations.cpp` |

**Inside an actor** (`ParseActor`, `thingdef_parse.cpp:1153-1212`): `const`, `enum`, `var`, properties,
`States { }`, and `+FLAG` / `-FLAG` (`thingdef_parse.cpp:1166-1197`).

- **Properties.** Native properties, plus any property a ZScript parent declared with `property`
  (`thingdef_parse.cpp:960-991`). An unknown name is a script error (`thingdef_parse.cpp:990`).
- **User variables.** `var int user_x;`, `var float user_y;`, `var int user_arr[8];`. Type is `int` or `float`
  only, the name must start with `user_`, an array size must be a positive constant, and native classes
  cannot have them (`thingdef_parse.cpp:363-440`).
- **Expressions** (`src/scripting/decorate/thingdef_exp.cpp`). The grammar has `?:`, assignment, `||`, `&&`,
  `|`, `^`, `&` and the usual comparison, shift and arithmetic levels (`thingdef_exp.cpp:93-305`); postfix
  `[index]`, `++`, `--` (`thingdef_exp.cpp:376-389`); literals, `true`, `false`, casts `int(x)`, `float(x)`,
  `bool(x)` (`thingdef_exp.cpp:401-454`); `random`, `frandom`, `crandom`, `cfrandom`, `randompick`,
  `frandompick`, `random2` and their `c` forms, each with an optional `[rngname]`
  (`thingdef_exp.cpp:490-504`, `thingdef_exp.cpp:567-582`); `min`, `max`, `clamp`, `abs`, `atan2`,
  `VectorAngle` (`thingdef_exp.cpp:526-539`); and calls to any function found on the actor's class chain
  (`thingdef_exp.cpp:506-521`).
- **State code.** Frame words `BRIGHT`, `FAST`, `SLOW`, `NODELAY`, `OFFSET`, `LIGHT`, `CANRAISE`
  (`src/scripting/decorate/thingdef_states.cpp:262-313`). An action may be a `{ }` block with `if` / `else`,
  `while`, `do`, `for`, `return`, `break`, `continue` (`thingdef_states.cpp:472-529`). The `States` keyword
  takes the qualifiers `Actor`, `Overlay`, `Weapon`, `Item` (`thingdef_states.cpp:143-147`).

```
// DECORATE: a pickup that counts its own bounces in a user variable.
ACTOR RSBounceGem : Inventory 20001
{
    var int user_bounces;
    +BOUNCEONFLOORS
    Inventory.PickupMessage "$RS_PICKUP_GEM"
    States
    {
    Spawn:
        TNT1 A 0 NoDelay { user_bounces = 0; }
        BON1 ABCDCB 6 Bright
        Loop;
    }
}
```

### 6.2 Limits against ZScript

| Limit | Detail | Citation |
|---|---|---|
| No member access | The `.` operator in expressions is compiled out (`#if 0`). `target.health`, `master.user_x` and `Default.` cannot be written | `thingdef_exp.cpp:347-375` |
| No named functions, no classes other than actors, no structs, no virtual overrides | The lump grammar has no such items | `thingdef_parse.cpp:1277-1347` |
| Variables | `int` and `float` only, `user_` prefix | `thingdef_parse.cpp:374-390` |
| API version | Actor bodies are compiled as version 2.0, expressions as 0.0. Anything gated above that is "not accessible to DECORATE" | `thingdef_parse.cpp:1159`; `thingdef_exp.cpp:86`; `14_ZSCRIPT_LANGUAGE` §16.1 |
| Parent | A parent whose class is version-gated above 2.0, or has abstract functions, is refused | `thingdef_parse.cpp:74-88` |
| Scope | A DECORATE class is always play scope | `thingdef_parse.cpp:118-123` |
| No `native` | "Cannot define native classes in DECORATE" | `thingdef_parse.cpp:1116-1120` |
| Editor number in the header | must be -1 to 32767 | `thingdef_parse.cpp:1105-1114` |

### 6.3 Mixing both in one mod

- Order is fixed: every `ZSCRIPT` lump of every archive, then every `DECORATE` lump of every archive, then
  all function bodies (`thingdef.cpp:455-464`). Archive order does not change that.
- So: DECORATE may inherit from and call ZScript; ZScript class headers and field types cannot name a
  DECORATE class (`14_ZSCRIPT_LANGUAGE` §16.1).
- Each DECORATE lump gets its own namespace for `const` and `enum` (`thingdef_parse.cpp:1355-1359`), and an
  `#include`d file shares the includer's (`thingdef_parse.cpp:1292-1294`).
- A stock mod layout that works: base classes and anything new in ZScript; old DECORATE content kept as is
  and re-parented onto ZScript bases where it needs new behaviour.

### 6.4 `#include` rules

- The path is looked up by full name across **all** archives, newest first; a bare name of eight or fewer
  characters with no dot also matches a lump by short name (`sc_man.cpp:125-133`;
  `filesystem.cpp:564-595`). A missing file stops the load: "Could not find script lump".
- There is no include-once guard: `ParseDecorate` opens a new scanner each time
  (`thingdef_parse.cpp:1292-1294`). Including one file from two lumps defines its actors twice (§6.5).
- A mod file that has the same path as a DECORATE include of the base archive is a fatal error
  (`thingdef_parse.cpp:1283-1290`).
- Use a folder of your own (`decorate/rs/weapons.txt`). An included file must **not** be a root file whose
  base name starts with `decorate`, or it is also parsed on its own as a DECORATE lump (§3.3).
- ZScript `#include` resolves the same way and has its own once-per-unit rule: `14_ZSCRIPT_LANGUAGE` §3.

### 6.5 Errors: which ones stop the load

- `sc.ScriptError` stops at once, unless the parser put its scanner in non-fatal mode
  (`sc_man.cpp:1093-1101`).
- A message raised as `MSG_ERROR`, or a parser line that bumps the error counter, makes the load stop at
  the end of the pass with "N errors while parsing scripts" (`thingdef.cpp:466-476`).
- Only messages raised as *optional* errors are downgraded to warnings when the `strictdecorate` cvar is off
  (default off) (`sc_man.cpp:1292-1295`; `thingdef.cpp:460`;
  `src/common/scripting/backend/vmbuilder.cpp:42`, `vmbuilder.cpp:868`).
- **Duplicate class name.** With `strictdecorate` off the second class is renamed `Name@file` and a warning
  is printed; with it on it is an error. A third copy in one file is fatal (`thingdef_parse.cpp:93-114`).
  The renamed class still sets its `replaces` target (`thingdef_parse.cpp:1124-1131`;
  `info.cpp:442-461`).
- **Missing parent.** An error, and the class is parented to `Actor` (`thingdef_parse.cpp:1021-1025`).
- **Missing `replaces` target.** A message only (`thingdef_parse.cpp:1128-1131`).
- With the `warningstoerrors` cvar on, any warning stops the load (`thingdef.cpp:477-482`).

### 6.6 Deprecated syntax still accepted

| Syntax | Status | Citation |
|---|---|---|
| Flags `FIREDAMAGE`, `ICEDAMAGE`, `LOWGRAVITY`, `QUARTERGRAVITY`, `SHORTMISSILERANGE`, `LONGMELEERANGE`, `FIRERESIST`, `HERETICBOUNCE`, `HEXENBOUNCE`, `DOOMBOUNCE`, `HIGHERMPROB` | accepted and translated; marked deprecated since 4.13 | `src/scripting/thingdef_data.cpp:430-440`; handled at `thingdef_parse.cpp:473-475` |
| Flags `MISSILEMORE`, `MISSILEEVENMORE` | accepted; deprecated since 4.13 | `thingdef_data.cpp:419-420` |
| Flags `FASTER`, `FASTMELEE` | accepted, do nothing | `thingdef_data.cpp:443-444` |
| Flag `DONTHURTSPECIES` | alias of `DONTHARMCLASS` | `thingdef_data.cpp:447` |
| Old-format decorations (`PICKUP`, `BREAKABLE`, `PROJECTILE`, bare blocks) | parsed | `thingdef_parse.cpp:1322-1346` |
| `Actor:Parent` written as one token | accepted | `thingdef_parse.cpp:1053-1079` |

---

## 7. DEHACKED and BEX

### 7.1 What a patch can change

The block table is at `d_dehacked.cpp:469-493`:

| Block | Handler | Note |
|---|---|---|
| `Thing n` | `d_dehacked.cpp:1186` | patches the defaults of the n-th class in the DEHSUPP name table (`d_dehacked.cpp:125-131`, `d_dehacked.cpp:1220-1230`) |
| `Sound n` | `d_dehacked.cpp:1865` | |
| `Frame n` | `d_dehacked.cpp:1922` | |
| `Sprite n` | `d_dehacked.cpp:2072` | |
| `Ammo n` | `d_dehacked.cpp:2114` | |
| `Weapon n` | `d_dehacked.cpp:2205` | |
| `Pointer n` | `d_dehacked.cpp:2413` | |
| `Cheat` | `d_dehacked.cpp:2475-2485` | read and **ignored** |
| `Misc` | `d_dehacked.cpp:2487` | |
| `Text` | `d_dehacked.cpp:2877` | |
| `include [notext] file` (BEX) | `d_dehacked.cpp:3077-3158` | no nesting; looked for beside the patch, then as a file, then as a lump (`d_dehacked.cpp:3254-3284`) |
| `[STRINGS]` | `d_dehacked.cpp:2984` | goes to the string override table (§5.5) |
| `[PARS]` | `d_dehacked.cpp:2681` | |
| `[CODEPTR]` | `d_dehacked.cpp:2747` | |
| `[MUSIC]` | `d_dehacked.cpp:2822` | |
| `[SPRITES]` | `d_dehacked.cpp:3041` | |
| `[SOUNDS]` | `d_dehacked.cpp:3024` | |

A file that starts with `Patch File for DeHackEd v` is read as a `.deh`; a format older than 2.3 is refused
(`d_dehacked.cpp:3298-3306`). Anything else is assumed to be BEX (`d_dehacked.cpp:3327-3335`). `Doom version`
values 16, 17, 19, 20, 21 are accepted and 2021 switches on DSDHacked handling; another value is read as
1.9 with a message (`d_dehacked.cpp:3342-3361`).

### 7.2 DEHSUPP

The tables that turn DeHackEd numbers into engine states, classes, sounds and code pointers come from the
`DEHSUPP` lump (`wadsrc/static/dehsupp.txt`). It is loaded on the first patch (`d_dehacked.cpp:3363`). If
the newest `DEHSUPP` is not in archive 0, the engine prints "DEHSUPP no longer supported. DEHACKED patch
disabled." and **no patch is applied** (`d_dehacked.cpp:3427-3440`, `d_dehacked.cpp:3363-3370`). A mod must
not ship a lump named `DEHSUPP`. **WALL.**

### 7.3 Where patches come from, in order

| # | Source | Citation |
|---|---|---|
| 1 | `DEHACKED` lumps in the base archives up to the IWAD | `d_main.cpp:3494`; `d_dehacked.cpp:3180-3184` |
| 2 | `-deh` and `-bex` files from the command line. Both switches accept either kind: each name is tried with `.deh`, then `.bex`, through the normal file search | `d_main.cpp:3500`; `d_main.cpp:1836-1852` |
| 2b | only if step 2 found no switch, and the game is Doom: `Path=` lines of ini section `[Doom.DefaultDehacked]` | `d_main.cpp:3500-3514` |
| 3 | `DEHACKED` lumps in every later archive, in load order. **All are applied**, one after another | `d_main.cpp:3517`; `d_dehacked.cpp:3176-3205` |
| 4 | only if nothing has been applied and the player's `dehload` cvar is 1 or 2 (default 0): root files ending `.deh` or `.bex` inside the archives. 1 = all, 2 = the last one | `d_dehacked.cpp:3160-3170`, `d_dehacked.cpp:3207-3232` |
| 5 | pickup replacement classes are generated | `d_main.cpp:3520`; `d_dehacked.cpp:3748-3820` |

So a later patch overwrites the values an earlier one set, and a command-line patch is applied **before**
the lumps in the mods.

### 7.4 Against ZScript and DECORATE actors

- Patches run after every actor class exists (§4.2 steps 19, then 23-25). They write into class defaults
  and state tables.
- A `Thing` block addresses a class by its position in the DEHSUPP table, so it patches the **stock** class
  (`d_dehacked.cpp:1220-1230`). If a mod replaced that class with `replaces`, map spawns go to the
  replacement, and the patch is not seen there unless the replacement inherits from the stock class. By code
  reading.
- A patched pickup is turned into a generated class `DehackedPickupN` that replaces the original. If the
  original already had a replacement, the generated class hands on to it
  (`d_dehacked.cpp:3761-3817`).
- A patch that adds sounds (DSDHacked) locks out map-local SNDINFO lumps (`d_main.cpp:3522-3523`).

### 7.5 Packaging a DEHACKED-based mod

- **Inside a WAD or pk3:** name the lump `DEHACKED` (`dehacked.txt`, `dehacked.deh` in a pk3 root). It is
  applied with no switch.
- **As a loose `.deh` or `.bex`:** it must be named with `-deh` (or `-bex`). On the `-file` list it becomes a
  lump named after the file (§3.1), which is not `DEHACKED`, and is only applied if the player turned on
  `dehload`.
- Leading file names that end in `.deh` or `.bex` before the first switch are collected into `-deh` / `-bex`
  automatically (`d_main.cpp:2101-2102`).

```
qzdoom -iwad DOOM2.WAD -file mods/rs_classicmod.wad -deh mods/rs_classicmod.deh +logfile questzdoom.log
```

---

## 8. ACS libraries and `LOADACS`

`20_MAPS_LEVELS` §13 owns ACS. For packaging:

- Put compiled libraries (`.o`) in `acs/` in a pk3, or between `A_START` and `A_END` in a WAD
  (`filesystem.cpp:141`; `file_wad.cpp:174`).
- A root lump `LOADACS` lists library names, one per token. Every `LOADACS` lump in every archive is read,
  and each name is looked up by short name in the ACS namespace, newest copy
  (`p_acs.cpp:1923-1944`). A missing library prints "Could not find autoloaded ACS library" and loading
  goes on.
- Libraries are loaded again for every map (`maploader.cpp:3002`).
- Library names are short names: eight characters, so two mods with `acs/common.o` collide and the later
  one is used by both.
- There is no ACS compiler in the engine. Ship the object file; the `SCRIPTS` source lump is not read
  (§2.5).

---

## 9. On Quest specifically

### 9.1 Where things live on the headset

The launcher activity uses one folder, `/sdcard/QuestZDoom`, and the native code makes it the working
directory before the engine starts (`GLES3JNIActivity.java:81`, `GLES3JNIActivity.java:304`;
`QzDoom_OpenXR.cpp:768-772`, `QzDoom_OpenXR.cpp:249`). The app needs all-files storage access for it
(`GLES3JNIActivity.java:209-225`).

| Path under `/sdcard/QuestZDoom` | What | Written by | Citation |
|---|---|---|---|
| `commandline.txt` | the launch arguments | copied from the APK **only if missing** | `GLES3JNIActivity.java:271` |
| `profiles/commandline_<name>.txt` | six stock profiles (Doom, Doom 2, Harmony, Heretic, Hexen, Strife) | copied only if missing | `GLES3JNIActivity.java:288-293` |
| `res/qzdoom.pk3`, `res/game_support.pk3`, `res/lights.pk3`, `res/brightmaps.pk3` | base archives | **overwritten on every start** | `GLES3JNIActivity.java:280-283` |
| `mods/laser-sight-0.5.5-vr.pk3`, `mods/Ultimate-Cheat-Menu.zip` | the two bundled mods | **overwritten on every start** | `GLES3JNIActivity.java:285-286` |
| `mods/` | where player mods are expected | folder created on start | `GLES3JNIActivity.java:275` |
| `wads/` | IWADs | folder created on start | `GLES3JNIActivity.java:276` |
| `soundfonts/`, `fm_banks/` | music data | created; stock files copied if missing | `GLES3JNIActivity.java:277`, `GLES3JNIActivity.java:295-297` |
| `config/qzdoom.ini` | the ini (autoload sections, search paths, cvars) | the engine | `mobile/src/i_specialpaths_android.cpp:70-96`, `i_specialpaths_android.cpp:141-144` |
| `saves/`, `screenshots/`, `cache/` | saves, screenshots, node cache | the engine | `i_specialpaths_android.cpp:167-170`, `i_specialpaths_android.cpp:154-157`, `i_specialpaths_android.cpp:106-116` |

`mods/` and `wads/` are conventions backed by the ini defaults, not hard-wired paths. The file search list
defaults to `.`, `./mods`, `$DOOMWADDIR` and the data folders; the IWAD search list to `.`, `./wads`,
`$DOOMWADDIR` and the data folders (`gameconfigfile.cpp:216-242`). Both lists are only written when the
section is absent from the ini, and a player can edit them. Save paths and the ini are covered in
`23_SAVEGAMES` §10 and `24_CVARS` §4.2.

### 9.2 IWADs

- **The engine is not started at all** unless `wads/` holds at least one file
  (`GLES3JNIActivity.java:335-338`; `QzDoom_OpenXR.cpp:293-297`).
- Candidates are files in the IWAD search folders whose name is in the IWADINFO `Names` list (compared
  ignoring case), or that end in `.iwad`, `.ipk3`, `.ipk7` (`d_iwad.cpp:493-522`;
  `iwadinfo.txt:665-719`). Each is then identified by the lumps it holds (`d_iwad.cpp:532-550`,
  `d_iwad.cpp:352-397`).
- **`-iwad NAME`** is tried in each search folder, as typed and with `.wad`, `.pk3`, `.iwad`, `.ipk3`, `.ipk7`
  added when it has no extension (`d_iwad.cpp:601-637`; `src/common/utility/cmdlib.cpp:249-261`). The test is
  a plain "file exists" on the typed spelling (`d_iwad.cpp:623-627`). If it fails, `-iwad` is dropped
  silently and the automatic choice applies (`d_iwad.cpp:638-639`).
- **Automatic choice.** The found IWADs are put in the IWADINFO `Order` (`d_iwad.cpp:706-733`;
  `iwadinfo.txt:721-768`). The desktop picker dialog has no implementation for this build: the picker
  function returns the default index when it has no terminal, and the GTK branch is compiled out
  (`src/posix/nosdl/i_system.cpp:321-396`; `mobile/Android_src.mk:13`). So with several IWADs and no usable
  `-iwad`, the first one in `Order` (or the saved `defaultiwad`) is used. By code reading; confirm on device.
- The stock `commandline.txt` has **no** `-iwad` (`QuestZDoom:assets/commandline.txt:1`). The six profiles
  have one each (`QuestZDoom:assets/profiles/commandline_Doom.txt:1`).
- A mod's `GAMEINFO` `IWAD =` line is honoured only when there is no usable `-iwad` (§3.10).

### 9.3 How a mod gets loaded

**The command line.** Java reads `commandline.txt`, drops lines that start with `#`, joins the rest with
spaces and hands the text to native code (`GLES3JNIActivity.java:303-318`, `GLES3JNIActivity.java:338`).
Native code splits it on white space, with double quotes for names that contain spaces
(`QzDoom_OpenXR.cpp:136-184`), into an array of 255 pointers that the splitter does not bound-check
(`QzDoom_OpenXR.cpp:577-578`). Keep the line under 255 tokens. The engine's own `commandline.txt` reader is
compiled out on Android (`d_main.cpp:3780-3782`).

The stock line (`QuestZDoom:assets/commandline.txt:1`):

```
qzdoom -file mods/laser-sight-0.5.5-vr.pk3 -file mods/Ultimate-Cheat-Menu.zip +logfile questzdoom.log
```

To load a mod a player copies it to `/sdcard/QuestZDoom/mods/` and adds it to a `-file` switch:

```
qzdoom -iwad DOOM2.WAD -file mods/laser-sight-0.5.5-vr.pk3 mods/Ultimate-Cheat-Menu.zip mods/rs_assets.pk3 mods/rsmod.pk3 +logfile questzdoom.log
```

- Paths are relative to `/sdcard/QuestZDoom`. A bare `rsmod.pk3` also works, because `./mods` is on the
  search list (§4.1).
- Order on the line is load order. Put dependencies first.
- All `-file` switches are merged (§4.1), so one switch or several makes no difference.
- A `-file` name must exist as typed. A name that is not found in any search folder is dropped **without a
  message** and the engine carries on without it (`findfile.cpp:131-156`); the ignore-case retry in
  `D_AddFile` is never reached for it (§3.9). Check `questzdoom.log` for one `adding <file>, N lumps` line
  per archive (`filesystem.cpp:377`).

**Profiles (EXISTS).** A profile is a file named `commandline_<name>.txt` in a file-search folder, in the
program folder, or in `profiles/` (`src/menu/profiledef.cpp:32-64`, `profiledef.cpp:66-115`). If its first
line is `#TITLE <text>`, that text (up to 50 characters) is the menu label (`profiledef.cpp:47-56`); Java
skips that line as a comment. The Options menu has a row "Active profile" that opens
`CommandLineProfileMenu` (`wadsrc/static/menudef.txt:356-360`, `menudef.txt:393`), filled with one command
per profile (`doommenu.cpp:1047-1063`). Choosing one sets the `cmdlineprofile` cvar, which asks for a
restart (`profiledef.cpp:13-28`; `d_main.cpp:1261-1269`, `d_main.cpp:1283`). On this build the restart is an
app restart: the engine shuts down and calls the launcher's `reload` with the profile name
(`d_main.cpp:3931-3935`; `QzDoom_OpenXR.cpp:463-468`), and `reload` **copies the profile file over
`commandline.txt`** before relaunching (`GLES3JNIActivity.java:111-124`). `reload` only looks in
`/sdcard/QuestZDoom` and `/sdcard/QuestZDoom/profiles/` (`GLES3JNIActivity.java:113-114`), so a profile kept in
another file-search folder such as `mods/` is listed in the menu but picking it leaves `commandline.txt`
unchanged. The "No profile" entry has an empty name and copies nothing (`profiledef.cpp:70`;
`GLES3JNIActivity.java:112`).

So the supported way to ship "one tap to play my mod" is a profile file:

```
#TITLE RS Arcade (Doom 2)
qzdoom --supersampling 1.0 --msaa 1 -iwad DOOM2.WAD -file mods/laser-sight-0.5.5-vr.pk3 mods/Ultimate-Cheat-Menu.zip mods/rs_assets.pk3 mods/rsmod.pk3 +logfile questzdoom.log
```

saved as `/sdcard/QuestZDoom/profiles/commandline_RSArcade.txt`. Picking a profile overwrites whatever the
player had in `commandline.txt`.

**No per-file mod picker.** There is no menu that lists archives in `mods/` and toggles them (searches:
`grep -n -i "\-file\|mods" wadsrc/static/menudef.txt` and `grep -rn '"mods' src` find nothing). The profile
menu is the only in-headset selector. A separate launcher app is referred to in a commented-out check
(`GLES3JNIActivity.java:336-337`); it is not in either repository.

**Autoload from the ini (EXISTS).** `Path=` lines in `[Global.Autoload]` or a per-game section of
`config/qzdoom.ini` are loaded before the `-file` list (§4.1). A `GAMEINFO` in an autoloaded archive is
ignored (§3.10).

### 9.4 The two bundled mods

Both are on the stock command line and on every stock profile, and both archives are rewritten on every
start, so on a stock install they are always loaded, before anything the player appends. A player can remove
them from `commandline.txt`; the file is not rewritten (`GLES3JNIActivity.java:271`).

| Mod | Lump | What it registers | Citation |
|---|---|---|---|
| laser sight | `cvarinfo.txt` | 13 `user` cvars: `m8f_wm_ShowLaserSight`, `m8f_wm_TSChangeLaserColor`, and eleven named `m8f_ls_…` | `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:cvarinfo.txt:1-14` |
| | `keyconf.txt` | key section `LaserSight`; aliases `toggle_laser_sight`, `turn_laser_sight_on`, `turn_laser_sight_off`; one Controls row | `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:keyconf.txt:1-7` |
| | `mapinfo.txt` | event handler `m8f_ls_EventHandler` | `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:mapinfo.txt:1-4` |
| | `zscript.zs` | `version "3.0.0"`; includes three files from `zscript/`; classes `m8f_ls_EventHandler`, `m8f_ls_Settings`, `m8f_ls_PuffBase`, `m8f_ls_InvisiblePuff`, `m8f_ls_LaserPuff` | `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript.zs:1-5`; `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript/m8f_ls_event_handler.zs:16`, `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript/m8f_ls_settings.zs:16`, `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:zscript/m8f_ls_laser.zs:16-47` |
| | `menudef.txt` | option values `m8f_ls_UpdatePeriodOptions`; menu `m8f_ls_Options`; an entry added to `OptionsMenu` | `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:menudef.txt:1-9`, `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:menudef.txt:44` |
| | `language.enu` | labels `M8F_LS_…`, header `[enu default]` | `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:language.enu:1-5` |
| | `textures.txt`, `sprites/WDOTA0.png` | sprite textures `WDO0A0`, `WDO1A0` … built from `WDOTA0` | `QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:textures.txt:1-9` |
| cheat menu | `Menudef.txt` | a submenu appended to `OptionsMenu`; 34 option menus named `cheat_Options_…` | `QuestZDoom:assets/mods/Ultimate-Cheat-Menu.zip:Menudef.txt:15-19`, `QuestZDoom:assets/mods/Ultimate-Cheat-Menu.zip:Menudef.txt:31` |

**For your mod:** do not use the prefixes `m8f_`, `M8F_LS_`, `cheat_Options_`, the sprite names `WDO0`,
`WDO1`, `WDOT`, or the alias names above. A cvar with one of those thirteen names in your CVARINFO stops the
start-up (§10).

### 9.5 Base archives cannot be patched in place (WALL)

The four `res/` archives are copied out of the APK with the force flag on every start
(`GLES3JNIActivity.java:280-283`, `GLES3JNIActivity.java:341-351`). An edited copy lasts until the next
launch. To change base content, ship a later archive and use the override rules of §3.8. The shipped
archives are build outputs of `wadsrc/`, `wadsrc_extra/`, `wadsrc_lights/` and `wadsrc_bm/`; the binaries
themselves were not opened for this report.

### 9.6 Limits

| Limit | Value | Citation |
|---|---|---|
| Command line tokens | under 255 | `QzDoom_OpenXR.cpp:577-578` |
| One lump | under 2 GB | `file_zip.cpp:282-288`; `file_directory.cpp:126-130` |
| Zip archive | end record below 4 GB; 65535 entries without zip64 | `file_zip.cpp:61-67`, `file_zip.cpp:159` |
| Archives loaded at once | the per-lump archive number is 16-bit | `filesystem.cpp:98` |
| Open files | each loaded archive keeps its reader for the session | `resourcefile.cpp:207-211` |
| Shareware IWAD | no `-file`, no autoload | `d_main.cpp:3873-3876`, `d_main.cpp:2147` |

Android's own per-process file handle limit is not in the source (see "Not settled" 3).

---

## 10. What breaks when two mods define the same thing

| Clash | Result | Citation |
|---|---|---|
| Two ZScript classes with one name | compile error "Class name … already exists"; the load stops | `src/common/scripting/frontend/zcc_compile.cpp:907`; `thingdef.cpp:434-438` |
| Two DECORATE actors with one name, or DECORATE against ZScript | the DECORATE one is renamed `Name@file` with a warning (an error under `strictdecorate`) | `thingdef_parse.cpp:91-108` |
| Two CVARINFO entries with one name, or one that matches an engine cvar | script error "cvar '…' already exists"; the load stops | `d_main.cpp:1776-1779` |
| Two `replaces` for one class | the one parsed last wins. Every ZSCRIPT lump is parsed before any DECORATE lump, so a DECORATE `replaces` beats a ZScript one whatever the archive order | `info.cpp:454-458`; `src/scripting/zscript/zcc_compile_doom.cpp:874`; `thingdef_parse.cpp:1128`; `thingdef.cpp:458-461` |
| Same include path in two mods (`zscript/weapons.zs`) | both mods get the newer file | `filesystem.cpp:797-801`; `zcc_parser.cpp:485` |
| Same MENUDEF menu name | the later one replaces the earlier. If the earlier is `protected` and both are option menus, the new items are appended under a divider instead; a protected list menu cannot be replaced ("Cannot replace protected menu") | `menudef.cpp:715-760`; the engine's `OptionsMenu` is protected at `menudef.txt:362` |
| Same sound, texture, sprite or graphic name | the later archive's file | §3.8 |
| Same sprite prefix, different frames | frames from both mods mix, one lump per frame name | `texturemanager.cpp:577-585` |
| Same folder font | the newest archive's folder, whole | `filesystem.cpp:1199-1215` |
| Two `SBARINFO` lumps, or `SBARINFO` against a ZScript status bar class | all `SBARINFO` lumps are parsed into one script; the bar used is decided by which came last: the newest `SBARINFO`'s archive against the archive of the MAPINFO status bar class | `sbarinfo.cpp:459-470`; `shared_sbar.cpp:321-329` |
| Two `GAMEINFO` lumps | only the last on the `-file` list is read | `d_main.cpp:2059-2068` |
| Two `LMACROS` lumps | only the last has any effect | `stringtable.cpp:166` |
| Two DEHACKED patches | both applied, the later over the earlier | `d_dehacked.cpp:3176-3205` |
| Two ACS libraries with one 8-character name | the later is loaded for both | `p_acs.cpp:1933` |
| Two event handlers | both run; order rules are in `15_EVENTS` §3.3 | |
| Same LANGUAGE label | the later archive wins if it used a `default` header; otherwise it depends on the tables (§5.5) | `stringtable.cpp:380-383` |

---

## 11. Netplay and save games

- **Strings are local.** The `language` cvar is a local, archived setting (`i_interface.cpp:39`) and the
  gender form shown is the local player's (`d_main.cpp:1284`). `StringTable.Localize` can return different
  text on each machine. Never let play code branch on a localised string; compare labels, not text.
- **Load order is part of the game state.** Class lists, replacement chains and editor numbers all depend on
  the order in §4.1. What a netgame checks about the file list was not traced for this report: see
  `22_NETPLAY_SYNC` §2.1.
- **Saves and the archive list.** What the loader compares when a save is opened is in `23_SAVEGAMES` §8.1.
  Renaming or reordering archives is one of the changes that section covers.
- On the first tic after a load no frame has rendered yet. Nothing in this report reads VR fields, so that
  rule has no further effect here.

---

## 12. Quest standalone cost (from the code, not measured)

| Work | When | Scales with | Cost | Citation |
|---|---|---|---|---|
| Copy four base archives and two mods out of the APK, 1 KB at a time | every app start, before the engine | size of the base archives (fixed) | M | `GLES3JNIActivity.java:280-286`, `GLES3JNIActivity.java:388-397` |
| Open every `-file` archive once just to look for `GAMEINFO`, then again for real | start | number of archives and entries | S-M | `d_main.cpp:2060`; `d_main.cpp:3315` |
| Sort entries, apply filters | each open of a zip, 7z or folder | entry count | S | `resourcefile.cpp:357-409` |
| Read an embedded WAD whole into memory | each open, so twice at start | size of the embedded WAD | M-L | `filesystem.cpp:398`; `resourcefile.cpp:694-699` |
| 7z: extract the first file on open; extract each lump whole through one locked decoder | start and every read | lump size | M | `file_7z.cpp:279-290`, `file_7z.cpp:317-329` |
| Texture scan: one texture object per sprite, patch, flat and `textures/` entry; in WADs, every other global lump is probed as a possible image | start | number of graphics; WAD lump count | M | `texturemanager.cpp:565-597`, `texturemanager.cpp:960-1036` |
| Compile every `ZSCRIPT` lump and all DECORATE; no cache between runs | every start | script size | M-L | `thingdef.cpp:420-446`, `thingdef.cpp:448-464`; JIT status in `14_ZSCRIPT_LANGUAGE` §15.4 |
| Parse LANGUAGE twice for the base archives | start | fixed | S | `d_iwad.cpp:333`; `d_main.cpp:3362` |
| Reload `LOADACS` libraries, map-local SNDINFO | every map | library size | S | `maploader.cpp:3002`; `s_doomsound.cpp:288-301` |
| Read from a folder "archive" | every lump read opens the file | — | S | `file_directory.cpp:173-188` |

Practical reading: a big mod pays at start for its script and its graphic count, not for its megabytes.
Deflate-compressed zips are decompressed lump by lump on access (`resourcefile.cpp:702-711`).

---

## 13. Packaging checklist for a QZD 17.3 mod

Every line cites the code that makes it true.

1. **Use a zip (`.pk3`) with stored or deflate entries. No encryption, no split archives, no PPMd or
   Deflate64.** (`file_zip.cpp:244-264`, `file_zip.cpp:152-157`)
2. **Zip the contents, not a wrapping folder.** The wrapper is only stripped under conditions
   (`resourcefile.cpp:419-483`).
3. **Definition lumps go in the archive root.** A sub-folder hides them (`filesystem.cpp:147-150`,
   `filesystem.cpp:910`).
4. **Keep everything else out of the root, and never start a root file's name with a lump name.**
   `decorate_old.txt` is a DECORATE lump (`filesystem.cpp:168-172`).
5. **Put included files in a folder with your own prefix** (`zscript/rs/…`, `decorate/rs/…`). Includes resolve
   across all archives, newest first (`zcc_parser.cpp:485`; `sc_man.cpp:125-133`).
6. **Do not reuse an engine include path.** Shadowing one is fatal (`zcc_parser.cpp:492-497`;
   `thingdef_parse.cpp:1283-1290`).
7. **Images go in `sprites/`, `graphics/`, `textures/`, `patches/`, `flats/` or your own folder, never the
   root** (`texturemanager.cpp:971-974`, `texturemanager.cpp:246-248`).
8. **Keep the first eight characters of file names unique inside each mapped folder**, or address files by
   full path (`filesystem.cpp:168-172`).
9. **Prefix every class, cvar, menu, sound, sprite and LANGUAGE label** (`RS…`). Duplicate ZScript classes
   and duplicate cvars stop the start-up (`zcc_compile.cpp:907`; `d_main.cpp:1776-1779`). Stay clear of the
   bundled mods' names (§9.4).
10. **Per-game files go in `filter/<name>/` and mirror the root exactly.** Check the name against §3.6; a
    wrong name deletes the files silently (`resourcefile.cpp:549-562`).
11. **Do not ship `DEFCVARS`, `DEHSUPP`, `engine/commonbinds.txt`, or a copy of a base MAPINFO**
    (`d_defcvars.cpp:49-54`; `d_dehacked.cpp:3436-3440`; `c_bind.cpp:746-752`; `g_mapinfo.cpp:2699-2704`).
12. **If you ship `lmacros.csv`, include the engine's rows** (`stringtable.cpp:166`).
13. **LANGUAGE: use a `[enu default]` header (or a `default` column) for your base strings** so they show
    in every language and override older definitions (`stringtable.cpp:319-324`, `stringtable.cpp:380-383`).
14. **A DEHACKED patch inside the archive must be named `DEHACKED`; a loose patch needs `-deh`**
    (`d_dehacked.cpp:3176`; `d_main.cpp:3500`).
15. **Maps: `maps/<name>.wad`, one map per file, or a WAD in the root for a classic map set**
    (`p_openmap.cpp:141-145`; `resourcefile.cpp:116-124`).
16. **Compiled ACS goes in `acs/` and is listed in `LOADACS`** (`filesystem.cpp:141`; `p_acs.cpp:1928-1933`).
17. **If you need `lights.pk3` or `brightmaps.pk3`, say so in `GAMEINFO`** (`LOADLIGHTS = 1`); they are not
    loaded by default (`d_main.cpp:2006-2015`, `d_main.cpp:2127-2138`, `d_main.cpp:306-307`).
18. **Dependencies: list them in `GAMEINFO` `LOAD`, or tell the player the order.** `LOAD` files load before
    the whole `-file` list (`d_main.cpp:1940-1968`). Give the path from `/sdcard/QuestZDoom`
    (`mods/rs_assets.pk3`); a bare name is not looked for in `mods/` (§3.10).
19. **Do not rely on `GAMEINFO` `IWAD` on Quest**: the stock profiles pass `-iwad`, which wins
    (`d_iwad.cpp:679-704`; `QuestZDoom:assets/profiles/commandline_Doom.txt:1`).
20. **Ship a profile file** `commandline_<name>.txt` with a `#TITLE` line, and tell the player to put it in
    `/sdcard/QuestZDoom/profiles/` (`profiledef.cpp:32-64`; `GLES3JNIActivity.java:111-115`).
21. **Tell the player the file goes in `/sdcard/QuestZDoom/mods/`** and that the log is
    `questzdoom.log` (`gameconfigfile.cpp:231-236`; `QuestZDoom:assets/commandline.txt:1`).
22. **Run with `strictdecorate` and read the log for yellow and red lines before release.** A `-file` archive
    that is not found leaves no message at all: check that the log has an `adding <file>, N lumps` line for
    each one (`findfile.cpp:131-156`; `src/common/filesystem/source/filesystem.cpp:377`).

---

## 14. Start-up messages a modder sees, and what they mean

| Message (as printed) | Meaning | Printed at |
|---|---|---|
| (no message) | a `-file` or ini autoload name was not found in any search folder: it is tried as a wildcard and, with no match, dropped silently. Look for the missing `adding <file>, N lumps` line | `findfile.cpp:131-156`; `filesystem.cpp:377` |
| `Can't open directory '<name>'` | a `GAMEINFO` `LOAD` name without a folder that is not in `/sdcard/QuestZDoom` (the ignore-case retry treats the whole name as a folder). A `LOAD` name whose folder exists but whose file does not prints nothing. The engine continues without it. The `Can't find '<file>'` line at `findfile.cpp:111` is not reached for these on this build | `findfile.cpp:97-101` |
| `<file>: File or Directory not found` | the path vanished between the search and the open | `filesystem.cpp:343` |
| `<file>: ZIP file corrupt!` | no end-of-directory record (truncated upload, or over 4 GB) | `file_zip.cpp:139` |
| `<file>: '<entry>' uses an unsupported compression algorithm (#n).` | entry skipped; re-zip with deflate | `file_zip.cpp:253` |
| `<file>: '<entry>' is encrypted. Encryption is not supported.` | entry skipped | `file_zip.cpp:261` |
| `<file>: Multipart Zip files are not supported.` | whole archive refused | `file_zip.cpp:155` |
| `<file>: unsupported 7z/LZMA file!` | 7z method the decoder lacks | `file_7z.cpp:287` |
| `<wad>: The maps will not be loaded because it has a skin.` | an `S_SKIN` lump moved every lump of the WAD into a private namespace | `file_wad.cpp:395` |
| `You cannot -file with the shareware version. Register!` | shareware IWAD plus any mod | `d_main.cpp:3875` |
| `Cannot find a game IWAD (doom.wad, doom2.wad, heretic.wad, etc.).` | nothing in the IWAD search folders identified as an IWAD | `d_iwad.cpp:738` |
| `Script error, "<lump>" line N: cvar '<name>' already exists` | CVARINFO name clash (another mod, a bundled mod, or the engine) | `d_main.cpp:1778`; format `sc_man.cpp:1100` |
| `Cannot load DEFCVARS from a wadfile!` | a mod shipped `DEFCVARS`; it is ignored | `d_defcvars.cpp:52` |
| `Script error, "LANGUAGE" line N: The language code must be 2 or 3 characters long.` | bad `[header]` in a classic LANGUAGE lump | `stringtable.cpp:327` |
| `Script error, "LANGUAGE" line N: Found a string without a language specified.` | text before the first `[header]`; also what a CSV gets if its first cell is not `default` or `identifier` | `stringtable.cpp:352` |
| `Warning: ZScript version mismatch. a.b.c required but only x.y.z supported.` | the `version` line asks for more than 4.14.2. A warning; later errors are the real problem | `zcc_parser.cpp:471` |
| `Include script lump <path> not found` | a ZScript `#include` path does not exist in any archive | `zcc_parser.cpp:488` |
| `File <archive> is overriding core lump <path>.` | a mod file has the same path as an engine include, base MAPINFO or `commonbinds.txt`. Fatal | `zcc_parser.cpp:495`; `thingdef_parse.cpp:1288`; `g_mapinfo.cpp:2702`; `c_bind.cpp:750` |
| `N errors, M warnings while compiling <archive>:<lump>` | ZScript compile failed; the lines above it say where | `thingdef.cpp:437` |
| `Class name <X> already exists` | two ZScript classes share a name (often two mods) | `zcc_compile.cpp:907` |
| `Could not find script lump '<path>'` | a DECORATE `#include` (or another scanner include) is missing. Fatal | `sc_man.cpp:130` |
| `Tried to define class '<X>' more than once. Renaming class to '<X>@<file>'` | duplicate DECORATE actor; a warning unless `strictdecorate` | `thingdef_parse.cpp:107` |
| `Parent type '<P>' not found in <X>` | DECORATE parent missing, or it is a DECORATE-only parent used before it exists | `thingdef_parse.cpp:1023` |
| `Parent class <P> of <X> not accessible to DECORATE` | the ZScript parent is version-gated above 2.0 | `thingdef_parse.cpp:76` |
| `Replaced type '<R>' not found for <X>` | `replaces` names a class that does not exist; the actor still loads | `thingdef_parse.cpp:1130` |
| `'<prop>' is an unknown actor property` | DECORATE property typo. Fatal | `thingdef_parse.cpp:990` |
| `N errors while parsing scripts` | DECORATE (or function bodies) had hard errors | `thingdef.cpp:470-474` |
| `Lump '<path>' not found` | an include in GLDEFS, TEXTURES, SBARINFO or a translator | `gldefs.cpp:2017`; `texturemanager.cpp:860`; `sbarinfo.cpp:488`; `parsecontext.cpp:321` |
| `Unknown patch '<P>' in texture '<T>'` | a TEXTURES block names a graphic that does not exist | `src/common/textures/multipatchtexturebuilder.cpp:812-813` |
| `R_InstallSprite: Sprite <S> frame <F> is missing rotations` | a sprite has some but not all rotations. Fatal | `sprites.cpp:257` |
| `You cannot use clearepisodes in a MAPINFO if you do not define any new episodes after it.` | MAPINFO left no episodes. Fatal | `g_mapinfo.cpp:2753` |
| `No player classes defined` | KEYCONF or MAPINFO cleared the player classes and added none. Fatal | `d_main.cpp:3474` |
| `Cannot replace protected menu <M>.` | a mod redefined a protected list menu | `menudef.cpp:726` |
| `Warning: DEHSUPP no longer supported. DEHACKED patch disabled.` | a mod shipped `DEHSUPP`; no patch is applied | `d_dehacked.cpp:3438` |
| `"<file>" is an old and unsupported DeHackEd patch` | patch format below 2.3 | `d_dehacked.cpp:3302` |
| `Could not open DeHackEd patch "<file>"` | `-deh` name not found as a file or lump | `d_dehacked.cpp:3286` |
| `Could not find autoloaded ACS library <name>` | `LOADACS` names a library that is not in `acs/` | `p_acs.cpp:1940` |

---

## The walls (what needs an engine change)

| Wall | Missing piece | Best stock workaround |
|---|---|---|
| Definition lump in a sub-folder | `FindLump` only returns global-namespace lumps, and only root files get that namespace (`filesystem.cpp:910`, `filesystem.cpp:147-150`) | keep one small root lump that `#include`s the rest (ZSCRIPT, DECORATE, TEXTURES, GLDEFS, MODELDEF, MAPINFO, SBARINFO accept includes: §2.3) |
| Include for SNDINFO, LANGUAGE, MENUDEF, CVARINFO, KEYCONF, ANIMDEFS, DECALDEF | no include call in those parsers (the full-path lookup list in §2.3 is complete) | several root files with different extensions: `sndinfo.weapons`, `sndinfo.monsters` (§3.3) |
| Filter by engine version, or by "is this QuestZDoom" | the filter name list is game and IWAD only (`d_main.cpp:3275-3295`) | test in ZScript at run time; version rules in `14_ZSCRIPT_LANGUAGE` §2 |
| pk3 inside pk3 | only `.wad` is embedded (`resourcefile.cpp:116-131`) | `GAMEINFO` `LOAD`, or a WAD |
| Encrypted or split zips, PPMd, Deflate64 | method list at `file_zip.cpp:244-264` | re-zip |
| Lump over 2 GB | 32-bit sizes (`file_zip.cpp:282-288`) | split the asset |
| Shipping `DEFCVARS` | refused past the IWAD (`d_defcvars.cpp:49-54`) | CVARINFO defaults; `+set` in a profile file (§9.3) |
| Replacing `DEHSUPP` | must be in archive 0 (`d_dehacked.cpp:3436-3440`) | none |
| Shadowing an engine script include, base MAPINFO, `commonbinds.txt` | fatal checks (§3.8) | `replaces`, a later MAPINFO, KEYCONF |
| Replacing the console font file or the main shader files | read from archive 0 only (`v_font.cpp:874`; `gl_shader.cpp:385-388`) | none |
| Strings at run time (add, change, other language, list) | the script struct has one function (`base.zs:849-852`) | keep text in LANGUAGE; build variants with `String.Format` |
| A second `LMACROS` that adds to the first | each lump clears the table (`stringtable.cpp:166`) | copy the engine's rows |
| Member access in DECORATE expressions | compiled out (`thingdef_exp.cpp:347-375`) | move the actor to ZScript |
| ZScript class that inherits from a DECORATE class | parse order (`thingdef.cpp:458-461`) | move the base to ZScript |
| Patching the base archives or bundled mods on the headset | re-copied on every start (`GLES3JNIActivity.java:280-286`) | a later archive |
| A mod picker in the headset that toggles single files | no such menu (§9.3) | profile files |
| Making a mod load without the player editing a file | the launcher reads only `commandline.txt`, and profiles must be chosen (§9.3) | ship a profile file and instructions |
| ACS source compiled on the device | no compiler; `SCRIPTS` is not read (§2.5) | ship the object file |

## Not settled

1. **Does `/sdcard` ignore case on the headset?** It decides whether `-iwad DOOM2.WAD` finds `doom2.wad`
   (§9.2: that path has no case fallback), whether a `-file` name typed in the wrong case is found (§9.3:
   it is dropped silently if not) and whether two files that differ only by case can coexist in
   `mods/`. Neither repository says. Test: put `doom2.wad` (lower case) alone in `wads/`, start the stock
   "Doom 2" profile, read `questzdoom.log` for the identified IWAD.
2. **Which IWAD starts when `wads/` has several and the command line has no `-iwad`?** §9.2 says the first
   in the IWADINFO `Order`, from reading `I_PickIWad` in `src/posix/nosdl/i_system.cpp:321-396`. It depends
   on `isatty` being false for the app's standard input. Test: two IWADs, stock `commandline.txt`, read the
   log.
3. **Android's open-file limit** against a long `-file` list (one reader per archive, §9.6). Test: a profile
   with 100 small archives.
4. **Start-up time by mod size.** §12 is from code. Test: time to title with (a) no mods, (b) 5,000 sprites,
   (c) 50,000 lines of ZScript, (d) a 200 MB embedded WAD.
5. **A CSV LANGUAGE row shorter than its header** (§5.3). The code indexes without a length check; whether
   that crashes or reads empty depends on the array class. Test on desktop with a short row.
6. **`S_SKIN` in a pk3.** The private-namespace logic is in the WAD reader only (`file_wad.cpp:349-375`).
   What a root `s_skin.txt` in a pk3 does was not traced.
7. **The `replaces` tie between DECORATE and ZScript** (§10) is by code reading of the parse order. Test: one
   ZScript and one DECORATE class that replace `Zombieman`, in either archive order; see which spawns.
8. **A DEHACKED `Thing` patch when a mod replaced that actor** (§7.4). By code reading. Test with a classic
   patch plus a small `replaces` mod.
9. **Formats of `TEAMINFO`, `BOTSUPP`, `SPROFS`, `TEXTCOLO`, `SECRETS`, `FSGLOBAL`.** Their entry points and
    merge rules are in §2; their keywords were not read for this report and no other report lists them
    (`TEXTCOLO` should land in `19_HUD_UI`).
10. **The shipped `.pk3` binaries.** All statements about base archive contents are by source: the archives
    are built from the `wadsrc*` folders, and the binaries in the APK were not opened.

## Conflicts with other reports

1. **`14_ZSCRIPT_LANGUAGE` §16.1** says "DECORATE errors are warnings unless the `strictdecorate` cvar is
   on" and cites `thingdef.cpp:460` and `vmbuilder.cpp:42`. The source is narrower: only messages raised as
   optional errors are downgraded (`sc_man.cpp:1292-1295`). Hard errors in DECORATE still count and stop the
   load at `thingdef.cpp:466-476`, and `ScriptError` stops at once (`sc_man.cpp:1093-1101`). §6.5 here has
   the split.
2. **`24_CVARS` §4.2** says the two bundled mod archives "are not in the checkout, so which cvars, menus and
   key sections their own lumps add is not settled". They are unpacked now; §9.4 lists what they register.
   The same section says `commandline.txt` is copied only when missing and the mods are re-copied on every
   start, which matches §9.1.
3. **`COVERAGE.md` row 17 and the task wording** treat `language.def` as a third LANGUAGE format tied to
   `lmacros.csv`. At this tag `language.def` is a classic-format file (`wadsrc/static/language.def:1`); the
   format is chosen by content (`stringtable.cpp:191-192`), and macros are a separate `LMACROS` lump
   (`stringtable.cpp:56`). §5.1.
4. **`_BASELINE_FACTS.md`**: nothing in this report contradicts it.
5. **`12_MODEL_LOOKS` §1 fact 6** says `gl_lights` defaults false, so dynamic lights need the player's
   switch. This report adds a second gate it does not mention: the light **definitions** in `lights.pk3`
   are not loaded by default either (`d_main.cpp:2127-2132`, `d_main.cpp:307`). Not a contradiction; a mod
   that defines its own lights in its own GLDEFS is unaffected.
