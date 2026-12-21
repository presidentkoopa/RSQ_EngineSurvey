# 15. The surface: every new setting, every new script function, the menus and the keys

**Engine:** UZDXREMA, code commit `1f598f452a`. **Compared with:** UZDoom 5.0.0 (`292cf42`).
**Question answered:** what are all the settings and script functions REMA added, which report explains each, which does nobody use, and which can nobody find?

**Checked:** all 777 new settings and all 715 new script functions, one by one, by program: is it read, is it in a menu, is it saved, who calls it. The functions were counted afresh from the engine's own scripts. Callers were looked for with comments
taken out, in the engine's scripts, RS_Avatar `b6216da`, RS_Radiance `9786335` and RS_Ballistics `7c6ace6`, leaving out their retired folders. **Not checked:** your other mods. "Nobody uses it" always means "no caller found in those four".
**Run:** the rig's engine on your `doom2.wad`, fresh install, flat screen, for the keys.

**The two full lists are files, one line each, to open in a spreadsheet:** `data/settings_by_report.tsv` and `data/functions_by_report.tsv`.

**Short names:** `c_bind.cpp` is `src/common/console/c_bind.cpp`. `p_affect.cpp` is in `src/playsim/`. `vmthunks.cpp` is in `src/scripting/`. `codegen.cpp` is in `src/common/scripting/backend/`. `doombase.zs` and `engine/base.zs` are in `wadsrc/static/zscript/`.

---

## In plain words

1. **777 new settings. You can find 345 of them in a menu.** The other 432 need typing.
2. **230 of those hidden ones are saved for good.** If one was ever changed, by you, a test or an old build, it stays changed, and nothing on screen will tell you.
3. A few hidden ones are things players ask for: melee, reaching out to press buttons, buzz strength, voice volume.
4. Two settings do nothing at all. Three more are stubs for Selaco.
5. **A new player on a flat screen cannot walk.** On a fresh install W, A, S, D, E and Space do nothing, and Shift fires the left gun. Seen here.
6. **Some mods' own keys are ignored**: the ones that come in a `DEFBINDS` list. The switch for it is off. Seen here.
7. 715 new script functions. 345 have a user. Of the 370 without: 123 are spare parts of something in use, 101 wait for a mod, 136 belong to lines already on the cut list, 10 are your bench's.
8. **So nothing new to cut here.** The unused ones are explained, not mysterious.
9. **I have to take one back.** Cut line AE, the old particle call, is used by RS_Ballistics in four places. It is off the easy list.
10. The menus are big: 929 rows, stock has 542. 33 of the new settings are shown in two or three places. No row is dead.

---

## The table

| Part | What it is | Who uses it | On by default | Netplay | Cost when on | Doubles up with | Verdict |
|---|---|---|---|---|---|---|---|
| 1 Settings | 777 | Everybody | - | 45 are shared between players. Report `06` §3 went through the rest | None | §1.4 | **KEEP**, tidy, §1 |
| 2 Default keys | A new key set, made for VR | New players | **Yes, on flat too** | LOCAL | None | Stock's | **KEEP** in VR. **Broken** on flat, §2 |
| 3 Script functions | 715 | Mods | When asked | See each report. Two families to watch, §3.3 | None | - | **KEEP** |
| 4 REMA's menu screens | Main menu, settings front page, lobby | Everybody | Yes | LOCAL | None | The classic ones, still there | **KEEP** |
| 5 Cheat menu | Lists of items, monsters and maps | You | On a key you choose | Works like typing cheats | None | - | **KEEP** |
| 6 Typing by VR hand | Console and chat with a pointer | VR | Yes | LOCAL | None | - | **KEEP** |
| 7 Script language changes | §5 | Mods, Selaco | Yes | Same on every PC | None | - | **KEEP** |
| 8 A leftover sound bank | §6 | Nothing | - | - | - | The one in the music library | **CUT?** (**AL**) |

---

## 1. Settings

| | Number |
|---|---|
| New settings | 777 |
| In the engine's menus | 326 |
| Only in a menu or script of the three mods | 19 |
| In neither | **432** |
| ...of those, saved in your settings file | **230** |
| ...of those, gone when you close the game | 202. Most are tests, clocks, debug and speed switches |

**By report:** 01: 130. 02: 84. 03: 66. 04: 18. 05: 27. 06: 22. 07: 1. 08: 6. 09: 21. 10: 80. 11: 52. 12: 162. 13: 46. 14: 15. 15: 10. 16: 37.

### 1.1 Hidden ones worth a menu row

