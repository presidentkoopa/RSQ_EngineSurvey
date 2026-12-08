# 26 — Physics and movement: how the playsim moves things, and what a mod can change

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; `wadsrc/static/zscript.txt:1` says
`version "4.14.2"`). Read-only. Every unprefixed `path:line` is repo-relative at that tag.
A path with the prefix `QuestZDoom:` is in the wrapper repo `github.com/emawind84/QuestZDoom` at its tag
`qzd17.3`. That repo holds the Quest's native OpenXR layer, and its engine submodule is pinned to this same
engine tag.

**The question:** on a stock QZD 17.3 install, how exactly does the playsim move an actor and a player each
tic, how does a VR player's movement differ from a flat player's, and what can a mod (ZScript, DECORATE,
ACS, MAPINFO, TERRAIN) change about any of it?

**How to read this.** Labels are the survey's usual ones: **EXISTS** (shipped, works as is), **BUILDABLE**
(works with mod code), **HACK** (works through a side door with a cost), **WALL** (needs an engine change;
the missing piece is named). Cost is **S / M / L** for Quest standalone.
**Nothing in this report was run. Every claim comes from reading the source at the tag.** Numbers marked
"by arithmetic" are worked out from the cited constants, not measured.

**What this report is not.** Four October reports design mechanics on top of this physics:
`09_MOVEMENT.md` (dash, slide, wall run), `02_VEHICLES.md` §3 and §4.7, `04_FLIGHT_6DOF.md` §2 and §3,
`05_GRAPPLE_ROPES.md` §2.3 and §3. This report does not repeat their designs. It is the one full pass over
the movement code that they did not make, and the last section ("Conflicts with other reports") lists where they
disagree with each other or with the source.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Write an actor's velocity and have it move the same tic | EXISTS (`Vel` is a plain writable field) | S | §8 |
| 2 | Write the **player's** horizontal velocity and keep it on the ground | BUILDABLE: needs `player.keepmomentum = true` each tic, or it is multiplied by 0.0001 | S | §3, §16 |
| 3 | `A_ChangeVelocity` / `A_Recoil` called by the player on itself | Does nothing unless the user turns `vr_recoil` on | — | §8, §16 |
| 4 | Change a player's walk speed at runtime | EXISTS through `ForwardMove1/2`, `SideMove1/2`, a `GetSpeedFactor` item or a `TweakSpeeds` override. Writing the pawn's `Speed` is overwritten every tic | S | §3, §4 |
| 5 | Per-actor gravity, zero gravity, per-sector gravity, per-level gravity | EXISTS | S | §9 |
| 6 | Replace the gravity and sinking step for one class | EXISTS (`FallAndSink` is virtual) | S | §9 |
| 7 | Per-actor friction multiplier, no friction at all, per-sector friction | EXISTS | S | §5 |
| 8 | Change the friction or stop-speed code itself | **WALL** (native, no virtual) | — | §5 |
| 9 | Go faster than 30 units per tic | EXISTS: the 30 cap only applies in water, when crouched below 0.75, or with `compat_wallrun`. The unconditional cap is 5000 | S (more collision tests per tic) | §6 |
| 10 | Fast actors without tunnelling through lines | EXISTS (substeps of `radius - 1`) | M at high speed | §6 |
| 11 | Slide along walls / stop dead at walls | EXISTS (`+SLIDESONWALLS` on or off) | S | §7 |
| 12 | Bouncing projectiles and props, with per-bounce script hook | EXISTS (`BounceType`, 15 flags, `SpecialBounceHit`) | S | §7 |
| 13 | Decide per pair of actors whether they collide | EXISTS (`CanCollideWith`, `ThruBits`, species flags) | S | §12 |
| 14 | Be told when two actors collide | EXISTS (`CollidedWith`), not for every contact | S | §12 |
| 15 | Decide per line whether an actor may cross | EXISTS (`+CROSSLINECHECK` and `CanCrossLine`) | S | §12 |
| 16 | A collision shape other than an upright box (sphere, rotated box, mesh) | **WALL** | — | §11 |
| 17 | Change `radius` and `height` at runtime | EXISTS (`A_SetSize`) | S | §13 |
| 18 | Collision that follows `Scale` | **WALL** (scale is render only); set the size yourself | — | §13 |
| 19 | Very large radius | EXISTS: there is no `MAXRADIUS` at this tag; cost grows with blocks covered | M | §11 |
| 20 | Move an actor with collision (`TryMove`), test only (`CheckMove`, `CheckPosition`), or without collision (`SetOrigin`, `SetXYZ`) | EXISTS | S | §13 |
| 21 | Teleport with telefrag | EXISTS (`TeleportMove`, `Teleport`) | S | §13 |
| 22 | Stand and ride on another actor | EXISTS for standing (`+ACTLIKEBRIDGE`, `+CANPASS`). The rider is **not carried** sideways | S | §10 |
| 23 | Ride a lift, a conveyor, wind, a current | EXISTS for lifts, and for every actor except a grounded player on default settings. That player rides a conveyor at about 3/32 of its speed and is not moved by wind, currents or point pushers on the ground, because of the momentum kill (§8, §14.3). BUILDABLE for it with `keepmomentum` or a floor friction other than `ORIG_FRICTION` | S | §10, §14 |
| 24 | Ride a moving polyobject | **WALL** (polyobjects only push) | — | §14 |
| 25 | Override damage knockback | EXISTS (`ApplyKickback` is a ZScript virtual) | S | §14 |
| 26 | Smooth rendering of a script-moved actor at 72 to 90 Hz | EXISTS for position. Angles only with `+INTERPOLATEANGLES` | S | §15 |
| 27 | Replace the whole player movement loop | EXISTS (all of it is ZScript virtuals), needs your own player class | M | §3 |
| 28 | Read or switch off the room-scale (head) movement of the pawn | **WALL** to read or scale it. Switching it off is a **HACK**: point `player.camera` at a non-player actor, which also stops hand aim and head crouch (W8) | — | §16 |
| 29 | Room-scale movement, head-height crouch or VR teleport that stay in sync in a netgame | **WALL** (see `22_NETPLAY_SYNC.md` §7) | — | §17 |

---

## 1. Ten facts that shape everything

1. **Units.** Positions are map units, velocities are map units per tic, and there are 35 tics per second.
   Gravity at defaults is exactly 1 unit per tic squared: `sv_gravity` is 800 (`src/playsim/p_mobj.cpp:156`),
   the level copies it (`src/g_level.cpp:1810`), and the per-tic value is
   `Level.gravity * Sector.gravity * Gravity * 0.00125` (`src/playsim/actorinlines.h:86-90`).
2. **One tic runs in a fixed order:** interpolation reset for every actor, then every player's
   `PlayerThink`, then `WorldTick`, then every thinker's `Tick` (`src/p_tick.cpp:152-173`). Player input
   becomes velocity in `PlayerThink`. Velocity becomes position later, in the pawn's own `Tick`.
3. **Horizontal and vertical movement are separate functions.** `P_XYMovement` moves X and Y in substeps
   with full collision and then applies friction (`p_mobj.cpp:2051-2556`). `P_ZMovement` adds `Vel.Z`,
   applies gravity, and clips to floor and ceiling (`p_mobj.cpp:2586-2837`). Both are native. Neither is
   virtual. The one virtual inside them is `FallAndSink` (`p_mobj.cpp:2604`).
4. **The collision shape is an upright axis-aligned box.** Two actors overlap in the plane when both
   `|dx|` and `|dy|` are below the sum of their radii (`src/playsim/p_map.cpp:1418-1420`), and vertically
   when their `[Z, Z + Height]` spans overlap (`p_map.cpp:1501`; that test is only reached for a mover with
   `+CANPASS`, which players and monsters have, §10.3). Nothing rotates it. `README.md:42` and
   `00_CAPABILITIES.md` §3.2 say "square, not cylinder"; the code agrees.
5. **On this engine the default player has no momentum on the ground.** `MovePlayer` multiplies `vel.XY`
   by 0.0001 every tic the player is on the ground on normal-friction floor, and makes up for it with
   `Speed = Default.Speed * 8` (`wadsrc/static/zscript/actors/player/player.zs:1374-1379`). The test is
   the cvar `vr_momentum` (default false, `src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:120`),
   **not** `PlayInVR`, so a flat-screen player on this engine gets the same treatment.
6. **The 30 units per tic cap is conditional.** `MAXMOVE` is 30 (`src/playsim/p_local.h:61`) but the clamp
   only runs under three conditions (`p_mobj.cpp:2096-2106`). The unconditional clamp is 5000 on the full
   3D velocity (`p_mobj.cpp:2107-2111`). Details in §6.
