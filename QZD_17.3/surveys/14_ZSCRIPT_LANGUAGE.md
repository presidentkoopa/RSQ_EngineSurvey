# 14 — The ZScript language and the VM: what it can do and where it stops

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom). `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`; the engine's own content version is 4.14.3 (`src/version.h:51-53`). Read-only. Every
`path:line` is repo-relative at that tag. A path prefixed `QuestZDoom:` is in the Quest wrapper repo
(`github.com/emawind84/QuestZDoom`, tag `qzd17.3`), which builds this engine for the headset.

**The question:** on a stock QZD 17.3 install, what can ZScript itself do, and where are its limits? Which
`version` line should a mod declare, what does each step unlock, what does the compiler reject, what does the
VM abort on, and what can ZScript, DECORATE and ACS call in each other?

**How to read this.** Each capability is labelled **EXISTS** (shipped, works as is), **BUILDABLE** (works
with mod code), **HACK** (works, but through a side door with a cost) or **WALL** (the engine cannot do it;
the missing piece is named). Cost is **S / M / L** for Quest standalone.

**Nothing in this report was run. Every claim comes from reading the source at the tag.** Examples were not
compiled. Where a behaviour claim rests on reading one branch, it says "by code reading".

**File key.** After the first full path in a section, these base names are used:

