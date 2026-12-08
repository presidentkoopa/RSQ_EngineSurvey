# 28 — The stock gameplay classes: items, weapons, the player, damage, morphing

**Engine:** tag `qzd17.3` of `github.com/emawind84/gzdoom` (QuestZDoom; a GZDoom 4.14.2 base plus a VR
layer). Read-only. Every plain `path:line` is repo-relative at that tag. A path with the prefix
`QuestZDoom:` is in the wrapper repo `github.com/emawind84/QuestZDoom` at tag `qzd17.3`, which holds the
Quest OpenXR input layer that the Quest build compiles (`mobile/Android_src.mk:558-562`).

**The question:** what is the stock gameplay object model on QZD 17.3 (items, weapons, the player,
damage), and how has the VR fork changed it? Most mods start here. The weapon system is where this fork
differs most from upstream GZDoom, so the weapon and player sections follow the two-hand logic line by
line.

**How to read this.** Labels are the ones the rest of the survey uses: **EXISTS** (shipped, works as
is), **BUILDABLE** (works with mod code), **HACK** (works through a side door, with a cost), **WALL**
(needs an engine change; the missing piece is named). Cost is **S / M / L** for Quest standalone.
**Nothing in this report was run. Every claim comes from reading the source at the tag.** Behaviour
claims are by source reading; where a result depends on run-time state the text says "confirm on device".

**Already covered elsewhere (linked, not repeated):** the offhand summary in `_BASELINE_FACTS.md` §2;
damage hooks for blocking in `07_SHIELDS_PARRY.md` §3 and for melee in `01_MELEE.md` §3; morph as a
vehicle in `03_MECHS.md` §4; bows in `08_BOWS_OFFHAND.md`; psprite layers and held models in
`11_HUD_MODELS.md`; the per-hand button table in `21_INPUT.md` §4 and slots in §10; the sound slot rewrite
in `18_SOUND_MUSIC.md` §6; VR data in a netgame in `22_NETPLAY_SYNC.md` §7; saved VR state in
`23_SAVEGAMES.md` §9; events in `15_EVENTS.md`; movement in `09_MOVEMENT.md` and `26_PHYSICS`; the hand
pose pipeline in `27_VR_LAYER`.

---

## 0. Go / no-go

| # | Capability | Verdict | Quest cost | Section |
|---|---|---|---|---|
| 1 | Custom pickups, ammo, health, armor, keys, powerups from stock base classes | EXISTS | S | §3, §4 |
| 2 | An item that runs code every tic while carried (`DoEffect`) | EXISTS | S per item per tic | §3.3 |
| 3 | An item that scales damage dealt or taken (`ModifyDamage`), or absorbs it (`AbsorbDamage`) | EXISTS | S per carried item per hit | §3.3, §10 |
| 4 | A weapon that works in either hand with no hand-specific code | EXISTS (stock action functions pick the hand from the caller) | S | §5, §6 |
| 5 | Two weapons at once, one per hand, each with its own state machine | EXISTS | S | §7 |
| 6 | A weapon that starts in the offhand (`+WEAPON.OFFHANDWEAPON`) | EXISTS | S | §7.2 |
| 7 | A weapon that empties the other hand when it comes up (`+WEAPON.TWOHANDED`). It does not lock the other hand: a weapon brought up there later empties the two-handed weapon's hand instead | EXISTS | S | §7.2 |
| 8 | A weapon the player cannot move to the other hand (`+WEAPON.NOHANDSWITCH`) | EXISTS | S | §7.3 |
| 9 | Hitscan, projectile, rail and melee attacks that leave from the hand that holds the weapon | EXISTS (when `OverrideAttackPosDir` is true) | S | §6 |
| 10 | The same from a `CustomInventory` or an overlay of another caller | Falls back to the main hand or the view | — | §6.4 |
| 11 | Separate refire counters per hand | **WALL** (`player.refire` is one field) | — | §7.6 |
| 12 | Separate muzzle-flash layer per hand from `A_GunFlash` | **WALL** for the stock call (one `PSP_FLASH`); BUILDABLE with `A_Overlay` on your own layer | S | §7.6 |
| 13 | Separate Zoom / User1-4 buttons per hand | **WALL** (shared bits; only reload and fire are per hand) | — | §7.5 |
| 14 | Mod opts out of two-hand stabilisation for one weapon | **WALL** (a C++ global re-applied on every psprite state change) | — | §7.7 |
| 15 | Weapon kickback taken from the offhand weapon | **WALL** for the stock thrust (reads `ReadyWeapon` only); BUILDABLE by overriding `ApplyKickback` on your monsters | S | §10.4 |
| 16 | New player class, replace or add | EXISTS | S | §9.4 |
| 17 | Damage types with default factors, armor bypass, obituaries (MAPINFO `DamageType`) | EXISTS | S | §10.5 |
| 18 | Per-actor intercept of all damage (`DamageMobj` override) | EXISTS | S | §10.1 |
| 19 | Custom locks (LOCKDEFS) | EXISTS | S | §4.4 |
| 20 | Morph the player and keep both hands' weapons for the way back | EXISTS (`PremorphWeaponOffhand`) | S | §11 |
| 21 | Fire a named haptic from a mod | **WALL** directly; the engine fires `fire_weapon` haptics inside the stock attack natives | — | §6.5 |
| 22 | Hand switching that is safe in netplay | **WALL** for the stock `switchhand` command (it writes no net command); BUILDABLE through a synced route | S | §7.3, §14 |

---

## 1. Twelve facts that shape the whole area

1. **Inventory is a linked list of actors.** `Actor.Inv` is the head (`wadsrc/static/zscript/actors/actor.zs:220`);
   each item's own `Inv` is the next one. `AddInventory` pushes at the head
   (`wadsrc/static/zscript/actors/inventory_util.zs:44-46`). There is no map; `FindInventory` is a native
   list walk (`actor.zs:937`).
2. **A carried item still ticks.** `Inventory.Tick` skips the full actor tick while owned but still counts
   its state tics down (`wadsrc/static/zscript/actors/inventory/inventory.zs:96-119`). On top of that the
   owner calls `DoEffect` on every item every tic (`src/playsim/p_mobj.cpp:4007-4017`).
3. **The player holds two weapons.** `PlayerInfo.ReadyWeapon` and `PlayerInfo.OffhandWeapon`
   (`wadsrc/static/zscript/actors/player/player.zs:3074`, `player.zs:3076`), drawn on layers `PSP_WEAPON` (1) and
   `PSP_OFFHANDWEAPON` (1000000) (`wadsrc/static/zscript/constants.zs:798`, `constants.zs:800`).
4. **Which hand a weapon is in is a flag on the weapon instance, and it is mutable.** `bOffhandWeapon` is bit 20 of `WeaponFlags`
   (`wadsrc/static/zscript/actors/inventory/weapons.zs:98`). `SwitchWeaponHand` rewrites it at run time
   (`player.zs:2495`), and so do the tome-of-power paths (`weapons.zs:902`,
   `wadsrc/static/zscript/actors/inventory/powerups.zs:1111`).
5. **There is one `PendingWeapon` for both hands.** The hand a pending weapon goes to is read from its
   own `bOffhandWeapon` flag (`player.zs:514`, `player.zs:1977-1994`).
6. **Stock action functions find their weapon with one idiom:** `invoker == player.OffhandWeapon ?
   player.OffhandWeapon : player.ReadyWeapon` (for example `weapons.zs:212`, `weapons.zs:459`,
   `wadsrc/static/zscript/actors/inventory/stateprovider.zs:92`). Anything that is not the offhand weapon
   itself is treated as the main hand.
7. **Attack origin and direction come from the hand only when `OverrideAttackPosDir` is true.** It is set
   each rendered frame, for the local camera's player only, to `!puristmode && (IsVR() || vr_override_weap_pos)`
   (`src/common/rendering/hwrenderer/data/hw_vrmodes.cpp:434-438`). The natives branch on it
   (`src/playsim/p_map.cpp:4597`, `p_map.cpp:4784`, `p_map.cpp:5185`, `p_map.cpp:5649`,
   `p_mobj.cpp:7476`).
8. **Several per-player weapon fields are shared by both hands:** `refire` (`player.zs:3080`),
   `PendingWeapon` (`player.zs:3075`), the `PSP_FLASH` layer (`weapons.zs:234`), `extralight`
   (`actor.zs:780-784`), `FOV` (`weapons.zs:503`), and the Zoom / User1-4 button bits
   (`src/playsim/p_pspr.cpp:100-116`). Section 7.6 lists every one found.
9. **Two-hand stabilisation is input state that leaks into play state.** A C++ global `weaponStabilised`
   is copied into `WeaponState` as `WF_TWOHANDSTABILIZED` on every psprite state change
   (`p_pspr.cpp:512-515`). While set, the offhand weapon cannot fire or use its buttons
   (`player.zs:393-396`, `p_pspr.cpp:755-758`).
10. **All damage goes through one function,** `P_DamageMobj`, which calls the ZScript virtual `DamageMobj`
    when a class overrides it (`src/playsim/p_interaction.cpp:1651-1665`). The native body is
    `p_interaction.cpp:1081-1620`.
11. **Morphing swaps the pawn.** The inventory list moves to the new pawn (`inventory_util.zs:751-776`);
    the two held weapons are remembered in `PremorphWeapon` and `PremorphWeaponOffhand`
    (`wadsrc/static/zscript/actors/player/player_morph.zs:183-184`).
12. **Some playsim branches read VR-only or local-only state:** `PlayInVR` (`player.zs:1753`,
    `stateprovider.zs:402`), `vr_recoil` (`wadsrc/static/zscript/actors/actions.zs:77`,
    `src/playsim/p_actionfunctions.cpp:1294`), `weaponStabilised` (fact 9) and `OverrideAttackPosDir`
    (fact 7). In a netgame these differ per machine. See §14 and `22_NETPLAY_SYNC.md` §7.

---

## 2. The full surface

How the lists were made: `grep -n` for field, `property`, `flagdef`, `virtual` and function declarations in
each `.zs` file named; `grep -n "DEFINE_.*PROPERTY"` in `src/scripting/thingdef_properties.cpp` for native
properties; `grep -n "DEFINE_FLAG"` in `src/scripting/thingdef_data.cpp` for actor flags; the keyword
arrays in the lump parsers. Re-run them to check a row.

### 2.1 `Inventory` (`wadsrc/static/zscript/actors/inventory/inventory.zs`)

**Fields**

| Field | Line | Meaning |
|---|---|---|
| `Owner` | `inventory.zs:18` | holder; null while a pickup |
| `Amount`, `MaxAmount`, `InterHubAmount` | `inventory.zs:19-21` | count, cap, amount kept across a hub change. Defaults 1, 1, 1 (`inventory.zs:81-83`) |
| `RespawnTics` | `inventory.zs:22` | overrides the hide time (`inventory.zs:1028-1031`) |
| `Icon`, `AltHUDIcon` | `inventory.zs:23-24` | set by native properties (`src/scripting/thingdef_properties.cpp:1249`, `thingdef_properties.cpp:1258`) |
| `DropTime` | `inventory.zs:25` | tics after a drop before it can be picked up again (`inventory.zs:122-128`) |
| `SpawnPointClass` | `inventory.zs:26` | respawn at a random spot of this class (`inventory.zs:318-328`) |
| `PickupFlash` | `inventory.zs:27` | actor spawned on pickup (`inventory.zs:871-874`) |
| `PickupSound` | `inventory.zs:28` | default `misc/i_pkup` (`inventory.zs:85`) |
| `bPickupGood`, `bCreateCopyMoved`, `bInitEffectFailed` | `inventory.zs:29-31` | scratch flags of the pickup chain (§3.1) |
| `PickupMsg` (meta) | `inventory.zs:32` | returned by `PickupMessage()` (`inventory.zs:814-817`) |
| `GiveQuest` (meta) | `inventory.zs:33` | also gives `QuestItemN` (`inventory.zs:595-605`) |
| `ForbiddenToPlayerClass`, `RestrictedToPlayerClass` (meta arrays) | `inventory.zs:34-35` | read by `CanPickup` (`inventory.zs:614-636`); filled by `Inventory.ForbiddenTo` / `RestrictedTo` (`thingdef_properties.cpp:1207`, `thingdef_properties.cpp:1191`) |
| private `bSharingItem`, `pickedUp[MAXPLAYERS]`, `bCreatingCopy` | `inventory.zs:13-15` | co-op sharing and local pickups |

**Properties** (`inventory.zs:37-45`): `PickupMessage`, `GiveQuest`, `Amount`, `InterHubAmount`,
`MaxAmount`, `PickupFlash`, `PickupSound`, `UseSound`, `RespawnTics`. Native ones: `Inventory.Icon`
(`thingdef_properties.cpp:1249`), `Inventory.AltHUDIcon` (`thingdef_properties.cpp:1258`),
`Inventory.DefMaxAmount` (`thingdef_properties.cpp:1267`), `Inventory.PickupAnnouncerEntry`
(`thingdef_properties.cpp:1275`), `Inventory.RestrictedTo` (`thingdef_properties.cpp:1191`),
`Inventory.ForbiddenTo` (`thingdef_properties.cpp:1207`).

**Flags** (`+INVENTORY.x`; all on `ItemFlags`, `inventory.zs:47-73`)

| Flag | Line | Read at (stock code) |
|---|---|---|
| `QUIET` | `inventory.zs:47` | no pickup message (`inventory.zs:876`) |
| `AUTOACTIVATE` | `inventory.zs:48` | `Use(true)` on pickup (`inventory.zs:548`, `inventory.zs:560`) |
| `UNDROPPABLE` | `inventory.zs:49` | `CreateTossable` refuses (`inventory.zs:781`); survives `ClearInventory` (`inventory_util.zs:341`) |
| `INVBAR` | `inventory.zs:50` | shown in the inventory bar walk (`inventory.zs:1301`) |
| `HUBPOWER` | `inventory.zs:51` | kept across a move inside a hub (`player.zs:2316`); set on `PowerMask`, `PowerFlight`, `PowerTargeter`, `PowerScanner` (`powerups.zs:800`, `powerups.zs:941`, `powerups.zs:1290`, `powerups.zs:1492`) |
| `UNTOSSABLE` | `inventory.zs:52` | `CreateTossable` refuses (`inventory.zs:781`) |
| `ADDITIVETIME` | `inventory.zs:53` | powerup time adds (`powerups.zs:121-125`) |
| `FANCYPICKUPSOUND` | `inventory.zs:54` | set on `PowerupGiver` (`powerups.zs:18`); unattenuated for the local viewer (`inventory.zs:1226-1230`) |
| `BIGPOWERUP` | `inventory.zs:55` | respawns only with `sv_respawnsuper` (`inventory.zs:1047`) |
| `KEEPDEPLETED` | `inventory.zs:56` | stays at amount 0 (`inventory.zs:941-944`) |
| `IGNORESKILL` | `inventory.zs:57` | skips the skill ammo factor (`weapons.zs:797-800`, `wadsrc/static/zscript/actors/inventory/ammo.zs:99-102`) |
| `NOATTENPICKUPSOUND` | `inventory.zs:58` | `inventory.zs:1221-1224` |
| `PERSISTENTPOWER` | `inventory.zs:59` | powerup kept across level changes outside deathmatch (`player.zs:2316`) |
| `RESTRICTABSOLUTELY` | `inventory.zs:60` | a class that fails `CanPickup` gets nothing (`inventory.zs:669-675`) |
| `NEVERRESPAWN` | `inventory.zs:61` | `inventory.zs:1048` |
| `NOSCREENFLASH` | `inventory.zs:62` | no bonus flash (`inventory.zs:885`) |
| `TOSSED` | `inventory.zs:63` | set by `A_DropItem` (`inventory_util.zs:669`); no reader in `src` or `wadsrc/static/zscript` |
| `ALWAYSRESPAWN` | `inventory.zs:64` | `inventory.zs:1049` |
| `TRANSFER` | `inventory.zs:65` | the pickup's own inventory is handed to the toucher (`inventory.zs:689-703`) |
| `NOTELEPORTFREEZE` | `inventory.zs:66` | `powerups.zs:78-81`, `player.zs:2268` |
| `NOSCREENBLINK` | `inventory.zs:67` | `powerups.zs:292` |
| `ISARMOR`, `ISHEALTH` | `inventory.zs:68-69` | not spawned under `sv_noarmor` / `sv_nohealth` when dmflags apply (`inventory.zs:206-209`) |
| `ALWAYSPICKUP` | `inventory.zs:70` | pickup succeeds even if it gave nothing (`inventory.zs:678-682`) |
| `UNCLEARABLE` | `inventory.zs:71` | survives `ClearInventory` (`inventory_util.zs:341`) |
| `NEVERLOCAL` | `inventory.zs:72` | set on dropped and shared copies (`inventory.zs:291`, `inventory_util.zs:295`) |
| `ISKEYITEM` | `inventory.zs:73` | set on `Key` and `PuzzleItem` (`wadsrc/static/zscript/actors/inventory/inv_misc.zs:36`, `inv_misc.zs:114`) |
| `FORCERESPAWNINSURVIVAL`, `PICKUPFLASH`, `INTERHUBSTRIP` | `inventory.zs:75-77` | declared on `none`: accepted and ignored |

**Virtuals and where the engine calls them**

| Virtual | Line | Called from |
|---|---|---|
| `Touch(toucher)` (override of Actor) | `inventory.zs:828` | native touch dispatch (`p_mobj.cpp:1215`) |
| `CanPickup(toucher)` | `inventory.zs:614` | `CallTryPickup` (`inventory.zs:665`) |
| `TryPickup(toucher)` (protected) | `inventory.zs:503` | `CallTryPickup` (`inventory.zs:667`) |
| `TryPickupRestricted(toucher)` | `inventory.zs:733` | `CallTryPickup` (`inventory.zs:672`) |
| `HandlePickup(item)` | `inventory.zs:452` | on every item the toucher already holds, in list order, until one returns true (`inventory.zs:486-495`, from `inventory.zs:512`) |
| `CreateCopy(other)` | `inventory.zs:422` | `TryPickup` (`inventory.zs:526`) |
| `AttachToOwner(other)` | `inventory.zs:744` | `TryPickup` (`inventory.zs:547`) |
| `DetachFromOwner()` | `inventory.zs:759` | `Actor.RemoveInventory` (`inventory_util.zs:127`) |
| `Use(pickup)` | `inventory.zs:1181` | `Actor.UseInventory` (`inventory_util.zs:265`); auto-activate (`inventory.zs:550`, `inventory.zs:567`) |
| `UseAll(user)` | `inventory.zs:1188` | the `DEM_INVUSEALL` net command (`src/d_net.cpp:2344-2358`) |
| `DoEffect()` | `inventory.zs:982` | the owner's tick, every tic, every item (`p_mobj.cpp:4007-4017`); skipped while the owner is being predicted (`p_mobj.cpp:4003`) |
| `ModifyDamage(damage, type, out newdamage, passive, inflictor, source, flags)` | `inventory.zs:1174` | `AActor::GetModifiedDamage` walks the whole list (`p_mobj.cpp:8083-8097`); called on the source with `passive=false` (`p_interaction.cpp:1225`) and on the target with `passive=true` (`p_interaction.cpp:1231`) |
| `AbsorbDamage(damage, type, out newdamage, inflictor, source, flags)` | `inventory.zs:1272` | `AActor::AbsorbDamage` walks the whole list (`p_mobj.cpp:3508-3522`); players (`p_interaction.cpp:1368`), others (`p_interaction.cpp:1515`) |
| `OwnerDied()` | `inventory.zs:1185` | `AActor::Die` (`p_interaction.cpp:396-405`) |
| `PreTravelled()` | `inventory.zs:960` | before a level change (`player.zs:2403-2406`) |
| `Travelled()` | `inventory.zs:971` | after arriving (`src/g_level.cpp:1749-1753`) |
| `DepleteOrDestroy()` | `inventory.zs:933` | `TakeInventory` (`inventory_util.zs:152`, `inventory_util.zs:174`), `UseInventory` (`inventory_util.zs:277`), `ClearInventory` (`inventory_util.zs:343`), and a native wrapper (`src/playsim/a_pickups.cpp:80-82`) |
| `CreateTossable(amt)` | `inventory.zs:773` | `Actor.DropInventory` (`inventory_util.zs:292`) |
| `OnDrop(dropper)` | `inventory.zs:1342` | `inventory_util.zs:303` |
| `SpecialDropAction(dropper)` | `inventory.zs:1284` | `A_DropItem` (`inventory_util.zs:670`) |
| `ModifyDropAmount(dropamount)` | `inventory.zs:1351` | `A_DropItem` (`inventory_util.zs:668`) |
| `SetGiveAmount(receiver, amount, givecheat)` | `inventory.zs:1365` | `GiveInventory` (`inventory_util.zs:88`) |
| `ShouldStay()` | `inventory.zs:722` | `GoAway` (`inventory.zs:1072`), `Touch` (`inventory.zs:840`) |
| `ShouldRespawn()` | `inventory.zs:1045` | `GoAway` (`inventory.zs:1075`) |
| `Hide()` | `inventory.zs:992` | `GoAway` (`inventory.zs:1074`) |
| `ShouldShareItem(giver)` | `inventory.zs:269` | co-op only (`inventory.zs:708-709`) |
| `PickupMessage()` | `inventory.zs:814` | `Touch` (`inventory.zs:878`) |
| `PlayPickupSound(toucher)` | `inventory.zs:1215` | `Touch` (`inventory.zs:884`, `inventory.zs:892`) |
| `DoPickupSpecial(toucher)` | `inventory.zs:1201` | `Touch` (`inventory.zs:897`) |
| `GetSpeedFactor()` | `inventory.zs:1182` | `TweakSpeeds` (`player.zs:1320`) |
| `GetNoTeleportFreeze()` | `inventory.zs:1183` | `GetTeleportFreezeTime` (`player.zs:2268`) |
| `GetBlend()` | `inventory.zs:1186` | screen blend (`src/rendering/2d/v_blend.cpp:115`) |
| `AlterWeaponSprite(vis, changed)` (ui) | `inventory.zs:1184` | `AActor::AlterWeaponSprite` (`p_mobj.cpp:3524-3540`) from the weapon renderer (`src/rendering/hwrenderer/scene/hw_weapon.cpp:560`) |
| `ModifyBob(bob, ticfrac)` | `inventory.zs:1176` | only if overridden (`p_pspr.cpp:681-691`). **In VR the result is thrown away**: the function writes zero unless `!PlayInVR` (`p_pspr.cpp:693-700`) |
| `ModifyBob3D(...)` | `inventory.zs:1178` | only if overridden (`p_pspr.cpp:714-724`); same VR gate (`p_pspr.cpp:726-735`) |
| `DrawPowerup(x, y)` (ui) | `inventory.zs:1259` | no caller found (`grep -rn "DrawPowerup" src wadsrc` returns only declarations and a comment) |

Non-virtual helpers a mod may call: `CallTryPickup` (`inventory.zs:647`), `BecomeItem` (`inventory.zs:368`),
`BecomePickup` (`inventory.zs:393`), `DoRespawn` (`inventory.zs:316`), `GoAway` (`inventory.zs:1061`),
`GoAwayAndDie` (`inventory.zs:1093`), `GiveQuestItem` (`inventory.zs:595`), `NextInv` (`inventory.zs:1297`),
`PrevInv` (`inventory.zs:1317`), `PrintPickupMessage` (native static, `inventory.zs:133`), and the local-pickup
set `CanPickUpLocally`, `HasPickedUpLocally`, `UpdateLocalPickupStatus`, `ClearLocalPickUps`,
`PickUpLocally`, `CreateLocalCopy`, `IsCreatingLocalCopy` (`inventory.zs:1107-1154`).

