# Check of 02_BODY.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `20202`, 20 of 362 citations. "Line" is the line in the report before these edits.
**Result: 18 OK, 2 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 325 | `p_vrtorso.cpp:189` | Scale held between 0.7 and 1.3 | OK |
| 2 | 392 | `vr_bodyinfer_input.cpp:540` | Tracker reset countdown | OK |
| 3 | 50 | `vr_body.cpp:107` | `vr_body` is 2 and saved | OK |
| 4 | 359 | `vr_rig.cpp:2403-2420` | Body sized by the neck once fitted | OK |
| 5 | 441 | `vr_avatar_pose.cpp:3221-3223` | "My own eyes" is judged from the main view | OK |
| 6 | 349 | `remamenus.zs:407` | SEATED PLAY row | OK |
| 7 | 601 | `p_vrtorso.cpp:181` | `vr_main_left` read | OK |
| 8 | 56 | `vr_bodyinfer_input.cpp:1303` | SlimeVR priority 20 | OK |
| 9 | 677 | `vr_avatar.cpp:411` | `VRWEARFIT` read | OK |
| 10 | 738 | `docs/FEATURES.md:115-116` | The doc promises a bending body | OK |
| 11 | 412 | `vr_avatar_pose.cpp:3457-3472` | `ownhide` bones | OK |
| 12 | 125 | `p_user.cpp:2174` | Torso runs for every player | OK |
| 13 | 659 | `vr_rig.cpp:350` | Height command | OK |
| 14 | 208 | `vr_avatar_pose.cpp:1890-1910` | Poser asks for spine and legs | OK |
| 15 | 315 | `p_vrtorso.cpp:239-276` | What the torso reads | OK |
| 16 | 361 | `rs_avatar/MENUDEF.txt:121` | "a headset cannot type", about the neck fit | **OFF:** said about the body recorder |
| 17 | 812 | `rs_headcrouch.cpp:51-53` | Tallest ever, sinking | **OFF:** lines 50-51 |
| 18 | 591 | `vr_rig.cpp:1585` | Old follow speed | OK |
| 19 | 265 | `vr_body.cpp:2134-2218` | `vrbody.txt` | OK |
| 20 | 823 | `vr_body.cpp:3431` | Chair hook gives up without its variables | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words 3, section 2, W2 | The body stays stiff when you duck | Also: your eyes sink into its chest |
| Plain words 4, section 8 | A second switch is off | Off on a fresh install, but **probably on in the owner's own ini**, with the evidence |
| Plain words 6, section 17 | Friend's body inside you | Also: his helmet comes too, and it shows only while his real spot is in view. Added the engine's own note that admits it |
| **Section 9** | Torso "cleared on respawn and level change" | **Wrong.** Wiped only on a new game or when a player leaves. A new map or death restarts the facing only |
| Section 11 | "a headset cannot type" about the neck fit | Said about the recorder; reworded |
| Section 17, W6 | Left-handed friend has "hands swapped" | Hands and gun are in the right places; his **arms cross** |
| Table 10, CUT list | Chair hook CUT? | MOVE OUT: its own note names Lucky & Wild (`vr_body.cpp:3396`) |
| Table 20, section 20, CUT list | Joint drive "See 07" (07 says nothing) | CUT?, 1,575 lines, only together with the hand drives in 03 |
| Script functions | `VRTorso.Anchor`, `VRAvatarTable.Count`, `.NameAt` used by RS_Avatar | No caller found |
| Five heights | `rs_headcrouch.cpp:51-53` | `:50-51`, and only while you are not ducked |

## What I tried to break and could not

- **`vr_body` waits on `vr_bodyinfer`.** Read all four sources. Only two give a head, and one of those is a desk fake that is
  off. Searched the engine's lumps, menus, scripts, RS_Avatar and the current launchers for anything that sets it. Nothing
  does since launcher 1109p.
- **A friend's body at your own head (W1).** Looked for an owner check in every caller of the body placement: eight places, no
  check. The only owner checks are in the spine solver and the hands, which is why the arms reach the right way.
- **The mirror hides head and helmet (W3).** Looked for any place that swaps the main view for a mirror. There is one only in
  the old software renderer. The outside "chase" camera does show the head, so the fold itself works as meant.
- **SlimeVR needs three switches (W4).** Each is tested on its own path.
- **LEFT-HANDED undoes itself (W5).** The write-back has no condition beyond "in VR".
- **W7, W8, W9.** The shared tallest memory, the unused arm-size fix and the default that shows an unposed body are all as
  written.
- **The torso is SYNCED.** Found no read of the clock, the renderer or a private setting.
- **CUT? rows.** `VRTorso.Freeze`, `SocketWorld`, `BodyYaw` and the old role 2 placement have no live caller, including in
  `tools/fittingroom`.

## Still open

- Whether `vr_bodyinfer` is on in the owner's ini. The file says, not the source.
- W1 and W3 are strong by reading. One screenshot each would close them.