| Setting | What it does | Starts at |
|---|---|---|
| `vr_melee`, `vr_melee_speed_min` | Hitting with your hands, and how hard you must swing | On, 3.5 |
| `vr_hand_use`, `vr_hand_pickup` | Press switches and pick things up by hand | On |
| `vr_guard_deflect` | A shield throws shots back | Off |
| `vr_shot_haptics`, `vr_haptic_event_scale` | Buzz on every shot, and how strong | On, 1 |
| `vr_pause_on_unfocus` | Pause when the headset comes off | On |
| `vr_heavy` and its 11 numbers | Big guns feel heavy | On |
| `vr_avatar_mod_hands_scale` | Size of a gun pack's guns in your body's hand | 0.72 |
| `voice_volume`, `voice_gate` | How loud your friends are, and how loud you must be | 1, 0.02 |
| `rs_vrsound` | Hear from your head and hands | On |

### 1.2 Saved and hidden: the trap

A default changed in the code does not reach anybody whose settings file already holds the old one. With 230 saved settings no screen shows, two PCs with the same engine can behave differently and nobody can see why.
Online it matters for one of them, `ee_edf` (`06` §3.1). For the rest it is looks and feel. One button would do: **"put REMA's hidden settings back"**.

### 1.3 Settings that do nothing

| Setting | Where | Kind |
|---|---|---|
| `gl_link_playerlights` | `src/rendering/r_utility.cpp:185` | Read by nothing. Also in `12` |
| `r_transparentPlayerSprites` | `src/rendering/hwrenderer/scene/hw_weapon.cpp:114` | Read by nothing. Saved |
| `enablemods`, `g_statdb` | `src/selaco_compat.cpp:12-13` | Stubs, so Selaco's menus open. Go with **O** |
| `g_viewbob` | `src/d_netinfo.cpp:61` | Read by Selaco's own scripts. Goes with **O** |

### 1.4 The menus

`menudef.txt` has 929 rows that change something. Stock has 542. Every row was checked against the engine: **none points at a setting that is not there**, and no page leads nowhere. 111 rows sit on one page, Developer Options.
33 settings appear in more than one place, mostly the light and distance ones. That is untidy and harmless.

## 2. Keys: two faults

**2.1 A fresh install on a flat screen.** The layout setting starts on 1 (`c_bind.cpp:887`), and layout 1 is a VR one (`c_bind.cpp:900-902`) with seven keys and sticks in it (`wadsrc/static/engine/vr/defbind1.txt`). **Seen**, asking the engine what each key does:

| Key | REMA, fresh | Stock |
|---|---|---|
| W, A | Nothing | Forward, left |
| Ctrl | Nothing | Crouch |
| Shift | **Fires the off-hand gun** | Run |
| Left mouse | Fire | Fire |

S, D, E, R and Space come from the same missing list. A controller works. A friend who joins you from a flat screen must first find "Layout" in the controls menu and choose another. **Fix:** in a flat session, start on the normal keys (layout 4).

**2.2 A mod's own keys.** A mod can bring a `DEFBINDS` list. Stock reads it, and never lets it change a key you already use. REMA reads it only if `cl_custombinds` is on, and it starts off (`c_bind.cpp:44`, `c_bind.cpp:869`). **Seen:** a test mod's key J stayed empty. So reload or grenade keys
from such mods are missing, and it looks like the mod is broken. **Fix:** on by default. The rule about not touching your keys is still there (`c_bind.cpp:871-878`).

## 3. Script functions

**By report:** 01: 29. 02: 37. 03: 47. 04: 65. 05: 95. 06: 4. 08: 74. 09: 58. 10: 70. 11: 101. 12: 5. 14: 38. 15: 49. 16: 43.

The first count, `data/functions.tsv`, also said 715, by luck: it missed six real ones with long argument lists (`SpawnParticles`, `SpawnGpuParticles`, `SpawnEffectLight`, `SpawnEmissiveVolume`, `PaintSurfaceDamage`, `SetVolumetricBeam`) and held six that no script can call (`StatDatabase`). The new list replaces it.

### 3.1 The 370 without a caller, settled

| Why | Number | Families |
|---|---|---|
| **Spare parts.** The rest of the family is in use: a "clear", a "count", a "read back" | 123 | Gun parts 24, glow and fog 15, body and gun table 11, beams 7, holsters 7, and 21 more |
| **Waiting for a mod.** Whole families with no user yet | 101 | §3.2 |
| **On the cut list already** | 136 | **E** 27, **O** 34, **N** 21, **V** 17, **AD** 15, **AB** 10, **T** 4, **AC** 4, **AA** 3, **P** 1 |
| **A tool of yours** | 10 | The pose bench |