### 2.2 The inventory API on `Actor`

| Call | Line | Notes |
|---|---|---|
| `Inv` | `actor.zs:220` | list head |
| `FindInventory(type, subclass=false)` | `actor.zs:937` | native, clearscope |
| `GiveInventoryType(type)` | `actor.zs:938` | native; returns the item |
| `GiveInventory(type, amount, givecheat=false)` | `inventory_util.zs:62` | spawns, `CallTryPickup`; **restores `PendingWeapon`** if the player already held a weapon in either hand (`inventory_util.zs:70-71`, `inventory_util.zs:98-101`), so a scripted give does not auto-switch |
| `TakeInventory(type, amount, fromdecorate=false, notakeinfinite=false)` | `inventory_util.zs:139` | |
| `SetInventory(type, amount, beyondMax=false)` | `inventory_util.zs:188` | |
| `UseInventory(item)` (virtual) | `inventory_util.zs:257` | native entry `p_mobj.cpp:703`; `PlayerPawn` override `wadsrc/static/zscript/actors/player/player_inventory.zs:215` |
| `DropInventory(item, amt=1)` | `inventory_util.zs:290` | native entry `p_mobj.cpp:724` |
| `AddInventory(item)` (virtual) | `inventory_util.zs:31` | `PlayerPawn` override `player_inventory.zs:130` |
| `RemoveInventory(item)` (virtual) | `inventory_util.zs:111` | `PlayerPawn` override clears the hand and picks a new weapon for that hand (`player_inventory.zs:153-207`) |
| `ClearInventory()` (virtual) | `inventory_util.zs:316` | nulls both hands' weapons (`inventory_util.zs:353-355`) |
| `ObtainInventory(other)` | `inventory_util.zs:751` | moves the whole list; used by morph and respawn (`p_mobj.cpp:5525`, `p_mobj.cpp:5702`) |
| `CountInv(type, ptr)` | `inventory_util.zs:691` | clearscope |
| `CheckInventory(type, amount, owner)` | `inventory_util.zs:711` | |
| `GiveAmmo(type, amount)` | `inventory_util.zs:368` | |
| `GetAmmoCapacity` / `SetAmmoCapacity` | `inventory_util.zs:822`, `inventory_util.zs:839` | |
| `A_GiveInventory`, `A_GiveToTarget`, `A_GiveToChildren`, `A_GiveToSiblings` | `inventory_util.zs:451`, `inventory_util.zs:456`, `inventory_util.zs:461`, `inventory_util.zs:477` | |
| `A_TakeInventory`, `A_TakeFromTarget`, `A_TakeFromChildren`, `A_TakeFromSiblings` | `inventory_util.zs:526`, `inventory_util.zs:531`, `inventory_util.zs:536`, `inventory_util.zs:552` | |
| `A_SetInventory` | `inventory_util.zs:577` | |
| `A_DropItem(item, dropamount, chance)` | `inventory_util.zs:633` | native entry `src/playsim/p_enemy.cpp:3178` |
| `TossItem()` | `inventory_util.zs:608` | |
| `A_DropInventory(type, amount)` | `actor.zs:1228` | native |
| `A_RadiusGive(...)` | `actor.zs:1257` | native |
| `A_SelectWeapon(type, flags)` | `inventory_util.zs:786` | hand-aware: compares against the hand the weapon's flag names (`inventory_util.zs:800-803`). `SWF_SELECTPRIORITY` (`constants.zs:216`) picks the best **main-hand** weapon only (`inventory_util.zs:812`) |
| `A_JumpIfInventory`, `A_JumpIfInTargetInventory`, `A_JumpIfArmorType` | `wadsrc/static/zscript/actors/checks.zs:94`, `checks.zs:99`, `checks.zs:117` | |
| `CanTouchItem`, `CanReceive`, `HasReceived` (virtuals on the receiver) | `actor.zs:537`, `actor.zs:545`, `actor.zs:555` | called at `inventory.zs:845`, `inventory.zs:660`, `inventory.zs:705` |
| `GetBasicArmorClass()`, `GetHexenArmorClass()` | `inventory_util.zs:860`, `inventory_util.zs:869` | static |
| `FirstInv()` | `inventory_util.zs:12` | first `INVBAR` item |

**Iterating.** `for (let item = owner.Inv; item != null; item = item.Inv)` is the stock form
(`inventory_util.zs:773`, `player.zs:2025`). If the loop body can destroy the item, read `item.Inv`
first, as the engine does (`p_mobj.cpp:3511-3514`).

### 2.3 `Weapon` (`wadsrc/static/zscript/actors/inventory/weapons.zs`)

`Weapon` extends `StateProvider`, which extends `Inventory` (`weapons.zs:1`,
`stateprovider.zs:2`).

**Fields**

| Field | Line | Meaning |
|---|---|---|
| `AmmoType1`, `AmmoType2` | `weapons.zs:14` | ammo classes |
| `AmmoGive1`, `AmmoGive2` | `weapons.zs:15` | ammo given with the pickup |
| `AmmoUse1`, `AmmoUse2` | `weapons.zs:17` | ammo per shot |
| `MinAmmo1`, `MinAmmo2` | `weapons.zs:16` | deprecated, unused |
| `Kickback` | `weapons.zs:18` | thrust on targets; read from **`ReadyWeapon` only** (`wadsrc/static/zscript/actors/interaction.zs:12-15`) |
| `YAdjust` | `weapons.zs:19` | |
| `UpSound`, `ReadySound` | `weapons.zs:20` | played at `weapons.zs:185-191`, `weapons.zs:407-413` |
| `SisterWeaponType`, `SisterWeapon` | `weapons.zs:21`, `weapons.zs:30` | paired weapon (powered-up form) |
| `SelectionOrder` | `weapons.zs:22` | lower is preferred (`player.zs:2038`) |
| `MinSelAmmo1`, `MinSelAmmo2` | `weapons.zs:23` | `BestWeapon` skips below this (`player.zs:2061-2064`) |
| `ReloadCounter` | `weapons.zs:24` | for `A_CheckForReload` (`stateprovider.zs:28-61`) |
| `BobStyle`, `BobSpeed`, `BobRangeX`, `BobRangeY` | `weapons.zs:25-27` | styles `Normal Inverse Alpha InverseAlpha Smooth InverseSmooth` (`thingdef_properties.cpp:1290-1304`). Bob output is zeroed in VR (§2.1, `ModifyBob`) |
| `WeaponScaleX`, `WeaponScaleY` | `weapons.zs:28` | psprite base scale, default 1.0 / 1.2 (`weapons.zs:116-117`) |
| `Ammo1`, `Ammo2` | `weapons.zs:29` | the owner's ammo items, set on attach (`weapons.zs:757-758`) |
| `FOVScale`, `LookScale` | `weapons.zs:31-32` | zoom (`weapons.zs:510`) |
| `Crosshair` | `weapons.zs:33` | |
| `GivenAsMorphWeapon` | `weapons.zs:34` | |
| `bAltFire` | `weapons.zs:35` | set by `FireWeapon` / `FireWeaponAlt` (`player.zs:406`, `player.zs:439`) |
| `UseRange` | `weapons.zs:36` | use distance, default 48 (`weapons.zs:121`). Read only when the override is on and `use_mode` is above 0 (default 0, `p_map.cpp:105`): the main-hand trace reads `ReadyWeapon`'s value and the offhand trace `OffhandWeapon`'s, else 48 (`p_map.cpp:6168-6188`, `p_map.cpp:6289-6309`). The view trace uses the pawn's `Player.UseRange` (`p_map.cpp:6161`, `p_map.cpp:6277`) |
| `bDehAmmo` | `weapons.zs:37` | readonly |
| `SlotNumber`, `SlotPriority` (meta) | `weapons.zs:39-40` | defaults -1 and 32767 (`weapons.zs:118-119`) |
| `BobPivot3D` | `weapons.zs:42` | |

**Properties** (`weapons.zs:50-76`): `AmmoGive`, `AmmoGive1`, `AmmoGive2`, `AmmoUse`, `AmmoUse1`,
`AmmoUse2`, `AmmoType`, `AmmoType1`, `AmmoType2`, `Kickback`, `ReadySound`, `SelectionOrder`,
`MinSelectionAmmo1`, `MinSelectionAmmo2`, `SisterWeapon`, `UpSound`, `YAdjust`, `BobSpeed`, `BobRangeX`,
`BobRangeY`, `WeaponScaleX`, `WeaponScaleY`, `SlotNumber`, `SlotPriority`, `LookScale`, `BobPivot3D`,
`UseRange`. Native: `Weapon.DefaultKickback` (`thingdef_properties.cpp:1282`), `Weapon.BobStyle`
(`thingdef_properties.cpp:1290`), `Weapon.PreferredSkin` (`thingdef_properties.cpp:1309`).

**Flags** (`+WEAPON.x`, `weapons.zs:78-107`)

| Flag | Line | Read at |
|---|---|---|
| `NOAUTOFIRE` | `weapons.zs:78` | `player.zs:480`, `player.zs:488` |
| `READYSNDHALF` | `weapons.zs:79` | `weapons.zs:409` |
| `DONTBOB` | `weapons.zs:80` | `player.zs:2691` |
| `AXEBLOOD` | `weapons.zs:81` | `attacks.zs:878-879`, from `ReadyWeapon` only |
| `NOALERT` | `weapons.zs:82` | `player.zs:412`, `player.zs:447` |
| `AMMO_OPTIONAL`, `ALT_AMMO_OPTIONAL` | `weapons.zs:83-84` | `weapons.zs:1004`, `player.zs:2056` |
| `PRIMARY_USES_BOTH`, `ALT_USES_BOTH` | `weapons.zs:85-86` | `weapons.zs:1005`, `weapons.zs:1085`, `weapons.zs:1096` |
| `WIMPY_WEAPON` | `weapons.zs:87` | `player.zs:362`, `player.zs:371` |
| `POWERED_UP` | `weapons.zs:88` | `weapons.zs:585`, `player.zs:2052` |
| `AMMO_CHECKBOTH` | `weapons.zs:89` | `weapons.zs:1041` |
| `NO_AUTO_SWITCH` | `weapons.zs:90` | `weapons.zs:762` |
| `STAFF2_KICKBACK` | `weapons.zs:91` | `interaction.zs:61-62` (main-hand weapon only) |
| `NOAUTOAIM` | `weapons.zs:92` | `p_map.cpp:4579`, `p_mobj.cpp:7426` |
| `MELEEWEAPON` | `weapons.zs:93` | monster AI with `AVOIDMELEE`, from the target's `ReadyWeapon` only (`src/playsim/p_enemy.cpp:1073-1077`) |
| `NODEATHDESELECT` | `weapons.zs:94` | `player.zs:2093` |
| `NODEATHINPUT` | `weapons.zs:95` | `player.zs:576-577` |
| `CHEATNOTWEAPON` | `weapons.zs:96` | give cheat (`player_cheat.zs:193`) |
| `NOAUTOSWITCHTO` | `weapons.zs:97` | `player.zs:365`, `player.zs:374` |
| **`OFFHANDWEAPON`** (fork) | `weapons.zs:98` | everywhere in §7; native bit `WIF_OFFHANDWEAPON` (`src/gamedata/a_weapons.h:162`) |
| **`NOHANDSWITCH`** (fork) | `weapons.zs:99` | `player.zs:2491` |
| **`TWOHANDED`** (fork) | `weapons.zs:100` | `player.zs:1980`, `player.zs:1989`, `player.zs:2498`; native bit `WIF_TWOHANDED` (`a_weapons.h:164`) |
| **`NOAUTOREVERSE`** (fork) | `weapons.zs:101` | stops the left-hand mirror of the weapon transform (`hw_vrmodes.cpp:461-469`); native bit `WIF_NO_AUTO_REVERSE` (`a_weapons.h:165`) |
| `NOLMS`, `ALLOW_WITH_RESPAWN_INVUL`, `BFG`, `EXPLOSIVE` | `weapons.zs:104-107` | declared on `none`: accepted and ignored |

**Virtuals and methods**

| Member | Line | Notes |
|---|---|---|
| `GetReadyState`, `GetUpState`, `GetDownState` | `weapons.zs:154`, `weapons.zs:159`, `weapons.zs:164` | `Ready`, `Select`, `Deselect` |
| `GetAtkState(hold)`, `GetAltAtkState(hold)` | `weapons.zs:169`, `weapons.zs:177` | `Hold` then `Fire`; `AltHold` then `AltFire` |
| `PlayUpSound(origin)` | `weapons.zs:185` | |
| `CheckAddToSlots()` | `weapons.zs:145` | called at startup (`src/gamedata/a_weapons.cpp:319`) |
| `CheckAmmo(fireMode, autoSwitch, requireAmmo, ammocount)` | `weapons.zs:983` | auto-switch picks for the weapon's own hand (`weapons.zs:999`, `weapons.zs:1048`) |
| `DepleteAmmo(altFire, checkEnough, ammouse, forceammouse)` | `weapons.zs:1064` | |
| `EndPowerup()` | `weapons.zs:897` | hand-aware (`weapons.zs:902-926`) |
| `PostMorphWeapon()` | `weapons.zs:947` | puts the weapon back in its flagged hand (`weapons.zs:955-962`) |
| `ModifyBobLayer`, `ModifyBobLayer3D`, `ModifyBobPivotLayer3D` (ui) | `weapons.zs:44-48` | |
| overrides: `TryPickup` `weapons.zs:562`, `TryPickupRestricted` `weapons.zs:539`, `Use` `weapons.zs:580`, `HandlePickup` `weapons.zs:638`, `CreateCopy` `weapons.zs:700`, `CreateTossable` `weapons.zs:720`, `AttachToOwner` `weapons.zs:753`, `ShouldStay` `weapons.zs:877`, `OnDestroy` `weapons.zs:613`, `ModifyDropAmount` `weapons.zs:1116`, `GetObituary` `weapons.zs:193` | | |
| actions: `A_WeaponReady` `weapons.zs:456`, `A_Raise` `weapons.zs:310`, `A_Lower` `weapons.zs:261`, `A_GunFlash` `weapons.zs:199`, `A_CheckReload` `weapons.zs:476`, `A_ZoomFactor` `weapons.zs:493`, `A_SetCrosshair` `weapons.zs:520`, `ResetPSprite` `weapons.zs:243` | | |
| statics: `DoReadyWeaponToSwitch` `weapons.zs:357`, `DoReadyWeaponDisableSwitch` `weapons.zs:373`, `DoReadyWeaponToFire` `weapons.zs:389`, `DoReadyWeaponToBob` `weapons.zs:427`, `GetButtonStateFlags` `weapons.zs:443` | | all take `hand` |

`StateProvider` actions (`stateprovider.zs`): `A_JumpIfNoAmmo` :10, `A_CheckForReload` :28,
`A_ResetReloadCounter` :69, `A_FireBullets` :86, `A_FireProjectile` :239, `A_CustomPunch` :320,
`A_RailAttack` :420, `A_ReFire` :477, `A_ClearReFire` :518. `A_Saw` is added to `StateProvider` at
`wadsrc/static/zscript/actors/doom/weaponchainsaw.zs:45`. The legacy `A_FireCustomMissile` forwards to
`A_FireProjectile` with the pitch negated (`wadsrc/static/zscript/compatibility.zs:139-142`).

`WeaponGiver` (`weapons.zs:1139-1221`), `WeaponHolder` and `WeaponPiece`
(`wadsrc/static/zscript/actors/inventory/weaponpiece.zs:36`, `weaponpiece.zs:49`), and the native struct
`WeaponSlots` with `LocateWeapon`, `SetupWeaponSlots`, `GetWeapon`, `SlotSize` (`weapons.zs:1225-1230`).

### 2.4 `WeaponState` bits, buttons, layers

| Main hand | Offhand | Value lines (`src/playsim/d_player.h`) | Set by |
|---|---|---|---|
| `WF_WEAPONREADY` | `WF_OFFHANDREADY` | `d_player.h:138`, `d_player.h:151` | `DoReadyWeaponToFire` (`weapons.zs:421-423`) |
| `WF_WEAPONREADYALT` | `WF_OFFHANDREADYALT` | `d_player.h:140`, `d_player.h:153` | same |
| `WF_WEAPONBOBBING` | `WF_OFFHANDBOBBING` | `d_player.h:139`, `d_player.h:152` | `DoReadyWeaponToBob` (`weapons.zs:433`) |
| `WF_WEAPONSWITCHOK` | `WF_OFFHANDSWITCHOK` | `d_player.h:141`, `d_player.h:154` | `DoReadyWeaponToSwitch` (`weapons.zs:359-364`) |
| `WF_DISABLESWITCH` | `WF_OFFHANDDISABLESWITCH` | `d_player.h:142`, `d_player.h:155` | `WRF_DISABLESWITCH` (`weapons.zs:375-381`) |
| `WF_WEAPONRELOADOK` | `WF_OFFHANDRELOADOK` | `d_player.h:143`, `d_player.h:156` | `GetButtonStateFlags` (`weapons.zs:448`) |
| `WF_WEAPONZOOMOK` | `WF_OFFHANDZOOMOK` | `d_player.h:144`, `d_player.h:157` | `weapons.zs:447` |
| `WF_REFIRESWITCHOK` | `WF_OFFHANDREFIRESWITCHOK` | `d_player.h:145`, `d_player.h:158` | `weapons.zs:360-369` |
| `WF_USER1OK`..`WF_USER4OK` | `WF_OFFHANDUSER1OK`..`4OK` | `d_player.h:146-149`, `d_player.h:159-162` | `weapons.zs:449-452` |
| — | — | `WF_TWOHANDSTABILIZED`, `d_player.h:164` | `p_pspr.cpp:512-515` |

The same names are ZScript constants (`constants.zs:1230-1242` for the offhand block). All the per-hand
bits of a layer are cleared each time that layer changes state (`p_pspr.cpp:501-510`), so a weapon must
call `A_WeaponReady` again in each ready frame.

Button bits: `BT_OFFHANDATTACK`, `BT_OFFHANDALTATTACK`, `BT_OFFHANDRELOAD`, `BT_MAINHANDRELOAD`
(`src/d_event.h:74-77`), filled from the buttons `+oh_attack`, `+oh_altatk`, `+oh_reload`, `+mh_reload`
(`src/g_game.cpp:774-777`; names `src/d_main.cpp:2730`, `d_main.cpp:2743`, `d_main.cpp:2750`,
`d_main.cpp:2759`). The table that maps bits to states is `p_pspr.cpp:100-116`; `21_INPUT.md` §4 prints it.

Layers (`constants.zs:795-804`): `PSP_STRIFEHANDS` -1, `PSP_WEAPON` 1, `PSP_FLASH` 1000,
`PSP_OFFHANDWEAPON` 1000000, `PSP_TARGETCENTER` and two more at the top of the int range.
`WEAPONBOTTOM` and `WEAPONTOP` are `constants.zs:1063-1064`.

### 2.5 Flag constants for weapon code (`wadsrc/static/zscript/constants.zs`)

| Group | Names | Lines |
|---|---|---|
| `A_WeaponReady` | `WRF_NOBOB`, `WRF_NOSWITCH`, `WRF_NOPRIMARY`, `WRF_NOSECONDARY`, `WRF_NOFIRE`, `WRF_ALLOWRELOAD`, `WRF_ALLOWZOOM`, `WRF_DISABLESWITCH`, `WRF_ALLOWUSER1`..`4` | `constants.zs:199-210` |
| `A_FireBullets` | `FBF_USEAMMO`, `FBF_NORANDOM`, `FBF_EXPLICITANGLE`, `FBF_NOPITCH`, `FBF_NOFLASH`, `FBF_NORANDOMPUFFZ`, `FBF_PUFFTARGET`, `FBF_PUFFMASTER`, `FBF_PUFFTRACER` | `constants.zs:86-94` |
| `A_FireProjectile` | `FPF_AIMATANGLE`, `FPF_TRANSFERTRANSLATION`, `FPF_NOAUTOAIM`, `FPF_ISOFFHAND` | `constants.zs:324-327`. `FPF_ISOFFHAND` is declared and **never read** (`grep -rn FPF_ISOFFHAND wadsrc src` finds only this line) |
| `A_CustomPunch` | `CPF_USEAMMO`, `CPF_DAGGER`, `CPF_PULLIN`, `CPF_NORANDOMPUFFZ`, `CPF_NOTURN`, `CPF_STEALARMOR` | `constants.zs:314-319` |
| `A_RailAttack` | `RGF_SILENT`, `RGF_NOPIERCING`, `RGF_EXPLICITANGLE`, `RGF_FULLBRIGHT`, `RGF_CENTERZ`, `RGF_NORANDOMPUFFZ`, `RGF_ISOFFHAND` | `constants.zs:246-252`; native mirror `src/playsim/p_local.h:388-394` |
| `A_Saw` | `SF_NORANDOM`, `SF_RANDOMLIGHTMISS`, `SF_RANDOMLIGHTHIT`, `SF_RANDOMLIGHTBOTH`, `SF_NOUSEAMMOMISS`, `SF_NOUSEAMMO`, `SF_NOPULLIN`, `SF_NOTURN`, `SF_STEALARMOR`, `SF_NORANDOMPUFFZ` | `constants.zs:31-40` |
| `A_GunFlash` | `GFF_NOEXTCHANGE` | `constants.zs:80` |
| `A_SelectWeapon` | `SWF_SELECTPRIORITY` | `constants.zs:216` |
| `A_ZoomFactor` | `ZOOM_INSTANT`, `ZOOM_NOSCALETURNING` | `weapons.zs:10-11` |
| `A_WeaponOffset` / `A_OverlayOffset` | `WOF_KEEPX`, `WOF_KEEPY`, `WOF_ADD`, `WOF_INTERPOLATE`, `WOF_RELATIVE`, `WOF_ZEROY` | `constants.zs:758-763` |
| `A_OverlayFlags` | `PSPF_ADDWEAPON`, `PSPF_ADDBOB`, `PSPF_POWDOUBLE`, `PSPF_CVARFAST`, `PSPF_ALPHA`, `PSPF_RENDERSTYLE`, `PSPF_FLIP`, `PSPF_FORCEALPHA`, `PSPF_FORCESTYLE`, `PSPF_MIRROR`, `PSPF_PLAYERTRANSLATED`, `PSPF_PIVOTPERCENT`, `PSPF_INTERPOLATE` | `constants.zs:769-781` |
| `AimLineAttack` | `ALF_FORCENOSMART`, `ALF_CHECK3D`, `ALF_CHECKNONSHOOTABLE`, `ALF_CHECKCONVERSATION`, `ALF_NOFRIENDS`, `ALF_PORTALRESTRICT`, `ALF_NOWEAPONCHECK`, `ALF_IGNORENOAUTOAIM`, **`ALF_ISOFFHAND`** | `constants.zs:925-933`; native `p_local.h:309-317` |
| `LineAttack` | `LAF_ISMELEEATTACK`, `LAF_NORANDOMPUFFZ`, `LAF_NOIMPACTDECAL`, `LAF_NOINTERACT`, `LAF_TARGETISSOURCE`, `LAF_OVERRIDEZ`, `LAF_ABSOFFSET`, `LAF_ABSPOSITION`, **`LAF_ISOFFHAND`** | `constants.zs:938-946`; native `p_local.h:322-330` |
| `LineTrace` | `TRF_ABSPOSITION`, `TRF_ABSOFFSET`, `TRF_THRUSPECIES`, `TRF_THRUACTORS`, `TRF_THRUBLOCK`, `TRF_THRUHITSCAN`, `TRF_NOSKY`, `TRF_ALLACTORS`, `TRF_SOLIDACTORS`, `TRF_BLOCKUSE`, `TRF_BLOCKSELF`, **`TRF_ISOFFHAND`**, **`TRF_USEWEAPON`** | `constants.zs:951-963`; native `p_local.h:338-350` |

