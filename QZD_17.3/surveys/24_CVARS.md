# 24 — CVars: defining, reading, writing and reacting to settings

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every `path:line` is repo-relative at that tag.

**The question:** on a stock QZD 17.3 install, how does a mod define, read, write and react to settings,
and which engine settings can it read or change?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works, but through a side door with a cost) or **WALL** (the engine cannot do it;
the missing piece is named). Cost is **S / M / L** for Quest standalone.

**Two repositories are cited.** Unprefixed paths are the engine repo. Paths that start with
`QuestZDoom:` are the Quest wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3`, whose
engine submodule is pinned to this engine tag. It holds the Quest input layer, the app entry point and
the Java activity. `VID` below stands for `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp`.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour
claims say "by code reading" where the code path is long enough that a device test is worth doing.

Related reports: `12_MODEL_LOOKS.md` (what the render switches turn off, post-process uniforms bound to
cvars), `00_CAPABILITIES.md` §1.2b and §1.7 (VR cvar defaults that shape movement), `_BASELINE_FACTS.md` §5
(the short VR cvar list this report replaces with a full one). Menus are only sketched here; the menu
report owns MENUDEF.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Define mod settings in CVARINFO (`int float bool string color`) | EXISTS | S | §3 |
| 2 | Per-player synced setting (`user`) | EXISTS | S | §3, §5 |
| 3 | Game-wide synced setting (`server`), saved in save games | EXISTS | S | §3, §4 |
| 4 | Local-only setting that never enters saves or the network (`nosave`) | EXISTS | S | §3 |
| 5 | Setting kept in the config file between sessions | EXISTS (written at clean exit, or on `CVar.SaveConfig()`) | S | §4 |
| 6 | Read any non-user cvar by bare name in ZScript or DECORATE | EXISTS | S | §5.1 |
| 7 | Read a player's own value of a `user` cvar in play code | EXISTS (`CVar.GetCVar(name, player)`) | S | §5.2 |
| 8 | Read engine cvars (`vr_*`, `gl_*`, `sv_*`) from script | EXISTS | S | §5, §10-§12 |
| 9 | Write a mod cvar from ZScript, any scope | EXISTS (with netplay rules) | S | §6 |
| 10 | Write an engine cvar from ZScript play or HUD code | **WALL** (VM abort) | — | §6.1 |
| 11 | Write an engine cvar from a menu item the player operates | EXISTS (MENUDEF `Option`, `Slider`, ...) | S | §6.3, §8 |
| 12 | Write an engine cvar from a mod's own Menu class while it handles an input event | HACK | S | §6.3 |
| 13 | Write an engine cvar from a KEYCONF alias the player triggers | HACK (value is not saved to the config) | S | §8 |
| 14 | Change engine cvar **defaults** from a mod (DEFCVARS) | **WALL** | — | §8.5 |
| 15 | Be called when a mod cvar changes, and clamp or replace the value (`handlerClass`) | EXISTS (for a `user` cvar the per-player copy is not clamped, §7.1) | S | §7 |
| 16 | Be called when an **engine** cvar changes | **WALL** (poll it) | — | §7.4 |
| 17 | ACS `GetCVar` / `SetCVar` / `GetUserCVar` / `SetUserCVar` (+ string forms) | EXISTS; sets are mod cvars only | S | §5.4 |
| 18 | ACS `ConsoleCommand` | **WALL** (prints an error) | — | §8.4 |
| 19 | Run a console command from ZScript play or HUD code | **WALL** | — | §8.4 |
| 20 | Run a console command from a MENUDEF item (`Command`, `SafeCommand`) | EXISTS | S | §8.2 |
| 21 | Add a mod option to the stock VR Options menu | EXISTS (`AddOptionMenu "VROptionsMenu"`) | S | §15 |
| 22 | Cheat-protected mod cvar (`cheat`) | EXISTS, console path only | S | §9 |
| 23 | Force every player to the same value of an engine client cvar in netplay | **WALL** | — | §13 |

---

## 1. Ten facts that shape the whole area

1. **A CVARINFO cvar is always `CVAR_MOD|CVAR_ARCHIVE` plus exactly one scope.** The parser starts from
   those two flags (`src/d_main.cpp:1686`) and rejects a definition without `server`, `user` or `nosave`,
   or with both `server` and `user` (`d_main.cpp:1744-1748`).
2. **`nosave` is not a modifier, it is a third scope.** It sets `CVAR_CONFIG_ONLY` (`d_main.cpp:1714-1717`)
   and then strips `server` and `user` (`d_main.cpp:1735-1739`). A `server nosave` cvar is a plain local
   cvar: not sent on the network, not written to saves.
3. **ZScript may write mod cvars from anywhere, and engine cvars only inside a menu event.** The three
   setters and `ResetToDefault` abort the VM for a cvar without `CVAR_MOD` unless `DMenu::InMenu` is
   non-zero (`src/common/scripting/interface/vmnatives.cpp:951-957`, `:984-990`, `:1018-1024`, `:1057-1063`).
   `InMenu` is raised only around a Menu's `OnUIEvent`, `OnInputEvent` and `MenuEvent`
   (`src/common/menu/menu.cpp:287-289`, `:301-303`, `:323-325`).
4. **A `server` cvar write is a network command, not an assignment.** `SetGenericRep` hands the write to
   `D_SendServerInfoChange` (`src/common/console/c_cvars.cpp:301-304`), which queues `DEM_SINFCHANGED`
   and returns (`src/d_netinfo.cpp:654-679`). The value changes when that command is run from the tic
   stream (`src/d_net.cpp:2270-2272`; `d_netinfo.cpp:578-622`). Reading it back on the next line gives the
   old value. This is also true in single player: the only bypass is startup, demo playback and save
   loading (`d_netinfo.cpp:656`).
5. **A `user` cvar exists twice.** The named cvar holds the local machine's value. Each player also has a
   nameless shadow copy in `players[n].userinfo`, created with only the `CVAR_MOD` flag
   (`d_netinfo.cpp:441-476`, flags at `:464`). Changing the named cvar queues `DEM_UINFCHANGED`
   (`c_cvars.cpp:266-267`; `d_netinfo.cpp:545-576`); the shadow is updated when that command runs
   (`d_net.cpp:2266-2268`; `d_netinfo.cpp:909-922`). **Play code must read the shadow.**
6. **Bare identifiers are resolved to cvars by the compiler, last of all.** After locals, members and
   globals fail, `FxIdentifier::Resolve` looks the name up with `FindCVar`
   (`src/common/scripting/backend/codegen.cpp:6839-6849`). A `user` cvar is a compile error there
   (`codegen.cpp:6841-6846`). The generated code reads the cvar's memory directly
   (`codegen.cpp:7449-7507`); there is no write form (`src/common/scripting/backend/codegen.h:1460-1467`).
7. **Loading a save overwrites the player's current `server` cvars.** Saves store every `CVAR_SERVERINFO`
   cvar that is not `NOSAVE`, `IGNORE` or `CONFIG_ONLY` (`src/g_game.cpp:2572`, `:2085-2104`) and loading
   sets them back (`g_game.cpp:2274`, `:2108-2124`). `user` cvars are written into the save too
   (`src/playsim/p_user.cpp:1744`), but for a human player the current userinfo is kept on load
   (`src/p_saveg.cpp:857-859`).
8. **The config file is written only on a clean exit, a restart, `writeini`, `openconfig`, or
   `CVar.SaveConfig()`.** Call sites: `d_main.cpp:2345`, `d_main.cpp:4016`, `src/m_misc.cpp:303-306`,
   `m_misc.cpp:316-320`, `m_misc.cpp:717-721`.
   On Quest the in-game `quit` passes through the first one, but an app closed by the system does not
   (§4.2).
9. **Mod change callbacks exist in this version.** `handlerClass("ClassName")` in CVARINFO
   (`d_main.cpp:1718-1725`) backs the cvar with a ZScript object whose `ModifyValue` runs on every set
   and returns the value to store (`wadsrc/static/zscript/engine/base.zs:714-737`;
   `c_cvars.cpp:1879-1890`).
10. **Every `vr_*` cvar is a local client cvar.** None has `CVAR_SERVERINFO` or `CVAR_USERINFO` (§10).
    The stock player code still reads two of them in the playsim
    (`wadsrc/static/zscript/actors/player/player.zs:1374`, `:1385`). In a netgame the peers can differ.

---

## 2. The full surface

### 2.1 CVARINFO keywords

Produced by reading `ParseCVarInfo` (`src/d_main.cpp:1671-1826`) top to bottom. Re-run:
`grep -n 'stricmp(sc.String\|TK_' src/d_main.cpp | sed -n 1,20p`.

Grammar: `<attributes...> <type> <name> [= <default>];` The scanner is in C mode (`d_main.cpp:1679`), so
`//` and `/* */` comments work and a `;` is required (`d_main.cpp:1816`). All CVARINFO lumps are read
(`d_main.cpp:1676`).

