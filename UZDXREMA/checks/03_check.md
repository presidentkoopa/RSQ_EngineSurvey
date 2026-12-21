# Check of 03_HANDS.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `30303`, 20 of 274 citations. "Line" is the line in the report before these edits.
**Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 109 | `vr_grasp.cpp:206-400` | The older finger solver | OK |
| 2 | 588 | `p_vrgunseat.cpp:295-296` | The game stops at a word it does not know | OK |
| 3 | 411 | `p_map.cpp:317-345` | `P_ShotOrigin` | OK |
| 4 | 628 | `vr_avatar.cpp:1077` | "Already read" flag nothing resets | OK |
| 5 | 580 | `vk_openxrdevice.cpp:5487-5488` | Comment says the hand moves with the gun | OK |
| 6 | 539 | `p_vrgunseat.cpp:284-303` | `VRGUNSEAT` row format | OK |
| 7 | 619 | `p_mobj.cpp:9155-9164` | Recoil sits inside the haptics test | OK |
| 8 | 597 | `vk_openxrdevice.cpp:5873` | Only a holster grip is held back | OK |
| 9 | 370 | `vk_openxrdevice.cpp:4463-4474` | Hand tracking as fallback | OK |
| 10 | 131 | `vr_avatar_pose.cpp:2607` | Worn fingers, right side only | OK |
| 11 | 410 | `p_user.cpp:131-302` | Aim set from the command | OK |
| 12 | 534 | `models.cpp:3021-3040` | `VRWEAR` reader | OK |
| 13 | 155 | `vr_avatar.cpp:273` | A broken curl table is refused | OK |
| 14 | 313 | `vk_openxrdevice.cpp:5283-5288` | Distance does not break the hold | OK |
| 15 | 370 | `vk_openxrdevice.cpp:4669` | All five fingers follow | OK |
| 16 | 230 | `libraries/quakevr_hands/README.md:43-44` | Solve times are that file's | OK |
| 17 | 478 | `vk_openxr_handtracking.cpp:19` | Hand tracking on | OK |
| 18 | 259 | `models.cpp:345` | `vr_gun_anchor` off | OK |
| 19 | 249 | `vr_grasp.cpp:55` | MD3 meshes only | OK |
| 20 | 182 | `vr_avatar_pose.cpp:2607-2677` | Worn fingers copied from the mod hand | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words 4, sections 11 and 15.11 | "you see him right-handed"; "his gun, arms and fingers are on the wrong side" | **Wrong.** Gun and hands are in the right places; his **arms cross** |
| Plain words 5, sections 7 and 15.1 | No size given | Size worked out from the spring's numbers: 1 cm for a pistol, over 10 cm for a BFG type. Not measured |
| Plain words 7, 15.3 | Off grip is "previous weapon" | Also: with both grips held it opens the automap |
| Plain words 9, 15.4 | The 113 poses "never load" | They **load** and are never **picked** (`grip_` is missing from the name) |
| Plain words 11 | 3,600 lines in nine pieces | About 5,000 in eight, two of them MOVE OUT, two that go as a pair |
| Section 1.2 rank 4, table, CUT row | Older solver only if the DLL is missing | Also runs when the DLL refuses a gun or a hand |
| Sections 6 and 15.5 | OpenVR "not built by default", "unbuilt" | It is in the Windows build (see 01) |
| Live hand drives, 847 lines | CUT? alone | **Cannot go alone.** The joint drive (1,575) is built on them. 2,422 together |
| `vr_handpose`, 1,778 lines | CUT? | MOVE OUT. It also places follow-hand modes 3 and 4, which the engine says the Selaco pack sets |
| `RSTwoHand`, 455 lines | CUT? | MOVE OUT: "so the Selaco VR pack loads" |
| Follow-hand props, 170 lines | CUT? | **UNKNOWN.** RS_Ballistics' own comment says a gun pack uses them, and the cited block also serves the MODELDEF hand flags |
| `vr_stabilize_*` | No warning | Two lines in the engine's own pack must go in the same change |
| Section 9 | RS_Avatar does not use follow-hand | Also names who does, by comment |
| Table note | "README's KEEP and MOVE OUT still mention games" | Out of date; removed |

## What I tried to break and could not

- **The finger precedence table.** Walked all four columns with default settings, in the order the code runs. Every row holds.
- **The gun moves and the hand does not (15.1).** Followed both values from the controller to the drawing. The drawn hand
  reads the raw grip, which weight never writes. RSQ guns are safe in the main hand, as the report says.
- **The engine asks for the wrong pose name (15.4).** No other lookup tries the bare name.
- **Item 2, the seat file.** Compared what the bench writes with what each reader accepts.
- **Item 5, the dead menu row.** One reader, in the OpenVR file.
- **Items 6, 7, 8, 9, 10 and 12.** Each condition is as described.
- **The CUT? rows that stay** (older solver, hand anchors, `vr_stabilize_*`, `vr_rig_hold_weapons`, `vr_gun_anchor`). Searched
  callers, string lookups, scripts, lumps, menus and the build files in the engine, RS_Avatar, RS_Radiance and
  RS_Ballistics.

## Still open

- The gun packs (RSQ, BD22) are not on this machine. They could use the drives or the follow-hand props.
- How the weight gap looks in a headset.