7. **In VR the renderer also moves the pawn.** Once per rendered frame the OpenXR device code turns the
   head's physical displacement into a velocity, runs `P_XYMovement` on the pawn, and restores the real
   velocity (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:665-687`). That is a full collision
   move outside the tic, on one machine only. No cvar gates it. See §16.
8. **Friction is skipped in the air.** Above `floorz + 2`, not standing on an actor, not flying and not in
   water, `P_XYMovement` returns before ground friction (`p_mobj.cpp:2447-2465`). The only air drag is
   `Level.airfriction`, which is 1 (none) at the default air control, and it is applied to players only
   (`p_mobj.cpp:2452-2463`, `g_level.cpp:1927-1938`).
9. **Position interpolation is free, angle interpolation is not.** Every actor's `Prev` is reset to its
   position at the top of every tic (`p_tick.cpp:152-162`, `actorinlines.h:29-35`) and the renderer draws
   `Prev + frac * (Pos - Prev)` (`src/playsim/actor.h:1488-1492`). Angles are only interpolated when the
   actor has `+INTERPOLATEANGLES` (`src/rendering/hwrenderer/scene/hw_sprites.cpp:917-920`).
10. **A mod can replace all player movement, but none of the collision code.** Every step of
    `PlayerThink` is a ZScript virtual on `PlayerPawn` (§3). `P_CheckPosition`, `P_TryMove`, `PIT_CheckThing`,
    `PIT_CheckLine` and `P_SlideMove` are native; a mod steers them only through flags, properties and the
    seven virtuals in §12.

---

## 2. The per-tic order for one actor (`AActor::Tick`)

Thinkers run after all players have thought and after `WorldTick` (`p_tick.cpp:166-173`).
`AActor::Tick` is `p_mobj.cpp:3910-4537`. Steps in order:

| # | Step | Lines (`p_mobj.cpp`) | Script hook |
|---|---|---|---|
| 1 | Morphed monster: call `CheckUnmorph`; stop if it unmorphed | 3931-3946 | `CheckUnmorph` virtual |
| 2 | `freezetics > 0`: count down and return. Nothing else runs | 3948-3952 | field `freezetics` (`wadsrc/static/zscript/actors/actor.zs:265`) |
| 3 | No state: destroy | 3957-3962 | — |
| 4 | `+NOINTERACTION` short path: if time is frozen return; else add `Vel` to the position with no collision, force `NOBLOCKMAP`, relink, then go to step 21 | 3964-3998 | flag only |
| 5 | Run `Inventory.DoEffect` on every carried item, in inventory order (skipped while predicting) | 4003-4018 | `DoEffect` virtual (`wadsrc/static/zscript/actors/inventory/inventory.zs:982`) |
| 6 | Time freeze (`isFrozen()`): return | 4025-4039 | — |
| 7 | Rocket and grenade smoke trails | 4041-4073 | — |
| 8 | `VFRICTION` (internal): `Vel.Z *= 0.906` until below 0.25 | 4080-4094 | — |
| 9 | Visibility pulse and stealth fade | 4097-4140 | — |
| 10 | Bot bookkeeping | 4142-4146 | — |
| 11 | Sum the carrying scroll of every touched sector into `cumm` (players always, others only when flagged by a scroller) | 4149-4285 | map scrollers, §14 |
| 12 | Steep slope: a solid, gravity-bound actor resting on a floor steeper than `MaxSlopeSteepness` gets the floor normal's XY added to `Vel` | 4288-4324 | property `MaxSlopeSteepness` |
| 13 | A missile with zero XY velocity and non-zero damage gets a tiny XY velocity so it can hit | 4331-4334 | — |
| 14 | Clear `BlockingMobj`, `MovementBlockingLine`, `Blocking3DFloor`, `BlockingFloor`, `BlockingCeiling` | 4337-4343 | fields readable afterwards |
| 15 | **`P_XYMovement(this, cumm)`** | 4344 | §4 to §7 |
| 16 | Sector actions for floors or ceilings hit sideways | 4350-4353 | `SecActHitFloor` etc. |
| 17 | At rest: clear `BLASTED`; arm a `+TOUCHY` mine | 4354-4365 | — |
| 18 | **Vertical.** Only if `Vel.Z != 0`, an actor blocked the XY move (`BlockingMobj`), or `Z != floorz`. With `+CANPASS` or `+SPECIAL` (and no `compat_nopassover`): test for an actor underneath (`P_CheckOnmobj`); if none, `P_ZMovement`; if one, land on it (step up onto it when within `MaxStepHeight`, bump specials, bounce or set `ONMOBJ` and zero `Vel.Z`). Otherwise plain `P_ZMovement` | 4366-4440 | `FallAndSink`, `CollidedWith` |
| 19 | Else, if on the floor: `Crash()` | 4441-4446 | — |
| 20 | `CheckPortalTransition`, `UpdateWaterLevel`; return here while predicting; poison | 4448-4468 | `PlayDiveOrSurfaceSounds` virtual (`actor.zs:1480`) |
| 21 | `CheckNoDelay`, `UpdateRenderSectorList` | 4477-4480 | — |
| 22 | Kill-monsters sector, damaging sectors, 3D floors and TERRAIN flats | 4482-4496 | — |
| 23 | **State advance:** `--tics`, and `SetState(next)` at zero, which runs the action function | 4498-4508 | state actions |
| 24 | Nightmare respawn countdown | 4510-4536 | — |

**What this order means for a mod.**

- A state action (step 23) runs **after** this tic's movement. Velocity it writes moves the actor next tic.
- `DoEffect` (step 5) runs **before** this tic's movement, on the owner's own tick. Velocity written to the
  owner there moves it this tic.
- `WorldTick` runs before every actor's step 15 (`p_tick.cpp:171-173`), so velocity written there moves
  every actor this tic.
- `Tick` is itself a virtual on the `Thinker` base (`doombase.zs:189`). An actor class that overrides `Tick` and calls
  `Super.Tick()` can run code before or after the whole table. `PlayerPawn` does exactly that to set its
  height (`player.zs:148-178`).
- Step 18's condition means an actor resting on the floor with `Vel.Z == 0` does not run `P_ZMovement` at
  all that tic. Gravity only starts once it is off the floor or has vertical velocity.

---

## 3. The per-tic order for the player

Native `P_PlayerThink` (`src/playsim/p_user.cpp:1282-1363`) does little: haptic events for health
(`p_user.cpp:1293-1304`), applies pending scaled angle changes (`p_user.cpp:1306-1315`), records the last
safe position (`p_user.cpp:1322-1327`), clears the one-tic view interpolation flags (`p_user.cpp:1348-1352`),
then calls the ZScript virtual `PlayerPawn.PlayerThink` (`p_user.cpp:1356-1360`).

`PlayerThink` is `player.zs:1734-1815`. **Every step below marked "virtual" can be overridden in a subclass
of `PlayerPawn`.** The list was built with
`grep -n -E 'virtual|native void Check' wadsrc/static/zscript/actors/player/player.zs`.

| # | Step | Call at | Defined at | Virtual? |
|---|---|---|---|---|
| 1 | `CheckFOV()` | `player.zs:1745` | `player.zs:1031` | virtual |
| 2 | `CheckCheats()` | `player.zs:1751` | `player.zs:1078` | virtual |
| 3 | Melee auto-forward: after `bJustAttacked`, force `cmd.forwardmove = 0xc800/2`. **Skipped in VR** unless `vanilla_melee_attack` | `player.zs:1753-1759` | inline | no |
| 4 | `CheckFrozen()`: zero the move fields when frozen | `player.zs:1761` | `player.zs:1103` | virtual |
| 5 | `CheckCrouch(totallyfrozen)` | `player.zs:1764` | `player.zs:1194` | virtual |
| 6 | `CheckMusicChange()` | `player.zs:1765` | `player.zs:2858` | native |
| 7 | Dead: `DeathThink()` and return | `player.zs:1767-1771` | `player.zs:731` | virtual |
| 8 | Jump timer: `jumpTics--`, reset to 0 on the ground once below -18 | `player.zs:1772-1779` | inline | no |
| 9 | `MorphPlayerThink()` when morphed | `player.zs:1780-1783` | `player.zs:262` | virtual |
| 10 | `CheckPitch()` | `player.zs:1785` | `player.zs:1460` | virtual |
| 11 | `HandleMovement()`: turn-180 request, `reactiontime--`, then if no menu is open `MovePlayer()`, and if `reactiontime == 0` also `CheckJump()` and `CheckMoveUpDown()` | `player.zs:1786` | `player.zs:1612-1635` | virtual |
| 11a | `MovePlayer()` | `player.zs:1628` | `player.zs:1340-1452` | virtual |
| 11b | `CheckJump()` | `player.zs:1631` | `player.zs:1514-1557` | virtual |
| 11c | `CheckMoveUpDown()` | `player.zs:1632` | `player.zs:1565-1603` | virtual |
| 12 | `CalcHeight()`: bob and `viewz` | `player.zs:1787` | `player.zs:604` | virtual |
| 13 | `MakeFootsteps()` if `bMakeFootsteps` | `player.zs:1788` | `player.zs:1858` | virtual |
| 14 | Not predicting: `CheckEnvironment()`, `CheckUse()`, `CheckUndoMorph()`, `TickPSprites()`, damage and bonus counters, hazard, `CheckPoison()`, `CheckDegeneration()`, `CheckAirSupply()` | `player.zs:1790-1814` | `player.zs:2859`, `player.zs:2860`, `player.zs:1643`, `player.zs:551`, `player.zs:1666`, `player.zs:1686`, `player.zs:1711` | first two native, rest virtual |

Helpers that `MovePlayer` calls: `TweakSpeeds` (virtual, `player.zs:1287`), `ApplyAirControl` (virtual,
`player.zs:1328`), `ForwardThrust` and `Bob` (not virtual, `player.zs:1247`, `player.zs:1272`), `CanCrouch`
(virtual, `player.zs:1137`), `CrouchMove` (virtual, `player.zs:1148`).

After `PlayerThink`, the pawn's own `Tick` runs with the other thinkers. `PlayerPawn.Tick` first sets
`Height = FullHeight * player.crouchfactor` (`player.zs:150-153`) and then calls `Super.Tick()`
(`player.zs:177`), which is the table in §2.

### 3.1 `MovePlayer`, line by line

1. `player.resetDoomYaw = false` (`player.zs:1344`).
2. Turning. A pending 180-degree turn: in VR it is done at once (`Angle += 180`, `resetDoomYaw = true`,
   `player.zs:1349-1354`); flat, it is spread over `TURN180_TICKS` tics with `A_SetAngle(..., SPF_INTERPOLATE)`
   (`player.zs:1355-1359`). Otherwise `Angle += cmd.yaw * (360/65536)` (`player.zs:1363`).
3. `if (reactiontime) return;` (`player.zs:1367`). A frozen or just-teleported player only turns.
4. `player.onground = (pos.z <= floorz + 2) || bOnMobj || bMBFBouncer || (cheats & CF_NOCLIP2)`
   (`player.zs:1369`).
5. `[friction, movefactor] = GetFriction()` (`player.zs:1372`); see §5.
6. **The momentum kill.** If `!vr_momentum && !player.keepmomentum && player.onground &&
   friction == ORIG_FRICTION`: `vel.XY *= 0.0001` and `Speed = Default.Speed * 8`. Otherwise
   `Speed = Default.Speed` (`player.zs:1374-1383`). **`Speed` is assigned on both branches, every tic.**
7. If both `|vel.x|` and `|vel.y|` are below `vr_momentum_threshold` (default 1,
   `hw_vrmodes.cpp:121`), `player.keepmomentum = false` (`player.zs:1385-1388`).
8. If the ticcmd has any forward or side move (`player.zs:1397`):
   - `bobfactor` is the move factor on low-friction floors, else `ORIG_FRICTION_FACTOR`
     (`player.zs:1403`).
   - In the air, not `bNoGravity`, not in water: `ApplyAirControl(movefactor, bobfactor)`, which multiplies
     both by `level.aircontrol` (`player.zs:1404-1409`, `player.zs:1328-1332`).
   - `[fm, sm] = TweakSpeeds(cmd.forwardmove, cmd.sidemove)`, then `fm *= Speed / 256`, `sm *= Speed / 256`
     (`player.zs:1411-1415`).
   - Crouch: when `crouchfactor != 1`, multiply `fm`, `sm` and `bobfactor` by `clamp(crouchfactor, 0.5, 1)`
     (`player.zs:1418-1424`).
   - `forwardmove = fm * movefactor * (35 / TICRATE)`, same for side (`player.zs:1426-1427`).
   - `Bob(...)` adds to `player.Vel` (the bob velocity, a separate 2D vector), then
     `ForwardThrust(forwardmove, Angle)` and `Thrust(sidemove, Angle - 90)` add to the pawn's `Vel`
     (`player.zs:1429-1439`).
   - `ForwardThrust`: in water or with `bNoGravity`, with non-zero pitch and without the classic-flight user
     setting, the push is split: `Vel.Z -= move * sin(Pitch)` and the horizontal part is scaled by
     `cos(Pitch)` (`player.zs:1247-1257`).

### 3.2 `TweakSpeeds` and the acceleration formula

`TweakSpeeds` (`player.zs:1287-1326`):

1. Health at or below `RunHealth`: clamp to walking speed (`player.zs:1290-1294`).
2. `forward *= ForwardMove1` if `|forward| < 0x3200`, else `ForwardMove2`; `side *= SideMove1` if
   `|side| < 0x2800`, else `SideMove2` (`player.zs:1297-1313`). These four are plain `double` fields on
   `PlayerPawn` (`player.zs:39-40`), set by the properties `Player.ForwardMove` and `Player.SideMove`
   (`src/scripting/thingdef_properties.cpp:1654-1677`; defaults `1,1` at `player.zs:125-126`).
3. Unless morphed, multiply by every carried item's `GetSpeedFactor()` (`player.zs:1315-1324`; the virtual
   is `inventory.zs:1182`, `PowerSpeed` overrides it at
   `wadsrc/static/zscript/actors/inventory/powerups.zs:1179`).

So the per-tic push is

```
accel = cmd.forwardmove * ForwardMove(1 or 2) * speedfactors * (Speed / 256) * crouch * movefactor
```

with `movefactor = ORIG_FRICTION_FACTOR = 2048/65536 = 0.03125` on a normal floor (`src/doomdef.h:275`).

### 3.3 Where the ticcmd values come from

`G_BuildTiccmd` (`src/g_game.cpp:677-920`):

- The move tables are `forwardmove[2]`, `sidemove[2]` (`g_game.cpp:217`), filled by the `turbo` callback
  (`g_game.cpp:265-295`), which the GAMEINFO parser calls once (`src/gamedata/gi.cpp:477`). The base values
  are `normforwardmove = 0x19, 0x32` and `normsidemove = 0x18, 0x28`
  (`wadsrc/static/mapinfo/doomcommon.txt:80-81`).
- **QuestZDoom rescales them.** When `vr_move_speed > 0` the multiplier is
  `vr_move_speed / normforwardmove[0]`, and the run entries are also multiplied by `vr_run_multiplier`
  (`g_game.cpp:279-293`). `vr_move_speed` defaults to 19 and `vr_run_multiplier` to 1.0
  (`hw_vrmodes.cpp:153-160`). By arithmetic: walk 19, run 38 (stock GZDoom has 25 and 50). When
  `vr_move_speed` is 0 the multiplier is `vr_walk_multiplier` instead (`g_game.cpp:285-288`).
- In VR the forward, back and strafe **keys** are ignored (`g_game.cpp:755-764`), and so are the turn and
  look keys (`g_game.cpp:722-739`). Joystick axes still count (`g_game.cpp:825-827`).
- With `USE_OPENXR` (the Quest build defines it, `mobile/Android_src.mk:15`), the VR stick is added:
  `forward += joyforward * forwardmove[speed]`, `side += joyside * sidemove[speed]`
  (`g_game.cpp:834-843`). The stick values come from the wrapper (§16.2).
- `vr_teleport` on: `side = forward = 0` (`g_game.cpp:844-847`).
- Clamp to `±MAXPLMOVE`, which is `forwardmove[1]` (`g_game.cpp:208`, `g_game.cpp:863-870`), then to ±127,
  then shifted left by 8 (`g_game.cpp:873-874`, `g_game.cpp:918-919`).
- Fly up and down: keys add `flyspeed` 256 or 768 (`g_game.cpp:219`, `g_game.cpp:741-744`), the joystick up
  axis adds up to 2048 (`g_game.cpp:827`), and the result goes to `cmd.upmove` (`g_game.cpp:876`).

**Stock speeds, by arithmetic from the lines above (confirm on device).** Full stick, run, on a normal
floor: `cmd.forwardmove = 38 * 256`. With the momentum kill (`Speed = 8`): the pawn moves
`38 * 8 * 0.03125 = 9.5` units per tic, about 9.8 m/s at 34 units per metre (`hw_vrmodes.cpp:94`). Walk is
4.75. With `vr_momentum` on (`Speed = 1`): the push is 1.1875 per tic and velocity settles at
`1.1875 / (1 - 0.90625) = 12.67` units per tic, reached over about a second. So the no-momentum default is
slower at top speed than the momentum mode, and it starts and stops in one tic.
The casts lose nothing on the forward entries: `normforwardmove` is a `double` (`src/gamedata/gi.h:214`),
`19 / 25.` is 0.76, and `25 * 0.76` and `50 * 0.76` come out at exactly 19.0 and 38.0 before the `(int)`
at `g_game.cpp:290-291`. The side entries truncate 18.24 and 30.4 to 18 and 30 (`g_game.cpp:292-293`), so
full-stick strafe is 4.5 (walk) and 7.5 (run) units per tic with the kill. The stick filter returns exactly
1.0 at full deflection, and `joyint` rounds away from zero (`g_game.cpp:627-637`), so full stick yields the
full 19 or 38. Run is the `+speed` button; `cl_run` defaults to false (`g_game.cpp:224`).

### 3.4 Other player steps

- **`CheckJump`** (`player.zs:1514-1557`). With `BT_JUMP` held: if `crouchfactor < 0.75`, stand up instead
  (`player.zs:1520-1524`). Else in water at level 2 or more, `Vel.Z = 4 * Speed` (`player.zs:1525-1528`).
  Else with `bNoGravity`, `Vel.Z = 3` (`player.zs:1529-1532`). Else, if `level.IsJumpingAllowed()` and
  `player.onground` and `player.jumpTics == 0`: `Vel.Z += JumpZ * 35 / TICRATE`, times the best
  `PowerHighJump.Strength` carried; `bOnMobj = false`; `jumpTics = -1` (`player.zs:1533-1555`). There is no
  double-jump branch: the only jump needs `onground`. A double jump is mod code (`09_MOVEMENT.md` §4.6).
- **Jump delay.** Landing with `Vel.Z` below `LandingSpeed` (default -8, `actor.zs:475`), or landing while
  `jumpTics < 0`, sets `jumpTics = 7` (`p_mobj.cpp:2756-2761`). `PlayerThink` counts it down
  (`player.zs:1772-1779`). `jumpTics` is a writable field (`player.zs:3106`).
- **`IsJumpingAllowed`** is `dmflags` first, then the level flag (`src/g_levellocals.h:722-729`;
  ZScript `wadsrc/static/zscript/doombase.zs:499`).
- **`CheckMoveUpDown`** (`player.zs:1565-1603`). `cmd.upmove == -32768` is "land": clears `bNoGravity` when
  not swimming (`player.zs:1570-1575`). Any other non-zero value is clamped to ±0x300, and if swimming
  (`waterlevel >= 2`), `bFly`, or noclip2: `Vel.Z = Speed * cmd.upmove / 128`, and outside water this also
  sets `bFly` and `bNoGravity` (`player.zs:1580-1593`). Otherwise an upward press uses a carried `ArtiFly`
  (`player.zs:1594-1601`).
- **`CheckCrouch`** (`player.zs:1194-1237`). Jump cancels crouch (`player.zs:1199-1202`). If crouching is
  allowed: `player.crouching == 10` is the head-height mode and only calls `CrouchMove(0)`
  (`player.zs:1209-1212`); otherwise the button moves `crouchfactor` by `CROUCHSPEED = 1/12` per tic
  (`player.zs:15`, `player.zs:1154-1161`) between 0.5 and 1 (`player.zs:1179`), and standing up needs
  headroom (`player.zs:1221`). `CrouchMove` tests the new height with `TryMove` at the current spot and
  refuses to grow if it does not fit (`player.zs:1164-1174`). `crouchoffset` is
  `-ViewHeight * (1 - crouchfactor)` (`player.zs:1236`).
- **`CheckPitch`** (`player.zs:1460-1506`): `Pitch` from `cmd.pitch`, clamped to `MinPitch..MaxPitch`
  (`player.zs:1484`). In VR the headset's pitch change is fed in as view pitch each frame
  (`hw_openxrdevice.cpp:719-733`). Limits and why script cannot aim the VR view: `04_FLIGHT_6DOF.md` §2.6
  and §5.1.
- **`CalcHeight`** (`player.zs:604-720`): `player.bob` from `player.Vel`, then
  `player.viewz = pos.Z + player.viewheight + bob`, clamped 4 units inside floor and ceiling
  (`player.zs:707-720`).

### 3.5 Minimal example: a player class with its own ground rule

```
class RSPawn : DoomPlayer
{
    int rsDashTics;      // set by the mod's dash code

    // Keep momentum for RS dashes without the user touching vr_momentum.
    override void MovePlayer()
    {
        if (rsDashTics > 0) { rsDashTics--; player.keepmomentum = true; }   // read at player.zs:1374
        Super.MovePlayer();
    }

    // Per-player air control with no level-wide side effect.
    override void ApplyAirControl(out double movefactor, out double bobfactor)
    {
        movefactor *= 0.25;
        bobfactor  *= 0.25;
    }
}
```

**Gotchas.**

- **Writing `player.mo.Speed` does not last.** Step 6 of §3.1 assigns it every tic. Use `ForwardMove1/2`
  and `SideMove1/2`, a `GetSpeedFactor` item, or `TweakSpeeds`.
- **`Speed` is 8 on the ground and 1 in the air**, and two other formulas read it. By code reading (confirm
  on device): a default-settings player standing on the bottom of deep water who presses jump gets
  `Vel.Z = 4 * 8 = 32` rather than 4, because the kill branch ran that tic (`player.zs:1374-1379`,
  `player.zs:1525-1528`); the same factor reaches `Vel.Z = Speed * cmd.upmove / 128` when swimming from the
  bottom (`player.zs:1583`).
- **`player.keepmomentum` makes stick acceleration eight times weaker, not top speed.** It selects
  `Speed = Default.Speed` (`player.zs:1380-1383`), and normal friction then lets velocity build up (§3.3).
- `HandleMovement` skips `MovePlayer` while a menu is open (`player.zs:1626`), so the kill does not run
  then; the pawn's `Tick` still does.
- Replacing the player class collides with any other mod that does the same. `09_MOVEMENT.md` §3.1 ranks
  the alternatives (`DoEffect` on a carried item, `WorldTick`).

---

## 4. Horizontal movement surface

How the lists in §4 to §14 were produced: flags from
`grep -n 'DEFINE_FLAG\|DEFINE_DEPRECATED_FLAG\|DEFINE_PROTECTED' src/scripting/thingdef_data.cpp`;
fields and functions from `grep -n native wadsrc/static/zscript/actors/actor.zs`; properties from the
`property` lines at `actor.zs:304-384` and `player.zs:64-84`; virtuals from
`grep -n virtual wadsrc/static/zscript/actors/actor.zs`.

### 4.1 Fields and properties

| Name | Kind | Where | Notes |
|---|---|---|---|
| `Vel` | `vector3`, writable | `actor.zs:112` | units per tic |
| `Pos` | `vector3`, read-only | `actor.zs:98` | write through the functions in §13 |
| `Prev` | `vector3`, writable | `actor.zs:99` | the interpolation start point, §15 |
| `Speed` | `double`, writable; property | `actor.zs:113`, `actor.zs:326` | for missiles and monsters. For a player pawn see §3.5 |
| `Angle`, `Pitch`, `Roll` | `double`, writable | `actor.zs:109-111` | |
| `Friction` | `double`, writable; property | `actor.zs:198`, `thingdef_properties.cpp:1029-1035` | multiplier, default 1 (`actor.zs:433`); negative is a load error |
| `Mass` | `int`, writable; property | `actor.zs:165`, `actor.zs:332` | default 100 (`actor.zs:416`) |
| `Radius` | read-only field; property | `actor.zs:131`, `actor.zs:328` | default 20 (`actor.zs:413`); change with `A_SetSize` |
| `Height` | writable field; property | `actor.zs:130`, `actor.zs:330` | default 16 (`actor.zs:415`) |
| `MaxStepHeight`, `MaxDropoffHeight`, `MaxSlopeSteepness` | writable; properties | `actor.zs:233-235`, `actor.zs:354-356` | defaults 24, 24, `STEEPSLOPE` (`actor.zs:422-424`; `STEEPSLOPE` is 46342/65536, `p_local.h:59`) |
| `PushFactor` | writable; property | `actor.zs:200`, `actor.zs:348` | default 0.25 (`actor.zs:436`) |
| `BounceFactor`, `WallBounceFactor`, `BounceCount` | writable; properties | `actor.zs:195-197`, `thingdef_properties.cpp:906`, `thingdef_properties.cpp:915`, `actor.zs:349` | defaults 0.7, 0.75, -1 (`actor.zs:425-427`) |
| `BounceType` | property only | `thingdef_properties.cpp:885-899` | nine names, §7.3 |
| `floorz`, `ceilingz`, `dropoffz`, `floorsector`, `ceilingsector`, `floorpic`, `ceilingpic`, `floorterrain`, `CurSector` | writable fields | `actor.zs:121-129` | cached by the last successful move; overwritten by the next one |
| `BlockingMobj`, `BlockingLine`, `MovementBlockingLine`, `Blocking3DFloor`, `BlockingCeiling`, `BlockingFloor` | fields | `actor.zs:205-210` | results of the last move, §11.4 |
| `lastpush`, `lastbump` | fields | `actor.zs:201`, `actor.zs:203` | push and bump throttles |
| `ReactionTime` | field | `actor.zs:155` | freezes player movement while non-zero (`player.zs:1367`) |
| `freezetics` | field | `actor.zs:265` | skips the whole tick (§2 step 2) |
| `LandingSpeed` | field and property | `actor.zs:267`, `actor.zs:384` | default -8 (`actor.zs:475`) |
| `PlayerPawn.ForwardMove1/2`, `SideMove1/2` | writable fields | `player.zs:39-40` | §3.2 |
| `Player.JumpZ` | property | `player.zs:68` | default 8 (`player.zs:120`) |
| `PlayerInfo.onground`, `jumpTics`, `keepmomentum`, `crouchfactor`, `crouchoffset`, `crouching`, `vel`, `viewz`, `viewheight`, `cmd` | writable fields | `player.zs:3107`, `player.zs:3106`, `player.zs:3108`, `player.zs:3126`, `player.zs:3127`, `player.zs:3116`, `player.zs:3057`, `player.zs:3053`, `player.zs:3054`, `player.zs:3134` | `vel` is the 2D bob velocity, not the pawn's |
| `PlayerInfo.PlayInVR` | read-only | `player.zs:3136` | written by the renderer (`hw_vrmodes.cpp:437`) |

### 4.2 Functions that write velocity

| Function | Where | What it does, and when it takes effect |
|---|---|---|
| direct write to `Vel` | `actor.zs:112` | Used by the next `P_XYMovement` / `P_ZMovement` of that actor: this tic from `WorldTick`, `DoEffect` or `PlayerThink`; next tic from the actor's own state action (§2) |
| `Thrust(speed, angle)` | `actor.zs:860`; `src/scripting/vmthunks_actors.cpp:480-497`; `actor.h:1607-1613` | **Adds** to `Vel.XY`. Omitted arguments mean own `Speed` and own `Angle`. Adds the native `ThrustAngleOffset` to the angle (§16.5) |
| `VelFromAngle(speed, angle)` | `actor.zs:856`; `actor.h:1579-1595` | **Sets** `Vel.X` and `Vel.Y`; `Vel.Z` untouched |
| `Vel3DFromAngle(speed, angle, pitch)` | `actor.zs:857`; `vmthunks_actors.cpp:469-477`; `actor.h:1620-1626` | **Sets** all three; `Vel.Z = speed * -sin(pitch)` |
| `A_ChangeVelocity(x, y, z, flags, ptr)` | `wadsrc/static/zscript/actors/actions.zs:63-138` | Adds, or replaces with `CVF_REPLACE`; `CVF_RELATIVE` rotates x and y by the target's angle (`actions.zs:118-132`; flags at `wadsrc/static/zscript/constants.zs:191-193`). **Gated for the player, §8** |
| `A_ScaleVelocity(scale, ptr)` | `actions.zs:35-55` | `Vel *= scale`. No VR gate |
| `A_Stop()` | `actions.zs:20-25` | `Vel = 0`; for a player also idles the sprite and zeroes the bob velocity (`actions.zs:4-12`) |
| `A_Recoil(xyvel)` | `actor.zs:1256`; `src/playsim/p_actionfunctions.cpp:1285-1310` | Pushes backwards. **Gated for the player, §8** |
| `A_SetSpeed`, `A_SetFloatSpeed` | `actor.zs:1019`, `actor.zs:1024` | Write the fields |
| `A_SetGravity`, `A_Gravity`, `A_LowGravity`, `A_NoGravity` | `actor.zs:971`, `actor.zs:969`, `actor.zs:970`, `actor.zs:968` | §9 |
| `A_SetMass` | `actor.zs:959` | |
| line special `ThrustThing` / `ThrustThingZ` through `Level.ExecuteSpecial` | `src/playsim/p_lnspec.cpp:1220-1256`, `p_lnspec.cpp:1258`; `doombase.zs:489` | `ThrustThing` sets `keepmomentum` on a player itself and, unless its third argument is set, clamps each axis to ±30 (`p_lnspec.cpp:1222-1231`) |

---

## 5. Friction in full

All of this is in `P_XYMovement` after the move loop (`p_mobj.cpp:2433-2555`) and in `P_GetFriction`
(`p_map.cpp:673-782`).

**Order of the checks after the move.**

1. `CF_NOVELOCITY` cheat: zero XY and return (`p_mobj.cpp:2435-2440`).
2. `+MISSILE`, `+SKULLFLY` or `+NOFRICTION`: return, no friction at all (`p_mobj.cpp:2442-2445`).
3. **Airborne** (`Z > floorz + 2`, not `ONMOBJ`, not noclip2, not flying, `waterlevel == 0`): players get
   `Vel.XY *= Level.airfriction` when that is not 1; then return (`p_mobj.cpp:2447-2465`). Monsters and
   props get no air drag at all.
4. Corpses, MBF bouncers hanging off a ledge and `FALLING` actors with some speed keep sliding off the
   step: return (`p_mobj.cpp:2470-2492`).
5. **Stop speed.** If both `|Vel.X|` and `|Vel.Y|` are below `STOPSPEED = 0x1000/65536 = 0.0625`
   (`p_mobj.cpp:2048`) and, for a player, no move input is held: zero XY (`p_mobj.cpp:2497-2515`).
6. Otherwise `Vel.XY *= P_GetFriction(mo)` (`p_mobj.cpp:2531-2534`), the player's bob velocity is always
   multiplied by `ORIG_FRICTION` (`p_mobj.cpp:2540-2544`), and components below `MinVel` are zeroed
   (`p_mobj.cpp:2547-2553`).

**`P_GetFriction`** returns a friction (multiplied into velocity) and a move factor (multiplied into the
player's push):

| Case | Friction | Move factor | Lines (`p_map.cpp`) |
|---|---|---|---|
| noclip2 | `ORIG_FRICTION` | `ORIG_FRICTION_FACTOR` | 683-686 |
| `+FLY` and `+NOGRAVITY` | `FRICTION_FLY` | unchanged | 687-690 |
| Deep water: (`waterlevel > 1` and not `+NOGRAVITY`), or (`waterlevel == 1` and more than 6 above the floor) | the sector's, or a swimmable 3D floor's if lower | **halved** | 691-715 |
| On the ground, `var_friction` on, not `+NOCLIP`, not `+NOGRAVITY` | lowest friction among touched sectors and 3D floors the actor stands on or in | that sector's | 716-770 |
| then, if actor `Friction != 1` | `clamp(friction * Friction, 0, 1)` | recomputed from the result | 772-776 |

**Constants** (`doomdef.h:273-277`): `ORIG_FRICTION = 0xE800/65536 = 0.90625`,
`ORIG_FRICTION_FACTOR = 2048/65536 = 0.03125`, `FRICTION_LOW = 0xf900/65536 = 0.97266`,
`FRICTION_FLY = 0xeb00/65536 = 0.91797`, `MORE_FRICTION_VELOCITY = 15000/65536`. They are mirrored for
script as `ORIG_FRICTION` and `ORIG_FRICTION_FACTOR` (`09_MOVEMENT.md` §3.3 cites the ZScript lines).

**Sector friction.** A sector's friction counts only when `SECF_FRICTION` is set; otherwise the floor's
TERRAIN friction; otherwise the defaults (`src/playsim/p_sectors.cpp:1131-1149`). `Sector.friction` and
`Sector.movefactor` are writable (`wadsrc/static/zscript/mapdata.zs:370`), the flag is in `Sector.Flags`
(`mapdata.zs:452`, `mapdata.zs:479`), and `Sector.GetFriction(plane)` returns both numbers
(`mapdata.zs:516`). The line special `Sector_SetFriction(tag, amount)` computes
`friction = ((0x1EB8 * amount) / 0x80 + 0xD001) / 65536`, clamps it to 0..1, sets the move factor, and
switches the flag on or off (`p_lnspec.cpp:2270-2275`, `src/playsim/p_spec.cpp:775-812`); 100 gives the
normal value. The move factor formula is `FrictionToMoveFactor` (`p_spec.cpp:816-833`).

**Ice and mud.** Friction above `ORIG_FRICTION` is ice: velocity decays more slowly and the move factor is
smaller. Friction below it is mud: `P_GetMoveFactor` cuts the push by speed bands, times 2, 4 or 8 as the
actor speeds up (`p_map.cpp:794-821`). `Actor.GetFriction()` returns this pair (`actor.zs:817`,
`vmthunks_actors.cpp:1124-1135`). On ice, hitting a wall at more than 45 degrees with a step longer than 4
bounces the actor back at half speed (`p_map.cpp:3036-3053`); `+NOFRICTIONBOUNCE` turns that off
(`p_map.cpp:3037`).

**Air control.** `Level.aircontrol` scales the player's push in the air (`player.zs:1328-1332`). It comes
from `sv_aircontrol` (default 1/256, `p_user.cpp:1072`) or MAPINFO (`g_level.cpp:1849-1852`).
`Level.airfriction` is derived from it: 1 when air control is at most 1/256, else
`aircontrol * -0.0941 + 1.0004` (`g_level.cpp:1927-1938`). Both fields, and `gravity`, are writable from
play code (`doombase.zs:454-456`), but writing `aircontrol` does not recompute `airfriction`: a search of
`src/scripting` and `wadsrc` for `AirControlChanged` finds nothing. They are level-wide; in a netgame use
the `ApplyAirControl` override instead.

**Crouched.** Friction is unchanged. The push is scaled by `clamp(crouchfactor, 0.5, 1)`
(`player.zs:1418-1424`), and `crouchfactor < 0.75` switches on the 30 cap (§6).

**In water.** Deep-water friction as in the table; the push is halved; `Vel.Z` is multiplied by the same
friction each tic unless `+NOGRAVITY` or `+NOFRICTION` (`p_mobj.cpp:2646-2667`); the water speed cap in §6
applies.

**Flags.**

| Flag | Defined | Effect |
|---|---|---|
| `+NOFRICTION` | `thingdef_data.cpp:324` | Skips step 2 onward above; also skips fly friction on `Vel.Z` (`p_mobj.cpp:2641-2644`), water friction on `Vel.Z` (`p_mobj.cpp:2646`), and the water and crouch speed caps (`p_mobj.cpp:2096-2097`). The stop-speed zeroing is skipped too, so the actor never comes to rest by itself |
| `+NOFRICTIONBOUNCE` | `thingdef_data.cpp:325` | No ice wall bounce (`p_map.cpp:3037`) |
| `+FLY` | `thingdef_data.cpp:88` | With `+NOGRAVITY`: fly friction, and step 3 is skipped so that friction applies in the air |

**What a mod cannot change (WALL):** the order above, `STOPSPEED`, `MinVel`, and that air drag is
player-only. They are in the native body with no virtual (`p_mobj.cpp:2433-2555`).

**Minimal example (an ice-skating power, no map edit):**

```
class RSSkates : Inventory
{
    bool rsOn;                               // the mod switches this
    override void DoEffect()                 // runs before the owner's move, §2 step 5
    {
        if (Owner) Owner.Friction = rsOn ? 1.07 : 1.0;   // 0.90625 * 1.07 = 0.97, about FRICTION_LOW
    }
}
```

`Owner` is the carrying actor (`inventory.zs:18`). Set `rsOn` false for a tic before removing the item, so
the multiplier is put back.

On a player this also stops the momentum kill, because the kill tests `friction == ORIG_FRICTION`
(`player.zs:1375`) and `GetFriction` now returns something else.

---

## 6. Speed caps, substeps and tunnelling

**Every clamp on velocity, with the condition.**

| Clamp | Value | Applies when | Lines |
|---|---|---|---|
| `VELOCITY_THRESHOLD` | 5000, on the length of the 3D velocity | always, at the top of `P_XYMovement` | `p_mobj.cpp:2107-2111` |
| `MAXMOVE` | 30 per axis, direction kept | (the actor is a player **and** the map has `COMPATF_WALLRUN`) **or** ((`waterlevel >= 1` **or** it is a player with `crouchfactor < 0.75`) **and not** `+NOFRICTION`) | `p_mobj.cpp:2096-2106`; `p_local.h:61` |
| `MAXMOVE / 4` = 7.5 | replaces 30 in the row above | `waterlevel >= 1`, not a missile, and not a player with `crouchoffset < -10` | `p_mobj.cpp:2065-2066` |
| `ThrustThing` | ±30 per axis | the special's "no limit" argument is 0 | `p_lnspec.cpp:1227-1231` |
| `cmd.upmove` | ±0x300 | fly and swim | `player.zs:1580` |
| ticcmd move | ±`forwardmove[1]`, then ±127 before the shift | always | `g_game.cpp:863-874` |
| Player fall | none in `P_ZMovement`: no terminal velocity line exists there (`p_mobj.cpp:2586-2837`). Only the 5000 clamp above. In water `FallAndSink` stops adding gravity to a player sinking faster than 0.5 and pulls a non-player toward its sink speed by up to 8 per tic (§9.6, `p_mobj.cpp:2974-3029`); neither is an instant clamp | — | — |

So `02_VEHICLES.md` §4.7 is right and `09_MOVEMENT.md` §3.2 and `05_GRAPPLE_ROPES.md` §2.3 are wrong: a
dry, upright player on a map without `compat_wallrun` is clamped at 5000, not 30 (Conflicts, C1). "No practical
cap" is fair for gameplay speeds. Two things still bound it in practice: cost (below), and in VR the
head-height crouch, which can drop `crouchfactor` under 0.75 when the user really ducks (§16.3).

**Substeps.** `P_XYMovement` splits the move so that no step is longer than `radius - 1` on the larger
axis: `steps = 1 + speed / (radius - 1)` (`p_mobj.cpp:2166-2192`). A zero radius uses 30 instead
(`p_mobj.cpp:2168-2171`). Each step is a full `P_TryMove` (`p_mobj.cpp:2216-2227`). By arithmetic, a
radius-16 actor at 200 units per tic does 14 collision moves per tic; at radius 48 it does 5.

**Tunnelling limits.**

- Lines: safe at any speed for the reason above, as long as `radius` is not tiny compared to the speed.
  A radius-1 actor has `radius - 1 == 0`, which is treated as "use 30" (`p_mobj.cpp:2168-2171`), so it
  steps 30 units at a time and can skip thin geometry.
- Actors: each step tests the box at the **end** of the step (`p_map.cpp:1886-1897`). A fast small missile
  can step over a target thinner than `radius - 1`. The engine has a separate `FastProjectile` class for
  that; it is outside this report.
- `VelFromAngle`, `SetOrigin`, `SetXYZ` and `Warp` do no sweep at all (§13).
- `+NOINTERACTION` actors add `Vel` to the position with no test (§2 step 4).
- Vertical: `P_ZMovement` adds `Vel.Z` in one step and then clips to `floorz` and `ceilingz`
  (`p_mobj.cpp:2602`, `p_mobj.cpp:2672`, `p_mobj.cpp:2785`). An actor cannot fall through a floor, but it
  can pass through another actor vertically unless step 18 of §2 runs the on-actor test, which needs
  `+CANPASS` or `+SPECIAL`.

---

## 7. Blocked moves: slide, stop, bounce, explode

When a substep's `P_TryMove` fails, `P_XYMovement` picks one of four branches (`p_mobj.cpp:2227-2403`):

| Order | Condition | Result | Lines |
|---|---|---|---|
| 1 | Not a missile and has `BOUNCE_MBF` (`+MBFBOUNCER`), and the bounce succeeds | bounce off the actor or wall | `p_mobj.cpp:2248-2253` |
| 2 | Not a missile, and has `+SLIDESONWALLS` or is `BLASTED`, or is being carried by a scroller | **slide** | `p_mobj.cpp:2254-2334` |
| 3 | `+MISSILE` | bounce if it can, reflect, else explode or vanish | `p_mobj.cpp:2335-2397` |
| 4 | anything else | `Vel.X = Vel.Y = 0`, remaining steps dropped | `p_mobj.cpp:2398-2402` |

### 7.1 Sliding

- **Against a wall** (`p_mobj.cpp:2256-2302`): if the blocked move ran a push special that changed the
  velocity, stop; otherwise `P_SlideMove(mo, onestep, totalsteps)` (`p_mobj.cpp:2281`). If velocity is zero
  afterwards the rest of the steps are dropped (`p_mobj.cpp:2283-2286`), else the loop continues with the
  new velocity (`p_mobj.cpp:2287-2296`).
- **`FSlide::SlideMove`** (`p_map.cpp:3238-3350`): traces the three leading corners of the box
  (`p_map.cpp:3258-3284`), moves up to the nearest blocking line less 1/32 (`p_map.cpp:3304-3318`), keeps
  only the part of the remaining move that is parallel to that line (`HitSlideLine`, `p_map.cpp:3017`),
  **writes that back to `Vel`** as `tmmove * numsteps` (`p_map.cpp:3331-3332`), and tries it; up to three
  rounds, then a "stairstep" of the Y part alone or the X part alone (`p_map.cpp:3247-3255`,
  `p_map.cpp:3290-3300`). A player just out of a teleporter does not slide (`p_map.cpp:3250-3251`).
- **Against an actor** (`p_mobj.cpp:2303-2333`): try the Y part alone, then the X part alone; whichever
  fails is zeroed in `Vel`; the remaining steps are dropped.
- **A player blocked in shallow water by a two-sided line** while pushing gets
  `Vel.Z = WaterClimbSpeed` (`p_mobj.cpp:2258-2266`; default 3.5, `player.zs:136`): this is the climb out
  of a pool.
- **Wall running** (`compat_wallrun`) slides at full speed more than once per tic
  (`p_mobj.cpp:2271-2278`). It is off unless the user or the map sets it; `02_VEHICLES.md` §4.7 lists the
  compat presets that do.

`+SLIDESONWALLS` is `MF2_SLIDE` (`thingdef_data.cpp:157`). `PlayerPawn` has it (`player.zs:112`). An actor
without it stops dead at any wall or actor (row 4).

### 7.2 Missiles (`+MISSILE`)

`+MISSILE` is `thingdef_data.cpp:132`. What the flag changes in movement:

- No friction (`p_mobj.cpp:2442-2445`). No 7.5 water cap (`p_mobj.cpp:2065`).
- A blocked XY step ends the tic's move (`p_mobj.cpp:2337`). Then: an actor in the way and
  `BOUNCE_Actors` set → `P_BounceActor`, exploding if that refuses (`p_mobj.cpp:2338-2348`); a wall →
  `P_BounceWall` (`p_mobj.cpp:2350-2358`); a `+REFLECTIVE` actor → reflect (`p_mobj.cpp:2359-2362`,
  `p_map.cpp:3832-3872`); otherwise explode.
- **Sky.** Hitting a sky wall or a `Line_Horizon` destroys the missile silently unless it has
  `+SKYEXPLODE` (`thingdef_data.cpp:191`), in which case it explodes as usual
  (`p_mobj.cpp:2365-2386`). The same test exists for sky floors (`p_mobj.cpp:2708-2719`) and sky ceilings
  (`p_mobj.cpp:2819-2828`).
- Floor contact (`p_mobj.cpp:2686-2726`): bounce if `BOUNCE_Floors`; `+NOEXPLODEFLOOR` just stops falling;
  `+FLOORHUGGER` (without `+NODROPOFF`) carries on; otherwise explode. Ceiling contact
  (`p_mobj.cpp:2813-2833`): `+CEILINGHUGGER` carries on, otherwise explode.
- A normal missile does not climb steps: a floor above its Z blocks it unless `+STEPMISSILE` or
  `+FLOORHUGGER` (`p_map.cpp:2449-2452`).
- It does not test dropoffs (`p_map.cpp:2504`), and it only obeys line flags `BLOCKEVERYTHING` and
  `BLOCKPROJECTILE` (§12.3).
- Against actors it follows the missile branch of `PIT_CheckThing` (§12.1): it passes over or under by
  `ProjectilePassHeight`, never hits its `target` (the shooter) unless `+HITOWNER`, and deals its damage on
  contact.
- A missile with no XY velocity but with damage is given a tiny XY velocity each tic
  (`p_mobj.cpp:4331-4334`).
- At spawn, `P_CheckMissileSpawn` advances it by half its velocity (halved again until under the given
  distance) and runs one `P_TryMove`; a missile that spawns inside something explodes at once
  (`p_mobj.cpp:6923-6998`).

### 7.3 Bouncing

`BounceType` (`thingdef_properties.cpp:885-899`) sets a preset of bits; the presets are at
`actor.h:564-575`: `None`, `Doom`, `Heretic`, `Hexen`, `DoomCompat`, `HereticCompat`, `HexenCompat`,
`Grenade`, `Classic`.

Every bounce flag a mod can set, with its bit (`actor.h:530-554`) and flag-table line:

| Flag | Bit | `thingdef_data.cpp` | Effect |
|---|---|---|---|
| `+BOUNCEONWALLS` | `BOUNCE_Walls` | 396 | bounce off lines |
| `+BOUNCEONFLOORS` | `BOUNCE_Floors` | 397 | bounce off floors |
| `+BOUNCEONCEILINGS` | `BOUNCE_Ceilings` | 398 | bounce off ceilings |
| `+ALLOWBOUNCEONACTORS` | `BOUNCE_Actors` | 399 | bounce off reflective and non-monster, non-player actors |
| `+BOUNCEONACTORS` | `BOUNCE_AllActors` | 405 | bounce off every actor; needs the flag above too (`actor.h:577-582`) |
| `+BOUNCEAUTOOFF` | `BOUNCE_AutoOff` | 400 | stop bouncing once the bounce off a plane is slower than 3 |
| `+BOUNCEAUTOOFFFLOORONLY` | `BOUNCE_AutoOffFloorOnly` | 408 | the same, floors only |
| `+BOUNCELIKEHERETIC` | `BOUNCE_HereticType` | 401 | go to the `Death` state on a plane bounce |
| `+MBFBOUNCER` | `BOUNCE_MBF` | 407 | MBF rules; makes non-missiles bounce too |
| `+CANBOUNCEWATER` | `BOUNCE_CanBounceWater` | 402 | bounce on liquid; without it the actor is destroyed there |
| `+EXPLODEONWATER` | `BOUNCE_ExplodeOnWater` | 406 | explode on liquid |
| `+NOWALLBOUNCESND`, `+NOBOUNCESOUND` | `BOUNCE_NoWallSound`, `BOUNCE_Quiet` | 403, 404 | sound only |
| `+USEBOUNCESTATE` | `BOUNCE_UseBounceState` | 409 | jump to `Bounce.Wall`, `Bounce.Floor`, `Bounce.Ceiling`, `Bounce.Actor` or `Bounce.Creature` |
| `+DONTBOUNCEONSHOOTABLES` | `BOUNCE_NotOnShootables` | 410 | explode on shootable actors instead |
| `+BOUNCEONUNRIPPABLES` | `BOUNCE_BounceOnUnrips` | 411 | a ripper bounces off `+DONTRIP` actors |
| `+DONTBOUNCEONSKY` | `BOUNCE_NotOnSky` | 412 | vanish on sky |
| `+KEEPBOUNCEANGLE` | `BOUNCE_KeepAngle` | 413 | do not turn the actor to its new heading |
| `+BOUNCEMODIFIESPITCH` | `BOUNCE_ModifyPitch` | 414 | set `Pitch` from the new velocity |
| `+HERETICBOUNCE`, `+HEXENBOUNCE`, `+DOOMBOUNCE` | presets | 437-439 | deprecated since 4.13; handled at `thingdef_properties.cpp:302-312` |

**The maths.**

- **Plane** (`AActor::FloorBounceMissile`, `p_mobj.cpp:1768-1903`): `Vel = (Vel - 2 * (Vel . n) * n) *
  BounceFactor` (`p_mobj.cpp:1848`, `p_mobj.cpp:1867`). Heretic and MBF types reflect without the factor;
  MBF then scales `Vel.Z` only (`p_mobj.cpp:1850-1863`). `BounceCount` counts down and the actor explodes
  or dies at zero (`p_mobj.cpp:1839-1846`). An MBF bouncer comes to rest when
  `|Vel.Z| < Mass * gravity / 64` (`p_mobj.cpp:1888-1892`).
- **Wall** (`FSlide::BounceWall`, `p_map.cpp:3557-3692`): the new heading is the mirror of the old about
  the line; speed is `|Vel.XY| * WallBounceFactor`, and a result under 1 becomes 2
  (`p_map.cpp:3655-3682`). A horizon line, or sky with `+DONTBOUNCEONSKY`, destroys the actor
  (`p_map.cpp:3626-3631`).
- **Actor** (`P_BounceActor`, `p_map.cpp:3707-3830`): from the side, the new heading is away from the
  blocker with up to ±8 degrees of random spread and speed `|Vel.XY| * WallBounceFactor`
  (`p_map.cpp:3757-3767`). From on top, `Vel.Z` is mirrored and the whole velocity is scaled by
  `BounceFactor` (`p_map.cpp:3768-3792`).

**Script hook.** `SpecialBounceHit(bounceMobj, bounceLine, bouncePlane, is3DFloor)` (`actor.zs:594`) is
called for missiles before each kind of bounce (`p_mobj.cpp:1770-1779`, `p_map.cpp:3616-3624`,
`p_map.cpp:3718-3723`). Its return selects "handled" or "refuse"; note the plane case reads the result the
other way round from the other two (`p_mobj.cpp:1774-1776`).

**Minimal example:**

```
class RSRubberBall : Actor
{
    Default
    {
        Radius 6; Height 12; Speed 20;
        +MISSILE +DROPOFF
        Gravity 0.5;
        BounceType "Hexen";            // walls, floors, ceilings, actors; never switches off
        BounceFactor 0.8; WallBounceFactor 0.8; BounceCount 6;
        +USEBOUNCESTATE +SKYEXPLODE
    }
    States
    {
    Spawn:        BAL1 A 1 Bright; Loop;
    Bounce.Wall:  BAL1 B 2 Bright A_ScaleVelocity(0.9); Goto Spawn;
    Death:        BAL1 CDE 4 Bright; Stop;
    }
}
```

---

## 8. Velocity writes on the player: what actually happens

| You call | From | Result on a default install |
|---|---|---|
| `player.mo.Vel.XY = v` in `WorldTick` or `DoEffect` | any | Moves the pawn by `v` this tic. Ground friction then scales it by 0.90625, and next tic's `MovePlayer` multiplies what is left by 0.0001 if the player is on the ground (`player.zs:1374-1377`). Net: one tic of movement |
| the same, plus `player.keepmomentum = true` every tic you want it to last | any | Velocity survives; normal friction and stick thrust apply. The flag clears itself below the threshold (`player.zs:1385-1388`) |
| `player.mo.Vel.Z = v` | any | Not touched by the kill, which is XY only (`player.zs:1377`) |
| velocity written while airborne | any | Kept: `onground` is false, so the kill does not run (`player.zs:1369`, `player.zs:1374-1375`) |
| `A_ChangeVelocity(...)` where the caller is the player pawn, its weapon state, or its custom-inventory state, and the target is that pawn | pawn, weapon | **Returns at once unless `vr_recoil` is on** (`actions.zs:75-77`; cvar default false, `p_actionfunctions.cpp:90`). With it on, it also sets `keepmomentum` (`actions.zs:78`) and understands `CVF_RELATIVETOWEAPON` (`actions.zs:80-116`) |
| `A_ChangeVelocity(..., ptr: AAPTR_TARGET)` called by a **monster** whose target is the player | other actor | Not gated. The test is `player != NULL && player.mo == ref`, and `player` there is the **caller's** player (`actions.zs:75`). A monster has none. It does not set `keepmomentum`, so the kill still eats the result on the ground. The caller is `self`: a ZScript call written `pawn.A_ChangeVelocity(...)` from an event handler or an item has the pawn as `self` and **is** gated |
| `A_Recoil(x)` from the pawn or its weapon | pawn, weapon | Returns at once unless `vr_recoil` is on (`p_actionfunctions.cpp:1290-1296`) |
| `Thrust`, `VelFromAngle`, `Vel3DFromAngle`, `A_ScaleVelocity`, `A_Stop` | any | No gate. Still subject to the kill |
| `ThrustThing` special | any | Sets `keepmomentum` itself (`p_lnspec.cpp:1222-1225`) |
| damage knockback (`ApplyKickback`) and explosion thrust | engine | No gate and no `keepmomentum` (§14.1). From a monster, missile or explosion it is applied after the pawn has moved that tic (next row), so on the ground the XY part never moves the pawn; any Z part is kept. By code reading; confirm on device |
| any `Vel` write from something that ticks after the pawn: a monster or missile state, ACS `SetActorVelocity` (`P_Thing_SetVelocity`, `src/playsim/p_acs.cpp:5584-5600`), pushers, earthquakes, the pawn's own state actions | any | The pawn is in `STAT_PLAYER` (33, `player.zs:192`), which `RunThinkers` ticks before `STAT_DEFAULT` (100), `STAT_EARTHQUAKE` and `STAT_SCRIPTS` (`src/playsim/statnums.h:51-70`; `src/playsim/dthinker.cpp:147-150`). The write lands after this tic's move, and next tic's `MovePlayer` multiplies it by 0.0001 before the pawn moves again. Net on the ground: **no horizontal movement**, unless the writer also sets `keepmomentum` |

Writing every tic from `WorldTick` or `DoEffect`: `Vel.XY = v` moves the pawn exactly `v` per tic (it also overwrites
the stick push), but `Vel.XY += a` does not build up on the ground, because each tic's kill wipes the last
one: the pawn moves `a` plus the stick push per tic.

Neither gate reads `PlayInVR`. They apply to a flat-screen player on this engine too.

---

## 9. Vertical movement

### 9.1 `P_ZMovement` in order (`p_mobj.cpp:2586-2837`)

1. A player below `floorz` (a step up just happened): lower `viewheight` by the difference so the view
   rises smoothly (`p_mobj.cpp:2596-2600`).
2. `Z += Vel.Z` (`p_mobj.cpp:2602`).
3. `FallAndSink(grav, oldfloorz)` through its virtual (`p_mobj.cpp:2604`).
4. `+FLOAT` with a target and not dormant: step Z toward the target's centre by `FloatSpeed` when closer
   horizontally than three times the height difference (`p_mobj.cpp:2619-2630`).
5. A **player** with `+NOGRAVITY`, more than 2 above the floor: if the user's `FViewBob` setting is on, add
   `sin(maptime * 4.5 degrees) / 8 * FlyBob` to Z; and unless `+NOFRICTION`, `Vel.Z *= FRICTION_FLY`
   (`p_mobj.cpp:2631-2645`).
6. In water, without `+NOGRAVITY` and `+NOFRICTION`: `Vel.Z *= friction` of the swimmable 3D floor or the
   sector (`p_mobj.cpp:2646-2667`).
7. **Floor clip** when `Z <= floorz + 2` (`p_mobj.cpp:2672-2778`): sector hit-floor actions; missiles as in
   §7.2; MBF bouncers bounce; monsters falling faster than 23 take falling damage if the level or the
   `+FALLDAMAGE` flag asks for it (`p_mobj.cpp:2733-2739`, `p_mobj.cpp:2559-2580`); `Z = floorz`
   (`p_mobj.cpp:2740`); if `Vel.Z < 0`: splash, `+SMASHABLE` dies, a player gets the jump delay and, when
   faster than `LandingSpeed`, the squat, grunt and player falling damage; then `Vel.Z = 0`
   (`p_mobj.cpp:2741-2771`); then `Crash()` (`p_mobj.cpp:2776`).
8. Floor-clip adjustment for `+FLOORCLIP` (`p_mobj.cpp:2780-2783`).
9. **Ceiling clip** when `Top > ceilingz` (`p_mobj.cpp:2785-2835`): `Z = ceilingz - Height`, bounce if
   `BOUNCE_Ceilings`, zero upward `Vel.Z`, missiles explode.
10. Fake-floor (deep water) eye triggers (`p_mobj.cpp:2836`).

### 9.2 Gravity

**The formula.** `FallAndSink` (`p_mobj.cpp:2954-3031`) acts only when `Z > floorz + 2` and the actor does
not have `+NOGRAVITY` (`p_mobj.cpp:2956`):

- Out of water, or a player in water giving no move input: `Vel.Z -= grav`. Exception: an actor that just
  walked off a ledge (`Vel.Z == 0`, floor dropped, still at the old floor height) gets `2 * grav` on that
  first tic (`p_mobj.cpp:2960-2973`).
- `grav = Level.gravity * Sector.gravity * Actor.Gravity * 0.00125`, or 0 with `+NOGRAVITY`
  (`actorinlines.h:86-90`); script reads it with `GetGravity()` (`actor.zs:880`).
- There is no terminal velocity (§6).

**Every gravity knob.**

| Knob | Where | Scope |
|---|---|---|
| `sv_gravity` | `p_mobj.cpp:156`; copied at `g_level.cpp:1810` | server cvar, default 800 |
| MAPINFO `gravity` | `g_level.cpp:1844-1848` | per map |
| `Level.gravity` | `doombase.zs:454` | writable from play code, level-wide |
| `Sector.gravity` | `mapdata.zs:414` | writable; the special `Sector_SetGravity(tag, int, frac)` sets it (`p_lnspec.cpp:2430-2445`). **The actor's current sector counts, not the one under its feet** (`actorinlines.h:89`) |
| `Actor.Gravity` | field `actor.zs:176`; property `thingdef_properties.cpp:1009-1015`; default 1 (`actor.zs:432`) | per actor. `A_SetGravity` clamps to 0..10 (`actor.zs:971`); a direct write does not clamp, and the property accepts negative values (`thingdef_properties.cpp:1013`) |
| `+NOGRAVITY` | `thingdef_data.cpp:127` | gravity 0; also changes friction, slope walking and scrolling (below) |
| `+LOWGRAVITY`, `+QUARTERGRAVITY` | `thingdef_data.cpp:432`, `thingdef_data.cpp:435` | deprecated since 4.13; they just set `Gravity` to 1/8 and 1/4 (`thingdef_properties.cpp:286-288`, `thingdef_properties.cpp:295-297`) |
| `A_LowGravity`, `A_Gravity`, `A_NoGravity` | `actor.zs:970`, `actor.zs:969`, `actor.zs:968` | set 0.125; clear the flag and set 1; set the flag |
| `FallAndSink(grav, oldfloorz)` override | `actor.zs:522` | replace the step for a class. `Super.FallAndSink` is the native body |

**Side effects of `+NOGRAVITY`.** No slope adjustment of moves (`p_map.cpp:3367-3370`); no steep-slope
slide (`p_mobj.cpp:4288`); no floor carry by scrollers outside deep water (`p_mobj.cpp:4245-4248`); no
ground friction lookup (`p_map.cpp:716`), so friction is the default; on a **player** above the floor, the
fly bob and fly friction of step 5; the player's air-control penalty is skipped (`player.zs:1404`); the
jump button gives `Vel.Z = 3` (`player.zs:1529-1532`); stick thrust follows pitch (`player.zs:1249`).
For a hover without those, prefer a small `Gravity`, as `09_MOVEMENT.md` §3.3 says.

### 9.3 Falling damage

Players: `P_FallingDamage` (`p_user.cpp:1084-1165`), called on a hard landing on the floor
(`p_mobj.cpp:2762-2768`, `p_mobj.cpp:2934-2941`) and on a hard landing on an actor
(`p_mobj.cpp:4377-4383`). The mode is the level flags or `dmflags` (`p_user.cpp:1090-1094`); a sector with
`SECF_NOFALLINGDAMAGE` gives none (`p_user.cpp:1096-1097`; `mapdata.zs:449`).

| Mode | `dmflags` value | Rule (`v = |Vel.Z|`) | Lines |
|---|---|---|---|
| old ZDoom | `DF_FORCE_FALLINGZD` (`doomdef.h:110`) | none at `v <= 19`; death at `v >= 84`; else `(v*v*11/128 - 30) / 2`, at least 1 | `p_user.cpp:1128-1145` |
| Hexen | `DF_FORCE_FALLINGHX` (`doomdef.h:111`) | none at `v <= 23`; death at `v >= 63`; else `(v*16/23)^2 / 10 - 24`, and it cannot kill above `Vel.Z > -39` | `p_user.cpp:1107-1126` |
| Strife | `DF_FORCE_FALLINGST` (`doomdef.h:112`) | none at `v <= 20`; else `v / (25000/65536)` | `p_user.cpp:1147-1155` |

The cvars are `sv_falldamage`, `sv_oldfalldamage` and `sv_fallingdamage` (`src/d_main.cpp:466-467`,
`d_main.cpp:498`). Monsters: `P_MonsterFallingDamage` (`p_mobj.cpp:2559-2580`).

A mod that launches the player must zero or cap `Vel.Z` before landing if the map has falling damage on.

### 9.4 Floating and bobbing

| Name | Where | Effect |
|---|---|---|
| `+FLOAT` | `thingdef_data.cpp:130` | §9.1 step 4; also lets the actor cross dropoffs (`p_map.cpp:2504`) and makes `BLOCK_FLOATERS` lines block it (`actorinlines.h:239`) |
| `FloatSpeed` | `actor.zs:114`, `actor.zs:327`; default 4 (`actor.zs:428`) | Z step per tic for `+FLOAT` |
| `+FLOATBOB` | `thingdef_data.cpp:165` | **render only**: the sprite is drawn at `Z + GetBobOffset` (`hw_sprites.cpp:946-950`); the collision box does not move |
| `FloatBobPhase`, `FloatBobStrength`, `FloatBobFactor` | `actor.zs:180-182`; properties `thingdef_properties.cpp:678`, `thingdef_properties.cpp:688`, `thingdef_properties.cpp:697` | offset is `sin((phase + maptime * factor + frac) * 5.625 degrees) * 8 * strength` (`actorinlines.h:61-73`); phase -1 means random at spawn (`actor.zs:429`, `p_mobj.cpp:4933`) |
| `GetBobOffset(frac)` | `actor.zs:719` | the same number for script |

### 9.5 Flying

- `+FLY` (`thingdef_data.cpp:88`) with `+NOGRAVITY`: fly friction (§5), may move while the head is in a
  low ceiling only if it fits (`p_map.cpp:2420-2431`).
- `PowerFlight` sets both flags on its owner and lifts off with `Vel.Z = 4`
  (`powerups.zs:952-959`).
- Up and down come from `cmd.upmove` in `CheckMoveUpDown` (§3.4). Stick thrust follows the view pitch
  unless the user chose classic flight (`player.zs:1249-1255`).
- The fly bob is a real Z change, 35 times a second, when the user's `FViewBob` is on
  (`p_mobj.cpp:2633-2639`). In a headset that is the pawn, and so the view, moving up and down. A mod can
  zero `FlyBob` on its own player class (`Player.FlyBob`, `player.zs:81`; default 1, `player.zs:133`).
- Designs: `04_FLIGHT_6DOF.md` §4.

### 9.6 Water

`UpdateWaterLevel` runs after movement each tic (`p_mobj.cpp:4450`). `UpdateWaterDepth`
(`p_mobj.cpp:4634-4715`) sets `waterdepth` and `waterlevel`:

- A sector flagged `SECMF_UNDERWATER`: depth is the full height (`p_mobj.cpp:4647-4650`).
- A Boom-style control sector (`heightsec`) flagged as water: depth is its floor height minus `Z`
  (`p_mobj.cpp:4653-4669`).
- Otherwise a non-solid 3D floor with `FF_SWIMMABLE` that contains the actor's lower half: depth is its
  top minus `Z` (`p_mobj.cpp:4673-4690`).
- `waterlevel`: 0 when depth is 0; 1 when depth is above 0; 2 above half the height; 3 when the depth
  reaches the player's view height, or the full height for others (`p_mobj.cpp:4694-4712`).

`WaterLevel` and `WaterDepth` are read-only fields (`actor.zs:169-170`); `UpdateWaterLevel(splash)` is
callable (`actor.zs:732`).

**Sinking** (`p_mobj.cpp:2974-3029`, constants `p_mobj.cpp:111-113`): a non-player in water trends toward
`-0.5 * clamp(Mass, 1, 4000) / 100` units per tic; placed pickups do not sink and dropped ones sink at
1/16. A player deeper than level 1 is limited to sinking at 0.5, and gravity's effect is cut to 1/8.
A player holding a move input in water gets no gravity at all (`p_mobj.cpp:2960-2961`).

**Swimming.** At `waterlevel >= 2`: jump gives `Vel.Z = 4 * Speed`, `upmove` sets `Vel.Z` directly, stick
thrust follows pitch, and friction and the 7.5 cap are as in §5 and §6. A `+SWIMMING` flag is searched
for and not found (`grep -n SWIMMING src/scripting/thingdef_data.cpp` returns nothing); swimming is
entirely `waterlevel`.

Deep water sectors, swimmable 3D floors and TERRAIN are map features: see `20_MAPS_LEVELS.md`.

---

## 10. Steps, dropoffs, slopes, standing on actors, movers

### 10.1 Steps and dropoffs (`P_TryMove`, `p_map.cpp:2343-2861`)

After `P_CheckPosition` has found the destination's `floorz`, `ceilingz` and `dropoffz`:

| Test | Blocks the move when | Skipped for | Lines |
|---|---|---|---|
| Fit | `ceilingz - floorz < Height` | `+NOCLIP` | `p_map.cpp:2411-2416` |
| Head | `ceilingz < Top` | `+TELEPORT`, `+CEILINGHUGGER`, flying actors (which are tested separately) | `p_map.cpp:2420-2431` |
| Missile step | the floor is above the missile's Z | `+STEPMISSILE`, `+FLOORHUGGER` | `p_map.cpp:2449-2452` |
| **Step up** | `floorz - Z > MaxStepHeight` | `+TELEPORT`; `+FLOORHUGGER` without `+NODROPOFF` (`p_map.cpp:2447`) | `p_map.cpp:2453-2456` |
| Step up into an actor | something solid is in the way at the new height | — | `p_map.cpp:2457-2466` |
| **Dropoff** | `floorz - dropoffz > MaxDropOffHeight`, for an actor that is not allowed to drop | see below | `p_map.cpp:2504-2524` |
| Floor texture | `+CANTLEAVEFLOORPIC` and the floor texture or height differs | — | `p_map.cpp:2537-2544` |

- **Who may drop.** The dropoff test runs when the caller passed `dropoff == false` and the actor has none
  of `+DROPOFF`, `+FLOAT`, `+MISSILE`; or always when it has `+NODROPOFF` (`p_map.cpp:2504`).
  `P_XYMovement` passes `dropoff = true` (`p_mobj.cpp:2227`), so **anything moved by its velocity may fall
  off a ledge** unless it has `+NODROPOFF`. Monsters walking under their own AI pass false. `+DROPOFF` is
  `thingdef_data.cpp:128`; `+NODROPOFF` is `thingdef_data.cpp:236`. `PlayerPawn` has `+DROPOFF`
  (`player.zs:108`).
- A step up does not change Z inside `P_TryMove`; the next `P_ZMovement` lifts the actor to the floor and
  smooths the player's view (`p_mobj.cpp:2596-2600`, `p_mobj.cpp:2672`, `p_mobj.cpp:2740`).
- A player's box is tested `MaxStepHeight` taller than it is, so it catches things it would step up into
  (`p_map.cpp:1880-1883`).
- A successful move crosses line specials (`p_map.cpp:2732-2773`), handles line portals
  (`p_map.cpp:2593-2702`), relinks the actor and caches the new floor and ceiling data
  (`p_map.cpp:2706-2724`), and fires sector enter and exit actions (`p_map.cpp:2829`). A failed move
  activates push specials on the lines it hit if the actor has `+CANPUSHWALLS` (`MF2_PUSHWALL`,
  `thingdef_data.cpp:168`) or impact specials with `+ACTIVATEIMPACT` (`p_map.cpp:2833-2859`,
  `p_map.cpp:2315-2331`).

### 10.2 Slopes

- **Walking on a slope** (`P_CheckSlopeWalk`, `p_map.cpp:3364-3487`): for an actor on the floor without
  `+NOGRAVITY`, the XY move is bent along the floor plane, up or down, so the actor stays on it
  (`p_map.cpp:3421-3484`). The returned plane makes `P_TryMove` set Z onto the slope
  (`p_map.cpp:2359-2362`, `p_map.cpp:2407-2410`).
- **Too steep.** Walking up a plane whose normal's Z part is below `MaxSlopeSteepness` is refused; the
  move is replaced by twice the plane normal's XY, pushing the actor back down
  (`p_map.cpp:3431-3465`).
- **Standing on a steep slope** adds the plane normal's XY to `Vel` every tic (§2 step 12,
  `p_mobj.cpp:4288-4324`).
- **The edge between a steep and a walkable floor blocks** actors without `+DROPOFF`, `+NOGRAVITY` or
  `+NOCLIP` (`p_map.cpp:1031-1039`).
- `STEEPSLOPE` is 46342/65536, about 0.707, which is 45 degrees (`p_local.h:59`). A higher
  `MaxSlopeSteepness` makes more slopes too steep; a lower one lets the actor climb steeper ones.

### 10.3 Standing on actors

| Thing | Where | Rule |
|---|---|---|
| `+CANPASS` (`MF2_PASSMOBJ`) | `thingdef_data.cpp:158` | The moving actor may pass over or under others: with it, `PIT_CheckThing` lets it through when it is fully above or below (`p_map.cpp:1485-1506`). Without it, any overlap in the plane blocks, at every height |
| `+ACTLIKEBRIDGE` | `thingdef_data.cpp:211` | The other actor is treated as if the mover had `+CANPASS` (`p_map.cpp:1485`); monsters may step onto its top (`p_map.cpp:1437-1456`); it is never moved by floors and ceilings (`p_map.cpp:7093`, `p_map.cpp:7151-7155`); it cannot be pushed by a mover (`p_map.cpp:6986-6992`) |
| `compat_nopassover` (`COMPATF_NO_PASSMOBJ`) | `src/maploader/compatibility.cpp:137` | Switches both rows off for the whole map (`p_map.cpp:1437`, `p_map.cpp:1485`, `p_mobj.cpp:4368`) |
| `+ONMOBJ` (`MF2_ONMOBJ`) | `thingdef_data.cpp:89` | Set by the engine when the actor rests on another (`p_mobj.cpp:4427`), cleared when it does not (`p_mobj.cpp:4373`). Counts as "on the ground" for the player (`player.zs:1369`) and for friction (`p_mobj.cpp:2447`) |
| Landing on an actor | `p_mobj.cpp:4370-4431` | Needs `+CANPASS` or `+SPECIAL` on the faller. If the top is within `MaxStepHeight`, snap onto it. Bump specials fire while standing. Otherwise set `ONMOBJ`, `Vel.Z = 0` |
| A player stepping onto a monster | `p_map.cpp:2373-2395` | A player blocked by a non-player whose top is within `MaxStepHeight`, with headroom, is let through when it has `+CANPASS` |
| `TestMobjZ(quick)` | `actor.zs:818`; `p_map.cpp:2082-2221` | Returns whether the actor's box is free of solid actors at its current Z, and which actor it rests in |

**Standing is not riding.** Nothing in §2 moves an actor sideways because the actor under it moved. The
actor on top keeps its own velocity and, next tic, is either still above the lower one or falls. A
platform that carries riders is mod code: each tic, for every rider found with `BlockThingsIterator`, add
the platform's displacement with `TryMove` (or `SetOrigin(pos, true)` after a `CheckMove`).
`02_VEHICLES.md` §4.2 and §4.13 design that.

### 10.4 Lifts, crushers and squeezing

When a floor or ceiling moves, `P_ChangeSector` (`p_map.cpp:7308`) visits the actors touching the sector.
`P_AdjustFloorCeil` re-runs `P_CheckPosition` at the actor's spot and stores the new `floorz` and
`ceilingz` (`p_map.cpp:6728-6771`). Then:

| Mover | Function | What happens to the actor |
|---|---|---|
| Floor lowers | `PIT_FloorDrop`, `p_map.cpp:7085-7131` | An actor with `Vel.Z == 0` that was on the floor follows it down if the move is small (under 9 units per tic), or the sector has `SECF_FLOORDROP`, or the actor has `+NOGRAVITY` or `+MOVEWITHSECTOR` (`p_map.cpp:7095-7111`). A hovering `+NOGRAVITY` actor follows only with `+RELATIVETOFLOOR` (`p_map.cpp:7113-7125`). `+NOLIFTDROP` opts out |
| Floor rises | `PIT_FloorRaise`, `p_map.cpp:7139-7199` | An actor at or below the new floor is lifted, and `P_PushUp` lifts whatever is stacked on it. If the ceiling or a heavier or bridge actor is in the way: `P_DoCrunch` |
| Ceiling lowers | `PIT_CeilingLower`, `p_map.cpp:7207-7253` | An actor whose top is above the new ceiling is pushed down to fit; if it cannot fit: `P_DoCrunch` |
| Ceiling rises | `PIT_CeilingRaise`, `p_map.cpp:7261-7296` | An actor that was pressed into the floor pops back up |

- **Crushing** (`P_DoCrunch`, `p_map.cpp:6891-6944`): calls the actor's `Grind` virtual
  (`actor.zs:723`); if that returns true the mover is marked "does not fit" (which is what makes a door
  reverse), and every fourth tic the actor takes the mover's crush damage with type `Crush`
  (`p_map.cpp:6893-6898`).
- **Stacks.** `P_PushUp` and `P_PushDown` refuse to move an actor without `+CANPASS`, a non-monster
  heavier than the pusher, or a bridge (`p_map.cpp:6986-6992`, `p_map.cpp:7053-7059`). That is one of the
  few places `Mass` matters to movement.
- The player's `viewz` is moved with the pawn so the view does not jump (`p_map.cpp:7127-7130`).
- An instant move adjusts `Prev.Z` so the actor is not drawn sweeping through the gap
  (`p_map.cpp:7103-7107`).

Riders on a lift therefore **are** carried vertically. They are not carried by a sector that scrolls
unless it is a carrying scroller (§14.3).

---

## 11. Collision: shape, blockmap, `P_CheckPosition`, `P_TryMove`

### 11.1 The shape

- Plane: a square of half-side `radius`, never rotated. The actor-to-actor test is
  `fabs(dx) >= r1 + r2 || fabs(dy) >= r1 + r2` → no contact (`p_map.cpp:1418-1420`; the same test at
  `p_map.cpp:2123-2127` and `p_map.cpp:537-539`). The actor-to-line test uses the bounding box
  `FBoundingBox(pos.X, pos.Y, radius)` (`p_map.cpp:1886`, `p_map.cpp:867`).
- Vertical: `Z` to `Z + Height` (`p_map.cpp:1501`). That test is only reached when the mover has `+CANPASS` or
  the other actor is a bridge (`p_map.cpp:1485`); without it any overlap in the plane blocks at every height (§10.3).
- A sphere, a rotated box or a mesh shape is a **WALL**: these three tests are the only ones, and they
  read only `radius` and `Height`.

### 11.2 The blockmap, and large radii

Blocks are 128 units (`src/gamedata/p_blockmap.h:46`). `LinkToWorld` links the actor into **every** block
its box touches (`src/playsim/p_maputl.cpp:520-556`), using the radius at link time.

- There is no `MAXRADIUS` at this tag: `grep -rn 'MAXRADIUS\|MAX_RADIUS' src` returns nothing. The old
  Doom rule "a radius above 32 is missed by neighbours" does not apply.
- A large radius costs instead: by arithmetic, a radius-512 actor sits in about 81 blocks and is relinked
  on every successful move (`p_map.cpp:2709-2723`).
- Because links are made at link time, **changing `radius` without relinking leaves the actor in the old
  blocks**. `Radius` is read-only to script for that reason (`actor.zs:131`); `A_SetSize` relinks
  (`p_actionfunctions.cpp:5075-5079`).
- `+NOBLOCKMAP` actors are in no block and are found by no collision test (`p_maputl.cpp:508`). The flag
  is protected: script cannot assign `bNoBlockmap` directly (`thingdef_data.cpp:77`,
  `thingdef_data.cpp:121-122`); use `A_ChangeLinkFlags` (`actor.zs:1068-1074`), which unlinks, changes the
  flag and relinks.

### 11.3 `P_CheckPosition` (`p_map.cpp:1793-2011`)

"Could this actor stand at this XY, at its current Z?" It moves nothing, but it **does** pick up items and
deal missile damage on the way (`p_map.cpp:1743`, `p_map.cpp:1710`).

1. Start with the destination sector's floor and ceiling, adjusted by solid 3D floors
   (`p_map.cpp:1805-1855`).
2. `+NOCLIP` (and not a charging skull): return true (`p_map.cpp:1874-1875`).
3. Actors: unless the mover has `+THRUACTORS`, run `PIT_CheckThing` on every actor in range
   (`p_map.cpp:1890-1940`). A blocker whose top is within `MaxStepHeight` is remembered as something to
   step on instead of failing at once (`p_map.cpp:1910-1919`).
4. `actorsonly`, or `+NOCLIP`: return (`p_map.cpp:1961-1962`).
5. Lines: `PIT_CheckLine` on every line in range (`p_map.cpp:1965-1992`), narrowing `floorz`, `ceilingz`
   and `dropoffz` and collecting special lines.
6. Fail if the remaining gap is lower than the actor (`p_map.cpp:1997-2000`).

**`FCheckPosition`** (ZScript `actor.zs:1-31`; native fields exported at `vmthunks_actors.cpp:2209-2229`).
Script passes one to `CheckPosition`, `TryMove` or `CheckMove` to read the results:

| Field | Line (`actor.zs`) | Meaning |
|---|---|---|
| `thing` | 4 | in: the actor tested |
| `pos` | 5 | in: the position tested |
| `cursector` | 8 | out: sector at the destination |
| `floorz`, `ceilingz` | 9, 10 | out: highest floor and lowest ceiling the box touches |
| `dropoffz` | 11 | out: lowest floor the box touches |
| `floorpic`, `floorterrain`, `floorsector` | 12, 13, 14 | out: what the floor is |
| `ceilingpic`, `ceilingsector` | 15, 16 | out: what the ceiling is |
| `touchmidtex`, `abovemidtex` | 17, 18 | out: standing on, or above, a 3D mid texture |
| `floatok` | 19 | out, from `TryMove`: the gap is tall enough, only the height is wrong (`p_map.cpp:2356`, `p_map.cpp:2418`) |
| `FromPMove` | 20 | in: treat the mover as a player for the "already overlapping" unblocking rule (`p_map.cpp:1458`) |
| `ceilingline` | 21 | out: the line that set `ceilingz` |
| `stepthing` | 22 | out: the bridge actor a monster may step onto |
| `DoRipping` | 23 | in: the mover is a ripper |
| `portalstep`, `portalgroup` | 24, 25 | out: the move steps up through a sector portal |
| `PushTime` | 27 | in: stamp that limits each pushable to one push per move (`p_map.cpp:1725-1729`) |

### 11.4 What a failed move tells you

`TryMove(newpos, dropoff, missilecheck, tm)` (`actor.zs:831`) returns false and leaves the position
unchanged. The reasons are on the actor:

| Field | Set where | Meaning |
|---|---|---|
| `BlockingMobj` | `p_map.cpp:1428`; reset at `p_map.cpp:1959` when no actor blocked | the actor that blocked, or null |
| `BlockingLine` | `p_map.cpp:929`, `p_map.cpp:997`, `p_map.cpp:1082`, `p_map.cpp:1099` | the line that blocked, or the line that set the floor or ceiling |
| `MovementBlockingLine` | `p_mobj.cpp:2231` | the same, kept from the tic's `P_XYMovement` |
| `BlockingFloor`, `BlockingCeiling` | `p_mobj.cpp:2239-2242`, `p_mobj.cpp:2685`, `p_mobj.cpp:2798` | the sector whose floor or ceiling stopped it |
| `Blocking3DFloor` | `p_map.cpp:1083-1084`, `p_map.cpp:1100-1101` | the 3D floor's control sector |

All five movement fields are cleared at the start of each tick's XY move (`p_mobj.cpp:4337-4343`).

`CheckMove(newpos, flags, tm)` (`actor.zs:832`; `p_map.cpp:2879-2971`) is `TryMove` without the move, the
pickups, the specials or the portal handling. Flags (`constants.zs:545-547`): `PCM_DROPOFF` adds the
dropoff test, `PCM_NOACTORS` and `PCM_NOLINES` ignore that kind of blocker.

---

## 12. Who blocks whom

### 12.1 `PIT_CheckThing` in order (`p_map.cpp:1398-1754`)

`tm.thing` is the mover, `thing` is the other actor. "Pass" means this pair is ignored; "block" means the
move fails.

| # | Test | Result | Lines (`p_map.cpp`) |
|---|---|---|---|
| 1 | Same actor | pass | 1406-1407 |
| 2 | Either has `+THRUACTORS` | pass | 1409-1410 |
| 3 | The two `ThruBits` share a bit and either has `+ALLOWTHRUBITS` | pass | 1412-1413 |
| 4 | The other has none of `+SOLID`, `+SPECIAL`, `+SHOOTABLE`, `+TOUCHY` | pass | 1415-1416 |
| 5 | Boxes do not overlap in the plane | pass | 1418-1420 |
| 6 | Mover has `+THRUSPECIES` and both have the same species | pass | 1422-1423 |
| 7 | Mover is a player, `dmflags3` has `DF3_NO_PLAYER_CLIP` and the other is a friendly player | pass | 1425-1426 (`p_map.cpp:131-136`) |
| 8 | (the pair is now recorded as `BlockingMobj`) | — | 1428 |
| 9 | Other is a solid bridge and the mover is a walking monster: note it as a step | — | 1437-1456 |
| 10 | Mover is a player (or `FromPMove`) already overlapping a solid actor: moving apart is allowed ("unblocking") | — | 1458-1480 |
| 11 | Mover has `+CANPASS` or other is a bridge, and the mover is not a ripping missile: fully above or below → pass. Pickups use a strict comparison. Two `+DONTOVERLAP` actors use the unblocking result instead | pass | 1485-1506 |
| 12 | **`CanCollideWith`**, both ways. Only asked when the other is solid, touchy or has a bump special, **and** the mover is solid, a missile, blasted, `+BLOCKEDBYSOLIDACTORS` or an MBF bouncer | pass if either says no | 1511-1515 |
| 13 | Other is a live, armed or sentient `+TOUCHY` actor and the mover is solid and of another class: the touchy actor dies | pass | 1521-1538 |
| 14 | Other has `+BUMPSPECIAL`: run its special for a player, or a monster or missile if its activation allows, at most once a second | — | 1542-1549 |
| 15 | Mover is a charging skull: call `Slam` | its result | 1553-1558 |
| 16 | Mover is a predicting player: block only on solid versus solid | — | 1561-1568 |
| 17 | Mover is `BLASTED` and the other is a shootable, non-boss monster: shove it and trade damage by `Mass` | block | 1571-1589 |
| 18 | **Mover is a missile** (or a non-solid MBF bouncer): the missile rules below | — | 1591-1722 |
| 19 | Other is `+PUSHABLE` and the mover lacks `+CANNOTPUSH`: `other.Vel.XY += mover.Vel.XY * other.PushFactor`, once per move | — | 1723-1731 |
| 20 | Other is `+SPECIAL`, the mover has `+PICKUP` and reaches it: touch it (`Touch`, pickup) | — | 1737-1744 |
| 21 | Final answer: block if the other is `+SOLID` and not `+NOCLIP`, and the mover is `+SOLID` or `+BLOCKEDBYSOLIDACTORS`; unless unblocking | block or pass | 1732-1734, 1751 |

**The missile rules (row 18), in order.**

| Test | Result | Lines (`p_map.cpp`) |
|---|---|---|
| Other is `+NONSHOOTABLE` | pass | 1594-1597 |
| Other is `+GHOST` and the missile has `+THRUGHOST` | pass | 1599-1602 |
| Missile has `+MTHRUSPECIES` and its shooter has the other's species | pass | 1604-1607 |
| Other is a non-shootable corpse and the missile is a ripper | pass | 1610-1613 |
| The shooter is a player who passes through this player | pass | 1615-1619 |
| Over the other's top, where the top is `ProjectilePassHeight` when positive (or its absolute value under `compat_missileclip` when negative), else `Height`; or under its bottom | pass | 1621-1644 |
| A bouncer that bounces off actors and deals no damage | uses `SpecialMissileHit` and solidity | 1649-1653 |
| **`SpecialMissileHit(victim)`**: 0 → block (the missile is handled), 1 → pass, anything else → carry on | — | 1655-1660 |
| The other is the missile's `target` (its shooter) and no `+HITOWNER` | pass | 1667-1670 |
| Infighting rules say the shooter may not hurt it | block (explodes, no damage) | 1672-1675 |
| Other is not `+SHOOTABLE` | block only if it is `+SOLID` | 1677-1680 |
| Other is `+SPECTRAL` and the missile is not | pass | 1681-1684 |
| Ripper, the other lacks `+DONTRIP`, the rip levels fit, and not a boss protected by `+NOBOSSRIP`: damage once per tic, push it if pushable | pass | 1686-1708 |
| Otherwise: deal the missile damage. A `+THRUREFLECT` reflective actor takes over the missile | block | 1710-1721 |

**Flags and properties named above.**

| Flag | `thingdef_data.cpp` | Flag | `thingdef_data.cpp` |
|---|---|---|---|
| `+SOLID` | 119 | `+SHOOTABLE` | 120 |
| `+SPECIAL` | 118 | `+PICKUP` | 117 |
| `+NOCLIP` | 129 | `+THRUACTORS` | 166 |
| `+THRUSPECIES` | 265 | `+MTHRUSPECIES` | 266 |
| `+THRUGHOST` | 160 | `+GHOST` | 181 |
| `+ALLOWTHRUBITS` | 332 | `+NONSHOOTABLE` | 172 |
| `+PUSHABLE` | 156 | `+CANNOTPUSH` | 159 |
| `+TOUCHY` | 273 | `+BUMPSPECIAL` | 269 |
| `+RIPPER` (`MF2_RIP`) | 155 | `+DONTRIP` | 251 |
| `+NOBOSSRIP` | 264 | `+HITOWNER` | 323 |
| `+SPECTRAL` | 220 | `+DONTOVERLAP` | 185 |
| `+BLOCKEDBYSOLIDACTORS` | 280 | `+NOINTERACTION` | 253 |
| `+REFLECTIVE` | 176 | `+THRUREFLECT` | 300 |

`ThruBits` is a field and property (`actor.zs:100`, `actor.zs:379`); `Species` likewise (`actor.zs:186`,
`actor.zs:367`); `ProjectilePassHeight` likewise (`actor.zs:133`, `actor.zs:331`); `RipperLevel`,
`RipLevelMin`, `RipLevelMax` at `actor.zs:183-185`.

- **`+NOCLIP`** on the mover skips all actor and line tests (`p_map.cpp:1874-1875`) and the fit tests in
  `P_TryMove` (`p_map.cpp:2411`); on the other actor it makes it non-blocking (`p_map.cpp:1733`). It also
  stops line specials from firing (`p_map.cpp:2732`).
- **`NOCLIP2`** is not an actor flag (`grep -n NOCLIP2 src/scripting/thingdef_data.cpp` finds nothing). It
  is the player cheat bit `CF_NOCLIP2`, read at `player.zs:1369`, `p_mobj.cpp:2448` and
  `p_map.cpp:683`.
- **`+NOINTERACTION`** skips collision by skipping the whole movement path (§2 step 4).
- A non-solid mover is never blocked by actors unless it has `+BLOCKEDBYSOLIDACTORS` (row 21). So a
  `-SOLID` hitbox actor passes through everything and only *touches* (rows 13, 14, 19, 20).

### 12.2 The script hooks

Every virtual the collision code calls, with its declaration and every call site. The call sites were
found with `grep -rn 'P_CollidedWith\|P_CanCrossLine\|P_CanCollideWith' src`.

| Virtual | Declared (`actor.zs`) | Called from | Notes |
|---|---|---|---|
| `bool CanCollideWith(Actor other, bool passive)` | 562 | wrapper `p_map.cpp:153-186`; calls at `p_map.cpp:1514` (movement, under the row-12 condition), `p_map.cpp:557` (teleport), `p_map.cpp:2153` (`TestMobjZ`), `p_map.cpp:6980` and `p_map.cpp:7047` (stacks on movers) | Called on the mover with `passive = false`, then on the other with `passive = true`. Either returning false means no collision |
| `void CollidedWith(Actor other, bool passive)` | 559 | wrapper `p_map.cpp:188-205`; calls at `p_map.cpp:2370` (a `TryMove` blocked by an actor), `p_map.cpp:2653` (blocked on the far side of a line portal), `p_map.cpp:2069` (landing on an actor) | Called on both actors. Not called while predicting. **Not called for a pass**, and not for line hits |
| `bool CanCrossLine(Line crossing, Vector3 next)` | 568 | wrapper `p_map.cpp:215-237`; call at `p_map.cpp:1041` | **Only asked when the actor has `+CROSSLINECHECK`** (`thingdef_data.cpp:345`), and only for two-sided lines that did not already block |
| `int SpecialMissileHit(Actor victim)` | 588 | `p_map.cpp:1652`, `p_map.cpp:1655`, `p_map.cpp:3711` | missile versus actor, before damage |
| `int SpecialBounceHit(Actor, Line, readonly<SecPlane>, bool)` | 594 | `p_mobj.cpp:1772`, `p_map.cpp:3618`, `p_map.cpp:3718` | §7.3 |
| `bool SpecialBlastHandling(Actor source, double strength)` | 582 | ZScript, `wadsrc/static/zscript/actors/hexen/blastradius.zs:48` | return false to be immune to `A_Blast` |
| `void Touch(Actor toucher)` | 521 | `p_interaction.cpp:132`, reached from `p_map.cpp:1743` | a `+SPECIAL` actor touched by a `+PICKUP` actor within reach (`p_interaction.cpp:112-119`) |
| `bool CanTouchItem(Inventory item)` | 537 | ZScript, `inventory.zs:845` | let a class refuse pickups |
| `bool Slam(Actor victim)` | 520 | `p_map.cpp:1555` | charging skull hits something |
| `bool Grind(bool items)` | 723 | `p_map.cpp:6893` | being crushed |
| `void FallAndSink(double grav, double oldfloorz)` | 522 | `p_mobj.cpp:2604` | §9.2 |
| `void ApplyKickback(...)` | `wadsrc/static/zscript/actors/interaction.zs:4` | `src/playsim/p_interaction.cpp:1307-1311` | §14.1 |
| `bool PreTeleport(...)`, `void PostTeleport(...)` | 691, 692 | `src/playsim/p_teleport.cpp:174-181`, `p_teleport.cpp:251-255` | veto or follow a `Teleport` |
| `PlayerLandedMakeGruntSound`, `PlayerSquatView` | 1440, 1469 | `p_mobj.cpp:2916-2932` | hard landing |

**Minimal example (a shield wall that stops monsters and their shots, never the player):**

```
class RSWard : Actor
{
    Default { Radius 32; Height 64; +SOLID +SHOOTABLE +NOGRAVITY +DONTTHRUST }

    override bool CanCollideWith(Actor other, bool passive)
    {
        if (other.player) return false;                       // players walk through
        if (other.bMissile && other.target && other.target.player) return false;   // and their shots
        return true;
    }
    override void CollidedWith(Actor other, bool passive)
    {
        if (passive) other.Vel.Z += 4;                         // hop anything that walks into the ward (the walked-into actor gets passive = true, p_map.cpp:199-203)
    }
    States { Spawn: TFOG A -1 Bright; Stop; }
}
```

**Gotchas.**

- `CanCollideWith` runs for every candidate pair that reaches row 12, every substep, for every mover. In
  VR it can also run **from the renderer** (§16.4). Keep it cheap and free of side effects.
- A `-SOLID` actor never reaches row 12 as the "other" unless it is touchy or has a bump special. To get
  callbacks without blocking, make it `+SOLID` and return false from `CanCollideWith` for everything;
  but then `CollidedWith` is not called either. There is no "overlap began" event (see the walls).

### 12.3 Lines

Which flag stops whom (`PIT_CheckLine`, `p_map.cpp:862-1139`; `P_IsBlockedByLine`,
`actorinlines.h:214-242`; flag values `mapdata.zs:175-203`):

| Line | Stops | Lines |
|---|---|---|
| One-sided | everything (missiles and non-missiles) | `p_map.cpp:880-933` |
| `ML_BLOCKING` ("impassable") | every non-missile | `actorinlines.h:219` |
| `ML_BLOCKEVERYTHING` | everything, missiles included | `actorinlines.h:219`, `p_map.cpp:938-948` |
| `ML_BLOCKMONSTERS` | non-missiles without `+NOBLOCKMONST` (the player has that flag, `player.zs:118`) | `actorinlines.h:226-233` |
| `ML2_BLOCKLANDMONSTERS` | the same, non-floaters, MBF21 maps only | `actorinlines.h:232` |
| `ML_BLOCK_PLAYERS` | players and `+BLOCKASPLAYER` actors, **MBF21 maps only** as the code is written | `actorinlines.h:236` |
| `ML_BLOCK_FLOATERS` | `+FLOAT` actors | `actorinlines.h:239` |
| `ML_BLOCKPROJECTILE` | missiles and MBF bouncers | `p_map.cpp:938-948` |
| `ML_RAILING` | raises the passable floor by 32 for non-missiles | `p_map.cpp:943-946`, `p_map.cpp:1057-1069` |
| `ML_3DMIDTEX` | the mid texture is a solid slab: an actor whose centre is below its middle gets it as a ceiling, otherwise as a floor it can stand on | `p_maputl.cpp:257-261`, `src/playsim/p_3dmidtex.cpp:289-327` |
| `ML_3DMIDTEX_IMPASS` | the same, but missiles and MBF bouncers pass | `p_3dmidtex.cpp:291-296` |
| `ML_BLOCKHITSCAN`, `ML_BLOCKUSE`, `ML_BLOCKSIGHT` | not movement: hitscans, use, monster sight | `mapdata.zs:200-202` |

A missile ignores every flag except `BLOCKEVERYTHING` and `BLOCKPROJECTILE`; an actor with
`+BLOCKASPLAYER` (`thingdef_data.cpp:321`) is a missile that also obeys `BLOCK_PLAYERS` and `BLOCKING`
(`p_map.cpp:936-941`).

Beyond flags, a two-sided line limits movement through its opening: `floorz` rises to the higher floor,
`ceilingz` drops to the lower ceiling, `dropoffz` drops to the lower floor (`p_map.cpp:1071-1118`), and
§10.1 decides. `Line.flags` is writable (`mapdata.zs:213`), so a mod can raise or drop a barrier at
runtime. Map-side detail: `20_MAPS_LEVELS.md`.

---

## 13. Placing an actor: which call does what

| Call | Declared | Collision test | Relinks (sector and blockmap) | Updates `floorz` / `ceilingz` | Telefrags | Interpolation | Line portals and specials |
|---|---|---|---|---|---|---|---|
| `TryMove(xy, dropoff, missilecheck, tm)` | `actor.zs:831` | full (§10, §11) | yes | yes | no | kept (the actor is drawn moving) | crosses both (`p_map.cpp:2593-2773`) |
| `CheckMove`, `CheckPosition` | `actor.zs:832`, `actor.zs:763` | full / box only | no move | no | no | — | no |
| `SetOrigin(pos, moving)` | `actor.zs:753`; `p_maputl.cpp:563-571` | **none** | yes | yes (`P_FindFloorCeiling`) | no | kept if `moving` is true; `Prev` reset if false | no |
| `SetXYZ(pos)` | `actor.zs:754`; `actor.h:1555-1562` | none | **no** | no | no | kept | no |
| `SetZ(z)`, `AddZ(dz, moving)` | `actor.zs:846`, `actor.zs:845`; `actor.h:1540-1548` | none | no | no | no | `AddZ(.., false)` also moves `Prev.Z` | no |
| `Warp(dest, ...)` / `A_Warp(ptr, ...)` | `actor.zs:942`, `actor.zs:1251`; `src/playsim/p_things.cpp:703-822` | `P_TestMobjLocation` at the end, unless `WARPF_NOCHECKPOSITION`; on failure the actor is put back | yes | yes | no | reset unless an interpolation flag is given | no specials; ends with a zero-length `P_TryMove` at the spot (`p_things.cpp:816`) |
| `TeleportMove(pos, telefrag, modifyactor)` | `actor.zs:872`; `p_map.cpp:480-612` | actors only: any shootable actor in the box blocks, or is telefragged | yes (through `SetOrigin(pos, false)`) | yes | **yes**, if `telefrag` is true, or the mover has `+TELESTOMP`, or the level lets monsters telefrag; never with `+NOTELESTOMP`; victims with `+NOTELEFRAG` are spared and `+ALWAYSTELEFRAG` victims always die (`p_map.cpp:498`, `p_map.cpp:570-575`) | reset; also sets "do not interpolate the view" (`p_map.cpp:600`) | no |
| `Teleport(pos, angle, flags)` | `actor.zs:794`; `p_teleport.cpp:90-258` | `TeleportMove` without forced telefrag (`p_teleport.cpp:183`) | yes | yes | by the mover's flags only | reset | calls `PreTeleport` / `PostTeleport`; fog, angle, freeze and velocity by `TELF_` flags |

Notes that decide which one to use:

- **`SetXYZ` leaves the actor linked where it was.** The blockmap and sector lists still hold the old
  place, so collisions against it are tested there. Use it only between an `UnlinkFromWorld` and a
  `LinkToWorld` (`actor.zs:841-842`), which is what the engine does (`p_map.cpp:2710-2723`). The
  `02_VEHICLES.md` §3 table says "no collision, no relink"; that is exact.
- **`SetOrigin` does not look for blockers.** The actor can end up inside a wall or another actor. A
  player stuck in a solid actor can still walk out because of the unblocking rule (§12.1 row 10); stuck in
  a wall it cannot.
- **`Teleport` on a player** zeroes velocity and sets `reactiontime` to the freeze time (18 tics by
  default, `player.zs:137`) unless `TELF_KEEPVELOCITY` is given, or both no fog and
  `TELF_KEEPORIENTATION` (`p_teleport.cpp:227-248`). It also sets `resetDoomYaw` when it changes the angle
  (`p_teleport.cpp:195-199`), which is what makes the VR view accept the new yaw (§16.6). `TELF_` flags:
  `constants.zs:1110-1116`.
- **Changing size.** `A_SetSize(newradius, newheight, testpos)` (`actor.zs:1314`;
  `p_actionfunctions.cpp:5062-5095`) unlinks, sets both, relinks. With `testpos` true it then runs
  `P_TestMobjLocation` and **reverts and returns false** if the new box does not fit. On a player pawn it
  also updates `FullHeight`, which the pawn's `Tick` reads (`p_actionfunctions.cpp:5089-5092`,
  `player.zs:150-153`). Writing `Height` directly on a player pawn is overwritten next tic for that
  reason.
- **Scale is not size.** `Scale` (`actor.zs:117`) does not appear in the collision code:
  `grep -n '\bScale\b' src/playsim/p_map.cpp src/playsim/p_maputl.cpp` finds only an unrelated damage
  helper (`p_map.cpp:6451`). A scaled-up monster keeps its box unless the mod calls `A_SetSize`.

**Every `WARPF_` flag** (`constants.zs:522-538`; behaviour in `p_things.cpp:703-822`):

| Flag | Value | Effect |
|---|---|---|
| `WARPF_ABSOLUTEOFFSET` | 0x1 | x and y offsets are world axes, not relative to the angle (`p_things.cpp:730-740`) |
| `WARPF_ABSOLUTEANGLE` | 0x2 | `angle` is absolute, not added to the reference's (`p_things.cpp:719-722`) |
| `WARPF_USECALLERANGLE` | 0x4 | add the caller's angle instead of the reference's (`p_things.cpp:721`) |
| `WARPF_NOCHECKPOSITION` | 0x8 | skip the final fit test (`p_things.cpp:766`) |
| `WARPF_INTERPOLATE` | 0x10 | keep `Prev`: the actor is drawn sliding from the old spot (`p_things.cpp:807-810`) |
| `WARPF_WARPINTERPOLATION` | 0x20 | shift `Prev` by the same amount: keeps the actor's own motion, hides the jump (`p_things.cpp:792-798`) |
| `WARPF_COPYINTERPOLATION` | 0x40 | derive `Prev` from the reference's (`p_things.cpp:799-806`) |
| `WARPF_STOP` | 0x80 | zero the velocity (`p_things.cpp:786-789`) |
| `WARPF_TOFLOOR` | 0x100 | z offset is measured from the floor at the new spot (`p_things.cpp:742-751`) |
| `WARPF_TESTONLY` | 0x200 | test, then put the actor back (`p_things.cpp:768-771`) |
| `WARPF_ABSOLUTEPOSITION` | 0x400 | the offsets are a world position (`p_things.cpp:757-764`) |
| `WARPF_BOB` | 0x800 | add the reference's float-bob offset (`p_things.cpp:812-815`) |
| `WARPF_MOVEPTR` | 0x1000 | move the reference to the caller instead (`p_things.cpp:705-710`) |
| `WARPF_USETID` | 0x2000 | `A_Warp` only: the first argument is a TID (`p_actionfunctions.cpp:3667-3674`) |
| `WARPF_COPYVELOCITY` | 0x4000 | copy the reference's velocity (`p_things.cpp:782-785`) |
| `WARPF_COPYPITCH` | 0x8000 | copy the reference's pitch (`p_things.cpp:776-777`) |

**Minimal example (a blink that cannot land in a wall and does not streak):**

```
bool RSBlink(Actor mo, Vector3 dest)
{
    Vector3 old = mo.Pos;
    mo.SetOrigin(dest, false);                 // relink, new floorz, Prev reset
    if (!mo.TestMobjLocation())                // actor.zs:764: actors, lines, floor and ceiling
    {
        mo.SetOrigin(old, false);
        return false;
    }
    return true;
}
```

`TestMobjLocation` is `actor.zs:764`; it runs `P_CheckPosition` at the current spot with pickups off and
then checks the floor and ceiling (`p_map.cpp:2029-2046`).

---

## 14. Forces

### 14.1 Damage knockback

`P_DamageMobj` calls the ZScript virtual `ApplyKickback` (`p_interaction.cpp:1298-1312`) when all of these
hold: there is an inflictor other than the target; the target is not `+NOCLIP`; the inflictor lacks
`+NODAMAGETHRUST`; the damage flags lack `DMG_THRUSTLESS`; the target lacks `+DONTTHRUST`; and a player
source lacks `+NODAMAGETHRUST`. Flags: `+DONTTHRUST` is `thingdef_data.cpp:297`, `+NODAMAGETHRUST`
(`MF2_NODMGTHRUST`) is `thingdef_data.cpp:162`.

`ApplyKickback` (`interaction.zs:4-76`):

1. `kickback` = the inflictor's `ProjectileKickback` if set; else the game default (`gameinfo.defKickback`,
   `src/gamedata/gi.h:159`) when the source is not a player with a ready weapon; else
   `source.player.ReadyWeapon.Kickback` (`interaction.zs:10-15`). Then times the skill's kickback factor
   (`interaction.zs:17`). **The offhand weapon's `Kickback` is never read**: the line reads `ReadyWeapon`
   only.
2. Direction: the given angle with `DMG_USEANGLE`, else from the origin to the target, random if they are
   at the same spot (`interaction.zs:20-36`).
3. **`thrust = clamp(damage * 0.125 * kickback / Mass, 0, 32)`** (10 instead of 32 for damage type `MDK`);
   with `Mass` 0 the thrust is the maximum; below 0.01 it is dropped (`interaction.zs:38-45`).
4. "Fall forwards": a killing hit of under 40 damage from more than 64 below, half the time, reverses the
   direction and quadruples it (`interaction.zs:47-60`).
5. `Thrust(thrust, ang)` (`interaction.zs:73`).

Because it is a virtual, a mod's actor class can override it: scale it, redirect it, or add
`player.keepmomentum = true` so a grounded player actually slides (§8).

### 14.2 Explosions, blasts, recoil, quakes

| Source | Formula | Lines |
|---|---|---|
| `A_Explode` / `RadiusAttack` | For each actor in range and in sight: `thrust = points * 0.5 / Mass` (`points` is the falloff damage), scaled by `1 / splashfactor` for the shooter itself when that cvar has been changed; `Thrust` away from the blast; and `Vel.Z += (target.Center - blast.Z) * thrust * 0.5` (0.8 for the shooter). Skipped with `RADF_THRUSTLESS`, `+DONTTHRUST` on the target or `+NODAMAGETHRUST` on the blast or source. `RADF_CIRCULARTHRUST` pushes along the 3D direction instead. This is **in addition** to the kickback of the damage itself | `p_map.cpp:6614-6659`, `p_map.cpp:6324-6331`; flags mapped at `wadsrc/static/zscript/actors/attacks.zs:735-744` |
| `A_RadiusThrust(force, distance, flags, fullthrustdistance, species)` | the same thrust with no damage; marks non-players `BLASTED` | `attacks.zs:771-789`, `p_map.cpp:6606-6607` |
| `A_Blast(flags, strength, radius, speed, ...)` | Every valid actor within `radius`: **`Vel.XY` is set** to `speed` directly away; `Vel.Z = 1000 / Mass` (8 for missiles); non-players become `BLASTED`. `SpecialBlastHandling` can refuse | `blastradius.zs:46-94`, `blastradius.zs:104-160` |
| `BLASTED` actors | hitting a monster shoves it and both take damage from `Mass`; hitting a wall costs `Mass / 32` | `p_map.cpp:1571-1589`, `p_map.cpp:923-926`, `p_map.cpp:2847-2850` |
| `A_Recoil(xyvel)` | thrust opposite the facing (or the weapon hand's angle from a weapon state in VR) | `p_actionfunctions.cpp:1285-1310` |
| Earthquake (`A_Quake`, `A_QuakeEx`) | Each tic, actors on the floor inside the damage radius get `Vel.X += intensity.X * cos(a) * mul * falloff`, `Vel.Y += intensity.Y * sin(a) * mul * falloff`, with `a` a random angle. Skipped with `+DONTTHRUST`. Players only, unless `QF_AFFECTACTORS`. On a default-settings player the momentum kill removes it before the pawn moves (§8), so it only shakes | `src/playsim/mapthinkers/a_quake.cpp:130-157`, `a_quake.cpp:180-212` |
| `+PUSHABLE` | `Vel.XY += pusher.Vel.XY * PushFactor`, once per push stamp; `+CANNOTPUSH` on the pusher prevents it | `p_map.cpp:1723-1731` |

**Where `Mass` matters:** kickback (÷), explosion thrust (÷), `A_Blast` lift (÷), `BLASTED` collision
damage, sink speed in water (§9.6), who can be pushed up by a floor (§10.4), and the rest speed of MBF
bouncers (§7.3). It does not appear in `P_XYMovement`, gravity or friction.

### 14.3 Wind, currents, pushers, conveyors

All three "area forces" only move actors with **`+WINDTHRUST`** (`thingdef_data.cpp:149`). `PlayerPawn`
has it (`player.zs:116`); a plain monster does not.

| Force | Rule | Lines |
|---|---|---|
| Heretic wind sectors (specials 40 to 51) | `Thrust` east, north, south or west by 5/32, 10/32 or 25/32 per tic, when `waterlevel < 2` and not `+NOCLIP` | `p_mobj.cpp:2068-2086` |
| `Sector_SetWind(tag, amount, angle)` | `Vel += push / 128` in the air; half on the ground; none under the water line of a deep-water sector | `p_lnspec.cpp:2250-2258`; `src/playsim/mapthinkers/a_pusher.cpp:255-284`, `a_pusher.cpp:306`; `src/playsim/mapthinkers/a_pusher.h:12` |
| `Sector_SetCurrent(tag, amount, angle)` | `Vel += push / 128` on the ground or under water; none in the air | `p_lnspec.cpp:2260-2268`; `a_pusher.cpp:285-306` |
| `PointPusher` / `PointPuller` actors | every actor in sight within the radius: `Thrust` away (or toward) by `(magnitude - dist / 2) / 256` | `wadsrc/static/zscript/actors/shared/sharedmisc.zs:93`, `sharedmisc.zs:104`; `a_pusher.cpp:195-240` |

All pushers need the sector's `SECF_PUSH` flag and the server cvar `var_pushers` (`a_pusher.cpp:165-174`;
`src/g_cvars.cpp:49`). `Sector_SetWind` and `Sector_SetCurrent` create the pusher if none exists
(`a_pusher.cpp:316-360`), so a mod can call them through `Level.ExecuteSpecial` on a tagged sector. They
do not set the flag (`a_pusher.cpp:121-140`): the mod must also set `SECF_PUSH` in `Sector.Flags`
(`mapdata.zs:453`, `mapdata.zs:479`) or the pusher does nothing.
`PointPush_SetForce` is a stub that returns false (`p_lnspec.cpp:2386-2390`).
**On the player with default cvars:** a pusher is a plain thinker in `STAT_DEFAULT` (`DPusher` sets no other,
`a_pusher.h:5`; `dthinker.h:99`), so it adds its push after the pawn has moved, and on the ground the next
`MovePlayer` kill removes it (§8). Currents and ground wind therefore do not move a standing player on a
normal-friction floor. Wind in the air and currents on a swimming player do, because the kill needs `onground`.

**Conveyors.** A carrying scroller adds its `dx, dy` to `Level.Scrolls[sector]` and marks the actors it
may affect (`src/playsim/mapthinkers/a_scroll.cpp:219-240`). `AActor::Tick` sums the scroll of every
touched sector whose floor the actor is on (or whose water it is in) (`p_mobj.cpp:4170-4269`), averages it
across sectors (`p_mobj.cpp:4274-4284`), and passes it to `P_XYMovement`, which multiplies it by
`CARRYFACTOR = 3/32` (`src/playsim/p_spec.h:74`), adds it to `Vel`, and moves by it
(`p_mobj.cpp:2117-2130`). A carried actor always slides along walls (`p_mobj.cpp:2054`,
`p_mobj.cpp:2254`). `+NOGRAVITY` actors are not carried outside deep water (`p_mobj.cpp:4245-4248`), nor
`+NOCLIP` ones (`p_mobj.cpp:4151`).
The carry reaches the scroll's speed only through velocity built up over tics: the move is `Vel + scroll * 3/32`,
which settles at `scroll` under `ORIG_FRICTION`. On a grounded default-settings player the kill empties `Vel`
every tic, so by arithmetic the player is carried at `scroll * 3/32`, about a tenth of what a monster gets
(confirm on device).

`Scroll_Floor(tag, x, y, type)`: type 0 scrolls the texture only, 1 carries only, 2 does both
(`p_lnspec.cpp:2351-2374`). Who a scroller carries is its `m_Affect` mask: static objects 2, players 4,
monsters 8 (`src/playsim/mapthinkers/a_scroll.h:5-9`, `a_scroll.cpp:225-236`). Map-side detail:
`20_MAPS_LEVELS.md`.

**What moves riders and what does not.**

| Mover | Carries actors on it? |
|---|---|
| Floor going up or down (lift) | yes, vertically (§10.4) |
| Carrying floor scroller | yes, horizontally, by adding velocity (a grounded default-settings player at about 3/32 speed) |
| Texture-only scroller | no |
| Wind, current, point pusher | pushes `+WINDTHRUST` actors only; not a grounded default-settings player |
| Another actor underneath | no (§10.3) |
| Polyobject | **no.** A moving polyobject thrusts solid actors its lines run into, by 1 to 4 units per tic along the line normal, and crushes if it is a crusher (`src/playsim/po_man.cpp:752-798`, `po_man.cpp:1077-1140`). It has no floor, so there is nothing to stand on |

---

## 15. Interpolation: how motion looks between tics

- **Position.** At the top of every tic, before players think, every actor gets `Prev = Pos` and
  `PrevAngles = Angles` (`p_tick.cpp:152-162`, `actorinlines.h:29-35`). Each rendered frame draws the
  actor at `Prev + frac * (Pos - Prev)` (`actor.h:1488-1492`, used at `hw_sprites.cpp:829`). So **anything
  that changes `Pos` during the tic is drawn as a smooth move**, however it was changed: velocity,
  `TryMove`, `SetOrigin(.., true)`, a lift.
- **Why teleported actors streak.** A move that should be a cut is drawn as a one-tic slide across the
  map unless `Prev` is reset. `SetOrigin(pos, false)` resets it (`p_maputl.cpp:570`). `TeleportMove` and
  `Teleport` go through that (`p_map.cpp:584`). `Warp` resets it unless told otherwise
  (`p_things.cpp:807-810`). `SetXYZ` and a bare `SetOrigin(pos, true)` do not. After any cut, call
  `ClearInterpolation()` (`actor.zs:734`), or write `Prev` yourself (`actor.zs:99`).
- **`+DONTINTERPOLATE`** (`RF_DONTINTERPOLATE`, `thingdef_data.cpp:378`; `actor.h:490`) draws the actor at
  `Pos` always (`actor.h:1490`): it visibly steps at 35 Hz.
- **Angles.** A sprite or model uses interpolated angles only with `+INTERPOLATEANGLES`
  (`thingdef_data.cpp:377`; `hw_sprites.cpp:917-920`). Without it a turning model snaps 35 times a second.
  The model-side link is `12_MODEL_LOOKS.md` §9.1.
- **Render-only offsets are not interpolated.** Float bob is computed per frame and is smooth
  (`hw_sprites.cpp:946-950`). `12_MODEL_LOOKS.md` §15 covers the others.
- **Frames with no tic.** When the game is paused or the tic did not advance, `r_NoInterpolate` forces
  `frac = 1` (`p_tick.cpp:86`, `p_tick.cpp:149`, `src/rendering/hwrenderer/hw_entrypoint.cpp:361-362`).
- **The camera** is interpolated separately, between the view position of the last tic and this one
  (`src/rendering/r_utility.cpp:983-987`, `r_utility.cpp:1057`, `r_utility.cpp:581`). A teleport sets
  `RF_NOINTERPOLATEVIEW` on the actor so the view cuts (`p_map.cpp:600`, `r_utility.cpp:1117-1122`).
- **In a headset** the display runs at 72 to 90 Hz against 35 tics, so roughly every second or third
  frame is an in-between drawn only from `Prev` and `Pos`. An actor that skips interpolation, or a model
  without `+INTERPOLATEANGLES`, is where judder shows first. `02_VEHICLES.md` §3 has the working rule for
  script-driven parts.

**Minimal example (carry a prop each tic without judder or streaks):**

```
// in the carrier's Tick or a WorldTick handler
prop.SetOrigin(carrier.Pos + ofs, true);     // true: keep Prev, so it interpolates
prop.Angle = carrier.Angle;                  // prop class has +INTERPOLATEANGLES

// on pickup, drop, respawn: a cut
prop.SetOrigin(newpos, false);               // false: Prev = Pos
```

---

## 16. The VR player

This section traces the Quest build. The engine side is `hw_openxrdevice.cpp` (compiled for Quest,
`mobile/Android_src.mk:281`; the build defines `USE_OPENXR`, `Android_src.mk:15`). The input side is the
wrapper (`Android_src.mk:558-562`). The PC SteamVR path (`src/rendering/gl/stereo3d/gl_openvr.cpp`) is
only built with `USE_OPENVR` on Windows (`src/CMakeLists.txt:420-421`) and differs in places noted below.

### 16.1 Exactly how a VR player's movement differs from a flat player's

| # | Difference | Where |
|---|---|---|
| 1 | Forward, back, strafe, turn and look **keys do nothing**; movement input is the offhand stick | `g_game.cpp:722-764`, `g_game.cpp:834-843` |
| 2 | The stick is filtered: 0.1 dead zone and a power-2.2 curve on the stick's length, then a 0.05 cut-off | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:241-250`; `hw_vrmodes.cpp:480-502` |
| 3 | With `vr_move_use_offhand`, the stick vector is rotated by the offhand controller's yaw relative to the head | `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:197-201`, `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:254-257` |
| 4 | Walk and run scales come from `vr_move_speed` and `vr_run_multiplier` (this applies to flat play on this engine too) | `g_game.cpp:279-293` |
| 5 | `vr_teleport` on: the stick moves nothing; pushing it forward aims, and releasing it moves the pawn to the aimed floor point with one `P_XYMovement` call from the renderer | `g_game.cpp:844-847`; `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:230-236`; `hw_openxrdevice.cpp:612-651` |
| 6 | Yaw: the head's yaw change, plus snap or smooth turn, is fed as view-angle input every frame and reaches the pawn through `cmd.yaw` | `hw_openxrdevice.cpp:705-717`; `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:218`; `g_game.cpp:875`; `player.zs:1363` |
| 7 | Pitch likewise from the head | `hw_openxrdevice.cpp:719-733` |
| 8 | **Room-scale:** the pawn is moved by the head's displacement once per rendered frame | `hw_openxrdevice.cpp:665-687` |
| 9 | **Head-height crouch** when `vr_crouch_use_button` is false: `crouchfactor` follows the headset | `hw_openxrdevice.cpp:574-583` |
| 10 | A 180-degree turn is instant | `player.zs:1349-1354` |
| 11 | The melee "lunge" (`bJustAttacked` auto-forward) is off unless `vanilla_melee_attack` | `player.zs:1753-1759` |
| 12 | `A_Recoil` from a weapon state pushes against the weapon hand's angle, not the pawn's | `p_actionfunctions.cpp:1298-1310` |

Not differences, although often assumed: the momentum kill and the `vr_recoil` gates. They test cvars, not
VR mode (§1 fact 5, §8).

### 16.2 The stick, traced

1. The wrapper reads the offhand stick, computes its length, applies `nonLinearFilter` to the length and
   rescales x and y by it (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:241-245`). The
   filter is zero inside ±0.1, then `((v - 0.1) / 0.9) ^ 2.2` (`hw_vrmodes.cpp:480-502`).
2. If `|x| + |y| <= 0.05` both are zeroed (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:247-250`).
3. The vector is rotated by `controllerYawHeading`, which is the offhand yaw minus the head yaw when
   `vr_move_use_offhand`, else 0
   (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:197-201`,
   `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:253-257`).
4. `VR_GetMove` hands the two numbers to the engine
   (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:210-221`).
5. `G_BuildTiccmd` multiplies them by `forwardmove[speed]` and `sidemove[speed]` (`g_game.cpp:834-843`).

The curve is steep: by arithmetic, half stick gives `(0.4/0.9)^2.2 = 0.17` of full input. A mod that reads
`cmd.forwardmove` for a "flick" gesture sees that curve, not the raw stick. The full control map is in
`21_INPUT.md`.

`VR_GetMove` also returns an "up" value. On Quest it is a global that is only ever set to zero
(`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:215`,
`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:233`), and `G_BuildTiccmd` discards it anyway
(`g_game.cpp:838-839`). There is no VR vertical axis.

### 16.3 Head-height crouch

With `vr_crouch_use_button` **false** (the default is true, `hw_vrmodes.cpp:122`), every rendered frame in
a level with no menu open the renderer writes `player->crouching = 10` and
`player->crouchfactor = headHeightInMapUnits / defaultViewHeight` (`hw_openxrdevice.cpp:574-579`). The
head height is `(hmdPosition.y + vr_height_adjust) * vr_vunits_per_meter / pixelstretch`
(`hw_openxrdevice.cpp:151-155`). Consequences, all from playsim code that reads `crouchfactor`:

- `CheckCrouch` sees the sentinel 10 and calls `CrouchMove(0)`, which **does not clamp** (the clamp is
  only for non-zero direction, `player.zs:1177-1180`). `crouchfactor` can be above 1 (a tall user, or
  `vr_height_adjust`) or far below 0.5 (lying down).
- The collision height follows the head: `Height = FullHeight * crouchfactor` every tic
  (`player.zs:150-153`). A VR player who ducks really is shorter, and one who is taller than the view
  height has a taller box.
- Below 0.75: the 30 cap switches on (`p_mobj.cpp:2096-2097`), stick speed scales down to a floor of 0.5
  (`player.zs:1418-1424`), the jump button only tries to stand (`player.zs:1520-1524`), and the crouch
  sprite is used (`p_user.cpp:1043`).
- When the cvar is turned back on, the renderer un-crouches the player (`hw_openxrdevice.cpp:580-583`).

With the cvar true, physical ducking is only an eye-height change in the renderer
(`hw_openxrdevice.cpp:219`) and the collision box stays full height; the button crouch works as in flat
play. The wrapper sends the crouch button as a key event
(`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:383-387`; the bind is in `21_INPUT.md`).

### 16.4 Room-scale: the renderer moves the pawn

Per rendered frame, in a level with no menu open (`hw_openxrdevice.cpp:568-571`):

1. The wrapper has stored the head's position change since the last frame, in metres
   (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:197-208`, fed from
   `QuestZDoom:Projects/Android/jni/QzDoom/TBXR_Common.cpp:1928`), and rotated it into the game's yaw
   (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:211-215`).
2. The engine saves `Vel`, sets `Vel = (hmd_side, hmd_forward) * vr_vunits_per_meter` with Z 0, notes
   whether the pawn was within 2 of the floor and its Z, and calls `P_XYMovement(player->mo, (0,0))`
   (`hw_openxrdevice.cpp:669-676`).
3. If the pawn was on the ground and its Z did not go down, `Z = floorz`; otherwise Z is put back. Then
   `Vel` is restored (`hw_openxrdevice.cpp:678-687`).

`player` here is the **camera's** player (`hw_openxrdevice.cpp:551`).

**What that call does, because it is the ordinary `P_XYMovement` (§4 to §7, §10 to §12):**

- It is a full collision move: walls block and the pawn slides (`+SLIDESONWALLS`), steps up to
  `MaxStepHeight` are taken, and dropoffs are allowed.
- It crosses walk-over line specials (`p_map.cpp:2732-2773`), picks up items (`p_map.cpp:1737-1744`),
  pushes `+PUSHABLE` actors, sets off `+TOUCHY` and bump specials, and calls `CanCollideWith`,
  `CollidedWith` and `CanCrossLine` on the actors and the pawn (§12.2). **All of that can happen from the
  render thread's frame, between tics, at the display rate.** A mod's override of those virtuals must not
  assume it runs once per tic, or only inside the playsim. That is single player, and netgame frames drawn with
  no prediction outstanding. On a frame drawn while the pawn is predicted, `P_PredictPlayer` has cleared
  `+PICKUP` and `+CANPUSHWALLS` and set `CF_PREDICTING` (`p_user.cpp:1522-1525`), so there are no pickups,
  specials or touches (`p_map.cpp:1561-1568`, `p_map.cpp:2745-2748`, `p_map.cpp:2776-2780`); `CanCollideWith`
  is still asked (`p_map.cpp:1511-1515`).
- Its friction block also runs: the pawn's `Vel` is restored afterwards, but the bob velocity
  `player.Vel` is multiplied by `ORIG_FRICTION` once per head-moving frame (`p_mobj.cpp:2540-2544`), and
  when the head moves slower than the stop speed with no stick input the pawn is sent to its idle state
  (`p_mobj.cpp:2497-2507`).
- The 30 cap and the 7.5 water cap apply to the head's velocity under the same conditions as §6.
- Step 3 means: by code reading (confirm on device), leaning or stepping physically **off a ledge snaps
  the pawn down to the lower floor in that frame**, without falling, since the pawn "was on the ground"
  and its Z did not rise. Stepping up a stair snaps it up the same way.
- A blocked head move is simply lost. The pawn stays; the view does not follow the head into the wall,
  because the view position is the pawn's (below).

**How the head move reaches the picture.** The frame's view position is built from the pawn's position
and `viewz` and then interpolated between the last tic's and this tic's value (`r_utility.cpp:1023`,
`r_utility.cpp:1057`, `r_utility.cpp:581`). The room-scale move for a frame happens in `vrmode->SetUp()`,
which runs **after** `R_SetupFrame` in the same frame (`hw_entrypoint.cpp:117`, `hw_entrypoint.cpp:143`).
The per-eye shift adds only the eye separation and the head's height (`hw_openxrdevice.cpp:201-225`). So,
by code reading (confirm on device): horizontal head motion shows up one frame late and through the tic
interpolation, not one-to-one per frame. Vertical head motion is direct.

**A mod cannot read, scale or switch this off.** The block has no cvar test
(`hw_openxrdevice.cpp:665-687`), the two inputs are wrapper globals with no script field, and a search of
`wadsrc/static/zscript` for `positional` finds nothing. See the walls.

**Head height does not move the pawn's Z.** Only X and Y are fed (`hw_openxrdevice.cpp:673`).
`04_FLIGHT_6DOF.md` §5.3 covers the consequences for flight.

### 16.5 What a mod that writes `vel` or position on the player must know

Re-verified against both trees. The wrapper has no code that touches momentum or recoil: a search of
`QuestZDoom:Projects/Android/jni/QzDoom` for `momentum`, `vr_recoil` and `P_XYMovement` finds nothing.
Both traps live in the engine tree only.

1. **Trap 1, the momentum kill** (`09_MOVEMENT.md` §0): confirmed at `player.zs:1374-1379`. Exact
   conditions: `vr_momentum` false, `keepmomentum` false, `onground`, and `GetFriction()` returning
   exactly `ORIG_FRICTION`. It does not run on ice or mud, with an actor `Friction` other than 1, in the air,
   while `reactiontime` is non-zero (`player.zs:1367`), or while a menu is open (`player.zs:1626`).
   `keepmomentum` is not in the player's save data (`p_user.cpp:1809-1812` lists its neighbours; a search
   of `p_user.cpp` for `keepmomentum` finds only the field export at `p_user.cpp:1915`), so re-assert it
   each tic rather than once. `vr_kill_momentum` is a different, dead cvar: its only reader is inside
   `#if 0` (`hw_vrmodes.cpp:91`; `gl_openvr.cpp:2469-2470`).
