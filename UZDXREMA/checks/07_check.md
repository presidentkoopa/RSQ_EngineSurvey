# Check of 07_AVATAR_CONTRACT.md

Second reader, 2026-12-21, on engine `1f598f452a`. Nothing was built or run. Everything below is by reading.

**Sample:** seed `7107`, 20 of 262 citations. "Line" is the line in the report before these edits.
**Result: 20 OK, 0 OFF, 0 WRONG.**

| # | Line | Citation | Claim | Verdict |
|---|---|---|---|---|
| 1 | 76 | `handler.zs:128` | `VRRigHand` is set here | OK |
| 2 | 330 | `vr_rig.cpp:1362` | `vr_rig_debug` level 2 | OK |
| 3 | 181 | `look.zs:281-284` | Holster spot calls | OK |
| 4 | 268 | `p_vrtoolkit.cpp:353` | "How heavy is this?" from the grab core | OK |
| 5 | 222 | `vr_avatar_pose.cpp:1580` | Reader of `vr_avatar` | OK |
| 6 | 79 | `vr_avatar_pose.cpp:1570-1606` | Body matched by class name | OK |
| 7 | 505 | `HOLSTERS.md:123` | Points at a folder that is not on `main` | OK |
| 8 | 255 | `doombase.zs:1416` | Declaration the mod uses | OK |
| 9 | 409 | `vr_rig.cpp:2326` | Sized by `vr_fit_height` | OK |
| 10 | 166 | `gear.zs:739` | `SetPrevWeapon` | OK |
| 11 | 408 | `vr_rig.cpp:2483-2485` | Any role 1 body goes to this eye | OK |
| 12 | 128 | `p_vrgrab.cpp:290` | `MASSDEF` is read here | OK |
| 13 | 181 | `vmthunks.cpp:10638` | `RoomMetres` | OK |
| 14 | 100 | `hw_sprites.cpp:575-588` | Sprite hiding is drawing only | OK |
| 15 | 222 | `vr_avatar_pose.cpp:1399` | Reader of `vr_avatar` | OK |
| 16 | 409 | `vr_rig.cpp:2234-2237` | No branch for whose body it is | OK |
| 17 | 331 | `vr_rig.cpp:559` | `vr_rig_fake`, debug, not saved | OK |
| 18 | 500 | `rs_avatar/README.md:106` | "Rings glow faintly all the time" | OK |
| 19 | 166 | `gear.zs:572` | `SetDraw` | OK |
| 20 | 346 | `d_netinfo.cpp:91` | `vr_holster_reach` | OK |

## Changes made

| Where | Before | After |
|---|---|---|
| Plain words 5, 7.1 | Friend's body is drawn on you | Also: only while the spot where he stands is in view, on his floor height, and not at all if his floor is above your eye |
| Plain words 12, 8.2 | `hands_only` (34 MB): nothing uses it | **Keep the folder.** It is the source of every hand pose. Only leave it out of the pk3 |
| Row 1.13, 8.3 | Distance grab: "core runs, no rules match" | True with RS_Avatar only. **Without it the engine's built-in rules are on**, and the hand counts as busy |
| 8.3 | - | Added: cutting the pull alone stops RS_Avatar and the Fitting Room from loading (agrees with `04`) |
| Row 2.2 | 22 uncalled `VRAvatarTable` calls | 12 |
| 2.2 | The Fitting Room "is not in these repos" | It is: `tools/fittingroom`. It calls nine of the ten `Bench` calls |
| 2.2 | `VRGunFit` calls: no call found | A tool in the engine repo writes them into its gun pack |
| 2.2 | `VRTorso.Freeze`: no call found | Named only in old, unpacked scripts under `reference/` |
| 7.9 | - | Added: menus cannot hold the sticks separately. The script call drops the holder's number |
| 9 | Fitting room listed as missing | Removed. Only the BD22 gun pack is missing |

## What I tried to break and could not

- **A friend's body is drawn on you.** Followed all three ways in: the draw, the helmet and the arms. Nobody asks whose body it is. `02` says the same.
- **Your head is missing in the mirror.** Followed the mirror's draw to the rule that hides the head. No exception for a mirror.
- **The generator that says it wrote nothing.** Ran `genbodies.py` on a scratch copy outside the repo. It printed "REFUSING TO RUN" and
  "NOTHING HAS BEEN WRITTEN", stopped with an error, and `bodies.zs` had changed: one body was gone.
- **The copied tools.** The five reference files are the same byte for byte.
- **`session_backup_2026-11-13`.** 87 files, 428 KB. Nothing names it.
- **Fit mode and being unhurtable.** The command runs on every PC and the old state is put back on the way out (`fitmode.zs:136-138`, `:165`). The weak spot is the one in `06`, R10.
- **"RS_Avatar is safe online."** Looked at every spawn and every reading of this PC's hands. The plain spawns are made on every PC alike, or are
  the mirror, which refuses to run in a netgame. The live hand readings are in fit mode only.

## Not settled

Whether the 12 uncalled calls are used by the BD22 VR gun pack. That pack is not here.