Overlay actions on `Actor` (`actor.zs:1323-1334`): `A_Overlay`, `A_WeaponOffset`, `A_OverlayScale`,
`A_OverlayRotate`, `A_OverlayPivot`, `A_OverlayPivotAlign`, `A_OverlayVertexOffset`, `A_OverlayOffset`,
`A_OverlayFlags`, `A_OverlayAlpha`, `A_OverlayRenderStyle`, `A_OverlayTranslation`; plus
`A_ClearOverlays` (`actor.zs:1310`), `OverlayID`, `OverlayX`, `OverlayY` (`actor.zs:953-955`). What they
draw is in `11_HUD_MODELS.md`.

### 2.6 `PSprite` (`player.zs:2932-3021`)

Fields, all native: `CurState` (readonly), `Caller`, `Next` (readonly), `Owner` (readonly), `Sprite`,
`Frame`, `ID` (readonly), `processPending`, `x`, `y`, `oldx`, `oldy`, `baseScale`, `pivot`, `scale`,
`rotation`, `HAlign`, `VAlign`, `Coord0`..`Coord3`, `alpha`, `firstTic`, `InterpolateTic`, `Tics`,
`Translation`, and the flag bits `bAddWeapon`, `bAddBob`, `bPowDouble`, `bCVarFast`, `bFlip`, `bMirror`,
`bPlayerTranslated`, `bPivotPercent`, `bInterpolate` (`player.zs:2945-2980`). Methods: `SetState(state,
pending)` (native, `player.zs:2982`), `Tick()` (`player.zs:2990`), `ResetInterpolation()`
(`player.zs:3015`). `PlayerInfo` side: `SetPsprite`, `SetSafeFlash`, `GetPSprite`, `FindPSprite`
(`player.zs:3140-3143`). `GetPSprite(PSP_OFFHANDWEAPON)` creates the layer with `OffhandWeapon` as
caller, and returns null if there is no offhand weapon (`p_pspr.cpp:326-335`).

### 2.7 `PlayerPawn` (`wadsrc/static/zscript/actors/player/player.zs:13`)

**Fields**

| Field | Line | Property |
|---|---|---|
| `crouchsprite` | `player.zs:21` | `Player.CrouchSprite` (`thingdef_properties.cpp:1697`) |
| `MaxHealth`, `BonusHealth`, `MugShotMaxHealth`, `RunHealth` | `player.zs:22-25` | `Player.MaxHealth` `player.zs:74`, `Player.MugShotMaxHealth` `player.zs:75`, `Player.RunHealth` `player.zs:76` |
| `InvFirst`, `InvSel` | `player.zs:27-28` | inventory bar cursor |
| `SoundClass` | `player.zs:29` | `Player.SoundClass` (`thingdef_properties.cpp:1467`) |
| `Portrait` | `player.zs:30` | `Player.Portrait` `player.zs:79` |
| `Slot[10]` | `player.zs:31` | `Player.WeaponSlot` (`thingdef_properties.cpp:1791-1810`) |
| `HexenArmor[5]` | `player.zs:32` | `Player.HexenArmor` (`thingdef_properties.cpp:1778`) |
| `JumpZ` | `player.zs:35` | `Player.JumpZ` `player.zs:68`, default 8 (`player.zs:120`) |
| `GruntSpeed`, `FallingScreamMinSpeed`, `FallingScreamMaxSpeed` | `player.zs:36-37` | `player.zs:69-70` |
| `ViewHeight` | `player.zs:38` | `Player.ViewHeight` `player.zs:71`, default 41 (`player.zs:123`) |
| `ForwardMove1/2`, `SideMove1/2` | `player.zs:39-40` | `Player.ForwardMove`, `Player.SideMove` (`thingdef_properties.cpp:1654`, `thingdef_properties.cpp:1668`) |
| `ScoreIcon` | `player.zs:41` | `Player.ScoreIcon` (`thingdef_properties.cpp:1682`) |
| `SpawnMask` | `player.zs:42` | `Player.SpawnClass` (`thingdef_properties.cpp:1622`) |
| `MorphWeapon` | `player.zs:43` | `Player.MorphWeapon` `player.zs:77` |
| `AttackZOffset` | `player.zs:44` | `Player.AttackZOffset` `player.zs:67`, default 8 (`player.zs:119`). Used for the non-VR shot height (`p_map.cpp:4754`); in VR the origin is the hand (§6) |
| `UseRange` | `player.zs:45` | `Player.UseRange` `player.zs:72`, default 64 (`player.zs:124`) |
| `AirCapacity` | `player.zs:46` | `player.zs:73` |
| `FlechetteType` | `player.zs:47` | `player.zs:78` |
| `DamageFade` | `player.zs:48` | `Player.DamageScreenColor` (`thingdef_properties.cpp:1717`) |
| `FlyBob`, `ViewBob`, `ViewBobSpeed`, `WaterClimbSpeed` | `player.zs:49-52` | `player.zs:81-84` |
| `FullHeight`, `curBob`, `prevBob` | `player.zs:53-55` | run-time |
| meta `HealingRadiusType`, `InvulMode`, `Face`, `TeleportFreezeTime`, `ColorRangeStart`, `ColorRangeEnd` | `player.zs:57-62` | `Player.HealRadiusType` `player.zs:65`, `Player.InvulnerabilityMode` `player.zs:66`, `Player.Face` (`thingdef_properties.cpp:1479`), `Player.TeleportFreezeTime` `player.zs:80`, `Player.ColorRange` (`thingdef_properties.cpp:1506`) |
| `footstepCounter`, `footstepLength`, `footstepFoot` | `player.zs:1824-1826` | footstep system |

Other native `Player.` properties: `DisplayName` (`thingdef_properties.cpp:1458`), `ColorSet`
(`thingdef_properties.cpp:1521`), `ColorSetFile` (`thingdef_properties.cpp:1577`), `ClearColorSet`
(`thingdef_properties.cpp:1603`), `StartItem` (`thingdef_properties.cpp:1750-1773`).

**No fork-specific `Player.` property or `PlayerPawn` field was found.** The search was
`grep -n "property\|flagdef" player.zs` plus the native list above; the VR additions to the pawn are the
`Actor` fields in `_BASELINE_FACTS.md` §1 and the per-hand functions below.

**Flags** (`player.zs:86-91`): `+PLAYERPAWN.NOTHRUSTWHENINVUL`, `CANSUPERMORPH`, `CROUCHABLEMORPH`,
`WEAPONLEVEL2ENDED`, `MAKEFOOTSTEPS`.

**Virtuals and methods**

| Member | Line | Called from / notes |
|---|---|---|
| `PlayerThink()` | `player.zs:1734` | native caller `src/playsim/p_user.cpp:1356`; the prediction loop runs it again (`p_user.cpp:1594`) |
| `CheckFOV`, `CheckCheats`, `CheckFrozen`, `CheckCrouch`, `CrouchMove`, `CanCrouch` | `player.zs:1031`, `player.zs:1078`, `player.zs:1103`, `player.zs:1194`, `player.zs:1148`, `player.zs:1137` | `PlayerThink` |
| `DeathThink()` | `player.zs:731` | `player.zs:1767-1770` |
| `MorphPlayerThink()` | `player.zs:262` | `player.zs:1780-1783` |
| `CheckPitch`, `HandleMovement`, `MovePlayer`, `CheckJump`, `CheckMoveUpDown`, `TweakSpeeds`, `ApplyAirControl`, `CalcHeight`, `MakeFootsteps` | `player.zs:1460`, `player.zs:1612`, `player.zs:1340`, `player.zs:1514`, `player.zs:1565`, `player.zs:1287`, `player.zs:1328`, `player.zs:604`, `player.zs:1858` | movement: see `09_MOVEMENT.md` and `26_PHYSICS` |
| `CheckUndoMorph`, `CheckPoison`, `CheckDegeneration`, `CheckAirSupply` | `player.zs:1643`, `player.zs:1666`, `player.zs:1686`, `player.zs:1711` | end of `PlayerThink` (`player.zs:1796`, `player.zs:1811-1813`) |
| `TickPSprites()` | `player.zs:551` | `player.zs:1798`; also in `DeathThink` (`player.zs:738`) |
| `CheckWeaponChange()` | `player.zs:506` | `player.zs:580` |
| `CheckWeaponFire(hand)` | `player.zs:463` | `player.zs:583-584` |
| `FireWeapon(state, hand)`, `FireWeaponAlt(state, hand)` | `player.zs:389`, `player.zs:424` | `CheckWeaponFire`, `A_ReFire` |
| `CheckWeaponButtons(hand)` (native) | `player.zs:2861` | `player.zs:587-588`; body `p_pspr.cpp:748-778` |
| `BringUpWeapon()` | `player.zs:1926` | native wrapper `p_pspr.cpp:650-656` |
| `DropWeapon(hand)` | `player.zs:2082` | also on death, once per hand (`p_interaction.cpp:674-687`) |
| `BestWeapon(ammotype, hand)`, `PickNewWeapon(ammotype, hand)` | `player.zs:2017`, `player.zs:2109` | |
| `CheckWeaponSwitch(ammotype)` | `player.zs:357` | on ammo pickup (`ammo.zs:123-126`) |
| `PickWeapon(slot, checkammo, hand)` | `player.zs:2423` | `slot` command (`g_game.cpp:352-372`) |
| `PickNextWeapon(hand)`, `PickPrevWeapon(hand)` | `player.zs:2567`, `player.zs:2623` | `weapnext`, `weapprev` (`g_game.cpp:414-430`, `g_game.cpp:447-463`) |
| `FindMostRecentWeapon(hand)` | `player.zs:2516` | |
| **`SwitchWeaponHand(hand)`** (fork) | `player.zs:2488` | `switchhand` command (`g_game.cpp:335-349`) |
| `GiveDefaultInventory()` | `player.zs:2135` | on spawn (`g_game.cpp:1563-1566`) |
| `GiveDeathmatchInventory()` | `player.zs:2227` | `p_mobj.cpp:5786` |
| `FilterCoopRespawnInventory(oldplayer, weap)` | `player.zs:919` | `p_mobj.cpp:5795` |
| `OnRespawn()` | `player.zs:272` | `p_mobj.cpp:5809` |
| `PlayerFinishLevel(mode, flags)` | `player.zs:2284` | `g_game.cpp:1487` |
| `GetMaxHealth(withupgrades)` | `player.zs:2249` | native `p_mobj.cpp:7917` |
| `GetTeleportFreezeTime()` | `player.zs:2262` | `src/playsim/p_teleport.cpp:230` |
| `ResetAirSupply(playgasp)` | `player.zs:2813` | `p_mobj.cpp:5758` |
| `PlayIdle`, `PlayRunning`, `PlayAttacking`, `PlayAttacking2` | `player.zs:240`, `player.zs:246`, `player.zs:252`, `player.zs:257` | body animation |
| `BobWeapon(ticfrac)`, `BobWeapon3D(ticfrac)` | `player.zs:2682`, `player.zs:2784` | `p_pspr.cpp:674`, `p_pspr.cpp:705`; result dropped in VR (§2.1) |
| `GetPainFlash()` | `player.zs:2796` | `v_blend.cpp:152` |
| `PreTravelled()`, `Travelled()` | `player.zs:2837`, `player.zs:2849` | `g_level.cpp:1760-1764` |
| `MorphPlayer`, `UndoPlayerMorph`, `ActivateMorphWeapon` | `player_morph.zs:98`, `player_morph.zs:221`, `player_morph.zs:53` | §11 |
| `CheatGive`, `CheatTake`, `CheatSetInv`, `CheatMorph`, `CheatTakeWeaps`, `CheatSuicide` (native), `CheatTakeType` | `wadsrc/static/zscript/actors/player/player_cheat.zs:51`, `player_cheat.zs:281`, `player_cheat.zs:404`, `player_cheat.zs:429`, `player_cheat.zs:460`, `player_cheat.zs:44`, `player_cheat.zs:267` | native callers `src/m_cheat.cpp:559`, `m_cheat.cpp:584`, `m_cheat.cpp:595`, `m_cheat.cpp:606` |
| `AutoUseHealth`, `AutoUseStrifeHealth` | `player_inventory.zs:249`, `player_inventory.zs:290` | `p_interaction.cpp:844`, `p_interaction.cpp:860` |
| `InvNext`, `InvPrev` (ui) | `player_inventory.zs:63`, `player_inventory.zs:94` | `g_game.cpp:500`, `g_game.cpp:512` |
| `GetFlechetteItem()` | `player_inventory.zs:339` | `g_game.cpp:597` |
| natives: `GetPrintableDisplayName`, `CheckMusicChange`, `CheckEnvironment`, `CheckUse`, `MarkPlayerSounds` | `player.zs:2857-2862` | |
| overrides: `Tick` `player.zs:148`, `BeginPlay` `player.zs:186`, `PostBeginPlay` `player.zs:203`, `Die` `player.zs:832`, `GetObituary` `player.zs:295` | | |

### 2.8 `PlayerInfo` (`player.zs:3040-3244`)

Fields, each `native`, in file order (`player.zs:3046-3136`): `mo`, `playerstate`, `buttons` (readonly),
`original_oldbuttons`, `cls`, `DesiredFOV`, `FOV`, `viewz`, `viewheight`, `deltaviewheight`, `bob`, `vel`,
`centering`, `turnticks`, **`resetDoomYaw`** (`player.zs:3060`), `attackdown`, **`ohattackdown`**
(`player.zs:3062`), `usedown`, `oldbuttons`, `health`, `inventorytics`, `CurrentPlayerClass`, `frags[]`,
`fragcount`, `lastkilltime`, `multicount`, `spreecount`, `WeaponState`, `ReadyWeapon`, `PendingWeapon`,
**`OffhandWeapon`** (`player.zs:3076`), `psprites`, `cheats`, `timefreezer`, `refire`, `inconsistent`,
`waiting`, `killcount`, `itemcount`, `secretcount`, `damagecount`, `bonuscount`, `hazardcount`,
`hazardinterval`, `hazardtype`, `poisoncount`, `poisontype`, `poisonpaintype`, `poisoner`, `attacker`,
`extralight`, `fixedcolormap`, `fixedlightlevel`, `morphtics`, `MorphedPlayerClass`, `MorphStyle`,
`MorphExitFlash`, `PremorphWeapon`, **`PremorphWeaponOffhand`** (`player.zs:3104`), `chickenPeck`,
`jumpTics`, `onground`, **`keepmomentum`** (`player.zs:3108`), `respawn_time`, `camera`, `air_finished`,
`LastDamageType`, `MUSINFOactor`, `MUSINFOtics`, `settings_controller`, `crouching`, `crouchdir`, `bot`,
`BlendR/G/B/A`, `LogText`, `MinPitch`, `MaxPitch`, `crouchfactor`, `crouchoffset`, `crouchviewdelta`,
`ConversationNPC`, `ConversationPC`, `ConversationNPCAngle`, `ConversationFaceTalker`, `weapons`
(a `WeaponSlots`), `cmd`, `original_cmd` (readonly), **`PlayInVR`** (readonly, `player.zs:3136`). The four
bold weapon fields and `PlayInVR` are the fork's additions that this report relies on; whether
`resetDoomYaw` and `keepmomentum` exist upstream was not checked.

Methods (`player.zs:3138-3244`): `PoisonPlayer`, `PoisonDamage`, `SetPsprite`, `SetSafeFlash`,
`GetPSprite`, `FindPSprite`, `SetLogNumber`, `SetLogText`, `SetSubtitleNumber`, `Resurrect`,
`GetUserName`, `GetColor`, `GetDisplayColor`, `GetColorSet`, `GetPlayerClassNum`, `GetSkin`,
`GetSkinCount`, `GetNeverSwitch`, `GetGender`, `GetTeam`, `GetAutoaim`, `GetNoAutostartMap`,
`GetWBobSpeed`, `GetWBobFire`, `GetMoveBob`, `GetFViewBob`, `GetStillBob`, `SetFOV`, `SetSkin`,
`GetClassicFlight`, `SendPitchLimits`, `HasWeaponsInSlot` (all native, `player.zs:3138-3170`); deprecated
forwards `MorphPlayer`, `UndoPlayerMorph`, `DropWeapon`, `BringUpWeapon` (`player.zs:3173-3192`);
`IsTotallyFrozen` (`player.zs:3197`), `Uncrouch` (`player.zs:3205`), `fragSum` (`player.zs:3219`),
`GetDeltaViewHeight` (`player.zs:3239`).

Related structs: `UserCmd` (`player.zs:2-11`), `PlayerClass` with `Type`, `Flags`, `Skins`, `CheckSkin`,
`EnumColorsets`, `GetColorsetName` (`player.zs:3246-3255`), `PlayerSkin` (`player.zs:3257-3269`), `Team`
(`player.zs:3271-3286`).

### 2.9 The damage surface

| Member | Line |
|---|---|
| `Actor.DamageMobj(inflictor, source, damage, mod, flags=0, angle=0)` (native virtual) | `actor.zs:801` |
| `Actor.Die(source, inflictor, dmgflags, MeansOfDeath)` (native virtual) | `actor.zs:519` |
| `DoSpecialDamage(target, damage, type)` (on the inflictor), `TakeSpecialDamage(inflictor, source, damage, type)` (on the target) | `actor.zs:517-518` |
| `ApplyKickback(inflictor, source, damage, angle, mod, flags)` (virtual) | `interaction.zs:4` |
| `OnDrain(victim, damage, dmgtype)` (virtual) | `actor.zs:681` |
| `OkayToSwitchTarget(other)` (native virtual) | `actor.zs:694` |
| `GetObituary(victim, inflictor, mod, playerattack)` (virtual) | `actor.zs:668` |
| `GetGibHealth()`, `GetDeathHeight()` (virtuals) | `actor.zs:634`, `actor.zs:646` |
| `TriggerPainChance(mod, forcedPain)` | `actor.zs:800` |
| `PoisonMobj(inflictor, source, damage, duration, period, type)` | `actor.zs:802` |
| `GiveBody(num, max=0)` | `actor.zs:721` |
| `ApplyDamageFactor(type, damage)`, `GetModifiedDamage(type, damage, passive, ...)`, static `ApplyDamageFactors(itemcls, type, damage, defdamage)` | `actor.zs:775`, `actor.zs:776`, `actor.zs:700` |
| `GetMissileDamage(mask, add, ptr)`, `SetDamage(dmg)` | `actor.zs:952`, `actor.zs:748` |
| `RadiusAttack(...)`, `GetRadiusDamage(...)`, `A_Explode(...)`, `A_RadiusDamageSelf(...)`, `A_RadiusThrust(...)` | `actor.zs:1263`, `actor.zs:1262`, `wadsrc/static/zscript/actors/attacks.zs:702`, `actor.zs:1261`, `attacks.zs:771` |
| `A_DamageSelf/Target/Master/Tracer/Children/Siblings` | `actor.zs:1286-1291` |
| `A_KillTarget/Master/Tracer/Children/Siblings` | `actor.zs:1292-1296` |
| `A_RemoveTarget/Master/Tracer/Children/Siblings` | `actor.zs:1297-1301` |
| `A_SetHealth`, `A_ResetHealth` | `actor.zs:1305-1306` |
| `A_Die(type)`, `A_Pain`, `A_NoBlocking`, `A_Fall`, `A_Scream`, `A_XScream`, `A_BossDeath`, `A_Burst` | `actor.zs:1077`, `actor.zs:1175`, `actor.zs:1176`, `actor.zs:1177`, `actor.zs:1419`, `actor.zs:1427`, `actor.zs:1183`, `actor.zs:1260` |
| fields `Health`, `StartHealth`, `DamageType`, `DamageTypeReceived`, `PainType`, `DeathType`, `PainChance`, `PainThreshold`, `WoundHealth`, `DamageFactor`, `DamageMultiply`, `RadiusDamageFactor`, `SelfDamageFactor`, `Stamina`, `Mass`, `Score` | `actor.zs:143`, `actor.zs:160`, `actor.zs:178`, `actor.zs:179`, `actor.zs:237`, `actor.zs:238`, `actor.zs:236`, `actor.zs:175`, `actor.zs:256`, `actor.zs:239`, `actor.zs:240`, `actor.zs:252`, `actor.zs:253`, `actor.zs:173`, `actor.zs:165`, `actor.zs:171` |
| poison fields `PoisonDamage`, `PoisonDuration`, `PoisonPeriod`, `PoisonDamageType`, and the four `...Received` fields, `Poisoner` | `actor.zs:211-219` |
| meta `Obituary`, `HitObituary`, `DeathHeight`, `BurnHeight`, `GibHealth`, `ExplosionRadius`, `ExplosionDamage`, `DontHurtShooter` | `actor.zs:279-290` |
| native properties `Damage` (number or expression), `DamageType`, `PainType`, `DeathType`, `DamageFactor`, `PainChance`, `PoisonDamage`, `DropItem` | `thingdef_properties.cpp:650`, `thingdef_properties.cpp:924`, `thingdef_properties.cpp:934`, `thingdef_properties.cpp:944`, `thingdef_properties.cpp:954`, `thingdef_properties.cpp:608`, `thingdef_properties.cpp:984`, `thingdef_properties.cpp:720` |
| ZScript `DamageFunction` default-block entry | `src/scripting/zscript/zcc_compile_doom.cpp:714` |
| `DMG_NO_ARMOR`, `DMG_INFLICTOR_IS_PUFF`, `DMG_THRUSTLESS`, `DMG_FORCED`, `DMG_NO_FACTOR`, `DMG_PLAYERATTACK`, `DMG_FOILINVUL`, `DMG_FOILBUDDHA`, `DMG_NO_PROTECT`, `DMG_USEANGLE`, `DMG_NO_PAIN`, `DMG_EXPLOSION`, `DMG_NO_ENHANCE` | `constants.zs:981-993`; native `p_local.h:452-464` |
| `DMSS_FOILINVUL`, `DMSS_AFFECTARMOR`, `DMSS_KILL`, `DMSS_NOFACTOR`, `DMSS_FOILBUDDHA`, `DMSS_NOPROTECT`, `DMSS_EXFILTER`, `DMSS_EXSPECIES`, `DMSS_EITHER`, `DMSS_INFLICTORDMGTYPE` | `constants.zs:617-626`; native `p_actionfunctions.cpp:3985-3994` |
| `KILS_FOILINVUL`, `KILS_KILLMISSILES`, `KILS_NOMONSTERS`, `KILS_FOILBUDDHA`, `KILS_EXFILTER`, `KILS_EXSPECIES`, `KILS_EITHER` | `constants.zs:605-611` |
| `RMVF_MISSILES`, `RMVF_NOMONSTERS`, `RMVF_MISC`, `RMVF_EVERYTHING`, `RMVF_EXFILTER`, `RMVF_EXSPECIES`, `RMVF_EITHER` | `constants.zs:640-646` |
| `XF_HURTSOURCE`, `XF_NOTMISSILE`, `XF_EXPLICITDAMAGETYPE`, `XF_NOSPLASH`, `XF_THRUSTZ`, `XF_THRUSTLESS`, `XF_NOALLIES`, `XF_CIRCULAR`, `XF_CIRCULARTHRUST` | `constants.zs:266-274` |
| `RADF_HURTSOURCE`, `RADF_NOIMPACTDAMAGE`, `RADF_SOURCEISSPOT`, `RADF_NODAMAGE`, `RADF_THRUSTZ`, `RADF_OLDRADIUSDAMAGE`, `RADF_THRUSTLESS`, `RADF_NOALLIES`, `RADF_CIRCULAR`, `RADF_CIRCULARTHRUST` | `constants.zs:1287-1296` |
| `MRF_*` morph flags (17 values plus `MRF_STANDARDUNDOING`) | `constants.zs:222-240` |

