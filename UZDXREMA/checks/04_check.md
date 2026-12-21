# Check of 04_HOLSTERS_GRAB_GUARD.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `40404`, 20 of 140 citations. "Line" is the line in the report before these edits.
**Result: 19 OK, 1 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 420 | `p_vrgear.cpp:1028-2371` | Desk tests, 1,344 lines | OK |
| 2 | 450 | `hw_vrmodes.cpp:1084` | Haptics on | OK |
| 3 | 439 | `p_vrtoolkit.cpp:43` | Hand use on, host decides | OK |
| 4 | 216 | `p_vrtoolkit.cpp:496-506` | Throw speed | OK |
| 5 | 440 | `p_vrtoolkit.cpp:44` | Hand pickup on | OK |
| 6 | 147 | `p_vrgear.cpp:55` | 3 tics before a press | OK |
| 7 | 379 | `p_vrgrab.cpp:276-277` | Read-once flag | OK |
| 8 | 195 | `rs_avatar/VRGRAB.txt:75-78` | Why the grab is off | OK |
| 9 | 446 | `d_netinfo.cpp:91` | Reach is sent per player | OK |
| 10 | 161 | `rs_avatar/zscript/gear/gear.zs:883` | The pouch service | OK |
| 11 | 170 | `p_vrgear.cpp:1043` | `vr_gear_selftest` | OK |
| 12 | 420 | `p_vrgear.cpp:1043` | Same, second mention | OK |
| 13 | 479 | `actor.zs:1496-1500` | Five hand events | OK |
| 14 | 269 | `p_vrtoolkit.cpp:539-547` | Squeeze to pick up | OK |
| 15 | 192 | `p_vrgrab.cpp:343-367` | One deny rule means no candidates | OK |
| 16 | 390 | `p_guard.cpp:370` | A comment gives the wrong default | OK |
| 17 | 447 | `vk_openxrdevice.cpp:227` | Holster grip owns the key | OK |
| 18 | 343 | `p_vrhand.cpp:255-323` | `HandClimbStep` | OK |
| 19 | 301 | `p_guard.cpp:477-487` | Telefrag, crusher, forced, own rocket get through | **OFF:** covers forced damage and your own shots only |
| 20 | 445 | `p_guard.cpp:47` | Deflect off | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words 5, 11.1 | Hand near, or waved along, a wall | **Toward** a wall within about 35 cm, at about 1 m/s against your own body. No button needed. Walking does not count. VR only. At most once per 20 tics a hand |
| 11.1 | - | Also sets off a map's "use wall" action |
| Plain words 6, 11.2 | Grip also switches weapon | Main grip does it after any length of squeeze; both grips open the automap |
| Plain words 7, section 5, 11.3 | 400 damage may be a mistake; `docs/FEATURES.md` says otherwise | **Wrong about the doc.** `docs/FEATURES.md:150` says "up to twice that... berserk x10". It is a decision, not a bug |
| Plain words 3, section 3, 11.4 | Half a grab runs and gets in the way | The player sees nothing and nothing is blocked that exists. Wasted work only |
| Section 8 | Telefrag and crusher "not stopped" | Crusher passes because it has no attacker. A telefrag is **not guaranteed** to pass: it is not marked as forced |
| 11.8 | - | The shield's comment on both is wrong |
| `RSHaptics`, `HandClimbStep` | CUT? | MOVE OUT, by their own comments ([SELACO]; "Added for ZelDoom's cellar ladders") |
| `HandClimbStep` | "Self-contained" | Not quite: it keeps saved values on the player |
| Distance grab CUT? | Three RS_Avatar script files go with it | Also `rs_avatar/MODELDEF.grab` (stops the game at start), the engine's own fitting room, and savegame hooks. Full list added |
| Shield CUT? | - | Coupling list, who it was written for, and the comment that says the owner ruled on it |
| Section 13 | "None of these is in a menu" | The last two are |
| Table row 6 | Cost "None" | One line trace a tic while a hand moves |

## What I tried to break and could not

- **The wall grunt.** Looked for a check that would stop it on a plain wall. The "no fail sound" switch only covers a later
  step. The first step plays the sound and answers yes. The 20-tic pause limits it but does not prevent it.
- **Squeezing also sends the weapon key.** Followed the key from the controller to the binding. Only a holster holds it back.
  RS_Avatar does not rebind it.
- **No engine grab works with RS_Avatar.** The deny rule leaves no candidates, no class in scope is marked `+VRGRABBABLE`, and
  RS_Avatar's own grab handlers are not registered. Only the plain hand pickup works.
- **Punch numbers** 40, 400 and 120. Redone from the code.
- **Tic order and both referees.** Walked in order.
- **Old claim flags unused.** Only RS_Avatar's retired folder names them.
- **Tables survive an in-process restart (11.6).** Nothing clears the flags.
- **Shields idle by default.** Nothing in scope raises one.

## Still open

- The gun packs (RSQ, BD22) are not on this machine. They could use `RSHaptics` or a shield.
- How often the wall grunt happens in ordinary play.