2. **Trap 2, `A_ChangeVelocity`** (`09_MOVEMENT.md` §0): confirmed at `actions.zs:75-77`, with the
   refinement in §8: the gate is on the *caller's* player. `A_Recoil` has the same gate
   (`p_actionfunctions.cpp:1290-1296`).
3. **`Speed` on the pawn is rewritten every tic** (§3.5).
4. **`Thrust` on Quest has no hidden angle.** `AActor::Thrust` adds `ThrustAngleOffset`
   (`actor.h:1607-1613`). On the Quest build its only writer is inside `#if 0`
   (`hw_openxrdevice.cpp:653-664`), and an actor starts as a copy of its class defaults
   (`src/common/objects/dobjtype.cpp:426-433`), whose native part is zeroed for `Actor` and copied down to
   every subclass (`src/gamedata/info.cpp:483-496`). The live writer is the PC SteamVR path
   (`gl_openvr.cpp:2605-2609`). So `09_MOVEMENT.md` §3.2's warning applies to PC SteamVR only (Conflicts, C6).
5. **The renderer adds head motion to whatever position you set** (§16.4). A mod that pins the pawn (a
   seat, a rope hang, a cutscene) and re-sets the position each tic will see the pawn drift by the head's
   movement between tics and be pulled back at 35 Hz.
