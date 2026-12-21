# Check of 16_STOCK_DOOM.md

Checked 2026-12-21 on engine `1f598f452a`, by the same session that wrote it. The game was run, on the rig's engine (source `85cf93fd`), on the owner's `doom2.wad`, flat screen, no headset.
**Every fault below was looked for on `main` as well: all still there.**

**Every citation was opened first**, all 35. That pass moved none, and spelled out seven that were ambiguous.

**Sample:** seed `11616`, 20 of 35, drawn after it. **Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Citation | Claim | Verdict |
|---|---|---|---|
| 1 | `g_game.cpp:485-498` | Speed is multiplied by `vr_move_speed` over 25 | OK |
| 2 | `p_mobj.cpp:3275` | Floor contact within 2 units, no player test | OK |
| 3 | `p_mobj.cpp:3593` | No falling within 2 units | OK |
| 4 | `player.zs:1444` | The player's own test | OK |
| 5 | `doombase.zs:297-299` | `Sleep`, `ShouldWake`, `Wake` on everything that thinks | OK |
| 6 | `actor.zs:1489` | `Grunt` | OK |
| 7 | `events.zs:252` | `PreSave` | OK |
| 8 | `p_actionfunctions.cpp:79` | `vr_recoil` starts off | OK |
| 9 | `p_actionfunctions.cpp:1274-1285` | Returns before pushing | OK |
| 10 | `menudef.txt:1800` | The switch is in a menu | OK |
| 11 | `p_pspr.cpp:1364` | Moves the layer that asked | OK |
| 12 | `p_local.h:573` | The new default channel | OK |
| 13 | `p_mobj.cpp:8444` | The launch sound | OK |
| 14 | `p_mobj.cpp:2164` | Sky walls need Eternity's mark | OK |
| 15 | `p_trace.cpp:47` | Server setting, off | OK |
| 16 | `p_map.cpp:2080` | Block bits | OK |
| 17 | `doombase.zs:2230-2257` | The world clock's rules | OK |
| 18 | `actor.h:2863` | Shots you can dodge | OK |
| 19 | `p_map.cpp:455` | Body hit boxes are off online | OK |
| 20 | `mapdata.zs:760-775` | Room light trim | OK |

## What was run

| Run | Printed |
|---|---|
| Floor test | `rise from floor 0.0, from floor+3 13.0, puff 0.0`; `missile at +1.5: exploded missile at +6: flying` |
| Speed test, `+forward`, then `+speed` | Command 4864, then 9728. That is 19 and 38 times 256. Doom's would be 6400 and 12800 |
| Recoil of 20 | Speed 0.00 |
| Weapon offset | From a layer: `weapon y 32 overlay y 77`. From an event handler, asking for 60: `weapon y 32` |
| 16 mods, one idea each | Refused: `Wake`, `Sleep`, `Grunt`, `PreSave`, `CheatMenu`. The other eleven started |

## What I tried to break

- **"There is no switch for recoil in a menu."** The first draft said that. It was wrong: it is in the VR weapon options. Corrected before this went out.
- **"Old mods will not compile."** I expected mods with their own `FireWeapon(State)` or `PickNextWeapon()` to be refused, because REMA added a hand to those. They start.
- **"`action` on `A_StartSound` breaks callers."** Called it from an item, an event handler, a menu tick, a static function and a struct. All start.
- **"Eternity changes ordinary maps."** Followed each new test back to what sets it. All need an Eternity map, a loaded name list, or a server setting.
- **"Stock does X"** was read from UZDoom's source. No stock engine was built, so the "Stock" column in §1.2 is worked out, not watched.
- **"Read by nothing" (AK).** Searched the whole tree for the file name, and read `zscript.txt`, which names only the `.zs`.
