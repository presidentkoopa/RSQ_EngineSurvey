# Check of 06_NETPLAY_SAFETY.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `6106`, 20 of 262 citations. "Line" is the line in the report before these edits.
**Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 311 | `doombase.zs:1490` | `IsVRInputSuppressed` answers for this PC | OK |
| 2 | 131 | `d_net.cpp:1381` | The one place that asks for a repair | OK |
| 3 | 278 | `p_user.cpp:2675-2686` | The backup keeps the mask, not the press | OK |
| 4 | 87 | `g_game.cpp:2682-2684` | Holsters, grabs, touch wiped for a leaver | OK |
| 5 | 247 | `resourcefile.cpp:329` | A folder counts as length 0 | OK |
| 6 | 433 | `p_vrhand.cpp:73-121` | Hands kept for scripts, from the command | OK |
| 7 | 73 | `g_level.cpp:525` | First caller of `G_NewInit` | OK |
| 8 | 470 | `p_user.cpp:145-153` | VR or flat is decided per player | OK |
| 9 | 86 | `g_game.cpp:2681` | Torso wiped for a leaver | OK |
| 10 | 291 | `p_vrhand.h:100` | `P_ClearVRHands` header line | OK |
| 11 | 73 | `d_main.cpp:2075` | Second caller of `G_NewInit` | OK |
| 12 | 84 | `p_vrgunseat.cpp:39` | The gun seat table | OK |
| 13 | 351 | `dthinker.cpp:1507-1509` | Positions compared to the last bit | OK |
| 14 | 322 | `fitmode.zs:610-616` | Only his own PC reads the sticks | OK |
| 15 | 430 | `vk_openxrdevice.cpp:6480` | Local hand write is blocked online | OK |
| 16 | 415 | `p_map.cpp:314` | The shot clamp is shared | OK |
| 17 | 537 | `g_game.cpp:258-286` | Which hand your body follows | OK |
| 18 | 194 | `vmnatives.cpp:1069-1080` | Scripts set engine settings from menus only | OK |
| 19 | 405 | `p_mobj.cpp:9109` | `use_action_spawn_yzoffset` not in a netgame | OK |
| 20 | 552 | `vk_openxrdevice.h:225` | Extra buzz call on this headset only | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Risk table, 2.0, 6, 8, 10 | - | **New R0, now first:** the engine's own name tags shift the dice after a death and return, a repair or a late join |
| Plain words | Second game of the evening came first; repair is good | Death and return first; "the repair brings the same problem back" |
| R1 | After the repair everyone is fine | The repair sets off R0; a guest's gun seats go missing until the clock catches up |
| R2 | Ends at the next death, map or host's command | Not at a death: when a player **comes back** from the dead. R0 and R5 can cause it, they do not always |
| R4, section 3 | 738 unshared settings | **732.** 45 are shared: 39 by the host, 6 per player |
| R5 | "Noticed: yes" | Only at once for an actor. Table of what takes a number and what does not; when it is noticed; why a repair does not hold |
| R10 | "One PC's extra roll", no limit given | Only other dice without a name, thrown outside a thing's own turn |
| R14 | One function uses the system's trigonometry | Two: `QueryFloorRegion`, called by nothing, and a stock bone-to-angle one (`p_mobj.cpp:4688`) |
| 3.1 | - | Added stock `cl_doautoaim`: one per PC, changes aim, needs a mod to matter (`p_map.cpp:6047`) |
| 3.2 | - | Added `sim_portallinks`, `sim_renderlistkey`, `sim_densereset` and its two, `sim_denselights`, `sim_parallelscan` |
| 3.3 | `use_action_spawn_yzoffset`, one place | All five places; plus `use_mode`, `vr_recoil`, `vr_momentum`, `vr_momentum_threshold`, `vanilla_melee_attack` |
| 4.1 | - | Added the SteamVR driver's writes (blocked) and two aim helpers that are **not** blocked but harmless |
| 4.3 | - | Added the helpers that fade a scorch mark, and one exception to the "shapes made from pictures" row (`RS_DRAWNQ_LOCALOK`) |
| 5 | The check sees "every thing in the level" | Every **actor** linked into the map. Not visual thinkers |

## The question about one extra thing on one PC

It holds. The number is given on a thing's first turn (`dthinker.cpp:61-62`, `:2032`). One-PC-only things take none. Particles, attached lights and
helpers with no script name take none. Plain actors and plain `VisualThinker`s do. The check sees an extra actor at once and never sees an
extra `VisualThinker`. The snapshot puts the count right, and whatever made the extra thing makes it again. The engine does this to itself: R0.

## What I tried to break and could not

- **R0.** Looked for a reset of the counter on death, on load and on a new map; for a one-PC-only mark on the tag; for a clean-up after a load.
  None. Worked it through with a small counting script: death and return gives 2 against 1, a repair gives 2 against 3.
- **R1.** Searched every caller of `G_NewInit` and every reset of the counter. Two callers, no reset on the title path.
- **R2.** Looked for a retry, a timer or a receipt. None.
- **R3.** `RemaNetRevision` is 4, set 2026-11-25. Four later changes are dated in the code.
- **R4, R6, R7, R8, R9, R12, R13, R15.** Each followed to its lines. `P_ClearVRHands` has no caller.
- **"All local hand writes are blocked online."** Searched every write to the hand positions. All blocked, or put back afterwards (the gun scope,
  `rs_handcam.cpp:133-143`), or in a file that is not built (`src/gl/stereo3d/gl_openxrdevice.cpp`).
- **"The avatar never decides a result."** Followed holsters, grabs, shields, shots, melee and touch to their inputs. None is a model or this PC's setting.
- **The skip switches do not change who gets which number.** The number is given before the skip is decided.
