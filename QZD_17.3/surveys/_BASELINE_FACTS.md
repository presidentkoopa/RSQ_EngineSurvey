# Baseline facts — verified by hand before the topic surveys

> **QuestZDoom has no netplay** (the owner, 2026-12-21: "qzd has no netplay"). The old Doom network code is still in the
> source, but the app never starts it. A mod for QuestZDoom is a single-player mod: skip every
> "netgame", "desync" and "net-safe" remark in these reports.

**Re-checked on 2026-12-08 against both source trees** (the engine repo and the Quest wrapper repo). The
Quest native VR layer is in the wrapper repo; its paths carry the `QuestZDoom:` prefix (see below).

**Engine surveyed:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (emawind84's QuestZDoom engine).
Unprefixed citations in every report are **repo-relative** paths at that tag (`src/...`, `wadsrc/...`).

**The Quest native layer** (OpenXR session, poses, controller input, haptics) is not in that repo. It is in
`github.com/emawind84/QuestZDoom` at tag `qzd17.3`, whose engine submodule is pinned to the same engine tag,
and the Android makefile pulls its files in by relative path (`mobile/Android_src.mk:557-565`). Citations
into it carry the prefix `QuestZDoom:`, for example
`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:131`; `QuestZDoom:.../<file>` means that
same `QzDoom/` folder. The Quest standalone build is the main target. (Corrected 2026-12-08; see
27_VR_LAYER §2.)

This file is ground truth. Every topic report may rely on it without re-deriving it.
If a report contradicts something here, the report must say so explicitly and show its citation.
For the full traced VR layer, with every case and both builds, read `27_VR_LAYER.md`.

---

## 1. The entire VR surface exposed to ZScript

This is the whole list of fields and functions. The VR constants and weapon flags are listed below the
table. (Corrected 2026-12-08; see 27_VR_LAYER §4.1, §4.3 and §4.5.)

| ZScript | Declared | Native field | Thunk / export |
|---|---|---|---|
| `Actor.HmdPosition` (vector3, readonly) | `wadsrc/static/zscript/actors/actor.zs:277` | `src/playsim/actor.h:1668` | `src/scripting/vmthunks_actors.cpp:2195` |
| `Actor.OffhandPos` (vector3, readonly) | `actor.zs:272` | `actor.h:1661` | `vmthunks_actors.cpp:2191` |
| `Actor.OffhandPitch` (double, readonly) | `actor.zs:273` | `actor.h:1662` | `vmthunks_actors.cpp:2192` |
| `Actor.OffhandRoll` (double, readonly) | `actor.zs:274` | `actor.h:1664` | `vmthunks_actors.cpp:2193` |
| `Actor.OffhandAngle` (double, readonly) | `actor.zs:275` | `actor.h:1663` | `vmthunks_actors.cpp:2194` |
| `Actor.OffhandDir(actor, angle, pitch)` | `actor.zs:859` | `actor.h:1666` (fn ptr) | `src/playsim/p_actionfunctions.cpp:5704-5712` |
| `Actor.AttackDir(actor, angle, pitch)` | `actor.zs:858` | `actor.h:1659` (fn ptr) | `p_actionfunctions.cpp:5694-5702` |
| `Actor.AttackPos` (vector3, readonly) | `actor.zs:268` | `actor.h:1654` | `vmthunks_actors.cpp:2187` |
| `Actor.AttackPitch` (double, readonly) | `actor.zs:269` | `actor.h:1655` | `vmthunks_actors.cpp:2188` |
| `Actor.AttackRoll` (double, readonly) | `actor.zs:270` | `actor.h:1657` | `vmthunks_actors.cpp:2189` |
| `Actor.AttackAngle` (double, readonly) | `actor.zs:271` | `actor.h:1656` | `vmthunks_actors.cpp:2190` |
| `Actor.OverrideAttackPosDir` (bool, readonly) | `actor.zs:276` | `actor.h:1652` | `vmthunks_actors.cpp:2186` |
| `PlayerInfo.PlayInVR` (bool, readonly) | `wadsrc/static/zscript/actors/player/player.zs:3136` | `src/playsim/d_player.h:502` | `src/playsim/p_user.cpp:1946` |
| `PlayerInfo.resetDoomYaw` (bool, **writable**) | `player.zs:3060` | `d_player.h:362` | `p_user.cpp:1867` |
| `PlayerInfo.WeaponState` bit `WF_TWOHANDSTABILIZED` | `player.zs:3073`; `wadsrc/static/zscript/constants.zs:1242` | `d_player.h:164` | — |

`AttackDir` and `OffhandDir` do **not** return a direction vector. They return `(yaw, pitch, 0)` in
degrees, in the plain Doom convention: `.x` is a yaw like `Actor.Angle`, `.y` a pitch like `Actor.Pitch`,
positive looking down (`p_actionfunctions.cpp:5701`, `:5711`). Calling either on an actor that was never the
rendered player (any monster, a remote player's pawn) calls a null pointer; test `OverrideAttackPosDir` on
the same actor first. `resetDoomYaw` is the one script handle on the VR camera's yaw (27_VR_LAYER §9.2).
(Corrected 2026-12-08; see 27_VR_LAYER §4.1.)

VR weapon flags and constants (declared in script, read by the engine): `+WEAPON.OFFHANDWEAPON`,
`+WEAPON.NOHANDSWITCH`, `+WEAPON.TWOHANDED`, `+WEAPON.NOAUTOREVERSE`
(`wadsrc/static/zscript/actors/inventory/weapons.zs:98-101`); `PSP_OFFHANDWEAPON`; the `WF_OFFHAND*`
weapon-state bits; `BT_OFFHANDATTACK`, `BT_OFFHANDALTATTACK`, `BT_OFFHANDRELOAD`; `LAF_ISOFFHAND`,
`ALF_ISOFFHAND`, `TRF_ISOFFHAND`, `TRF_USEWEAPON`, `RGF_ISOFFHAND`, `FPF_ISOFFHAND` (declared but never
read), `CVF_RELATIVETOWEAPON`. Lines for each: 27_VR_LAYER §4.5. (Corrected 2026-12-08; see
27_VR_LAYER §4.5.)

### 1a. BOTH HANDS ARE FULLY TRACKED. (Corrected 2026-10-30.)

**An earlier draft of this file claimed there was no main-hand pose. That was wrong.**
It was caught by the grapple survey and verified by hand. The error came from reading
`hw_vrmodes.cpp:442-444` — which is the **non-VR fallback path**, where `AttackPos` is simply
set equal to `OffhandPos` and the player position — and mistaking it for the live VR path.

The live VR paths write a real, independent weapon-hand controller transform, exactly
symmetric with the offhand (corrected 2026-12-08; see 27_VR_LAYER §4.1):

```
src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:587-596   Quest: main hand, from weaponangles[] and weaponoffset[]
src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:600-609   Quest: off hand, from offhandangles[] and offhandoffset[]
src/rendering/gl/stereo3d/gl_openvr.cpp:2527-2537                  PC (OpenVR): main hand
src/rendering/gl/stereo3d/gl_openvr.cpp:2543-2553                  PC (OpenVR): off hand
src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:441-444        both builds: the non-VR fallback
```

On Quest the controller globals those lines read are filled by the wrapper:
`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:147-176` (main hand) and `:183-195` (off hand).

So the real picture is:

- **Main hand** — `AttackPos`, `AttackAngle`, `AttackPitch`, `AttackRoll`. Full 6DOF.
- **Offhand** — `OffhandPos`, `OffhandAngle`, `OffhandPitch`, `OffhandRoll`. Full 6DOF.
- **Head** — `HmdPosition`.
- Direction helpers for each: `AttackDir` (`actor.zs:858`) and `OffhandDir` (`actor.zs:859`).

Units and frames (corrected 2026-12-08; see 27_VR_LAYER §5.2-§5.4):

- `AttackPos` and `OffhandPos` are world (map) positions built from the pawn, not offsets and not metres.
  On Quest X and Y are measured from the pawn origin and Z from the interpolated eye
  (`hw_openxrdevice.cpp:593-596`, `:606-609`).
- `AttackAngle` is the Doom yaw of the barrel **minus 90**, and `AttackPitch` is the Doom pitch
  **negated** (`hw_openxrdevice.cpp:587-590`); stock code adds 90 and negates before use
  (`src/playsim/p_map.cpp:6175`).
- `HmdPosition` is raw tracking-space metres (`hw_vrmodes.cpp:445`), and on Quest it is one frame behind
  the hands (the base `SetUp` writes it at `hw_openxrdevice.cpp:523`, before the head is read at `:525`).

**Two independently tracked hands plus a tracked head.** Any mechanic needing two hands doing
different things in free space is viable. Boxing with both fists, two-hand handlebars, a bow
drawn between two hands, hand-over-hand climbing — none of these are blocked.

`OverrideAttackPosDir` (`actor.zs:276`) is the flag saying the VR override is live; it is set
to `!puristmode && (IsVR() || vr_override_weap_pos)` at `hw_vrmodes.cpp:438`, and the engine
branches on it all through `p_map.cpp` (`:4597`, `:4647`, `:4784`, `:4888`, `:5185`, `:5219`,
`:5649`, `:6168`, `:6289`), `p_mobj.cpp` (`:7331`, `:7374`, `:7476`) and `p_actionfunctions.cpp:1302`.
**Gate your hand-reading code on it**, but know what it does and does not tell you
(corrected 2026-12-08; see 27_VR_LAYER §4.4):

- It is false on the first tic after a load, on the tic after a save that writes a picture, with
  `puristmode` on, and for every remote player's pawn. On those tics the hand values are zero or the
  body-centred fallback; treat the tic as "no sample".
- It stays true while a menu is open, and the hand fields then hold the body-centred fallback
  (`hw_vrmodes.cpp:441-444`), not the controllers.
- It is only meaningful for the local player. It cannot tell you whether another player is in VR.

### 1b. There are no hand or head velocity fields.

Nothing in the table above is a velocity. Any speed, swing, flick, draw or throw
must be computed by storing the previous tic's `OffhandPos` / `HmdPosition` and
differencing. Budget for that in every design, and see §3 for the rate you get.
The Quest wrapper fetches controller velocity from OpenXR and never uses it
(`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:436-448`). (Corrected 2026-12-08; see
27_VR_LAYER §5.6.)

---

## 2. The offhand weapon system (this is real and substantial)

- `PlayerInfo.OffhandWeapon` — `src/playsim/d_player.h:384`
- `PSP_OFFHANDWEAPON` psprite layer, used throughout `player.zs`
  (`player.zs:411`, `:563`, `:1947`, `:1953`, `:1998`, `:2095`)
- Weapon flag `bOffhandWeapon` routes a weapon to that hand — `player.zs:1977-1998`
- Weapon flag `bTwoHanded` empties the other hand, both ways: an offhand two-handed weapon clears the
  main hand (`player.zs:1980-1984`), a main-hand one clears the offhand (`player.zs:1989-1993`).
  (Corrected 2026-12-08; see 28_GAMEPLAY_CLASSES, Conflicts.)
- Per-hand button checking: `CheckWeaponButtons(hand)` — declared `player.zs:2861`, called for both
  hands at `player.zs:587-588`
- Per-hand ready/fire/down state selection keyed on `hand` — `player.zs:398`, `:431`,
  `:466`, `:2092`, `:2429`
- Morph preserves it: `PremorphWeaponOffhand` — `d_player.h:410`

So: **two independently-driven weapons, one per hand, each with its own psprite layer and
its own state machine, is a shipped engine feature, not a hack.**

---

## 3. Update rate: hand pose is written per *frame*, read per *tic*

The hand and head poses are written from the **renderer**, not the playsim (corrected 2026-12-08; see
27_VR_LAYER §3.3):

- Fallback and `HmdPosition`, both builds: `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:437-445`
- Quest live poses: `src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:587-609`
- PC live poses: `src/rendering/gl/stereo3d/gl_openvr.cpp:2524-2554`

Two consequences, and they pull in opposite directions:

1. **The value script reads is fresh** — it is the latest rendered frame's pose, not a
   35 Hz-stale one. Good for thresholds. This holds in single player with no menu open. With a menu open
   the fields hold the body-centred fallback; for one tic after a save with a picture they hold the
   fallback; in a netgame prediction can leave them stale; before the first frame they are zero.
   (Corrected 2026-12-08; see 27_VR_LAYER §4.4.)
2. **Script still only samples at 35 Hz**, so any motion detail between tics is gone
   forever. A fast swing is 2-4 samples. Every gesture design in this survey must survive
   on that budget, and "trace the path between the last two samples" is the standard
   remedy — do not assume you can see the arc.

---

## 4. Haptics: real on Quest, **no direct ZScript call**

(Corrected 2026-12-08; see 27_VR_LAYER §8.)

- `VRMode::Vibrate(duration, channel, intensity)` — `src/common/rendering/hwrenderer/data/hw_vrmodes.h:94`.
  On Quest it drives the controllers: `hw_openxrdevice.cpp:755-758` →
  `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:392-395` →
  `QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:508-569`. A new pulse on a busy hand is
  dropped (`QuestZDoom:Projects/Android/jni/QzDoom/OpenXrInput.cpp:515-516`).
- `VR_HapticEvent(event, position, intensity, angle, yHeight)` — `hw_vrmodes.h:97`. An empty stub only on
  PC (`src/QzDoom/qzdoom_common.cpp:65-67`, a file the Quest build does not compile). On Quest it sends a
  named event to an external haptics service, if one is installed
  (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:379-390`).
- Intensity cvars `ext_haptic_level_*` — `src/playsim/p_actionfunctions.cpp:93-101`. `vr_enable_haptics`
  has no Quest reader (PC only, `src/rendering/gl/stereo3d/gl_openvr.cpp:532`).
- **Zero hits for haptic/rumble/vibrate anywhere in `wadsrc/static/zscript`.** There is no script binding.

A mod can still make the controllers vibrate on Quest by provoking one of four engine call sites, each a
HACK: `LineAttack` with `LAF_NOINTERACT` (and `LAF_ISOFFHAND` for the other hand), `SpawnPlayerMissile`,
`A_QuakeEx`, and setting `player.bonuscount`. Details, costs and side effects: 27_VR_LAYER §8.4.

---

## 5. VR cvars a mod can read

(Corrected 2026-12-08; see 24_CVARS §10 and 27_VR_LAYER §12.)

There are 59 `vr_` cvars. The full table, with defaults and who reads each one on Quest, is
`24_CVARS.md` §10; the behaviour that matters for mod design is `27_VR_LAYER.md` §12.

The eleven input cvars the VR input code shares are declared in `src/QzDoom/VrCommon.h:15-25` (PC) and,
on Quest, in the wrapper's own header, which is the one the Quest build includes
(`QuestZDoom:Projects/Android/jni/QzDoom/VrCommon.h:8-18`).

**A mod can read every one of them, but cannot set them from play or HUD script:** `CVar.SetInt` and its
siblings abort on a cvar without the mod flag unless called from menu code
(`src/common/scripting/interface/vmnatives.cpp:947-958`). A MENUDEF option row or a player-fired console
alias can change them (24_CVARS §6.3, §8).

`vr_two_handed_weapons` in particular is an engine-level toggle, not something a mod invents.

---

## 6. Standing rules for every report

- **Cite or say you couldn't.** `path:line` at the `qzd17.3` tag. "I could not find this"
  is an acceptable and useful answer; a confident guess is not.
- **Label every mechanic** EXISTS / BUILDABLE / HACK / WALL, and cost S / M / L.
- **A WALL must name the missing piece**, not just say it's impossible.
- **Do not cite REMA.** `E:\DOOMWork\UZDXREMA` is a different, heavily modified engine.
  Anything found only there is a WALL here.