### 2.10 Lump keywords

**LOCKDEFS** (`src/gamedata/a_keys.cpp`). Top level: `Lock <n> [game] { ... }` and `ClearLocks`
(`a_keys.cpp:440-449`); anything else is an error (`a_keys.cpp:452`). Inside a lock
(`a_keys.cpp:155-162`, cases `a_keys.cpp:273-336`): `Any { key key ... }` (`a_keys.cpp:275-283`),
`Message "text"` (`a_keys.cpp:286-289`), `RemoteMessage "text"` (`a_keys.cpp:291-294`),
`Mapcolor r g b` (`a_keys.cpp:296-304`), `LockedSound "a", "b", ...` (`a_keys.cpp:306-322`), or a bare
class name, which is one required key (`a_keys.cpp:324-335`).

**MAPINFO `DamageType <name> { ... }`** (`src/gamedata/g_mapinfo.cpp:2554`; body
`src/gamedata/info.cpp:941-979`): `Factor = <float>` (`info.cpp:951-957`), `Obituary = "text"`
(`info.cpp:958-963`), `ReplaceFactor` (`info.cpp:964-967`), `NoArmor` (`info.cpp:968-971`).

**GAMEINFO** `playerclasses` and `addplayerclasses` (`src/gamedata/gi.cpp:380-381`).

**KEYCONF** commands in this area: `addplayerclass <class> [nomenu]`
(`src/gamedata/keysections.cpp:277-315`), `clearplayerclasses` (`keysections.cpp:252-271`), `setslot`,
`addslot`, `weaponsection`, `addslotdefault` (`a_weapons.cpp:559`, `a_weapons.cpp:629`,
`a_weapons.cpp:668`, `a_weapons.cpp:704`).

### 2.11 Console commands that select weapons

| Command | Line | What it does |
|---|---|---|
| `slot <n> [hand]` | `g_game.cpp:352-372` | `PickWeapon(n, checkammo, hand)`; the result is sent as an item use |
| `weapnext [hand]`, `weapprev [hand]` | `g_game.cpp:414-430`, `g_game.cpp:447-463` | `PickNextWeapon(hand)` / `PickPrevWeapon(hand)`; sent as an item use |
| `switchhand <0\|1>` | `g_game.cpp:335-349` | calls `SwitchWeaponHand(hand)` on the local pawn directly |
| `weapdrop [hand]` | `g_game.cpp:570-579` | drops that hand's weapon |
| `invdrop`, `drop <class> [amount] [subclass]` | `g_game.cpp:561-567`, `g_game.cpp:581-592` | |

Stock menu rows: `weapnext 1`, `weapprev 1`, `switchhand 1`, `switchhand 0`
(`wadsrc/static/menudef.txt:781-784`), `+oh_attack`, `+oh_altatk` (`menudef.txt:581-582`),
`weapdrop 1` (`menudef.txt:861`).

### 2.12 Monster AI natives and flags (names and lines; behaviour in §12)

Functions: `A_Look` `actor.zs:1178`, `A_Look2` `actor.zs:1194`, `A_LookEx` `actor.zs:1254`, `A_Chase`
`actor.zs:1179`, `A_DoChase` `actor.zs:1180`, `A_VileChase` `actor.zs:1181`, `A_FastChase`
`actor.zs:1189`, `A_ExtChase` `actor.zs:1227`, `A_Wander` `actor.zs:1193`, `A_Face` `actor.zs:1154`,
`A_FaceTarget` `actor.zs:1156`, `A_FaceTracer` `actor.zs:1160`, `A_FaceMaster` `actor.zs:1164`,
`A_FaceMovementDirection` `actor.zs:1309`, `A_FaceConsolePlayer` `actor.zs:1049`, `A_ClearTarget`
`actor.zs:1061`, `A_ClearLastHeard` `actor.zs:1269`, `A_SetChaseThreshold` `actor.zs:1308`,
`A_SetSpecies` `actor.zs:1307`, `A_MonsterRefire` `actor.zs:1253`, `A_SpawnProjectile` `actor.zs:1212`,
`A_CustomRailgun` `actor.zs:1213`, `A_CustomMeleeAttack` `actor.zs:1258`, `A_CustomComboAttack`
`actor.zs:1259`, `A_CustomBulletAttack` `attacks.zs:47`, `A_BasicAttack` `attacks.zs:861`,
`A_SeekerMissile` `actor.zs:1210`, `A_Weave` `actor.zs:1248`, `A_Teleport` `actor.zs:1250`, `A_Warp`
`actor.zs:1251`, `A_Respawn` `actor.zs:1265`, `A_BossDeath` `actor.zs:1183`, `A_RearrangePointers`
`actor.zs:1319`, `A_TransferPointer` `actor.zs:1320`, `A_CopyFriendliness` `actor.zs:1321`,
`A_ChangeFlag` `actor.zs:1230`, `A_Jump` `actor.zs:1211`; movement and sight helpers `CheckMeleeRange`
`actor.zs:799`, `CheckMissileRange` `actor.zs:835`, `CheckSight` `actor.zs:806`, `IsVisible`
`actor.zs:807`, `HitFriend` `actor.zs:809`, `MonsterMove` `actor.zs:810`, `TryWalk` `actor.zs:821`,
`TryMove` `actor.zs:831`, `NewChaseDir` `actor.zs:833`, `RandomChaseDir` `actor.zs:834`,
`LookForMonsters` `actor.zs:867`, `LookForTid` `actor.zs:868`, `LookForEnemies` `actor.zs:869`,
`LookForPlayers` `actor.zs:870`, `SoundAlert` `actor.zs:727`, `SetFriendPlayer` `actor.zs:726`,
`GetSpecies` `actor.zs:874`, `Howl` `actor.zs:876`, `RaiseActor` `actor.zs:1245`, `CanRaise`
`actor.zs:1246`, `Revive` `actor.zs:1247`, `CanResurrect` `actor.zs:575`.

Jumps and checks (`checks.zs`): `A_JumpIf` :10, `A_JumpIfHealthLower` :22, `A_JumpIfCloser` :45,
`A_JumpIfTracerCloser` :62, `A_JumpIfMasterCloser` :67, `A_JumpIfTargetOutsideMeleeRange` :78,
`A_JumpIfTargetInsideMeleeRange` :83, `A_CheckSight` :132, `A_CheckSightOrRange` :137, `A_CheckRange`
:142, `A_CheckSpecies` :195, `A_CheckLOF` :213, `A_JumpIfTargetInLOS` :218, `A_JumpIfInTargetLOS` :223,
`A_CheckProximity` :228, `A_CheckBlock` :242, `A_JumpIfHigherOrLower` :258.

Flag constants: `CHF_*` for `A_Chase` (`constants.zs:136-148`), `LOF_*` for `A_LookEx`
(`constants.zs:154-159`), `JLOSF_*` for the LOS jumps (`constants.zs:173-185`), `CMF_*` for
`A_SpawnProjectile` (`constants.zs:53-61`), `CBAF_*` for `A_CustomBulletAttack` (`constants.zs:67-74`).

AI fields: `goal` `actor.zs:188`, `LastLookActor` `actor.zs:154`, `LastLookPlayerNumber` `actor.zs:191`,
`movedir` `actor.zs:144`, `movecount` `actor.zs:146`, `strafecount` `actor.zs:147`, `DefThreshold`
`actor.zs:157`, `TIDtoHate` `actor.zs:168`, `MeleeRange` `actor.zs:174`, `Species` `actor.zs:186`,
`MinMissileChance` `actor.zs:189`, `MissileChanceMult` `actor.zs:190`, `FriendPlayer` `actor.zs:222`,
`DesignatedTeam` `actor.zs:204`; properties `ReactionTime` `actor.zs:322`, `MaxTargetRange`
`actor.zs:345`, `MeleeThreshold` `actor.zs:346`, `MeleeRange` `actor.zs:347`, `MinMissileChance`
`actor.zs:352`, `MissileChanceMult` `actor.zs:353`, `Species` `actor.zs:367`, `FriendlySeeBlocks`
`actor.zs:378`. No field or property named `TargetAngle` exists (`grep -rn "TargetAngle" wadsrc/static/zscript`
returns nothing).

Actor flags a monster mod drives, with the line in `src/scripting/thingdef_data.cpp`: `FRIENDLY` :143,
`AMBUSH` :123, `LOOKALLAROUND` :218, `STANDSTILL` :219, `NOTARGET` :195, `NEVERTARGET` :290,
`NOTARGETSWITCH` :223, `QUICKTORETALIATE` :207, `NOINFIGHTING` :252, `NOINFIGHTSPECIES` :317,
`FORCEINFIGHTING` :318, `DONTHARMCLASS` :224, `DONTHARMSPECIES` :270, `DOHARMSPECIES` :284,
`HARMFRIENDS` :294, `NOFEAR` :268, `FRIGHTENED` :230, `FRIGHTENING` :320, `AVOIDMELEE` :199, `BOSS` :161,
`BOSSDEATH` :232, `ISMONSTER` :190, `COUNTKILL` :138, `SHOOTABLE` :120, `VULNERABLE` :276, `DORMANT`
:174, `ALWAYSFAST` :247, `NEVERFAST` :248, `ALWAYSRESPAWN` :249, `NEVERRESPAWN` :250,
`DONTFOLLOWPLAYERS` :343, `SEEFRIENDLYMONSTERS` :344, `NOVERTICALMELEERANGE` :258, `SUMMONEDMONSTER`
:257, `CANTSEEK` :260, `JUSTHIT` :124, `JUSTATTACKED` :125, `FULLVOLSEE` :333, `FULLVOLDEATH` :198.

Damage flags, same file: `INVULNERABLE` :173, `NODAMAGE` :239, `BUDDHA` :295, `FOILINVUL` :201,
`FOILBUDDHA` :296, `NORADIUSDMG` :180, `FORCERADIUSDMG` :214, `OLDRADIUSDMG` :241,
`FORCEZERORADIUSDMG` :316, `NOPAIN` :246, `PAINLESS` :261, `FORCEPAIN` :267, `ALLOWPAIN` :298,
`CAUSEPAIN` :299, `PIERCEARMOR` :243, `DONTTHRUST` :297, `EXTREMEDEATH` :228, `NOEXTREMEDEATH` :229,
`NOICEDEATH` :208, `ICESHATTER` :309, `DONTCORPSE` :283, `DONTGIB` :196, `DONTDRAIN` :234, `DONTMORPH`
:186, `STAYMORPHED` :192, `DONTSQUASH` :187, `DONTBLAST` :193, `DONTRIP` :251, `NOTELEOTHER` :202,
`NOTELEFRAG` :272, `LAXTELEFRAGDMG` :308, `SPECTRAL` :220, `THRUSPECIES` :265, `MTHRUSPECIES` :266,
`REFLECTIVE` :176, `SHIELDREFLECT` :225, `DEFLECT` :226, `MIRRORREFLECT` :301, `THRUREFLECT` :300,
`AIMREFLECT` :302, `HITTARGET` :303, `HITMASTER` :304, `HITTRACER` :305, `USEKILLSCRIPTS` :311,
`NOKILLSCRIPTS` :312, `POISONALWAYS` :285, `ADDITIVEPOISONDAMAGE` :278, `ADDITIVEPOISONDURATION` :279,
`NOBLOOD` :135. The whole table is `thingdef_data.cpp:115-424`.

---
## 3. `Inventory`: how a pickup becomes a carried item

### 3.1 The pickup chain

1. **Touch.** The native touch dispatch calls the virtual `Touch` (`p_mobj.cpp:1215`). `Inventory.Touch`
   swaps a voodoo doll for the real pawn (`inventory.zs:835`), asks the toucher's `CanTouchItem`
   (`inventory.zs:845`), then calls `CallTryPickup` (`inventory.zs:861`).
2. **`CallTryPickup`** (`inventory.zs:647-712`). A pawn that is the hidden half of a morph cannot pick up
   (`inventory.zs:653`). The toucher's `CanReceive` can refuse (`inventory.zs:660`). Then `CanPickup`
   (class restrictions) selects `TryPickup` (`inventory.zs:665-667`) or, unless `RESTRICTABSOLUTELY`,
   `TryPickupRestricted` (`inventory.zs:669-672`). `ALWAYSPICKUP` turns a failure into a success that
   gives nothing (`inventory.zs:678-682`). On success: quest item (`inventory.zs:686`), `TRANSFER`
   (`inventory.zs:689-703`), the toucher's `HasReceived` (`inventory.zs:705`), co-op sharing
   (`inventory.zs:708-709`).
3. **`TryPickup`** (`inventory.zs:503-587`). First every item the toucher already carries gets
   `HandlePickup(self)` (`inventory.zs:512`). If one returns true and set `bPickupGood`, the pickup is
   consumed (`inventory.zs:515-520`). The base `HandlePickup` only merges the exact same class and
   raises `Amount` up to `MaxAmount` (`inventory.zs:454-475`). If nobody handled it and `MaxAmount > 0`,
   `CreateCopy` makes the carried instance (`inventory.zs:526`), `AttachToOwner` links it
   (`inventory.zs:547`), and `AUTOACTIVATE` calls `Use(true)` (`inventory.zs:548-556`).
4. **`CreateCopy`** (`inventory.zs:422-441`). If the map item must stay or respawn, a new instance is
   spawned; otherwise the map item itself becomes the carried item.
5. **`AttachToOwner`** (`inventory.zs:744-748`): `BecomeItem` unlinks the actor from the map, clears
   `bSpecial`, moves it to `STAT_INVENTORY` and puts it in the `Held` state (`inventory.zs:368-383`);
   `AddInventory` pushes it on the list (`inventory_util.zs:31-54`).
6. Back in `Touch`: flash actor, message, sound, bonus flash, the item's special, and the item and
   secret counters (`inventory.zs:871-912`).

`Actor.GiveInventory` runs the same chain from step 2 on a freshly spawned item
(`inventory_util.zs:73-96`).

### 3.2 Leaving the inventory

`UseInventory` calls `Use(false)` and, on true, takes one unless `sv_infiniteinventory`
(`inventory_util.zs:257-280`). `TakeInventory` and `DepleteOrDestroy` either destroy the item or leave
it at 0 with `KEEPDEPLETED` (`inventory.zs:933-949`). `DropInventory` asks `CreateTossable`, throws the
result forward and calls `OnDrop` (`inventory_util.zs:290-305`); a tossed item cannot be picked up for
30 tics (`inventory.zs:789-790`, `inventory.zs:122-128`). `OnDestroy` unlinks from the owner
(`inventory.zs:187-195`). When the owner dies every item gets `OwnerDied` (`p_interaction.cpp:396-405`);
stock powerups destroy themselves there (`powerups.zs:303-306`).

### 3.3 Minimal examples

```
// A passive item: heals 1 point every 35 tics, halves fire damage taken.
class RSEmberCharm : Inventory
{
    Default
    {
        Inventory.MaxAmount 1;                 // inventory.zs:41
        Inventory.PickupMessage "Ember charm"; // inventory.zs:37
        +INVENTORY.UNDROPPABLE                 // inventory.zs:49
    }
    override void DoEffect()                   // inventory.zs:982, called at p_mobj.cpp:4007-4017
    {
        if (Owner && Owner.Health > 0 && (Level.maptime % 35) == 0)
            Owner.GiveBody(1);                 // actor.zs:721
    }
    override void ModifyDamage(int damage, Name damageType, out int newdamage, bool passive,
                               Actor inflictor, Actor source, int flags)   // inventory.zs:1174
    {
        if (passive && damageType == 'Fire') newdamage = damage / 2;
    }
}
```

**Gotchas.**

- `DoEffect` does not run for a pawn that is being predicted (`p_mobj.cpp:4003`), so it runs once per
  real tic.
- `ModifyDamage` and `AbsorbDamage` are called on **every** item in the list for every hit, with no
  check that the class overrides them (`p_mobj.cpp:8086-8095`, `p_mobj.cpp:3511-3520`). The `out`
  parameter starts as the incoming damage; write it only when you change it.
- The order of the list is newest first (`inventory_util.zs:44-46`), so the newest item modifies
  damage first.
- `Use` returns true to consume one. Returning true from a weapon-like item that should stay is the
  usual mistake; `Weapon.Use` returns false (`weapons.zs:604`).
- A scripted `GiveInventory` of a weapon does not switch to it if the player already holds any weapon
  (`inventory_util.zs:98-101`). Use `A_SelectWeapon` after it.

---

## 4. The stock item families

### 4.1 Ammo and backpacks

`Ammo` (`ammo.zs:36`) adds `BackpackAmount`, `BackpackMaxAmount`, `DropAmount`,
`DropAmmoFactorMultiplier` (`ammo.zs:38-46`) and is `KEEPDEPLETED` (`ammo.zs:50`). A subclass of an ammo
class merges into its top-most ammo parent: `GetParentAmmo` climbs to the class whose parent is `Ammo`
(`ammo.zs:73-82`), and `HandlePickup` accepts any item with the same parent (`ammo.zs:92-93`). The amount
is scaled by the skill's ammo factor and `sv_ammofactor` unless `IGNORESKILL` (`ammo.zs:99-102`). Going
from 0 to some ammo asks the pawn to consider a better weapon (`ammo.zs:123-126`; logic in
`player.zs:357-380`). `BackpackItem` is `ammo.zs:241`; its `CreateCopy` and `HandlePickup`
(`ammo.zs:254`, `ammo.zs:318`) were not traced line by line.

```
class RSCell : Ammo
{
    Default
    {
        Inventory.Amount 20;
        Inventory.MaxAmount 200;
        Ammo.BackpackAmount 20;        // ammo.zs:43
        Ammo.BackpackMaxAmount 400;    // ammo.zs:44
    }
}
```

### 4.2 Health

`Health.TryPickup` calls `GiveBody(Amount, MaxAmount)` and vanishes on success (`health.zs` is
`wadsrc/static/zscript/actors/inventory/health.zs`; `health.zs:76-88`). `MaxHealth` raises the pawn's
`BonusHealth` first (`health.zs:99-114`). `HealthPickup` is a carried, inventory-bar medkit: `Use` gives
its `health` field (`health.zs:117-127`, `health.zs:182-185`), and `HealthPickup.AutoUse`
(`health.zs:121`) feeds the auto-use paths the damage code calls (`p_interaction.cpp:1382-1387`,
`p_interaction.cpp:1401-1403`).

`P_GiveBody` (`p_mobj.cpp:903-951`): dead things are not healed (`p_mobj.cpp:905-908`); a negative
amount means "raise to this percent of max" (`p_mobj.cpp:917-925`); a positive amount is scaled by the
skill health factor (`p_mobj.cpp:931`); **and for the console player the engine fires a controller
vibration and a `healstation` haptic** (`p_mobj.cpp:939-946`). A mod that heals every tic buzzes the
controllers every tic.

### 4.3 Armor and the absorb chain

- Every player is given one `HexenArmor` and one `BasicArmor` at spawn (`player.zs:2144`,
  `player.zs:2156`). `BasicArmor` holds the points; it is `KEEPDEPLETED` with amount 0
  (`armor.zs` is `wadsrc/static/zscript/actors/inventory/armor.zs`; `armor.zs:57-71`).
- Pickups are `BasicArmorPickup` (`armor.zs:343`; properties `Armor.SaveAmount`, `SavePercent`,
  `MaxAbsorb`, `MaxFullAbsorb`, `armor.zs:351-355`; `Use` at `armor.zs:391`) and `BasicArmorBonus`
  (`armor.zs:217`; properties `armor.zs:227-234`; `Use` at `armor.zs:272`).
- **The chain.** For a player, after god modes and before health is taken, the engine calls
  `AbsorbDamage` on every carried item (`p_interaction.cpp:1363-1380`, `p_mobj.cpp:3508-3522`). Monsters
  with inventory get the same (`p_interaction.cpp:1512-1521`). `DMG_NO_ARMOR` skips it; a `PIERCEARMOR`
  inflictor sets that flag (`p_interaction.cpp:1149-1153`).
- `BasicArmor.AbsorbDamage` (`armor.zs:144-206`): nothing if the damage type is `NoArmor`
  (`armor.zs:148`); full absorb up to `MaxFullAbsorb` per tic (`armor.zs:150-155`; the per-tic counter is
  reset in `Tick`, `armor.zs:83-86`); otherwise `SavePercent` of the rest, capped by `MaxAbsorb`
  (`armor.zs:158-162`) and by the points left (`armor.zs:165-168`). When it runs out it auto-uses the
  best `BasicArmorPickup` still in the inventory (`armor.zs:172-196`). Last, the armor class's own
  damage factors are applied to what is left (`armor.zs:202-205`).
- `HexenArmor.AbsorbDamage` is `armor.zs:556-597`.
- Any item can join the chain: `PowerIronFeet` zeroes `Drowning` (`powerups.zs:770-776`), `PowerMask`
  zeroes `Fire` and `Drowning` (`powerups.zs:804-810`).

### 4.4 Keys and LOCKDEFS

`Key` (`inv_misc.zs:31-71`) is `ISKEYITEM`, `DONTGIB`, with `InterHubAmount 0` (`inv_misc.zs:35-37`). In
single player a second copy of a key is "picked up" and discarded (`inv_misc.zs:60-64`); in multiplayer
keys stay on the map (`inv_misc.zs:68-71`) and `sv_coopsharekeys` shares them (`inv_misc.zs:47-50`).

A lock is a number with a list of requirements. Each requirement is one class or an `Any { }` group
(§2.10). `P_CheckKeys` (`a_keys.cpp:471-527`): lock 0 or less always opens (`a_keys.cpp:478`); an
undefined lock number fails with a stock message (`a_keys.cpp:485-494`); otherwise the lock's check runs
(`a_keys.cpp:498`), and on failure the message is printed only on the machine whose view it is
(`a_keys.cpp:507-510`) and the first valid locked sound plays (`a_keys.cpp:512-523`). From ZScript the
same check is `Actor.CheckKeys(locknum, remote, quiet)` (`actor.zs:710`). `Key.IsLockDefined`,
`GetMapColorForLock`, `GetMapColorForKey`, `GetKeyTypeCount`, `GetKeyType` are static
(`inv_misc.zs:41-45`).

A requirement may be **any `Inventory` class**, not only a `Key` (`a_keys.cpp:174-178`); only `Key`
descendants get a key number in `special1` (`a_keys.cpp:180-186`). Deathmatch spawns give every key
whose `special1` is set (`player.zs:2229-2238`).

```
// LOCKDEFS
Lock 200
{
    RSCrystalKey
    Message "You need the crystal key"
    RemoteMessage "A crystal key opens this"
    Mapcolor 80 200 255
    LockedSound "rs/locked"
}
```

`ClearLocks` at the top of a mod's lump wipes every earlier lock, the IWAD's included
(`a_keys.cpp:444-449`). Leave it out unless that is the intent.

### 4.5 Powerups