6. **Write position with `SetOrigin`, not `SetXYZ`** (§13), and reset interpolation on a cut (§15). For
   the player also expect one frame of view interpolation unless the teleport path is used.
7. **Changing the pawn's angle from script** works for yaw through `A_SetAngle`, which sets
   `resetDoomYaw` (`p_mobj.cpp:3695-3721`); a bare `Angle = x` does not, and the VR view keeps its own
   yaw until something resets it (§16.6).
8. **On the first tic after a map load or a save load no frame has rendered.** `PlayInVR` is false until
   the first `VRMode::SetUp` (`hw_vrmodes.cpp:432-437`), and the head-height crouch has not been written.
   Code in `PlayerThink` that branches on either sees flat-screen values for that tic.

### 16.6 Snap turn and `resetDoomYaw`

- **Snap turn** (`vr_snapTurn`, default 45, `hw_vrmodes.cpp:115`): with a value above 10 the dominant
  stick past 0.6 adds or subtracts that many degrees once per push; at 10 or below it turns smoothly by
  `vr_snapTurn * filter(stick)` per frame
  (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:263-303`). The total is added to the head
  yaw the engine receives (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:218`).
- **The view yaw is its own variable.** The renderer keeps `doomYaw`, adds the head's yaw change to it
  each frame, and draws with it (`hw_openxrdevice.cpp:737-751`). It is re-read from the camera actor's
  `Angle` only when the global `resetDoomYaw` is set (`hw_openxrdevice.cpp:554-558`).