| Keyword | Effect | Line |
|---|---|---|
| `server` | adds `CVAR_SERVERINFO` | `d_main.cpp:1694-1697` |
| `user` | adds `CVAR_USERINFO` | `d_main.cpp:1698-1701` |
| `nosave` | adds `CVAR_CONFIG_ONLY`; `server` and `user` are then removed | `d_main.cpp:1714-1717`, `:1735-1739` |
| `noarchive` | removes `CVAR_ARCHIVE` (not written to the config file) | `d_main.cpp:1702-1705` |
| `cheat` | adds `CVAR_CHEAT` | `d_main.cpp:1706-1709` |
| `latch` | adds `CVAR_LATCH` | `d_main.cpp:1710-1713` |
| `handlerClass("Name")` | the cvar is created by `C_CreateZSCustomCVar` with that class | `d_main.cpp:1718-1725`, `:1808` |
| any other identifier | fatal `Unknown cvar attribute` | `d_main.cpp:1726-1729` |
| `bool` | `CVAR_Bool`; default must be `true` or `false` | `d_main.cpp:1750-1753`, `:1786-1792` |
| `int` | `CVAR_Int`; default is a number | `d_main.cpp:1754-1757`, `:1793-1796` |
| `float` | `CVAR_Float`; default is a float | `d_main.cpp:1758-1761`, `:1797-1800` |
| `color` | `CVAR_Color`; default is a string | `d_main.cpp:1762-1765`, `:1801-1804` |
| `string` | `CVAR_String`; default is a string | `d_main.cpp:1766-1769`, `:1801-1804` |
| `= value` | optional; stored with `SetGenericRepDefault` | `d_main.cpp:1782`, `:1809-1814` |
| name clash | fatal `cvar '%s' already exists` (engine cvars and other mods' cvars both count) | `d_main.cpp:1776-1779` |

Without `= value` the default is 0, 0.0, false, an empty string or color 0 (`c_cvars.cpp:1483-1496`).

### 2.2 The C++ flag set

Produced by `grep -n 'CVAR_[A-Z_]*\s*= ' src/common/console/c_cvars.h`. All 22 flags, with what the code
does with each (not what the comment says).

| Flag | Line | What it does in this tree |
|---|---|---|
| `CVAR_ARCHIVE` | `c_cvars.h:53` | Part of the mask that picks a config section (`c_cvars.cpp:1568-1592`). Also gates the "safe value" copy (`c_cvars.cpp:271-274`) and `reset2defaults` (`c_cvars.cpp:1543-1559`). |
| `CVAR_USERINFO` | `c_cvars.h:54` | Every set queues `DEM_UINFCHANGED` (`c_cvars.cpp:266-267`). A shadow copy is made per player (`d_netinfo.cpp:447`). Cannot be read by bare name (`codegen.cpp:6841`). |
| `CVAR_SERVERINFO` | `c_cvars.h:55` | Sets go through `D_SendServerInfoChange` (`c_cvars.cpp:301-304`). Saved in save games (`g_game.cpp:2572`). Sent to joining peers (`d_net.cpp:1568`). Name limit 63 characters, fatal if longer (`c_cvars.cpp:161-172`). |
| `CVAR_NOSET` | `c_cvars.h:56` | After startup, `SetGenericRep` ignores the write (`c_cvars.cpp:281-284`; enabled at `d_main.cpp:3589`). ACS `SetCVar` refuses it (`src/playsim/p_acs.cpp:5047`). |
| `CVAR_LATCH` | `c_cvars.h:58` | Outside the full console and startup, a write is parked (`c_cvars.cpp:285-299`; test at `d_main.cpp:3956`) and applied by `UnlatchCVars` at new game (`c_cvars.cpp:1513-1528`; `src/g_level.cpp:569`, `:588`). |
| `CVAR_UNSETTABLE` | `c_cvars.h:59` | `unset` may delete it (`c_cvars.cpp:1644-1647`). Given to cvars made by `set` and by unknown config keys (`c_cvars.cpp:1627`; `src/gameconfigfile.cpp:887`). |
| `CVAR_DEMOSAVE` | `c_cvars.h:60` | Written into demos with the server cvars (`g_game.cpp:2830`). |
| `CVAR_ISDEFAULT` | `c_cvars.h:61` | Set at creation, cleared on first set (`c_cvars.cpp:203`, `:276`). Makes `ResetToDefault` a no-op (`c_cvars.cpp:1018`). |
| `CVAR_AUTO` | `c_cvars.h:62` | Marks heap-made cvars, which is every CVARINFO cvar (`c_cvars.cpp:1486`, `:1501`). Part of the config section mask. `archivecvar` only works on these (`c_cvars.cpp:1842-1845`). |
| `CVAR_NOINITCALL` | `c_cvars.h:63` | The C++ callback is not run when callbacks are first enabled (`c_cvars.cpp:619-622`). |
| `CVAR_GLOBALCONFIG` | `c_cvars.h:64` | Saved in `[GlobalSettings]`, shared by all games (`gameconfigfile.cpp:987-989`). |
| `CVAR_VIDEOCONFIG` | `c_cvars.h:65` | Comment says "not implemented". No other use found (`grep -rn CVAR_VIDEOCONFIG src`). |
| `CVAR_NOSAVE` | `c_cvars.h:66` | With `SERVERINFO`: left out of saves (`g_game.cpp:2099`, `:2114`). Not reachable from CVARINFO (the `nosave` keyword sets `CONFIG_ONLY`, not this). |
| `CVAR_MOD` | `c_cvars.h:68` | Set by CVARINFO (`d_main.cpp:1686`). Lifts the ZScript write ban (`vmnatives.cpp:951`). Required by ACS sets (`p_acs.cpp:5022`, `:5047`). Exempt from the unsafe mark (`c_cvars.cpp:1031`). Destroyed on `restart` (`d_main.cpp:4027`). |
| `CVAR_IGNORE` | `c_cvars.h:69` | A placeholder for a mod cvar found in the config while its mod is not loaded (`gameconfigfile.cpp:846-856`). `GetCVar` treats it as missing (`c_cvars.cpp:1459`). |
| `CVAR_CHEAT` | `c_cvars.h:71` | Console sets are refused when cheats are off (`c_cvars.cpp:1598-1599`). Checked nowhere else (§9). |
| `CVAR_UNSAFECONTEXT` | `c_cvars.h:72` | Set while a non-mod cvar is changed from an unsafe context (`c_cvars.cpp:1029-1035`). The new value is used but not copied to the value that gets archived (`c_cvars.cpp:271-276`, `:1587-1590`). |
| `CVAR_VIRTUAL` | `c_cvars.h:73` | The C++ callback does not re-enter itself (`c_cvars.h:154-162`). |
| `CVAR_CONFIG_ONLY` | `c_cvars.h:75` | Set by `nosave`. Left out of saves (`g_game.cpp:2099`). Has its own config section (`gameconfigfile.cpp:943-953`). |
| `CVAR_ZS_CUSTOM` | `c_cvars.h:76` | Set for `handlerClass` cvars (`c_cvars.cpp:1501`). |
| `CVAR_ZS_CUSTOM_CLONE` | `c_cvars.h:77` | Set on the per-player shadow of a `user` + `handlerClass` cvar (`d_netinfo.cpp:464`); ZScript sets on it are routed through the handler (`vmnatives.cpp:963-972`). |
| `CVAR_SYSTEM_ONLY` | `c_cvars.h:79` | Only checked by the DEFCVARS parser (`src/d_defcvars.cpp:137-138`). |

Cvar value types: `CVAR_Bool, CVAR_Int, CVAR_Float, CVAR_String, CVAR_Color, CVAR_Flag, CVAR_Mask,
CVAR_Dummy` (`c_cvars.h:82-92`). `Flag` and `Mask` are one-bit and multi-bit views of an int cvar
(`c_cvars.cpp:1037-1044`); the `sv_*` dmflags names are of these types (§12).

### 2.3 The ZScript API

Produced by `grep -n 'CVar' wadsrc/static/zscript/engine/base.zs wadsrc/static/zscript/doombase.zs
wadsrc/static/zscript/actors/actor.zs` and `grep -rn 'DEFINE_ACTION_FUNCTION.*_CVar' src`.

`struct CVar native` has no `ui` or `play` keyword (`base.zs:685`), and none of its methods has one
(`base.zs:696-711`). By code reading they are callable from play, ui and data scope alike.

| ZScript | Declared | Native | Notes |
|---|---|---|---|
| `static CVar CVar.FindCVar(Name name)` | `base.zs:696` | `vmnatives.cpp:1070-1075` | Returns the named cvar or null. For a `user` cvar this is **the local machine's value**. |
| `static CVar CVar.GetCVar(Name name, PlayerInfo player = null)` | `wadsrc/static/zscript/doombase.zs:82` | `src/scripting/vmthunks.cpp:2642-2648` | Calls `GetCVar(playernum, name)` (`c_cvars.cpp:1455-1472`). For a `user` cvar it returns that player's shadow copy; with `player == null` it returns **null** for a `user` cvar (`g_game.cpp:648-652`). |
| `static bool CVar.SaveConfig()` | `base.zs:697` | `m_misc.cpp:717-721` | Writes the config file now. |
| `int GetInt()` | `base.zs:699` | `vmnatives.cpp:905-910` | |
| `double GetFloat()` | `base.zs:700` | `vmnatives.cpp:912-917` | The stored value is a 32-bit float (`c_cvars.h:416`). |
| `String GetString()` | `base.zs:701` | `vmnatives.cpp:919-924` | |
| `bool GetBool()` | `base.zs:698` | script, calls `GetInt` | |
| `int GetDefaultInt()` | `base.zs:703` | `vmnatives.cpp:926-931` | |
| `double GetDefaultFloat()` | `base.zs:704` | `vmnatives.cpp:933-938` | |
| `String GetDefaultString()` | `base.zs:705` | `vmnatives.cpp:940-945` | |
| `bool GetDefaultBool()` | `base.zs:702` | script | |
| `void SetInt(int v)` | `base.zs:707` | `vmnatives.cpp:947-979` | Write rules in §6. |
| `void SetFloat(double v)` | `base.zs:708` | `vmnatives.cpp:981-1012` | |
| `void SetString(String s)` | `base.zs:709` | `vmnatives.cpp:1014-1046` | |
| `void SetBool(bool b)` | `base.zs:706` | script, calls `SetInt` | |
| `int GetRealType()` | `base.zs:710` | `vmnatives.cpp:1048-1052` | Returns the C++ enum. ZScript names only the first five values (`base.zs:687-694`); a dmflags name returns 5 (`CVAR_Flag`) or 6 (`CVAR_Mask`), which have no ZScript constant (`c_cvars.h:82-92`). |
| `int ResetToDefault()` | `base.zs:711` | `vmnatives.cpp:1054-1068` | Same write rules as the setters. The native returns nothing useful; ignore the result. |
| `double Actor.GetCVar(string cvar)` | `wadsrc/static/zscript/actors/actor.zs:948` | `src/playsim/p_actionfunctions.cpp:394-414` | Value as a float, 0 if missing. Uses the calling actor's own player for `user` cvars. |
| `string Actor.GetCVarString(string cvar)` | `actor.zs:949` | `p_actionfunctions.cpp:424-444` | Same, as a string. |
| `CustomIntCVar.ModifyValue(Name, int)` | `base.zs:714-717` | called at `c_cvars.cpp:1879-1890` | `handlerClass` base classes, §7. |
| `CustomFloatCVar.ModifyValue(Name, double)` | `base.zs:719-722` | `c_cvars.cpp:1937` | |
| `CustomStringCVar.ModifyValue(Name, String)` | `base.zs:724-727` | `c_cvars.cpp:1999` | |
| `CustomBoolCVar.ModifyValue(Name, bool)` | `base.zs:729-732` | `c_cvars.cpp:2061-2075` | |
| `CustomColorCVar.ModifyValue(Name, Color)` | `base.zs:734-737` | `c_cvars.cpp:2123` | |

Not present: a ZScript `GetUserCVar` (search: `grep -rn GetUserCVar wadsrc/static/zscript`, no hits), a
way to list cvars, a way to create a cvar at run time, and a way to read a cvar's flags.

A `CVar` pointer stored in a class field is saved and restored by name
(`src/scripting/thingdef_data.cpp:856-912`). Loading a save that holds a pointer to a cvar that no longer
exists is a fatal error (`thingdef_data.cpp:892-896`). Mark cached pointers `transient`, or re-find them.

### 2.4 Access by name from other languages

| Where | Form | Code |
|---|---|---|
| ZScript and DECORATE expressions | a bare identifier, read-only, not for `user` cvars | `codegen.cpp:6839-6849`; DECORATE builds the same node (`src/scripting/decorate/thingdef_exp.cpp:556`) |
| ZScript and DECORATE | `GetCVar("name")`, `GetCVarString("name")` on an actor | `actor.zs:948-949` |
| ACS | `GetCVar(name)` p-code | `p_acs.cpp:9894-9897` |
| ACS | `GetCVarString`, `SetCVar`, `SetCVarString`, `GetUserCVar`, `SetUserCVar`, `GetUserCVarString`, `SetUserCVarString` | ids `p_acs.cpp:4737-4743`; dispatch `p_acs.cpp:5888-5914` |
| SBARINFO | `drawnumber ... intcvar name` | `src/g_statusbar/sbarinfo_commands.cpp:1173-1200`, read `:1485-1495` |
| SBARINFO | `ifcvarint name, value [, equal]` | `sbarinfo_commands.cpp:3486-3545`, keyword `:3568` |
| GLDEFS | post-process `uniform <type> <name> cvar <cvarname>` | `src/r_data/gldefs.cpp:1595-1598`, `:1646-1660` (see report 12 §12) |
| MAPINFO | map option `cvar_redirect = "boolcvar", "map"` | `src/gamedata/g_mapinfo.cpp:1385-1392`, test `:412-432` |
| Actor property | `DistanceCheck "intcvarname"` (must be an int cvar, fatal otherwise) | `src/scripting/thingdef_properties.cpp:1162-1179` |
| Console command line | `$cvarname` inside a command is replaced by the value | `src/common/console/c_commandline.cpp:131` |

### 2.5 MENUDEF items that bind to a cvar

Produced by `grep -n 'Init *(String label' wadsrc/static/zscript/engine/ui/menu/optionmenuitems.zs`. The
option-menu parser turns keyword `X` into class `OptionMenuItemX` and reads its `Init` arguments from
the lump (`src/common/menu/menudef.cpp:1085-1196`). A `CVar`-typed argument is looked up by name
(`menudef.cpp:1170-1181`). A mod can add item classes of its own the same way.

| MENUDEF keyword | Arguments | Writes with | Line |
|---|---|---|---|
| `Option` | label, cvar, OptionValue name, [graycheck cvar], [center], [gray value] | `SetFloat` or `SetString` | `optionmenuitems.zs:412`, `:462`, `:466` |
| `FlagOption` | label, int cvar, OptionValue name, bit shift, ... | `SetInt` (one bit) | `optionmenuitems.zs:1342`, `:1389` |
| `Slider` | label, cvar, min, max, step, [decimals], [graycheck] | `SetFloat` | `optionmenuitems.zs:915`, `:938` |
| `ScaleSlider` | label, cvar, min, max, step, text for 0, [text for -1] | `SetFloat` (inherited) | `optionmenuitems.zs:1274` |
| `ColorPicker` | label, color cvar | `SetInt` | `optionmenuitems.zs:955`; `wadsrc/static/zscript/engine/ui/menu/colorpickermenu.zs:339` |
| `TextField` | label, cvar | `SetString` | `optionmenuitems.zs:1097`, `:1073` |
| `NumberField` | label, cvar, [min], [max], [step] | `SetFloat` | `optionmenuitems.zs:1169`, `:1203` |
| `LabeledSubmenu` | label, cvar shown as the value, submenu | read only | `optionmenuitems.zs:194` |
| any item with `graycheck` | a cvar that greys the item out | read only | `optionmenuitems.zs:42` |
| `Command` | label, console command string | runs it, **unsafe** context | `optionmenuitems.zs:224-255` |
| `SafeCommand` | label, console command string, [prompt] | asks first, then runs it in **safe** context | `optionmenuitems.zs:265-298`, flag at `:246` |
| `CommandInput` | label | runs what the player types | `optionmenuitems.zs:1216-1245` |

All of these find the cvar with `CVar.FindCVar` (`optionmenuitems.zs:415`, `:918`, `:958`, `:1037`), so a
menu always edits the local named cvar. For a `user` or `server` cvar the network step follows from the
flags (facts 4 and 5).

### 2.6 Console commands for cvars

| Command | What | Line |
|---|---|---|
| `<cvar> <value>` | set, via `CmdSet` | `src/common/console/c_dispatch.cpp:296-306` |
| `<cvar>` | print value and default | `c_dispatch.cpp:307-312` |
| `set <cvar> <value>` | set; creates a string cvar if the name is new | `c_cvars.cpp:1615-1631` |
| `unset <cvar>` | delete an `UNSETTABLE` cvar | `c_cvars.cpp:1633-1654` |
| `resetcvar <cvar> [...]` | back to default | `c_cvars.cpp:1656-1678` |
| `get <cvar>` | print | `c_cvars.cpp:1680-1701` |
| `toggle <cvar>` | flip as a bool | `c_cvars.cpp:1703-1726` |
| `cvarlist`, `cvarlistplain`, `cvarsearch` | list | `c_cvars.cpp:1801-1828` |
| `archivecvar <cvar>` | add the archive flag to a run-time cvar | `c_cvars.cpp:1830-1846` |
| `writeini [file]` | save the config (unsafe command) | `m_misc.cpp:303-314` |
| `reset2defaults`, `reset2saved` | all archived cvars to defaults / re-read the config | `src/menu/doommenu.cpp:633-646` |
| `netevent`, `event`, `interfaceevent` | reach a mod's EventHandler | `src/events.cpp:2395-2455` |
| `net_addcontroller`, `net_removecontroller`, `net_listcontrollers` | who may change server cvars | `d_net.cpp:3086-3132` |

---

## 3. Defining cvars (CVARINFO)

**What it does.** Each line creates one cvar before any script is compiled: CVARINFO is parsed at
`d_main.cpp:3346`, ZScript and DECORATE at `d_main.cpp:3460`. So bare names compile, and MENUDEF can
name them.

```
// CVARINFO
server int    rs_enemy_tier     = 1;        // one value for the whole game; saved in save games
server bool   rs_friendly_fire  = false;
user   bool   rs_lefty_holster  = false;    // one value per player; synced
user   float  rs_grab_radius    = 24.0;
nosave bool   rs_show_tips      = true;     // this machine only; never in a save, never on the wire
nosave noarchive int rs_session_counter = 0;   // forgotten when the game closes
server cheat float rs_debug_damage_mul = 1.0;  // console sets need cheats on
user handlerClass("RSRadiusClamp") float rs_reach = 32.0;   // see §7
```

**Choosing a scope.**

| You want | Use | Why |
|---|---|---|
| A rule that changes what the playsim does for everyone | `server` | Same value on every peer; travels in the tic stream (fact 4). |
| A per-player preference that changes that player's playsim (handedness, reach, auto-reload) | `user` | Each peer holds every player's value (fact 5). |
| A look or HUD choice that never touches the playsim | `nosave` | Local, cheap, no save or net side effects. |
| A value that must survive a save/load exactly as it was when saved | `server` | The save restores it (fact 7). |
| A preference that must **not** be changed by loading an old save | `user` or `nosave` | See fact 7. |

**Gotchas.**

- A name that matches any existing cvar is a fatal startup error (`d_main.cpp:1776-1779`). That includes
  every engine cvar and the cvars of other loaded mods. Prefix everything (`rs_`).
- Unknown names in the config also become cvars before CVARINFO runs: keys in
  `[<Game>.UnknownConsoleVariables]` and the other base sections are created as string cvars
  (`gameconfigfile.cpp:744-759`, `:881-898`; called at `d_main.cpp:3246`). By code reading, a stale key
  there with your cvar's name would trigger the "already exists" error. Confirm on device.
- A `server` name longer than 63 characters is a fatal error (`c_cvars.cpp:161-172`).
- A `user` value whose `\name\value` text exceeds 256 bytes is a fatal error when it changes
  (`d_netinfo.cpp:567-570`). Keep `user string` cvars short.
- `latch` on a mod cvar: the write is parked until the next new game (`c_cvars.cpp:285-299`,
  `g_level.cpp:569`). The menu shows the old value until then.
- `cheat` only guards console sets (§9).
- Mod cvars are saved per game, not per mod (§4). Two mods that both define `rs_scale` cannot be loaded
  together, and a renamed cvar leaves its old key in the config as a placeholder
  (`gameconfigfile.cpp:846-856`).

---

## 4. Where values are stored

### 4.1 The config file

Sections are chosen by an exact match on eight flags (`c_cvars.cpp:1577-1579`), so each mod cvar lands in
exactly one. `<Game>` is the IWAD's config name (`d_main.cpp:3227`), for example `Doom`
(`gameconfigfile.cpp:352`).

| CVARINFO scope | Section written | Write | Read back |
|---|---|---|---|
| `user` | `[<Game>.Player.Mod]` | `gameconfigfile.cpp:913-917` | `gameconfigfile.cpp:843-847` |
| `server` | `[<Game>.LocalServerInfo.Mod]`; in a netgame `[<Game>.NetServerInfo.Mod]`, and only on player 0's machine | `gameconfigfile.cpp:927-941` | `gameconfigfile.cpp:848-852`; net `:862-877` |
| `nosave` | `[<Game>.ConfigOnlyVariables.Mod]` | `gameconfigfile.cpp:948-953` | `gameconfigfile.cpp:853-857` |
| any + `noarchive` | nowhere (no section matches) | `c_cvars.cpp:1577-1579` | — |

Engine cvars for comparison: `CVAR_GLOBALCONFIG` ones go to `[GlobalSettings]`
(`gameconfigfile.cpp:987-989`), plain archived ones to `[<Game>.ConsoleVariables]`
(`gameconfigfile.cpp:920-923`), engine user cvars to `[<Game>.Player]` (`gameconfigfile.cpp:907-910`),
engine server cvars to `[<Game>.LocalServerInfo]` (`gameconfigfile.cpp:929-932`).

The mod sections are only read, and only rewritten, in a session where at least one CVARINFO cvar was
defined (`d_main.cpp:1820-1825`; `gameconfigfile.cpp:859`, `:912`). A key for a cvar that is not defined
this session is kept as a placeholder and written back (`gameconfigfile.cpp:846-856`, `:881-898`).

**When it is written:** fact 8. `CVar.SaveConfig()` is the only way a mod can force it
(`base.zs:697`). It rewrites the whole file, so call it on a deliberate event (closing your options
menu), not per tic.

### 4.2 On the Quest build

The Android source set compiles `mobile/src/i_specialpaths_android.cpp`. There the config path is
`./config/qzdoom.ini`, relative to the process working directory
(`mobile/src/i_specialpaths_android.cpp:70-96`, `:141-144`; name from `src/version.h:115`). Saves go to
`./saves/` (`i_specialpaths_android.cpp:167-170`). `-config <file>` overrides the path
(`gameconfigfile.cpp:996-1009`).

**Working directory (settled).** The Java activity uses `/sdcard/QuestZDoom`
(`QuestZDoom:java/com/drbeef/questzdoom/GLES3JNIActivity.java:81`) and hands it to native code before
the engine starts (`GLES3JNIActivity.java:304`), which stores it as `progdir` and changes directory to it
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:768-772`). `VR_Init` changes to the same literal path again
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:249`). So on the headset:

| What | Path |
|---|---|
| config | `/sdcard/QuestZDoom/config/qzdoom.ini` |
| save games | `/sdcard/QuestZDoom/saves/` |
| launch arguments | `/sdcard/QuestZDoom/commandline.txt` |

The app asks for all-files storage access for this folder (`GLES3JNIActivity.java:211`;
`QuestZDoom:Projects/Android/AndroidManifest.xml:17-19`).

**Command line and cvar overrides.** The activity reads `commandline.txt`, drops lines that start with
`#`, joins the rest and passes the text to native code (`GLES3JNIActivity.java:303-318`, `:338`). The
default text is `qzdoom` when the file is missing (`GLES3JNIActivity.java:300`). Native code splits it
into `argv` (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:577-578`), takes five options of its own (supersampling, cpu,
gpu, msaa, refresh: `QzDoom_OpenXR.cpp:552-559`, `:585-598`) and gives the whole list to the engine
(`QzDoom_OpenXR.cpp:296`; `src/d_main.cpp:3981-3985`). The engine then treats every `+command` in it as a
console command (`src/common/console/c_dispatch.cpp:867-896`), run right after CVARINFO is parsed
(`d_main.cpp:3346-3354`). So **a player or a launcher can set any cvar, mod cvars included, with
`+set name value` or `+name value` in `commandline.txt`.** The Java and native code add no `+` commands
of their own: the only fixed argument is the program name.

**What the shipped files contain (settled).** The stock `commandline.txt` is one line: the program
name, `-file` for two bundled mods (`mods/laser-sight-0.5.5-vr.pk3`, `mods/Ultimate-Cheat-Menu.zip`) and
`+logfile questzdoom.log` (`QuestZDoom:assets/commandline.txt:1`). The six profile files add
`--supersampling 1.0 --msaa 1 -iwad <IWAD>` and nothing else (`QuestZDoom:assets/profiles/commandline_Doom.txt:1`;
the other five differ only in the IWAD name). So a stock install passes **no `+set` and no cvar
override**, and the only `+` command is `logfile`. It does load two mods next to yours: both archives
are re-copied to the headset on every start (`GLES3JNIActivity.java:285-286`), while `commandline.txt`
is copied only when missing (`GLES3JNIActivity.java:271`). What their own lumps add is now read
(corrected 2026-12-08; see 29_LUMPS §9.4): the laser sight defines 13 `user` cvars, all prefixed `m8f_`
(`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:cvarinfo.txt:1-14`), one KEYCONF key section with three
aliases and one `AddMenuKey`, no `bind` or `defaultbind` (`QuestZDoom:assets/mods/laser-sight-0.5.5-vr.pk3:keyconf.txt:1-7`),
an option menu, and the event handler `m8f_ls_EventHandler`; the cheat menu defines no cvars and appends
a submenu to `OptionsMenu` (`QuestZDoom:assets/mods/Ultimate-Cheat-Menu.zip:Menudef.txt:15`). Their
CVARINFO names share the cvar name space with yours (§3 gotchas). Per-profile files
`profiles/commandline_<profile>.txt` replace `commandline.txt` on a restart
(`GLES3JNIActivity.java:111-115`). The engine's own command-line file reader is compiled out on Android
at startup (`d_main.cpp:3780-3782`).

**The wrapper defines and sets no cvars.** Search:
`grep -n 'CVAR *(\|CUSTOM_CVAR\|FindCVar\|cvar_set\|SetGenericRep' Projects/Android/jni/QzDoom/*.cpp *.h`
finds only the eleven `EXTERN_CVAR` lines (`QuestZDoom:Projects/Android/jni/QzDoom/VrCommon.h:8-18`). It reads eight of them (§10) and
assigns to none.

**Quit paths (settled by reading; the timing is not).**

| How the session ends | Config written? | Code |
|---|---|---|
| In-game `quit` / `exit` | yes. The command throws an exit event (`src/common/console/c_enginecmds.cpp:61-69`), `GameMain` catches it and runs `InitShutdown` (`d_main.cpp:3966-3978`), which saves (`d_main.cpp:2333-2345`). Only then does the wrapper ask Java to close (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:293-302`), and Java kills the process (`GLES3JNIActivity.java:89-108`). |
| `restart` / `qzd_restart` | yes. `InitShutdown` runs first, then the app is relaunched (`d_main.cpp:3934-3935`, `:4102-4106`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:463-468`). |
| Android destroys the activity (closed from the system menu, removed from recents) | **no save call on this path.** The native loop sees the destroy message and calls `exit(0)` without `InitShutdown` (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1392-1397`, `:1966-1972`), and Java kills the process after `onDestroy` (`GLES3JNIActivity.java:441-463`). |
| Process killed outright, crash, battery | no | — |

So a mod that wants its options to survive a system close should call `CVar.SaveConfig()` itself (§15
step 7).

### 4.3 Save games

| Scope | In the save? | Restored on load? | Code |
|---|---|---|---|
| `server` | yes, as text under `servercvars` | **yes, overwrites the current value** | `g_game.cpp:2572`, `:2274`, `:2085-2124` |
| `user` | yes, inside each player's `userinfo` | no for human players (current values kept); yes for bots | `p_user.cpp:1737-1745`; `p_saveg.cpp:825-860` |
| `nosave` | no | no | `g_game.cpp:2099`, `:2114` |
| engine `vr_*`, `gl_*` | no (not `SERVERINFO`) | no | `g_game.cpp:2572` filter |

The restore on load goes straight to the cvar, not through the network (`g_game.cpp:2263` sets
`savegamerestore`; `d_netinfo.cpp:656`). The restored value is then what the next config write stores.

### 4.4 Userinfo

`players[n].userinfo` is rebuilt from the cvar list (`d_netinfo.cpp:429-477`) and the console player's
copy is filled from the local named cvars at new game and at net start (`d_netinfo.cpp:388-426`; calls at
`g_level.cpp:489`, `d_net.cpp:1748`). Peers exchange the full set at net setup
(`d_net.cpp:1533`, `:1471`).

---

## 5. Reading cvars

### 5.1 Bare names (ZScript, DECORATE)

```
// ZScript, play scope: a server cvar and an engine cvar by bare name
if (rs_friendly_fire) { ... }
int tier = rs_enemy_tier;
bool recoilOn = vr_recoil;            // engine cvar, src/playsim/p_actionfunctions.cpp:90
bool jumpOk   = sv_allowjump;         // a dmflags bit, src/d_main.cpp:479
```

- Works for every cvar type, including `Flag` and `Mask` (`codegen.cpp:7417-7446`, `:7481-7503`).
- The name must exist when the script compiles. A missing name is `Unknown identifier`
  (`codegen.cpp:6851`). A mod that reads another mod's cvar by bare name fails to compile without it;
  use `CVar.FindCVar` and test for null instead.
- Locals, fields and globals win over cvars (`codegen.cpp:6691-6831` come first).
- `user` cvars are refused (`codegen.cpp:6841-6846`).
- The stock code does this in play scope: `vr_momentum` (`player.zs:1374`), `vr_recoil`
  (`wadsrc/static/zscript/actors/actions.zs:77`).

### 5.2 Per-player values

```
// ZScript, play scope
override void WorldTick()                                  // events.zs:177
{
    for (int i = 0; i < MAXPLAYERS; i++)                   // constants.zs:3
    {
        if (!playeringame[i]) continue;                    // doombase.zs:23
        CVar c = CVar.GetCVar('rs_lefty_holster', players[i]);   // doombase.zs:82, :22
        bool lefty = c && c.GetBool();
        // ...
    }
}
```

- `CVar.GetCVar(name, player)` returns the shadow copy (`c_cvars.cpp:1465-1469`; `g_game.cpp:648-661`).
- With no player argument a `user` cvar gives **null** (`vmthunks.cpp:2647` passes -1;
  `g_game.cpp:650-653`). Always null-check.
- `Actor.GetCVar("rs_grab_radius")` uses `self.player` (`p_actionfunctions.cpp:402`). Called on a
  monster or a projectile it returns 0 for a `user` cvar, not the default. Call it on the player pawn.
- In ui scope, `CVar.FindCVar('rs_lefty_holster')` is the right call: it is the local player's live
  setting, with no one-command delay.

### 5.3 Sync-safe reading in play code (the rule)

| Cvar kind | Read in play code with | Same on all peers? |
|---|---|---|
| mod `server` | bare name, or `CVar.FindCVar` | yes (fact 4) |
| mod `user` | `CVar.GetCVar(name, player)` | yes (fact 5) |
| mod `user` via `CVar.FindCVar` | — | **no**: local machine's value |
| mod `nosave` | — | **no**: never sent |
| engine server cvars (`sv_*`, dmflags, compatflags) | bare name | yes |
| engine user cvars (`autoaim`, `movebob`, ...) | `CVar.GetCVar(name, player)` or the `PlayerInfo` getters (`player.zs:3149-3168`) | yes |
| engine client cvars (`vr_*`, `gl_*`, `cl_*`, `r_*`) | bare name | **no** |

Single player has one peer, so every row is safe there. If the mod must work in co-op, keep local cvars
out of anything that moves actors, spends RNG or changes inventory.

### 5.4 ACS

- `GetCVar` and `GetCVarString` read any cvar, engine ones included, through the same `GetCVar(playernum,
  name)` (`p_acs.cpp:9896`, `:5890`). Floats come back as fixed point (`p_acs.cpp:5000-5004`). A `user`
  cvar is read for the script's activator.
- `GetUserCVar(player, name)` reads a given player's shadow (`p_acs.cpp:5902`).
- `SetCVar` and `SetCVarString`: mod cvars only, not `NOSET` (`p_acs.cpp:5043-5063`). A `server` cvar is
  only sent by the arbitrator's machine (`p_acs.cpp:4957-4960`) and then follows fact 4. A `user` cvar is
  redirected to `SetUserCVar` for the activator.
- `SetUserCVar(player, name, value)`: mod cvars only (`p_acs.cpp:5022`). It sets the shadow on every
  peer, and on that player's own machine also sets the named cvar without re-sending
  (`p_acs.cpp:5026-5038`). This is the one script path that changes a `user` cvar for a chosen player and
  keeps the peers in step. ZScript has no equivalent call.

---

## 6. Writing cvars from ZScript

### 6.1 What the engine refuses

| Target | From play / HUD / data code | From a Menu event | Code |
|---|---|---|---|
| engine cvar (no `CVAR_MOD`) | **VM abort** "Attempt to change CVAR ... outside of menu code" | allowed | `vmnatives.cpp:951-957` (`SetInt`), `:984-990` (`SetFloat`), `:1018-1024` (`SetString`), `:1057-1063` (`ResetToDefault`) |
| mod `nosave` cvar | allowed, immediate, local | allowed | `c_cvars.cpp:279-306` |
| mod `user` named cvar | allowed, local, then `DEM_UINFCHANGED` | allowed | `c_cvars.cpp:263-268` |
| mod `user` shadow (from `CVar.GetCVar(name, player)`) | allowed, local, **not sent** | allowed | shadow has only `CVAR_MOD` (`d_netinfo.cpp:464`) |
| mod `server` cvar | queued as `DEM_SINFCHANGED`; in a netgame only if this machine's player is a settings controller | same | `d_netinfo.cpp:654-679`, `:658-663` |
| `CVAR_NOSET` cvar | silently ignored | silently ignored | `c_cvars.cpp:281-284` |
| `CVAR_LATCH` cvar | parked until new game | parked | `c_cvars.cpp:285-299` |
| `CVAR_CHEAT` cvar | **not checked** | not checked | only `CmdSet` checks (`c_cvars.cpp:1598`) |

There is no scope test in the natives themselves: nothing in `vmnatives.cpp:947-1068` looks at ui versus
play. The only gate is `CVAR_MOD` plus `InMenu`.

### 6.2 Mod cvar writes and netplay

- **`server` from play code.** Play code runs on every peer, so every peer calls the setter. Peers
  without controller rights print "Only setting controllers can change server CVAR" and drop it
  (`d_netinfo.cpp:658-663`); each controller queues the command. The change lands a moment later on all
  peers at the same tic (fact 4). By code reading this stays in sync but it spams the message on
  non-controllers and the value lags the call. Prefer driving server cvars from the menu, and keep
  per-game mutable state in your own play objects, not in cvars.
- **`user` named cvar from play code.** Each peer would set its **own** local cvar and announce it, so
  one player's event changes everybody's setting. Only do it behind `player == players[consoleplayer]`
  logic in ui code, where it is a local preference change.
- **`user` shadow from play code (HACK).** Writing the object returned by `CVar.GetCVar(name, player)`
  changes it on the peers that run the same line, which is all of them. It is not written to anyone's
  config, the owner's named cvar still holds the old value, and the next `DEM_UINFCHANGED` or new game
  replaces it (`d_netinfo.cpp:909-922`, `:388-426`). Use ACS `SetUserCVar` if you need this (§5.4).
- **`nosave` from play code.** Local and immediate, but then play code has changed local-only state.
  Fine in single player. In co-op only if nothing in the playsim reads it back.

### 6.3 Engine cvar writes that do work

1. **A stock menu item (EXISTS).** `Option "Dynamic lights", "gl_lights", "OnOff"` in the mod's own
   MENUDEF edits the engine cvar when the player operates it; the write happens inside `MenuEvent`
   (fact 3). Nothing restricts which cvar a menu item names: the only lookups are `FindCVar`
   (`menudef.cpp:1170-1181`; `optionmenuitems.zs:415`).
2. **A mod Menu class (HACK).** Code reached from the `OnUIEvent`, `OnInputEvent` or `MenuEvent` of the
   active menu may call `SetInt/SetFloat/SetString` on any cvar (fact 3). `Ticker` and `Drawer` are not
   inside the window, and calling your own `MenuEvent` from script does not raise the counter (it is
   raised by the C++ callers only, `menu.cpp:316-327`). So it needs a real input event delivered to a
   menu the player has open.
3. **A console command the player triggers** (§8).

`CVAR_NOSET` and `CVAR_LATCH` still apply on all three.

---

## 7. Change callbacks (`handlerClass`)

**What it does.** A CVARINFO cvar with `handlerClass("X")` is created as an `FZS*CVar`
(`c_cvars.cpp:1498-1511`). After scripts are compiled the engine creates one instance of class `X` per
cvar and installs a callback (`d_main.cpp:3461`; `c_cvars.cpp:626-639`, `:1892-1903`). From then on every
set of the cvar calls `X.ModifyValue(cvarName, newValue)` and stores what it returns
(`c_cvars.cpp:1879-1890`; called from `ForceSet`, `c_cvars.cpp:263-269`).

The class must descend from the base that matches the cvar type, or startup fails
(`c_cvars.cpp:1897-1900`): `CustomIntCVar`, `CustomFloatCVar`, `CustomStringCVar`, `CustomBoolCVar`,
`CustomColorCVar` (`base.zs:714-737`).

```
// ZScript
class RSRadiusClamp : CustomFloatCVar
{
    override double ModifyValue(Name CVarName, double val)
    {
        return clamp(val, 8.0, 64.0);      // stored instead of val
    }
}
```

### 7.1 When it runs

- On every write that reaches `ForceSet`: console, menu, config load of a non-default value after
  startup, ZScript, ACS, and for `server` cvars the arrival of `DEM_SINFCHANGED` on every peer
  (`d_netinfo.cpp:622`).
- **Not at startup.** The handler objects are created after the config was read
  (`d_main.cpp:3346` then `:3461`) and creating them does not call them (`c_cvars.cpp:626-639`). A value
  loaded from the config is not clamped until it is next set. Validate once yourself at map start.
- For a `user` cvar the callback runs on the **local named cvar** when the local player changes it. The
  per-player shadows are plain cvars with no callback; only a ZScript `SetX` on a shadow is passed
  through `ModifyValue` (`vmnatives.cpp:963-972`; `d_netinfo.cpp:464-470`).
- **A `user` + `handlerClass` cvar is clamped only in the named cvar, not in the shadow.** `ForceSet`
  stores the raw value, queues the userinfo change with that raw value, and only then runs the
  callback (`c_cvars.cpp:265-269`; the text is built at `d_netinfo.cpp:565-572`). When the command runs,
  the shadow is set natively with no handler call (`d_netinfo.cpp:909-922`). So after a menu or console
  change, `CVar.GetCVar(name, player)` gives the value as typed, while `CVar.FindCVar(name)` gives the
  clamped one. The shadow matches again at the next new game (`d_netinfo.cpp:388-426`). By code
  reading; not run. Play code that reads a `user` cvar must clamp it again itself. A `server` cvar
  does not have this problem: its handler runs on every peer when the command arrives.

### 7.2 Using it as a notification

`ModifyValue` may return `val` unchanged and use the call as a "changed" signal. The handler classes
have no `ui` or `play` keyword (`base.zs:714-737`), so the method is data scope. By the scope rules it
cannot call play or ui functions (`src/common/scripting/core/scopebarrier.cpp:198-208`). By code reading
it can call `clearscope` statics such as `EventHandler.SendNetworkEvent`
(`wadsrc/static/zscript/events.zs:225`), which is the clean way to tell play code. Confirm with a test
compile.

### 7.3 Gotchas

- One handler object per cvar, kept alive by the engine (`c_cvars.cpp:641-652`). If it is destroyed the
  next set is a fatal error (`c_cvars.cpp:1881-1883`). Never call `Destroy()` on it.
- For a `server` cvar the handler runs inside the tic stream on every peer. Keep it deterministic.
- The handler object is not part of any save. It is a fresh object each session.

### 7.4 What does not exist

No script callback for engine cvars: the C++ `CUSTOM_CVAR` bodies are the only listeners
(`c_cvars.h:732-739`). To react to `gl_lights` or `vr_teleport`, keep the last seen value and compare
each tic (`WorldTick`) or each frame (`UiTick`, `events.zs:195`). Cost S.

---

## 8. Console commands a mod can run, and the blocks

### 8.1 KEYCONF aliases

KEYCONF lines are run as console commands while `ParsingKeyConf` is set
(`src/gamedata/keysections.cpp:161-231`). Only nine commands are accepted there: `alias, defaultbind,
addkeysection, addmenukey, addslotdefault, weaponsection, setslot, addplayerclass, clearplayerclasses`
(`c_dispatch.cpp:177-188`, test `:223-240`).

An alias defined in KEYCONF is an `FUnsafeConsoleAlias` (`c_dispatch.cpp:829-832`). When it runs, the
whole command string runs with `UnsafeExecutionContext` on (`c_dispatch.cpp:971-975`), including the
part after a `wait` (`c_dispatch.cpp:381`). Two things follow:

1. **Unsafe commands refuse to run** (`c_dispatch.cpp:493-502`). The full list, from
   `grep -rnE '^\s*UNSAFE_CCMD' src` (21): `atexit` (`src/common/console/c_console.cpp:261`),
   `clearnodecache` (`src/maploader/glnodes.cpp:1195`), `crashout`, `dir`, `error_fatal`, `exec`,
   `logfile` (`src/common/console/c_enginecmds.cpp:173`, `:180`, `:151`, `:94`, `:122`), `debug_restart`
   (`d_main.cpp:4076`), `load`, `save` (`src/console/c_cmds.cpp:658`, `:702`), `open`, `recordmap`
   (`g_level.cpp:416`, `:363`), `playdemo`, `timedemo` (`g_game.cpp:2862`, `:2881`), `playlist`
   (`src/common/audio/music/music.cpp:974`), `screenshot`, `writeini` (`m_misc.cpp:675`, `:303`),
   `setdate` (`src/common/engine/date.cpp:52`), `unbindall` (`src/common/console/c_bind.cpp:569`),
   `writemidi`, `writewave` (`src/common/audio/music/i_music.cpp:414`, `:361`).
2. **Engine cvar sets still take effect, but are not saved.** `CmdSet` marks a non-mod cvar unsafe
   (`c_cvars.cpp:1601`, `:1029-1035`), the value is applied (`c_cvars.cpp:263-269`), and the copy that
   goes to the config is left at the last safe value (`c_cvars.cpp:271-276`, `:1587-1590`). `toggle` does
   the same (`c_cvars.cpp:1712`). Mod cvars are exempt and save normally (`c_cvars.cpp:1031`).

```
// KEYCONF
alias rs_lights_on  "gl_lights 1"
alias rs_tier_up    "netevent rs_tier 1"
addkeysection "RS Mod" rsmod
addmenukey "Raise tier" rs_tier_up
```

`netevent` reaches `EventHandler.NetworkProcess` on every peer through `DEM_NETEVENT`
(`events.cpp:2433-2455`, `:381-392`; `d_net.cpp:2759-2769`; `events.zs:201`). That is the sync-safe way
for a key or a menu button to change play state.

An alias needs something to fire it: a key the player binds (`addmenukey`), a `defaultbind`, a MENUDEF
`Command` item, or the player typing it. Nothing in script can fire it (§8.4).

### 8.2 MENUDEF `Command` and `SafeCommand`

- `Command "label", "any console text"` runs the text in **unsafe** context when chosen
  (`optionmenuitems.zs:224-249`; native `vmnatives.cpp:1161-1177`). It only runs if the item really is
  in the open menu (`optionmenuitems.zs:238-244`) and only from menu code (`vmnatives.cpp:1168-1172`,
  a fatal error otherwise).
- `SafeCommand "label", "any console text"` asks the player to confirm, then runs the text in **safe**
  context (`optionmenuitems.zs:246`, `:277-298`). Unsafe commands run, and engine cvar sets are saved.
  The stock VR menu resets its cvars this way (`wadsrc/static/menudef.txt:2859`, `:2894`).
- The text is passed to `AddCommandString`, so `;`-separated lists and `wait` work
  (`vmnatives.cpp:1175`; `c_dispatch.cpp:345-400`).

### 8.3 Bindings

A bound key runs its stored text with no unsafe scope of its own (`c_bind.cpp:901-913`). By code reading,
`defaultbind <key> "<text>"` in KEYCONF stores arbitrary text (`c_bind.cpp:634-644`), which would then
run in safe context when pressed. This was not run; see "Not settled".

### 8.4 What cannot run a command

- **ZScript play, HUD or event code.** `struct Console` has `HideConsole`, `Printf`, `PrintfEx`,
  `DebugPrintf` and nothing else (`base.zs:677-683`). The only command natives are private to two menu
  item classes (`optionmenuitems.zs:233`, `:1223`). **WALL.**
- **ACS `ConsoleCommand`.** Both p-codes print "doesn't support execution of console commands from
  scripts" and do nothing (`p_acs.cpp:10337-10344`). **WALL.**
- **FraggleScript `runcommand`** exists (`src/playsim/fragglescript/t_func.cpp:2061-2064`) but goes
  through an emulation that maps a few known Legacy commands (`src/playsim/fragglescript/t_cmd.cpp:50-70`).
  Not a general route.

### 8.5 DEFCVARS

The DEFCVARS lump changes cvar defaults, but the parser stops with "Cannot load DEFCVARS from a wadfile"
for any lump past the last IWAD file (`d_defcvars.cpp:46-54`). A mod cannot ship one. **WALL.**

---

## 9. Cheats, `sv_cheats`, `latch`

- `sv_cheats` is a server bool, default false (`c_cmds.cpp:78`). `CheckCheatmode` blocks when the skill
  disables cheats, or the game is a netgame or deathmatch, and `sv_cheats` is off; it also blocks when
  the client cvar `cl_blockcheats` is set (`c_cmds.cpp:86-107`).
- A `cheat` cvar is refused by `CmdSet` when `CheckCheatmode` blocks (`c_cvars.cpp:1598-1599`). `CmdSet`
  is the console and alias path (`c_dispatch.cpp:296-306`). In ordinary single player on a normal skill,
  `CheckCheatmode` does not block, so `cheat` protects nothing there.
- The ZScript setters, the menu items that use them, and ACS do not check `CVAR_CHEAT` (§6.1). A menu
  `Option` on a `cheat` cvar works with cheats off. Do not rely on `cheat` for anything but console
  typing in netgames.
- Engine cvars with `CVAR_CHEAT`: `sv_damagefactormobj`, `sv_damagefactorfriendly`,
  `sv_damagefactorplayer`, `sv_ammofactor` (`src/playsim/p_interaction.cpp:98-101`),
  `sv_singleplayerrespawn` (`p_user.cpp:103`), `r_radarclipper`, `r_dithertransparency`
  (`src/rendering/r_utility.cpp:114-115`).
- `latch`: see §3. The stock latched cvars are the two server cvars `skill` (`g_game.cpp:123`) and
  `deathmatch` (`g_game.cpp:125`); `grep -rn CVAR_LATCH src` finds no other definition.

---

## 10. Every `vr_` cvar in this tree

Produced by `grep -rnE '^\s*(CUSTOM_)?CVARD?\s*\(\s*\w+\s*,\s*vr_\w+' src mobile`: **59 definitions** in
three files. `_BASELINE_FACTS.md` §5 lists 11; those are the `EXTERN_CVAR` lines of one header
(`src/QzDoom/VrCommon.h:15-25`), not the definitions.

**Script access, the same for all 59.** None is `USERINFO`, none is `MOD`. So: **read** by bare name,
`CVar.FindCVar`, `Actor.GetCVar` or ACS `GetCVar` (§5); **write** from script only inside a menu event
(§6.3), or by a player-triggered console command (§8). All are local to the machine (fact 10).

**Which backend reads it.** The Android makefile builds with `-DUSE_OPENXR`
(`mobile/Android_src.mk:15`) and compiles `hw_openxrdevice.cpp` (`mobile/Android_src.mk:281`). The PC
CMake build can define `USE_OPENVR` (`src/CMakeLists.txt:420`), which enables `gl_openvr.cpp`
(`src/rendering/gl/stereo3d/gl_openvr.cpp:30`). The Quest input code is in the wrapper repo: the makefile
names `../../QzDoom/VrInputDefault.cpp` and neighbours (`mobile/Android_src.mk:558-565`), and those files
are `QuestZDoom:Projects/Android/jni/QzDoom/*`. The engine's own `src/QzDoom/qzdoom_common.cpp` is **not**
in the Android source list (`grep -n qzdoom_common mobile/Android_src.mk`, no hits), so on Quest the
wrapper's versions of those functions run instead.

The wrapper reads exactly eight `vr_` cvars (`grep -nE '\bvr_\w+' Projects/Android/jni/QzDoom/*`):
`vr_control_scheme`, `vr_secondary_button_mappings`, `vr_switch_sticks`, `vr_two_handed_weapons`,
`vr_weaponRotate`, `vr_move_use_offhand`, `vr_teleport`, `vr_snapTurn`. Each row below gives the Quest
reader first. **"No Quest reader"** means: not read in `hw_openxrdevice.cpp`, not read in the wrapper,
and not read in engine code that is common to both builds. Those cvars exist and can be read by script
on Quest, but changing them does nothing there.

Columns: definition is in `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp` unless a path is given.
Flags: **A** `CVAR_ARCHIVE`, **G** `CVAR_GLOBALCONFIG`, **N** `CVAR_NOINITCALL`. `oxr` =
`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp`, `ovr` =
`src/rendering/gl/stereo3d/gl_openvr.cpp`.

| Cvar | Def line | Type | Default | Flags | Meaning, from the code that reads it |
|---|---|---|---|---|---|
| `vr_mode` | `:56` | Int | 0 | A G | Stereo mode selector (`hw_vrmodes.cpp:223`). Its callback forces 15 under `USE_OPENXR` (`:58-61`). Non-zero disables screen wipes (`src/d_main.cpp:1020`, `:1049`). |
| `vr_swap_eyes` | `:76` | Bool | false | A G | Negates the eye shift (`hw_vrmodes.cpp:318`). |
| `vr_ipd` | `:78` | Float | 0.064 | A G | Eye separation in metres (`hw_vrmodes.cpp:317`; `oxr:212`, `:273`). |
| `vr_screendist` | `:81` | Float | 0.80 | A G | Frustum shift for screen stereo modes (`hw_vrmodes.cpp:355`). |
| `vr_desktop_view` | `:83` | Int | 2 | A G | Desktop mirror mode. **No Quest reader**; PC only (`ovr:1355-1386`). |
| `vr_overlayscreen` | `:84` | Int | 1 | A G | PC: whether menus use a screen layer (`src/QzDoom/qzdoom_common.cpp:80`, `ovr:1195`). **No Quest reader**: the wrapper's `VR_UseScreenLayer` does not read it (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:107-110`). |
| `vr_overlayscreen_always` | `:85` | Bool | false | A G | PC: forces the screen layer on (`qzdoom_common.cpp:80`). **No Quest reader** (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:107-110`). |
| `vr_overlayscreen_size` | `:86` | Float | 1.0 | A G | Overlay width. **No Quest reader**; PC only (`ovr:967`). |
| `vr_overlayscreen_dist` | `:87` | Float | 0.0 | A G | Overlay distance. **No Quest reader**; PC only (`ovr:1177`). |
| `vr_overlayscreen_vpos` | `:88` | Float | 0.0 | A G | Overlay height. **No Quest reader**; PC only (`ovr:1178`). |
| `vr_overlayscreen_bg` | `:89` | Int | 0 | A G | Overlay background color index. **No Quest reader**; PC only (`ovr:928-942`). |
| `vr_kill_momentum` | `:91` | Float | 0.0 | A G | **No live reader on either build**: its only use, `ovr:2470`, is inside `#if 0` (`ovr:2469-2482`). (Corrected 2026-12-08; see 27_VR_LAYER, Conflicts.) |
| `vr_vunits_per_meter` | `:94` | Float | 34.0 | A G | Map units per metre for head and hand positions (`oxr:154`, `:442`, `:593-595`). |
| `vr_height_adjust` | `:95` | Float | 0.0 | A G | Metres added to the HMD height (`oxr:154`, `:446`). |
| `vr_control_scheme` | `:96` | Int | 0 | A G N | Quest: picks which controller is dominant and the button layout; 0 right-handed, 10 left-handed, 11 left-handed alternate (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:401-415`; values `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.h:77-79`). Below 10 means right-handed in the renderer too (`oxr:444-445`). Callback resets button states (`hw_vrmodes.cpp:96-99`). |
| `vr_joy_mode` | `:100` | Int | 1 | A G N | Callback prints "requires a restart" (`hw_vrmodes.cpp:100-103`). **No Quest reader**; PC only (`ovr:1870`). |
| `vr_move_use_offhand` | `:104` | Bool | false | A G | Quest: on, the move heading is the offhand yaw minus the head yaw; off, it is 0 (`VID:197-201`). The `oxr:656` read is inside `#if 0` (`oxr:653-664`). PC: `ovr:1772`, `:2603`. |
| `vr_teleport` | `:105` | Bool | false | A G | On: stick movement is zeroed (`src/g_game.cpp:844-847`), the stick arms and fires the teleport on Quest (`VID:229-232`) and the teleport target is used (`oxr:509`). Off: stick movement is added (`g_game.cpp:835-842`). |
| `vr_weaponRotate` | `:106` | Float | -30 | A G | Quest: pitch offset applied when the weapon-hand and offhand angles are built from the controller poses (`VID:159-160`, `:194-195`). PC: `ovr:1330`, `:1340`. |
| `vr_weaponScale` | `:107` | Float | 1.02 | A G | Scale of held models (`src/r_data/models.cpp:277`) and of held sprites (`oxr:410`). |
| `vr_3dweaponOffsetX` | `:108` | Float | 0 | A G | Player offset of held **models** (`models.cpp:251`). |
| `vr_3dweaponOffsetY` | `:109` | Float | 0 | A G | Same (`models.cpp:251`). |
| `vr_3dweaponOffsetZ` | `:110` | Float | 0 | A G | Same (`models.cpp:251`). |
| `vr_2dweaponOffsetX` | `:111` | Float | 0 | A G | Player offset of held **sprites** (`oxr:415`). |
| `vr_2dweaponOffsetY` | `:112` | Float | 0 | A G | Same (`oxr:415`). |
| `vr_2dweaponOffsetZ` | `:113` | Float | 0 | A G | Same (`oxr:415`). |
| `vr_2dweaponScale` | `:114` | Float | 1.0 | A G | Extra scale of held sprites (`oxr:410`). |
| `vr_snapTurn` | `:115` | Float | 45 | A G | Quest: snap-turn angle; 10 or less is smooth turn at that rate (`VID:269-293`); 0 frees stick left/right as bindable keys (`VID:323-331`). PC: `ovr:1826-1847`. |
| `vr_switch_sticks` | `:116` | Bool | false | A G | Quest: swaps which controller's stick is primary (`VID:58-62`). PC: `ovr:1637`. |
| `vr_use_alternate_mapping` | `:117` | Bool | false | A G | **No reader in either repo** (only an `EXTERN_CVAR` at `ovr:221`). |
| `vr_secondary_button_mappings` | `:118` | Bool | true | A G | Quest: on, the dominant grip acts as a shift key for a second set of button mappings; off, it never does (`VID:52-55`). PC: `ovr:1631-1633`. |
| `vr_two_handed_weapons` | `:119` | Bool | true | A G | Quest: on, an offhand grip edge toggles two-hand weapon stabilising (`VID:131-133`); off, offhand grip with dominant grip held is a bindable key instead (`VID:480-483`). PC: `ovr:1717`. |
| `vr_momentum` | `:120` | Bool | false | A G | Off: grounded player velocity is wiped each tic (`wadsrc/static/zscript/actors/player/player.zs:1374-1379`). **Read in the playsim.** |
| `vr_momentum_threshold` | `:121` | Float | 1.0 | A G | Speed under which `keepmomentum` is cleared (`player.zs:1385-1388`). **Read in the playsim.** |
| `vr_crouch_use_button` | `:122` | Bool | true | A G | Off: the renderer drives `crouchfactor` from head height (`oxr:160`, `:574-579`). |
| `vr_enable_haptics` | `:125` | Bool | true | A G | **No Quest reader**; PC only (`ovr:532`). On Quest it does not gate controller vibration. |
| `vr_pickup_haptic_level` | `:126` | Float | 0.2 | A G | Pickup pulse strength (`src/g_statusbar/sbar_mugshot.cpp:346-349`; `src/rendering/2d/v_blend.cpp:136-139`). |
| `vr_quake_haptic_level` | `:127` | Float | 0.8 | A G | Quake pulse strength (`src/rendering/r_utility.cpp:1085-1087`). |
| `vr_missile_haptic_level` | `:128` | Float | 0.6 | A G | **No reader in either repo** (only an `EXTERN_CVAR` at `src/playsim/p_mobj.cpp:127`). |
| `vr_hud_scale` | `:131` | Float | 0.25 | A G | HUD quad scale (`oxr:301`). |
| `vr_hud_stereo` | `:132` | Float | 1.4 | A G | HUD stereo separation factor (`oxr:273`). |
| `vr_hud_distance` | `:133` | Float | 1.0 | A G | HUD distance (`oxr:299`). |
| `vr_hud_rotate` | `:134` | Float | 10 | A G | HUD pitch tilt (`oxr:289`). |
| `vr_hud_fixed_pitch` | `:135` | Bool | false | A G | (`oxr:291`) |
| `vr_hud_fixed_roll` | `:136` | Bool | true | A G | (`oxr:284`) |
| `vr_automap_use_hud` | `:139` | Bool | false | A G | On: the automap uses the HUD values instead of the six below (`oxr:262-266`). |
| `vr_automap_scale` | `:140` | Float | 0.4 | A G | (`oxr:301`) |
| `vr_automap_stereo` | `:141` | Float | 1.0 | A G | (`oxr:273`) |
| `vr_automap_distance` | `:142` | Float | 1.0 | A G | (`oxr:299`) |
| `vr_automap_rotate` | `:143` | Float | 13 | A G | (`oxr:289`) |
| `vr_automap_fixed_pitch` | `:144` | Bool | true | A G | (`oxr:291`) |
| `vr_automap_fixed_roll` | `:145` | Bool | true | A G | (`oxr:284`) |
| `vr_override_weap_pos` | `:147` | Bool | false | none | Turns `OverrideAttackPosDir` on without VR (`hw_vrmodes.cpp:438`). Not archived. |
| `vr_render_weap_in_scene` | `:148` | Bool | false | none | (`hw_vrmodes.cpp:427-430`). Not archived. |
| `vr_move_speed` | `:153` | Int | 19 | A G N | Above 0: walk speed = this / normal forward move (`g_game.cpp:280-284`). 0: use the multiplier. |
| `vr_run_multiplier` | `:157` | Float | 1.0 | A G N | Scales run speed (`g_game.cpp:291`, `:293`). |
| `vr_walk_multiplier` | `:161` | Float | 1.0 | A G N | Walk scale when `vr_move_speed` is 0 (`g_game.cpp:285-288`). |
| `vr_recoil` | `src/playsim/p_actionfunctions.cpp:90` | Bool | false | A G | Off: `A_Recoil` and `A_ChangeVelocity` do nothing to the calling player (`p_actionfunctions.cpp:1294`; `wadsrc/static/zscript/actors/actions.zs:77`). **Read in the playsim.** |
| `vr_enable_quadbuffered` | `src/common/platform/win32/win32glvideo.cpp:78` | Bool | false | A G N | Windows quad-buffer stereo only (`win32glvideo.cpp:300`). |

Non-`vr_` cvars the VR layer adds or leans on:

| Cvar | Def line | Type, default, flags | Read at |
|---|---|---|---|
| `puristmode` | `src/g_game.cpp:132` | Bool false, A G | `hw_vrmodes.cpp:438`: on forces `OverrideAttackPosDir` off |
| `use_action_spawn_yzoffset` | `hw_vrmodes.cpp:123` | Bool false, A G | off: the side and height spawn offsets of player attacks are zeroed (`src/playsim/p_map.cpp:4896`, `:5227`, `:5668`; `src/playsim/p_mobj.cpp:7503`; `wadsrc/static/zscript/actors/attacks.zs:492`). **Read in the playsim.** Menu `menudef.txt:3678` |
| `use_walk_multiplier` | `g_game.cpp:134` | Bool false, no flags | written by the engine (`g_game.cpp:282`, `:286`); used as a menu grey-check (`wadsrc/static/menudef.txt:2951`) |
| `r_PlayerSprites3DMode` | `src/rendering/r_utility.cpp:112` | Int 1, A | menu `menudef.txt:2898` |
| `gl_fatItemWidth` | `r_utility.cpp:113` | Float 0.5, A | menu `menudef.txt:2899` |
| `ext_haptic_level_global_intensity` | `p_actionfunctions.cpp:93` | Float 1.0, A G | multiplier for all external haptic events (`c_cvars.cpp:1442-1453`) |
| `ext_haptic_level_damage_projectile`, `_pickup_weapon`, `_pickup`, `_fire_weapon`, `_poison`, `_healstation`, `_heartbeat`, `_rumble` | `p_actionfunctions.cpp:94-101` | Float 1.0, A G | looked up by name as `ext_haptic_level_<event>` (`c_cvars.cpp:1444-1450`) |

The stock VR menus that expose these: `VROptionsMenu` (`menudef.txt:2909-2967`), `VRHUDOptions`
(`menudef.txt:2842-2874`), `VRWeaponOptions` (`menudef.txt:2876-2907`).

---

## 11. Render switches that can turn a mod's look off

All are local client cvars with no `SERVERINFO` or `USERINFO` flag. Script can read them by bare name
and cannot write them outside a menu event (§6). A mod should read them to pick a fallback, or put the
ones it depends on into its own options menu (§6.3). What each one removes is covered in report 12.

| Cvar | Def line | Type, default | Flags | Read at (what it gates) |
|---|---|---|---|---|
| `gl_lights` | `src/g_cvars.cpp:76` | Bool **false** | A G N | all dynamic lights, checked per frame (`src/d_main.cpp:411`); callback rebuilds attached lights (`g_cvars.cpp:76-83`) |
| `gl_light_sprites` | `src/rendering/hwrenderer/hw_dynlightdata.cpp:45` | Bool true | A G | per-pixel light on models (`src/rendering/hwrenderer/scene/hw_sprites.cpp:567`), sprite light (`hw_sprites.cpp:182`) |
| `gl_light_particles` | `hw_dynlightdata.cpp:46` | Bool true | A G | light on particles (`hw_sprites.cpp:182`) |
| `gl_light_shadowmap` | `src/common/rendering/hwrenderer/data/hw_shadowmap.cpp:62` | Bool false | A G | shadow maps (`src/rendering/hwrenderer/hw_entrypoint.cpp:119`) |
| `gl_customshader` | `src/common/textures/hw_material.cpp:33` | Bool true | A G N | material shaders (`hw_material.cpp:131`) |
| `gl_custompost` | `src/common/rendering/hwrenderer/postprocessing/hw_postprocess.cpp:903` | Bool true | A G N | post-process shaders (`hw_postprocess.cpp:907`) |
| `vid_preferbackend` | `src/common/rendering/v_video.cpp:97` | Int 0 | A G N | GL / Vulkan / GLES choice, needs a restart (`v_video.cpp:125-131`) |
| `gl_interpolate_model_frames` | `src/r_data/models.cpp:57` | Bool true | A | model frame blending (`models.cpp:367`) |
| `r_drawvoxels` | `src/rendering/r_utility.cpp:110` | Bool true | none | voxel replacement (`models.cpp:1171`) |
| `r_maxparticles` | `g_cvars.cpp:125` | Int 4000 | A N | particle pool size, clamped 100..65535 (`g_cvars.cpp:127-132`; `src/playsim/p_effect.cpp:180`) |
| `gl_particles_style` | `hw_sprites.cpp:91` | Int 0 | A G | square / round / smooth particles (`hw_sprites.cpp:1531`, `:1537`) |
| `gl_fuzztype` | `hw_sprites.cpp:96` | Int 8 | A | fuzz shader choice (`hw_sprites.cpp:1284-1287`) |
| `gl_sprite_blend` | `hw_sprites.cpp:85` | Bool false | A G | alpha-blend versus alpha-test for sprites (`hw_sprites.cpp:1327`) |
| `gl_usecolorblending` | `hw_sprites.cpp:84` | Bool true | A G | color blend substitution (`hw_sprites.cpp:126`) |
| `gl_billboard_mode` | `hw_sprites.cpp:92` | Int 0 | A G | sprite billboarding (`hw_sprites.cpp:413`, `:1402`) |
| `gl_spriteclip` | `hw_sprites.cpp:86` | Int -1 | A | sprite floor clipping (`hw_sprites.cpp:667-668`, `:1097`) |
| `r_drawtrans` | `src/common/engine/renderstyle.cpp:39` | Bool true | none | translucency at all (`renderstyle.cpp:127`) |
| `r_drawfuzz` | `renderstyle.cpp:40` | Int 1 | A | fuzz style handling (`renderstyle.cpp:127-143`) |
| `transsouls` | `v_video.cpp:495` | Float 0.75 | A | alpha of the SoulTrans style (`hw_sprites.cpp:1301`) |
| `r_drawplayersprites` | `r_utility.cpp:111` | Bool true | none | held weapon drawing (`src/rendering/hwrenderer/scene/hw_weapon.cpp:1022`); the engine's `togglehud` writes it (`d_main.cpp:371-389`) |
| `r_actorspriteshadow` | `r_utility.cpp:122` | Int 0 | A G | engine sprite shadows (`r_utility.cpp:1264`) |
| `gl_bloom` | `src/common/rendering/hwrenderer/postprocessing/hw_postprocess_cvars.cpp:30` | Bool false | A | bloom pass (`hw_postprocess.cpp:78`, `:433`) |
| `gl_tonemap` | `hw_postprocess_cvars.cpp:41` | Int 0 | A | tonemap pass (`hw_postprocess.cpp:602`) |
| `gl_fxaa` | `hw_postprocess_cvars.cpp:53` | Int 0 | A G | FXAA (`hw_postprocess.cpp:358`) |
| `gl_ssao` | `hw_postprocess_cvars.cpp:61` | Int 0 | A G | SSAO (`hw_entrypoint.cpp:155`) |
| `gl_lens` | `hw_postprocess_cvars.cpp:47` | Bool false | A G | lens distortion (`hw_postprocess.cpp:304`) |
| `gl_precache` | `src/common/rendering/hwrenderer/data/hw_cvars.cpp:130` | Bool true | A | level precache (`src/rendering/hwrenderer/hw_precache.cpp:269`) |
| `gl_texture_filter` | `hw_cvars.cpp:124` | Int 0 | A G N | texture filtering (`src/common/rendering/gl/gl_samplers.cpp:122`) |
| `gl_mirrors` | `hw_cvars.cpp:57` | Bool true | A G | line mirrors (`src/rendering/hwrenderer/scene/hw_walls.cpp:1346`) |
| `gl_weaponlight` | `src/rendering/hwrenderer/scene/hw_lighting.cpp:37` | Int 0 | A | muzzle-flash extra light (`src/rendering/hwrenderer/scene/hw_lighting.h:19`) |
| `gl_light_models` | `src/rendering/hwrenderer/hw_models.cpp:47` | Bool true | A | declared, no reader found (agrees with report 12 §8) |
| `gl_coronas` | `src/rendering/hwrenderer/scene/hw_drawinfo.cpp:64` | Bool true | A | its only reader is commented out (`hw_drawinfo.cpp:934`) |
| `gl_sprite_distance_cull` | `hw_sprites.cpp:763` | Float 2000 | A G | sprites and models past this distance are not drawn; tested before the model lookup (`hw_sprites.cpp:786-787`) |
| `gl_line_distance_cull` | `src/rendering/hwrenderer/scene/hw_bsp.cpp:267` | Float 4000 | A G | walls past this distance are not drawn (`hw_bsp.cpp:271`) |
| `gl_light_distance_cull` | `src/playsim/a_dynlight.cpp:73` | Float 2000 | A G | dynamic lights past this distance are skipped (`src/rendering/hwrenderer/hw_dynlightdata.h:62`) |
| `gl_lite_shader` | `src/common/rendering/gl/gl_shader.cpp:55` | Bool false | A G | a reduced shader set (`gl_shader.cpp:715`) and forced Doom light mode (`src/g_level.cpp:164`) |
| `underwater_fade_scalar`, `blood_fade_scalar`, `pickup_fade_scalar`, `powerup_fade_scalar` | `src/rendering/2d/v_blend.cpp:58-61` | Float **0.0** each | A | screen tints for water, pain, pickups and powerups; 0 turns each off (`v_blend.cpp:125`, `:145`, `:164`, `:323`) |

(The last five rows added 2026-12-08; see 16_RENDERING_WORLD, Conflicts item 5.)

Client effect switches that are read **inside the playsim** (they only set `RF_INVISIBLE` or skip a
cosmetic spawn, but the code runs in play):

| Cvar | Def line | Type, default | Read at |
|---|---|---|---|
| `cl_rockettrails` | `src/playsim/p_effect.cpp:61` | Int 2 | `p_effect.cpp:445`; `src/playsim/p_mobj.cpp:4052` |
| `cl_pufftype` | `p_mobj.cpp:166` | Int 0 | `p_mobj.cpp:6377-6380` |
| `cl_bloodtype` | `p_mobj.cpp:167` | Int 0 | `p_mobj.cpp:6424`; `src/playsim/p_map.cpp:6926-6930` |
| `cl_maxdecals` | `g_cvars.cpp:102` | Int 20 | `src/playsim/a_decals.cpp:672`, `:702`, `:723` |
| `cl_missiledecals` | `p_mobj.cpp:164` | Bool true | `p_mobj.cpp:1631` |
| `cl_bloodsplats` | `p_map.cpp:102` | Bool true | `p_map.cpp:5359` |
| `cl_spreaddecals` | `g_cvars.cpp:48` | Bool true | not traced |

A mod effect that depends on puffs, blood or decals being visible should check these.

---

## 12. Gameplay switches (`sv_`, dmflags, compatflags)

Produced by `grep -rnE '^\s*(CUSTOM_)?CVARD?\s*\(\s*\w+\s*,\s*sv_\w+' src` (86 definitions) and
`grep -nE '^\s*CVAR\s*\(\s*(Flag|Mask)\s*,\s*compat_' src/d_main.cpp` (49). Every name here is readable
by bare name in play code and is the same on all peers.

### 12.1 The four containers

| Cvar | Def line | Flags | Notes |
|---|---|---|---|
| `dmflags` | `src/d_main.cpp:434` | SERVERINFO, NOINITCALL | not archived; callback re-centers views and pushes FOV (`d_main.cpp:434-461`) |
| `dmflags2` | `d_main.cpp:510` | SERVERINFO, NOINITCALL | callback stops automap, spying, chasecam (`d_main.cpp:510-545`) |
| `dmflags3` | `d_main.cpp:583` | SERVERINFO, NOINITCALL | |
| `compatflags`, `compatflags2` | `d_main.cpp:604`, `:612` | ARCHIVE, SERVERINFO, NOINITCALL | |
| `compatmode` | `d_main.cpp:621` | ARCHIVE, NOINITCALL | a local preset selector, not a server cvar |

Each `sv_` name below is a `Flag` (one bit) or `Mask` (several bits) view of a container. Setting a
flag sends `DEM_SINFCHANGEDXOR` for that one bit (`c_cvars.cpp:1116-1135`; `d_netinfo.cpp:684-706`), so
two flags changed in the same tic do not overwrite each other.

**In `dmflags`** (`d_main.cpp`): `sv_nohealth` :463, `sv_noitems` :464, `sv_weaponstay` :465,
`sv_falldamage` :466, `sv_oldfalldamage` :467, `sv_samelevel` :468, `sv_spawnfarthest` :469,
`sv_forcerespawn` :470, `sv_noarmor` :471, `sv_noexit` :472, `sv_infiniteammo` :473, `sv_nomonsters` :474,
`sv_monsterrespawn` :475, `sv_itemrespawn` :476, `sv_fastmonsters` :477, `sv_nojump` :478,
`sv_allowjump` :479, `sv_nofreelook` :480, `sv_allowfreelook` :481, `sv_nofov` :482,
`sv_noweaponspawn` :483, `sv_nocrouch` :484, `sv_allowcrouch` :485, `sv_cooploseinventory` :486,
`sv_cooplosekeys` :487, `sv_cooploseweapons` :488, `sv_cooplosearmor` :489, `sv_cooplosepowerups` :490,
`sv_cooploseammo` :491, `sv_coophalveammo` :492, `sv_instantreaction` :493; masks `sv_crouch` :496,
`sv_jump` :497, `sv_fallingdamage` :498, `sv_freelook` :499.

**In `dmflags2`** (`d_main.cpp`): `sv_weapondrop` :549, `sv_noteamswitch` :550, `sv_doubleammo` :551,
`sv_degeneration` :552, `sv_nobfgaim` :553, `sv_barrelrespawn` :554, `sv_keepfrags` :555,
`sv_norespawn` :556, `sv_losefrag` :557, `sv_respawnprotect` :558, `sv_samespawnspot` :559,
`sv_infiniteinventory` :560, `sv_killallmonsters` :561, `sv_noautomap` :562, `sv_noautomapallies` :563,
`sv_disallowspying` :564, `sv_chasecam` :565, `sv_disallowsuicide` :566, `sv_noautoaim` :567,
`sv_dontcheckammo` :568, `sv_killbossmonst` :569, `sv_nocountendmonst` :570, `sv_respawnsuper` :571,
`sv_nothingspawn` :572, `sv_alwaysspawnmulti` :573, `sv_novertspread` :574, `sv_noextraammo` :575.

**In `dmflags3`** (`d_main.cpp`): `sv_noplayerclip` :587, `sv_coopsharekeys` :588, `sv_localitems` :589,
`sv_nolocaldrops` :590, `sv_nocoopitems` :591, `sv_nocoopthings` :592, `sv_rememberlastweapon` :593,
`sv_pistolstart` :594.

**In `compatflags` / `compatflags2`:** 49 `compat_*` names, `d_main.cpp:695-743` (`compat_shortTex` :695
through `compat_fdteleport` :743; `compatflags` up to :726, `compatflags2` from :727).

### 12.2 Standalone `sv_` cvars

| Cvar | Def line | Type, default | Flags |
|---|---|---|---|
| `sv_cheats` | `src/console/c_cmds.cpp:78` | Bool false | SERVERINFO |
| `sv_unlimited_pickup` | `c_cmds.cpp:79` | Bool false | SERVERINFO |
| `sv_gravity` | `src/playsim/p_mobj.cpp:156` | Float 800 | SERVERINFO, NOSAVE, NOINITCALL |
| `sv_aircontrol` | `src/playsim/p_user.cpp:1072` | Float 0.00390625 | SERVERINFO, NOSAVE, NOINITCALL |
| `sv_singleplayerrespawn` | `p_user.cpp:103` | Bool false | SERVERINFO, CHEAT |
| `sv_damagefactormobj` | `src/playsim/p_interaction.cpp:98` | Float 1.0 | SERVERINFO, CHEAT |
| `sv_damagefactorfriendly` | `p_interaction.cpp:99` | Float 1.0 | SERVERINFO, CHEAT |
| `sv_damagefactorplayer` | `p_interaction.cpp:100` | Float 1.0 | SERVERINFO, CHEAT |
| `sv_ammofactor` | `p_interaction.cpp:101` | Float 1.0 | SERVERINFO, CHEAT |
| `sv_disableautohealth` | `p_interaction.cpp:856` | Bool false | ARCHIVE, SERVERINFO |
| `sv_fastweapons` | `src/playsim/p_pspr.cpp:96` | Int 0 | SERVERINFO |
| `sv_smartaim` | `src/playsim/p_map.cpp:103` | Int 0 | ARCHIVE, SERVERINFO |
| `sv_dropstyle` | `src/playsim/p_enemy.cpp:85` | Int 0 | SERVERINFO, ARCHIVE |
| `sv_corpsequeuesize` | `src/g_cvars.cpp:85` | Int 10 | ARCHIVE, SERVERINFO, NOINITCALL |
| `sv_portal_recursions` | `src/playsim/portal.cpp:42` | Int 4 | ARCHIVE, SERVERINFO |
| `sv_alwaystally` | `src/g_level.cpp:180` | Int 0 | SERVERINFO |

Other server cvars seen while building the list: `deathmatch` (`g_game.cpp:125`, latched), `teamplay`
(`g_game.cpp:256`), `alwaysapplydmflags` (`g_cvars.cpp:52`), `teamdamage` (`g_cvars.cpp:143`),
`fraglimit` (`d_main.cpp:264`), `timelimit` (`d_main.cpp:282`), `splashfactor` (`p_map.cpp:6326`),
`maxviewpitch` (`r_utility.cpp:1240`). This short list is not complete: it was not built by a full grep
of `CVAR_SERVERINFO`.

Engine user cvars (per player, synced), from `grep -rnE 'CVAR.*CVAR_USERINFO' src`: `autoaim`, `name`,
`color`, `colorset`, `skin`, `team`, `gender`, `neverswitchonpickup`, `movebob`, `fviewbob`, `stillbob`,
`wbobspeed`, `wbobfire`, `playerclass`, `classicflight`, `vertspread` (`src/d_netinfo.cpp:57-72`),
`wi_noautostartmap` (`src/wi_stuff.cpp:65`), `fov` (`p_user.cpp:140`).

**Can a mod change these?** Not from play code (§6.1). A mod menu can expose them (§6.3), and in a
netgame only a settings controller's change is sent (`d_netinfo.cpp:658-663`, `:688-695`).

---

## 13. Netplay and save-game notes

- **Who may change server cvars.** Player 0 starts as settings controller (`d_net.cpp:1724`); the
  arbitrator can add or remove others (`d_net.cpp:3086-3132`; `d_net.cpp:2631-2649`). Everyone else gets
  "Only setting controllers can change server CVAR" (`d_netinfo.cpp:660`). The flag is saved with the
  player (`p_user.cpp:1818`).
- **How changes travel.** `DEM_UINFCHANGED` (8), `DEM_SINFCHANGED` (9), `DEM_SINFCHANGEDXOR` (33)
  (`src/d_protocol.h:100-101`, `:125`), handled at `d_net.cpp:2266-2276`. They ride the tic command
  stream, so they apply at the same tic on every peer and are recorded in demos.
- **Join time.** The host sends all server cvars in a compact, name-sorted list with no names
  (`d_net.cpp:1568`; `c_cvars.cpp:1249-1266`, `:1281-1291`). Both sides must define the same set of server
  cvars, so all peers need the same mods with the same CVARINFO.
- **Host config.** In a netgame the host's server cvars come from `[<Game>.NetServerInfo]` and
  `.NetServerInfo.Mod`, not from the single-player sections (`d_net.cpp:1758-1761`;
  `gameconfigfile.cpp:862-877`).
- **Local engine cvars in play code.** `vr_momentum`, `vr_momentum_threshold`, `vr_recoil` and
  `vr_crouch_use_button` change the playsim and are not synced (§10). Two VR players with different
  settings would compute different player movement. This is in the stock engine, not something a mod
  can fix. **WALL** for forcing a common value: the only writers are each player's own menu and console.
- **Save games.** See §4.3. The design consequence: a `server` option is part of the saved game, a
  `user` or `nosave` option is part of the player's setup.

---

## 14. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| Bare-name cvar read | one pointer load and one memory read (`codegen.cpp:7449-7507`) | S, effectively free |
| `CVar.FindCVar` / `CVar.GetCVar` per call | a name-to-cvar map lookup (`c_cvars.cpp:1418-1427`); `GetCVar` adds a per-player map lookup (`g_game.cpp:654`) | S; cache the pointer if called for many actors per tic |
| `Actor.GetCVar("...")` per call | string to name, then the same lookups (`p_actionfunctions.cpp:402`) | S, but avoid in per-actor per-tic code |
| Setting a `user` or `server` cvar | one small net command | S |
| `handlerClass` callback | one VM call per set | S |
| `CVar.SaveConfig()` | rewrites the whole config file | M as a hitch; call rarely |

---

## 15. Start to finish: a mod option in the VR menu, read safely in play, kept in netplay

**1. Define it (CVARINFO).** Pick the scope by what reads it (§3).

```
server int  rs_enemy_tier    = 1;       // a game rule
user   bool rs_lefty_holster = false;   // a per-player preference the playsim uses
nosave bool rs_show_tips     = true;    // HUD only
```

**2. Put it in a menu (MENUDEF).** `VROptionsMenu` is declared `protected`
(`wadsrc/static/menudef.txt:2909`). A second `OptionMenu VROptionsMenu` block does not replace a protected
menu; its new items are appended after a separator (`src/common/menu/menudef.cpp:715-750`).
`AddOptionMenu` has no protection check at all and lets you pick the position
(`menudef.cpp:1268-1279`). It is linked from the main options menu
(`menudef.txt:367`). `OnOff` is a stock value list (`menudef.txt:328`).

```
OptionValue "RSTiers"
{
    0, "Easy"
    1, "Normal"
    2, "Hard"
}

OptionMenu "RSOptions"
{
    Title "RS OPTIONS"
    Option "Enemy tier",        "rs_enemy_tier",    "RSTiers"
    Option "Left-hand holster", "rs_lefty_holster", "OnOff"
    Option "Show tips",         "rs_show_tips",     "OnOff"
    StaticText " "
    SafeCommand "Reset to defaults", "resetcvar rs_enemy_tier rs_lefty_holster rs_show_tips"
}

AddOptionMenu "VROptionsMenu"
{
    StaticText " "
    Submenu "RS options", "RSOptions"
}
```

`AddOptionMenu "VROptionsMenu" after "VRWeaponOptions"` would place the entries after that item instead
of at the end (`menudef.cpp:820-850`).

**3. Read it in play code (ZScript).** Server cvar by bare name, user cvar through the player (§5.3).

```
class RSRules : EventHandler
{
    override void WorldTick()
    {
        int tier = rs_enemy_tier;                                  // same on every peer
        for (int i = 0; i < MAXPLAYERS; i++)
        {
            if (!playeringame[i]) continue;
            CVar c = CVar.GetCVar('rs_lefty_holster', players[i]); // that player's value
            bool lefty = c && c.GetBool();
            // use tier and lefty here
        }
    }
}
```

Register the handler in MAPINFO `GameInfo { AddEventHandlers = "RSRules" }`
(`src/gamedata/gi.cpp:395`). Read `rs_show_tips` only in ui code, with a bare name or `CVar.FindCVar`.

**4. Expect the delay.** A menu change to `rs_enemy_tier` or `rs_lefty_holster` reaches play code when
its net command runs, not in the same call (facts 4 and 5). Read the cvar when you need it; do not copy
it once at map start unless you mean "locked for this map".

**5. Netplay.** Nothing more is needed for reading. Only a settings controller can change
`rs_enemy_tier` (§13). Each player changes only their own `rs_lefty_holster`. Every peer must load the
same mod (§13, join time).

**6. Saves.** `rs_enemy_tier` comes back from the save and replaces what the player has set
(§4.3). If that is wrong for the option, make it `user` and read player 0's or the arbitrator's value,
or keep it `nosave` and accept that it is single-player only.

**7. Persist on Quest.** The config is written on clean exit (fact 8). To be safe against the app being
killed, save when the player leaves your menu. `Command` cannot do it, because `writeini` is an unsafe
command (§8.1). Two ways that work by code reading: a `SafeCommand "Save settings", "writeini"` item
(§8.2), or a small ui-scope call to `CVar.SaveConfig()` (`base.zs:697`) from your own menu class or
handler when the options menu closes.

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| Set an engine cvar from play or HUD script | setters abort without `CVAR_MOD` outside a menu event (`vmnatives.cpp:951-957`) | a MENUDEF item on that cvar; a mod Menu event; a player-triggered alias (§6.3, §8) |
| Run a console command from play or HUD script | no command native outside two private menu-item methods (`optionmenuitems.zs:233`, `:1223`); ACS p-code is a stub (`p_acs.cpp:10337-10344`) | `EventHandler.SendNetworkEvent` for mod logic; MENUDEF `Command` / `SafeCommand` for real commands |
| Ship engine cvar defaults with a mod | DEFCVARS is refused outside IWAD files (`d_defcvars.cpp:46-54`) | read the cvar and adapt; show a first-run hint; offer a menu item |
| Callback when an engine cvar changes | only C++ `CUSTOM_CVAR` bodies (`c_cvars.h:732-739`) | poll and compare per tic or per frame |
| Force one value of a local engine cvar on all peers | `vr_*`, `gl_*`, `cl_*` have no `SERVERINFO` flag (§10, §11) and script cannot write them | design play logic not to depend on them; mirror your own `server` cvar |
| Create a cvar at run time from script | no ZScript creator; `C_CreateCVar` is only called from CVARINFO and userinfo setup (`d_main.cpp:1808`; `d_netinfo.cpp:464`) | declare everything in CVARINFO; store dynamic data elsewhere |
| List cvars or read a cvar's flags from script | `struct CVar` has no such method (`base.zs:685-712`) | know your own cvars by name |
| Keep a `server` cvar out of save games | `CVAR_NOSAVE` is not reachable from CVARINFO; `nosave` drops the server flag too (`d_main.cpp:1714-1717`, `:1735-1739`) | use `user` and read the host's copy |
| Per-mod config sections | mod cvars are stored per game name only (`gameconfigfile.cpp:843-857`) | unique name prefix |
| Immediate read-back of a `server` cvar write | the write is a queued net command (`d_netinfo.cpp:654-679`) | keep working state in play objects |
| A `cheat` cvar that script and menus also respect | only `CmdSet` checks `CVAR_CHEAT` (`c_cvars.cpp:1598`) | check `sv_cheats` yourself before acting on the value |

---

## Not settled

1. **Config location on the headset: settled** (§4.2): `/sdcard/QuestZDoom/config/qzdoom.ini`.
2. **Quit paths: settled by reading** (§4.2). What is left is timing on a device: Java kills the
   process right after asking the native side to stop (`GLES3JNIActivity.java:441-463`), so whether any
   engine code still runs on a system close can only be seen on a headset. Test: change a mod cvar,
   close the app from the system menu, relaunch.
3. **Which `vr_*` cvars the Quest input code reads: settled** (§10). Eight are read by the wrapper;
   ten have no Quest reader, and two more have no reader in either repo.
4. **Default values in a fresh Quest install: settled** (bundled mods settled 2026-12-08; see
   29_LUMPS §9.4). The wrapper code adds no cvar overrides and ships no config file (§4.2).
   The stock `commandline.txt` and the six profile files are APK assets copied on first run
   (`GLES3JNIActivity.java:271`, `:288-293`) and are in the wrapper checkout: none has a `+set` or any
   cvar override; the only `+` command is `logfile` (`QuestZDoom:assets/commandline.txt:1`;
   `QuestZDoom:assets/profiles/commandline_Doom.txt:1`). So source defaults apply to every engine cvar.
   The stock line also loads `mods/laser-sight-0.5.5-vr.pk3` and `mods/Ultimate-Cheat-Menu.zip`. Their
   lumps are now read: the laser sight adds 13 `m8f_` user cvars, a key section with no binds, an
   option menu and an event handler; the cheat menu adds only a submenu to `OptionsMenu`. Neither
   changes an engine cvar (§4.2). The separate launcher app that rewrites `commandline.txt` is not in
   either repository.
5. **KEYCONF `defaultbind` with arbitrary command text.** By reading `c_bind.cpp:634-644` and
   `:901-913` the text runs in safe context when the key is pressed. Settle with a KEYCONF
   `defaultbind` to an unsafe command such as `writeini` and see whether it is refused.
6. **Unsafe-context set of a cvar that was still at its default.** `ForceSet` clears `ISDEFAULT` without
   filling the safe value (`c_cvars.cpp:271-276`), and the archive step then writes the safe value
   (`c_cvars.cpp:1587-1590`), which by reading is an empty string in that case. Settle by setting a
   never-touched engine cvar from a KEYCONF alias on a fresh config, quitting, and reading the ini.
7. **Calling `EventHandler.SendNetworkEvent` from `ModifyValue`.** Allowed by the scope rules as read
   (§7.2). Settle with a test compile and a set from the menu.
8. **`ModifyValue` during config load in the same session** (for example `reset2saved`,
   `doommenu.cpp:640-646`). It should run, since the handler exists by then. Not traced further.
9. **A stale config key colliding with a new CVARINFO name** (§3 gotchas). Settle by adding a key to
   `[Doom.UnknownConsoleVariables]` by hand and defining the same name in CVARINFO.
10. **`server` cvar set from play code in a real netgame.** §6.2 is from code reading. Settle with two
    peers and a script that sets a server cvar on a line special.
11. **What `use_action_spawn_yzoffset` does: settled** (§10, second table). The exact geometry belongs
    to the VR layer report.
12. **The full list of engine `CVAR_SERVERINFO` cvars** beyond the `sv_`, dmflags and compat families.
    Not built here (§12.2 says so).

---

## Conflicts with other reports

1. **`_BASELINE_FACTS.md` §5** lists 11 VR cvars "from `src/QzDoom/VrCommon.h:16-27`". Those lines are
   `EXTERN_CVAR` declarations, and they sit at `VrCommon.h:15-25`. The definitions number 59, in
   `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:56-161`, `src/playsim/p_actionfunctions.cpp:90` and
   `src/common/platform/win32/win32glvideo.cpp:78` (§10). `00_CAPABILITIES.md` §1.7 repeats the same 11.
2. **`_BASELINE_FACTS.md` §5 heading** says "VR cvars a mod can read or set". A mod can read all of
   them. It can set none from play or HUD script (`vmnatives.cpp:951-957`); only through a menu event or
   a player-triggered console command (§6.3, §8).
3. **`01_MELEE.md` line 67** says "`USE_OPENXR` is not defined anywhere in this tree (only
   `USE_OPENVR`, at `src/CMakeLists.txt:420`)". The Android makefile defines it:
   `mobile/Android_src.mk:15` has `-DUSE_OPENXR`, and `mobile/Android_src.mk:281` compiles
   `hw_openxrdevice.cpp`. The statement holds for the CMake (PC) build only.
4. **`01_MELEE.md` line 391** calls `vr_quake_haptic_level` "a **user cvar**" and says to read it with
   `CVar.GetCVar`. Its flags are `CVAR_ARCHIVE | CVAR_GLOBALCONFIG` (`hw_vrmodes.cpp:127`): it is a local
   client cvar, not a `CVAR_USERINFO` one. `CVar.GetCVar` still returns it (`c_cvars.cpp:1465-1471`), and
   a bare name works too. The value is the local machine's, not per player.
5. **`00_CAPABILITIES.md` lines 476-478** call `i_timescale` a WALL for mods because "`CVar.SetFloat`
   throws outside menu code ... and there is no script `ConsoleCommand`". Both statements are right for
   play code. By code reading there are still side doors: a MENUDEF `Slider` or `Command` on
   `i_timescale`, a mod Menu event, or a KEYCONF alias the player fires (§6.3, §8). The cvar's own
   callback refuses it in netgames (`src/d_main.cpp:217-234`). So it is a HACK that needs player input,
   not a WALL. Not run.
6. **`03_MECHS.md` line 44** says `vr_two_handed_weapons` is a cvar "a mod cannot clear outside menu
   code". Agreed for script. The same side doors as in item 5 apply, and a mod can also simply place
   `Option "Two Handed Weapons", "vr_two_handed_weapons", "OnOff"` in its own menu.
7. **`_BASELINE_FACTS.md` §4 and `00_CAPABILITIES.md` line 41** describe `VR_HapticEvent` as an empty
   function body, citing `src/QzDoom/qzdoom_common.cpp:65-67`. That engine file is not compiled for
   Quest (`grep -n qzdoom_common mobile/Android_src.mk`, no hits). The Quest build links the wrapper's
   version, which lower-cases the event name and forwards it to Java
   (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:379-390`). So the `ext_haptic_level_*`
   cvars in §10 do scale real calls on Quest (`src/common/console/c_cvars.cpp:1442-1453`). The Java
   side passes the event to an external haptics service, and only if one is bound
   (`GLES3JNIActivity.java:126-139`); with no such service installed the call ends there.
8. **This report's own first version** said the Quest readers of nine `vr_` cvars were unknown. They
   are now traced (§10). Earlier reports that say `vr_two_handed_weapons`, `vr_snapTurn` and the other
   input cvars are read only in `gl_openvr.cpp` describe the PC build; the Quest readers are in
   `VrInputDefault.cpp`.