`PowerupGiver` is the pickup; its `Use` spawns the `Powerup.Type` class, copies `EffectTics`,
`BlendColor`, `Mode`, `Strength` and three flags, and gives it to the owner (`powerups.zs:28-62`).
`Powerup.Duration` takes tics, or seconds when negative (`thingdef_properties.cpp:1418-1419`).

`Powerup` life cycle: `CreateCopy` calls `InitEffect` (`powerups.zs:151-175`); `Tick` counts
`EffectTics` down and destroys the item at 0 (`powerups.zs:89-99`); `DoEffect` handles the colormap
(`powerups.zs:208-231`); `OnDestroy` calls `EndEffect` (`powerups.zs:252-256`); the owner's death destroys
it (`powerups.zs:303-306`). Picking up the same power again adds time with `ADDITIVETIME`, else refreshes
if longer; a power with more than `BLINKTHRESHOLD` (128) tics left refuses a non-`ALWAYSPICKUP` copy
(`powerups.zs:108-143`, `inventory.zs:10`).

| Class | Line | Effect, and where it is checked |
|---|---|---|
| `PowerInvulnerable` | `powerups.zs:317` | sets `bInvulnerable` every tic (`powerups.zs:335`, `powerups.zs:360`); `Reflective` mode sets `bReflective` (`powerups.zs:340-343`). Damage code: `p_interaction.cpp:1129`, `p_interaction.cpp:1355-1361` |
| `PowerStrength` | `powerups.zs:467` | looked up by the fist (`wadsrc/static/zscript/actors/doom/weaponfist.zs:71`) and MBF21 punch (`wadsrc/static/zscript/actors/mbf21.zs:376`) |
| `PowerInvisibility`, `PowerGhost`, `PowerShadow` | `powerups.zs:526`, `powerups.zs:733`, `powerups.zs:744` | `InitEffect`/`DoEffect`/`EndEffect` at `powerups.zs:542`, `powerups.zs:568`, `powerups.zs:617`; changes the held weapon's look in `AlterWeaponSprite` (`powerups.zs:647`). Bodies not traced |
| `PowerIronFeet` | `powerups.zs:761` | no drowning damage; resets air every tic (`powerups.zs:770-784`); sector damage checks it (`src/playsim/p_spec.cpp:472`, `p_spec.cpp:673`) |
| `PowerMask` | `powerups.zs:794` | also no fire damage (`powerups.zs:804-810`) |
| `PowerLightAmp`, `PowerTorch` | `powerups.zs:829`, `powerups.zs:883` | renderer looks them up by class (`src/rendering/hwrenderer/scene/hw_drawinfo.cpp:339-340`, `v_blend.cpp:331-332`) |
| `PowerFlight` | `powerups.zs:936` | sets `bFly`, `bNoGravity` (`powerups.zs:955-956`); never runs out in single player on an `infinite_flight` level (`powerups.zs:976-979`) |
| `PowerWeaponLevel2` | `powerups.zs:1065` | swaps **both hands'** weapons to their `POWERED_UP` sister (`powerups.zs:1090-1091`, `powerups.zs:1094-1136`); read at `weapons.zs:589-593`, `player.zs:1963-1968`, `player.zs:2022` |
| `PowerSpeed` | `powerups.zs:1164` | `GetSpeedFactor` returns its `Speed` (`powerups.zs:1179-1182`), read by `player.zs:1320` |
| `PowerMinotaur` | `powerups.zs:1270` | timer for the Hexen summon (`wadsrc/static/zscript/actors/raven/minotaur.zs:637`) |
| `PowerTargeter` | `powerups.zs:1285` | owns the three `PSP_TARGET*` layers (`p_pspr.cpp:315-320`) |
| `PowerFrightener` | `powerups.zs:1439` | sets `CF_FRIGHTENING` on the player (`powerups.zs:1453`, `powerups.zs:1463`) |
| `PowerBuddha` | `powerups.zs:1473` | health cannot go below 1 (`p_interaction.cpp:1067-1077`, used at `p_interaction.cpp:1417-1424`) |
| `PowerScanner` | `powerups.zs:1487` | automap shows things (`src/am_map.cpp:3309`) |
| `PowerTimeFreezer` | `powerups.zs:1502` | sets the player's bit in `timefreezer` (`powerups.zs:1528-1529`); see `10_TIME.md` |
| `PowerDamage` | `powerups.zs:1631` | active `ModifyDamage`, default x4 through the class's damage factors (`powerups.zs:1675-1682`) |
| `PowerProtection` | `powerups.zs:1691` | passive `ModifyDamage`, default /4 (`powerups.zs:1769-1776`); lends seven flags to the owner (`powerups.zs:1716-1735`) |
| `PowerDrain` | `powerups.zs:1785` | heals the attacker by `Strength` x damage (`p_interaction.cpp:1533-1562`) |
| `PowerRegeneration` | `powerups.zs:1800` | `GiveBody(Strength)` every 32 tics (`powerups.zs:1808-1818`) |
| `PowerHighJump` | `powerups.zs:1827` | read in `CheckJump` (`player.zs:1542`) |
| `PowerDoubleFiringSpeed` | `powerups.zs:1841` | psprites with `bPowDouble` lose one extra tic (`player.zs:3008`) |
| `PowerInfiniteAmmo` | `powerups.zs:1855` | `weapons.zs:990`, `weapons.zs:1066`, `inventory_util.zs:166-167` |
| `PowerReflection` | `powerups.zs:1870` | returns damage to the source (`p_interaction.cpp:1262-1291`) |
| `PowerMorph` | `powerups.zs:1890` | morphs in `InitEffect`, unmorphs in `EndEffect` (`powerups.zs:1910-1926`, `powerups.zs:1934-1949`) |

```
class RSQuadGiver : PowerupGiver
{
    Default
    {
        Powerup.Type "PowerDamage";     // thingdef_properties.cpp:1425
        Powerup.Duration -30;           // 30 seconds, thingdef_properties.cpp:1418-1419
        Inventory.MaxAmount 0;
        +INVENTORY.AUTOACTIVATE         // inventory.zs:48
        +INVENTORY.ALWAYSPICKUP         // inventory.zs:70
    }
}
```

### 4.6 The rest

- **`CustomInventory`** (`stateprovider.zs:524-586`): runs the `Pickup`, `Use` and `Drop` state chains
  through the native `CallStateChain` (`stateprovider.zs:542`, `stateprovider.zs:550-553`,
  `stateprovider.zs:561-564`, `stateprovider.zs:572-585`). Its weapon actions `A_GunFlash`, `A_Lower`,
  `A_Raise`, `A_CheckReload`, `A_WeaponReady` are empty deprecated stubs (`stateprovider.zs:537-541`).
- **`StateProvider`** (`stateprovider.zs:2`) is the common base of `Weapon` and `CustomInventory`; it is
  where the attack actions live (§6).
- **`PuzzleItem`** (`inv_misc.zs:100-160`): `Use` calls `Owner.UsePuzzleItem(number)` (`actor.zs:939`)
  and prints the fail message on false (`inv_misc.zs:137-151`).
- **`WeaponHolder` / `WeaponPiece`** (`weaponpiece.zs:36-241`): collect pieces by bit, then give
  `WeaponPiece.Weapon`.
- **`WeaponGiver`** (`weapons.zs:1139-1221`): gives the first class in its `DropItem` list, with its own
  ammo amounts (`weapons.zs:1151-1195`).
- **`MapRevealer`** sets `level.allmap` (`inv_misc.zs:86-91`). **`ScoreItem`** adds to the toucher's
  `Score` (`inv_misc.zs:17-22`). **`FakeInventory`** is a pickup that only runs its special
  (`inventory.zs:1493-1521`). **`DehackedPickup`** stands in for a DEHACKED-changed item
  (`inventory.zs:1388-1490`).
- **Artifacts and the inventory bar.** An item with `INVBAR` is an artifact. The bar walks the list with
  `NextInv` / `PrevInv` (`inventory.zs:1297-1332`); the cursor is `PlayerPawn.InvSel`, the first shown is
  `InvFirst` (`player.zs:27-28`); `InvNext` / `InvPrev` move it (`player_inventory.zs:63`,
  `player_inventory.zs:94`). `RemoveInventory` moves the cursor off a removed item
  (`player_inventory.zs:165-180`).

---

## 5. Weapons: the state machine

### 5.1 One tic of a held weapon

`PlayerThink` calls `TickPSprites` once (`player.zs:1798`). It does, in order:

1. **Prune layers** (`player.zs:555-573`). A layer is destroyed if its caller is gone, is an item no
   longer owned, or is a `Weapon` that is in neither hand (`player.zs:559-561`). Layer `PSP_WEAPON` must
   be called by `ReadyWeapon` and `PSP_OFFHANDWEAPON` by `OffhandWeapon` (`player.zs:562-563`). Every
   other layer ticks.
2. If the player is alive, or either weapon lacks `NODEATHINPUT` (`player.zs:575-577`):
   `CheckWeaponChange()` (`player.zs:580`); then, if any of the four ready bits is set, the fire check
   for hand 0 and then hand 1 (`player.zs:581-585`); then the button table for hand 0 and hand 1
   (`player.zs:587-588`).

### 5.2 The states

| State | Entered by | Stock action |
|---|---|---|
| `Select` | `BringUpWeapon` (`player.zs:2004`, via `GetUpState`, `weapons.zs:159-162`) | `A_Raise(speed=6)`: moves the layer up until `WEAPONTOP`, then goes to `Ready` (`weapons.zs:332-343`). If a weapon is pending **for this hand**, it starts lowering instead (`weapons.zs:323-327`) |
| `Ready` | `A_Raise`; `BringUpWeapon` with nothing pending (`player.zs:1942`, `player.zs:1953`) | `A_WeaponReady(flags)` (`weapons.zs:456-466`) |
| `Deselect` | `DropWeapon(hand)` (`player.zs:2095`) | `A_Lower(speed=6)`: moves down to `WEAPONBOTTOM`, clears the flash layer, calls `BringUpWeapon` (`weapons.zs:283-300`). Instant with `CF_INSTANTWEAPSWITCH` or when morphed (`weapons.zs:277-280`) |
| `DeadLowered` | `A_Lower` when the player is dead (`weapons.zs:291-296`) | |
| `Fire` / `Hold` | `FireWeapon` (`player.zs:407-411`; `Hold` if `player.refire` is non-zero, `weapons.zs:169-175`) | attack, then `A_ReFire` |
| `AltFire` / `AltHold` | `FireWeaponAlt` (`player.zs:441-446`, `weapons.zs:177-183`) | |
| `Reload`, `Zoom`, `User1`..`User4` | the button table (`p_pspr.cpp:761-777`) when the matching `WRF_ALLOW*` flag was set this tic | |
| `Flash` / `AltFlash` | `A_GunFlash` (`weapons.zs:219-234`), on layer `PSP_FLASH` | |
| `LightDone` | stock tail of flash sequences (`weapons.zs:127-129`) | `A_Light0` |

`A_WeaponReady` works out its hand from the caller (`weapons.zs:459`) and sets that hand's bits:
switch-ok unless `WRF_NOSWITCH` (`weapons.zs:460`, `weapons.zs:357-371`); fire-ok for primary and/or
alternate (`weapons.zs:461`, `weapons.zs:421-423`); bobbing, which also snaps the layer to `(0,
WEAPONTOP)` (`weapons.zs:462`, `weapons.zs:427-441`); the button bits (`weapons.zs:464`); and
`WRF_DISABLESWITCH` (`weapons.zs:465`). It also plays `ReadySound` when the layer is exactly on the
`Ready` state (`weapons.zs:406-413`) and returns the body to its idle animation
(`weapons.zs:399-403`).

`A_ReFire(flash, autoSwitch)` (`stateprovider.zs:477-515`): if this hand's fire button is still down,
nothing is pending for this hand and the player is alive, it bumps `player.refire` and calls
`FireWeapon` / `FireWeaponAlt` for this hand (`stateprovider.zs:492-508`); otherwise it zeroes `refire`
and runs `CheckAmmo` with auto-switch (`stateprovider.zs:509-513`).

`CheckAmmo` (`weapons.zs:983-1051`) and `DepleteAmmo` (`weapons.zs:1064-1107`) are virtual. Both pass
with `sv_infiniteammo` or `PowerInfiniteAmmo` (`weapons.zs:990-993`, `weapons.zs:1066`). When
`CheckAmmo` fails with `autoSwitch`, it picks a new weapon **for the same hand**
(`weapons.zs:1046-1049`).

Layer rules enforced by the native `SetState`: a state used on a weapon layer must be flagged for
weapons or overlays (`p_pspr.cpp:537-553`; `Weapon` sets that as its default at `weapons.zs:123`); a
chain of 300000 zero-tic states is cut off with a console error (`p_pspr.cpp:517-529`).
`sv_fastweapons` shortens tics on layers with `bCVarFast` (`p_pspr.cpp:96`, `p_pspr.cpp:571-579`).

### 5.3 Minimal weapon that works in either hand

```
class RSPulsePistol : Weapon
{
    Default
    {
        Weapon.SlotNumber 2;            // weapons.zs:72
        Weapon.AmmoType "RSCell";       // weapons.zs:56
        Weapon.AmmoUse 1;               // weapons.zs:53
        Weapon.AmmoGive 20;             // weapons.zs:50
        Inventory.PickupMessage "Pulse pistol";
    }
    States
    {
    Spawn:    RSPP A -1; Stop;
    Select:   RSPP A 1 A_Raise;                       // weapons.zs:310
              Loop;
    Deselect: RSPP A 1 A_Lower;                       // weapons.zs:261
              Loop;
    Ready:    RSPP A 1 A_WeaponReady(WRF_ALLOWRELOAD);// weapons.zs:456, constants.zs:204
              Loop;
    Fire:     RSPP B 3 A_FireProjectile("RSPulseBolt");// stateprovider.zs:239
              RSPP A 5 A_ReFire;                      // stateprovider.zs:477
              Goto Ready;
    Reload:   RSPP A 20;
              Goto Ready;
    }
}
```

Nothing in it names a hand. Each stock action resolves the hand from `invoker` (§6). The player moves
it with `switchhand` (§7.3). Add `+WEAPON.OFFHANDWEAPON` to start it in the offhand.

---

## 6. Attack functions: where the shot starts and where it points

### 6.1 The mechanism

When `OverrideAttackPosDir` is true the natives replace the start point with `AttackPos` (main hand) or
`OffhandPos`, and pass the requested angle and pitch through `AttackDir` or `OffhandDir`. Both are
`MapWeaponDir` (`hw_vrmodes.cpp:390-415`, `hw_vrmodes.cpp:417-425`): it subtracts the pawn's own yaw
and pitch from the request (`hw_vrmodes.cpp:401-402`) and re-applies the remainder around the
controller's axes (`hw_vrmodes.cpp:406-412`). So **the angle you pass is an offset from "straight out
of the hand"**; `self.Angle` and `self.Pitch` mean "no offset". If no hand transform is available it
returns the plain direction (`hw_vrmodes.cpp:394-399`).

The hand poses are written by the renderer once per frame (`src/common/rendering/hwrenderer/data/hw_openxrdevice.cpp:587-609`
on the OpenXR path), so play code reads the latest rendered frame's pose. On the first tic after a load,
before any frame, and for every player other than the local camera's, the fields hold whatever was last
written; see `22_NETPLAY_SYNC.md` §7 and `23_SAVEGAMES.md` §9.

### 6.2 Function by function

| Function | Hand chosen at | Native | Origin and direction in VR | Non-VR |
|---|---|---|---|---|
| `A_FireBullets` | weapon from invoker (`stateprovider.zs:92`); `LAF_ISOFFHAND` / `ALF_ISOFFHAND` from `weapon.bOffhandWeapon` (`stateprovider.zs:114-118`) | `LineAttack` -> `P_LineAttack` | start `OffhandPos` or `AttackPos`, direction through `OffhandDir` / `AttackDir` (`p_map.cpp:4784-4799`). Spread is added to the angle before the mapping (`stateprovider.zs:185-197`), so it spreads around the barrel | start at pawn centre + `AttackZOffset` (`p_map.cpp:4754`, `p_map.cpp:4801-4804`) |
| `A_FireProjectile` | `stateprovider.zs:244-248` | `SpawnPlayerMissile` -> `P_SpawnPlayerMissile` | spawn at the hand, direction mapped (`p_mobj.cpp:7476-7501`); then the script re-aims with the `angle` argument (`stateprovider.zs:286-298`) | `p_mobj.cpp:7465-7474` |
| `A_RailAttack` | adds `RGF_ISOFFHAND` (`stateprovider.zs:428-432`) | `RailAttack` -> `P_RailAttack` | start at the hand, direction mapped (`p_map.cpp:5649-5666`) | `p_map.cpp:5683-5688` |
| `A_CustomPunch` | only when `weapon == invoker` (`stateprovider.zs:340-344`) | `AimLineAttack` + `LineAttack` | as `A_FireBullets`, with `LAF_ISMELEEATTACK` (`stateprovider.zs:337`, `stateprovider.zs:358`). The range is measured from the hand | same from the pawn |
| `A_Saw` | invoker test (`weaponchainsaw.zs:71`, `weaponchainsaw.zs:84`) | same | same (`weaponchainsaw.zs:73`, `weaponchainsaw.zs:88`) | |
| `A_FireCustomMissile` (legacy) | forwards to `A_FireProjectile` (`compatibility.zs:139-142`) | | | |
| `A_SpawnItemEx` with `SXF_RELATIVETOWEAPON` | `weapon == invoker` (`attacks.zs:463-467`) | script | spawn at the hand, velocity frame from the hand (`attacks.zs:472-499`) | |
| `A_ThrowGrenade` | `attacks.zs:583`, `attacks.zs:591` | script | spawn at the hand (`attacks.zs:593-611`) | |
| `A_ChangeVelocity` with `CVF_RELATIVETOWEAPON` (`constants.zs:193`) | `actions.zs:79-80` | script | velocity in the hand's frame (`actions.zs:85-100`) | |
| `A_Recoil` | layer id of the calling psprite (`p_actionfunctions.cpp:1299-1312`) | native | thrust away from the hand's yaw | pawn yaw (`p_actionfunctions.cpp:1298`) |
| `LineTrace` with `TRF_USEWEAPON` (and `TRF_ISOFFHAND`) | caller's flags | `P_LineTrace` | from the hand (`p_map.cpp:5185-5200`) | from the pawn (`p_map.cpp:5202-5205`) |
| `SpawnSubMissile(type, target, aimflags)` | caller's flags (`actor.zs:771`) | `P_SpawnSubMissile` | from the hand (`p_mobj.cpp:7331-7346`) | |
| `BulletSlope(target, aimflags)`, `AimLineAttack(..., flags)` | caller's flags (`actor.zs:756`, `actor.zs:803`) | `P_AimLineAttack` | search starts at the hand and along the mapped direction (`p_map.cpp:4597-4613`) | |

The stock Doom pistol and fist carry their own copies of the hand test (`wadsrc/static/zscript/actors/doom/weaponpistol.zs:74-89`,
`weaponfist.zs:59-63`).

### 6.3 Things that behave differently in VR (by source reading; confirm on device)

- **No vertical autoaim.** With the override on, `P_AimLineAttack` returns the pawn's own pitch, not the
  pitch to the target it found (`p_map.cpp:4646-4651`). The target is still reported through
  `FTranslatedLineTarget`, so seeker missiles still get a tracer (`stateprovider.zs:280-281`). The
  sideways retry of `P_SpawnPlayerMissile` (±5.6 degrees, `p_mobj.cpp:7443`) is dropped too: the hand
  branch maps the original `angle` (`p_mobj.cpp:7485`, `p_mobj.cpp:7495`).
- **Spawn offsets are dropped by default.** `P_SpawnPlayerMissile` zeroes the side and height offsets
  unless `use_action_spawn_yzoffset` is on (`p_mobj.cpp:7503-7504`), and `P_RailAttack` does the same
  (`p_map.cpp:5668-5669`). The cvar defaults false (`hw_vrmodes.cpp:123`); the stock Quest command
  line and the two bundled mods do not set it (`QuestZDoom:assets/commandline.txt:1`). `A_SpawnItemEx`
  follows the same cvar in script (`attacks.zs:492-493`). `A_ThrowGrenade` does not read it: its
  `zheight` is always applied along the hand's up axis (`attacks.zs:607-611`). A weapon that fakes two
  barrels with `spawnofs_xy` fires both from one point in VR.
- **`LineAttack` offsets.** With the override on, `offsetz` alone is ignored (the start is the hand,
  `p_map.cpp:4883-4887`). A non-zero `offsetforward` or `offsetside` takes a branch that adds the offsets
  to a `tempos` that was never set to the hand position (`p_map.cpp:4872`, `p_map.cpp:4888-4910`), so by
  source reading the trace start is undefined. No stock action passes these offsets; a mod's own
  `LineAttack(..., offsetforward, offsetside)` from a player in VR does. See "Not settled".
- **`A_FireProjectile`'s `angle` has opposite sign handling per hand.** The main hand maps
  `misl.Angle - angle`, the offhand `misl.Angle + angle` (`stateprovider.zs:291`, `stateprovider.zs:295`);
  the non-VR path adds (`stateprovider.zs:302`). Which way a positive angle turns in each hand was not
  settled from the source alone. Note that the sign is chosen by logical hand, while the mirror is
  applied to the physical left hand unless the weapon has `NOAUTOREVERSE` (`hw_vrmodes.cpp:461-469`), so
  the two cannot line up the same way in both `vr_control_scheme` settings.
- **`A_FireProjectile`'s `pitch` argument is lost in VR** unless `FPF_AIMATANGLE` is set. It reaches the
  native as `self.Pitch + pitch` (`stateprovider.zs:272`), but there it is used only on the no-autoaim
  path (`p_mobj.cpp:7426-7432`); otherwise the pitch comes from `P_AimLineAttack`, which returns the
  pawn's pitch under the override (`p_mobj.cpp:7444`, `p_map.cpp:4646-4651`). Then the script re-aims
  with `AttackDir(misl, misl.Angle - angle, misl.Pitch)` (`stateprovider.zs:286-298`). `MapWeaponDir`
  subtracts the passed actor's own yaw and pitch (`hw_vrmodes.cpp:401-402`); the actor is the missile, so
  the pitch offset is zero and the result is the hand's forward axis turned by `angle` only. By source
  reading, only `FPF_AIMATANGLE` together with `FPF_NOAUTOAIM` (or a `NOAUTOAIM` weapon) keeps the pitch
  argument. Confirm on device.
- **Melee no longer turns the player.** `A_CustomPunch` only snaps the pawn's angle to the victim when
  not in VR or when `vanilla_melee_attack` is on (`stateprovider.zs:402-407`; cvar `g_game.cpp:133`). The
  chainsaw's forward pull is gated the same way (`player.zs:1753-1759`).
- **Recoil is off by default.** `A_Recoil` and `A_ChangeVelocity` do nothing to the calling player
  unless `vr_recoil` is on (`p_actionfunctions.cpp:1294`, `actions.zs:75-77`; default false,
  `p_actionfunctions.cpp:90`). The gate does not test VR, so this holds in flat play too.
  `09_MOVEMENT.md` §0 covers the consequence for movement code.
- **Weapon bob is zero.** §2.1.

### 6.4 When the caller is not a held weapon

- A `CustomInventory`, a powerup or the pawn's own state calling `A_FireBullets` resolves `weapon` to
  `ReadyWeapon` (`stateprovider.zs:92`) and never sets the offhand flags. The shot leaves from the
  **main hand**.