- `resetDoomYaw` is set by: a snap turn (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:278`,
  `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:288`); a teleport that changes the angle
  (`p_teleport.cpp:198`); crossing a line portal as the camera (`p_map.cpp:2694`); `SetAngle` /
  `A_SetAngle` on a player (`p_mobj.cpp:3717-3720`); a menu, console, pause or non-level state, and the
  per-player field `player.resetDoomYaw` (`hw_openxrdevice.cpp:559-566`).
- The per-player field is writable from script (`player.zs:3060`), is cleared at the top of every
  `MovePlayer` (`player.zs:1344`), and is what stock melee code sets after turning the player
  (for example `wadsrc/static/zscript/actors/doom/weaponfist.zs:85`). A mod that turns the pawn by writing
  `Angle` should set `player.resetDoomYaw = true` in the same tic.

---

## 17. Netplay and save games

- **Everything in §2 to §14 is playsim and runs identically on every machine.** Velocity writes from
  play-scope code are safe as long as the inputs are synced (`22_NETPLAY_SYNC.md` "Ten rules").
- **Everything the VR renderer does to the pawn is local**: the room-scale move, the VR teleport move and
  the head-height `crouchfactor` (§16.3, §16.4). No other machine runs them. In single player this is
  harmless: there is one machine and no prediction (`P_PredictPlayer` returns unless `netgame`,
  `p_user.cpp:1486-1496`). In a netgame the owner's pawn is saved before prediction and restored after
  (`p_user.cpp:1505-1513`), so writes made on a frame drawn while predicting are undone on the owner's
  machine before the next real tic. Prediction is skipped when no tic is unconfirmed (`gametic == maketic`,
  `p_user.cpp:1498-1503`); writes made on those frames stay, on the owner's machine only. They never exist on
  the others.
- **`keepmomentum` is not restored after prediction.** `player_t::CopyFrom` copies named fields, and
  `keepmomentum` is not one of them (`p_user.cpp:279-376`). A predicted `MovePlayer` that clears it
  (`player.zs:1385-1388`) leaves it cleared for the owner's next real tic. By code reading, the owner's
  machine can then apply the kill a tic before the other machines do. Setting it before `Super.MovePlayer()`
  in a `MovePlayer` override, as in §3.5, re-asserts it in the real tic too. `22_NETPLAY_SYNC.md` §7.3, §7.4 and §8 state this in full; this report does
  not repeat it.
- **Prediction re-runs player movement.** `PlayerThink` and the pawn's `Tick` run extra times with
  `CF_PREDICTING` set. The movement code checks the bit to skip side effects (`p_map.cpp:1518`,
  `p_map.cpp:1561-1568`, `p_map.cpp:2745-2748`, `p_map.cpp:2776-2780`, `p_mobj.cpp:4453-4456`). A mod's
  `MovePlayer` or `CheckJump` override must do the same for sounds, spawns and inventory changes.
- **`level.gravity`, `level.aircontrol`, `level.airfriction`, sector friction and sector gravity are
  shared world state.** Write them only from synced play code.
- **User cvars that change physics per machine:** `vr_momentum`, `vr_recoil`, `vr_move_speed`,
  `vr_run_multiplier`, `vr_teleport`, `vr_crouch_use_button`. All are plain archived cvars
  (`hw_vrmodes.cpp:105-122`, `hw_vrmodes.cpp:153-160`, `p_actionfunctions.cpp:90`), not server cvars, and
  `MovePlayer` reads `vr_momentum` in play code for every player on each machine (`player.zs:1374`). Two
  machines with different `vr_momentum` values compute different positions for the same player. By code
  reading that is a desync source in a stock netgame; `22_NETPLAY_SYNC.md` §3.6 lists the machine-local values play code
  reads, and `24_CVARS.md` has the cvar classes.
- **Saves.** Position, velocity, flags, `Gravity`, `Friction`, sizes and the bounce fields are ordinary
  actor fields; whether a given field is written to a save is in `23_SAVEGAMES.md`. Two things from this
  report: `keepmomentum` is not saved (§16.5 item 1), and after a load the first tic runs before any frame
  (§16.5 item 8).

---

## 18. Quest standalone cost (from the code, not measured)

| Thing | Cost driver | Label |
|---|---|---|
| An actor at rest on the floor | No `P_XYMovement` work past the zero-move return (`p_mobj.cpp:2132-2151`) and no `P_ZMovement` (§2 step 18). The tick still runs steps 1 to 14 and 20 to 24 | S |
| A moving actor | One `P_TryMove` per substep; each is a blockmap scan of actors and lines in the box (`p_map.cpp:1892`, `p_map.cpp:1965`) plus a relink on success (`p_map.cpp:2709-2723`) | S each, M in hundreds |
| A fast actor | substeps = `1 + speed / (radius - 1)` (§6) | M |
| A large-radius actor | blocks covered grow with the square of the radius; every relink touches all of them (`p_maputl.cpp:520-556`) | M |
| `+NOINTERACTION` actor | position add and relink only (`p_mobj.cpp:3988-3996`) | S; the cheapest moving actor |
| `CanCollideWith` / `CollidedWith` overrides | a VM call per candidate pair per substep (`p_map.cpp:162-184`) | S each; M when many actors carry overrides |
| A VR player | the tic's movement, plus one extra `P_XYMovement` per rendered frame (72 to 90 per second) when the head moves (`hw_openxrdevice.cpp:676`) | S; fixed, not mod-controlled |
| `A_Blast` | iterates every actor in the level (`blastradius.zs:122-124`) | M per call |
| Earthquake with `QF_AFFECTACTORS` | a blockmap scan of the damage radius every tic (`a_quake.cpp:132-146`) | S to M |
| Carrying scrollers | per-tic sum over every touched sector for every marked actor (`p_mobj.cpp:4151-4285`) | S |

---

## The walls (what needs an engine change)

Side doors searched for each row: other natives in `actor.zs`, line specials through
`Level.ExecuteSpecial`, console commands, and cvars.

| # | Wall | Missing piece | Best stock workaround |
|---|---|---|---|
| W1 | Any collision shape but an upright box | The three overlap tests read only `radius` and `Height` (`p_map.cpp:1418-1420`, `p_map.cpp:1501`, `p_map.cpp:867`) | Several small box actors; or no hitbox and script traces (`01_MELEE.md` §3.4) |
| W2 | Change the friction, stop-speed or air-drag code | Native body, no virtual (`p_mobj.cpp:2433-2555`) | `+NOFRICTION` and do your own drag in script; actor `Friction`; sector friction |
| W3 | Change the substep, slide or step-up algorithm | `P_XYMovement`, `P_TryMove`, `FSlide::SlideMove` are native, no virtual (`p_mobj.cpp:2051`, `p_map.cpp:2343`, `p_map.cpp:3238`) | Flags and properties (§7, §10); or move the actor yourself with `TryMove` and `+NOINTERACTION`-style manual stepping |
| W4 | A terminal velocity | No such line in `P_ZMovement` (`p_mobj.cpp:2586-2837`) | Clamp `Vel.Z` in a `FallAndSink` override |
| W5 | An "overlap started / ended" event for non-blocking actors | `CollidedWith` is only called on a blocked move or a landing (`p_map.cpp:2370`, `p_map.cpp:2653`, `p_map.cpp:2069`) | Poll with `BlockThingsIterator` each tic; `+SPECIAL` with a `Touch` override for pickup-style triggers (needs `+PICKUP` on the toucher) |
| W6 | Riders carried by another actor, or by a polyobject | Nothing in `AActor::Tick` adds a supporting actor's movement (`p_mobj.cpp:4366-4440`); polyobjects only thrust (`po_man.cpp:752-798`) | Move riders in script each tic (§10.3) |
| W7 | Collision that follows `Scale` | Collision never reads `Scale` (§13) | `A_SetSize` when you scale |
| W8 | Read the head's per-frame displacement, or scale or disable room-scale pawn movement | The block is unconditional and its inputs are wrapper globals (`hw_openxrdevice.cpp:665-687`; `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:211-215`). `HmdPosition` gives the head's tracking-space position per frame, not what was applied to the pawn | Difference `HmdPosition` between tics for an estimate (baseline §1b); re-seat the pawn each tic and accept the 35 Hz correction. To switch it off (HACK): the block runs only for the camera's player (`hw_openxrdevice.cpp:550`, `hw_openxrdevice.cpp:568-570`; the view is rendered from `player->camera`, `hw_entrypoint.cpp:421`), and `player.camera` is writable (`player.zs:3110`). With the camera on a non-player actor the pawn is not moved by the head, but the same block's hand-aim and head-crouch writes stop too, and the view is drawn from that actor |
| W9 | A vertical input axis in VR | `VR_GetMove`'s "up" is always zero and is discarded (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:215`, `g_game.cpp:838-839`) | A bound button pair for `+moveup` / `+movedown` (`g_game.cpp:741-744`), or read a hand pose (`04_FLIGHT_6DOF.md` §4) |
| W10 | Make `A_ChangeVelocity` / `A_Recoil` work on the player without the user's `vr_recoil` | The gate is in the stock function bodies (`actions.zs:75-77`, `p_actionfunctions.cpp:1290-1296`); `vr_recoil` is a user cvar a mod should not write (`24_CVARS.md`) | Write `Vel` directly and set `keepmomentum` |
| W11 | Room-scale movement, VR teleport and head crouch that stay in sync in a netgame | Applied by the renderer on one machine (`hw_openxrdevice.cpp:574-579`, `hw_openxrdevice.cpp:634-649`, `hw_openxrdevice.cpp:665-687`) | None from a mod (`22_NETPLAY_SYNC.md` walls table) |
| W12 | Per-player gravity direction, or gravity that is not along Z | `FallAndSink` only changes `Vel.Z` in the native body, and the floor and ceiling clip is along Z (`p_mobj.cpp:2954-3031`, `p_mobj.cpp:2672`, `p_mobj.cpp:2785`) | A `FallAndSink` override can add any velocity, but the world is still clipped as floors and ceilings |