| Short name | Full path |
|---|---|
| `sc_man_scanner.re` | `src/common/engine/sc_man_scanner.re` (keyword scanner) |
| `zcc_parser.cpp` | `src/common/scripting/frontend/zcc_parser.cpp` |
| `zcc-parse.lemon` | `src/common/scripting/frontend/zcc-parse.lemon` (the grammar) |
| `zcc_compile.cpp` | `src/common/scripting/frontend/zcc_compile.cpp` |
| `zcc_compile_doom.cpp` | `src/scripting/zscript/zcc_compile_doom.cpp` |
| `codegen.cpp` | `src/common/scripting/backend/codegen.cpp` |
| `codegen_doom.cpp` | `src/scripting/backend/codegen_doom.cpp` |
| `vmbuilder.cpp` | `src/common/scripting/backend/vmbuilder.cpp` |
| `types.cpp` | `src/common/scripting/core/types.cpp` |
| `scopebarrier.cpp` | `src/common/scripting/core/scopebarrier.cpp` |
| `symbols.cpp` | `src/common/scripting/core/symbols.cpp` |
| `vm.h`, `vmintern.h`, `vmexec.h`, `vmframe.cpp` | `src/common/scripting/vm/` |
| `thingdef.cpp` | `src/scripting/thingdef.cpp` |
| `base.zs`, `dynarrays.zs`, `maps.zs`, `dictionary.zs` | `wadsrc/static/zscript/engine/` |
| `doombase.zs`, `actor.zs` | `wadsrc/static/zscript/doombase.zs`, `wadsrc/static/zscript/actors/actor.zs` |

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Declare any version up to `"4.14.3"` with no warning | EXISTS | — | §2 |
| 2 | Declare a version above 4.14.3 | HACK: prints a red warning, still compiles at that version (by code reading) | — | §2.1 |
| 3 | Classes, inheritance, `virtual` / `override` / `abstract`, `sealed`, `final` classes | EXISTS | S | §5, §9 |
| 4 | Script structs as value types inside classes and as locals | EXISTS, but **no struct assignment** and no structs in dynamic arrays or maps | S | §5 |
| 5 | `Array<T>` of ints, doubles, strings, names, pointers | EXISTS | S | §6.2 |
| 6 | `Array<Vector3>`, `Array<SomeStruct>` | **WALL** (compile error) | — | §6.2 |
| 7 | `Map<K,V>` and `MapIterator<K,V>` with int-like or string keys | EXISTS at `version "4.10"`+ | S-M | §6.3 |
| 8 | Map with vector or struct values | **WALL** | — | §6.3 |
| 9 | `Dictionary` (string to string, serializes to a string) | EXISTS | S-M | §6.4 |
| 10 | `foreach` over arrays, maps, and four engine iterators | EXISTS at `version "4.10"`+ | S | §12 |
| 11 | Function pointers `Function<scope ret(args)>` | EXISTS at `version "4.12"`+; static and plain methods only | S (interpreter) | §7 |
| 12 | Function pointer to a `virtual` or `action` function | **WALL** | — | §7 |
| 13 | Multiple return values, `out` parameters, default and named arguments | EXISTS | S | §11 |
| 14 | Function overloading | **WALL** | — | §11 |
| 15 | Mixins, `extend class` / `extend struct` on your own classes, in any file of one ZSCRIPT lump (the lump plus everything it `#include`s) | EXISTS | — | §10 |
| 16 | `extend class Actor` (or any class the engine or another mod's ZSCRIPT lump defines) from a mod | **WALL** | — | §10 |
| 17 | Script-defined actor properties and flags (`property`, `flagdef`) | EXISTS | — | §10 |
| 18 | Global script variables | **WALL**; keep state in an object | — | §5.4 |
| 19 | 64-bit integers | **WALL** | — | §4 |
| 20 | `try` / `catch`, `goto` in functions | **WALL** | — | §12 |
| 21 | Script fields saved in save games automatically | EXISTS for every non-`transient` field of a saved object | S | §17 |
| 22 | Calling ZScript from ACS (`ScriptCall`) | EXISTS, static functions, seven argument types | S | §16 |
| 23 | Calling ACS from ZScript | EXISTS | S | §16 |
| 24 | DECORATE calling ZScript functions | EXISTS, but only functions with no `version()` above 2.0 | S | §16 |
| 25 | Runaway-loop protection | **WALL**: none exists; an endless loop hangs the game | — | §15 |
| 26 | Recursion depth limit | None found; deep recursion ends in a native crash, not a script error | — | §15 |
| 27 | JIT compilation of script on Quest | **WALL**: not built on Android; neither the engine makefile nor the Quest wrapper's build files enable it | — | §15.4 |
| 28 | Reading a cvar by bare name in script | EXISTS (not for userinfo cvars) | S | §13 |

---

## 1. Ten facts that shape everything

1. **The version is per ZSCRIPT lump, and it is the first token.** Each `ZSCRIPT` lump is parsed and
   compiled on its own with its own version (`src/scripting/thingdef.cpp:425-431`). The parser looks at the
   first token only (`src/common/scripting/frontend/zcc_parser.cpp:444-446`). No version line means version
   2.3 (`zcc_parser.cpp:477`), which turns the scope system off and makes everything `play` (§8).
2. **A too-high version is only a warning.** The check at `zcc_parser.cpp:469-473` prints "ZScript version
   mismatch" and goes on. The ceiling is `VER_MAJOR.VER_MINOR.VER_REVISION` = 4.14.3
   (`src/version.h:51-53`), not the 4.14.2 the engine's own `zscript.txt` declares.
3. **The version gates three different things:** which words are keywords (the scanner,
   `src/common/engine/sc_man_scanner.re:162-220`), how some expressions compile (the code generator, §2.3),
   and which engine API is visible (`version("x")` on declarations in the shipped `.zs`, §2.4).
4. **Classes are references. Script structs are values that cannot be copied whole.** A class-typed variable
   is always a pointer (`src/common/scripting/frontend/zcc_compile.cpp:2225-2228`). A script struct is
   embedded where it is declared, is passed to functions by reference (`zcc_compile.cpp:2605-2610`), and
   `a = b` between two structs is a compile error (`src/common/scripting/backend/codegen.cpp:2825-2840`).
5. **Containers hold one register's worth of data per element.** Dynamic array elements and map values must
   be an int, a float, a string or a pointer (`zcc_compile.cpp:2042-2055`, `:1962-1981`). Vectors and structs
   do not fit.
6. **Scope is checked at compile time.** `ui` code cannot write `play` data, `play` and data code cannot read
   `ui` data, and a function can only call across sides if the target is `clearscope` or `const`
   (`src/common/scripting/core/scopebarrier.cpp:155-209`). A class with no scope word is "data", and data
   code cannot call `play` functions.
7. **Function bodies compile after DECORATE is parsed.** Class layout, fields and defaults are built while
   the ZSCRIPT lump is compiled (`thingdef.cpp:428-432`); function bodies are resolved later in one batch
   (`thingdef.cpp:458-464`, `src/common/scripting/backend/vmbuilder.cpp:839-869`).
8. **There are no function overloads and no script globals.** One name, one function
   (`zcc_compile.cpp:2388-2389`). A non-native variable outside a class is an error
   (`zcc_compile.cpp:1665`).
9. **A runtime error does not skip one call. It ends the game session.** Null access, a bad array index and
   division by zero throw `CVMAbortException`; the main loop catches it and drops to the full-screen console
   (`src/d_main.cpp:1338-1343`, `:1227-1247`).
10. **Every non-`transient` script field is written to save games** by name
    (`src/common/scripting/core/symbols.cpp:389-405`). Renaming a field loses its saved value; the loader
    only logs a developer message (`symbols.cpp:423-428`).

---

## 2. Versions: which line to declare and what each step unlocks

### 2.1 The ceiling

| Fact | Citation |
|---|---|
| The engine's own scripts declare `version "4.14.2"` | `wadsrc/static/zscript.txt:1` |
| The compared ceiling is 4.14.3 | `src/version.h:51-53` |
| Parse of the directive: `major.minor` or `major.minor.revision`, anything else is "Bad version directive" | `zcc_parser.cpp:448-468` |
| Above the ceiling: a red `Printf` warning, no error, no clamp | `zcc_parser.cpp:469-473` |
| No directive: version 2.3 | `zcc_parser.cpp:475-479` |
| Included files inherit the root lump's version | `zcc_parser.cpp:324` |
| A `version` line inside an included file is a syntax error: the grammar has no top-level rule for it | `src/common/scripting/frontend/zcc-parse.lemon:183-188` |
| The compiler object gets the parsed version | `thingdef.cpp:431`; `zcc_compile.cpp:488` |

**What to declare.** `version "4.14.3"` is the highest value with no warning. `"4.14.2"` gives the same
language; the only gate between 4.14.1 and 4.14.3 is the `unsafe` keyword, which a mod cannot use anyway
(§2.2). Declare at least `"4.14.1"` to get the SpriteID / TranslationID / Sound helpers (§2.3).

**HACK: above the ceiling.** Exactly one feature in this source is gated above 4.14.3: writing `>>` with no
space to close two nested type brackets, for example `Array<class<Actor>>`, needs 4.15.1
(`zcc-parse.lemon:1008-1047`). Because the version check only warns, `version "4.15.1"` would switch it on,
by code reading. It costs a red warning at every start. Write `> >` instead (`zcc-parse.lemon:1006`).

### 2.2 Keywords by version (the scanner)

Built from `sc_man_scanner.re:124-220`: every keyword line that tests `ParseVersion`. Below the listed
version the word is a plain identifier.

| Version | Words that become keywords | Lines |
|---|---|---|
| 1.0 (always on in ZScript, since the floor is 2.3) | `name`, `out`, `transient`, `final`, `extend`, `protected`, `private`, `virtual`, `override`, `vararg`, `super`, `is`, `replaces`, `meta`, `deprecated`, `action`, `readonly`, `let` | `sc_man_scanner.re:162`, `:189`, `:191-195`, `:198-200`, `:205`, `:211-212`, `:214-215`, `:217-218`, `:220` |
| 2.4 | `ui`, `play`, `clearscope`, `virtualscope`, `version` | `sc_man_scanner.re:201-204`, `:216` |
| 3.4 | `internal` | `sc_man_scanner.re:219` |
| 3.7 | `flagdef` | `sc_man_scanner.re:186` |
| 4.9 | `nullptr` (same token as `null`) | `sc_man_scanner.re:208` |
| 4.10 | `mapiterator`, `foreach` | `sc_man_scanner.re:170`, `:179` |
| 4.12 | `function` (the `Function<...>` type), `sealed` | `sc_man_scanner.re:172`, `:209` |
| 4.14.2 | `unsafe` | `sc_man_scanner.re:180` |

Not gated: `map` (`sc_man_scanner.re:169`), `array` (`:171`), `mixin` (`:160`), `abstract` (`:178`), `property` (`:185`),
`static` (`:190`), `native` (`:187`), `const` (`:126`), `struct`, `class`, `enum` (`:158-161`).

`unsafe` is only accepted as `unsafe(internal)` on a struct (`zcc-parse.lemon:435`), and that is refused
outside the engine's own pk3 (`zcc_compile.cpp:759-768`).

**Reserved words that do nothing.** `long`, `ulong`, `char`, `volatile` and `auto` are scanner keywords
(`sc_man_scanner.re:137`, `:144`, `:155-156`, `:184`) with no entry in the ZScript token map
(`zcc_parser.cpp:125-290`; search: `grep -c "TK_Long\|TK_ULong\|TK_Char\b\|TK_Volatile\|TK_Auto\b"` on that
file gives 0). Using one anywhere, even as a variable name, hits "Unexpected token" (`zcc_parser.cpp:388-397`).

### 2.3 Compiler behaviour by version

Built from `grep -n "MakeVersion(" src --include=*.cpp --include=*.h --include=*.lemon` (60 hits outside the
parser's own check and the helper's definition). Every hit is in this table or in §16, except two that only
format a message (`codegen.cpp:97`, `:9674`).

| From version | What changes | Citation |
|---|---|---|
| below 2.4 | No scope system: every class, struct, field and function is forced to `play` | `zcc_compile.cpp:790-791`, `:981`, `:1541`, `:2502` |
| 2.4 | `ui` / `play` / `clearscope` are honoured | `zcc_compile.cpp:772`, `:954`, `:1523`, `:2483` |
| 3.3 | A default value on a parameter of an `override` is an error (a warning below) | `zcc_compile.cpp:2645-2656` |
| 3.7 | `>>` on a `uint` is an unsigned shift | `codegen.cpp:4612` |
| 3.7 | `return x;` in a void function is an error (a warning below) | `codegen.cpp:12118-12123` |
| 3.7.2 | Sizes of multi-dimensional arrays are read in declaration order | `zcc_compile.cpp:2292-2301` |
| 4.4 | An override may return a compatible pointer type instead of the exact type | `zcc_compile.cpp:2820`; `src/common/objects/dobjtype.cpp:733-739` |
| 4.9 | `uint` op `int` promotes the signed side to unsigned; signed/unsigned compare warnings | `codegen.cpp:3231-3243`, `:3944-3955` |
| 4.10 | `Map` and `MapIterator` types compile | `zcc_compile.cpp:1939-1943`, `:1991-1995` |
| 4.11.1 | `a = b` on dynamic arrays and maps means `a.Copy(b)`. Below: an error, or a pointer swap with a warning for `out` parameters | `codegen.cpp:2763-2817` |
| 4.11.100 | A bare function name is a value (needed for function pointers) | `codegen.cpp:6708-6716`, `:6728-6735`, `:7111-7119` |
| 4.12 | `TranslationID` is its own type and no longer converts to or from `int` | `codegen.cpp:1030-1041`, `:1631-1639`, `:3905-3914`, `:4207-4212`, `:5381`, `:5387`, `:167-171` |
| 4.12 | Passing a read-only native struct where a writable pointer is wanted is an error | `codegen.cpp:1971-1979` |
| 4.12 | A non-`const` method cannot be called through a `readonly<T>` struct pointer | `codegen.cpp:8864-8867`, `:9526-9530` |
| 4.12 | `let x = someReadonlyStruct;` gives a read-only pointer | `codegen.cpp:12843-12851` |
| 4.12 | Returning fewer values than declared is an error (a warning below) | `codegen.cpp:12128-12131` |
| 4.12 | `SpecialBounceHit` overrides are matched strictly (pointer constness is ignored below) | `zcc_compile.cpp:2840`, `:2922` |
| 4.13 | Named arguments may come in any order and before all required ones are given | `codegen.cpp:9744`, `:9822-9829`, `:9847-9850` |
| 4.14.1 | `null` converts to `SpriteID`, `TextureID`, `TranslationID` (as 0) | `codegen.cpp:1869-1874` |
| 4.14.1 | `Sound.IsValid()`; `TranslationID` gets `IsValid/IsNull/Exists/SetInvalid/SetNull`; `SpriteID` gets `IsValid/IsEmpty/IsFixed/IsKeep/Exists/SetInvalid/SetEmpty/SetFixed/SetKeep` | `codegen.cpp:8911-8926`, `:8928-8967`, `:8971-9030` |
| 4.15.1 | `>>` may close nested type brackets (above the ceiling, §2.1) | `zcc-parse.lemon:1010`, `:1024`, `:1038` |

### 2.4 Engine API by version

**How the gate works.** A declaration marked `version("x")` is invisible to a file whose version is lower.
The checks: function calls (`codegen.cpp:9669-9684`), fields (`codegen.cpp:6794-6800`), types
(`zcc_compile.cpp:2192-2196`), `class<T>` restrictions (`zcc_compile.cpp:2145-2149`), parent classes
(`zcc_compile.cpp:900-903`) and overrides (`zcc_compile.cpp:2851-2854`). An override may not add its own
`version()` (`zcc_compile.cpp:2780-2788`).

**How `deprecated("x")` works.** The symbol stays usable at every version. A file at version x or higher
gets a warning; a lower file gets none (`codegen.cpp:9685-9697`).

Every version-gated declaration in the shipped scripts. Built with
`grep -rn 'version *( *"' wadsrc/static/zscript` (81 lines).

| Needs | Declaration | Line |
|---|---|---|
| 2.4 | `struct GIFont` | `base.zs:739` |
| 2.4 | `class BrokenLines` | `base.zs:842` |
| 2.4 | `struct Translation` | `base.zs:951` |
| 2.4 | `struct RenderEvent`, `WorldEvent`, `PlayerEvent`, `ConsoleEvent`, `ReplaceEvent` | `wadsrc/static/zscript/events.zs:59`, `:69`, `:112`, `:121`, `:133` |
| 2.4 | `class StaticEventHandler`, `class EventHandler` | `events.zs:147`, `:222` |
| 2.4 | `struct UiEvent`, `struct InputEvent` | `wadsrc/static/zscript/engine/inputevents.zs:1`, `:85` |
| 2.4 | `Inventory.AlterWeaponSprite`, `Inventory.DrawPowerup` | `wadsrc/static/zscript/actors/inventory/inventory.zs:1184`, `:1259` |
| 2.4 | `struct WBPlayerStruct`, `struct WBStartStruct` | `wadsrc/static/zscript/ui/statscreen/types.zs:6`, `:17` |
| 2.4 | `struct StrifeDialogueNode`, `struct StrifeDialogueReply` | `wadsrc/static/zscript/ui/menu/conversationmenu.zs:35`, `:54` |
| 2.4 | `struct FOptionMenuSettings` | `wadsrc/static/zscript/engine/ui/menu/optionmenu.zs:35` |
| 2.4 | `struct KeyBindings`, `OptionValues`, `JoystickConfig`; `class Menu`, `class MenuDescriptor` | `wadsrc/static/zscript/engine/ui/menu/menu.zs:36`, `:49`, `:57`, `:96`, `:371` |
| 2.4 | `class MenuItemBase` | `wadsrc/static/zscript/engine/ui/menu/menuitembase.zs:7` |
| 2.5 | `Powerup.GetPowerupIcon` | `wadsrc/static/zscript/actors/inventory/powerups.zs:279` |
| 2.5 | `class InterBackground`, `struct PatchInfo`, `class StatusScreen` | `wadsrc/static/zscript/ui/statscreen/statscreen.zs:3`, `:13`, `:43` |
| 3.7 | `struct ReplacedEvent` | `events.zs:140` |
| 4.5 | `struct Translate` | `doombase.zs:59` |
| 4.10 | `struct VMFunction` | `base.zs:1037` |
| 4.11 | `GetIfExists` and `CheckValue` on all 16 map backings (32 lines) | `maps.zs:13-14`, `:45-46`, `:77-78`, `:109-110`, `:141-142`, `:173-174`, `:205-206`, `:234-235`, `:268-269`, `:300-301`, `:332-333`, `:364-365`, `:396-397`, `:428-429`, `:460-461`, `:492-493` |
| 4.12 | `struct NetworkCommand`, `class NetworkBuffer` | `events.zs:11`, `:37` |
| 4.12 | `StaticEventHandler.NetworkCommandProcess` | `events.zs:202` |
| 4.12 | `EventHandler.SendNetworkCommand`, `SendNetworkBuffer` | `events.zs:226-227` |
| 4.12 | `Actor.SetAnimation`, `SetAnimationUI`, `SetAnimationFrameRate`, `SetAnimationFrameRateUI`, `SetModelFlag`, `ClearModelFlag`, `ResetModelFlags` | `actor.zs:1340-1341`, `:1343-1344`, `:1346-1348` |
| 4.12 | `Actor.A_SetAnimation`, `A_SetAnimationFrameRate`, `A_SetModelFlag`, `A_ClearModelFlag`, `A_ResetModelFlags` | `actor.zs:1351`, `:1356`, `:1361`, `:1366`, `:1371` |

The actor flags `MISSILEMORE`, `MISSILEEVENMORE`, `FIREDAMAGE`, `ICEDAMAGE`, `LOWGRAVITY`,
`SHORTMISSILERANGE`, `LONGMELEERANGE`, `QUARTERGRAVITY`, `FIRERESIST`, `HERETICBOUNCE`, `HEXENBOUNCE`,
`DOOMBOUNCE` and `HIGHERMPROB` are marked deprecated since 4.13 in the native flag table
(`src/scripting/thingdef_data.cpp:419-420`, `:430-440`), and the script fields `bMissileMore` and
`bMissileEvenMore` carry "Use missilechancemult property instead" (`thingdef_data.cpp:944-954`).

`deprecated("x")` appears on 110 shipped declarations, from 2.3 to 4.8 (count from
`grep -rno 'deprecated *( *"[0-9.]*"' wadsrc/static/zscript`). They are not listed here.

**Minimal example.**

```
// ZSCRIPT (root of the mod). The version line must be the first token.
version "4.14.3"
#include "zscript/rs/core.zs"
```

---

## 3. Files, includes, namespaces, load order

| Rule | Citation |
|---|---|
| Every lump named `ZSCRIPT` is compiled, in load order, each as its own translation unit | `thingdef.cpp:420-432` |
| `#include "path"` at top level. A path starting `./` or `../` is relative to the including file | `zcc-parse.lemon:205-208`; `zcc_parser.cpp:48-76` |
| Each file is included once per unit | `zcc_parser.cpp:106-110` |
| The root lump is parsed to its end first; then each included file, in the order the includes were first seen. All of it goes into one syntax tree and one compiler run: **one ZSCRIPT lump plus all its includes is one translation unit** | `zcc_parser.cpp:482-499`; `thingdef.cpp:425-431` |
| An include path is looked up by full name across every loaded archive, not only the mod's own. Two mods that ship a file at the same path both get the same one (by code reading) | `zcc_parser.cpp:485`; `src/common/filesystem/source/filesystem.cpp:564-595` |
| A mod file that has the same path as an engine include is a fatal error ("is overriding core lump") | `zcc_parser.cpp:490-496` |
| Parse errors stop the load before compiling | `zcc_parser.cpp:512-516` |
| Any compile error in a lump stops the load; warnings only print a count | `thingdef.cpp:434-443` |
| Each mod file gets its own namespace whose parent is the last namespace with the same or a lower file number. Later files see earlier files' top-level structs, enums and constants, not the reverse | `zcc_parser.cpp:540`; `symbols.cpp:520-536` |
| Order at startup: all ZSCRIPT lumps, then all DECORATE, then flag fields, then every function body | `thingdef.cpp:458-464` |

Top level may hold only mixin classes, classes, structs, enums, constants and includes
(`zcc-parse.lemon:183-188`).

---

## 4. Types

Built from the grammar's type rules (`zcc-parse.lemon:872-954`), `DetermineType`
(`zcc_compile.cpp:1800-2164`) and the type table (`types.cpp:305-505`).

| Type | Notes | Citation |
|---|---|---|
| `int`, `uint` | 32-bit. Usable everywhere | `zcc_compile.cpp:1832-1839` |
| `sbyte`/`int8`, `byte`/`uint8`, `short`/`int16`, `ushort`/`uint16` | **Fields only.** As a local or parameter they are a type error | `zcc-parse.lemon:872-875`; `zcc_compile.cpp:1816-1831`; token aliases `zcc_parser.cpp:216-219` |
| `bool` | | `zcc_compile.cpp:1841-1843` |
| `double` | 64-bit | `zcc_compile.cpp:1849-1851` |
| `float` | 32-bit as a field, 64-bit as a local or parameter | `zcc_compile.cpp:1845-1847` |
| `float32`, `float64` | Named symbols for the two sizes | `types.cpp:490-491` |
| 64-bit integers | **WALL.** `long` and `ulong` are reserved but unmapped (§2.2) | `sc_man_scanner.re:155-156` |
| `string` | Value type with methods (§14.6). `..` concatenates, `~==` compares without case | `types.cpp:320`, `:492`; `zcc-parse.lemon:1712`, `:1759` |
| `name` | Interned, case-insensitive, an int inside | `types.cpp:321`; `zcc_compile.cpp:1857-1859` |
| `color` | 32-bit, with `.r .g .b .a` byte access | `types.cpp:323`, `:335`, `:340-350` |
| `sound` | Sound id; a string converts | `types.cpp:322`; `base.zs:360-366` |
| `state` | Pointer to an actor state | `types.cpp:324`; `zcc_compile.cpp:1873-1875` |
| `statelabel` | State label for jump functions | `zcc_compile.cpp:1907-1909`; `types.cpp:325` |
| `textureid`, `spriteid`, `translationid` | Distinct int-like ids with helper methods (§2.3) | `zcc_compile.cpp:1911-1921`; `types.cpp:327-329` |
| `voidptr` | Opaque pointer | `zcc_compile.cpp:1903-1905` |
| `vector2`, `vector3` | Doubles. Literals `(x, y)` and `(x, y, z)`. `.xy` on a vector3 | `zcc-parse.lemon:884-885`, `:1487-1507`; `types.cpp:352`, `:364` |
| `vector4` | Doubles `x y z w`, with `.xyz` and `.xy`. Literal `(x, y, z, w)` | `types.cpp:379-394`; `zcc-parse.lemon:1476-1486` |
| `quat` | Quaternion, same layout as vector4. Built with `Quat(x,y,z,w)`; helpers in `QuatStruct` | `types.cpp:445-460`, `:500`; `codegen.cpp:8713-8730`; `base.zs:961-972` |
| `fvector2`, `fvector3`, `fvector4`, `fquat` | 32-bit float versions for fields; they become the double type as locals and return values | `types.cpp:397-442`, `:462-478`, `:501-504`; `zcc_compile.cpp:2412-2427` |
| `class<T>` | Class pointer restricted to T and its children; bare `class` means any | `zcc-parse.lemon:998-1004`, `:1049-1055`; `zcc_compile.cpp:2119-2152` |
| `SomeClass` | Always a reference | `zcc_compile.cpp:2225-2228` |
| `readonly<T>` | Read-only pointer to a class or struct | `zcc-parse.lemon:923-933` |
| `SomeEnum` | An enum type name is compiled as plain `int` | `zcc_compile.cpp:2221-2224` |
| `let` | Type taken from the initializer | `zcc-parse.lemon:891`; `zcc_compile.cpp:1885-1887` |
| `T name[N]`, `T name[N][M]` | Fixed arrays (§6.1) | `zcc-parse.lemon:1259-1265` |
| `Array<T>`, `Map<K,V>`, `MapIterator<K,V>`, `Function<...>` | §6, §7 | `zcc-parse.lemon:970-996` |
| `@Type` | Engine files only | `zcc_compile.cpp:1889-1896` |

Casts are written as calls: `int(x)`, `uint(x)`, `double(x)`, `bool(x)`, `name(x)`, `sound(x)`, `state(x)`,
`color(...)`, `SpriteID(x)`, `TextureID(x)`, `TranslationID(x)` (`codegen.cpp:8528-8564`). A class cast is
`ClassName(obj)`, a checked cast (`FxDynamicCast`, `codegen.cpp:8504-8512`), or
`(class<T>)(nameOrString)` (`zcc-parse.lemon:1523-1530`).

**Gotchas.**
- `float` silently changes size between a field and a local. Use `double` unless you need the smaller field.
- A struct, dynamic array or map as a **return type** is not possible: arrays and maps are errors
  (`zcc_compile.cpp:2402-2411`), and a struct return type is turned into a pointer
  (`zcc_compile.cpp:2396-2401`). Fill an `out` parameter instead.

---

## 5. Classes, structs, native structs

### 5.1 Classes

**What it does.** `class RSThing : Parent flags { ... }` (`src/common/scripting/frontend/zcc-parse.lemon:239-250`).
With no parent the class derives from `Object` (`src/common/scripting/frontend/zcc_compile.cpp:842-845`). A
dotted parent name is refused (`zcc_compile.cpp:859`). A variable of class type is always a reference
(`zcc_compile.cpp:2225-2228`).

| Class flag | Effect | Citation |
|---|---|---|
| `abstract` | Cannot be created; may hold `abstract` functions | `zcc-parse.lemon:259`; `zcc_compile.cpp:927`; `src/common/scripting/backend/codegen.cpp:5839-5843` |
| `final` | Nothing may derive from it | `zcc-parse.lemon:260`; `zcc_compile.cpp:865-868`, `:936` |
| `sealed(A, B)` (4.12) | Only the listed class names may derive from it | `zcc-parse.lemon:266`; `zcc_compile.cpp:869-872`, `:941-951` |
| `ui`, `play` | Sets the side of every member (§8). Both together is an error | `zcc-parse.lemon:262-263`; `zcc_compile.cpp:956-969` |
| `replaces X` | Actor replacement | `zcc-parse.lemon:264` |
| `version("x")` | Hides the class from files below x | `zcc-parse.lemon:265`; `zcc_compile.cpp:930-933` |
| `native` | The class must already exist in the engine, so a mod cannot use it | `zcc-parse.lemon:261`; `zcc_compile.cpp:874-887` |

There is no `clearscope` class flag in the grammar (`zcc-parse.lemon:258-266`). `internal` on a class is an
error (`zcc_compile.cpp:832-835`).

**Creating objects.** `new("RSThing")` or `new('RSThing')`; a bare `new()` inside a class method creates that
method's own class (`codegen.cpp:8692-8711`). At run time `new` refuses abstract classes, any `Actor`
("Cannot create actors with 'new'") and any `VisualThinker` (`src/scripting/backend/codegen_doom.cpp:1017-1032`).
A `Thinker` made with `new` is registered with the level (`codegen_doom.cpp:1041-1048`). Actors come from
`Actor.Spawn` (`wadsrc/static/zscript/actors/actor.zs:765`).

**A class body may hold** fields, functions, mixin statements, enums, structs, states, a default block,
constants, properties, flagdefs and `static const` arrays (`zcc-parse.lemon:336-345`). Fields cannot have
initializers: a field name takes only an optional array size (`zcc-parse.lemon:1252-1265`).

### 5.2 Script structs

**What it does.** `struct RSHit { ... }` at top level or inside a class (`zcc-parse.lemon:406-416`, `:339`).
A struct body may hold fields, functions, enums, constants, `static const` arrays and flagdefs
(`zcc-parse.lemon:446-450`). No parent, no states, no defaults, no mixins.

| Rule | Citation |
|---|---|
| A script struct is embedded by value in the class or struct that declares a field of its type, and may be a local variable | `zcc_compile.cpp:2234`; `codegen.cpp:12794-12803` |
| `a = b` between two structs: **compile error** "Struct assignment not implemented yet". Between two `out` struct parameters it only swaps the pointers, with a warning | `codegen.cpp:2825-2840` |
| Passed to functions by reference, always | `zcc_compile.cpp:2605-2610` |
| The "read-only unless `out`" rule for struct parameters is commented out in the source, so by code reading a callee can write through any struct parameter | `zcc_compile.cpp:2607-2608` |
| As a return type it becomes a pointer | `zcc_compile.cpp:2396-2401` |
| No `virtual`, `override` or `abstract` functions | `zcc_compile.cpp:2915-2918` |
| `new()` with no argument is refused inside a struct method | `codegen.cpp:8696-8700` |
| Field qualifiers allowed: `private`, `protected`, `deprecated`, `readonly`, `internal`, `transient`, `ui`, `play`, `native`, `version`. `meta` is not | `zcc_compile.cpp:1502-1513` |
| Struct flags: `ui`, `play`, `clearscope`, `version("x")`. `native` on a struct inside a class is an error | `zcc-parse.lemon:430-436`; `zcc_compile.cpp:276-279` |
| Cannot be a dynamic array element or a map value (§6) | `zcc_compile.cpp:2042-2055`, `:1962-1981` |
| Can be the element of a fixed array | `zcc_compile.cpp:2327` |

**Gotcha.** With no copy operator, "snapshot this struct" means copying each field by hand. Vectors are the
exception: `vector2/3/4` and `quat` assign and return by value (`zcc_compile.cpp:2396`, `codegen.cpp:2748`).

### 5.3 Native structs

Engine types such as `Sector`, `Line`, `PlayerInfo` and `CVar` are `struct ... native`. A variable of such a
type is always a pointer and can never be instantiated by script (`zcc_compile.cpp:2229-2233`). Assigning an
element of an engine array (for example `players[i]`, `doombase.zs:22`) to a local pointer is allowed
(`codegen.cpp:2730-2736`).

### 5.4 No globals

A non-native variable outside a class or struct is refused: "Cannot declare non-native global variables"
(`zcc_compile.cpp:1663-1666`). The engine's own globals are native fields of a hidden struct named `_`
(`wadsrc/static/zscript/engine/base.zs:194-238`, `wadsrc/static/zscript/doombase.zs:2-26`). A mod keeps
global state in an object it can find again: a `Thinker` (`doombase.zs:149`) or an event handler
(`wadsrc/static/zscript/events.zs:147`, `:222`; found with `Find`, `events.zs:151`, `:224`).

**Minimal example.**

```
struct RSHit
{
	Vector3 where;
	double force;
	Actor victim;
}

class RSTracker : Thinker
{
	RSHit last;                 // embedded by value
	Array<Actor> seen;
	transient int scratch;      // not saved

	void Record(Actor a, Vector3 p, double f)
	{
		last.where = p;         // field by field: no struct assignment
		last.force = f;
		last.victim = a;
		if (seen.Find(a) == seen.Size()) seen.Push(a);
	}
}
```

`Find` returns the array size when nothing matches (`src/common/scripting/core/dynarrays.cpp:69-72`;
`src/common/utility/tarray.h:371-380`).

---

## 6. Containers

### 6.1 Fixed arrays

`int a[8];`, `double grid[4][4];` as fields or locals (`zcc-parse.lemon:1259-1265`, `:2349-2356`).

| Rule | Citation |
|---|---|
| The size must be a positive integer constant | `zcc_compile.cpp:2311-2321` |
| Total size under 2 GB | `zcc_compile.cpp:2322-2326` |
| A field array must give its size | `zcc_compile.cpp:1574-1580` |
| A local may take its size from a `{...}` initializer; an initializer on a multi-dimensional local is "not implemented yet" | `zcc_compile.cpp:3361-3377`; `zcc-parse.lemon:2369-2386` |
| More initializers than elements is an error | `codegen.cpp:13167` |
| Whole-array assignment is an error ("Cannot assign arrays") | `codegen.cpp:2742-2747` |
| Every index is bounds-checked at run time; a bad index aborts the VM (§15.2) | `codegen.cpp:8171-8186`; `src/common/scripting/vm/vmexec.h:994-1033` |
| A constant index out of range is a compile error | `codegen.cpp:8019` |
| `static const int T[] = { ... };` in a class, struct or function: constant data, ints, floats or pointers only | `zcc-parse.lemon:2028-2046`; `zcc_compile.cpp:1273-1298` |
| A function's fixed arrays and structs together may not pass 512 KB | `codegen.cpp:12798-12803` |

### 6.2 Dynamic arrays: `Array<T>`

**What it does.** A growable array. The compiler maps the element type to one of eight native backing
structs (`src/common/scripting/core/types.cpp:2356-2382`):

| Element type | Backing struct | Declared at |
|---|---|---|
| 8-bit int | `DynArray_I8` | `wadsrc/static/zscript/engine/dynarrays.zs:4` |
| 16-bit int | `DynArray_I16` | `dynarrays.zs:24` |
| 32-bit int (`int`, `uint`, `name`, and any other type held in a 4-byte int register) | `DynArray_I32` | `dynarrays.zs:44` |
| 32-bit float | `DynArray_F32` | `dynarrays.zs:65` |
| `double` | `DynArray_F64` | `dynarrays.zs:85` |
| Non-object pointer (`class<T>`, `state`, native struct pointers, `voidptr`) | `DynArray_Ptr` | `dynarrays.zs:105` |
| Object pointer (any class instance) | `DynArray_Obj` | `dynarrays.zs:125` |
| `string` | `DynArray_String` | `dynarrays.zs:145` |

**The surface.** Every member of every backing struct, with its line in `dynarrays.zs`. Built by reading the
file (164 lines).

| Member (all lines in `dynarrays.zs`) | I8 | I16 | I32 | F32 | F64 | Ptr | Obj | String |
|---|---|---|---|---|---|---|---|---|
| `readonly int Size` | :6 | :26 | :46 | :67 | :87 | :107 | :127 | :147 |
| `void Copy(other)` | :8 | :28 | :48 | :69 | :89 | :109 | :129 | :149 |
| `void Move(other)` | :9 | :29 | :49 | :70 | :90 | :110 | :130 | :150 |
| `void Append(other)` | :10 | :30 | :50 | :71 | :91 | :111 | :131 | :151 |
| `int Find(item) const` | :11 | :31 | :51 | :72 | :92 | :112 | :132 | :152 |
| `int Push(item)` | :12 | :32 | :52 | :73 | :93 | :113 | :133 | :153 |
| `vararg uint PushV(item, ...)` | — | — | :53 | — | — | — | — | :154 |
| `bool Pop()` | :13 | :33 | :54 | :74 | :94 | :114 | :134 | :155 |
| `void Delete(uint index, int deletecount = 1)` | :14 | :34 | :55 | :75 | :95 | :115 | :135 | :156 |
| `void Insert(uint index, item)` | :15 | :35 | :56 | :76 | :96 | :116 | :136 | :157 |
| `void ShrinkToFit()` | :16 | :36 | :57 | :77 | :97 | :117 | :137 | :158 |
| `void Grow(uint amount)` | :17 | :37 | :58 | :78 | :98 | :118 | :138 | :159 |
| `void Resize(uint amount)` | :18 | :38 | :59 | :79 | :99 | :119 | :139 | :160 |
| `int Reserve(uint amount)` | :19 | :39 | :60 | :80 | :100 | :120 | :140 | :161 |
| `int Max() const` | :20 | :40 | :61 | :81 | :101 | :121 | :141 | :162 |
| `void Clear()` | :21 | :41 | :62 | :82 | :102 | :122 | :142 | :163 |

Element access is `arr[i]`, bounds-checked against the live size (`codegen.cpp:8173-8177`;
`vmexec.h:1021-1033`). `arr.Size()` is an intrinsic (`codegen.cpp:9096`).

**Rules and gotchas.**
- **`Array<Vector3>`, `Array<Vector2>`, `Array<Quat>`, `Array<RSHit>` do not compile**: "Base type for dynamic
  array types must be integral" (`zcc_compile.cpp:2042-2055`). Use parallel `Array<double>`, or an
  `Array<RSNode>` of small class objects.
- `a = b` copies the contents at version 4.11.1 and up, and is an error below (`codegen.cpp:2763-2790`).
- A dynamic array cannot be a function's return type (`zcc_compile.cpp:2402-2406`). Pass it as a parameter:
  arrays always go by reference (`zcc_compile.cpp:46-49`, `:2605-2610`).
- `PushV` exists only for 32-bit int and string arrays, and aborts the VM if a later argument has the wrong
  type (`src/common/scripting/core/dynarrays.cpp:431`, `:1038`).
- `foreach` reads the size once before the loop and indexes without a bounds check
  (`codegen.cpp:11714-11747`, `:8172`). **Do not shrink an array inside a `foreach` over it.**
- Pushing or inserting into an object array has extra type checks at the call (`codegen.cpp:9113-9160`).

### 6.3 `Map<K, V>` and `MapIterator<K, V>` (version 4.10+)

**What it does.** A hash map. Key: `string`, or any type held in a 4-byte int register (`int`, `uint`, `name`).
Anything else is "not implemented yet" (`zcc_compile.cpp:1951-1961`). Value: one int, float, string or
pointer; vectors and structs are refused (`zcc_compile.cpp:1962-1983`). The compiler picks one of 16 backing
structs (`types.cpp:2773-2830`):

| Value type | int key: map / iterator | string key: map / iterator |
|---|---|---|
| 8-bit int | `maps.zs:2` / `:21` | `maps.zs:257` / `:276` |
| 16-bit int | `maps.zs:34` / `:53` | `:289` / `:308` |
| 32-bit int | `maps.zs:66` / `:85` | `:321` / `:340` |
| 32-bit float | `maps.zs:98` / `:117` | `:353` / `:372` |
| `double` | `maps.zs:130` / `:149` | `:385` / `:404` |
| Object pointer | `maps.zs:162` / `:181` | `:417` / `:436` |
| Other pointer | `maps.zs:194` / `:213` | `:449` / `:468` |
| `string` | `maps.zs:223` / `:242` | `:481` / `:500` |

**The surface.** All 16 map structs have the same 12 members at the same offsets from the struct line S;
shown for `Map_I32_I32` (S = 66). Built by reading `wadsrc/static/zscript/engine/maps.zs` (511 lines).

| Map member | Offset | In `Map_I32_I32` |
|---|---|---|
| `void Copy(other)` | S+2 | `maps.zs:68` |
| `void Move(other)` | S+3 | `:69` |
| `void Swap(other)` | S+4 | `:70` |
| `void Clear()` | S+5 | `:71` |
| `uint CountUsed() const` | S+6 | `:72` |
| `V Get(K key)` | S+8 | `:74` |
| `bool CheckKey(K key) const` | S+9 | `:75` |
| `V GetIfExists(K key) const` (4.11) | S+11 | `:77` |
| `V, bool CheckValue(K key) const` (4.11) | S+12 | `:78` |
| `void Insert(K key, V value)` | S+14 | `:80` |
| `void InsertNew(K key)` | S+15 | `:81` |
| `void Remove(K key)` | S+16 | `:82` |

Fifteen of the 16 iterator structs have seven members at fixed offsets from the struct line T; shown for
`MapIterator_I32_I32` (T = 85):

| Iterator member | Offset | In `MapIterator_I32_I32` |
|---|---|---|
| `bool Init(map)` | T+2 | `maps.zs:87` |
| `bool ReInit()` | T+3 | `:88` |
| `bool Valid()` | T+5 | `:90` |
| `bool Next()` | T+6 | `:91` |
| `K GetKey()` | T+8 | `:93` |
| `V GetValue()` | T+9 | `:94` |
| `void SetValue(V value)` | T+10 | `:95` |

**The odd one:** `MapIterator_I32_Ptr` (`maps.zs:213-221`) has no `ReInit` and no `Valid`: `Init` `:215`,
`Next` `:216`, `GetKey` `:218`, `GetValue` `:219`, `SetValue` `:220`.

**Rules and gotchas.**
- A map cannot be a return type (`zcc_compile.cpp:2407-2411`). Assignment copies at 4.11.1+
  (`codegen.cpp:2791-2818`). A map iterator cannot be assigned at all (`codegen.cpp:2819-2824`).
- `foreach (k, v : map)` builds a hidden iterator and calls `Init`, `Next`, `GetKey`, `GetValue`
  (`codegen.cpp:11874-11910`). `foreach (k, v : iterator)` calls `ReInit` first (`codegen.cpp:11842-11868`),
  so by code reading it cannot compile on a `MapIterator<int, class<T>>` (the odd one above).
- `Get` is not `const` (`maps.zs:74`) while `GetIfExists` is (`:77`). **`Get` on a missing key inserts it**
  with a zero, null or empty value and invalidates live iterators
  (`src/common/scripting/core/maps.cpp:118-139`, `:141-153`); use `CheckKey` or `GetIfExists` when you only
  want to look.
- Map iterators are saved as empty objects and re-created on load (`types.cpp:2958-2976`). Do not keep an
  iteration alive across tics that a save can split.

```
class RSScore : Thinker
{
	Map<Name, int> kills;

	void Add(Name what)
	{
		kills.Insert(what, kills.GetIfExists(what) + 1);
	}

	void Dump()
	{
		foreach (k, v : kills)
			Console.Printf("%s: %d", k, v);
	}
}
```

(`Console.Printf`: `base.zs:680`. A `Name` key is the pattern the engine itself uses,
`base.zs:197`, `wadsrc/static/zscript/engine/service.zs:96`.)

### 6.4 `Dictionary`

A string-to-string store as a class, with a text form. Whole file: `wadsrc/static/zscript/engine/dictionary.zs`.

| Member | Line |
|---|---|
| `class Dictionary` | `dictionary.zs:8` |
| `static Dictionary Create()` | `:10` |
| `void Insert(String key, String value)` | `:12` |
| `void Remove(String key)` | `:13` |
| `String At(String key) const` | `:18` |
| `static Dictionary FromString(String s)` | `:25` |
| `String ToString() const` | `:30` |
| `class DictionaryIterator` | `:41` |
| `static DictionaryIterator Create(Dictionary dict)` | `:43` |
| `bool Next()` | `:52` |
| `String Key() const` | `:58` |
| `String Value() const` | `:64` |

Keys are case-sensitive (`dictionary.zs:6`). The iterator is documented as not serializable; keep it in a
`transient` field (`dictionary.zs:38-39`). `ToString` / `FromString` make it the simplest way to put a table
into a string cvar or a network string.

**Quest cost for all containers: S** per operation. Maps and dictionaries allocate; build them once, not
per tic.

---

## 7. Function pointers (version 4.12+)

**What it does.** `Function<scope returns(args)>` holds a reference to a script function
(`zcc-parse.lemon:1069-1076`). The scope word (`ui`, `play` or `clearscope`) is required
(`zcc-parse.lemon:1062-1066`). `Function<void>` is an untyped handle that cannot be called
(`zcc-parse.lemon:1078-1085`; `codegen.cpp:9489-9498`).

| Rule | Citation |
|---|---|
| The `function` keyword needs version 4.12; a function name as a value needs 4.11.100 | `src/common/engine/sc_man_scanner.re:172`; `codegen.cpp:6708-6716` |
| A static function converts to a pointer of the same signature | `codegen.cpp:1794-1798` |
| A plain (non-virtual, non-action) method also converts; `self` becomes the first argument | `codegen.cpp:1799-1804` |
| **Virtual and action functions cannot be pointed to** | `codegen.cpp:1811-1815`, `:12715`, `:12728-12732` |
| The conversion happens on assignment, in `let`, and in an explicit cast `(Function<...>)(expr)` | `codegen.cpp:1829-1836`, `:12830-12834`; `zcc-parse.lemon:1532-1540` |
| Side rule: source and target side must match, or the source must be data/clearscope | `src/common/scripting/core/scopebarrier.cpp:211-216` |
| Call with `fn.Call(args)` | `codegen.cpp:9485-9493` |
| No named arguments and no varargs in a pointer call | `codegen.cpp:9799-9803`; `zcc-parse.lemon:1091-1099` |
| Look one up by name at run time: `Object.FindFunction(cls, 'Name')` returns `Function<void>`; cast it to a typed pointer before calling | `base.zs:783`; `src/common/scripting/interface/vmnatives.cpp:1417-1424`; `base.zs:772` |
| An actor property may be backed by a function pointer field; the Default block value is the string `"Class::Function"` | `src/scripting/zscript/zcc_compile_doom.cpp:653-683` |
| Saved as class name plus function name; on load a missing class or function is an error line and a null pointer | `types.cpp:3103-3120`, `:3132-3152` |
| A function that calls through a pointer is never JIT-compiled | `codegen.cpp:9740`; `src/common/scripting/vm/vmframe.cpp:282` |

```
class RSEase
{
	static clearscope double Linear(double t) { return t; }
	static clearscope double Square(double t) { return t * t; }
}

class RSMover : Thinker
{
	Function<clearscope double(double)> curve;

	void Setup(bool soft)
	{
		if (soft) curve = RSEase.Square;
		else curve = RSEase.Linear;
	}

	double At(double t) { return curve.Call(t); }
}
```

Not compiled here. If the implicit conversion in `Setup` is refused, write the explicit cast
`(Function<clearscope double(double)>)(RSEase.Square)`.

**Gotcha.** Calling through a null function pointer is a VM abort, not a crash: the compiler puts a null
check before the call (`codegen.cpp:10146-10152`; `vmexec.h:1947-1954`, message "tried to write to address
zero."). It still ends the session (§15.2), so test for `null` first.

---

## 8. Scopes: `ui`, `play`, `clearscope`, data

### 8.1 The model

Every class, struct, field and function sits on one side: **ui**, **play**, or **data** (no side). The
checker lives in one function (`scopebarrier.cpp:155-209`).

- A class marked `ui` or `play` gives that side to all its members (`zcc_compile.cpp:1525-1531`,
  `:2485-2489`). A child of a `ui` or `play` class inherits the side and cannot change it
  (`zcc_compile.cpp:970-977`).
- A class with neither word is **data**. `Object` children, `Dictionary`, your own helper classes.
- `Thinker` is `play` (`doombase.zs:149`), so every `Actor` is `play` (`actor.zs:77`). `Menu` is `ui`
  (`wadsrc/static/zscript/engine/ui/menu/menu.zs:96`), `StatusBarCore` is `ui`
  (`wadsrc/static/zscript/engine/ui/statusbar/statusbarcore.zs:7`), `StaticEventHandler` is `play`
  (`events.zs:147`).
- A data field or method takes the side of whatever holds it or calls it (`scopebarrier.cpp:174-178`;
  `codegen.cpp:7703-7709`).
- With no `version` line (2.3) all of this is off and everything is `play` (`zcc_compile.cpp:790-791`,
  `:981`, `:1541`, `:2502`).

### 8.2 What the compiler rejects

`from` is the side of the function being compiled. Built from `scopebarrier.cpp:180-208`.

| From | Read `ui` data | Read `play` data | Write `ui` data | Write `play` data | Call `ui` function | Call `play` function |
|---|---|---|---|---|---|---|
| `ui` | yes | yes | yes | **no** | yes | **no** |
| `play` | **no** | yes | **no** | yes | **no** | yes |
| data / `clearscope` | **no** | yes | **no** | **no** | **no** | **no** |

- Read failures print "Can't read ui field X from play context" (`scopebarrier.cpp:180-184`, raised at
  `codegen.cpp:7695-7701`).
- Call failures print "Can't call play function X from ui context" (`scopebarrier.cpp:204-208`, raised at
  `codegen.cpp:8466-8472`, `:9561-9567`).
- A write failure makes the target not writable, so the assignment fails with "Expression must be a
  modifiable value" (`codegen.cpp:7651-7663`, `:2854`).
- **Two exceptions to the call rule.** A function marked `clearscope` is callable from every side: its side
  flags are dropped by the checker (`scopebarrier.cpp:163-164`). A function marked `const` is callable across
  sides (`scopebarrier.cpp:204`), and inside it `self` is a read-only pointer (`thingdef.cpp:169`;
  `codegen.cpp:7648-7649`).
- `new` on a `ui` or `play` class from another side is a compile error, and checked again at run time
  (`codegen.cpp:5847-5856`; `scopebarrier.cpp:220-226`).

### 8.3 Where each word may be written

| Place | Allowed | Rejected | Citation |
|---|---|---|---|
| Class | `ui`, `play` | both together; changing an inherited side | `zcc-parse.lemon:262-263`; `zcc_compile.cpp:961-964`, `:970-975` |
| Struct | `ui`, `play`, `clearscope` (to stop inheriting the outer class's side) | `ui` with `play`; `clearscope` at top level only warns "Useless" | `zcc-parse.lemon:431-433`; `zcc_compile.cpp:774-786` |
| Field | `ui`, `play` | `clearscope` and `virtualscope` on a field in a mod ("Invalid qualifiers"); two scope words | `zcc_compile.cpp:1502-1513`, `:1549-1564` |
| Function | one of `ui`, `play`, `clearscope`, `virtualscope` | two of them; `virtualscope` on a static function; `ui` on an `action` function | `zcc_compile.cpp:2554-2569`, `:2548-2552`; `zcc_compile_doom.cpp:1259-1262` |
| Override | nothing: it inherits the parent's side | any scope word ("Attempt to change scope for virtual function") | `zcc_compile.cpp:2859-2863`, `:2874-2875` |
| Function pointer type | `ui`, `play`, `clearscope` (one is required) | `virtualscope`, none | `zcc-parse.lemon:1062-1066` |

`virtualscope` means "the side of the object's real class". It is resolved at compile time when the type is
known, and by a run-time check (`OP_SCOPE`) when the object's type is data (`codegen.cpp:10111-10126`;
`vmexec.h:857-867`; `scopebarrier.cpp:228-232`). `Object.Destroy` and `OnDestroy` use it
(`base.zs:785`, `:788`).

**Gotchas.**
- A helper class with no scope word is data, and **data code cannot call `play` functions or write `play`
  fields**. A utility class that pokes actors must be declared `play`, or its functions must be `static play`.
- `ui` code can read everything and change nothing in the game. To change the game from `ui`, send a network
  event (row 3 and row 10 of `COVERAGE.md`; `events.zs:226`).
- The rule is about how the code is written, not about which machine runs it. Netplay consequences belong
  to report `22_NETPLAY_SYNC` (not written yet).

```
class RSHelper play        // without 'play' the call below would not compile
{
	static void Shove(Actor a, double speed, double angle) { a.Thrust(speed, angle); }
}
```

(`Thrust` is a plain `play` method, `actor.zs:860`. Many `A_` functions are `clearscope`, for example
`A_StartSound` at `actor.zs:1199`, and those can be called from anywhere.)

---

## 9. Declaration qualifiers

Built from the grammar's flag rules (`zcc-parse.lemon:1355-1372`, `:1295-1353`, `:1374-1375`) and the two
"not allowed" lists (`zcc_compile.cpp:1502-1513` for fields, `:2434-2439` for functions).

| Word | On a field | On a function | Citation |
|---|---|---|---|
| `virtual` | error | Adds a slot to the class's virtual table. Classes only | `zcc_compile.cpp:2478`, `:2912`, `:2917` |
| `override` | error | Must match an existing virtual, else "Attempt to override non-existent virtual function". Omitting it on a matching name is also an error | `zcc_compile.cpp:2843-2847`, `:2908-2911`, `:2920-2927` |
| `final` | error | Parsed (`zcc-parse.lemon:1360`) but never read for functions: `grep ZCC_Final zcc_compile.cpp` finds only the class case (`:936`) and the field ban (`:1503-1504`). **By code reading it has no effect on a script method.** `static` and `action` set the real final flag | `zcc_compile.cpp:2520`; `zcc_compile_doom.cpp:1269` |
| `abstract` | error | No body allowed; the class must be `abstract`; every concrete child must override it | `zcc_compile.cpp:2794-2798`, `:2832-2836`, `:2959-2968` |
| `static` | error (use `static const` arrays) | No `self`. Cannot combine with `virtual`, `override`, `abstract`, `action` | `zcc_compile.cpp:2520-2538` |
| `action` | error | Actor classes only; gets `invoker` and state info as hidden arguments; may list `(actor, overlay, weapon, item)`; cannot be `const` or `ui` | `zcc-parse.lemon:1295-1313`; `zcc_compile.cpp:2443-2468`; `zcc_compile_doom.cpp:1252-1278`; `thingdef.cpp:173-199` |
| `native` | must be exported by the engine | must be exported by the engine | `zcc_compile.cpp:1611-1622`, `:2572-2584` |
| `vararg` | — | native functions only | `zcc_compile.cpp:2505-2508` |
| `const` (after the parameter list) | — | Read-only `self`; callable across sides; not on static functions; an override cannot add it | `zcc-parse.lemon:1375`; `zcc_compile.cpp:2543-2546`, `:2864-2868`; `thingdef.cpp:169` |
| `readonly` | Script cannot write it | error | `zcc_compile.cpp:1520`, `:2434` |
| `internal` | With `readonly`: writable only from the file that declares it | error | `zcc_compile.cpp:1521`; `codegen.cpp:188-191` |
| `private` | Only code in the declaring class | same. An override cannot add it | `zcc_compile.cpp:1517`, `:2475`, `:2869-2873`; `codegen.cpp:6916-6922`, `:8397-8401` |
| `protected` | Declaring class and descendants | same | `zcc_compile.cpp:1518`, `:2476`; `codegen.cpp:6926-6934`, `:8402-8405` |
| `transient` | Not saved | Accepted and ignored: it is not in the function ban list and nothing reads it | `zcc_compile.cpp:1522`, `:2434`; `src/common/scripting/core/symbols.cpp:398` |
| `meta` | One value per class, read-only in code; a property can set it from the Default block. Classes only | error | `zcc_compile.cpp:1566-1569`, `:1503`, `:2434`; `codegen.cpp:7640-7644`; `zcc_compile_doom.cpp:485-488`; example `actor.zs:283` |
| `deprecated("ver" [, "message"])` | Warning for files at or above `ver` | same | `zcc-parse.lemon:1315-1334`; `codegen.cpp:9685-9697` |
| `version("ver")` | Hidden below `ver` | same; not on an override | `zcc-parse.lemon:1336-1353`; `zcc_compile.cpp:1668-1676`, `:2780-2788` |
| `ui`, `play`, `clearscope`, `virtualscope` | §8.3 | §8.3 | |
| `latent` | error | error. Also has no scanner keyword, so it cannot be typed | `zcc_compile.cpp:1503`, `:2434` |

Parameter words: `out` (§11), and `in` and `optional`, which the grammar accepts
(`zcc-parse.lemon:1443-1445`) but the compiler never reads (`grep "ZCC_In\b\|ZCC_Optional" zcc_compile.cpp`
finds nothing); `optional` has no scanner keyword either. `in` is a keyword at every version
(`sc_man_scanner.re:173`) and is not in the grammar's identifier fallback list (`zcc-parse.lemon:956-957`), so
it cannot be used as a variable name.

**Gotcha.** A `native` field is always treated as transient by the script side (`zcc_compile.cpp:1544-1547`);
the engine saves native fields itself.

---

## 10. Mixins, `extend`, enums, constants, defaults, properties, flagdefs

| Feature | What it does | Limits | Citation |
|---|---|---|---|
| `mixin class RSBlink { ... }` + `mixin RSBlink;` in a class | The mixin body is copied into the class before compiling. May hold everything a class body can except another `mixin` statement | The mixin must be defined in the **same ZSCRIPT lump or its includes**: "Mixin X does not exist". Mixins are collected before any class, so the order of files does not matter (`zcc_compile.cpp:497-515`) | `zcc-parse.lemon:570-578`, `:593-601`, `:349-354`; `zcc_compile.cpp:109-126`, `:176-201` |
| `extend class X { ... }` | Adds members to a class | X must be defined in the same translation unit: the same ZSCRIPT lump or any file it includes (§3). **Extending your own class from another file of your mod works.** The class must come before the `extend` in parse order (root lump first, then includes in order), or it is "cannot be found in the current translation unit". **A mod cannot `extend class Actor`**, or any class of the engine or of another mod | `zcc-parse.lemon:225-236`; `zcc_compile.cpp:141-155`, `:529-535` |
| `extend struct X { ... }` | Same for structs | Same unit only, struct first | `zcc-parse.lemon:418-427`; `zcc_compile.cpp:395-409` |
| `enum RSMode : uint8 { A, B = 4, C }` | Named integer constants; the first is 0, each next is previous + 1 | Values must be integers. The enum name used as a type is plain `int` | `zcc-parse.lemon:471-532`; `zcc_compile.cpp:1167`, `:2221-2224` |
| `const NAME = expr;` | Compile-time constant: int, float or string | Top level, class or struct. Other types: "Bad type for constant definiton" | `zcc-parse.lemon:454-461`; `zcc_compile.cpp:1150-1177` |
| `Default { ... }` | Actor defaults: `Property values;`, `+FLAG`, `-FLAG` | Actor classes only: "Non-actor classes may not have defaults" | `zcc-parse.lemon:797-866`; `zcc_compile_doom.cpp:843-847` |
| `property Name: field1, field2;` | Makes `Name v1 v2;` legal in Default blocks, writing the fields | Actor classes only. Field types: bool, name, sound, color, int, float, string, class pointer, function pointer, vectors. A single-bool property may be written with no value | `zcc-parse.lemon:364-370`; `zcc_compile_doom.cpp:105-112`, `:457-466`, `:603-693` |
| `flagdef Name: field, bit;` | Makes `+Name` legal in Default blocks and adds a `bName` variable | The field must be a 4-byte int. Works on non-actors too (only `bName`, no Default syntax). The bit number feeds `1 << bit` (`:217`) | `zcc-parse.lemon:372-379`; `zcc_compile_doom.cpp:163-217` |
| `States { ... }` | Actor state machine | Actor classes only; sprite names are exactly 4 characters | `zcc-parse.lemon:619-625`; `zcc_compile_doom.cpp:1026`, `:1101` |

**Minimal example.**

```
mixin class RSTiered
{
	int tierbits;
	meta int startTier;
	property StartTier: startTier;
	flagdef Elite: tierbits, 0;
}

class RSGrunt : Actor
{
	mixin RSTiered;
	Default
	{
		RSGrunt.StartTier 2;
		+RSGrunt.Elite
	}
}
```

Not compiled here. A script property is stored under `ClassName.PropName`, where the class is the one
whose body holds the `property` line (`zcc_compile_doom.cpp:91`, `:141-143`), so the Default block must use
the two-part name (`zcc_compile_doom.cpp:726-737`, `:761-768`). A flagdef is stored under both the bare and
the class-qualified name (`zcc_compile_doom.cpp:200-209`). A mixin's property takes the name of the class
that mixes it in, because the mixin body is copied in first (`zcc_compile.cpp:176-201`).

---

## 11. Functions: returns, `out`, defaults, named arguments

| Feature | Rule | Citation |
|---|---|---|
| Multiple return values | `int, double F()` and `return a, b;` | `zcc-parse.lemon:1126-1130`, `:1156`, `:2066-2072` |
| Receiving them | `[a, b] = F();` into existing variables, or `let [a, b] = F();` to declare. The right side must be a function call | `zcc-parse.lemon:2306-2327`; `zcc_compile.cpp:3558`, `:3580` |
| How many | The VM gives a call a fixed array of 8 return slots, guarded only by an `assert` | `src/common/scripting/vm/vm.h:56`; `vmexec.h:879-882` |
| Return types | No dynamic arrays, no maps; structs come back as pointers; `fvector*` become `vector*` | `zcc_compile.cpp:2396-2427` |
| `out` parameters | `void F(out int n)` or the `&` form. The argument must be a modifiable value. No default value | `zcc-parse.lemon:1444`, `:1422-1430`; `zcc_compile.cpp:2611-2613`, `:2637-2640`; `codegen.cpp:9998-10005` |
| Default arguments | Constant expressions only. After the first defaulted parameter, all must have defaults | `zcc_compile.cpp:2697-2700`, `:2740-2743` |
| Defaults on an `override` | Error from 3.3: the parent's defaults are always used | `zcc_compile.cpp:2645-2656`, `:2886-2891` |
| Named arguments | `F(a, speed: 4)`. Below 4.13 a named argument must come after all required ones and in order; from 4.13 the order is free | `zcc-parse.lemon:1919-1925`; `codegen.cpp:9744`, `:9813-9850` |
| Skipped arguments | `F(a, , c)`: an empty slot takes the default | `zcc-parse.lemon:1913-1916` |
| Varargs | Script functions cannot declare `...` | `zcc_compile.cpp:2505-2508` |
| **Overloading** | None. A second function of the same name in a class is a redefinition error | `zcc_compile.cpp:2388-2389`, `:624-625` |
| Virtual dispatch | `override` required; a non-abstract class must implement every inherited abstract function | `zcc_compile.cpp:2908-2911`, `:2959-2968` |
| `Super.F()` | Calls the parent's version | `zcc-parse.lemon:1468-1474` |
| Missing `return` in a non-void function | Compile error | `src/common/scripting/backend/vmbuilder.cpp:880-894` |
| Calling a function without `()` | "Function 'X' used without ()" below 4.11.100; a function value from then on | `codegen.cpp:6762`, `:6708-6716` |

```
class RSGeo
{
	static clearscope double, bool SafeDiv(double a, double b)
	{
		if (b == 0) return 0, false;
		return a / b, true;
	}

	static clearscope void MinMax(out double lo, out double hi, double a, double b)
	{
		lo = min(a, b);
		hi = max(a, b);
	}
}

// in some method:
//   let [q, ok] = RSGeo.SafeDiv(x, y);
//   double lo, hi;
//   RSGeo.MinMax(lo, hi, 3, 9);
```

---

## 12. Control flow and operators

Built from the statement and expression rules (`zcc-parse.lemon:1561-1868`, `:2007-2401`).

| Construct | Notes | Citation |
|---|---|---|
| `if` / `else` | | `zcc-parse.lemon:2254-2273` |
| `switch` / `case` / `default` | The value is a name, or it is cast to int; case labels must be constants and get the same treatment. There is no string switch | `zcc-parse.lemon:2275-2298`; `codegen.cpp:10984-10988`, `:11209-11222` |
| `while`, `until`, `do ... while`, `do ... until` | `until (x)` loops while x is false | `zcc-parse.lemon:2122-2156`, `:2223-2232` |
| `for (init; cond; step)` | Several step expressions with commas | `zcc-parse.lemon:2158-2175`, `:2239-2248` |
| `foreach (v : array)` (4.10) | Fixed and dynamic arrays; §6.2 gotcha | `zcc-parse.lemon:2177-2186`; `codegen.cpp:11714-11747` |
| `foreach (k, v : map)` (4.10) | Maps and map iterators | `zcc-parse.lemon:2188-2198`; `codegen.cpp:11796-11820` |
| `foreach (Type v : it)` | `it` must be an `ActorIterator` or `ThinkerIterator` | `zcc-parse.lemon:2213-2221`; `codegen_doom.cpp:1107-1120` |
| `foreach (v, pos, flags : it)` and the one- and two-variable forms | `it` must be a `BlockThingsIterator` or `BlockLinesIterator` | `zcc-parse.lemon:2200-2211`; `codegen_doom.cpp:1211-1224`, `:1308-1312`, `:1340-1352` |
| `break`, `continue`, `return` | `break`/`continue` outside a loop is an error | `zcc-parse.lemon:2050-2072`; `codegen.cpp:12059` |
| `goto` in a function | **WALL.** `goto` exists only inside `States` blocks | `zcc-parse.lemon:678-708`; the statement list at `:2007-2022` has no goto |
| `try` / `catch` / `throw` | **WALL.** No grammar rule (search: `grep -n "TRY\|CATCH\|THROW" zcc-parse.lemon` is empty). The VM's own TRY opcodes are compiled out (`#if 0`) | `vmexec.h:952-962` |
| `a ? b : c` | | `zcc-parse.lemon:1860-1868` |
| Arithmetic `+ - * / % **` | `**` is power | `zcc-parse.lemon:1657-1686` |
| Bit ops `& \| ^ ~ << >> >>>` | These bind **tighter** than comparisons (the grammar says so itself); `>>` on a `uint` is unsigned from 3.7 | `zcc-parse.lemon:155-160`, `:1697-1711`; `codegen.cpp:4612` |
| Comparisons `< > <= >= == != ~==` and `<>=` | `~==` is approximate for numbers and case-insensitive for strings; `<>=` is a three-way compare token | `zcc-parse.lemon:1718-1763` |
| `is` | `obj is "ClassName"` type test | `zcc-parse.lemon:1743-1747` |
| `..` | String concatenation | `zcc-parse.lemon:1712-1716`; `codegen.cpp:4815` |
| `dot`, `cross` | Vector products as infix words | `zcc-parse.lemon:1687-1696`; `sc_man_scanner.re:196-197` |
| `sizeof`, `alignof` | Not on constants | `zcc-parse.lemon:1639-1654`; `codegen.cpp:2443` |
| Assignment forms `= += -= *= /= %= <<= >>= >>>= &= \|= ^=`, `++`, `--` | | `zcc-parse.lemon:1790-1850`, `:1561-1571`, `:1619-1628` |
| Vector literals | `(x, y)`, `(x, y, z)`, `(x, y, z, w)` | `zcc-parse.lemon:1476-1507` |

**Gotcha.** Because `&`, `|` and `^` bind tighter than `==`, `a & MASK == 0` means `(a & MASK) == 0` here.
That is the opposite of C. Use parentheses anyway so the line reads the same to everyone.

---

## 13. Functions the compiler knows by name

These are not declared in any `.zs` file. `FxFunctionCall::Resolve` turns the name into code
(`src/common/scripting/backend/codegen.cpp:8423-8736`). Built by reading that function's `switch`.

| Name | Arguments | Notes | Citation |
|---|---|---|---|
| `exp log log10 sqrt ceil floor round` | 1 double | | `codegen.cpp:63-84` |
| `sin cos tan asin acos atan` | 1 double | **Degrees**, both ways | `codegen.cpp:72-77` |
| `sinh cosh tanh` | 1 double | | `codegen.cpp:79-81` |
| `abs` | 1 | Type follows the argument | `codegen.cpp:8667-8672` |
| `min`, `max` | 2 or more | | `codegen.cpp:8645-8650` |
| `clamp` | 3 | Built from max then min | `codegen.cpp:8653-8664` |
| `atan2(y, x)`, `VectorAngle(x, y)` | 2, or 1 vector | Degrees | `codegen.cpp:8675-8689` |
| `Random(min, max)`, `Random()` | 0 or 2 | With no arguments: 0-255. `Random[name](...)` names the generator | `codegen.cpp:8603-8614`; `wadsrc/static/zscript/engine/base.zs:799-805` |
| `FRandom(min, max)` | 2 | | `codegen.cpp:8617-8623` |
| `RandomPick(...)`, `FRandomPick(...)` | 1 or more | | `codegen.cpp:8626-8634` |
| `Random2(mask)` | 0 or 1 | | `codegen.cpp:8636-8642` |
| `SetRandomSeed(seed)` | 1 | | `codegen.cpp:8587-8593` |
| `CRandom CFRandom CRandomPick CFRandomPick CRandom2 CSetRandomSeed` | as above | The "C" forms use a separate client-side generator set, meant for HUD code | `codegen.cpp:8595-8642`; `base.zs:801-803` |
| `int() uint() bool() double() float() name() sound() state() color() SpriteID() TextureID() TranslationID()` | 1 (color: more) | Explicit casts | `codegen.cpp:8528-8564` |
| `Quat(...)`, `FQuat(...)` | 1 to 4 | Quaternion value | `codegen.cpp:8713-8730` |
| `new(cls)`, `new()` | 0 or 1 | §5.1 | `codegen.cpp:8692-8711` |
| `GetClass()`, `GetParentClass()`, `GetClassName()` | 0 | On `self`; also as methods on any object or class pointer | `codegen.cpp:8566-8585`, `:9424-9470` |
| `ClassName(obj)` | 1 | Checked cast to a class visible in this file | `codegen.cpp:8504-8519` |
| `GetDefaultByType(cls)` | 1 | Read-only defaults of an actor class | `src/scripting/backend/codegen_doom.cpp:438-447` |
| `Default` | — | The defaults of the current actor class; not in static functions | `codegen_doom.cpp:267-292` |
| Any line special by name, for example `Door_Open(...)`, `ACS_Execute(...)` | per special | Checked against the special's min and max argument count; needs a function context | `codegen_doom.cpp:456-485` |
| A line special name with no `()` | — | The special's number as an int constant | `codegen_doom.cpp:299-312` |
| `CallACS(...)`, `ACS_NamedExecuteWithResult(...)` | 1 to 5 | §16 | `codegen_doom.cpp:450-455` |
| Any cvar by bare name | — | Reads the cvar. Userinfo cvars are refused: "Use GetCVar() instead" | `codegen.cpp:6839-6849` |

**Intrinsic methods on built-in types** (also in `codegen.cpp`, not in `.zs`):

| On | Methods | Citation |
|---|---|---|
| vectors | `Length()`, `LengthSquared()`, `Sum()`, `Unit()`, `Angle()`; `PlusZ(z)` on vector3 | `codegen.cpp:9032-9061` |
| `quat` | `Length()`, `LengthSquared()`, `Unit()`, `Conjugate()`, `Inverse()` | `codegen.cpp:9063-9080` |
| `string` | `Length()`; everything else comes from `StringStruct` (§14.6) | `codegen.cpp:9082-9092` |
| arrays | `Size()` | `codegen.cpp:9094-9098`, `:9193-9197` |
| `textureid` | `IsValid IsNull Exists SetInvalid SetNull` | `codegen.cpp:8928-8967` |
| class pointer | `IsAbstract()` | `codegen.cpp:9442` |
| a number | `ToVector()` | `codegen.cpp:8902-8909` |

An unknown name ends in "Call to unknown function" (`codegen.cpp:8734`).

**Gotcha.** Trigonometry is in degrees everywhere. `Vector2.Angle()` and `atan2` return degrees.

---

## 14. Everything in `base.zs`

File: `wadsrc/static/zscript/engine/base.zs` (1039 lines). Built by reading the whole file. Every class,
struct, function and field is listed with its line. Enum members are listed by name with the enum's line
range. Two blocks in the file are **comments**, not code: `:167-192` (documents `Vector2`, `Vector3`) and
`:328-367` (documents `TextureID`, `Color`, `Name`, `Sound`). The real behaviour of those types is in the
compiler (§4, §13).

### 14.1 Enums and constants

All lines in this table are in `base.zs` (`base.zs:4-908`).

| Name | Lines | Members |
|---|---|---|
| `enum ESoundFlags` | `:4-43` | `CHAN_AUTO CHAN_WEAPON CHAN_VOICE CHAN_ITEM CHAN_BODY CHAN_5 CHAN_6 CHAN_7 CHAN_LISTENERZ CHAN_MAYBE_LOCAL CHAN_UI CHAN_NOPAUSE CHAN_LOOP CHAN_PICKUP CHAN_NOSTOP CHAN_OVERLAP CHANF_DEFAULT CHANF_LISTENERZ CHANF_MAYBE_LOCAL CHANF_UI CHANF_NOPAUSE CHANF_LOOP CHANF_NOSTOP CHANF_OVERLAP CHANF_LOCAL CHANF_TRANSIENT CHANF_FORCE CHANF_SINGULAR CHANF_LOOPING`, and **`CHAN_OFFWEAPON = 5`** ("channel for the offhand weapon", `:42`) |
| `const ATTN_NONE`, `ATTN_NORM`, `ATTN_IDLE`, `ATTN_STATIC` | `:46-49` | 0, 1, 1.001, 3 |
| `enum ERenderStyle` | `:52-74` | `STYLE_None STYLE_Normal STYLE_Fuzzy STYLE_SoulTrans STYLE_OptFuzzy STYLE_Stencil STYLE_Translucent STYLE_Add STYLE_Shaded STYLE_TranslucentStencil STYLE_Shadow STYLE_Subtract STYLE_AddStencil STYLE_AddShaded STYLE_Multiply STYLE_InverseMultiply STYLE_ColorBlend STYLE_Source STYLE_ColorAdd` |
| `enum EGameState` | `:77-91` | `GS_LEVEL GS_INTERMISSION GS_FINALE GS_DEMOSCREEN GS_FULLCONSOLE GS_HIDECONSOLE GS_STARTUP GS_TITLELEVEL GS_INTRO GS_CUTSCENE GS_MENUSCREEN` |
| `const TEXTCOLOR_*` (31 strings) | `:93-125` | `BRICK TAN GRAY GREY GREEN BROWN GOLD RED BLUE ORANGE WHITE YELLOW UNTRANSLATED BLACK LIGHTBLUE CREAM OLIVE DARKGREEN DARKRED DARKBROWN PURPLE DARKGRAY CYAN ICE FIRE SAPPHIRE TEAL NORMAL BOLD CHAT TEAMCHAT` |
| `enum EMonospacing` | `:128-134` | `Mono_Off Mono_CellLeft Mono_CellCenter Mono_CellRight` |
| `enum EPrintLevel` | `:136-148` | `PRINT_LOW PRINT_MEDIUM PRINT_HIGH PRINT_CHAT PRINT_TEAMCHAT PRINT_LOG PRINT_BOLD PRINT_TYPES PRINT_NONOTIFY PRINT_NOLOG` |
| `enum EDebugLevel` | `:150-157` | `DMSG_OFF DMSG_ERROR DMSG_WARNING DMSG_NOTIFY DMSG_SPAMMY` |
| `enum EConsoleState` | `:159-165` | `c_up c_down c_falling c_rising` |
| `enum EScaleMode` | `:369-391` | `FSMode_None FSMode_ScaleToFit FSMode_ScaleToFill FSMode_ScaleToFit43 FSMode_ScaleToScreen FSMode_ScaleToFit43Top FSMode_ScaleToFit43Bottom FSMode_ScaleToHeight FSMode_Max FSMode_Predefined FSMode_Fit320x200 FSMode_Fit320x240 FSMode_Fit640x400 FSMode_Fit640x480 FSMode_Fit320x200Top FSMode_Predefined_Max` |
| `enum DrawTextureTags` | `:393-481` | `TAG_USER DTA_Base DTA_DestWidth DTA_DestHeight DTA_Alpha DTA_FillColor DTA_TranslationIndex DTA_AlphaChannel DTA_Clean DTA_320x200 DTA_Bottom320x200 DTA_CleanNoMove DTA_CleanNoMove_1 DTA_FlipX DTA_ShadowColor DTA_ShadowAlpha DTA_Shadow DTA_VirtualWidth DTA_VirtualHeight DTA_TopOffset DTA_LeftOffset DTA_CenterOffset DTA_CenterBottomOffset DTA_WindowLeft DTA_WindowRight DTA_ClipTop DTA_ClipBottom DTA_ClipLeft DTA_ClipRight DTA_Masked DTA_HUDRules DTA_HUDRulesC DTA_KeepRatio DTA_RenderStyle DTA_ColorOverlay DTA_Internal1 DTA_Internal2 DTA_Desaturate DTA_Fullscreen DTA_DestWidthF DTA_DestHeightF DTA_TopOffsetF DTA_LeftOffsetF DTA_VirtualWidthF DTA_VirtualHeightF DTA_WindowLeftF DTA_WindowRightF DTA_TextLen DTA_CellX DTA_CellY DTA_Color DTA_FlipY DTA_SrcX DTA_SrcY DTA_SrcWidth DTA_SrcHeight DTA_LegacyRenderStyle DTA_Internal3 DTA_Spacing DTA_Monospace DTA_FullscreenEx DTA_FullscreenScale DTA_ScaleX DTA_ScaleY DTA_ViewportX DTA_ViewportY DTA_ViewportWidth DTA_ViewportHeight DTA_CenterOffsetRel DTA_TopLeft DTA_Pin DTA_Rotate DTA_FlipOffsets DTA_Indexed DTA_CleanTop DTA_NoOffset DTA_Localize` |
| `enum StencilOp` | `:483-488` | `SOP_Keep SOP_Increment SOP_Decrement` |
| `enum StencilFlags` | `:489-494` | `SF_AllOn SF_ColorMaskOff SF_DepthMaskOff` |
| `enum EmptyTokenType` | `:904-908` | `TOK_SKIPEMPTY TOK_KEEPEMPTY` |

### 14.2 Global variables (`struct _`, `base.zs:194-238`)

All are native. `readonly` unless marked (w). `ui` means only `ui` code may read it (§8). All lines in
this table are in `base.zs` (`base.zs:196-237`).

| Variable | Line | Variable | Line |
|---|---|---|---|
| `Array<class> AllClasses` | `:196` | `int CleanXFac`, `CleanYFac` | `:217-218` |
| `Map<Name, Service> AllServices` (internal) | `:197` | `int CleanWidth`, `CleanHeight` | `:219-220` |
| `bool multiplayer` | `:198` | `int CleanXFac_1`, `CleanYFac_1` | `:221-222` |
| `KeyBindings Bindings` (w) | `:199` | `int CleanWidth_1`, `CleanHeight_1` | `:223-224` |
| `KeyBindings AutomapBindings` (w) | `:200` | `ui int menuactive` (w) | `:225` |
| `KeyBindings DoubleBindings` (w) | `:201` | `FOptionMenuSettings OptionMenuSettings` | `:226` |
| `GameInfoStruct gameinfo` | `:202` | `bool demoplayback` | `:227` |
| `ui bool netgame` | `:203` | `ui int BackbuttonTime` (w) | `:228` |
| `uint gameaction` | `:204` | `ui float BackbuttonAlpha` (w) | `:229` |
| `int gamestate` | `:205` | `MusPlayingInfo musplaying` | `:230` |
| `Font smallfont`, `smallfont2`, `bigfont`, `confont` | `:206-209` | `bool generic_ui` | `:231` |
| `Font NewConsoleFont`, `NewSmallFont` | `:210-211` | `int GameTicRate` | `:232` |
| `Font AlternativeSmallFont`, `AlternativeBigFont` | `:212-213` | `MenuDelegateBase menuDelegate` (w) | `:233` |
| `Font OriginalSmallFont`, `OriginalBigFont` | `:214-215` | `int consoleplayer` | `:234` |
| `Font intermissionfont` | `:216` | `double NotifyFontScale` | `:235` |
| | | `int paused` | `:236` |
| | | `ui uint8 ConsoleState` | `:237` |

The game adds more to the same struct in `wadsrc/static/zscript/doombase.zs:2-26`: `AllActorClasses` `:4`,
`PlayerClasses` `:5`, `PlayerSkins` `:6`, `Teams` `:7`, `Terrains` `:8`, `validcount` `:9`, `deh` `:10`,
`automapactive` `:11`, `viewactive` `:12`, `skyflatnum` `:13`, `gametic` `:14`, `Net_Arbitrator` `:15`,
`StatusBar` `:16`, `WP_NOCHANGE` `:17`, `globalfreeze` `:18` (deprecated 3.8), `LocalViewPitch` `:19`,
`players[MAXPLAYERS]` `:22`, `playeringame[MAXPLAYERS]` `:23`, `Level` `:24`.

### 14.3 Global functions (statics on `Object`, callable from any class)

`class Object native` is at `base.zs:759`. All lines in this table are in `base.zs`.

| Member | Line |
|---|---|
| `const TICRATE = 35` | `:761` |
| `native bool bDestroyed` | `:762` |
| `static Name ValidateNameIndex(int index)` | `:776` |
| `static class<Object> FindClass(Name cls, class<Object> baseType = null)` | `:777` |
| `static uint MSTime()` | `:779` |
| `static double MSTimeF()` | `:780` |
| `vararg static void ThrowAbortException(String fmt, ...)` | `:781` |
| `static Function<void> FindFunction(Class<Object> cls, Name fn)` | `:783` |
| `virtualscope void Destroy()` | `:785` |
| `virtual virtualscope void OnDestroy()` | `:788` |
| Private builtins the compiler calls for you: `BuiltinNew` `:765`, `BuiltinRandom` `:766`, `BuiltinFRandom` `:767`, `BuiltinRandom2` `:768`, `BuiltinRandomSeed` `:769`, `BuiltinNameToClass` `:770`, `BuiltinClassCast` `:771`, `BuiltinFunctionPtrCast` `:772`, `HandleDeprecatedFlags` `:773`, `CheckDeprecatedFlags` `:774` | |
| Comment block documenting the compiler intrinsics of §13 | `:790-839` |

`extend class Object` in `doombase.zs:114-147` adds the game-side statics: `G_SkillName` `:121`,
`G_SkillPropertyInt` `:122`, `G_SkillPropertyFloat` `:123`, `G_PickDeathmatchStart` `:124` (deprecated),
`G_PickPlayerStart` `:129` (deprecated), `S_Sound` `:134` (deprecated 4.3), `S_StartSound` `:135`,
`S_StartSoundAt` `:136`, `S_PauseSound` `:137`, `S_ResumeSound` `:138`, `S_ChangeMusic` `:139`,
`S_GetLength` `:140`, `MarkSound` `:141`, `BAM` `:142`, `SetMusicVolume` `:143`, `GetNetworkEntity` `:144`,
`EnableNetworking` `:145`, `GetNetworkID` `:146`; and private builtins `BuiltinNewDoom` `:116`,
`BuiltinFindTranslation` `:117`, `BuiltinCallLineSpecial` `:118`, `BuiltinStateOffset` `:119`.

### 14.4 System, console, cvars, time, text, files

All lines in this table are in `base.zs` (`base.zs:240-1039`).

| Type | Line | Members (line) |
|---|---|---|
| `struct System native` | `:240` | `StopMusic` `:242`, `StopAllSounds` `:243`, `SoundEnabled` `:244`, `MusicEnabled` `:245`, `GetTimeFrac` `:246`, `specialKeyEvent(InputEvent ev)` `:248` |
| `struct MusPlayingInfo native` | `:263` | `name` `:265`, `baseorder` `:266`, `loop` `:267`, `handle` `:268` |
| `struct Console native` | `:677` | `HideConsole` `:679`, `Printf(fmt, ...)` `:680`, `PrintfEx(printlevel, fmt, ...)` `:681`, `DebugPrintf(debuglevel, fmt, ...)` `:682` |
| `struct CVar native` | `:685` | `enum ECVarType` `:687-694` (`CVAR_Bool CVAR_Int CVAR_Float CVAR_String CVAR_Color`), `FindCVar(Name)` `:696`, `SaveConfig` `:697`, `GetBool` `:698`, `GetInt` `:699`, `GetFloat` `:700`, `GetString` `:701`, `GetDefaultBool` `:702`, `GetDefaultInt` `:703`, `GetDefaultFloat` `:704`, `GetDefaultString` `:705`, `SetBool` `:706`, `SetInt` `:707`, `SetFloat` `:708`, `SetString` `:709`, `GetRealType` `:710`, `ResetToDefault` `:711` |
| `class CustomIntCVar abstract` | `:714` | `abstract int ModifyValue(Name CVarName, int val)` `:716` |
| `class CustomFloatCVar abstract` | `:719` | `abstract double ModifyValue(Name, double)` `:721` |
| `class CustomStringCVar abstract` | `:724` | `abstract String ModifyValue(Name, String)` `:726` |
| `class CustomBoolCVar abstract` | `:729` | `abstract bool ModifyValue(Name, bool)` `:731` |
| `class CustomColorCVar abstract` | `:734` | `abstract Color ModifyValue(Name, Color)` `:736` |
| `struct GIFont` (2.4) | `:739` | `fontname` `:741`, `color` `:742` |
| `struct GameInfoStruct native` | `:745` | `gametype` `:747`, `mBackButton` `:748`, `mSliderColor` `:749`, `mSliderBackColor` `:750` |
| `struct SystemTime` | `:753` | `static ui int Now()` `:755`, `static clearscope String Format(String timeForm, int timeVal)` `:756` |
| `class BrokenLines` (2.4) | `:842` | `Count` `:844`, `StringWidth(line)` `:845`, `StringAt(line)` `:846` |
| `struct StringTable native` | `:849` | `static String Localize(String val, bool prefixed = true)` `:851` |
| `struct Wads` | `:854` | `enum WadNamespace` `:856-880` (`ns_hidden ns_global ns_sprites ns_flats ns_colormaps ns_acslibrary ns_newtextures ns_bloodraw ns_bloodsfx ns_bloodmisc ns_strifevoices ns_hires ns_voxels ns_specialzipdirectory ns_sounds ns_patches ns_graphics ns_music ns_firstskin`), `enum FindLumpNamespace` `:882-886` (`GlobalNamespace AnyNamespace`), `CheckNumForName` `:888`, `CheckNumForFullName` `:889`, `FindLump` `:890`, `FindLumpFullName` `:891`, `ReadLump` `:892`, `GetLumpLength` `:893`, `GetNumLumps` `:895`, `GetLumpName` `:896`, `GetLumpFullName` `:897`, `GetLumpNamespace` `:898`, `GetLumpContainer` `:899`, `GetContainerName` `:900`, `GetLumpFullPath` `:901` |
| `struct ScriptSavedPos` | `:974` | `SavedScriptPtr` `:976`, `SavedScriptLine` `:977` |
| `class ScriptScanner native` | `:980` | `OpenString` `:982`, `OpenLumpNum` `:983`, `Close` `:984`, `SavePos` `:986`, `RestorePos` `:987`, `UnGet` `:988`, `isText` `:989`, `GetMessageLine` `:990`, `SetPrependMessage` `:991`, `ScriptError` `:993`, `ScriptMessage` `:994`, `SetCMode` `:996`, `SetNoOctals` `:997`, `SetEscape` `:998`, `SetNoFatalErrors` `:999`, `SkipToEndOfBlock` `:1000`, `StartBraces` `:1001`, `FoundEndBrace` `:1002`, `CheckValue` `:1004`, `CheckBoolToken` `:1005`, `CheckNumber` `:1006`, `CheckString` `:1007`, `CheckFloat` `:1008`, `GetNumber` `:1010`, `GetString` `:1011`, `GetFloat` `:1012`, `AddSymbol` `:1014`, `AddSymbolUnsigned` `:1015`, `AddSymbolFloat` `:1016`, `MustGetValue` `:1018`, `MustGetFloat` `:1019`, `MustGetNumber` `:1020`, `MustGetString` `:1021`, `MustGetStringName` `:1022`, `MustGetBoolToken` `:1023`, `GetStringContents` `:1026`; fields `End` `:1028`, `ParseError` `:1029`, `Crossed` `:1030`, `Line` `:1031`, `Number` `:1032`, `Float` `:1033` |
| `struct VMFunction native` (4.10) | `:1037` | empty; the type behind `Function<void>` |

`Wads.ReadLump` plus `ScriptScanner` means a mod can ship and parse its own data lumps in ZScript.

### 14.5 Textures, 2D drawing, fonts

All lines in this table are in `base.zs` (`base.zs:272-957`).

| Type | Line | Members (line) |
|---|---|---|
| `struct TexMan` | `:272` | `enum EUseTypes` `:274-291` (`Type_Any Type_Wall Type_Flat Type_Sprite Type_WallPatch Type_Build Type_SkinSprite Type_Decal Type_MiscPatch Type_FontChar Type_Override Type_Autopage Type_SkinGraphic Type_Null Type_FirstDefined`), `enum EFlags` `:293-304` (`TryAny Overridable ReturnFirst AllowSkins ShortNameOnly DontCreate Localize ForceLookup NoAlias`), `enum ETexReplaceFlags` `:306-315` (`NOT_BOTTOM NOT_MIDDLE NOT_TOP NOT_FLOOR NOT_CEILING NOT_WALL NOT_FLAT`), `CheckForTexture` `:317`, `GetName` `:318`, `GetSize` `:319`, `GetScaledSize` `:320`, `GetScaledOffset` `:321`, `CheckRealHeight` `:322`, `OkForLocalization` `:323`, `UseGamePalette` `:324`, `GetCanvas` `:325` |
| `class Shape2DTransform native` | `:496` | `Clear` `:498`, `Rotate` `:499`, `Scale` `:500`, `Translate` `:501`, `From2D` `:502` |
| `class Shape2D native` | `:505` | `enum EClearWhich` `:507-512` (`C_Verts C_Coords C_Indices`), `SetTransform` `:514`, `Clear` `:516`, `PushVertex` `:517`, `PushCoord` `:518`, `PushTriangle` `:519` |
| `class Canvas native abstract` | `:522` | `Clear` `:524`, `Dim` `:525`, `DrawTexture` `:527`, `DrawShape` `:528`, `DrawShapeFill` `:529`, `DrawChar` `:530`, `DrawText` `:531`, `DrawLine` `:532`, `DrawLineFrame` `:533`, `DrawThickLine` `:534`, `VirtualToRealCoords` `:535`, `SetClipRect` `:536`, `ClearClipRect` `:537`, `GetClipRect` `:538`, `GetFullscreenRect` `:539`, `SetOffset` `:540`, `ClearScreen` `:541`, `SetScreenFade` `:542`, `EnableStencil` `:544`, `SetStencil` `:545`, `ClearStencil` `:546`, `SetTransform` `:547`, `ClearTransform` `:548` |
| `struct Screen native` (all static) | `:551` | `PaletteColor` `:553`, `GetWidth` `:554`, `GetHeight` `:555`, `GetTextScreenSize` `:556`, `Clear` `:557`, `Dim` `:558`, `DrawTexture` `:560`, `DrawShape` `:561`, `DrawShapeFill` `:562`, `DrawChar` `:563`, `DrawText` `:564`, `DrawLine` `:565`, `DrawLineFrame` `:566`, `DrawThickLine` `:567`, `VirtualToRealCoords` `:568`, `GetAspectRatio` `:569`, `SetClipRect` `:570`, `ClearClipRect` `:571`, `GetClipRect` `:572`, `GetViewWindow` `:573`, `GetFullscreenRect` `:574`, `SetOffset` `:575`, `ClearScreen` `:576`, `SetScreenFade` `:577`, `EnableStencil` `:579`, `SetStencil` `:580`, `ClearStencil` `:581`, `SetTransform` `:582`, `ClearTransform` `:583` |
| `struct Font native` | `:586` | `enum EColorRange` `:588-620` (`CR_UNDEFINED CR_NATIVEPAL CR_BRICK CR_TAN CR_GRAY CR_GREY CR_GREEN CR_BROWN CR_GOLD CR_RED CR_BLUE CR_ORANGE CR_WHITE CR_YELLOW CR_UNTRANSLATED CR_BLACK CR_LIGHTBLUE CR_CREAM CR_OLIVE CR_DARKGREEN CR_DARKRED CR_DARKBROWN CR_PURPLE CR_DARKGRAY CR_CYAN CR_ICE CR_FIRE CR_SAPPHIRE CR_TEAL NUM_TEXT_COLORS`), a second copy of the `TEXTCOLOR_*` constants `:622-654`, `GetCharWidth` `:658`, `StringWidth` `:659`, `GetMaxAscender` `:660`, `CanPrint` `:661`, `GetHeight` `:662`, `GetDisplacement` `:663`, `GetCursor` `:664`, `FindFontColor` `:666`, `GetBottomAlignOffset` `:667`, `GetDisplayTopOffset` `:668`, `FindFont` `:669`, `GetFont` `:670`, `BreakLines` `:671`, `GetGlyphHeight` `:672`, `GetDefaultKerning` `:673`, `GetChar` `:674` |
| `struct Translation` (2.4) | `:951` | `Color colors[256]` `:953`, `AddTranslation` `:955`, `static MakeID(group, num)` `:956`, `static GetID(Name)` `:957` |

How these draw in VR is for report `19_HUD_UI` (not written yet). Canvas use on models is in
`12_MODEL_LOOKS.md` §11.

### 14.6 String methods (`struct StringStruct`, `base.zs:912-949`)

Every `string` value has these. Native code: `src/common/scripting/interface/stringformat.cpp:246-651`.
All lines in this table are in `base.zs` (`base.zs:914-948`).

| Method | Line | Method | Line |
|---|---|---|---|
| `static vararg String Format(fmt, ...)` | `:914` | `String MakeUpper() const` | `:934` |
| `vararg void AppendFormat(fmt, ...)` | `:915` | `String MakeLower() const` | `:935` |
| `Length()` (intrinsic, comment only) | `:916` | `static int CharUpper(int ch)` | `:936` |
| `void Replace(pattern, replacement)` | `:920` | `static int CharLower(int ch)` | `:937` |
| `String Left(int len) const` | `:921` | `int ToInt(int base = 0) const` | `:938` |
| `String Mid(int pos = 0, int len = 2147483647) const` | `:922` | `double ToDouble() const` | `:939` |
| `void Truncate(int newlen)` | `:923` | `void Split(out Array<String> tokens, String delimiter, EmptyTokenType keepEmpty = TOK_KEEPEMPTY) const` | `:940` |
| `void Remove(int index, int remlen)` | `:924` | `void AppendCharacter(int c)` | `:941` |
| `String CharAt(int pos) const` (deprecated 4.1) | `:925` | `void DeleteLastCharacter()` | `:942` |
| `int CharCodeAt(int pos) const` (deprecated 4.1) | `:926` | `int CodePointCount() const` | `:943` |
| `int ByteAt(int pos) const` | `:927` | `int, int GetNextCodePoint(int position) const` | `:944` |
| `String Filter()` | `:928` | `void Substitute(String str, String replace)` | `:945` |
| `int IndexOf(String substr, int startIndex = 0) const` | `:929` | `void StripLeft(String junk = "")` | `:946` |
| `int LastIndexOf(...)` (deprecated 3.5.1) | `:930` | `void StripRight(String junk = "")` | `:947` |
| `int RightIndexOf(String substr, int endIndex = 2147483647) const` | `:931` | `void StripLeftRight(String junk = "")` | `:948` |
| `void ToUpper()`, `void ToLower()` (deprecated 4.1) | `:932-933` | | |

A bad `Format` call (too few arguments, wrong type for a specifier) is a **run-time VM abort**, not a compile
error (`stringformat.cpp:88-204`).

### 14.7 Quaternion helpers (`struct QuatStruct`, `base.zs:961-972`)

`static Quat SLerp(from, to, t)` `:963`, `static Quat NLerp(from, to, t)` `:964`,
`static Quat FromAngles(yaw, pitch, roll)` `:965`, `static Quat AxisAngle(Vector3 xyz, double angle)` `:966`.
Called as `Quat.SLerp(...)`: the compiler redirects the `Quat` name to this struct (`codegen.cpp:8814-8815`).
The same redirect makes `String.Format(...)` work.

---

## 15. VM limits and run-time failures

### 15.1 Hard numbers

Built with `grep -n "MAX_\|255\|256\|65535\|limit\|overflow"` over `src/common/scripting/vm/` and
`src/common/scripting/backend/vmbuilder.*`, then reading each hit.

| Limit | Value | What happens past it | Citation |
|---|---|---|---|
| Registers per function, per kind (int, float, string, pointer) | 256 | The allocator returns -1 and the caller does not check. **Not settled** what follows | `src/common/scripting/backend/vmbuilder.h:48-49`; `vmbuilder.cpp:413-427`; `codegen.cpp:236-239`; counts stored in one byte each, `src/common/scripting/vm/vmintern.h:465-468` |
| Operand index in one instruction | 255, or 32767 for a constant operand that has a wide form | `I_Error("Register limit exceeded")` at compile time | `vmbuilder.cpp:592-634` |
| Constants per function, per kind | 65535 | Only an `assert` | `src/common/scripting/vm/vmframe.cpp:164-167`; `vmintern.h:469-472` |
| Argument slots per function | 255 (a `vector3` uses 3, a `vector4` or `quat` uses 4) | Stored in one byte; overflow not traced | `vmintern.h:474`; `vmbuilder.cpp:922-923`; `zcc_compile.cpp:2614-2625` |
| Return values per call | 8 | Only an `assert` on a fixed array of 8 | `src/common/scripting/vm/vm.h:56`; `vmexec.h:879-882` |
| Local structs and fixed arrays per function | 512 KB | Compile error | `codegen.cpp:12798-12803` |
| One fixed array | under 2 GB | Compile error | `zcc_compile.cpp:2322-2326` |
| Registers before the JIT gives up on a function | 200 in total | The function runs in the interpreter, with an orange console line | `vmframe.cpp:277-290` |
| VM frame stack | grows in blocks of at least 4096 bytes, no cap | — | `vmintern.h:365`; `vmframe.cpp:442-483` |
| Dynamic array length, string length, map size | No script-level cap found (searched the files above and `dynarrays.cpp`, `maps.cpp` for a limit check; none) | Memory | — |
| Instructions per tic (runaway check) | **None.** | An endless loop hangs the game | search below |
| Call depth | **No counter.** Each script call is a native call | Deep recursion runs out of native stack: a crash, not a script error (by code reading) | `vmexec.h:2314-2331` |

**Runaway search.** `grep -rni "runaway\|recursion\|calldepth\|stack overflow" src/common/scripting src/scripting`
finds nothing in the VM (only the generated parser's own stack message). ACS, by contrast, kills a script
after 2,000,000 instructions (`src/playsim/p_acs.cpp:6990-7001`). ZScript has no such guard.

### 15.2 What aborts the VM

Reasons: `src/common/scripting/vm/vm.h:95-105`. Messages: `vmframe.cpp:636-670`.

| Cause | Message | Raised at |
|---|---|---|
| Reading through a null pointer | "tried to read from address zero." | for example `vmexec.h:128-135` (reading an object's class); the scope check at `:859-864` |
| Writing through a null pointer | "tried to write to address zero." | `vmframe.cpp:645-647` |
| Array index out of range or negative | "array access out of bounds." with size and index | `vmexec.h:994-1033` |
| Integer divide or modulo by zero | "division by zero." | `vmexec.h:1174-1179`, `:1202-1207`, `:1230-1235` |
| **Float divide or modulo by zero** when the divisor is exactly 0 | "division by zero." | `vmexec.h:1450-1455`, `:1478-1485` |
| Bad `String.Format` arguments | "string format failed." | `stringformat.cpp:88-204` |
| `new` on an actor, a VisualThinker or an abstract class | text from the thrower | `codegen_doom.cpp:1017-1032` |
| Crossing sides through a `virtualscope` call or `new` at run time | "Cannot call ... function ... from ... context" | `scopebarrier.cpp:220-232` |
| Your own `ThrowAbortException(fmt, ...)` | your text | `base.zs:781` |

**What an abort does.** The exception is caught in the main loop, the message and a trace are printed, and
`D_ErrorCleanup` runs: it leaves any net game, clears menus and sets the game action to the full-screen
console (`src/d_main.cpp:1338-1343`, `:1227-1247`). The catch sites around state functions only add a trace
line and rethrow (`src/playsim/p_actionfunctions.cpp:216-221`; `src/gamedata/info.cpp:221-223`). There is no
script-level `try`, so **one null access in a tick ends the session**. In a headset that means the player
is dropped to a console.

**Gotchas.**
- A float division aborts only when the divisor is exactly zero. A tiny non-zero divisor gives a huge value
  or NaN and no abort. Test `x == 0` yourself before dividing.
- The abort covers single numbers only. **A vector divided by a zero number does not abort**: the vector
  divide instructions have no check (`vmexec.h:1669-1681`, `:1765-1778`; emitted at `codegen.cpp:3715-3719`),
  so the result is infinity or NaN. `Unit()` on a zero-length vector takes the same path
  (`codegen.cpp:10413-10418`).
- When both sides are compile-time constants, `/` or `%` by zero is a compile error, "Division by 0"
  (`codegen.cpp:3632`, `:3653`).
- Destroyed objects: `bDestroyed` (`base.zs:762`) exists to test for them. How a pointer to a destroyed
  object reads was not traced here.
- `foreach` over an array skips the bounds check (§6.2).

### 15.3 Measuring script time

The `stat vm` console display prints the VM time over the last 10 tics, the number of script calls and the
peak (`vmframe.cpp:755-770`). `Object.MSTime()` and `MSTimeF()` (`base.zs:779-780`) give wall-clock
milliseconds for ad-hoc timing.

### 15.4 The JIT

The x86-64 JIT is behind `HAVE_VM_JIT`. The CMake option exists only when the target is x86_64
(`CMakeLists.txt:223-225`). The Android makefile's flag lines do not define it
(`mobile/Android_src.mk:9-21`; search: `grep -rn HAVE_VM_JIT mobile` is empty). Its only mention of the JIT is
an include directory (`mobile/Android_src.mk:58`); the source list has the VM files and no JIT file
(`mobile/Android_src.mk:540-541`). The Quest wrapper adds nothing: its top makefile lists the support libraries and then the engine's makefile, and sets no flag
(`QuestZDoom:Projects/Android/jni/Android.mk:1-14`), its only compiler flags are
`-Wl,--no-undefined, -march=armv8+crc` (`QuestZDoom:Projects/Android/jni/Application.mk:3`), and the Gradle
build is `arm64-v8a` only and passes no define (`QuestZDoom:Projects/Android/build.gradle:40-50`, `:96-110`).
Search: `grep -rn "HAVE_VM_JIT\|asmjit"` over the wrapper tree is empty. Without the define, `vm_jit`
is a constant false cvar (`vmframe.cpp:62-64`) and every function runs through the interpreter
(`vmframe.cpp:292-309`). **Script on Quest is always interpreted.** Typing `vm_jit` in the device console
should print false.

---

## 16. ZScript, DECORATE and ACS: who can call what

### 16.1 Load order decides most of it

ZSCRIPT lumps are parsed and their classes built first; DECORATE is parsed second; all function bodies of
both are compiled last (`src/scripting/thingdef.cpp:458-464`).

| Direction | Works? | Rule | Citation |
|---|---|---|---|
| DECORATE actor inherits from a ZScript class | Yes | The parent must not carry a `version()` above 2.0, and must have no abstract functions | `src/scripting/decorate/thingdef_parse.cpp:74-88` |
| DECORATE state calls a ZScript function | Yes | Any function found by name on the actor's class chain, action or plain method. State code is compiled as version 2.0, so a function marked `version("2.4")` or higher is "not accessible to DECORATE" | `src/scripting/decorate/thingdef_states.cpp:570-577`; `thingdef_parse.cpp:1159`; `thingdef_states.cpp:332`; `codegen.cpp:9669-9684` |
| DECORATE expression calls a ZScript function | Yes | Same lookup; expressions are compiled as version 0.0 | `src/scripting/decorate/thingdef_exp.cpp:505-521`, `:86` |
| DECORATE declares variables | `var int user_x;` or `var float user_x;` only, name must start `user_`, not on native classes | | `thingdef_parse.cpp:364-390` |
| DECORATE defines a native class | No | | `thingdef_parse.cpp:1116-1120` |
| ZScript class inherits from a DECORATE actor | **No** | The DECORATE class does not exist yet when ZScript classes are built: "has unknown base class" | `thingdef.cpp:458-461`; `zcc_compile.cpp:1005` |
| ZScript field or parameter typed as a DECORATE actor | **No** | Same reason; types are resolved while the lump is compiled | `zcc_compile.cpp:2236` |
| ZScript function body names a DECORATE actor in a string or name literal, for example `Spawn("RSDecoThing", ...)` | Yes, by code reading | Bodies are resolved after DECORATE; the implicit name-to-class conversion uses the global class list | `src/common/scripting/backend/vmbuilder.cpp:869`; `codegen.cpp:12327-12349` |
| ZScript calls a function defined in DECORATE | Nothing to call | DECORATE defines no named functions, only anonymous state code | `thingdef_states.cpp:332` |

**Gotchas.**
- The 4.12 model animation calls (`A_SetAnimation` and the rest, `actor.zs:1351-1371`) cannot be used from
  DECORATE states because of the version rule. A DECORATE actor that needs them must move to ZScript.
- DECORATE errors are warnings unless the `strictdecorate` cvar is on (`thingdef.cpp:460`;
  `vmbuilder.cpp:42`). ZScript errors always stop the load (`thingdef.cpp:457`, `:434-438`).
- An explicit `(class<Actor>)("RSDecoThing")` cast looks the name up in the file's visible symbols, not the
  global class list (`codegen.cpp:12334`, `:218-228`). Whether DECORATE classes are in that table was not
  traced. Use the implicit form.

### 16.2 ZScript calls ACS

| Call | What it is | Citation |
|---|---|---|
| `ACS_NamedExecute`, `ACS_NamedSuspend`, `ACS_NamedTerminate`, `ACS_NamedLockedExecute`, `ACS_NamedLockedExecuteDoor`, `ACS_NamedExecuteWithResult`, `ACS_NamedExecuteAlways`, `ACS_ScriptCall` | Actor methods that call the numbered special with the negated name | `wadsrc/static/zscript/actors/actor.zs:1380-1411` |
| `ACS_Execute(...)`, `ACS_ExecuteAlways(...)` and every other line special, by name | Compiler builtin (§13); `self` is the activator when called from an actor method | `codegen_doom.cpp:456-485` |
| `CallACS("name", a1..a4)` | Alias for execute-with-result, 1 to 5 arguments | `codegen_doom.cpp:450-455` |

### 16.3 ACS calls ZScript

`ScriptCall("ClassName", "FunctionName", args...)` is ACS function `ACSF_ScriptCall`
(`src/playsim/p_acs.cpp:4804`, `:6748-6750`), implemented at `p_acs.cpp:5203-5325`.

| Rule | Citation |
|---|---|
| The function must be **static** ("ACS call to non-static script function") | `p_acs.cpp:5222-5225` |
| If its first parameter is `Actor`, the script's activator is passed there | `p_acs.cpp:5231-5235` |
| Parameter types allowed: `int`, `color`, `bool`, `double` (from ACS fixed point), `name`, `string`, `sound`. Anything else is an error | `p_acs.cpp:5243-5272` |
| Missing trailing arguments are fine if the next parameter has a default | `p_acs.cpp:5274-5280` |
| Return types passed back: `int`, `bool`, `color`, `name`, `sound`, `double`, `string`. Any other return value is dropped | `p_acs.cpp:5289-5321` |
| Unknown class or function, wrong type, too many arguments: `I_Error` | `p_acs.cpp:5211-5220`, `:5238-5241`, `:5269-5272` |

ACS can also read and write script fields of actors by name: `SetUserVariable`, `GetUserVariable`,
`SetUserArray`, `GetUserArray` (`p_acs.cpp:5604-5685`). The lookup takes any field of the actor's class with
type int, float, bool or string; names are read-only; native fields cannot be written
(`p_acs.cpp:4858-4896`). The `user_` prefix is a DECORATE rule, not an ACS one.

```
// ZScript
class RSBridge
{
	static int AddScore(Actor who, int amount, Name why)
	{
		Console.Printf("%s +%d", why, amount);
		return amount * 2;
	}
}

// ACS
// int r = ScriptCall("RSBridge", "AddScore", 50, "combo");
```

Not compiled here. `RSBridge` has no scope word, so `AddScore` is data code: it can read the actor but not
change it (§8). Declare the class `play` to change game state.

---

## 17. Save games and netplay notes

**What is saved from script.** For every saved object, each class in its chain writes one block named
`class:ClassName` holding every field that is not `transient`, `meta` or static, keyed by field name
(`src/common/objects/dobjtype.cpp:94-121`; `src/common/scripting/core/symbols.cpp:389-405`). Which objects
are saved at all (thinkers, handlers, inventory) is for report `23_SAVEGAMES` (not written yet).

| Field type | Saved as | Citation |
|---|---|---|
| ints, floats, strings, names | value | `src/common/scripting/core/types.cpp:627`, `:958`, `:1100`, `:1192` |
| `state`, `spriteid`, `textureid`, `translationid`, `sound` | each has its own writer | `types.cpp:1240`, `:1280`, `:1322`, `:1364`, `:1406` |
| Object pointer, class pointer | reference | `types.cpp:1603`, `:1687` |
| Fixed array | element list; a longer array on disk than in memory logs a warning | `types.cpp:1860-1897` |
| Dynamic array | element list (skipped when empty) | `types.cpp:2285-2334` |
| Map | object of key/value pairs | `types.cpp:2630-2642` |
| Map iterator | empty; re-created on load | `types.cpp:2958-2976` |
| Function pointer | class name + function name | `types.cpp:3103-3120` |
| Script struct | nested object, field by field | `types.cpp:3339-3362` |
| Pointer to a native struct | Only for types with a registered handler: `Font`, `Sector`, `Line`, `Side`, `Vertex`, `DecalBase`, `PlayerInfo`, `CVar` | `src/common/scripting/core/imports.cpp:199`; `src/scripting/thingdef_data.cpp:689`, `:704`, `:719`, `:734`, `:773`, `:788`, `:857` |
| Any other raw pointer (`voidptr`, other native structs) | **`I_Error("Attempt to save pointer to unhandled type")` when saving** | `types.cpp:1541-1551` |

**Gotchas.**
- Mark every `voidptr` and every pointer to an unlisted native struct `transient`, or saving fails. The
  error is raised for the field's type, even when the pointer is null (`types.cpp:1541-1551`). A save from
  the menu or an autosave prints "Save failed" and play goes on (`src/g_game.cpp:2519-2534`). Leaving a map
  inside a hub snapshots the level with no handler around it (`src/g_level.cpp:1282-1286`), so by code
  reading the error reaches the main loop and drops the player to the console (§15.2).
- On load, a saved field the class no longer has is skipped with a developer-level message
  (`symbols.cpp:423-428`). A renamed field silently starts at its default.
- `Dictionary` and `DictionaryIterator` have their own serializers (`src/common/scripting/core/dictionary.cpp:28`,
  `:143`); the iterator's doc comment still says to keep it `transient` (`dictionary.zs:38-39`).

**Netplay.** The language gives three tools and no more: the scope words (§8), the two random families
(`Random` for game logic, `CRandom` for client-side effects, `base.zs:799-803`), and the per-machine globals
`consoleplayer` (`base.zs:234`) and `netgame` (`ui` only, `base.zs:203`). The rules for using them are for
report `22_NETPLAY_SYNC` (not written yet). The melee deep dive, Part One, has the working notes.

---

## 18. Quest standalone cost (from the code, not measured)

| Thing | Why it costs | Rough |
|---|---|---|
| Any script call | Interpreted on Android (§15.4). Each call allocates and clears a VM frame (`vmexec.h:2314-2319`; `vmframe.cpp:442-488`). Empty functions return before a frame is made (`vmframe.cpp:580-585`) | S each |
| Per-tic loops over all actors or thinkers | Interpreter work times actor count, every tic | M-L |
| Array index | A bounds-check instruction on every access (`codegen.cpp:8171-8186`); `foreach` skips it (`:8172`) | S |
| Map and Dictionary access | Hashing plus a native call | S each, M in tight loops |
| String building (`..`, `Format`) | Allocation each time | S each; avoid per tic per actor |
| Virtual calls and function-pointer calls | One extra lookup | S |
| Version line | No run-time cost | — |

The only measurement tool in the engine is `stat vm` (§15.3). Use it on the device before trusting any of
this.

---

## The walls (what needs an engine change)

| Wall | Missing piece in QZD 17.3 | Best stock workaround |
|---|---|---|
| `Array<Vector3>`, `Array<struct>`, map values wider than one register | Element types limited to one int, float, string or pointer (`zcc_compile.cpp:2042-2055`, `:1962-1981`); eight fixed backing structs (`types.cpp:2356-2382`) | Parallel `Array<double>`; arrays of small class objects |
| Struct assignment and struct return by value | "Struct assignment not implemented yet" (`codegen.cpp:2825-2840`); struct returns become pointers (`zcc_compile.cpp:2396-2401`) | Copy fields by hand; fill an `out` or by-reference parameter |
| Function overloading | One function per name (`zcc_compile.cpp:2388-2389`) | Different names; default and named arguments |
| Script global variables | "Cannot declare non-native global variables" (`zcc_compile.cpp:1665`) | Fields on a Thinker or event handler found by class |
| `extend class Actor` (adding members to a class of the engine or of another mod) | Extensions are matched only inside one translation unit, which is one ZSCRIPT lump with its includes (`zcc_compile.cpp:141-155`; `thingdef.cpp:425-431`). Your own classes in other files of the same lump are not affected | Subclass; or a helper class with static functions taking the actor |
| Sharing a mixin between two mods | Mixins are looked up only in the current unit (`zcc_compile.cpp:109-126`) | Copy the mixin file into each mod. HACK, by code reading: `#include` the other mod's file by its full path, since includes are found across all loaded archives (`zcc_parser.cpp:485`); the file must hold only mixins, or its classes are defined twice |
| ZScript class deriving from a DECORATE actor | ZScript classes are built before DECORATE is parsed (`thingdef.cpp:458-461`) | Port the parent to ZScript |
| 64-bit integers | `long`/`ulong` reserved but unmapped (`sc_man_scanner.re:155-156`; `zcc_parser.cpp:388-397`) | Two ints, or a double up to 2^53 |
| `try`/`catch`; recovering from a script fault | No grammar; VM abort goes to the console (`d_main.cpp:1338-1343`) | Null-check and range-check before every risky access |
| Runaway-loop and recursion guards | No instruction or depth counter in the VM (§15.1) | Bounded loops; iteration caps you write yourself |
| Pointers to virtual or action functions | Refused (`codegen.cpp:1811-1815`) | A static wrapper that takes the object and makes the virtual call |
| String `switch` | Non-name values are cast to int (`codegen.cpp:10984-10988`) | Switch on a `Name`; or `if` chains |
| Native functions, fields or classes of your own | `native` must match an engine export (`zcc_compile.cpp:1621`, `:2583`, `:880`) | None |
| JIT on Quest | Not built on Android: no define, no JIT source, arm64 only (§15.4) | Keep per-tic script small |
| `>>` closing nested generics | Gated at 4.15.1 (`zcc-parse.lemon:1010`) | Write `> >` |

---

## Not settled

Each item says what would settle it.

1. **Does a lump with `version "4.15.1"` really compile with only a warning?** The check prints and goes on
   (`zcc_parser.cpp:469-473`), but it was not run. Test: a one-class mod with that line and a field
   `Array<class<Actor>>`.
2. **More than 256 live registers of one kind in a function.** The allocator returns -1 unchecked
   (`vmbuilder.cpp:413-427`; `codegen.cpp:236-239`). Test: a generated function with 300 live `int` locals;
   see whether it errors, miscompiles or crashes.
3. **More than 8 return values.** Only an `assert` guards the array (`vmexec.h:879-882`). Test: declare nine.
   Until then, stay at 8 or fewer.
4. **`final` on a script method.** By the grep in §9 nothing reads it. Test: `final virtual void F()` in a
   parent, `override void F()` in a child; if it compiles, `final` is ignored.
5. **Deep recursion on the Quest.** No counter exists. The game loop runs on a thread the wrapper creates
   with default attributes, so the native stack is whatever size the platform gives a default thread
   (`QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1184`;
   `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:252`, `:298`). Test: a function that calls
   itself with a depth counter printed every 1000 levels, to find where and how it dies.
6. **Calling `.Call()` on a null function pointer.** Settled from source: a VM abort (§7 gotcha).
7. **`Map.Get` on a missing key.** Settled from source: it inserts a default value
   (`src/common/scripting/core/maps.cpp:118-139`).
8. **Nested dynamic arrays** (`Array<Array<int> >`). Settled from source: a compile error. A dynamic
   array type never sets a register type, so it keeps the "none" default (`types.cpp:146-147`,
   `:2155-2164`) and fails the element test (`zcc_compile.cpp:2044`). A script struct fails the same way
   (`types.cpp:3245-3251`).
9. **`foreach (k, v : it)` on a `MapIterator<int, class<T>>`.** That backing has no `ReInit`
   (`maps.zs:213-221`), so it should fail to compile. Test: declare one and loop.
10. **Writing through a struct parameter that is not `out`.** The read-only rule is commented out
    (`zcc_compile.cpp:2607-2608`). Test: modify a struct argument in a callee and print it in the caller.
11. **Explicit `(class<Actor>)("DecorateName")` in ZScript.** See §16.1. Test both forms against a DECORATE
    actor.
12. **`bool` as an array element or map value.** Settled from source: `bool` is a one-byte int
    (`types.cpp:822-823`), so `Array<bool>` uses `DynArray_I8` (`types.cpp:2358-2361`) and a `bool` map value
    uses the `I8` map backing (`types.cpp:2798-2801`).
13. **The JIT on the shipped Quest binary.** Settled from source: the wrapper's build files do not enable
    it either and build for arm64 only (§15.4). The binary itself was not inspected; `vm_jit` in the device
    console would confirm.
14. **The mods' report that multiple `Vector3` returns and `out Vector3` parameters arrive zeroed** (see
    Conflicts). The compiler has code for both. Test: a function returning `Vector3, Vector3` and one with
    `out Vector3`, printed on the device.
15. **Reading a pointer to a destroyed object.** Not traced. Test: destroy a thinker, keep the pointer, read
    a field next tic.

---

## Conflicts with other reports

1. **Which version is the ceiling.** `COVERAGE.md` (header) and `12_MODEL_LOOKS.md:3-4` describe the engine
   by the `version "4.14.2"` line in `wadsrc/static/zscript.txt:1`. That quote is correct, but the value the
   parser compares against is 4.14.3 (`src/version.h:51-53`; `zcc_parser.cpp:469`). `01_MELEE.md:4` already
   says 4.14.3, citing `src/version.h:44`. A mod may declare `"4.14.3"`.
2. **Vector returns and `out` vectors.** The melee deep dive
   (`VR_MELEE_ON_QUESTZDOOM_2026-10-24.md:4265`, marked there as a mod's claim) says multiple `Vector3`
   returns and `out Vector3` parameters are "dropped — silently zero, or a JIT abort". The source does not
   show a rule that would do this: vector return types are accepted in a return list
   (`zcc_compile.cpp:2396`), the engine's own scripts return `Vector2, Vector2` (`base.zs:535`) and
   `vector3, int` (`doombase.zs:124`), and `out` is handled for vector parameters
   (`zcc_compile.cpp:2611-2624`). Also, by §15.4 there is no JIT on the Android build to abort. This report
   cannot confirm or refute the device observation; it is item 14 above.
3. **`Array<Vector3>` is rejected.** Same deep dive, line 4266. Confirmed from source, not a conflict:
   `zcc_compile.cpp:2042-2055`.
4. `_BASELINE_FACTS.md` makes no statement about the language or the VM. No conflict found.