- `P_LineAttack` does not look at who called it. **Any** `LineAttack` by a player pawn with the
  override on starts at a hand: `OffhandPos` with `LAF_ISOFFHAND`, otherwise `AttackPos`
  (`p_map.cpp:4784-4799`). The same holds for `P_SpawnPlayerMissile` (`p_mobj.cpp:7476-7501`) and
  `P_RailAttack` (`p_map.cpp:5649-5666`). Exceptions for `LineAttack`: `LAF_ABSPOSITION` and
  `LAF_ABSOFFSET` replace the start point (the direction is still mapped), and non-zero forward or side
  offsets leave it undefined (`p_map.cpp:4875-4916`; §6.3).
- To trace from the view in VR use `LineTrace` **without** `TRF_USEWEAPON` (`p_map.cpp:5185`,
  `p_map.cpp:5202-5205`), or `AimLineAttack` with `ALF_CHECKCONVERSATION`, which skips the override
  (`p_map.cpp:4597`).
- An overlay layer started with `A_Overlay` from the offhand weapon keeps the weapon as caller, so the
  `invoker` test still says offhand. But the sound-slot rewrite and `A_Recoil` test the **layer id**, and
  only `PSP_OFFHANDWEAPON` itself counts (`src/scripting/vmthunks_actors.cpp:143-149`,
  `p_actionfunctions.cpp:1301-1311`). See `18_SOUND_MUSIC.md` §6.

### 6.5 Side effects the engine adds

- A player `P_LineAttack` with damage above 0 vibrates the firing hand's controller and sends a
  `fire_weapon` haptic event; with stabilisation on it also buzzes the other hand
  (`p_map.cpp:4758-4776`). `P_RailAttack` does the same (`p_map.cpp:5690-5704`), and so does
  `P_SpawnPlayerMissile` for a missile that deals damage, has a damage type or has a see sound
  (`p_mobj.cpp:7545-7562`). A mod cannot turn these off per weapon, and cannot fire them any other way
  (`_BASELINE_FACTS.md` §4). None of the three tests that the shooter is the local player: the hitscan
  and rail ones test only for a player (`p_map.cpp:4758`, `p_map.cpp:5690`), the missile one tests
  nothing about the caller (`p_mobj.cpp:7545-7550`). By source reading, another player's shots in a
  netgame buzz this machine's controllers too.
- The missile's spawn sound plays on `CHAN_OFFWEAPON` for the offhand (`p_mobj.cpp:7528`).
- Wall decals are told which hand fired (`p_map.cpp:4977-4986`).

---

## 7. The offhand weapon system, end to end

### 7.1 The data

`player_t::OffhandWeapon` (`d_player.h:384`), `ohattackdown` (`d_player.h:366`),
`PremorphWeaponOffhand` (`d_player.h:410`), the offhand `WF_` bits (`d_player.h:151-164`), layer
`PSP_OFFHANDWEAPON` (`src/playsim/p_pspr.h:58`), and the weapon flags of §2.3. All are exported to
ZScript (§2.4, §2.8).

### 7.2 How a weapon comes up in a hand

Everything goes through `PendingWeapon` and `BringUpWeapon`.

1. Something sets `player.PendingWeapon`: a pickup (`weapons.zs:762-765`), `Weapon.Use` from a slot or
   next/previous command (`weapons.zs:595-601`), `A_SelectWeapon` (`inventory_util.zs:800-803`),
   `PickNewWeapon` when ammo runs out (`player.zs:2113-2115`), or script.
2. `CheckWeaponChange` reads the pending weapon's `bOffhandWeapon` to choose the hand
   (`player.zs:512-515`). If that hand is empty it brings the weapon up at once
   (`player.zs:516-520`). Otherwise it waits for that hand's switch-ok bit (`player.zs:535-538`) and
   starts that hand's `Deselect` (`player.zs:539`). If that hand's switch is disabled, or the pawn is
   morphed, **the request is thrown away** (`player.zs:529-534`).
3. `A_Lower` reaches the bottom and calls `BringUpWeapon` (`weapons.zs:299-300`).
4. `BringUpWeapon` (`player.zs:1926-2005`): swaps in the powered-up sister if a tome is active
   (`player.zs:1963-1969`); clears `PendingWeapon` (`player.zs:1971`); clears the flash layer
   (`player.zs:1976`); then
   - flagged offhand: `OffhandWeapon = weapon`; if it, or the current main weapon, is `TWOHANDED`, the
     main hand is emptied (`player.zs:1977-1985`);
   - otherwise: `ReadyWeapon = weapon`; if it, or the current offhand weapon, is `TWOHANDED`, the
     offhand is emptied (`player.zs:1986-1994`);
   - plays `UpSound`, zeroes `refire` (`player.zs:1995-1996`), puts the layer at the bottom and starts
     `Select` (`player.zs:1998-2004`).
   With nothing pending it just resets both hands to `Ready` (`player.zs:1932-1957`).

`TWOHANDED` is checked only here and in `SwitchWeaponHand`. It does not stop a weapon coming up in the
other hand later: that weapon empties the two-handed weapon's hand, at once and with no lowering
(`player.zs:1980-1984`, `player.zs:1989-1993`; `CheckWeaponChange` brings a weapon up immediately into an
empty hand, `player.zs:516-520`). One path that does this without a button press: picking up ammo you had
run out of, while the offhand is empty, can make an offhand weapon pending (`player.zs:371-378`, from
`ammo.zs:123-126`).

### 7.3 How the player assigns a weapon to a hand

- **`switchhand 1`** moves the main-hand weapon to the offhand; **`switchhand 0`** moves the offhand
  weapon to the main hand (`g_game.cpp:335-349`; `player.zs:2488-2503`). It needs a live player and a
  weapon without `NOHANDSWITCH` (`player.zs:2491`). It works out the next weapon for the hand being
  vacated (`player.zs:2493`), empties both hands (`player.zs:2494`), rewrites the flag
  (`player.zs:2495`), and brings the moved weapon up immediately, with no lowering animation
  (`player.zs:2496-2497`). If there is another weapon and neither is `TWOHANDED`, that one comes up in
  the other hand (`player.zs:2498-2501`).
- **Default bindings.** The stock layout is `defbind1.txt` (`cl_defaultconfiguration` defaults to 1,
  `src/common/console/c_bind.cpp:783`): `shift` is `+oh_attack` and `alt` is `+oh_altatk`
  (`wadsrc/static/engine/vr/defbind1.txt:8-9`), `axis8plus` / `axis8minus` are `weapprev 1` / `weapnext 1`
  and `axis7plus` / `axis7minus` are `switchhand 0` / `switchhand 1` (`defbind1.txt:4-7`). The
  alternative layout 3, `defbind3.txt`: the offhand trigger key fires the offhand (`defbind3.txt:5`), Y
  cycles offhand weapons and double-Y is `switchhand 1` (`defbind3.txt:10-12`), B cycles main-hand weapons
  and double-B is `switchhand 0` (`defbind3.txt:19-21`), grip + offhand trigger is the offhand alt fire
  (`defbind3.txt:40`). On Quest the
  offhand trigger arrives as `KEY_LSHIFT` and, with the dominant grip held, as `KEY_LALT`
  (`QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:413-416`, `VrInputDefault.cpp:451-454`).
  Which `defbindN.txt` loads is chosen in `src/common/console/c_bind.cpp:794-803`; `21_INPUT.md` §9 traces it.
- **Menu rows** for all of these exist in the stock controls menu (`menudef.txt:781-784`,
  `menudef.txt:581-582`).
- **No cvar assigns a hand.** A search for cvars with "offhand" in the name finds only
  `vr_move_use_offhand` (`hw_vrmodes.cpp:104`), which is about movement.
- **From script:** set `weap.bOffhandWeapon` and then `player.PendingWeapon = weap`; that is what the
  stock function does (`player.zs:2495-2496`).

`switchhand` is a console command that calls play code on the local pawn without writing a net command
(`g_game.cpp:340-347`). In a netgame only the local machine sees the hands change. `21_INPUT.md` §6 and
`22_NETPLAY_SYNC.md` §10 say the same.

### 7.4 Firing, per hand

`CheckWeaponFire(hand)` (`player.zs:463-495`) picks the hand's weapon (`player.zs:466`), the hand's
ready bits (`player.zs:471-472`) and the hand's buttons (`player.zs:473-474`), and calls
`FireWeapon(null, hand)` or `FireWeaponAlt(null, hand)`.

`FireWeapon` (`player.zs:389-416`): returns if this is the offhand and the stabilised bit is set
(`player.zs:393-396`); checks ammo with auto-switch (`player.zs:399`); clears the hand's bobbing bit
(`player.zs:404`); plays the attack animation; sets `bAltFire = false` (`player.zs:406`); picks `Hold`
or `Fire` (`player.zs:407-410`); sets the hand's layer (`player.zs:411`); alerts monsters unless
`NOALERT` (`player.zs:412-415`).

**The latch trap.** Both hands test the one field `player.attackdown` (`player.zs:480`,
`player.zs:488`). The caller stores hand 0's return value in `attackdown` and hand 1's in
`ohattackdown` (`player.zs:583-584`), and the return value is true only on a tic where that hand
**started** a shot (`player.zs:475-494`). `ohattackdown` is read nowhere in play code; the only reader
found is the status-bar face (`src/g_statusbar/sbar_mugshot.cpp:260`). By source reading this means:

- An offhand `NOAUTOFIRE` weapon is blocked only on the exact tic the main hand starts a shot from its
  ready state, never by its own held trigger. While the main hand is mid-animation or refiring through
  `A_ReFire` (which calls `FireWeapon` directly, `stateprovider.zs:501`), the main-hand call returns
  false and the offhand weapon fires every ready tic: with the trigger held it is fully automatic.
- A main-hand `NOAUTOFIRE` weapon with the trigger held is blocked for one ready tic and then fires
  again: the blocked tic returns false, which clears the latch (`player.zs:480-484`, `player.zs:583`).
- The fire block only runs when some ready bit is set (`player.zs:581`), so the latch keeps its old
  value while both weapons are mid-animation. If the offhand weapon is sitting in its ready state while
  the main hand fires, the block runs every tic, the main-hand call returns false (no main ready bit),
  and the latch is cleared before the main hand is ready again: the main-hand weapon then refires on its
  first ready tic with no blocked tic at all.

By source reading, `+WEAPON.NOAUTOFIRE` does not stop a held trigger from refiring in either hand on
this build: a blocked tic returns false and the caller stores it (`player.zs:475-494`, `player.zs:583`). A mod that needs semi-auto fire
should keep its own "trigger was down" bool on the weapon and test `player.cmd.buttons` itself
(`player.zs:3134`; bits `BT_ATTACK` and `BT_OFFHANDATTACK`, `d_event.h:74`).

### 7.5 Buttons, per hand

`CheckWeaponButtons(hand)` is native (`p_pspr.cpp:748-778`). It returns if the hand is empty
(`p_pspr.cpp:750-754`) or if it is the offhand while stabilised (`p_pspr.cpp:755-758`). Then the first
table row whose flag is set, whose button is down and whose hand matches jumps that hand's layer to the
named state, if the weapon has it (`p_pspr.cpp:761-776`). Rows: Zoom, Reload, User1-4 on the shared
bits for **both** hands (`p_pspr.cpp:102-107`, `p_pspr.cpp:109-114`), plus `BT_MAINHANDRELOAD` for hand 0
(`p_pspr.cpp:108`) and `BT_OFFHANDRELOAD` for hand 1 (`p_pspr.cpp:115`). So `+reload`, `+zoom` and
`+user1..4` act on both weapons at once. `21_INPUT.md` §4 has the table and an example.

### 7.6 Everything the two hands share (each one is a trap)

| Shared thing | Where | Consequence |
|---|---|---|
| `player.refire` | one field (`player.zs:3080`); bumped and zeroed by either hand's `A_ReFire` (`stateprovider.zs:500`, `stateprovider.zs:506`, `stateprovider.zs:511`); zeroed by any bring-up (`player.zs:1996`), by `A_ClearReFire` (`stateprovider.zs:520`) and by removing either weapon (`player_inventory.zs:190`, `player_inventory.zs:198`) | Holding one trigger makes the **other** hand's next shot start in `Hold` (`player.zs:409`) and lose `A_FireBullets`' first-shot accuracy (`stateprovider.zs:147`). One hand releasing zeroes the other's count |
| `player.attackdown` | §7.4 | `NOAUTOFIRE` is unreliable |
| `PendingWeapon` | one field (`player.zs:3075`) | one weapon change at a time; a second request overwrites the first. `A_Raise` and `A_ReFire` only react to a pending weapon of their own hand (`weapons.zs:323-324`, `stateprovider.zs:495-496`) |
| `PSP_FLASH` | `A_GunFlash` always uses layer 1000 with the calling weapon as caller (`weapons.zs:234`); any weapon change in either hand clears it (`player.zs:1976`, `player.zs:2003`, `weapons.zs:294`, `weapons.zs:299`) | Two weapons flashing at once overwrite each other. The layer is drawn with the hand of its caller (`hw_weapon.cpp:298-301`). Put your flash on your own layer with `A_Overlay` (`actor.zs:1323`) |
| Zoom / User1-4 / `+reload` buttons | §7.5 | both weapons react |
| `player.extralight` | `A_Light*` write one per-player field (`actor.zs:780-784`) | one hand's `A_Light0` ends the other's muzzle light |
| `player.FOV` | `A_ZoomFactor` with `ZOOM_INSTANT` writes the player's FOV (`weapons.zs:501-505`); the FOV check reads both weapons' `FOVScale` (`player.zs:1037-1038`) | zoom is per player, not per eye or hand |
| Look-sensitivity scale | reads `ReadyWeapon` only (`g_game.cpp:925-932`) | an offhand scope does not slow turning |
| `Weapon.Kickback` | the thrust on a damaged target reads `source.player.ReadyWeapon.Kickback`, or the game default when the main hand is empty (`interaction.zs:12-15`) | an offhand weapon's `Kickback` is ignored |
| `Weapon.UseRange` | not shared: each hand's trace reads its own weapon (`p_map.cpp:6176`, `p_map.cpp:6185`, `p_map.cpp:6297`, `p_map.cpp:6306`), but only with `use_mode` above 0 (default 0, `p_map.cpp:105`) | with the default `use_mode` no weapon's `UseRange` is read; the view trace uses `Player.UseRange` |
| Weapon obituary | `PlayerPawn.GetObituary` asks `ReadyWeapon` when the inflictor gave none (`player.zs:311-313`) | an offhand kill can print the main-hand weapon's obituary |
| `AXEBLOOD`, `THRUGHOST` aim, `MELEEWEAPON` | read from `ReadyWeapon` only (`attacks.zs:878-879`; `p_map.cpp:4384-4385`; `p_enemy.cpp:1073-1077`) | the offhand weapon's flags are ignored for blood, aiming through ghosts and `AVOIDMELEE` monsters |
| MBF21 (DEHACKED) weapon actions | `A_ConsumeAmmo`, `A_CheckAmmo`, `A_RefireTo`, `A_GunFlashTo` take `ReadyWeapon` and `BT_ATTACK` (`mbf21.zs:431`, `mbf21.zs:451`, `mbf21.zs:473-481`, `mbf21.zs:499`) | a DEHACKED weapon in the offhand spends and checks the main hand's ammo |
| `sv_rememberlastweapon` | remembers `ReadyWeapon` only (`p_mobj.cpp:5694`) | the offhand weapon is not restored on respawn by this rule |
| Crosshair | the status bar reads `ReadyWeapon.Crosshair` (`src/g_statusbar/shared_sbar.cpp:230-232`) | |
| `PlayerPawn.weaponspecial` | zeroed on any bring-up (`player.zs:1972`) | Hexen-style per-weapon counters reset when the other hand switches |
| Death drop | `sv_weapondrop` drops `ReadyWeapon` only (`player.zs:846-849`) | the offhand weapon is never dropped on death |
| Ammo-pickup auto switch | the offhand is only considered when the main hand is neither empty nor a `WIMPY_WEAPON` (`player.zs:362`, `player.zs:371`) | |
| `A_SelectWeapon(null, SWF_SELECTPRIORITY)` | `PickNewWeapon(null)` with the default hand 0 (`inventory_util.zs:812`) | main hand only |
| Slot cycling | inside a slot the walk from the current weapon has no hand filter (`player.zs:2443-2456`); the fallback loop's hand test is bound to the ammo test by operator precedence, so with `checkammo` false the hand is ignored (`player.zs:2468-2470`). The `slot` command passes `checkammo` as `!sv_dontcheckammo` (`g_game.cpp:369`; `d_main.cpp:568`), so the precedence slip matters only with that flag on; the inner walk has no filter at any setting | `slot N 1` can return a main-hand weapon; using it then switches the **main** hand, because `Use` goes by the weapon's own flag (`weapons.zs:597-601`) |
| Sound slot | `CHAN_WEAPON` from the offhand layer is rewritten to slot 5 (`vmthunks_actors.cpp:143-149`) | `18_SOUND_MUSIC.md` §6 |
| ACS | `GetWeapon` takes a hand argument (`src/playsim/p_acs.cpp:6127-6130`); `CheckWeapon` is true for either hand (`p_acs.cpp:9763-9774`) | |

Ammo is not shared state in this sense: each weapon holds pointers to the owner's ammo items
(`weapons.zs:757-758`), so two weapons of the same ammo type draw from one pool, as upstream.

### 7.7 `vr_two_handed_weapons` and stabilisation

- The cvar is `vr_two_handed_weapons`, default true (`hw_vrmodes.cpp:119`).
- **On Quest** the wrapper sets the global: when the cvar is on and the offhand grip changes, a press
  with the two controllers less than 0.5 m apart turns `weaponStabilised` on, and a release turns it off
  (`VrInputDefault.cpp:131-142`). While it is on, the main hand's aim comes from the line between the two
  controllers instead of the controller's own rotation (`VrInputDefault.cpp:163-175`). This only runs
  outside menus (`VrInputDefault.cpp:121`). The PC OpenVR path has the same logic
  (`src/rendering/gl/stereo3d/gl_openvr.cpp:1716-1727`).
- With the cvar off, the same grip-plus-grip press is sent as a key instead (`VrInputDefault.cpp:480-483`).
- The engine copies the global into `WeaponState` on **every psprite state change of any layer**
  (`p_pspr.cpp:512-515`). The bit is cleared when either weapon layer changes state
  (`p_pspr.cpp:501-510`) and then set again if the global is still true. So the bit follows the global
  with a delay of up to one state length.
- While the bit is set: the offhand cannot fire (`player.zs:393-396`, `player.zs:426-429`), does not get
  ready bits (`weapons.zs:415-418`), and ignores its buttons (`p_pspr.cpp:755-758`). The renderer tests
  the global itself, not the bit, and **skips every layer whose caller is the offhand weapon** while it
  is set (`hw_weapon.cpp:832-835`, and the model pass at `hw_weapon.cpp:917`). The stock attack haptics also buzz
  the second hand (`p_map.cpp:4771-4774`).
- A mod can read the bit (`WF_TWOHANDSTABILIZED`, `constants.zs:1242`) but cannot stop the engine
  setting it. A weapon that must keep its offhand partner active cannot opt out. The player can turn the
  cvar off.

### 7.8 How a held weapon is drawn in VR (pointer)

Sprite weapons on the two weapon layers are drawn as a quad at the hand in VR
(`hw_weapon.cpp:139-146`, `hw_weapon.cpp:256`); model weapons take the hand transform
(`src/r_data/models.cpp:221-227`). The left physical hand is mirrored unless the weapon has
`NOAUTOREVERSE` (`hw_vrmodes.cpp:461-469`). Player-side cvars: `vr_weaponRotate`, `vr_weaponScale`, the
`vr_3dweaponOffset*` and `vr_2dweaponOffset*` sets, `vr_2dweaponScale` (`hw_vrmodes.cpp:106-114`). Details
are in `11_HUD_MODELS.md` §2 and `27_VR_LAYER`.

---

## 8. Slots, selection, pickups, rule flags

- **Slots.** Ten slots (`player.zs:2565`). Sources: the weapon's own `Weapon.SlotNumber` and
  `SlotPriority` through `CheckAddToSlots`, which skips replaced and `POWERED_UP` classes
  (`weapons.zs:145-152`, `a_weapons.cpp:319`); the player class's `Player.WeaponSlot`
  (`thingdef_properties.cpp:1791-1810`); the GAMEINFO defaults (`a_weapons.cpp:350-369`); and the KEYCONF
  commands in §2.10. The per-player table is `PlayerInfo.weapons` (`player.zs:3133`) with the four
  accessors at `weapons.zs:1227-1230`. `21_INPUT.md` §10 covers the commands and their sync.
- **`BestWeapon(ammotype, hand)`** (`player.zs:2017-2071`): walks the inventory, keeps only weapons
  flagged for that hand (`player.zs:2031-2035`), lowest `SelectionOrder` wins (`player.zs:2038`), needs
  ammo unless `AMMO_OPTIONAL` (`player.zs:2056-2058`) and respects `MinSelectionAmmo`
  (`player.zs:2061-2064`).
- **Removing a held weapon** picks a new one for the hand it was in (`player_inventory.zs:185-206`).
- **Weapon pickups.** A weapon whose `Ready` state has no valid sprite cannot be picked up
  (`weapons.zs:562-570`). Picking up a weapon you own gives only its ammo (`weapons.zs:638-653`,
  `weapons.zs:663-692`). Weapons stay on the map in co-op or with `sv_weaponstay`, unless dropped
  (`weapons.zs:877-886`). On attach the weapon fetches its ammo items and sister, and becomes pending
  unless the player has "never switch" on or the weapon is `NO_AUTO_SWITCH` (`weapons.zs:753-766`).
- **Ammo given with a weapon** is x2.5 in deathmatch for Doom and Chex unless `sv_noextraammo`
  (`weapons.zs:793-794`), then scaled by the skill ammo factor and `sv_ammofactor` unless `IGNORESKILL`
  (`weapons.zs:797-800`). Dropped weapons give a skill-set fraction, default half
  (`weapons.zs:1116-1135`).
- **Rule cvars read by this code:** `sv_infiniteammo` (`weapons.zs:990`), `sv_weaponstay`
  (`weapons.zs:880`), `sv_weapondrop` (`player.zs:846`), `sv_unlimited_pickup` (`inventory.zs:456`),
  `sv_itemrespawn` and `sv_respawnsuper` (`inventory.zs:1047-1049`), `sv_infiniteinventory`
  (`inventory_util.zs:270`), `sv_nohealth` and `sv_noarmor` (`inventory.zs:208-209`), `sv_coopsharekeys`
  (`inv_misc.zs:49`), `sv_fastweapons` (`p_pspr.cpp:96`). Their declarations as dmflags bits are in
  `src/d_main.cpp:463-590`; `24_CVARS.md` §12 lists them.

---

## 9. The player

### 9.1 `PlayerThink`, step by step (`player.zs:1734-1814`)

1. Voodoo-zombie flag (`player.zs:1740-1743`). 2. `CheckFOV` (`player.zs:1745`). 3. `inventorytics`
countdown (`player.zs:1747-1750`). 4. `CheckCheats` (`player.zs:1751`). 5. Chainsaw-style forward pull,
skipped in VR unless `vanilla_melee_attack` (`player.zs:1753-1759`). 6. `CheckFrozen`, `CheckCrouch`,
`CheckMusicChange` (`player.zs:1761-1765`). 7. If dead: `DeathThink` and return (`player.zs:1767-1771`).
8. Jump timer (`player.zs:1772-1779`). 9. `MorphPlayerThink` when morphed and not predicting
(`player.zs:1780-1783`). 10. `CheckPitch`, `HandleMovement`, `CalcHeight`, footsteps
(`player.zs:1785-1788`). 11. Not while predicting: `CheckEnvironment`, `CheckUse`, `CheckUndoMorph`,
`TickPSprites`, damage and bonus flash counters, hazard damage, `CheckPoison`, `CheckDegeneration`,
`CheckAirSupply` (`player.zs:1790-1813`).