---

## Not settled

| # | Question | What would settle it |
|---|---|---|
| N1 | Settled by source: the casts do not round 19 and 38 down (§3.3). The speeds are still arithmetic, not measured | Log `player.cmd.forwardmove` and `Vel.Length()` at full stick on a Quest, both cvar states |
| N2 | Settled by source reading: the pawn ticks before monsters, missiles, pushers and quakes, so their knockback is removed before it moves the grounded pawn (§8). Not measured | Fire a rocket at a wall next to a standing player with `vr_momentum` off, log the pawn's position for ten tics |
| N3 | The `Vel.Z = 4 * Speed` water jump with `Speed = 8` (§3.5) | Stand on the bottom of a deep pool on a Quest, press jump, log `Vel.Z` |
| N4 | Room-scale: does stepping off a ledge snap the pawn to the lower floor in one frame (§16.4)? | Stand at a ledge in a test map, lean and step over it without touching the stick, log `Pos.Z` and `Vel.Z` per tic |
| N5 | Room-scale: is horizontal head motion visibly late or smeared by the tic interpolation (§16.4)? | Headset test: slow side-to-side head sway next to a near wall at 72 and 90 Hz; compare with vertical sway |
| N6 | How often do `CanCollideWith` / `CollidedWith` overrides actually run from the renderer's room-scale move | Count calls per second in an override while the player sways against a solid actor without using the stick |
| N7 | With head-height crouch, how far above 1 and below 0.5 does `crouchfactor` go for real users, and does a factor above 1 make the pawn fail to fit under normal door heights | Log `player.crouchfactor` and `Height` for a tall user standing, kneeling and lying, `vr_crouch_use_button` false |
| N8 | Whether a negative `Gravity` (allowed by the property parser, `thingdef_properties.cpp:1013`) behaves as a clean "fall upward": the ceiling clip exists (`p_mobj.cpp:2785-2812`) but `FallAndSink` only acts when the actor is above `floorz + 2` | A test actor with `Gravity -1` under a ceiling |
| N9 | `ML_BLOCK_PLAYERS` is tested together with `MBF21Enabled()` (`actorinlines.h:236`). Whether a UDMF map's "block players" flag therefore does nothing outside MBF21 maps was not traced into the map loader | Read where `MBF21Enabled` is decided (`20_MAPS_LEVELS.md` may have it), or a two-line test map |
| N10 | Cost of high-speed actors and large radii on a Quest (§18) | Frame-time capture with 50 actors at 100 units per tic, radii 8 and 64 |