### 3.2 The families waiting for a mod

| Family | Functions | What a mod could do with it | Verdict |
|---|---|---|---|
| Floating panels | 30 | Signs, damage numbers, VR menus (`11`) | **KEEP** |
| Where and how big is a model | 14 | Seat a gun, size a holster (`14`) | **KEEP**, fix 37 |
| Knock-back and stun | 13 | `10` §6. Its notes name RS_WorldHands | **KEEP** |
| Reading any script value by name | 11 | Show another mod's gun stats without needing that mod | **KEEP**. It can only read |
| Body hit boxes | 11 | `16` §4 | **KEEP** |
| Hits on what you see, extra sight points, missiles listed | 11 | `16` §4 | **KEEP** |
| Saved number files | 5 | A mod saves its own numbers to `rs_profiles` | **KEEP**, §3.3 |
| View maths | 4 | Selaco's. Turns a place in the world into a place on the screen | With **O** |
| World pitch | 2 | `14` | **KEEP** |

### 3.3 Two families that answer for this PC only

- **Saved number files** (`JSONProfile...`, `doombase.zs:1484-1488`) read a file on this PC. File names are checked, so a mod cannot reach outside its folder (`vmthunks.cpp:8810`).
- **`Globals`** (`engine/base.zs:966-974`) is Selaco's version of the same thing.

If a mod reads a number from either and then uses it in the game, two players get two games. Fine for menus and looks. Neither says so in its notes.

## 4. Leftover questions from the other reports

| Question | Answer |
|---|---|
| Who draws the coloured edge round a thing? (`11` §12) | The sprite drawing (`src/rendering/hwrenderer/scene/hw_sprites.cpp:304-307`). **RS_Radiance** turns it on (`zscript/rss_effects.zs`, `zscript/rsr_handler.zs`). It is in use |
| Is there a hit-stop? (`09`) | Yes, a small one: a hard enough hit freezes the thing you hit for 2 tics (`p_affect.cpp:607`). It is part of knock-back |
| Who uses slow motion? (`09`) | Only the boxing kit (`doombase.zs:2243`). `16` §4 says keep |
| Which files had no report? | 36 were on the "not named" list. 34 are parts of things that have one: Eternity's data (12), car and bike physics (5) and the land (1) are `09`. Body and avatar (5) are `02`. Gun parts driven by hand (2) are `03`. Holsters and grabbing (2) are `04`. The headset link (2) is `01`, and body trackers over the network (1) are `02`. Voice (1) and the replay (1) are `05`. Beam outlines (1) are `09`, and "is there room here" (1) is `06`. The last two are Selaco's stand-ins for Doom's own things (`wadsrc/static/zscript/actors/standalone/stockstandins.zs`, line **O**) and the instrument bank in §6 |

## 5. What changed in the script language

| Change | Why | Would an old mod notice? |
|---|---|---|
| **Each hand runs its own gun.** While the off-hand gun's code runs, `player.ReadyWeapon`, `WeaponState` and the attack buttons mean **that** hand (`codegen.cpp:7923-7931`) | One gun script works in either hand | No, unless it holds two guns. Only reading is changed |
| `SoundHandle` | `14` §5 | No |
| A menu may change settings while it ticks, not only on a key press | Presets that apply at once | No |
| A client-only inventory item is allowed if it can never be picked up | A magazine drawn in your hand | No |
| `setdefault` in `CVARINFO` | A game changes one of the engine's defaults | No |
| One class name standing for another, `singleunit`, leaving out Doom's own monsters | Selaco | No |
| A script can now replace an engine function that takes a whole struct | A stock fault | No |

The words that **do** break old mods (`Wake`, `Sleep`, `Grunt`) are in `16` §1.3. The three broken sound calls are fix 17.

## 6. Leftovers

| Cut line | What | Size |
|---|---|---|
| **AL** | `src/utility/data/xg.h` and `xg.wopn`: an old copy of an instrument bank. The music library has its own, and no source or build file names this one | 5,185 lines and 62 KB |

## 7. What looks wrong, worst first

1. No walking keys on a fresh flat install (§2.1). Seen.
2. A mod's own keys are ignored (§2.2). Seen.
3. 230 saved settings nobody can see (§1.2).
4. Two families answer for this PC only and do not say so (§3.3).

## 8. Not settled

| Question | What would settle it |
|---|---|
| Do your other mods use any of the 101? | Search them for the names in `data/functions_by_report.tsv`, column "settled", "waiting for a mod" |
| Which hidden settings are already changed on your PC? | Your `doomxr.ini` against `data/settings_by_report.tsv`. Minutes, if you want it done |