Movement steps are in `09_MOVEMENT.md` §3 and `26_PHYSICS`. The native caller is `p_user.cpp:1356`; the
prediction loop calls it again (`p_user.cpp:1594`) with `CF_PREDICTING` set (`p_user.cpp:1525`).

### 9.2 Start inventory

`GiveDefaultInventory` (`player.zs:2135-2217`) gives a `HexenArmor` and a `BasicArmor`, then walks the
class's `Player.StartItem` list (`player.zs:2159-2215`). Start items ignore skill factors and are never
local copies (`player.zs:2182-2183`); a start weapon gives no ammo of its own (`player.zs:2190`). Each
start weapon with usable ammo becomes both `ReadyWeapon` and `PendingWeapon`, so the **last** one listed
wins (`player.zs:2207-2211`). The native then copies `PendingWeapon` into `ReadyWeapon`
(`g_game.cpp:1568`) and the spawn code brings weapons up (`p_mobj.cpp:5781`, `p_pspr.cpp:1343-1361`).

This path never looks at `bOffhandWeapon`. A start item that is flagged `OFFHANDWEAPON` is stored in
`ReadyWeapon` and then brought up into `OffhandWeapon` as well (`player.zs:1977-1979`); see "Not
settled".

### 9.3 Health, air, damage over time

`GetMaxHealth` is `Player.MaxHealth`, or the DEHACKED/compat default, plus stamina and bonus when asked
(`player.zs:2249-2254`). `CheckPoison` applies 1 point every 16 tics while `poisoncount` lasts
(`player.zs:1666-1678`). `CheckDegeneration` (with `sv_degeneration`) drains health above max once a
second (`player.zs:1686-1701`). `CheckAirSupply` deals rising `Drowning` damage every 32 tics once air is
out (`player.zs:1711-1724`). Sector hazard damage is 5 points of `hazardtype` on its interval
(`player.zs:1803-1809`).

### 9.4 Player classes

**Defining one.**

```
class RSPilot : DoomPlayer
{
    Default
    {
        Player.DisplayName "Pilot";              // thingdef_properties.cpp:1458
        Player.MaxHealth 150;                    // player.zs:74
        Player.ViewHeight 41;                    // player.zs:71
        Player.JumpZ 9;                          // player.zs:68
        Player.StartItem "RSPulsePistol";        // thingdef_properties.cpp:1750
        Player.StartItem "RSCell", 60;
        Player.WeaponSlot 2, "RSPulsePistol";    // thingdef_properties.cpp:1791
    }
}
```

```
// MAPINFO
GameInfo
{
    PlayerClasses = "RSPilot"          // replaces the list: gi.cpp:381
    // AddPlayerClasses = "RSPilot"    // appends: gi.cpp:380
}
```

- A class is accepted only if it exists, descends from `PlayerPawn` and has a non-empty display name
  (`p_user.cpp:219-237`). The list is built at startup (`p_user.cpp:239-258`).
- `+NOMENU` on the class hides it from the class menu (`p_user.cpp:251-254`; flag
  `thingdef_data.cpp:281`).
- KEYCONF `addplayerclass <class> [nomenu]` appends unless already present
  (`keysections.cpp:277-315`); `clearplayerclasses` removes the seven IWAD classes by name, or the whole
  list in strict mode (`keysections.cpp:252-271`).
- ZScript sees the list as the global `PlayerClasses` (`g_game.cpp:3311`; struct `player.zs:3246-3255`).
- **Replace or add?** Replacing the list (one class) means no class menu choice and no dependence on
  the IWAD class. Adding keeps `DoomPlayer` selectable, so every mod feature must also work for it, or
  be hidden from it with `Inventory.RestrictedTo` (`thingdef_properties.cpp:1191`).

**What the VR code assumes about the class.** A search for `DoomPlayer` and for player class names in
the fork's VR files finds no class test. Two things do depend on the class:

- `getDoomPlayerHeightWithoutCrouch` caches `player->DefaultViewHeight()` in a function-level `static`
  the first time it runs with `vr_crouch_use_button` on (`hw_openxrdevice.cpp:158-171`; the cvar defaults
  true, `hw_vrmodes.cpp:122`). The hand heights subtract that value (`hw_openxrdevice.cpp:595-596`,
  `hw_openxrdevice.cpp:608-609`), and so do the eye offset (`hw_openxrdevice.cpp:219`) and the drawn hand
  transform (`hw_openxrdevice.cpp:440`). With the cvar off, a second function-level `static` caches the
  first view height for the physical-crouch factor (`hw_openxrdevice.cpp:576-578`). The Quest build
  compiles this file (`mobile/Android_src.mk:281`). By source reading, a player who changes to a class
  with a different `Player.ViewHeight`, or morphs, keeps the first class's value until the app restarts,
  with either cvar setting. Confirm on device.
- The skin loader falls back to `DoomPlayer` as base class in three places
  (`src/r_data/sprites.cpp:662`, `sprites.cpp:689`, `sprites.cpp:765-770`). `S_SKIN` lumps are read by
  `R_InitSkins` (`sprites.cpp:564-587`). The skin keywords and the class selection menu were not traced
  for this report.

### 9.5 Cheats

The native cheat handlers call virtuals on the pawn: `CheatMorph` (`m_cheat.cpp:559`), `CheatTakeInv`
(`m_cheat.cpp:573`; no ZScript function of that name was found, `grep -rn CheatTakeInv wadsrc` is empty), `CheatGive` (`m_cheat.cpp:584`), `CheatTake` (`m_cheat.cpp:595`), `CheatTakeWeaps`
(`m_cheat.cpp:606`). The ZScript bodies are in `player_cheat.zs` (§2.7). A player class can override
`CheatGive(name, amount)` to add its own names; the stock name list inside it (`player_cheat.zs:51-265`)
was not traced. Note that every stock Quest install loads a cheat menu mod
(`QuestZDoom:assets/commandline.txt:1`).

### 9.6 Death and respawn

- The native `Die`, for a player: obituary (`p_interaction.cpp:629`), `PlayerDied` event
  (`p_interaction.cpp:632`), death scripts (`p_interaction.cpp:635`), respawn timer of one second
  (`p_interaction.cpp:638`), `PST_DEAD` (`p_interaction.cpp:670`), then `DropWeapon(0)` and
  `DropWeapon(1)` so both hands lower (`p_interaction.cpp:674-687`).
- `PlayerPawn.Die` (`player.zs:832-905`) kills the real pawn if a voodoo doll died
  (`player.zs:839-842`), drops the main-hand weapon under `sv_weapondrop` (`player.zs:846-898`) and
  starts a death intermission if the level has one (`player.zs:900-903`).
- `DeathThink` (`player.zs:731-822`) keeps ticking psprites (`player.zs:738`) and, on the use button or
  forced respawn, and unless `sv_norespawn`, sets the next player state after `respawn_time`
  (`player.zs:811-817`).
- `OnRespawn` gives three seconds of `PowerInvulnerable` under `sv_respawnprotect` in deathmatch
  (`player.zs:272-287`). Co-op respawns are filtered by `FilterCoopRespawnInventory` (`player.zs:919`,
  called at `p_mobj.cpp:5795`) under the `sv_cooplose*` flags (`d_main.cpp:486-492`).

---

## 10. Damage

### 10.1 Entry points

`P_DamageMobj` calls the virtual `DamageMobj` (`p_interaction.cpp:1651-1665`). The default native
implementation runs `DoDamageMobj` (`p_interaction.cpp:1639-1649`). **Overriding `DamageMobj` on a class
intercepts every hit on it**, before any modifier; call `Super.DamageMobj` to continue. The return value
is the damage actually dealt.

```
class RSArmoredDrone : Actor
{
    override int DamageMobj(Actor inflictor, Actor source, int damage, Name mod, int flags, double angle)
    {                                                            // actor.zs:801
        if (mod == 'Hitscan' && !(flags & DMG_FORCED)) damage /= 4;   // constants.zs:984
        return Super.DamageMobj(inflictor, source, damage, mod, flags, angle);
    }
}
```

(`'Hitscan'` is the type `A_FireBullets` passes, `stateprovider.zs:154`; `'Melee'` for punches,
`stateprovider.zs:358`.)

### 10.2 The exact order inside the native `DamageMobj` (`p_interaction.cpp:1081-1620`)

Return value: -1 means "not applicable", 0 means "fully stopped", above 0 is the damage dealt.

| # | Step | Lines |
|---|---|---|
| 1 | Negative damage becomes 0. A target that is neither `SHOOTABLE` nor `VULNERABLE` returns -1 | `p_interaction.cpp:1090-1095` |
| 2 | `SPECTRAL` targets only take spectral, forced or telefrag damage | `p_interaction.cpp:1099-1105` |
| 3 | Dead targets: ice corpses shatter; return -1 | `p_interaction.cpp:1106-1119` |
| 4 | Self damage is scaled by `SelfDamageFactor` | `p_interaction.cpp:1120-1123` |
| 5 | `INVULNERABLE` (not telefrag, not `DMG_FORCED`): a non-player returns 0 unless the inflictor has `FOILINVUL` or the flags have `DMG_FOILINVUL`. A **player continues** (so thrust still applies) unless the class has `NOTHRUSTWHENINVUL` | `p_interaction.cpp:1129-1147` |
| 6 | An inflictor with `PIERCEARMOR` adds `DMG_NO_ARMOR` | `p_interaction.cpp:1149-1153` |
| 7 | Stealth monsters become visible; a charging `SKULLFLY` target stops | `p_interaction.cpp:1156-1164` |
| 8 | Everything in rows 9-16 is skipped with `DMG_FORCED`; rows 10-15 are also skipped for telefrag damage unless the target has `LAXTELEFRAGDMG` | `p_interaction.cpp:1167`, `p_interaction.cpp:1175` |
| 9 | `DORMANT` target: return -1 | `p_interaction.cpp:1169-1173` |
| 10 | Rule factors for damage above 1: players get the skill damage factor x `sv_damagefactorplayer`; hostile monsters `sv_damagefactormobj`; friendly ones `sv_damagefactorfriendly` | `p_interaction.cpp:1177-1191` |
| 11 | Inflictor: spectral rules, then the inflictor's `DoSpecialDamage`; negative result returns -1 | `p_interaction.cpp:1193-1214` |
| 12 | Source's `DamageMultiply`, then the source's inventory `ModifyDamage(passive=false)` unless `DMG_NO_ENHANCE` | `p_interaction.cpp:1218-1227` |
| 13 | Target's inventory `ModifyDamage(passive=true)` unless `DMG_NO_PROTECT` | `p_interaction.cpp:1229-1232` |
| 14 | Target's `DamageFactor` and per-type factors unless `DMG_NO_FACTOR` | `p_interaction.cpp:1233-1236`; `p_mobj.cpp:8100-8106` |
| 15 | Target's `TakeSpecialDamage`. If damage is now 0 but was above 0: return 0 | `p_interaction.cpp:1238-1247` |
| 16 | `NODAMAGE` target: damage becomes 0 (the function continues, so thrust and pain still run) | `p_interaction.cpp:1249-1252` |
| 17 | Negative damage returns -1 | `p_interaction.cpp:1254-1258` |
| 18 | Player target with `PowerReflection`: the source is damaged in return | `p_interaction.cpp:1262-1291` |
| 19 | Thrust: if there is an inflictor that is not the target itself, and unless the target is `NOCLIP` or `DONTTHRUST`, the inflictor or a player source has `NODMGTHRUST`, or the flags have `DMG_THRUSTLESS`, the target's `ApplyKickback` virtual runs | `p_interaction.cpp:1300-1312`; body `interaction.zs:4-76`. Movement side in `26_PHYSICS` |
| 20 | Team damage scaling (not with `DMG_FORCED`) | `p_interaction.cpp:1315-1328` |
| 21 | **Player:** `CF_GODMODE2`, `CF_BUDDHA2` or `NODAMAGE` strip `DMG_FORCED` | `p_interaction.cpp:1336-1339` |
| 22 | Player: damage that would kill in an end-level sector leaves 1 health | `p_interaction.cpp:1347-1350` |
| 23 | Player, not forced: invulnerable or god mode returns 0 (telefrag gets through plain invulnerability and `CF_GODMODE`, not `CF_GODMODE2` or `NODAMAGE`) | `p_interaction.cpp:1352-1361` |
| 24 | Player: armor chain unless `DMG_NO_ARMOR`; 0 left returns 0 | `p_interaction.cpp:1363-1380` |
| 25 | Player: auto-use health items if the hit would kill | `p_interaction.cpp:1382-1387` |
| 26 | Player: health reduced on `PlayerInfo` and the pawn; Strife auto-health below 50 | `p_interaction.cpp:1392-1408` |
| 27 | Player at 0: buddha (cheat, flag or `PowerBuddha`) holds health at 1 unless forced or telefrag | `p_interaction.cpp:1409-1429` |
| 28 | Player: `LastDamageType`, `attacker`, `damagecount` (red flash, capped at 100) | `p_interaction.cpp:1430-1436` |
| 29 | Console player: both controllers vibrate; on mobile builds a named haptic event is chosen from substrings of the damage type name (`slime`, `fire`, `melee`, `strike`, `rip`, `tear`, `slice`, `claw`, `burn`, `flame`) or from the amount | `p_interaction.cpp:1438-1506` |
| 30 | **Non-player:** armor chain unless `DMG_NO_ARMOR` or `DMG_FORCED`; health reduced | `p_interaction.cpp:1509-1524` |
| 31 | `DamageTypeReceived` is set | `p_interaction.cpp:1529` |
| 32 | `PowerDrain` on a player source heals it, through the `OnDrain` virtual | `p_interaction.cpp:1533-1562` |
| 33 | Health at or below 0: the `BUDDHA` flag holds a non-forced, non-telefrag hit at 1 unless foiled; otherwise `special1` = damage, the death type is chosen, a summoned monster's kill goes to its master, `WorldThingDamaged` fires, and `Die` is called | `p_interaction.cpp:1565-1617` |
| 34 | Back in `DoDamageMobj`: the pain and retarget reaction, then `WorldThingDamaged` if it has not fired and damage was above 0 | `p_interaction.cpp:1626-1634` |

So `WorldThingDamaged` fires **before** `Die` on a lethal hit and **after** the pain state change on a
non-lethal one. `15_EVENTS.md` §5 covers the event's arguments.

### 10.3 The `DMG_` flags

| Flag | Effect | Line |
|---|---|---|
| `DMG_NO_ARMOR` | skip the absorb chain | `p_interaction.cpp:1363`, `p_interaction.cpp:1512` |
| `DMG_INFLICTOR_IS_PUFF` | thrust is measured from the source, not the puff | `interaction.zs:20` |
| `DMG_THRUSTLESS` | no thrust | `p_interaction.cpp:1303` |
| `DMG_FORCED` | skips rows 2, 5, 9-16, 20, 23-25, the Strife auto-health in 26, the monster armor in 30, and both buddha checks (row 21 strips it first for `CF_GODMODE2`, `CF_BUDDHA2` and `NODAMAGE` players) | `p_interaction.cpp:1099`, `p_interaction.cpp:1129`, `p_interaction.cpp:1167`, `p_interaction.cpp:1315`, `p_interaction.cpp:1352`, `p_interaction.cpp:1401`, `p_interaction.cpp:1418`, `p_interaction.cpp:1512`, `p_interaction.cpp:1568` |
| `DMG_NO_FACTOR` | skip damage factors | `p_interaction.cpp:1233` |
| `DMG_PLAYERATTACK` | set by a player's `P_LineAttack` (`p_map.cpp:4762`); passed on to obituaries | `p_interaction.cpp:629` |
| `DMG_FOILINVUL` | hurts invulnerable non-players | `p_interaction.cpp:1133` |
| `DMG_FOILBUDDHA` | kills through the `BUDDHA` flag | `p_interaction.cpp:1568` |
| `DMG_NO_PROTECT` | skip passive `ModifyDamage` | `p_interaction.cpp:1229` |
| `DMG_USEANGLE` | thrust along the `angle` argument | `interaction.zs:22-25` |
| `DMG_NO_PAIN` | no pain state | `p_interaction.cpp:921` |
| `DMG_EXPLOSION` | set by radius attacks (`p_map.cpp:6596-6599`) and the Hexen blast (`wadsrc/static/zscript/actors/hexen/blastradius.zs:92`); no reader in `src` or `wadsrc/static/zscript` |  |
| `DMG_NO_ENHANCE` | skip the source's active `ModifyDamage` | `p_interaction.cpp:1223` |

### 10.4 Pain, retargeting, thrust

- **Wound.** A `Wound` state (optionally per damage type) is entered when health is at or below
  `WoundHealth`, and nothing else happens (`p_interaction.cpp:908-918`).
- **Pain.** No pain with `DMG_NO_PAIN`, a `NOPAIN` target or a `PAINLESS` inflictor
  (`p_interaction.cpp:921`); monsters feel none on a skill with no pain (`p_interaction.cpp:927`). The
  damage must be at least `PainThreshold` unless forced (`p_interaction.cpp:928`). The inflictor's
  `PainType` replaces the damage type for the lookup (`p_interaction.cpp:930-931`). `TriggerPainChance`
  uses the per-type `PainChance` if one is defined (`p_interaction.cpp:981-989`), rolls
  (`p_interaction.cpp:991`), and enters `Pain.<type>` or `Pain` (`p_interaction.cpp:1017-1022`).
- **Players in god mode or with `NOPAIN`** skip the whole reaction (`p_interaction.cpp:901-906`).
- **Retargeting and infighting.** A damaged monster wakes (`p_interaction.cpp:937`). If the source is
  already its target it resets its threshold (`p_interaction.cpp:940-947`). Otherwise it asks the virtual
  `OkayToSwitchTarget` (`p_interaction.cpp:948`; native rules `p_interaction.cpp:1733-1807`, not traced
  line by line; the infighting, species and friend flags of §2.12 are read there) and, if allowed,
  remembers the old enemy and takes the source as target (`p_interaction.cpp:956-967`).
- **Thrust.** `ApplyKickback` picks the kickback from the projectile, else from the source player's
  `ReadyWeapon`, else the game default (`interaction.zs:10-15`), scales it by the skill
  (`interaction.zs:17`), and pushes along the origin-to-target angle (`interaction.zs:20-36`). It is a
  virtual on the **target**: override it on a monster class to change how that monster is pushed.

### 10.5 Damage types and factors

- A damage type is just a `Name`. `DamageFactor "Fire", 0.5` on an actor adds a per-type factor
  (`thingdef_properties.cpp:954`).
- MAPINFO `DamageType` blocks (§2.10) give a type a default factor, an obituary and `NoArmor`.
- Lookup (`info.cpp:881-927`): an actor's own factor for the type wins (`info.cpp:889`); else the
  type's default factor is multiplied with the actor's untyped factor, or replaces it with
  `ReplaceFactor` (`info.cpp:912-919`); else the type's default alone (`info.cpp:921-924`). `Factor = 0`
  implies `ReplaceFactor` (`info.cpp:956`).
- `NoArmor` is read by both stock armors (`armor.zs:148`, `armor.zs:558`).
- Helpers: `ApplyDamageFactor(type, damage)` (`actor.zs:775`; native `p_mobj.cpp:8100-8106`), the static
  `ApplyDamageFactors(itemclass, type, damage, default)` used by powerups and armor (`actor.zs:700`;
  `powerups.zs:1679`, `armor.zs:204`), `GetModifiedDamage` (`actor.zs:776`).

```
// MAPINFO
DamageType RSPlasma
{
    Factor = 1.0
    NoArmor
    Obituary = "%o was vaporised."
}
```

### 10.6 Projectile damage, radius damage, damage over time

- **`Damage`.** A number, or an expression compiled into a function (`thingdef_properties.cpp:650-663`;
  ZScript `DamageFunction`, `zcc_compile_doom.cpp:714`). `GetMissileDamage(mask, add)`
  (`p_mobj.cpp:3322-3352`): for a number, `((random & mask) + add) * Damage`
  (`p_mobj.cpp:3324-3334`); for a function, its result.
- **Radius.** `A_Explode` (`attacks.zs:702`) and `RadiusAttack` (`actor.zs:1263`) end in
  `P_RadiusAttack` (`p_map.cpp:6505-6506`). Candidates must be shootable or vulnerable
  (`p_map.cpp:6530-6531`), not `NORADIUSDMG` unless the bomb has `FORCERADIUSDMG`
  (`p_map.cpp:6535-6536`), not the source unless `RADF_HURTSOURCE` (`p_map.cpp:6539-6542`), not in the
  same splash group (`p_map.cpp:6545-6547`), not protected by `DONTHARMCLASS` / `DONTHARMSPECIES`
  (`p_map.cpp:6552-6558`), of the given species if one is passed (`p_map.cpp:6560-6561`), and not an
  ally under `RADF_NOALLIES` (`p_map.cpp:6564-6565`).
- **Falloff** (`p_map.cpp:6344-6416`): `points = damage * (1 - d / (distance - fulldamagedistance))`
  where `d` is the distance past `fulldamagedistance` (`p_map.cpp:6353`, `p_map.cpp:6400-6401`). By
  default the distance is the larger of the x and y gaps to the target's edge, combined with the
  vertical gap when the bomb is above or below it (`p_map.cpp:6356-6394`); `RADF_CIRCULAR` uses the true
  3D distance (`p_map.cpp:6398`). The result is scaled by the target's `RadiusDamageFactor`
  (`p_map.cpp:6412`). Line of sight to the bomb is required (`p_map.cpp:6585`). Thrust is
  `points * 0.5 / Mass` (`p_map.cpp:6620`).
- **Poison on monsters.** `PoisonMobj` stores damage, duration and period on the target
  (`p_interaction.cpp:1669-1711`); the actor's tick applies it each period (`p_mobj.cpp:4459-4467`).
  **On players** the stock path is `PlayerInfo.PoisonPlayer` / `PoisonDamage` (`player.zs:3138-3139`) and
  `CheckPoison` (§9.3).
- **`A_Damage*` family.** All six go through one native helper (`p_actionfunctions.cpp:3997`) with the
  `DMSS_` flags (§2.9).
- **Healing** is `GiveBody` (§4.2).

### 10.7 Death

- `Die` first handles a morphed body (`p_interaction.cpp:342-384`), calls `OwnerDied` on the inventory
  (`p_interaction.cpp:396-405`), then for a non-missile: sets `target` to the killer
  (`p_interaction.cpp:413-416`), fires `WorldThingDied` (`p_interaction.cpp:419`), starts ACS kill
  scripts when asked (`p_interaction.cpp:422-425`), clears `SHOOTABLE` and friends and marks the corpse
  (`p_interaction.cpp:427-437`), takes the death height from `GetDeathHeight` (`p_interaction.cpp:439-444`)
  and runs the thing's special (`p_interaction.cpp:452-456`).
- **Kill credit.** `level.killed_monsters` rises for anything that counts as a kill
  (`p_interaction.cpp:458-459`). A player source gets `killcount` (`p_interaction.cpp:461-466`) and, for
  a player victim, frag bookkeeping (`p_interaction.cpp:471-501`). With no player source in single
  player, player 0 gets the kill (`p_interaction.cpp:619-624`). A kill by a `SUMMONEDMONSTER` whose
  `tracer` is a player is credited to that player (`p_interaction.cpp:1602-1609`).