---

## Conflicts with other reports

Each row gives the other report's statement, what the source says, and both citations. No other file was
edited.

| # | Report and claim | What the source says |
|---|---|---|
| C1 | `09_MOVEMENT.md` §3.2: "The hard speed cap: `MAXMOVE = 30` map units per tic ... applied in `P_XYMovement` at `src/playsim/p_mobj.cpp:2065-2066` ... Writing a larger `Vel` does not produce a larger move; it is clipped." `05_GRAPPLE_ROPES.md` §2.3, §4.2, §4.6 and §7 item 3 say the same, citing `p_mobj.cpp:2100-2101` | The clamp at `p_mobj.cpp:2100-2105` is inside the condition at `p_mobj.cpp:2096-2097`: wallrun compat, or water, or `crouchfactor < 0.75`, and not `+NOFRICTION`. `p_mobj.cpp:2065-2066` only picks 30 or 7.5 for that clamp. Outside those conditions the limit is 5000 (`p_mobj.cpp:2107-2111`). `02_VEHICLES.md` §4.7, `00_CAPABILITIES.md` §7 item 5 and `01_MELEE.md` §3.4 already say so. **09 and 05 disagree with 02, 00 and 01; the source sides with 02.** Dash and swing speeds tuned "under 30" in 09 and 05 are a design choice, not an engine limit |
| C2 | `05_GRAPPLE_ROPES.md` §2.3: "`Vel.Z` is not clamped there", and §7 item 3 asks whether Z is unclamped | The 5000 clamp is on the length of the full 3D `Vel` (`p_mobj.cpp:2108-2110`), so Z is included. The 30 clamp is X and Y only (`p_mobj.cpp:2100-2105`). `P_ZMovement` has no clamp of its own (`p_mobj.cpp:2586-2837`). This settles 05's open question 3 |
| C3 | `09_MOVEMENT.md` §3.3, `bNOFRICTION` row: "Also suppresses ... icy bounce (`p_map.cpp:3037`)" | `p_map.cpp:3037` tests `MF8_NOFRICTIONBOUNCE`, a different flag (`thingdef_data.cpp:325` against `thingdef_data.cpp:324`). `+NOFRICTION` does not stop the ice bounce |
| C4 | `09_MOVEMENT.md` §3.3, `player.keepmomentum` row: "stick walking is 8× weaker for as long as you hold it" | The per-tic push is 8 times smaller (`player.zs:1378` against `player.zs:1382`), but the kill no longer runs, so velocity accumulates under normal friction to `push / (1 - 0.90625)` = 10.67 times the push (`doomdef.h:274`, `p_mobj.cpp:2531-2534`). By arithmetic the top speed is a third higher than with the kill, reached over about a second (§3.3). Acceleration is weaker; top speed is not |
| C5 | `02_VEHICLES.md` §4.7: "A glancing hit at speed will *stop* a vehicle rather than deflect it unless you re-apply thrust next tic" (citing `p_mobj.cpp:2283`, `p_mobj.cpp:2285`). `09_MOVEMENT.md` §2: "A player with velocity pressed into a wall keeps the along-wall component with no script help" | Both describe real branches. With `+SLIDESONWALLS` (the player pawn has it, `player.zs:112`) `SlideMove` writes the wall-parallel remainder back to `Vel` (`p_map.cpp:3331-3332`) and the loop continues with it (`p_mobj.cpp:2287-2296`); the steps are dropped only if that remainder is zero (`p_mobj.cpp:2283-2286`). Without the flag the actor's XY velocity is zeroed (`p_mobj.cpp:2398-2402`). So 09 is right for the player pawn and 02 is right only for a separate vehicle actor without the flag. Line numbers: the `P_SlideMove` call is `p_mobj.cpp:2281`, not 2283; 09's `p_map.cpp:3328-3329` is `p_map.cpp:3331-3332` |
| C6 | `09_MOVEMENT.md` §3.2 and W4: "`Thrust` has an unreadable direction bias in VR. Do not use it for a directional dash." `04_FLIGHT_6DOF.md` §2.4: the VR layer sets `ThrustAngleOffset` when `vr_move_use_offhand` is on, citing `gl_openvr.cpp:2601-2610` and `hw_openxrdevice.cpp:655-663` | On the Quest build the write at `hw_openxrdevice.cpp:656-663` is inside `#if 0 ... #endif` (`hw_openxrdevice.cpp:653-664`); the comment says the wrapper replaces it, and the wrapper does it by rotating the stick vector (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:197-201`). The live writer is PC SteamVR only (`gl_openvr.cpp:2605-2609`). So on Quest `Thrust` has no hidden offset, and 04's "composes with anything a mod does with `Thrust`" is true only on PC SteamVR. `03_MECHS.md` §4.5 already says the OpenXR writer is inside `#if 0` and agrees with this row |
| C7 | `04_FLIGHT_6DOF.md` §5.3: "ducking or standing up never moves your collision volume vertically. You cannot duck under a flying obstacle." `09_MOVEMENT.md` §2: with `vr_crouch_use_button` false "a mod ... gets real physical crouch depth *and* a real ducked hitbox for free" | 09 is right for that cvar state: the renderer writes `crouchfactor` from head height (`hw_openxrdevice.cpp:574-579`) and the pawn's `Height` follows it every tic (`player.zs:150-153`). 04 is right only for the default `vr_crouch_use_button = true`. The floor of the box never moves in either case |
| C8 | `04_FLIGHT_6DOF.md` §5.3 quotes the room-scale block with `wasOnGround = Z() <= floorz` and gives `hw_openxrdevice.cpp:670-687` as the OpenXR equivalent | The OpenXR line is `Z() <= floorz + 2` (`hw_openxrdevice.cpp:674`). The quote is the SteamVR variant |
| C9 | `04_FLIGHT_6DOF.md` §2.2: "`VR_GetMove` returns `*up = 0.0f` unconditionally (`src/QzDoom/qzdoom_common.cpp:117`)" | That file is the PC build's (`src/CMakeLists.txt:991`); the line is `qzdoom_common.cpp:118`. The Quest build uses the wrapper's `VR_GetMove`, which returns a global that is only ever zeroed (`QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:215`, `QuestZDoom:Projects/Android/jni/QzDoom/QzDoom_OpenXR.cpp:233`). Same conclusion, different code |
| C10 | `04_FLIGHT_6DOF.md` §3.1: `player.onground` is "`pos.z <= floorz + 2 || bOnMobj || CF_NOCLIP2` (`player.zs:1369`)". `05_GRAPPLE_ROPES.md` §2.3 gives four terms and cites `player.zs:1370` | Four terms, including `bMBFBouncer`, at `player.zs:1369`. 04 drops a term; 05 has the right terms and is one line off |
| C11 | Tic-order line numbers. `09_MOVEMENT.md` §3.1: `WorldTick` at `src/p_tick.cpp:170`, `RunThinkers` at `p_tick.cpp:172`. `05_GRAPPLE_ROPES.md` §2.3: `P_PlayerThink` `:166`, `WorldTick` `:170`, `RunThinkers` `:172` | `P_PlayerThink` is `p_tick.cpp:168`, `WorldTick` is `p_tick.cpp:171`, `Level->Tick` is `p_tick.cpp:172`, `RunThinkers` is `p_tick.cpp:173`. The order they state is right |
| C12 | `09_MOVEMENT.md` §3.1 prefers `Inventory.DoEffect` and calls `WorldTick` "the established injection point"; `05_GRAPPLE_ROPES.md` §2.3 calls `WorldTick` "the correct and only clean injection point" | Not a physics conflict: both run after `MovePlayer` and before the pawn's `P_XYMovement` (`p_tick.cpp:168-173`, `p_mobj.cpp:4003-4018`, `p_mobj.cpp:4344`). `DoEffect` is also clean. One real difference: `DoEffect` is skipped while predicting (`p_mobj.cpp:4003`), `WorldTick` is not part of prediction at all |
| C13 | `09_MOVEMENT.md` §0 and `05_GRAPPLE_ROPES.md` §2.3: `A_ChangeVelocity` "is a no-op by default" / "does nothing to the player" | True when the pawn, its weapon or its inventory state calls it on that pawn. Not true when another actor calls it with a pointer to the player: the gate tests the caller's `player` (`actions.zs:75`). See §8 |
| C14 | `02_VEHICLES.md` §4.7: "Doom's run speed is about 12.5 u/tic" | On this engine, by arithmetic: 9.5 with default cvars, 12.67 with `vr_momentum` on (§3.3). Stock GZDoom's run table (50) would give 16.67 under normal friction. 02's figure matches none exactly; its km/h conversions are unaffected |
| C15 | Minor line drift, statements correct: `04_FLIGHT_6DOF.md` §2.1 cites `player.zs:1578-1581` for the `upmove` lines (they are `player.zs:1580-1583`) and `player.zs:1568-1573` for "land" (`player.zs:1570-1575`); `05_GRAPPLE_ROPES.md` §2.3 cites `p_mobj.cpp:2529-2531` for ground friction (`p_mobj.cpp:2533-2534`); `09_MOVEMENT.md` §3.3 cites `actorinlines.h:85-88` for `GetGravity` (`actorinlines.h:86-90`), and §3.1 cites `player.zs:1796` for `TickPSprites` (`player.zs:1798`); `02_VEHICLES.md` §1, §4.1 and §5 cite `actions.zs:74-76` for the recoil gate (`actions.zs:75-77`) | — |
| C16 | `README.md:42` ("axis-aligned square, not a cylinder"); `_BASELINE_FACTS.md` does not state the shape | **Agrees** with the code (`p_map.cpp:1418-1420`). `04_FLIGHT_6DOF.md` §5.2 and §5.6 still say "cylinder" in passing; `00_CAPABILITIES.md` §7 item 9 also says "Collision is cylinders" while its own §3.2 corrects that |