- **Which death state** (`p_interaction.cpp:711-811`). "Extreme" means health below `GetGibHealth()`, or
  an `EXTREMEDEATH` inflictor, and no `NOEXTREMEDEATH` (`p_interaction.cpp:712-714`); a damage type
  named `Extreme` forces it (`p_interaction.cpp:717-721`). With a damage type: `Death.Extreme.<type>`
  when extreme, else `Death.<type>` (`p_interaction.cpp:732-743`); an `Ice` death without its own state
  uses the generic freeze for players and monsters (`p_interaction.cpp:746-754`). Without a match:
  `Death.Extreme` (the `XDeath` label) when extreme, else `Death` (`p_interaction.cpp:768-776`). No death
  state at all destroys a non-player (`p_interaction.cpp:808-811`).
- `GetGibHealth` returns minus the `GibHealth` property, or minus spawn health times the game's gib
  factor (`actor.zs:634-643`).
- The inflictor's `DeathType` replaces the damage type for this choice (`p_interaction.cpp:1579`).
- The `Crash` state family was not traced for this report.
- **Obituaries** are printed for player victims (`p_interaction.cpp:629`) by `ClientObituary`
  (`p_interaction.cpp:211`), which asks the attacker's `GetObituary` virtual (`p_interaction.cpp:280`;
  `actor.zs:668`). A weapon answers with its own `Obituary` (`weapons.zs:193-197`), but the player's
  `GetObituary` asks only `ReadyWeapon` when the inflictor gave no message (`player.zs:311-313`).

---

## 11. Morphing

`03_MECHS.md` §4 covers morph as a vehicle. The object-model facts:

- **API.** `Actor.Morph(activator, playerClass, monsterClass, duration, style, morphFlash,
  unmorphFlash)` picks the player or monster path (`wadsrc/static/zscript/actors/morph.zs:114-120`);
  `A_Morph` wraps it (`morph.zs:128-131`); `Unmorph` (`morph.zs:139-145`); the timed check is
  `CheckUnmorph` (`morph.zs:147-150`); monsters use `MorphMonster` / `UndoMonsterMorph`
  (`morph.zs:160`, `morph.zs:262`). Hooks on both bodies: `PreMorph`, `PostMorph`, `PreUnmorph`,
  `PostUnmorph` (`morph.zs:103-106`). `MorphProjectile` morphs what it hits (`morph.zs:363-395`).
  `PowerMorph` is the powerup form (§4.5).
- **Flags.** `MRF_ADDSTAMINA`, `MRF_FULLHEALTH`, `MRF_UNDOBYTOMEOFPOWER`, `MRF_UNDOBYCHAOSDEVICE`,
  `MRF_FAILNOTELEFRAG`, `MRF_FAILNOLAUGH`, `MRF_WHENINVULNERABLE`, `MRF_LOSEACTUALWEAPON`,
  `MRF_NEWTIDBEHAVIOUR`, `MRF_UNDOBYDEATH`, `MRF_UNDOBYDEATHFORCED`, `MRF_UNDOBYDEATHSAVES`,
  `MRF_UNDOBYTIMEOUT`, `MRF_UNDOALWAYS`, `MRF_TRANSFERTRANSLATION`, `MRF_KEEPARMOR`, `MRF_IGNOREINVULN`,
  and the combination `MRF_STANDARDUNDOING` (`constants.zs:222-240`).
- **`MorphPlayer`** (`player_morph.zs:98-213`). Fails for a dead player, a `DONTMORPH` pawn, or an
  invulnerable one unless the flags allow it (`player_morph.zs:100-103`). Morphing into the class you
  already are gives a tome of power to a `CANSUPERMORPH` class instead (`player_morph.zs:109-120`). A new
  pawn is spawned and takes over (`player_morph.zs:123-124`). **What carries over:** the whole inventory
  list (through the pawn swap, `inventory_util.zs:751-776`), angle, pitch, target, tracer, master,
  friend player, team, score (`player_morph.zs:137-145`), a few flags (`player_morph.zs:158-161`).
  **What does not:** health becomes the new class's spawn health (`player_morph.zs:146`), armor is
  destroyed unless `MRF_KEEPARMOR` (`player_morph.zs:164-173`), powerup effects are ended on the old
  body and started on the new (`player_morph.zs:132`, `player_morph.zs:199`).
- **Weapons.** Both hands are remembered: `PremorphWeapon = ReadyWeapon`, `PremorphWeaponOffhand =
  OffhandWeapon` (`player_morph.zs:183-184`). `ActivateMorphWeapon` then replaces **only**
  `ReadyWeapon` with the class's `Player.MorphWeapon` (`player_morph.zs:53-85`). Nothing in the lines
  read clears `OffhandWeapon` or its layer, and the weapon is still in the (moved) inventory, so by
  source reading **the offhand weapon stays live while morphed**. Confirm on device.
- While morphed, weapon change requests are discarded (`player.zs:529-534`).
- **`UndoPlayerMorph`** (`player_morph.zs:221-373`): reads both remembered weapons
  (`player_morph.zs:297-298`), clears the fields (`player_morph.zs:310`), rebuilds the slot table
  (`player_morph.zs:322`), empties both hands (`player_morph.zs:324-325`), and calls `PostMorphWeapon`
  on each (`player_morph.zs:327-334`), which puts each weapon back in the hand its flag names and starts
  `Select` (`weapons.zs:947-972`). `MRF_LOSEACTUALWEAPON` destroys a morph weapon that was given for the
  morph (`player_morph.zs:336-344`).
- **Death while morphed** is handled at the top of `Die` (`p_interaction.cpp:342-384`).

---

## 12. Monster AI in brief

This report did not trace the AI natives' bodies (`src/playsim/p_enemy.cpp`). §2.12 lists every name a
mod drives, with lines. The parts that touch this report's area, from the code that was read:

- **Waking and targeting by damage** is in `ReactToDamage` (§10.4).
- **Sound alert** from weapons: `FireWeapon` calls `SoundAlert(self, false)` unless `NOALERT`
  (`player.zs:412-415`).
- **Friendly monsters.** `+FRIENDLY` (`thingdef_data.cpp:143`) changes the damage factor cvar used
  (`p_interaction.cpp:1187-1191`) and whether a hit monster fights back at a friend
  (`p_interaction.cpp:971-972`). `FriendPlayer` (`actor.zs:222`) ties a monster to a player;
  `SetFriendPlayer` (`actor.zs:726`); `A_CopyFriendliness` (`actor.zs:1321`). `goal` (`actor.zs:188`) is
  the patrol or follow target.
- **Species.** `Species` (`actor.zs:186`), `GetSpecies()` (`actor.zs:874`); read by radius damage
  (`p_map.cpp:6556`) and the species flags.
- **Bosses.** `+BOSS` (`thingdef_data.cpp:161`), `+BOSSDEATH` (`thingdef_data.cpp:232`), `A_BossDeath`
  (`actor.zs:1183`). The MAPINFO side is in `20_MAPS_LEVELS.md` §14.
- **Skill scaling** seen in this report's code: player damage taken (`p_interaction.cpp:1180`), ammo
  (`weapons.zs:799`), dropped ammo (`weapons.zs:1119`), healing (`p_mobj.cpp:931`), kickback
  (`interaction.zs:17`), auto-use health (`p_interaction.cpp:1383`), monster pain
  (`p_interaction.cpp:927`), player respawn (`player.zs:817`).
- **Player frightening monsters:** `CF_FRIGHTENING` from `PowerFrightener` (`powerups.zs:1453`).

Minimal monster, using only names listed in §2.12:

```
class RSSentry : Actor
{
    Default
    {
        Health 80; Radius 20; Height 56; Speed 8;   // actor.zs:320, :328, :330, :326
        PainChance 120;                             // thingdef_properties.cpp:608
        Monster;                                    // thingdef_properties.cpp:1056
        Species "RSMachine";         // actor.zs:367
        +DONTHARMSPECIES             // thingdef_data.cpp:270
        Obituary "%o was shot by a sentry.";   // actor.zs:305
    }
    States
    {
    Spawn:   RSSN A 10 A_Look;              // actor.zs:1178
             Loop;
    See:     RSSN AABB 3 A_Chase;           // actor.zs:1179
             Loop;
    Missile: RSSN C 8 A_FaceTarget;         // actor.zs:1156
             RSSN D 6 A_SpawnProjectile("RSPulseBolt");   // actor.zs:1212
             Goto See;
    Pain:    RSSN E 4 A_Pain;               // actor.zs:1175
             Goto See;
    Death:   RSSN F 6 A_ScreamAndUnblock;   // actor.zs:987
             RSSN G -1;
             Stop;
    }
}
```

---

## 13. Conversations, score, level statistics

- **Dialogue as an inventory consumer.** The Strife conversation code takes items through the ZScript
  `TakeInventory` (`src/p_conversation.cpp:219`). The player fields are `ConversationNPC`,
  `ConversationPC`, `ConversationNPCAngle`, `ConversationFaceTalker` (`player.zs:3129-3132`). The
  aim check for talking uses `ALF_CHECKCONVERSATION`, which is the one aim that ignores the hand
  override (`p_map.cpp:4597`). `20_MAPS_LEVELS.md` §20 covers the lumps.
- **Score.** `Actor.Score` (`actor.zs:171`); `ScoreItem` adds to it (`inv_misc.zs:17-22`); morph copies
  it (`player_morph.zs:144`).
- **Level counters.** `total_secrets`, `found_secrets`, `total_items`, `found_items`, `total_monsters`,
  `killed_monsters` on `LevelLocals` (`wadsrc/static/zscript/doombase.zs:448-453`). Items count on
  pickup (`inventory.zs:899-906`); `ClearCounters()` (`actor.zs:720`; native `p_mobj.cpp:8062-8081`)
  removes an actor from the totals, and the engine calls it on given and dropped items
  (`inventory_util.zs:85`, `inventory_util.zs:302`). Per-player `killcount`, `itemcount`, `secretcount`,
  `frags`, `fragcount` are on `PlayerInfo` (`player.zs:3068-3069`, `player.zs:3083-3085`).
- **Secrets.** `Actor.GiveSecret` (`actor.zs:878`), `LevelLocals.GiveSecret` (`doombase.zs:490`), and the
  `OnGiveSecret` virtual (`actor.zs:687`).

---

## 14. Netplay and save-game notes

**Netplay**

- All inventory, weapon and damage code above is play-scope and runs identically on every machine,
  **except** where it reads local VR state. The reads found: `OverrideAttackPosDir`, `AttackPos`,
  `OffhandPos`, `AttackDir`, `OffhandDir` in every attack native (§6); `PlayInVR`
  (`player.zs:1753`, `stateprovider.zs:402`, `p_pspr.cpp:693`); `weaponStabilised` copied into
  `WeaponState` (`p_pspr.cpp:512-515`); `vr_recoil` (`actions.zs:77`, `p_actionfunctions.cpp:1294`);
  `vanilla_melee_attack` (`player.zs:1753`); `use_action_spawn_yzoffset` (`p_mobj.cpp:7503`,
  `attacks.zs:492`); `vr_control_scheme` for haptics only (`p_map.cpp:4766`).
- `PlayInVR` and `OverrideAttackPosDir` are written only for the local camera's player
  (`hw_vrmodes.cpp:434-438`). So on my machine another player's shots start at their pawn, and on theirs
  at their hand. `22_NETPLAY_SYNC.md` §7 treats this in full; do not build a netplay mod on hand-aimed
  stock attacks without reading it.
- The owner's pawn is rolled back and re-run by prediction; `DoEffect`, `TickPSprites` and the
  environment checks do not run on predicted tics (`p_mobj.cpp:4003`, `player.zs:1790-1798`), so weapon
  and item code runs once per real tic.
- `switchhand` is unsynced (§7.3). `slot`, `weapnext`, `weapprev` and `weapdrop` go through the item-use
  and item-drop net commands, but they **choose** the weapon on the local machine first
  (`g_game.cpp:367-371`, `g_game.cpp:425-429`, `g_game.cpp:577`).
- Co-op item rules: keys and puzzle items stay or are shared (`inv_misc.zs:47-71`,
  `inv_misc.zs:122-134`); weapons stay (`weapons.zs:877-886`); `sv_localitems` style local pickups go
  through the `pickedUp[]` array (`inventory.zs:14`, `inventory.zs:1107-1154`).
- Pickup messages print only on the picking player's machine (`inventory.zs:843`, `inventory.zs:878`);
  do not put play logic behind `CheckLocalView`.

**Save games**

- Saved per player: `ReadyWeapon`, `OffhandWeapon`, `PendingWeapon`, `refire`
  (`p_user.cpp:1761-1765`), `PremorphWeapon`, `PremorphWeaponOffhand` (`p_user.cpp:1783-1784`),
  `WeaponState` (`p_user.cpp:1798`), the psprite list (`p_user.cpp:1807`). `bOffhandWeapon` is part of
  the weapon's saved `WeaponFlags` field (`weapons.zs:13`).
- `attackdown`, `ohattackdown` and `usedown` are deliberately kept from before the load
  (`src/p_saveg.cpp:835-837`, `p_saveg.cpp:883-885`), and are set true on a fresh spawn so a held button
  does nothing on the first tic (`g_game.cpp:1552-1553`).
- `WF_TWOHANDSTABILIZED` is saved inside `WeaponState`, but the global it mirrors is not; after a load
  the bit is stale until the next psprite state change (§7.7).
- Script fields on your own `Inventory`, `Weapon` and `PlayerPawn` classes save like any actor field;
  see `23_SAVEGAMES.md` §4. `Inventory.OnLoad` re-syncs local pickups (`inventory.zs:89-92`).
- Level changes: `PreTravelled` / `Travelled` hooks (§2.1); `InterHubAmount` and `HUBPOWER` /
  `PERSISTENTPOWER` are applied in `PlayerFinishLevel` (`player.zs:2314-2316`, `player.zs:2347-2371`).

---

## 15. Quest standalone cost (from the code, not measured)

| Work | Where | Cost |
|---|---|---|
| `DoEffect` on every carried item, every tic | one VM call per item per pawn, overridden or not (`p_mobj.cpp:4007-4017`) | **S** per item. A player with 40 items is 40 VM calls a tic, 1400 a second. Keep marker items few; give monsters none unless needed |
| `Inventory.Tick` for carried items | each is still a thinker (`inventory.zs:96-119`) | S per item |
| `ModifyDamage` and `AbsorbDamage` walks | one VM call per carried item per hit, twice for `ModifyDamage` (source and target) (`p_mobj.cpp:8086-8095`, `p_mobj.cpp:3511-3520`) | S per hit; **M** under shotgun or radius spam against item-heavy actors |
| `FindInventory` | native list walk (`actor.zs:937`); stock code calls it for powerups in hot paths (`weapons.zs:990`, `player.zs:2022`, `player.zs:3008`) | S; cache the pointer in per-tic mod code |
| Psprite ticking | every layer every tic (`player.zs:555-573`); two weapons double the base cost | S |
| Hand-mapped attacks | three to four `MapWeaponDir` calls per shot (`p_map.cpp:4788-4798`, `p_mobj.cpp:7484-7498`), each a matrix fetch | S |
| Engine haptics per shot | `p_map.cpp:4764-4776` | S, but a 20-pellet `A_FireBullets` asks for 20 vibrations in one tic |
| `GiveBody` haptic | `p_mobj.cpp:939-946` | S; avoid healing every tic |
| Radius attack | blockmap sweep plus a sight check per candidate (`p_map.cpp:6525-6585`) | M with many actors in range |
| `PlayerThink` under prediction | re-run per predicted tic in netplay (`p_user.cpp:1594`) | S-M |

---

## The walls (what needs an engine change)

| Wall | Missing piece | Best stock workaround |
|---|---|---|
| Per-hand refire counter | `refire` is one `int16` on the player (`player.zs:3080`) | keep your own counter on the weapon; choose `Hold` yourself by passing a state to `FireWeapon(state, hand)` (`player.zs:389`) from your own refire action |
| Per-hand `NOAUTOFIRE` latch | both hands read `player.attackdown`; `ohattackdown` is write-only for play (`player.zs:480`, `player.zs:583-584`) | a bool on the weapon, tested against `player.cmd.buttons` |
| Per-hand flash layer from `A_GunFlash` | fixed layer `PSP_FLASH` (`weapons.zs:234`) | `A_Overlay` on a layer id of your own (`actor.zs:1323`) |
| Per-hand Zoom / User1-4 | shared button bits in the table (`p_pspr.cpp:102-114`) | read `player.cmd.buttons` in the weapon and gate by hand; or use only the per-hand reload bits |
| Opting out of two-hand stabilisation | the bit is forced from a C++ global on every state change (`p_pspr.cpp:512-515`); the global is set in the input layer (`VrInputDefault.cpp:131-142`) | none per weapon. Tell the player to turn `vr_two_handed_weapons` off, or design the weapon as `TWOHANDED` |
| Offhand `Kickback` | `ApplyKickback` reads `ReadyWeapon` (`interaction.zs:12-15`) | override `ApplyKickback` on your monsters, or give projectiles their own `ProjectileKickback` (`actor.zs:325`; read at `interaction.zs:10-11`) |
| Synced hand switching with the stock command | `switchhand` writes no net command (`g_game.cpp:340-347`) | send a network event and call `SwitchWeaponHand` in the handler (`15_EVENTS.md` §5; `21_INPUT.md` §6) |
| Custom haptic on fire | no script entry (`_BASELINE_FACTS.md` §4); the only route is the side effect of the stock natives (§6.5) | HACK: `LineAttack` with damage above 0 and `LAF_NOINTERACT` (plus `LAF_ISOFFHAND` for the other hand) fires the `fire_weapon` haptic (`p_map.cpp:4764-4775`) and returns before any damage (`p_map.cpp:5041-5044`). It still spawns its puff, and it can only fire that one event |
| Vertical autoaim in VR | `P_AimLineAttack` returns the pawn pitch under the override (`p_map.cpp:4646-4651`) | use the reported `linetarget` and aim the projectile yourself |
| Weapon bob in VR | results zeroed (`p_pspr.cpp:693-700`, `p_pspr.cpp:726-735`) | animate with `A_OverlayOffset` (`actor.zs:1330`) |
| Remote players' shots from their hands | the override is local-camera only (`hw_vrmodes.cpp:434-438`) | see `22_NETPLAY_SYNC.md` §7 |

---

## Not settled

| Question | Why the source did not settle it | What would settle it |
|---|---|---|
| Exact shot rate of a held `+WEAPON.NOAUTOFIRE` weapon (§7.4) | That it refires follows from `player.zs:475-494` and `player.zs:583` (psprites tick before the fire check, `player.zs:555-584`); the rate depends on the weapon's state lengths and on whether the other hand is in its ready state | Device test: a `NOAUTOFIRE` weapon with a 1-tic `Ready` loop, trigger held, count shots with and without an offhand weapon |
| Which way does a positive `angle` turn for `A_FireProjectile` in each hand (§6.3)? | Needs the sign conventions of the hand matrix and the left-hand mirror | Device test: `A_FireProjectile("X", 20)` from each hand |
| Confirm that `A_FireProjectile`'s `pitch` argument is lost in VR without `FPF_AIMATANGLE` (§6.3) | By source reading it is lost (`p_mobj.cpp:7444`, `stateprovider.zs:295`, `hw_vrmodes.cpp:401-402`); not run | Device test with `pitch = -20`, with and without `FPF_AIMATANGLE | FPF_NOAUTOAIM` |
| Where a VR player's `LineAttack` with non-zero `offsetforward` / `offsetside` starts (§6.3) | `tempos` is used before it is set (`p_map.cpp:4872`, `p_map.cpp:4888-4910`); the value depends on the compiled code | Device test: `LineAttack(angle, 2048, pitch, 1, 'Hitscan', "BulletPuff", 0, null, 0, 10, 0)` and look where the puff lands |
| Does the offhand weapon stay usable while morphed (§11)? | No line clears it in `player_morph.zs:53-85` or `player_morph.zs:178-200`; not proven that nothing else does | Device test: morph with a weapon in each hand |
| What state is a player in when a `Player.StartItem` is flagged `OFFHANDWEAPON` (§9.2)? | `ReadyWeapon` and `OffhandWeapon` appear to end up pointing at the same weapon (`player.zs:2207-2211`, `g_game.cpp:1568`, `player.zs:1977-1979`) | Device test; print both pointers on the first tic |
| Does the cached view height break hand height after a class change or morph (§9.4)? | The `static` at `hw_openxrdevice.cpp:164-168` (and the one at `hw_openxrdevice.cpp:576`) is never reset; every use of it was read (`hw_openxrdevice.cpp:219`, `hw_openxrdevice.cpp:440`, `hw_openxrdevice.cpp:596`, `hw_openxrdevice.cpp:609`). Only the in-headset effect is open | Device test: morph into a short class with `vr_crouch_use_button` on and check where shots start |
| Does `slot N 1` ever switch the main hand in practice (§7.6)? | Follows from `player.zs:2443-2456` and `weapons.zs:597-601` (and, with `sv_dontcheckammo` on, `player.zs:2468-2470`); depends on slot contents | Device test with one slot holding a main-hand and an offhand weapon |
| `OkayToSwitchTarget` native rules, the `A_Chase` / `A_Look` bodies, `Crash` states | Not traced | Read `p_interaction.cpp:1733-1807` and `src/playsim/p_enemy.cpp` |
| `S_SKIN` keywords and the class selection menu | Not traced | Read `sprites.cpp:564-980` and the player menu ZScript |
| `CheatGive` name list; `BackpackItem`, `PowerInvisibility`, `PowerTargeter`, `PowerTimeFreezer` bodies | Declarations cited, bodies not read | Read the cited ranges |

---

## Conflicts with other reports

| Topic | Other report says | This report found |
|---|---|---|
| Stabilisation on Quest | `08_BOWS_OFFHAND.md` §2 (line 74) says anything depending on `weaponStabilised` is "PC/OpenVR only", and its wall W3 says the global is driven only by `gl_openvr.cpp:1716-1727` | The Quest wrapper sets it too: `QuestZDoom:Projects/Android/jni/QzDoom/VrInputDefault.cpp:131-142`. Report 08 predates the wrapper checkout |
| `_BASELINE_FACTS.md` §2, "`CheckWeaponButtons(hand)` — `player.zs:588`, `:2031`" | cites `player.zs:2031` for the per-hand button check | `player.zs:2031` is the hand filter inside `BestWeapon`; the button check's declaration is `player.zs:2861` and its calls are `player.zs:587-588` |
| `_BASELINE_FACTS.md` §2, "`bTwoHanded` forcibly clears the offhand weapon — `player.zs:1989-1992`" | one direction | It works both ways: an offhand two-handed weapon clears the main hand (`player.zs:1980-1984`), a main-hand one clears the offhand (`player.zs:1989-1993`) |
| `21_INPUT.md` §4, last gotcha | "an off-hand `+NOAUTOFIRE` weapon is held off while the main hand fires" | Settled from the source: held off only on a tic where the main hand starts a shot from its ready state (`player.zs:478-484`, `player.zs:583-584`); while the main hand is mid-animation or refiring through `A_ReFire` (`stateprovider.zs:501`) the main-hand call returns false and the off-hand weapon is not held off. The main hand's own latch is also cleared by a blocked tic (§7.4). Not run |
